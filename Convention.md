# Convention

## Code Convention

### Naming

- 컴포넌트 파일은 `PascalCase`로 작성한다. Ex) `Component.tsx`
- jsx가 포함된 컴포넌트 파일은 확장자를 `.tsx`로 이외는 `.ts`로 작성한다. 
- 변수명은 기본적으로 `camelCase`로 작성한다.
- 상수는 `UPPER_SNAKE_CASE`로 작성한다.
- 백엔드 파일명은 `kebab-case`로 작성하고 목적을 "."으로 구분하여 작성한다. Ex) `user-article.contorller.js`
- 폴더명은 `kebab-case`로 작성한다.

### Branch name

```
main # 실제 배포되는 branch
ㄴ develop # 현재 개발되고 있는 branch
	ㄴ feature # 새로운 기능 개발을 위한 branch
	ㄴ refactor # 리팩토링을 위한 branch
	ㄴ fix # 버그 수정을 위한 branch
	ㄴ chore # 코드 변경이 없는 수정 branch
        ㄴ docs # .md 같은 문서 작업 branch
        ㄴ style # 스타일(디자인) 관련 작업 branch
        ㄴ ci # ci/cd 관련 작업(github action 수정) branch
ㄴ hotfix # 배포 중 급한 오류수정을 위한 branch, main에서 분기
```

- `[Commit label]/[목적]` 형식으로 사용해 라벨과 목적을 "/"로 분리
- 브랜치 이름은 `kebab-case`로 작성해 띄워쓰기는 "-"로 구분
- Ex) `feature/login`, `feature/user-register`

## Commit Convention

- 제목은 최대 50 글자까지만 입력
- 제목 아래 본문 사이에 공백은 필수로 포함
- 본문은 구체적으로 설명이 필요할 경우 아랫줄에 작성
- 여러 줄의 메시지를 작성할 땐 "-"로 구분 (한 줄은 72자 이내)

```
- Feat: 새로운 기능 추가
- Fix: 버그를 고친 경우
- Design: Css등 사용자 UI 디자인 변경
- !BREAKING CHANGE: 커다란 API 변경
- !HOTFIX: 급하게 치명적인 버그를 고쳐야하는 경우
- Style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
- Refactor: 코드 리팩토링
- Comment: 주석 추가 및 변경
- Docs: 문서 수정
- Test: 테스트 추가, 테스트 리팩토링
- Chore: 빌드 테스트 업데이트, 패키지 매니저 설정, 이외의 자잘한것들
- Rename: 파일 혹은 폴더명 수정
- Remove: 파일을 삭제하는 경우만 수행한 경우
```