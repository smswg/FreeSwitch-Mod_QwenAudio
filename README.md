# FreeSwitch Mod_QwenAudio 模块

**很多人都对FreeSWITCH和大模型对接比较感谢兴趣，这里提供阿里云QwenAudio mod模块直接对接阿里qwen-audio-3.0-realtime-plus识别模型，大家可以基于此模块实现全双工交互语音，流式TTS 延迟更低！**

mod_qwen_audio.so是模块主程序，该模块需要授权，授权价格3K，模块一次性永久授权，包售后，可开发票。如有其他定制化模块需求，请加微信或进入https://www.callwg.com/ 了解更多详情。



**如果您需要神经网络算法实现检测振铃音的无需ASR大模型，可以访问https://github.com/smswg/FreeSwitch-Mod_CheckPhone 来这个仓库看一下,或加客服了解。**

![](https://www.callwg.com/templets/callgw/images/ma.png)

## `Mod_QwenAudio模块介绍`

此模块由合肥市高新区新通信息科技工作室开发，基于FreeSwitch1.10.9版本开发,可支持最新版本的FreeSwitch，使用C++11原生编写。本模块基于阿里云对接实现实时全双工需求，经大量生产高并发测试非常稳定，特别适合并发高延迟低等场景,如果您是做外呼系统的相关科技公司可以直接采购本模块,节省大量的踩坑成本,还提供该模块技术售后,支持开发票。本公司有成熟的callwg语音呼叫系统，欢迎各位老板前来采购。


## `Mod_QwenAudio模块使用教程`
1.首先下载mod_qwen_audio.so文件到FreeSwitch运行目录,正常目录是/usr/local/freeswitch/mod/。

2.复制qwen_audio.xml文件到/usr/local/freeswitch/conf/autoload_configs/目录下，并修改相关参数。

3.修改/usr/local/freeswitch/conf/autoload_configs/modules.conf.xml 
```
增加一行<load module="mod_qwen_audio"/>,重启fs系统生效模块。
```

4.模块使用命令如下:

```
originate {origination_caller_id_name=955555,origination_caller_id_number=955555,absolute_codec_string=^^:PCMU:PCMA,send_silence_when_idle=1000,leg_timeout=30,ignore_early_media=true,origination_uuid=27e3f10f-f376-4883-9e06-fda26ec988f4}user/4001 'm:;:start_qwen_audio:voice=longanqian_v3.1||modalities=audio,text;park' inline
```

命令解释：使用955555号码呼叫分机4001并同时开启mod_qwen_audio模块,等4001分机接通后开始正式和大模型交互。

## `Mod_QwenAudio模块事件结果`

1.上面的命令执行成功以后，会不断地生成交互的结果，分别通过Http方式Post json到业务接口或Esl事件方式通知,Http方式和Esl二选一或同时都可以。

Esl事件如下：

​		user_transcript 被叫方说话事件

```
Event-Subclass: qwen_audio::user_transcript
Event-Name: CUSTOM
Unique-ID: 58a08a69-7858-407a-be69-679150d34193
FreeSWITCH-Hostname: MiWiFi-R3D-srv
FreeSWITCH-Switchname: MiWiFi-R3D-srv
FreeSWITCH-IPv4: 192.168.31.164
FreeSWITCH-IPv6: ::1
Event-Date-Local: 2017-12-10 11:30:32
Event-Date-GMT: Sun, 10 Dec 2017 03:30:32 GMT
Event-Date-Timestamp: 1512876632835590
Event-Calling-File: Mod_QwenAudio.cpp
Event-Calling-Function: OnResultDataRecved
Event-Calling-Line-Number: 55
Event-Sequence: 914
ASR-Response: {"你是谁？"}
Channel: sofia/external/linphone@192.168.31.210
```
​		asr_final 大模型返回的事件
```
Event-Subclass: qwen_audio::asr_final
Event-Name: CUSTOM
Unique-ID: 58a08a69-7858-407a-be69-679150d34193
FreeSWITCH-Hostname: MiWiFi-R3D-srv
FreeSWITCH-Switchname: MiWiFi-R3D-srv
FreeSWITCH-IPv4: 192.168.31.164
FreeSWITCH-IPv6: ::1
Event-Date-Local: 2017-12-10 11:30:32
Event-Date-GMT: Sun, 10 Dec 2017 03:30:32 GMT
Event-Date-Timestamp: 1512876632835590
Event-Calling-File: Mod_QwenAudio.cpp
Event-Calling-Function: OnResultDataRecved
Event-Calling-Line-Number: 55
Event-Sequence: 914
ASR-Response: {"大模型返回的文字内容"}
Channel: sofia/external/linphone@192.168.31.210
```

​	 Http接口 post方式 json数据格式：

​	

```
具体格式请联系客服了解详情！
```

​	
