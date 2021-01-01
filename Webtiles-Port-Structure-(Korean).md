![NWP](https://user-images.githubusercontent.com/58779799/103437567-7ea73b80-4c6c-11eb-9e15-60fedd789e16.png)

넷핵은 다양한 환경의 포팅을 지원하기 위해서 [넷핵 게임의 공통된 부분(넷핵 코어) 부분](https://github.com/NetHack/NetHack/tree/NetHack-3.6/src)과 [포팅용 코드 부분](https://github.com/NetHack/NetHack/tree/NetHack-3.6/win)이 나뉘어져 있습니다.

본 프로젝트는 게임 플레이 녹화를 위해 [ttyrec](https://en.wikipedia.org/wiki/Ttyrec)를 사용하고 [dgamelaunch](https://github.com/paxed/dgamelaunch)를 통한 원격 쉘 플레이 지원을 구현하기 위해 [NetHack의 tty 포팅 코드](https://github.com/NetHack/NetHack/tree/NetHack-3.6/win/tty)에 웹 플레이용 확장 코드(Unix Domain Socket을 이용한 Webtiles Server와의 통신, 게임 데이터 추출 전송, 키 입력 핸들링)을 삽입하여 넷핵 코어의 수정 없이 win/webtiles 에 해당되는 웹 타일용 넷핵 포팅을 만들고 있습니다.

NetHack Webtiles Port는 JSON 포맷으로(json-c 사용) Webtiles Server와 UDP UDS(Unix Domain Socket)으로 데이터 교환을 하고
이를 통해 게임 데이터를 사용자에게 전송하고(Webtiles Port → Webtiles Server → User) 사용자가 입력한 키 입력은 게임에 적용해주는 역할을 합니다.