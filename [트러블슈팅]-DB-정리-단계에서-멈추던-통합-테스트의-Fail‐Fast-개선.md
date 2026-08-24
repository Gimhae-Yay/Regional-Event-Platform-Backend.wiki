담당자: [@Astro-Luminoso](https://github.com/Astro-Luminoso)

## 성능 개선 / 코드 개선 요약

MySQL 통합 테스트가 DB 정리 단계에서 장시간 대기해 **전체 테스트가 종료되지 않고 Gradle 테스트 결과도 생성되지 않는 문제**가 발생했습니다.

처음에는 `TRUNCATE` 등 쿼리 실행에만 타임아웃을 적용했지만, 이후 **DB 연결 획득 자체가 지연되면 쿼리 타임아웃까지 도달하지 못하고 다시 멈출 수 있음**을 확인했습니다.

이를 다음과 같이 개선했습니다.

기존 | 개선
-- | --
쿼리 실행만 타임아웃 적용 | 연결·쿼리·네트워크·진단 단계별 타임아웃 적용
연결 획득 지연 시 장시간 대기 | 연결 획득 실패 시 제한 시간 내 종료
테스트가 멈춰 실패 원인 확인 어려움 | 실패 단계와 원인을 예외 및 진단 정보로 기록

결과적으로 MySqlDatabaseCleaner에서 확인된 주요 blocking 경로에서 테스트가 장시간 대기하지 않고, 제한된 시간 안에 실패 원인을 남기는 Fail-Fast 구조로 개선했습니다.

## 문제 정의

MySQL 통합 테스트 실행 중 `MySqlDatabaseCleaner`가 DB 응답을 기다리면서 테스트가 종료되지 않는 문제가 확인됐습니다.

DB 정리 과정의 `TRUNCATE`가 장시간 대기하면 Gradle 테스트 결과도 생성되지 않아 **어느 테스트가 어떤 단계에서 멈췄는지 파악하기 어려웠습니다.**

처음에는 쿼리 실행에 타임아웃을 적용했지만, 리뷰 과정에서 쿼리 실행 이전의 **Connection 획득 단계에서도 대기가 발생할 수 있음**을 확인했습니다.

```
DB 정리 시작
    │
    ▼
Connection 획득 ──────▶ 여기서 대기하면 쿼리 Timeout 적용 불가
    │
    ▼
TRUNCATE 실행 ────────▶ 기존 Timeout 적용 지점
    │
    ▼
진단 정보 수집
```

즉, 특정 쿼리만 제한하는 것으로는 충분하지 않았고, DB 정리 과정에서 확인된 주요 대기 지점을 각각 제어할 필요가 있었습니다.

## 가설

Connection 획득부터 쿼리 실행과 장애 진단까지 확인된 주요 blocking 지점에 독립적인 제한 시간을 적용하면, 해당 경로에서 문제가 발생했을 때 테스트를 제한된 시간 안에 실패시킬 수 있다고 판단했습니다.

또한 최초 장애 정보를 보존하면 Fail-Fast 처리 이후에도 실제 실패 원인을 추적할 수 있을 것으로 보았습니다.

## 해결 방안

### 해결 방법과 선택한 기술

DB 정리 과정의 각 blocking 지점에 별도의 타임아웃을 적용했습니다.

- `CompletableFuture.get(timeout)`을 이용한 정리용 Connection 획득 시간 제한
- cleaner 직접 연결에 JDBC `connectTimeout` 적용
- 쿼리 실행과 JDBC 네트워크 대기 시간 제한
- 장애 진단용 Connection 획득과 진단 수집 시간 제한
- 시간 초과 시 최종 `IllegalStateException`의 원인으로 `SQLTimeoutException` 보존
- 시간 초과 이후 Connection 중단·Statement 종료·Connection 종료 대기 제한

핵심은 특정 쿼리만 제한하는 것이 아니라, DB 정리 과정에서 확인된 주요 blocking 경로가 각각 Fail-Fast하도록 만드는 것이었습니다.

### 구현 내용 설명

`MySqlDatabaseCleaner`에 `openConnectionWithTimeout()`을 추가해 정리용 Connection을 제한된 시간 안에 획득하도록 변경했습니다.

정리용 Connection 획득 시간이 초과되면 최종적으로 `IllegalStateException`을 발생시키고, 그 원인으로 `SQLTimeoutException`을 보존하도록 변경했습니다. 또한 `SharedMySqlTestContainer.openConnection()`이 사용하는 cleaner 직접 연결 URL에 `connectTimeout`을 추가했습니다.

또한 후속 진단과 Connection 중단·Statement 종료·Connection 종료 과정에서 추가 실패나 시간 초과가 발생하더라도, 최초 장애 원인과 정리 대상 테이블·연결 식별자가 유지되는지 검증하는 회귀 테스트를 추가했습니다.

### 결과와 효과

`MySqlDatabaseCleaner`에서 검증된 연결 획득·쿼리 실행·진단·자원 종료 경로가 지연되더라도, 테스트가 장시간 멈추는 대신 제한된 시간 안에 실패 원인을 남기도록 변경했습니다.

검증 항목 | 결과
-- | --
최초 Connection 획득 지연 | 제한 시간 내 실패
Connection 지연 테스트 | 2초 미만 종료
Timeout 발생 | 실패 단계와 예외 원인 확인 가능
후속 진단 실패 | 최초 장애 원인 유지
당시 전체 Build | 당시 dev 기준 389개 테스트 성공

또한 동일 worktree에서 Gradle `test` 작업이 중복 실행되면 후속 실행이 Fail-Fast하도록 했습니다. 별도 git worktree의 `test`와 CI의 `fastTest`·`containerTestShard1`·`containerTestShard2`는 이 잠금으로 차단되지 않는 것을 확인했습니다.

이를 통해 확인된 MySQL 테스트 DB 정리 대기 경로를 `무기한 대기 → 강제 종료`에서 `제한 시간 내 실패 → 원인 확인`이 가능한 구조로 개선했습니다.

## 회고

이번 문제를 통해 타임아웃은 최종 쿼리 하나가 아니라 **전체 호출 경로에서 발생할 수 있는 blocking 지점을 기준으로 설계해야 한다**는 점을 확인했습니다.

특히 장애 진단 과정 역시 동일한 외부 자원에 의존하면 새로운 대기 지점이 될 수 있으므로, 진단 과정에도 제한 시간을 적용하고 최초 장애 원인을 보존하는 것이 중요했습니다.

향후 실제 잠금을 장시간 보유하는 테스트나 코드가 확인된다면 Fail-Fast 처리와 별개로 **트랜잭션 범위와 잠금 보유 시간을 줄여 근본적인 경합 원인을 개선할 필요가 있습니다.**