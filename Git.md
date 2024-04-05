### 브랜치 전략
- 깃 전략
    - main
        - 실제 배포되는 브랜치
    - release
        - 테스트 플라이트에 배포되는 브랜치 
    - feature
        - 개발할 브랜치
    - 브랜치 네이밍
        - release
        - feat/#이슈넘버

### 커밋 메세지
<html>
<body>
<!--StartFragment-->
Feat | 새로운 기능 추가
-- | --
Add | 기능단위보다 작은 코드 추가
Chore | 메인 기능과는 거리가 먼 추가
Remove | 코드, 파일 삭제
Fix | 버그 수정
Perf | 퍼포먼스를 향상시킨 코드 추가
Docs | 문서 수정
Style | 코드 스타일 수정
Refactor | 디자인 패턴, 아키텍쳐 등 리팩토링
Test | 테스트 코드 작성
Build | 업데이트, 버전 올라갈 때
Setting | UI, 기능 외의 설정 파일 추가 / 수정


<pre><code class="language-swift"># -----커밋 메세지 구조-----

# --------[타입]--------
# * Feat - 새로운 기능 추가
# * Add - 기능단위보다 작은 코드 추가
# * Chore - 메인 기능과는 거리가 먼 추가
# * Remove - 코드, 파일 삭제
# * Fix - 버그 수정
# * Perf - 퍼포먼스를 향상시킨 코드 추가
# * Docs - 문서 수정
# * Style - 코드 스타일 수정
# * Refactor - 디자인 패턴, 아키텍쳐 등 리팩토링
# * Test - 테스팅 코드 작성
# * Build - 업데이트, 버전 올라갈 때
# * Setting - UI, 기능 외의 설정 파일 추가 / 수정
</code></pre>
<!-- notionvc: a93bb309-59b4-43ff-bf1b-8b7418b5759f --><!--EndFragment-->
</body>
</html>
### 이슈 Template


### PR Template
// 머지

### 페어프로그래밍 규칙