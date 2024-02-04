<h1> Commit Convention </h1>

```markdown
[직무] 태그: 커밋 메세지 

커밋 메시지 Body에는 더 자세한 내용을 적어주세요
# 제목과 본문은 한국어로 한다
# 제목과 분문을 한 줄 띄워 분리한다
# 본문에는 "어떻게" 보다는 "무엇을", "왜" 에 대해 설명한다
# 제목은 문장이 아닌 단어로 끝맺음한다 (ex: ~ 기능 구현)
# 제목 끝에 마침표(.) 금지

Resolves: #해결한 이슈번호
Ref: #참고할 이슈번호
Related to: #영향을 받는 이슈번호
```

|직무|설명|
|------|---|
|AOS|안드로이드|
|BE|백엔드|
|TEAM|전체|

|태그|설명|
|------|---|
|feat:|새로운 기능을 추가한 경우|
|fix:|버그를 고친 경우|
|style:|기능과 관련된 코드 변경 없이 스타일이 변경된 경우, 세미콜론 누락, 오타 수정|
|refactor:|기능과 관련된 코드 수정, 타입 또는 변수명 변경|
|comment:|필요한 주석 추가 및 변경|
|docs:|문서 수정한 경우|
|test:|테스트 추가, 테스트 리팩토링|
|chore:|기본 세팅 및 빌드 관련 업데이트|
|remove:|파일을 삭제하는 작업만 수행한 경우|
|deploy:|배포 관련 작업을 진행한 경우|

***

<h1> Issue Convention </h1>

* MainFeature와 SubFeature로 나누어 이슈 발행
* fix와 refactor와 관련하여 별도의 이슈 템플릿을 이용해 발행

<h2> 01) MainFeature </h2> 

```markdown
---
name: Issue Request
about: 이슈 템플릿
title: "[Domain] 태그 : 이슈제목"
labels: ''
assignees: ''
---

## 💁‍♂️ Feature 정의

> 추가하려는 Feature 에 대해 자세히 정의해주세요
ex) 회원가입

## 📝 서브 ISSUE List

### AOS
- [ ] TODO #이슈번호
- [ ] TODO #이슈번호

### BE
- [ ] TODO #이슈번호
- [ ] TODO #이슈번호


## 🔗 참고할만한 자료(선택) 
```
<h2> 02) SubFeature </h2> 

```markdown
---
name: Issue Request
about: 이슈 템플릿
title: "[직무][Domain] 태그: 이슈제목"
labels: ''
assignees: ''
---

## 💁‍♂️ 어떤 기능인가요?
> 추가하려는 기능에 대해 간결하게 설명해주세요

## 📝 작업 상세 내용

- [ ] TODO
- [ ] TODO

## 🔗 참고할만한 자료(선택)
```
<h2> 03) Fix Convention </h2>

```markdown
---
name: Issue Request
about: 이슈 템플릿
title: "[직무][Domain] 태그: 이슈제목"
labels: ''
assignees: ''
---

## 🐜 어떤 버그인가요?

> 어떤 버그인지 간결하게 설명해주세요

## 🆘 어떤 상황에서 발생한 버그인가요? (as-is)

> (가능하면) Given-When-Then 형식으로 서술해주세요

## 📣 예상 결과 (to-be)

> 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요
> 추가적으로 버그로 짐작되는 이유가 있다면 같이 적어주세요

## 🔗 참고할만한 자료(선택)

> 스크린샷이나 기능 등 추가 자료를 기술해 주세요 (편집됨)
```
<h2> 04) Refactor Convention </h2>

```markdown
---
name: Issue Request
about: 이슈 템플릿
title: "[직무][Domain] 태그: 이슈제목"
labels: ''
assignees: ''
---

## ⚙️ 개선해야 되는 코드 혹은 기능에 대해서 적어주세요

> 개선해야 될 코드에 대한 명확하고 간단한 설명

## 🛠️ 원하는 개선 방향

> 개선해야 되는 간단한 이유 혹은 개선 후 장점에 대해 적어주세요

## 🔧 생각 중인 기능 추가 방안

> 해결책으로 간단하게 생각한 개선 방법에 대해 적어주세요

## 🔗 ETC

> 스크린샷이나 기능 등 추가 자료를 기술해 주세요
```

***

<h1> PR Convention </h1>

```markdown
[직무][Domain] 태그: PR제목
## #️⃣ 연관된 이슈
> ex) #이슈번호, #이슈번호

## 📝 작업 내용
> 이번 PR에서 작업한 내용을 간략히 설명해주세요(이미지 첨부 가능)

### 스크린샷 (선택)

## 💬 리뷰 요구사항(선택)
> 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
>
> ex) 메서드 XXX의 이름을 더 잘 짓고 싶은데 혹시 좋은 명칭이 있을까요?
```

***

<h1> Branch Strategy </h1>

|브랜치|역할|
|------|---|
|main|배포를 위한 브랜치|
|dev|기능 통합을 위한 브랜치 <br> 01) develop -> main merge : create merge commit <br> 02) 충돌여부 확인 후 merge <br> 03) merge된 후 main -> develop fetch|
|직무/feat/기능 <br> `ex) be/feat/user-signin`|작업을 위한 브랜치 <br> - 새로운 기능 개발 또는 버그 수정 <br> -dev -> feat 분기 <br> - feat -> dev merge <br> - PR 후 코드리뷰를 받은 후 본인 브랜치는 본인이 merge <br> - merge된 후 feat 브랜치는 바로 삭제|
|직무/hotfix/#이슈번호|배포된 버전에서 발생한 버그에 대해 긴급 수정하기 위한 브랜치 <br> main -> hotfix 분기|