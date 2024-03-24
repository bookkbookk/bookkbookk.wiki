## 어떤 문제가 있었나요?

아래 이미지는 JwtFilter에서 Access Token을 추출하고 검증하는 로직입니다. 여기서 Jwt를 파싱하는 과정 중에 예외가 발생하면 에러 메세지를 담은 HttpResponse를 보냅니다.<br/>

<img width="800" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/cf4ebafd-11e1-4e6e-9dd8-936e6eabfd86">

<br/>

이 코드의 2번쨰 줄에 있는 `httpServletResponse.sendError(HttpStatus.UNAUTHORIZED.value(), "로그인이 필요합니다.");` 메서드가 실행되어 에러 메세지가 전송되면 아래 이미지처럼 Response Body가 만들어집니다.

<br/>

<img width="400" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/628e6987-5e9e-4966-8d78-0fb2a8abe3ea">

<br/>

보시면 status, error는 의도한 대로 잘 들어갑니다. 다만 `로그인이 필요합니다.` 파라미터는 Body에 없습니다.

저는 이 msg 파라미터가 전달 되지 않는 현상이 문제라고 생각했고 이를 고쳤습니다.

<br/>
<br/>

## 왜 문제라고 생각했나요?

저는 2가지 이유에서 이 상황이 문제라고 생각했습니다.

<br/>

### 1. 같은 예외 상태여도 예외가 발생한 지점이 다를 수 있습니다.

<img width="800" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/cab0c6a8-58c5-4286-bf54-863bc9ba9e64">

보시면 `Unauthorized` 에외를 발생하는 부분이 2곳입니다. 지금 Error Response에서는 msg 파라미터가 입력되지 않기에 어느 부분에서 예외가 발생했는지 알 수 없습니다. 만약 인증 과정 중에서 예상치 못한 `Unauthorized` 응답을 본다면 코드의 어느 부분에서 처리 됐는지 알기 힘듭니다.

<br/>

### 2. 개발자가 처리한 예외인지, 개발자가 미처 발견하지 못한 예외인지 알기 힘듭니다.

서버에서 예외를 잡아서 처리하지 않으면 아래와 같이 스프링에서 자동으로 HttpResponse Body가 생성됩니다.

<img width="400" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/2f939509-8918-4b3c-8be9-07d54e7ae1ea">

JwtFilter에서도 같은 형식의 Response Body를 보내줍니다. 그렇기에 예외 메세지의 형식만 보고선, 서버에서 예외를 처리하고 알려주는 기능을 하는 메세지인지 서버에서 예상 못한 오류를 맞닥뜨려 발생한 메세지인지 확인하기가 어렵습니다. 프론트 입장에서는 메세지 마다 백엔드에 물어봐야 하기에, 추가적인 커뮤니케이션 비용이 발생합니다. 

<br/>
<br/>

## 문제를 해결한 과정을 설명해 주세요

### 왜 `sendError()` 메서드가 의도한대로 동작하지 않을까? `HttpServletReesponse` 클래스에서 해결할 수는 있을까?

먼저, 저는 `HttpServletResponse.sendError()` 메서드가 msg 파라미터를 사용하지 못하는지 궁금했습니다. 그리고 가능한 HttpServletResponse의 메서드를 사용하여 예외를 처리하는 방향으로 문제를 해결하려고 했습니다. 이미 구현된 기능을 쓰는 것이 기능을 만드는 것보다 효율적이니까요.

<img width="800" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/5085b4c8-57f2-4a00-940e-84846cac20bd">

위의 이미지는 `HttpServletResponse` 클래스의 `sendError()` 메서드의 Javadoc입니다. 이 글에서 주의 깊게 보셔야 할 부분은 아래와 같습니다.

> 이 메소드는 `Content-Type`으로 'applicatoion/json'이 아니라 'text/html'을 지정합니다. <br/>
> `msg` 파라미터는 Response Body에 추가될 메세지가 아니라 예외 처리를 위해 만들어진 html 주소입니다. 

그렇기 때문에 `sendError()` 메서드는 제가 의도한 방향으로 작동하지 않았습니다. 그리고 `HttpServletResponse` 클래스를 보니 제가 원하는 방식(msg를 body에 추가하는 방식)으로 에러를 다루는 메서드는 없었습니다.

결국 저는 메서드를 만들어야 했습니다.

<br/>

### 예외 다루는 메서드를 어떻게 만들까?

저는 이 문제를 **에러 메세지의 획일화**로 해결했습니다.

스프링 내부에서 발생하는 예외들은 ApiException 클래스를 상속받아서 만듭니다. 그리고 이 ApiException은 ApiExceptionHandler라는, RestControllerAdvice 클래스에서 처리합니다. 그리고 처리했을 때 메세지는 아래와 같이 보냅니다.

<img width="300" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/8be79114-e1ec-4c6f-bfcd-65a798aecd1c">

JwtFilter에서도 이 형식으로 메세지를 보낸다면 예외를 성공적으로 처리 했음을 알릴 수 있고, body의 `message` 필드를 통해 예외가 생긴 원인을 알릴 수 있습니다.
그렇기에 저는 ApiException을 상속받아서 JwtFilter에서 사용하는 예외를 만들고, ApiExceptionHandler와 같은 형식의 예외 메세지를 만들어 보내는 것으로 문제를 해결했습니다.

<br/>
<br/>

## 결과를 알려주세요.

- JwtFilter에서 Access Token 검증 로직

  <img width="800" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/3eab2ea5-2d33-45e5-9224-8356ad8e14c4">

- writeErrorResponse 메소드
  
  <img width="800" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/41d890f9-5470-413b-baad-ac7c860f1dad">

- 테스트 결과

  <img width="400" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/7775920d-c946-47f9-a2b2-61f03e45c098">




