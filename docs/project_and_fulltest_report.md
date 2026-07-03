# 多智能体覆盖控制项目说明与完整流程测试报告

## 1. 项目概述

本项目是一个 Python 多智能体强化学习项目，主要任务环境为 `coverage`，本次使用场景为 `coverage_0`。环境中包含多个智能体、障碍物和 POI 目标点。智能体需要在二维区域内运动，通过带方向角和覆盖半径的扇形感知区域逐步覆盖 POI，同时尽量避免碰撞、出界和低效运动。

本项目当前默认智能体数量为 4，默认 POI 数量为 20，默认障碍物数量为 3。任务指标主要包括 reward、coverage、collision、outRange 和 done_steps。

## 2. 代码结构说明

| 路径 | 作用 |
| ---- | ---- |
| `train_main_aaai.py` | 训练主入口，负责解析参数、创建环境、创建算法 agent、加载历史模型、训练、评估、保存模型和保存实验数据。 |
| `configs.py` | 命令行参数定义，包括训练参数、环境参数、奖励参数和算法参数。 |
| `algorithms/` | 多智能体强化学习算法实现目录。 |
| `algorithms/matd3_aaai.py` | 将 actor 拆分为 `ActorBase` 和 `ActorHead` 的 MATD3 版本。 |
| `algorithms/matd3_aaai_cbf.py` | 当前 `MATD3_cbf` 对应实现，使用 `ActorBase -> ActorMiddle -> ActorHead`，并加载历史模型。 |
| `algorithms/networks.py` | 神经网络结构定义，包括 `Actor`、`ActorBase`、`ActorMiddle`、`ActorHead` 和 `Critic_MATD3`。 |
| `algorithms/replay_buffer_aaai.py` | 经验回放池，除普通观测外，还存储 `obs_new` 及其 next 版本。 |
| `envs/` | 环境相关代码目录。 |
| `envs/make_env.py` | 根据 `env_name` 和 `scenario_name` 创建环境。 |
| `envs/coverage/` | coverage 环境核心实现，包括 world、scenario、environment、渲染和工具函数。 |
| `results/` | 训练结果输出目录，保存模型、CSV 指标、TensorBoard runs 和日志。 |

## 3. 算法说明

`MATD3` 是多智能体 TD3 基础版本。`MATD3_aaai` 在 actor 结构上做了拆分，将 actor 分为 `ActorBase` 和 `ActorHead`。`MATD3_cbf` 在此基础上增加了 `ActorMiddle`，形成三段式结构：

```text
ActorBase -> ActorMiddle -> ActorHead
```

当前 `MATD3_cbf` 会在 `train_main_aaai.py` 初始化阶段硬编码加载历史 `MATD3_aaai` 模型：

```text
./results/coverage/MATD3_aaai_0710_111114/model/episodes_090_0710_214205
```

在 `algorithms/matd3_aaai_cbf.py` 中，`base` 和 `head` 参数被冻结，主要训练新增的 `middle` 网络和 critic。`ActorMiddle` 接收来自 `ActorBase` 的特征以及额外观测 `obs_new`，对于 `MATD3_cbf`，`obs_new` 主要包含障碍物相对位置和大小信息。

需要注意：`configs.py` 中 `safe_control` 默认值为 `False`。因此默认运行 `MATD3_cbf` 时，不是环境层面的 CBF 控制器强制介入，而主要是通过网络结构和障碍物观测增强策略表达。

## 4. 环境与指标说明

| 指标 | 含义 | 主要来源 |
| ---- | ---- | ---- |
| reward | 训练/评估奖励，包含覆盖奖励、全覆盖奖励、出界惩罚、碰撞惩罚等。 | `envs/coverage/scenarios/coverage_0.py` |
| coverage | POI 完成覆盖比例，即已完成覆盖 POI 数 / 总 POI 数。 | `envs/coverage/CoverageWorld.py` |
| collision | 评估阶段统计的碰撞率，来自 `world.collision`。 | `CoverageWorld.py`、`train_main_aaai.py` |
| outRange | 评估阶段统计的出界率，来自 `world.outRange`。 | `CoverageWorld.py`、`train_main_aaai.py` |
| done_steps | 如果 episode 内 coverage 达到 1.0，则记录完成步数，否则记录 `episode_limit`。 | `train_main_aaai.py` |

`coverage_0.py` 中的 reward 包括覆盖能量奖励、全覆盖奖励、出界惩罚、智能体间距离过近惩罚、智能体与障碍物距离过近惩罚。`CoverageWorld.py` 中负责更新碰撞、出界、POI 能量和 coverage_rate。`train_main_aaai.py` 在 `evaluate_policy()` 中汇总并保存评估指标。

## 5. 本次实验配置

| 项目 | 值 |
| ---- | ---- |
| Python 路径 | `/root/autodl-tmp/venvs/scaffold/bin/python` |
| GPU | `NVIDIA GeForce RTX 4090 D` |
| PyTorch | `2.11.0+cu128` |
| algorithm | `MATD3_cbf` |
| env_name | `coverage` |
| scenario_name | `coverage_0` |
| max_train_episodes | `200` |
| episode_limit | `180` |
| batch_size | `1024` |
| train_freq | `100` |
| evaluate_freq | `20` |
| evaluate_nums | `5` |
| save_model_freq | `50` |
| 历史模型路径 | `./results/coverage/MATD3_aaai_0710_111114/model/episodes_090_0710_214205` |
| 新结果目录路径 | `/root/autodl-tmp/scaffold/results/coverage/MATD3_cbf_0628_142743` |
| 日志文件路径 | `/root/autodl-tmp/scaffold/logs/MATD3_cbf_fulltest_0628_142740.log` |

完整训练命令：

```bash
/root/autodl-tmp/venvs/scaffold/bin/python train_main_aaai.py \
  --algorithm MATD3_cbf \
  --env_name coverage \
  --scenario_name coverage_0 \
  --max_train_episodes 200 \
  --episode_limit 180 \
  --batch_size 1024 \
  --train_freq 100 \
  --evaluate_freq 20 \
  --evaluate_nums 5 \
  --save_model_freq 50
```

## 6. 实验结果汇总

本次 `data_train` 下 CSV 均可读取。每个指标包含 50 个样本：共 10 轮 evaluation，每轮 `evaluate_nums=5`。

| 指标 | 初始值 | 最终值 | 最好值 | 平均值 | 简要说明 |
| -- | --: | --: | --: | --: | ---- |
| reward | 247.443 | 178.188 | 2165.385 | 405.033 | 越大越好；整体有较高波动，后期出现高奖励评估样本。 |
| coverage | 0.700 | 0.950 | 1.000 | 0.887 | 越大越好；覆盖率整体较高，最高达到完整覆盖。 |
| collision | 0.000 | 0.017 | 0.000 | 0.038 | 越小越好；平均碰撞率较低，但中间有波动。 |
| outRange | 0.000 | 0.072 | 0.000 | 0.028 | 越小越好；多数评估较稳定，部分评估存在出界。 |
| done_steps | 180.000 | 180.000 | 42.000 | 158.680 | 越小越好；最低 42 步完成覆盖，但平均仍接近 episode 上限。 |

`log.txt` 中每次 evaluation 关键信息如下：

```text
Episodes: 0.0k, Steps: 3455, Rew: 236.85, Cov:0.76, Col:0.033, Out: 0.000, States: 180
Episodes: 0.0k, Steps: 6703, Rew: -35.31, Cov:0.74, Col:0.027, Out: 0.136, States: 180
Episodes: 0.1k, Steps: 9882, Rew: 204.83, Cov:0.65, Col:0.021, Out: 0.000, States: 180
Episodes: 0.1k, Steps: 13245, Rew: 296.09, Cov:0.92, Col:0.075, Out: 0.023, States: 169
Episodes: 0.1k, Steps: 16318, Rew: 282.73, Cov:0.93, Col:0.058, Out: 0.007, States: 180
Episodes: 0.1k, Steps: 19267, Rew: 500.76, Cov:0.96, Col:0.027, Out: 0.037, States: 147
Episodes: 0.1k, Steps: 22161, Rew: 694.46, Cov:0.98, Col:0.042, Out: 0.000, States: 126
Episodes: 0.2k, Steps: 24877, Rew: 657.44, Cov:1.00, Col:0.040, Out: 0.000, States: 127
Episodes: 0.2k, Steps: 27566, Rew: 980.51, Cov:0.99, Col:0.039, Out: 0.000, States: 123
Episodes: 0.2k, Steps: 30313, Rew: 231.98, Cov:0.94, Col:0.018, Out: 0.080, States: 173
```

## 7. 实验现象分析

本次 200 episodes 完整流程测试成功跑通。reward 在 evaluation 日志中从 236.85 波动到最高阶段均值 980.51，整体表现为有提升但不稳定。CSV 样本中最高 reward 为 2165.385，说明某些评估 episode 能获得较高回报。

coverage 从初始 0.70 到最终 0.95，最高达到 1.00，平均为 0.887。整体看 coverage 有明显提升趋势，后半段多次达到 0.96 以上。

collision 平均为 0.038，最终为 0.017，整体较低，但 evaluation 日志中仍有 0.075 等波动值。outRange 平均为 0.028，多数阶段为 0，但最终 evaluation 出现 0.080，说明出界约束还不完全稳定。

done_steps 平均为 158.68，最低达到 42，说明有样本能够较快完成覆盖，但最终值仍为 180，表示最终单个评估样本未在 episode_limit 内完成全覆盖。200 episodes 足以验证完整流程、结果保存和初步趋势，但不足以证明算法最终有效性或稳定性。下一步需要更长训练和多随机种子对比。

## 8. 当前代码的注意事项

- 默认 `max_train_episodes=100000`，不能直接运行默认参数。
- 当前历史模型路径在 `train_main_aaai.py` 中硬编码加载。
- Codex 执行命令时必须使用 `/root/autodl-tmp/venvs/scaffold/bin/python`，不能使用裸 `python`。
- smoke test 只能验证入口、GPU、模型加载和保存流程。
- 小规模训练能验证 replay buffer 采样和网络更新流程，但当前代码没有打印 loss/update 日志。
- 完整流程测试能初步观察 reward、coverage、collision、outRange 趋势，但不能替代正式科研长训。
- 正式科研实验需要固定随机种子、保存配置、跑多组对比，并记录每次实验的完整命令和结果目录。

## 9. 下一步建议

- 跑更长 episode 数，例如 1000 或 3000。
- 对比 `MATD3_aaai` 和 `MATD3_cbf`。
- 对比 `safe_control=False` 和 `safe_control=True`。
- 对比不同障碍物数量、POI 数量、奖励权重。
- 增加每次实验自动保存 config 的功能。
- 增加训练 update/loss 日志，明确记录 critic loss、actor loss 和 middle 网络更新次数。
- 生成 reward、coverage、collision、outRange 曲线图，便于观察趋势和波动。
