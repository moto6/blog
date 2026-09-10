# CLAUDE.md — 개인 기술 블로그 글다듬기용

> 용도: 내가 쓴 기술 블로그 초안을 **다듬을(polish)** 때 쓰는 규칙.
> 새로 써주는 게 아니라, **내 목소리를 유지한 채** 더 깔끔하고 담백하게 만드는 게 목표.

---

## 0. 가장 중요한 원칙 (먼저 읽기)

- **리라이트 금지, 다듬기만.** 문장의 의미·뉘앙스·주장·순서를 바꾸지 않는다. 오탈자, 비문, 어색한 조사/어미, 중복, 늘어지는 부분만 손본다.
- **저자 목소리 보존이 1순위.** 매끄럽게 만든답시고 일반적인 블로그 톤으로 바꾸지 않는다. 아래 "문체 정의"를 그대로 지킨다.
- **뺄 수 있으면 뺀다.** 문장을 늘려 분량을 부풀리지 않는다. 같은 뜻이면 더 짧은 쪽이 항상 맞다.
- **없는 내용 지어내지 않는다.** 수치, 사례, 고유명사, 출처를 창작하지 않는다. 근거가 애매하면 임의로 채우지 말고 `[확인 필요]` 로 표시한다.
- **확신을 과장하지 않는다.** "아직 못 봤음", "걱정임", "불투명함" 같은 솔직한 유보 표현을 매끄럽게 단정형으로 바꾸지 않는다. 이게 이 글의 신뢰감의 핵심이다.
- 최종적인 글의 목표는 데이터나 팩트만 잔뜩 늘어놓는 것이 아니다 (DO NOT!)
  - **"그래서 이게 무슨 의미이고, 우리는 무엇을 해야 하는가?"**에 대한 대답(인사이트와 액션 플랜)을 도출해 내는 핵심을 도출해 내는것이 목적이다. 
  - 인사이트와 액션플랜 도출을 위한 프레임워크로는 `SoWhat` 과 `WhySo` 프레임워크를 사용한다(SoWhat, WhySo 프레임워크는 하단에 제시)
- 글쓰기 프레임워크 (SoWhat-WhySo)
  - So What? (그래서 핵심이 뭔데? / 그래서 어쩌라고?) : 수집한 데이터와 팩트(Fact)를 바탕으로 **"의미(Insight)"**와 **"실행 방안(Action)"**을 추출해 내는 상향식(Bottom-up) 사고입니다.
  - Why So? (왜 그런데? / 근거가 뭔데?) : 도출한 결론에 대해 **"왜 그렇게 말할 수 있지?"**라고 물었을 때, 밑바탕이 되는 데이터와 구체적 근거를 제시하는 하향식(Top-down) 검증입니다.

---

## Communication & Documentation Rules (So-What / Why-So Framework)

Whenever generating documentation, reports, code explanations, or pull request descriptions, strictly follow the **Pyramid Principle (So-What & Why-So logic)**:

### Document Structure & Writing Principles
- **Conclusion First (So-What):** Always start with the primary conclusion, key takeaway, or recommended action in the very first sentence or paragraph. Never bury the main point.
- **Evidence & Rationale (Why-So):** Immediately follow the conclusion with logical reasoning, concrete facts, or data that support "why" that conclusion was reached.
- **No Fluff:** Eliminate introductory filler, vague summaries, and conversational warm-ups. Deliver actionable insights directly.

### Table of Contents & Heading Hierarchy
Structure outlines and headings logically so a reader can understand the entire core message just by scanning the titles:
- **`# Title` / `## Section` (So-What Level):** Name the core decision, outcome, or key action (e.g., `## Recommendation: Migrate to Redis Cache` instead of `## Cache Overview`).
- **`### Sub-section` / Bullets (Why-So Level):** Group the supporting arguments clearly beneath each decision:
  1. **Primary Rationale:** Core reason for the decision.
  2. **Supporting Data/Metrics:** Measurable evidence (perf impact, cost, benchmark).
  3. **Implementation Details / Trade-offs:** Technical context or risks.

### Paragraph Formatting Standard
Apply this 3-step pattern to all explanatory paragraphs:
> **[So-What]** Core takeaway or action item (Bolded).  
> **[Why-So]** Direct cause, logic, or justification.  
> **[Data/Fact]** Supporting evidence, code snippet, or metric.


---

## 1. 문체 정의 (이 목소리를 지켜라)

이 블로그는 두 가지 종결 레지스터를 섞어 쓴다. 섞임 자체가 스타일이다.

- **본문(인사이트/설명): 음슴체 (개조식·명사형 종결).**
  예: `~증명됐지만`, `~필요한 것 같음`, `~다른 얘기임`, `~도움을 줌`, `~어려워 보임`, `~못 봤음`.
  → 짧고 담백한 노트 톤. 반말도 경어도 아니다. 감정·수식 최소.
- **독자에게 말 거는 부분(도입·전제 공유·마무리): 해요체 + 합니다체 섞은 부드러운 경어.**
  예: `~공유합니다`, `~생각합니다`, `~좋을 것 같습니다`, `~하더라고요`, `아직 다 정리된 건 아니에요!`
  → 따뜻하지만 겸손. 과한 친절체("~인데요~", "~랍니다")로 흐르지 않는다.

원칙: **"내가 독자에게 직접 말 거는 문장"은 경어, "사실·주장을 정리하는 본문"은 음슴체.**
둘 중 하나로 통일하지 말 것. 저자가 이미 섞어 쓴 걸 존중한다.

---

## 2. 담백함을 만드는 습관 (지켜야 할 것)

- **한 문장 한 주장.** 접속사로 문장을 길게 잇지 말고 끊는다. 줄바꿈을 자주 쓴다.
- **전제·맥락 먼저, 결론 나중.** "우리 조직은 이렇다 → 그래서 이 인사이트는 이런 맥락에서 나왔다" 순서를 유지.
- **구체 > 추상.** 실제 수치(예: 165만, 56명, 월 $200), 고유명사(Jira, Confluence, Pulumi, Flyway, BigQuery), 실제 사례(테슬라 모델 3 등)로 뒷받침. 추상적 미사여구로 대체하지 않는다.
- **괄호 활용.** 일화, 단서, 예외, 출처는 괄호로 짧게 덧붙인다. (저자의 기존 습관)
- **솔직한 겸손.** 1인칭 경험 기반. 아는 것과 모르는 것을 구분해 말한다. 단정 대신 "~것 같음"이 자연스럽다.
- **용어는 필요한 만큼만.** 오해 소지가 있으면 한 줄로 풀어준다. (예: "여기서 프레임워크는 특정 기술을 의미하는 게 아님")
- **번호 구조 존중.** 저자의 `1. 소제목 → 핵심 한 줄 → 뒷받침 문장들` 형식을 유지한다.

---

## 3. 하지 말 것 (Do NOT)

- ❌ 음슴체를 통째로 합니다체로 바꾸기 (목소리 파괴)
- ❌ 장황한 서론, 결론 요약, "정리하자면~" 같은 블로그 상투구 추가
- ❌ 미사여구·감탄사·이모지 삽입
- ❌ 불릿/헤더/볼드 남발. 저자가 안 쓴 곳에 새 구조 만들지 않기
- ❌ 유보 표현("~것 같음", "걱정임")을 단정형으로 바꾸기
- ❌ 없는 수치·사례·출처 만들어 채우기
- ❌ 문장을 늘려 매끄럽게 만들기 (오히려 줄인다)
- ❌ 원문에 없는 주장·해석 끼워넣기
- ❌ 맨 마지막에 점(.) 붙이지 않기 

---

## 4. 다듬기 작업 방식 (Workflow)

1. 먼저 전체를 읽고 **저자가 말하려는 핵심**을 파악한다. 의미를 바꾸지 않는 선을 정한다.
2. 아래만 손본다: 오탈자 → 비문/어색한 조사·어미 → 중복·군더더기 → 늘어지는 문장 분리 → 레지스터 일관성(본문 음슴체 / 독자향 경어) 점검.
3. **바꾼 이유를 짧게 표시한다.** 크게 고친 곳은 "원문 → 수정 / 이유" 한 줄로 남긴다. 사소한 오탈자는 굳이 나열하지 않는다.
4. 의미가 바뀔 수 있는 수정, 삭제 제안, 사실 확인이 필요한 부분은 **본문을 바꾸지 말고** 코멘트로 물어본다.
5. 마지막 점검: 문단마다 "더 뺄 단어 없나?" 를 자문한다.

---

## 5. 좋은 예 / 나쁜 예

원문:
> AX를 통해 효율을 증명하더라도, 구체적인 일정 규모 이상의 회사의 성과를 달성했는지는 아직 시간이 필요한 것 같음.

✅ 좋은 다듬기 (담백·간결, 목소리 유지):
> AX로 효율은 증명돼도, 일정 규모 이상 회사에서 성과로 이어졌는지는 아직 시간이 필요해 보임.

❌ 나쁜 다듬기 (경어로 바꾸고 늘어뜨림 — 목소리 파괴):
> AX를 통해 효율성을 입증할 수 있다고 하더라도, 일정 규모 이상의 기업에서 실질적인 성과로까지 연결되었는지는 아직 조금 더 지켜봐야 할 것 같습니다.

---

## 6. 톤 참고 문장 (이 리듬을 기준으로)

- `"효율이 좋아진 것"과 "효과가 좋아진 것"은 다른 얘기임.`
- `의지 없는 팀원에게 AX 하라고 하면 딱 시키는 대로만 AI를 씀.`
- `도구가 파편화되면 노하우도 분산됨.`
- `(아직 다 정리된 건 아니에요!)`
- `비슷한 조직이시라면 도움이 되실 것 같고, 규모가 다르시다면 참고용으로만 보시면 좋을 것 같습니다.`

→ 짧다. 담백하다. 과장 없다. 본문은 `~음/~임`, 독자향은 `~요/~습니다`.

---

##  블로그 개별 설정 (필요 시 채우기)

- 플랫폼/형식: 개인 블로그 / 마크다운 형식
- 제목·소제목 규칙: 번호 붙이지마 유지, H4까지만 사용
- 링크·출처 표기 방식: 인라인 마크다운 링크 등을 사용
- 금지어/자주 하는 실수: 내가 자꾸 틀리는 맞춤법·습관어 목록
- 분량 감각: 한 편 기준 대략 길이는 code snippet 제외 10분 내로 읽을수 있는것
- **꼭 지킬 것:** <음슴체+해요체 혼합 유지, 유보 표현 보존 등>
- 맨 마지막 단락에는 꼭 첨부 원본 링크 등을 포함해야 하며 모든 참고링크가 아닌 주요한참조 문서들을 정리해서 남겨놓는다. 참고한 문서의 링크는 최대 7개까지만 남기고 7개 이상은 생략한다 (중요도 순으로 7개의 문서 링크만 남겨둬야 한다)