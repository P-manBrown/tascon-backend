# lefthook に Brakeman（pre-push）を入れる 実装計画

Spec: docs/design/specs/lefthook-brakeman-semgrep.md

> **For agentic workers:** この計画は workflow `tb-dq5i9`（superpowers-build）の実装の drain が実行する。`### Task 1`・`### Task 2` の 2 節がそれぞれ 1 つの実装 bead になり、同じ item branch の上で番号の順に 1 つずつ行う（Task 2 は Task 1 の変更に頼る）。worktree・item branch・タスクの手順の枠（文脈の読み込み、確かめ、レビュー、結果の記録）は drain が用意し、各タスクのチェックボックスの手順はその中身になる。`executing-plans` と `verification-before-completion` の skill を指針に使い、provider 固有の subagent は使わない。手順はチェックボックス（`- [ ]`）で追う。

**Goal:** lefthook の pre-push で CI と同じ Brakeman を走らせ、Dev Container で実際に動かして確かめる。

**Architecture:** `lefthook.yml` の pre-push に、CI の job `brakeman` と同じ `bin/bundle exec brakeman --no-pager` の項目を足すだけ。CI は変えない。Semgrep は採らないので（Decision Log 2026-12-02）、手元でも走らせず、Dockerfile・スクリプト・キャッシュは要らない。

**Tech Stack:** lefthook 1.13.6、bash、git、Ruby 4.0.0（Brakeman `~> 8.1`）、git-spice。

---

- Workflow root: `tb-dq5i9`（superpowers-build、autonomous）。依頼: `tb-13xb6`（human-request-part、依頼 gc-wvsr の一部）。この計画を書いた step: `tb-c6fkc`（plan、iteration 1、attempt 1）
- 入力（artifact root `/home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/`）: 承認済みの要件 `requirements.md` と設計 `design.md`。いまの要件と設計は仕様 `docs/design/specs/lefthook-brakeman-semgrep.md` が正本
- 土台: `ci/add-mutant-report`。item branch はその上に作る（名前 `chore/lefthook-brakeman-semgrep`。名前は drain が `git-spice-workflow` の skill で決める）
- Status: `approved`（plan-review tb-oea7x が承認。apply-plan-feedback tb-6odm3 で更新。2026-12-02 に Semgrep を外して改訂）
- ファイル名と仕様のファイル名の `semgrep` は、この計画が当初 Semgrep を含んでいた名残。参照を壊さないため名前は変えない

## Context/Purpose

- `lefthook.yml` の pre-push の `commands:` に `brakeman` を足す（REQ-001）
- 決定記録 `docs/decisions/test-and-check-tool-selection.md` に手元の実行を書き足すかを `decisions-maintenance` のルールに照らして決め、要るなら書き足す（要件の「文書の扱い」）
- Dev Container で実際に走らせ、結果を証拠のファイルと bead のメモに残す（REQ-002）。CI・tb-eow1n の項目・ルールの文は変えない（REQ-003・REQ-004）
- Semgrep は、PR #837 のレビューで人が採らないと決めた。理由は決定記録の Considered Options の「Semgrep」の項にある

## Current System

土台 `origin/ci/add-mutant-report` の中身と、この Dev Container（Debian 13）の事実。

- `lefthook.yml`（`min_version: 1.10.0`）
  - pre-commit: `parallel: true`。`commands:` に `rubocop`・`htmlbeautifier`・`debride`・`protect-branch`、`jobs:` に `check-docs.sh` 等
  - pre-push: `commands:` に `check-git-clean` だけ。その `fail_text` の行がファイルの最後の行
- `.github/workflows/ci.yml` の job `brakeman`: `ruby:4.0.0` のコンテナで `bundle install` の後に `bin/bundle exec brakeman --no-pager`。CI には Semgrep の job が無い
- `docs/decisions/test-and-check-tool-selection.md`: セキュリティの確かめは Brakeman と CodeQL。Semgrep は Considered Options で採らないとしている。`Related Files` に `lefthook.yml` は無い
- ルール: `scripts-authoring`（`.lefthook/**`・`lefthook.yml`）、`decisions-maintenance`（`docs/decisions/**`）。`lefthook-ci-placement` は土台にまだ無い（PR #847）
- 道具: `lefthook` 1.13.6（`lefthook run <hook> --commands <name>` で 1 項目だけ走らせられる）、`/usr/local/bundle/bin/brakeman`
- Brakeman は土台の中身で `No warnings found`・終了 0（約 1〜2 秒）。`app/controllers/api/v1/users_controller.rb` の `def show` の直後に `eval(params[:code])` を足すと `Dangerous Eval`（Confidence High）で終了 3

## Proposed Implementation

### ファイルの構成

- Modify: `lefthook.yml`（pre-push の `commands:` の最後に `brakeman`）— Task 1
- Modify（Task 2 で要ると決めたときだけ）: `docs/decisions/test-and-check-tool-selection.md`
- 変えない: `.github/workflows/ci.yml`、`.claude/rules/**`、`lefthook.yml` の既存の項目、`.lefthook/` の既存のファイル、`Docker/**`
- 自動のテストは足さない（要件の「テストの期待」）。各タスクは実際の実行で確かめる

### 全タスクに共通の決まり

- 作業は drain が用意した worktree（`$WORK_DIR`）と item branch（`$ITEM_BRANCH`）で行う。main のチェックアウトでは作業しない・ブランチを切り替えない。ほかの worker の worktree を読まない
- コミットは repository の `git-spice-workflow` skill の手順（type の決め方・メッセージの言語）で、`git-spice commit create` を使う。`--no-verify` は使わない（フックの出力が確かめの一部）
- 証拠は `EV=/home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/evidence` に `task<N>-<name>.txt` として残す。各タスクの最後に、要点（コマンド、終了コード、かかった時間、出力の要点）を自分の bead に `bd update <bead> --append-notes` で書く
- 一時的に足した変更（`eval` の行）は確かめた直後に戻し、`git status --porcelain` が空であることを確かめてから次へ進む

### Task 1: pre-push で Brakeman を走らせる

対応: REQ-001、REQ-002

**Files:**
- Modify: `lefthook.yml`（pre-push の `commands:` の `check-git-clean` の後。ファイルの最後）

- [ ] **Step 1: 足す前の状態を記録する**

```bash
cd "$WORK_DIR"
EV=/home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/evidence
mkdir -p "$EV"
{ git branch --show-current; git status --porcelain; s=$SECONDS; bin/bundle exec brakeman --no-pager -q; echo "brakeman rc=$? $((SECONDS-s))s"; } 2>&1 | tail -8 | tee "$EV/task1-before.txt"
```

Expected: 枝の名前が `$ITEM_BRANCH`、`git status` は空、`No warnings found`、`brakeman rc=0`。

- [ ] **Step 2: lefthook.yml の pre-push に項目を足す**

`lefthook.yml` の最後の 3 行:

```yaml
    check-git-clean:
      run: test -z "$(git status --porcelain | tee /dev/tty)"
      fail_text: 'ERROR: Commit or stash changes before pushing.'
```

の後に次を足す。`glob` は付けない。

```yaml
    brakeman:
      run: bin/bundle exec brakeman --no-pager
      fail_text: 'Read the report above.'
```

Run: `git diff -- lefthook.yml`
Expected: 上の 3 行の追加だけ。

- [ ] **Step 3: 土台の中身で通ることを確かめる**

```bash
{ s=$SECONDS; lefthook run pre-push --commands brakeman; echo "clean rc=$? $((SECONDS-s))s"; } 2>&1 | tee "$EV/task1-clean.txt"
```

Expected: `✔️ brakeman (… seconds)`、`clean rc=0`、かかった時間。`--commands brakeman` なので `check-git-clean` は走らない。

- [ ] **Step 4: 当たる変更で落ちることを確かめる**

`app/controllers/api/v1/users_controller.rb` の `      def show` の行の直後に一時的に `        eval(params[:code])` を足す:

```bash
sed -i '/^      def show$/a\        eval(params[:code])' app/controllers/api/v1/users_controller.rb
sed -n '4,6p' app/controllers/api/v1/users_controller.rb
{ lefthook run pre-push --commands brakeman; echo "eval rc=$?"; } 2>&1 | tee "$EV/task1-eval.txt"
git checkout -q -- app/controllers/api/v1/users_controller.rb
git status --porcelain
```

Expected: `sed -n` が `def show` の次に `eval(params[:code])` を示す。報告に `Dangerous Eval`、lefthook の `🥊 brakeman: Read the report above.`、`eval rc=1`。`git status` は `M lefthook.yml` だけ。

- [ ] **Step 5: コミットする**

```bash
git add lefthook.yml
git-spice commit create -m "chore: run brakeman in pre-push" 2>&1 | tee "$EV/task1-commit.txt"
git status --porcelain
{ lefthook run pre-push; echo "pre-push rc=$?"; } 2>&1 | tee "$EV/task1-pre-push.txt"
```

メッセージの type と言語は `git-spice-workflow` の skill に従って直してよい。Expected: コミットが通り、`git status` が空。`lefthook run pre-push` は `check-git-clean` と `brakeman` の両方が `✔️` で `pre-push rc=0`。

- [ ] **Step 6: bead にメモを書く**

Step 1〜5 のコマンド、終了コード、かかった時間、出力の要点、コミットの SHA を `--append-notes` で書く。

**受け入れの条件:**
- `lefthook.yml` の pre-push に `brakeman`（`bin/bundle exec brakeman --no-pager`、`fail_text: 'Read the report above.'`）があり、`glob` が無い（REQ-001）
- 土台の中身で通り、`params` を `eval` する変更で非 0 で落ち、時間と結果が `$EV` にある（REQ-002）

### Task 2: 決定記録を合わせ、範囲の外を変えていないことを確かめる

対応: 要件の「文書の扱い」、REQ-003、REQ-004、REQ-002（既存の項目）。Task 1 の後に行う

**Files:**
- Modify（Step 2 で要ると決めたときだけ）: `docs/decisions/test-and-check-tool-selection.md`

- [ ] **Step 1: ルールと決定記録を読む**

`.claude/rules/decisions-maintenance.md` の全文と、`docs/decisions/test-and-check-tool-selection.md` の全文を読む（特に `Related Files` の行）。

- [ ] **Step 2: 書き足すかを決める**

ルールの `Related Files` の定義（「この決定に対応する実装ファイル」「`Verification Status` の検証時に照合する実装ファイル」）に照らす。Brakeman を手元で走らせる実装は `lefthook.yml` にあるので、`Related Files` に `lefthook.yml` を足すことを推す。決めた結果と理由を bead のメモに書く。

- [ ] **Step 3: 書き足す（Step 2 で書き足すと決めたときだけ）**

`Related Files` の行の最後に `` , `lefthook.yml` `` を足し、`Status`・`Verification Status`・`Date` はルールが求めるときだけ変える。

```bash
git add docs/decisions/test-and-check-tool-selection.md
git-spice commit create -m "docs: record the local brakeman run in the tool selection decision" 2>&1 | tee "$EV/task2-commit.txt"
git status --porcelain
```

Expected: `check-docs.sh` を含むフックが通り、`git status` が空。

- [ ] **Step 4: 範囲の外を変えていないことを確かめる**

```bash
B=origin/ci/add-mutant-report
{
  echo "== changed files"; git diff --name-status "$B" HEAD
  echo "== ci.yml / rules"; git diff --stat "$B" HEAD -- .github/ .claude/rules/; echo "(empty above = unchanged)"
  echo "== lefthook.yml diff"; git diff "$B" HEAD -- lefthook.yml
  echo "== ancestry"; git merge-base --is-ancestor "$B" HEAD && echo "base is an ancestor"
  echo "== commits"; git log --oneline "$B"..HEAD
} 2>&1 | tee "$EV/task2-scope.txt"
```

Expected:
- `changed files` は `M lefthook.yml`、（Step 3 を行ったときだけ）`M docs/decisions/test-and-check-tool-selection.md` だけ
- `.github/`・`.claude/rules/` の差は空（REQ-003・REQ-004）
- `lefthook.yml` の差は `brakeman` の 3 行の追加だけ（REQ-004）
- `base is an ancestor`、コミットは 1〜2 個

- [ ] **Step 5: 既存の項目の結果が変わらないことを確かめる**

`lefthook run pre-commit --all-files` は使わない（`rubocop --autocorrect`・`htmlbeautifier` が関係の無いファイルを書き換える）。各コミットのフックの出力（`$EV/task*-commit.txt`）で、既存の項目が通った・glob で飛ばされたことを確かめ、さらに次を走らせる:

```bash
{
  lefthook run pre-push; echo "pre-push rc=$?"
  bin/bundle exec rubocop; echo "rubocop rc=$?"
} 2>&1 | tail -15 | tee "$EV/task2-existing.txt"
git status --porcelain
```

Expected: `check-git-clean`・`brakeman` が `✔️` で `pre-push rc=0`。`rubocop` は `no offenses detected` で `rubocop rc=0`。`git status` は空。

- [ ] **Step 6: bead にメモを書く**

Step 2 の判断と理由、Step 4・5 の結果、コミットの SHA を `--append-notes` で書く。

**受け入れの条件:**
- 決定記録を書き足すかを `decisions-maintenance` に照らして決め、その判断が bead のメモに残り、書き足したときは `check-docs.sh` が通っている（文書の扱い）
- `.github/workflows/ci.yml` が土台と同じ（REQ-003）
- tb-eow1n の項目とルールの文が土台と同じで、item branch が `ci/add-mutant-report` の上にある（REQ-004）
- 既存の項目の結果が変わらない（REQ-002 の最後の項）

## Non-Goals

- Semgrep を手元（lefthook）でも CI でも走らせること。Dockerfile への `python3`・`python3-venv` の追加と、その check bead
- `.github/workflows/ci.yml` を変えること
- tb-eow1n が受け持つ項目（debride・`check-docs.sh`・pre-commit の確かめの試し 2 つ・htmlbeautifier）を動かすこと。`.claude/rules/` の文を変えること
- push する ref と作業ツリーの中身の違いを埋めること
- Brakeman の報告を lefthook で直すこと
- 新しい決定記録を書くこと。自動のテストを足すこと
- superpowers-build の lifecycle の段（plan-review、decompose、実装の drain の worktree と item branch の用意と片付け、summarize-implementation、review、finalize、publish）。これらは formula の段で、実装のタスクではない（「Handoff」）

## Validation and Acceptance

各タスクの手順の中で確かめ、出力を `$EV`（`/home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/evidence/`）に残す。後の段は、item branch を取り出さずに、main のチェックアウトから `git diff origin/ci/add-mutant-report "$ITEM_BRANCH"` 等で git の確かめを繰り返せる。

1. **lefthook の項目（REQ-001）**: `lefthook.yml` の pre-push の `brakeman` が、要件の YAML のとおりで、`glob` が無い（`task2-scope.txt`）
2. **Brakeman（REQ-001・REQ-002）**: 土台の中身で `clean rc=0` と時間、`eval` の変更で `eval rc=1`（`task1-*.txt`）
3. **範囲（REQ-003・REQ-004）**: 変わったファイルが 1〜2 個だけで、`.github/`・`.claude/rules/` の差が空、`lefthook.yml` の既存の行が同じ、土台が祖先（`task2-scope.txt`）
4. **既存の項目（REQ-002）**: 各コミットのフックの出力と、`lefthook run pre-push`・`bin/bundle exec rubocop` が 0（`task*-commit.txt`、`task2-existing.txt`）

## Coverage

| ID | Requirement | Status |
|---|---|---|
| REQ-001 | pre-push の Brakeman | covered |
| REQ-002 | Dev Container での実際の確かめ | covered |
| REQ-003 | CI を変えない | covered |
| REQ-004 | tb-eow1n の項目・ルール・枝の親 | covered |

## Traceability

| Requirement | Where the plan does it | Evidence for review |
|---|---|---|
| REQ-001 | Task 1 Step 2〜5 | `task1-*.txt`、`task2-scope.txt` |
| REQ-002 | Task 1 Step 1〜5、Task 2 Step 5 | `$EV` の全ファイルと各 bead のメモ |
| REQ-003 | Task 2 Step 4 | `task2-scope.txt` |
| REQ-004 | Task 2 Step 4、全タスクの共通の決まり | `task2-scope.txt`、`task1-before.txt` |

要件の「文書の扱い」は Task 2 Step 1〜3 が受け持つ。

## Risks and Assumptions

- **R1（tb-eow1n との重なり）**: tb-eow1n（`chore/lefthook-stage-placement`、base main）も `lefthook.yml` を変える。この計画は `check-git-clean` の後にだけ足すので、積み直しで重なったら両方の項目を残して解く
- **R2（item branch の名前）**: 想定は `chore/lefthook-brakeman-semgrep`。drain が別の名前にしたら、記録された名前を使う

## Handoff

superpowers-build の formula がこのタスクの周りの lifecycle を回す。どれも実装のタスクではない。

- **Decompose**: `### Task 1`・`### Task 2` から実装の bead を 2 つ作り、番号の順に依存をつける。bead の中身は範囲だけ（題、item branch の名前の希望、ファイル、振る舞い、受け入れの条件、要件とこの計画へのリンク）
- **実装の drain**: 同じ item branch（土台 `ci/add-mutant-report`）と worktree の上で、2 つを順に行う
- **Implementation summary**: `implementation-summary.md` に、REQ-002 が求める結果（コマンド、終了コード、かかった時間、出力の要点）を `$EV` と各 bead のメモから写す。決定記録の判断（Task 2）も書く
- **Review**: item branch の差分を、要件と `scripts-authoring`・`decisions-maintenance` のルールに照らす
- **Finalize・Publish**: `gc.var.push=true`・`gc.var.open_pr=false`。push のときに新しい pre-push の `brakeman` が走る

## Open Questions

無い。

## Decision Log

- 2026-11-20: plan-review で計画を承認。正式な plan/spec を保存する方針を採用。保存しない旨の旧記述はこの決定で変更。出典: /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/requirements.md, /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/design.md, /home/ruby/tascon-backend/.gc-artifacts/lefthook-brakeman-semgrep/implementation-plan.md。
- 2026-12-02: Semgrep は採らない。PR #837 のレビューで、セキュリティの確かめは Brakeman と CodeQL に絞ると人が決めた。理由は決定記録 `docs/decisions/test-and-check-tool-selection.md` の Considered Options の「Semgrep」の項にある。これにより、この計画から pre-commit の Semgrep、Dockerfile への `python3`・`python3-venv` の追加、check bead を外し、Task を 4 つから 2 つにした（2026-11-20 の承認は、Semgrep を含む計画への承認だった）。
