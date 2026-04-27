# claudecode-skills

git2583의 Claude Code 커스텀 스킬 모음입니다.

## 소개

[Claude Code](https://claude.ai/code)의 **Skill** 기능을 활용해 반복적인 작업 패턴을 자동화하고, 나만의 워크플로를 구축하는 스킬들을 공유합니다.

AI Native Camp 학습 과정에서 개발된 스킬들이 포함되어 있습니다.

---

## 스킬 목록

| 스킬 | 트리거 | 설명 |
|------|--------|------|
| `my-clarify` | "clarify", "요구사항 정리" | 모호한 요구사항을 구체적인 스펙으로 정제 |
| `my-context-sync` | "싱크해줘", "sync" | 여러 소스(Slack, Notion, GitHub)에서 정보 수집 후 컨텍스트 동기화 |
| `my-session-wrap` | "wrap", "세션 정리" | 세션 종료 시 작업 정리 + 학습 기록 + 문서 업데이트 (2-Phase Pipeline) |
| `compound` | 자동 트리거 | 작업 중 발견한 인사이트를 구조화된 문서로 축적 |

---

## 스킬 설치 방법

### 1. 스킬 파일 다운로드

```bash
# 원하는 스킬 디렉토리를 .claude/skills/ 에 복사
cp -r my-clarify ~/.claude/skills/
```

### 2. 또는 Claude Code에서 직접 설치

```
/install-skill https://github.com/git2583/claudecode-skills
```

---

## 스킬 구조

각 스킬은 다음 구조를 따릅니다:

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

## 스킬 개발 철학

1. **재현 가능성**: 동일한 입력에 동일한 품질의 출력
2. **컨텍스트 인식**: 현재 프로젝트/상황에 맞는 동작
3. **최소 개입**: 필요한 것만 물어보고 나머지는 자동화
4. **학습 축적**: 작업 결과를 문서화하여 다음 세션에 활용

---

## 관련 링크

- [AI Native Camp 학습 기록](https://github.com/git2583/ainativecamp) — 스킬 개발 과정과 인사이트
- [Claude Code 공식 문서](https://docs.anthropic.com/claude-code)
- [Superpowers Skills](https://github.com/anthropics/claude-code) — 공식 스킬 레퍼런스

---

## 라이선스

MIT License — 자유롭게 사용, 수정, 배포하세요.
