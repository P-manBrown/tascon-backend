# PRごとのCIで使うテストと確かめの道具

- **Status:** Accepted
- **Verification Status:** Unverified
- **Date:** 2026-11-19
- **Related Files:** `.github/workflows/ci.yml`, `.github/workflows/codeql.yml`, `.github/dependabot.yml`, `Gemfile`, `spec/spec_helper.rb`, `lefthook.yml`

## Context

PRごとのCIはjob`rspec`と`checks`だけで、テストのカバレッジ、Railsの静的解析、コードの脆弱性の解析、PRで新しく入る依存の既知の脆弱性、変更の影響の報告が見えなかった。リポジトリはpublicで、CIはGitHub Actionsで動く。

## Decision

- PRごとのCIで次の道具を使う
  - SimpleCov: テストのカバレッジの率をjob`rspec`のStep Summaryに書く
  - Brakeman: Railsの静的解析（job`brakeman`）
  - CodeQL（Ruby）: コードの脆弱性の解析。結果はcode scanningに上がる（job`codeql`）
  - Dependency Review: PRで新しく入る依存の既知の脆弱性（job`dependency-review`）
  - code-review-graph: 変更の影響の報告（ワークフロー`code-review-graph`）
- 外から持ち込む物は不変のIDで固定する。Actionは40桁のコミットのSHA、Pythonの道具は`.github/requirements/`のhash付きのrequirements、Rubyの道具は`Gemfile.lock`、取り出すレンダラは`actions/checkout`の`ref:`のSHA

## Considered Options

- **採用: SimpleCov・Brakeman・CodeQL・Dependency Review・code-review-graph**: どれもAPIキーや有料の契約なしにCIで走る。CodeQLとDependency Reviewはpublicのリポジトリで追加の契約なしに使え、CodeQLの結果はcode scanningに上がる。規則に基づく解析で、同じコードと同じ版なら結果が変わらない。Pythonの道具（code-review-graph）は自分で固定の仕方を持つ必要がある。Brakemanは、Rails専用の静的解析で、Railsの書き方（params・find_by_sql・renderなど）を分かった上で見る。rails newが初めからCIに入れる標準の道具でもある。CodeQLは、見方がBrakemanと違い、入力が危ない所へ届く流れをファイルをまたいで追う（taint解析）ので、Railsの決まった形に頼らず、Brakemanが見ない物も拾える
- **DeepSec（vercel-labs/deepsec）**: 案の説明: 正規表現のmatcherで候補を見つけ、その後にAIで調べる。長所: READMEは、長くアプリケーションに潜んでいた見つけにくい問題を表に出すよう作られていると述べている。短所: モデルの利用にOpenAI・AnthropicのAPIキーかVercel AI Gatewayが要り、利用の費用がかかる（`--max-cost-usd`で上限を付けられる）。READMEは、実行する環境で全権のshellを持つcoding agentとして扱うよう求めている。CIで使うにはsecretが要り、DependabotのPRにはActionsのsecretが渡らない
- **Claude Codeの`/security-review`をCIで走らせる（`anthropics/claude-code-security-review`）**: 長所: LLMによるレビューで、規則に書かれていない種類の問題も指摘できる。短所: Anthropic APIのキー（入力`claude-api-key`）が要り、実行ごとに費用がかかる。CIで使うにはsecretが要り、DependabotのPRにはActionsのsecretが渡らない
- **Semgrep（`semgrep/semgrep-rules`の`ruby/rails`）**: 長所: 自分たちの規則を簡単に書ける（ただし今は1本も書いていない）。短所: 使う`ruby/rails`のsecurity規則51本のうち19本は`brakeman/`配下でBrakemanと重なり、29本は確かさが低く誤検知の多い`audit/`。規則のSHAはDependabotの対象外で手で更新する。ライセンス（Semgrep Rules License v1.0）の都合で規則をリポジトリに置けない。Pythonの道具をhash付きで固定する必要がある。既存のコードに`nosemgrep`の印が8件要る。規則をレジストリ（`p/rails`）から取る方法は設定が1行で済むが、規則の版が固定されず、コードを変えていないPRの結果が規則の更新で変わりうる。結論: 採らない

## Consequences

- Brakeman・Dependency Reviewは問題を見つけるとjobが落ちる。2つのjobは`ci.yml`の`checks`の`needs`に入っているため、落ちると必須チェックの`checks`も落ちる
- CodeQLは`codeql.yml`を再利用ワークフローとして`ci.yml`のjob`codeql`から呼び、`checks`の`needs`に含める。mainへのpushでは`codeql.yml`が直接動き、code scanningの基準を作る
- CodeQLの指摘は、`checks`を落とさず、マージも止めない。job`codeql`は解析が失敗したときだけ落ちる。指摘でマージを止めるには、リポジトリのルールセットの「Require code scanning results」でCodeQLを必須にする。この設定は、`codeql.yml`がmainに入り、mainにCodeQLの解析結果ができてからにする。先に行うと、CodeQLの解析結果が無いPR（このスタックの下の段など）が、結果を待つ可能性がある
- `.github/dependabot.yml`の`github-actions`は、既存のワークフローのタグ参照（`@v7`など）にも新しいmajorの更新のPRを出す
- Dependency Review（job`dependency-review`）は、`fail-on-scopes`を`runtime, development, unknown`にして、依存のスコープによらず脆弱性で落とす（レビューで追記。アクションの既定は`runtime`だけ）。ライセンスの入力は使わない
- PRへの報告（レビューで追記）: SimpleCovの率（job`rspec`、成果物`pr-report-10-coverage`）とDependency Reviewの結果（job`dependency-review`、成果物`pr-report-20-dependency-review`）は、成果物として残し、`report.yml`がPRの1つのコメントに載せる。上の`Decision`の「SimpleCov: …job`rspec`のStep Summaryに書く」は、この形に改めた
