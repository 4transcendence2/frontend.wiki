# 필요 데이터 (게임 기능 제외)

|기능|데이터 예시|코멘트|
|--|--|--|
|친구리스트 요청|친구 리스트 배열<br>[<br>{<br>username: string,<br>status: string<br>},<br>...<br>]|이거 두항목만 받으면 됩니다! 나머지는 username으로 프로필 api 사용하면 돼서, 혹시 친구 업데이트가 이 부분일까요? 소켓 사용하는??|
|dm리스트 요청|dm 리스트 배열|리스트 노출에서는 우선 {`username`, `마지막 메시지`}만 띄우긴 합니다|
|채팅방 참여중인 유저|유저 리스트 배열|`username`과 `cert(owner/admin/participant)` 그 외 차단 상태 같은 정보 필요|

소켓/api 어떻게 사용하실지 몰라서 일단 필요한 데이터 적었습니다!


- createChatRoomResult roomId 추가 요청
- 참여중인 방 입장 시 updateChatRoom 요청
- 채팅방 생성 후 참여중인 방 입장시 본인 채팅이 안보이는 현상