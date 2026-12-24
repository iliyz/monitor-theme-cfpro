# cfpro — Monitor 公开页主题

把 [CF-Server-Monitor-Pro](https://github.com/a63414262/CF-Server-Monitor-Pro)
（作者 huilang）的**原版 CSS/JS** 适配到
[monitor-probe hub](https://monitor-document.pages.dev/) 公开页的主题。

> 来源与许可：CF-Server-Monitor-Pro 仓库未附 LICENSE 文件。2026-12-23 作者
> huilang 经 Telegram 回复站长，表示不在意协议、可以直接使用原主题的
> CSS/JS。本主题据此直接复用了原版样式表与前端交互代码（视图切换、国家
> 筛选、Leaflet 地图、速度数字动画等），仅把服务端渲染换成读取 hub API
> 的客户端渲染，并保留页脚署名。原项目由 huilang 在 NodeSeek 论坛发布：
> https://www.nodeseek.com/post-977813-1

## 特性

- **原版五套皮肤**（body class `theme1`–`theme5`），右上角 🎨 切换，
  选择保存在浏览器 localStorage：
  - `theme1` 默认浅色：`#f4f5f7` 底、白卡圆角柔影
  - `theme2` GitHub 暗色：`#0d1117` 底、`#161b22` 卡
  - `theme3` 新粗野主义黄（默认）：`#fef08a` 底、白卡、3px 黑边、硬阴影
  - `theme4` 蓝色玻璃：蓝青渐变 + 毛玻璃卡片
  - `theme5` 赛博朋克：黑底青/品红霓虹、等宽字体
- **原版三视图**：卡片 / 表格 / 地图（Leaflet + world.geo.json，有节点的
  国家绿色填充 + 数量标记；地图资源加载失败时降级为各国节点数列表），
  视图选择保存在 localStorage（`monitor_preferred_view`，与原版一致）
- 国家筛选、国旗图标（flagcdn）、分组展示、顶部统计（服务器总数/在线离线、
  实时网速、本月流量；有节点设置了价格时另显示数字资产总/余）
- 卡片与原版一致：状态点 + 国旗 + 名称、流量、在线/离线时长、徽章
  （流量限额/不限流量、价格周期、国家、到期剩余/公开备注）、ping 延迟
  框（有探针数据时）、CPU/内存/存储进度条、系统/架构/虚拟化、TCP/UDP、
  实时网速（原版数字滚动动画）
- WebSocket 实时推送（支持 gzip 帧），失败自动降级 5 秒轮询；
  页面切到后台时断开连接，回到前台自动刷新重连
- 无构建步骤，单文件 `cfpro/dist/index.html`（Leaflet 与国旗走 CDN）

与原版的差异：没有 Gossip 全网排行（hub 无对应数据）；带宽徽章
（1Gbps 等）与 IPv4/IPv6 标记 hub 匿名接口不提供，徽章位改为流量限额/
价格/国家/到期；详情页为 hub 主题自带的历史图表页。

## 路由

- `/` — 节点列表（卡片/表格/地图）
- `/node/{id}` — 节点详情：概要卡 + CPU / 内存 / 网络 / Ping 历史图表
  （canvas 手绘），时间窗口按 hub 的 `history_days` 生成

## 可配置项

在 hub 后台主题设置里可改（见 `cfpro/theme.json` 的 `config`）：

- `notice`：公告文本，留空不显示
- `default_skin`：访客首次打开时的默认皮肤（`theme1`–`theme5`；
  访客自己切换后以其 localStorage 为准）

## 安装

方式一（推荐）：hub 后台 → 主题页 → 上传 `theme.tar.gz`，然后选中 cfpro 启用。

方式二（手动）：把 `cfpro/` 目录放进 hub 的 themes 目录，再到后台主题页选中启用。

## 打包

```bash
tar czf theme.tar.gz cfpro
```
