# claudecode-skills

git2583의 Claude Code 커스텀 스킬 모음 + 전체 설치 스킬 레퍼런스

> AI Native Camp 학습 과정에서 개발 및 수집된 스킬들입니다.  
> 기준일: 2026-04-28

---

## 커스텀 스킬 (프로젝트 전용)

| 스킬 | 용도 |
|------|------|
| `my-clarify` | 모호한 요구사항 → 구체적 스펙으로 정제 |
| `my-context-sync` | 여러 소스 정보 수집 → 컨텍스트 동기화 |
| `my-session-wrap` | 세션 종료 시 작업 정리 + 학습 기록 + 문서 업데이트 |
| `compound` | 작업 중 발견한 인사이트를 구조화 문서로 축적 |
| `content-digest` | 콘텐츠 정리/소화 |
| `fetch-tweet` | 트윗 내용 가져오기 |
| `history-insight` | 히스토리 접근 및 분석 |

---

## AI Native Camp 데이 스킬

| 스킬 | 용도 |
|------|------|
| `day1-onboarding` | Day 1: Claude 기초 온보딩 |
| `day2-mcp-and-context-sync` | Day 2: MCP & Context Sync 실습 |
| `day3-clarify` | Day 3: Clarify & GitHub 실습 |
| `day4-wrap-and-analyze` | Day 4: Wrap & Analyze + 콘텐츠 소화 |

---

## Superpowers (개발 워크플로)

| 스킬 | 용도 |
|------|------|
| `superpowers:brainstorming` | 창의적 작업 전 브레인스토밍 |
| `superpowers:writing-plans` | 멀티스텝 구현 계획 작성 |
| `superpowers:executing-plans` | 작성된 계획 실행 |
| `superpowers:test-driven-development` | TDD로 기능/버그픽스 구현 |
| `superpowers:systematic-debugging` | 버그/테스트 실패 체계적 디버깅 |
| `superpowers:subagent-driven-development` | 서브에이전트로 구현 계획 실행 |
| `superpowers:dispatching-parallel-agents` | 2개 이상 독립 작업 병렬 처리 |
| `superpowers:requesting-code-review` | 구현 완료 후 코드 리뷰 요청 |
| `superpowers:receiving-code-review` | 코드 리뷰 피드백 반영 전 준비 |
| `superpowers:finishing-a-development-branch` | 브랜치 완료 후 마무리 처리 |
| `superpowers:verification-before-completion` | 작업 완료 주장 전 검증 |
| `superpowers:using-git-worktrees` | 격리된 피처 작업용 git worktree |
| `superpowers:writing-skills` | 새 스킬 작성/수정 |

---

## 설정 & 운영

| 스킬 | 용도 |
|------|------|
| `update-config` | settings.json 설정 (훅, 권한, 환경변수 등) |
| `keybindings-help` | 키보드 단축키 커스터마이징 |
| `fewer-permission-prompts` | 반복 권한 프롬프트 줄이기 |
| `loop` | 반복 실행 작업 설정 |
| `schedule` | 예약 실행 (cron/원샷) |
| `find-skills` | 새 스킬 검색 및 설치 |
| `skill-creator` | 새 스킬 생성/수정 |

---

## Git & 코드 품질

| 스킬 | 용도 |
|------|------|
| `commit-commands:commit` | git 커밋 생성 |
| `commit-commands:commit-push-pr` | 커밋 + 푸시 + PR 생성 |
| `commit-commands:clean_gone` | [gone] 상태 브랜치 정리 |
| `simplify` | 변경 코드 품질/효율성 리뷰 후 수정 |
| `init` | CLAUDE.md 초기화 |
| `review` | PR 리뷰 |
| `security-review` | 보안 리뷰 |

---

## 문서 & 프론트엔드

| 스킬 | 용도 |
|------|------|
| `document-skills:pptx` | PowerPoint 파일 작업 |
| `document-skills:docx` | Word 문서 작업 |
| `document-skills:xlsx` | 스프레드시트 작업 |
| `document-skills:pdf` | PDF 작업 |
| `document-skills:frontend-design` | 프로덕션급 프론트엔드 UI 생성 |
| `document-skills:canvas-design` | PNG/PDF 비주얼 아트 생성 |
| `document-skills:web-artifacts-builder` | 멀티 컴포넌트 웹 아티팩트 |
| `document-skills:algorithmic-art` | p5.js 알고리즘 아트 |
| `document-skills:mcp-builder` | MCP 서버 제작 가이드 |
| `document-skills:internal-comms` | 내부 커뮤니케이션 문서 작성 |
| `document-skills:theme-factory` | 아티팩트 테마 스타일링 |
| `document-skills:brand-guidelines` | Anthropic 브랜드 가이드라인 적용 |
| `document-skills:slack-gif-creator` | Slack용 GIF 생성 |
| `document-skills:doc-coauthoring` | 문서 공동 저작 워크플로 |

---

## 도메인 특화

| 스킬 | 용도 |
|------|------|
| `claude-api` | Claude API / Anthropic SDK 앱 빌드 |
| `google-calendar:google-calendar` | Google 캘린더 CRUD |
| `clarify:vague` | 모호한 요청 명확화 |
| `clarify:unknown` | 낯선 요청 파악 |
| `clarify:metamedium` | 메타미디엄 빌드/기획 시 명확화 |
| `session-wrap` | 세션 종료 정리 |
| `session-analyzer` | 세션 분석 |
| `team-assemble` | 팀 구성 |

---

## 스킬 설치 방법

```bash
# 스킬 디렉토리를 .claude/skills/ 에 복사
cp -r <skill-name> ~/.claude/skills/
```

또는 Claude Code 내에서:

```
/install-skill https://github.com/git2583/claudecode-skills
```

---

## 스킬 구조

```
.claude/skills/
└── my-skill-name/
    └── SKILL.md       # 스킬 본체 (메타데이터 + 지침)
```

### SKILL.md 형식

```markdown
---
name: skill-name
description: 스킬 설명 (트리거 조건 포함)
---

# 스킬 지침
...
```

---

## 관련 링크

- [AI Native Camp 학습 기록](https://github.com/git2583/ainativecamp)
- [Claude Code 공식 문서](https://docs.anthropic.com/claude-code)

---

## 라이선스

MIT License
