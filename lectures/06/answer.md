# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：  
    app.agent: search_materials, make_quiz
    app.mcp_agent: glossary_search_glossary
- STEP 2 の [tool call]：  
    [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：  
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：  
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：  
    mcp_servers.jsonに"fetch"や"aws"について書き込むことで，実際に講義資料に記載されているMCPサーバーの使い方通りの動きをしていることが確認できた．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app.mcp_server.pyのTODOの行の下にserver.tool()(tools.get_lecture_summary)を追加した．
- 結果：  
    追加前

        第2回では、大規模言語モデル（LLM）の効率的なファインチューニング手法である **LoRA（Low-Rank Adaptation）** や **QLoRA** について学びます。

        事前学習済みの重みを固定したまま、一部の小さなパラメータ（低ランク行列）だけを効率的に学習させる仕組みや、モデルを量子化してメモリを節約しながら学習・推論を行う方法について、演習を通じて理解を深めます。
        --- trace ---
        [tool call]   glossary_search_glossary({'query': '第2回'})
        [tool return] glossary_search_glossary -> [{"term": "LoRA", "lecture": 2, "definition": "事前学習済みの重みは固定したまま、重みの更新分を2つの小さな行列の積（低ランク行列）で表し、その小さな行列だけを学習するPEFT手法。学習するパラ…
    追加後

        第2回では、大規模言語モデル（LLM）の効率的なファインチューニング手法である **LoRA（Low-Rank Adaptation）** や **QLoRA** について学びます。

        事前学習済みの重みを固定したまま、一部の小さなパラメータ（低ランク行列）だけを効率的に学習させる仕組みや、モデルを量子化してメモリを節約しながら学習・推論を行う方法について、演習を通じて理解を深めます。

        関連する回：第2回
        --- trace ---
        [tool call]   glossary_get_lecture_summary({'lecture': 2})
        [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
- 気づき・疑問：mcp_server.pyに参照する資料を追加することによって，実際に使用されるツールも変化することがわかりました．