---
title: "古い設定画面から、新しい変更を上書きしない"
emoji: "🔒"
type: "tech"
topics: ["aws", "ecr", "http", "oss"]
published: true
---

設定画面を開いたままにしている間に、別の人がSDKで設定を変えたとします。そのあと画面で保存したら、先に入った変更を上書きしてよいでしょうか。

この記事は、管理画面とAPIの両方から同じ設定を変更できるサービスを作る人向けです。TenkaCloud SimulatorのECRリポジトリ設定を例に、古い画面からの保存をデータベースまで一貫して止める方法を紹介します。対象は2026年11月30日にマージした[PR #676](https://github.com/susumutomita/TenkaCloudSimulator/pull/676)と、保存失敗時のテストを追加した[PR #677](https://github.com/susumutomita/TenkaCloudSimulator/pull/677)です。

## 画面を開いたときの版に対して保存する

ECRでは、リポジトリのイメージタグを上書きできるかどうかを設定できます。以下は競合の流れを示す例です。リポジトリ名とリビジョンは説明用です。

1. 画面でリポジトリ`sample-app`を開き、設定が`MUTABLE`、リビジョンがR1だと分かる。
2. 別の作業者がSDKから`IMMUTABLE`に変更する。設定のリビジョンはR2になる。
3. 最初の画面からR1を前提として保存する。保存は`412 Precondition Failed`になり、SDKで入れた変更は残る。

ブラウザーの保存には、[HTTPのIf-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match)を使います。画面が最後に読んだ版と、保存先の現在の版が一致したときだけ書き込むためです。一致しなければ自動で読み直して再送することはせず、利用者に最新状態を確認してもらいます。そうしないと、古い画面で選んだ値を、今度は新しい版に対して適用してしまいます。

## チェックと保存を別々にしない

画面で保存直前に設定を読み直すだけでは、その読み取りから書き込みまでの間にSDKの更新が入れます。そこで、Simulatorでは版の照合と更新を同じSQLiteトランザクションで行います。別の変更が先に確定していれば書き込まず、保存に失敗した場合は、設定と版をどちらも変更せずに終えます。

画面は保存の応答だけで成功にせず、通常のECR APIで保存後の値を読み返します。[AWSのPutImageTagMutability](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_PutImageTagMutability.html)には、この画面用の条件付き保存はありません。SimulatorでもSDKが呼ぶAWS互換APIの形式は変えず、条件付き保存はローカルの画面専用です。

## ブラウザーとSDKを同じ試験に入れる

[ChromiumとAWS SDKを使った検証](https://github.com/susumutomita/TenkaCloudSimulator/actions/runs/46372919963/job/141693702216)では、画面からの通常保存とSDKでの読み戻しに加え、画面を開いてからSDKで先に設定を変える順序を実際に試しました。古い画面の保存は拒否され、同じリポジトリの現在値と、ほかのリポジトリの設定は変わりませんでした。[追加したSQLiteテスト](https://github.com/susumutomita/TenkaCloudSimulator/pull/677)では、書き込みが失敗しても設定と版が元のままで、障害が解消した後の新しい保存はできることを確認しています。

編集できるのは、ループバックで起動した単体Simulatorに認証してアクセスし、対象リポジトリの設定変更権限を持つ場合です。画面で変更できる設定は通常の`MUTABLE`と`IMMUTABLE`だけで、除外フィルター付きの設定は参照のみです。Dockerイメージのpush・pullや、実AWS上での保存競合はこの検証の対象外です。

管理画面の回帰テストを1つ足すなら、画面の外から設定を更新し、古い画面がそれを上書きしないことを確かめます。保存ボタンのテストだけでは、2つの入口から同じデータを更新する問題は見えません。
