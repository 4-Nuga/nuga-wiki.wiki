https://dobi852.tistory.com/36 (참고)

1. 로컬의 원하는 곳에 `labels.json` 파일 생성한다.
    - labels.json
        
        ```json
        // labels.json
        [
          {
            "name": "⚙ Setting",
            "color": "e3dede",
            "description": "개발 환경 세팅"
          },
          {
            "name": "✨ Feature",
            "color": "a2eeef",
            "description": "기능 개발"
          },
          {
            "name": "🌏 Deploy",
            "color": "C2E0C6",
            "description": "배포 관련"
          },
          {
            "name": "🎨 Html&css",
            "color": "FEF2C0",
            "description": "마크업 & 스타일링"
          },
          {
            "name": "🐞 BugFix",
            "color": "d73a4a",
            "description": "Something isn't working"
          },
          {
            "name": "💻 CrossBrowsing",
            "color": "C5DEF5",
            "description": "브라우저 호환성"
          },
          {
            "name": "📃 Docs",
            "color": "1D76DB",
            "description": "문서 작성 및 수정 (README.md 등)"
          },
          {
            "name": "📬 API",
            "color": "D4C5F9",
            "description": "서버 API 통신"
          },
          {
            "name": "🔨 Refactor",
            "color": "f29a4e",
            "description": "코드 리팩토링"
          },
          {
            "name": "🙋‍♂️ Question",
            "color": "9ED447",
            "description": "Further information is requested"
          },
          {
            "name": "🥰 Accessibility",
            "color": "facfcf",
            "description": "웹접근성 관련"
          },
          {
            "name": "✅ Test",
            "color": "ccffc4",
            "description": "test 관련(storybook, jest...)"
          }
        ]
        
        ```
        
2. Github Access-token을 발급한다.
    
    계정 로그인 > Settings > Developer Settings > Personal access tokens > 토큰 발급
    
    토큰 발급시 scope는 repo를 체크해준다.
    
    토큰 값은 ghp로 시작, 따로 복사해두기
    

```bash
npx github-label-sync --access-token {토큰 값} --labels ./labels.json { 사용자 계정 이름/저장소 이름 }
```

1. labels.json이 위치한 루트 폴더에서 다음 명령어 실행하기
    - 토큰 값에 발급받은 토큰 값을 넣는다.
    - github 계정 이름과 labels 변경을 원하는 레포지토리 이름을 작성한다.
    - organization의 경우 계정 이름 대신 organization name을 작성한다.