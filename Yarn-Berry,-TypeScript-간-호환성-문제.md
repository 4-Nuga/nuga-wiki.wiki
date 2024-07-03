# ⚠️ 이슈

- 기어이 트러블슈팅을 정리 못 하고, npm으로 돌아가는 건 줄 알았다.
- yarn berry가 설치된 프로젝트에서 vscode를 실행시키면 **어쩌다** 이런 에러 메시지를 출력한다.(매번 그런 거라면 이유라도 찾기 쉽겠지만, 어느 순간 됐다가 안 됐다가 하는 경우가 발생하기도 한다.)
    
    ![y1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/a1716894-6f8f-4fdb-b0e8-81805588f144)

    
- 그리고 IntelliSense 상태가 동작 중이라면서 IntelliSense가 무한 로딩 상태가 된다. → 결과적으로 tsconfig.json 파일을 잡지 못한다.
    
    ![y2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/6edac4e3-8e7d-49b3-9e29-74e3193666a8)

   
---

# 💡해결

## 실패 방법

- yarn 버전을 바꿔보기
- vscode 캐시 삭제
- vscode 전부 삭제 및 재설치
- vscode 확장 프로그램이 문제일 수 있다고 해서 하나하나 껐다 켜 보기
- yarn 캐시 삭제
- eslint가 문제는 아닌가 싶어서 eslint 버전 변경
- eslint 7 이후의 버전에서 eslint 설정 파일은 .eslintrc.json이 아니라 eslint.config.js 라고 해서 eslint.config.js로 마이그레이션 시도
- eslintcache 파일 제거
- @types/react 재설치
- 각종 typescript 관련 확장 프로그램 설치
- zero-install 때문에 의존성 데이터가 남아있어서 버전 호환이 안 되는 문제인가 싶어서 pnp 파일 삭제 후 재 install
- npm으로 돌아갈까 고민하던 중에..

## 해결 방법

- yarn berry(2버전 이상)에서 typescript 5 이상의 버전을 **인식하지 못하는 경우**가 생긴단다.(항상이 아니라, 진짜 그런 **경우**가 발생한단다.)
- typescript 5 버전 이하에서 최신인 4.9.5 버전을 설치했고, 제대로 돌아간다.
- 다만 주의할 점은, tsconfig.json 파일의 `"moduleResolution": "bundler",` 부분에서 에러를 출력한다.
    - typescript 5 버전에서 다시 설정 가능하도록 수정된 내용인 것 같다.
    - 4.8 버전에서 삭제됐던 기록이 있어서 4.9 버전에서도 사용이 불가하다.
    - 해당 내용은 `bundler` → `node` 로 해결할 수 있다.
- 추가로, 이 한 줄을 추가하면 **파일명의 대소문자를 일관되게 유지하도록 강제**한다.
    - import문에서 "MyFile.ts"로 불러오는데 실제 파일명이 "myfile.ts"라면 오류가 발생

```json
"compilerOptions": {
  ...,
  "forceConsistentCasingInFileNames": true
},
```

- 물론 추가하지 않더라도 허스키 동작 과정에서 자동으로 추가된다.