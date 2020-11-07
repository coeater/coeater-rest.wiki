### 중요사항
- 모든 request는 http request로 이루어집니다.
- jwt는 request header의 `AUTHORIZATION`항목에 `jwt YOUR-TOKEN-HERE`의 넣어줍니다.
- 예를들자면, `jwt eyJ0eXAiOiJKV1QiLJIUzI1NiJ9.eyJpc3MiOijb20vand0XwidXNlcklbG9wZXJ0In0.WE5fMufM0NDCto1pQwDIqo2w`와 같이 됩니다.
- `jwt`뒤에 띄어쓰기 하나있습니다.


### URLs

##### User : /api/users/...

| URL               |          GET          |   POST    |      PUT       |  DELETE  |
| :---------------- | :-------------------: | :-------: | :------------: | :------: |
| register/         |          uid로 유저 정보 받기     | 회원가입  |       x        | 회원탈퇴 |
| {int:pk}/         |  특정 User 정보 받기  |     x     | User 정보 수정 |    x     |
| {int:pk}/friend/  | 특정 User의 친구 목록 |     x     |       x        |    x     |
| {int:pk}/history/ | 특정 User의 매칭 기록 |     x     |       x        |    x     |
| friend/           |  사용자의 친구 목록   | 친구 추가 |   친구 삭제    |    x     |
| friend/wait/           |  친구 요청 목록   | x |   x    |    x     |
| history/          |  사용자의 매칭 기록   | 기록 추가 |   기록 삭제    |    x     |



##### Match : /api/match/...

| URL                  |      GET       |                          POST                          |            PUT             |           DELETE           |
| -------------------- | :------------: | :----------------------------------------------------: | :------------------------: | :------------------------: |
| invited/             | 받은 초대 목록 |                           x                            |             x              |             x              |
| invitation/          | 보낸 초대 목록 | 대상 초대<br />/ 초대코드 만들기<br />/초대코드로 참가 |             x              |             x              |
| invitation/{int:pk}/ | 해당 초대 상황 |                           x                            | 요청 수락<br />/ 수락 확인 | 요청 거절<br />/ 초대 취소 |



### Objects

- user manage object
  - uid: string
  - jwt: string
  - code: string
  - nickname: string
  - profile : string // "/media/profile/filename.jpg" 형태
- user object
  - id: number
  - code: string
  - nickname: string
  - created: datetime
  - profile : string // "/media/profile/filename.jpg" 형태
- friend object
  - user object와 동일
- friend list object
  - id: number
  - owner: user object
  - count: number
  - friends: list of user object // 받은 친구요청 목록
  - requests : list of user object // 보낸 친구요청 목록
- history object
  - friend object와 동일
- history list object
  - id: number
  - owner: user object
  - count: number
  - friends: list of user object // 함께한 친구 목록
- invitation object
  - id : number
  - room_code: string
  - owner: user object
  - target: user object, nullable
  - accepted: boolean, nullable
  - checked: boolean
  - created: datetime
  - inviter(dummy) : number
  - invitee(dummy) : number



###  JSON

##### User : /api/users/...

| URL               | Method | Request                          | Response              |
| ----------------- | ------ | -------------------------------- | --------------------- |
| register/?uid=string     | GET    | uid=string                       | `user manage object`  |
| register/         | POST   | uid: string<br/>nickname: string<br/>profile?: image file | `user manage object`  |
|                   | DELETE | x                                | x                     |
| {int:pk}/         | GET    | x                                | `user object`         |
|                   | PUT    | nickname?: string<br/>profile?: image file                 | `user object`         |
| {int:pk}/friend/  | GET    | x                                | `friend list object`  |
| {int:pk}/history/ | GET    | x                                | `history list object` |
| friend/           | GET    | x                                | `friend list object`  |
|                   | POST   | id: number<br/>or<br/>code: string                | `friend object`       |
|                   | PUT    | id: number                | x                     |
| friend/wait/           | GET    | x                                | `friend list object`  |
| history/          | GET    | x                                | `history list object` |
|                   | POST   | id: number                | `history object`      |
|                   | PUT    | id: number                | x                     |



##### Match : /api/match/...

| URL                               | Method | Request             | Response                 |
| :-------------------------------- | ------ | ------------------- | ------------------------ |
| invited/                          | GET    | x                   | `invitation object list` |
| invitation/                       | GET    | x                   | `invitation object list` |
| _생성_                            | POST   | (id: number) | `invitation object`      |
| _참가_                            | POST   | room_code: string        | `invitation object`      |
| invitation/{int:pk}/              | GET    | x                   | `invitation object`      |
| _초대 받은 상태일 때_             | PUT    | x                   | `invitation object`      |
| _owner인데 target이 승락 했을 때_ | PUT    | x                   | `invitation object`      |
| _owner인데 target이  거절했을 때_ | PUT    | x                   | x                        |
| _owner일 때_                      | DELETE | x                   | x                        |
| _초대 받은 상태일 때_             | DELETE | x                   | `invitation object`      |

