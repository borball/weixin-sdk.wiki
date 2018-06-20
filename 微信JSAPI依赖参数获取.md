初始化JsAPIs
JsAPIs.defaultJsAPIs();
或者
JsAPIs.with(AppSetting appSetting);
//获取js前端需求的签名，建议通过url缓存起来。url最好不要带参数，因为参数变化需要重新生成，调用有上限。
* JsAPIs.createJsAPISignature(String url)
//获取前端JS需要的临时票据
* JsAPIs.getJsAPITicket(String)