# ⚠️ 이슈

프로젝트를 v1, v2 로 관리하려고 하는데 URI 작성에 의문이 생겼다.

gateway를 통과할때 v1, v2로 나누게 되면 레포를 계속 해서 만들어줘야 하지 않나?

→ 생각해보니 gateway에 path만 추가 해주면 문제가 해결되는 부분!

![g1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/5d0a9672-102c-4b09-bb32-02d9aee92ce4)

이렇게 추가 해줬더니 `404 에러`가 떴다

---

# 💡해결

![g2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/a08ea5c1-f016-4891-87fa-c4c8145d6108)

이렇게 `,`  로 추가해주면 해결 완료!!