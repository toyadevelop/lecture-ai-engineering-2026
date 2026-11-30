# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：使用感はあまり変わらないように感じた、

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：glossay_get_lecture_summaryをmcp_server.pyを追加する
- 結果：モデル自体を変更することなくmcpサーバ側にツールを追加することで振る舞いが変わった。
- 気づき・疑問：講義内ではMCPは下火になりつつあるとあるが、そのサービスをよく知ってる人がそれ用に整えたMCPは手軽に安定したクオリティを出すことができるので、有用なのではと思っている。ただそれも情報が更新されて、フロンティアモデルがより情報を整理できるようになればいらなくなるということなのかとも感じた。
