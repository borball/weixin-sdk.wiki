## 企业号配置


- 如果只有一个corpId和corpSecret
	
	可以直接在 classpath 下面增加 wx-qy-settings.xml，内容如下：

		<DefaultSettings>
		    <corpSetting>
		        <corpId>your coropId</corpId>
	            <corpSecret>your corpSecret</corpSecret>
		    </corpSetting>
		    <agentSetting>
		        <agentId>30</agentId>
		        <name>default</name>
		        <callbackUrl>http://somesite.com</callbackUrl>
		        <token>your agent token</token>
		        <aesKey>your agent aesKey</aesKey>
		    </agentSetting>
		</DefaultSettings>

	其中agentSetting 为默认的Agent（应用）配置。 API接口里面需要agent ID的地方如果调用者不提供，SDK将使用上面配置的默认Agent。

- 如果有多个corpId和corpSecret
    
	TODO：	
