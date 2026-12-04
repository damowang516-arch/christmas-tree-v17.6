# christmas-tree-v17.6

圣诞树单页项目，包含两个版本。

## 页面

| 文件 | 地址 | 说明 |
| --- | --- | --- |
| `index.html` | `/` | 豪华版 · Three.js + MediaPipe 手势控制，内置 5 首圣诞曲目，支持上传照片与音乐 |
| `simple.html` | `/simple.html` | 纯 Canvas 粒子版 · 零依赖，拖动旋转 / 滚轮缩放 / 双击换色 |

## 豪华版功能

- 手势：张开手掌散开、握拳聚合、捏合抓照片、移动手旋转视角（需允许摄像头权限）
- 键盘：空格聚合 / Z 散开 / X 抓照片 / 方向键旋转
- 照片：上传后以宝丽来风格挂在树上
- 音乐：内置铃儿响叮当 / 平安夜 / 祝你圣诞快乐 / 装饰大厅 / 圣诞树哦圣诞树，Web Audio 实时合成，也可上传自己的音乐
- 场景：粒子密度、雪花、祝福语、字体、配色可调；桌面与手机自适应

## 本地运行

摄像头功能需要安全上下文（`https` 或 `localhost`），`file://` 打开无法使用摄像头。

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

## 依赖

豪华版通过 CDN 加载 three@0.160、@mediapipe/tasks-vision@0.10.3、Google Fonts；音乐为 Web Audio 本地合成，无外链音频。
