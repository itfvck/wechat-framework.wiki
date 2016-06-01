``access_token``是与微信服务器交互过程中的一个凭证，每次客户服务器主动与微信服务器通信都需要带上``access_token``以确认自己的身份。``wechat-framework``内部封装了对``access_token``的操作，包括``获取access_token``和``access_token中控服务器``的实现。
## ``access_token``获取
 要获取access_token可以使用如下的方法
```java
String accessToken = TokenProxy.accessToken();
```

## ``access_token``中控服务器
  ``access_token``每日有一个次数限制，所以客户服务器不能每次是都去请求一个新的``access_token``，每次请求之后，``access_token``都有一个过期时间。因此微信平台建议你使用一个中控服务器来定时刷新``token``，取得之后存起来不用再去请求``token``，因为``access_token``请求有次数限制。 这样处理只有有两个好处：
 1. 保证``access_token``每日都不会超出访问限制，保证服务的正常。
 2. 提高服务的性能，不用每次发送业务请求之前都先发送一次``access_token``获取请求。     

``wechat-framework``获取``access_token``是通过``access_token``的代理``TokenProxy``来获取，而此代理封装了``access_token``的中控服务器。对``access_token``的保存有两种方式，一种是内存保存，一种是持久化保存（数据库或者文件）。内存保存方式的中控服务器由``wechat-framework``实现，客户不做任何操作。如果客户要使用持久化保存，那么就需要自己去定义中控服务器。所以有如下两种中控服务器：
* ``access_token``默认中控服务器
* ``access_token``自定义中控服务器

## 默认中控服务器
   ``wechat-framework``的默认中控服务器是内存模式，即将``access_token``保存在内存中，直到过期的时候再去请求一个新的来替代。默认中控服务器对应的类是``AccessTokenMemServer``。
 *  *优点*：此模式的中控服务器有点是效率高，使用方便，客户不用关心。  
 *  *缺点*：无法支持多服务器的集群，如果多个服务器的时候，此方式将不被支持。

## 自定义中控服务器
   如果你需要将``access_token``保存在数据库或者文件中，那么就需要使用自定义的中控服务器。自定义的服务器需要客户自己完成，必须继承抽象类``CustomerServer``，完成其中的保存和查询方法即可，同时自定义的服务器是由定时器来驱动操作的，需要配置监听器。
   配置自定义``access_token``服务器的详细步骤：

 * 创建自己的服务器类，需要继承``wechat-framework``的``CustomerServer``类，实现``save``和``find``方法，前者是将``access_token``保存到数据库的操作，后者是从数据库中查询``access_token``的方法，里面可以是一个``sql``操作之类的。
```java
public class CustomerAccessTokenServer extends CustomerServer{

	@Override
	public String find() {
		String accessToken = null;
		//执行数据库操作
//		String sql = "select cfgValue from cfg where cfg.cfgKey = 'access_token'";
//		accessToken = DBUtil.query(sql);
		return accessToken;
	}

	@Override
	public boolean save(Token accessToken) {
		//如果没有需要插入，如果有的就更新，假设已经有了数据库配置项
//		String sql = "update cfg set cfg.cfgValue=" + accessToken.getToken() +
//				" where cfg.cfgKey= 'access_token'";
//		DBUtil.execute(sql);
		return true;
	}
}
```

 * 在``wechat4j.properties``配置文件中配置``wechat.accessToken.server.class``项，配上刚才新建的服务器类的路径,示例如下：
```properties
 wechat.accessToken.server.class=com.sample.wechat.CustomerAccessTokenServer
```

 * 在``web.xml``中配置``wechat-framework``的``access_token``监听器。代码如下：
```xml
  	<listener>
		<listener-class>com.itfvck.wechatframework.core.token.TokenListener</listener-class>
	</listener>
```

 通过如上三步就能配置好自己的数据库``access_token``服务器。这样由中控服务器定时去刷新``access_token``,然后保存到数据库中，业务逻辑中要使用``access_token``的时候，是通过代理去数据库拿到数据。
 定时刷新任务会*提前200秒*运行，防止到有效期之后运行过程中新``access_token``没有取得旧的``access_token``过期的情况发生。
