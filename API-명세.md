* User
  
  1. 로그인
      * req uri: POST /user/login
      * req: {id, password}
      * res: {access-token, refresh-token, message}
  2. 회원가입
      * req uri: POST /user/join
      * req: {id, name, password, email}
      * res: {message}
  3. 로그아웃
      * req uri: GET /user/logout/{userid}
      * req:
      * res: {message}
  4. 회원 정보 상세 조회
      * req uri: GET /user/info/{userid}
      * req: 
      * res: {userInfo:{id, name, email, joinDate}, message}
  5. 회원 정보 수정 (BE 수정 필요)
      * req uri: PUT /user/modify
      * req: 
        * header: {access-token}
        * body: {id, name, password, email} 
      * res: {userInfo, message}
  6. access token 재발급 (BE 수정 필요)
      * req uri: POST /user/refresh
      * req: 
        * header: {refresh-token}
        * body: {id} 
      * res: {access-token, message}


***

* Attraction

  1. 시도 데이터 받아오기 (BE 수정 필요 - AddressController로 따로 뺄 예정)
      * req uri: GET /attraction/init
      * req:
      * res: {sidos}
  2. 구군 데이터 받아오기 (BE 수정 필요 - AddressController로 따로 뺄 예정
      * req uri: GET /attraction/gugun
      * req: {sidoCode}
      * res: {guguns}
  3. 위치 기반 관광지 검색 
      * req uri: GET /attraction/search
      * req: {sidoCode, contentTypeId, gugunCode}
      * res: {attractions}