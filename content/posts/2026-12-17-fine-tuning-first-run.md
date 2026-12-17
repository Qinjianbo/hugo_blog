---
description: "模型微调第四篇：在 Apple 芯片 Mac 上用 mlx-lm 跑第一次 QLoRA——装环境、备 JSONL 数据、训练命令逐项拆解、生成验证和内存不够时的杠杆，并明说哪些还没实测。"
title: "在自己的机器上跑第一次"
date: 2026-12-17T21:39:59+08:00
lastmod: 2026-12-17T21:39:59+08:00
author: 胡巴
categories: ["技术教程"]
tags: ["模型微调"]
series: ["模型微调从入门到精通"]
draft: false
---

前三篇把路、数据和账都算清了，这一篇真正动手：在一台 Apple 芯片的 Mac 上，用 Apple 官方的 mlx-lm 跑第一次微调。目标定得很小——**先把全流程跑通，拿到一个能加载、能生成的适配器**，效果好不好留到下一篇评估。第一次跑通比第一次跑好重要得多。

先把诚实边界放在前面：**本文命令按 mlx-lm 官方文档核对（核查日期 2026-12-17，核查时 PyPI 最新版为 0.32.2），但还没有在我的 Mac 上完整实测过**，所以文里不写训练输出、loss 数字和速度。你的首跑就是验证：先跑 `mlx_lm.lora --help` 对一遍参数，再用很小的步数试跑，报错就按文末的排查方向走。工具更新快，命令和你装到的版本对不上时，以 `--help` 为准。

## 选模型：4B 级 4bit 量化版

首跑选 `mlx-community/Qwen3-4B-Instruct-2507-4bit`。理由是三条：4B 级别在 32GB 统一内存上余量充足，下载和训练都快；它已经是 4bit 量化版，按上一篇的账，**`--model` 指向量化模型，mlx-lm 自动走 QLoRA**，不用额外开关；许可证干净——模型卡标注 Apache-2.0，原模型 `Qwen/Qwen3-4B-Instruct-2507` 的模型卡同样标注 Apache-2.0（2026-12-17 核查），商用和分发微调产物都按 Apache-2.0 的规矩来，记得保留许可证和归属说明。

一个细节要明说：mlx-lm 官方 LORA.md 的「支持的模型家族」列表里，核查时只写到 Qwen2，没有列 Qwen3。这份列表明显滞后于代码——mlx-lm 本身有 Qwen3 架构实现，这个模型也是用 mlx-lm 转换的——但**列表没写，就不把它当保证**。这正是首跑先小步试的原因：能加载、能开训、能存下适配器，支持与否当场见分晓；真卡住，退回列表内的 Qwen2.5 同级量化版，流程一字不改。

## 环境准备

需要 Apple 芯片的 Mac 和原生 arm64 的 Python 3.11 或更新版本。在项目目录里建虚拟环境，装带训练依赖的版本：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install "mlx-lm[train]"
mlx_lm.lora --help
```

注意 `[train]` 不能省：只装 `mlx-lm` 没有训练依赖，`mlx_lm.lora` 会缺东西。最后一条 `--help` 不是客套，它是你装到的这个版本的说明书，本文的参数都该能在里面找到。装不上时先查 Python 是不是原生 arm64——Rosetta 下的 Python 装不了 MLX 的轮子，这是 Mac 上最常见的第一道坎。

## 数据：三个 JSONL 文件

第二篇分好的三份数据，落到磁盘上是一个目录：

```text
data/
  train.jsonl
  valid.jsonl
  test.jsonl
```

`train.jsonl` 训练必需，`valid.jsonl` 可选（给了会在训练中报告验证 loss），`test.jsonl` 留给评估。**每条样本必须占且只占一行**，一行一个 JSON 对象。mlx-lm 支持 chat、tools、completions、text 四种格式，客服分类这种活，chat 和 completions 都行。

chat 格式就是消息列表。沿用第二篇的例子，把任务说明和原句一起放进 user 消息，类别名放 assistant 消息：

```json
{"messages": [{"role": "user", "content": "把这句客服消息分到一个类别，只输出类别名：订单还没发货"}, {"role": "assistant", "content": "物流查询"}]}
{"messages": [{"role": "user", "content": "把这句客服消息分到一个类别，只输出类别名：怎么退货"}, {"role": "assistant", "content": "售后退货"}]}
```

completions 格式是 prompt/completion 一对键，同一批数据写出来是这样：

```json
{"prompt": "把这句客服消息分到一个类别，只输出类别名：订单还没发货", "completion": "物流查询"}
{"prompt": "把这句客服消息分到一个类别，只输出类别名：怎么退货", "completion": "售后退货"}
```

两种选一种，全文件统一，别混。格式由加载器按内容自动识别，混写只会让识别和你想的不一样。还有一个贯穿始终的规矩：**训练时怎么问，生成验证时就怎么问**——任务说明的措辞、标点都保持一致，模型学的正是这个对应关系。

开训前花一分钟用代码验一遍数据文件，每行可解析、字段齐全：

```python
# 校验 data/ 下三个 JSONL：每行可解析、chat 字段齐全（路径为示例）
import json
from pathlib import Path

for name in ["train", "valid", "test"]:
    path = Path("data") / f"{name}.jsonl"
    if not path.exists():
        print(name, "缺失")
        continue
    lines = [l for l in path.read_text().splitlines() if l.strip()]
    for i, line in enumerate(lines, 1):
        row = json.loads(line)
        msgs = row["messages"]
        assert msgs[-1]["role"] == "assistant" and msgs[-1]["content"].strip(), (name, i)
    print(name, len(lines), "条，校验通过")
```

## 训练命令逐项拆

```bash
mlx_lm.lora \
  --model mlx-community/Qwen3-4B-Instruct-2507-4bit \
  --train \
  --data data \
  --iters 100 \
  --batch-size 2 \
  --num-layers 8 \
  --mask-prompt \
  --adapter-path adapters
```

逐项看：

1. **`--model`**：Hugging Face 仓库名或本地路径。第一次运行会下载模型，之后用缓存。它是量化模型，所以这就是 QLoRA，没有单独的开关。
2. **`--train`**：进入训练模式。不加它，命令不会开训。
3. **`--data`**：数据目录，里面按上面的名字放三个文件。
4. **`--iters`**：训练步数，不是轮数（epoch）。换算关系是 **轮数 ≈ iters × batch-size ÷ 训练条数**。第二篇示例只有 8 条训练数据，100 步、batch 2 就是约 25 轮——对真实数据这可能太多，对首跑冒烟测试正合适：先证明流程通，再谈步数。数据量上来以后，用这个公式反推 iters，别照抄 100。
5. **`--batch-size`**：每步喂几条，默认 4。这里降到 2，先求稳。
6. **`--num-layers`**：给最后多少层挂 LoRA，默认 16。这里用 8，省内存也快一点，代价是容量小一些——首跑无所谓，正式训练拿评估说话。
7. **`--mask-prompt`**：只对 assistant 的回答算 loss，不对问题算。分类这种「问题长、答案一个词」的活尤其该开，不然模型大半力气在学复述问题。官方文档注明它只支持 chat 和 completions 格式。
8. **`--adapter-path`**：适配器存哪。默认就是 `adapters/`，写明了心里有数。

没写的参数走默认：微调类型默认 `lora`（另有 `dora` 和 `full`，首跑别碰 full），学习率、rank 等也先用默认。**第一次只验证流程，参数一个都别调**，调了也不知道是流程问题还是参数问题。

训完，`adapters/` 里是适配器配置和学到的权重——就是上一篇说的那个小文件，基座本身没被改动。训练中途的检查点也存在这个目录里。想续训，官方给了 `--resume-adapter-file` 指向已有的适配器权重文件。

## 生成验证：先看它答不答得像样

```bash
mlx_lm.generate \
  --model mlx-community/Qwen3-4B-Instruct-2507-4bit \
  --adapter-path adapters \
  --prompt "把这句客服消息分到一个类别，只输出类别名：包裹破了，能换吗"
```

问法和训练时一字不差，只换原句，而且这句最好是训练集里没出现过的。看两件事：输出是不是只有一个类别名（格式学会没有），类别对不对（口径学会没有）。再把 `--adapter-path` 去掉问一遍同一句，对比基座原答——**有对比，才知道适配器到底改变了什么**。这只是冒烟测试，不是评估：几句顺眼说明不了变好，下一篇用整套测试题认真量。

## 内存不够的杠杆

32GB 跑 4B 量化版大概率宽裕，但换大模型或长样本时迟早撞墙。官方文档给的杠杆，按顺序试：

1. **量化基座**：用 4bit 版就是 QLoRA，这一条已经用上了。
2. **降 `--batch-size`**：默认 4，降到 2 或 1。想保持有效 batch 不变，可以加 `--grad-accumulation-steps` 累积几步梯度再更新。
3. **降 `--num-layers`**：默认 16，试 8 或 4。反向传播要留的中间结果变少，代价是容量。
4. **缩短样本**：长样本更吃内存。数据能拆短就拆短，别把整篇文档塞进一条。
5. **`--grad-checkpoint`**：梯度检查点，用重算换内存，慢一点但省得多，batch 或序列越长越划算。

一次只动一个杠杆，记下动了哪个——不然下次撞墙，你不知道是哪一招救的你。

## 常见报错排查方向

- **装不上 / 找不到匹配的发行版**：先查 Python 是不是原生 arm64、版本够不够 3.11，虚拟环境激活了没有。
- **`mlx_lm.lora` 缺模块**：多半是装了 `mlx-lm` 没带 `[train]`，在虚拟环境里重装 `pip install "mlx-lm[train]"`。
- **找不到数据文件**：`--data` 指的是目录不是文件，文件名必须是 `train.jsonl` 这种确切拼写。
- **JSON 解析错误**：样本跨行了，或一行塞了两条。跑上面的校验脚本，报错会告诉你第几行。
- **模型加载或架构报错**：先确认模型 ID 拼写和网络下载完整；再想起前面那条边界——官方支持列表没列 Qwen3，真卡在架构上，换 Qwen2.5 同级量化版验证流程，命令不变。
- **内存爆了**：按上一节杠杆顺序降，先 batch-size，再 num-layers，最后 grad-checkpoint。

## 练习

1. 用公式算一算：训练集 8 条、`--iters 100`、`--batch-size 2` 是约多少轮？如果真实数据有 400 条，想训约 3 轮、batch-size 还是 2，`--iters` 该填多少？想一想：为什么照抄别人命令里的 iters 数字，换个数据集就完全是另一回事？
2. 把校验脚本指向一份故意写坏的数据：删掉一条样本的 assistant 消息，或把一行 JSON 截断，运行看它在哪一步、报什么错。再想一想：如果不校验直接开训，这类坏数据会以什么面目出现——报错，还是悄悄把口径教歪？

## 安全提示

本地跑最大的好处是数据不出机器，但规矩一条不少：训练集里的个人信息、密钥、内部说法，清洗时就剔除，适配器照样会把学到的东西吐出来，分享适配器前先想清楚里面装了什么。模型从第三方仓库下载，先核对仓库名和来源、看模型卡的许可证再用；本文这个模型是 Apache-2.0，换模型就要重新核。**本地训练省的是云账单，省不掉数据和许可证的账。**

流程跑通、适配器到手，下一篇回答那个更难的问题：它真的变好了吗——用第一篇留好的测试题，把基座和微调版放在一起量。
