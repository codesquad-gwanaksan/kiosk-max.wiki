## Github Branch Protection Rule 설정
Github Branch Protection Rule이란 Github에서 어떤 브랜치를 어떤 행위에 대해서 보호하기 위한 조치입니다.

### Branch Protection Rule 추가
1. Github Repository -> Settings -> Branchs 탭으로 이동합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/8df5913f-315a-4d9e-8a4e-4d41c764295e)

2. 브랜치 이름 패턴을 작성합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/e218ddac-a22f-429b-b0b2-10f8e03df723)

위 브랜치 이름 패턴은 브랜치 이름 접두어가 "dev-be/"로 시작하는 모든 브랜치에 적용됩니다. 예를 들어 "dev-be/feature1", "dev-be/feature/menu" 등이 있습니다.

3. Protection Rule 설정

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/c1cab352-71dc-4918-bf0b-5df3667930f6)
![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/9ba72b49-d574-4b92-9bbc-577622f2c3e5)

### Require a pull request before merging
When enabled, all commits must be made to a non-protected branch and submitted via a pull request before they can be merged into a branch that matches this rule.

> 머지 전에 풀 리퀘스트를 요구합니다.
>
> 이 옵션을 활성화하면 모든 커밋들은 보호되지 않은 브랜치에서 만들어져야 하고, 이 규칙이 적용된 브랜치로 머지하기 전에 풀 리퀘스트를 통해서 제출되야 합니다.

### Require status checks to pass before merging
Choose which [status checks](https://docs.github.com/rest/commits/statuses) must pass before branches can be merged into a branch that matches this rule. When enabled, commits must first be pushed to another branch, then merged or pushed directly to a branch that matches this rule after status checks have passed.

> 머지 전에 통과하기 위해서 상태 체크를 요구합니다.
>
> 브랜치들이 이 규칙이 적용된 브랜치로 머지될 수 있기 전에 상태 체크가 통과되어야 합니다.
> 이 옵션이 활성화 될때  커밋들은 첫번째로 또다른 브랜치에 푸시됩니다. 그리고나서 상태 체크가 통과된 후에 이 규칙이 적용된 브랜치들로 머지 또는 직접 푸시됩니다.

### Require conversation resolution before merging
When enabled, all conversations on code must be resolved before a pull request can be merged into a branch that matches this rule. [Learn more](https://docs.github.com/github/administering-a-repository/defining-the-mergeability-of-pull-requests/about-protected-branches#require-conversation-resolution-before-merging).

> 머지하기 전에 컨벤션 확인을 요구합니다.
>
> 이 옵션을 활성화하면 코드에 대한 모든 컨벤션들이 풀 리퀘스트가 규칙이 적용된 브랜치에 머지되기 전에 확인되어야 합니다.

### Require signed commits
Commits pushed to matching branches must have verified signatures.

> 서명된 커밋들을 요구합니다.
>
> 커밋들이 sign 되어야 합니다. 보통 Github에 GPG Key를 등록하고 해당 Key를 가진 사람만이 커밋한 경우 Verified라고 뜨게 됩니다.

### Require linear history
Prevent merge commits from being pushed to matching branches.

> 선형 히스토리를 요구합니다.
>
> 해당되는 브랜치에서 분기를 불가능하게 만듭니다. 히스토리 추적을 쉽게하고 하나의 브랜치로 요구되게 합니다.

### Require merge queue 
Merges to matching branches must be performed via a merge queue.

> 머지 큐를 요구합니다.
>
> 해당되는 브랜치에 하는 머지들은 머지 큐를 통해서 수행되어야 합니다.

### Require deployments to succeed before merging
Choose which environments must be successfully deployed to before branches can be merged into a branch that matches this rule.

> 머지하기 전에 배포 성공이 요구됩니다.
>
> 규칙에 맞는 브랜치로 머지될 수 있기 전에 배포 성공이 되어야 합니다.

### Lock branch
Branch is read-only. Users cannot push to the branch.

> 브랜치 잠금
>
> 브랜치가 읽기 전용입니다. 사용자들은 해당 브랜치에 푸시할 수 없습니다.

### Do not allow bypassing the above settings
The above settings will apply to administrators and custom roles with the "bypass branch protections" permission.

> 위의 설정들을 우회하지 않도록 합니다.
>
> 위 설정들은 브랜치 보호 무시 권한이 있는 관리자 및 커스텀한 역할들에 적용됩니다.

### Restrict who can push to matching branches
Specify people, teams, or apps allowed to push to matching branches. Required status checks will still prevent these people, teams, and apps from merging if the checks fail.

> 브랜치들에 푸시될수 있는 사람을 제한합니다.
>
> 브랜치에 푸시할 수 있는 사람, 팀, 앱들을 지정합니다. 필수 상태 검사는 여전히 검사가 실패한 경우에도 지정된 사람, 팀, 앱들이 머지하는 것을 예방합니다.

![image](https://github.com/codesquad-gwanaksan/kiosk-max/assets/33227831/06205efe-700c-4e6e-ac99-0bb0277e17eb)

### Rules applied to everyone including administrators

> 관리자들을 포함한 모든 사람들에 적용되는 규칙들

### Allow force pushes
Permit force pushes for all users with push access.

> 강제 푸시를 허용합니다.
>
> 모든 사용자들이 강제 푸시를 허용합니다.

### Allow deletions
Allow users with push access to delete matching branches.

> 위임을 허용합니다.
>
> 규칙이 매칭된 브랜치들을 삭제하기 위한 푸시 접근을 가진 사용자들을 허용합니다.

