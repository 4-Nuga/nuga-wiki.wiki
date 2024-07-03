📢 **msa아키텍처에서는 각 서비스들의 구성 정보를 관리하는 곳을 따로 둔다.**

- config 외부저장소(git 레파지토리)를 만들어서, yml 파일들을 모아둔다고 생각하면 된다.
- 그리고 해당 레파지토리의 yml 파일들을 관리하는 config server를 둔다. 해당 서버를 config 외부저장소와 연동시켜두면, 그 곳에 있는 yml들과 마이크로서비스들을 이어준다.

결론 : **1. 먼저 config를 저장할 외부저장소를 생성**하고, **2. config-server를 만들어서 해당 레파지토리와 연동**시켜주면 됨.

### 실제로 해보자

1. config 외부저장소 생성
    1. goods-goods-duck-config 라는 이름으로 레파지토리를 생성. 당연히 private으로.
    2. 해당 레파지토리에 앞으로 모든 애플리케이션의 구성정보를 기록한다. 즉, 이전까지 각각의 애플리케이션(프로젝트)에서 자체 yml 파일에 모든 구성정보를 기록하고 관리했다면, 앞으로는 이 레파지토리에 여러 서비스들의 yml 파일들을 모아두겠다는 것.
        1. 즉, 각각의 마이크로 서비스들의 yml에는 [spring.application.name](http://spring.application.name/) 과 spring.application.profile 속성만 명시한다.(이 값으로 config-server가 해당 서비스의 구성 정보를 찾는 것.)
        2. name 속성 이외의 구성 정보(ex. db 연결 정보, port 번호 등)은 config 레파지토리에 있는 두는 파일에 저장할 것이다. 이 때, 파일 네이밍 규칙을 잘 따라줘야, config-server가 잘 찾을 수 있다. `{애플리케이션 name}-{profile}.yml` 으로 생성해준다. 예를 들면, `first-service-dev.yml` 이런 식.
2. config server를 생성
    
    ![config](https://github.com/4-Nuga/nuga-wiki/assets/122415662/4fdcdc17-671c-42bb-8ac2-aa1ee78134d3)
    
    위와 같이 설정 후 프로젝트를 생성해주었다.
    
    - 프로젝트 메인 application에 가서 @EnableConfigServer 어노테이션 붙여주기
    - yml 파일에는 아래와 같이 설정해주었다.
        
        ```bash
        spring:
          application:
            name: config-server
          cloud:
        	  config:
        	    server:
        	      git:
        	        # 설정파일이 있는 깃 주소
        	        uri: https://github.com/Spharos-Nu/goods-goods-duck-config.git
        	        # 깃 주소의 브랜치 이름
        	        default-label: main
        
        server:
          # 레퍼런스에서 8888이 기본이라고 해서..
          port: 8888
        ```
        

**→ 이렇게 하면, config-server는 git 속성을 읽어, 해당 git 레파지토리에 접근할 수 있겠지? Nope.**

### 레파지토리를 private 설정을 해두었기 때문에, 추가 설정이 필요하다.


📃 사실 단순히 Private 설정한거를 뚫으려면 username이랑 password인가?명시만 해주면 됨. 근데 그걸로 보안이 되는게 아니라서 ssh 보안 설정을 해둬야한다



- 1단계 : 비대칭 키 생성해주기
    1. **bash를 켜서, `ssh-keygen -m PEM -t ecdsa -b 256` 명령어를 실행하면, ~/.ssh 위치에 키가 생성된다.**
        - 보안을 위해 rsa 방식 대신 ecdsa 사용해야함. 레퍼런스 찾다보면 rsa 방식을 사용하는 경우도 있는데, 에러날 수 있다고 함.
    2. **생성된 키 중 public 키를 복사**한다. 두 가지 방법 있음.
        - bash에서 파일 내용을 출력해주는 cat 명령어를 써서 복사를 하던가 (`cat ~/.ssh/id_ecdsa.pub` 명령어 실행시키면 파일 내용 즉, key값을 출력해준다.)
        - 키가 생성된 위치(`사용자` → `user이름` → `.ssh`)로 가서 직접 메모장으로 열어서 복사를 하면 됨. (참고로 2개가 나올텐데, 파일 형식이 publisher document 인 애가 public)
- 2단계 : 레파지토리에 key 등록
    1. github 접속 → config 레파지토리(ex. goods-goods-duck-config 레파지토리) → settings → deploy keys → add deploy key 로 가서 **방금 생성한 key 등록**
        - key 타이틀은 그냥 아무거나 해도 될거같아서 ecdsa-key라고 하고, 내용에 아까 복사해온 값을 그대로 넣어줬다.
- 3단계 : config-server로 가서 yml 파일의 git 속성에 uri를 ssh주소로 바꾸고, 몇가지 속성 추가하기.
    
    ```powershell
    spring:
      application:
        name: config-server
      cloud:
        config:
    	    server:
    	      git:
    	        # 설정파일이 있는 깃 주소(레파지토리의 ssh주소로 변경)
    	        uri: git@github.com:Spharos-Nu/goods-goods-duck-config.git
    	        # 깃 주소의 브랜치 이름
    	        default-label: main
    	        # private-key 옵션을 사용해서 접근하겠다는 의미
    	        ignore-local-ssh-settings: true
    	        # ecdsa 개인키
    	        private-key: |
    		        ${여기에 비대칭키 개인키(private key)를 그대로 넣어줌. 위에 적은 '|'도 꼭 같이 써줘야함}
    	        # host-key 체크 여부
    	        strictHostKeyChecking: false
    	        # github의 host-key = public key(strictHostKeyChecking 옵션을 true로 할 경우에만 필수적)
    	        host-key: ${HOST_KEY}
    	        # host-key 알고리즘
    	        host-key-algorithm: ecdsa-sha2-nistp256
    
    server:
      port: 8888
    ```
    
    - **환경변수 중 private key**
        
        ```powershell
        -----BEGIN EC PRIVATE KEY-----
        private key
        -----END EC PRIVATE KEY-----
        ```
        
        하드로 넣어줄때 가장 맨 앞에 ‘|’이걸 붙여줘야, 긴 문자열을 하나의 string 값으로 인식할 수 있음. 안그러면 에러난다.
        
    - **환경변수 중 host key**
        - 만약, strictHostKeyChecking 옵션을 true로 해서 보안을 강화하고 싶다면, 깃허브 ssh 개인키, 즉, 호스트키가 필요하다고 한다.
        - 지금은 편의상 false로 해놔서 필요없는데, 나중에는 true로 바꿀 것 같아서 써두었다.
        - hostKey가 뭔데…? bash에서 `ssh-keyscan -t ecdsa [github.com](http://github.com/)` 명령어를 실행시켜서 가져오면 됨.
        
        ```powershell
        # github.com:22 SSH-2.0-babeld-6b2a8a7e
        github.com ecdsa-sha2-nistp256 A환경변수중략=
        
        # 아래 값만 사용하면 된다.
        A환경변수중략=
        ```
        
- 4단계 : 마지막으로 server 상태점검용으로 (yml파일에) actuator 관련 설정도 추가해주었다.
    
    ```powershell
    management:
      endpoints:
        web:
          exposure:
            include: health, refresh
        endpoint:
        health:
          show-details: always # 자세히 볼라고...
    ```
    

최종적으로 run 시켜서 error 발생 안하는지 확인!

---

### **참고로, 잘 연결되었는지 확인하는 방법**

1. config 외부저장소에 네이밍 규칙을 지켜서 yml파일을 하나 만든다.
    1. 나는 `first-service-dev.yml` 을 만들었다. 아래와 같이 대충 내용 써놓음.
        
        ```powershell
        server:
          port: 8081
        ```
        
2. http://localhost:8888/first-service/dev 로 get 요청 보냈을때, config 외부저장소에 first-service-dev.yml 에 써둔 내용이 잘 나온다면 ok.
    1. profile을 명시해두지 않은 yml 파일의 경우, (ex. first-service.yml) 엔드포인트를 /default 로 보내면 됨.(ex. [http://localhost:8888/first-service/](http://localhost:8888/first-service/dev)default)
- 최종적인 config-server의 yml 파일
    
    ```powershell
    spring:
      application:
        name: config-server
      cloud:
        config:
          server:
            git:
              uri: git@github.com:Spharos-Nu/goods-goods-duck-config.git
              default-label: main
              ignore-local-ssh-settings: true
              private-key: |
                -----BEGIN EC PRIVATE KEY-----
                privatekey
                -----END EC PRIVATE KEY-----
              strictHostKeyChecking: false
              host-key: ${HOST_KEY}
              host-key-algorithm: ecdsa-sha2-nistp256
    
    server:
      port: 8888
    
    management:
      endpoints:
        web:
          exposure:
            include: health, refresh
      endpoint:
        health:
          show-details: always
    ```
    

참고 블로그

[[Spring] Spring Cloud Config 도입하기 및 private 레포지토리 SSL로 연결 설정 및 privateKey 암호화](https://mangkyu.tistory.com/253)

제일 많이 참고한 망나니 블로그

[Spring Cloud 를 이용한 MSA #5. 설정파일 관리(config)](https://velog.io/@haerong22/Spring-Cloud-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-MSA-5.-%EC%84%A4%EC%A0%95%ED%8C%8C%EC%9D%BC-%EA%B4%80%EB%A6%ACconfig)

그 다음 참고

망나니 블로그를 보면, 구성정보가 바뀔 시 자동으로 반영되게 하는 방법이 있는데, 필요하면 다음에 참고하면 좋을 것 같다.