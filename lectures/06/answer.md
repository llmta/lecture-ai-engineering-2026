# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：
なぜawsが優先的に選ばれたのか。INSTRUCTIONS の最後の行が「AWSのドキュメント」を後押ししていると思われる。

        - 用語集で扱わない質問（Web ページの内容、AWS のドキュメントなど）には、その内容に合うツールがあれば使う。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加。
- 結果：
*uv run python -m app.mcp_agent --list-toolを実施し、ツールが８個に増えた。また、ツールの追加を確認した。
```
[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
```  
*uv run python -m app.mcp_agent --trace "AIE2026の第3回では何を学ぶ？"
```
(aie2026-exercises) @llmta ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "AIE2026の第3回では何を学ぶ？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の第3回では**「AIエージェント」**について学びます。

### 主なねらいと要点
1. **AIエージェントの基本構造**
   - AIエージェントが「モデル ＋ ループ ＋ ツール」の組み合わせで構成されていることを理解します。
2. **ツールの活用とエージェントループ**
   - LLMがツール（用語集検索などの外部機能）を呼び出し、その結果を受け取って次の行動を決める一連のループや、そのコスト（応答時間、料金、レート制限）について学びます。
3. **ハーネスとフレームワーク**
   - Claude Codeや「Pi」のような薄いハーネスの考え方、および本線で扱う「Pydantic AI」やGoogleの「ADK」といったエージェント開発フレームワークについて学びます。Pydantic AIの `TestModel` を使った効率的な動作確認なども体験します。
4. **安全性の確保**
   - ガードレールや Human-in-the-loop（人の確認）の重要性を学びます。

### 演習
- 用語集を検索できる学習支援エージェントを自分で作り、動かします。

---
関連する回：**第3回**

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 3})
[tool return] glossary_get_lecture_summary -> # 第3回 AIエージェント

## この回のねらい

- AIエージェントの基本構造が「モデル＋ループ＋ツール」であることを理解する
- Pydantic AIで、ツールを使う学習支援エージェントを自分で作り、動かす

## 要点

1.…
[usage] 入力 5,936 tokens / 出力 300 tokens / モデル応答 2 回
```

- 気づき・疑問：amazonの様々なサービスを使いたいのであればすでにAmazonが用意した専用のIFがある。MCPサーバを使うメリットがまだ理解できていな。
