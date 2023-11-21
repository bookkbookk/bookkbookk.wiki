## 문제 상황
1. 페이지 진입 시 로그인 상태 초기화를 위해 저장된 리프레쉬 토큰의 만료 여부 체크 필요
- 모든 요청마다 interceptor를 활용하여 access token 만료 시 refresh token으로 access token 재발급 하도록 구현
- 만료된 refresh token으로 토큰 재발급을 요청할 때 문제가 발생 << 
2. 로그인 여부 상태에 따라 유저 정보 요청 및 초기화 진행

## 해결 과정
1. 이전 프로젝트에서 페이지 진입 시 로그인 상태 검증을 
- refresh token의 만료 시점을 응답으로 함께 전달 받고, 전역 상태 초기화 시 만료 여부를 체크

// point: 무엇을 기준으로 언제 어디서 권한 검증을 할 것이냐
// 

이전 코드
```ts
export const checkTokenExpiration = () => {
  const expirationTime = localStorage.getItem("expirationTime");
  const isValidToken =
    !!expirationTime && Date.now() < parseInt(expirationTime, 10);

  return isValidToken;
};
```

```ts
const isLoginAtom = atom<boolean>(checkTokenExpiration());
```

2. 이전 프로젝트에서는 유저 권한과 상태 관련 데이터 요청을 진행하는 UserProvider 컴포넌트를 App에서 직접 실행
- 유저의 권한 검증 이후 유저 정보 초기화

<details>
<summary>📌 이전 코드</summary>

```ts
import { useUserInfoQuery } from "@api/user/queries";
import { useToast } from "@hooks/useToast";
import { useEffect } from "react";
import {
  useIsLoginValue,
  useSetAddresses,
  useSetCurrentAddressId,
  useSetMember,
} from "store";

export default function UserProvider() {
  const isLogin = useIsLoginValue();

  const setMember = useSetMember();
  const setAddresses = useSetAddresses();
  const setCurrentAddressId = useSetCurrentAddressId();

  const { toast } = useToast();

  const [memberResult, memberAddressResult] = useUserInfoQuery({
    enabled: isLogin,
  });

  useEffect(() => {
    if (memberResult.isSuccess) {
      setMember(memberResult.data);
    }
    if (memberResult.isError) {
      toast({
        type: "error",
        title: "유저 정보 조회 실패",
        message: "유저 정보를 조회하는데 실패했습니다. 새로고침 해주세요.",
      });
    }
  }, [memberResult, setMember, toast]);

  useEffect(() => {
    if (memberAddressResult.isSuccess) {
      const userAddressesInfo = memberAddressResult.data;
      setAddresses(userAddressesInfo);

      const isFirstUser = !userAddressesInfo.length;

      // 기존 유저인 경우에만 로컬스토리지에 저장된 값을 확인하여 기본 주소 설정
      if (isFirstUser) {
        return;
      }

      const userAddressIDs = userAddressesInfo.map((address) => address.id);
      const storageID = localStorage.getItem("currentAddressId");

      const lastVisitedAddressId = userAddressIDs.includes(Number(storageID))
        ? storageID
        : userAddressIDs[0];

      setCurrentAddressId(Number(lastVisitedAddressId));
    }

    if (memberAddressResult.isError) {
      toast({
        type: "error",
        title: "유저 주소 조회 실패",
        message: "유저 주소를 조회하는데 실패했습니다. 새로고침 해주세요.",
      });
    }
  }, [memberAddressResult, setAddresses, setCurrentAddressId, toast]);

  return null;
}
```
	
</details>

<details>
<summary>📌 개선 코드</summary>

```ts
<Route
      loader={reissueAccessToken}
      path={ROUTE_PATH.home}
      element={<Root />}>
      <Route
        path={ROUTE_PATH.home}
        loader={userLoader}
        element={<UserProvider />}>
```


```ts
import { setAccessToken } from "@api/fetcher";

export default function Root() {
  const setIsLogin = useSetIsLogin();
  const accessToken = useLoaderData();

  useEffect(() => {
    if (typeof accessToken === "string") {
      setAccessToken(accessToken);
      setIsLogin(true);
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  return <Outlet />;
}
```

```ts
export default function UserProvider() {
  const memberInfo = useLoaderData();
  const setMember = useSetMember();

  useEffect(() => {
    setMember({
      type: "INIT",
      payload: memberInfo as Member,
    });
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  return <Outlet />;
}
```
	
</details>