# 我也在一楼 · Same Floor

重庆立体步行与双人会合地图　／　[查看发布版本](https://github.com/Yiyun-Cloud667/SameFloor/releases/tag/v1.0.0)

在重庆洪崖洞，沧白路连着 11 楼，嘉滨路连着 1 楼。两位朋友都说“我在一楼”，怎样才能站到同一扇门前？

**我也在一楼**用三维街景展示转角、台阶和街道高差。约见时，两人可以在一张会合卡上对齐入口、楼层和看得见的地标。

[**下载完整体验包 · ZIP，约 684 MB**](https://github.com/Yiyun-Cloud667/SameFloor/releases/download/v1.0.0/SameFloor-Chongqing-v1.0.0.zip)　·　[项目介绍 · 7 页 PDF](https://github.com/Yiyun-Cloud667/SameFloor/releases/download/v1.0.0/SameFloor-Overview.pdf)

下载 `SameFloor-Chongqing-v1.0.0.zip`，完整解压后打开 `我也在一楼 Same Floor`。地图、模型和运行环境均随包提供，无需账户、解压密码或地图密钥。GitHub 自动生成的 **Source code** 压缩包仅含仓库说明。

## 先选一段体验

| 打开 | 体验方法 |
| --- | --- |
| **B　虚拟试走** | 选择「洪崖洞上下街」，沿「上街 → 江边」拖动进度，观察下一段台阶和终点街景。再换到「李子坝出站」，比较正街 1 楼和桂花园路 8 楼。 |
| **A　重庆地图** | 点击「发起会合」，约在洪崖洞沧白路入口 11 楼的“记忆山城”雕塑旁。在同一台电脑的隐私窗口打开同一本机网址，输入四位房号，体验两位朋友核对入口和确认见面的过程。 |
| **C　立体会合** | 用浏览器直接打开 HTML，输入“我在一楼”，选择“红色天桥”，转到侧面看高差。选择「无楼梯」查看电梯路线。 |

## 在电脑上启动

- Apple 芯片 Mac 打开对应的 `.command`，Windows x64 打开 `.cmd`。保留启动窗口，体验结束后在该窗口按 Ctrl+C。
- 已安装 Node.js 24 的电脑也可以进入 `app` 文件夹，运行 `node start.mjs` 打开地图，或运行 `node start.mjs --walk` 打开虚拟试走。
- 虚拟试走使用模拟位置和传感器，立体会合故事取景于虚构街区雾津里。实地出行请遵循现场指引。

## 文件及来源

逐项清单见 `app/MANIFEST.json`。道路和地名 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，相关衍生数据库沿用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。建筑、地形、图像、开源组件和模型的署名及使用许可随附于 `06 构建与资料来源.txt`、`app/legal/MapCredits.html`、`app/legal` 和模型目录。
