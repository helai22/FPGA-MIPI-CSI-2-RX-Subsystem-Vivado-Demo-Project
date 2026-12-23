![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA解码MIPI视频，基于MIPI CSI-2 RX Subsystem架构实现，提供13套工程源码和技术支持</span>
===========================

# 1、创作背景
FPGA实现MIPI视频解码现状：

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；CSI-2属于协议层，依托代码，灵活性很高，方案很多；所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

本设计使用权电阻网络实现D-PHY功能；

D-PHY过后是协议层的CSI-2 RX解码，目前各大FPGA厂商几乎都有自己的IP核，当然，用户也可以自己用RTL实现CSI-2 RX解码；

本设计直接使用Xilinx官方的MIPI CSI-2 RX Subsystem IP核实现解码。

## 工程概述
本设计基于Xilinx系列FPGA的开发板采集OV5640摄像头MIPI视频并转换为HDMI或者DP输出显示；

本设计所包含的Xilinx系列FPGA型号很丰富，从低端的Artix7到中端的Kintex7、Zynq7000，再到高端的UltraScale、UltraScale+等系列全都包含，D-PHY方案也从简单的全电阻网络方案到UltraScale自带的硬核D-PHY全包括；

本设计提供完整的、上板验证过的vivado工程源文件，并提供配套的PDF版本的原理图，您可直接进行项目移植，适用于在校学生、研究生项目开发，或者在职工程师做项目开发，加速您的项目开发进度，缩短您的项目开发进度，可应用于医疗、军工等行业的数字成像和图像传输领域；

FPGA采集OV5640摄像头的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；

调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，将MIPI视频解码后以AXIS视频流格式输出；

再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 

再调用Xilinx的Gammer LUT IP实现伽马校正功能；

再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；

再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；

最后用自定义的HDMI发送IP将视频输出显示器显示；

整个工程调用MicroBlaze/Zynq软核做IP的配置，配置代码在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

针对目前市面上主流的FPGA，本Xilinx系列FPGA解码OV5640-MIPI视频方案一共移植了13套工程源码，详情如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/370eb8363c9eab6491c22fb1f005e943.png)

现对上述13套工程源码做如下解释，方便读者理解：

工程源码1

本设计基于Xilinx的 Artix7-35T低端FPGA开发板采集OV5640摄像头的2Line MIPI视频，本方案最大的价值就是在低端的、资源紧凑型的、项目 预算不高等条件下选用的Xilinx Artix7-35T FPGA上实现了MIPI视频解码，解决了行业目前在该领域的空白；
OV5640摄像头配置为MIPI模式，RAW10数据格式，MIPI引脚经过权电阻分离出LP电路后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D_PHY+CSI_RX2功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；此时的视频是原始的RAW10数据，输出路径有两种，一种是经DDR缓存后依然以RAW10数据输出HDMI显示器，只不过图像为黑白色；另一种是DDR缓存后再经过Bayer转RGB和伽马校正（isp处理）后以RGB888数据输出HDMI显示器，区别是图像为彩色的；两种路径通过isp模块的parameter参数设置；默认使用isp处理；

工程源码2

本设计基于Xilinx的 Artix7-100T低端FPGA开发板，采集OV5640摄像头的2Line MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的CSI功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用MicroBlaze软核做IP的配置，相当于Zynq的作用，MicroBlaze的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码3

本设计基于Xilinx的 Kintex7中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用MicroBlaze软核做IP的配置，相当于Zynq的作用，MicroBlaze的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码4

本设计基于Xilinx的 Zynq7020中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码5

本设计基于Xilinx的 Zynq7030中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码6

本设计基于Xilinx的 Zynq7035中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码7

本设计基于Xilinx的 Zynq7045中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码8

本设计基于Xilinx的 Zynq7100中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用自定义的HDMI发送IP将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码9

本设计基于Xilinx的 Zynq-UltraScale-xczu2cg中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用板载DP接口将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码10

本设计基于Xilinx的 Zynq-UltraScale-xczu3eg中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用板载DP接口将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码11

本设计基于Xilinx的 Zynq-UltraScale-xczu7ev中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用板载DP接口将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码12

本设计基于Xilinx的 Zynq-UltraScale-xczu7ev中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用板载DP接口将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

工程源码13

本设计基于Xilinx的 Zynq-UltraScale-xczu9eg中端FPGA开发板，采集OV5640摄像头 的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 再调用Xilinx的Gammer LUT IP实现伽马校正功能；再调用Xilinx的VDMA IP实现图像三帧缓存功能，VDMA调用两个，一个用于视频写入DDR3，另一个用于视频读出DDR3，这样分开读写的目的在于使用AXI的带宽；再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；最后用板载DP接口将视频输出显示器显示；整个工程调用Zynq软核做IP的配置，Zynq的配置在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

## 免责声明
本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；
部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；
基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐
## 我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目
其实一直有朋友反馈，说我的博客文章太多了，看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。以下是博客地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/article/details/136248861)
## 我这里已有的 MIPI 编解码方案
我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，还有国产FPGA的MIPI解码方案，基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下：

[点击直接前往专栏](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

# 3、详细设计方案
## 设计原理框图
设计原理框图如下：

Artix7系列FPGA设计原理框图如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/e7e6d1f4c881f97b6bc017268a17b8c5.png)

Kintex7系列FPGA设计原理框图如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/fa1c47e27462fd3c5d2a7a41e5814c62.png)

Zynq7000系列FPGA设计原理框图如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/998ef0e9817457f7847c2be08efb6d58.png)

UltraScale系列FPGA设计原理框图如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1b7027256a30d919e9ab60a823c2bb4c.png)

## OV5640及其配置
输入视频采用廉价的OV5640摄像头模组，配置为MIPI模式，2 Line，数据格式为RAW10，线速率为1000Mbps，视频分辨率为1280*720，一个时钟一个像素，OV5640需要SCCB总线配置才能运行，该总线等价于I2C总线，本设计采用纯verilog实现的i2c控制器配置OV5640，代码位置如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/e8d4baad8e8df5810000b321e8fc829e.png)

## MIPI-DPHY硬件权电阻方案
使用Xilinx官方推荐的权电阻硬件方案将输入的差分MIPI对恢复HS和PL，原理图部分截图如下：
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

注意：权电阻方案只在低速率的MIPI模式下可用，高速率的MIPI请用专用芯片实现，比如MC20001，MC系列这种方案可以支持到2Gbps/Lane速率以上，只要FPGA的IO速率够用；

## MIPI CSI-2 RX Subsystem
调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI的D-PHY功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；该IP不需要额外的SDK软件配置，调用和配置如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/57ad6a4762c70e8d6828f5db05a6ff40.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/072e6bcf1f431e603bd88b8ae0db186f.png)

## Sensor Demosaic图像格式转换
调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能，该IP通过Vitis的C代码软件配置，Sensor Demosaic调用和C代码软件配置代码截图如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/e08749da1ca889d89943266c4cc14c6f.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/6c3f42b2a339f7ec87e62bb08859e710.png)

## Gammer LUT伽马校正
调用Xilinx的Gammer LUT IP实现伽马校正功能，该IP通过Vitis的C代码软件配置，Gammer LUT调用和C代码软件配置代码截图如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1f1bfd5dc6527cd78e3f32a78a9d39de.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b5223fe09d7a26b6af555a4c8b4d0c1e.png)

## VDMA图像缓存
调用Xilinx的VDMA IP实现图像三帧缓存功能，该IP通过Vitis的C代码软件配置；VDMA调用和C代码软件配置代码截图如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)

## AXI4-Stream toVideo Out
再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；Video Timing Controller配置为1280*720@60Hz，这两个IP不需要软件配置；Video Timing Controller和AXI4-Stream toVideo Out调用截图如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1e613740c6922c5ab622949c33a9a23d.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a221174f95b65ae6b8408d0231557799.png)

## HDMI输出
最后用纯verilog实现的HDMI发送模块将视频输出显示器显示，该IP最大输出分辨率只支持1920*1080@60Hz；IP调用截图如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/5360f52293e5197590656ec969a9274b.png)

## 工程源码架构
该工程由vivado Block Design设计和SDK软件设计构成；
vivado Block Design设计主要是MIPI解码、ISP处理、图像缓存、图像输出等逻辑部分设计；
SDK软件设计主要是对Block Design设计中使用到的各种IP进行初始化和配置；
vivado Block Design设计架构如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/5dfd668f7e08a597785f6fbf15acf805.png)
综合后的工程代码架构如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/d0c2731f8cffdbb85ca019dc71843b99.png)

Vitis SDK C语言软件是为了配置FPGA调用的IP，用VItis打开即可查看，代码内容如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a82106c31f0b8740f380a3e5f1493254.png)

由于工程中用到了HLS生成的IP，Sensor Demosaic和Gammer LUT，可能会出现综合编译失败，或者警告后在Vitis SDK里找不到设备ID等情况，此时需要更改电脑系统时间或者打上官方补丁解决这件事情，具体方法参考这位大佬博文：

[直接点击前往](https://blog.csdn.net/qq_45862617/article/details/122854613?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169988671016800215086158%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169988671016800215086158&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-122854613-null-null.142%5Ev96%5Epc_search_result_base9&utm_term=hls%E7%BB%BC%E5%90%88%E5%A4%B1%E8%B4%A5&spm=1018.2226.3001.4187)

## 工程源码架构
工程源码架构如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/208dabe7cdcf7eacea9cb57adf9b9baa.png)

# 5、vivado工程1介绍-Artix7-35T
开发板FPGA型号：Xilinx--Artix7--xc7a35tfgg484-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/3586eb5dbf01d213189f2a54aa0bcb80.png)

可以看到，在资源相当紧张的Artix7-35T低端FPGA上，本方案消耗的逻辑资源是很少的，还剩余了大量资源可供用户其他使用，足以证明本方案的先进性；

# 6、vivado工程2介绍-Artix7-100T
开发板FPGA型号：Xilinx--Artix7--xc7a100tfgg484-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/592b9943ae1affb780363941911f048e.png)

# 7、vivado工程3介绍-Kintex7
开发板FPGA型号：Xilinx--Kintex7--xc7k325tffg900-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1648e32f83badbd21ee28fcff8d084cf.png)

# 8、vivado工程4介绍-Zynq7020
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/05f1726805574e4573ca6c543cbb68b4.png)

# 9、vivado工程5介绍-Zynq7030
开发板FPGA型号：Xilinx--Zynq7030--xc7z030ffg676-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/6d3c005411b6e039d6ea1ed82792ef4d.png)

# 10、vivado工程6介绍-Zynq7035
开发板FPGA型号：Xilinx--Zynq7035--xc7z035ffg676-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/9525d159790a974bf2a69ef19e22f5f5.png)

# 11、vivado工程7介绍-Zynq7045
开发板FPGA型号：Xilinx--Zynq7045--xc7z045ffg900-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/4ab43887a3be6ea3e7365af5a4eb2896.png)

# 12、vivado工程8介绍-Zynq7100
开发板FPGA型号：Xilinx--Zynq7100--xc7z100ffg900-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/c865d49e7133f696f0502ec713119be1.png)

# 13、vivado工程9介绍-ZU2CG
开发板FPGA型号：Xilinx--Zynq--UltraScale--xczu2cg-sfvc784-1-e；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core，FPGA自带的硬核IP；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a06dda4c2dfb9624f4af0e56631802a3.png)

# 14、vivado工程10介绍-ZU3EG
开发板FPGA型号：Xilinx--Zynq--UltraScale--xczu3eg-sfvc784-2-i；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core，FPGA自带的硬核IP；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/7275f4b1c5430babb01c228546cda0d9.png)

# 15、vivado工程11介绍-ZU4EV
开发板FPGA型号：Xilinx--Zynq--UltraScale--xczu4ev-sfvc784-2-i；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core，FPGA自带的硬核IP；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/27f2bd40190f0e366d53713c016a16a6.png)

# 16、vivado工程12介绍-ZU7EV
开发板FPGA型号：Xilinx--Zynq--UltraScale--xczu7ev-ffvc1156-2-i；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core，FPGA自带的硬核IP；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/8406635508a0d8124b4f1e884ceeee9b.png)

# 17、vivado工程13介绍-ZU9EG
开发板FPGA型号：Xilinx--Zynq--UltraScale--xczu9eg-ffvb1156-2-i；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1280x720@60Hz；

MIPI-D-PHY方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core，FPGA自带的硬核IP；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理；

应用：Xilinx系列FPGA解码MIPI视频；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/f29c234019d58804b256e26994373728.png)

# 18、工程移植说明
## vivado版本不一致处理
1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；
2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件-->另存为；但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3：如果你的vivado版本高于本工程vivado版本，解决如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

打开工程后会发现IP都被锁住了，如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

此时需要升级IP，操作如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)
## FPGA型号不一致处理
如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；
## 其他注意事项
1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 19、上板调试验证
## 准备工作
需要准备的器材如下：

FPGA开发板，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

MIPI-OV5640摄像头，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

HDMI显示器；

MIPI-OV5640摄像头与开发板连接如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

然后上电并下载bit测试；

## 上板调试-视频演示
视频如下：

[点击前往观看](https://live.csdn.net/v/embed/388819)

# 20、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

网盘资料如下：

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/9616bb99bfdb1bed50af99cd9b052a0c.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=705256298361)

# 相关链接
本博主所有FPGA工程源码总目录-方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

本博主阿里巴巴旗下淘宝主页：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

<span id="en">FPGA MIPI Video Decoding: OV5640 to HDMI/DisplayPort on Xilinx FPGAs</span>
===========================

# 1. Background
Current state of MIPI video decoding on FPGAs:

MIPI video decoding is split into two parts: 

D-PHY and CSI-2. D-PHY is the physical layer, which depends on hardware and therefore offers limited flexibility and few implementation options; 

CSI-2 is the protocol layer, implemented in logic, which offers high flexibility and many possible architectures. Once the D-PHY is in place, MIPI CSI-2 decoding becomes highly flexible.

The first D-PHY option uses resources inside the FPGA. There is now a wide choice of FPGAs with a hardened MIPI D-PHY, including domestic devices from Gowin, Anlogic and Efinix; at Xilinx, only the high-end UltraScale families offer it. This option is simple to design but has a higher hardware cost.

The second option uses a dedicated D-PHY device such as the MC20901. It is likewise simple to design but carries a higher hardware cost.

The third option implements the D-PHY with a passive resistor network. Recommended by Xilinx as a simple, low-speed D-PHY solution, it is typically used for test and evaluation. Its advantages are a simple circuit and low hardware cost; its limitations are moderate performance and unsuitability for high-end applications.

This design uses the resistor network to implement the D-PHY function.

Beyond the D-PHY comes CSI-2 RX decoding at the protocol layer. Nearly every major FPGA vendor now offers its own IP core, although users may of course implement a CSI-2 RX decoder in RTL themselves.

This design uses the official Xilinx MIPI CSI-2 RX Subsystem IP core for decoding.


## Project Overview
This design captures MIPI video from an OV5640 camera on Xilinx FPGA development boards and converts it to HDMI or DisplayPort output for display.

A wide range of Xilinx FPGA families is covered, from the low-end Artix-7 through the mid-range Kintex-7 and Zynq-7000 to the high-end UltraScale and UltraScale+ families. The D-PHY options covered range from the simple all-resistor-network solution to the hard D-PHY integrated in UltraScale devices.

Complete, board-validated Vivado project sources are provided together with the schematics in PDF format, so the design can be ported directly. It is intended for undergraduate and postgraduate project work as well as for practicing engineers, accelerating development and shortening time-to-market. Target applications include digital imaging and image transmission in the medical and defense industries.

The FPGA captures 2-lane MIPI video from the OV5640, which is configured for MIPI mode. The camera pins pass through the resistor network and then connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA.

The Xilinx MIPI CSI-2 RX Subsystem IP is instantiated to decode the MIPI video and output it as an AXI4-Stream (AXIS) video stream.

The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion.

The Xilinx Gamma LUT IP performs gamma correction.

The Xilinx VDMA IP implements triple-frame buffering. Two VDMA instances are used, one writing video to DDR3 and one reading video back from DDR3; separating the read and write paths maximizes AXI bandwidth utilization.

The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing.

Finally, a custom HDMI TX IP drives the video to a monitor.

A MicroBlaze soft processor or the Zynq processing system (PS) configures the IP cores. The configuration code runs as C software in Vitis SDK, so the complete design comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.

For the mainstream FPGAs available today, this OV5640-MIPI video decoding solution for Xilinx FPGAs has been ported into 13 complete project source releases, as listed below:

![](./figures/img01_EN_Project_Source_List.png) 

The 13 project releases are explained below for clarity:


Project 1


This design is based on the Xilinx Artix7-35T low-end FPGA development board and captures 2-lane MIPI video from an OV5640 camera. Its main value lies in implementing MIPI video decoding on a low-end, resource-constrained Artix7-35T FPGA chosen for a tight project budget, filling a gap in this segment of the industry.

The OV5640 is configured for MIPI mode with RAW10 data format. The MIPI pins pass through the resistor network that separates the LP signals, then connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge, implements the D-PHY + CSI-2 RX function and outputs the decoded video as an AXI4-Stream (AXIS) video stream. At this point the video is still raw RAW10 data, and two output paths are available: after DDR buffering it can be sent to the HDMI monitor as RAW10, in which case the image is monochrome; or, after DDR buffering, it can pass through Bayer-to-RGB conversion and gamma correction (the ISP pipeline) and reach the HDMI monitor as RGB888, producing a color image. The two paths are selected by a parameter on the ISP module; the ISP path is used by default.


Project 2


This design is based on the Xilinx Artix7-100T low-end FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, performs the CSI-2 receive function, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. A MicroBlaze soft processor configures the IP cores, serving the same role as the Zynq PS; the MicroBlaze configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 3


This design is based on the Xilinx Kintex7 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. A MicroBlaze soft processor configures the IP cores, serving the same role as the Zynq PS; the MicroBlaze configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 4


This design is based on the Xilinx Zynq7020 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 5


This design is based on the Xilinx Zynq7030 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 6


This design is based on the Xilinx Zynq7035 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 7


This design is based on the Xilinx Zynq7045 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 8


This design is based on the Xilinx Zynq7100 mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, a custom HDMI TX IP drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 9


This design is based on the Xilinx Zynq UltraScale xczu2cg mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, the on-board DisplayPort interface drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 10


This design is based on the Xilinx Zynq UltraScale xczu3eg mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, the on-board DisplayPort interface drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 11


This design is based on the Xilinx Zynq UltraScale xczu7ev mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, the on-board DisplayPort interface drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 12


This design is based on the Xilinx Zynq UltraScale xczu7ev mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, the on-board DisplayPort interface drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


Project 13


This design is based on the Xilinx Zynq UltraScale xczu9eg mid-range FPGA development board and captures 2-lane MIPI video from an OV5640 camera. The OV5640 is configured for MIPI mode; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA. The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion. The Xilinx Gamma LUT IP performs gamma correction. The Xilinx VDMA IP implements triple-frame buffering; two VDMA instances are used, one writing video to DDR3 and one reading it back, so that separating the read and write paths maximizes AXI bandwidth utilization. The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the AXI4-Stream video stream to VGA timing. Finally, the on-board DisplayPort interface drives the video to a monitor. The Zynq processing system (PS) configures the IP cores; the configuration code runs as C software in Vitis SDK. The complete design therefore comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise.


## Disclaimer
This project and its source code consist partly of my own work and partly of material obtained from public sources (including CSDN, the Xilinx and Altera websites, and other open/free channels). If any original author considers this inappropriate, please contact me privately so that I can correct it.
Some module sources are reproduced from the above sources and remain the property of their original authors; please contact me for removal in the event of infringement.
Accordingly, this project and its source code are provided for the personal study and research of readers only. Any legal issues arising from commercial use by readers are the sole responsibility of the user and are unrelated to this blog or its author. Please use with care.


# 2. Related Solutions
## Master Index of All My FPGA Project Sources ---- Find the Project You Want Quickly
Readers have often told me that my blog has so many posts that it is hard to locate a specific project quickly. This post is therefore pinned as a master index listing all projects I currently offer, with a link to each article; it is updated continuously. Blog address:

[Go to the post](https://blog.csdn.net/qq_41667729/article/details/136248861)


## MIPI Encode/Decode Solutions Available Here
I offer a broad set of FPGA-based MIPI encode/decode solutions, mainly MIPI decoding: pure-VHDL MIPI decoding as well as decoding using official Xilinx IPs; 2-lane and 4-lane MIPI decoding; resolutions from 4K down to 720P; MIPI decoding on Xilinx, Altera and Lattice FPGAs, plus solutions on domestic FPGAs. I have created a dedicated column for MIPI encoding/decoding and collected all related posts there. Readers with project requirements or an interest in FPGA-based MIPI encoding/decoding are welcome to visit the column:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)


# 3. Detailed Design
## Design Block Diagram
The design block diagram is shown below.

Artix-7 family FPGA design block diagram:

![](./figures/img02_EN_Artix7_Block_Diagram.png) 

Kintex-7、Zynq-7000、UltraScale family FPGA design block diagram:

![](./figures/img03_EN_Kintex7_Block_Diagram.png) 

## OV5640 and Its Configuration
The input video comes from a low-cost OV5640 camera module configured for MIPI mode, 2 lanes, RAW10 data format, a lane rate of 1000 Mbps, a resolution of 1280x720, and one pixel per clock cycle. The OV5640 requires configuration over the SCCB (Serial Camera Control Bus), which is I2C-compatible. This design configures the OV5640 with a pure-Verilog I2C controller; the source location is shown below:
![Location of the Verilog I2C controller source](https://i-blog.csdnimg.cn/blog_migrate/e8d4baad8e8df5810000b321e8fc829e.png)


## MIPI D-PHY Hardware Resistor-Network Solution
The Xilinx-recommended passive resistor-network hardware solution recovers the HS (High-Speed) and LP (Low-Power) signals from the incoming differential MIPI pairs. A partial schematic excerpt is shown below:
![Schematic excerpt of the resistor-network D-PHY solution](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

Note: the resistor-network solution is usable only in low-speed MIPI modes. For high-speed MIPI, use a dedicated device such as the MC20001; the MC series supports lane rates above 2 Gbps/lane, provided the FPGA I/Os can sustain the required rate.


## MIPI CSI-2 RX Subsystem
The Xilinx MIPI CSI-2 RX Subsystem IP, provided free of charge by Xilinx, is instantiated for the D-PHY/CSI-2 receive chain, outputting the decoded MIPI video as an AXI4-Stream (AXIS) video stream. This IP requires no additional SDK software configuration. Its instantiation and configuration are shown below:

![MIPI CSI-2 RX Subsystem IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/57ad6a4762c70e8d6828f5db05a6ff40.png)
![MIPI CSI-2 RX Subsystem IP configuration](https://i-blog.csdnimg.cn/blog_migrate/072e6bcf1f431e603bd88b8ae0db186f.png)


## Sensor Demosaic (Image Format Conversion)
The Xilinx Sensor Demosaic IP performs Bayer/RAW-to-RGB conversion and is configured by C code running in Vitis. The IP instantiation and the C configuration code are shown below:

![Sensor Demosaic IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/e08749da1ca889d89943266c4cc14c6f.png)
![Sensor Demosaic C configuration code](https://i-blog.csdnimg.cn/blog_migrate/6c3f42b2a339f7ec87e62bb08859e710.png)


## Gamma LUT (Gamma Correction)
The Xilinx Gamma LUT IP performs gamma correction and is configured by C code running in Vitis. The IP instantiation and the C configuration code are shown below:

![Gamma LUT IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/1f1bfd5dc6527cd78e3f32a78a9d39de.png)
![Gamma LUT C configuration code](https://i-blog.csdnimg.cn/blog_migrate/b5223fe09d7a26b6af555a4c8b4d0c1e.png)


## VDMA Frame Buffering
The Xilinx VDMA IP implements triple-frame buffering and is configured by C code running in Vitis. The VDMA instantiation and C configuration code are shown below:

![VDMA instantiation and C configuration code](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)


## AXI4-Stream to Video Out
The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs convert the video stream from AXI4-Stream to VGA timing. The Video Timing Controller is configured for 1280x720@60Hz; neither IP requires software configuration. Their instantiation is shown below:

![Video Timing Controller configuration](https://i-blog.csdnimg.cn/blog_migrate/1e613740c6922c5ab622949c33a9a23d.png)
![AXI4-Stream to Video Out instantiation](https://i-blog.csdnimg.cn/blog_migrate/a221174f95b65ae6b8408d0231557799.png)


## HDMI Output
Finally, a pure-Verilog HDMI TX module drives the video to a monitor. The maximum output resolution of this IP is 1920x1080@60Hz. Its instantiation is shown below:

![HDMI TX IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/5360f52293e5197590656ec969a9274b.png)


## Project Source Architecture
The project consists of a Vivado block design and SDK software.
The Vivado block design covers MIPI decoding, ISP processing, frame buffering and video output logic.
The SDK software initializes and configures the IP cores used in the block design.
The Vivado block design is shown below:

![Vivado block design](https://i-blog.csdnimg.cn/blog_migrate/5dfd668f7e08a597785f6fbf15acf805.png)

The post-synthesis project hierarchy is shown below:

![Post-synthesis project hierarchy](https://i-blog.csdnimg.cn/blog_migrate/d0c2731f8cffdbb85ca019dc71843b99.png)

The Vitis SDK C software configures the IP cores instantiated in the FPGA; open it in Vitis to inspect the source, shown below:

![Vitis SDK C software source](https://i-blog.csdnimg.cn/blog_migrate/a82106c31f0b8740f380a3e5f1493254.png)

Because the design uses HLS-generated IP cores (Sensor Demosaic and Gamma LUT), synthesis may fail, or a device ID may not be found in Vitis SDK after warnings. In that case, change the PC system date/time or apply the official patch. See this post for the detailed procedure:

[Go to the post](https://blog.csdn.net/qq_45862617/article/details/122854613?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169988671016800215086158%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169988671016800215086158&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-122854613-null-null.142%5Ev96%5Epc_search_result_base9&utm_term=hls%E7%BB%BC%E5%90%88%E5%A4%B1%E8%B4%A5&spm=1018.2226.3001.4187)


## Project Source Architecture
The project source hierarchy is shown below:

![Project source hierarchy](https://i-blog.csdnimg.cn/blog_migrate/208dabe7cdcf7eacea9cb57adf9b9baa.png)


# 5. Vivado Project 1 – Artix7-35T
FPGA part on the development board: Xilinx--Artix7--xc7a35tfgg484-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Artix7-35T resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/3586eb5dbf01d213189f2a54aa0bcb80.png)


As can be seen, on the resource-constrained low-end Artix7-35T this solution consumes very little logic, leaving ample resources for the user's own logic, which demonstrates the efficiency of the design.


# 6. Vivado Project 2 – Artix7-100T
FPGA part on the development board: Xilinx--Artix7--xc7a100tfgg484-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Artix7-100T resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/592b9943ae1affb780363941911f048e.png)


# 7. Vivado Project 3 – Kintex7
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Kintex7 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/1648e32f83badbd21ee28fcff8d084cf.png)


# 8. Vivado Project 4 – Zynq7020
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Zynq7020 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/05f1726805574e4573ca6c543cbb68b4.png)


# 9. Vivado Project 5 – Zynq7030
FPGA part on the development board: Xilinx--Zynq7030--xc7z030ffg676-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Zynq7030 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/6d3c005411b6e039d6ea1ed82792ef4d.png)


# 10. Vivado Project 6 – Zynq7035
FPGA part on the development board: Xilinx--Zynq7035--xc7z035ffg676-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Zynq7035 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/9525d159790a974bf2a69ef19e22f5f5.png)


# 11. Vivado Project 7 – Zynq7045
FPGA part on the development board: Xilinx--Zynq7045--xc7z045ffg900-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Zynq7045 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/4ab43887a3be6ea3e7365af5a4eb2896.png)


# 12. Vivado Project 8 – Zynq7100
FPGA part on the development board: Xilinx--Zynq7100--xc7z100ffg900-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![Zynq7100 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/c865d49e7133f696f0502ec713119be1.png)


# 13. Vivado Project 9 – ZU2CG
FPGA part on the development board: Xilinx--Zynq--UltraScale--xczu2cg-sfvc784-1-e;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core, using the hard IP integrated in the FPGA;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![ZU2CG resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/a06dda4c2dfb9624f4af0e56631802a3.png)


# 14. Vivado Project 10 – ZU3EG
FPGA part on the development board: Xilinx--Zynq--UltraScale--xczu3eg-sfvc784-2-i;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core, using the hard IP integrated in the FPGA;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![ZU3EG resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/7275f4b1c5430babb01c228546cda0d9.png)


# 15. Vivado Project 11 – ZU4EV
FPGA part on the development board: Xilinx--Zynq--UltraScale--xczu4ev-sfvc784-2-i;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core, using the hard IP integrated in the FPGA;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![ZU4EV resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/27f2bd40190f0e366d53713c016a16a6.png)


# 16. Vivado Project 12 – ZU7EV
FPGA part on the development board: Xilinx--Zynq--UltraScale--xczu7ev-ffvc1156-2-i;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core, using the hard IP integrated in the FPGA;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![ZU7EV resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/8406635508a0d8124b4f1e884ceeee9b.png)


# 17. Vivado Project 13 – ZU9EG
FPGA part on the development board: Xilinx--Zynq--UltraScale--xczu9eg-ffvb1156-2-i;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1280x720@60Hz;

MIPI D-PHY solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core, using the hard IP integrated in the FPGA;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction;

Application: MIPI video decoding on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption:

![ZU9EG resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/f29c234019d58804b256e26994373728.png)


# 18. Project Porting Notes
## Handling Vivado Version Mismatches
1: If your Vivado version matches the version used for this project, simply open the project;
2: If your Vivado version is older, open the project and choose File -> Save As. This is not entirely reliable, however; the safest approach is to upgrade Vivado to the version used here or newer;

![Vivado: File -> Save As](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3: If your Vivado version is newer, proceed as follows:

![Opening a project created with an older Vivado version](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

After opening the project you will find that all IP cores are locked, as shown below:

![Locked IP cores after opening](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

The IP cores must then be upgraded, as follows:

![IP upgrade (step 1)](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![IP upgrade (step 2)](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)


## Handling FPGA Part Mismatches
If your FPGA part differs from mine, change the target part as follows:

![Changing the FPGA part (step 1)](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![Changing the FPGA part (step 2)](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![Changing the FPGA part (step 3)](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

After changing the FPGA part, the IP cores must also be upgraded using the procedure described above.


## Additional Notes
1: Since DDR memory is not identical on every board, the MIG IP must be configured according to your own schematic. You may even delete the MIG from the original project, add a fresh IP and reconfigure it from scratch;

2: Modify the pin constraints according to your own schematic, by editing the XDC file;

3: Porting a pure-FPGA design to Zynq requires adding the Zynq processing system (PS) to the project.


# 19. Hardware Bring-up and Verification
## Required Equipment
The following equipment is required:

An FPGA development board, either your own or the same model used here for convenience;

An MIPI OV5640 camera, either your own or the same module used here for convenience;

An HDMI monitor;

The MIPI OV5640 camera is connected to the development board as shown below:

![Connecting the MIPI OV5640 camera to the development board](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

Then power up the board, download the bitstream and run the test.


## Hardware Debug – Video Demo
Video demo:

[Watch the video](https://live.csdn.net/v/embed/388819)


# 20. Obtaining the Project Source
The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link.

Package contents:

![](./figures/img44_EN_Baidu_Netdisk_Package.png) 

The project source can be purchased directly on Taobao (Alibaba Group).

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=705256298361)


# Related Links
Master index of all my FPGA project sources - find the project you want quickly: 

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront: 

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
