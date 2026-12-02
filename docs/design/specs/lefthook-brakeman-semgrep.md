# lefthook-brakeman-semgrep specification

2026-12-02: Semgrep は採らないと人が決めた（PR #837 のレビュー。理由は `docs/decisions/test-and-check-tool-selection.md` の Considered Options の「Semgrep」の項）。この仕様は Brakeman だけを扱う。ファイル名の `semgrep` は当初の名残で、参照を壊さないため変えない。経緯は計画 `docs/design/plans/active/lefthook-brakeman-semgrep.md` の Decision Log にある。

## Approved requirements

## 要件: lefthook に Brakeman（pre-push）を入れる

- 依頼: tb-13xb6（依頼 gc-wvsr の一部、human-request-part）
- build root: tb-dq5i9（superpowers-build、autonomous）
- この要件を書いた bead: tb-l05hr（requirements.write-requirements-spec、iteration 1、attempt 1）
- 承認済みの設計: /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/design.md（承認の記録: /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/design-approval.md、承認レーン tb-4adpe）
- 土台ブランチ: `ci/add-mutant-report`
- `docs/superpowers/specs/` への写し: 置かない。正本はこのファイル

### Problem Statement

tascon-backend では、Brakeman は CI の job `brakeman` でしか走らない。そのため、警告の出る変更は push して CI が落ちるまで分からない。人の返事（tb-13xb6 に原文）は、ルール `.claude/rules/lefthook-ci-placement.md` の「lefthookの段」と「lefthookでの直し」に合わせて、Brakeman を pre-push（プロジェクト全体が要る）で走らせるよう求めている。手元のフックでも CI と同じコマンドで走らせる必要がある。

### W6H

- Who（誰のため）: tascon-backend で Dev Container を使ってコミット・push する開発者（人と AI のエージェント）
- What（何を）: lefthook の pre-push に Brakeman を足す
- When（いつ走るか）: push のたび
- Where（どこで）: 変えるのは `lefthook.yml` だけ（決定記録の `Related Files` を除く）。作業の枝は `ci/add-mutant-report` の上に積む
- Why（なぜ）: 問題を push や CI の前に手元で見つけるため。段の割り当ては人の返事とルール `lefthook-ci-placement` で決まっている
- How（どう走らせるか）: `bin/bundle exec brakeman --no-pager`（CI の job `brakeman` と同じ）。直さず、報告して落とすだけ

### User Stories

- 開発者として、Brakeman が警告を出すコードを push しようとしたとき、push の時点で止められたい。CI の job `brakeman` が落ちる前に直せるように

### Behavior Requirements

#### REQ-001: pre-push の Brakeman

- `lefthook.yml` の pre-push の `commands:` に、次の項目 `brakeman` を足す

  ```yaml
      brakeman:
        run: bin/bundle exec brakeman --no-pager
        fail_text: 'Read the report above.'
  ```

- `glob` を付けず、プロジェクト全体で走らせる（CI の job `brakeman` と同じコマンド）
- Brakeman が警告を出したら非 0 で終わり、push を止める

#### REQ-002: Dev Container での実際の確かめ

土台の中身の作業場所で、次を実際に走らせ、結果（コマンド、終了コード、かかった時間、出力の要点）を実装の記録（`gc.build.implementation_summary_path`）に残す。

- `lefthook run pre-push` で `brakeman` が走り、いまの土台の中身で 0 で終わる。かかった時間を記録する
- Brakeman が警告を出す一時的な変更（例: コントローラで `params` を `eval` する行）で非 0 で落ちる。確かめた後に変更を戻す
- 既存の項目（rubocop・protect-branch・`check-git-clean` 等）の結果が、変更の前と変わらない

#### REQ-003: CI を変えない

- `.github/workflows/ci.yml` の job `brakeman` を変えない（ファイル全体も変えない）

#### REQ-004: 範囲の外の物に触らない

- 別の作業 tb-eow1n（ブランチ `chore/lefthook-stage-placement`）が受け持つ項目（debride・`check-docs.sh`・pre-commit の確かめの試し 2 つ・htmlbeautifier）を変えない
- `.claude/rules/` のルールの文を変えない
- この変更は、ルールの PR（#846・#847）と別の PR にする。枝は `ci/add-mutant-report` の上に積む
- `lefthook.yml` に項目を置く位置は、tb-eow1n の変更と重なりにくい所（pre-push の `check-git-clean` の後）にする。積み直しで重なったときは、両方の項目を残して解く

#### 文書の扱い

- 新しい決定記録は書かない
- 実装の段で、`docs/decisions/test-and-check-tool-selection.md` の Related Files に手元の実行（`lefthook.yml`）を書き足すべきかを、`.claude/rules/decisions-maintenance.md` に照らして決める。ルールが求めるときだけ書き足し、求めないときは書き足さない。どちらにしたかを実装の記録に残す

### Example Mapping

#### 規則 1: Brakeman は push のたびにプロジェクト全体を CI と同じコマンドで見る（REQ-001）

- 例: いまの土台の中身で push → `brakeman` が 0 で終わり、push は進む
- 例: コントローラに `eval(params[:code])` を足してコミットし push → `brakeman` が非 0 で終わり、push が止まる

#### 規則 2: CI と範囲の外の物は変えない（REQ-003・REQ-004）

- 例: 変更の後の `git diff ci/add-mutant-report -- .github/workflows/ci.yml .claude/rules/` → 差が無い
- 例: 変更の後の `lefthook.yml` の debride・htmlbeautifier の項目 → 土台と同じ

### Acceptance Criteria

| ID | 受け入れの条件 | 確かめ方 | Status |
| --- | --- | --- | --- |
| REQ-001 | `lefthook.yml` の pre-push に `brakeman`（`bin/bundle exec brakeman --no-pager`）があり、`glob` が無い | `lefthook.yml` を読む。`lefthook run pre-push` で土台の中身が通り、当たる変更が落ちる | covered |
| REQ-002 | この Dev Container で、Brakeman がフックから実際に走り、当たる変更で落ち、当たらない変更で通る。結果が実装の記録に残っている | 実装の記録（`implementation-summary.md`）を読む | covered |
| REQ-003 | `.github/workflows/ci.yml` が土台と同じ | `git diff ci/add-mutant-report -- .github/workflows/ci.yml` が空 | covered |
| REQ-004 | tb-eow1n の項目とルールの文が土台と同じ。PR がルールの PR（#846・#847）と別で、枝が `ci/add-mutant-report` の上にある | `git diff` で該当の箇所と `.claude/rules/` に差が無い。枝の親を確かめる | covered |

テストの期待: 自動のテストは足さない。項目は 1 つの設定の追加で、REQ-002 の実際の実行と、`lefthook.yml` を変えたときに走る既存の確かめ（`bin/bundle exec rubocop` 等）が通ることで確かめる。

### Out Of Scope

- Semgrep を走らせること（手元でも CI でも）
- `.github/workflows/ci.yml` を変えること
- tb-eow1n が受け持つ項目（debride・`check-docs.sh`・pre-commit の確かめの試し 2 つ・htmlbeautifier）を動かすこと
- `.claude/rules/` のルールの文を変えること
- push する ref と作業ツリーの中身の違いを埋めること（pre-push の Brakeman は作業ツリーを見る。既存の `check-git-clean` が未コミットの変更を止める。HEAD 以外の枝を push する場合は、既存の pre-push の確かめと同じく扱わない）
- Brakeman の報告を lefthook で直すこと
- 新しい決定記録を書くこと

### Open Questions

人に聞く必要のある問いは無い。

## Adopted design

## 設計: lefthook に Brakeman（pre-push）を入れる

- 依頼: tb-13xb6（依頼 gc-wvsr の一部、human-request-part）
- build root: tb-dq5i9（superpowers-build、autonomous）
- この設計を書いた bead: tb-f2idt（requirements.brainstorm-design、iteration 1、attempt 1）
- 土台ブランチ: `ci/add-mutant-report`（未マージのスタックの最上段）
- 承認の状態: **承認済み**（tb-4adpe、autonomous）。2026-12-02 に Semgrep を外して改訂した

### 求める結果

- tascon-backend の lefthook で、Brakeman を pre-push で走らせる
- 手元（Dev Container）で実際に走る
- CI の job `brakeman` はそのまま残す

### 制約

- ルール `.claude/rules/lefthook-ci-placement.md`（PR #847。土台にはまだ無い）の「lefthookの段」と「lefthookでの直し」に合わせる
  - pre-push: プロジェクト全体は要るが、ビルド・サーバー・ブラウザ・DB は要らない物 → Brakeman
  - lefthook で直すのは意味を変えないと保証された直しだけ → 報告して落とすだけ
  - 「lefthookかCIのどちらかを変えたら、同じPRでもう一方にも要るかを確かめる」→ CI 側は変えない（CI は既にリポジトリ全体で Brakeman を走らせている）
- ルールの文は変えない
- 別の作業（tb-eow1n、ブランチ `chore/lefthook-stage-placement`、base main）の項目には触らない: debride・`check-docs.sh`・pre-commit の確かめの試し 2 つ・htmlbeautifier
- lefthook の設定の直しは、ルールの PR（#846・#847）と別の PR にする

### 確かめた事実（Dev Container と `origin/ci/add-mutant-report` で確認）

- 土台の `lefthook.yml` に `brakeman` の項目は無い。pre-push は `commands:` の `check-git-clean` だけ
- CI の job `brakeman`: コンテナ `ruby:4.0.0`、`bundle install` の後に `bin/bundle exec brakeman --no-pager`
- Brakeman は `Gemfile` の development group の gem（`~> 8.1`）。この Dev Container には `/usr/local/bundle/bin/brakeman` がある。main の `Gemfile` には無いので、main の作業ツリーでは `bin/bundle exec brakeman` が落ちる（土台の中身で走らせる必要がある）

### 設計

`lefthook.yml` の pre-push の `commands:` に足す:

```yaml
    brakeman:
      run: bin/bundle exec brakeman --no-pager
      fail_text: 'Read the report above.'
```

- `glob` は付けない。Brakeman は `Gemfile.lock` や `config/` も見て判定するため、プロジェクト全体で走らせる（CI と同じコマンド）
- 置く位置は、tb-eow1n の変更と重なりにくい `check-git-clean` の後にする。積み直しで重なったら、両方の項目を残して解く
- 新しい決定記録は書かない。実装の段で、`docs/decisions/test-and-check-tool-selection.md` の Related Files に `lefthook.yml` を書き足すべきかを、`decisions-maintenance` のルールに照らして確かめる

### 確かめ方（テスト）

自動のテストは足さない。土台ブランチの中身の作業場所で、実際に次を走らせて結果を残す。

- `lefthook run pre-push` で `brakeman` が走り、いまの土台の中身で 0 で終わる。かかった時間を記録する
- 当たる一時的な変更（例: コントローラで `params` を `eval` する行）で非 0 で落ちることを確かめ、戻す
- 既存の項目（rubocop・protect-branch・`check-git-clean` 等）の結果が変わらない
- `bin/bundle exec rubocop` 等、lefthook.yml を変えたときに走る既存の確かめが通る

### 受け入れの条件

1. 土台 `ci/add-mutant-report` の上の枝で、`lefthook.yml` の pre-push に `brakeman`（`bin/bundle exec brakeman --no-pager`）がある
2. この Dev Container で、Brakeman がフックから実際に走り、当たる変更で落ち、当たらない変更で通る（結果を実装の記録に残す）
3. `.github/workflows/ci.yml` は変わっていない
4. tb-eow1n の項目とルールの文を変えていない

### 決めた前提

- Semgrep は採らない（2026-12-02、人の決定）。手元でも走らせないので、Dockerfile の変更・スクリプト・check bead は要らない
- Brakeman に `glob` を付けない。プロジェクト全体の判定のため

### 承認の状態

- 状態: **承認済み**（2026-11-20、承認レーン tb-4adpe、autonomous、`design_review.verdict=done`）。承認の記録: /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/design-approval.md。承認は Semgrep を含む設計へのもので、2026-12-02 に Semgrep の部分を外した
