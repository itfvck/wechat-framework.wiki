jsapi_ticket是使用js-sdk必须要的一个凭证，需要配置在js中。
## jsapi_ticket获取 
 要获取jsapi_ticket可以使用如下的方法
```java
String jsapi_ticket = TokenProxy.jsApiTicket();
```

## jsapi_ticket中控服务器 
  jsapi_ticket每日有一个次数限制，所以客户服务器不能每次是都去请求一个新的jsapi_ticket，每次请求之后，jsapi_ticket都有一个过期时间。因此微信平台建议你使用一个中控服务器来定时刷新jsapi_ticket，取得之后存起来不用再去请求jsapi_ticket，因为jsapi_ticket请求有次数限制。 这样处理只有有两个好处： 
 1. 保证jsapi_ticket每日都不会超出访问限制，保证服务的正常。
 2. 提高服务的性能，不用每次发送业务请求之前都先发送一次jsapi_ticket获取请求。     

wechat4j获取jsapi_ticket是通过jsapi_ticket的代理TokenProxy来获取，而此代理封装了jsapi_ticket的中控服务器。对jsapi_ticket的保存有两种方式，一种是内存保存，一种是持久化保存（数据库或者文件）。内存保存方式的中控服务器由wehcat4j实现，客户不做任何操作。如果客户要使用持久化保存，那么就需要自己去定义中控服务器。所以有如下两种中控服务器： 
* jsapi_ticket默认中控服务器
* jsapi_ticket自定义中控服务器

## 默认中控服务器
   wechat4j的默认中控服务器是内存模式，即将jsapi_ticket保存在内存中，直到过期的时候再去请求一个新的来替代。默认中控服务器对应的类是JsApiTicketMemServer。 
 *  *优点*：此模式的中控服务器有点是效率高，使用方便，客户不用关心。  
 *  *缺点*：无法支持多服务器的集群，如果多个服务器的时候，此方式将不被支持。
 
## 自定义中控服务器
   如果你需要将jsapi_ticket保存在数据库或者文件中，那么就需要使用自定义的中控服务器。自定义的服务器需要客户自己完成，必须继承抽象类CustomerServer，完成其中的保存和查询方法即可，同时自定义的服务器是由定时器来驱动操作的，需要配置监听器。
   配置自定义jsapi_ticket服务器的详细步骤：

 * 创建自己的服务器类，需要继承wechat4j的CustomerServer类，实现save和find方法，前者是将jsapi_ticket保存到数据库的操作，后者是从数据库中查询jsapi_ticket的方法，里面可以是一个sql操作之类的。
```java
public class CustomerJsApiTicketServer extends CustomerServer{

	/* (non-Javadoc)
	 * @see org.sword.wechat4j.token.DbAccessTokenServer#find()
	 */
	@Override
	public String find() {
		String accessToken = null;
		//执行数据库操作
//		String sql = "select cfgValue from cfg where cfg.cfgKey = 'jsapi_ticket'";
//		accessToken = DBUtil.query(sql);
		return accessToken;
	}

	/* (non-Javadoc)
	 * @see org.sword.wechat4j.token.DbAccessTokenServer#save()
	 */
	@Override
	public boolean save(Token jsapiTicket) {
		//如果没有需要插入，如果有的就更新，假设已经有了数据库配置项
//		String sql = "update cfg set cfg.cfgValue=" + jsapiTicket.getToken() + 
//				" where cfg.cfgKey= 'jsapi_ticket'";
//		DBUtil.execute(sql);
		return true;
	}
}
```

 * 在wechat4j.properties配置文件中配置wechat.ticket.jsapi.server.class项，配上刚才新建的服务器类的路径,示例如下：
```properties
 wechat.ticket.jsapi.server.class=com.sample.wechat.CustomerJsApiTicketServer 
```

 * 在web.xml中配置wechat4j的监听器。代码如下：
```xml
  	<listener>
		<listener-class>org.sword.wechat4j.token.TokenListener</listener-class>
	</listener>
```

 通过如上三步就能配置好自己的数据库jsapi_ticket服务器。这样由中控服务器定时去刷新jsapi_ticket,然后保存到数据库中，业务逻辑中要使用jsapi_ticket的时候，是通过代理去数据库拿到数据。
 定时刷新任务会*提前200秒*运行，防止到有效期之后运行过程中新jsapi_ticket没有取得旧的jsapi_ticket过期的情况发生。
