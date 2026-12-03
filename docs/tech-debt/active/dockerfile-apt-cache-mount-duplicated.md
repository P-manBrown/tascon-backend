# Docker/api/Dockerfileの最初のRUNでapt用キャッシュマウントが同じtargetで2回書かれている
- **Status:** Open
- **Priority:** Low
- **Category:** Infrastructure
- **Area:** `Docker/api/Dockerfile`（最初の`RUN`の`--mount`指定）
- **Detected:** 2026-11-21
- **Description:** 最初の`RUN`で`--mount=type=cache,target=/var/cache/apt`が2回書かれている。片方は`/var/lib/apt`を意図したものと思われる。そのためaptのパッケージリスト（`/var/lib/apt`）がキャッシュされない。lefthook-brakeman-semgrepのTask 1のcode quality review（tb-iwjdw）で見つけた。Task 1の変更前からある。レビュー役は、Task 1の差分を1行に保つため、レビューした作業場所にはこの記録を作らず、Task 1のメモ（tb-uza1p）に残した。のちの段の記録には、この記録の下書きがメインのチェックアウトに未追跡で残っていると書かれている。下書きを書いたセッションと時刻は、残っている記録からは分からない。
- **Impact:** イメージのビルドのたびに`apt-get update`でリストを取り直す。害は小さいが、意図と書かれた内容が食い違ったままになる。
- **Proposed Resolution:** 片方の`target`を`/var/lib/apt`に直し、`sharing=locked`を揃える。直したらイメージをビルドして`apt-get install`が通ることを確かめる。
- **Related:** bead tb-uza1p（Task 1のメモ）、コミット 429ed61a
