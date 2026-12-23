# salty-vanilla/skills

[English](README.md) · [設計思想（英語）](PHILOSOPHY.md) · [MIT](LICENSE)

自分がソフトウェア設計で使っている判断基準を、エージェントが使えるスキルにまとめています。

似たコードを見つけたら、同じ規則の変更で両方を直す必要があるかを確かめます。変更に手間がかかるなら、実際にどのくらいの頻度でその変更が起きるかを調べます。

## エンジニアリング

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
