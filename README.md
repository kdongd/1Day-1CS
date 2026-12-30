# <img src="https://api.iconify.design/lucide/book-open-text.svg?color=%239B795F" width="30" height="30" alt="" /> 1Day-1CS · 매일 한 문제

백엔드 개발자 면접을 준비하며, 매일 공부한 질문과 답을 적습니다. 2026년 11월 5일부터는 공부한 내용을 면접관과 지원자가 대화하는 릴스로도 만들고 있습니다.

운영체제 · 네트워크 · 데이터베이스 · 자료구조와 알고리즘 · Java · Spring/JPA · 백엔드 실무

<a href="https://www.instagram.com/dci.jdev/"><img src="https://api.iconify.design/simple-icons/instagram.svg?color=%23B75478" width="18" height="18" alt="" /> 인스타그램에서 면접 릴스 보기</a>

[12월 기록](#log-2026-12) · [11월 기록](#log-2026-11) · [10월 기록](#log-2026-10)

질문을 누르면 답이 펼쳐집니다.

<a id="log-2026-12"></a>

## 2026년 12월

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>옵저버 패턴(Observer Pattern)이란 무엇이며 언제 사용하나요?</strong> <sub> · 12.30 · 디자인 패턴 · 학습 노트 No.057</sub></summary>

- **정의**　하나의 객체에 상태 변화가 발생했을 때 해당 객체를 구독하고 있는 여러 객체에 자동으로 변경 사항을 알려주는 일대다(1:N) 관계의 행위 디자인 패턴이다.
- **사용 이유**　상태를 변경하는 객체와 변경 사항에 반응하는 객체의 책임을 분리하고 결합도를 낮추기 위해 사용한다. 새로운 기능이 추가되더라도 기존 객체의 코드를 최소한으로 수정하면서 기능을 확장할 수 있다.
- **구성 요소**　상태를 관리하고 변경 사항을 알리는 주체(Subject), 주체의 상태 변화를 전달받는 관찰자(Observer), 실제 상태를 관리하는 ConcreteSubject, 변경 사항을 전달받아 구체적인 작업을 수행하는 ConcreteObserver로 구성된다.
- **동작 원리**　옵저버가 주체에 자신을 등록하면 주체는 구독 중인 옵저버 목록을 관리한다. 이후 상태가 변경되면 주체는 등록된 옵저버들의 알림 메서드를 호출하고, 각 옵저버는 전달받은 정보를 바탕으로 자신의 작업을 수행한다.
- **활용 예시**　쇼핑몰에서 품절된 상품의 재입고 알림을 신청하는 기능에 활용할 수 있다. 상품의 재고가 0개에서 10개로 변경되면 재입고 이벤트가 발생하고, 해당 상품을 구독하고 있는 사용자에게 알림을 전달한다.
- **Spring에서의 활용**　`ApplicationEventPublisher`를 통해 이벤트를 발행하고 `@EventListener`를 통해 해당 이벤트를 수신하는 방식으로 구현할 수 있다. 예를 들어 회원가입 이벤트를 발행하면 환영 이메일 발송, 신규 회원 쿠폰 지급 등의 로직을 각각의 이벤트 리스너로 분리할 수 있다.
- **장단점**　객체 간 결합도를 낮추고 새로운 옵저버를 유연하게 추가하거나 제거할 수 있다는 장점이 있다. 다만 옵저버가 많아지면 이벤트 처리 흐름을 추적하기 어려워지고, 구독 해제를 적절히 관리하지 않으면 불필요한 객체의 참조가 유지되어 메모리 누수가 발생할 수 있다.
- **꼬리질문 · 옵저버 패턴을 사용하면 이벤트가 자동으로 비동기 처리되나요?**　자동으로 비동기 처리되는 것은 아니다. 옵저버 패턴은 객체 간의 이벤트 전달 구조를 정의하는 디자인 패턴이며 동기와 비동기 방식 모두 구현할 수 있다. Spring의 기본 이벤트 처리는 동기 방식이므로 이벤트 리스너의 작업이 오래 걸리면 이벤트를 발행한 쪽의 처리도 지연될 수 있다. 비동기 처리가 필요하다면 `@EnableAsync`로 비동기 기능을 활성화하고 이벤트 리스너에 `@Async`를 적용하는 등의 방법을 사용할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>HTTP 캐시란 무엇이며 브라우저는 캐시된 데이터의 변경 여부를 어떻게 확인하나요?</strong> <sub> · 12.29 · 네트워크 · 학습 노트 No.056</sub></summary>

- **HTTP 캐시(HTTP Cache)**　서버로부터 받은 HTTP 응답을 브라우저나 프록시 서버 등에 저장하고, 이후 동일한 리소스를 요청할 때 저장된 응답을 재사용하는 기술이다.
- **사용 이유**　동일한 리소스를 반복적으로 다운로드하는 것을 줄여 네트워크 트래픽과 서버의 부하를 감소시키고 웹 페이지의 로딩 속도를 향상시킬 수 있다.
- **Cache-Control**　HTTP 응답의 캐시 정책을 설정하는 헤더이다. 서버가 `Cache-Control: max-age=3600`을 응답하면 브라우저는 해당 응답이 신선한 상태로 유지되는 3,600초 동안 일반적으로 서버에 다시 요청하지 않고 저장된 데이터를 사용할 수 있다.
- **ETag(Entity Tag)**　서버가 리소스의 특정 버전을 식별하기 위해 부여하는 값이다. 브라우저는 캐시를 재검증할 때 기존에 받은 ETag 값을 `If-None-Match` 요청 헤더에 담아 서버에 전달하고, 서버는 현재 리소스의 ETag와 비교하여 변경 여부를 판단한다.
- **Last-Modified**　리소스가 마지막으로 수정된 시각을 나타내는 응답 헤더이다. 브라우저는 해당 시각을 `If-Modified-Since` 요청 헤더에 담아 서버에 전달하고, 서버는 그 이후 리소스가 변경되었는지 확인한다.
- **동작 과정**　캐시의 유효 기간이 만료되면 브라우저는 기존에 저장한 검증 정보를 활용하여 조건부 요청을 보낼 수 있다. 리소스가 변경되지 않았다면 서버는 응답 본문 없이 `304 Not Modified`를 반환하고 브라우저는 기존 캐시를 재사용한다. 변경되었다면 일반적으로 `200 OK`와 함께 새로운 데이터를 반환한다.
- **활용 예시**　프로필 사진을 변경했지만 브라우저에 이전 사진의 캐시가 유효하게 남아 있다면 기존 사진이 계속 표시될 수 있다. 이러한 경우 이미지 URL에 버전 정보를 추가하거나 파일명에 콘텐츠 해시값을 포함하여 새로운 리소스로 요청하도록 처리할 수 있다.
- **꼬리질문 · Cache-Control의 no-cache와 no-store의 차이는 무엇인가요?**　`no-cache`는 응답을 캐시에 저장할 수 있지만 재사용하기 전에 반드시 서버에 유효성을 검증받아야 한다. `no-store`는 해당 응답을 캐시에 저장하지 않도록 지시한다. 따라서 최신 상태를 확인하면서 캐시를 활용하려면 `no-cache`를 사용하고, 민감한 개인정보처럼 캐시에 저장하면 안 되는 데이터에는 `no-store`를 사용한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Git의 Merge와 Rebase의 차이는 무엇인가요?</strong> <sub> · 12.28 · Git · 학습 노트 No.055</sub></summary>

- **Merge(병합)**　두 브랜치의 변경 사항을 하나의 브랜치로 통합하는 방식이다. 두 브랜치가 서로 다른 커밋을 가지고 있다면 일반적으로 새로운 병합 커밋(Merge Commit)을 생성하며 기존 커밋 이력을 유지한다.
- **Rebase(재배치)**　현재 브랜치에서 작업한 커밋들의 변경 사항을 다른 브랜치의 최신 커밋 위에 순서대로 다시 적용하는 방식이다. 이 과정에서 새로운 커밋이 생성되므로 기존 커밋의 해시값이 변경된다.
- **동작 예시**　`main` 브랜치가 `A → B → C`로 진행되고 `B`에서 분기한 `feature` 브랜치에 `D → E`라는 커밋이 있다고 가정한다. `feature`에서 `git merge main`을 실행하면 `C`와 `E`를 부모로 가지는 병합 커밋 `M`이 생성된다. 반면 `git rebase main`을 실행하면 `A → B → C → D' → E'` 형태의 선형적인 커밋 이력이 만들어진다.
- **Merge의 장단점**　기존 커밋 이력과 브랜치의 분기 및 병합 기록을 보존할 수 있어 협업 과정과 작업 이력을 추적하기 쉽다. 다만 병합이 빈번하게 발생하면 커밋 그래프가 복잡해질 수 있다.
- **Rebase의 장단점**　커밋 이력을 선형적으로 정리할 수 있어 변경 사항의 흐름을 파악하기 쉽다. 다만 기존 커밋 이력을 재작성하며 여러 커밋에서 충돌이 발생하면 커밋마다 충돌을 해결해야 할 수 있다.
- **Fast-Forward Merge**　현재 브랜치의 최신 커밋이 병합 대상 브랜치의 조상인 경우 새로운 병합 커밋을 생성하지 않고 현재 브랜치의 포인터만 앞으로 이동시키는 방식이다. 따라서 Merge를 사용한다고 해서 항상 병합 커밋이 생성되는 것은 아니다.
- **실무 활용**　개인 작업 브랜치에서 최신 `main` 브랜치의 변경 사항을 반영하고 커밋 이력을 정리할 때 Rebase를 활용할 수 있다. 여러 개발자가 공유하는 브랜치에서는 기존 커밋 이력을 보존하기 위해 Merge를 사용하는 것이 일반적으로 안전하다.
- **꼬리질문 · 이미 원격 저장소에 Push한 커밋을 Rebase하면 왜 문제가 발생할 수 있나요?**　Rebase는 기존 커밋의 변경 사항을 새로운 커밋으로 다시 생성하므로 원격 브랜치와 로컬 브랜치의 커밋 이력이 달라진다. 다른 개발자가 기존 커밋을 기반으로 작업하고 있다면 이력이 서로 어긋나 중복 커밋이나 충돌이 발생할 수 있다. 특히 강제 푸시를 통해 원격 이력을 덮어쓰면 다른 개발자의 작업이 유실될 수 있으므로 이미 공유된 커밋의 Rebase는 주의해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Docker의 이미지(Image)와 컨테이너(Container)의 차이는 무엇인가요?</strong> <sub> · 12.27 · Docker · 학습 노트 No.054</sub></summary>

- **Docker**　애플리케이션과 실행에 필요한 환경을 함께 패키징하고, 이를 격리된 환경에서 실행할 수 있도록 지원하는 컨테이너 기반 플랫폼이다.
- **이미지(Image)**　애플리케이션 코드, 라이브러리, 런타임, 실행 설정 등을 포함하는 읽기 전용 템플릿이다. 일반적으로 `Dockerfile`에 작성한 명령어를 기반으로 `docker build`를 실행하여 생성한다.
- **컨테이너(Container)**　이미지를 기반으로 생성된 실행 인스턴스이다. 하나의 이미지로 여러 개의 컨테이너를 생성할 수 있으며, 각 컨테이너는 기본적으로 독립적인 파일 시스템과 프로세스 공간을 가진다.
- **동작 원리**　Docker 이미지는 여러 개의 읽기 전용 레이어(Layer)로 구성된다. 컨테이너를 생성하면 이미지 레이어 위에 쓰기 가능한 컨테이너 레이어가 추가된다. 컨테이너 내부에서 발생하는 일반적인 파일 변경 사항은 해당 레이어에 기록되므로 원본 이미지에는 영향을 주지 않는다.
- **사용 이유**　애플리케이션 실행에 필요한 의존성과 환경을 이미지로 관리하여 개발, 테스트, 운영 환경 간의 차이로 발생하는 문제를 줄일 수 있다. 동일한 이미지를 활용하여 여러 컨테이너를 생성하거나 배포할 수도 있다.
- **활용 예시**　Spring Boot 애플리케이션의 JAR 파일과 Java 실행 환경을 포함한 이미지를 생성한 후 해당 이미지로 3개의 컨테이너를 실행하면 동일한 애플리케이션을 3개의 독립적인 인스턴스로 운영할 수 있다.
- **차이점**　이미지는 애플리케이션을 실행하기 위한 정적인 템플릿이고, 컨테이너는 해당 이미지를 기반으로 생성되어 실행, 중지, 재시작 등의 상태를 가질 수 있는 인스턴스이다. 객체지향 프로그래밍의 클래스와 객체의 관계에 비유할 수 있다.
- **꼬리질문 · 컨테이너를 중지하거나 삭제하면 내부에 저장된 데이터는 어떻게 되나요?**　컨테이너를 중지(`docker stop`)하면 쓰기 가능한 레이어가 유지되므로 다시 시작했을 때 기존 데이터를 사용할 수 있다. 반면 컨테이너를 삭제(`docker rm`)하면 해당 레이어도 함께 삭제된다. 따라서 데이터베이스와 같이 데이터를 지속적으로 보관해야 하는 경우에는 Docker Volume이나 Bind Mount를 사용하여 컨테이너의 생명주기와 데이터의 생명주기를 분리해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>캐시 스탬피드(Cache Stampede)란 무엇이며 어떻게 방지할 수 있나요?</strong> <sub> · 12.26 · 백엔드 실무 · 학습 노트 No.053</sub></summary>

- **정의**　조회 요청이 많은 데이터의 캐시가 만료되었을 때 여러 요청이 동시에 캐시 미스(Cache Miss)를 경험하고 동일한 데이터를 조회하기 위해 데이터베이스에 요청이 집중되는 현상이다.
- **발생 원인**　일반적인 Cache-Aside 전략에서는 캐시에 데이터가 없으면 데이터베이스에서 조회한 후 캐시에 저장한다. 이때 최초 요청이 데이터를 조회하여 캐시에 저장하기 전까지 다른 요청들도 동일한 데이터를 데이터베이스에서 조회할 수 있다.
- **발생 예시**　초당 1,000건의 조회 요청이 발생하는 인기 상품의 캐시가 만료되었다고 가정한다. 데이터베이스에서 상품 정보를 조회하고 캐시에 다시 저장하는 데 200ms가 걸린다면, 요청이 균일하게 들어오는 경우 해당 시간 동안 약 200건의 중복 조회가 발생할 수 있다.
- **문제점**　데이터베이스의 부하가 급격히 증가하고 커넥션 풀이 고갈되면서 응답 지연이나 타임아웃이 발생할 수 있다. 데이터베이스의 응답이 느려질수록 캐시를 다시 생성하는 시간도 길어져 더 많은 요청이 집중되는 악순환이 발생할 수 있다.
- **해결 방법 ① · 락(Lock) 사용**　동일한 캐시 키에 대해 하나의 요청만 데이터베이스를 조회하고 캐시를 갱신하도록 제한한다. 나머지 요청은 캐시 갱신을 기다린 후 저장된 데이터를 사용한다. 여러 서버가 동일한 캐시를 공유하는 환경에서는 Redis 등을 활용한 분산 락을 고려할 수 있다.
- **해결 방법 ② · 만료 시간 분산(TTL Jitter)**　여러 캐시 키의 만료 시간(TTL)에 무작위 값을 추가하여 만료 시점을 분산한다. 예를 들어 모든 데이터의 TTL을 60분으로 설정하는 대신 60~70분 사이의 무작위 값으로 설정하여 대량의 캐시가 동시에 만료되는 것을 방지한다.
- **해결 방법 ③ · 백그라운드 갱신(Stale-While-Revalidate)**　캐시의 유효 시간이 지나더라도 일정 시간 동안 기존 데이터를 사용자에게 제공하면서 백그라운드에서 최신 데이터를 조회하여 캐시를 갱신한다. 실시간 정확성이 중요한 재고나 잔액 등의 데이터에는 적용에 주의해야 한다.
- **꼬리질문 · TTL에 무작위 값을 추가하면 캐시 스탬피드를 완전히 방지할 수 있나요?**　그렇지 않다. TTL Jitter는 여러 캐시 키가 동시에 만료되는 문제를 완화하지만, 하나의 인기 캐시 키에 수많은 요청이 집중되는 문제까지 해결하지는 못한다. 이러한 경우 동일한 키에 대한 중복 조회를 하나로 합치는 요청 병합(Request Coalescing)이나 분산 락 등의 방법을 함께 고려해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Java의 ThreadLocal이란 무엇이며 사용할 때 주의해야 할 점은 무엇인가요?</strong> <sub> · 12.25 · Java · 학습 노트 No.052</sub></summary>

- **정의**　`ThreadLocal`은 여러 스레드가 동일한 `ThreadLocal` 객체를 사용하더라도 각 스레드가 자신만의 값을 독립적으로 저장하고 조회할 수 있도록 제공하는 클래스이다.
- **사용 이유**　멀티스레드 환경에서 스레드별로 데이터를 분리하여 관리할 수 있으며, 여러 메서드에서 공통으로 사용하는 데이터를 매개변수로 계속 전달해야 하는 불편함을 줄일 수 있다.
- **동작 원리**　각 스레드는 내부적으로 `ThreadLocalMap`이라는 자료구조를 가질 수 있다. `ThreadLocal` 객체를 키로 사용하고 해당 스레드에 저장할 데이터를 값으로 관리한다. `set()`을 호출하면 현재 스레드의 맵에 값을 저장하고, `get()`을 호출하면 현재 스레드의 맵에서 값을 조회한다.
- **활용 예시**　HTTP 요청마다 고유한 요청 ID를 생성하여 `ThreadLocal`에 저장하면 Controller, Service, Repository 등 여러 계층에서 별도의 매개변수 전달 없이 동일한 요청 ID를 조회하여 로그에 기록할 수 있다.
- **주의사항**　스레드 풀을 사용하는 환경에서는 요청 처리가 끝나더라도 스레드가 종료되지 않고 다른 요청을 처리하기 위해 재사용된다. 따라서 이전 요청에서 저장한 값을 제거하지 않으면 다음 요청에서 이전 요청의 데이터를 조회하거나 불필요한 객체가 메모리에 남는 문제가 발생할 수 있다.
- **해결 방법**　요청 처리가 끝나면 `remove()`를 호출하여 현재 스레드에 저장된 값을 제거해야 한다. 예외가 발생하더라도 데이터가 정리될 수 있도록 `try-finally` 구문을 사용하여 `finally` 블록에서 `remove()`를 호출하는 것이 좋다.
- **꼬리질문 · ThreadLocal에 저장한 값은 비동기 작업에서도 그대로 사용할 수 있나요?**　일반적으로 사용할 수 없다. `ThreadLocal`은 스레드 단위로 데이터를 관리하므로 `@Async` 등을 통해 다른 스레드에서 작업이 실행되면 기존 스레드에 저장된 값이 자동으로 전달되지 않는다. 필요한 데이터를 메서드의 매개변수로 직접 전달하거나 Spring의 `TaskDecorator` 등을 활용하여 실행할 스레드에 데이터를 전달하고 작업 종료 후 정리해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>투 포인터(Two Pointers) 알고리즘이란 무엇이며 어떤 경우에 사용하나요?</strong> <sub> · 12.24 · 알고리즘 · 학습 노트 No.051</sub></summary>

- **정의**　배열이나 리스트에서 두 개의 포인터(인덱스)를 이동시키면서 특정 조건을 만족하는 원소의 조합이나 구간을 찾는 알고리즘 기법이다.
- **사용 이유**　이중 반복문을 사용하여 모든 조합을 탐색하면 `O(n²)`의 시간이 걸리는 문제를 일정한 조건에서는 불필요한 탐색을 줄여 `O(n)`에 해결할 수 있다.
- **양방향 탐색 방식**　두 포인터를 배열의 양쪽 끝에 위치시키고 조건에 따라 서로 가까워지도록 이동시키는 방식이다. 정렬된 배열에서 두 수의 합이 특정 값이 되는 조합을 찾는 문제에 주로 사용한다.
- **같은 방향 탐색 방식**　두 포인터를 같은 방향으로 이동시키면서 탐색 구간을 확장하거나 축소하는 방식이다. 양의 정수로 이루어진 배열에서 연속된 부분 배열의 합이 특정 값이 되는 구간을 찾는 문제 등에 사용한다.
- **동작 예시**　오름차순으로 정렬된 배열 `[1, 3, 4, 6, 9]`에서 합이 9가 되는 두 수를 찾는다고 가정한다. 처음에는 양쪽 끝의 `1 + 9 = 10`이므로 오른쪽 포인터를 왼쪽으로 이동한다. 이후 `1 + 6 = 7`이므로 왼쪽 포인터를 오른쪽으로 이동하면 `3 + 6 = 9`가 되어 원하는 조합을 찾을 수 있다.
- **시간 복잡도**　각 포인터가 한 방향으로만 이동하며 최대 `n`번씩 이동하므로 탐색 시간 복잡도는 `O(n)`이고 추가 공간 복잡도는 `O(1)`이다. 단, 탐색 전에 정렬이 필요한 경우 정렬 비용을 포함하면 전체 시간 복잡도는 일반적으로 `O(n log n)`이다.
- **주의사항**　포인터를 이동했을 때 탐색 대상에서 제외되는 범위에 정답이 없다는 것이 보장되어야 한다. 예를 들어 부분 배열의 합을 구하는 문제에서 음수가 포함되어 있다면 구간을 확장해도 합이 감소할 수 있으므로 일반적인 구간 확장·축소 방식으로는 정답을 놓칠 수 있다.
- **꼬리질문 · 정렬되지 않은 배열에서 합이 특정 값이 되는 두 수를 O(n)에 찾을 수 있나요?**　해시 테이블을 활용하면 평균 `O(n)`에 찾을 수 있다. 배열을 순회하면서 목표값에서 현재 원소를 뺀 값이 해시 테이블에 존재하는지 확인하고, 존재하지 않으면 현재 원소를 저장한다. 정렬 과정이 필요 없고 원본 배열의 순서를 유지할 수 있지만, 해시 테이블을 저장하기 위해 `O(n)`의 추가 공간이 필요하다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>오프셋 기반 페이지네이션과 커서 기반 페이지네이션의 차이는 무엇인가요?</strong> <sub> · 12.23 · 데이터베이스 · 학습 노트 No.050</sub></summary>

- **페이지네이션(Pagination)**　대량의 데이터를 한 번에 조회하지 않고 일정한 크기로 나누어 조회하는 기법이다. 데이터베이스의 조회 부담과 네트워크 전송량을 줄이고 사용자에게 필요한 데이터만 제공하기 위해 사용한다.
- **오프셋 기반 페이지네이션(Offset-based Pagination)**　조회할 데이터의 시작 위치와 개수를 지정하는 방식이다. `SELECT * FROM posts ORDER BY id DESC LIMIT 10 OFFSET 20`을 실행하면 앞의 20개 데이터를 건너뛰고 21번째부터 10개의 데이터를 조회한다.
- **커서 기반 페이지네이션(Cursor-based Pagination)**　이전 페이지에서 마지막으로 조회한 데이터의 정렬 기준값을 다음 조회의 시작 기준으로 사용하는 방식이다. 마지막으로 조회한 게시글의 ID가 81이라면 `SELECT * FROM posts WHERE id < 81 ORDER BY id DESC LIMIT 10`을 실행하여 다음 10개의 데이터를 조회한다.
- **성능 차이**　오프셋 방식은 뒤쪽 페이지로 이동할수록 건너뛰어야 하는 데이터가 많아져 조회 비용이 증가할 수 있다. 커서 방식은 정렬 조건에 적합한 인덱스가 있다면 마지막 조회 지점부터 탐색할 수 있어 대량의 데이터를 순차적으로 조회할 때 유리하다.
- **데이터 중복 문제**　게시글을 ID 내림차순으로 3개씩 조회하여 첫 페이지에서 `[100, 99, 98]`을 가져왔다고 가정한다. 이후 새로운 게시글 `101`이 추가되면 오프셋 방식의 두 번째 페이지는 `[98, 97, 96]`이 되어 `98`이 중복된다. 커서 방식은 `WHERE id < 98`을 조건으로 사용하므로 `[97, 96, 95]`를 조회한다.
- **장단점 및 활용 사례**　오프셋 방식은 원하는 페이지 번호로 직접 이동하기 쉬워 일반적인 게시판이나 관리자 페이지에 적합하다. 커서 방식은 임의의 페이지로 이동하기 어렵지만 데이터가 자주 추가되는 환경에서 중복 및 누락 가능성을 줄일 수 있어 인스타그램 피드와 같은 무한 스크롤에 적합하다.
- **꼬리질문 · 커서 기반 페이지네이션에서 생성 시간(created_at)만 정렬 기준으로 사용해도 되나요?**　여러 게시글의 생성 시간이 동일할 경우 다음 페이지를 조회하는 과정에서 데이터가 누락되거나 중복될 수 있다. 따라서 `ORDER BY created_at DESC, id DESC`와 같이 고유한 ID를 추가 정렬 기준으로 사용하고, 커서에도 생성 시간과 ID를 함께 저장해야 한다. 다음 조회에서는 `WHERE created_at < :lastCreatedAt OR (created_at = :lastCreatedAt AND id < :lastId)` 조건을 사용하여 동일한 생성 시간을 가진 데이터까지 순서대로 조회할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>단위 테스트(Unit Test)와 통합 테스트(Integration Test)의 차이는 무엇인가요?</strong> <sub> · 12.22 · 테스트 · 학습 노트 No.049</sub></summary>

- **단위 테스트(Unit Test)**　메서드나 클래스 등 작은 단위의 코드가 의도한 대로 동작하는지 독립적으로 검증하는 테스트이다. 외부 의존성이 필요한 경우 Mock이나 Stub 등의 테스트 대역을 활용하여 테스트 대상의 로직에 집중할 수 있다.
- **통합 테스트(Integration Test)**　두 개 이상의 컴포넌트가 서로 연동되는 과정에서 정상적으로 동작하는지 검증하는 테스트이다. 실제 데이터베이스와의 연동, 트랜잭션 처리, 객체 간 상호작용 등을 검증할 수 있다.
- **단위 테스트의 장단점**　일반적으로 실행 속도가 빠르고 테스트 실패 시 문제의 원인을 파악하기 쉽다. 다만 개별 로직이 정상적으로 동작하더라도 실제 컴포넌트 간 연동 과정에서 발생하는 문제는 발견하기 어렵다.
- **통합 테스트의 장단점**　실제 실행 환경에 가까운 조건에서 여러 컴포넌트의 연동을 검증할 수 있다. 다만 테스트 환경 구성과 데이터 관리가 필요하며, 일반적으로 실행 시간이 길고 실패 원인을 파악하기 어려울 수 있다.
- **활용 예시**　쇼핑몰 주문 기능에서 10% 할인 쿠폰을 적용했을 때 10,000원의 주문 금액이 9,000원으로 계산되는지 검증하는 것은 단위 테스트이다. 실제 데이터베이스에서 쿠폰을 조회하고 할인 금액을 계산한 뒤 주문 정보 저장과 쿠폰 사용 상태 변경이 정상적으로 이루어지는지 검증하는 것은 통합 테스트이다.
- **Spring에서의 활용**　단위 테스트는 JUnit과 Mockito를 활용하여 스프링 컨테이너를 실행하지 않고 작성할 수 있다. 통합 테스트는 `@SpringBootTest`를 활용하여 애플리케이션 컨텍스트를 구성하거나 `@DataJpaTest`를 활용하여 JPA 관련 컴포넌트와 데이터베이스의 연동을 검증할 수 있다.
- **꼬리질문 · Mock과 Stub의 차이는 무엇인가요?**　Stub은 테스트에 필요한 미리 정해진 응답을 반환하는 테스트 대역이고, Mock은 특정 메서드가 어떤 인자로 몇 번 호출되었는지 등의 상호작용을 검증하는 테스트 대역이다. 예를 들어 결제 API가 성공 응답을 반환하도록 설정하는 것은 Stub의 역할이고, 결제 API가 정확히 한 번 호출되었는지 검증하는 것은 Mock의 역할이다. Mockito로 생성한 객체는 두 역할을 모두 수행할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Java의 오토박싱(Auto Boxing)과 언박싱(Unboxing)이란 무엇인가요?</strong> <sub> · 12.21 · Java · 학습 노트 No.048</sub></summary>

- **래퍼 클래스(Wrapper Class)**　기본 타입(Primitive Type)의 값을 객체로 다룰 수 있도록 감싸는 클래스이다. 대표적으로 `int`는 `Integer`, `long`은 `Long`, `double`은 `Double`, `boolean`은 `Boolean`에 대응한다.
- **오토박싱(Auto Boxing)**　기본 타입의 값을 대응하는 래퍼 클래스 객체로 자동 변환하는 기능이다. 예를 들어 `Integer num = 10;`은 `Integer num = Integer.valueOf(10);`과 같은 방식으로 처리된다.
- **언박싱(Unboxing)**　래퍼 클래스 객체에서 기본 타입의 값을 꺼내는 과정이다. 예를 들어 `Integer num = 10;`에서 `int value = num;`을 실행하면 `int value = num.intValue();`와 같은 방식으로 처리된다.
- **사용 이유**　Java의 제네릭은 기본 타입을 타입 인자로 직접 사용할 수 없으므로 `List<Integer>`와 같은 컬렉션에 기본 타입의 값을 저장하거나 꺼낼 때 편리하게 사용할 수 있다.
- **동작 원리**　개발자가 직접 형 변환 코드를 작성하지 않아도 컴파일러가 필요한 위치에 `Integer.valueOf()`나 `intValue()` 등의 메서드 호출을 자동으로 추가한다.
- **성능상 주의사항**　반복문에서 불필요한 박싱과 언박싱이 반복되면 객체 생성 및 가비지 컬렉션 비용이 증가할 수 있다. 따라서 대량의 산술 연산을 수행하고 `null`을 표현할 필요가 없다면 기본 타입을 사용하는 것이 유리하다.
- **NullPointerException 발생 가능성**　래퍼 클래스는 참조 타입이므로 `null`을 가질 수 있다. `Integer num = null;`인 상태에서 `int value = num;`을 실행하면 언박싱 과정에서 `null`인 객체의 `intValue()`를 호출하게 되어 `NullPointerException`이 발생한다.
- **꼬리질문 · HashMap에서 getOrDefault()를 사용해도 언박싱 과정에서 NullPointerException이 발생할 수 있나요?**　발생할 수 있다. `getOrDefault()`는 해당 키가 존재하지 않을 때 기본값을 반환한다. `map.put("A", null);`처럼 키가 존재하지만 값이 `null`이라면 `int value = map.getOrDefault("A", 0);`을 실행해도 `null`이 반환되어 언박싱 과정에서 예외가 발생한다. 이러한 경우 `Objects.requireNonNullElse(map.get("A"), 0)`을 사용하면 키가 없거나 값이 `null`인 경우 모두 기본값으로 처리할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>재고가 1개 남은 상품에 동시에 두 건의 주문이 들어오면 어떻게 초과 판매를 방지할 수 있나요?</strong> <sub> · 12.21 · 데이터베이스 · 학습 노트 No.047</sub></summary>

- **문제 원인**　여러 요청이 동시에 공유 데이터에 접근하고 수정할 때 실행 순서에 따라 결과가 달라지는 경쟁 상태(Race Condition)가 발생할 수 있다.
- **문제 발생 예시**　상품의 재고가 1개인 상황에서 사용자 A와 B가 동시에 재고를 조회하면 두 사용자 모두 재고가 1개라고 판단할 수 있다. 이후 각각 주문을 생성하고 재고를 0개로 갱신하면 실제 재고는 1개였지만 주문은 2건이 생성되는 문제가 발생한다.
- **해결 방법**　원자적 조건부 갱신(Atomic Conditional Update)을 사용하여 재고 확인과 차감 작업을 하나의 SQL문으로 처리한다.
- **구현 예시**　`UPDATE product SET stock = stock - 1 WHERE id = 1 AND stock >= 1`과 같이 재고가 1개 이상인 경우에만 차감하도록 조건을 설정한다.
- **동작 원리**　일반적인 행 잠금 기반의 데이터베이스에서는 먼저 접근한 트랜잭션이 해당 행에 잠금을 획득하고 재고를 차감한다. 다른 트랜잭션은 잠금이 해제될 때까지 대기하며, 격리 수준에 따라 변경된 데이터를 기준으로 조건을 다시 검사하거나 동시성 충돌 오류가 발생할 수 있다.
- **성공 여부 판단**　UPDATE문 실행 결과로 반환되는 영향받은 행의 수가 1이면 재고 차감에 성공한 것이고, 0이면 해당 상품이 존재하지 않거나 재고가 부족한 것이므로 주문을 진행하지 않는다.
- **장점 및 주의사항**　별도의 재고 조회 없이 하나의 SQL문으로 처리할 수 있어 데이터베이스 접근 횟수를 줄일 수 있다. 다만 동일한 상품에 요청이 집중되면 잠금 경합이 발생할 수 있으며, 재고 차감과 주문 생성은 하나의 트랜잭션으로 묶어 주문 생성 실패 시 재고 차감도 함께 롤백되도록 해야 한다.
- **꼬리질문 · @Transactional만 붙이면 동시성 문제가 해결되지 않나요?**　`@Transactional`을 적용하더라도 트랜잭션의 격리 수준과 데이터 접근 방식에 따라 여러 트랜잭션이 동일한 재고를 조회할 수 있다. 따라서 재고를 조회한 후 애플리케이션에서 계산하여 갱신하는 방식이라면 동시성 문제가 발생할 수 있으며, 상황에 따라 원자적 조건부 갱신, 비관적 락, 낙관적 락 등의 동시성 제어 방법을 적용해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>LRU 캐시란 무엇이며 어떻게 구현할 수 있나요?</strong> <sub> · 12.20 · 자료구조 · 학습 노트 No.046</sub></summary>

- **정의**　LRU(Least Recently Used)는 캐시의 저장 공간이 가득 찼을 때 가장 오랫동안 사용되지 않은 데이터를 제거하는 캐시 교체 정책이다.
- **사용 이유**　최근에 사용한 데이터는 가까운 미래에 다시 사용될 가능성이 높다는 시간 지역성(Temporal Locality)을 활용하여 제한된 캐시 공간에서 캐시 적중률을 높이기 위해 사용한다.
- **구현 방법**　해시 테이블(Hash Table)과 이중 연결 리스트(Doubly Linked List)를 함께 사용한다. 해시 테이블에는 키와 해당 노드의 참조를 저장하여 데이터를 빠르게 찾고, 이중 연결 리스트는 데이터의 사용 순서를 관리한다.
- **조회 과정**　해시 테이블에서 키에 해당하는 노드를 찾고, 해당 노드를 이중 연결 리스트의 맨 앞으로 이동시켜 가장 최근에 사용된 데이터로 갱신한다.
- **삽입 과정**　새로운 데이터를 리스트의 맨 앞에 추가하고 해시 테이블에 등록한다. 캐시 용량을 초과하면 리스트의 맨 뒤에 있는 가장 오래 사용되지 않은 노드를 제거하고 해시 테이블에서도 삭제한다.
- **동작 예시**　캐시 용량이 3개이고 `A → B → C` 순서로 데이터를 저장하면 최근 사용 순서는 `[C, B, A]`가 된다. 이후 `A`를 조회하면 `[A, C, B]`가 되고, 새로운 데이터 `D`를 추가하면 가장 오래 사용되지 않은 `B`가 제거되어 `[D, A, C]`가 된다.
- **시간 복잡도**　해시 테이블을 통한 탐색은 평균 `O(1)`이고, 이중 연결 리스트에서 참조를 알고 있는 노드의 삭제 및 이동은 `O(1)`이므로 조회와 삽입 모두 평균 `O(1)`에 처리할 수 있다.
- **단점**　데이터의 사용 순서를 관리하기 위한 추가 메모리가 필요하며, 한 번만 사용하는 대량의 데이터가 연속으로 들어오면 자주 사용하던 데이터까지 캐시에서 제거될 수 있다.
- **꼬리질문 · 단일 연결 리스트 대신 이중 연결 리스트를 사용하는 이유는 무엇인가요?**　단일 연결 리스트는 특정 노드를 삭제하거나 이동하려면 이전 노드를 찾아야 하므로 해당 노드의 참조만 알고 있는 경우 `O(n)`의 시간이 걸릴 수 있다. 이중 연결 리스트는 이전 노드와 다음 노드의 참조를 모두 가지고 있어 별도의 탐색 없이 `O(1)`에 노드를 삭제하고 이동할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>메모리의 내부 단편화(Internal Fragmentation)와 외부 단편화(External Fragmentation)의 차이는 무엇인가요?</strong> <sub> · 12.19 · 운영체제 · 학습 노트 No.045</sub></summary>

- **단편화(Fragmentation)**　메모리를 할당하고 해제하는 과정에서 사용되지 못하는 공간이 발생하여 메모리의 활용 효율이 떨어지는 현상이다.
- **내부 단편화(Internal Fragmentation)**　할당받은 메모리 공간이 실제 필요한 메모리보다 커서 할당된 공간 내부에 사용하지 않는 영역이 발생하는 현상이다. 주로 고정 크기 메모리 할당 방식에서 발생한다.
- **외부 단편화(External Fragmentation)**　사용 가능한 메모리의 총량은 충분하지만 빈 공간이 여러 곳에 분산되어 있어 필요한 크기의 연속된 메모리를 할당하지 못하는 현상이다. 주로 가변 크기 연속 메모리 할당 방식에서 발생한다.
- **내부 단편화 예시**　페이지 크기가 4KB인 환경에서 10KB의 메모리가 필요하다면 3개의 페이지에 해당하는 12KB가 할당되고, 마지막 페이지에서 2KB의 공간이 낭비된다.
- **외부 단편화 예시**　메모리에 각각 4MB, 3MB, 5MB의 빈 공간이 서로 떨어져 있다면 총 12MB의 여유 공간이 있어도 연속된 10MB의 메모리를 할당할 수 없다.
- **해결 방법**　내부 단편화는 메모리 할당 단위를 줄여 완화할 수 있다. 외부 단편화는 사용 중인 메모리를 재배치하여 빈 공간을 하나로 합치는 압축(Compaction) 기법이나 물리 메모리를 연속적으로 할당할 필요가 없는 페이징(Paging) 기법을 통해 해결할 수 있다.
- **꼬리질문 · 페이징에서 페이지 크기를 작게 설정할수록 좋은가요?**　페이지 크기를 줄이면 내부 단편화를 줄일 수 있지만, 동일한 메모리 영역을 관리하는 데 필요한 페이지 수가 증가하여 페이지 테이블의 크기가 커질 수 있다. 또한 TLB(최근에 사용한 가상 주소와 물리 주소의 변환 정보를 저장하는 캐시)가 관리할 수 있는 메모리 범위가 줄어들어 TLB 미스가 증가할 수 있으므로 메모리 활용 효율과 주소 변환 성능을 함께 고려해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>TCP의 흐름 제어(Flow Control)와 혼잡 제어(Congestion Control)의 차이는 무엇인가요?</strong> <sub> · 12.18 · 네트워크 · 학습 노트 No.044</sub></summary>

- **흐름 제어(Flow Control)**　송신자가 수신자의 데이터 처리 능력을 초과하여 데이터를 전송하는 것을 방지하는 기술이다. 수신 버퍼가 가득 차서 데이터가 유실되는 상황을 방지한다.
- **혼잡 제어(Congestion Control)**　네트워크에 과도한 데이터가 몰려 패킷 손실이나 전송 지연이 발생하는 것을 줄이기 위해 송신자가 데이터 전송량을 조절하는 기술이다.
- **흐름 제어의 동작 원리**　수신자는 현재 수신 가능한 데이터의 크기를 수신 윈도우(`rwnd`, Receive Window)를 통해 송신자에게 알린다. 송신자는 슬라이딩 윈도우(Sliding Window) 방식을 사용하여 해당 범위 내에서 데이터를 전송한다.
- **혼잡 제어의 동작 원리**　송신자는 패킷 손실, ACK 수신 상황, 전송 지연 등을 바탕으로 네트워크의 혼잡 상태를 추정하고 혼잡 윈도우(`cwnd`, Congestion Window)의 크기를 조절한다.
- **대표적인 혼잡 제어 기법**　Slow Start(느린 시작), Congestion Avoidance(혼잡 회피), Fast Retransmit(빠른 재전송), Fast Recovery(빠른 회복)가 있다. 구체적인 동작 방식은 혼잡 제어 알고리즘에 따라 달라진다.
- **차이점**　흐름 제어는 송신자와 수신자 간의 처리 속도 차이를 해결하기 위한 것이고, 혼잡 제어는 네트워크 자체의 처리 용량을 초과하는 문제를 해결하기 위한 것이다.
- **꼬리질문 · 흐름 제어와 혼잡 제어가 동시에 적용되면 실제 전송 가능한 데이터의 크기는 어떻게 결정되나요?**　송신자는 수신 윈도우와 혼잡 윈도우 중 더 작은 값인 `min(rwnd, cwnd)`을 기준으로 아직 확인 응답을 받지 않은 데이터의 양을 제한한다. 예를 들어 `rwnd`가 64KB이고 `cwnd`가 32KB라면 최대 32KB까지 확인 응답을 기다리지 않고 전송할 수 있다. 이미 12KB를 전송하고 확인 응답을 받지 못했다면 추가로 전송할 수 있는 데이터는 20KB이다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>스프링의 싱글톤 빈은 왜 무상태(Stateless)로 설계해야 하나요?</strong> <sub> · 12.17 · Spring · 학습 노트 No.043</sub></summary>

- **싱글톤 빈(Singleton Bean)**　스프링 컨테이너가 하나의 빈 정의에 대해 하나의 객체를 생성하고 여러 곳에서 공유하도록 관리하는 빈이다. 스프링의 기본 빈 스코프이다.
- **무상태(Stateless)**　객체 내부에 특정 사용자나 요청에 종속되는 변경 가능한 상태를 저장하지 않고, 요청을 처리하는 데 필요한 데이터를 메서드의 매개변수나 지역변수 등을 통해 사용하는 설계 방식이다.
- **무상태로 설계해야 하는 이유**　여러 요청을 처리하는 스레드가 동일한 싱글톤 빈을 공유하기 때문에 인스턴스 변수에 사용자별 데이터를 저장하면 다른 요청에 의해 값이 변경될 수 있다. 이로 인해 데이터 불일치나 다른 사용자의 정보가 노출되는 문제가 발생할 수 있다.
- **문제 발생 예시**　주문 서비스의 인스턴스 변수인 `orderPrice`에 사용자 A가 주문한 10,000원을 저장한 후, 사용자 B가 같은 변수에 20,000원을 저장하면 사용자 A가 자신의 주문 금액을 다시 조회했을 때 20,000원이 반환될 수 있다.
- **해결 방법**　요청별 데이터는 메서드의 매개변수와 지역변수로 처리하고, 지속적으로 보관해야 하는 사용자별 데이터는 데이터베이스나 세션 등 목적에 적합한 저장소에서 관리한다.
- **주의사항**　싱글톤 빈에 인스턴스 변수를 사용하는 것 자체가 문제가 되는 것은 아니다. 생성자 주입을 통해 참조하는 무상태 서비스나 리포지토리, 불변 객체 등은 안전하게 공유할 수 있다.
- **꼬리질문 · 인스턴스 변수에 final을 붙이면 동시성 문제가 해결되나요?**　참조 타입의 경우 `final`은 참조값의 재할당만 방지하며 객체 내부의 변경까지 막지는 않는다. 예를 들어 `private final List<String> items = new ArrayList<>();`로 선언하더라도 여러 스레드가 동시에 요소를 추가하거나 삭제할 수 있으므로 동시성 문제가 발생할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>LEFT JOIN에서 ON절과 WHERE절에 조건을 작성하는 것의 차이는 무엇인가요?</strong> <sub> · 12.16 · 데이터베이스 · 학습 노트 No.042</sub></summary>

- **ON절**　두 테이블의 행을 어떤 조건으로 연결할지 결정한다. LEFT JOIN에서는 조건을 만족하는 오른쪽 테이블의 행이 없어도 왼쪽 테이블의 행은 유지되며, 오른쪽 테이블의 컬럼은 `NULL`로 채워진다.
- **WHERE절**　조인 결과에서 조건을 만족하는 행만 남긴다. 오른쪽 테이블의 컬럼에 `NULL`을 허용하지 않는 조건을 작성하면 매칭되지 않은 행도 제거된다.
- **동작 원리**　SQL의 논리적 실행 순서는 `FROM → ON → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`이므로 조건을 적용하는 단계에 따라 결과가 달라질 수 있다.
- **활용 예시**　모든 회원의 결제 완료 주문을 조회할 때 `LEFT JOIN orders o ON c.id = o.customer_id AND o.status = 'PAID'`로 작성하면 결제 완료 주문이 없는 회원도 조회된다. 반면 `LEFT JOIN orders o ON c.id = o.customer_id WHERE o.status = 'PAID'`로 작성하면 결제 완료 주문이 있는 회원만 조회된다.
- **주의사항**　LEFT JOIN을 사용하더라도 WHERE절에서 오른쪽 테이블의 컬럼에 `NULL`을 허용하지 않는 조건을 적용하면 INNER JOIN과 동일한 결과가 나올 수 있다.
- **꼬리질문 · LEFT JOIN으로 회원별 주문 건수를 조회할 때 COUNT(*)와 COUNT(o.id)의 차이는 무엇인가요?**　`COUNT(*)`는 조인 결과의 모든 행을 집계하므로 주문이 없는 회원도 1건으로 계산된다. 반면 `COUNT(o.id)`는 `NULL`을 제외하고 집계하므로 주문 ID가 기본 키라면 주문이 없는 회원은 0건으로 정확하게 계산된다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>얕은 복사(Shallow Copy)와 깊은 복사(Deep Copy)의 차이는 무엇인가요?</strong> <sub> · 12.15 · Java · 학습 노트 No.041</sub></summary>

- **얕은 복사(Shallow Copy)**　새로운 객체를 생성하고 기본 타입 필드는 값을 복사하며, 참조 타입 필드는 참조값을 복사한다. 따라서 원본과 복사본이 내부 객체를 공유한다.
- **깊은 복사(Deep Copy)**　새로운 객체를 생성하고 내부의 변경 가능한 객체까지 별도로 복사하여 원본과 복사본이 서로 영향을 주지 않도록 한다.
- **차이점**　얕은 복사는 메모리 사용량과 복사 비용이 적지만 공유하는 내부 객체를 변경하면 원본에도 영향을 줄 수 있다. 깊은 복사는 객체의 독립성을 보장할 수 있지만 추가적인 메모리와 복사 비용이 발생한다.
- **활용 예시**　회원 객체가 주소 객체를 참조하고 있을 때 얕은 복사 후 복사본의 주소 객체 내부 값을 변경하면 원본의 주소도 변경된다. 깊은 복사를 하면 각각 독립적인 주소 객체를 가지므로 원본에 영향을 주지 않는다.
- **꼬리질문 · `new ArrayList<>(originalList)`는 깊은 복사인가요?**　얕은 복사이다. 새로운 리스트가 생성되므로 요소를 추가하거나 삭제해도 원본 리스트의 구조에는 영향을 주지 않지만, 리스트 내부의 객체는 공유한다. 변경 가능한 요소까지 독립적으로 관리하려면 각 요소도 별도로 복사해야 한다.

</details>


<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>트라이(Trie)란 무엇이며 어떤 경우에 사용하나요?</strong> <sub> · 12.14 · 자료구조 · 학습 노트 No.040</sub></summary>

- **정의**　문자열을 문자 단위로 나누어 트리 형태로 저장하고, 공통 접두사를 공유하는 자료구조이다.
- **동작 원리**　루트 노드부터 문자열의 각 문자에 해당하는 자식 노드를 따라가며 저장하거나 탐색한다. 문자열이 끝나는 노드에는 종료 표시를 남겨 완전한 단어와 접두사를 구분한다.
- **저장 예시**　`car`, `card`, `care`를 저장하면 `c → a → r`까지의 경로를 공유하고 이후 `d`와 `e`로 분기한다. `car`도 하나의 단어이므로 `r` 노드에도 종료 표시를 남긴다.
- **시간 복잡도**　문자열의 길이가 `L`이고 각 자식 노드를 찾는 비용이 `O(1)`이라면 삽입과 탐색의 시간 복잡도는 `O(L)`이다.
- **장단점**　접두사를 기준으로 문자열을 효율적으로 탐색할 수 있지만, 각 노드에 자식 노드 정보를 저장해야 하므로 구현 방식에 따라 메모리 사용량이 커질 수 있다.
- **활용 예시**　검색어 자동 완성, 사전 검색, 문자열 접두사 검색 등에 활용한다.
- **꼬리질문 · 해시 테이블도 검색이 빠른데 트라이를 사용하는 이유는 무엇인가요?**　해시 테이블은 전체 문자열과 정확히 일치하는 키를 찾는 데 유리하지만, 특정 접두사로 시작하는 문자열을 찾으려면 별도의 인덱스가 없는 경우 전체 키를 확인해야 한다. 트라이는 해당 접두사까지 이동한 뒤 그 아래의 노드만 탐색하면 되므로 자동 완성 기능에 유리하다.

</details>


<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>메시지 큐(Message Queue)란 무엇인가요?</strong> <sub> · 12.13 · 백엔드 실무 · 학습 노트 No.039</sub></summary>

- **정의**　서비스 간에 전달할 메시지를 저장하고 수신자가 비동기적으로 처리할 수 있도록 하는 메시지 전달 방식이다.
- **동작 원리**　생산자(Producer)가 메시지를 큐에 전달하면 소비자(Consumer)가 메시지를 가져와 처리한다.
- **사용 이유**　서비스 간 결합도를 낮추고 요청이 일시적으로 집중되더라도 작업을 저장해 순차적 또는 병렬적으로 처리할 수 있다.
- **활용 예시**　이메일 발송, 주문 처리, 알림 전송 등 즉시 처리 결과를 반환할 필요가 없는 작업에 활용한다.
- **꼬리질문 · 소비자가 메시지를 처리하던 중 장애가 발생하면 어떻게 되나요?**　메시지 확인 응답(ACK)을 기반으로 처리 여부를 확인하고, 미처리 메시지를 다시 전달하도록 구성할 수 있다. 재전달 과정에서 중복 처리가 발생할 수 있으므로 소비자의 멱등성도 고려해야 한다.

</details>



<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>MVCC(Multi-Version Concurrency Control)란 무엇인가요?</strong> <sub> · 12.12 · 데이터베이스 · 학습 노트 No.038</sub></summary>

- **정의**　데이터의 여러 버전을 관리하여 여러 트랜잭션이 동시에 데이터에 접근할 수 있도록 하는 동시성 제어 방식이다.
- **사용 이유**　읽기와 쓰기 작업 사이의 락 경합을 줄여 데이터베이스의 동시 처리 성능을 높이기 위해 사용한다.
- **동작 원리**　데이터가 변경되면 이전 버전을 참조할 수 있도록 관리하고, 각 트랜잭션은 격리 수준과 스냅샷에 따라 자신에게 보이는 데이터 버전을 조회한다.
- **꼬리질문 · MySQL과 PostgreSQL의 MVCC 구현 방식은 어떻게 다른가요?**　MySQL의 InnoDB는 Undo Log를 활용하여 이전 데이터 버전을 복원하고, PostgreSQL은 테이블 내부에 여러 행 버전을 저장하며 VACUUM을 통해 불필요한 버전을 정리한다.

</details>


<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>서킷 브레이커(Circuit Breaker)란 무엇인가요?</strong> <sub> · 12.11 · 백엔드 실무 · 학습 노트 No.037</sub></summary>

- **정의**　외부 서비스의 장애가 반복될 때 요청을 일시적으로 차단하여 다른 서비스로 장애가 전파되는 것을 방지하는 설계 패턴이다.
- **동작 방식**　CLOSED(정상 요청 전달) → OPEN(실패율이 기준에 도달하면 요청 차단) → HALF-OPEN(제한된 요청으로 복구 여부 확인)의 세 가지 상태로 동작한다.
- **사용 이유**　장애가 발생한 서비스에 지속적으로 요청을 보내면 스레드와 커넥션 등의 자원이 고갈될 수 있기 때문이다. 외부 결제 API, 마이크로서비스 간 통신 등에 활용한다.
- **꼬리질문 · Retry와 Circuit Breaker의 차이는?**　Retry는 일시적인 실패를 해결하기 위해 요청을 재시도하는 방식이고, Circuit Breaker는 반복적인 실패가 발생할 때 요청을 차단하여 장애의 확산을 방지하는 방식이다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>전략 패턴이란 무엇인가요?</strong> <sub> · 12.10 · 디자인 패턴 · 릴스 No.025</sub></summary>

- **전략 패턴(Strategy Pattern)**　같은 문제를 푸는 여러 알고리즘을 각각 독립된 전략으로 구현하고, 공통 인터페이스를 통해 서로 교체할 수 있게 하는 행동 디자인 패턴이다.
- **전략과 컨텍스트**　전략 인터페이스는 어떤 메서드를 호출할 수 있는지 정하고, 각 전략 객체는 그 메서드의 처리 절차를 구현한다. 전략을 사용하는 객체인 컨텍스트는 선택된 전략에 실행을 맡긴다.
- **활용 예시**　내비게이션은 출발지와 목적지를 받아 같은 경로 탐색 메서드를 호출한다. ‘가장 빠른 길’ 전략은 예상 소요 시간을 기준으로 경로를 찾고, ‘통행료 없는 길’ 전략은 유료 도로를 제외하고 경로를 찾는다.
- **확장**　새로운 경로 탐색 방식을 추가할 때는 공통 인터페이스에 맞는 전략을 구현하고 선택할 수 있도록 연결한다. 기존 컨텍스트의 호출 코드는 그대로 사용할 수 있다.
- **꼬리질문 · 그럼 자바에서는 같은 메서드를 호출하는데 어떻게 서로 다른 전략이 실행되나요?**　호출하는 쪽이 원하는 전략 객체를 컨텍스트에 전달한다. 컨텍스트가 인터페이스 타입의 참조로 `strategy.findRoute(start, end)`를 호출하면, 실행 시점에 그 참조가 가리키는 실제 객체의 타입에 따라 실행할 구현 메서드가 결정된다. 이를 동적 바인딩이라고 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>WebSocket이란 무엇이며 HTTP와 어떤 차이가 있나요?</strong> <sub> · 12.09 · 네트워크 · 학습 노트 No.035</sub></summary>

- **정의**　WebSocket은 클라이언트와 서버가 하나의 연결을 유지하면서 양방향으로 데이터를 주고받을 수 있는 통신 프로토콜이다.
- **사용 이유**　서버에 새로운 데이터가 발생했을 때 클라이언트의 요청을 기다리지 않고 데이터를 전달할 수 있다. 실시간 채팅, 멀티플레이 게임, 주식 시세 갱신 등에 활용된다.
- **동작 원리**　일반적인 HTTP/1.1 환경에서는 클라이언트가 HTTP 요청을 통해 연결 전환을 요청하고, 서버가 101 Switching Protocols로 응답하면 WebSocket 연결이 수립된다. 이후 양쪽에서 자유롭게 메시지를 주고받을 수 있다.
- **HTTP와의 차이**　HTTP는 기본적으로 클라이언트의 요청에 서버가 응답하는 방식이다. 반면 WebSocket은 연결을 유지하면서 클라이언트와 서버 모두 먼저 메시지를 전송할 수 있다.
- **꼬리질문 · 모든 통신을 WebSocket으로 처리하면 더 좋은가요?**　아니다. 연결을 지속적으로 유지해야 하므로 서버의 자원 관리와 연결 복구 등의 부담이 발생한다. 일반적인 데이터 조회 및 CRUD는 HTTP로 처리하고, 실시간 양방향 통신이 필요한 기능에 WebSocket을 사용하는 것이 적절하다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>멱등성(Idempotency)이란 무엇인가요?</strong> <sub> · 12.08 · 백엔드 실무 · 학습 노트 No.034</sub></summary>

- **정의**　동일한 요청을 한 번 실행하든 여러 번 실행하든 서버의 최종 상태에 미치는 영향이 동일한 성질이다.
- **사용 이유**　네트워크 장애, 응답 지연, 사용자의 중복 클릭 등으로 동일한 요청이 반복되어도 중복 결제나 중복 주문과 같은 데이터 정합성 문제를 방지하기 위해 사용한다.
- **구현 방법**　요청마다 고유한 멱등성 키(Idempotency Key)를 부여하고 DB의 UNIQUE 제약조건을 통해 중복 처리를 방지한다. 이미 처리된 요청이라면 저장된 처리 결과를 반환하도록 구현할 수 있다.
- **HTTP 메서드**　GET, PUT, DELETE는 멱등성을 가지도록 정의되어 있으며, POST는 기본적으로 멱등성을 보장하지 않는다.
- **꼬리질문 · 결제 요청에서 서버는 처리를 완료했지만 클라이언트가 응답을 받지 못했다면?**　클라이언트가 동일한 멱등성 키로 다시 요청하면 서버는 결제를 새로 처리하지 않고 기존 결제 결과를 반환한다. 이를 통해 중복 결제를 방지할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Flyway란 무엇이며 왜 사용하나요?</strong> <sub> · 12.07 · 데이터베이스 · 학습 노트 No.033</sub></summary>

- **정의**　데이터베이스의 스키마 변경을 버전별로 관리하고 자동으로 적용하는 데이터베이스 마이그레이션 도구다.
- **사용 이유**　개발 환경과 운영 환경의 데이터베이스 구조를 일관되게 관리하고, 변경 이력을 추적하며 수동 SQL 실행으로 인한 실수를 줄일 수 있다.
- **동작 원리**　V1__init.sql, V2__add_column.sql과 같은 버전별 SQL 파일을 순서대로 실행하고, 실행 이력과 체크섬을 flyway_schema_history 테이블에 저장한다. 이미 성공적으로 실행된 버전별 마이그레이션은 다시 실행하지 않는다.
- **꼬리질문 · 이미 실행된 마이그레이션 파일을 수정하면 어떻게 되나요?**　저장된 체크섬과 수정된 파일의 체크섬이 달라져 검증 오류가 발생한다. 따라서 기존 파일을 수정하지 않고 새로운 버전의 마이그레이션 파일을 추가해 변경 사항을 반영해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>포워드 프록시와 리버스 프록시의 차이는?</strong> <sub> · 12.06 · 네트워크 · 학습 노트 No.032</sub></summary>

- **포워드 프록시(Forward Proxy)**　클라이언트를 대신해 외부 서버에 요청을 보내는 중간 서버다. 클라이언트의 IP를 숨기거나 외부 사이트 접근 제어, 캐싱 등에 활용한다.
- **리버스 프록시(Reverse Proxy)**　서버를 대신해 클라이언트의 요청을 받아 내부 서버로 전달하는 중간 서버다. 내부 서버 주소를 노출하지 않고 SSL/TLS 처리, 로드 밸런싱 등에 활용한다.
- **꼬리질문 · Spring Boot 서버 앞에 Nginx를 두는 이유는?**　Nginx가 외부 요청과 HTTPS 연결을 처리하고 내부 Spring Boot 서버로 요청을 전달한다. 이를 통해 애플리케이션 서버를 직접 노출하지 않고 여러 서버로 트래픽을 분산하거나 정적 파일을 처리할 수 있다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>데이터베이스 커넥션 풀이란 무엇인가요?</strong> <sub> · 12.05 · 데이터베이스 · 학습 노트 No.031</sub></summary>

- **정의**　데이터베이스와의 연결(Connection)을 미리 생성하거나 필요에 따라 생성한 뒤 일정 개수만큼 유지하고 재사용하는 방식이다.
- **사용 이유**　요청마다 DB 연결을 생성하고 종료하면 네트워크 통신과 인증 과정에서 비용이 발생한다. 커넥션 풀을 사용하면 기존 연결을 재사용해 응답 시간을 줄이고 DB 연결 수를 관리할 수 있다.
- **동작 원리**　요청 발생 → 커넥션 풀에서 연결 획득 → SQL 실행 → 사용한 연결을 풀에 반환한다. Spring Boot에서는 일반적으로 HikariCP를 사용한다.
- **꼬리질문 · 커넥션 풀의 크기는 클수록 좋은가요?**　아니다. 연결 수가 지나치게 많으면 DB의 메모리 사용량과 동시 작업 간 자원 경합이 증가할 수 있다. 반대로 너무 적으면 요청이 연결을 기다리거나 타임아웃이 발생하므로 서버 자원과 실제 부하에 맞게 설정해야 한다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>이진 탐색 트리란 무엇인가요?</strong> <sub> · 12.03 · 자료구조 · 학습 노트 No.030</sub></summary>

- **정의**　중복 키가 없다고 할 때, 각 노드의 왼쪽 서브트리에는 그 노드보다 작은 키만, 오른쪽 서브트리에는 큰 키만 있는 이진 트리다.
- **탐색**　찾는 키를 현재 노드의 키와 비교해 작으면 왼쪽, 크면 오른쪽으로 내려간다. 루트에서 한 경로만 따라가므로 탐색 시간은 트리의 높이 `h`에 따라 `O(h)`다.
- **꼬리질문 · 한쪽으로 치우치면 어떻게 되나요?**　빈 트리에 `1, 2, 3, 4`를 차례로 삽입하면 오른쪽 자식만 이어져 `4`를 찾을 때 네 노드를 모두 거친다. 키가 `n`개면 최악의 탐색 시간은 `O(n)`이다. AVL 트리나 레드블랙 트리는 삽입·삭제 후에도 높이를 `O(log n)`으로 유지해 최악의 경우에도 `O(log n)`에 탐색할 수 있다.

</details>


<details open>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>JPA 영속성 컨텍스트란 무엇인가요?</strong> <sub> · 12.02 · Spring/JPA · 릴스 No.024</sub></summary>

- **영속성 컨텍스트**　엔티티 매니저가 엔티티를 관리하는 공간이다. 같은 영속성 컨텍스트에서는 같은 타입과 식별자를 가진 엔티티를 하나의 객체로 관리한다.
- **1차 캐시**　같은 회원을 `find()`로 두 번 조회하면, 두 번째 호출에서는 추가 `SELECT` 없이 처음 조회한 객체를 반환한다.
- **꼬리질문 · 변경 감지는 어떻게 동작하나요?**　하이버네이트는 보통 엔티티를 조회할 때 필드 값의 사본을 보관한다. 트랜잭션 안에서 관리 중인 회원의 이름을 바꾸면, 플러시할 때 사본과 현재 값을 비교해 별도의 `save()` 호출 없이 `UPDATE`를 실행한다.
- **플러시와 커밋**　플러시는 변경 내용을 DB에 반영하는 과정이다. 플러시 후에도 롤백할 수 있으며, 변경은 커밋할 때 확정된다.

</details>

<details open>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>중복 결제를 어떻게 막을까요?</strong> <sub> · 12.01 · API 설계 · 릴스 No.023</sub></summary>

- **멱등성 키**　결제 버튼을 두 번 누르거나 응답을 받지 못해 재시도해도, 같은 결제 시도에는 같은 키를 보낸다. 서버는 이미 승인이 끝난 결제라면 저장해 둔 결과를 돌려준다.
- **꼬리질문 · 같은 키로 두 요청이 동시에 오면요?**　두 요청이 모두 ‘아직 처리 전’으로 읽을 수 있다. DB에 키를 등록할 때 고유 제약을 걸어 먼저 등록한 요청만 결제를 진행하고, 뒤따른 요청에는 처리 상태나 기존 결과를 알려준다.
- **결제사 재시도**　결제사가 승인한 뒤 응답만 끊길 수도 있다. 이때도 결제사가 지원하는 멱등성 키를 처음 승인 요청과 동일하게 보낸다.

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>AOP란? · 스프링 AOP는 어떻게 동작하나(프록시)?</strong> <sub> · 12.01 · Spring · 릴스 No.022</sub></summary>

- **AOP**　로깅·트랜잭션·보안 같은 공통 기능(횡단 관심사)을 핵심 로직에서 분리해 한 곳에서 관리하는 방식
- **핵심 용어**　Aspect(공통 기능 모듈), Advice(실행할 부가 기능), Pointcut(적용 대상 규칙)
- **동작**　스프링이 Bean 대신 Proxy를 등록 → 호출 시 Proxy가 먼저 받아 Advice 실행 → 실제 메서드 호출
- **Proxy 종류**　인터페이스가 있으면 JDK Dynamic Proxy, 없으면 CGLIB (Spring Boot 기본은 CGLIB), final 클래스·메서드엔 적용 안 됨

</details>

<a id="log-2026-11"></a>

## 2026년 11월

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Spring MVC 요청 처리 흐름은?</strong> <sub> · 11.30 · Spring · 학습 노트</sub></summary>

- **진입**　요청 → Filter → DispatcherServlet → HandlerMapping으로 컨트롤러 탐색
- **실행**　HandlerAdapter가 컨트롤러 실행 (전후로 Interceptor 동작)
- **응답**　@ResponseBody면 HttpMessageConverter로 JSON 변환, 뷰를 쓰면 ViewResolver로 뷰를 찾아 응답

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>동시성과 병렬성의 차이는?</strong> <sub> · 11.29 · 운영체제 · 학습 노트</sub></summary>

- **동시성**　하나의 코어가 여러 작업을 빠르게 번갈아 실행해 동시에 실행되는 것처럼 보이게 하는 것 (논리적)
- **병렬성**　여러 코어가 여러 작업을 실제로 동시에 실행하는 것 (물리적)
- **관계**　멀티코어 환경에서는 동시성과 병렬성이 함께 일어남

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>캐시와 Redis 캐싱 전략은?</strong> <sub> · 11.28 · 백엔드 · 학습 노트</sub></summary>

- **캐시**　자주 쓰는 데이터를 빠른 저장소에 두어 DB 부하와 응답 시간을 줄이는 것, Redis는 인메모리 Key-Value 저장소
- **Cache-Aside**　캐시를 먼저 조회하고, 없으면 DB에서 읽어 캐시에 저장
- **쓰기 전략**　Write-Through(캐시와 DB에 동시 쓰기), Write-Back(캐시에 먼저 쓰고 나중에 DB 반영), TTL로 만료 관리, DB와의 불일치 주의

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Call by Value와 Call by Reference란?</strong> <sub> · 11.27 · Java · 학습 노트</sub></summary>

- **자바**　항상 Call by Value
- **참조 타입**　참조값(주소)을 복사해서 전달
- **결과**　메서드 안에서 객체 내부 값을 바꾸면 원본에 반영되지만, 매개변수에 새 객체를 할당해도 원본은 바뀌지 않음

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>synchronized와 volatile의 차이는?</strong> <sub> · 11.26 · Java · 학습 노트</sub></summary>

- **synchronized**　한 번에 하나의 스레드만 실행하게 하는 상호 배제 + 가시성 보장
- **volatile**　변수를 메인 메모리에서 읽고 써 가시성만 보장, 원자성은 보장하지 않음 (count++ 불가)
- **대안**　단순 카운터 같은 원자적 연산은 AtomicInteger(CAS) 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>제네릭이란?</strong> <sub> · 11.25 · Java · 학습 노트</sub></summary>

- **정의**　클래스나 메서드에서 사용할 타입을 컴파일 시점에 지정하는 기능
- **장점**　타입 안정성을 높이고 형변환 코드를 없앰
- **타입 소거·와일드카드**　런타임에는 타입 정보가 지워짐, 와일드카드는 ? extends(읽기) / ? super(쓰기)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Checked Exception과 Unchecked Exception의 차이는?</strong> <sub> · 11.24 · Java · 학습 노트</sub></summary>

- **Checked**　RuntimeException을 제외한 Exception 하위, 컴파일러가 예외 처리를 강제 (IOException 등)
- **Unchecked**　RuntimeException 하위, 처리를 강제하지 않음 (NullPointerException, IllegalArgumentException 등)
- **트랜잭션**　스프링 @Transactional은 기본적으로 Unchecked 예외에서만 롤백

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>영속성 컨텍스트란?</strong> <sub> · 11.23 · JPA · 학습 노트</sub></summary>

- **정의**　엔티티를 저장하고 관리하는 환경, EntityManager를 통해 접근
- **1차 캐시·쓰기 지연**　같은 엔티티의 동일성 보장, 커밋 시점에 SQL을 한 번에 전송
- **변경 감지(Dirty Checking)**　엔티티 값만 바꾸면 커밋 시 자동으로 UPDATE, 지연 로딩 지원

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>N+1 문제란?</strong> <sub> · 11.22 · JPA · 학습 노트</sub></summary>

- **정의**　엔티티 목록을 1번 조회한 뒤, 연관된 엔티티를 가져오느라 N번의 추가 쿼리가 나가는 문제
- **원인**　지연 로딩이어도 연관 엔티티에 접근하는 순간 발생할 수 있음
- **해결**　fetch join, @EntityGraph, @BatchSize(또는 default_batch_fetch_size)로 IN 쿼리 묶기

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>Filter와 Interceptor의 차이는?</strong> <sub> · 11.21 · Spring · 학습 노트</sub></summary>

- **Filter**　서블릿 컨테이너 레벨에서 DispatcherServlet 전에 동작, 인코딩·보안(Spring Security) 처리
- **Interceptor**　스프링 MVC 레벨에서 DispatcherServlet 이후 컨트롤러 전후에 동작 (preHandle, postHandle, afterCompletion)
- **선택 기준**　스프링 빈과 핸들러 정보를 활용한 인증 체크·로깅은 Interceptor, 요청 자체를 다루는 공통 처리는 Filter

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>스프링 빈의 생명주기와 스코프는?</strong> <sub> · 11.20 · Spring · 학습 노트</sub></summary>

- **생명주기**　컨테이너 생성 → 빈 생성 → 의존성 주입 → 초기화 콜백(@PostConstruct) → 사용 → 소멸 전 콜백(@PreDestroy) → 종료
- **스코프**　singleton(기본, 컨테이너당 하나), prototype(요청마다 새로 생성), 웹 스코프(request, session)
- **주의**　prototype 빈은 생성과 주입까지만 컨테이너가 관리해서 소멸 콜백이 호출되지 않음

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>@Transactional의 동작 원리 · 같은 클래스 내부 호출에선 왜 안 되나?</strong> <sub> · 11.19 · Spring · 학습 노트</sub></summary>

- **동작 원리**　스프링 AOP 기반으로 빈 대신 프록시 등록, 프록시가 트랜잭션 시작 → 실제 메서드 실행 → 정상 종료 시 커밋, 런타임 예외 시 롤백
- **내부 호출 문제**　같은 클래스 안에서 this로 호출하면 프록시를 거치지 않아 트랜잭션이 적용되지 않음
- **해결**　트랜잭션이 필요한 메서드를 별도 클래스(빈)로 분리해 프록시를 통해 호출

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>IoC와 DI · 생성자 주입을 권장하는 이유는?</strong> <sub> · 11.18 · Spring · 릴스 No.021</sub></summary>

- **IoC**　객체 생성과 생명주기 관리를 개발자가 아닌 Spring Container가 맡는 것 (Bean)
- **DI**　의존 객체를 직접 만들지 않고 외부에서 주입받는 IoC 구현 방법, 결합도가 낮아져 교체·테스트가 쉬움
- **생성자 주입**　final로 불변성 보장, 주입 누락 방지, 스프링 없이 단위 테스트 가능 (필드 주입은 final 불가·테스트 어려움)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>equals와 hashCode · 둘을 같이 재정의해야 하는 이유는?</strong> <sub> · 11.17 · Java · 릴스 No.020</sub></summary>

- **equals**　두 객체가 논리적으로 같은지 비교, Object 기본 구현은 메모리 주소 비교
- **hashCode**　객체를 정수 값으로 바꿔 HashMap·HashSet에서 저장 위치를 찾을 때 사용
- **같이 재정의하는 이유**　equals가 같으면 hashCode도 같아야 하는 규약, equals만 재정의하면 다른 Bucket으로 가서 중복 저장·조회 실패

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>오버로딩과 오버라이딩의 차이 · static 메서드는 오버라이딩되나?</strong> <sub> · 11.17 · Java · 릴스 No.019</sub></summary>

- **오버로딩**　같은 클래스에서 같은 이름, 다른 매개변수로 여러 개 정의, 반환 타입만 다르면 불가, 컴파일 시점 결정
- **오버라이딩**　부모 메서드를 자식이 같은 시그니처로 재정의, 실행 시점에 실제 객체 타입으로 결정
- **static 메서드**　클래스에 묶여 참조 변수 타입으로 컴파일 시점 결정 → 오버라이딩 안 되고 Method Hiding, @Override 붙이면 컴파일 에러

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>가비지 컬렉션이란? · Stop-the-world란?</strong> <sub> · 11.16 · Java · 릴스 No.018</sub></summary>

- **GC**　힙에서 더 이상 참조되지 않는 객체를 자동으로 찾아 메모리를 회수하는 기능
- **Mark & Sweep**　GC Root에서 참조를 따라가 살아있는 객체를 표시하고 나머지를 삭제
- **Young / Old**　힙을 두 영역으로 나누고, 새 객체가 모이는 Young 영역을 더 자주 정리
- **Stop-the-world**　GC 실행을 위해 모든 스레드가 멈추는 현상, GC 튜닝은 이 시간을 줄이는 작업 (G1 GC, ZGC)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>JVM의 구조 · JVM 메모리 영역은 어떻게 나뉘나?</strong> <sub> · 11.15 · Java · 릴스 No.017</sub></summary>

- **JVM 구조**　클래스 로더, 런타임 데이터 영역, 실행 엔진(인터프리터·JIT 컴파일러·GC)
- **스레드 공유 영역**　메서드 영역(클래스 정보·static 변수), 힙(new로 만든 객체, GC 대상)
- **스레드별 영역**　스택(메서드 호출·지역 변수), PC Register, 네이티브 메서드 스택
- **Metaspace**　자바 8부터 메서드 영역은 Metaspace로 변경

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>자료구조에서 힙이란? · 우선순위 큐와의 관계는?</strong> <sub> · 11.15 · 자료구조 · 릴스 No.016</sub></summary>

- **힙**　부모가 항상 자식보다 크거나(최대 힙) 작은(최소 힙) 완전 이진 트리
- **시간 복잡도**　최댓값·최솟값은 맨 위라 O(1) 확인, 삽입·삭제는 트리 높이만큼 교환해 O(log n)
- **우선순위 큐**　우선순위가 높은 것부터 꺼내는 자료구조, 힙이 가장 많이 쓰는 구현 방법 (자바 PriorityQueue도 힙)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>GET과 POST의 차이는?</strong> <sub> · 11.14 · 네트워크 · 릴스 No.015</sub></summary>

- **GET**　조회용, 데이터를 쿼리 스트링에 붙여 전송, 주소에 노출되고 캐시될 수 있음
- **POST**　생성·처리 요청용, 데이터를 Body에 담아 전송, 주소에 드러나지 않고 큰 데이터도 가능
- **멱등성**　같은 요청을 여러 번 보내도 결과가 같은 성질, GET은 멱등 / POST는 멱등하지 않아 중복 결제 같은 경우를 따로 막아야 함

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>CPU 스케줄링이란 무엇인가요?</strong> <sub> · 11.13 · 운영체제 · 릴스 No.014</sub></summary>

- **정의**　대기 중인 프로세스 중 누구에게 언제, 얼마 동안 CPU를 줄지 운영체제가 정하는 것
- **대표 방식**　선입선출(FCFS), 최단 작업 우선(SJF), 라운드 로빈(Round Robin)
- **비선점형**　끝나거나 스스로 내려놓을 때까지 사용, 오버헤드는 작지만 긴 작업이 뒤를 막을 수 있음
- **선점형**　운영체제가 중간에 CPU를 뺏어 넘김, 응답이 빠르지만 문맥 교환 비용 증가

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>정규화란 무엇인가요?</strong> <sub> · 11.13 · 데이터베이스 · 릴스 No.013</sub></summary>

- **정의**　데이터 중복을 줄이고 무결성을 지키기 위해 테이블을 의미에 맞게 나누는 과정
- **이상 현상**　삽입 이상, 갱신 이상, 삭제 이상
- **정규형**　1NF 한 칸에 값 하나, 2NF 기본키 전체에 의존, 3NF 기본키가 아닌 컬럼끼리 의존하지 않게
- **반정규화**　조인이 많아 느려질 때 조회 성능을 위해 일부러 중복을 허용, 대신 중복 데이터 동기화 부담

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>해시 테이블이란 무엇인가요?</strong> <sub> · 11.12 · 자료구조 · 릴스 No.012</sub></summary>

- **정의**　키·값 쌍을 저장하고, 키를 해시 함수에 넣은 결과로 위치를 정해 저장·조회 평균 O(1) (예: 자바 HashMap)
- **해시 충돌**　서로 다른 키가 같은 위치로 가는 것
- **해결**　체이닝(같은 칸에 연결 리스트로 저장), 개방 주소법(비어 있는 다음 칸에 저장), 자바 HashMap은 체이닝 + 많이 쌓이면 트리로 전환

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>스택과 큐의 차이는?</strong> <sub> · 11.12 · 자료구조 · 릴스 No.011</sub></summary>

- **스택**　후입선출(LIFO), 함수 호출·되돌리기 기능에 사용
- **큐**　선입선출(FIFO), 작업 대기열·BFS에 사용
- **큐 두 개로 스택 만들기**　넣기는 첫 번째 큐에, 꺼낼 때는 마지막 하나만 남기고 두 번째 큐로 옮긴 뒤 꺼내고 역할 교체 → 넣기 O(1), 꺼내기 O(n)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>배열 vs 연결 리스트</strong> <sub> · 11.11 · 자료구조 · 릴스 No.010</sub></summary>

- **배열**　메모리에 연속 저장, 조회 O(1), 중간 삽입 O(n)
- **연결 리스트**　노드가 값과 다음 노드 주소를 들고 흩어져 저장, 조회 O(n), 위치를 알면 삽입 O(1)
- **실무**　조회가 많으면 캐시 효율이 좋은 배열, 자바는 ArrayList 기본, 앞뒤로 자주 넣고 빼면 LinkedList 고려

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>인덱스란 무엇인가요?</strong> <sub> · 11.11 · 데이터베이스 · 릴스 No.009</sub></summary>

- **정의**　특정 컬럼의 값과 데이터 위치를 정렬해 따로 저장한 자료구조, 주로 B-Tree 구조로 풀 스캔 없이 바로 탐색
- **많이 걸면 안 되는 이유**　추가·수정·삭제마다 인덱스도 갱신해 쓰기가 느려지고 저장 공간 차지
- **효과 없는 경우**　성별처럼 값의 종류가 적은 컬럼은 걸러지는 데이터가 적음

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>트랜잭션과 ACID</strong> <sub> · 11.10 · 데이터베이스 · 릴스 No.008</sub></summary>

- **트랜잭션**　하나의 논리적 작업 단위로, 전부 성공하거나 전부 실패해야 하는 연산의 묶음
- **ACID**　원자성(전부 반영 또는 전부 취소), 일관성(규칙을 지키는 상태 유지), 격리성(동시 트랜잭션끼리 간섭 없음), 지속성(커밋된 결과는 영구 보존)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>REST API란 무엇인가요?</strong> <sub> · 11.09 · 네트워크 · 릴스 No.007</sub></summary>

- **정의**　자원은 URI로, 행위는 HTTP 메서드로 표현하는 아키텍처 스타일 (GET /users/1 조회, DELETE /users/1 삭제)
- **특징**　무상태성, 캐시 가능, 일관된 인터페이스
- **RESTful 설계**　URI는 명사·복수형·소문자, 단어 구분은 하이픈, 계층은 슬래시, 결과는 알맞은 상태 코드(200·201·404)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>쿠키와 세션의 차이는?</strong> <sub> · 11.08 · 네트워크 · 릴스 No.006</sub></summary>

- **쿠키**　브라우저에 저장되는 작은 데이터, 요청마다 자동 전송, 민감 정보를 직접 담으면 안 됨
- **세션**　사용자 정보는 서버에 저장하고 클라이언트엔 세션 ID만 쿠키로 전달, 사용자가 많을수록 서버 부담
- **JWT**　서명된 토큰을 클라이언트가 보관하는 무상태 방식, 확장은 쉽지만 강제 무효화가 어려워 짧은 만료 + 리프레시 토큰 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>주소창에 URL을 입력하면?</strong> <sub> · 11.08 · 네트워크 · 릴스 No.005</sub></summary>

- **요청 과정**　URL 해석 → DNS 조회로 IP 획득 → TCP 3-way handshake → (HTTPS면 TLS 핸드셰이크) → HTTP 요청
- **렌더링**　응답 HTML을 파싱해 DOM·CSSOM 생성 → 렌더링 후 화면 표시
- **DNS 동작**　브라우저·OS 캐시, hosts 파일 확인 → 로컬 DNS → 루트 → TLD → 권한 있는 DNS 순서로 조회 후 캐시

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>HTTP와 HTTPS의 차이는?</strong> <sub> · 11.07 · 네트워크 · 릴스 No.004</sub></summary>

- **HTTP**　데이터를 평문으로 전송해 도청·변조·위장 공격에 취약
- **HTTPS**　HTTP + TLS, 인증서로 서버 신원 검증, 암호화로 기밀성, 무결성 검사로 변조 방지
- **TLS 핸드셰이크**　Client/Server Hello로 암호 방식 결정 → 인증서 확인 → ECDHE로 같은 비밀값 계산 → 대칭키로 데이터 암호화

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>TCP와 UDP의 차이는?</strong> <sub> · 11.06 · 네트워크 · 릴스 No.003</sub></summary>

- **TCP**　3-way handshake로 연결하는 연결 지향형, 시퀀스 번호와 재전송으로 순서·신뢰성 보장, 흐름·혼잡 제어
- **UDP**　연결 과정 없는 비연결형, 신뢰성·순서는 보장하지 않지만 헤더가 작고 빠름
- **UDP 사용처**　영상 통화, 온라인 게임 같은 실시간 서비스, DNS 조회

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>컨텍스트 스위칭이란?</strong> <sub> · 11.06 · 운영체제 · 릴스 No.002</sub></summary>

- **정의**　CPU가 실행 중인 작업의 상태를 저장하고 다음 작업의 상태를 불러와 실행을 전환하는 과정
- **PCB**　레지스터, 프로그램 카운터 등 실행 정보를 저장, 전환 중엔 CPU가 일을 못 해 오버헤드 발생
- **스레드 전환이 더 빠른 이유**　메모리 공간을 공유해 주소 공간을 바꿀 필요가 없음, 프로세스 전환은 TLB가 비워지고 캐시 효율도 떨어짐

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/clapperboard.svg?color=%23688B85" width="18" height="18" alt="" /> <strong>프로세스와 스레드의 차이는?</strong> <sub> · 11.05 · 운영체제 · 릴스 No.001</sub></summary>

- **프로세스**　운영체제로부터 자원을 할당받아 실행 중인 프로그램, 각자 독립된 메모리 공간을 가짐
- **스레드**　프로세스 안에서 실행되는 흐름의 단위, 코드·데이터·힙은 공유하고 스택만 따로 가짐
- **멀티스레드 단점**　같은 자원에 동시 접근하면 데이터가 꼬여 동기화가 필요하고, 한 스레드 오류가 프로세스 전체에 영향을 줌

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>String, StringBuilder, StringBuffer의 차이는?</strong> <sub> · 11.04 · Java · 학습 노트</sub></summary>

- **String**　불변 객체라 문자열을 더할 때마다 새 객체 생성
- **StringBuilder**　가변 객체, 동기화가 없어 빠름 (단일 스레드)
- **StringBuffer**　가변 객체, synchronized로 스레드 안전하지만 상대적으로 느림

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>추상 클래스와 인터페이스의 차이는?</strong> <sub> · 11.03 · Java · 학습 노트</sub></summary>

- **추상 클래스**　단일 상속, 필드·생성자를 가질 수 있음, 공통 기능을 물려주는 is-a 관계
- **인터페이스**　다중 구현 가능, 상수만 가짐, 자바 8부터 default·static 메서드 지원, 할 수 있는 역할(can-do) 정의
- **선택 기준**　공통 상태와 구현을 공유하려면 추상 클래스, 역할과 규약을 정하려면 인터페이스

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>동적 계획법(DP)이란?</strong> <sub> · 11.02 · 알고리즘 · 학습 노트</sub></summary>

- **정의**　큰 문제를 작은 부분 문제로 나누고, 한 번 구한 결과를 저장해 재사용하는 방법
- **조건**　최적 부분 구조, 중복되는 부분 문제
- **방식**　Top-down(재귀 + 메모이제이션), Bottom-up(반복문 + 테이블), 피보나치를 O(2ⁿ)에서 O(n)으로 줄임

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>이진 탐색이란?</strong> <sub> · 11.01 · 알고리즘 · 학습 노트</sub></summary>

- **정의**　정렬된 배열에서 중간값과 비교해 탐색 범위를 절반씩 줄여 가는 방법, O(log n)
- **전제 조건**　데이터가 정렬되어 있어야 함
- **주의**　중간 인덱스는 (low + high) / 2 대신 low + (high - low) / 2로 계산해 오버플로 방지

</details>

<a id="log-2026-10"></a>

## 2026년 10월

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>퀵 정렬과 병합 정렬의 차이는?</strong> <sub> · 10.31 · 알고리즘 · 학습 노트</sub></summary>

- **퀵 정렬**　피벗 기준으로 나눠 정렬, 평균 O(n log n), 최악 O(n²), 추가 메모리가 적고 불안정 정렬
- **병합 정렬**　반으로 나눈 뒤 합치며 정렬, 항상 O(n log n), O(n) 추가 메모리, 안정 정렬
- **자바**　Arrays.sort는 기본형에 Dual-Pivot Quick Sort, 객체에 TimSort 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>BFS와 DFS의 차이는?</strong> <sub> · 10.30 · 알고리즘 · 학습 노트</sub></summary>

- **BFS**　가까운 노드부터 넓게 탐색, 큐 사용, 가중치 없는 그래프의 최단 거리에 유리
- **DFS**　한 경로를 끝까지 깊게 탐색, 스택이나 재귀 사용, 경로 탐색·백트래킹에 유리
- **시간 복잡도**　인접 리스트 기준 둘 다 O(V + E)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>SQL Injection과 방어 방법은?</strong> <sub> · 10.29 · 데이터베이스 · 학습 노트</sub></summary>

- **정의**　사용자 입력에 SQL 구문을 끼워 넣어 의도하지 않은 쿼리를 실행시키는 공격
- **방어**　PreparedStatement로 쿼리 구조를 미리 정하고 입력값은 파라미터로 바인딩해 데이터로만 처리
- **실무**　MyBatis는 ${} 대신 #{}, JPA는 파라미터 바인딩, 입력값 검증과 최소 권한 계정도 함께 적용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>B-Tree와 B+Tree의 차이는?</strong> <sub> · 10.28 · 데이터베이스 · 학습 노트</sub></summary>

- **B-Tree**　모든 노드에 키와 데이터를 저장
- **B+Tree**　데이터는 리프 노드에만 저장하고, 리프 노드끼리 연결 리스트로 이어짐
- **활용**　B+Tree는 범위 검색과 순차 탐색에 유리, MySQL InnoDB 인덱스가 B+Tree 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>낙관적 락과 비관적 락의 차이는?</strong> <sub> · 10.27 · 데이터베이스 · 학습 노트</sub></summary>

- **비관적 락**　충돌이 날 거라고 보고 먼저 락을 검 (SELECT ... FOR UPDATE), 충돌이 잦을 때 유리
- **낙관적 락**　충돌이 드물다고 보고 버전 컬럼으로 수정 시점에 충돌 확인, 실패하면 재시도
- **JPA**　@Version으로 낙관적 락, @Lock(PESSIMISTIC_WRITE)로 비관적 락

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>SQL과 NoSQL의 차이는?</strong> <sub> · 10.26 · 데이터베이스 · 학습 노트</sub></summary>

- **SQL(RDB)**　고정된 스키마, 테이블 간 관계, ACID 보장, 주로 수직 확장
- **NoSQL**　유연한 스키마, 수평 확장에 유리, 일관성보다 가용성을 택하는 경우가 많음
- **NoSQL 종류**　Key-Value(Redis), Document(MongoDB), Column(Cassandra), Graph(Neo4j)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>조인의 종류는?</strong> <sub> · 10.25 · 데이터베이스 · 학습 노트</sub></summary>

- **INNER JOIN**　양쪽 테이블에 모두 일치하는 행만
- **OUTER JOIN**　LEFT/RIGHT는 한쪽 테이블 전부 + 다른 쪽 일치하는 행(없으면 NULL), FULL은 양쪽 전부
- **기타**　CROSS JOIN(모든 조합), SELF JOIN(자기 자신과 조인)

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>트랜잭션 격리 수준이란?</strong> <sub> · 10.24 · 데이터베이스 · 학습 노트</sub></summary>

- **정의**　동시에 실행되는 트랜잭션끼리 서로의 변경을 얼마나 볼 수 있는지 정한 단계
- **단계**　READ UNCOMMITTED(Dirty Read) → READ COMMITTED(Non-Repeatable Read) → REPEATABLE READ(Phantom Read 가능) → SERIALIZABLE
- **트레이드오프**　높을수록 정합성은 좋아지고 동시 처리 성능은 떨어짐, MySQL InnoDB 기본은 REPEATABLE READ

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>HTTP/1.1, HTTP/2, HTTP/3의 차이는?</strong> <sub> · 10.23 · 네트워크 · 학습 노트</sub></summary>

- **HTTP/1.1**　Keep-Alive로 연결 재사용, 앞 요청이 막히면 뒤가 기다리는 HOL Blocking 문제
- **HTTP/2**　하나의 연결에서 여러 요청을 동시에 처리하는 멀티플렉싱, 헤더 압축, 바이너리 프레이밍
- **HTTP/3**　UDP 기반 QUIC으로 TCP 계층의 HOL Blocking 해결, 연결 수립도 빠름

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>로드 밸런싱이란?</strong> <sub> · 10.22 · 네트워크 · 학습 노트</sub></summary>

- **정의**　들어오는 트래픽을 여러 서버에 나눠 부하를 분산하고 장애에 대비하는 것
- **L4 vs L7**　L4는 IP·포트 기반 분산, L7은 URL·헤더·쿠키 등 요청 내용 기반 분산
- **분산 방식**　라운드 로빈, 최소 연결, IP 해시

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>CORS란?</strong> <sub> · 10.21 · 네트워크 · 학습 노트</sub></summary>

- **동일 출처 정책**　브라우저는 프로토콜·호스트·포트가 다른 출처의 응답 접근을 막음
- **CORS**　서버가 Access-Control-Allow-Origin 등의 헤더로 다른 출처의 요청을 허용하는 방식
- **Preflight**　단순 요청이 아니면 브라우저가 OPTIONS 요청을 먼저 보내 허용 여부를 확인

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>HTTP 상태 코드는?</strong> <sub> · 10.20 · 네트워크 · 학습 노트</sub></summary>

- **2xx·3xx**　성공(200 OK, 201 Created, 204 No Content), 리다이렉트(301, 302, 304)
- **4xx·5xx**　클라이언트 오류(400, 401, 403, 404, 409), 서버 오류(500, 502, 503)
- **401 vs 403**　401은 인증 안 됨(로그인 필요), 403은 인증은 됐지만 권한 없음

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>3-way handshake와 4-way handshake란?</strong> <sub> · 10.19 · 네트워크 · 학습 노트</sub></summary>

- **3-way**　SYN → SYN+ACK → ACK로 양쪽이 통신 준비가 됐음을 확인하고 연결 수립
- **4-way**　FIN → ACK → FIN → ACK로 양쪽이 각자 데이터 전송을 끝내고 연결 종료
- **TIME_WAIT**　늦게 도착하는 패킷 처리와 마지막 ACK 유실에 대비해 잠시 대기

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>OSI 7계층이란?</strong> <sub> · 10.18 · 네트워크 · 학습 노트</sub></summary>

- **정의**　네트워크 통신을 7단계로 나눈 모델 (물리 → 데이터 링크 → 네트워크 → 전송 → 세션 → 표현 → 응용)
- **주요 계층**　네트워크 계층은 IP·라우팅, 전송 계층은 TCP/UDP, 응용 계층은 HTTP·DNS
- **장점**　문제 발생 지점을 찾기 쉽고 계층별로 독립적으로 변경 가능, 실제 인터넷은 TCP/IP 4계층 모델 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>동기/비동기, 블로킹/논블로킹의 차이는?</strong> <sub> · 10.17 · 운영체제 · 학습 노트</sub></summary>

- **동기/비동기**　작업 결과를 호출한 쪽이 직접 기다려 처리하는지(동기), 완료 알림·콜백으로 받는지(비동기)
- **블로킹/논블로킹**　호출한 함수가 제어권을 바로 돌려주는지 여부
- **조합**　두 개념은 별개라 비동기+논블로킹, 동기+블로킹 등 조합이 가능

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>페이지 교체 알고리즘은?</strong> <sub> · 10.16 · 운영체제 · 학습 노트</sub></summary>

- **정의**　메모리가 가득 찼을 때 어떤 페이지를 내보낼지 정하는 방법
- **종류**　FIFO(먼저 들어온 것), LRU(가장 오래 사용 안 한 것), LFU(사용 횟수가 가장 적은 것), OPT(앞으로 가장 오래 안 쓸 것, 이론상 최적)
- **실제**　구현 가능하면서 성능이 좋은 LRU 계열을 주로 사용

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>가상 메모리와 페이징이란?</strong> <sub> · 10.15 · 운영체제 · 학습 노트</sub></summary>

- **가상 메모리**　실제 메모리보다 큰 주소 공간을 제공하고, 필요한 부분만 메모리에 올리는 기법
- **페이징**　메모리를 고정 크기 페이지/프레임으로 나누고 페이지 테이블로 주소 변환, 외부 단편화 없음
- **페이지 폴트**　필요한 페이지가 메모리에 없으면 디스크에서 가져옴

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>뮤텍스와 세마포어의 차이는?</strong> <sub> · 10.14 · 운영체제 · 학습 노트</sub></summary>

- **뮤텍스**　하나의 스레드만 임계 구역에 들어가게 하는 락, 락을 건 스레드만 해제 가능
- **세마포어**　카운터 값만큼 여러 스레드의 동시 접근 허용, 소유 개념 없이 다른 스레드도 해제 가능
- **차이**　카운터가 1인 이진 세마포어는 뮤텍스와 비슷하지만 소유권 유무가 다름

</details>

<details>
<summary><img src="https://api.iconify.design/lucide/notebook-pen.svg?color=%239B795F" width="18" height="18" alt="" /> <strong>교착 상태(Deadlock)란?</strong> <sub> · 10.13 · 운영체제 · 학습 노트</sub></summary>

- **정의**　둘 이상의 프로세스가 서로가 가진 자원을 기다리며 무한히 멈춰 있는 상태
- **발생 조건**　상호 배제, 점유와 대기, 비선점, 순환 대기 (4가지 모두 만족해야 발생)
- **해결**　예방(조건 하나를 깨기), 회피(은행원 알고리즘), 탐지 후 회복

</details>
