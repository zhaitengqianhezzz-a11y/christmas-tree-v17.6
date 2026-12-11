# Christmas Tree v17.6

一棵用纯 Canvas 2D 手写 3D 投影渲染的粒子圣诞树，零依赖、单文件，双击 `index.html` 即可打开。

## 特性

- **零依赖**：不加载 three.js、不请求任何外部 CDN，断网也能跑
- **真 3D**：2600 个粒子按圆锥面分布，绕 Y 轴旋转 + 透视投影，靠 `lighter` 混合模式做辉光
- **会呼吸的彩灯**：约 5% 的粒子是彩色灯珠，按各自的相位独立闪烁
- **飘雪与星空**：2D 视差雪花 + 背景星点，各自有独立的闪烁节奏
- **可交互**：拖动旋转、滚轮缩放，松手后自动恢复自转
- **自适应**：按视口尺寸重算比例，手机竖屏和桌面横屏都居中铺满
- **性能**：限制 DPR 上限 2，按 `dt` 推进动画，60fps 稳定

## 本地运行

直接双击 `index.html`，或者起一个静态服务：

```
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 自定义

| 想改什么 | 改哪里 |
| --- | --- |
| 树的高矮胖瘦 | `TREE_H`、`TREE_R` |
| 粒子数量 | `buildTree()` 里的 `count` |
| 彩灯密度 | `isBulb` 那一行的 `0.048` |
| 配色 | `BULB_COLORS` 数组 |
| 自转速度 | `frame()` 里的 `angle += dt * 0.24` |

## 部署

仓库已接入 GitHub Actions 自动部署：推送到 `main` 分支会触发 `.github/workflows/deploy.yml`，直接把本目录作为静态产物发布，没有构建步骤。Settings → Pages 的 Source 已设为 `GitHub Actions`。

站点地址：

```
https://zhaitengqianhezzz-a11y.github.io/christmas-tree-v17.6/
```

## License

MIT
