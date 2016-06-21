#目录

* [1.概述](#1)
* [2.相关术语](#2)
* [3.集成说明](#3)
* [3.1 Step 1导入SDK](#3.1)

* [1.语法示例](#1) 
* [1.1图片](#1.1)
* [1.2换行](#1.2) 
* [1.3强调](#1.3)

<h2 id="1">1.概述</h2>
  本文档是开发优必选RobotApi应用程序的用户指南，定义了控制Alpha2 Robot 动作表执行，语音听写，语音合成，语义理解，语法识别功能相关接口的使用说明。
  
<h2 id="2">2.相关术语</h2>
| 术语 | 解释 |
| -----|:----:|
| 动作表执行    | 执行Alpha2 动作文件    |
| 语音听写    | 将一段声音转换成文字内容    |
| 语音合成    | 将一段文字转换成声音    |
| 舵机控制    | 将一帧动作数据发送到机器人    |

<h2 id="3">3.集成说明</h2>
#### Step 1导入SDK
  [1]在Eclipse中创建Android项目工程：<br>
  [2]将ubtechalpha2robot.jar拷贝到android项目工程的libs目录下。
#### Step2 创建API实例对像
  通过Alpha2RobotApi mRobot = new Alpha2RobotApi(this, "appkey",m)<br>

| 参数 | 解释 |
| -----|:----:|
| this    | Context 上下文环境    |
| appkey    | 应用的唯一标识，需要申请    |
| m    | ClientAuthorizeListener 权限监听    |
####2.3	Step3 销毁API实例对象
  在程序退出时，注意要释放API对象，避免造成资源泄露。
释放API对象可以通过mRobot.releaseApi()。释放

