# ⚠️ 이슈

![n1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/01c3e4f2-e573-4c97-b8e9-03174372f193)

- 환경변수에 NEXTAUTH_URL과 NO_SECRET이 없으면 다음과 같은 warning을 띄우는데, 로컬 환경에서는 아무 에러 없이 빌드도 되고 별 문제가 없다.
- 그런데?

![n2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/2f52c0f5-2e40-430c-a7bf-526c1a28fb1f)

- 정작 버셀 배포를 진행해 보면 로그인 페이지에 접근했을 때 다음과 같은 에러를 띄운다.

---

# 💡해결

- 아래의 환경변수를 배포 서버에 따로 설정해주면 된다.

```
NEXTAUTH_URL=Next Auth 배포 서버 url
NEXTAUTH_SECRET=시크릿 키
```