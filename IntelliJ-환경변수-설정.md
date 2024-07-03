### 사용 목적

`application.yml`, `application.properties` 같은 설정 파일에 API 키, DB 관련 설정 등 민감한 정보를 별도로 관리하기 위해 사용 

Q. `.gitignore` 를 활용하지 않은 이유

A. `application.yml`, `application.properties` 같은 설정 파일 같은 경우 개발하면서 계속 수정될 가능성이 높기에 `.gitignore` 를 활용할 시 변경된 파일을 계속 팀원들에게 공유해야하는 번거로움이 생김

- 참고사이트

[[Intellij] 인텔리제이에서 환경변수 설정하는 방법](https://devlog-wjdrbs96.tistory.com/363)

- IntelliJ .yml 파일에서 환경변수 참조하기
    
    
   ![환경변수1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/a41aec62-dd81-4056-9120-f1ae4e2a61d3)

    
- application에서 참조할 수 있도록 설정 (querydsl 사용시 compile java에도 설정 필요)
    
    
   ![환경변수2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/03606f5f-b324-4fe2-927a-54d45769aaae)

    
- 환경 변수를 추가해준다
- 하나씩 추가해도 되지만 붙여넣기를 통해서 한꺼번에 넣을수도 있다
    
    ```bash
    DB_URL=jdbc:mysql://localhost:3306/{db-name};DB_USERNAME=root;
    ```
    
    
    ![환경변수3](https://github.com/4-Nuga/nuga-wiki/assets/122415662/d26aa6ec-562e-4b7e-a548-a3729cbb4975)

    
    ![환경변수4](https://github.com/4-Nuga/nuga-wiki/assets/122415662/bed7d731-43c7-4b40-b6c5-8fe655f9c874)

     
    ![환경변수5](https://github.com/4-Nuga/nuga-wiki/assets/122415662/ae288cab-ea98-4cd5-8429-07a8dfbb23ce)

    