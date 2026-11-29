# hack-vibe-skills-anti-ai-slop

Checks a design, page, UI or piece of UI copy against 60 signals that make work look AI-generated. The signals are grouped in 8 categories and each has a severity. Use it before shipping, or while designing to avoid the patterns.

## Install

```
/plugin marketplace add hack-vibe-x/hack-vibe-skills
/plugin install hack-vibe-skills-anti-ai-slop@hack-vibe-skills
```

Only this plugin is installed. Other plugins in the marketplace are not loaded.

## Use

Ask in plain words, or run `/hack-vibe-skills-anti-ai-slop:anti-ai-slop`.

- "Does this landing page look AI-generated?"
- "Run the quick check on this component."
- "Audit this page for AI slop and tell me what to fix first."

| Depth | Time | What |
|---|---|---|
| Quick check | about 5 min | The 5 strongest signals |
| Full check | about 15 min | All 60 signals in 8 categories |
| Look at the real thing | about 2 min | Render the page or open the screenshot and compare with what was flagged |

Severity: 🔴 critical (6) fix before shipping · 🟠 high (29) fix unless justified · 🟡 medium (25) judge by context.

## What is in it

| Path | Contents |
|---|---|
| `skills/anti-ai-slop/SKILL.md` | The skill: workflow, report format, verdict rule |
| `skills/anti-ai-slop/quick-check.md` | The 5 strongest signals and how to spot them |
| `skills/anti-ai-slop/checklist.md` | All 60 signals with IDs, reasons and severity |

## Reference skills

Other design-taste and anti-slop skills this one was written alongside. The notes are short summaries and may differ from what the repositories contain today.

| Skill | Author | Link | Note |
|---|---|---|---|
| Hallmark | Nutlope | https://github.com/nutlope/hallmark | Pre-ship gates; the broadest check |
| taste-skill | leonxlnx | https://github.com/leonxlnx/taste-skill | Tuning dials for variance, motion and density |
| unslop-ui-skill | claudiusararu | https://github.com/claudiusararu/unslop-ui-skill | Catalog of AI design tells |
| anti-slop-design-skills | jhuse25 | https://github.com/jhuse25/anti-slop-design-skills | UI, slides and documents |
| avoid-ai-design | funboy322 | https://github.com/funboy322/avoid-ai-design | Light scanner with no dependencies |
| Impeccable | pbakaus | https://github.com/pbakaus/impeccable | Design systems and components |
| Design Taste | h3nryprod01 | https://github.com/h3nryprod01/design-taste | Front-end focus |
| agent-design-taste | aievolutionpl | https://github.com/aievolutionpl/agent-design-taste | Agent-based design review |
| mobile-taste-skill | draftbit | https://github.com/draftbit/mobile-taste-skill | Mobile UI |
| Design Taste Frontend | leonxlnx | (variant of taste-skill, no separate link) | Front-end variant of taste-skill |

## What it creates

| Where | What | Remove |
|---|---|---|
| Nothing | The skill only reads what you give it and writes a report in the chat. It leaves no folder, file, storage key, scheduled job or environment variable. | |

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.

---

# 한국어

디자인, 페이지, UI, UI 문구가 AI가 만든 티가 나는지 60개 신호로 점검합니다. 신호는 8개 분류로 나뉘고 신호마다 심각도가 있습니다. 내보내기 전 점검에도, 디자인하는 중에 그 패턴을 피하는 데에도 씁니다.

## 설치

```
/plugin marketplace add hack-vibe-x/hack-vibe-skills
/plugin install hack-vibe-skills-anti-ai-slop@hack-vibe-skills
```

이 플러그인만 설치됩니다. 마켓플레이스의 다른 플러그인은 불러오지 않습니다.

## 쓰는 법

평소 말로 요청하거나 `/hack-vibe-skills-anti-ai-slop:anti-ai-slop`을 부릅니다.

- "이 랜딩 페이지 AI 티 나는지 봐줘"
- "이 컴포넌트 빠른 점검 해줘"
- "AI슬롭 점검해서 뭐부터 고칠지 알려줘"

| 깊이 | 시간 | 내용 |
|---|---|---|
| 빠른 점검 | 약 5분 | 가장 강력한 신호 5개 |
| 꼼꼼한 점검 | 약 15분 | 8개 분류 60개 신호 전부 |
| 실물 확인 | 약 2분 | 화면을 띄우거나 스크린샷을 열어 짚은 곳과 대조 |

심각도: 🔴 치명(6개) 내보내기 전에 고침 · 🟠 높음(29개) 이유가 없으면 고침 · 🟡 보통(25개) 맥락에 따라 판단.

## 들어 있는 것

| 위치 | 내용 |
|---|---|
| `skills/anti-ai-slop/SKILL.md` | 스킬 본문: 작업 순서, 보고 형식, 판정 규칙 |
| `skills/anti-ai-slop/quick-check.md` | 가장 강력한 신호 5개와 찾는 법 |
| `skills/anti-ai-slop/checklist.md` | 60개 신호 전체. ID, 이유, 심각도 |

## 참고한 스킬

이 스킬과 함께 참고한 다른 디자인 취향·AI슬롭 스킬입니다. 비고는 짧은 요약이라 저장소의 현재 내용과 다를 수 있습니다.

| 스킬 | 만든 사람 | 링크 | 비고 |
|---|---|---|---|
| Hallmark | Nutlope | https://github.com/nutlope/hallmark | 출시 전 점검 항목. 가장 폭넓음 |
| taste-skill | leonxlnx | https://github.com/leonxlnx/taste-skill | 변화, 모션, 밀도를 조절하는 다이얼 |
| unslop-ui-skill | claudiusararu | https://github.com/claudiusararu/unslop-ui-skill | AI 디자인 특징 목록 |
| anti-slop-design-skills | jhuse25 | https://github.com/jhuse25/anti-slop-design-skills | UI, 슬라이드, 문서 |
| avoid-ai-design | funboy322 | https://github.com/funboy322/avoid-ai-design | 의존성 없는 가벼운 스캐너 |
| Impeccable | pbakaus | https://github.com/pbakaus/impeccable | 디자인 시스템과 컴포넌트 |
| Design Taste | h3nryprod01 | https://github.com/h3nryprod01/design-taste | 프론트엔드 중심 |
| agent-design-taste | aievolutionpl | https://github.com/aievolutionpl/agent-design-taste | 에이전트 기반 디자인 검토 |
| mobile-taste-skill | draftbit | https://github.com/draftbit/mobile-taste-skill | 모바일 UI |
| Design Taste Frontend | leonxlnx | (taste-skill의 변형, 별도 링크 없음) | taste-skill의 프론트엔드 변형 |

## 만드는 것

| 위치 | 내용 | 지우는 법 |
|---|---|---|
| 없음 | 스킬은 받은 내용을 읽고 대화창에 보고서를 쓸 뿐입니다. 폴더, 파일, 저장 키, 예약 작업, 환경 변수를 남기지 않습니다. | |

## 라이선스

Apache License 2.0입니다. `LICENSE`와 `NOTICE`를 보세요.
