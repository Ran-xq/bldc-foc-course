# 附录 A　部署与维护说明

本站是纯静态的 docsify 站点，整站就是一堆文本文件 + 图片，没有数据库、没有后端。放到任何一个能托管静态文件的地方都能用。

## 目录结构

```
bldc-foc-course/
├─ index.html          整站唯一的网页，加载 docsify
├─ _sidebar.md         左侧目录
├─ README.md           首页
├─ 启动预览.bat        本地预览（Windows）
├─ chapters/           每章一个 .md
└─ images/             所有配图
```

## 本地预览

Windows 下双击 `启动预览.bat`，浏览器自动打开 `http://localhost:3000`。

> 不能直接双击 index.html 用 file:// 打开——docsify 要通过 HTTP 读取 .md 文件，浏览器会拦截本地文件请求。

Mac / Linux 在站点目录下执行：

```bash
python3 -m http.server 3000
```

## 放到网上（三选一）

### 方案 1：GitHub Pages（公开，免费）

1. 在 GitHub 新建仓库，把整个 `bldc-foc-course` 文件夹内容推上去
2. 仓库 Settings → Pages → Source 选 `main` 分支、根目录
3. 一两分钟后得到 `https://<用户名>.github.io/<仓库名>/`

国内访问偶尔慢，但零成本、随时改。

### 方案 2：Gitee Pages（公开，国内快）

1. Gitee 新建仓库，推送上去（需实名认证）
2. 仓库 → 服务 → Gitee Pages → 部署
3. 得到 `https://<用户名>.gitee.io/<仓库名>/`

### 方案 3：公司内网服务器（只给同事看）

把整个文件夹拷到内网任何一台有 Nginx / IIS / Tomcat 的机器，或者 NAS 的共享网页目录。手机连公司 Wi-Fi 就能看，资料不出内网。

## 怎么改内容

- **改文字**：直接编辑 `chapters/` 下对应的 `.md`，保存后刷新浏览器即可
- **加一章**：新建一个 `.md`，然后在 `_sidebar.md` 里加一行链接
- **换图片**：替换 `images/` 下同名文件即可，不用改文字
- **插图**：`![说明](../images/bridge-on.png)`，图注单独一行以"图 N"开头，会自动变成居中灰字
- **公式**：行内 `$...$`，独立公式 `$$...$$`（KaTeX 语法）

## 依赖说明

docsify、KaTeX 等库通过 jsDelivr CDN 加载，需要联网。如果内网完全隔离，把 `index.html` 里引用的几个 `.js` / `.css` 下载到本地 `vendor/` 目录，并改成相对路径即可。
