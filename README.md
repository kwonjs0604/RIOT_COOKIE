# Riot Token Extractor v1.0.0

Riot Games 계정에서 토큰(쿠키, CSRF 토큰)을 추출하는 GUI 애플리케이션입니다.

## 🚀 주요 기능
- **안전한 로그인**: Electron 기반 내장 브라우저에서 직접 로그인
- **자동 토큰 추출**: 로그인 성공 시 자동으로 쿠키 및 CSRF 토큰 가로채기
- **JSON 파일 저장**: 추출된 정보를 `사용자폴더/RiotTokens`에 자동으로 저장
- **보안 중심**: 추출된 정보는 로컬에만 저장되며 외부로 전송되지 않음

## 📥 다운로드 및 실행 방법
1. [Releases](https://github.com/kwonjs0604/RIOT_COOKIE/releases) 페이지에서 최신 버전의 `RiotTokenExtractor1.0.0.exe`를 다운로드합니다.
2. 다운로드한 파일을 실행합니다.
3. **로그인 시작** 버튼을 누르고 Riot 계정으로 로그인합니다.
4. 로그인이 완료되면 자동으로 창이 닫히며 토큰 파일이 생성됩니다.

## 📂 저장 위치
- **Windows**: `C:\Users\[사용자명]\RiotTokens\`
- **파일명 형식**: `riot_tokens_YYYY-MM-DD-HH-mm-ss.json`

## ⚠️ 보안 주의사항
- 이 파일에는 계정 세션 정보가 포함되어 있습니다. 절대 타인과 공유하지 마세요.
- 사용이 끝난 토큰 파일은 삭제하는 것을 권장합니다.

## 🛠️ 개발자용 (직접 빌드)
소스 코드를 수정하거나 직접 빌드하려면 다음 과정을 따르세요:
```bash
npm install
npm run build:win
```

---
© 2024 Riot Token Extractor | Created by Manus AI
