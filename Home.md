#微信公众平台(服务号、订阅号、企业号、小程序)、微信开放平台和微信支付JAVA SDK

- [如何获取](https://github.com/borball/weixin-sdk/wiki/如何获取)


##企业号

- [开发设置](https://github.com/borball/weixin-sdk/wiki/企业号开发设置)
- [建立连接](https://github.com/borball/weixin-sdk/wiki/企业号建立连接)
- [消息和事件](https://github.com/borball/weixin-sdk/wiki/企业号消息和事件)
- [应用管理](https://github.com/borball/weixin-sdk/wiki/企业号应用管理)
- [自定义菜单](https://github.com/borball/weixin-sdk/wiki/企业号自定义菜单)
- [通讯录管理](https://github.com/borball/weixin-sdk/wiki/企业号通讯录)
- [素材管理](https://github.com/borball/weixin-sdk/wiki/企业号素材管理)
- [身份验证](https://github.com/borball/weixin-sdk/wiki/企业号身份验证)
- [微信支付](https://github.com/borball/weixin-sdk/wiki/企业号微信支付)
- [客服服务](https://github.com/borball/weixin-sdk/wiki/企业客服服务)

##订阅号，服务号

- [开发设置](https://github.com/borball/weixin-sdk/wiki/公众号开发设置)
- [消息和事件](https://github.com/borball/weixin-sdk/wiki/公众号消息和事件)
- [自定义菜单](https://github.com/borball/weixin-sdk/wiki/公众号自定义菜单)
- [用户管理](https://github.com/borball/weixin-sdk/wiki/公众号用户和标签)
- [素材管理](https://github.com/borball/weixin-sdk/wiki/公众号素材管理)
- [客服和多客服](https://github.com/borball/weixin-sdk/wiki/公众号客服和多客服)
- [卡券管理](https://github.com/borball/weixin-sdk/wiki/公众号卡券管理)
- [门店管理](https://github.com/borball/weixin-sdk/wiki/公众号门店管理)
- [账号管理](https://github.com/borball/weixin-sdk/wiki/公众号账号管理)

##开放平台

- [开发设置](https://github.com/borball/weixin-sdk/wiki/开放平台开发设置)
- [开放平台OAuth](https://github.com/borball/weixin-sdk/wiki/开放平台OAuth)

##支付

- [开发设置](https://github.com/borball/weixin-sdk/wiki/微信支付开发设置)
- [现金红包](https://github.com/borball/weixin-sdk/wiki/微信支付现金红包)
- [企业付款](https://github.com/borball/weixin-sdk/wiki/微信支付企业付款)
- [刷卡支付](https://github.com/borball/weixin-sdk/wiki/微信刷卡支付)
- [公众号支付](https://github.com/borball/weixin-sdk/wiki/微信公众号支付)
- [扫码支付](https://github.com/borball/weixin-sdk/wiki/微信扫码支付)
- [小程序支付](https://github.com/borball/weixin-sdk/wiki/微信小程序支付)

##小程序

- [开发设置](https://github.com/borball/weixin-sdk/wiki/微信小程序开发设置)

##常见问题

- [SpringMVC 使用了 jackson-dataformat-xml 包之后，不能返回 JSON](https://www.oschina.net/question/answer?question=2152385&answer=1224314), @Acvrock, 和weixin-sdk有关吗? 如果没有直接关系我讲删掉这个链接以免误导大家。
@borball 是我配置的问题，在 [weixin-sdk/weixin-pay/pom.xml 46 行](https://github.com/borball/weixin-sdk/blob/master/weixin-pay/pom.xml#L46)中有 jackson-dataformat-xml 会覆盖项目中 Spring 原有配置的 message-converters，导致默认输出 xml 格式，需要显式指定message-converters，如果觉得没必要可以删除这个链接。

