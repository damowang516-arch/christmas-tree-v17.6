# christmas-tree-v17.6

一棵用 Canvas 点亮的 3D 粒子圣诞树，纯前端、单文件、零依赖。

![preview](https://img.shields.io/badge/Merry-Christmas-b31b1b)

## 效果

- 四条螺旋灯带 + 针叶粒子 + 大颗挂饰，围绕 Y 轴自转并带透视
- 顶部五角星呼吸发光，飘雪分远近两层
- 极光 / 暖金 / 冰蓝三套配色

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动 | 旋转圣诞树（左右转、上下俯仰） |
| 滚轮 | 缩放 |
| 双击 | 切换配色 |

## 本地运行

直接双击 `index.html`，或起一个静态服务：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 实现要点

- 单文件 `index.html`，CSS 与 JS 全部内联，不使用任何构建工具与第三方库
- 粒子用预渲染的径向渐变贴图 + `globalCompositeOperation: 'lighter'` 叠加，1600+ 光点也能稳定 60fps
- 设备像素比上限 2，兼顾高分屏清晰度与性能
- 适配 `prefers-reduced-motion`，移动端自定义字号与提示布局

## 许可

MIT
