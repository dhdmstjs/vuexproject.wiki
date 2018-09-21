1. SPA의 forced update 방법에 대한 조사 및 구현

<img width="573" alt="screen shot 2018-09-20 at 9 49 29 pm" src="https://user-images.githubusercontent.com/24529218/45854012-222fe480-bd1f-11e8-8823-61b5df7dd1fd.png">

example:
` <link rel=stylesheet href=https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css?v=1.0> `


2. Bootstrap과 Webpack을 이용한 번들링 최적화
- 번들링 시 Bootstrap의 특정 components만 포함되도록 하기 (e.g. include modal only)
- Bootstrap의 scss 및 customized scss를 함께 컴파일하기

<img width="460" alt="screen shot 2018-09-20 at 9 51 36 pm" src="https://user-images.githubusercontent.com/24529218/45854063-628f6280-bd1f-11e8-82fb-e8617ff9a56c.png">

to check webpack works in terminal run webpack 


3. Vuex 스터디 및 샘플 코드 구현
- Vuex에 state를 저장할 경우 발생할 수 있는 문제점에 대해서 예상하고 이를 극복할 수 있는 코드 구현하기
(hint. state의 초기화 원인)

<img width="493" alt="screen shot 2018-09-20 at 9 49 49 pm" src="https://user-images.githubusercontent.com/24529218/45854020-2cea7980-bd1f-11e8-80d1-4d700b6a5b5e.png">

problem with vuex state = when page reloads the state is returned to original state (aka. not sticky) 
solution= use vue-persistedstate 


4. Express에 AWS 패키지를 추가하여 S3에 파일 업로드 및 업로드된 파일의 URL을 RDS에 저장하기
vuexproject/src/AddTicket - file can be uploaded -> sent to server vuexserver/exproutes/ticket.route.js
function in line 32 will upload file to s3 bucket and return the url location
this will then be returned to the client (res.json(data)) and then can be saved to server 

RDS database not implemented. my computer has a problem with sql db connection (problem i have had in previous projects too). instead Mongodb was implemented. 


5. Axios와 같은 HTTP 통신 모듈에 있는 interceptor에 대한 스터디 및 샘플 코드 구현

<img width="493" alt="screen shot 2018-09-20 at 9 49 49 pm" src="https://user-images.githubusercontent.com/24529218/45854020-2cea7980-bd1f-11e8-80d1-4d700b6a5b5e.png">
