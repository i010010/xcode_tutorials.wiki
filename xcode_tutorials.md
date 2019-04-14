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

関数をより抽象化した言い方といえる