# 航天测运控公式计算器 (Space TT&C Calculator)

> 一个零依赖、单文件的航天测运控公式计算器，纯前端实现，浏览器打开即用。

**中文** | [English](README_EN.md)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-single%20file-orange.svg)](index.html)
[![No dependencies](https://img.shields.io/badge/dependencies-zero-green.svg)](#)

## 🖼️ 效果预览

| 主界面 | TLE 解析 |
|:---:|:---:|
| ![main](docs/main.jpg) | ![tle](docs/tle.jpg) |

| 过境曲线 | 3D 轨道可视化 |
|:---:|:---:|
| ![chart](docs/chart.jpg) | ![orbit3d](docs/orbit3d.jpg) |

## 🚀 在线试用

**GitHub 仓库**：https://github.com/cooltenghalo/space-caculator

**在线体验**（GitHub Pages）：https://cooltenghalo.github.io/space-caculator/

直接下载 `index.html` 双击打开，或部署到任何静态托管（GitHub Pages / Vercel / Netlify）。

**无需安装、无需联网（除 Chart.js CDN）、跨平台可用**。

## ✨ 功能模块（15 个）

### 基础轨道力学
| 模块 | 功能 |
|---|---|
| 轨道基础 | 周期 T、圆轨速度、逃逸速度、近/远地点速度 (vis-viva) |
| 开普勒方程 | M → E → ν 牛顿迭代求解，精度 1e-12 |
| 六根数 ⇄ rv | coe2rv / rv2coe 双向转换（含圆轨道、赤道轨道特判） |

### 轨道预报
| 模块 | 功能 |
|---|---|
| 轨道预报 | 给定 t₀ 六根数 + Δt，二体平运动传播 |
| 批量预报 | 时间序列表格输出，一键导出 CSV（带 BOM，Excel 不乱码） |
| J2 摄动 | 长期项漂移计算：Ω̇ / ω̇ / Ṁ（已对表 ISS 经验值验证） |
| TLE 解析 | 粘贴 NORAD 两行根数，自动解析六根数 + epoch 时刻 |

### 坐标与跟踪
| 模块 | 功能 |
|---|---|
| ECI ↔ ECEF | 基于格林尼治恒星时 GST 的坐标系转换 |
| 单站跟踪 | 仰角 / 方位角 / 斜距（SEZ 站心系） |
| 多站可视 | 批量地面站分析，自动标记可见性（列表可 localStorage 持久化） |
| 跟踪曲线 | Chart.js 绘制 El / Az / ρ vs 时间曲线 |

### 测控链路
| 模块 | 功能 |
|---|---|
| 测控链路 | FSPL、接收功率、C/N₀、多普勒频移 |
| TT&C 参数 | C/N₀ → Eb/N₀ → 链路余量自动判定 |

### 辅助
| 模块 | 功能 |
|---|---|
| 可视弧段 | 最大地心角、斜距、过境时长 |
| 时间系统 | UTC ↔ 儒略日 JD / MJD |

## 🔬 数值验证

所有核心公式已用标准例题验证：

| 验证项 | 计算结果 | 教科书参考值 | 状态 |
|---|---|---|---|
| 500 km LEO 周期 | 94.47 min | ~94.5 min | ✅ |
| M=30°, e=0.1 → ν | 36.41° | ~36.4° | ✅ |
| 2000km @ 2.2GHz FSPL | 165.32 dB | ~165 dB | ✅ |
| 500km / 5°仰角弧段 | 14.22 min | ~14 min | ✅ |
| coe2rv → rv2coe 往返 | 六根数还原 < 0.001° | — | ✅ |
| ISS J2 升交点进动 | -4.944°/天 | ~-5°/天 | ✅ |
| TLE 解析 (ISS) | a=6795km, 周期 92.9min | ISS 真实值 | ✅ |

## 📁 项目结构

```
.
├── index.html              # 主程序（单文件，~800行）
├── README.md               # 项目说明（本文件）
└── docs/                   # （可选）截图、使用文档
```

## 🛠️ 使用方法

1. 下载 `index.html`
2. 用任意现代浏览器打开（Chrome / Edge / Firefox）
3. 顶部标签切换模块，输入参数 → 点计算

## 🎯 适用人群

- 航天/测控工程师（日常公式速查）
- 仿真系统开发（对接 AFSIM / STK 前的快速验证）
- 轨道力学课程学生/研究生
- 需要快速验证轨道参数的科研人员

## 🤝 参与贡献

欢迎 Issue 和 PR！优先想做的方向：

- [ ] 对接 Celestrak API 在线拉取 TLE
- [ ] J2 短周期项 + 高阶摄动
- [ ] 对接 AFSIM 输出格式
- [ ] 3D 轨道可视化（Three.js）
- [ ] 微信小程序打包

## 📄 License

MIT License — 可自由使用、修改、分发。

## 🙏 致谢

- 公式参考：《Orbital Mechanics for Engineering Students》(Curtis)
- Chart.js 提供可视化
