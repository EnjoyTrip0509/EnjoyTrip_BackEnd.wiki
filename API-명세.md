* User
  
  1. 로그인
      * req uri: POST /user/login
      * req: {id, password}
      * res: 
        * 로그인 성공: { userInfo: {id, name, email, joindate, isAdmin}, access-token, refresh-token, 
 message: "success" }
        * 사용자 정보가 없는 경우: { message: "fail" }
      * status: 
        * 로그인 성공: 202
        * 사용자 정보가 없는 경우: 202 
        * 오류 발생: 500

  2. 회원가입
      * req uri: POST /user/join
      * req: {id, name, password, email}
      * res: 
        * 회원가입 성공: { message: "success" }
      * status: 
        * 회원가입 성공: 202
        * 오류 발생: 500

  3. 로그아웃
      * req uri: GET /user/logout/{userid}
      * req:
      * res:
        * 로그아웃 성공:  { message: "success" }
      * status: 
        * 로그아웃 성공: 202
        * 오류 발생: 500

  4. 회원 정보 상세 조회
      * req uri: GET /user/info/{userid}
      * req:
        * header: {refresh-token} 
      * res: 
        * 조회 성공: {userInfo:{id, name, email, joinDate}, message: "success" }
        * 토큰이 만료된 경우: { message: "fail" }
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500

  5. 회원 정보 수정 
      * req uri: PUT /user/modify
      * req: 
        * header: {access-token}
        * body: {id, name, email, password} 
      * res: 
        * 수정 성공: {userInfo: {id, name, email, joinDate, isAdmin}, message: "success" }
        * 토큰이 만료된 경우: { message: "fail" }
      * status: 
        * 수정 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500

  6. access token 재발급 
      * req uri: POST /user/refresh
      * req: 
        * header: {refresh-token}
        * body: {id} 
      * res: 
        * 갱신 성공: {access-token, message}
      * status: 
        * 갱신 성공: 202
        * 사용 불가능한 토큰의 경우: 401

  7. 회원 가입 시 아이디 중복 체크
      * req uri: GET /user/checkId/{userid}
      * req: 
        * header: {refresh-token}
      * status: 
        * 사용 가능한 아이디인 경우: 202
        * 이미 존재하는 아이디인 경우: 409

  8. 회원 탈퇴
      * req uri: GET /user/delete/{userid}
      * req: 
      * res: 
        * 탈퇴 성공: { message: "success" }
        * 토큰이 만료된 경우: { message: "fail" }
      * status: 
        * 탈퇴 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500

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
      * req uri: POST /attraction/search
      * req: 
        * 서치 바 검색: {sidoCode, contentTypeId, gugunCode, pageNo: 0}
        * 페이지 검색: {sidoCode, contentTypeId, gugunCode, pageNo}
      * res: 
        * 서치 바 검색: {resultCount, attractions: [{contentId, contentTypeId, title, addr1, firstImage, latitude, longitude} ... ]}
        * 페이지 검색: {attractions: [{contentId, contentTypeId, title, addr1, firstImage, latitude, longitude} ... ]}
  2. 관광지 상세 정보 조회
      * req uri: GET /attraction/{contentId}
      * req: 
      * res: {contentId, contentTypeId, title, addr1, firstImage, latitude, longitude, overview}
  3. 핫 플레이스 조회
      * req uri: GET /attraction/hotplace
      * req: 
      * res: [{contentId, title, addr1, firstImage} ... ]

***

* Plan

  1. 사용자의 전체 여행 계획 목록 조회
      * req uri: GET /plan/{userid}
      * req: 
        * header: {access-token}
      * res: [{id, title, userId, startDate, endDate} ... ]
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  2. 여행 계획 추가
      * req uri: POST /plan
      * req: 
        * header: {access-token}
        * body: {title, userId, startDate, endDate}
      * res: 
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  3. 여행 계획 삭제
      * req uri: DELETE /plan/{planId}
      * req: 
        * header: {access-token} 
      * res: 
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  4. 여행 계획 상세 조회
      * req uri: GET /plan/view/{planId}
      * req: 
        * header: {access-token}
      * res: {title, userId, startDate, endDate, locations: [{id, contentId, day, order, planId} ...]}
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  5. 여행 계획 일별 장소 조회
      * req uri: GET /plan/view/{planId}/{day}
      * req: 
      * res: 
        * header: {access-token}
        * body: [{id, contentId, day, order, planId, attraction: { contentId, contentTypeId, title, addr1, firstImage, latitude, longitude, overview }}... ]
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  6. 여행 계획 수정
      * req uri: PUT /plan
      * req: 
        * header: {access-token}
        * body: {id, title, userId, startDate, endDate, locations: [{id, contentId, day, order, planId} ...]}
      * res: 
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  7. 여행 계획에 장소 추가
      * req uri: POST /plan/location
      * req: 
        * header: {access-token}
        * body: {contentId, planId, day}
      * res: 
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500
  8. 여행 계획에서 장소 삭제
      * req uri: DELETE /plan/location/{locationId}
      * req: 
        * header: {access-token}
      * res: 
      * status: 
        * 조회 성공: 202
        * 토큰이 만료된 경우: 401 
        * 오류 발생: 500