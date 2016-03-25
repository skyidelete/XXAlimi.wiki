### Project Lombok
Download link: https://projectlombok.org/

## 주요 Annotation

***
# @NonNull
  이 Annotation이 붙은 변수는 절대 null이여선 안되게 하며, null일 경우 Exception을 발생시킨다.

# @Getter @Setter
  클래스의 멤버 변수들의 getXXX(), setXXX() Method를 생성.

# @NoArgConstructor
  Parameter가 없는 기본 생성자를 생성.

# @RequiredArgsConstructor
  필요한 Parameter만 받는 생성자를 생성. (@NonNull과 같이 쓰인다.)

# @AllArgsConstructor
  모든 Parameter를 받는 생성자를 생성.

# @ToString
  객체내의 필드들의 값을 모두 모아 String으로 만들어주는 toString Method 생성.
  사용 가능한 옵션
  * callSuper = true: 부모 클래스의 toString()도 호출.
  * includeFieldNames = true: 필드명이 같이 나오도록 한다.(예를 들면 "Field=" + this.field와 같은 식으로)
