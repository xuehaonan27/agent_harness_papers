# Firecracker: Lightweight Virtualization for Serverless Applications

**原 PDF 链接**：[papers/E_Execution_Sandbox/005_firecracker_lightweight_virtualization_for_serverless_applications.pdf](../../papers/E_Execution_Sandbox/005_firecracker_lightweight_virtualization_for_serverless_applications.pdf)

## 核心一句话

Firecracker 用极简 KVM VMM 把“容器级启动/密度”和“虚拟机级隔离”结合起来，成为大规模 serverless 多租户执行的基础隔离层。

## 解决的问题

公有云 serverless 需要在同一物理机上运行大量不同租户的函数：Linux 容器密度高但共享宿主内核，安全边界依赖 seccomp 等内核机制；传统 VM 隔离强但 QEMU 等栈太重，启动慢、内存开销大。AWS Lambda/Fargate 需要同时满足强隔离、低开销、快速切换、软分配和对任意 Linux 二进制的兼容。

## 核心思想

保留 KVM 的硬件虚拟化边界，替换掉通用 QEMU，构建只面向 serverless/container 工作负载的 MicroVM VMM。通过删掉 BIOS、PCI、USB、图形、迁移等非必要功能，把可信计算基和攻击面压到最小。

## 方法/系统/算法精华

Firecracker 每个 MicroVM 对应一个 Firecracker 进程，提供 REST over Unix socket 管理 API。设备模型只实现 virtio block、virtio net、串口和少量 i8042；存储选择块设备而非文件系统 passthrough，以避免把宿主文件系统复杂面暴露给 guest。网络和块设备内置 token bucket 限速器，可按带宽和 IOPS/pps 限制单 VM 消耗。安全上，Firecracker 用 Rust 实现约 5 万行代码，并配合 jailer：chroot、PID/network namespace、降权和 seccomp-bpf 白名单。它不替代 Kubernetes/Docker 的编排层，而是替代 QEMU 作为容器栈里的轻量 VMM。

## 实验与发现

论文在 EC2 m5d.metal 上对比 Firecracker、QEMU 和 Cloud Hypervisor。Firecracker 可用低于 5MB 的内存开销、约 125-150ms 级启动、每主机每秒约 150 个 MicroVM 的创建能力支撑 Lambda 生产环境；测得 VMM 额外内存约 3MB，明显低于 Cloud Hypervisor 的约 13MB 和 QEMU 的约 131MB。I/O 上 Firecracker 在小块读延迟接近裸机，但块 I/O 吞吐和网络吞吐仍低于 QEMU/裸机。生产经验显示，Lambda 已平滑迁移大量客户，支撑每月万亿级请求；软分配方面测试过 20x 以上超配，生产中可到 10x。

## 局限/适用边界

Firecracker 是有意“窄”的：不能启动任意 OS，缺少 Windows、BIOS、PCI、迁移、复杂设备和完整编排。它依赖 Linux/KVM，因此可移植性不如通用 VMM。侧信道防护也不是单靠 Firecracker 完成，需要禁用 SMT、内核/微码缓解、禁用 swap/KSM、避免共享文件等系统级措施。对极致网络/存储性能或特殊硬件直通需求，它不如传统 EC2 虚拟化路径。

## 对 Agent Harness Engineering 的启发

Agent harness 若要运行不可信代码、工具或浏览器任务，隔离层应像 Firecracker 一样“专用化”：只暴露任务需要的设备和 API，把无关能力从默认环境中删除。MicroVM 适合作为高风险 agent 执行的默认边界；但工程上还要补上资源限速、启动池、镜像复用、日志指标、快速回滚和侧信道配置基线。最关键的设计原则是：隔离不是单个容器开关，而是从 VMM、宿主内核、资源调度到运维发布的一整套执行平面。
