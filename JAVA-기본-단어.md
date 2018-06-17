1. JAVA
  * JAVA는 네트워크상에서 쓸 수 있도록 개발된 객체지향 언어
  * 특징 
     - 자바가상머신이 있는 모든 운영체제에서 작동
     - 모든 요소들이 객체로 표현
     - 멀티쓰레드를 지원
     - 캡슐화, 상속, 다형성이 잘 사용된 언어
     - 가비지 컬럭터를 통한 자동 메모리 관리
---
2. OOP(객체지향 프로그램)
  * 데이터를 객체로 취급하여 프로그램에 반영한 것
  * 특징
    - 코드 변경 및 재사용이 편리
    - 개발 속도를 향상
  * 5대 원리
    - 단일책임 : 작성된 클래스는 하나의 기능만 가지며 클래스가 제공하는 모든 서비스는 그 하나의 책임을 수행
    - 개방폐쇄 : 변경을 위한 비용은 가능한 줄이고, 확장을 위한 비용은 가능한 극대화
    - 리스코브 치환 : 서브타입은 기반타입이 약속한 규약을 지키며 언제나 호환되어야 함
    - 인터페이스 분리 : 자신이 사용하지 않는 인터페이스는 구현하지 말야아함
    - 의존성역전 : 상위모듈은 하위 모듈에 의존해서는 안되며, 상위모듈과 하위모듈 모두 추상화에 의존
  * 3요소
    - 상속성 : 하위클래스가 상위클래의 속성이나 메소드을 상속받아 사용할 수 있음(클래스 상속과 인터페이스 상속)
    - 다형성 : 함수의 매개변수에 따라 기능 또는 리턴 값의 형태가 변경가능(오버라이딩, 오버로딩)
    - 캡슐화 : 어떤 통합적인 기능을 안보이겠끔 숨기는 것(인터페이스, 추상화)
---
3. Object(객체)
  * 클래스에서 정의된 내용을 메모리에 생성하는 것
  * 데이터(변수)와 데이터의 동작(함수)을 포함
---
4. Class(클래스)
  * 객체를 정의해 놓은 것
  * 객체를 생성하는데 사용
---
5. Instens(인스턴스)
  * 클래스로부터 만들어진 객체
  * 어떤 클래스의 객체인지 표현
  * 주의
     - 객체랑 사용되는 단어는 비슷
     - Test test = new Test()를 설명
     - test : 객체
     - Test : Class
     - test = new Test() : test는 Test클래스의 인스턴스
---
6. OverLoading(오버로딩), OverRiding(오버라이딩)
  * OverLoading
     - 같은 클래스내에 동일한 메소드가 여러개인 것
     - 매개변수가 달라야 함
  * OverRiding
     - 상속에서 나온 개념
     - 부모 클래스에 존재하는 메소드를 자식 클래스가 재 정의 한것
---
7. Serviet(서블릿)
  * Container(컨터이너)가 이해할 수 있게 구성된 순수 자바코드
  * JAVA에서 HTML를 구성
---
8. JSP(Java Server Page)
  * HTML기반에 JAVA 코드를 블록화 하여 삽입한 것
  * HTML에서 JAVA를 구성
---
9. JDBC
  * JAVA를 통해 데이터 베이스에 접근할 수 있는 프로그래밍
---
10. Get, Post, DELETE, PUT
  * Get
     - 주소값 뒤에 Key Value가 포함된 형태로 데이터를 전달
     - 보안성이 떨어짐
     - 길이제한이 있음
     - 전송속도가 빠름
     - 주로 Server에 데이터를 요청 할 때 사용
  * Post
     - 파라미터로 데이터를 담아 전달
     - Server에 보내기전 인코딩 작업 후 Server에서 다시 디코딩 작업을 함
     - 보안성이 높다
     - Get보다는 속도가 느림
     - 주로 Server에 데이터를 전달 할 때 사용
  * DELETE
     - 리소스를 삭제
  * PUT 
     - 리소스를 수정
---
12. Session, Cookie
  * Session
     - Session에 관련된 데이터는 server에 저장
     - 웹브라우저가 닫히면 사라짐
     - Server에서 관리하기 때문에 보안성이 좋음
     - Session과도 사용시 Server메모리를 과도하게 사용됨으로써 무리가 올수 있음
  * Cookie
     - Client가 데이터를 가지고 있음
     - 인터넷 사용자가 특정 웹페이지 접속시 생성되는 개인정보 및 사이트 정보를 임시적으로 관리하는 파일
     - PC에 저장되기 때문에 다른 사용자에 의해 임의로 변경이 가능
 ---
13. MVC 패턴
  * model, View, Controller로 구성
  * model : 데이터 구조
  * view : 사용자 인터페이스의 구성요소
  * controller : model과 view를 연결 및 데이터 정보 교환
---
14. Interface, Abstract
  * Interface
     - 모든 메소드가 추상 메소드
     - 메소드만 정의되어 있으며 그 함수를 구현하기 위한 목적
  * Abstract
     - 모든 메소드 중 추상메소드를 하나 이상 가진 클래스
     - 상속 받아 기능을 이용하고 확장하기 위한 목적
---
15. Call by Reference, Call by Value
  * Call by Reference
     - 매개 변수에 주소값을 저장하는 방식, 클래스 객체를 인수로 전달할 경우
  * Call by Value
     - 주어진 값을 복사하여 사용, 메서드 내의 처리 결과는 메서드 밖의 변수에 영향을 미치지 않음
---
16. Static
  * 메모리 공간을 할당하여 변수를 생성(설정된 메모리는 변하지 않음)
  * 객체를 아무리 만들어도 해당 변수는 하나만 존재
---
17. Framework
  * 특정한 틀을 만들어 놓음으로써 코딩시간을 줄여줌
  * 특징 
     - 개발자들이 따라야할 가이드 라인을 제공
     - 개발할 수 있는 범위가 정해져 있음
     - 개발자를 위한 다양한 도구가 지원
  * 단점
     - 프레임워크에 의존이 높아지며, 프레임워크 없이 개발하는 것이 어려워짐
---
18. Garbage Collection(가비지 컬렉션)
  * 시스템에서 더이상 사용하지 않는 동적 메모리 공간을 찾아 다시 사용가능한 자원으로 회수
  * 시스템에서 더이상 사용하지 않는 동적 메모리(가비지)
  * 종류
     - Serial : 싱글 스레드로 동작
     - Parallel : 멀티쓰레드로 동작, stop-the-world(GC를 실행한 쓰레드를 제외한 모든 쓰레드를 멈춤)
     - CMS : 멀티쓰레드로 동작, 백그라운드로 동작, 발생순간순간 처리
     - G1 : 멀티쓰레드로 동작, 백그라운드로 동작, 발생내용을 모아 한번에 처리
---
19. Primitive type과 Reference type
  * Primitive type
     - 변수에 값 자체를 저장
     - byte, short, int, long, float 등
  * Reference type
     - 메모리상에 객체가 있는 위치를 저장
     - Class, Interface, Array 등
---
20. Thread(쓰레드), Process(프로세스) 
  * Thread
     - 프로세스내에 동시에 실행되는 독립적인 실행단위
     - 빠른 프로세스 생성
     - 적은 메모리를 사용
     - 쉬운 정보 공유
  * Process
     - 운영체제에서 실행중인 하나의 프로그램
     - 프로세스 내에 실행되는 각각을 일을 스레드라 함(여러개의 쓰레드가 하나의 프로세스를 이룸)
---
21. 접근 제한자
  * public : 접근 제한이 없음
  * protected : 같은 패키지 내, 다른 패키지에서 상속 받아 자손 클래스에서 접근이 가능
  * default : 같은 패키지 내에서만 접근 가능
  * private : 같은 클래스 내에서만 접근 가능
---
22. TCP/UDP
  * TCP
     - 연결형 서비스
     - 데이터 수신여부를 확인
     - 연결설정(3-way HandShaking) : 접속요청(C->S), 요청수락(S->C), 요청수락확인(C->S)
     - 연결해제(4-way HandShaking) : 연결종료(C->S), 메시지확인 및 통신종료대기(S->C), 통신종료(S->C), 연결종료확인(C->S)
     - 전송 속도가 UDP에 비해 느림
  * UDP
     - 비연결형 서비스
     - 데이터 수신을 확인하지 않음
     - 데이저 전송이 빠름
---
23. Stack, Queue
  * Stack 
      - 선임 후출 구조
      - push를 이용하여 데이터를 입력
      - pop를 이용하여 데이터를 출력
  * Queue
     - 선입 선출 구조
     - enQueue를 이용한 데이터 입력
     - deQueue를 이용한 데이터 출력
---
24. Singleton Desing Patter(싱글톤 디자인 패턴, 싱글톤 패턴)
  * 클래스 인스턴스가 하나만 만들어지도록 하고, 그 인스턴스에 대한 전역 접근을 제공
---
25. Datebase에서 index란
  * 테이블에 대한 검색속도를 높여주는 자료구조
  * 테이블 내의 1개의 컬럼, 혹은 여러개의 컬럼을 이용하여 만들 수 있음
  * 인덱스를 저장하는 데 필요한 디스크 공간은 보통 테이블을 저장하는데 필요한 디스크 공간보다 적음
---
26. 제너릭스
  * 컴파일 시 메소드, 컬렉션 클래스 등의 타입을 체크해주는 자바의 기능
---
27. 컬렉션
  * 데이터를 저장하는 기본적인 자료구조들을 한 곳에 모아 관리
  * List(LinkedList, Statck, Vector, ArrayList) : 순서가 있는 데이터의 집합(중복을 허용)
     - ArrayList: 인덱스를 가지고 있어서 검색에 용이, 삽입/삭제에 비용이
     - LinkedList: 노드로 연결되어 검색보다는 삽입/삭제에 용이
  * Set(HashSet, TreeSet) : 순서를 유지 않은 데이터의 집합(중복을 허용하지 않음)
  * Map(HashMap, TreeMap, Hash Table, Properties)  : Key, Value로 이루어진 데이터의 집합(중복을 허용하지 않음)
     - hashMap : 동기화를 지원하지 않음, key와 value에 Null사용가능
     - hashTable : 동기화를 지원, key와 Value에 Null사용 불능
---
28. StringBuffer와 StringBuilder
  * 공통점 : 문자열 연산 들으로 기존 객체의 공간이 부족할 경우 버퍼크기를 늘려 유연하게 동작
  * 차이
     - StringBuffer : 동기화 지원(멀티스레드 환경에서 유용)
     - StringBuilder : 동기화를 하지 않음(단일 스레드에서 유용)
---
29. 자료구조
  * 구현에 따른 종류
     - 배열 : 메모리 상에 같은 타입의 자료가 연속적으로 저장
     - 튜플 : 둘 이상의 자료형의 묶음
     - 연결 리스트 : 노드가 다음 노트를 가리키는 참조값으로 구성, 마지막 노드의 참조값이 없음
     - 원형 연결 리스트 : 노드가 다음 노트를 가리키는 참조값으로 구성, 마지막 노드가 처음 노드의 참조값을 가르킴
     - 이중 연결 리스트 : 노드가 이전 노드와 다음 노드를 가리키는 참조값으로 구성, 마지막 노드는 다음 노드의 참조값이 없음
     - 환형 이중 연결 리스트 : 노드가 이전 노드와 다음 노드를 가리키는 참조값으로 구성, 마지막 노드는 이전노드와 처음노드를 가르킴
     - 해시 테이블 : 개체가 해시 값에 따라 인덱싱
  * 형태에 따른 종류
     - 선형 구조 : 스택(선입후출), 큐(선입선출), 덱(양쪽에서 넣기 빼기를 할 수 있음)
     - 비선택 구조 : 그래프(꼭짓점과 꼭짓점을 잇는 변으로 구성, 여러개의 부모), 트리(부모와 자식 관계로 변이 이루워짐, 하나의 부모) 
---
30. 자바메모리 구조
  * Method(Static) : JVM에서 읽어 들인 클래스, 상수, 메서드, static변수 등을 보관
  * Heap : JAVA Object(객체, 배열)등을 보관
  * Stack : 메소드의 매개변수, 지역변수, 임시변수들을 관리
  * PC 레지스터 : 현재 실행 중인 부분의 명령과 주소를 관리
  * Native method : JAVA외 다른 언어에서 제공되는 메서드들을 관리하는 영역
---
31. maven 생명주기
  * clean : 이전에 빌드된 내용을 지움
  * validate : pom.xml 파일 검사
  * compile : 모든 정의된 의존성들을 가져오고, 코드를 컴파일 및 빌드
  * test : test코드 실행
  * package : 결과물 생성
  * install : 빌드된 내용을 내부 메이븐 저장소로 보냄
  * deploy : 결과물 배포
---
32. Sort
  * 선택정렬 : 현재 위치에 들어갈 값을 찾아 정렬
  * 삽입정렬 : 현재 위치에서, 그 이하의 배열들을 비교하여 자신이 들어갈 위치를 찾아 그 위치에 삽입하는 알고리즘
  * 버블정렬 : 매번 연속된 두개 인덱스를 비교하여, 정한 기준의 값을 뒤로 넘겨 정렬
  * 퀵정렬 : pivot point라고 기준이 되는 값을 하나 설정하는데, 이  값을 기준으로 작은 값은 왼쪽, 큰 값은 오른쪽으로 옮기는 방식으로 정렬, 가장 빠름
  * `public static int partition(int arr[], int left, int right) {`
    `int pivot = arr[(left + right) / 2];`
    `while (left < right) {`
        `while ((arr[left] < pivot) && (left < right))`
            `left++;`
        `while ((arr[right] > pivot) && (left < right))`
            `right--;`
        `if (left < right) {`
            `int temp = arr[left];`
            `arr[left] = arr[right];`
            `arr[right] = temp;`
        `}`
    `}`
    `return left;`
`}`
`public static void quickSort(int arr[], int left, int right) {`
    `if (left < right) {`
        `int pivotNewIndex = partition(arr, left, right);`
        `quickSort(arr, left, pivotNewIndex - 1);`
        `quickSort(arr, pivotNewIndex + 1, right);`
    `}`
`}`
---
33. 싱글톤
  * 애플리케이션이 시작될 때 어떤 클래스를 최초 한번만 메모리를 할당하고 그 메모리에 객체를 만들어 사용
  * 고정된 메모리 영역을 얻으면서 한번의 new객체를 사용하기 때문에 메모리 낭비를 방지
  * 고정 메모리를 사용하기 때문에 객체 데이터의 공유가 쉬움
---
34. http 헤더구조
  * 요청 : 메소드, Accept, user-Agent, Host, Refer, Cookie, Accept-Languagr, Accept-Encoding
  * 응답 : http 버전 응답, Server, Date, Content-Type, Last-Modified, Content-Length, ETag
---
35. Spring모듈
  * Spring Core  : Spring의 핵심기능을 제공, Bean를 관리
  * Spring Context : 어플리케이션 생명주기 이벤트, 유효성 검증 지원
  * Spring AOP : 모든 객체의 AOP가 가능하도록 지원
  * Spring DAO : 다른 데이터 베이스 벤더들의 예외 핸들링과 오류메시지를 관리
  * Spring ORM : 플러그인 되어 있으며, Object Relational(JPA, Hibernate) 툴을 제공
  * Spring Web : web기반의 Context 지원
  * Spring Web Mvc : MVC 모듈을 구성 지원