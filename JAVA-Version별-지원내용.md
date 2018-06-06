1. JAVA 7
* 제네릭스에 선언시 컴파일러가 타입을 추측할 수 있도록 지원
  - `ArrayList<Interger> arr= new Array<Integer>(); => ArrayList<Interger> arr= new Array<>();`
* Switch문에서 String 자료형 가능
* try/catch를 통해 리소스 사용시 자동 close()
* 예외 처리 Multi-catch 기능
  - `public void oldMultiCatch() {try {} catch (ExceptionOne e) {} catch (ExceptionTwo e) {} catch (ExceptionThree e) {}} => public void newMultiCatch() {try {} catch (ExceptionOne | ExceptionTwo | ExceptionThree e) {}}`
* java.nio.file : 파일 관리 API java.io.File 과 비슷하나 보다 많은 기능을 가지고 있음
---
2. JAVA 8
* 람다 표현식
  -  `Arrays.asList( "a", "b", "d" ).forEach( e -> { System.out.println( e )});`
* 스트림 API
  - 제너릭에 들어간 데이터를 조회시 반복문을 통해 매번 코드를 작성 해야 했으나, Stream를 사용함으로써 가독성 증가
  -  `String[] arr = new String[]{"넷", "둘", "셋", "하나"}; Stream<String> stream1 = Arrays.stream(arr); stream1.forEach(e > System.out.print(e + " ")); System.out.println();`
* java.time 
  - 기존의 Calendar 는 수정이 불가능하여 많은 재약이 따랏음
  - 수정이 가능한 많은 기능을 재공
  - `LocalDate today = LocalDate.now(); System.out.println("today.getYear() + "년입니다.");`