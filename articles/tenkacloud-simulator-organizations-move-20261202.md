---
title: "AWS Organizationsのアカウント移動を、読み戻しまでローカルで試す"
emoji: "🌳"
type: "tech"
topics: ["aws", "organizations", "sqlite", "tenkacloud"]
published: true
---

AWS Organizationsの組織単位（OU）にアカウントを移すとき、`MoveAccount`が成功したら何を確認しますか？ 移動先の画面だけ見て終えると、別のAPIから古い親が返る、再起動で移動が消える、といった問題は見つかりません。

この記事では、AWS SDKの基本操作を知っている方向けに、TenkaCloudSimulatorのローカル環境で、移動前と移動後にどこを読み戻せばよいかを紹介します。対象は2026年12月2日にマージされた[コミット `9ed1954`](https://github.com/susumutomita/TenkaCloudSimulator/commit/9ed1954c1e0298981608ce69277038cdb5d2466e)です。

## アカウントを作ってから動かす

演習では、ルート直下に作ったアカウントを `Training` OUへ移します。Simulatorのコンソールで **AWS service catalog → AWS Organizations** を開きます。リージョンは **US East (N. Virginia)** です。チーム専用のローカル環境を使い、名前とメールアドレスは架空の値にします。

| 操作 | SDKで読み戻す場所 | 期待する結果 |
| --- | --- | --- |
| 組織と `Training` OUを作る | `ListRoots`、`ListOrganizationalUnitsForParent` | 組織のルート直下に `Training` がある |
| `CreateAccount` で作成を依頼する | `DescribeCreateAccountStatus` | 要求IDで完了を待ち、`SUCCEEDED` になってからアカウントIDを使う |
| `MoveAccount` でルートから `Training` へ移す | `ListParents`、`ListAccountsForParent` | 親は `Training` だけ。移動元の一覧からは消え、移動先の一覧に出る |
| 同じデータベースで再起動する | `ListParents`、`ListAccountsForParent` | 移動後の親と一覧を再び取得できる |

表は演習の期待値です。この記事で新たに取得した実行ログではありません。[AWSの仕様](https://docs.aws.amazon.com/organizations/latest/APIReference/API_MoveAccount.html)では、移動の要求にアカウントID、現在の親、移動先の親を指定します。アカウントの作成は[要求状況を照会するAPI](https://docs.aws.amazon.com/organizations/latest/APIReference/API_DescribeCreateAccountStatus.html)が別にあるので、作成要求を受け付けた時点を完了とは扱いません。

## 画面とSDKで同じ結果を読む

Simulatorでは、コンソール、公式SDK、APIリファレンス（Scalar）が、同じチームのAPIとSQLite上の状態を使います。たとえば、コンソールで `Training` を選ぶと、そのOUの直下にいるメンバーが表示されます。SDKの `ListAccountsForParent` も同じ親を指定して確認します。組織全体を返す `ListAccounts` では、移動元から消えたかは分かりません。

[SDKの回帰テスト](https://github.com/susumutomita/TenkaCloudSimulator/blob/9ed1954c1e0298981608ce69277038cdb5d2466e/test/e2e/catalog_fixtures/organizations.json)は作成、移動、再起動後の読取、別チームの分離、後片付けを検査します。[マージ済みPRの検証記録](https://github.com/susumutomita/TenkaCloudSimulator/pull/708)には、移動を書き込むSQLが失敗した場合の取消や、CloudscapeとScalarからの読取確認も記録されています。

実装側では、移動元が現在の親と一致するかを確認します。先に別の操作で親が変わっていれば、古い親を指定した移動は成功しません。演習の採点でも、更新APIの成功だけでなく、移動元・移動先の両方を読み戻すと、参加者が意図したところまで操作できたかを判定できます。

## SCPで試せる範囲

OUにはサービスコントロールポリシー（SCP）を付けられます。Simulatorでは、事前登録したローカルのメンバーIDについて、演習用IAMが許可したうえで、ルートからそのメンバーまでに付いたSCPを評価します。適用先を変えると、どのポリシーが評価されるかも変わります。管理アカウントはSCPの適用対象外です。

この版でSCPの適用を確認できるのは、登録済みメンバーの `DescribeOrganization` と自分の `DescribeAccount` です。S3など他サービスへの適用、IAMロールの作成、請求、招待、実AWSアカウントの作成には対応していません。[Simulatorの対応操作と権限条件](https://github.com/susumutomita/TenkaCloudSimulator/blob/9ed1954c1e0298981608ce69277038cdb5d2466e/docs/aws-organizations.md)と[AWSのSCP仕様](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)は分けて参照してください。
