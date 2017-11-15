# 使用百度AI平台在线API服务
In this section, we will cover the AI platform of Baidu Cloud.

## 建立机器人视觉应用

使用百度AI平台的在线API之前，首先需要在 [百度云控制台](https://console.bce.baidu.com) 中建立机器人视觉的应用。

1. 请先注册账号并登录 [百度云控制台](https://console.bce.baidu.com)
2. 选择 **机器人视觉**服务，并创建机器人视觉服务应用
3. 查看所创建应用的 **API Key** 和 **Secret Key**，他们用途是获取百度AI平台在线API服务授权的accesss_token，在线授权相关疑问可以参考 [授权机制](http://ai.baidu.com/docs#/Auth/top)。

## 使用机器人视觉SDK调用百度AI平台在线API服务

百度机器人视觉SDK已经集成了百度AI平台的C++ SDK，其中包含了调用相关识别服务在线API的接口能力，您可以包含相关头文件并使用这些函数接口。

### 使用方法

1. 百度AI平台依赖库curl openssl jsoncpp(>1.6.2版本，0.x版本将不被支持)
2. 编译工程时添加 C++11 支持 (gcc/clang 添加编译参数 -std=c++11), 添加第三方库链接参数 lcurl, lcrypto, ljsoncpp。
3. 按需引入相应服务头文件，使用机器人视觉服务应用的 **API Key** 和 **Secret Key** 初始化相应服务的客户端类，使用客户端类调用具体接口

### 百度AI能力头文件列表

百度AI调用接口以.h文件形式集成于SDK中，实现源码也都包含在.h文件中，开发者只需要引入相应头文件即可使用这些服务提供的接口。

```
XP
└── util
    └── aip
        ├── base               
        │	├── base.h           // 请求客户端基类
        │	├── base64.h         // base64加密相关类
        │	├── http.h           // http请求封装类
        │	└── utils.h          // 工具类
        ├── ocr.h                // 文字识别
        ├── image_classify       // 图像识别
        ├── face.h               // 人脸识别
        └── speech.h             // 语音识别，语音合成

```

## 接口说明

包含在SDK中的百度AI平台在线API能力有文字识别，图像识别，人脸识别，语音识别以及语音识别。各个API的调用方式以及调用参数，返回详细数据请参考相应的百度AI平台API C++文档：

* [文字识别](http://ai.baidu.com/docs#/OCR-Cpp-SDK/17c3c59b)
* [图像识别](http://ai.baidu.com/docs#/ImageClassify-Cpp-SDK/f5435a45)
* [人脸识别](http://ai.baidu.com/docs#/Face-Cpp-SDK/aa1b93f4)
* [语音识别](http://ai.baidu.com/docs#/ASR-Online-Cpp-SDK/20cc11b8) [语音合成](http://ai.baidu.com/docs#/TTS-Online-Cpp-SDK/f0c4c1cd)
