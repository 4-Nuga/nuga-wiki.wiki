- 참고사이트
    
   [우아한형제들 기술블로그](https://techblog.woowahan.com/6550/)
    

![점유율](https://github.com/4-Nuga/nuga-wiki/assets/122415662/79e5f5ce-2d7d-4d32-9fdf-5792ad743830)


- 여전히 MySQL의 사용률이 높지만 PostgreSQL도 점점 많아 지는중

## MySQL과 PostgreSQL 고민 해야하는 이유

- 서비스의 유지보수와 확장성을 생각했을때 더 알맞은 DB를 사용해야한다
- MySQL도 버전이 향상됨에 따라 기능이 많이 향상되었지만 PostgreSQL과 차이가 있다
- MySQL에 있는 기능 + a == PostgreSQL 이라고 볼 수 있다
- MySQL은 읽기 전용, PostgreSQL은 읽기, 쓰기 전용이다

우리 서비스에서 어떤 기능을 많이 사용하는지 대용량 데이터를 처리하는 기능이 있는지 고려해봐야한다.

그리고 PostgreSQL은 다양한 데이터 타입을 받을 수 있다. 예를 들어 JSON 형식도 가능하기 때문에 NoSQL 처럼 사용할수도 있다. 하지만 최적화는 안되어 있기 때문에 우리 서비스에 어느 정도로 부합하는지 생각해봐야한다.

ERD를 다 짜고 다시 돌아와서 고민해보자.