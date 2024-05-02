# API 명세서

<aside>
💡 완성된 와이어프레임을 기반으로 프론트엔드와 백엔드가 데이터를 주고 받을 API를 설계합니다

</aside>

```
swaagerAPI : https://valuewith.site/swagger-ui.html#/
서버 url : https://tweaver.site -> https://valuewith.site
```

[[인증 API 명세 (auth)](https://www.notion.so/86f91d485c3f4fc49e1c913b4037f46f?pvs=21)](https://www.notion.so/86f91d485c3f4fc49e1c913b4037f46f?pvs=21)

[[유저 API 명세 (users)](https://www.notion.so/0a0a75d3fff54b4884b5d1aff76bdadd?pvs=21)](https://www.notion.so/0a0a75d3fff54b4884b5d1aff76bdadd?pvs=21)

[[그룹 API 명세 (groups)](https://www.notion.so/90d95f61c5b94eaa9086c1d79caae722?pvs=21)](https://www.notion.so/90d95f61c5b94eaa9086c1d79caae722?pvs=21)

[[채팅 API 명세 (chat)](https://www.notion.so/3bfaecbc87854391ad22f1cf24255646?pvs=21)](https://www.notion.so/3bfaecbc87854391ad22f1cf24255646?pvs=21)

## WebSocket 접속

채팅 연결: `{tweaver_url}/chat`

메시지 발신: `/pub` + WebSocket API

메시지 수신: `/sub/chat/room/{chatRoomId}`

[[WebSocket API 명세 (message)](https://www.notion.so/6ee7465533bd4f26a74601423d2d8b39?pvs=21)](https://www.notion.so/6ee7465533bd4f26a74601423d2d8b39?pvs=21)

## 추가기능

[[포스트(여행 후기) API](https://www.notion.so/485d63ff47bb4d589cc844370f94ac8e?pvs=21)](https://www.notion.so/485d63ff47bb4d589cc844370f94ac8e?pvs=21)

[[달력 API](https://www.notion.so/b9d106d2477e4ed29c3b37c53dd857d4?pvs=21)](https://www.notion.so/b9d106d2477e4ed29c3b37c53dd857d4?pvs=21)

[[마이라운지](https://www.notion.so/26373cddd97248299cd149de0e161e59?pvs=21)](https://www.notion.so/26373cddd97248299cd149de0e161e59?pvs=21)

[[그룹 북마크](https://www.notion.so/9e396c15556e49bd9ce12678de10cf12?pvs=21)](https://www.notion.so/9e396c15556e49bd9ce12678de10cf12?pvs=21)

[[그룹 API 명세 (groups) - 추가기능에 따른 수정 ](https://www.notion.so/62532716150c49e581658916c13081fb?pvs=21)](https://www.notion.so/62532716150c49e581658916c13081fb?pvs=21)

# **api response, request 설명**

[[User API Statement](https://www.notion.so/bace94c5dd23424ebeb4718c44d0d581?pvs=21)](https://www.notion.so/bace94c5dd23424ebeb4718c44d0d581?pvs=21)

[[GroupGroup API Statement](https://www.notion.so/4da2cb82a4e8459bb54b915c8d88afe8?pvs=21)](https://www.notion.so/4da2cb82a4e8459bb54b915c8d88afe8?pvs=21)

[[추천경로 API Statement](https://www.notion.so/e2b62614b8064af6b5e1043d7ea41eaa?pvs=21)](https://www.notion.so/e2b62614b8064af6b5e1043d7ea41eaa?pvs=21)