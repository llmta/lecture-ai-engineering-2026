# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：resource "aws_lambda_function" "chat" {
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-3c6733b9af5532e3baae2cdd57"
- STEP 4 の `cloudfront_distribution_id`："E3GHF2DJ198A4L"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：ponse: {"output": {"message": {"content": [{"text": "2023年10月現在、日本の内閣総理大臣は岸田文雄（きしだ ふみお）です。岸田文雄は2021年10月4日に総理大臣に就任しました。彼は自由民主党の党員であり、日本の政界で長年活躍しています。岸田文雄総理大臣は、新型コロナウイルス感染症対策や経済政策、外交政策など、幅広い分野でリーダーシップを発揮しています。日本の政治情勢や国際関係の動向に注目が集まっています。最新の情報については、ニュースサイトや公式ウェブサイトをチェックすることをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 159, "totalTokens": 164, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:36:33.459000+00:00 2026/12/05/[$LATEST]da4367eefd5b447db768551e9e08c190 REPORT RequestId: 651faaa3-56ec-4eec-8b66-1b9d9410b617     Duration: 5606.52 ms    Billed Duration: 5956 msMemory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 349.47 ms

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算）：
 -動作:時刻（5606.52 ms）、モデル（us.amazon.nova-lite-v1:0）、トークン数（164）、実行時間（5956 ms）
 -公開範囲:個人のみ、ログインしないと誰であるか確認できない
 -構成:画面の配信(aws_cloudfront_distribution),画面ファイルの保存(aws_s3_bucket,aws_s3_object),利用者の認証(aws_cognito_user_pool、aws_cognito_user_pool_client、aws_cognito_user),API の入口(aws_apigatewayv2_* または aws_api_gateway_*),アプリの処理(aws_lambda_function.chat),回答の生成(aws_iam_role_policy),ログ(aws_cloudwatch_log_group)
 -月額試算: 質問数(利用者 100 人 × 1 日 10 回 × 20 日=20000), 推論の月額 =（0.1 × 0.525 ＋ 3.18 × 4.375)=USD13.965
- AI ツールを使った箇所と、自分で確かめた範囲：AIはplanの内容分析、自分の範囲はその分析結果の解釈
- 気づき・疑問：今回のAWSはハード面では効率的です。しかし、設定は相当の熟練が必要であると思った。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
