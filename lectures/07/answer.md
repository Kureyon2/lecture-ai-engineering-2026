# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
 # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： E2CDHW6VDRBXEX
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T08:30:37Z Using model: us.amazon.nova-lite-v1:0
2026-12-13T08:30:39Z Bedrock response:
  inputTokens: 7
  outputTokens: 193
  totalTokens: 200
  stopReason: end_turn

2026-12-13T08:30:39Z REPORT
  Duration: 4194.05 ms
  Billed Duration: 4562 ms
  Memory Size: 128 MB
  Max Memory Used: 90 MB
  Init Duration: 367.02 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：AWS SSOで認証し、Terraformを使用してチャットアプリに必要な36件のAWSリソースを構築した。CloudFront経由でアプリにアクセスし、Cognito認証後、Amazon Bedrock（Nova Lite）による回答生成を確認した。また、未認証のAPIアクセスがHTTP 401で拒否されることを確認し、CloudWatch Logsからモデル名、トークン数、Lambdaの実行時間を取得した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
【公開範囲】
今回のチャットアプリは、CloudFrontのURLを知っていればログイン画面にはアクセスできるが、チャット機能の利用にはAmazon Cognitoによる認証が必要となる。Cognitoでは管理者が登録したメールアドレスのみ利用できる設定とし、自由なユーザー登録は禁止している。また、API GatewayにもCognito認証を設定しており、未認証でAPIを呼び出した場合はHTTP 401が返されることを実際に確認した。

【AWSの構成と役割】
今回構築したチャットアプリでは、各AWSサービスが次の役割を担っている。
- Amazon S3：Reactで作成したフロントエンドのファイルを保存する。
- Amazon CloudFront：S3に保存したWeb画面を利用者に配信する。
- Amazon Cognito：登録されたユーザーの認証を行う。
- Amazon API Gateway：チャットAPIの入口となり、Cognitoの認証情報を検証する。
- AWS Lambda：チャットのリクエストを処理し、Amazon Bedrockを呼び出す。
- Amazon Bedrock：Nova Liteを使用して質問への回答を生成する。
- Amazon CloudWatch Logs：Lambdaの実行状況やBedrockの呼び出し結果を記録する。
- AWS IAM：各サービスが必要なAWSリソースへアクセスするための権限を管理する。
今回の構成では、画面の配信、ユーザー認証、アプリケーション処理、LLMによる推論が分離されている。このため、それぞれの機能の役割やアクセス権限を明確にできる。また、Terraformで構成をコードとして管理することで、デプロイ時の変更内容を事前に確認できることも理解した。

【月額費用の試算】
今回使用したAmazon BedrockのNova Liteについて、利用者100人が1日10回、月20日利用する場合を想定し、月間20,000回の質問に対する推論料金を試算した。
CloudWatch Logsで確認した1回当たりの入力7トークン、出力193トークンを使用する。料金単価は入力100万トークン当たり0.06 USD、出力100万トークン当たり0.24 USDとした。
・入力料金：7 × 20,000 × 0.06 ÷ 1,000,000 ＝ 0.0084 USD
・出力料金：193 × 20,000 × 0.24 ÷ 1,000,000 ＝ 0.9264 USD
・合計：0.9348 USD／月
この条件では、Bedrockの推論料金は月額約0.93 USDとなった。ただし、今回の短い質問におけるトークン数をすべての質問に適用した概算であり、実際の質問内容や会話履歴によって費用は変動する。また、CloudFront、API Gateway、Lambda、S3、CloudWatchなどの費用は別途発生するため、システム全体の運用費用を把握するには、それらも含めて試算する必要がある。


- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用してAWS SSOの設定、Terraformの操作、エラーへの対処、実行結果の確認、宿題の記録について支援を受けた。具体的な操作は自分で実行し、Terraformのplanで作成リソース数やIAM権限、Cognito認証の設定を確認した。また、実際にチャットアプリへログインして質問に対する回答を確認するとともに、未認証APIへのアクセスがHTTP 401で拒否されること、CloudWatch Logsに使用モデルやトークン数、処理時間が記録されていることを確認した。

- 気づき・疑問：Terraformによって36件のAWSリソースを一括で構築できたことが印象に残った。一方で、実際に動作確認する際にはAWS SSOとCognitoの認証を区別する必要があり、認証の仕組みを理解することの重要性を感じた。また、CloudWatch Logsで使用モデルやトークン数、処理時間を確認できたことから、デプロイ後の運用監視も重要だと理解した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行、バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
