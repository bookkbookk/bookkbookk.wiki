## 어떤 문제가 있었나요?

아래 이미지는 JwtFilter에서 Access Token을 추출하고 검증하는 로직입니다. 여기서 Jwt를 파싱하는 과정 중에 예외가 발생하면 에러 메세지를 담은 HttpResponse를 보냅니다.<br/>

<img width="800" alt="JwtFilter Authentication" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/cf4ebafd-11e1-4e6e-9dd8-936e6eabfd86">

<br/>

이 코드의 2번쨰 줄에 있는 `httpServletResponse.sendError(HttpStatus.UNAUTHORIZED.value(), "로그인이 필요합니다.");` 메서드가 실행되어 에러 메세지가 전송되면 아래 이미지처럼 Response Body가 만들어집니다.

<br/>

<img width="400" alt="JwtFilter Error Response Body" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/628e6987-5e9e-4966-8d78-0fb2a8abe3ea">

<br/>

보시면 status, error는 의도한 대로 잘 들어갑니다. 다만  파라미터 `로그인이 필요합니다.`는 Body에 없습니다.

저는 이 msg 파라미터가 전달 되지 않는 현상이 문제라고 생각했고 이를 고쳤습니다.

<br/>
<br/>

## 왜 문제라고 생각했나요?

저는 2가지 이유에서 이 상황이 문제라고 생각했습니다.

1. 같은 예외 상태여도 예외가 발생한 지점이 다를 수 있습니다.

<img width="800" alt="JwtFilter Unauthorized" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/cab0c6a8-58c5-4286-bf54-863bc9ba9e64">

보시면 `Unauthorized` 에외를 발생하는 부분이 2곳입니다. 지금 Error Response에 있는 정보만으로는 어느 부분에서 예외가 발생했는지 알 수 없습니다. 만약 인증 작업에서 예상치 못한 `Unauthorized` 응답이 발생하면 코드의 어느 부분에서 처리 됐는지 알기 힘듭니다.

2. 예외 메세지의 형식이 스프링이 자동으로 보내는 형식과 같아 개발자가 처리한 예외인지, 개발자가 미처 발견하지 못한 예외인지 알 방법이 없습니다.

서버에서 예외를 잡아서 처리하지 않으면 스프링에서 자동으로 아래와 같이 HttpResponse Body가 생성됩니다.

<img width="400" alt="JwtFilter Error Response Body" src="https://github.com/bookkbookk/bookkbookk/assets/115922748/2f939509-8918-4b3c-8be9-07d54e7ae1ea">

## 문제를 해결한 과정을 설명해 주세요

## 결과를 알려주세요.