[🏠 Home](Home) · [🗺️ 전체-구조](전체-구조) · [💻 개발-환경-세팅](개발-환경-세팅)

# CI/CD (GitHub Actions)

> 🗺️ 로컬 → GitHub → Docker Hub → EC2로 이어지는 전체 그림은 [전체-구조](전체-구조)에 있습니다.

> **한 줄 요약**: EC2와 CI/CD는 충돌하지 않습니다.
> **EC2는 앱이 돌아가는 장소**, **CI/CD는 코드를 검사하고 그 장소까지 보내는 방법**입니다. CD가 배포하는 목적지가 바로 EC2예요.

## EC2 · CI · CD 비유로 이해하기

| 구분 | 무엇인가 | 비유 | 어디서 돌아가나 |
| --- | --- | --- | --- |
| **EC2** | 앱이 실제로 실행되는 서버 | 🏪 가게 | AWS |
| **CI** (지속적 통합) | PR을 합치기 전에 자동으로 빌드·테스트 | 🔍 납품 전 품질 검사 | GitHub Actions |
| **CD** (지속적 배포) | 완성된 코드를 서버에 자동으로 올리기 | 🚚 가게까지 배송하는 트럭 | GitHub Actions → EC2 |

### 같은 배포, 두 가지 방법

| ✋ CD 없이 (손으로) | 🤖 CD로 (자동) |
| --- | --- |
| 팀장이 EC2에 SSH 접속 → `git pull` → 빌드 → `docker compose up -d` | 팀장이 태그 push(`v0.1`) → 나머지는 GitHub Actions가 대신 실행 |
| 매번 손으로 치고, 빠뜨리면 실수 | 항상 같은 순서, 배포 기록이 남음 |

**도착지(EC2)는 똑같고, 가는 방법만 다릅니다.**

### 우리 프로젝트 순서

| 시점 | 하는 일 | 필요한 것 |
| --- | --- | --- |
| 1주차 (12/3~12/4) | **CI** 적용 | GitHub 저장소만 있으면 됨 (EC2 필요 없음) |
| 2주차 금 (12/11) | **EC2 리허설**: 예산 알림 → EC2 생성 → 뼈대 앱을 손으로 한 번 배포해 접속 확인 | AWS 계정, Docker |
| 3주차 전반 | 로컬에서 앱 컨테이너 확인 → **실제 기능으로 수동 배포** | 리허설한 EC2 |
| 3주차 후반 | 손으로 하던 배포를 **CD**로 자동화 → `v0.1` | EC2가 먼저 준비돼 있어야 함 |
| 4주차 목 | 발표 최종본 `v1.0` 배포 | — |

> ⚠️ **순서가 중요합니다.** EC2 리허설 → 수동 배포 확인 → CD 자동화.
> 처음부터 CD로만 하면, 오류가 났을 때 서버 문제인지 자동화 설정 문제인지 구분하기 어렵습니다.

### 자주 하는 오해

- **dev나 main에 머지하면 서버가 바로 바뀌나요?** → 아니요. 팀장이 dev → main 머지 후 main에 태그를 붙일 때만 배포됩니다.
- **CI도 EC2에서 돌아가나요?** → 아니요. GitHub의 임시 컴퓨터에서 돌고 끝나면 사라집니다. EC2 없이 1주차부터 씁니다.
- **CD를 쓰면 EC2가 필요 없나요?** → 아니요. CD는 배송 방법일 뿐, 도착할 서버(EC2)가 반드시 필요합니다.

## 한눈에 보기 (흐름)

```
[팀원] f/브랜치 push → dev로 PR
          │
          ▼
   CI (ci.yml) 자동 실행: 빌드 + 테스트
          │  실패 → 머지 불가, 작성자가 고쳐서 다시 push
          ▼  성공
   리뷰어 승인 → 머지 (dev)           ← 매일. 여기까지는 배포 안 됨
          │
          ▼  배포 직전: 팀장이 dev → main PR → 팀원 승인 → Merge commit
   main                              ← 아직 배포 안 됨
          │
          ▼  팀장이 main에 태그 push (v0.1, v1.0) 또는 Actions에서 Run workflow
   CD (cd.yml): jar 빌드 → Docker 이미지 → Docker Hub → EC2 재시작
```

| 구분 | 파일 | 언제 실행 | 하는 일 |
| --- | --- | --- | --- |
| CI | `.github/workflows/ci.yml` | dev·main으로 PR을 올리거나 고칠 때, dev·main에 머지될 때 | `./gradlew build` (컴파일 + 테스트) |
| CD | `.github/workflows/cd.yml` | `v*` 태그 push, 또는 수동 실행 | Docker 이미지 빌드·업로드 → EC2에서 `docker compose up -d` |

## 팀원이 알아야 할 것 (CI)

- PR 화면 아래 **Checks**에 초록 체크가 떠야 머지할 수 있습니다.
- 빨간 X가 뜨면: PR → **Checks** 탭 → 실패한 단계 클릭 → 에러 로그 확인 → 고쳐서 같은 브랜치에 push (PR에 자동 반영)
- 테스트가 실패했다면 Actions 실행 화면 아래 **Artifacts**의 `test-report`를 받아 어떤 테스트가 실패했는지 확인
- PR 올리기 전에 로컬에서 `./gradlew build`를 먼저 돌려 보면 CI 실패가 줄어듭니다.

## 팀장 설정 (1주차 CI)

1. (화 12/1 뼈대 PR에 포함) 테스트가 H2로 돌도록 `src/test/resources/application.yml`을 H2로 설정 → Docker 없이도 `./gradlew build` 성공
2. `.github/workflows/ci.yml`을 PR로 추가 → PR 화면에서 **CI / build** 검사가 초록으로 뜨는지 확인
3. Settings → Rules → Rulesets → **`main 보호`**와 **`dev 보호`** 각각 → Require status checks to pass → **Add checks → `build`** 추가 (기존 `approval-rule`과 함께 2개) → Save changes

## 팀장 설정 (3주차 CD)

1. `build.gradle`에 jar 이름 고정 (화 12/1 뼈대 PR에 포함)
   ```groovy
   bootJar { archiveFileName = 'app.jar' }
   jar { enabled = false }
   ```
2. 저장소 루트의 `Dockerfile`, `docker-compose.prod.yml` 확인 (11/29 업로드 완료, MySQL 설정은 로컬 `docker-compose.yml`과 같게 유지)
   - 배포 전 로컬 확인: `.\gradlew.bat bootJar` → `docker compose --profile app up -d --build` → `http://localhost:8080`
3. Docker Hub 계정 → Access Token 발급 → 저장소(예: `team-project`) 생성
4. EC2 준비
   - **먼저** Billing → Budgets 예산 알림 설정 (아래 "AWS 비용")
   - Ubuntu 인스턴스. 앱 + MySQL을 함께 띄우므로 **메모리 2GB급(small)** 권장, 1GB(micro)라면 스왑 2GB 추가
   - 보안 그룹 인바운드 22(SSH, 내 IP), 80(HTTP) 열기
   - Docker, Docker Compose 플러그인 설치
   - `/home/ubuntu/app/.env` 파일 직접 작성 (DB 이름·사용자·비밀번호). **저장소에 올리지 않기**
5. GitHub Secrets 등록 (Settings → Secrets and variables → Actions)

   | 이름 | 값 |
   | --- | --- |
   | `DOCKERHUB_USERNAME` | Docker Hub 아이디 |
   | `DOCKERHUB_TOKEN` | Docker Hub Access Token |
   | `EC2_HOST` | EC2 퍼블릭 IP |
   | `EC2_USER` | `ubuntu` |
   | `EC2_SSH_KEY` | 키 페어 `.pem` 파일 내용 전체 |

6. `cd.yml`의 `IMAGE_NAME`을 실제 Docker Hub 저장소 이름으로 수정
7. 첫 배포
   ```bash
   # (먼저 dev → main PR 머지 — Git-가이드 "배포 (dev → main)")
   git switch main && git pull origin main
   git tag v0.1
   git push origin v0.1
   ```
   → Actions 탭에서 CD 성공 확인 → `http://EC2_IP` 접속 확인

## DB 운영 (EC2 안의 MySQL 컨테이너)

우리 프로젝트는 RDS를 쓰지 않고, EC2 한 대에서 앱과 MySQL을 `docker-compose.prod.yml`로 함께 띄웁니다.

- MySQL 설정(`mysql:8.0`, `utf8mb4`, `Asia/Seoul`)은 로컬 개발용 `docker-compose.yml`과 같습니다. 로컬에서 되면 서버에서도 됩니다.
- 데이터는 Docker 볼륨(`mysql-data`)에 저장돼서 컨테이너를 재시작하거나 새 버전을 배포해도 남아 있습니다.
- 파일 업로드 기능을 만들면 업로드 폴더도 **볼륨으로 연결**해야 재배포 때 파일이 사라지지 않습니다 (3주차에 compose에 추가).
- **EC2 인스턴스를 삭제(Terminate)하면 DB도 함께 사라집니다.** 지우기 전에 반드시 백업하세요.
- MySQL 포트(3306)는 보안 그룹에서 열지 않습니다. 앱 컨테이너만 내부 네트워크로 접속합니다.
- 큰 배포(`v0.x` → `v1.0`) 전에 백업:
  ```bash
  cd /home/ubuntu/app
  docker compose -f docker-compose.prod.yml exec mysql \
    sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' > backup_$(date +%y%m%d).sql
  ```
- 나중에 RDS로 옮기더라도 코드는 그대로이고, compose에서 `mysql` 서비스를 빼고 DB 주소만 바꾸면 됩니다.

## AWS 비용

- EC2를 만들기 **전에**(2주차 금 리허설 시작 전) Billing → Budgets에서 예산 알림(예: $10)을 설정합니다.
- 크레딧 잔액은 Billing → Credits에서 확인합니다.
- 발표가 끝나면 시연 자료를 확보한 뒤 EC2를 정리합니다. 탄력적 IP나 EBS 볼륨이 남아 있으면 요금이 나올 수 있습니다.

## 배포 규칙

- 배포는 팀장만, 태그로만 합니다. 순서: dev → main PR(Merge commit) → main에 태그. dev·main 머지만으로는 배포되지 않습니다. 자세한 순서는 [Git-가이드](Git-가이드#배포-dev--main)
- 태그: 3주차 1차 배포 `v0.1`, 기능 추가·수정 배포 `v0.2`…, **hotfix 배포 `v0.1.1`**(앞 배포 번호 뒤에 숫자 하나), 발표 최종본 `v1.0`
- 3주차 수요일(12/16) 기능 동결 이후에는 `fix/`·`hotfix/` PR만 머지하고, 4주차 목요일 발표 전 `v1.0` 배포 (hotfix 절차는 [Git-가이드](Git-가이드#pr-이후-수정이-필요할-때))
- 되돌리기: 이전 태그로 다시 배포하려면 Actions → CD → Run workflow 대신 EC2에서
  `IMAGE=아이디/team-project:v0.1 docker compose -f docker-compose.prod.yml up -d`

## 자주 나는 오류

| 증상 | 확인할 것 |
| --- | --- |
| CI에서 `Permission denied: ./gradlew` | `ci.yml`의 `chmod +x ./gradlew` 단계가 있는지 |
| CI 테스트만 실패, 로컬은 성공 | 테스트가 로컬 MySQL에 의존하는지 → 테스트는 H2로 |
| CD `docker login` 실패 | `DOCKERHUB_TOKEN`이 비밀번호가 아니라 Access Token인지 |
| CD SSH 접속 실패 | `EC2_SSH_KEY`에 `-----BEGIN ...-----`부터 끝 줄까지 전부 넣었는지, 보안 그룹 22번 포트 |
| 배포 후 접속 안 됨 | 보안 그룹 80번 포트, `docker compose logs app`로 앱 오류 확인 |
| 앱이 DB 연결 실패 | `.env` 값, JDBC URL 호스트가 `mysql`(서비스 이름)인지 |
