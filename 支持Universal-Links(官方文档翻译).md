####支持 Universal  Links [点击查看官方文档](https://developer.apple.com/library/ios/documentation/General/Conceptual/AppSearch/UniversalLinks.html)

所谓的支持Universal Links，就是iOS9用户点击一个连接进入网站或者得到一个无缝的重定向去安装你的app不是通过Safair。如果你的APP没有安装，
点击一个连接打开你的网站通过Safair。

Universal Links 给了几个关键的好处，当你使用URL Schemes的时候得不到这几个好处。特别指出：Universal Links有

* 唯一性：不同于的自定义的URL schemes，其他的apps不能声明Universal links，因为他们用标准的HTTP或者HTTPS来链接你的网站。
* 安全性: 当用户创建app的时候,iOS会检查你已经上传到网站服务器的一个文件，它确保你的网站允许你的app打开代表它自己的URLs。（意思就是说只能打开属于它自己创建的URLs）。只有你创建并且上传了这些文件，你的app和你的网站关联才是安全的。<font size=14>你好啊
* 灵活性：Universal links甚至可以在你的没有安装app的时候工作。当你的app没有创建的时候，点击一个链接到你的网站打开相应的内容通过Safair，和用户期望的一样。
* 简单性：一个URL可以在你的网站和app工作。也就是两者都可以使用它。
* 私有性：其他的apps在不知道你的app是否创建的时候可以和你的app进行交互。

> 注意
> 当iOS9的用户通过WKWebView或者UIWebView或者Safair的页面打开，Universal Links点击链接打开网站，