# GitHub 브랜치 명명 가이드

GitHub에서 모든 프로젝트에 공통으로 강제하는 명명 표준은 없습니다. 이 문서는 팀에서 사용할 수 있는 권장 규칙을 정리합니다.

## 1. 기본 형식

GitHub Issues를 사용하는 팀에는 **`<작업유형>/<이슈번호>-<작업내용>`** 형식을 권장합니다. 예를 들어 이슈 #12의 로그인 기능을 개발한다면 `feature/12-user-login`을 사용합니다.

| 상황 | 형식 | 예시 |
| --- | --- | --- |
| 이슈가 있는 작업 | `<작업유형>/<이슈번호>-<작업내용>` | `feature/12-user-login` |
| 이슈가 없는 작업 | `<작업유형>/<작업내용>` | `docs/update-readme` |
| 버전 배포 준비 | `release/<버전>` | `release/1.0.0` |

## 2. 브랜치 종류

| 이름 또는 접두사 | 용도 | 예시 |
| --- | --- | --- |
| `main` | 배포 가능한 기준 코드 관리 | `main` |
| `develop` | 다음 배포를 위한 개발 코드 통합 | `develop` |
| `feature/` | 새 기능 개발 | `feature/12-user-login` |
| `fix/` | 버그 수정 | `fix/23-token-expiration` |
| `hotfix/` | 운영 환경의 긴급 오류 수정 | `hotfix/24-payment-error` |
| `release/` | 버전 배포 준비 | `release/1.0.0` |
| `refactor/` | 동작을 유지하면서 코드 구조 개선 | `refactor/31-auth-service` |
| `docs/` | 문서 작성 및 수정 | `docs/45-update-readme` |
| `test/` | 테스트 추가 및 수정 | `test/46-login-api` |
| `chore/` | 설정 변경 및 의존성 관리 | `chore/47-update-dependencies` |
| `style/` | 들여쓰기 등 코드 서식 정리 | `style/48-format-code` |
| `perf/` | 성능 개선 | `perf/49-optimize-query` |
| `ci/` | 빌드, 테스트, 배포 자동화 | `ci/50-github-actions` |

## 3. 작성 원칙

- 영문은 소문자로 쓰고 단어는 하이픈(`-`)으로 연결합니다.
- 작업 유형과 나머지 부분은 슬래시(`/`)로 구분합니다.
- 이슈 번호는 `#`을 빼고 숫자만 씁니다.
- 한 브랜치에 하나의 작업을 담고, 변경 대상을 이름에 명시합니다.
- 같은 작업 유형에는 팀 전체가 동일한 접두사를 사용합니다.

| 개선 전 | 권장 이름 | 개선한 점 |
| --- | --- | --- |
| `Feature/UserLogin` | `feature/user-login` | 소문자와 하이픈 사용 |
| `feature/user_login` | `feature/user-login` | 단어 구분 기호 통일 |
| `eunbin-work` | `feature/12-user-login` | 이슈 번호와 작업 내용 명시 |
| `fix/bug` | `fix/23-token-expiration` | 오류가 발생한 대상 명시 |

## 4. 작업 영역을 구분하는 경우

여러 영역의 코드를 한 저장소에서 관리한다면 작업 유형 뒤에 영역을 추가할 수 있습니다. 이 방식을 채택할 때는 영역별 약어를 팀에서 미리 정합니다.

```text
<작업유형>/<작업영역>/<이슈번호>-<작업내용>
```

| 작업 영역 | 예시 |
| --- | --- |
| 프론트엔드 | `feature/fe/12-login-page` |
| 백엔드 | `feature/be/13-login-api` |
| 데이터 처리 | `feature/data/14-data-preprocessing` |
| 머신러닝 | `feature/ml/15-recommendation-model` |
| 인프라 | `feature/infra/16-aws-deployment` |

## 5. 브랜치 전략별 생성 및 병합 기준

| 전략 | 일반 작업의 시작점 | 병합 대상 | 적합한 상황 |
| --- | --- | --- | --- |
| GitHub Flow | `main` | Pull Request를 통해 `main`에 병합 | 변경 사항을 자주 배포하는 팀 |
| Git Flow | `develop` | Pull Request를 통해 `develop`에 병합 | 다음 버전 개발과 운영 버전 관리를 병행하는 팀 |

Git Flow에서는 배포 준비와 긴급 수정에 별도 브랜치를 사용합니다.

- **배포 준비** — `develop`에서 `release/1.0.0`을 만들고 배포가 확정되면 `main`과 `develop`에 병합합니다.
- **긴급 수정** — `main`에서 `hotfix/24-payment-error`를 만들고 수정 사항을 `main`과 `develop`에 반영합니다.
