# 破产全能王Plus · 产品网站

公开地址：<https://changwei-law.github.io/bankruptcy-system/>

整站采用 Claude 风格：暖纸底、深墨色、陶土色强调、衬线标题与无衬线正文。以长页网站为主，同一站点内包含产品介绍、报价明细和使用说明。

## 网站结构

- `index.html`：产品主页。原 8 页放映稿的十段作业、系统架构、人机分工、可信输出、适用边界、三档报价和联系方式已全部并入，并增加实际界面和站内使用说明入口。
- `quote/index.html`：报价明细页。三档分别使用 `quote/?tier=01`、`quote/?tier=02`、`quote/?tier=03`；每页从 `content.json` 读取该档价格、共同功能范围、本档条款与统一授权限制。
- `guide/index.html`：详细使用说明，与主页使用同一套 Claude 风格。
- `assets/site.css`：主页与报价页的共用样式。
- `assets/quote.css`：报价明细页版式。
- `assets/`：真实测试截图与脱敏界面截图；其中 `trace-workbench.png` 为可信溯源工作台实际运行界面，采用模拟测试案卷，右侧原件与 OCR 定位同屏显示。
- `guide/assets/`：使用说明页的配图。
- `content.json`：主页、报价与联系方式的主要文案来源。
- `.pages.yml`：Pages CMS 编辑表单配置。
- `robots.txt` 与页面内 `noindex`：不进入搜索引擎索引。

## 报价与跳转

- 主页三张报价卡片是真实链接，点击后转到站内对应链接：`quote/?tier=01`、`quote/?tier=02`、`quote/?tier=03`。
- 每个报价明细页内可切换到另外两档，且可返回主页三档报价。
- 不导出、不跳转到以前制作的报价单或单文件放映稿。原单文件放映稿仅作为本地历史备份，不再是网站入口，也不再保留外链。

## 改内容

1. 打开 <https://app.pagescms.org/>，用 GitHub 登录并授权 `changwei-law/bankruptcy-system` 仓库。
2. 选择项目 `bankruptcy-system`，打开「网页内容」。
3. 修改对应页的文字、价格或联系方式，点击保存。Pages CMS 会向本仓库提交一次修改。
4. GitHub Pages 通常约 1 分钟完成自动发布，刷新公开地址即可看到新版。Git 历史可用于回退。

三档报价中的 `scopeLead` 是报价明细顶部提示，`scope` 是共同功能范围，每档的 `detail` 是对应档位的交付与使用边界。界面说明的 `shots` 固定四条，对应工作台首页、案件体检、可信溯源工作台、核心六件事。

## 已取消的旧形式

- 不再使用原 9 页放映式页面，不再有底部进度条、页码和翻页控制。原有产品内容已改写为长页章节。
- 不再沿用紫色放映风格。
