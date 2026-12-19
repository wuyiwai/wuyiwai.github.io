---
title: 用AI制作红米watch5自定义表盘
date: 2026-12-19
pubDatetime: 2026-12-19
description: 自购的表盘信息太多，我用两张截图和 AI 做了个精简版，记录从改稿到装上 Redmi Watch 5 的过程。
summary: 自购的表盘信息太多，我用两张截图和 AI 做了个精简版，记录从改稿到装上 Redmi Watch 5 的过程。
tags:
  - IOT
  - AI
---

我买了彩象的《燃动时刻数字》。很喜欢它的时间字体，就是一抬手满屏都是数据，想把平时不看的几项删掉。

刚好也想试试，只给 AI 两张截图，能不能做出一个能装到手表上的表盘？这次走通了，记下来方便自己下次照着做，也给想折腾的朋友参考
![原图](https://raw.githubusercontent.com/wuyiwai/Source/master/redmi-watch5-original.png)

![最终效果图](https://raw.githubusercontent.com/wuyiwai/Source/master/redmi-watch5-rally.png)

## 从「只留步数」到「步数也删了」

我把亮屏和息屏的截图发过去，先删掉压力，再把「现在已经 坚持运动 1700 步」这行改成只在绿色色块里显示「1700 步」。

看了眼预览，我又想了下，平时压根儿不看步数，留着这 1700 步干嘛？第二轮干脆连色块一起删了。

- 去掉顶部的距离和天气，把心率挪到下面，替换站立次数。
- 日期和时间整体上移，息屏那张保持原样。
- 底下留个【运动】按钮，配个羽毛球拍，打球前方便点。

## 装上才发现，四个地方都点不动

第一版的 442 张图都校验通过了。装到手上，心率数字会变，点那颗红心却没反应。

拆开 `.bin` 才发现，热量、心率和睡眠都只绑了数据。唯一绑了点击事件的【运动】用的是 `moving`，编译出来跟热量指向同一个入口。运动列表叫 `sport`。

第二版补齐了四个点击区域，修正了跳转目标、启动标志和宽高顺序。装上再点，成功了。

## 复现的最短路径

下次再修改该表盘，可以让AI打开原来的工程文件，附上两张截图和改动清单，再补充修改意见，以下是相关的提示词：

```
我现在要制作一款基于 Redmi Watch 5 国行标准版（465，432 × 514）的表盘
之前已经尝试过一次，你可以阅读之前的readme文件[xxx]，从其中得知具体复现步骤，如：
	- 改完设计，按 `generate.cjs` → `compile.cjs` → `verify.py` 的顺序生成素材、打包、检查跳转。亮屏和息屏共用一个 `.bin
	- 把 `.bin` 传到手机，打开【表盘自定义工具】→【工具】→【红米手表5】→【蓝牙一键安装】
    - 在手表上选中新版，亮屏、息屏各看一次，四个按钮挨个点一遍。
你可以打开之前的工程文件【xxx】，在这个基础上按步骤实现，最终得到 .bin 文件，我将会用 【表盘自定义工具】扫码连接手表，选择 .bin 文件进行安装
我的改动要求是【xxx】
你确认是否理解我的需求，如果理解可以直接开始动手，如果不理解请提出你的疑问
```
## 参考资料

- 同型号表盘：[maitetsu-watchface](https://github.com/xuanyide01/maitetsu-watchface)、[Three-Disk-Hands](https://github.com/Cannyworks29/Three-Disk-Hands)
- [Mi Create](https://github.com/ooflet/Mi-Create/tree/v1.1.1) 的[设备型号](https://github.com/ooflet/Mi-Create/blob/v1.1.1/src/utils/project.py#L69)和[数据源](https://github.com/ooflet/Mi-Create/blob/v1.1.1/src/data/sources.json#L6042)
- Mac 上用 [Mono](https://www.mono-project.com/) 跑编译器，用 [sharp](https://sharp.pixelplumbing.com/) 读图
- VelaWatchFaceEditor 的[应用映射](https://github.com/YULIANGMAX/VelaWatchFaceEditor/blob/d85509b0bd3daab4bd294e1ada809deef434e4f5/src/app/core/compiler/mappings.ts#L12-L24)和[点击区域](https://github.com/YULIANGMAX/VelaWatchFaceEditor/blob/d85509b0bd3daab4bd294e1ada809deef434e4f5/src/app/core/compiler/resources.ts#L310-L340)
- 首次绑定参考[上一篇《Redmi Watch 5 更换自定义表盘》](https://wuyiwai.github.io/posts/redmi-watch-5%E6%9B%B4%E6%8D%A2%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A1%A8%E7%9B%98/)
