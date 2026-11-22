# Linux 内核学习实验室

从 WSL2 上的一次阻塞读取开始，逐步研究 ARM64 的异常、内存和中断，再在 RK3576 上追踪一次设备请求。建议每周投入 5–8 小时，按阶段验收推进。

**第一次学习**　[从这里开始](https://github.com/Rongkangqi/linux-kernel-lab/wiki/start) → [检查 Ubuntu 环境](https://github.com/Rongkangqi/linux-kernel-lab/wiki/environment) → [实验 L01：观察 PID 与 TID](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-pid)

## 学习路线

| 周次 | 学习阶段 | 交付物 |
| --- | --- | --- |
| 第 1 周 | [搭好实验台](https://github.com/Rongkangqi/linux-kernel-lab/wiki/foundations) | 提交第一份进程观察记录 |
| 第 2–4 周 | [任务如何获得 CPU](https://github.com/Rongkangqi/linux-kernel-lab/wiki/tasks) | 画出阻塞 read 的任务状态时序 |
| 第 5–7 周 | [并发与中断](https://github.com/Rongkangqi/linux-kernel-lab/wiki/concurrency) | 解释并修复一次竞争条件 |
| 第 8–11 周 | [内存的两副面孔](https://github.com/Rongkangqi/linux-kernel-lab/wiki/memory) | 用观测证据解释按需分配与 COW |
| 第 12–14 周 | [从文件到设备](https://github.com/Rongkangqi/linux-kernel-lab/wiki/io) | 画出一次系统调用跨层路径 |
| 第 15–19 周 | [走进 ARM64 处理器](https://github.com/Rongkangqi/linux-kernel-lab/wiki/arm64) | 在 GDB 中停住 ARM64 内核并解释地址转换 |
| 第 20–23 周 | [内核如何管理硬件](https://github.com/Rongkangqi/linux-kernel-lab/wiki/drivers) | 完成设备资源图与 DMA 生命周期图 |
| 第 24–27 周 | [把知识落到 RK3576](https://github.com/Rongkangqi/linux-kernel-lab/wiki/rockchip) | 交付一份有源码和日志支撑的芯片地图 |
| 第 28–32 周 | [贯通一个真实问题](https://github.com/Rongkangqi/linux-kernel-lab/wiki/capstone) | 完成可复现、可答辩的内核分析报告 |

## 全部课程

### 开始学习

- [从这里开始](https://github.com/Rongkangqi/linux-kernel-lab/wiki/start)
- [32 周完整路线](https://github.com/Rongkangqi/linux-kernel-lab/wiki/roadmap)
- [怎样学，才算学会](https://github.com/Rongkangqi/linux-kernel-lab/wiki/method)
- [环境与版本基线](https://github.com/Rongkangqi/linux-kernel-lab/wiki/environment)

### 内核主线

- [00 · 搭好实验台](https://github.com/Rongkangqi/linux-kernel-lab/wiki/foundations)
- [01 · 任务与调度](https://github.com/Rongkangqi/linux-kernel-lab/wiki/tasks)
- [02 · 并发与中断](https://github.com/Rongkangqi/linux-kernel-lab/wiki/concurrency)
- [03 · 内存管理](https://github.com/Rongkangqi/linux-kernel-lab/wiki/memory)
- [04 · VFS 与 I/O](https://github.com/Rongkangqi/linux-kernel-lab/wiki/io)
- [05 · ARM64 处理器](https://github.com/Rongkangqi/linux-kernel-lab/wiki/arm64)
- [06 · 设备与 DMA](https://github.com/Rongkangqi/linux-kernel-lab/wiki/drivers)
- [07 · RK3576 芯片地图](https://github.com/Rongkangqi/linux-kernel-lab/wiki/rockchip)
- [08 · 综合项目与答辩](https://github.com/Rongkangqi/linux-kernel-lab/wiki/capstone)

### 实验手册

- [L01 · 亲眼观察 PID / TID](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-pid)
- [L02 · 一个 read 为什么睡眠](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-wait)
- [L03 · 竞争条件与上下文](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-lock)
- [L04 · 按需分配与 COW](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-memory)
- [L05 · 跟踪文件与 socket](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-io)
- [L06 · 启动自己的 ARM64 内核](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-qemu)
- [L07 · DMA 地址与生命周期](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-dma)
- [L08 · RK3576 实机取证](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-board)
- [L09 · 跟踪一帧媒体任务](https://github.com/Rongkangqi/linux-kernel-lab/wiki/lab-mpp)

### 芯片与架构

- [WSL2 的位置与边界](https://github.com/Rongkangqi/linux-kernel-lab/wiki/platform-wsl)
- [QEMU ARM64 平台](https://github.com/Rongkangqi/linux-kernel-lab/wiki/platform-qemu)
- [RK3576 架构阅读地图](https://github.com/Rongkangqi/linux-kernel-lab/wiki/platform-rk3576)
- [对照 RK3588 学迁移](https://github.com/Rongkangqi/linux-kernel-lab/wiki/platform-compare)

### 资料工具箱

- [官方资料与源码入口](https://github.com/Rongkangqi/linux-kernel-lab/wiki/references)
- [核心术语速查](https://github.com/Rongkangqi/linux-kernel-lab/wiki/glossary)
- [实验记录与答辩模板](https://github.com/Rongkangqi/linux-kernel-lab/wiki/notebook)
