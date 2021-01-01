![WEB](https://user-images.githubusercontent.com/58779799/103437927-7fda6780-4c70-11eb-8071-7aa6fda20e33.png)

본 프로젝트의 웹은 최종 사용자의 뷰 역활을 하는 부분으로, WebSocket 통신을 통해 Webtiles Server에서 게임 데이터(캐릭터 스텟, 타일 정보, 기타 인게임 정보)를 받아 화면에 표시하고 사용자의 입력은 Webtiles Server 전송하여 Remote NetHack Play가 가능하게 해줍니다.

SiteUI, GameUI를 핸들링 하는 부분이 나뉘어져 있으며 HTML5 Canvas & WebGL Framework인 [Phaser](https://phaser.io/)를 사용하여 타일 부분을 렌더링하고 있습니다.