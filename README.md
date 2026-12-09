# KEditor 官网

纯静态站点，零构建、零依赖，直接把整个目录扔到任意静态服务器（Nginx / OSS / GitHub Pages）即可，不需要 Node。

## 本地预览

在**仓库根目录**起一个静态服务（必须从根目录起，页面引用的是 `../dist` 同级的 `website/assets/keditor/*`，且 demo 在 `/demo` 下）：

```bash
python3 -m http.server 5178 --bind 127.0.0.1
# 打开 http://127.0.0.1:5178/website/index.html
```

> 直接双击 `index.html`（`file://`）也能看，但上传、`fetch` 取栏目数据这类功能会被浏览器拦，建议用上面的方式。

## 目录结构

```
website/
├── index.html          首页：Hero + 在线试用 + 9 张特性卡 + 三种引入方式 + 上传/Markdown/代码块/面板/自定义按钮
├── guide.html          快速上手：安装 → 创建 → 配置 → 上传 → 与后端对接 → Markdown → 自定义按钮 → 保存回填
├── api.html            API 参考：create/options/toolbar/customButtons/code/markdown/instance/events/commands/utils/类型/安全
├── playground.html     在线试用：载入示例 / 清空 / 查看导出 HTML
└── assets/
    ├── css/base.css    设计变量、排版、代码块、按钮、callout
    ├── css/home.css    首页专有（hero、特性卡、tab、split、面板表格、CTA）
    ├── css/docs.css    文档页专有（doc-hero、左侧导航、右侧大纲、pager）
    ├── js/site.js      导航抽屉、tab、复制按钮、滚动高亮大纲、playground 初始化
    ├── js/playground.js  在线试用的按钮逻辑（挂在 window.__demo）
    └── keditor/        编辑器产物副本（keditor.umd.js / keditor.umd.min.js）
```

页面里所有「在线的编辑器」都是真实实例：`playground.html`、首页 Hero、`guide.html` 的示例都用 `assets/keditor/keditor.umd.min.js` 创建，没有 iframe、没有截图。

## 同步编辑器产物（每次发版必做）

`assets/keditor/` 是 `dist/` 的副本，**不自动同步**。改完编辑器代码后：

```bash
npm run build
cp dist/keditor.umd.js dist/keditor.umd.min.js website/assets/keditor/
md5 -q dist/keditor.umd.min.js website/assets/keditor/keditor.umd.min.js   # 两行应一致
```

同时更新首页 hero 徽标、各页 footer 与 `api.html` 里的 `KEditor.version` 示例中的版本号（搜 `v1.1.1`）。

## 改内容时的注意点

- **版本号**：`index.html`、`guide.html`、`api.html`、`playground.html` 各有一处，别漏。
- **导航**：四个页面共用的「首页 / 快速上手 / API 参考 / 在线试用」，改一处就要四页同改。
- **文档页结构**：`guide.html` / `api.html` 的左侧 `.doc-nav`、右侧 `.doc-outline` 与正文 `h2[id]` 必须对齐；新增一节要同时补三处（nav 链接、`<h2 id>`、outline 项），否则滚动高亮会错位。
- **宽屏**：`.split` 用的是 `minmax(0, 1fr)`，别改成 `1fr` —— 长代码行会把栅格撑破，在 390px 下会出横向溢出。
- **表格**：表格自带横向滚动容器（`.doc-table` / `.panels`），不需要给单元格加 `overflow-wrap`。

## 校验

页面健康度用仓库里的探针跑（需要本地 5178 端口在跑）：

```bash
npm run test:pages      # 四个页面的控制台错误、关键元素、横向溢出
```

## License

与主仓库一致（见仓库根目录 `LICENSE`）。