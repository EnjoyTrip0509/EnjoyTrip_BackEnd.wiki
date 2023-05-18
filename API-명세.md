* User
  
  1. 로그인
      * req uri: POST /user/login
      * req: {id, password}
      * res: 
        * 로그인 성공 : 
          { userInfo: {id, name, email, joindate, isAdmin}, access-token, refresh-token, 
 message: "success" }
        * 가입하지 않은 사용자 : { message: "fail" }
        * 오류 : {userInfo:{id, name, email, joindate, isAdmin}, access-token, refresh-token, message}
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

* Address

  1. 시도 리스트 받아오기
      * req uri: GET /address/sido
      * req:
      * res: [{sidoCode, sidoName} ... ]
  2. 구군 리스트 받아오기
      * req uri: GET /address/sido/{sidoCode}
      * req:
      * res: [{gugunCode, gugnName, sidoCode} ... ]

***

* Attraction

  1. 위치 기반 관광지 검색 
      * req uri: GET /attraction/search
      * req: {sidoCode, contentTypeId, gugunCode}
      * res: [{contentId, contentTypeId, title, addr1, firstImage, latitude, longitude} ... ]
  2. 관광지 상세 정보 조회
      * req uri: GET /attraction/{contentId}
      * req: 
      * res: {contentId, contentTypeId, title, addr1, firstImage, latitude, longitude}