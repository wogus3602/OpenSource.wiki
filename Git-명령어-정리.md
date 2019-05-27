### 제목

* git 설치여부 확인 : `git --version`
* git 설치 : `apt-get install git`
* git사용자 설정 : `git config --global user.name "사용자이름"`
                  `git config --global user.email "사용자이메일주소"`
* 명령어 쉽게 읽기: `git config --global color.ui auto`
* 설정한 옵션들 모두 확인: `git config --list`
* 사용자 이름확인 : `git config user.name`
* github에 있는 project를 clone하는법: `git clone 깃헙주소 새로운이름`
* 디렉토리를 git저장소로 만드는법 : `git init`
* 원격저장소와 연결 : `git remote add 저장소별칭 github주소 `
* disrectory내용을 push하는법: `git push origin --all`
-----------------------------------------------------------------

### 제목
* 현재 project의 브랜치들을 보여줌 : `git branch `
* 새로운 branch 생성과 동시에 작업 branch로 변경하기: `git checkout -b branch_name`
* branch 삭제하기 : `git branch -d branch_name`
* 방금 전 사용하던 branch로 돌아가기 : `git checkout-`
* 현재 저장소의 파일 상태를 출력함 : `git status`
* 변경된 파일을 저장소에 제출함 :` git commit`
* stage영역에 파일 추가  : `git add filename`
* 한 줄 commit 메시지 기록하는 방법: `git commit -m “messages”`
* tracked 상태의 파일 제거 : `git rm filename `


