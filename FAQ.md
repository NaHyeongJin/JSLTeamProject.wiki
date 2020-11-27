## 프로젝트 시작
1. 워크스페이스 들어가기
2. JSLTeamProject 복사 및 바탕화면으로 옮기기
3. 이클립스에서 Project 삭제
4. File >> new 다이나믹 웹 프로젝트 >> JSLTeamProject
5. 새로 생긴 폴더에 `.classpath`, `.project` 파일 두 개 제외 숨겨진 `.git` 폴더까지 전부 복붙


## 브랜치 관리
1. 항상 main에서 새로 branch를 까서 그 브랜치에서 작업 후 main으로 다시 merge 할 것
2. 브랜치 명 = <이름>/<할 일> (ex. NaHyeongJin/MakingBoard)

## 브랜치 사용법
### 브랜치 생성법
1. 터미널 키고 프로젝트 루트 폴더로 이동
2. `git checkout main`: 메인 브랜치로 이동
3. `git pull`: 서버 파일 받아오기
4. `git checkout -B NaHyeongJin/MakingBoard`: 내가 작업할 브랜치 생성
<작업 후>
### 작업 내용 업로드
5. `git status`: 현재 작업 상황 확인
6. `git add .` 또는 `git add <특정 파일들>`: 작업한 모든 파일 (또는 특정 파일) 스테이징
7. `git status`: 스테이징 상태 확인
8. `git commit -m "내가 작업한 내용"`
9. `git push`: 서버 업로드