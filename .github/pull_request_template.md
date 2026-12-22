## Intent

<!-- この変更の目的。手段より先に、何を解決するかを書く。 -->

**Door:** `two-way` | `one-way`
<!-- two-way: 安く戻せる。one-way: 保存形式、公開契約、データ削除のように戻すコストが高い。 -->

**Cleanup:** `none` | `needed` | `done`
<!-- none: 残る旧経路なし。needed: 後で消すものあり。done: この PR で削除済み。 -->

**What to delete:** <!-- Cleanup が needed のとき、削除対象、完了条件と関連 Issue。 -->

## Why

<!-- この変更が必要な理由。 -->

## Summary

<!-- 変更した振る舞いとシステム。短く書く。 -->

## Referenced issues and PRs

<!-- 解決したものだけ Fixes / Closes / Resolves を使う。関連するだけなら Related to。 -->

## Testing

<!-- 実行したテストやコマンド、結果、証跡を書く。未実施の範囲と理由も書く。 -->
<!-- UI 変更は、実際に確認した画面・操作・結果を書き、確認時に撮影したスクリーンショットか動画をこの欄に添付する。 -->
<!-- CLI から添付する場合は gh pr create または gh pr edit の --attach <ファイル> を使う。添付をこの欄に表示するには、本文にも同じファイルを Markdown で参照する。 -->
<!-- 同じ PR で実装と期待値を変えたときは、期待値の独立した根拠を書く。 -->

## Database changes

<!-- なし、または対象表、schema、実 DDL、移行順、データ操作、既存行への影響と復旧方法。 -->

## System changes

<!-- 実差分から以下を埋める。構成図や部品一覧があれば、そこでの名前を使う。 -->
<!-- 文書だけの変更など、図が判断に役立たないときは、その理由を記して図を省く。 -->

<!-- system-recap:start -->

<details>
<summary>System recap: <!-- composes / extends / adds と根拠に合うリスク --> </summary>

**Mode:** recap · **Base:** `<比較先>` @ `<SHA>` · **Head:** `<SHA>`

**Classification:** <!-- composes: 既存部品の組み合わせ。extends: 契約と振る舞いの変更。adds: 新しい部品。 -->

### Primitives touched

| Primitive | Group | Impact |
| --- | --- | --- |
| <!-- 部品名またはパス --> | <!-- group --> | <!-- composes / extends / adds --> |

**Invariant / ADR:** <!-- 触れた部品の守るルールと関連する現行 ADR。 -->

### Change flow

<!-- 今回の変更だけを Mermaid の sequenceDiagram で描く。参加者の表示名は上の表と揃える。 -->
<!-- それぞれの矢印に、この PR で変えた処理を書く。コードブロックの前後には空行を置く。 -->

</details>

<!-- system-recap:end -->
