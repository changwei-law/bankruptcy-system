# 破产管理系统 · 产品介绍与报价

公开地址：https://changwei-law.github.io/bankruptcy-system/

- `index.html`：放映页面与渲染逻辑（含 9 页固定版式）
- `content.json`：页面上的全部主要文案、三档价格与联系方式
- `.pages.yml`：Pages CMS 编辑表单配置
- `media/`：脱敏后的实际界面截图
- `guide/index.html`：独立的 Claude 风格使用说明，公开地址为 <https://changwei-law.github.io/bankruptcy-system/guide/>
- `guide/assets/`：使用说明中的脱敏真实界面截图
- `robots.txt` 与页面内 `noindex`：不进入搜索引擎索引

整站与使用说明统一采用 Claude 风格：暖纸底、深墨色、陶土色强调、衬线标题。原 8 页放映稿的内容已全部并入主页，另加“实际界面”一页，共 9 页；原单文件放映稿不再作为对外页面，也不再保留外链。

## 改内容

1. 打开 <https://app.pagescms.org/>，用 GitHub 登录并授权 `changwei-law/bankruptcy-system` 仓库。
2. 选择项目 `bankruptcy-system`，打开「网页内容」。
3. 修改对应页的文字、价格或联系方式，点击保存。Pages CMS 会向本仓库提交一次修改。
4. GitHub Pages 通常约 1 分钟完成自动发布，刷新公开地址即可看到新版。Git 历史可用于回退。

版式对应固定的 9 页结构；改文案时尽量保持与原稿接近的长度。`**文字**` 可用于封面引言与可信页正文的加粗，换行会保留。键盘 1–9 跳页。

报价页的每张卡片都可点击。点击后在本网页内打开“报价明细”，显示该档价格、共同功能范围、本档条款和统一授权限制；不导出到旧报价单，也不跳转外部网页。报价明细的文案在 Pages CMS 的“三档报价”中维护，`scopeLead` 对应顶部提示，`scope` 对应三项共同功能范围，每档的 `detail` 对应右侧“本档差别”。

底部不再显示进度点与进度线；右下角只保留页码、上一页、下一页和全屏控件。
