## Auth.js

- 2024년 4월 23일을 기준으로, 현재의 라이브러리는 v5 버전이 개발 중이고, 라이브러리의 이름도 Auth.js로 바꼈지만, Beta 버전으로 테스트가 진행 중이다. 그래서 안 씀

## NextAuth.js

### (1) 설치 방법

```bash
yarn add next-auth
```

### (2) 기본 세팅

- app 디렉토리 안에 api/auth 폴더 안에 `[...nextauth].ts` 파일을 만드는 것이 가장 기본적인 안내이지만, `[...nextauth]` 폴더를 만들고 그 안에 구성요소가 되는 파일들을 따로 만드는 것도 가능하다. `option.ts`에서 Next-Auth 라이브러리의 동작 로직을 선언하고, `route.ts`에서 라우트 핸들러를 선언해서 사용할 수 있다.
- 추가로 아래와 같이 `next-auth.d.ts` 파일을 통해서, 기본적인 User, Session 등의 형태를 변형해서 사용할 수도 있다.

![setting](https://github.com/4-Nuga/nuga-wiki/assets/122415662/d2575ce5-f8e0-49cb-ab01-80a56efdd6c8)


### (3) options.ts

- 커스텀 로그인

```tsx
import { NextAuthOptions } from 'next-auth'
import CredentialsProvider from 'next-auth/providers/credentials'

export const options: NextAuthOptions = {
  providers: [
    CredentialsProvider({
      // Credentials 로그인을 사용하면 NextAuth에서 기본적으로 제공하는 credential 로그인 폼을 사용할 수 있다.
      name: 'Credentials',
      // credentials 안에 필요한 정보를 전부 담으면 된다.
      // 기본적으로 username: { label: "Username", type: "text", placeholder: "jsmith" } 등의 형식으로 사용되지만 필수값은 type 하나만 있어도 동작하도록 되어 있다.
      credentials: {
        accountId: { type: 'text' },
        password: { type: 'password' },
      },

      async authorize(credentials) {
        const res = await fetch(
          // API 통신 로그인 로직
          // fetch 함수의 body에는 JSON.stringify(credentials) 의 형식으로만 담아도 충분하다.
        )

        if (res.ok) {
          const user = await res.json()
          return user
        }

        return null
      },
    }),
  ],
  pages: {
    signIn: '/login',
  },
}
```

- 소셜 로그인
    - 카카오 디벨로퍼에서 발급하는 앱의 클라이언트 Id, 클라이언트 Secret만을 활용하면 카카오에서 인증을 대신하고, 인증이 완료된 카카오 회원의 정보를 받아올 수 있다.
    
    ```tsx
    import { NextAuthOptions } from 'next-auth'
    import KakaoProvider from 'next-auth/providers/kakao'
    
    export const options: NextAuthOptions = {
      providers: [
        KakaoProvider({
          // 물론 인증과 관련된 필요한 변수는 환경변수 처리하는 것이 안전하다.
          clientId: process.env.KAKAO_CLIENT_ID!,
          clientSecret: process.env.KAKAO_CLIENT_SECRET!,
        }),
      ]
    }
    ```
    
    - 해당 정보만으로는 사용자 인증이 완벽하게 완료되었다고 할 수는 없고, jwt Token과 같은 사용자 인증정보를 따로 받아오는 추가적인 로직이 필요하다. Next.js를 풀스택 프레임워크로 활용하고 있다면 Next 내부에서 jwt 토큰을 발급받고 저장하는 로직을 사용할 수 있겠지만, 그렇지 않은 경우에는 백엔드와의 통신을 통해서 인증정보를 추가적으로 받아와야 한다.

### (4) callbacks 함수

- provider에서 선언한 로그인이 끝난 이후, 토큰을 저장한다든지, 세션 정보를 저장한다든지 하는 추가적인 함수들은 callbacks 내부에 선언해서 사용할 수 있다.

```tsx
callbacks: {
  async signIn({ user, profile }) {
    if (profile) {
      // 소셜 로그인이 진행되어 가지고 온 인증 정보가 우리 회원 db에 저장된 회원인지를 확인
      // 소셜 로그인은 비밀번호가 없기 때문에 일반적인 credential 로그인과는 차별점이 있다.
      const res = await fetch(
	      // 인증정보를 통해 토큰 발급 API
      )

      if (res.status === 404) {
        // 회원 정보가 없다면 회원가입 페이지로 리다이렉트
      }
      if (res.status === 200) {
        // 회원 정보가 있다면 토큰 발급
      }
      return false
    }

    return true
  },
  async jwt({ token, user }) {
    return { ...token, ...user }
  },
  async session({ session, token }) {
    session.user.accessToken = token.accessToken
    session.user.refreshToken = token.accessToken
    return { ...session, ...token }
  },
},
```

- 위의 코드만 살펴봤을 때, 소셜로그인을 진행하면 카카오에서 주는 인증정보를 받아서 해당 인증정보로 Jwt 토큰을 발급받는 정상적인 코드인 것처럼 보인다.
- 하지만 이 상태의 코드로는 **credential 로그인을 진행한 유저의 입장에서 본다면 로그인에 필요한 함수를 총 2번 거치는 불필요한 과정이 반복**되는 셈이다.
- 이 문제를 해결하기 위해 kakao에서 넘어오는 인증정보(소셜로그인 하게 되면 반드시 넘어오는 정보인지는 다른 소셜 로그인 response 데이터를 확인해봐야 한다.) 에서만 확인할 수 있는 profile이라는 데이터를 활용해서 profile이라는 데이터가 있을 경우에만 토큰을 받아오는 로직을 실행시키도록 함으로써 에러 방지
- 같은 로직을 다시 구현하게 된다면 provider 부분에서는 로그인 시 입력된 정보를 갖고 db를 조회하는 역할만 하고, 토큰을 발급받는 로직을 callbacks에서 일원화하는 방향으로 프로젝트를 진행하는 것도 생각해 볼 것.
- 아마 실제로 Next를 풀스택으로 활용해서 jwt 발급 로직을 Next에서 구현하게 된다면 Next를 활용해서 JWT 로직 역시 구현이 가능하겠지?

### (5) pages

- NextAuth는 로그인, 로그아웃, 이메일 인증과 에러 등을 처리할 수 있는 간단한 인증 페이지를 제공한다. pages 옵션을 통해서 이 부분을 커스텀할 수 있다.
- 만들어진 페이지의 pathname을 다음과 같이 묶어서 선언해 놓기만 하면 커스텀된 페이지를 사용할 수 있다.

```tsx
pages: {
  signIn: '/login',
  error: '/auth_error',
},
```

### (6) route.ts

```tsx
import NextAuth from 'next-auth'
import { options } from './options'

const handler = NextAuth(options)

export { handler as GET, handler as POST }
```

- 이 정도로만 정리해두면 되고, 많은 레퍼런스 블로그에서는 굳이 options.ts와 route.ts 파일을 따로 만들지 않고 route.ts 파일 안에 options.ts 내부 로직을 함께 선언해서 사용하고 있기도 하다.

## 프로젝트 내부에서 호출

- 서버 측에서 유저 정보 호출이 필요한 경우에는 아래와 같이 getServerSession 함수를 사용한다. 이렇게 하면 서버 측에 저장된 세션의 정보를 받아올 수 있다.

```tsx
export default async function Page() {
  const session = await getServerSession()

  if (session) {
    return redirect('/')
  }

  return (
    <>페이지</>
  )
}
```

- 반면 클라이언트 측에서도 유저 정보 호출이 필요할 수 있다.

```tsx
const { data: session, status } = useSession()

const handleLike = async () => {
  setLike(!like)

  if (like) {
    await fetch(
      // 좋아요 추가 API
    )
  }
  if (!like) {
    await fetch(
      // 좋아요 삭제 API
    )
  }
}

useEffect(() => {
  const fetchData = async () => {
    // 현재 유저의 상태가 인증된 경우에만 동작하도록 하기 위해서는 다음의 조건문이 필요하다.
    if (status === 'authenticated') {
      // 유저가 해당 상품을 좋아요했는지 아닌지를 받아오는 API
      if (res.ok) {
        setLike(true)
      }
    }
  }

  fetchData()
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, [status])
```

- 다만, useSession 훅을 사용하기 위해서는 추가적인 절차가 필요한데, `SessionProvider` 를 애플리케이션의 최상위 컴포넌트에 감싸주는 방식으로 사용한다. `SessionProvider`를 사용하게 되면 전체 애플리케이션에서 세션 상태를 관리하고 접근할 수 있는 컨텍스트를 제공해주고, 컨텍스트 내부에서 현재 세션 상태를 조회하거나, 사용자가 인증되었는지 여부 등을 확인하는 작업을 수행할 수 있다.
- `SessionProvider`를 불러와서 최상위 컴포넌트에 바로 감싸줄 수도 있지만, AuthProvider.tsx 파일을 따로 만들고, 만들어진 파일을 최상위 컴포넌트에 감쌌다. 딱히 필요한 설정은 아니었지만 이렇게 했을 경우에는 다음과 같은 이점이 있다.
    - 비슷한 인증 요구사항을 가진 다른 프로젝트나 컴포넌트에서도 재사용할 수 있다. 다양한 인증 제공자를 지원하는 로직이나 토큰 갱신 등의 복합 기능들을 AuthProvider 내부에 구현해두면, 필요로 하는 모든 곳에서 쉽게 활용할 수 있다.
    - 프로젝트의 규모가 커지면 인증 절차에 추가적인 로직이 필요할 경우 커스터마이징이 용이하다.

```tsx
// components/provider/AuthProvider.tsx
'use client'

import { SessionProvider } from 'next-auth/react'

export default function AuthProvider({
  children,
}: {
  children: React.ReactNode
}) {
  return <SessionProvider>{children}</SessionProvider>
}
```

```tsx
// app/layout.tsx
return (
    <html lang="ko">
      <body className="font-Pretendard font-regular">
        <RecoilRootWrapper>
          {/* AuthProvider 로 감쌌다. */}
          <AuthProvider>
            {children}
            {modal}
            <div id="modal-root" />
          </AuthProvider>
        </RecoilRootWrapper>
      </body>
    </html>
  )
```