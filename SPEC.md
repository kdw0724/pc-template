# SPEC (프로젝트 지도) — pc-template v2.0 (순수 PC 데스크톱 전용)
완료 단계: [v2.0 완료] webview-template 설정 모달·동기화 로직을 Python GUI로 포팅

## 파일 역할
- main.pyw: 전체 앱. 상단바(버전+새로고침, ⚙ 설정, ✕ 종료) + 빈 본문 프레임 + 설정 창
  (customtkinter 다크 UI, 미설치 시 tkinter 다크 폴백)
- requirements.txt: customtkinter (선택, 없으면 자동 폴백)
- SPEC.md: 이 파일

## 설정 창 구조 (webview-template의 #settings 모달과 동일한 3섹션)
1. 비공개 저장소 동기화: 저장소 주소(기본 kdw0724/my-secrets) + PAT 입력 →
   저장소가 비공개인지 확인 후 secrets.json을 읽어 로컬 암호키에 합친다(GithubSync.sync_secrets)
2. 암호키: 이름/값 쌍 추가·목록·삭제 (config.json의 secrets에 저장)
3. 백업: 설정 전체(repo/token/secrets)를 JSON으로 클립보드 복사(내보내기)/붙여넣기(복구)

## 동기화 로직 (GithubSync, storage.js와 동일한 경로 규칙)
- get_token(): 환경변수 GITHUB_TOKEN/GH_TOKEN → config.json 저장값 → `gh auth token` 순서
- sync_secrets(): 설정창의 저장소가 비공개인지 확인 후 secrets.json을 읽어 병합
- read_data()/write_data()/sync_data(): kdw0724/my-secrets의 data/<REPO_SLUG>/data.json과
  로컬 우선 병합 동기화 (REPO_SLUG = 실행 폴더명, 앱마다 자동 격리)
- send_telegram(): 동기화 성공 시 TELEGRAM_BOT_TOKEN/TELEGRAM_CHAT_ID 환경변수가 있으면 알림
  (webview-template의 build.yml "텔레그램 웹 배포 알림"을 동기화 이벤트에 대응시킨 것)
- config.json: `%APPDATA%/pc-template-apps/<REPO_SLUG>/config.json`에 저장(저장소에 커밋되지 않음)

## 포팅 제외 사항
- webview-template의 app.js/storage.js에는 localStorage 전체를 뒤져 토큰을 자동 감지하고
  `kdw_global_pat` 키로 모든 앱이 공유하는 로직이 있으나(누가 추가했는지 SPEC.md/CLAUDE.md에
  기록이 없음), PC 전체를 뒤지는 건 범위·위험이 전혀 달라 의도적으로 포팅하지 않았다.

## 새 앱 복제 규칙
1. 폴더명을 그대로 저장소명(REPO_SLUG)으로 쓸 것 — data/<저장소명>/ 자동 격리
2. 토큰은 코드에 적지 말 것. `gh auth login` 상태거나 환경변수, 또는 설정 창에서 1회 입력(로컬에만 저장)
