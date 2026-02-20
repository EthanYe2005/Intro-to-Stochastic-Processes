# 随机过程学习笔记 (Stochastic Processes Lecture Notes)

![LaTeX](https://img.shields.io/badge/LaTeX-Compiled-008080?logo=latex)
![Course](https://img.shields.io/badge/Course-Stochastic_Processes-blue)
![University](https://img.shields.io/badge/University-RUC-red)

## 📝 简介 (Introduction in Chinese)

本仓库包含《随机过程》课程的期中/期末 LaTeX 复习笔记。内容主要融合了三本经典教材的精华：Ross 的《随机过程》、北京大学何书元教授的《随机过程》以及中国人民大学的《应用随机过程》。

笔记对随机过程中的核心模型进行了深入浅出的梳理，不仅包含严谨的数学定义（如独立增量性、平稳增量性），还重点推导了马尔可夫链的转移概率以及连续时间下的核心微分方程。这份笔记非常适合用于快速复习核心概念、查阅定理推导步骤以及备考。

## 📖 About This Repository (Introduction in English)

This repository contains comprehensive LaTeX lecture notes and review materials for the **Stochastic Processes** course. 

The notes are synthesized from classic textbooks including Sheldon M. Ross's *Stochastic Processes*, He Shuyuan's textbook from Peking University, and the *Applied Stochastic Processes* materials from Renmin University of China. It covers fundamental stochastic models such as Poisson processes and counting processes, moving towards in-depth discussions on continuous-time Markov chains, transition rate matrices, and the rigorous formulation of Kolmogorov Forward and Backward equations. Designed with customized LaTeX environments for clear and structured mathematical typesetting.

## 📚 核心内容结构 (Table of Contents)

笔记主要包含以下几个核心模块：

1. **泊松过程 (Poisson Processes)**
   * 随机过程与计数过程的基本定义
   * 独立增量性与平稳增量性
   * 泊松过程的等价定义与事件发生时间的分布
2. **马尔可夫链 (Markov Chains)**
   
   * 状态空间与转移概率矩阵
   * 离散时间与连续时间马尔可夫链 (CTMC)
   * 转移速率矩阵 (Q矩阵) 的构造与性质
3. **Kolmogorov 方程 (Kolmogorov Equations)**
   * Chapman-Kolmogorov (C-K) 方程的推导
   * Kolmogorov 前向方程与后向方程 (Forward and Backward Equations)
   * 转移矩阵的指数形式解法 ($P(t) = e^{tQ}$)
4. **更新定理与应用 (Renewal Theory)** *(注：涵盖至何书3.2节)*

## 🛠️ 如何编译 (How to Compile)

本笔记使用 LaTeX 编写，调用了 `ctexart` 文类，并使用 `tcolorbox` 配合 `breakable` 属性实现了美观且支持跨页的重点框排版。

强烈建议使用 **XeLaTeX** 进行编译，以确保中文字体与数学宏包（如 `bm`, `amsmath`, `amssymb`）的完美兼容：

1. 克隆本仓库到本地：
   `git clone  https://github.com/EthanYe2005/Intro-to-Stochastic-Processes.git`

2. 使用你偏好的 LaTeX 编辑器（如 TeXstudio, VS Code + LaTeX Workshop, 或 Overleaf）。

3. 选择 **XeLaTeX** 作为编译引擎编译主文件（如 `Stochastic Process.tex`）。

## 🤝 贡献与反馈 (Feedback & Contributions)

随机过程的推导涉及大量的极限交换与矩阵求导，部分复杂的证明（如无穷求和与导数交换的严密性）在笔记中做了适度精简。如果你在阅读过程中发现了任何笔误，或者对某些定理有更直观的概率解释，非常欢迎提交 **Issue** 讨论，或者直接发起 **Pull Request** 帮我完善！
