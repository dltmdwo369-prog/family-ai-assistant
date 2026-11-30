# 작업 지침

- 작업 전에 `docs/PROJECT_STATUS.md`와 `docs/DECISIONS.md`를 읽는다.
- C01에서는 저장소 뼈대, 문서, GitHub 및 Codex Cloud 연결만 다룬다. 기능 구현과 의존성 설치는 후속 단계에서 진행한다.
- 실제 전화번호, 연락처, 통화 녹음·전사, 인증정보, 운영 DB는 저장소와 Codex Cloud 작업에 넣지 않는다. 개발 예시는 합성 데이터를 사용한다.
- 로컬 설정값은 Git에서 제외하는 `.env`에 둔다. 추적하는 `.env.example`에는 비밀값이 없는 예시만 둔다.
- 작업 대상은 `family-ai-assistant`다. 기존 홈서버 및 `vhm` 저장소에 접속하거나 설정, 코드, 배포를 변경하지 않는다.
- 커밋 전 `git diff --cached --check`와 `git diff --cached`로 변경 범위와 민감정보 포함 여부를 확인한다.
- 단계의 완료 여부는 `docs/PROJECT_STATUS.md`에 확인 결과와 함께 기록한다. 기술 선택이 바뀌면 `docs/DECISIONS.md`에 근거를 남긴다.
