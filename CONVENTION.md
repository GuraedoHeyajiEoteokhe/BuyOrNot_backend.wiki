### Pull Request 컨벤션

---

### Issue 컨벤션

---

### Commit 컨벤션
```
<type>(Scope): <subject>

<body> (선택)

.e.g) 
git commit -m "fix(follow): fix follow entity"
git commit -m "feat(follow): 팔로우 추가"
git commit -m "feat(follow): 언팔로우 추가"
git commit -m "test(follow): 테스트 추가"
git commit -m "docs(follow): API 문서"

커밋 타입별 예시
feat - 새로운 기능 추가
  • feat: 쿠폰 발급 API 추가
  • feat: 소셜 로그인(GitHub OAuth) 구현
  • feat: 무한 스크롤 기능 추가

fix - 버그 수정
  • fix: 동시성 이슈로 인한 쿠폰 중복 발급 수정
  • fix: JWT 토큰 만료 시 NPE 발생 수정
  • fix: 페이지네이션 오프셋 계산 오류 수정

perf - 성능 개선
  • perf: Redis 캐싱 적용으로 조회 성능 개선
  • perf: N+1 쿼리 문제 해결
  • perf: 인덱스 추가로 검색 속도 향상

refactor - 코드 리팩토링
  • refactor: 변수명 명확하게 변경
  • refactor: 서비스 레이어 책임 분리
  • refactor: 중복 코드 메소드로 추출

docs - 문서 수정
  • docs: README 설치 가이드 추가
  • docs: API 명세서 업데이트
  • docs: Javadoc 주석 추가

test - 테스트 코드
  • test: 쿠폰 발급 동시성 테스트 추가
  • test: 회원가입 통합 테스트 작성
  • test: Mock 객체를 활용한 단위 테스트 추가

build - 빌드 설정
  • build: QueryDSL 의존성 추가
  • build: Java 21로 버전 업그레이드
  • build: 멀티 모듈 구조로 변경

ci - CI/CD 설정
  • ci: GitHub Actions 워크플로우 추가
  • ci: PR 시 자동 테스트 실행 설정
  • ci: Docker 이미지 빌드 파이프라인 구성

chore - 기타 변경사항
  • chore: .gitignore 업데이트
  • chore: 사용하지 않는 파일 삭제
  • chore: 패키지 구조 정리

style - 코드 포맷팅
  • style: 코드 컨벤션에 맞게 포맷팅
  • style: 불필요한 import 제거
  • style: 줄바꿈 및 들여쓰기 정리
```