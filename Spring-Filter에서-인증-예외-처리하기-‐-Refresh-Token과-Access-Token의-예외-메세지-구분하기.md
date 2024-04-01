## 어떤 문제가 있었나요?
Refresh Token을 JwtFilter에서 인증 검증을 하면서 Access Token을 검증할 때와 Refresh Token을 검증 할 떄 동일한 예외를 발생시키게 되었습니다.

``` java
// Whitelist 체크
if (checkGetWhiteList(httpServletRequest) || checkLoginWhiteListLogin(httpServletRequest)) {
    chain.doFilter(request, response);
    return;
}

// Authorization Header에 있는 Access Token 추출
String authorization = httpServletRequest.getHeader("Authorization");
if (authorization == null) {
    writeErrorResponse(new NoAuthorizationHeaderException(), httpServletResponse);
    return;
}
if (!authorization.startsWith("Bearer ")) {
    writeErrorResponse(new BearerPrefixNotIncludedException(), httpServletResponse);
    return;
}

// 추출한 Access Token을 검증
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

위의 코드는 Access Token을 JwtFilter에서 검증하는 코드입니다. Access Token을 JWT(Json Web Token)로 주고 받기 때문에 `Authorization` 헤더에 토큰이 있는지 확인하고, 토큰을 디코딩하면서 위조됐는지, 만료됐는지 확인합니다.

그리고 Refresh Token도 JWT로 구현했기 때문에 Refresh Token 또한 검증이 필요합니다. 그리고 저는 이 책임을 JwtFilter에 맡기려 했습니다. JWT 관련 기능을 한 곳에 모아 놓는 것이 코드 유지보수에 좋다는 것이 이유입니다. 

이 때 Refresh Token을 `jwtProvider.validateToken()` 메서드를 사용하여 검증하려고 하기 떄문에 Access Token과 같은 예외가 발생합니다.


## 왜 문제라고 생각했나요?

위 상황이 문제인 이유는 **예외 메세지를 보고 예외가 일어난 이유를 확정할 수 없기 떄문**입니다.

Refresh Token을 검증하는 코드를 짠다면 아마 아래와 같이 짤 것 입니다.
```java
Cookie[] cookies = httpServletRequest.getCookies();
String refreshToken = null;

// Http Request의 Cookie에서 Refresh Token 추출
if (cookies == null) {
    writeErrorResponse(new TokenNotIncludedException(), httpServletResponse);
    return;
}
for (Cookie cookie : cookies) {
    if (cookie.getName().equals("refreshToken")) {
        refreshToken = cookie.getValue();
    }
}

// 추출한 Refresh Token 검증
try {
    jwtProvider.validateToken(refreshToken);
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
Refresh Token의 검증 로직은 Access Token의 검증 로직과 똑같습니다. 예외 종류도 같습니다. 

그래서 Refresh Token을 검증하다 발생한 `MalformedJwtException`과 Access Token을 검증하다 발생한 `MalformedJwtException`은 같은 예외 메세지를 보냅니다. 

**예외 메세지를 받는 프론트 입장에서는 예외 메세지를 보고 Access Token 문제인지, Refresh Token 문제인지 구별할 수 없기애,** 저희는 이 문제를 고치려 했습니다.
 
## 문제를 해결한 과정을 설명해 주세요.

저는 이 문제를 풀기 위해 3가지 방법을 생각해 보았습니다.

1. Access Token과 Refresh Token 경우를 구분하여 서로 다른 예외를 발생시킨다.
2. Access Token과 Refresh Token 경우를 구분하지 않고 같은 예외를 날리지만, 두 경우를 구분하는 필드를 추가한다.
3. Refresh Token을 JWT가 아닌 다른 String으로 교체한다.

### 1. Access Token과 Refresh Token 경우를 구분하여 서로 다른 예외를 발생시킨다.

경우를 구분하여 다른 예외를 던지는 것은 그리 효과적인 방법은 아니라고 생각합니다.

예를 들어 위의 코드에서 `jwtProvider.validateToken()`메서드에서 `MalformedJwtException`이 발생했을 때, Access Token의 경우는 `MalformedAccessTokenException', Refresh Token의 경우 `MalformedRefreshTokenException'을 매개 변수로 해서 `writeErrorResponse()` 메서드가 실행된다고 가정해봅시다.

그렇다면 두 경우의 예외 메세지는 아래와 같이 구분될 것 같습니다.

- Access Token의 경우(Http Status: 401)

```json
{
    "status": "UNAUTHORIZED",
    *"message": "Access Token의 형식이 잘못되었습니다."
}
```

- Refresh Token의 경우(Http Status: 401)

```json
{
    "status": "UNAUTHORIZED",
    *"message": "Refresh Token의 형식이 잘못되었습니다."
}
```

이렇게 Response Body를 만들어 보낸다면, 구별을 할 수 있습니다. `message` 필드의 값으로 가능합니다. 

다만, 프론트의 입장에서는 `message` 필드를 파싱해야 하는 번거로움이 있습니다. 또한 `message` 필드는 예외에 관하여 개발자에게 알려주는 상세 정보라는 느낌이 강하다고 생각하여 `message`를 가지고 코드를 짜는 것은 어색합니다.


### 2. Access Token과 Refresh Token 경우를 구분하지 않고 같은 예외를 날리지만, 두 경우를 구분하는 필드를 추가한다.

이 방법은 예외 클래스에 새로운 필드를 넣고 그 필드를 예외 메세지에 포함해서 예외 종류를 구별하는 겁니다. 

예를 들어 위의 코드에서 `jwtProvider.validateToken()`메서드에서 `MalformedJwtException`이 발생했을 때, 같은 예외가 발생하지만 예외 메세지는 구별이 가능합니다.

- Access Token의 경우(Http Status: 401)

```json
{
    *"code": 4011,
    "status": "UNAUTHORIZED",
    "message": "잘못된 형식의 토큰입니다."
}
```

- Refresh Token의 경우(Http Status: 401)

```json
{
    *"code": 4012,
    "status": "UNAUTHORIZED",
    "message": "잘못된 형식의 토큰입니다."
}
```

이렇게 `code`라는 필드를 추가하고 각 상황에 맞는 code를 넣어주면 원활한 소통이 가능합니다.(물론 `code`에 대해서는 협의를 해야합니다.)

3. Refresh Token을 JWT가 아닌 다른 String으로 교체한다.

저는 Refresh Token을 JWT가 아닌 다른 String으로 변경한다면, UUID로 구현하려고 했습니다. 유일성을 보장하기 위함입니다.

이렇게 UUID로 Refresh Token을 만들고 이를 DB에 저장한다면 JwtFilter에서 검증할 대상이 없습니다.

따라서 JwtFilter에서 Refresh Token 검증 로직을 가질 이유가 없습니다.

하지만 이렇게 구현 방식을 변경하면 DB에 많은 부담이 갑니다.

JwtFilter에서 Refresh Token을 검증하지 않는다면, DB에 Refresh Token이 있는지 조회하는 방식으로 검증을 하게 됩니다.

만약, 어떤 사람이 악의를 품고 변조된 Refresh Token을 Http Request에 담아서 여러번 요청을 보내면 이 요청들은 곧장 DB의 부하로 이어집니다.


### 그래서 어떤 방법을 선택했나요?

저는 장단점을 고려해서 2번 방법(토큰 종류에 상관없이 같은 예외를 던지지만 필드를 추가하여 토큰을 구별)을 선택했습니다. 2번 방법은 DB에 3번 방법에 비해서 부하를 줄일 수 있고, 1번 방법에 비교해서 `code`로 통신하기에 자연스럽기 떄문입니다.

그리고 `code` 필드는 하드 코딩을 피하기 위해 `TokenError` enum을 생성해서 예외를 발생할 때 enum을 넣어 주는 방식으로 구현하기로 결정했습니다.


## 결과를 보여주세요

- `JwtFilter.validateAccessToken()` 메서드

```java
private boolean validateAccessToken(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse)
        throws IOException {
    String authorization = httpServletRequest.getHeader(HttpHeaders.AUTHORIZATION);

    if (authorization == null) {
        writeErrorResponse(new NoAuthorizationHeaderException(), httpServletResponse);
        return false;
    }
    if (!authorization.startsWith(BEARER_PREFIX)) {
        writeErrorResponse(new BearerPrefixNotIncludedException(), httpServletResponse);
        return false;
    }

    String accessToken = authorization.substring(BEARER_PREFIX.length());
    if (redisService.isAccessTokenPresent(accessToken)) {
        writeErrorResponse(new AccessTokenIsInBlackListException(), httpServletResponse);
        return false;
    }

    try {
        jwtProvider.validateToken(accessToken);
    } catch (IllegalArgumentException e) {
        writeErrorResponse(new TokenNotIncludedException(TokenError.ACCESS_TOKEN), httpServletResponse);
        return false;
    } catch (MalformedJwtException | SecurityException e) {
        writeErrorResponse(new MalformedTokenException(TokenError.ACCESS_TOKEN), httpServletResponse);
        return false;
    } catch (ExpiredJwtException e) {
        writeErrorResponse(new TokenExpiredException(TokenError.ACCESS_TOKEN), httpServletResponse);
        return false;
    }
    return true;
}
```

- `JwtFilter.validateRefreshToken()` 메서드
```java
private boolean validateRefreshToken(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse) throws IOException {
    Cookie[] cookies = httpServletRequest.getCookies();
    String refreshToken = null;

    if (cookies == null) {
        writeErrorResponse(new TokenNotIncludedException(TokenError.REFRESH_TOKEN), httpServletResponse);
        return false;
    }
    for (Cookie cookie : cookies) {
        if (cookie.getName().equals("refreshToken")) {
            refreshToken = cookie.getValue();
        }
    }

    try {
        jwtProvider.validateToken(refreshToken);
    } catch (IllegalArgumentException e) {
        writeErrorResponse(new TokenNotIncludedException(TokenError.REFRESH_TOKEN), httpServletResponse);
        return false;
    } catch (MalformedJwtException | SecurityException e) {
        writeErrorResponse(new MalformedTokenException(TokenError.REFRESH_TOKEN), httpServletResponse);
        return false;
    } catch (ExpiredJwtException e) {
        writeErrorResponse(new TokenExpiredException(TokenError.REFRESH_TOKEN), httpServletResponse);
        return false;
    }
    return true;
}
```

- `TokenError` enum
```java
public enum TokenError {
    
    ACCESS_TOKEN(4011), REFRESH_TOKEN(4012);

    private final int code;

    TokenError(int code) {
        this.code = code;
    }

    public int getCode() {
        return this.code;
    }
}
```

- Access Token의 검증 오류 시 Http Response Body(Http Status: 401)

<img width=300 src="https://github.com/bookkbookk/bookkbookk/assets/115922748/b0f67ba5-6370-4d90-a9ff-c2d7d2e75ca9">

- Refresh Token의 검증 오류시 Http Response Body(Http Status: 401)

<img width=300 src="https://github.com/bookkbookk/bookkbookk/assets/115922748/88b5f793-9ae3-4c48-a7c4-006248dd826a">


