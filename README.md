# christmas-tree-v17.6

A glowing particle Christmas tree, rendered with pure Canvas 2D — no libraries, no build step, single HTML file.

## 在线预览

启用 GitHub Pages 后访问：

```
https://<your-name>.github.io/christmas-tree-v17.6/
```

## 特性

- 2100+ 粒子构成的锥形树体，随视角旋转自动分层明暗
- 3 股螺旋灯带，逐点闪烁
- 46 颗彩球装饰 + 顶部脉冲发光星星
- 双层视差飘雪、星空闪烁、地面光晕与暗角
- 鼠标/手指拖动旋转，点击撒雪
- 适配 `prefers-reduced-motion`，移动端 DPR 自适应

## 本地运行

直接双击 `index.html`，或起一个静态服务器：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部内容（HTML + CSS + JS，无外部依赖） |
| `.nojekyll` | 关闭 Jekyll 处理，保证 Pages 直接发布静态文件 |

Merry Christmas 🎄