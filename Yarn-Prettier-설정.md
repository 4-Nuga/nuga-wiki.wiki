# ⚠️ 이슈

![t1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/20e01b4c-22a4-4f06-93d8-516b4a3d10f5)

![t2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/3cbbc3f0-895e-4ce7-9fc6-1d75883674dd)

- yarn으로 next project 생성하고, ESLint, Prettier 설정하는 과정에서 prettier 모듈을 찾지 못하는 에러 발생

---

# 💡해결

- Yarn 2(Berry)의 Plug’n’Play(PnP)를 사용하면서 모듈을 찾지 못한다는 에러가 발생하는 문제는, PnP 환경에서 VS Code(또는 다른 에디터)와 해당 모듈 간의 호환성 문제 때문일 가능성이 높다.
- PnP는 node_modules 폴더를 생성하지 않고 대신 프로젝트의 종속성을 직접적으로 관리하기 때문에, 기존의 방식으로 모듈을 찾는 에디터가 패키지를 올바르게 인식하지 못하는 문제 발생

```bash
yarn dlx @yarnpkg/sdks vscode
```

- vscode를 한 번 껐다 다시 켜면
    - .vscode 폴더 settings.json 에 아래와 같은 한 줄이 추가되고, 에러가 사라진다.
   
    
     ![t3](https://github.com/4-Nuga/nuga-wiki/assets/122415662/04ea0edd-3dd0-4424-847d-5968cf23a4bd)

- `yarn dlx @yarnpkg/sdks vscode` 명령어는 Yarn 2 (Berry)의 Plug'n'Play (PnP) 기능을 사용하는 환경에서 Visual Studio Code (VS Code) 에디터를 위한 개발 도구(SDKs)를 자동으로 설치하고 구성하는 데 사용
- yarn 2 이상의 버전을 사용하는 프로젝트에서 vs code 에디터가 pnp 방식의 종속성 관리와 호환되도록 필요한 설정과 도구들을 자동으로 설치하고 구성해주는 간편한 방법으로, 이렇게 해야 Yarn PnP 프로젝트에서도 에디터의 기능을 원활하게 사용할 수 있다.