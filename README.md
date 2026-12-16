[![CPU × LLM Systems × Micromagnetic Simulation](assets/typing.svg)](https://liaoziqi-gzfls.github.io/)

# 👋 Hi, I'm Liao Ziqi

**Computer systems · HPC · AI agents** at Southern University of Science and Technology (SUSTech)

I work on processor timing, GPU solvers and tools that let language models use a desktop. I also make short films with code.

[![个人主页](https://img.shields.io/badge/GitHub%20Pages-%E4%B8%AA%E4%BA%BA%E4%B8%BB%E9%A1%B5-181717?style=for-the-badge&logo=github)](https://liaoziqi-gzfls.github.io/)
[![English portfolio](https://img.shields.io/badge/Portfolio-EN-1f6feb?style=for-the-badge&logo=githubpages)](https://liaoziqi-gzfls.github.io/en/)
[![我的博客](https://img.shields.io/badge/Blog-%E6%88%91%E7%9A%84%E5%8D%9A%E5%AE%A2-0e7490?style=for-the-badge&logo=rss&logoColor=white)](https://www.sustlzq.cn/)

[![Terminal dashboard with CPU, GPU, WRF and creative coding results](assets/console.svg)](https://liaoziqi-gzfls.github.io/en/lab/)

**[Interactive lab](https://liaoziqi-gzfls.github.io/en/lab/)** · [CPU cycles](https://liaoziqi-gzfls.github.io/en/lab/#cpu) · [Magnetic domains](https://liaoziqi-gzfls.github.io/en/lab/#mumax) · [Benchmarks](https://liaoziqi-gzfls.github.io/en/lab/#wrf) · [Agent vision](https://liaoziqi-gzfls.github.io/en/lab/#agent) · [Creative coding](https://liaoziqi-gzfls.github.io/en/lab/#film)

## 🔧 Selected work

**[LA32R · Three-issue out-of-order CPU](https://github.com/LiaoZiqi-GZFLS/nscscc2026-loongarch-cpu)** · SpinalHDL / FPGA

I retimed the S3v2 front end of our NOP-Core-based design and checked cycle-by-cycle equivalence. Setup slack went from **−0.098 to +0.035 ns**. Our team reached **105.887 MHz** and passed 58/58 functional tests. [Timing analysis ↗](https://www.sustlzq.cn/blog/ba-kai-yuan-luan-xu-he-tui-dao-105-mhz-yi-ci-kua-jie-duan-zu-he-qiao-de-liu-shui-hua-zhong-gou/)

**[mumax3-opt · GPU micromagnetics](https://github.com/LiaoZiqi-GZFLS/mumax3-opt)** · PyTorch / Triton

I batched independent thermal trajectories and shared operators across them. On a 96-trajectory H100 benchmark, stepping throughput was **8.8×** the fixed-step mumax³ baseline and **7.4×** the tuned baseline. [Accuracy checks](https://github.com/LiaoZiqi-GZFLS/mumax3-opt/blob/main/docs/verification_report.md) · [Experiment log](https://github.com/LiaoZiqi-GZFLS/mumax3-opt/blob/main/docs/OPTIMIZATION_LOG.md)

**[WRF HPC Optimizer](https://github.com/LiaoZiqi-GZFLS/wrf-hpc-optimizer)** · MPI / OpenMP

I tuned parallelism, compiler settings and I/O for a weather simulation on a 128-core Xeon cluster. Runtime for the competition case fell from **443 s to 37 s**. [Benchmark breakdown ↗](https://www.sustlzq.cn/blog/cong-443-miao-dao-37-miao-yi-ci-wrf-zai-128-he-ji-qun-shang-de-xing-neng-you-hua/)

**[Agent-View](https://github.com/LiaoZiqi-GZFLS/Agent-View)** · Python / OCR / UI Automation

Agent-View turns desktop controls into numbered text for a language model, then resolves the chosen ID back to screen coordinates. [How grounding works ↗](https://www.sustlzq.cn/blog/ba-ping-mu-fan-yi-cheng-llm-neng-du-de-wen-ben-agent-view-de-zhuo-mian-gan-zhi-ceng-she-ji/)

## ✨ Other projects

- [remote-skill](https://github.com/LiaoZiqi-GZFLS/remote-skill) · Persistent SSH workspaces for agents and humans. [Session design ↗](https://www.sustlzq.cn/blog/ba-ssh-bian-cheng-ke-bian-cheng-gong-zuo-qu-rsk-de-keeper-hui-hua-jia-gou/)
- [残像 / AFTERIMAGE](https://github.com/LiaoZiqi-GZFLS/MikuDisappear) · A 4:55 music film rendered frame by frame with WebGL2 and Canvas2D. [Making of ↗](https://www.sustlzq.cn/blog/mei-you-su-cai-ye-mei-you-jian-ji-yong-webgl2-zhu-zhen-sheng-cheng-yi-zhi-chu-yin-wei-lai-mv/)

## 🌍 Open source contributions

- [OpenCV Contrib #4325](https://github.com/opencv/opencv_contrib/pull/4325) · **Open** · Proposed an ArUco pipeline with YuNet region proposals, neural corner refinement and decoding.
- [AIRI #1812](https://github.com/moeru-ai/airi/pull/1812) · **Merged** · Fixed the Electron client reverting to the system language on restart.
- [dntb #11](https://github.com/unnameduser5000/dntb/pull/11) · **Merged** · Added pan and zoom to the full-screen map.

[Project timeline](https://liaoziqi-gzfls.github.io/en/#timeline) · Status checked 17 Dec 2026.

## 🧰 Tech stack

![Python, PyTorch, Go, Rust, C, C++ and Java](https://skillicons.dev/icons?i=python,pytorch,go,rust,c,cpp,java&theme=dark)
![Scala, TypeScript, Linux, Git, GitHub Actions, Docker and VS Code](https://skillicons.dev/icons?i=scala,typescript,linux,git,githubactions,docker,vscode&theme=dark)

![SpinalHDL](https://img.shields.io/badge/FPGA-SpinalHDL-3b62c4?style=flat-square)
![Verilog](https://img.shields.io/badge/RTL-Verilog-6d46bd?style=flat-square)
![CUDA](https://img.shields.io/badge/GPU-CUDA-527d06?style=flat-square&logo=nvidia&logoColor=white)
![MPI and OpenMP](https://img.shields.io/badge/HPC-MPI%20%2B%20OpenMP-08758b?style=flat-square)

## 📊 GitHub stats

[![GitHub followers](https://img.shields.io/github/followers/LiaoZiqi-GZFLS?style=for-the-badge&label=Followers&color=181717)](https://github.com/LiaoZiqi-GZFLS?tab=followers)
[![GitHub stars](https://img.shields.io/github/stars/LiaoZiqi-GZFLS?style=for-the-badge&color=1f6feb)](https://github.com/LiaoZiqi-GZFLS?tab=repositories)
[![Profile last commit](https://img.shields.io/github/last-commit/LiaoZiqi-GZFLS/LiaoZiqi-GZFLS?style=for-the-badge&label=Profile%20update&color=0e7490)](https://github.com/LiaoZiqi-GZFLS/LiaoZiqi-GZFLS/commits/master/)

[Browse all repositories →](https://github.com/LiaoZiqi-GZFLS?tab=repositories)

## 🐍 Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LiaoZiqi-GZFLS/LiaoZiqi-GZFLS/output/github-contribution-grid-snake-dark.svg">
  <img alt="Snake tracing my GitHub contributions" src="https://raw.githubusercontent.com/LiaoZiqi-GZFLS/LiaoZiqi-GZFLS/output/github-contribution-grid-snake.svg">
</picture>

Generated by [Platane/snk](https://github.com/Platane/snk).
