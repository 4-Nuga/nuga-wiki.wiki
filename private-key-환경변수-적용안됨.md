# ⚠️ 이슈

config-server의 yml 파일에서 git.private-key 속성값을 하드로 넣으면 되는데, 환경변수로 바꾸면 **안된다??**

**기존에 잘 돌아갔던 상황은**

```yaml
git:
  private-key: |
    -----BEGIN EC PRIVATE KEY-----
    MH중략==
    -----END EC PRIVATE KEY-----
```

‘|’를 써주고, 그 뒤에 비대칭키 중 private키를 전체 복사해서 붙여넣기 한 상태.

이렇게 실행시키면 잘 된다.

여기서 환경변수를 적용시켜보자.

환경변수 키를 `CONFIG_PRIVATE_KEY` 로 하고, 값은

아래와 같이 private 키를 한줄로 만들어서 넣어줬다.

```yaml
-----BEGIN EC PRIVATE KEY-----MHc중략==-----END EC PRIVATE KEY-----
```

그리고 yml에는 아래와 같이 교체

```yaml
private-key: ${CONFIG_PRIVATE_KEY}
```

**결과는,**

![p1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/d14807e4-2bcb-439f-bc96-38cc127c3cb0)

git.private-key 가 유효하지 않다..?

---

# 💡해결

**할 수 있는 모든 방법을 try**

1. ‘|’ 이게 없어서 안되는게 아닐까?
    
    ‘|’이걸 붙여서 해줘봤다.
    
    ```yaml
    |-----BEGIN EC PRIVATE KEY-----MHc중략Q==-----END EC PRIVATE KEY-----
    ```
    
    **결과 : 안됨**
    
2. 개행을 넣어줘야 하나?
    
    개행문자를 넣어보자.
    
    ```yaml
    |\n-----BEGIN EC PRIVATE KEY-----\nMHc중략Q==\n-----END EC PRIVATE KEY-----
    ```
    
    **결과 : 안됨**
    
3. 개행을 넣었으니까 ‘|’는 필요없나?
    
    ‘|’를 지워보자
    
    ```yaml
    -----BEGIN EC PRIVATE KEY-----\nMHc중략Q==\n-----END EC PRIVATE KEY-----
    ```
    
    이거 그냥 쌍따옴표 붙여서 하드로 박아도 되는데, 환경변수에 넣으면 안됨..왠대.
    
    **결과 : 안됨**
    
4. ‘—-begin—-’,’—-end—-’이 부분 지우고 내부에 있는 키만 넣어보았다.
    
    …
    
    **결과 : 안됨**
    
5. `${CONFIG_PRIVATE_KEY}` 양 옆에 따옴표 ‘’ 이거 붙여줬다.
    
    …
    
    **결과 : 안됨**
    
6. `${CONFIG_PRIVATE_KEY}` 양 옆에 쌍따옴표 “ ” 이거 붙여줬다.
    
    
    **결과 : 안됨**
    
7. \n → &#10;
    
    ```jsx
    -----BEGIN EC PRIVATE KEY-----&#10;MH중략jQ==&#10;-----END EC PRIVATE KEY-----
    ```
    
    **결과 : 안됨**
    
8. 키 값을 감싸주는 begin, end는 따로 빼고 키 값만 환경변수 등록  
        
    ![private_key (1)](https://github.com/4-Nuga/nuga-wiki/assets/122415662/e6bc037b-1d53-4de5-b27c-c158dc0caff1)

    ```java
    CONFIG_PRIVATE_KEY=MHcCAQ**중략**64sSOejQ==;
    ```
    
    **결과 : 해결!**