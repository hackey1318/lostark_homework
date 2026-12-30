# 로아 2부 주간 숙제표

로스트아크 Open API로 원정대 캐릭터와 전투력을 불러와 2부 주간 골드 레이드(벨가르딘·세르카·지평의 성당, 주 2종)를 체크박스로 관리하는 정적 웹페이지입니다.

- 별도 서버 없이 **GitHub Pages**에서 바로 실행됩니다.
- API 키와 체크 기록은 코드에 저장되지 않고 **사용자 본인의 브라우저(localStorage)**에만 저장됩니다.
- **다계정 지원**: API 키 1개로 여러 계정 탭을 추가해 계정별 원정대·골드 6캐릭·주간 체크를 독립 관리하고 전체 합산 골드를 확인할 수 있습니다.
- 매주 수요일 오전 6시(KST)가 지나면 모든 계정의 주간 완료 체크가 자동 초기화됩니다.

## GitHub Pages로 배포하는 방법

1. GitHub에서 **New repository**를 눌러 새 저장소를 생성합니다. (예: `lostark-raid-tracker`, Public 권장)
2. 이 폴더 안의 `index.html`과 `README.md` 파일을 저장소 최상단에 업로드(**Add file → Upload files → Commit changes**)합니다.
3. 저장소 상단의 **Settings → Pages**로 이동합니다.
4. **Build and deployment** 아래의 **Branch**를 `main`, 폴더를 `/ (root)`로 선택하고 **Save**를 누릅니다.
5. 1~2분 후 생성되는 `https://<본인아이디>.github.io/<저장소이름>/` 링크를 브라우저로 열거나 지인에게 공유합니다.

## 사용 방법

1. [로스트아크 Open API 개발자 센터](https://developer-lostark.game.onstove.com/)에서 본인의 API 키를 발급받습니다.
2. 상단 API 연동 창에 **API 키**와 **대표 캐릭터명**을 입력하고 **원정대 불러오기**를 누릅니다.
3. 레이드 칸 전체를 클릭해 완료 처리하고, 필요 시 우측 **더보기** 버튼이나 상단 **레이드 편성** 모드로 구성을 조정합니다.
