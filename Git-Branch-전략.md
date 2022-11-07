# Git Branch 전략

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

<img src="https://user-images.githubusercontent.com/39851220/200238693-9c3c1ed0-03af-4053-ab20-1e2affeb2223.png" width="600" />

- git flow에서 release branch만을 제외한 형태로 사용
- master -> main 으로 변경해서 사용
- PR 작성시 팀원 2인 한테 리뷰 받은 후 merge 가능!