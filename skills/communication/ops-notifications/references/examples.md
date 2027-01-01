# Worked examples

The inputs are fictional. Use these to compare judgments, and keep the recipient's own format. Everything in a message comes from its stated input.

## Daily report with partial coverage

Yesterday ten accounts had three open Critical findings. Today eight responded with none. app-prod and web-dev timed out.

Avoid “Critical 3件解消”. The missing accounts may hold all three.

    件名　[日次] 10アカウント中2アカウントで取得失敗
    取得できた8アカウントの未解決 Critical は0件です。
    取得失敗（タイムアウト）　app-prod、web-dev

The same template on other days:

| Input | Headline |
|---|---|
| 10 succeeded, 3 open, 2 yesterday, same scope | 未解決3件（前日比 +1） |
| 10 succeeded, 3 open, 3 yesterday, no identifiers | 未解決3件（前日比 ±0） |
| 10 succeeded, 0 open | 全10アカウントで未解決0件 |
| 0 succeeded | 全10アカウントで取得失敗（未解決件数は不明） |
| Only yesterday's cached count | 本日分は未取得（最終取得 昨日09:00 JST） |

On the second row, “新規なし” would need identifiers or history. None of these rows asks the reader to do anything, because no response policy was given.

## Immediate alert

Five one-minute CPU averages, oldest first, are 81, 71, 85, 73 and 92 percent. The alarm needs three of five above 80 and fired at 09:15 JST. The response plan assigns runbook DB-04 to the database on-call.

Avoid “3分連続で超過。DB障害の可能性”. The points are not consecutive and nothing shows an outage.

    件名　[Alert] orders / Prod｜main-db のCPU使用率がしきい値を超過
    DB当番は手順書 DB-04 に沿って対応してください。
    直近5分のうち3分で、1分平均が80%を超えました（最新 92%）。
    検知　1月1日 09:15 JST　OK → ALARM

Without the samples, describe the configured condition. Without the response plan, drop the second line and tell the requester that no owner is defined.

## Recovery

The same alarm returned to OK at 09:31 JST, and the recent points are below 80.

Avoid “16分間のDB停止から復旧”.

    件名　[復旧] orders / Prod｜main-db のCPU使用率がしきい値内に回復
    1月1日 09:31 JST に ALARM → OK。アラームの継続時間は16分です。

If the alert closed because the data stopped arriving, recovery is the wrong headline. This one comes from Grafana with the reason `MissingSeries`.

    件名　[データ欠損] checkout / Prod｜node-7 のエラー率アラートが自動終了
    node-7 のデータが途絶えたため、アラートは Resolved になりました。現在のエラー率は不明です。

## Deadline

A certificate expires at 2027-01-16 09:00 JST. Renewal is automatic and its last status is `PENDING_VALIDATION`. The message goes out on January 1 at 09:00.

Avoid “至急、手動で更新してください”. Pending does not show whether anyone has to act.

    件名　[期限] api.example.com｜証明書の有効期限まで15日（1/16）
    有効期限は2027年1月16日 09:00 JST です。自動更新は完了していません。
    更新ステータス　PENDING_VALIDATION

Ask the requester who owns validation and when to escalate. Once known, that belongs on the first line.

## Configuration change

The source range for TCP/22 on bastion-sg changed from 10.0.0.0/8 to 0.0.0.0/0. The actor was DeploymentRole.

Avoid “不正アクセス発生”. The rule allows a wider source. It does not show that the host is reachable or that anyone connected.

    件名　[変更] bastion-sg｜SSHの許可元が全IPv4アドレスに拡大
    TCP/22 の許可元　10.0.0.0/8 → 0.0.0.0/0
    実行ロール　DeploymentRole

“全IPv4アドレス” belongs in the subject because a reader could miss what 0.0.0.0/0 means. Calm wording should never hide a wide change.

## Job result

Of 50 backup jobs, 49 succeeded. main-db failed with `AccessDeniedException`, job-427.

    件名　[結果] 夜間バックアップ｜50ジョブ中1件失敗（main-db）
    main-db が AccessDeniedException で失敗しました。残り49件は成功です。
    ジョブID　job-427

If only 48 successes and one failure were reported, write “1件は結果未取得” and ask the requester which job it is. Do not round it into the successes.

## A message to leave alone

An English-speaking platform team receives this from a Kubernetes cluster. All three worker nodes reported, and the team filters on the subject prefix.

    Subject: [nightly] prod-eu: 3/3 nodes patched, no reboots pending
    All nodes run kubelet v1.31.4 as of 02:10 UTC.

Keep it. The subject gives the scope and the result, and the body adds the version and time. Adding “no action required”, a greeting or a table would cost attention without changing a decision. The finding would change if a fourth node were expected.
