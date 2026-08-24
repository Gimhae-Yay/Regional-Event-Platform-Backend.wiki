<html>
<body>
<!--StartFragment-->
<p> 담당자: <a href="https://github.com/minkim11">@minkim11</a></p>
<h2>구현한 기능</h2>
<p>기존에는 Refresh Token을 Redis에서 <code>jti</code>·<code>familyId</code> 기준으로 관리하고, 재발급마다 기존 Token을 소비한 뒤 새 Access Token과 Refresh Token을 함께 발급·교체했습니다.</p>
<p>이번에는 Rotation과 Redis 상태를 제거했습니다. 로그인 시 15분 Access Token과 14일 Refresh Cookie를 발급하고, 재발급은 Refresh Token 검증·활성 회원 확인 뒤 새 Access Token만 반환합니다. Refresh Cookie는 교체하지 않아 같은 Token으로 반복·다중 탭 재발급이 가능합니다.</p>
<p>로그아웃은 Cookie만 만료하고, 탈퇴·비활성화 사용자는 Refresh Token이 있어도 재발급할 수 없습니다.</p>
<h2>주요 로직 (What)</h2>
<ul>
<li>로그인 시 14일 절대 만료의 Refresh Token을 <code>HttpOnly</code>, <code>Secure</code>, <code>SameSite=Strict</code> 쿠키로 발급합니다.</li>
<li>Refresh Token은 Redis에 저장하거나 회전·폐기하지 않습니다.</li>
<li><code>POST /api/v1/auth/refresh</code>는 Refresh Token의 서명·발급자·대상·유형·만료를 검증하고, 활성 회원이면 새 Access Token만 반환합니다.</li>
<li>재발급 성공 시 Refresh Cookie는 교체하지 않습니다.</li>
<li>로그아웃은 서버 상태를 변경하지 않고 브라우저의 Refresh Cookie만 만료합니다.</li>
<li>탈퇴·비활성화 사용자는 Refresh Token이 남아 있어도 활성 회원 조회에서 재발급이 거부됩니다.</li>
<li>관리자 권한이 회수된 사용자가 재발급하면 현재 권한 원천을 기준으로 새 Access Token이 발급되므로, 회수된 권한은 새 토큰에 포함되지 않습니다.</li>
</ul>
<h2>배경</h2>
<p>기존 Refresh Token은 Redis에 토큰 가족, 현재 토큰 ID, 소비 표지, 회전 진행 표지 등을 저장했습니다. 재발급 때마다 Redis 원자 처리와 회전 경합, 토큰 재사용 탐지, 로그아웃·탈퇴 폐기를 함께 다뤄야 했습니다.</p>
<p>이 방식은 보안 기능은 많지만 현재 프로젝트 규모에서는 인증 흐름을 변경할 때마다 Redis 상태와 예외 경로, 동시성 테스트까지 함께 수정해야 했습니다. 기능 자체보다 상태 관리와 장애 진단 비용이 커 유지보수가 어려웠습니다.</p>
<h2>요구사항</h2>
<ul>
<li>Refresh Token은 브라우저 JavaScript에서 읽을 수 없어야 합니다.</li>
<li>보호 API 인증은 짧은 수명의 Access Token으로 수행해야 합니다.</li>
<li>재발급 시 Redis 상태나 회전 경합에 의존하지 않아야 합니다.</li>
<li>탈퇴·비활성 계정은 기존 Refresh Token으로 재발급할 수 없어야 합니다.</li>
<li>관리자 권한 회수 후에는 새 Access Token에 기존 권한이 다시 포함되면 안 됩니다.</li>
<li>Redis는 공개 카탈로그 캐시 용도로 계속 사용할 수 있어야 합니다.</li>
</ul>
<h2>의사결정</h2>
<h3>문제 정의 (Why)</h3>
<p>Refresh Token Rotation은 탈취된 토큰의 재사용을 탐지하고 서버에서 세션을 폐기할 수 있다는 장점이 있습니다. 반면 토큰 가족과 소비 상태를 Redis에 저장해야 하므로 Redis 장애, TTL, 원자 스크립트, 다중 탭 갱신 경합을 모두 인증 기능의 필수 조건으로 만듭니다.</p>
<p>현재 프로젝트에서는 기기별 세션 관리나 즉시 강제 로그아웃보다 단순하고 예측 가능한 인증 흐름이 더 중요하다고 판단했습니다. 특히 Redis 상태가 유실되거나 회전 경합이 발생했을 때 사용자가 재로그인해야 하는 복잡한 흐름보다, 유효 기간 안에서는 동일 Token으로 재발급되는 모델이 MVP 운영과 유지보수에 적합하다고 보았습니다.</p>
<h3>해결 방법 &amp; 기술 선택지 (How)</h3>

선택지 | 장점 | 단점
-- | -- | --
Stateless Refresh Token 채택 | Redis 상태·회전 경합이 없고 구현·테스트·장애 진단 범위가 작습니다. 다중 탭에서도 같은 Token으로 재발급할 수 있습니다. | 로그아웃만으로 서버 측 즉시 무효화할 수 없고, 탈취된 Token의 재사용 탐지가 불가능합니다.
Redis Rotation 유지 | 재사용 탐지, 토큰 가족 폐기, 즉시 서버 측 무효화가 가능합니다. | Redis 상태·원자 처리·TTL·동시성·장애 대응을 계속 유지해야 합니다.
서버 세션 전환 | 서버에서 즉시 세션을 폐기할 수 있습니다. | 모든 보호 요청이 세션 저장소에 의존하며 Cookie 인증·CSRF 경계를 다시 설계해야 합니다.


<p>Stateless Refresh Token을 선택했습니다.</p>
<p>Refresh Token은 서명된 JWT로만 검증하고 Redis에는 저장하지 않습니다. 토큰에는 사용자 식별자, 발급·만료 시각, 발급자, 대상, 토큰 유형만 둡니다. 재발급 때 현재 회원 상태와 현재 권한 원천을 조회해 Access Token을 새로 발급합니다.</p>
<h3>기술의 장단점, 어떻게 해결해볼지</h3>
<p>장점은 인증 수명주기에서 Redis 의존성과 회전 상태를 제거해 코드와 테스트가 단순해진다는 점입니다. 같은 Refresh Token을 여러 탭에서 동시에 사용해도 회전 충돌이나 계열 폐기가 발생하지 않습니다.</p>
<p>보안상 Refresh Token은 <code>HttpOnly</code>로 JavaScript 접근을 막고, <code>Secure</code>로 HTTPS에서만 전송하며, <code>SameSite=Strict</code>로 교차 사이트 요청 전송을 제한합니다. 따라서 일반적인 XSS 기반 토큰 읽기와 CSRF 위험을 크게 줄일 수 있습니다.</p>
<p>다만 이 속성만으로 탈취 위험이 완전히 사라지지는 않습니다. 브라우저 밖으로 복사되거나 탈취된 Refresh Token은 만료 전까지 재발급에 사용될 수 있고, 로그아웃은 브라우저 Cookie만 삭제합니다.</p>
<p>이 한계는 다음 경계로 수용했습니다.</p>
<ul>
<li>Access Token 수명을 짧게 유지해 탈취된 Access Token의 사용 시간을 제한합니다.</li>
<li>재발급마다 <code>ACTIVE</code> 회원 상태를 확인해 탈퇴·비활성 계정의 재발급을 막습니다.</li>
<li>전체관리자가 지역관리자 등의 권한을 회수하면, 이후 재발급되는 Access Token은 현재 권한을 다시 확인하므로 회수된 권한을 포함하지 않습니다.</li>
<li>권한 회수 직전 발급된 Access Token은 최대 유효 기간 동안 남을 수 있습니다. 즉시 모든 토큰을 무효화해야 하는 요구가 생기면 Redis 기반 폐기나 기기별 세션 관리 정책을 새로 도입합니다.</li>
</ul>
<h2>회고</h2>
<h3>결과와 효과 (Impact)</h3>
<p>Refresh Token 재발급, 로그아웃, 탈퇴 흐름에서 Redis 토큰 가족·회전·폐기 상태를 제거했습니다. 인증 기능 변경 시 함께 고려해야 할 Redis 장애, 회전 충돌, 원자 스크립트, 소비 상태 테스트가 줄어 유지보수 범위가 작아졌습니다.</p>
<p>다중 탭 환경에서도 같은 Refresh Token으로 Access Token을 재발급할 수 있어, 회전 경쟁으로 인한 불필요한 409 응답과 재로그인 경험을 없앴습니다.</p>
<h3>설계/기술 선택 자체에 대한 학습 회고 (Reflection)</h3>
<p>토큰 기반 인증이 항상 완전한 무상태 구조를 의미하지는 않는다는 점을 배웠습니다. 이 구조도 회원 활성 상태와 권한을 DB에서 확인하므로, Access Token 검증은 서명 기반이지만 인증 수명주기 전체는 제품 정책과 데이터 상태에 영향을 받습니다.</p>
<p>또한 보안 기능을 많이 넣는 것이 항상 좋은 설계는 아니라는 점을 배웠습니다. Rotation은 강력한 보안 기능이지만, 이를 안전하게 운영하려면 상태 저장소의 가용성·정합성·동시성을 함께 책임져야 합니다. 현재 요구사항에서는 Cookie 보안 속성, 짧은 Access Token 수명, 계정 상태 확인, 권한 회수의 조합이 구현 비용 대비 적절한 경계라고 판단했습니다.</p>
<!-- notionvc: a3cbe2f6-0fbf-46c2-b8fa-61d475d6b1dd --><!--EndFragment-->
</body>
</html>