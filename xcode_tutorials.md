Welcome to the xcode_tutorials wiki!

Test *a = [Test new];
[a fuga:4];
printf("%d \n",[a fuga]);
// printf("%d \n",a.fuga);でもよい（sugar syntaxと言って簡易記法になる。）
[a echo];

インスタンス変数（メンバー変数）

メソッド（アクセサーとも言う）
インスタンス変数から値を取り出して返すメソッドを「ゲッター（Getter）」、インスタンス変数に値を代入するメソッドを「セッター（Setter）」
Objective-Cでは、インスタンス変数とアクセサーをまとめて自動生成する機能があります。
それがプロパティ（@property）です。

@property (オプション) 型 プロパティ名;

メソッド　関数をより抽象化した言い方といえる

オブジェクトに必要な4つの特性として「属性」「操作」「関係」「アイデンティティ」が挙げられています。そして、「クラス」とは同じ特性を持つオブジェクトの集合に名前を付けたもの

クラスに属するオブジェクトを「インスタンス」
「操作」（振る舞い）のことを「メソッド」と呼びます。

「メモリに領域を確保して、初期化したPersonクラスのインスタンスを保持する」
Person *person = [[Person alloc] init];

    // 名前を設定する
    [yuki setName:@"平井祐樹"];
    
    // 年齢を設定する
    [yuki setAge:28];
    
    // 名前と年齢をコンソールに表示する
    // ViewControllerクラスのインスタンスからPersonのインスタンスにメッセージを送信する
    NSLog(@"こんにちは、私の名前は%@です。年齢は%ld歳です。", [yuki getname], (long)[yuki age]);