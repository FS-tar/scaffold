# MATD3_cbf GPU 完整流程实验报告

## 1. 实验环境

| 项目 | 值 |
| ---- | ---- |
| 项目目录 | `/root/autodl-tmp/scaffold` |
| Python 路径 | `/root/autodl-tmp/venvs/scaffold/bin/python` |
| torch 版本 | `2.11.0+cu128` |
| CUDA 是否可用 | `True` |
| GPU 名称 | `NVIDIA GeForce RTX 4090 D` |
| 运行时间 | 约 6 分 53 秒，结果目录创建于 `0628_143803`，最终保存于 `0628_144456` |
| 是否删除 logs 文件夹 | 是，已执行 `rm -rf /root/autodl-tmp/scaffold/logs` |
| 是否未重新创建 logs 文件夹 | 是，训练后确认 `logs not recreated` |

## 2. 实验命令

```bash
/root/autodl-tmp/venvs/scaffold/bin/python train_main_aaai.py \
  --algorithm MATD3_cbf \
  --env_name coverage \
  --scenario_name coverage_0 \
  --max_train_episodes 1000 \
  --episode_limit 180 \
  --batch_size 1024 \
  --train_freq 100 \
  --evaluate_freq 50 \
  --evaluate_nums 5 \
  --save_model_freq 100
```

## 3. 结果目录

新生成结果目录：

```text
/root/autodl-tmp/scaffold/results/coverage/MATD3_cbf_0628_143803
```

该目录包含：

```text
data_train/
model/
runs/
```

`data_train/` 下包含：

```text
reward.csv
coverage.csv
collision.csv
outRange.csv
done_steps.csv
log.txt
```

`model/` 下按 `save_model_freq=100` 保存了 episode 100 到 episode 1000 的模型目录。

## 4. 指标结果汇总

CSV 均成功读取。每个指标包含 100 个样本：共 20 次 evaluation，每次 `evaluate_nums=5`。

| 指标 | 初始值 | 最终值 | 最好值 | 平均值 |
| ---------- | --: | --: | --: | --: |
| reward | 230.473 | 801.977 | 1751.102 | 642.282 |
| coverage | 0.800 | 1.000 | 1.000 | 0.975 |
| collision | 0.033 | 0.018 | 0.000 | 0.047 |
| outRange | 0.000 | 0.000 | 0.000 | 0.018 |
| done_steps | 180.000 | 112.000 | 52.000 | 132.080 |

## 5. 实验现象分析

reward 从初始 230.473 提升到最终 801.977，平均值为 642.282，说明 1000 episodes 比 200 episodes 更能观察到较稳定的回报水平。中间仍有波动，最低样本为 -278.135，最高样本为 1751.102。

coverage 从 0.800 提升到 1.000，平均值达到 0.975，多次 evaluation 日志显示覆盖率达到 0.99 或 1.00，覆盖效果明显好于短测试阶段。

collision 平均值为 0.047，最终值为 0.018，整体较低但并非完全稳定，部分样本最高达到 0.175。outRange 初始和最终均为 0.000，平均值为 0.018，中后段 evaluation 日志多数为 0，说明出界情况整体较稳定。

done_steps 从初始 180 降到最终 112，最好值为 52，平均值为 132.080，说明部分 episode 能够更快完成覆盖，1000 episodes 相比 200 episodes 更能观察到完成步数改善趋势。

本次实验可以作为 GPU 完整流程和阶段性训练趋势测试，但还不能直接作为正式科研结论。正式结果仍需要固定随机种子、多次重复实验、对比 `MATD3_aaai` 与 `MATD3_cbf`，并记录完整配置。

## 6. 注意事项

- 本次没有修改训练代码。
- 本次没有修改算法代码。
- 本次没有修改环境代码。
- 本次没有创建 `logs` 文件夹，训练输出直接显示在终端。
- 新增内容位于 `results/` 和 `docs/` 下；顶层已有 `__pycache__/configs.cpython-310.pyc` 时间为 14:09，早于本次实验开始，不属于本次新增。
- Codex 命令必须使用 `/root/autodl-tmp/venvs/scaffold/bin/python`，不能使用裸 `python`。
- 默认 `max_train_episodes=100000`，不能直接运行默认参数。
