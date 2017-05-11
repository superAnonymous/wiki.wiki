
# 网聊标准版本说明文档
![](http://www.elitecrm.com/images/logo-elitecrm.png)    05/11/2017

 对于网聊的标准版本的的答题规则是js—skin分离 ，网聊的部署以后是由实施同学来自己修改配置来实现使用网聊的什么模块，在标准版本的standard版本中会包含大部分客户需要的样式的功能，如果没有在通过客户的要求情况来定， 对于网聊的配置主要是有四个文件进行修改：


1. 修改web-inf/struts-config.xml
2. applicationContext.xml 文件 (webchat\WEB-INF)
3. gateWay.json 文件 (webchat\jsp\standard\mobile)
4. i18n.zh_CN.js 和 i18n.en_US.js 文件 (webchat\jsp\standard\resource)
5. nav.json 文件 (webchat\jsp\standard\resource)
***

### 配置客户端
配置客户端的现实地址，修改web-inf/struts-config.xml 文件中的：

		<action path="/clientLogin" type="net.sf.liveSupport.struts.action.ClientLoginAction" name="loginForm" scope="request" validate="false">
			<forward name="successClient" path="/jsp/standard/clientChat.jsp"/>
			<forward name="failureClient" path="/WEB-INF/jsp/client/clientLogin.jsp"/>
		</action>
		<action path="/mobileClientLogin" type="net.sf.liveSupport.struts.action.ClientLoginAction"	name="loginForm" scope="request" validate="false">
			<forward name="successClient" path="/jsp/standard/mobile/mobileClient.jsp"/>
			<forward name="failureClient" path="/WEB-INF/jsp/client/mobileClientLogin.jsp"/>
		</action>

***
### 调用地址

微信接口回调地址：http://localhost:8080/EliteWebChat/weChatAuthorServlet

使用方式 ： 客户的回调地址或者是微信原生的回调地址+?url=http://localhost:8080/EliteWebChat/weChatAuthorServlet

普通地址 ：http://localhost:8080/EliteWebChat/jsp/standard/interfacePools.jsp?queue=2&device=pc&接口所需要的参数

***
### 参数解释

| 属性名称	     | 属性类型       |  备注  			      |
| :----:   	| -----:  	| :----  			     |
| queue       	|    string   |  队列名称，如果为空或者不带此参数默认的为配置文件中的队列
| device       	|    string   |  设备名称 pc ,mobile 默认为--pc--  比如说：参数为-- userid=111&queue=2&device=mobile&openid=demo 四个参数 其中必传参数为queue和device ，userid 和openid为自己接口需要传递的参数那么，出现的效果就会是在接口代码中-- System.out.println("获取到参数1:"+request.getParameter("userid"));System.out.println("获取到参数2:"+request.getParameter("openid")); 在console中就会打印出数据： 获取到参数1:111, 获取到参数2:demo

***
### applicationContext.xml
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
				<!-- 通过微信appid和appsecret获取到微信的token的时候第三方接口的配置地址 -->
				<property name="tokenUrl" value="http://localhost:8080/weixinAgent/wxAgentServlet"></property>
	   </bean>

***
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
| autoSwitchRobotMode|   Stirng   |             true:先进入机器人模式，如果没有设置机器人模式直接进入聊天 fasle：点击人工客服之后切换到聊天模式 |

### 关于微信属性配置说明
| 属性名称     | 属性类型  			  |  备注				|
| :----:      | -----:   			  | :----  |
| appid       |   Stirng  			|  它的解释为：application identification 开发者凭证|
| secret      |   Stirng  			|  https://mp.weixin.qq.com/wiki  |
| grant_type  |   Stirng   			|  https://mp.weixin.qq.com/wiki  |
| urlAddress  |   Stirng   			|  微信的调用获取access_token 和 openid 接口地址  |
| tokenUrl  |   Stirng   				|  通过微信appid和appsecret获取到微信的token的时候第三方接口的配置地址  返回的结果要求：失败 ———— "{\"result\": 0, \"message\": \"success\", \"value\": \"\"}" ， 成功 —————"{\"result\": 1, \"message\": \"success\", \"value\": {\"token\": \"" + result1 + "\", \"expires_in\": 0}  }"  |

### config.js
***
```javascript
config= {
		common : {
			rightModuleDateface : {
				inUse : true,
				url : 'jsp/standard/resource/1919.json'
			},
			endChatToRate : 1,  			//0 结束之后转满意度，1 先转满意度 在满意度中结束，2 不转满意度直接结束
			nomalNoticeMsgTimes : 3, 		//0 为没有限制， 大于0的数值就表示 “由于其他用户丢失，结束当前会话” 显示的次数
			maxRateTimes : 1, 				//设置最大的满意度提示次数，如果是[0]就会是不限制次数，其他的为限制次数
			robotEngine: 1,   				//0 为默认的使用知识库km作为机器人搜索， 1  为微票的使用yibot作为搜索工具
			robotUrl: "http://localhost/webchat/jsp/standard/mobile/robot.jsp?type=1",  // robotEngine 不是默认的引擎时候填写调用接口
			showLeaveQuestion : {  			//是否再座席忙或者不在登陆时间内显示留言连接
				show : false,				//true 为显示留言   false为不显示
				url : 'leaveMessage.jsp',	//留言页面名称
//				otherUrl : 'http:			//localhost/webchat/jsp/standard/questtionMessage/leaveMessage.jsp'//是用来跳转不是本系统内的留言地址
				otherUrl : ''				//是用来跳转不是本系统内的留言地址
			}
			},
			showDescription : "http://localhost/webchat/jsp/standard/resource/proDescription.json",
			marquee: {
				isValue : false,
				url : 'jsp/standard/resource/marquee.json'
			},
			endChatToRate : 1, //0 结束之后转满意度，1 先转满意度 在满意度中结束，2 不转满意度直接结束
			maxRateTimes : 1,//设置最大的满意度提示次数，如果是[0]就会是不限制次数，其他的为限制次数
			showLeaveQuestion : {//是否再座席忙或者不在登陆时间内显示留言连接
				show : false,//true 为显示留言   false为不显示
				url : 'leaveMessage.jsp',//留言页面名称
				otherUrl : 'http://400chat.dahuatech.com/lyb/index.jsp'//是用来跳转不是本系统内的留言地址
			},
			queue : {
			arr : [{
				queueId : 1,
				name : '队列列表1'
			}, {
				queueId : 1,
				name : '队列列表2'
			}, {
				queueId : 1,
				name : '队列列表3'
			},  {
				queueId : 1,
				name : '队列列表4'
			},  {
				queueId : 1,
				name : '队列列表5'
			},  {
				queueId : 1,
				name : '队列列表6'
			},  {
				queueId : 1,
				name : '队列列表7'
			},  {
				queueId : 2,
				name : '队列列表8'
			},  {
				queueId : 2,
				name : '队列列表9'
			},  {
				queueId : 2,
				name : '队列列表10'
			} ],
			num : true,
			click : true
		        },
			headLink : [{
				linkhref : 'http://www.wyn88.com',
				linkClass : 'home'
			}, {
				linkhref : 'http://www.wyn88.com/hotel/promotionlist.html',
				linkClass : 'reserve'
			}, {
				linkhref : 'http://www.wyn88.com/member/userinfo.html',
				linkClass : 'vipquery'
			}, {
				linkhref : 'http://www.wyn88.com/hotel/promotionlist.html',
				linkClass : 'discount'
			}, {
			   linkhref : 'http://www.wyn88.com/join/joinwyn.html',
			   linkClass : 'join'
		        }]
		},
    quesLink : [{
								linkhref : 'http://www.wyn88.com',
								linkText : '充值未到账（如话费/点卡等），怎么办?'
							}, {
								linkhref : 'http://www.wyn88.com/hotel/promotionlist.html',
								linkText : '充值未到账（如话费/点卡等），怎么办?'
							}, {
								linkhref : 'http://www.wyn88.com/member/userinfo.html',
								linkText : '充值未到账（如话费/点卡等），怎么办?'
							}, {
								linkhref : 'http://www.wyn88.com/hotel/promotionlist.html',
								linkText : '充值未到账（如话费/点卡等），怎么办?'
							}, {
								linkhref : 'http://www.wyn88.com/join/joinwyn.html',
								linkText : '充值未到账（如话费/点卡等），怎么办?'
							}],
		margueeImg : [{
		      "imgUrl":"jsp/standard/theme/1919/img/1.jpg",
		      "url":"http://www.runoob.com"
		    }, {
		      "imgUrl":"jsp/standard/theme/1919/img/2.jpg",
		      "url":"http://www.google.com"
		    }, {
		      "imgUrl":"jsp/standard/theme/1919/img/4.jpg",
		      "url":"http://www.google.com"
		    }, {
		      "imgUrl":"jsp/standard/theme/1919/img/3.jpg",
		      "url":"http://www.weibo.com"
		    }],
		page : {
			endTurnPage : true,
			endUrl : "http://www.baidu.com"
		},
		mobile : {
			bottomUrl : [{  /**
			 				*手机端网聊底部的功能区域
			 				*如果是func下面[ action ]参数为 func 要执行的方法的名称，
			 				*如果是page下面[ action ]参数为 url 表示需要跳转的也页面地址，
			 				*imgUrl为图标的图片地址(注：需要美工提供或者是与当前系统的图标是一直的风格，
			 				*[isShow]参数为是否是显示当前的图标，一般为暂时的不需要或者是执行了固定事件之后才能显示的内容默认请填写为true
			 				*/
			            	type : 'func',
			            	name : '位置',
			            	action : 'getPosition',
			            	imgUrl : '/webchat/jsp/standard/theme/1919/mobile/images/position.png',
			            	isShow : true
			            }, {
			            	type : 'func',
			            	name : '满意度',
			            	action : 'shoRateForBottom',
			            	imgUrl : '/webchat/jsp/standard/theme/1919/mobile/images/hisOrder.png',
			            	isShow : true
			            }, {
			            	type : 'page',
			            	name : '历史浏览商品',
			            	action : 'http://www.baidu.com',
			            	imgUrl : '/webchat/jsp/standard/theme/1919/mobile/images/hisBrowsing.png',
			            	isShow : true
			            }, {
			            	type : 'page',
			            	name : '常见问题',
			            	action : 'http://www.baidu.com',
			            	imgUrl : '/webchat/jsp/standard/theme/1919/mobile/images/question.png',
			            	isShow : true
			            }],
            calculagraph : true,//手机端是否显示计时器功能 true:显示时间，false:不显示时间
            showHisChating : 1,//配置显示历史内容的配置信息，如果是 0 表示默认加载的时候不加载显示历史，如果是 >0 的数据表示为内容为默认在加载页面的时候显示聊天次数的内容的会话次数,如果数据为 9999 那么表示显示全部的聊天历史内容
			endUrl : {
				backToHis : false,//当参数为true endToUrl配置的地址表示失效
				endToUrl : "http://www.baidu.com" //表示为网聊结束需要跳转的地址
			}
		},
		/**
		 * fontname : 字体大小
		 * emoticons : 表情
		 * sendAttachment : 发送附件
		 * capture : 截图
		 * saveChat : 保存网聊
		 * rating : 满意度评价
		 * chathis : 聊天历史
		 * 注意： 顺序最好不要修改，如果有改动联系美工修改相应的图片位置css控制
		 */
		items : [
		         'emoticons', 'sendAttachment', 'link',  'rating'
				],
		rating : true
}
```

### 对象解释：
| 对象名称 | 对象属性类型 | 备注 |
| :----:  | -----: | :---- |
| common | object | 基本的功能配置，但是并不是手机和PC都存在此功能 |
| page | object |  只是针对于pc界面通用的功能  |
| mobile | object | 只是针对于手机界面的功能  |

### common对象解释：
| 对象名称 | 对象属性类型 | 备注 |
| :----:  | -----: | :---- |
| rightModuleDateface | object | inUse 配置为true使用， url为接口地址 或者是json文件的地址 |
| marquee             | object | isValue 配置为true使用,  url为接口地址 或者是json文件的地址|
| endChatToRate       | int| 0 结束之后转满意度，1 先转满意度 在满意度中结束，2 不转满意度直接结束 |
| nomalNoticeMsgTimes | int| 0 为没有限制， 大于0的数值就表示 “由于其他用户丢失，结束当前会话” 显示的次数 |
| maxRateTimes| int | 设置最大的满意度提示次数，如果是[0]就会是不限制次数，其他的为限制次数 |
| robotEngine| int | 0 为默认的使用知识库km作为机器人搜索， 1  为微票的使用yibot作为搜索工具 |
| robotUrl| String |robotEngine 不是默认的引擎时候填写调用接口 |
| showLeaveQuestion| object | 是否再座席忙或者不在登陆时间内显示留言连接，show ： true 为显示留言   false为不显示，url : 留言页面名称， otherUrl : 是用来跳转不是本系统内的留言地址 |
| queue| object | 有queue对象数据的时候在进入系统的时候不是直接跳转到客服座席端，而是显示坐席的列表，点击或者是输入相匹配的数字才能进入对应的客服，arr : 为数组模式 请按照实例修改  |
| headLink| arrary| 针对维也纳的需求 切换到维也纳界面查看效果，在pc端的head上显示链接内容 |
| quesLink| arrary & String | 针对加载页面显示问题列表的配置的需求 PC端常见问题列表， 当内容为string 的时候是json文件地址或者是返回json的接口，返回数据为 'jsp/standard/resource/questionsJson.json' 地址返回的数据格式|
| margueeImg| arrary| 针对加载页面右下角的轮播图片配置的需求 imgUrl 为显示图片地址，url为图片点击之后跳转的页面 |

### page对象解释(PC端功能配置)：
| 对象名称 | 对象属性类型 | 备注 |
| :----:  | -----: | :---- |
| endTurnPage | object | true的时候跳转到配置的地址 |
| items| arrary| PC端显示的满意度效果，【fontname : 字体大小， emoticons : 表情， sendAttachment : 发送附件， capture : 截图，saveChat : 保存网聊， rating : 满意度评价， chathis : 聊天历史】 ，注意： 顺序最好不要修改，如果有改动联系美工修改相应的图片位置css控制， 当 rating 在数组里的时候需要配置为true|

### mobile对象解释(手机端功能配置)：
| 对象名称 | 对象属性类型 | 备注 |
| :----:  | -----: | :---- |
| bottomUrl | object | 手机端网聊底部的功能区域，如果是func下面[ action ]参数为 func 要执行的方法的名称，如果是page下面[ action ]参数为 url 表示需要跳转的也页面地址，imgUrl为图标的图片地址(注：需要美工提供或者是与当前系统的图标是一直的风格，[isShow]参数为是否是显示当前的图标，一般为暂时的不需要或者是执行了固定事件之后才能显示的内容默认请填写为true |
| calculagraph | boolean | 手机端是否显示计时器功能 true:显示时间，false:不显示时间 |
| showHisChating | int | 配置显示历史内容的配置信息，如果是 0 表示默认加载的时候不加载显示历史，如果是 >0 的数据表示为内容为默认在加载页面的时候显示聊天次数的内容的会话次数,如果数据为 9999 那么表示显示全部的聊天历史内容  |
| endUrl | object | backToHis : 当参数为true endToUrl配置的地址表示失效,endToUrl : 表示为网聊结束需要跳转的地址|

### i18n文件
***
主要为配置页面显示信息的，可以找到相对应的显示属性进行修改：
```javascript
i18n = {
	scripts : {
		sendAttachment : "发送附件",
		rating : "满意度评价",
		capture : "截图",
		maxInputLengthExceeded : "超过最大允许输入字数",
		me : "我",
		lemei : "微格",
		needInputComments : "请输入备注内容",
		needSelectRatings : "请选择满意度",
		commitSuccessful : "提交成功",
		newMsg : "新消息",
		plsCheck : "请查看"
	},

	common : {
		hours : "小时",
		minutes : "分钟",
		seconds : "秒",
		pm : "下午",
		am : "上午",
		afkAlert : "没有登录或者太长时间没有操作!",
		queueWelcome:'选择你所需要解决的问题队列'
	},

	page : {
		title : "过河兵人工客服",
		send : "发送",
		enterSend : "按Enter键发送消息，Ctrl＋Enter换行",
		ctrlEnterSend : "按Ctrl＋Enter键发送消息，Enter换行",
		endChat : "结束服务",
		backChat : "结束服务",
		wordsCountHint : "还可以输入 <i>200</i> 字",
		rating : "",
		pleaseRate : "感谢您使用微格在线服务,请您对我的服务给予评价！",
		flower_one : "非常满意",
		flower_two : "满意",
		flower_three : "满意",
		brick_one : "一般",
		brick_two : "不满意",
		brick_three : "非常不满意",
		submit : "提交",
		sad : "我去面壁思过……",
		happy : "谢谢您的评价，我会继续努力",
		ratingFailed : "评价失败",
		chattingOver : "聊天结束",
		hotOPone : '客服热线：4008488800/4008489900',
		maxWrite :'200',
		headTitle: '人工客服标题',
		headTitle_robot: '智能客服标题',
		workTime : '工作时间显示',
		changeModule : '切换人工客服',
		chatTime_robot : '智能客服',
		robot_tip : '智能客服为您服务',
		chatTime : '聊天时间',
		waitingForAcceptInChatView : "微格客服已经忙翻，还有{0}位用户在排队等待与 萌妹们对话，请稍候…",
		RobotWelcomeTip : '***机器人欢迎你的光临，竭诚为你服务。',
		leaveMsgTip : '留言地址',
		ratePageContent: {
			mainTitle: '您对我们的服务感到满意吗?',
			navTitle: '感谢您使用****在线客服',
			timeoutTip: '因为您长时间未说话，对话已断开，感谢您使用微店在线客服!'
		}
	},
	mobile :{
		title : "在线客服",
		submit : "满意度提交",
		back : "返回聊天",
		endCustom : "你确定结束人工客服？？",
		rateTitle : "感谢您使用过河兵在线客服，请您对我的服务进行评价。",
		tips01 : "感谢您的反馈，我们会努力改进",
		tips02 : "很荣幸能帮到您，我会继续努力哒",
		waitingForAcceptInChatView : "微格客服已经忙翻，还有{0}位用户在排队等待与 萌妹们对话，请稍候…"
	}
}
```
###### scripts

| 属性名称 | 属性类型 | 备注 |
| :----:  | -----: | :---- |
| sendAttachment | string | 发送附件 |
| rating         | string | 满意度评价 |
| capture        | string | 截图 |
| maxInputLengthExceeded | string | 超过最大允许输入字数 |
| me             | string | 我 |
| lemei          | string | 微格 |
| needInputComments | string | 请输入备注内容 |
| needSelectRatings| string | 请选择满意度 |
| commitSuccessful| string | 提交成功 |
| newMsg        | string | 新消息 |
| plsCheck      | string | 请查看 |

###### common
| 属性名称 | 属性类型 | 备注 |
| :----:  | -----: | :---- |
| afkAlert| string | 发送akf消息的时候的语句配置 |
| queueWelcome| string | 显示队列时的欢迎语 |

###### page
| 属性名称 | 属性类型 | 备注 |
| :----:  | -----: | :---- |
| title| string | 浏览器标签位置显示的文字 |
| queueWelcome| string | 显示队列时的欢迎语 |
| send| string | 发送按钮 |
| enterSend| string | 选择使用 enter 发送 |
| ctrlEnterSend| string | 按Ctrl＋Enter键发送消息，Enter换行 |
| endChat| string | 结束服务按钮语句 |
| backChat| string | 返回到聊天界面 |
| wordsCountHint| string | 字数限制 |
| rating| string | 满意度 |
| pleaseRate| string | 满意度欢迎语 |
| submit| string | 提交语句 |
| sad| string | 不满意的时候提示语句 |
| happy| string | 满意的时候提示语句 |
| ratingFailed| string | 评论失败 |
| chattingOver| string | 聊天结束 |
| hotOPone| string | 热线电话 |
| maxWrite| string | 字数限制 |
| headTitle| string | 人工客服标题 |
| headTitle_robot| string | 智能客服标题 |
| workTime | string | 工作时间显示 |
| changeModule| string | 切换人工客服按钮 |
| chatTime_robot| string | 机器人聊天时间|
| robot_tip | string | 智能客服显示标题 |
| chatTime| string | 聊天时间 |
| waitingForAcceptInChatView| string | 排队时显示的内容 需要有{0} 作为显示人数的位置 |
| RobotWelcomeTip| string | 机器人状态欢迎语句 |
| leaveMsgTip| string | 留言地址 |
| mainTitle| string | 满意度标题 |
| navTitle| string | 没有超时的时候显示的内容 |
| timeoutTip| string | 超时的时候满意度显示的内容 |

###### mobile
| 属性名称 | 属性类型 | 备注 |
| :----:  | -----: | :---- |
| title| string | 在线客服显示标题 |
| submit| string | 显示队列时的欢迎语 |
| back| string | 返回聊天按钮 |
| endCustom| string | 结束服务时提示语句 |
| rateTitle| string | 提交满意度的时候显示的语句 |
| tips01| string | 满意的时候的提示语句 |
| tips02| string | 不满意的时候的提示语句 |
| waitingForAcceptInChatView| string | 排队时显示的内容 需要有{0} 作为显示人数的位置 |

### nav.json
| 属性名称 | 属性类型 | 备注 |
| :----:  | -----: | :---- |
| afkAlert| string | 发送akf消息的时候的语句配置 |
| queueWelcome| string | 显示队列时的欢迎语 |
***
```javascript
[{
	title : '最新公告1',
	type : 'horizontal',//horizontal 横向 ，vertical   竖向
	isShowImg :false,
	menus : [
		{
			imgUrl : 'img1.png',
			label : '单机绑定',
			url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101905'
		},
		{
			imgUrl : 'img2.png',
			label : '银子找回',
			url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101912'
		},
		{
			imgUrl : 'img6.png',
			label : '安全产品解绑',
			url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101911'
		},
		{
			imgUrl : 'img5.png',
			label : '找回登陆密码',
			url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101890'
		}
	]
	},
	{
		title : '最新公告2',
		type : 'horizontal',//horizontal 横向 ，vertical   竖向
		isShowImg :true,
		menus : [
			{
				imgUrl : 'img2.png',
				label : '银子找回',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101912'
			},
			{
				imgUrl : 'img1.png',
				label : '单机绑定',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101905'
			},
			{
				imgUrl : 'img6.png',
				label : '安全产品解绑',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101911'
			},
			{
				imgUrl : 'img5.png',
				label : '找回登陆密码',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101890'
			}
		]
	},
	{
		title : '最新公告3',
		type : 'horizontal',//horizontal 横向 ，vertical   竖向
		isShowImg :true,
		menus : [
			{
				imgUrl : 'img1.png',
				label : '单机绑定',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101905'
			},
			{
				imgUrl : 'img2.png',
				label : '银子找回',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101912'
			},
			{
				imgUrl : 'img6.png',
				label : '安全产品解绑',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101911'
			},
			{
				imgUrl : 'img5.png',
				label : '找回登陆密码',
				url : 'http://www.qbao.com/announcement/announce-detail.htm?id=101890'
			}
		]
	}]
```
