# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  + website_bucket_name        = (known after apply)
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：  

```text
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-b9efb501e62efd3c546318ad21"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "EVGDJ1P95V8AO"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T04:07:08.018000+00:00 2026/12/14/[$LATEST]2e9561b8c11b413d96b8016174ea5c8c Using model: us.amazon.nova-lite-v1:0
2026-12-14T04:07:08.823000+00:00 2026/12/14/[$LATEST]2e9561b8c11b413d96b8016174ea5c8c Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 24, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T04:07:08.838000+00:00 2026/12/14/[$LATEST]2e9561b8c11b413d96b8016174ea5c8c REPORT RequestId: 6ac3fc2b-449f-4384-8f14-2d96803393c8    Duration: 2726.07 ms    Billed Duration: 3095 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 368.49
```

- 気づき・疑問：初めてawsを触ったため，コマンドの理解は難しいが，awsにアプリをデプロイする流れを感じることができました．

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し，動作を確認する
- 基礎の記録（動作・公開範囲・構成・月額試算。）：  
     | 記録すること | 内容 |  
     |---|---|  
     | 動作 | Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 24, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}} |  
     | 公開範囲 | `terraform.tfvars`の`allowed_emails`に書かれているメールアドレスのみログインできる |  
     | 構成 | CloudFront: 画面を配信<br>S3: 画面ファイルを保存<br>Cognito: 利用者を認証<br>API Gateway: トークンを検証<br>Lambda: アプリの処理<br>Bedrock: 回答を生成 |  
     | 月額試算 | 前提<br>使用モデル：Amazon Nova Lite (`us.amazon.nova-lite-v1:0`)<br>月間質問数：100人 × 5回/日 × 20日 = 10,000回<br>入力トークン数：1,000 tokens/回<br>出力トークン数：300 tokens/回<br>入力単価：0.06 USD / 100万トークン<br>出力単価：0.24 USD / 100万トークン<br>為替レート：1 USD = 150円<br>計算結果<br>1.32 USD/月（約198円/月） |  
- AI ツールを使った箇所と、自分で確かめた範囲：月間質問数，入力トークン数，出力トークン数の推定はAIに「チャットボットを公開したとすると，利用者が100人程度の小規模な場合，どの程度になると考えられますか？」と聞きました．Amazon Nova Liteの料金設定は調べました．
- 気づき・疑問：小規模で扱う，かつ，liteのモデルにもかかわらず200円程度かかることから，実際に利用してもらえる程度の規模のチャットボットを公開するとなると，公開後も継続的に大きなコストがかかってしまうことがわかりました．


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-777331576307-us-east-1 を削除しました。
