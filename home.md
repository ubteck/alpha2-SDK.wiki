#目录

* [1.概述](#1)
* [2.相关术语](#2)
* [3.集成说明](#3)
  * [3.1 Step 1导入SDK](#3.1)
* [1.语法示例](#5)

#1.概述
  本文档是开发优必选RobotApi应用程序的用户指南，定义了控制Alpha2 Robot 动作表执行，语音听写，语音合成，语义理解，语法识别功能相关接口的使用说明。
  
#2.相关术语
| 术语 | 解释 |
| -----|:----:|
| 动作表执行    | 执行Alpha2 动作文件    |
| 语音听写    | 将一段声音转换成文字内容    |
| 语音合成    | 将一段文字转换成声音    |
| 舵机控制    | 将一帧动作数据发送到机器人    |

#3.集成说明
#### Step 1导入SDK
  [1]在Eclipse中创建Android项目工程：<br>
  [2]将ubtechalpha2robot.jar拷贝到android项目工程的libs目录下。
#### Step3 配置AndroidManifest.xml
AndroidManifest.xml的<application>标签下加入 
<meta-data android:name="alpha2_appid" android:value="\0xxxxx"/> ,xxxxx是在开发者平台申请的appkey，:如下所示.  
<code><meta-data  
android:name="alpha2_appid"  
android:value="\071E2FEACF9EA7A84FF5C04F8D66E4ED3" />
</code>

#### Step2 创建API实例对像
  通过Alpha2RobotApi mRobot = new Alpha2RobotApi(this, "appkey",m)<br>

| 参数 | 解释 |
| -----|:----:|
| this    | Context 上下文环境    |
| appkey    | 应用的唯一标识，需要申请    |
| m    | ClientAuthorizeListener 权限监听    |
####Step3 销毁API实例对象
  在程序退出时，注意要释放API对象，避免造成资源泄露。
释放API对象可以通过mRobot.releaseApi()。释放

#功能使用
####3.1	语音听写功能和TTS功能。
语音功能初始化，初始化语音服务对象, mRobot.initSpeechApi(IClientListene，ISpeechInitInterface);

| 参数 | 说明 |
| -----|:----:|
| IClientListene    | Alpha2RobotClientListener客户端连接接口的实现，用于识别结果回调与TTS播放完成回调    |
| ISpeechInitInterface    | ISpeechInitInterface 初始化接口的实现，用于语音初始化完成回调    |
  
  当收到ISpeechInitInterface里的initOver()回调时，就可以用语音接口了。
####3.1.1启用语音识别
当收到ISpeechInitInterface里的initOver()回调时，直接调用  
mRobot.speech_startRecognized("");//开启识别  
就可以执行语音识别功能。需求注意的是：只需要调用一次这个接口，识别结果会通过IClientListene的public void onServerCallBack(String text)接口返回请问结果。    
停止语音识别，调用speech_stopRecognized()接口就可以了

####3.1.2播放TTS功能  
//使用默认发音人播放  
mRobot.speech_StartTTS("你好，我叫阿尔法，很高兴认识你。。。。");  
//指定发音人catherine 播放  
mRobot.speech_startTTS("你好，我叫阿尔法", "catherine");  
当TTS播报完成时会调用IClientListene的public void onServerPlayEnd(boolean isEnd)接口。    
停止TTS播报调用speech_StopTTS()  


####3.2 3.2	麦克风功能占用与释放  
[1]如果第三方应用需要麦克风进行录音功能操作，如汤姆猫应用是一直需要使用麦克风，第三方开发类似功能时候，需要让Robot让出麦克风资源。在第三方使用完麦克风后，让Robot重新占用麦克风。  
[2]可以紧接着上述语音功能初始化，在初始化完成后进行麦克风资源申请，  
ISpeechInitInterface :  
public void initOver(){  
  //语音服务对象初始化完成，申请麦克风  
  mRobot.speech_SetMIC(true);  
  }  
  在退出时候释放麦克风资源mRobot.speech_SetMIC(false);  
  
####3.3	执行动作表功能
[1]初始化动作表服务对象
mRobot.initActionApi(AlphaActionClientListener);  
[2]执行动作mRobot.action_PlayActionName("自我介绍");  
[3]停止动作表mRobot.action_StopAction();  
当动作表执行结束时会调用AlphaActionClientListener接口的void onActionStop(String strActionFileName);  

####3.4 舵机控制
当需要控制舵机时，可以通过以下步骤实现：  
1. 调用mRobot.initChestSeiralApi();执行初始化相应服务  
2. 如果需要一次控制全部舵机角度，可以通过以下方式实现：  
API_EEROR_CODE chest_SendFreeAngle(int[] data, short time);  
data的下标表示舵机编号，数值则表示角度  
time表示持续时间，n*20ms。  
一次发送一个舵机数据：
public API_EEROR_CODE chest_SendOneFreeAngle(byte id, int angle, short time)；
id表示舵机编号，angle表示角度值，time表示时间  
注：  
角度为250可以让对应的编号的舵机不运动。  
详细数值查看Alpha2各关节转角范围.xlsx  

####3.5 LED灯控制
LED灯包括：眼睛灯和耳朵灯。可以按照如下步骤实现：  
1. 调用initHeaderSerialApi()；执行初始化灯控制服务  
2. 控制耳朵灯：  
    耳朵灯开始闪烁  
    API_EEROR_CODE header_startEarLED(short upTime, short downTime, short runTime);  
    /**
	 * @param upTime
	 *            一个周期内灯亮的时间，单位为ms
	 * @param downTime
	 *            一个周期内灯灭时间，单位为ms
	 * @param runTime
	 *            灯亮+灯灭的总时间(可多个周期)，单位为ms
	 	*/  
        
        
   耳朵灯停止闪烁  
   API_EEROR_CODE header_stopEarLED();  
   
  控制眼睛灯：    
  眼睛灯开始闪烁  
  API_EEROR_CODE header_startEyeLED(int colorType, short upTime,
				short downTime, short runTime);  
  /**
	 * @param colorType
	 *            1 R, 2 G, 3 B,4 RG,5 RB,6 GB,7 RGB
	 * @param upTime
	 *            灯亮的时间
	 * @param downTime
	 *            灯灭时间
	 * @param runTime
	 *            灯亮+灯灭的时间
	 */

眼睛灯停止闪烁  
API_EEROR_CODE header_stopEyeLED(); 

####3.6	事件控制
####3.6.1	读取按钮事件信息  
String readButtonEvent(String code);

####3.6.2	发送按钮事件到配置服务端
boolean sendButtonEvent2Server(Intent intent, String packageName, String code);

####3.6.3	解析服务端发送的事件，返回事件的index
String parseClickEvent(Intent intent, String packageName);

####3.6.4	读取配置文件
String[] readConfig(String code);

####3.6.5	写入配置信息
writeConfig(Intent intent);

####3.6.6	将配置信息发送到服务器
boolean sendConfig2Server(Intent intent, String packageName, String code);  

####3.7	获取机器人唯一识别码
发送获取UUID的请求  
mRobot.requestRobotUUID();
  
监听UUID广播
filter.addAction(DeveloperAppStaticValue.APP_ROBOT_UUID_INFO);
  
  if(DeveloperAppStaticValue.APP_ROBOT_UUID_INFO.equals(aciton)) {  
   String uuid = intent.getStringExtra("robot_uuid");  
}

#第三方开发入口
[1]第三方应用开发必须依赖于我们的Robot才可以启动，所以启动是一个很重要的入			口，必须符合优必选第三方管理规范。  
[2]第三方应用，必须注册一个广播，用于监听action为 "com.ubtechinc.closeapp"的广播事件;	在监听到广播事件时候，释放所有资源，假如申请占用了麦克风，则必须先释放麦克风资源mRobot.speech_SetMIC(false)，然后执行mRobot.releaseApi()。







