> Yarn Berry에서 의존성을 버전 관리에 포함하는 것을 **Zero-Install**이라고 합니다.
> 

# zero-install 작동방식

- yarn-berry는 PnP(Plug’n’Play)에 의해 압축되어진 프로젝트를 사용한다.
- yarn의 설정 파일(`.yarnrc.yml`)을 확인하여 캐시 디렉토리가 어디로 설정되었는지 확인할 수 있다.
- Yarn Berry는 `.pnp.js` 또는 `.pnp.cjs` 파일을 생성하여, 어떤 패키지가 어디에 위치하는지 기록한다.
- Yarn Berry의 Zero-Install 기능은 `.yarn/cache`에 저장된 패키지를 프로젝트와 함께 버전 관리 시스템에 포함시킨다.

## 장점

- 새로 저장소를 복제하거나 브랜치를 바꾸었다고 해서 yarn install을 실행하지 않아도 된다.
- CI에서 의존성 설치하는 시간을 크게 절약할 수 있습니다.

### 참고

[[https://lasbe.tistory.com/191#📒_zero-install_작동방식](https://lasbe.tistory.com/191#%F0%9F%93%92_zero-install_%EC%9E%91%EB%8F%99%EB%B0%A9%EC%8B%9D)](https://lasbe.tistory.com/191#%F0%9F%93%92_zero-install_%EC%9E%91%EB%8F%99%EB%B0%A9%EC%8B%9D)

https://helloinyong.tistory.com/341

https://toss.tech/article/node-modules-and-yarn-berry