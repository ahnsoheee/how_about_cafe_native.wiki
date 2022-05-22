|Description|Method|URI|Body|
|---|---|---|---|
|회원가입|POST|/user/signup|{ "user_id": "test", <br> "pw": "1234!@#$a",  <br> "user_name": "yamyam"}|
|로그인|POST|/user/signin|{"user_id": "test", <br>"pw": "12341234"}
|토큰 인증|POST|/user/auth|eyJhbGciOiJIUzI1NiJ9.<br>eyJleHAiOjE2Mzk5MzIxNTIsIm<br>lhdCI6MTYzOTkyODU1MiwidXNlc<br>l9pZCI6InRlc3QzIn0.YxUMqdF3<br>7vZBjaL0v_qoID8uj82KdNIJrQKZ8SpFkSQ|
|회원탈퇴|PATCH|/user/{user_name}/delete||
|닉네임 수정|PATCH|/user/{user_name}/edit/name|yamyam|
|카페 등록|PATCH|/cafe|{"cafe_name": "펠른",<br>"addr": "서울 마포구 성미산로22길 18 A'동 1층 펠른"}|
|카페 검색|GET|/cafe?query={query}&order={order}||
|리뷰 등록|POST|/review|{"cafe_id": 30,<br>"user_id": "test",<br>"star": 4,<br>"content": "리뷰 등록하기"}
|카페 리뷰 조회|GET|/cafe/{cafe_id}/review||
|내가 쓴 리뷰 조회|GET|/review?user_id={user_id}||
|리뷰 삭제|PATCH|/review/{review_id}/delete||
|리뷰 조회|GET|/review/{review_id}||