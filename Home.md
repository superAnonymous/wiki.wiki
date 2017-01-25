
#网聊标准版本说明文档
![](http://www.elitecrm.com/images/logo-elitecrm.png)    1/22/2017 2:45:10 PM 
**对于网聊的标准版本的的答题规则是js—skin分离 ，对于网聊的不熟以后是由试试同学来自己修改配置来实现使用网聊的什么模块，在标准版本的standard版本中会包含大部分客户需要的样式的功能，如果没有在通过客户的要求情况来定， 对于网聊的配置主要是有四个文件进行修改：**
1. applicationContext.xml 文件 (webchat\WEB-INF)
2. gateWay.json 文件 (webchat\jsp\standard\mobile)
3. i18n.zh_CN.js 和 i18n.en_US.js 文件 (webchat\jsp\standard\resource)
4. nav.json 文件 (webchat\jsp\standard\resource)
###application
***
	  <!-- 标准版本 网聊模块以及接口配置文件 -->
	  <bean id="standardConfig"
	   	class="net.sf.liveSupport.config.StandardConfig">
	   		<property name="theme"><value>vienna</value></property>
	   		<property name="interfaceUrl"><value>http://localhost:8080/weixinAgent/wxInterfacePools</value></property>
	   		<property name="rightModule"><value>vienna.jsp</value></property>
	   		<property name="rateModule"><value>vienna.jsp</value></property>
	   		<property name="mobileRateModule"><value>twoRadio.jsp</value></property>
	   		<property name="sendToGateWayPage"><value>true</value></property>
	   		<property name="queue"><value>2</value></property>
	   		<property name="autoSwitchRobotMode"><value>true</value></property>
	 		<!-- 微信配置 -->
	   		<property name="appid"><value>wx371f4dfac6bca06e</value></property>
	   		<property name="secret"><value>fd8321b30b1f1d48fbe17664effd18e9</value></property>
	   		<property name="grant_type"><value>authorization_code</value></property>
	   		<property name="urlAddress"><value>http://localhost:8080/weixinAgent/wxAgentServlet</value></property>
	   </bean>
                    
### 属性说明
| 属性名称	     | 属性类型       |  备注  			      |
| :----:   	| -----:  	| :----  			     |
| theme       	|    string   |  网聊的主题配置，会根据客户的要求通过css修改不同的界面显示效果。比如客户是钱包，就需要在“EliteWebChat\jsp\standard\theme” 文件夹下面新建“qbao”目录 ，然后修改属性value值位钱包文件夹同名的字符串(建议直接复制即可)，界面效果显示的就是钱包网聊的效果|
| interfaceUrl       |   Stirng   |  网聊用户信息表的数据维护接口，规定参数为实施配置的参数，接口需要实施用tony的接口groovy代码自己实现逻辑，但是返回的数据是需要规定为默认的样式： 成功：{"state" :"1" , "success" : true,"result" :{"loginName" :"lori" ,"password" :"123456"} ,"msg" :"接口调用成功…………"}失败：{"state" :"0" , "success" : false,"result" :{} ,"msg" :"接口调用失败…………"} |
| rightModule        |   Stirng   |   pc端的右边的广告样式具体的样式包含在“standard\rightModule” 下面，可以按照不同的需求填写不同的样式，具体效果在最后面查看  |
| rateModule         |   Stirng   |  pc端的右边的满意度弹框样式具体的样式包含在“standard\rateModule” 下面，可以按照不同的需求填写不同的样式，具体效果在最后面查看  |
| mobileRateModule   |   Stirng   |  手机端的的满意度弹框样式具体的样式包含在“standard\mobile\rateModule” 下面，可以按照不同的需求填写不同的样式，具体效果在最后面查看  |
| sendToGateWayPage  |   Stirng   |  是否显示手机端的队列列表页面，如果想显示就用true，反之用false  |
| queue              |   int      |  如果客户的队列只是一个的话就写在这个地方如果在参数中带有队列的参数那么在这个地方配置的队列自动的失效  |
| autoSwitchRobotMode|   Stirng   |             true:先进入机器人模式，如果没有设置机器人模式直接进入聊天
           fasle：点击人工客服之后切换到聊天模式 |
### 关于微信属性配置说明
| 属性名称     | 属性类型    |  备注				|
| :----:      | -----:     | :----  |
| appid       |   Stirng   |  它的解释为：application identification 开发者凭证|
| secret      |   Stirng   |  https://mp.weixin.qq.com/wiki  |
| grant_type  |   Stirng   |  https://mp.weixin.qq.com/wiki  |
| urlAddress  |   Stirng   |  微信的调用获取access_token 和 openid 接口地址  |
###config.js
***
###i18n文件
***
###nav.json
***
