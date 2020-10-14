## Users

#### User

첫 앱 실행 시에, `uid`와 `nickname`을 제출하여 User instance를 생성하는 것이 전제입니다.

`uid`와 `nickname`을 제출하면, 그에 따라 `jwt`와 `code`를 서버에서 생성하여 field에 입력합니다.

code는 유저 고유 코드로, 친구 추가에 쓰일 수 있습니다.

 - `id : Number`

   ​	-> 식별자의 역할. 코드 상에는 없지만, 자동으로 추가되는 필드.

 - `created : Date`

   ​	-> 가입날짜입니다. 자동으로 현재시간으로 생성됩니다.

 - `uid : Char[300]`

   ​	-> firebase id를 저장합니다. required field입니다.

 - `jwt : Char[300]`

   ​	-> jwt를 저장합니다. required로 구현되어있진 않지만, 가입시 자동 생성되므로 항상 null이 아닙니다.

   ​	-> HS256로 암호화 되어있습니다.

 - `code : Char[10]`

   ​	-> 고유 유저 코드입니다. uuid4로 구현되어있습니다.

 - `nickname : Char[20]`

   ​	-> 사용자의 별명입니다. 20글자 제한입니다.

 - `is_active, is_admin, is_superuser, is_staff : Boolean`

   ​	-> Django 내부적으로 쓰이는 필드입니다.

#### Friend

friend 테이블은 유저와 유저를 1:1로 연결합니다.

User A와 B가 있을 때, {owner: A, friend: B}는 DB에 있지만 {owner: B, friend: A}는 없는 경우 친구 승락 대기 중으로 판단할 수 있습니다. 코드상으로는 구현되어있지 않습니다.

- `id : Number`

  ​	-> 식별자의 역할입니다. 코드 상에는 없지만, 자동으로 추가되는 필드입니다.

- `created : Date`

  ​	-> 생성날짜입니다. 자동으로 현재시간으로 생성됩니다.

- `owner : User`

  ​	-> 친구를 신청한 유저입니다.

- `target : User`

  ​	-> 친구를 신청받은 유저입니다.

#### History

history 테이블은 유저와 유저를 1:1로 연결합니다.

User A와 B에 대한 새로운 History tuple을 생성 시 {owner: A, target: B}와 {owner:B, target: A}를 동시에 생성하는 것을 원칙으로 합니다.

이는 A가 B에 대한 history를 삭제해도 B의 A에 대한 history가 남아있게 하기 위해서입니다.

**각 Attribute에 대한 내용은 Friend와 유사하므로 생략합니다.**

- `id : Number`
- `created : Date`
- `owner : User`
- `target: User`



## Match

#### Invitation

Invitation table은 유저간의 초대시스템에 쓰이는 table입니다.

초대받은 유저가 accept를 하고, 초대한 유저가 check를 함으로써 초대가 성사됩니다.

즉, `accepted`와 `checked`가 모두 `True`일 경우, 매칭이 성사되었다고 판단합니다.

`code`는 unique하게 정해지므로 `room ID` 와 친구초대 코드로 활용할 수 있습니다. 



- `id : Number`

  ​	-> 식별자의 역할입니다. 코드 상에는 없지만, 자동으로 추가되는 필드입니다.

- `room_code : Char[10]`

  ​	-> 고유 초대 코드입니다. uuid4[:5]로 구현되어있습니다.

- `inviter: User`

  ​	-> 초대를 시작한 유저입니다.

- `invitee: User`

  ​	-> 초대의 대상이 된 유저입니다. `Null`이 될 수 있으며, 이 경우 `room_code`를 이용한 초대를 했다고 판단합니다.

- `accepted: NullableBoolean`

  ​	-> 대상의 승낙여부입니다. `default=Null`이고 이 경우 아직 대상이 확인하지 않았다고 판단합니다.

- `checked: Boolean`

  ​	-> 초대를 시작한 유저가 상대의 승낙여부를 확인했는지 나타냅니다. `default=False`입니다.