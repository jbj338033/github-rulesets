# GitHub Rulesets Templates

상황별로 바로 적용할 수 있는 GitHub Ruleset JSON 템플릿 모음.

## 템플릿 목록

| 파일 | 용도 | 주요 규칙 |
|------|------|----------|
| `minimal.json` | 1인/초소규모 프로젝트 | 삭제 금지, force push 금지 |
| `standard.json` | 일반 팀 프로젝트 | PR 1명 리뷰, CI 체크, 선형 히스토리 |
| `opensource.json` | 오픈소스 프로젝트 | code owner 리뷰, 최신 브랜치 필수 |
| `enterprise.json` | 기업/보안 중요 | 서명 커밋, 2명 리뷰, 커밋 패턴, 파일 크기/확장자 제한 |
| `release-branch.json` | 릴리스 브랜치 전용 | 생성 제한, 2명 리뷰, 통합 테스트 |

## 사용법

### GitHub CLI로 적용

```bash
# 저장소에 ruleset 생성
gh api repos/{owner}/{repo}/rulesets \
  --method POST \
  --input minimal.json
```

### 적용 전 테스트 (dry-run)

`enforcement`를 `"evaluate"`로 변경하면 실제 차단 없이 위반 여부만 확인 가능.

```json
"enforcement": "evaluate"
```

## 커스터마이징

### bypass_actors

Admin을 bypass에서 제외하려면 `bypass_actors`를 빈 배열로:

```json
"bypass_actors": []
```

### actor_id 참고

| ID | Role |
|----|------|
| 1 | Read |
| 2 | Triage |
| 3 | Write |
| 4 | Maintain |
| 5 | Admin |

### status checks

프로젝트의 CI job 이름에 맞게 수정:

```json
"required_status_checks": [
  { "context": "your-ci-job-name" }
]
```

### 이메일 패턴 (enterprise)

회사 도메인으로 변경:

```json
"pattern": "@your-company.com"
```

### 파일 크기 제한 (enterprise)

MB 단위, 1-100 범위:

```json
{
  "type": "max_file_size",
  "parameters": {
    "max_file_size": 10
  }
}
```

### 차단할 확장자 (enterprise)

필요에 따라 수정:

```json
"restricted_file_extensions": [".exe", ".dll", ".env", ".pem"]
```

## 브랜치 패턴

- `~DEFAULT_BRANCH` - 기본 브랜치 (main/master)
- `refs/heads/release/*` - release/로 시작하는 모든 브랜치
- `refs/heads/feature/**` - feature/ 하위 모든 브랜치
