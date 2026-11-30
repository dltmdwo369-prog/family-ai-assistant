# 로컬 전화 AI 비서

`family-ai-assistant`는 가족용 전화 AI 비서를 로컬 중심으로 개발하기 위한 프로젝트다. 현재 C01의 범위는 저장소 문서와 디렉터리 구성, 비공개 GitHub 저장소 생성, Codex Cloud 체크아웃 확인까지다.

| 경로 | 용도 |
| --- | --- |
| `backend/` | Python/FastAPI 백엔드와 Ollama·SQLite 연동 예정 |
| `mobile/` | Flutter 클라이언트와 WebRTC 연동 예정 |
| [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) | 현재 상태와 완료 기준 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | 단계별 개발 계획 |
| [docs/DECISIONS.md](docs/DECISIONS.md) | 기술 및 운영 결정 기록 |
| [AGENTS.md](AGENTS.md) | 저장소 작업 지침 |
| [.env.example](.env.example) | 향후 로컬 설정에 사용할 예시 |

## 비공개 GitHub 저장소 만들기

1. [GitHub 새 저장소](https://github.com/new)에서 사용할 소유자를 선택하고 이름을 `family-ai-assistant`로 지정한다. 가시성은 **Private**으로 설정한다. 로컬 파일을 첫 커밋으로 올릴 수 있도록 README, .gitignore, 라이선스 자동 생성을 선택 해제한다.
2. 이 프로젝트 폴더에서 아래 명령을 실행한다. `OWNER`는 1단계의 소유자로 바꾼다. 커밋 이메일을 공개하고 싶지 않다면 커밋 전에 GitHub의 noreply 주소를 이 저장소의 `user.email`로 설정한다.

```sh
git init -b main
git add -- README.md AGENTS.md .gitignore .env.example backend/.gitkeep mobile/.gitkeep docs/PROJECT_STATUS.md docs/ROADMAP.md docs/DECISIONS.md
git diff --cached --check
git diff --cached
git commit -m "Initialize C01 project scaffold"
git remote add origin https://github.com/OWNER/family-ai-assistant.git
git push -u origin main
```

3. GitHub에서 **Private** 표시와 `main`의 첫 커밋을 확인한다.

## Codex Cloud 연결하기

1. Codex의 클라우드 환경 설정에서 GitHub 계정을 연결한다. GitHub 저장소 접근 범위를 선택할 수 있다면 기존 설정을 유지한 채 `OWNER/family-ai-assistant`만 추가한다.
2. **Work in → Cloud**에서 기본 환경을 사용할 수 있다면 선택하고 해당 저장소의 `main` 체크아웃을 요청한다. 전용 환경을 만들 경우 해당 저장소만 선택해 환경을 저장·게시한 뒤 새 Cloud 작업에서 그 환경을 선택한다. C01에는 별도 설치 스크립트나 비밀값이 필요 없다.
3. 아래와 같이 읽기 전용 확인을 요청한다. 첫 커밋의 짧은 SHA가 GitHub와 일치하면 [프로젝트 상태](docs/PROJECT_STATUS.md)에 결과를 기록한다.

> `OWNER/family-ai-assistant`의 `main`을 체크아웃하고 `git log -1 --oneline`과 `git ls-files` 결과를 보여 줘. 파일 수정, 커밋, 푸시는 하지 마.

[GitHub에 로컬 코드 올리기](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github?platform=mac) · [Codex Cloud 공식 안내](https://learn.chatgpt.com/docs/cloud)
