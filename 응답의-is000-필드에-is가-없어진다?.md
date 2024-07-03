### 이상한 현상

아래와 같이 Dto를 만들고, result에 해당Dto를 반환하였는데,

![dto](https://github.com/4-Nuga/nuga-wiki/assets/122415662/fed143a0-0b6e-48da-87bf-b132d2cd11af)

swagger 호출하니 응답에서 다른건 다 정상인데,

isLast 필드가 없고 last 필드만 존재하는 현상을 발견.

spring에서 is접두사를 자체적으로 없애는 것 같았음.

boolean 값인데, is~ 로 표현하는 것이 직관적이라 판단. 해결법 서치.

### 원인

원인을 파악하기 위해서, Lombok라이브러리와 Jackson 라이브러리가 getter가 붙은 클래스를 직렬화하는 과정을 알아야한다.

1. Lombok

![docs](https://github.com/4-Nuga/nuga-wiki/assets/122415662/9ac37b90-4e96-4514-b6db-369eb135a06d)
 
공식문서의 Getter 생성 규칙을 보자

boolean 타입이면서 is로 시작하고 이어서 대문자로 시작하는 필드의 경우, getter를 생성할 때 추가적인 접두어가 붙지 않는다. 그러나 boolean과 관련된 다른 경우, 즉 Boolean과 같은 참조 타입의 경우에는 is 접두어 대신 get 접두어를 사용한다.

***→ 무슨 말이냐면 다른 필드들의 경우, `get필드` 이런식으로 getter 메서드가 생성이 되지만, boolean 타입의 경우 ‘get’접두사가 붙지 않고, `is000` 이런 식으로 그대로 생성이 된다.***

1. Jackson 라이브러리의 직렬화 규칙
    
    Jackson 라이브러리는 java객체를 JSON으로 변환하는 라이브러리이다.
    
    이 라이브러리는 getter와 setter 메서드를 기반으로 객체의 속성값 즉, 필드를 파악한다.
    
    → ***이 때, is접두어가 붙은 getter 메서드를 인식할 때, 접두어를 제거하고 남은 부분을 필드로 파악하는 것! 그래서 isLast에서 필드값이 Last라고 생각하여 이 부분만 추출하는 것…***
    

### 해결

아래 두가지 방법 중에 하나로 해결할 수 있다.

1. boolean 타입을 Boolean 타입으로 바꾸는 방법
    1. 위 Lombok 공식문서 캡처를 보면, Boolean의 경우 is접두어 대신 get 접두어를 사용한다고 나와있다. 그래서 이 방법으로 해결하면 간단
2. @JsonProperty 어노테이션 사용하는 방법
    1. 위 어노테이션을 사용해 `@JsonProperty("isLast")` 를 필드 위에 달아주면, 여기서 지정한 필드 이름으로 필드를 생성해준다.
    2. 그런데 이렇게 하면 isLast도 생기고, getter로 필드값을 추출하는 메커니즘도 여전히 작동을 해서 Last도 생기고, 두 개가 생긴다🤬
    3. 그래서, @Getter(AccessLevel.NONE) 도 추가로 달아줘서 getter 접근을 막아줌으로써 해결
    

### 결론

![dto2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/6485c3e9-741d-4ab3-b77e-30a7b05cbd9b)

이게 맞는 방법인지는 잘 모르겠으나 해결~