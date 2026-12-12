# 网拓工程图 · Netdraw

**交付一张拓扑图，也交付下一班人能查的端口和线路。** 网拓工程图是给网络工程师、交付团队和运维人员用的独立桌面工作台。你在本地出图、审图，接手的人可以让 AI 按当前已检查的图纸版本查线。

[查看一页介绍 PDF](Netdraw.pdf) · [交流审图需求](https://github.com/liu203569820-cpu/netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%E6%8B%93%E6%89%91%E5%AE%A1%E5%9B%BE%E6%BC%94%E7%A4%BA) · [English](#english)

![在合成双交换机图纸上查线，甲和乙的 GE1 水平相连，零折点](case.png)

## 交接时，试着问 AI 这个问题

> 请按当前这版图查一下，甲和乙之间的线接在哪两个口？中间拐了几次？

在上面的合成样例里，图纸记录的是 **交换机甲 GE1 ↔ 交换机乙 GE1，零折点**。支持 MCP 的 AI 客户端经授权后可以读取当前修订中的设备、端口和路径坐标。工程师能沿着同一条线复核答案。现场跳线是否变动，需要另行核实。

## 标签挪开以后，图就好读了吗？

图里有两条平行链路。看上面那条，端口标签的白底挡住了一段线。点击「检查图纸」定位问题，再看右侧的修复预览。

![合成工程的真实工作台截图。右侧对照修复前后，上方链路的标签移开，遮挡问题从一项变为零项](demo.png)

这次预览里，标签上移，**遮挡从 1 处降到 0 处**。工程师可以取消预览，也可以确认应用、重新检查，再交付 SVG 或 PNG。保留工程后，下一次评审还能查到图纸修订。

### 一次大图检查要多久？

在含 800 个节点、800 条连线、1,600 个标签的合成园区图上，几何检查从 **709 毫秒降到 83 毫秒**。这是同一机器上优化前后各测 7 次的中位数，计时仅覆盖几何检查。真实项目的交叉密度、排版和导出都会影响整体耗时。

## 你最想拿哪张图试？

[在 Issues 里说说想看的场景](https://github.com/liu203569820-cpu/netdraw-showcase/issues/new?title=%E6%88%91%E7%9A%84%E5%AE%A1%E5%9B%BE%E5%9C%BA%E6%99%AF)，例如「双上联标签挤在一起」或「接手后找不到端口」。公开留言请用虚构设备名，省略客户、地址、配置和原图。

目前为 Windows x64 本地预览，需另行准备运行环境。工作台可以独立使用。想在 DSH 对话中对照接线表和邻居记录，请看 [DSH 网拓插件的备线案例](https://github.com/liu203569820-cpu/dsh-netdraw-showcase)。本页仅展示产品和合成示例。

## English

**Netdraw is a local network diagram workbench for design reviews and handovers.** Find obscured links, preview label fixes and export SVG or PNG. An authorized AI client can use the Model Context Protocol (MCP) to inspect port connections and routes in the current checked revision. The examples use synthetic data. This showcase contains no installer or application source.
