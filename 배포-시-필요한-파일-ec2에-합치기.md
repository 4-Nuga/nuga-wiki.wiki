# ⚠️ 이슈

- **3줄 요약**
1. notification-service 에는 certification.json 파일이 있는데, 이 파일은 깃허브에 올라가서는 안됨(.gitignore에 올라가있는 상태)
2. 하지만 배포 시, 즉 프로젝트 빌드할 때에는 필요하다.
3. 특정 위치(firebase/패키지 아래에)에 존재해야 에러가 안나는데, 현재는 젠킨스가 자동배포를 시도 할때, 해당 파일이 없어서 에러가 나는 상황..

---

# 💡해결

1. 먼저, ec2 내부 workspace에 원하는 파일(certification.json)을 복사해둠.
    - 로컬 → ec2
    
    ```bash
    scp -i [pem file] [upload file] [user id]@[ec2 public IP]:~/[transfer address]
    
    **scp -i goodsgoodsduck.pem certification.json ubuntu@3.35.70.208:~/**
    ```
    
    - 이후 원하는 곳에 복사해서 사용 또는 이동해서 사용하면 된다.
2. 자동배포 시 실행되는 shell script에서 workspace에 있는 certification.json을 프로젝트 내부로 옮기는 명령어를 작성해주었다.

*기존 shell script*

```java
SERVICE_NAME="notification-service"

cd /var/jenkins_home/workspace/$SERVICE_NAME

chmod +x ./gradlew
./gradlew clean build -x test

cd ..

docker ps -f name=$SERVICE_NAME -q | xargs --no-run-if-empty docker container stop
docker container ls -a -f name=$SERVICE_NAME -q | xargs -r docker container rm

docker-compose build $SERVICE_NAME
docker-compose push $SERVICE_NAME
docker-compose up -d

docker builder prune -f
echo "@@@@@@@@Delete Cache@@@@@@@@"
echo "Deployment of $SERVICE_NAME completed!"
```

*바꾼 shellscript*

(build 전에 cp 명령어를 사용해서 필요한 파일을 원하는 위치에 복사시킴.)

```java
SERVICE_NAME="notification-service"

/*추가해준 코드*/
mkdir /var/jenkins_home/workspace/notification-service/src/main/resources/firebase
cp /var/jenkins_home/workspace/certification.json /var/jenkins_home/workspace/notification-service/src/main/resources/firebase

--- 중략 ---

docker builder prune -f
echo "@@@@@@@@Delete Cache@@@@@@@@"
echo "Deployment of $SERVICE_NAME completed!"
```

잘 돌아감을 확인하면 끝~~~