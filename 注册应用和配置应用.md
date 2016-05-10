####注册应用和配置应用

#####在dashboard里边注册应用的目的和作用
* 作用：是为了匹配短链中得应用表示（eg：https://lkme.cc/lbc/lsjdljjl这里边的lbc就是所谓的应用标识）这样第三方应用（比如微信、微博、短信）拿到短链之后就可以唤起相对应的app  

#####具体步骤
* 1.点击[注册](https://www.linkedme.cc)用户并登陆
* 2.点击“+”号创建应用 （添加创建应用的名字）
* 3.系统会分配一个LinkedME Key 和LinkedME Secret 这里的LinkedME Key就是你所注册的应用LinkedME Key需要手动添加到Plist 文件里边
* 4.点击设置->链接 两种情况（安装了app和没有安装app）  

#####安装了app：
>  填写对应的URL Scheme LinkedME SDK将会辅助你直接引导用户到指定的页面  

#####未安装app
>  可以填写一个应用的下载地址也就是App Store URL（可以使用一个App Stroe的下载地址）
>  也可以使用一个自定义的下载地址

* 5.选择开启Universal Links
> 填写对用的Bundle ID 和Apple App Prefix 这两个在开发者证书页面可以找到https://developer.apple.com/account/#/overview

**作用**：就是为了生成短链的时候通过生成的短链中包含的应用标识去查到所对用的应用   
 6.然后点击保存（应用注册完成）


#####应用的配置[**详情参考**](https://blog.branch.io/how-to-setup-universal-links-to-deep-link-on-apple-ios-9)
######两个应用之间进行跳转（eg：A应用跳转B应用）分两种情况（URL Scheme，Universal Link）
**Case One：URL Scheme**  
iPhone SDK可以把你的App和一个自定义的URL Scheme绑定。该URL Scheme可用来从浏览器或别的App启动你的App。如何响应从别的App里发给你的URL Scheme申请，由你决定：可以唤醒你的App；也可以传一些信息给你。 给自己的App注册一个URL Scheme非常简单，就是在info.plist文件里定义两个键值就ok。（如图http://img.my.csdn.net/uploads/201110/18/0_13189239725pU8.gif）

-  添加一个叫URL types的键值。
- 给其下的Item 1添加一个URL identifier，格式为Reverse Domain Name：com.mycompany.myapp。
- 再加一个URL Scheme，然后给它定义一个值，任意字符串。比如：myapp。

然后，你的App的UIApplicationDelegate会收到一个消息。若你想自己处理该URL，可以重载下面这个方法：
```
- (BOOL)application:(UIApplication *)application handleOpenURL:(NSURL *)url   {
  // 然后中间处理这个URL
}
```

**Case Two:（Universal Link）**  
* 1.添加域名到 Capabilities
首先，在Xcode的capabilites里边添加你的App域名，必须用app links：前置它，同时还添加一些你可能拥有的子域和扩展等等；  
* 2 apple-app-site-association文件的配置
apple-app-site-association文件一定要放在服务器的根目录下！！！！！！
首先要准备一下apple-app-site-association文件

```
{
    "applinks": {
        "apps": [],
        "details": [{
            "appID": "GVU64N9P9M.io.branch.sdk.Branch-TestBed",
            "paths": ["/UbC/*"]
        },{
        	"appID":"R26MX744GL.com.microquation.LinkedMeChen",
        	"paths":["/obC/*"]
        	}]
    }
}
```
paths中的内容为对应App启动的链接路径
全路径的时候使用“＊”。
特定位置的时候需要指定具体内容，
```
["/wwdc/news/", /videos/wwdc/2015/*]
```

> TBEJCS6FFP.com.domain.App这部分使用的是你的TeamID和Bundle Identifier

* 3.对apple-app-site-association文件的签名

*4.App对应的开发代码
```
//Through the Universal link appDelegate response respond to events
- (BOOL)application:(UIApplication*)application continueUserActivity:(NSUserActivity*)userActivity restorationHandler:(void (^)(NSArray*))restorationHandler
{
    BOOL handledByLinkedMe = [[LinkedME getInstance] continueUserActivity:userActivity];
    NSLog(@"***%@", [[LinkedME getInstance]getLatestReferringParams]);
    return handledByLinkedMe;
    
}
```
 *5.结果  

> 通过以上的配置后，一个基础的Universal Link应用就开发结束了 点击对应的链接我们可以看到自己的App被成功启动