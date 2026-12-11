X99 개발자 센터 설치 안내

1) GitHub 저장소 https://github.com/X99-gg/X99 에서 Add file > Create new file을 선택합니다.
2) 파일 경로를 X99-Developer/index.html 로 입력하고, 제공된 index.html 전체 내용을 붙여 넣어 커밋합니다.
3) 기존 Render 서버의 server.js를 이번에 제공한 수정본으로 교체합니다. 이 수정본은 관리자 로그인을 UID+비밀키 둘 다 확인하도록 바꿉니다.
4) Render 서비스의 Environment에서 다음 두 변수를 설정합니다.
   ADMIN_UID = 관리자 UID (기존 브라우저에서 발급된 UID 중 하나를 사용)
   ADMIN_SECRET = 충분히 긴 임의의 비밀 문자열
   이미 ADMIN_UID / ADMIN_SECRET이 있다면 값을 확인하고, 새 비밀키를 설정하면 이전 키는 더 이상 로그인에 쓸 수 없습니다.
5) Render가 재배포를 마치면 https://x99-gg.github.io/X99/X99-Developer/ 로 접속합니다.
6) 로그인 화면에 Render에 설정한 ADMIN_UID와 ADMIN_SECRET을 입력합니다.

중요:
- 관리자 UID는 이 사이트에서 새로 만드는 값이 아니라 Render 환경 변수에 등록한 값입니다.
- ADMIN_SECRET을 HTML이나 GitHub에 넣지 마세요.
- 이 사이트는 현재 코인 지급과 쿠폰 생성/삭제를 지원합니다.
- 사용자 UID 변경은 제공하지 않습니다.
- 게임 전체 잠금/해제는 현재 서버와 게임 화면에 기능이 연결되어 있지 않아 아직 지원하지 않습니다.
- 수정 전 기존 server.js를 백업하세요. 실제 Render/Neon 환경 테스트는 배포 후 진행해야 합니다.
