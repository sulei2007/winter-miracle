# 冬夜奇迹 · Merry Christmas

单文件 WebGL 圣诞贺卡，已针对手机加载优化。

- 手机直接打开：https://sulei2007.github.io/winter-miracle/
- 原版完整单文件（内嵌 2 段兜底视频，约 44 MB）：https://sulei2007.github.io/winter-miracle/full.html

## 目录说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 轻量版（约 0.6 MB），把两段兜底视频拆成外链，首屏秒开 |
| `fallback-portrait.mp4` / `fallback-landscape.mp4` | 竖屏/横屏兜底视频，仅在不支持 WebGL2 的设备上按需加载 |
| `full.html` | 原始完整版（44 MB，视频以 base64 内嵌），与本地文件逐字节一致 |
