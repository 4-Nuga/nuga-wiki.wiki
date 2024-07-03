의존성 추가 Producer과 Consumer쪽 둘다 추가 해줌

```groovy
implementation 'org.springframework.kafka:spring-kafka'
```

## Producer 작성

```java
@Configuration
@EnableKafka
public class KafkaProducerConfig {

		@Value("${spring.kafka.bootstrap-servers}")
		private String bootstrapServer;
		
    @Bean
    public ProducerFactory<String, KafkaBidEndDto> bidEndProducerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(JsonSerializer.TYPE_MAPPINGS, "bid-end:spharos.nu.goods.domain.goods.kafka.dto.KafkaBidEndDto");
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTemplate<String, KafkaBidEndDto> bidEndKafkaTemplate() {
        return new KafkaTemplate<>(bidEndProducerFactory());
    }

}
```

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class KafkaProducer {

    private final KafkaTemplate<String, KafkaBidEndDto> kafkaTemplate;

    private static String BID_END_TOPIC = "bid-end-event";

    public void sendBidEnd(KafkaBidEndDto kafkaBidEndDto){
        kafkaTemplate.send(BID_END_TOPIC, kafkaBidEndDto);
    }

}
```

KafkaTemplate는, Key, Value (토픽과 데이터)쌍의 형태로 구성됨. 

이후 서비스에서 KafkaProducer 의존성 주입후 sendBidEnd 호출하여 사용

## Consumer 작성

```java
@Configuration
@EnableKafka
public class KafkaConsumerConfig {

		@Value("${spring.kafka.bootstrap-servers}")
		private String bootstrapServer;

    @Bean
    public ConsumerFactory<String, KafkaBidEndDto> bidEndConsumerFactory(){
        Map<String, Object> properties = new HashMap<>();
        properties.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        properties.put(ConsumerConfig.GROUP_ID_CONFIG, "consumerGroupId");
        properties.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        properties.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        properties.put(JsonDeserializer.TRUSTED_PACKAGES, "*"); 
        properties.put(JsonDeserializer.TYPE_MAPPINGS, "bid-end:spharos.nu.bid.domain.biding.kafka.dto.KafkaBidEndDto");

        return new DefaultKafkaConsumerFactory<>(properties,
                new StringDeserializer(), 
                new JsonDeserializer<>(KafkaBidEndDto.class)); 
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, KafkaBidEndDto> bidEndKafkaListenerContainerFactory(){
        ConcurrentKafkaListenerContainerFactory<String, KafkaBidEndDto> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(bidEndConsumerFactory());
        return factory;
    }

}

```

```java
@Service
@Slf4j
@AllArgsConstructor
public class KafkaConsumer {

    private final BiddingService biddingService;

    @KafkaListener(topics = "kafka-event", containerFactory = "bidEndKafkaListenerContainerFactory")
    public void winningBid(KafkaBidEndDto kafkaBidEndDto){
		    biddingService.addWinningBid(kafkaBidEndDto);
    }
    
}
```

[[Spring Cloud] Microservice(MSA) 구축 : (7) Apache Kafka 연결 : 서로 다른 Service 간 데이터 동기화](https://sjh9708.tistory.com/156)