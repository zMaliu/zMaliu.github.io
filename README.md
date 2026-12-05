# zMaliu.github.io

zMaliu 的个人主页，只展示公开项目。

**在线访问：<https://zmaliu.github.io>**

![预览](assets/img/preview.png)

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 目录结构

```
.
├── index.html          # 公开项目列表
├── 404.html            # 自定义 404
├── assets/
│   ├── css/style.css   # 全部样式
│   └── img/            # favicon 与预览图
├── robots.txt
└── .nojekyll
```

## 更新

修改 `index.html` 中的公开项目列表（只列 public 仓库），提交并推送即可；GitHub Pages 约 1 分钟内生效。

## 部署

仓库 Settings → Pages：Branch `main` / `(root)`。
