# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
  `[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  `[tool call]   aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})`
- 気づき・疑問：
  - エージェントのプログラムを変えず、設定を足すだけで、使えるツールが 1 個、2 個、7 個と増えた。
  - Gemini は MCP サーバーと直接やり取りせず、エージェントが間に入り、依頼と結果をやり取りしていると分かった。
  - ツールの説明文や取得したページに、AI に向けた英語の指示が含まれていた。つないだ先の文章は、そのまま従わず確認する必要があると思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を 1 行足した。エージェント側のコードと設定は、この宿題では変えていない。
- 結果：
  - `git status` で変更されていたのは `app/mcp_server.py` だけ。
  - ツールの一覧が 7 個から 8 個になり、`glossary_get_lecture_summary` が増えた。
  - 「第2回では何を学びますか？」で、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれた（モデル応答 2 回）。
  - `uv run pytest -q` は 21 件すべて成功した。
- 気づき・疑問：
  - サーバー側に 1 行足すだけで、エージェント側を変えずに新しいツールが使えた。
  - 回答では、原文の注意点（QLoRA でも学習は速くならない、形式は身についても判断までは保証されない）が抜けていた。大事な内容は原文も確認したい。
