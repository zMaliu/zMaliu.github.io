# zMaliu.github.io

zMaliu 的个人主页源码。纯静态站点，零构建、零依赖。

**在线访问：<https://zmaliu.github.io>**

<p align="center">
  <img src="assets/img/preview.png" alt="桌面端预览" width="72%" />
  <img src="assets/img/preview-mobile.png" alt="移动端预览" width="22%" />
</p>

- 设计：浅色底、几何无衬线大标题、圆角胶囊元素，青绿点缀 + 柔和色块
- 技术栈：手写 HTML / CSS / JavaScript，零构建零依赖
- 托管：GitHub Pages（`main` 分支根目录）
- 无障碍：语义化结构、键盘可达、跳过导航、`prefers-reduced-motion` 适配

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 目录结构

```
.
├── index.html          # 单页主页
├── 404.html            # 自定义 404
├── assets/
│   ├── css/style.css   # 全部样式（含响应式与降低动效适配）
│   ├── js/main.js      # 导航、滚动显现与高亮
│   └── img/            # 头像、favicon 与预览图
├── robots.txt
└── .nojekyll           # 跳过 Jekyll，直接按静态文件发布
```

## 改内容

| 想改什么 | 改哪里 |
| --- | --- |
| 文案、项目列表 | `index.html` 对应区块 |
| 主色、字体、留白 | `assets/css/style.css` 顶部变量（`--accent` / `--sans` / `--pad`） |
| 头像与 favicon | `assets/img/` |
| 导航链接 | `index.html` 中 `#nav` |

## 部署

仓库 Settings → Pages：

- Source: Deploy from a branch
- Branch: `main` / `(root)`

推送后 1–2 分钟内生效。

## 许可

站点代码可自由参考；文字、头像与项目内容归 zMaliu 所有。
