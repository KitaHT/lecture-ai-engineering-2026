# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - app.agent --list-tools：search_materials
  - app.mcp_agent --list-tools：glossary_search_glossary
- STEP 2 の [tool call]：
  glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service'})
  glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
STEP 4 の質問では、aws_aws___search_documentation が 2 回呼ばれたあと、glossary_search_glossary({'query': 'S3'}) も呼ばれ、「用語集に見つかりませんでした」と返っていた。用語集の説明文に「AIエンジニアリングの用語について答える前に使うこと」とあるため、無関係な質問でも呼ばれた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を 1 行書き足した
- 結果：--list-tools のツール数が 7 個から 8 個に増え、glossary_get_lecture_summary が一覧に出た。説明文は「指定した回（1始まりの整数）の講義の要点を返す。」で、引数は {"lecture": {"title": "Lecture", "type": "integer"}} だった。
- 気づき・疑問：エージェント側を変えなくても、サーバー側に 1 行足すだけでツールが増えた。エージェントは起動のたびにサーバーへツール一覧を問い合わせるからだと分かった。
