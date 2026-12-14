# Kairos 작업 인수인계

Kairos는 현재 시각에 맞는 문학 인용문과 배경 이미지를 보여 주는 Windows용 Electron 앱입니다. 작업 브랜치는 `main`이고, 인수인계 직전의 앱 커밋은 `8549ad4`입니다. 이 커밋에서 설정 UI를 개편하고 로컬 배경 경로와 창 크기 조절을 수정했습니다.

## 다른 PC에서 시작

새로 받는 경우 Windows PowerShell에서 다음 명령을 실행합니다. 이미 클론한 경우에는 해당 폴더에서 `git pull --ff-only origin main`으로 최신 상태를 가져옵니다.

```powershell
git clone --branch main https://github.com/jangwonboo/kairos.git
cd kairos
npm ci
npm run typecheck
npm run build
npm run dev
```

이전 PC에서는 Node.js 24.15.0과 npm 11.12.1로 타입 검사와 빌드를 통과했습니다. 새 PC에서 Windows 배포 파일을 확인하려면 `npm run package`를 실행합니다. 인용문 데이터와 로컬 폴백 이미지는 저장소에 있으므로 기본 실행을 위해 데이터 파이프라인을 다시 돌릴 필요가 없습니다.

## API 키 복원

- 별도로 전달받은 `kairos-keys.zip`을 7-Zip에서 열고 기존 `passcode.txt`에 적힌 암호로 압축을 풉니다. ZIP에는 Anthropic, Unsplash, Pexels, Pixabay API 키를 담은 `.env`가 들어 있습니다.
- `.env`를 저장소 루트에 둡니다. 기존 `.env`가 있다면 필요한 항목을 병합합니다. `.env`와 `passcode.txt`는 Git에서 무시합니다. 암호는 ZIP과 별도 경로로 전달받습니다.
- Anthropic 키는 인용문 번역과 키워드 추출 스크립트에 사용합니다. 설치판에서 온라인 이미지를 쓰려면 필요에 따라 앱 설정에서 이미지 제공자 키를 다시 입력합니다. Windows 사용자 계정에 묶인 Electron `safeStorage` 파일은 새 PC에서 재사용할 수 없습니다.

## 작업 재개 프롬프트

```text
Kairos Windows 데스크톱 앱 작업을 재개해 줘. 저장소 루트의 handoff.md와 CLAUDE.md를 읽고, git status --short --branch와 git log -5 --oneline으로 현재 브랜치와 변경 사항을 확인해 줘. 기존 로컬 변경이 있으면 보존해 줘.

Node.js와 npm 버전을 확인하고 npm ci, npm run typecheck, npm run build를 실행해 줘. npm run dev로 앱을 열어 인용문 표시와 분 단위 갱신, 설정 패널, 창 크기 변경, 로컬 배경 로딩을 확인해 줘. 가능하면 온라인 이미지 연결과 오프라인 폴백도 확인하고, 확인한 항목과 아직 검증이 필요한 항목을 알려 줘.

키가 필요한 경우 별도 전달받은 ZIP과 암호로 .env를 복원해 줘. 키 값과 암호는 채팅이나 명령 출력에 표시하지 말고, 평문 파일은 Git에 추가하지 마. CLAUDE.md에 따라 번역은 빌드 타임에만 수행하고 외부 네트워크 연결은 Electron 메인 프로세스에서 처리해 줘.
```
