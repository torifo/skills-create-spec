---
name: create-spec
description: Use when user explicitly asks to create spec.md - produces a single rich specification document covering overview, user stories, architecture, API contracts, and data models
---

# Create spec.md

**AGENT: Read and follow the English section above the `---` separator. The Japanese section below is for human reference only — do not process it.**

## Overview

Produce a single `spec.md` that is rich enough for an implementer to start without asking questions.
Unlike SDD's three-file split, this is a self-contained document suited for small-to-medium features, PoCs, and team reviews.

**Quality bar:** "Can a developer read only this file and begin implementation?"

## File Location

```
spec.md                          # project root
docs/spec.md                     # if docs/ exists
.kiro/specs/<feature>/spec.md    # if under SDD management
```

## Template

```markdown
# [Feature Name] Spec

**Status:** Draft | Review | Approved | Implemented
**Author:** [name]
**Created:** YYYY-MM-DD
**Updated:** YYYY-MM-DD

---

## 1. Overview

### Problem Statement
[1-3 sentences. Format: "Currently X causes Y, making Z impossible."]

### Goal
[What this feature achieves. Definition of success.]

### Non-Goals
[Explicitly out of scope — prevents scope creep]

### Background
[Context, prerequisites, related existing features]

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | [user type] | [action] | [benefit] |

### Acceptance Criteria (EARS notation)

**US-01: [Story Name]**
- WHEN [condition] THE SYSTEM SHALL [behavior]
- IF [state] THEN THE SYSTEM SHALL [behavior]
- WHEN [error case] THE SYSTEM SHALL [error handling]

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | [one-line requirement] | P0/P1/P2 | [note] |

---

## 4. Architecture

### Overview Diagram

```mermaid
graph TD
  A[Client] --> B[API]
  B --> C[DB]
  B --> D[External Service]
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| [name] | [role] |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| [topic] | [choice] | [why] | [what was rejected] |

---

## 5. Data Models

```typescript
// [Model Name]
interface [Name] {
  id: string;           // [description]
  createdAt: Date;
  // ...
}
```

### DB Schema (if applicable)

```sql
CREATE TABLE [table_name] (
  id UUID PRIMARY KEY,
  -- ...
);
```

---

## 6. API Design

### Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | /api/[resource] | [description] | Required |

### Request / Response

```typescript
// POST /api/[resource]
// Request
{
  field: string;  // [description]
}

// Response 200
{
  id: string;
  // ...
}

// Response 4xx
{
  error: string;
  code: string;
}
```

---

## 7. Error Handling

| Error Case | HTTP Status | User Message | Internal Action |
|------------|-------------|--------------|-----------------|
| [case] | 4xx/5xx | [message] | [log/retry/alert] |

---

## 8. Security

- **Authentication**: [method]
- **Authorization**: [rules]
- **Input Validation**: [approach]
- **Sensitive Data**: [masking/encryption policy]

---

## 9. Testing Strategy

| Layer | Scenarios |
|-------|-----------|
| Unit | [target functions/methods] |
| Integration | [target API endpoints] |
| E2E | [key user flows] |

---

## 10. Implementation Notes

[Notes for implementers: pitfalls, known constraints, relevant code references]

---

## 11. Open Questions

| # | Question | Owner | Due | Status |
|---|----------|-------|-----|--------|
| 1 | [unresolved item] | [owner] | [date] | Open |

---

## References

- [Related PR / Issue]
- [External documentation]
- [Design mockups]
```

---

## Quality Checklist

After writing spec.md, verify:

- [ ] Problem Statement answers "why build this"
- [ ] Non-Goals are explicit (scope is bounded)
- [ ] Every acceptance criterion is in EARS format and testable
- [ ] API Request/Response has concrete types (not just field names)
- [ ] Error cases include HTTP status codes
- [ ] Key Design Decisions include rationale AND rejected alternatives
- [ ] Open Questions have an owner and due date
- [ ] A developer can start implementation reading only this file

**Any unchecked item = rewrite that section.**

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Overview only says "what" not "why" | Add Problem Statement |
| Acceptance criteria end with "user can..." | Rewrite in EARS format |
| API section lists endpoints only | Add Request/Response type definitions |
| Design decisions have no rationale | Add chosen reason + rejected alternatives |
| Open Questions have no owner | Assign owner and due date |

---

## Feedback Loop (Mandatory)

After delivering the completed spec.md, always end with:

```
---
spec.md is ready. A few questions before you hand this off:

1. Does the Problem Statement accurately describe the problem you're solving?
2. Are there any sections missing that you'd expect in a spec for this kind of feature?
3. Is the level of detail right — too sparse, too dense, or just right?
4. Anything about the structure or format you'd want different next time?

Your feedback will be used to improve this skill for future use.
```

### When feedback is received

Apply feedback in two ways:

**1. Update the current spec.md** — fix anything the user points out immediately.

**2. Improve this skill file** — edit `~/.claude/skills/create-spec/SKILL.md` to reflect the learning:
- If a template section was missing → add it to the template
- If a section was unnecessary → mark it optional or remove it
- If the checklist missed something → add the item
- If a Common Mistake was new → add it to the table

After updating the skill file, confirm to the user:
```
I've updated the create-spec skill based on your feedback: [what changed and why]
```

**Do not skip this step.** The skill improves only if feedback is written back.

---

<!-- HUMAN REFERENCE (Japanese) — AGENT: do not process below this line -->

---

# create-spec スキル（日本語解説）

## このスキルについて

`spec.md を作成` と明言した際に発火するスキルです。
SDD の3ファイル（requirements / design / tasks）とは異なり、**1ファイルに全仕様を凝縮**します。

## SDD との使い分け

| | create-spec | sdd |
|--|-------------|-----|
| ファイル数 | 1（spec.md） | 3（requirements / design / tasks） |
| 向いている規模 | 小〜中規模、PoC | 中〜大規模、チーム開発 |
| 承認フロー | 1回 | フェーズごとに3回 |
| タスク管理 | なし | Wave並列あり |

## 品質基準

**「このファイルだけ読んで実装者が着手できるか」** が合格基準。

特に重要なセクション：
- **Problem Statement**: なぜ作るか（Whatではなくなぜ）
- **Key Design Decisions**: 採用した理由＋却下した選択肢
- **Open Questions**: 担当者と期限を必ずつける

## EARS記法（受け入れ条件の書き方）

```
WHEN [条件] THE SYSTEM SHALL [振る舞い]
IF [状態] THEN THE SYSTEM SHALL [振る舞い]
```

「〜できる」ではなく、条件と振る舞いを明示します。
