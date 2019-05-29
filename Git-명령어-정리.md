### git 설치 및 설정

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
* 원격저장소 이름 변경 : `git remote rename 원래이름 변경할이름`
* 원격저장소 삭제 : `git remote remove 삭제할이름`
-----------------------------------------------------------------

### Branch 명령어
* 현재 project의 브랜치들을 보여줌 : `git branch `
* 새로운 branch 생성과 동시에 작업 branch로 변경하기: `git checkout -b branch_name`
* branch 삭제하기 : `git branch -d branch_name`
* 방금 전 사용하던 branch로 돌아가기 : `git checkout-`
* 현재 저장소의 파일 상태를 출력함 : `git status`
* 변경된 파일을 저장소에 제출함 :` git commit`
* stage영역에 파일 추가  : `git add filename`
* 한 줄 commit 메시지 기록하는 방법: `git commit -m “messages”`
* tracked 상태의 파일 제거 : `git rm filename `
* staging area에서만 제거하기 : `git rm --cached filename`
* staging area 생략하기 : `git commit -a -m "message"` 

### Diff 명령어

* 어떤 내용이 변경되었는지 알려줌 : `git diff`
* staged상태인 파일의 변경부분 확인 : `git diff --staged`
* 뭉쳐 있는 공백을 하나로 취급해줌 : `git diff -b`
* `git difftool --tool-help` 
* diff도구 설정하기 : `git config --global merge.tool XXXX`
* 설정된 diff도구 확인 : `git config --list`
* tool을 사용하고 싶을때 : `git difftool --tool=XXXX`
* 편집기에 diff메세지가 추가됨 : `git commit -v`

### log 명령어 

* 저장소의 커밋 history를 시간 순으로 보여줌 : `git log` 
* 특정 directory 혹은 파일의 log를 보는방법 : `git log filename`
* 어떤파일이 수정되고 얼마나 많은 파일이 변경되었는지 : `git log --stat`
* 해당 repository에서 진행된 작업 로그를 확인 : `git reflog`
* git reflog 명령어보다 조금 더 자세한 결과를 출력해 줌 : `git log -g`
* 커밋 제목 행만 출력하는 명령 : `git log --online` 
* 각 커밋을 사용자별로 묶어서 확인하는 명령 : `git shortlog`
* `-p` 각 커밋에 적용된 patch(diff 내용)를 보여줌
* `--stat` : 각 커밋에서 수정된 파일의 통계 정보를 보여줌
* `--word-diff` : diff 명령의 실행 결과를 단어 단위로 보여줌
* `--shortstat` : --stat 명령의 결과 중에서 수정한 파일, 추가된 라인, 삭제된 라인만 보여줌
* `--name-only` : 커밋 정보 중에서 수정된 파일의 목록만 보여줌
* `--name-status` : 수정된 파일의 목록을 보여줄 뿐만 아니라 파일을 추가한 것인지, 수정한 것인지, 삭제한 것인지도 보여줌
* `--abbrev-commit` : 40자짜리 SHA-1 체크섬을 전부 보여주는 것이 아니라 처음 몇 자만 보여줌
* `--relative-date` : 정확한 시간을 보여주는 것이 아니라 "2주 전"처럼 상대적인 형식으로 보여줌
* `--graph` : 브랜치와 merge 히스토리 정보까지 아스키 그래프로 보여줌
* `--pretty` : 지정한 형식으로 보여줌
* `-n` : 최근 n개의 커밋만 조회함
* `--since,--after` : 명시한 날짜 이후의 커밋만 검색함
* `--until,--before` : 명시한 날짜 이전의 커밋만 조회함
* `--author` : 입력한 저자의 커밋만 보여줌
* `--committer` : 입력한 커미터의 커밋만 보여줌
* `--grep` : 커밋 메시지 안의 텍스트를 검색함
* `-S` : 커밋 변경(추가/삭제) 내용 안의 텍스트를 검색함
* 즉, 코드에서 추가되거나 제거된 내용 중에 특정 텍스트가 포함되어 있는지를 검색함
* 존재하고 있는 파일을 수정한 후,혹은 ADD명령 후,다시 예전내용으로 되돌리는 명령 : `git checkout HEAD -- filename`

### git push
* `git push origin --all`
* --all: origin 저장소에 로컬의 모든 브랜치를 푸시함
* `git push origin master`
* `git push origin local_branch_name`
* `git push origin local_branch_name:remote_new_Bname`
* `git push origin --delete branch_name`

### git pull
* `git pull remote_저장소별칭 local_branch_name`  
* origin 저장소에서 변경사항을 가져와 현재 branch에 합침 : `git pull`
* 원격 저장소에서 변경사항을 가져와 현재 branch에 합침 : `git pull remote_저장소별칭`
* 추적 branch 확인하는 명령 : `git branch -vv`
* Remote branch를 tracking branch로 만듦 :
`git checkout --track remote_저장소별칭/branch_name`
* 이미 로컬에 존재하는 branch가 remote의 특정 branch를 추적하게 하는 명령:
`< git branch .u remote_저장소별칭/branch_name > 명령 실행`
* 해당 remote 저장소에 있는 branch나 tag 등 모든 레퍼런스 조회 가능:
`git ls-remote remote_repository_name `

### Tag
* 일반적으로 release할 때 사용.
* 이미 만들어진 태그가 있는지 확인함 : `git tag`
`git tag –a v1.4 –m "my version 1.4"` 
* -m 옵션: 태그 저장 시, 메시지를 함께 저장할 수 있음
* tag정보와 commit 정보를 모두 확인할 수 있음 : `git show tag_version `
