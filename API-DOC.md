**[API DOC]**

# 1. USER
***

### GET [http://20.214.190.113:5050/users](http://20.214.190.113:5050/users/1)/:userId
* userId를 통해 특정 단일 유저 정보를 조회한다.
* 응답예시

![스크린샷 2023-01-13 오전 12 02 51](https://user-images.githubusercontent.com/113375908/212209607-e9c7677f-ca11-4703-aeb6-6abfc3fdf88a.png)



### GET [http://20.214.190.113:5050/users/](http://20.214.190.113:5050/users/1):userId/balance
* userId의 토큰과 이더 잔액을 조회한다.
* 응답예시

![스크린샷 2023-01-13 오전 12 03 20](https://user-images.githubusercontent.com/113375908/212209829-b93e70af-9396-44ae-94a8-103dc2dcc5bc.png)





### GET [http://20.214.190.113:5050/users](http://20.214.190.113:5050/users/1)/:userId/nfts/?offset={offset}&limit={limit}
* userId가 소유한 모든 nft 정보를 조회한다.
* pagenation을 고려하여 offset과 limit 값을 query로 받고, 둘 중 하나라도 없을 경우 전체 데이터를 응답값으로 보낸다.
* 입력예시

![스크린샷 2023-01-11 오후 8 52 57](https://user-images.githubusercontent.com/113375908/212210386-4f946d9c-e353-42a3-97cf-472a5f5aecc1.png)
* 응답예시

![스크린샷 2023-01-11 오후 5 19 43](https://user-images.githubusercontent.com/113375908/212210451-85e09d7c-20fc-475f-be2e-ab38bc74c4c6.png)



### GET [http://20.214.190.113:5050/users/](http://20.214.190.113:5050/users/1):userId/posts/?offset={offset}&limit={limit}
*  userId가 작성한 모든 post 정보를 조회한다.
* pagenation을 고려하여 offset과 limit값을 query로 받고, 둘 중 하나라도 없을 경우 전체 데이터를 응답값으로 보낸다.
* 입력예시(포스트맨 기준)

![스크린샷 2023-01-11 오후 8 53 59](https://user-images.githubusercontent.com/113375908/212210784-2f5e59e4-51e1-40a2-af56-f5c89b3f5ce7.png)
* 응답예시

![스크린샷 2023-01-11 오후 5 20 49](https://user-images.githubusercontent.com/113375908/212210905-387d5749-5c15-4338-a887-bc958f4fa2ce.png)



### POST [http://20.214.190.113:5050/users](http://20.214.190.113:5050/users/1)/join
* 회원가입을 한다.
* 내부 동작은 다음과 같다.
    1. db에 email이 존재하는지 검사한다.
    2. web3 계정을 생성한다.
    3. 웰컴 eth, erc20, nft를 지급받는다.
    4. db를 갱신한다.
    5. 갱신된 db 결과를 응답으로 준다.
* 입력 예시
```
{
    "email":"user3Email@test.com",
    "password":"user3password",
    "nickname":"user3nickname"
}
```
* 응답 예시
```
{
    "id": 3,
    "email": "user3Email@test.com",
    "password": "user3password",
    "wallet_account": "0xF4f6a43FEB947606DB4eaAA131328994Cf3b029b",
    "eth": "10000000000000000",
    "login_provider": "local",
    "nickname": "user3nickname",
    "erc20": "10000000000000000",
    "wallet_pk": "0xb1a4db77c0b02ce9702231529344e4188cd45336d013b3db60cd959aeb1e1d7b",
    "updatedAt": "2023-01-07T14:59:06.055Z",
    "createdAt": "2023-01-07T14:59:05.772Z"
}
```



### POST [http://20.214.190.113:5050/users/](http://20.214.190.113:5050/users/1)login
* 로그인 한다.
* 로그인을 호출하면 응답으로 accessToken을 돌려준다.
* 쿠키에는 refreshToken을 보내준다.

![Untitled (1)](https://user-images.githubusercontent.com/113375908/212211357-7021d8b5-8431-4021-b624-e2d48c96c1d1.png)
* 받은 accessToken을 헤더의 ‘Authorization’에 삽입해서 요청하면 서버는 토큰을 파싱해서 인증해준다.



### GET http://20.214.190.113:5050/users/newAccessToken
* 쿠키에 저장된 refreshToken이 있으면 새로운 accessToken을 발행해준다.
* 응답예시

![Untitled (2)](https://user-images.githubusercontent.com/113375908/212211577-b6aede91-bfca-4706-8bb6-76fac14e4a2e.png)



### PUT http://20.214.190.113:5050/users/:userId/updateuser
* 유저 정보 수정. 비밀번호와 닉네임만 변경 가능.
* 유저 id 값을 req.params 로 넣고, req.body에 password 와 nickname 입력.  
* 네이버 로그인의 경우 닉네임 변경만 가능하며, 로컬 로그인의 경우 비밀번호와 닉네임 모두 혹은 둘 중 하나만 변경도 가능하다.
* 권한 인증 과정이 있기 때문에 req.headers.authorization 에 액세스 토큰이 보내주어야 한다.
* 입력예시(포스트맨 기준)

![스크린샷 2023-01-11 오후 10 05 54](https://user-images.githubusercontent.com/113375908/212211677-d395cc29-d6b5-40b0-972c-9413ba88bba3.png)
* 응답예시

![스크린샷 2023-01-11 오후 10 06 18](https://user-images.githubusercontent.com/113375908/212211703-5083b1fa-1c76-4df2-ab6a-25440b2de73e.png)

***

# 2. POST