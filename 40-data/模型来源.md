# 来源与许可

> 记录项目中所有外部输入：模型、工具链、环境。
> 每项必须写明 **出处 / 版本 / 许可**——这是课程提交规范的要求。

## 1. 模型

| 项目 | 内容 |
|---|---|
| 模型名 | Qwen3-0.6B |
| 量化版本 | Q8_0 |
| 文件名 | Qwen3-0.6B-Q8_0.gguf |
| 出处 | https://huggingface.co/Qwen/Qwen3-0.6B-GGUF |
| 发布者 | Qwen（阿里巴巴） |
| 版本 | 仓库 main 分支，2026-12-07 下载 |
| 文件大小 | 639,446,688 字节（约 609.8 MiB） |
| SHA256 | 9465E63A22ADD5354D9BB4B99E90117043C7124007664907259BD16D043BB031 |
| 许可 | Apache-2.0 |
| 用途 | 基线模型；Day 3 起用于量化对比 |

## 2. 推理工具

| 项目 | 内容 |
|---|---|
| 项目 | llama.cpp |
| 仓库 | https://github.com/ggml-org/llama.cpp |
| 许可 | MIT |
| 本地源码 commit | b40e0de7f |
| 使用的二进制 | llama-b13045-bin-win-cuda-12.4-x64.zip |
| 二进制 build | 330e9e899（tag b13045） |
| 发布页 | https://github.com/ggml-org/llama.cpp/releases/tag/b13045 |
| 运行时库 | cudart-llama-bin-win-cuda-12.4-x64.zip |

> 注意：二进制 build 330e9e899 与本地源码 commit b40e0de7f 不一致，Day 2 自编译后需复测。

## 3. 运行环境

| 项目 | 内容 |
|---|---|
| CPU | Intel Core i7-14700HX，8P + 12E / 28 线程 |
| 内存 | 16 GB |
| GPU | NVIDIA GeForce RTX 4060 Laptop，8187 MiB，compute capability 8.9 |
| 系统 | Windows 11 家庭版 中文版 10.0.26300 |
| 驱动 | 616.56（CUDA UMD 13.4） |

## 4. 许可汇总

| 对象 | 许可 | 是否允许本课程使用 |
|---|---|---|
| Qwen3-0.6B | Apache-2.0 | 是，允许商用与修改，需保留版权声明 |
| llama.cpp | MIT | 是，允许修改与再分发 |