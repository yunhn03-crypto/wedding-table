# wedding-table

TILTED HANNAM 행사 배치도·식순 단일 페이지(`index.html` 약 2,400줄). Firebase Realtime DB, Cloudinary 업로드 위젯, Google Fonts 사용.

- 이 파일은 tilted-wedding-manager의 `public/planner/`로 복사되어 앱 안에서도 쓰인다(`scripts/sync-planner.cjs`). 화면 구조·id를 바꾸면 그쪽 연결 코드도 확인한다.
- 빌드·테스트 없음. 완료 기준: 브라우저에서 페이지를 열어 바꾼 기능을 직접 확인(스크린샷)하고 콘솔 오류가 없을 것.
- `cloudinary.config.js`에는 공개 값(cloud name, unsigned preset)만 둔다. API secret을 넣지 않는다.
- 커밋: 짧은 영어 명령문 (예: `Show 식순 by default`)
