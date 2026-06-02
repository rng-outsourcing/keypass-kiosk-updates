# keypass-kiosk-updates 인수인계

- 작성일: 2026-06-02 (Asia/Seoul)
- 프로젝트 루트: `/Users/vios276/Project/keypass-kiosk-updates`
- 저장소: `rng-outsourcing/keypass-kiosk-updates`
- 현재 브랜치: `main`
- 확인 커밋: `f6c9b8f` / 2026-01-15 / `Create README.md`
- 역할: `keypass-kiosk` Electron 앱의 GitHub Release 기반 자동 업데이트 채널

---

## 1. 프로젝트 역할

`keypass-kiosk-updates`는 앱 소스 저장소가 아니라 **Electron 자동 업데이트용 Release asset 저장소**다.

- 로컬 저장소에는 README 외 실질 코드가 거의 없다.
- 실제 업데이트 파일은 GitHub Releases의 asset으로 관리된다.
- `keypass-kiosk`의 `electron-builder.yml`이 이 저장소를 publish/update target으로 지정한다.
- `keypass-kiosk`의 GitHub Actions workflow가 이 저장소에 draft release를 만들고 Windows installer/update artifact를 업로드한다.

관련 설정:

```yaml
provider: github
owner: rng-outsourcing
repo: keypass-kiosk-updates
```

근거 파일:

- `keypass-kiosk/electron-builder.yml`
- `keypass-kiosk/.github/workflows/build-release.yml`
- `keypass-kiosk/src/main/updater.ts`

---

## 2. 로컬 구조

현재 로컬 기준 주요 파일:

```text
keypass-kiosk-updates/
├─ README.md
├─ HANDOVER.md
└─ .git/
```

주의:

- 빌드 산출물을 이 로컬 폴더에 직접 넣는 구조가 아니다.
- 운영/릴리즈 확인은 GitHub Releases에서 해야 한다.
- private release 저장소를 계속 사용할 경우 앱 실행 환경의 `GH_TOKEN` 처리 여부를 확인해야 한다.

---

## 3. 연동 흐름

```text
keypass-kiosk main push
  └─ .github/workflows/build-release.yml
      ├─ semver tag 생성
      ├─ keypass-kiosk-updates에 tag 생성
      ├─ keypass-kiosk-updates에 draft release 생성/수정
      ├─ Windows runner에서 pnpm run build:win
      ├─ electron-builder가 release asset 업로드
      ├─ draft release publish
      └─ 실패 시 cleanup-on-failure로 draft/tag 정리

운영 키오스크 앱
  └─ electron-updater
      └─ keypass-kiosk-updates GitHub Releases에서 업데이트 확인/다운로드
```

---

## 4. keypass-kiosk 릴리즈 workflow 요약

파일: `keypass-kiosk/.github/workflows/build-release.yml`

Trigger:

- `main` branch push only

환경:

- `UPDATE_REPO=rng-outsourcing/keypass-kiosk-updates`

Job 1: `tag-and-create-draft-release`

- semver tag bump
- tag prefix: `v`
- commit token 기준:
  - `feat` → minor
  - `fix` → patch
  - `breaking` → major
- build repo release notes 생성
- `UPDATE_REPO_TOKEN`으로 update repo 접근 검증
- update repo tag ref 생성
- update repo draft release 생성/수정
- release notes artifact 업로드

Job 2: `build-and-upload-assets`

- `windows-latest`
- tag checkout
- Node는 `.nvmrc` 사용
- pnpm cache 사용
- Python 3.11 setup
- `pnpm install --frozen-lockfile`
- tag version을 `package.json.version`에 주입
- build env:
  - `GH_TOKEN=${{ secrets.UPDATE_REPO_TOKEN }}`
  - `VITE_API_ENDPOINT=https://admin.ksco.co.kr`
  - `VITE_PAYMENT_MODULE_SERVER_IP=http://127.0.0.1:8090`
- `pnpm run build:win`

Job 3: `publish-release`

- update repo draft release를 publish한다.

Job 4: `cleanup-on-failure`

- build/upload 또는 publish 실패 시 실행된다.
- update repo draft release 삭제
- update repo tag 삭제
- build repo tag 삭제

---

## 5. 운영 체크리스트

릴리즈 전:

- [ ] `keypass-kiosk` 현재 브랜치가 `main`인지 확인한다.
- [ ] `keypass-kiosk` workflow가 실행될 push인지 확인한다.
- [ ] GitHub Secrets 확인:
  - `UPDATE_REPO_TOKEN`
  - 기본 `GITHUB_TOKEN` 권한
- [ ] `UPDATE_REPO_TOKEN`이 `rng-outsourcing/keypass-kiosk-updates` release/tag 생성/삭제 권한을 갖는지 확인한다.
- [ ] `electron-builder.yml`의 provider/owner/repo가 이 저장소를 가리키는지 확인한다.
- [ ] build env의 `VITE_API_ENDPOINT`, `VITE_PAYMENT_MODULE_SERVER_IP`가 운영 대상과 맞는지 확인한다.
- [ ] `cleanup-on-failure`가 draft release/tag를 삭제할 권한을 갖는지 확인한다.

릴리즈 후:

- [ ] `keypass-kiosk-updates` GitHub Releases에 새 tag/release가 있는지 확인한다.
- [ ] release가 draft 상태에서 publish 상태로 전환됐는지 확인한다.
- [ ] Windows installer/update asset이 업로드됐는지 확인한다.
- [ ] 운영 키오스크에서 update check/download/install/restart 시나리오를 확인한다.

---

## 6. 장애 대응 메모

### 릴리즈가 draft로 남는 경우

- `publish-release` job 실패 여부 확인
- `UPDATE_REPO_TOKEN` 권한 확인
- GitHub release/tag 상태 확인

### asset이 없는 release가 남는 경우

- `build-and-upload-assets` 실패 여부 확인
- `cleanup-on-failure` 실행 여부 확인
- 필요하면 GitHub UI/CLI로 draft release와 tag를 수동 정리

### 앱에서 업데이트를 못 찾는 경우

- release가 publish 상태인지 확인
- update repo가 private인 경우 앱 실행 환경의 `GH_TOKEN` 처리 여부 확인
- `electron-builder.yml` publish repo와 실제 update repo 일치 여부 확인
- `keypass-kiosk/src/main/updater.ts`의 private repo 관련 주석 확인

---

## 7. 관련 파일

이 저장소:

- `README.md`
- `HANDOVER.md`

연동 저장소 `keypass-kiosk`:

- `.github/workflows/build-release.yml`
- `electron-builder.yml`
- `src/main/updater.ts`
- `package.json`
- `.nvmrc`

---

## 8. 검증 범위

수행:

- 로컬 저장소 경로 확인
- git branch/latest commit/status 확인
- update repo 역할 확인
- `keypass-kiosk`의 release workflow 기준으로 update 흐름 정리
- PR 병합 후 `keypass-kiosk/main` 기준으로 `cleanup-on-failure` 포함 확인

미수행:

- GitHub Releases 원격 상태 조회
- GitHub Actions 재실행
- 실제 앱 업데이트 다운로드/설치 테스트
