# Asimov v1 — Locomotion RL

English | [中文](#中文说明)

## Introduction

**[Asimov v1](https://github.com/asimovinc/asimov-1)** is a humanoid robot whose
locomotion controller is trained with reinforcement learning. This repository
contains the training code, ported from
[AgiBot X1](https://github.com/AgibotTech/agibot_x1_train) and adapted to the
Asimov v1 model. It uses [Isaac Gym](https://developer.nvidia.com/isaac-gym) for
massively parallel training and [MuJoCo](https://mujoco.org/) for sim2sim
validation.

The current phase targets the **12-DOF lower body** (both legs, 6 DOF each); the
upper body is frozen as fixed joints in the URDF. The single registered task is
`asimov_stand`.

https://github.com/user-attachments/assets/e6d2554c-5ce3-45a5-b3ce-59663aeca470

## Start

### Install Dependencies

1. Create a Python 3.8 virtual environment:
   - `conda create -n asimov python=3.8 && conda activate asimov`
2. Install PyTorch 1.13 with CUDA 11.7:
   - `conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.7 -c pytorch -c nvidia`
3. Install NumPy 1.23:
   - `conda install numpy=1.23`
4. Install Isaac Gym (training only — not needed for MuJoCo inference):
   - Download Isaac Gym Preview 4 from https://developer.nvidia.com/isaac-gym.
   - `cd isaacgym/python && pip install -e .`
   - Verify with `cd examples && python 1080_balls_of_solitude.py`.
   - See `isaacgym/docs/index.html` for troubleshooting.
5. Install this package and its dependencies (MuJoCo, tensorboard, pygame, …):
   - Clone this repository.
   - `pip install -e .`

On a CUDA 11.7 training machine, prefix Isaac Gym commands with:

```bash
export LD_LIBRARY_PATH=/usr/local/cuda-11.7/lib64:$CONDA_PREFIX/lib:$CONDA_PREFIX/lib/python3.8/site-packages/torch/lib:$LD_LIBRARY_PATH
```

### Usage

#### Train

```bash
python -m asimov_rl.scripts.train --task=asimov_stand --run_name=<run_name> --headless
```

- Checkpoints are saved to
  `logs/asimov_stand/exported_data/<date_time><run_name>/model_<iteration>.pt`
  (`asimov_stand` is the `experiment_name` set in the config).
- Default `num_envs` is 4096; raise it on large GPUs (e.g. `--num_envs=8192`).
- Monitor training with `tensorboard --logdir=logs/asimov_stand`. Watch
  `rew_feet_air_time` (rising = the policy is stepping), `rew_tracking_lin_vel`,
  and mean episode length.

#### Play

```bash
python asimov_rl/scripts/play.py --task=asimov_stand --load_run=<date_time><run_name>
```

Visualizes a trained policy in Isaac Gym. `--checkpoint=-1` (or omitted) loads
the latest checkpoint.

#### Generate the JIT Model

```bash
python asimov_rl/scripts/export_policy_dh.py --task=asimov_stand --load_run=<date_time><run_name>
```

- Traces the actor + state estimator + long-history CNN into a single
  TorchScript module.
- Saved to `logs/asimov_stand/exported_policies/<date_time>/policy_dh.jit`.

#### Generate the ONNX Model

```bash
python asimov_rl/scripts/export_onnx_dh.py --task=asimov_stand --load_run=<date_time>
```

- Saved to `logs/asimov_stand/exported_policies/<date_time>`.

#### Parameter Descriptions

- `task`: Task name (always `asimov_stand`).
- `resume`: Resume training from a checkpoint.
- `experiment_name`: Name of the experiment to run or load.
- `run_name`: Name of the run.
- `load_run`: Name of the run to load. If `-1`: load the last run.
- `checkpoint`: Saved model checkpoint number. If `-1`: load the last checkpoint.
- `num_envs`: Number of parallel environments to create.
- `seed`: Random seed.
- `max_iterations`: Maximum number of training iterations.

### Add New Environments

1. Create a new folder under `asimov_rl/envs/`, then add a config file
   `<your_env>_config.py` and an environment file `<your_env>_env.py`, inheriting
   `LeggedRobotCfg` and `LeggedRobot` respectively.
2. Place the URDF, mesh, and MJCF files of the new robot under `resources/`.
   Configure the URDF path, PD gains, body names, `default_joint_angles`,
   `experiment_name`, etc. in `<your_env>_config.py`.
3. Register the new robot in `asimov_rl/envs/__init__.py`.

### sim2sim

Validate the exported policy in MuJoCo (CPU-only, **no Isaac Gym required** — runs
on a laptop / macOS):

```bash
python asimov_rl/scripts/sim2sim.py --task=asimov_stand --load_model=<date_time>
```

- `--load_model` is the timestamp folder under
  `logs/asimov_stand/exported_policies/` that contains `policy_dh.jit`.
- Loads the legs MJCF `sim-model/xmls/asimov_legs.xml`, which matches the training
  URDF exactly.
- On macOS, launch with the regular `python` (not `mjpython`), otherwise the
  pygame joystick and the MuJoCo viewer contend for the main thread.

### Usage of Joystick

A USB gamepad controls the velocity commands during `play.py` and `sim2sim.py`.
Without a gamepad, a fixed forward command is used (edit the
`x_vel_cmd, y_vel_cmd, yaw_vel_cmd` line near the top of the script). Gamepad
button 0 (Xbox A / PS X) resets the robot.

## Directory Structure

```
.
├── asimov_rl/                 # Main code package
│   ├── algo/                  # PPO, ActorCriticDH, state estimator, runner
│   ├── envs/
│   │   ├── base/              # legged_robot, base_task (shared)
│   │   └── asimov/            # asimov_stand_config.py, asimov_stand_env.py
│   ├── scripts/               # train / play / sim2sim / export_*
│   └── utils/                 # task_registry, terrain, helpers, logger
├── resources/robots/asimov_v1/
│   ├── urdf/asimov_v1.urdf       # full model
│   ├── urdf/asimov_v1_legs.urdf  # 12 active DOF (training)
│   └── meshes/                   # STL meshes
├── sim-model/xmls/            # MuJoCo MJCF (asimov.xml, asimov_legs.xml)
├── tools/                     # MJCF↔URDF conversion + diagnostic scripts
├── logs/<experiment_name>/    # Checkpoints, tensorboard, exported policies
├── setup.py
└── README.md
```

## 中文说明

### 简介

**[Asimov v1](https://github.com/asimovinc/asimov-1)** 是一款采用强化学习训练运动控制器的
人形机器人。本仓库为其训练代码，基于 [AgiBot X1](https://github.com/AgibotTech/agibot_x1_train)
移植并适配到 Asimov v1 模型：使用 [Isaac Gym](https://developer.nvidia.com/isaac-gym) 进行
大规模并行训练，使用 [MuJoCo](https://mujoco.org/) 做 sim2sim 验证。

当前阶段聚焦 **12 自由度下肢**（双腿各 6 DOF），上半身在 URDF 中冻结为固定关节。唯一注册
的任务为 `asimov_stand`。

### 快速开始

#### 安装依赖

1. 创建 Python 3.8 虚拟环境：
   - `conda create -n asimov python=3.8 && conda activate asimov`
2. 安装 PyTorch 1.13（CUDA 11.7）：
   - `conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.7 -c pytorch -c nvidia`
3. 安装 NumPy 1.23：
   - `conda install numpy=1.23`
4. 安装 Isaac Gym（仅训练需要，MuJoCo 推理不需要）：
   - 从 https://developer.nvidia.com/isaac-gym 下载 Isaac Gym Preview 4。
   - `cd isaacgym/python && pip install -e .`
   - 用 `cd examples && python 1080_balls_of_solitude.py` 验证。
   - 排障见 `isaacgym/docs/index.html`。
5. 安装本包及其依赖（MuJoCo、tensorboard、pygame 等）：
   - 克隆本仓库。
   - `pip install -e .`

在 CUDA 11.7 训练机上，每条 Isaac Gym 命令前加：

```bash
export LD_LIBRARY_PATH=/usr/local/cuda-11.7/lib64:$CONDA_PREFIX/lib:$CONDA_PREFIX/lib/python3.8/site-packages/torch/lib:$LD_LIBRARY_PATH
```

### 使用

#### 训练

```bash
python -m asimov_rl.scripts.train --task=asimov_stand --run_name=<run_name> --headless
```

- 模型保存在
  `logs/asimov_stand/exported_data/<时间戳><run_name>/model_<迭代>.pt`
  （`asimov_stand` 即配置中的 `experiment_name`）。
- `num_envs` 默认 4096；大显存 GPU 可调高（如 `--num_envs=8192`）。
- 用 `tensorboard --logdir=logs/asimov_stand` 监控训练，关注
  `rew_feet_air_time`（上升说明策略在迈步）、`rew_tracking_lin_vel` 以及平均
  episode 长度。

#### 可视化（Play）

```bash
python asimov_rl/scripts/play.py --task=asimov_stand --load_run=<时间戳><run_name>
```

在 Isaac Gym 中可视化已训练策略。`--checkpoint=-1`（或不指定）加载最新 checkpoint。

#### 导出 JIT 模型

```bash
python asimov_rl/scripts/export_policy_dh.py --task=asimov_stand --load_run=<时间戳><run_name>
```

- 将 actor + 状态估计器 + 长历史 CNN 追踪（trace）为单个 TorchScript 模块。
- 保存到 `logs/asimov_stand/exported_policies/<时间戳>/policy_dh.jit`。

#### 导出 ONNX 模型

```bash
python asimov_rl/scripts/export_onnx_dh.py --task=asimov_stand --load_run=<时间戳>
```

- 保存到 `logs/asimov_stand/exported_policies/<时间戳>`。

#### 参数说明

- `task`：任务名（固定为 `asimov_stand`）。
- `resume`：从 checkpoint 续训。
- `experiment_name`：运行或加载的实验名。
- `run_name`：本次运行名。
- `load_run`：要加载的运行名。为 `-1` 时加载最近一次运行。
- `checkpoint`：保存的模型 checkpoint 编号。为 `-1` 时加载最新 checkpoint。
- `num_envs`：创建的并行环境数。
- `seed`：随机种子。
- `max_iterations`：最大训练迭代数。

### 添加新环境

1. 在 `asimov_rl/envs/` 下新建文件夹，并创建配置文件 `<your_env>_config.py` 与环境文件
   `<your_env>_env.py`，分别继承 `LeggedRobotCfg` 与 `LeggedRobot`。
2. 将新机器人的 URDF、mesh、MJCF 文件放入 `resources/`，并在 `<your_env>_config.py`
   中配置 URDF 路径、PD 增益、body 名称、`default_joint_angles`、`experiment_name` 等。
3. 在 `asimov_rl/envs/__init__.py` 中注册新机器人。

### sim2sim

在 MuJoCo 中验证导出的策略（纯 CPU，**无需 Isaac Gym**，可在笔记本 / macOS 运行）：

```bash
python asimov_rl/scripts/sim2sim.py --task=asimov_stand --load_model=<时间戳>
```

- `--load_model` 是 `logs/asimov_stand/exported_policies/` 下包含 `policy_dh.jit`
  的时间戳文件夹名。
- 加载腿部 MJCF `sim-model/xmls/asimov_legs.xml`，它与训练用 URDF 完全一致。
- macOS 用普通 `python` 启动（不是 `mjpython`），否则 pygame 手柄与 MuJoCo viewer
  会争抢主线程。

### 手柄使用

运行 `play.py` 与 `sim2sim.py` 时，USB 手柄控制速度指令。无手柄时使用固定前进指令
（修改脚本顶部的 `x_vel_cmd, y_vel_cmd, yaw_vel_cmd` 一行）。手柄按钮 0（Xbox A / PS X）
复位机器人。

### 目录结构

```
.
├── asimov_rl/                 # 主代码包
│   ├── algo/                  # PPO、ActorCriticDH、状态估计器、runner
│   ├── envs/
│   │   ├── base/              # legged_robot、base_task（共享）
│   │   └── asimov/            # asimov_stand_config.py、asimov_stand_env.py
│   ├── scripts/               # train / play / sim2sim / export_*
│   └── utils/                 # task_registry、terrain、helpers、logger
├── resources/robots/asimov_v1/
│   ├── urdf/asimov_v1.urdf       # 完整模型
│   ├── urdf/asimov_v1_legs.urdf  # 12 个有效 DOF（训练用）
│   └── meshes/                   # STL 网格
├── sim-model/xmls/            # MuJoCo MJCF（asimov.xml、asimov_legs.xml）
├── tools/                     # MJCF↔URDF 转换 + 诊断脚本
├── logs/<experiment_name>/    # checkpoint、tensorboard、导出策略
├── setup.py
└── README.md
```

## References

- [asimovinc/asimov-1](https://github.com/asimovinc/asimov-1) — Asimov v1 robot project
- [leggedrobotics/legged_gym](https://github.com/leggedrobotics/legged_gym) — Isaac Gym environments for legged robots
- [leggedrobotics/rsl_rl](https://github.com/leggedrobotics/rsl_rl) — fast GPU implementation of RL algorithms
- [roboterax/humanoid-gym](https://github.com/roboterax/humanoid-gym) — Humanoid-Gym, RL with zero-shot sim2real ([arXiv:2404.05695](https://arxiv.org/abs/2404.05695))
- [AgibotTech/agibot_x1_train](https://github.com/AgibotTech/agibot_x1_train) — upstream AgiBot X1 training code this project is ported from
