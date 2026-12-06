# Grokへの読み取り委任

> **English summary:** How to delegate *read-only* work (independent review, summarisation, counter-arguments) to Grok from a Claude Code parent. Steps: (1) pre-flight with `grok --help` / `grok models` and stop if not authenticated; (2) write a delegation brief to a private temp file containing only the source excerpts the parent already fetched; (3) run the Grok CLI non-interactively with tools disabled (`--tools ''`, `--no-subagents`, `--disable-web-search`, `--permission-mode plan`, `--max-turns 1`, `--output-format json`, `--prompt-file`); (4) keep only `text`, `stopReason`, `num_turns` (and `usage`) from the JSON; (5) the parent verifies every claim against the source and recovers the work itself on failure. No credentials are read, no new API keys are created, permissions are never widened to make a call pass. The Japanese original follows.

親はClaude Code。コード実装は既存のcodex-first、最終検収はClaude Codeの責務を維持する。このreferenceはGrokへ委任するときだけ読む。

## Preflight

`grok --help` と `grok models` で現在の構文・認証・利用可能modelを確認する。2026-09-09のGrok CLI 1.0.24では下記の非対話経路で実行できた。利用可能modelから対象に合うものを選び、model名や単価は固定しない。

`You are not authenticated.`、model不在、permission拒否なら親が回収する。認証情報の読み出し、新規API key作成、権限緩和で通さない。ユーザーが認証修復を依頼した場合のみ、別の認証操作として既存の安全なlogin経路を扱う。

## 発注

発注書を私有一時ファイルに保存し、shellでprompt本文を展開しない。

```text
【役割】渡された原資料だけを使う独立review。tool・再委任・ファイル編集・外部更新・外部サービスへの記録は禁止。
【目的】何を確認するか
【原資料】必要な抜粋。参照位置を付ける。
【DoD】指摘の根拠が原資料にあり、事実と仮説が区別されていること。
【出力】結論、根拠の参照位置、重大な抜け、不確実な点。短く返す。
【記録先】指定済みURLがある場合のみ。識別用であり子から記録しない。
```

```bash
grok --cwd /absolute/task-workspace --model VERIFIED_MODEL_ID \
  --no-subagents --disable-web-search --tools '' \
  --permission-mode plan --max-turns 1 --output-format json \
  --prompt-file /absolute/private-temp/review.txt
```

`VERIFIED_MODEL_ID`、workspace、prompt pathは確認した値に置き換える。入力にはsecretを含めない。URLだけ渡して取得済みとみなさない。Web調査が必要なら親が取得してから渡す。

stdoutのJSONは処理側で`text`、`stopReason`、`num_turns`、必要なら`usage`に絞る。`thought`や全ログは親の会話・作業ログに転記しない。終了codeが0でも、本文空・max-turns到達・要求未達なら合格としない。上記CLI経路が非対応ならpermissionを広げず親へ戻す。

## 検収と回収

Claude Codeが各指摘を原資料と照合する。誤読・根拠不足・不完全な回答はそのまま採用しない。必要な部分を親で処理し、Grok由来か親が訂正した結果かを区別して伝える。新しい懸念や変更が生じた場合は必要な再検証を行う。

Grok本人によるreviewがDoDなら、回収した親の回答は代替・暫定として返し、元のDoDを完了扱いしない。通常の補助reviewなら、検収済みの結果を使って本来の作業を継続する。

会話全体の節約を判断する。短い入力でもCLI固有のcontextや発注・検収コストがあるため、全ての作業をGrokへ振らない。実測なしに削減率や品質同等性を保証しない。
