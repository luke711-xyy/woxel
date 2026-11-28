# Woxel

[![云渡驿的体素浮岛](https://woxel.luke-xu.asia/release/art/cover.jpg)](https://woxel.luke-xu.asia/release/)

Woxel 是一款浏览器里的三维体素编辑器。一座亭子可以是桌上的打印摆件，也可以是按色号摆出的立体拼豆，或是游戏关卡里反复摆放的建筑。

[进入编辑器](https://woxel.luke-xu.asia/) · [浏览作品与示例](https://woxel.luke-xu.asia/release/) · [配置网站对话](#在网页里使用自己的模型) · [连接自己的 Agent](#把下面这段话发给你的-agent) · [问题与建议](https://github.com/luke711-xyy/woxel/issues)

## 三种用途

| 用途 | 从编辑器到作品 |
| --- | --- |
| 3D 打印 | 为摆件或建筑模型设定每格体素的毫米边长，把选中实体或整座场景导出为 STL，在打印切片软件中安排朝向和支撑。[下载名片座 STL](https://woxel.luke-xu.asia/release/uses/ridge-card-stand.stl) |
| 立体拼豆 | 用 MARD 221 色卡限色，查看分层图和用豆量，导出 PDF 或 PNG 图纸。智能拼装可预览零件、槽口和装配顺序，2.6 mm 卡扣可先按试配图打样。[查看花灯拆件](https://woxel.luke-xu.asia/release/#assembly-bench) |
| 游戏资产 | 搭建道具、植被和关卡建筑。用 VOX 保留体素与色板，或导出带顶点色的 GLB，放入支持 glTF 的游戏引擎。[下载月潮珠龛 GLB](https://woxel.luke-xu.asia/release/uses/moon-tide-shrine.glb) |

新账号第一次进入编辑器会打开「云渡驿」。在场景库可以重新打开整座浮岛，资产库的「云渡驿」分类收录了飞檐楼阁、迎风山松、悬索栈桥等九个部件，可拖进自己的场景。已有账号下次打开编辑器时也会收到示例，继续编辑的仍是自己的场景。官方初始副本不占个人云存储配额。

也可以新建空白场景逐格画，导入 VOX，或将 GLB、glTF、OBJ、STL 模型转成体素。零件树支持全选，多选后可保存为一个组合模板，也可按实体分别保存到资产库。

以前在旧网址编辑过作品，可以用同一账号登录新站，打开已备份的云端场景和资产。只保存在原浏览器的草稿、资产和助手对话，可在那台设备的[旧网址本机数据入口](https://moce.luke-xu.asia/?local-data=1)查看。

## 在线体验

- **作品展厅**展示云渡驿、亚特兰蒂斯和罗马广场。下方三件独立展品可以拖动旋转和下载。切到「看细节」后可用滚轮缩放。[浏览作品](https://woxel.luke-xu.asia/release/#works)
- **庭院工坊**有日式、中式、欧式三套预设。选一句提示词观看逐格搭建，再从 18 个建筑、植栽和庭景模板中替换组件，调整大小和配色，下载自己的 VOX。[搭一座庭院](https://woxel.luke-xu.asia/release/#studio)
- **三维切片工作台**把一盏花灯拆成三片灯身和一枚 H 型扣。选中扣件可查看对应槽口，还可以查看四步装配和下载试拼图纸。[拆开花灯](https://woxel.luke-xu.asia/release/#assembly-bench)

## 在网页里使用自己的模型

登录编辑器，打开 **Woxel 助手 → 网站对话 → 模型设置**。选择 OpenAI 或 Anthropic Messages，填写服务的 API 基础地址与自己的 API Key，点击 **查询模型**，选择支持工具调用的模型，再点击 **保存配置**。OpenAI 自动模式会按模型选择接口。接入第三方或本机服务时，也可以按服务商说明指定 Responses 或 Chat Completions，填写对应地址和端口。

在输入框上方选择「思考强度」，下一条消息和这条消息触发的工具调用都会使用该档位。选择「模型默认」可交给服务商决定。浏览器会为当前账号分别记住每个服务、每个模型的选择。

拖动助手标题栏可以移动窗口，拖动底部边角可以调整大小。「场景对话」保存当前账号在这台浏览器中为该场景建立的聊天、草稿和参考图，可新建、切换和删除。使用支持视觉的模型时，可以粘贴截图或点击「添加图片」，每条消息最多 4 张 PNG、JPEG 或 WebP，单张最大 10 MiB，总计最大 20 MiB。

浏览器直接向所选服务发送模型查询、对话和编辑工具的结果。密钥默认只在当前标签页会话中使用，勾选「在此浏览器记住 API Key」后可在这台设备上复用。网页对话与本机 MCP 共用七个工具，都能读取和修改体素、查看场景渲染、撤销编辑和管理资产库。[打开 Woxel 助手](https://woxel.luke-xu.asia/)

## 把下面这段话发给你的 Agent

在与编辑器浏览器同一台电脑上，任何支持本地 stdio MCP 服务的 Agent 客户端都可以连接。把这一段直接发到平时使用的 Agent 对话里。

> 请把 Woxel 接入我当前使用的 Agent。用 Node.js 22.12 或更高版本安装本机连接器「npm install --global https://woxel.luke-xu.asia/downloads/woxel-agent-0.3.0.tgz」。若已安装此版本或更高版本，可复用。按当前客户端的 MCP 设置配置本机 stdio 服务。已有 woxel 或旧版 moce 条目就原地更新，首次接入时命名为 woxel。启动命令用「node -p process.execPath」得到的绝对路径，参数用「npm root -g」目录下 woxel-agent/cli.mjs 的绝对路径，保留已有的自托管 --origin 参数。加载此服务的工具并调用 inspect。如果返回配对码，请把码给我，让我在同一台电脑登录 https://woxel.luke-xu.asia/ 并打开目标场景，在「Woxel 助手 → 本机 MCP」中粘贴连接。连好后再次调用 inspect，告诉我场景名和当前选区。

配对码五分钟有效。连接后保持目标场景标签页打开，就可以在原对话里说「在桥头放一盏石灯笼，给我看看它的侧面」。Agent 可以读取场景、编辑体素、查看渲染结果和整理本机资产库。页面刷新、切换场景或重启连接器后，在目标场景重新配对。[打开编辑器并配对](https://woxel.luke-xu.asia/)

## 反馈

发现问题或有想试的功能，欢迎到 [GitHub Issues](https://github.com/luke711-xyy/woxel/issues) 留言。反馈操作问题时，附上浏览器、操作步骤和截图，方便复现。
