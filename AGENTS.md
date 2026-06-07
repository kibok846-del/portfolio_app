# AGENTS.md

## 프로젝트 개요

`portfolio_app`은 현재 **초기 저장소 상태**입니다. `README.md` 한 줄만 있으며, 애플리케이션 소스·의존성 매니페스트·빌드/테스트 스크립트는 아직 없습니다.

## Cursor Cloud specific instructions

### 현재 상태

- **실행 가능한 앱 없음**: `package.json`, `requirements.txt`, `docker-compose.yml` 등이 없습니다.
- **필수 서비스 없음**: DB, API, 프론트엔드 dev 서버를 시작할 대상이 없습니다.
- **VM 기본 도구**: Node.js v22, npm, Python 3.12, Git이 이미 설치되어 있습니다.

### 의존성 갱신 (update script)

저장소에 설치할 의존성이 없으므로 startup update script는 no-op(`true`)입니다. 앱 코드가 추가되면 해당 스택에 맞게 스크립트를 갱신하세요 (예: `npm install`, `pip install -r requirements.txt`).

### 앱 코드 추가 후 권장 작업

1. README에 설치·실행 방법 문서화
2. `package.json` 또는 해당 스택의 의존성 파일 추가
3. update script를 실제 설치 명령으로 교체
4. 이 섹션에 dev 서버 시작 명령·포트·필수 환경 변수 기록

### 임시 로컬 확인 (현재 저장소만으로 가능한 것)

저장소 루트에서 정적 파일 확인:

```bash
python3 -m http.server 8080
```

브라우저 또는 `curl http://localhost:8080/README.md`로 README 응답을 확인할 수 있습니다.
