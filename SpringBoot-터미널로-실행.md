MSA 개발을 위해서 Eureka와 Gateway을 실행하고 있어야하는데 두 서비스는 대부분 코드 수정이없고 켜놓고만 있어야 하는 상황이 많다  이로 인해 무거운 intellij로 여러 서버를 실행 할 경우 컴퓨터의 많은 리소스를 잡아먹음

그래서 intelliJ를 켜지않고 터미널로 실행하면 intellij로 실행하는 것보다 적은 리소스로 실행이 가능하다

# ✅ Gradle로 실행방법

### 윈도우는 GitBash 이용하면 리눅스 명령어 사용가능!

**Spring Boot 프로젝트 실행**

1. 프로젝트 경로의 콘솔로 이동
2. ./gradlew bootRun

**빌드하는법**

1. 프로젝트 경로의 콘솔로 이동
2. [macOS] : **`./gradlew build`** 입력
    
    [window] : **`./gradlew.bat build`** 입력
    
3. `cd build` -> `cd libs` -> `ls` -> `gateway-0.0.1-SNAPSHOT.jar` 파일 생성 확인
4. `java -jar gateway-0.0.1-SNAPSHOT.jar` 로 자바 실행

서버 중지 : ctrl+c

백그라운드로 전환 :  ctrl+z

# 👍 리눅스 명령어 팁 (백그라운드 실행)

`java -jar gateway-0.0.1-SNAPSHOT.jar &`  : 실행할때 뒤에 & 붙이면 바로 백그라운드로 실행되며 여러 터미널을 띄우지않고 하나의 터밀널로 여러 서버를 돌릴 수 있음

- 백그라운드 실행중 종료하는 법

`ps` : 아래와같이 현재 실행중인 프로세스가 표시됨

![터미널](https://github.com/4-Nuga/nuga-wiki/assets/122415662/318abba7-6096-49e3-851b-516964bd75e7)

`kill - 9 PID` :  프로세스 종료