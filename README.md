# YonSki 참여신청

모나용평리조트 2027 원정(1/16–17, 1/23–24, 2/20–21) 참여신청 페이지입니다.
회원은 회차별로 참여 일정(당일치기·1박·2박), 교통편(자차·대중교통·카풀), 숙소, 프로그램을 골라 저장하고,
프로그램별 참여자·숙소 예약 현황·신청자 명단을 바로 볼 수 있어요. 로그인 없이 이름만 입력합니다.

- `index.html` 참여신청 페이지 (화면과 동작)
- `results.html` 참여 현황 페이지 (읽기 전용: 날짜별 참여자, 숙박, 교통·카풀, 숙소, 프로그램, 전체 요약). 주소 끝에 `?demo`를 붙이면 예시 데이터로 볼 수 있어요.
- `config.js` Firebase 연결 설정 (처음 한 번 채워야 함)
- `firestore.rules` 저장소 보안 규칙

## 처음 설정하기 (약 10분)

1. **Firebase 프로젝트 만들기**: <https://console.firebase.google.com> 에서 구글 계정으로 로그인 → 프로젝트 추가 (이름 예: `yonski`, 애널리틱스는 꺼도 됨).
2. **Firestore 켜기**: 왼쪽 메뉴 빌드 → Firestore Database → 데이터베이스 만들기 → 위치 `asia-northeast3 (서울)` → 프로덕션 모드로 시작.
3. **보안 규칙 넣기**: Firestore → 규칙 탭에서 기존 내용을 지우고 `firestore.rules` 내용을 붙여 넣은 뒤 게시.
4. **웹 앱 등록**: 프로젝트 설정(톱니바퀴) → 내 앱 → `</>` 웹 아이콘 → 앱 이름 입력 → 등록. 나오는 `firebaseConfig` 값들을 `config.js`에 그대로 옮겨 적기.
5. **GitHub Pages 켜기**: 저장소 Settings → Pages → Source: Deploy from a branch → 브랜치 선택, 폴더 `/ (root)` → Save. 1–2분 뒤 `https://hwarum2.github.io/YonSki/` 주소가 생깁니다.
6. 주소를 카톡방에 공유하면 끝.

## 알아둘 점

- 링크를 아는 사람은 누구나 신청·수정·삭제할 수 있어요 (이름 기반, 로그인 없음). 장난이 걱정되면 나중에 카카오 로그인을 붙일 수 있어요.
- Firebase 무료(Spark) 요금제 한도(하루 읽기 5만, 쓰기 2만 회) 안에서 충분히 쓸 수 있어요.
- 일정은 토·일 당일, 1박(금→토, 토→일, 일→월), 2박(금→일, 토→월)이에요. 바꾸려면 `index.html`과 `results.html`의 `PLANS`, `firestore.rules`의 plan 목록을 함께 고치면 됩니다.
