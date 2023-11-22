## 동작 흐름
![image](https://github.com/bookkbookk/bookkbookk/assets/111998760/b7b7cec2-9a87-42f5-95a5-18f906fbf1cd)

## 구현 과정
- 유저에게 별도로 회원 정보를 입력받지 않고 바로 백엔드 API 서버에서 OAuth Service Provider의 Resource Server로부터 회원 정보를 받아 회원가입 잔행
  - DB에 전달 받은 유저 정보를 저장

## 핵심 내용 [🔗 Code Link](https://github.com/bookkbookk/bookkbookk/blob/main/fe/src/pages/Auth.tsx)
- 보안 상 백엔드 서버와 Resource Server가 통신하는 것이 더 안전하다고 판단
- Service Provider로부터 유저 정보를 전달받았다고 하더라도 사용자 경험 측면에서 그대로 저장하기보다 정보를 받아온 유저 정보를 기반으로 정보를 수정할 수 있도록 안내
- 프론트에서 인증 처리를 위한 페이지를 Redirect URI로 등록한 페이지에서 로그인 API 요청 
  - authCode, OAuth Service Provider와 함께 백엔드 서버에 로그인 요청
- 기존 유저인지 새로운 유저인지 판별할 수 있도록 응답을 받아 이에 따라 최초 로그인한 유저인 경우에는 SignUp 페이지로, 기존 유저인 경우에는 Main 페이지로 라우팅 처리