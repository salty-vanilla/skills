# Worked examples for Japanese engineers

Use these fictional cases to select detail. Keep example values out of real instructions.

## Keep a concise lookup

For a supported Git version, retain this wording when the task is to identify the current branch.

> 対象リポジトリで `git branch --show-current` を実行します。出力がブランチ名です。成功しても空欄なら、`git status` で detached HEAD か確認します。

A rollback section adds no decision here.

## Hand off an uncertain delivery

Suppose the first responder can read job history and a delivery ledger. Only the delivery team may retry. Replace 「タイムアウトしたら再送」 with the following.

### 帳票の配信結果を切り分ける

1. 通知の環境、対象日、実行IDをジョブ履歴と照合します。一意に特定できない場合は再送せず、配信担当へ引き継ぎます。
2. 同じ実行IDの配信台帳を開き、予定宛先ごとに受理結果を確認します。

| 結果 | 次の作業 |
|---|---|
| 全件受理済み | 確認時刻と実行IDを記録し、受理確認を終了します。宛先への到達は未確認です。 |
| 一部受理済み | 受理、拒否、不明の件数を分けて引き継ぎます。 |
| 全件拒否 | 拒否理由を添え、再送可否の判断を依頼します。 |
| 台帳が空、取得不能、その他の不一致 | 未送信とは判定せず、照合できなかった範囲を引き継ぎます。 |

引き継ぎには環境、実行ID、対象日、確認時刻とタイムゾーン、判明した結果、未確定事項、再送していないことを含めます。宛先の個人情報は転記しません。

## Resume a configuration change

Assume a change record specifies a test resource, a version-checked save, a timeout change from 30 to 60 seconds and a change owner. The goal is to verify the setting.

1. 検証環境と対象IDを変更票と照合します。不一致なら保存せず、変更担当へ連絡します。
2. 最新の設定と履歴を読みます。別の変更が進行中なら中止します。30秒なら版番号を控え、60秒なら手順4へ進みます。その他の値は変更担当に確認します。
3. 控えた版を条件に60秒を一度だけ保存します。競合したら上書きせず中止します。応答が途切れても手順4へ進みます。
4. 同じ対象の設定と履歴を再取得します。60秒かつ反映済みなら設定確認は完了です。未反映や不明の場合は再保存せず、版番号と確認結果を変更担当へ渡します。

中断後は手順1から照合し直します。設定値の確認だけでは性能改善の有無は判断できません。
