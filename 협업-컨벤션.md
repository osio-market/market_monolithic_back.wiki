## Commit 컨벤션

> 커밋 메세지 적는 법
```
[타입] : (#이슈번호) - 내용

예시) [Feat] : (#3) - 커리큘럼 추가
```
_이슈가 없을 경우 이슈번호를 적지 않아도 됩니다._
```
예시) [Feat] - 커리큘럼 추가 (콜론 주의 !!!)
```

<br>

> 타입 종류
```
Feat : 새로운 기능 추가
Fix : 버그 수정
Refactor : 코드 리팩토링
Style : 코드 변경이 없는 경우 - 세미콜론 누락, 코드 포맷팅
Chore : 잡일 예를 들어서 파일 구조 변경 및, 삭제, 이동할 때 사용한다.
Doc : readme 등 문서 작업 시에 사용한다.
```

## Issue 컨벤션
```
1. 이슈 제목 => 키워드 : 내용
   예시) Refactor : 협업하기 전 필요없는 더미 파일 삭제 및 리팩토링
```

```
2. 본인이 처리할 업무를 체크리스트로 작성
3. 오른쪽에 있는 assignee, label, project 꼭 등록할 것 !!!!
```

## Branch 컨벤션
```[본인이름]/[Feat | Fix | Refactor | Style | Chore | Doc]#[이슈번호]```

```
기능추가 : juyeoeng/Feat#2
버그수정 : kingyong/Fix#14
리팩토링 : kingyong/Refactor#5
코드 포맷팅 : kingyong/Style#7
잡일 : kingyong/Chore#4
문서 : kingyong/Doc#6
```

## Pull Request 컨벤션
```
1. PR 제목 => [#이슈번호] 키워드 : 내용 
   예시) [#1] Refactor : 협업하기 전 필요없는 더미 파일 삭제 및 리팩토링
```

```
2. PR의 목적을 한 문장으로 요약
3. 피드백 받기를 원하는 부분이 있다면 명시
4. 오른쪽에 있는 reviewers, assignee, label, project 꼭 등록할 것 !!!!
5. create pull request 누르기 전에 draft로 바꾸고 누를 것!
```