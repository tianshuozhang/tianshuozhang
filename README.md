<div align="center">

# 👋 Hi, I'm Tianshuo Zhang · 张天硕

**PhD Student @ ICT, CAS** · **High-Fidelity Physics Simulation & High-Performance Solvers**

中国科学院计算技术研究所 · 计算机科学与技术 · 博士研究生

[![Profile Views](https://komarev.com/ghpvc/?username=tianshuozhang&color=0e75b6&style=flat-square&label=Profile+Views)](https://github.com/tianshuozhang)
[![GitHub followers](https://img.shields.io/github/followers/tianshuozhang?style=flat-square&logo=github&label=Followers)](https://github.com/tianshuozhang?tab=followers)

</div>

---

## 🧑‍🔬 About Me · 关于我

<table>
<tr>
<td width="50%" valign="top">

**English**

- 🎓 **PhD student** (2025 – present) in Computer Science and Technology at the **Institute of Computing Technology, Chinese Academy of Sciences (ICT, CAS)**.
- 🎓 **B.Eng.** (2021 – 2025) in Cyberspace Security, **Shanghai Jiao Tong University (SJTU)**.
- 🔭 **Core Research**: **high-fidelity physics simulation** (deformable bodies, frictional contact, IPC-family & multi-backend solvers), **high-performance numerical solvers** (sparse linear systems, Krylov methods, preconditioning, GPU acceleration), and **parallel graph algorithms** supporting large-scale scientific computing.
- 🔐 **Earlier Background**: **applied cryptography & privacy-preserving computation** (secure inference, DPF, RSA cryptanalysis), **scientific meshing**, and **systems/algorithms**.

</td>
<td width="50%" valign="top">

**中文**

- 🎓 **中国科学院计算技术研究所** 计算机科学与技术专业博士研究生（2025 年至今）。
- 🎓 本科毕业于 **上海交通大学** 网络空间安全专业（2021 – 2025）。
- 🔭 **核心研究方向**：**高保真物理仿真**（软体形变、摩擦接触、IPC 系列及多后端求解器）、**高性能数值求解器**（稀疏线性系统、Krylov 迭代、预条件、GPU 加速），以及面向大规模科学计算的 **并行图算法**。
- 🔐 **本科阶段背景**：**应用密码学与隐私计算**（安全推理、DPF、RSA 密码分析）、**科学计算网格生成** 及 **系统与基础算法**。

</td>
</tr>
</table>

## 🔬 Graduate Research & Ongoing Work · 研究生阶段核心研究

> *Most graduate-stage research repositories are currently private and under active development. Below is a high-level overview of what I am working on.*
>
> *研究生阶段的主要研究工作目前仍在持续推进中（多为私有仓库），以下简要介绍当前正在开展的核心方向：*

| Area · 方向 | Focus & Ongoing Work · 核心内容与在研工作 |
| --- | --- |
| 🧊 **High-Fidelity Contact & Deformable Simulation**<br>高保真接触与软体仿真 | IPC-family contact solvers (IPC / GIPC / barrier methods), multi-backend deformable & robotic contact simulation (IPC, Newton/VBD, SOFA), and real-time soft-tissue / surgical FEM simulation.<br>IPC 系列接触求解方法、多后端（IPC / Newton VBD / SOFA）软体与机器人接触仿真，以及实时软组织有限元仿真。 |
| ⚡ **High-Performance Numerical Solvers**<br>高性能数值求解器 | Sparse linear solvers, Krylov iterative methods, preconditioning strategies, and GPU/CUDA acceleration for stiff contact and nonlinear mechanics.<br>面向刚性接触与非线性力学问题的稀疏线性系统求解、Krylov 迭代、预条件构造与 GPU/CUDA 加速。 |
| 🕸️ **Graph & Combinatorial Algorithms**<br>图算法与并行划分 | Graph and hypergraph partitioning (classic local search to multilevel and parallel refinement, e.g., `gpart`) for domain decomposition, load balancing, and parallel solver scaling *(private repo)*.<br>面向区域分解、负载均衡与并行求解扩展的图与超图划分算法（从经典局部搜索到多级并行细化，如私有项目 `gpart`）。 |
| 🧠 **Learning-Augmented Simulation**<br>学习辅助仿真与求解 | Reproducible learning baselines (GNNs for deformable contact) and RL-assisted workflows for simulation and solver preprocessing.<br>软体接触仿真的可复现 GNN 基线，以及强化学习辅助的仿真与求解预处理探索。 |

## 📌 Undergraduate Projects (Recently Organized) · 本科阶段开源项目整理

> *Open-source projects from my undergraduate studies at SJTU, recently cleaned up and reorganized.*
>
> *以下为本科阶段（上海交通大学）完成、并于近期重新整理发布的开源项目：*

| Project · 项目 | Description · 简介 | Stack |
| --- | --- | --- |
| [**libsharea**](https://github.com/tianshuozhang/libsharea) | Kernel-level, protocol-pluggable 2PC secure inference library (OT / HE / FSS / GC per NN operator, ARM64 NEON optimized) · Kernel 级、协议后端可插拔的 2PC 安全推理基础运算库 | `C++20` · `CMake` |
| [**revmesh**](https://github.com/tianshuozhang/revmesh) | Parallel structured hexahedral mesh generator for bodies of revolution (parametric profile to Fluent / OpenFOAM `.msh`) · 面向回转体的并行结构化六面体网格生成库 | `C++20` · `OpenMP` |
| [**rsa-lattice-lab**](https://github.com/tianshuozhang/rsa-lattice-lab) | Pure-Python reproduction & benchmarking of lattice and bit-level RSA attacks (Coppersmith, Boneh–Durfee, Heninger–Shacham, Ernst PKE, ROCA), no SageMath dependency · 纯 Python 复现与评测经典格攻击与比特级 RSA 攻击 | `Python` · `fpylll` |
| [**dslib**](https://github.com/tianshuozhang/dslib) | Textbook-grade classic data structures implemented across multiple languages (C++, Python, R, Ruby, PHP) under a unified contract · 统一规范的多语言经典数据结构实现库 | `C++` · `Python` · Multi-lang |
| [**Ternary-DPF**](https://github.com/tianshuozhang/Ternary-DPF) | Ternary-tree Distributed Point Function with AES-based PRF and full-domain evaluation · 基于三叉树的分布式点函数（DPF）实现 | `C` · `OpenSSL` |
| [**CrossArch-Analyzer**](https://github.com/tianshuozhang/CrossArch-Analyzer) | LLM-agent + tree-sitter static analysis for cross-ISA (x86 / ARM / RISC-V) C/C++ code analysis and repair · 大模型 Agent + 静态分析的跨架构代码分析与修复 | `C++` · `Python` |

## 🛠️ Tech Stack · 技术栈

<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenMP-4B8BBE?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/SOFA-1F6FB2?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

## 📊 GitHub Stats · 数据统计

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=tianshuozhang&show_icons=true&count_private=true&include_all_commits=true&theme=default&hide_border=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tianshuozhang&layout=compact&hide_border=true&langs_count=8" />
</div>

---

<div align="center">

📫 Feel free to reach out for research discussion or collaboration · 欢迎交流合作

</div>
