NavigationLogicTabBarController.hに以下を追加

内部変数

```Objective-C
UINavigationController *function_NameView_;
```

外部変数
```Objective-C
@property (nonatomic, readonly) UINavigationController *function_NameView;
```

NavigationLogicTabBarController.mに以下を追加

TAG_NUM
FUNCTION_NAME

メソッド宣言
```Objective-C
- (UINavigationController *)transFunctionName:(NSDictionary *)param;
@synthesize
- function_NameView = function_NameView_,
```

メソッド本体

状態によってタブの内容が変わる場合
```Objective-C
- (UINavigationController *)transFunctionName:(NSDictionary *)param
{
    if (param[GA_LABEL] && 0 < [param[GA_LABEL] length]) {
        [self.gaEventLabelMap setObject:param[GA_LABEL] forKey:[NSNumber numberWithLong:FUNCTION_NAME]];
    }

    FunctionNameViewController *function_NameVC = [[[FunctionNameViewController alloc] init] autorelease];
    function_NameVC.tabBarItem = [self createTabBarItem:param[TITLE] imageName:param[IMG_NAME] tag:FUNCTION_NAME];
    function_NameView_ = [[UINavigationController alloc] initWithRootViewController:function_NameVC];
    function_NameView_.view.tag = FUNCTION_NAME;
    return function_NameView_;
}
```

// 以下のメソッドに追加
```Objective-C
- (BOOL)tabBarController:(UITabBarController *)tabBarController shouldSelectViewController:(UIViewController *)viewController

if (FUNCTION_NAME == viewController.view.tag) {
    [[Logic sharedInstance] transFunctionName:nil];

    // GAイベント ラベル
    NSString *gaLabel = self.gaEventLabelMap[[NSNumber numberWithLong:viewController.view.tag]];
    [[GoogleAnalyticsUtil sharedInstance] sendWithAction:gaLabel Label:nil];

    return NO;
}
```

タブが不変の場合
```Objective-C
- (UINavigationController *)transFunctionName:(NSDictionary *)param
{
    if (param[GA_LABEL] && 0 < [param[GA_LABEL] length]) {
        [self.gaEventLabelMap setObject:param[GA_LABEL] forKey:[NSNumber numberWithLong:FUNCTION_NAME]];
    }

    FunctionNameViewController *vc = [FunctionNameViewController new];
    vc.tabBarItem = [self createTabBarItem:param[TITLE] imageName:param[IMG_NAME] tag:FUNCTION_NAME];

    function_NameView_ = [[UINavigationController alloc] initWithRootViewController:vc];
    function_NameView_.view.tag = FUNCTION_NAME;

    [vc release];
    return function_NameView_;
}

// 以下のメソッドに追加
- (void)tabBarController:(UITabBarController *)tabBarController didSelectViewController:(UIViewController *)viewController

case FUNCTION_NAME:
    [logic transFunctionName:nil];
    break;
```

Edit
Logic.hに以下を追加

メソッド宣言
```Objective-C
/**
 * FunctionName画面への遷移
 */
- (void)transFunctionName:(NSDictionary *)param;
```

Edit
Logic.mに以下を追加

状態によってタブの内容が変わる場合
```Objective-C
// FunctionNameViewはカード画面等、よく出す画面を想定
// FunctionNameOnecTimeViewはログイン画面、状態確認画面等、表示が1回限りの画面を想定
- (void)transFunctionName:(NSDictionary *)param
{
    [getGBController.hogeView popToRootViewControllerAnimated:NO];
    getGBController.selectedViewController = getGBController.function_NameView;
    getCurrentNavi = getGBController.function_NameView;

    if (一度限りの画面を出す状態) {
        FunctionNameOnecTimeViewController *vc = [[FunctionNameOnecTimeViewController alloc] init];
        [getCurrentNavi pushViewController:vc animated:NO];
        [vc release];
    }
}
```
タブが不変の場合
```Objective-C
- (void)transFunctionName:(NSDictionary *)param
{
    if (getGBController.function_nameView) {
        // タブバー押下と同様
        [getGBController.hogeView popToRootViewControllerAnimated:NO];
        getGBController.selectedViewController = getGBController.function_nameView;
        getCurrentNavi = getGBController.function_nameView;

    } else {
        // タブバーでない（トップ画面等からの）遷移
        [self initTransWithParam:param dest:[FunctionNameViewController class]];
    }
}
```