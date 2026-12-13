# 网拓工程图 · Netdraw

**大厅摄像机接在哪个口？** 交接网络时，给下一班人一张能查到两端端口的图。用网拓在 Windows 本地绘图、审图，或授权 AI 通过 MCP 读取当前已检查的图纸。

[一页介绍 PDF](Netdraw.pdf) · [申请查线演示](https://github.com/liu203569820-cpu/netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%E5%9B%AD%E5%8C%BA%E6%8B%93%E6%89%91%E6%9F%A5%E7%BA%BF%E6%BC%94%E7%A4%BA) · [English](#english)

![网拓工作台实图。左侧选中 PoE 交换机，画布中下方连接无线 AP 和大厅摄像机，右侧显示本次检查结果](campus.png)

## 沿着带闪电的交换机往下看

左边是无线 AP，右边是大厅摄像机。图上两条线挨得很近，交班时最怕把这两个口说反。我们用 MCP 在这张合成园区图上逐条查询了 6 条链路，12 个端点都与图纸记录一致。

| 接班人想查的设备 | PoE 交换机端口 | 设备端口 |
| --- | --- | --- |
| 大厅摄像机 | **GE1/0/3** | GE1/0/1 |
| 无线 AP | **GE1/0/2** | GE1/0/1 |

这次验证的是图纸数据读取。现场是否换过跳线，需要工程师另行确认。

## 38 种内置图例，缩小画布也能分清设备

核心交换机有双排端口，PoE 交换机带闪电。对象列表和画布使用相同的图例，能从清单直接找到图上的设备。图例表示用途，具体规格以设备资料为准。

![内置设备图例总览，涵盖接入与传输、无线与安全、计算与服务、办公与协作、物联与现场](symbols.png)

新版可在本地选配自有图库。上面的例子只用内置矢量图例。旧工程保留原有图形和端口，不会因升级批量换图。

<details>
<summary><strong>查线实录 · 两条线都接核心一，哪条是主线？</strong></summary>

![从 DSH 打开的网拓工作台截图。左侧列出核心一、核心二与汇聚 A，中间是双上联，右侧显示主线两端端口](case.png)

在这张园区演示图中，汇聚 A 有两条线通向核心一。选中主线，看右侧「对象属性」的最后两行，**源端口和目标端口都是 GE1/0/1**。这是从 DSH 打开的工作台截图，网拓也可以独立运行。

给支持 MCP 的 AI 客户端授权后，接班人可以这样查线。

> 按当前图纸，汇聚 A 的主用上联接到哪台设备？把两端端口一起列出来。

这版图的答案是 **汇聚 A GE1/0/1 ↔ 核心一 GE1/0/1**。AI 读取当前已检查的图纸修订，工程师可以点开同一条线复核。现场是否换过跳线，仍需另行确认。

</details>

## 整张图重新排版后，还剩哪一处要看？

![网拓工作台截图。八台设备的园区图，右侧显示整页排版前后以及一处仍需核对的连线交叉](layout.png)

看右侧的「自动排版预览」。这张合成园区图有 **8 台设备、9 条线、17 个标签**。预览中的问题从 **21 项降到 1 项**。最后一处是连线交叉，读图的人可能误以为这里有连接。工程师可以放大对比，确认后再决定是否应用。截图中原图仍未改动，检查尚未完成。

<details>
<summary><strong>再看一个局部修复案例 · 端口标签挡住了线</strong></summary>

![真实工作台中的标签修复预览。上方标签移开后，遮挡从一处降为零处](demo.png)

双交换机图里，上方链路的标签白底挡住了一段线。右侧预览把标签上移，这一处遮挡随之消失。应用后可以重新检查，再导出 SVG 或 PNG。

</details>

<details>
<summary><strong>800 个节点的图，做一次几何检查要多久？</strong></summary>

在含 800 个节点、800 条连线和 1,600 个标签的合成园区图上，几何检查从 **709 毫秒降到 83 毫秒**。这是同一台机器上优化前后各测 7 次的中位数，计时仅覆盖几何检查。排版、导出和实际图纸的交叉密度都会影响总耗时。

</details>

## 你最想拿哪张图试？

[在 Issues 里说说想看的场景](https://github.com/liu203569820-cpu/netdraw-showcase/issues/new?title=%E6%88%91%E7%9A%84%E5%AE%A1%E5%9B%BE%E5%9C%BA%E6%99%AF)，例如「双上联标签挤在一起」或「接手后找不到端口」。公开留言请用虚构设备名，省略客户、地址、配置和原图。

Windows x64 本地预览版，需另行准备运行环境。想看怎么在 DSH 对话里只改一条备线，请看 [DSH 网拓插件的改图实录](https://github.com/liu203569820-cpu/dsh-netdraw-showcase)。本页仅展示真实软件界面和合成案例。

## English

**Netdraw is a standalone Windows workbench for network diagrams, design reviews and handovers.** Follow a camera back to its switch port, inspect the checked revision through an authorized MCP client, or compare layouts before applying changes. The latest version supports 38 built-in symbols. We verified all 12 endpoints in the six-link synthetic example. This public showcase contains product images and examples only.
