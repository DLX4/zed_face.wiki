# zed_face项目简介
本课题的目标是构建一个完整的具有人脸识别功能的智能视频监控系统。系统在功能上分为前端，后端，终端三个部分。

![zed_face系统架构图](https://github.com/DLX4/zed_face/blob/master/Documentation/images/zed_face整体功能架构.PNG)


## 前端

前端部分从底往上分为三层。

![前端功能架构](https://github.com/DLX4/zed_face/blob/master/Documentation/images/zed_face前端功能架构.PNG)

前端各个部分涉及内容如下所示：

1. 硬件层：
ARM+FPGA 协同加速硬件系统构建

2. 系统层：
嵌入式Linux系统运行环境搭建
FPGA加速部件驱动

3. 应用层：
人脸检测，人脸预处理

前端部分核心内容涉及到在zedboard上对人脸检测功能的加速。

软件加速：

1. CPU线程级并行加速。

2. 肤色分割（椭圆模型）提取肤色区域。

3. 对检测图像进行放缩。

硬件加速：

将OpenCV人脸检测函数中的部分图像处理操作在FPGA中固化。

## 后端

后端人脸识别服务基于Shervin Emami的人脸识别开源项目，并新增了WEB部分的功能。

![后端功能架构](https://github.com/DLX4/zed_face/blob/master/Documentation/images/zed_face后端功能架构.PNG)

## 终端

视频传输部分基于开源项目Mjpeg-streamer。本课题将Mjpeg-streamer移植到zedboard开发板上，在原有的多客户端网络视频传输的基础上新增了DEBUG模式下的传输，用于人脸检测的调参和优化。

![终端视频传输](https://github.com/DLX4/zed_face/blob/master/Documentation/images/zed_face终端视频传输.PNG)