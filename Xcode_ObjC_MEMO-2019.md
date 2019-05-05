本記事はこのご時世にもかかわらずObjCを触るはめになったSE/PGによる備忘録です。<br>
そもそもC言語とかわからないよって人はC言語を入門される事を強く推薦します。<br>
(はじめはある程度で良いかなと思います)


# ARC ON/OFF 切り替え
Build Setting --> ALL 「ARC」で検索。
Objective-C Automatic Reference Counting: YES/NO


# メモリ管理に関係する基本
ObjCガーベジコレクションのようなメモリの自動解放はやってくれない。
参考記事 虎の巻さん：https://iphone-tora.sakura.ne.jp/kihon_objective-c.html

```
[[xxx alloc] init];　//release必要

[[[xxx alloc] init] autorelease];　//release不要

[[xxx alloc] initWith～];　//release必要

[[xxx alloc] xxxWith～];　//release不要
```
<br>

【掟】
1. allocを書いたら、即releaseを書くべし。<br>
2. メンバ変数直アクセスはNG。ポインタをオブジェクト内で保持する場合は必ずプロパティ経由にすべし。<br>
参考記事 Qiita @yuch_iさん：https://qiita.com/yuch_i/items/0d56abe51b82e6d54e63