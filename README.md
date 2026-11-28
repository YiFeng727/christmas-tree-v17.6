# christmas-tree-v17.6

一棵纯静态网页版圣诞树：夜空、飘雪、闪烁彩灯、发光树顶星和树下礼物盒，点击树还会迸发小粒子。

- 版本：v17.6
- 技术：HTML + CSS + 原生 JavaScript，无任何外部依赖
- 部署方式：GitHub Pages

## 本地预览

直接用浏览器打开 `index.html` 即可；或在本目录启动一个本地服务器：

```bash
# Python 3
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 推送到 GitHub Pages

### 方式一：网页上传（最简单）

1. 在 GitHub 右上角 `+` → `New repository`，仓库名填 `christmas-tree-v17.6`，设为 Public，不要勾选初始化 README。
2. 进入仓库，点 `Add file` → `Upload files`，把本目录的 `index.html`、`README.md`、`.nojekyll` 拖进去，提交。
3. 仓库 `Settings` → `Pages` → `Source` 选 `Deploy from a branch`，分支选 `main`、目录 `/ (root)`，保存。
4. 等待约 1 分钟，访问：
   `https://<你的用户名>.github.io/christmas-tree-v17.6/`

### 方式二：命令行推送

```bash
git init
git add .
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推送完成后，按上面方式一第 3 步开启 Pages 即可。

## 目录结构

```
christmas-tree-v17.6/
├── index.html      # 页面主体（样式与脚本全部内联）
├── README.md
└── .nojekyll       # 关闭 Jekyll 处理，保证静态文件原样发布
```
