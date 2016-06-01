``wechat-framework``的配置文件是``wechat4j.properties``。需要放置在项目``src/java/resources``目录下（即``classpath``路径下）。在``wechat-core.jar``包的根目录下找到``wechat4j.properties.sample``文件示例文件，你可以直接复制到项目``src/java/resources``目录下，改名即可使用。

``wechat4j.properties``配置文件的内容如下：
```properties
#you server url
wechat.url=
#you wechat token
wechat.token=token
#公众号的Token(令牌)
wechat.token=token
#公众号的AppID(应用ID)
wechat.appid=appid
#公众号的AppSecret(应用密钥)
wechat.appsecret=secret
#公众号的EncodingAESKey(消息加解密密钥)
wechat.encodingaeskey=encodingaeskey

#wechat access token server ,when you save in db,must implement you server class
#this class must extend org.sword.wechat4j.token.server.CustomerServer
#if no this property,then token server is default memery accesstoken server
wechat.accessToken.server.class=

#jsapi_ticket customer server class name,
#this class must extend  org.sword.wechat4j.token.server.CustomerServer
#if no this property,then ticket server is default memery ticket server
wechat.ticket.jsapi.server.class=
```

## wechat.url
微信公众平台上你的服务器服务地址,实际意义不大，通常作为测试使用。
## wechat.token
此配置项配置你在微信公众平台上的``token``，你可以登录微信公众平台，在开发模式下看到。
## wechat.encodingaeskey
此项配置是消息秘钥，如果打开消息安全模式，则微信公众平台管理界面中会给你生成一个秘钥，配置这个秘钥即可。
## wechat.appid
此项配置是你的``appid``，你可以登录微信公众平台，在开发模式下看到。
## wechat.appsecret
此项配置是你的``app secret``信息，你可以登录微信公众平台，在开发模式下看到。
## ``wechat.accessToken.server.class``
此项是用来配置获取``accessToken``的中控服务器程序。
 1. 如果不配置此项，那么获取``accesstoken``使用的wechat4j默认的中控服务器，即``AccessTokenMemServer``，这样``token``是保存在内存中，如果过期了会去刷新一下得到新的``token``。
 2. 如果你需要将``accesstoken``保存在数据库中，那么你就需要实现一个你自己的类来实现数据库操作,让后将你的类路径配置到此项中。并且在``web.xml``中配置一个监听器用来定时刷新``accesstoken``。具体的实现方法参见[Accesstoken中控服务器实现](https://github.com/vcdemon/wechat-framework/wiki/6-AccessToken%E4%B8%AD%E6%8E%A7%E6%9C%8D%E5%8A%A1%E5%99%A8)

## ``wechat.ticket.jsapi.server.class``
 此项是用来支持``js-sdk``的。用来配置获取``jsapi_ticket``的中控服务器程序，配置上客户自定义的``ticket``管理程序类路径即可，配置方法同``wechat.accessToken.server.class``配置项
