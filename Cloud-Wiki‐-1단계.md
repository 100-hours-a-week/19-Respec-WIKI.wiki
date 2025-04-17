# ☁️ 클라우드 배포 설계

## 1단계
<html><head></head><body><h1>클라우드 기반 Big Bang 배포 전략 시나리오</h1>
<p>이 문서는 클라우드 기반 서비스에서 초기 단계에 적용되는 <strong>Big Bang 수작업 배포 전략</strong>을 정리한 것입니다. CI/CD 도입 전의 실무적인 선택으로서, 수작업 배포의 한계와 리스크를 파악하고 추후 자동화를 위한 기반을 다지는 목적을 가지고 있습니다.</p>
<hr>
<h2>1. 필요성 (Why)</h2>
<h3>왜 Big Bang 배포를 선택했는가?</h3>
<p>서비스 초기 단계에서 우리는 2주라는 시간동안 <strong>빠르게 MVP를 출시</strong>해야 했습니다. 팀원 수는 한정되어 있었고, 아직까지 배포 자동화 환경을 구축할 여유나 필요성이 명확하지 않았습니다.</p>
<p><strong>단일 서버 구성</strong>과  <strong>적은 트래픽 규모</strong>는 복잡한 CI/CD 파이프라인보다, 빠르게 SSH로 접속해 수동으로 배포하는 방식이 더 적합하다고 판단했습니다.</p>
<p>출시 초기에는 기능이 빠르게 바뀌고 테스트 환경도 동적이기 때문에, 오히려 수작업 배포가 <strong>더욱 직관적인 관리 방법</strong>이라고 생각합니다. 배포 후 문제가 생겼을 때도 직접 서버에 접근해 수정할 수 있어 <strong>더욱 직접적인 제어권</strong>을 가질 수 있도록 합니다.</p>
<p>결론적으로, Big Bang 배포는 우리 서비스의 초기 조건 – <strong>개발 인력의 규모, 트래픽 수준, 릴리즈 빈도</strong> – 에 부합하는 선택입니다. 다만, 서비스가 고도화됨에 따라 이 방식이 장기적으로 가져올 리스크를 인지하고, <strong>점진적인 자동화로의 전환</strong>이 필요하다는 점을 동시에 고려하고 있습니다.</p>
<hr>
<h2>2. 현행 배포 방식 분석</h2>
<ul>
<li>
<p>단일 서버 운영, 직접 SSH 접속 후 수동 배포 수행</p>
</li>
<li>
<p>초기 비용 절감, 구성 단순</p>
</li>
<li>
<p>하지만 전체 서비스 중단, 실수 가능성, 테스트 누락, 롤백 어려움 등의 문제점 존재</p>
</li>
</ul>
<hr>
<h2>3. 배포 프로세스 설계</h2>
<h3>새로운 버전 배포 시 시나리오</h3>
<ul>
<li>
<p><strong>시점:</strong> 오후 1시</p>
</li>
<li>
<p><strong>담당자:</strong> 클라우드 팀</p>
</li>
<li>
<p><strong>절차:</strong></p>
<ol>
<li>
<p>GitHub에서 최신 커밋 확인</p>
</li>
<li>
<p>SSH로 서버 접속</p>
</li>
<li>
<p>서비스 중지 (<code inline="">systemctl stop</code>)</p>
</li>
<li>
<p>최신 코드 Pull</p>
</li>
<li>
<p>의존성 설치</p>
</li>
<li>
<p>마이그레이션/빌드</p>
</li>
<li>
<p>서비스 시작 (<code inline="">systemctl start</code>)</p>
</li>
</ol>
</li>
</ul>
<p>✔ 수동 체크리스트와 명령어 스크립트 포함하여 배포 절차 정리</p>
<hr>
<h2>4. 시스템 구성도 및 명세</h2>
<ul>
<li>
<p><strong>프론트엔드:</strong> React</p>
</li>
<li>
<p><strong>백엔드:</strong> Spring Boot</p>
</li>
<li>
<p><strong>DB:</strong> MySQL</p>
</li>
<li>
<p><strong>AI:</strong> fastAPI</p>
</li>
<li>
<p><strong>모두 하나의 서버에서 구동</strong></p>
</li>
</ul>
<h3>배포 전/중/후 상태</h3>
<ul>
<li>
<p>배포 전: 앱 서버 정상, 트래픽 유입</p>
</li>
<li>
<p>배포 중: 전체 중단 발생 가능</p>
</li>
<li>
<p>배포 후: 최신 코드 반영된 앱이 실행 중</p>
</li>
</ul>
<hr>
<h2>5. 제출 항목</h2>
<h3>✅ 수작업 배포 아키텍처 다이어그램</h3>

![빅뱅배포 drawio](https://github.com/user-attachments/assets/4984cfb0-9a6a-472d-a582-07a70fd0a780)


</code></pre>
<ul>
<li>
<p>모든 구성 요소 단일 서버에 탑재</p>
</li>
</ul>
<h3>✅ 배포 절차 설명서 (체크리스트 포함)</h3>

단계 | 담당자 | 작업 내용 | 사용 도구 | 예상 소요 시간
-- | -- | -- | -- | --
1 | 클라우드 팀 | 최신 커밋 확인 | GitHub | 1분
2 | 클라우드 팀 | 서버 접속 | SSH | 1분
3 | 클라우드 팀 | 앱 중지 | systemctl stop app | 1분
4 | 클라우드 팀 | 코드 업데이트 | git pull origin main | 2분
5 | 클라우드 팀 | 의존성 설치 | npm install | 2분
6 | 클라우드 팀 | 마이그레이션/빌드 | npm run build | 2분
7 | 클라우드 팀 | 앱 시작 | systemctl start app | 1분


<ul>
<li>
<p><strong>총 소요 시간:</strong> 약 10분</p>
</li>
<li>
<p><strong>다운타임:</strong> 약 5~7분 예상</p>
</li>
</ul>
<h3>✅ 도입 배경 및 한계 분석</h3>
<ul>
<li>
<p><strong>도입 배경:</strong></p>
<ul>
<li>
<p>빠른 MVP 출시 필요</p>
</li>
<li>
<p>단일 서버로 구성 관리 용이</p>
</li>
</ul>
</li>
<li>
<p><strong>한계:</strong></p>
<ul>
<li>
<p>배포 중 전체 서비스 중단</p>
</li>
<li>
<p>수동 작업으로 인한 실수 가능성</p>
</li>
<li>
<p>트래픽 증가 시 장애 위험 확대</p>
</li>
</ul>
</li>
</ul>
<hr></body></html>






