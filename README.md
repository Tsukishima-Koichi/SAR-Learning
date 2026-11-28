<div align="center">

# SAR-Learning：一个本科生的 SAR 学习笔记

从零学习合成孔径雷达，逐步理解海面风场反演。

[仓库简介](#about) · [入门资料](#resources) · [学习顺序](#roadmap)

</div>

<a id="about"></a>

## 仓库简介

本仓库用于整理 SAR（Synthetic Aperture Radar，合成孔径雷达）的学习资料与个人笔记，围绕毕业设计 **“面向海上风电场的 SAR 图像风场反演”** 逐步展开。

目前从基础原理开始，先理解 SAR 如何观测、图像亮暗代表什么，以及海面散射与风之间的联系，再学习数据预处理、风场反演和结果分析。

当前先收录三份入门资料，后续随学习进展补充笔记、文献与实践代码。

<a id="resources"></a>

## 入门资料

| 推荐顺序 | 资料 | 类型 | 阅读目的 |
| :---: | --- | --- | --- |
| 1 | [NASA Earthdata：Synthetic Aperture Radar (SAR)](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/sar) | 在线教程 | 建立对 SAR 图像、散射、极化和斑点的直观认识 |
| 2 | [Franz Meyer（2019）：Spaceborne Synthetic Aperture Radar—Principles, Data Access, and Basic Processing Techniques](https://doi.org/10.25966/ez4f-mg98) | 手册章节 | 系统学习 SAR 基础原理与基本处理概念 |
| 3 | [Jackson 与 Apel 主编（2004）：Synthetic Aperture Radar Marine User’s Manual](https://www.sarusersmanual.com/) | 海洋应用手册 | 理解海面 SAR 图像与海洋、大气过程之间的联系 |

### 1. NASA Earthdata：Synthetic Aperture Radar (SAR)

**资料入口：** [NASA 官方教程](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/sar)

适合作为第一份入门读物。篇幅相对简短，配有示意图，可以结合浏览器翻译阅读，保留关键术语的英文。

建议优先阅读：

- **Flight and Directional Terminology**：观测几何、距离向、方位向与入射角。
- **The Roles of Frequency and Wavelength**：频率、波长及其对观测的影响。
- **Polarization and Scattering Mechanisms**：极化与不同散射机制。
- **Resolution and Speckle**：分辨率与斑点。

第一遍先理解“为什么不同地物在 SAR 图像中的亮暗不同”，干涉测量及软件列表可以暂时跳过。

### 2. Franz Meyer（2019）：SAR 基础原理章节

**资料入口：** [章节 DOI](https://doi.org/10.25966/ez4f-mg98)

> Meyer, F. (2019). Spaceborne Synthetic Aperture Radar—Principles, Data Access, and Basic Processing Techniques. In *The SAR Handbook: Comprehensive Methodologies for Forest Monitoring and Biomass Estimation*.

整本手册面向森林监测与生物量估算，但这一章节介绍通用 SAR 基础，适合在初步入门后系统阅读。

重点关注后向散射（backscatter）、表面粗糙度（surface roughness）、入射角（incidence angle）、极化（polarization）、斑点（speckle）和辐射定标（radiometric calibration）。

阅读时逐步区分 **物理上的散射强弱、数据中的数值和屏幕上显示的亮暗**。图像显示可能经过对数变换和对比度拉伸，不能直接用不同图片的显示亮度比较风速。

### 3. Jackson 与 Apel 主编（2004）：SAR 海洋用户手册

**资料入口：** [手册网站](https://www.sarusersmanual.com/)

> Jackson, C. R., & Apel, J. R. (Eds.). (2004). *Synthetic Aperture Radar Marine User’s Manual*. NOAA.

这份资料将 SAR 原理与海洋应用联系起来，适合进一步理解海面图像。建议从目录中选择 SAR 基本原理、海面散射和海面风相关内容阅读，不必一开始通读全书。

带着以下问题阅读：

- 为什么平静水面在常见侧视 SAR 图像中通常较暗？
- 风引起的海面短波如何改变雷达回波？
- 为什么海面暗区不一定代表低风速？
- 风向与雷达观测方向的关系如何影响回波？

手册出版较早，主要用于学习物理机制和图像解释；后续涉及 Sentinel-1 数据处理和具体反演算法时，需要结合较新的文献与官方文档。

<a id="roadmap"></a>

## 学习顺序

**雷达基本原理 → SAR 成像概念 → 图像亮暗与散射机制 → 海面散射与风的联系 → 数据预处理 → 海面风场反演与验证。**

当前阶段先围绕一个问题建立理解：**SAR 没有直接测量空气的运动，为什么能够用于估计海面风速？**

## 致谢与来源

仓库的学习笔记与资料导航形式参考了 [Navigation-Learning](https://github.com/LiZhengXiao99/Navigation-Learning)。以上资料保留原始来源链接，内容版权与使用条件以各来源的说明为准。
