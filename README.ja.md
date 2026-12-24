# salty-vanilla/skills

[English](README.md) · [設計思想（英語）](PHILOSOPHY.md) · [MIT](LICENSE)

自分がソフトウェア設計で使っている判断基準を、エージェントが使えるスキルにまとめています。

似たコードを見つけたら、同じ規則の変更で両方を直す必要があるかを確かめます。変更に手間がかかるなら、実際にどのくらいの頻度でその変更が起きるかを調べます。

## エンジニアリング

### [software-design](skills/engineering/software-design/SKILL.md)

どこに規則を置き、呼び出し元に何を保証し、どう検証するかを決めます。設計原則が衝突したら、同じ利用条件で各案の手間とリスクを比較します。既存の構成で要件を満たせる場合は、そのまま使う選択肢も検討します。

```sh
npx skills add salty-vanilla/skills --skill software-design
```

| 目的 | 依頼例 |
|---|---|
| 設計のみ | software-design で見積と注文のどこまでを共通化するか設計してください。見積時の送料は30日間保証します。コードの変更は不要です。 |
| 実装・検証 | 更新通知を30日前から14日前に変更してください。見積の有効期間は変えず、両方の規則をテストしてください。 |
| 案を比較する | software-design と show-me で、APIの一斉更新と段階移行を比較してください。各段階で使えるクライアントを示してください。 |

影響の大きい変更では、編集前に設計を示し、新しい事実が分かれば判断を見直します。複数案の比較や処理の流れの説明には `show-me` を併用できます。`software-design` 単独でも利用できます。

### [maintainability-review](skills/engineering/maintainability-review/SKILL.md)

初めて担当する開発者が、仕様を理解してから変更を検証するまでの作業をたどります。設計によって増える手間と、改善に投資する価値を分けて評価します。現状維持を勧めることもあります。現在の業務に影響する不具合を見つけた場合は、別に報告します。

プロジェクトのディレクトリで [skills CLI](https://github.com/vercel-labs/skills) を使って導入します。

```sh
npx skills add salty-vanilla/skills --skill maintainability-review
```

スキル本体は英語で、回答は依頼した言語で返します。レビューは読み取り専用で、通常はコードを実行せずに調べます。

| 目的 | 依頼例 |
|---|---|
| 差分 · Quick | 今回の差分を保守性の観点で簡易レビューしてください。テストが難しくなった箇所を知りたいです。 |
| コードベース · Standard | maintainability-review で料金計算を調べてください。割引規則を変更するとき、どこを同時に直す必要がありますか？ |
| 引き継ぎ · Comprehensive | 記事公開機能を引き継ぎます。保守性を包括的に調査し、各更新経路と未確認の範囲を示してください。 |

目的と調査の深さは独立して選べます。深さを指定しない場合は Standard です。局所的な修正と移行を伴う改善の比較方法は[投資判断の手引き（英語）](skills/engineering/maintainability-review/references/core/investment.md)にまとめています。
