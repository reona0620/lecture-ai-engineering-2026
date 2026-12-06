# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E35KI8IR961NNR
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T08:35:07.999000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:35:08.780000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、お気軽にどうぞ。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 30, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:35:08.800000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 REPORT RequestId: 6f376d52-16b9-4ee9-8f10-13b3691c01f0    Duration: 2488.36 ms    Billed Duration: 2809 ms        Memory Size: 128 MB    Max Memory Used: 90 MB   Init Duration: 320.24 ms
2026-12-06T08:35:22.301000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:35:24.607000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！「LLM」とは「Large Language Model（ラージ・ランゲージ・モデル）」の略称です。\n\nLLMは、人工知能分野で使われる言葉で、特に自然言語処理に特化したモデルのことを指します。非常に大規模なデータセットを使って学習されており、広範な知識と自然言語を理解・生成する能力を持っています。\n\n以下は、LLMの主な特徴です：\n\n1. **大規模なデータセット**：多くの場合、膨大な量のテキストデータ（例えば、書籍、ウェブサイト、論文など）を使用して学習されています。\n\n2. **自然言語処理**：会話、翻訳、要約、テキスト生成など、様々な自然言語処理タスクに適用できます。\n\n3. **汎用性**：幅広い知識を持ち、多くの分野で応用が可能です。\n\n4. **継続学習**：新しいデータを使ってさらなる学習を行うことで、性能を向上させることができます。\n\nLLMは、チャットボットやアシスタント、自動翻訳ツール、コンテンツ生成ツールなど、多くのアプリケーションで活用されています。例えば、私もこのようなモデルに基づいて構築されたAIアシスタントです。\n\nご質問やさらに詳しい情報が必要なことがあれば、お気軽に聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 41, "outputTokens": 303, "totalTokens": 344, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:35:24.609000+00:00 2026/12/06/[$LATEST]180f6b13eaa34d64aba822f98337b641 REPORT RequestId: 152902d2-6357-4c56-9282-6ce99dbeef43    Duration: 2308.28 ms    Billed Duration: 2309 ms        Memory Size: 128 MB    Max Memory Used: 90 MB
```

- 気づき・疑問：未ログインでAPIにアクセスすると401になることが確認できた。また、Lambdaのログから、使用モデルやトークン数がわかることにも気づいた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎を完了後、LambdaのmaxTokensを512から256に変更して動作を比較した。その後、512に戻して再度applyした。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-06 08:35 UTCごろに2回実行した。モデルは us.amazon.nova-lite-v1:0。1回目は入力2・出力30トークン、実行時間2488.36ms。2回目は入力41・出力303トークン、実行時間2308.28msだった。
  - 公開範囲：画面はCloudFrontで公開されるが、チャットにはログインが必要。未ログインでAPIを呼ぶと401になった。
  - 構成：画面配信は `aws_cloudfront_distribution.website`、画面ファイルの保存は `aws_s3_bucket.website` と `aws_s3_object`、認証は `aws_cognito_user_pool.chatbot` と `aws_cognito_user_pool_client.chatbot`、API入口は `aws_api_gateway_rest_api.chatbot` と `aws_api_gateway_authorizer.cognito`、アプリ処理は `aws_lambda_function.chat`、ログは `aws_cloudwatch_log_group.chat_lambda`。回答生成にはLambdaからAmazon Bedrockを呼び出す。
  - 月額試算：月20,000回（利用者100人×1日10回×20日）と仮定。ログの入力は41・出力303トークンである。月間では入力約800,000、出力約6,000,000トークンとなる。入力$0.06・出力$0.24（いずれも100万トークンあたり）を仮の単価として使うと、入力分は約$0.05、出力分は約$1.44、推論費用は合計約$1.49／月となる。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilotに、課題の記録項目の説明、ログの数値の読み取り、文章と月額試算の整理を手伝ってもらった。自分で確認したのは、answer.mdに残っていたLambdaログのモデル名・トークン数・実行時間と、未ログイン時の401応答を見直した範囲。
- 気づき・疑問：質問や会話履歴によってトークン数が変わり、利用料金も変わると分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：LambdaのmaxTokensを512から256に変更した。回答の長さやトークン数にどのような違いが出るのかを確認するため。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.。変更するリソースはaws_lambda_function.chat。
- 変更の前後の結果（同じ質問での違い）：同じ質問で比較すると、maxTokensを256にしたときは512の時より回答が短くなった。
- 戻し方と、戻した結果：git restoreでmaxTokensを512に戻し、保存したplanを適用した。その後のterraform planはNo changesとなり、maxTokensが512であることを確認した。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットが見つかりません。削除するものはありません。
