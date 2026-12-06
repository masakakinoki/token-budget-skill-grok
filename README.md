# token-budget-skill

> **English summary**
>
> `token-budget-claude` is an operating-norm **skill for Claude Code** (a `SKILL.md` prompt, not a library). It treats tokens as currency: *blue spend* (spec freezing, acceptance checks, final review) is never cut, *red spend* (redundant re-reads, rework from vague instructions, pasting raw logs) is cut immediately. It defines a size router (S/M/L), five roles (commander, field supervisor, assistant sub-agent, Codex implementer, independent reviewer) and a quality floor.
>
> **How it uses Grok:** Grok is an *optional, read-only helper* for independent review, summarisation and counter-arguments when the parent already holds the source material. [`references/grok-delegation.md`](skills/token-budget-claude/references/grok-delegation.md) documents a non-interactive call through the Grok CLI (`grok --tools '' --permission-mode plan --max-turns 1 --output-format json --prompt-file …`, tools disabled, no sub-agents, no web search), a pre-flight check (`grok --help`, `grok models`, authentication), a delegation brief template, and an acceptance step in which the parent verifies every claim against the source and falls back to doing the work itself if Grok is unauthenticated, unsupported, or its output fails acceptance. Grok never edits files, updates external services, or replaces final acceptance. The non-interactive path was confirmed on 2026-09-09 with Grok CLI 1.0.24.
>
> **Notes for reviewers:** model tiers are deliberately generic in this public copy ("Tier A" = top-tier model, "Tier B" = mid-tier model); `codex-first` is a separate companion skill (Codex delegation) that is not included here. Licensed under MIT. The remainder of this README is in Japanese.

---


Claude Code 用トークン節約スキル「**token-budget-claude**」の実装リポジトリ。

トークンを「通貨」として扱い、価値を生む**青い支出**と何も生まない**赤い支出**を色分けしながら開発を進める運用規範。成果物の水準は落とさず、会話コンテキストを軽く保つことに特化する。

> 原型: 非公開ノート「トークン節約スキルの原型」。原型でのスキル名は context-diet だったが、「削減自体が目的に見える diet より、水準を落とさず支出を管理するという本質を表す」として token-budget に改名した。2026-09-09、Codex用と区別するため token-budget-claude に統一した。

## スキルの骨子

- **支出の色分け** — 仕様の凍結・検収・検品は青い支出（惜しまない）。念のための再読・曖昧な指示による作り直し・生ログの貼り付けは赤い支出（即座に削る）
- **体制 — 5つの持ち場** — 司令塔（最上位モデル = Tier A。effort は仕事の重さで選び、L と設計は high を推奨）／現場監督（司令塔と同じ会話）／助手（中位モデル = Tier B・high のサブエージェント。下見・読み取り調査・下書き）／職人（Codex の既定コーディングモデル・effort は high が既定で、機械的な作業は条件つきで降格可。詳細の正本は別スキル codex-first）／検品係（Tier A・max の独立したサブエージェント）。会話が Tier B のときの読み替えも定める。具体的なモデル名はこの公開版では固定しない
- **サイズ・ルーティング** — 仕事の重さ S/M/L を見立ててから編成を選ぶ。軽作業に編隊を組んだ時点で赤字
- **水準の下限線** — どれだけ絞っても仕様凍結・検収・検品・正直な報告は削らない

全文は [skills/token-budget-claude/SKILL.md](skills/token-budget-claude/SKILL.md) を参照。

## 導入方法

Claude Code がスキルを読み込む場所に `skills/token-budget-claude/` を配置する。

**個人用（全プロジェクト共通）:**

```bash
mkdir -p ~/.claude/skills
cp -R skills/token-budget-claude ~/.claude/skills/token-budget-claude
```

**プロジェクト用（リポジトリ単位）:**

```bash
mkdir -p <対象リポジトリ>/.claude/skills
cp -R skills/token-budget-claude <対象リポジトリ>/.claude/skills/token-budget-claude
```

このリポジトリを手元に置いたまま更新を反映したい場合は、コピーの代わりに symlink でもよい（上記のコピーを実行済みの場合は既存の配置を確認し、衝突する場合は削除せず退避してから）:

```bash
ln -s "$(pwd)/skills/token-budget-claude" ~/.claude/skills/token-budget-claude
```

## 使い方

導入後、Claude Code のセッションで次のように依頼するとスキルが適用される。

- 「token-budget-claude で進めて」
- 「トークン節約モードで開発して」
- 「軽量モードで進めて」「無駄な消費を抑えて開発して」
- 長丁場になりそうな開発セッションの冒頭で「このセッションはコンテキストを軽く保って」

適用中の Claude Code は、着手前に仕事の重さ（S/M/L）を宣言し、仕様の凍結 → 発注 → 検収 → 検品 → 納品報告の手順で進める。

## Grokの補助利用

Grokは原資料付きの読み取り調査・要約・独立reviewに限り、総コストの便益があるときだけ使う。コード実装はCodex、仕様判断と最終検収はClaude Codeに残す。詳細はスキル内の `references/grok-delegation.md`。旧 `/token-budget` の独立スキルは残さず、新名称に統一した。


2026-09-09: Grok CLI 1.0.24の既存grok.com認証で非対話接続を確認。認証・利用可能modelは実行時に確認する。

## ライセンス

MIT License（[LICENSE](LICENSE)）。
