## 어떤 문제가 있었나요?
Refresh Token을 JwtFilter에서 인증 검증을 하면서 Access Token을 검증할 때와 Refresh Token을 검증 할 떄 동일한 예외를 발생시키게 되었습니다.

``` java
if (checkGetWhiteList(httpServletRequest) || checkLoginWhiteListLogin(httpServletRequest)) {
        chain.doFilter(request, response);
        return;
    }

    String authorization = httpServletRequest.getHeader("Authorization");
    if (authorization == null) {
        writeErrorResponse(new NoAuthorizationHeaderException(), httpServletResponse);
        return;
    }
    if (!authorization.startsWith("Bearer ")) {
        writeErrorResponse(new BearerPrefixNotIncludedException(), httpServletResponse);
        return;
    }

    String token = authorization.substring("Bearer ".length());
    try {
        jwtProvider.validateToken(token);
    } catch (IllegalArgumentException e) {
        writeErrorResponse(new TokenNotIncludedException(), httpServletResponse);
        return;
    } catch (MalformedJwtException | SecurityException e) {
        writeErrorResponse(new MalformedTokenException(), httpServletResponse);
        return;
    } catch (ExpiredJwtException e) {
        writeErrorResponse(new TokenExpiredException(), httpServletResponse);
        return;
    }
```

위의 코드는 Access Token을 JwtFilter에서 검증하는 코드입니다. `Authorization` 헤더에 토큰이 있는지 확인하고, 토큰을 파싱해봐서 위조됐는지 만료됐는지 확인합니다.

그리고 Refresh Token도 



## 왜 문제라고 생각했나요?

## 문제를 해결한 과정을 설명해 주세요.

## 결과를 알려주세요