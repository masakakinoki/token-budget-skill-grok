# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリの目的

Claude Code 用トークン節約スキル「**token-budget-claude**」の実装リポジトリ。
原型は非公開ノート「トークン節約スキルの原型」（旧名 **context-diet**）。現在の正本はこのGitリポの skills/token-budget-claude/。

スキル名は context-diet → token-budget → token-budget-claude の順に改名済み。現行の呼び出しは token-budget-claude に統一する（過去の名称を説明する注記は可）。

## 現在の状態と目標構成

既存スキルを /token-budget-claude へ改名し、Grokの読み取り委任referenceを追加済み。コード用のビルド環境は不要。

目標とする納品物:

1. `skills/token-budget-claude/SKILL.md` — frontmatter に name / description を含む正式なスキル定義
2. 原型の全11セクションを過不足なく反映（下記参照）
3. 必要に応じて `references/` 等への分割
4. README.md の更新（概要・導入方法・使い方）

スキル作成・検証には **skill-creator** スキルを必ず使用する。

## 原型の必須セクション（欠落ゼロが合格ライン）

1. 何のためのスキルか
2. 支出の色分け（青い支出／赤い支出）
3. 体制 — 5つの持ち場（司令塔=最上位モデル Tier A（effort は仕事の重さで選ぶ。S は low/medium、M は medium、L と設計は high を推奨）／現場監督=司令塔と同じ会話／助手=中位モデル Tier B・high のサブエージェント／職人=Codex（既定コーディングモデル・effort は high 既定、条件つきで low/medium や軽量モデルへ降格、xhigh/max/ultra へ昇格。数値と指定方法の正本は codex-first）／検品係=Tier A・max の独立したサブエージェント）。原型は4つの持ち場で、2026-11-11 に助手を追加した
4. サイズ・ルーティング（S/M/L）
5. 進行手順（手順0〜6）
6. コンテキストの番人としての掟（入り・出・往復を絞る、単価を上げない）
7. 職人への発注書様式（/goal 必須。行順は 作業ログURL → /goal → 本文。様式は codex-first の「発注書」と同じに保つ）
8. ユーザー確認の作法（AskUserQuestion）
9. 水準の下限線
10. 納品前の指差し確認
11. 危険信号

## スキルの中核思想（実装時にぶらさないこと)

- トークンを「通貨」として扱い、価値を生む「青い支出」と何も生まない「赤い支出」を色分けして予算管理する
- 削るのは消費であって成果物の水準ではない。両者が衝突したら常に水準を取る
- このスキルの実装プロセス自体にも同じ規範を適用する（下見はサブエージェントに委譲し結論のみ持ち帰る、同一ファイルの再読禁止、調査生ログを会話に貼らない、検品は揃った状態で一度だけ）

## 制約

- 作業場所はこのリポジトリ内のみ。リポジトリ外のファイル・設定、`~/.claude/plugins/` 配下には触れない
- 検収方法: SKILL.md の frontmatter・構成を skill-creator の仕様と突き合わせる／原型セクションと成果物の対応表を提示する／git status がクリーンで変更が意味単位でコミットされていることを確認する

## Grok追加時の境界

Grokは任意の読み取り補助。既存のCodexモデル・effort・呼び出し方針は維持し、最終検収はClaude Codeに残す。旧名の独立スキルは作らない。
