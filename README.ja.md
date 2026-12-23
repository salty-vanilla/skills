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

### [ui-ux-review](skills/engineering/ui-ux-review/SKILL.md)

利用者が操作を選んでから結果を確認するまでの手順をたどります。目的の達成を妨げる問題と、影響がまだ分からない見た目の違いを分けて報告します。効果が見込める最小限の改善と確認方法を示し、現状維持がよい場合はその理由を説明します。

```sh
npx skills add salty-vanilla/skills --skill ui-ux-review
```

レビューは読み取り専用です。コード、スクリーンショット、操作の録画、安全に操作できる画面のいずれからでも始められます。確認できたことと未検証の範囲を分けて回答します。

| 目的 | 依頼例 |
|---|---|
| 差分 · Quick | 今回の差分をUI/UXの観点で簡易レビューしてください。変更後も検索の失敗と検索結果が0件の場合を見分けられますか？ |
| コードベース · Standard | ui-ux-review で設定画面のスクリーンショット2枚を比較してください。入力欄の整列と、ラベル・入力欄・補足文の間隔を確認したいです。 |
| 操作フロー · Comprehensive | テスト環境で予約変更の流れを包括的にレビューしてください。キーボードだけでエラーから復帰し、変更後の日付を確認できますか？ |

深さを指定しない場合は Standard です。[評価基準（英語）](skills/engineering/ui-ux-review/references/core/rubric.md)では、利用者の目的、情報設計、操作、視覚デザイン、アクセシビリティの5領域を扱います。

各フォームで保存のタイミングが利用者に伝わるかを調べるには `ui-ux-review` を使います。保存処理を共通化すると今後の変更が楽になるかを判断するには `maintainability-review` を使います。
