# 오픈소스SW개발 GitHub Actions 실습

수업에서 진행한 GitHub Actions 예제와 push 이벤트를 이용한 이슈 생성 과제를 정리한 저장소입니다.

**실습 내용**

- `name`, `on`, `jobs`, `steps`로 워크플로 작성
- push 이벤트와 수동 실행 사용
- 환경 변수, 저장소 변수, Secret 참조
- 문자열·JSON·해시 함수 사용
- 조건에 따른 단계 실행과 성공·실패 상태 확인
- 단계와 작업 사이에서 결과값 전달
- GitHub API를 이용한 이슈와 댓글 작성

**과제 — push 이벤트 발생 시 이슈 생성**

교수님의 `issue-comment.yaml`을 참고하여, 저장소에 코드를 push하면 새 이슈를 생성하는 워크플로를 작성했습니다.

**구현 내용**

과제 파일은 `.github/workflows/create-issue.yml`입니다.

- `on: push`로 실행 조건 설정
- `permissions`에 `issues: write` 권한 지정
- GitHub가 제공하는 `GITHUB_TOKEN`으로 인증
- GitHub CLI의 `gh api` 명령으로 이슈 생성 API 호출
- 이슈 제목을 `Push event practice`로 지정
