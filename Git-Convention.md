# Issue

[이슈 템플릿 생성 방법](https://github.com/4-Nuga/nuga-wiki/wiki/%EC%9D%B4%EC%8A%88-%ED%85%9C%ED%94%8C%EB%A6%BF-%EC%83%9D%EC%84%B1-%EB%B0%A9%EB%B2%95)

작업 전, 작업에 대한 이슈를 생성한다.

- 이슈 내용
    
    이슈 템플릿에 맞춰 작성
    
- Assignees: 이슈 담당자, 본인 지정
- Labels: 타입에 맞는 라벨 지정 (1개 이상 선택)
    - 라벨은 다음과 같다.
        
        [label 커스텀 적용하기](https://github.com/4-Nuga/nuga-wiki/wiki/label-%EC%BB%A4%EC%8A%A4%ED%85%80-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)
        

# PR

[PR 템플릿 생성 방법](https://github.com/4-Nuga/nuga-wiki/wiki/PR-%ED%85%9C%ED%94%8C%EB%A6%BF-%EC%83%9D%EC%84%B1-%EB%B0%A9%EB%B2%95)

- **코드 리뷰**를 위해 최대한 작은 단위로 PR을 하면 좋다.
- PR 내용만 보고도 변경사항을 이해할 수 있게 명시하면 좋다.
    - 무슨 이유로 코드를 변경했는 지
    - 어떤 위험이나 장애가 발견되었는 지
    - 어떤 부분에 리뷰어가 집중하면 좋을 지
    - 관련 스크린샷
    - 테스트계획 또는 완료사항
- 고려할 게 너무 많으니 템플릿 내용(이슈 번호, 작업 내용) 정도만 적도록 하자

- PR title은 커밋들의 큰 주제를 사용한다.
- 생성한 이슈의 id를 추가해서 트래킹한다.
    
    `#` 을 입력하면 자동으로 아이디가 표시되고 연결시킬 수 있다.
    
    `Closes #{issue id}`: Closes 키워드와 함께 사용하면 이슈가 자동으로 닫힌다.
    
    - 이슈를 완료한 경우에만 사용하도록 하자

# Git Flow

- git flow 이미지
   
    <img width="500" alt="깃플로우 (1)" src="https://github.com/4-Nuga/nuga-wiki/assets/122415662/70def814-4ae6-4378-8188-045f9d10737c">


**master(main)**: 배포 가능한 상태만을 관리하는 브랜치

**develop:** 다음에 배포할 것을 개발하는 브랜치

**feature:** 기능을 개발하는 브랜치

- ex) feature/admin, feature/login

**~~release:** 곧 출시할 버전을 준비하는 브랜치~~

**hotfix:** 출시 버전에서 발생한 버그를 수정하는 브랜치
