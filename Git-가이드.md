[Home](Home) · [작업-순서](작업-순서) · [Issue-가이드](Issue-가이드) · [코딩-컨벤션](코딩-컨벤션)

# 🌿 Git 가이드

이 문서는 두 부분으로 되어 있습니다.

| 부분 | 내용 |
| --- | --- |
| **1부. 규칙** | [브랜치 전략](#브랜치-전략) · [작업 순서](#작업-순서) · [커밋 메시지](#커밋-메시지) · [PR 규칙](#pr-규칙) · [배포](#배포) · [절대 하지 말 것](#절대-하지-말-것) · [자주 쓰는 명령어](#자주-쓰는-명령어) |
| **2부. 문제 해결** | [상황별 목차](#2부-문제-해결)에서 내 상황을 찾아 바로 이동 |

예시는 Issue `#12`, 브랜치 `f/12-게시글-수정`을 씁니다.

---

# 1부. 규칙

## 브랜치 전략

```
main                     ← 팀 기준 코드 + 배포 대상. PR로만 변경 (승인 규칙은 아래)
f/{이슈번호}-{기능명}     예) f/12-post-update
```

- **main**: 팀 전체의 기준 코드이자 배포하는 코드. 항상 빌드·실행 가능한 상태를 유지합니다.
- **f/…**: 이슈 1개를 혼자 작업하는 개인 브랜치. main에서 만들고 PR로 main에 합칩니다. 머지 후에도 브랜치는 기록용으로 남겨 둡니다.
- 브랜치 종류는 `main`과 `f/` 두 가지뿐입니다. 기능·버그 수정·문서 모두 `f/`로 만듭니다.
- 이슈번호는 GitHub 이슈의 `#` 뒤 숫자입니다.
- 기능명은 **영문·한글 상관없이**, 브랜치 이름만 보고 어떤 작업인지 바로 알 수 있게 씁니다. 띄어쓰기는 쓸 수 없으니 하이픈(`-`)으로 이어 주세요.

| 좋은 예 | 아쉬운 예 |
| --- | --- |
| `f/12-게시글-수정-API` | `f/12-수정` (무엇을 수정?) |
| `f/13-post-delete` | `f/13-work` (무슨 작업?) |
| `f/20-로그인-세션-처리` | `f/20-test` |
| `f/25-로그인-후-리다이렉트-오류` (버그 수정도 `f/`) | `f/25-버그` |

- `main`에 **직접 push 금지** — 팀장 포함, 모든 변경은 PR로 (GitHub 브랜치 보호 규칙 설정)
- 팀원 PR은 **팀장이** 승인하고 **팀장이** 머지합니다
- 팀원은 **다른 팀원의 PR 머지 버튼을 누르지 않습니다**
- 팀장 PR은 **팀원 1명 이상이** 승인하고, **팀원 누구나** 머지할 수 있습니다 (본인 PR은 본인이 승인할 수 없음)
- 이 승인 규칙은 자동 검사 `approval-rule`이 확인합니다. 통과하지 못한 PR은 누구도 머지할 수 없습니다
- README도 main 안의 파일이라 같은 규칙으로 PR을 거쳐야 수정됩니다. Wiki는 팀장·팀원 모두 PR 없이 바로 수정합니다
- 카드 1장 = 이슈 1개 = 브랜치 1개

## 작업 순서

Issue 확인부터 머지까지의 전체 흐름과 단계별 체크리스트는 [작업-순서](작업-순서)에 있습니다. 이 문서는 그 과정에서 지킬 **Git 규칙**만 다룹니다.

```bash
git switch main && git pull origin main      # 1. 최신 main에서
git switch -c f/12-게시글-수정                 # 2. 새 브랜치
git status && git add <올릴 파일 경로>         # 3. 파일을 골라서 (git add . 금지)
git commit -m "feat: 게시글 수정 API 구현"
git pull origin main && ./gradlew build      # 4. main 반영 + 빌드 확인
git push -u origin f/12-게시글-수정            # 5. push 후 PR
```

## 커밋 메시지

| 접두어 | 언제 |
| --- | --- |
| `feat:` | 새 기능 |
| `fix:` | 버그 수정 |
| `refactor:` | 동작 변화 없는 코드 정리 |
| `docs:` | 문서, README |
| `test:` | 테스트 코드 |
| `chore:` | 설정, 빌드, 의존성 |

```text
feat: 게시글 수정 API 구현          ← 제목 한 줄 (필수)

- PostReqDto 수정용 필드 추가        ← 본문 (선택: 무엇을·왜)
- 작성자 본인만 수정하도록 검사
```

- 예) `feat: 댓글 작성 기능 추가`, `fix: 게시글 삭제 시 404 처리`, `refactor: 패키지명 소문자로 통일`
- `1`, `수정`, `작업 중`처럼 내용을 알 수 없는 메시지는 쓰지 않습니다.
- 접두어는 위 6개만 씁니다. 들여쓰기 정리는 `refactor:`, 작업 중간 저장도 내용을 담아 씁니다. 예) `feat: 게시글 수정 폼까지 구현`
- PR은 Squash로 머지되므로 main에는 PR 제목 한 줄만 남습니다.

## PR 규칙

- 제목: `[#이슈번호] 작업 내용` 예) `[#12] 게시글 수정 API`
- 본문: 무엇을 / 왜 / 테스트 방법 / 스크린샷(화면 작업 시)
- 본문에 `Closes #이슈번호` 를 꼭 적기 → 머지되면 이슈가 닫히고 Projects 카드가 **완료**로 이동
- PR을 올리면 Projects 카드를 **리뷰 요청**으로 옮기기 (노션은 팀장이 반영하니 건드리지 않아도 됩니다)
- 리뷰어(팀원 PR → 팀장, 팀장 PR → 팀원)는 요청 후 반나절 안에 충돌·동작을 확인하고 승인합니다. 팀원 PR은 팀장이 승인 후 바로 머지합니다. 수정 요청이 오면 같은 브랜치에 커밋해서 push하면 PR에 자동 반영됩니다.
- 팀장은 요청 후 반나절 안에 리뷰하고, 팀원끼리도 서로의 PR에 코멘트를 달 수 있습니다
- 리뷰할 때 확인할 항목은 [작업-순서](작업-순서)의 "⑥ 리뷰·수정"을 봅니다
- 머지는 **Squash and merge**. 머지된 브랜치는 지우지 않고 남겨 두되, **그 브랜치에서 작업을 이어가지 않습니다** (Squash 머지라 다시 PR을 올리면 같은 변경이 또 나타나고 충돌이 납니다). 새 작업은 항상 최신 main에서 새 브랜치로 시작합니다

## 배포

- PR은 CI(자동 빌드·테스트)가 통과해야 머지됩니다. 실패하면 작성자가 고쳐서 같은 브랜치에 다시 push합니다. 자세한 내용은 [CI-CD](CI-CD)
- 배포는 팀장이 main에 태그를 push하거나 Actions에서 수동 실행할 때만 CD가 실행됩니다 (main에 머지됐다고 자동 배포되지 않음).
  `git tag v0.1 && git push origin v0.1`
- **3주차 수요일(12/16) 기능 동결** 이후에는 새 기능 PR을 받지 않고, 버그 수정·배포 관련 PR만 머지합니다.

## 절대 하지 말 것

| 하지 말 것 | 이유 |
| --- | --- |
| `git push --force` | 원격의 다른 커밋이 사라집니다 (main은 규칙으로 막혀 있음) |
| `git reset --hard`, `git clean` | 커밋하지 않은 수정이 **되돌릴 수 없이** 사라집니다. 2부에서 쓰라고 한 상황에서만 씁니다 |
| `git add .` / `git commit -a` | 올리면 안 되는 파일이 섞입니다 → [코딩-컨벤션](코딩-컨벤션)의 보안 체크리스트 |
| 다른 사람 브랜치에서 작업 | 그 사람의 PR이 꼬입니다. 필요하면 내 브랜치를 따로 만듭니다 |
| 머지된 브랜치에서 다시 작업 | Squash 머지라 같은 변경이 또 나타나고 충돌이 납니다 |

## 자주 쓰는 명령어

| 상황 | 명령어 |
| --- | --- |
| 지금 상태 / 지금 브랜치 | `git status` / `git branch --show-current` |
| 브랜치 목록 (원격 포함) | `git branch -a` |
| 원격 최신 정보만 받기 (내 파일은 그대로) | `git fetch origin` |
| 무엇을 바꿨는지 보기 | `git diff` (add 후에는 `git diff --staged`) |
| 커밋 기록 보기 | `git log --oneline --graph` |
| 되돌리기·취소 관련 | 2부 [6](#6-수정한-파일을-되돌리고-싶다) · [7](#7-올리면-안-되는-파일을-add나-커밋했다) · [9](#9-커밋-메시지를-잘못-썼다) |

---

# 2부. 문제 해결

명령을 실행하기 전에 **지금 브랜치와 바뀐 파일부터** 확인합니다. 대부분의 실수는 엉뚱한 브랜치에서 명령을 실행해서 생깁니다.

```bash
git status
git branch --show-current
```

| 상황 | 바로가기 |
| --- | --- |
| 작업 중인 브랜치에 최신 `main`을 받고 싶다 | [1](#1-내-브랜치에-최신-main-반영하기) |
| 충돌(`CONFLICT`)이 났다 | [2](#2-충돌이-났다) |
| pull·브랜치 이동이 "local changes" 때문에 거절된다 | [3](#3-pull이나-브랜치-이동이-거절된다) |
| push가 `rejected`로 거절된다 | [4](#4-push가-rejected로-거절된다) |
| 다른 컴퓨터에서 이어서 작업하고 싶다 | [5](#5-다른-컴퓨터에서-이어서-작업하기) |
| 고친 파일을 처음 상태로 되돌리고 싶다 | [6](#6-수정한-파일을-되돌리고-싶다) |
| 올리면 안 되는 파일을 add·커밋했다 | [7](#7-올리면-안-되는-파일을-add나-커밋했다) |
| `main`에서 작업해 버렸다 | [8](#8-main에서-작업해-버렸다) |
| 커밋 메시지를 잘못 썼다 | [9](#9-커밋-메시지를-잘못-썼다) |
| Windows 경고·오류 (`LF will be replaced`, 한글 파일명 깨짐, `Unlink ... failed`) | [10](#10-windows에서-자주-보는-경고와-오류) |
| `gradlew`가 실행되지 않는다 | [11](#11-gradlew가-실행되지-않는다) |

여기에 없는 Git 문제를 해결했다면 [트러블슈팅](트러블슈팅)의 Git 분류에 기록해 주세요.

---

## 1. 내 브랜치에 최신 main 반영하기

다른 팀원의 PR이 `main`에 머지됐다면, 하루 한 번은 내 브랜치에 반영해 충돌을 미리 해결합니다.

```bash
git status                       # 1. 커밋 안 한 수정이 있는지 확인
git add <파일 경로>               # 2. 있으면 먼저 커밋
git commit -m "feat: 게시글 수정 폼까지 구현"
git pull origin main             # 3. 원격 main을 내 브랜치에 합치기
```

충돌이 없으면 서버를 실행해 확인한 뒤 push합니다. 충돌이 나면 [2](#2-충돌이-났다)로 갑니다.

> `git pull origin main`은 `git fetch origin` + `git merge origin/main`을 한 번에 하는 명령입니다.

---

## 2. 충돌이 났다

`git status`에서 `both modified`로 표시된 파일을 열면 이런 표시가 있습니다.

```text
<<<<<<< HEAD
내 브랜치의 내용
=======
가져온 main의 내용
>>>>>>> origin/main
```

1. 두 내용을 비교해 최종 코드만 남깁니다. **두 코드가 모두 필요한 경우가 많으니** 한쪽을 통째로 지우기 전에 확인합니다.
2. `<<<<<<<`, `=======`, `>>>>>>>` 표시를 모두 지웁니다.
3. 서버를 실행해 테스트합니다.
4. 해결한 파일만 add하고 커밋합니다.

```bash
git add src/main/java/.../post/PostService.java
git commit -m "chore: main 머지 충돌 해결"
git push
```

- 충돌은 **PR 작성자가** 해결합니다. 어느 코드를 남길지 모르겠으면 **임의로 지우지 말고** 그 코드를 쓴 팀원에게 먼저 묻습니다.
- 다른 담당자의 파일에서 충돌을 해결했다면 PR 본문 맨 위에 적어 확인을 요청합니다.
- 처음부터 다시 하고 싶으면 `git merge --abort`로 합치기 전 상태로 돌아갑니다.

---

## 3. pull이나 브랜치 이동이 거절된다

```text
error: Your local changes to the following files would be overwritten by merge
error: Your local changes to the following files would be overwritten by checkout
```

커밋하지 않은 수정이 있어서 Git이 덮어쓰기를 막은 것입니다.

| 방법 | 명령어 | 언제 |
| --- | --- | --- |
| **① 커밋한다 (권장)** | `git add <파일>` → `git commit -m "feat: ..."` → 다시 pull·switch | 대부분의 경우 |
| ② 잠시 치워 둔다 | `git stash push -m "f/12 작업 중"` → pull·switch → `git stash pop` | 커밋하기 애매한 실험 코드일 때 |

- `stash pop`에서 충돌이 나면 [2](#2-충돌이-났다)처럼 해결합니다.
- `git stash list`로 치워 둔 내용을 볼 수 있습니다. 오래 쌓아 두지 않습니다.

---

## 4. push가 rejected로 거절된다

```text
! [rejected]  f/12-게시글-수정 -> f/12-게시글-수정 (fetch first)
! [rejected]  f/12-게시글-수정 -> f/12-게시글-수정 (non-fast-forward)
```

원격 브랜치에 내 컴퓨터에 없는 커밋이 있다는 뜻입니다 (다른 컴퓨터에서 push했거나 GitHub 화면에서 파일을 고친 경우).

```bash
git pull origin f/12-게시글-수정
# 충돌이 나면 2번처럼 해결
git push
```

- `git push --force`로 덮어쓰지 않습니다.
- **`main`으로의 push가 거절되는 것은 정상입니다.** main은 PR로만 바뀝니다. 실수로 main에 커밋했다면 [8](#8-main에서-작업해-버렸다)을 봅니다.

---

## 5. 다른 컴퓨터에서 이어서 작업하기

**떠나는 컴퓨터:** 커밋하고 push합니다.

```bash
git add <파일 경로>
git commit -m "feat: 게시글 수정 폼까지 구현"
git push -u origin f/12-게시글-수정
```

**이어받는 컴퓨터:**

| 그 컴퓨터에 브랜치가 | 명령어 |
| --- | --- |
| 없을 때 | `git fetch origin` → `git switch f/12-게시글-수정` (원격 브랜치를 자동으로 따라감) |
| 이미 있을 때 | `git switch f/12-게시글-수정` → `git pull` |

---

## 6. 수정한 파일을 되돌리고 싶다

> ⚠️ 아래 명령은 그 파일의 **커밋하지 않은 수정을 지웁니다.** 먼저 `git diff -- <파일>`로 버려도 되는지 확인합니다.

| 되돌릴 상태 | 명령어 |
| --- | --- |
| 마지막 커밋 상태 | `git restore -- <파일>` |
| 최신 main 상태 | `git fetch origin` → `git restore --source=origin/main -- <파일>` |
| **브랜치 전체**를 원격 main과 똑같이 | `git fetch origin` → `git reset --hard origin/main` (모든 미커밋 수정이 사라짐, 최후의 수단) |

---

## 7. 올리면 안 되는 파일을 add나 커밋했다

| 상황 | 명령어 | 결과 |
| --- | --- | --- |
| add만 했다 (커밋 전) | `git restore --staged <파일>` | add만 취소, 파일 내용은 그대로 |
| 커밋했다 · 파일 자체가 필요 없다 | `git rm <파일>` → 커밋 → push | 저장소와 내 컴퓨터에서 모두 삭제 |
| 커밋했다 · 내 컴퓨터에는 남겨야 한다 | `.gitignore`에 추가 → `git rm --cached <파일>` → `git add .gitignore` → 커밋 → push | 저장소에서만 빠지고 앞으로도 안 올라감 |

> 🚨 **비밀번호·키를 올렸다면** 파일을 지우는 것으로 끝나지 않습니다. 과거 커밋 기록에 남아 있으므로 **해당 비밀번호·키를 바로 바꾸고 팀장에게 알립니다.**

---

## 8. main에서 작업해 버렸다

main은 push가 막혀 있어서 **원격 main이 망가질 일은 없습니다.** 내 컴퓨터의 main만 정리하면 됩니다.

| 상황 | 할 일 |
| --- | --- |
| 아직 커밋 전 (add 후 포함) | `git switch -c f/12-게시글-수정` — 수정 내용이 새 브랜치로 그대로 따라갑니다. 이어서 작업하면 끝 |
| 커밋까지 했다 | 아래 명령으로 커밋을 작업 브랜치로 옮기고 main을 원격과 같게 되돌립니다 |

```bash
git switch -c f/12-게시글-수정     # 1. 지금 커밋을 작업 브랜치로 보존
git switch main                  # 2. main으로 돌아가서
git fetch origin
git reset --hard origin/main     # 3. 로컬 main을 원격과 같게 (실행 전 git status로 남은 수정 없는지 확인)
git switch f/12-게시글-수정       # 4. 작업 브랜치에서 이어서 작업
```

---

## 9. 커밋 메시지를 잘못 썼다

| 상황 | 할 일 |
| --- | --- |
| push 전, 마지막 커밋 | `git commit --amend -m "feat: 게시글 수정 API 구현"` |
| 이미 push했다 | 강제 push로 고치지 않습니다. Squash 머지라 **PR 제목이 main에 남는 메시지**이므로 PR 제목만 규칙에 맞으면 됩니다 |

---

## 10. Windows에서 자주 보는 경고와 오류

| 메시지 | 뜻과 해결 |
| --- | --- |
| `warning: LF will be replaced by CRLF` | 줄바꿈 형식 안내일 뿐입니다. **무시해도 됩니다** |
| 한글 파일명이 `"\355\212\270..."`처럼 깨짐 | `git config --global core.quotepath false` 한 번 실행 |
| `Unlink of file '.git/objects/pack/...' failed. Should I try again?` | IntelliJ·백신이 `.git` 파일을 잡고 있어서 생깁니다. 아래 순서대로 |

1. `Should I try again?`에는 `n`을 입력합니다.
2. `git fsck`로 저장소가 정상인지 확인합니다.
3. 오류가 없으면 자동 정리를 끄고 받습니다: `git -c gc.auto=0 pull origin main`
4. 나중에 IntelliJ를 끄고 `git gc`를 실행합니다.

- `git fsck`에서 `missing`, `broken` 오류가 나오면 작업을 push해 둔 뒤 저장소를 새로 clone합니다.
- Git Bash에서는 경로를 `/c/dev/team-project`처럼 씁니다 (`C:\dev\...`는 PowerShell용).

---

## 11. gradlew가 실행되지 않는다

| 메시지 | 원인 | 해결 |
| --- | --- | --- |
| `Could not find or load main class org.gradle.wrapper.GradleWrapperMain` | `gradle/wrapper/gradle-wrapper.jar`가 저장소에 없음 | 당장은 IntelliJ 오른쪽 `Gradle` 탭 → `Tasks` → `build`로 실행. 근본 해결은 jar를 저장소에 올리는 PR (`.gitignore`에서 제외됐는지 확인) |
| `./gradlew: Permission denied` (Git Bash·Mac·CI) | 실행 권한이 없음 | `git update-index --chmod=+x gradlew` → 커밋 → PR |
| Windows PowerShell에서 `./gradlew` 인식 안 됨 | Windows는 `.bat` 파일을 씀 | `.\gradlew.bat build` |

---

## 📚 참고 문서

- [Git 공식 문서 (한국어)](https://git-scm.com/book/ko/v2)
- [작업-순서](작업-순서) — Issue 확인부터 머지까지의 전체 흐름
