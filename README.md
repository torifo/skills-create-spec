[English](#english) | [日本語](#日本語)

---

## English

### skills-create-spec

> Generate a rich, self-contained spec.md ready for implementation

A [Claude Code](https://claude.ai/code) skill that produces a single `spec.md` covering all the detail an implementer needs — no follow-up questions required. Unlike SDD's three-file split, this is a self-contained document suited for small-to-medium features, PoCs, and team reviews.

#### Install

```bash
git clone https://github.com/torifo/skills-create-spec /tmp/skills-create-spec
cp -r /tmp/skills-create-spec/create-spec ~/.claude/skills/
```

#### Usage

Ask Claude to create a spec:

```
create spec.md for [feature description]
```

**What it produces:**

| Section | Contents |
|---------|----------|
| Overview | Problem statement, goal, non-goals, background |
| User Stories | Persona / want / so-that table with EARS acceptance criteria |
| Functional Requirements | Prioritized requirement list (P0/P1/P2) |
| Architecture | Mermaid diagram, component responsibilities, design decisions with rationale |
| Data Models | TypeScript interfaces and SQL schema |
| API Design | Endpoints, request/response types, error codes |
| Error Handling | Error cases with HTTP status and internal action |
| Security | Auth, authorization, input validation, sensitive data policy |
| Testing Strategy | Unit / integration / E2E scenarios |
| Open Questions | Owner and due date per question |

**Quality bar:** After writing, the skill checks: *"Can a developer read only this file and begin implementation?"* Any unchecked item triggers a rewrite of that section.

**Feedback loop:** The skill ends every delivery with 4 questions about accuracy, completeness, density, and format — and writes feedback directly back into `~/.claude/skills/create-spec/SKILL.md` so it improves over time.

#### vs. SDD

| | skills-create-spec | [skills-sdd](https://github.com/torifo/skills-sdd) |
|--|--------------------|----------------------------------------------------|
| Files | 1 (spec.md) | 3 (requirements / design / tasks) |
| Best for | Small–medium, PoC | Medium–large, team projects |
| Approval gates | Once | Per phase (×3) |
| Task management | None | Wave-based parallel tasks |

#### Related Skills

- [skills-sdd](https://github.com/torifo/skills-sdd) — three-phase spec-driven development for larger features

---

## 日本語

### skills-create-spec

> 実装者がすぐ着手できる自己完結型の spec.md を生成する

[Claude Code](https://claude.ai/code) のスキル。追加質問なしで実装者が着手できる `spec.md` を1ファイルで生成します。SDDの3ファイル構成（requirements / design / tasks）とは異なり、小〜中規模の機能・PoC・チームレビューに適した単一ドキュメントです。

#### インストール

```bash
git clone https://github.com/torifo/skills-create-spec /tmp/skills-create-spec
cp -r /tmp/skills-create-spec/create-spec ~/.claude/skills/
```

#### 使い方

```
[機能の説明]のspec.mdを作成して
```

**生成されるセクション:**

| セクション | 内容 |
|-----------|------|
| Overview | 問題提起・ゴール・Non-Goals・背景 |
| User Stories | ペルソナ/目的/効果の表 + EARS形式の受け入れ条件 |
| Functional Requirements | 優先度付き要件一覧（P0/P1/P2） |
| Architecture | Mermaidダイアグラム・コンポーネント責務・採用理由付き設計決定 |
| Data Models | TypeScriptインターフェースとSQLスキーマ |
| API Design | エンドポイント・リクエスト/レスポンス型・エラーコード |
| Error Handling | HTTPステータスとインターナルアクション付きエラーケース |
| Security | 認証・認可・入力検証・機密データポリシー |
| Testing Strategy | ユニット/インテグレーション/E2Eのシナリオ |
| Open Questions | 担当者と期限付きの未解決事項 |

**品質基準:** 作成後、「このファイルだけ読んで実装者が着手できるか」を確認。未達成の項目はセクションを書き直します。

**フィードバックループ:** 納品のたびに4つの確認質問（正確性・網羅性・密度・フォーマット）を添え、フィードバックを `~/.claude/skills/create-spec/SKILL.md` に直接書き戻してスキルを改善します。

#### SDD との使い分け

| | skills-create-spec | [skills-sdd](https://github.com/torifo/skills-sdd) |
|--|--------------------|----------------------------------------------------|
| ファイル数 | 1（spec.md） | 3（requirements / design / tasks） |
| 向いている規模 | 小〜中規模、PoC | 中〜大規模、チーム開発 |
| 承認フロー | 1回 | フェーズごとに3回 |
| タスク管理 | なし | Wave並列あり |

#### 関連スキル

- [skills-sdd](https://github.com/torifo/skills-sdd) — 大きな機能向けの3フェーズ仕様駆動開発

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo
