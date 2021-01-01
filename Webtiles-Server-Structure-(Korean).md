![NWS](https://user-images.githubusercontent.com/58779799/103437852-d4311780-4c6f-11eb-9e32-2e6548e113a8.png)

Webtiles Server는 일종의 중계 서버로 사용자의 요청을 받아 게임을 시작하면 넷핵을 실행하고 실행된 넷핵 인스턴스와 UDS 통신을 수립합니다.
UDS 통신에서 게임 데이터는 최종적으로 사용자에게 WebSocket으로 전달되게 되고, WebSocket으로 받은 사용자의 키 입력 요청은 다시 UDS 통신을 통해 넷핵 인스턴스에 전달합니다. Node.js 기반으로 HTTP, UDS, WebSocket 세 서버의 결합체입니다.

[DCSS Webtiles](https://crawl.develz.org/wordpress/webtiles-architecture)의 Tornado 웹 서버 부분과 유사합니다