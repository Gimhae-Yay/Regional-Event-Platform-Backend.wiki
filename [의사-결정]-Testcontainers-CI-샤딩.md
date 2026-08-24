<html>
<body>
<!--StartFragment-->
<p> 담당자: <a href="https://github.com/Astro-Luminoso">@Astro-Luminoso</a></p>
<h2>구현한 기능</h2>
<p>Testcontainers 기반 테스트를 결정적 shard로 분할해 CI를 병렬 실행하는 구조를 구현했습니다.</p>
<h2>주요 로직 (What)</h2>
<p>기존 단일 <code>build-and-test</code> 작업을 아래 세 CI job으로 분리했습니다.</p>
<ul>
<li><code>fast-test</code>: Testcontainers를 사용하지 않는 일반 테스트와 애플리케이션 패키징 실행</li>
<li><code>container-test</code> shard 1</li>
<li><code>container-test</code> shard 2</li>
<li><code>Test.java</code> 중 Testcontainers 사용 여부 또는 공유 MySQL 테스트 지원 클래스 상속 여부를 식별하고, 클래스명의 SHA-256 해시를 기준으로 두 container shard 중 하나에 고정 배정했습니다. 따라서 새 Testcontainers 테스트도 수동 목록 수정 없이 정확히 하나의 shard에서 실행됩니다.</li>
</ul>
<h2>배경</h2>
<p>기존 CI는 <code>./gradlew --no-daemon clean build</code>로 전체 테스트를 하나의 job에서 직렬로 실행했습니다.</p>
<p>CI job 제한 시간은 15분인데 실제 실행이 테스트 도중 제한 시간에 도달해 취소되었고, 정상 완료한 실행도 13분 29초까지 늘어나 여유가 부족했습니다.</p>
<p>원인을 분석해본 결과 전체 테스트 중 Testcontainers 기반 테스트 55개가 실행 시간 대부분을 차지하고 있었습니다.</p>
<h2>요구사항</h2>
<ul>
<li><code>dev</code> 대상 PR과 <code>dev</code> push에서 기존 테스트를 빠짐없이 정확히 한 번 실행합니다.</li>
<li>각 CI job은 15분 이내에 끝나야 합니다.</li>
<li>외부 관리형 테스트 DB·Redis, 유료 러너, CI 제한 시간 상향은 사용하지 않습니다.</li>
<li>새 Testcontainers 테스트가 검증에서 빠지지 않아야 합니다.</li>
<li>로컬의 기존 <code>test</code> task와 JaCoCo 동작은 유지합니다.</li>
</ul>
<h2>의사결정</h2>
<h3>문제 정의 (Why)</h3>
<p>단일 CI job의 직렬 실행 구조에서는 Testcontainers 테스트가 전체 실행 시간을 지배했습니다. 단순히 제한 시간을 늘리면 테스트 증가에 따른 문제를 숨길 뿐이고, 일부 테스트만 실행하면 품질 기준이 약화됩니다.</p>
<h3>해결 방법 &amp; 기술 선택지 (How)</h3>

선택지 | 장점 | 단점 | 결정
-- | -- | -- | --
Testcontainers 테스트를 2개 결정적 shard로 나누고 일반 테스트와 병렬 실행 | 전체 테스트를 유지하면서 각 job의 실행 시간을 줄임, 새 테스트 자동 배정 | Gradle·컨테이너 초기화가 shard별로 반복됨 | 채택
일반 테스트만 Gradle worker로 병렬화 | 설정 변경이 작음 | 단축 가능한 시간이 작아 15분 제한 해결이 어려움 | 미채택
CI 제한 시간 상향 | 구현이 단순함 | 사용 제약 위반, 근본 해결이 아님 | 미채택
외부 관리형 테스트 인프라·유료 러너 | 더 높은 성능 가능 | 비용·운영 복잡도 증가, 사용자 제약 위반 | 미채택


<h3>기술의 장단점, 어떻게 해결해볼지</h3>
<p>Testcontainers 테스트를 두 runner에 분산해 CI의 wall-clock 시간을 줄이고, 일반 테스트 실패와 컨테이너 테스트 실패를 분리해 빠르게 확인할 수 있었습니다. 또한, SHA-256 기반 결정적 분배로 같은 테스트는 항상 같은 shard에 배정되며, 새 테스트의 누락을 방지할 수 있었습니다.</p>
<p>하지만 shard별 Gradle JVM과 MySQL·Redis 컨테이너 기동이 중복되어 총 runner 사용 시간은 늘어났고 해시 분배는 실제 실행 시간을 완벽하게 균등화하지 못한다는 단점이 있었습니다.</p>
<p>따라서 전체 테스트 집합과 세 task의 합집합이 일치하는지 검증하고, 두 container shard가 겹치지 않도록 했습니다. 특정 shard가 최근 10회 중 한 번이라도 12분을 넘거나, shard 간 시간 차이가 3분을 넘는 상태가 3회 반복되면 분배 방식을 재검토하여 해결하려고 했습니다.</p>
<h2>회고</h2>
<h3>결과와 효과 (Impact)</h3>
<ul>
<li>15분 제한을 유지하면서 전체 테스트를 생략하지 않는 병렬 CI 구조를 마련했습니다.</li>
<li>Testcontainers 테스트를 수동 목록이 아닌 클래스 특성으로 자동 분류해, 새 테스트 추가 시 검증 누락 위험을 줄였습니다.</li>
<li>로컬 <code>test</code> task와 JaCoCo 동작은 변경하지 않아 개발 환경의 기존 검증 흐름을 보존했습니다.</li>
<li>실제 CI환경에서 기존 약 13분 소요되었던 시간이 6분대로 단축되었습니다.</li>
</ul>
<h3>설계/기술 선택 자체에 대한 학습 회고 (Reflection)</h3>
<p>CI 성능 문제에서는 단순히 실행 시간을 늘리거나 테스트를 줄이는 대신, 병목이 되는 테스트군을 분리하면서도 전체 검증 범위를 보존하는 설계가 중요하다는 점을 배웠습니다.</p>
<p>병렬화는 항상 빠르기만 한 것이 아니라, 컨테이너 초기화 중복과 shard 불균형이라는 비용을 동반하기 때문에 결정적 분배, 완전성 검증, 재검토 기준을 함께 설계해야 운영 가능한 CI 개선이 된다는 것을 알게 되었습니다.</p>
<!-- notionvc: b292a5d3-1762-4ef3-a012-f25a7cc5dc91 --><!--EndFragment-->
</body>
</html>