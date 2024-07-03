![메모리](https://github.com/4-Nuga/nuga-wiki/assets/122415662/f242761e-11f8-4fb2-b56c-c0d4f77f31b7)


젠킨스에서 메모리를 많이 잡아 먹고 있는 상황

아마 도커 빌드 캐시가 계속 쌓여서 메모리를 차지하고 있을 것이다

```bash
docker system prune -a -f
```

- 이 명령어는 모두 강제로 날리는 것이기 때문에 잘 생각해서 써야하고
- 우리는 아래 명령어를 사용해서 빌드 캐시를 날려주려고 한다

```bash
docker builder prune
```

- 이전에 빌드된 캐시를 삭제한다
- 아래 링크를 참고하면 컨테이너, 이미지 등 다른 오래된 항목들도 옵션을 통해 삭제 가능하다

```bash
docker images  # 쌓인 이미지 확인

docker image prune  # 쓰지 않는 이미지 제거
```

[젠킨스 prune 명령어 사용](https://www.lainyzine.com/ko/article/docker-prune-usage-remove-unused-docker-objects/)