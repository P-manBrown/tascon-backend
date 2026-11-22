# GitHub Actionsのワークフローをactionlintで検査できない
- **Status:** Open
- **Priority:** Low
- **Category:** Infrastructure
- **Area:** `.github/workflows/`、開発コンテナ（`.devcontainer/`）、lefthookの設定
- **Detected:** 2026-11-22
- **Description:** GitHub Actionsのワークフロー（`.github/workflows/*.yml`）の静的チェッカーであるactionlintが開発コンテナに入っておらず、lefthook・CIのどこからも実行されていない。PR #836（https://github.com/P-manBrown/tascon-backend/pull/836 、SimpleCovとBrakemanジョブの追加）のTestingには「actionlintが無いため未実行」と書かれ、計画`docs/design/plans/active/mutant-mutation-testing.md`（スタック上の後の段にある）もactionlintが無ければ未実行と記録する手順になっている。
- **Impact:** ワークフローの構文誤り、`${{ }}`式の誤り、存在しない`needs`の参照、`run:`のシェルの問題などをpush前に検出できない。誤りはGitHub Actionsで実際に動かすまで分からず、必須チェック`checks`の`needs`を変える変更では、誤りがマージを止める・CIが動かない形で後から見つかる。
- **Proposed Resolution:** actionlintを開発コンテナに入れ、`.github/workflows/`の変更時にlefthook（と必要ならCI）で実行する。置き場所は`.claude/rules/lefthook-ci-placement.md`のlefthookとCIの検査の置き場所のルールに従って決める。
- **Related:** PR #836、`docs/design/plans/active/mutant-mutation-testing.md`
