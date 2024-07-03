# ⚠️ 이슈

문제상황

<img width="804" alt="k1" src="https://github.com/4-Nuga/nuga-wiki/assets/122415662/dfb7f614-4299-40aa-8c63-a37b9588e02c">

<img width="1197" alt="k2" src="https://github.com/4-Nuga/nuga-wiki/assets/122415662/3f9771d2-b06a-411f-9f2c-50c8099f3ac7">

Kafka 서버로 프로듀서가 데이터를 전송하는 것은 성공하였으나

Kafka 리스너가 Kafka 서버에서 데이터를 읽지 못하는 상황이 발생

---

# 💡해결

`containerFactory` 설정 누락

**`containerFactory` :  컨슈머마다 설정을 달리 하기 위해서 사용**

이 설정을 제대로 지정하지 않으면, Spring Boot는 기본적으로 로컬 환경에 맞게 구성된 `containerFactory`를 사용하게됨

`KafkaConfig` 클래스에 있는 `containerFactory`를 생성하는 메소드를 `@KafkaListener` 애노테이션의 `containerFactory` 속성을 통해 명시적으로 참조하도록 설정

<img width="826" alt="k3" src="https://github.com/4-Nuga/nuga-wiki/assets/122415662/24b69342-82ba-44d4-933c-9189006b4a4a">

[트러블 슈팅 : Kafka 리스너(컨슈머)가 Kafka 서버에서 데이터를 읽지 못하는 문제 발생 및 해결](https://velog.io/@songyuheon/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-Kafka-%EB%A6%AC%EC%8A%A4%EB%84%88%EC%BB%A8%EC%8A%88%EB%A8%B8%EA%B0%80-Kafka-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%A5%BC-%EC%9D%BD%EC%A7%80-%EB%AA%BB%ED%95%98%EB%8A%94-%EB%AC%B8%EC%A0%9C-%EB%B0%9C%EC%83%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)