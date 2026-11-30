# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  （2回目）aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 overview'})
- 気づき・疑問：STEP 3・4 では、URL や AWS の質問なのに glossary_search_glossary も追加で呼ばれていた。ツールが増えると不要な呼び出しも増えそう。また、fetch_fetch の説明文に「インターネットにアクセスできるようになった」とモデルに伝える文が入っていて、外部サーバーを足すときは説明文も確認が必要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行追加した。エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変更していない。
- 結果：`--list-tools` のツール数が 7 個 → 8 個に増え、glossary_get_lecture_summary が表示された。「第2回では何を学びますか？」の質問で glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回（ファインチューニングとLoRA）の要点をもとに回答された（モデル応答 2 回）。uv run pytest -q は 21 passed。
- 気づき・疑問：サーバー側に1行足すだけで、エージェント側を触らずにツールが使えるようになった。エージェントが起動のたびにツール一覧をサーバーに問い合わせているためだと確認できた。