# Feign Client

Netflix에서 나온 오픈소스로 MSA간 통신을 위한 기술이며 서버에서 다른 서버의 API를 쉽게 호출 할 수 있다

기존의 Rest Template와 달리 인터페이스를 선언하고 어노테이션만 달아서 사용 할 수 있어 코드의 양이 많이 줄고 직관적이고 편리하다.

> **WebClient**
> 

비동기 및 리액티브 처리를 필요로 하는 경우 사용하며 대량의 요청을 처리할때 성능과 확장성에 좋다

마이크로서비스가 각각의 DB를 가지고있다면 트랜잭션 관리가 힘들고 동기화 문제가 발생할 수 있어 이러한 문제를 해결하기위해서는 kafka를 쓰는게 좋다

# 사용방법

**✅ 의존성 추가**

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
```

✅ 어노테이션 추가

`@EnableFeignClients` 을 붙여준다

```java
@SpringBootApplication
@EnableFeignClients
public class GoodsApplication {
	public static void main(String[] args) {
		SpringApplication.run(GoodsApplication.class, args);
	}
}
```

✅ 인터페이스 생성

`@FeignClient` 어노테이션을 통해 요청할 url을 넣어준다.

Eureka와 함께 사용하면 코드에 직접 서버 위치를 지정할 필요없이 서비스 이름만으로 호출이 가능하다. (url 생략가능)

```java
// 호출할 URL 설정 유레카에 등록된 마이크로서비스들 중 name으로 검색된 서비스를 검색
@FeignClient(name = "bid-service", url = "http://localhost:8000")
public interface BidServiceClient {

    @PostMapping("/v1/bids-n/{goodsCode}/winning-bid")
		void selectWinningBid(@PathVariable String goodsCode);

}
```

✅ 호출

작성한 인터페이스 의존성 주입 후 호출 

```java
@Slf4j
@RequiredArgsConstructor
@Service
public class GoodsService {

		private final BidServiceClient bidServiceClient;
			
		@Transactional
		public void CloseGoods(Goods goods) {
				...
				...
				...
				bidServiceClient.selectWinningBid(goods.getCode());
	}
}
```

## ❗️에러핸들링

`ErrorDecoder`를 사용하여 에러처리가 가능하다

```java
public class CustomErrorDecoder implements ErrorDecoder {

    @Override
    public Exception decode(String methodKey, Response response) {
        switch (response.status()) {
            case 409:
                return new IllegalStateException("이미 낙찰된 상품입니다.");
            case 404:
                if(methodKey.contains("selectWinningBid")) { 
		                // 메서드 별로 분기
		                // selectWinningBid 메서드 에서 발생한 404 에러일경우에만 처리
                    return new IllegalStateException("입찰자가 없습니다.");
                }
            default:
                return new Exception(response.reason());
        }

    }
}
```

컨피그 등록 또는 ErrorDecoder위에 `@Component` 등록

```java
@Configuration
public class FeignConfig {

    @Bean
    public CustomErrorDecoder customErrorDecoder() {
        return new CustomErrorDecoder();
    }
}
```