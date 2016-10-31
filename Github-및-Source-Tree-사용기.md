# Source Tree에서 Git Flow 사용하기


## Git Flow란?
 브랜치 관리 모델 중 하나. 항상 존재하는 main branch로 master와 develop를 두고 필요할 때 생성했다가 삭제하는 supporting branch로 feature, release, hotfix branch를둡니다.

- master: 배포된 소스가 있는 브랜치.
- develop: 다음 배포를 위한 소스가 있는 브랜치. 개발이 완료되면 master로 머지합니다.
- feature: 특정 기능 하나에 대해 develop로부터 생성하고, 개발이 완료되면 다시 develop로 머지합니다.
- release: 배포를 위한 준비를 하는 브랜치. develop에서 다음 배포를 위한 개발이 모두 완료되면 생성하고, 각종 메타데이터나 작은 버그를 수정합니다. 배포 준비가 완료되면 버전 태그를 붙여 master와 develop에 각각 머지합니다.
- hotfix: 배포된 버전에 긴급한 변경 사항이 있을 때 사용합니다. master로부터 생성하고, 긴급한 이슈가 해결되면 master와 develop에 머지합니다.

 <br> 
## Source Tree

![](http://imgur.com/1XIfCGI.jpg) <br>
초기 화면 <br>

![](http://imgur.com/Ms5HMyK.jpg) <br>
저장소 생성 창 <br>

![](http://imgur.com/Ms5HMyK.jpg) <br>
저장소 생성 후 <br> <br>


## Source Tree를 이용한 Git Flow

![](http://imgur.com/EcGPipN.jpg) <br>
"깃플로우" 버튼 클릭 <br>

![](http://imgur.com/CqOU0JD.jpg) <br>
이미 git flow 작업중이던 파일은 master까지 받아와야 git flow 적용 가능합니다. <br>

![](http://imgur.com/59q3E6m.jpg) <br>
![](http://imgur.com/Mb9zDUW.jpg) <br>
master 브랜치를 받아옵니다. <br>

![](http://imgur.com/lPX6k38.jpg) <br>
처음으로 git flow를 적용했다면 default branch를 develop으로 변경해야 합니다. <br>

![](http://imgur.com/DwArYqC.jpg) <br>
"확인"을 누르면 Git Flow가 셋팅됩니다. <br> <br>

### 새로운 기능 추가
![](http://imgur.com/vjjl3xx.jpg) <br>
상단의 "깃플로우" 클릭 후 "새 기능 시작" 버튼 클릭 <br>

![](http://imgur.com/W9HiTc2.jpg) <br>
![](http://imgur.com/hoqoX0h.jpg) <br>
새로운 feature branch를 생성합니다. <br>

![](http://imgur.com/4OK6dIH.jpg) <br>
작업 후 stage, commit. <br>

![](http://imgur.com/SO7DasX.jpg) <br>
commit한 모습. <br>

![](http://imgur.com/Oby8rTA.jpg) <br>
상단의 "push"버튼 클릭 <br> <br>

### Pull Request
![](http://imgur.com/f7qjDiV.jpg) <br>
github.com에서 프로젝트>Pull request. "New pull request" 버튼 클릭 <br>

![](http://imgur.com/G0e5Gq6.jpg) <br>
![](http://imgur.com/vmBbMCP.jpg) <br>
compare를 작업했던 브랜치로 설정하면 pull request를 만들 수 있습니다. <br>

![](http://imgur.com/s1Jb0Kb.jpg) <br>
![](http://imgur.com/1szYXUK.jpg) <br>
![](http://imgur.com/26FdwBk.jpg) <br>
코멘트를 작성해 create하면 Pull request 탭에 숫자가 1로 늘어납니다.  수정된 부분을 확인하고 코멘트를 달 수 있습니다.  <br>

![](http://imgur.com/fhM3MNx.jpg) <br>
코멘트 작성 예시 <br>

![](http://imgur.com/le0KkA4.jpg) <br>
Merge하는 시점은 팀에서 협의하여 정합니다. "Merge pull request"버튼을 누르면 merged로 상태가 바뀝니다. 단, 충돌이 생기면 해당 버튼이 비활성화 됩니다. <br>

![](http://imgur.com/ZnHEvRR.jpg) <br>
Source Tree에 반영된 모습. merge후엔 해당 브랜치를 삭제합니다. <br> <br>

### 새 release 추가
![](http://imgur.com/ZnHEvRR.jpg) <br>
![](http://imgur.com/gabxGDA.jpg) <br>
상단의 "깃플로우"를 클릭한 후 "새 릴리즈 시작"버튼을 클릭하면 릴리즈명으로 브랜치가 하나 생겨납니다. <br>

![](http://imgur.com/yw2KEv1.jpg) <br>
릴리즈 준비가 완료되었으면 상단의 "깃플로우"를 클릭한 후 "릴리즈 마무리"버튼 클릭 <br>

![](http://imgur.com/dbNa0ta.jpg) <br>
Source Tree에서 자동으로 develop과 master에 태그를 달아 merge하고 브랜치 삭제까지 완료해줍니다. <br>

![](http://imgur.com/kxlDALI.jpg) <br>
![](http://imgur.com/j8koZCi.jpg) <br>
그 후, develop과 master, 태그까지 모두 push해줍니다. <br> <br>

### 새 hotfix 추가 
![](http://imgur.com/33iMzoN.jpg) <br>
역시 상단의 "깃플로우"를 클릭한 후 "새 핫픽스 시작"버튼을 클릭합니다. <br>

![](http://imgur.com/33iMzoN.jpg) <br>
hotfix작업이 완료되었으면 상단의 "깃플로우"버튼을 클릭한 후 "핫픽스 마무리"버튼 클릭 <br>

![](http://imgur.com/YShuaFX.jpg) <br>
이 역시 Source Tree에서 자동으로 develop과 master에 merge해줍니다. 그 후, develop, master와 태그 모두 push해줍니다.<br>