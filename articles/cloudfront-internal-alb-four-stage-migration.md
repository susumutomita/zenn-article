---
title: "公開ALBをinternalへ、安全に移行する。CloudFrontの切り替えと旧ALBの削除を分ける"
emoji: "🚦"
type: "tech"
topics: ["aws", "cloudfront", "alb", "ecs", "cdk"]
published: false
---

CloudFrontにWAFを置いていても、背後のALBまで同じ境界で守られているとは限りません。WAFが検査するのは、そのWAFを関連付けたCloudFrontディストリビューションを通ったリクエストです。今回守りたかったのは、APIを公開したまま、利用者からの通信が必ずその入口を通る構成です。

公開ALBのセキュリティグループをCloudFrontのマネージドプレフィックスリストに絞れば、接続元はCloudFrontに限定できます。ただし、このIP範囲は自分のディストリビューション専用ではありません。そこで、CloudFrontが付けた秘密のヘッダーをALBでも照合します。この構成は公開ALBを使う場合の有効な対策ですが、オリジンへの到達経路は残るので、ヘッダーを秘密に保ち、両側の設定を維持し続ける必要があります。オリジン名も、証明書の公開ログなどから知られ得るため、防御の前提にはできません。[AWS：公開ALBへのアクセス制限](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)・[参考：AWSの入口構成とオリジンの保護](https://zenn.dev/anfangd/articles/aws-web-ingress-origin-protection)

CloudFront VPCオリジンを使えば、公開する入口はCloudFrontに残したまま、ALBをプライベートサブネットに置けます。移行の目的は、ALBに届いたあとでリクエストを拒否する仕組みだけに頼らず、インターネットからALBへ届く経路そのものをなくすことでした。ヘッダーの照合は移行後も残します。[AWS：オリジン保護の推奨構成](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/protecting-your-origin-bp1-bp5.html)

## 稼働中のALBをどう入れ替えるか

CloudFormationで既存ALBの`Scheme`を`internet-facing`から`internal`に変更すると、ALBは置き換えになります。固定名を指定している場合、同じ名前のままでは置き換えもできません。そこで、同じECSサービスを新旧のALBにつなぎ、新経路で応答を確認してから旧経路を外します。利用者が使うドメイン、アプリのリビジョン、データベースは変えません。[AWS：ALBのCloudFormation仕様](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-loadbalancer.html#cfn-elasticloadbalancingv2-loadbalancer-scheme)

```mermaid
flowchart LR
  U["API利用者"] --> CF["CloudFront<br/>同じドメイン"]
  CF -->|"移行前・切り戻し先"| Pub["公開ALB"]
  CF -->|"切り替え後"| VO["VPCオリジン"]
  VO --> Priv["内部ALB"]
  Pub --> A["旧ターゲットグループ"]
  Priv --> B["新ターゲットグループ"]
  A --> ECS["同じECSサービス"]
  B --> ECS
```

公開側と内部側でターゲットグループを分けています。ターゲットグループは2台のALBで共有せず、ECSサービスに両方のグループを登録します。アプリを別バージョンにする必要はありませんが、ターゲットグループを追加・削除するとECSは新しいデプロイを始めます。この手順はECSのローリング更新を前提としています。`dual`での追加と`internal-only`での削除の両方で、稼働中のタスクを残したまま新しいタスクを起動できる余力があるか、ローリング更新の設定と照らし合わせます。ECSの更新が完了し、必要なタスク数とヘルスチェックが安定するまでは次の段へ進みません。[AWS：ECSで複数のターゲットグループを使う](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/register-multiple-targetgroups.html)

## 1回のデプロイで変えるのは1段だけ

IaCで4つのモードを用意しました。初期値の`public`は従来構成です。移行機能をマージしても、環境の設定値を変えるまではリソースが変わらないようにします。

| モード | 公開ALB | 内部ALBとVPCオリジン | CloudFrontの接続先 |
| --- | --- | --- | --- |
| `public` | あり | なし | 公開ALB |
| `dual` | あり | あり | 公開ALB |
| `vpc-origin` | あり | あり | 内部ALB |
| `internal-only` | なし | あり | 内部ALB |

この表をそのまま構成の判定に落とせます。以下は記事用に整理したTypeScriptの例です。AWSを更新する処理ではなく、各段でIaCに描かせる構成だけを表しています。

```ts
type OriginMode = "public" | "dual" | "vpc-origin" | "internal-only";

function desiredTopology(mode: OriginMode) {
  const keepPublic = mode !== "internal-only";
  const createInternal = mode !== "public";
  const usePrivateOrigin = mode === "vpc-origin" || mode === "internal-only";

  return {
    keepPublic,
    createInternal,
    usePrivateOrigin,
    attachCloudFrontServiceSg: usePrivateOrigin,
    targetGroups: [
      ...(keepPublic ? ["public"] : []),
      ...(createInternal ? ["internal"] : []),
    ],
  };
}
```

### 1. public → dual：新しい経路だけを作る

内部ALB、専用のターゲットグループ、リスナー、VPCオリジンを追加します。CloudFrontの接続先には触りません。新しいグループにECSタスクが登録されて、必要なAZのターゲットがHealthyになるまで待ちます。この段階で実トラフィックが内部ALBに来ていなくても正常です。

VPCオリジンには対応リージョン・AZと、サービス管理ENI用のプライベートIPv4の空きが必要です。VPCにインターネットゲートウェイは必要ですが、プライベートサブネットからインターネットへ経路を追加する必要はありません。戻り通信のエフェメラルポートをNACLで止めていないこと、既存の経路がgRPCやLambda@Edgeのオリジントリガーに依存していないことも確認します。[AWS：VPCオリジンの前提条件と制限](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)

VPC Block Public Accessを使っている環境では、対象VPCやサブネットに適用される設定も事前に確認します。内部ALBのターゲットがHealthyでも、CloudFront VPCオリジンの通信はこの設定で遮断されることがあります。[AWS：VPC Block Public Accessが影響するサービス](https://docs.aws.amazon.com/vpc/latest/userguide/security-vpc-bpa-basics.html)

### 2. dual → vpc-origin：接続許可を作ってから切り替える

CloudFrontがVPC内に作るサービス管理セキュリティグループ（SG）を、対象VPCの中から探します。IDが確認できるまでは切り替えません。IaCでは、読み取りのカスタムリソースで取得したSGのIDを使って内部ALBのインバウンドを作り、CloudFrontの更新がそのルールの作成を待つようにします。判定をアプリ側に任せず、デプロイ順序として固定するのがポイントです。

```text
VPCオリジンを作成済み
  → 対象VPCのCloudFront管理SGを取得
  → 内部ALBのSGに、必要なポートだけ許可
  → CloudFrontのオリジンを切り替える
```

SGの名前だけで検索すると別VPCのものを拾うので、VPC IDで絞り、期待した結果が1件でなければ止めます。見つからないからといって全許可を足しません。作成タイミングが環境で合わない場合は、公開側を維持したまま、AWSの手順に沿って検証用ディストリビューションや公式の初期接続手順を検討します。内部ALBのSGはCloudFront側からの必要なポートだけを受け、ECS側のSGは内部ALBからのアプリポートを許可します。[AWS：VPCオリジンのSG設定](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html#vpc-origins-prerequisites)

この段が、利用者への影響が出る切り替えです。CloudFrontのステータスが`Deployed`になったあと、既存ドメインから、認証ありの成功と認証なしの拒否を確認します。普段のリクエストと同じHTTPメソッドや本文でも検証します。キャッシュヒットでは、新しいオリジンへの到達を確認できません。キャッシュされない確認用リクエストを通し、内部ALBのアクセスログで受信を確認します。旧ALBのリクエストが減ったことも確認し、監視の対象を新しいALBへ移します。

### 3. vpc-origin → internal-only：旧経路だけを外す

内部経路の動作を確認してから、ECSの旧ターゲットグループ登録、公開ALBと旧経路専用のルールを外します。この段で内部ALBやそのリスナー、ターゲットグループ、VPCオリジン、CloudFrontの接続先が置き換わるなら、削除作業は中止します。せっかくトラフィックを移した新経路を、掃除のデプロイで作り直すことになるためです。

CDKで途中の段だけ手組みし、最終段で高水準のConstructに切り替えると、同じ設定に見えても、CloudFormationでは別の論理IDになることがあります。新経路のリソースはできるだけ同じConstructパスに置き、どうしても移す場合は論理IDと置換に関わるプロパティを差分で照合します。IaCのコードレビューだけで判断せず、実際に適用する変更セットでも`Replacement`を確認します。[AWS：CloudFormation変更セット](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

## 先に詰めたい落とし穴：WAFとTLS

### レート制限を掛ける位置が変わる

構成によっては、内部ALBから見える接続元IPはCloudFront側のアドレスです。ALB側のWAFで接続元IPのまま集計すると、複数の利用者を区別できません。レート上限に達すると、正常なリクエストまでまとめて拒否されます。

そこで、利用者IPを使うレート制限や地理情報の判定はCloudFront側で行い、内部ALB側にWAFを残すならリクエスト内容を見るルールを分けます。移行前後で、判定するIPとサンプリングログを照合します。転送ヘッダーを使う場合は、その値を信頼できる入口なのかも確認します。[AWS WAF：レート制限の集計キー](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)

### 非公開化とHTTPS化を同時に成功させようとしない

CloudFrontからALBまでをHTTPSにする場合、ALBが返す証明書とCloudFrontが検証する名前をそろえます。閲覧者の`Host`ヘッダーを転送する構成では、そのドメインに証明書が対応しているかを確認します。証明書、リスナー、VPCオリジンのプロトコルが合わなければ、ターゲットがHealthyでもCloudFrontが502を返すことがあります。[AWS：CloudFrontの証明書要件](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)

この手順の実地確認では、既存のオリジン区間と同じHTTPで内部ALBへの切り替えを検証しました。これはHTTPSの確認を済ませたという意味ではありません。オリジン区間の暗号化が必須ならHTTPを採用せず、`dual`の段で証明書と443番のリスナーを用意し、HTTPSを通せることを確認してから進めます。切り替え済みのVPCオリジンをその場で更新できるとは見込まず、変更する場合は、使用しているディストリビューションの状態と[AWSの更新手順](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)を先に確認します。

## 切り戻しの速さは、旧ALBを消す前と後で違う

| 異常に気づいた段 | 戻す動作 | 待つもの |
| --- | --- | --- |
| `dual` | 切り替えず、追加構成を直す。不要なら`public`へ戻す | ECSの両グループへの登録状態とデプロイ |
| `vpc-origin` | `dual`へ戻して、CloudFrontをまだ生きている公開ALBへ戻す | CloudFrontの反映と旧経路の正常応答 |
| `internal-only` | まず`vpc-origin`へ戻して公開経路を再作成し、Healthyを確認してから`dual`へ戻す | ALB作成、ECS登録、CloudFront反映 |

切り替えを止める条件は、作業前に決めます。CloudFrontの5xx、ALBが返す5xxとターゲットが返す5xx、ターゲットのHealth、ECSのデプロイ、代表リクエストの成功率を並べます。新経路が異常でも、CloudFrontのオリジングループがすべて救ってくれるわけではありません。CloudFrontのオリジンフェイルオーバーはGET・HEAD・OPTIONSが対象で、POSTの切り戻しは別途用意します。[AWS：オリジンフェイルオーバーの動作](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorOriginGroups.html)

## 何をテストしたか

自動テストでは、4モードのテンプレートを同じ入口から組み立て、隣り合う段を比較しました。`dual`では既存リソースを削除せず、CloudFrontも変更しません。`vpc-origin`では接続許可の作成を待つことを確認します。`internal-only`では内部側の論理IDとプロパティが変わらないことを確認します。依存関係やターゲットグループのIDをわざと変えるとテストが落ちるところも確認しました。

検証環境では、3段を順に適用し、CloudFrontから内部ALBへリクエストが届き、公開ALBの受信がゼロになったところまで確認しました。HTTPSでの疎通や切り戻しの所要時間については、この検証で確認した範囲に含めていません。

移行後の構成図だけ見ると、CloudFrontの後ろに内部ALBを置くだけの話です。作業で効いたのは、**いつ旧経路に戻せなくなるかを、デプロイの境界で見えるようにしたこと**でした。切り替えと撤去を同じ変更セットにしなければ、利用者に影響が出る変更を単独で監視でき、調子が悪ければ旧経路に戻せます。
