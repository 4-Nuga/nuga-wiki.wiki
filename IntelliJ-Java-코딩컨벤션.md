[InteliJ 네이버 Java 코딩 컨벤션 적용하기 + Checkstyle](https://bestinu.tistory.com/64)

- 코딩컨벤션은 다른거 적용해도 괜찮음!
    - `naver`
- 팀에서 고른 컨벤션의 Formmater를 다운받는다(intellij용 .xml 파일) [naver-intellij-formatter.xml](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)

![컨벤션1](https://github.com/4-Nuga/nuga-wiki/assets/122415662/d2de9a2e-81df-4dbd-9989-01ff4586f608)

![컨벤션2](https://github.com/4-Nuga/nuga-wiki/assets/122415662/ed262bb8-26a5-47cc-bc6b-bff329cd138d)

![컨벤션3](https://github.com/4-Nuga/nuga-wiki/assets/122415662/a03184e4-b98b-4f0d-8368-87bd1187c7a6)

- Code Style : Naver Style Guide
    - Tabs-size : 4
    - Indent : 4
- 다운 받은 파일 적용하고 소스코드 또는 패키지나 프로젝트 디렉터리를 선택 한후 ctrl(command)+ alt(option) + L 로 컨벤션 적용 가능
- 저장시 자동으로 적용하기

![컨벤션4](https://github.com/4-Nuga/nuga-wiki/assets/122415662/e1fa4219-73b3-46e4-b702-27220f8225d5)

![컨벤션5](https://github.com/4-Nuga/nuga-wiki/assets/122415662/37b9d7f1-59d5-4f82-9346-03447768293d)

![컨벤션6](https://github.com/4-Nuga/nuga-wiki/assets/122415662/f1ae4ee8-911c-4b0f-adca-210ae9277542)

- checkstyle 적용하기
    - Java 소스 코드가 지정된 코딩 컨벤션을 준수하는지 확인하기 위한 정적 분석 도구
    - 지정된 규칙에 어긋나는 경우 컴파일 시 경고나 에러
    - 진행하기 전에 아래 링크에서 **naver-checkstyle-rules.xml과**https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-rules.xml
    - **naver-checkstyle-suppressions.xml를 다운로드**
    https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-suppressions.xml
- plugin 다운
    - File → Settings → Plugins 메뉴로 이동
    - Marketplace에 CheckStyle을 검색하여 CheckStyle-IDEA 플러그인 설치
    - IntelliJ를 재시작
- checkstyle 설정
    - File → Settings → Tools에서 Checkstyle 항목을 선택한다.
    - Scan scope를 All sources including tests로 설정한다
    - Treat Checkstyle errors as warnings를 체크한다
    - Configuration File에서 + 버튼을 클릭
    - Description은 **Naver Checkstyle Rules [버전]** 으로 지정하는 것이 권장되지만 프로젝트별로 커스터마이징 했다면 프로젝트 이름 등을 붙임
    - Use a Local Checkstyle File을 선택하고 Browse 버튼을 눌러서 naver-checkstyle-rules.xml를 지정하고 Next 버튼
    - suppressionFile 변수를 설정하라는 창이 뜨면 Value에 **naver-checkstyle-suppressions.xml**를 입력하고 Next 버튼
    - Naver Checkstyle Rules의 Active를 체크

![컨벤션7](https://github.com/4-Nuga/nuga-wiki/assets/122415662/afe165fd-8954-4f30-9bdf-451574902018)

![컨벤션8](https://github.com/4-Nuga/nuga-wiki/assets/122415662/f41bd244-6b8c-4af0-855f-70fa579f4f90)