# 网拓工程图 · Netdraw

**交接一张拓扑图，下一班人也能让 AI 按端口查线。** 网拓是一款独立的 Windows 工作台。网络工程师可以在本地画图、检查遮挡、预览排版，再把可查询的工程和图纸一起交付。

[查看一页介绍 PDF](Netdraw.pdf) · [交流审图需求](https://github.com/liu203569820-cpu/netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%E6%8B%93%E6%89%91%E5%AE%A1%E5%9B%BE%E6%BC%94%E7%A4%BA) · [English](#english)

## 两条线都接核心一，哪条是主线？

![从 DSH 打开的网拓工作台截图。左侧列出核心一、核心二与汇聚 A，中间是双上联，右侧显示主线两端端口](case.png)

在这张园区演示图中，汇聚 A 有两条线通向核心一。选中主线，看右侧「对象属性」的最后两行，**源端口和目标端口都是 GE1/0/1**。这是从 DSH 打开的工作台截图，网拓也可以独立运行。

给支持 MCP 的 AI 客户端授权后，接班人可以这样查线。

> 按当前图纸，汇聚 A 的主用上联接到哪台设备？把两端端口一起列出来。

这版图的答案是 **汇聚 A GE1/0/1 ↔ 核心一 GE1/0/1**。AI 读取当前已检查的图纸修订，工程师可以点开同一条线复核。现场是否换过跳线，仍需另行确认。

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

**Netdraw is a standalone Windows workbench for network diagrams and handovers.** Inspect both ends of a link, compare layouts before applying changes and export SVG or PNG. An authorized AI client can read port connections and routes from the current checked revision via the Model Context Protocol (MCP). The screenshots show real product interfaces with synthetic data. This showcase contains no installer or application source.
