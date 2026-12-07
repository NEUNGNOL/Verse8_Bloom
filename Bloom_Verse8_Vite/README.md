# Bloom — Verse8 compatibility candidate

Unity WebGL 원본을 Vite 정적 프로젝트로 패키징했습니다. 게임 코드/에셋은 재작성하지 않았습니다. Brotli 파일 3개는 무손실 해제하고 index.html의 URL만 변경했습니다. 별도의 Verse8 SDK는 추가하지 않았습니다.

## 실행 (Node.js 22 권장)

```sh
npm install
npm run dev
```
브라우저에서 터미널에 표시되는 주소를 열어 테스트합니다.

```sh
npm run build
npm run preview
```
빌드 출력은 dist 입니다. GitHub 저장소 루트에 이 프로젝트 파일을 올리고 Verse8의 GitHub 가져오기 기능이 제공되는 경우 연결합니다. 설정 입력란이 있다면 빌드 명령 npm run build, 출력 dist 를 사용합니다.

## 검증 범위
압축 해제, 파일 형식, HTML 경로, JS 구문 확인. 현재 환경에서 npm 레지스트리 접속 및 브라우저 로컬 접속 제한으로 Vite 빌드와 게임 플레이 테스트는 미완료. Verse8 실제 배포 및 원스토어 배포 미검증. 원본 960x600 UI와 모바일 분기 유지. 플랫폼의 iframe, 저장소, 모바일 WebView, SDK 요건은 별도로 검증해야 합니다.
