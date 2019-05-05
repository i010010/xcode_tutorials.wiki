**本記事はこのご時世にもかかわらずObjCを触るはめになったSE/PGによる備忘録です。**
**そもそもC言語とかわからないよって人はC言語を入門される事を強く推薦します。**
**(はじめはある程度で良いかなと思います)**


# ARC ON/OFF 切り替え
Build Setting --> ALL 「ARC」で検索。
Objective-C Automatic Reference Counting: YES/NO


# メモリ管理に関係する基本
ObjCガーベジコレクションのようなメモリの自動解放はやってくれない。
参考記事 虎の巻さん：https://iphone-tora.sakura.ne.jp/kihon_objective-c.html

[[xxx alloc] init];　のようにオブジェクトを生成した場合はreleaseが必要。

[[[xxx alloc] init] autorelease];　のようにオブジェクトを生成した場合はreleaseは不要。

[[xxx alloc] initWith～];　のようにオブジェクトを生成した場合はreleaseが必要。

[[xxx alloc] xxxWith～];　のようにオブジェクトを生成した場合はreleaseは不要。

