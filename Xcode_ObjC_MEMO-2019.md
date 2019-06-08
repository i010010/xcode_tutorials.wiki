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

/*--------------------*/

``` 共通化テスト1
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    [self addView];
    
}

- (void)addView {
    // UILabelをlabelMethodで設定する
    [self labelMethod :CGRectMake(0, 100, 200, 30)
                      :@"Arial Rounded MT Bold"
                      :18.0f
                      :@"no.1 Label"
                      :[UIColor blackColor]
                      :NSTextAlignmentLeft
                      :[UIColor grayColor]
     ];
    
    // UILabelをlabelMethodで設定する
    [self labelMethod :CGRectMake(0, 130, 250, 30)
                      :@"Arial Rounded MT Bold"
                      :10.0f
                      :@"no.2 Label"
                      :[UIColor whiteColor]
                      :NSTextAlignmentRight
                      :[UIColor blackColor]
     ];
    
    // UIButtonをbuttonMethodで設定する
    // 第一引数：ポジションとサイズ指定
    // 第二引数：待機時のボタンタイトル指定
    // 第三引数：forStateに指定するUIControlState
    [self buttonMethod :CGRectMake(0, 250, 200, 30)
                       :@"no.1 button"
                       :UIControlStateNormal
                       :@"hightlighted!!"
                       :NO
                       :[UIColor grayColor]
                       :@selector(fuga1:)
     ];
    
    [self buttonMethod :CGRectMake(0, 280, 250, 30)
                       :@"no.2 button"
                       :UIControlStateNormal
                       :@"hightlighted!!"
                       :NO
                       :[UIColor blackColor]
                       :@selector(fuga2:)
     ];
}

// UILabelを生成するメソッド
- (void)labelMethod :(CGRect)rectmake
                    :(NSString *)fontstyle
                    :(CGFloat)fontsize
                    :(NSString *)text
                    :(UIColor *)textcolor
                    :(NSTextAlignment)textalign
                    :(UIColor *)bgcolor {
    
    UILabel *label = [[UILabel alloc] initWithFrame:rectmake];
    [label setFont:[UIFont fontWithName:fontstyle size:fontsize]];
    label.text = text;
    label.textColor = textcolor;
    label.textAlignment = textalign;
    label.backgroundColor = bgcolor;
    [self.view addSubview:label];
    [label release];
}

// UIButtonを生成するメソッド
- (void)buttonMethod :(CGRect)rectmake
                     :(NSString *)normaltitle
                     :(UIControlState)normal
                     :(NSString *)highlightedtitle
                     :(UIControlState)highlighted
                     :(UIColor *)bgcolor
                     :(SEL)methodname {
    
    // ボタンタイプは限定する
    UIButton *button = [UIButton buttonWithType:UIButtonTypeRoundedRect];
    button.frame = rectmake;
    [button setTitle:normaltitle forState:normal];
    if(highlighted == UIControlStateHighlighted){
        [button setTitle:highlightedtitle forState:highlighted];
    }
    button.backgroundColor = bgcolor;
    [button addTarget:self action:methodname
                 forControlEvents:UIControlEventTouchDown];
    [self.view addSubview:button];
}

-(void)fuga1:(UIButton*)button{

}

-(void)fuga2:(UIButton*)button{

}

/* TODO: 参考メソッド
- (void) setImageViewElements:(UIImageView *)imageViewName
                    withImage:(UIImage *)image
                      inFrame:(CGRect)rect {
    
}
*/
```

    ViewController2 *vc2 = [[ViewController2 alloc] init];
    vc2.delegate = self;
    [self logAlert];

vc1
#import <UIKit/UIKit.h>
@class ViewController2;
@protocol ViewController2Delegate <NSObject>
-(void)logAlert; <- debug
@end

@interface ViewController2 : UIViewController
@property (nonatomic, weak) id<ViewController2Delegate> delegate;
@end


@implementation ViewController2

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    [self.delegate logAlert];

}

- (void)logAlert{
    
    NSLog(@"hello");
    
}