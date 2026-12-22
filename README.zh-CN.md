# Maya · Inkling 2 Mini Kaggle 部署项目

**在 Kaggle Notebook 上使用 Maya 部署并运行 Inkling 2 Mini 模型。**

本项目提供一套开箱即用的 Jupyter Notebook 部署流程，通过 Hugging Face 下载预编译的 Maya 程序包，在 Kaggle 环境中启动 Inkling 2 Mini 推理服务，并使用 Cloudflare Tunnel 实现公网访问。

整个流程包括程序包下载、环境部署、推理服务启动、公网穿透、日志查看和进程关闭。

## 一、项目功能

- **自动下载**：从 Hugging Face 下载预编译的 Maya 程序包。
- **自动解压**：将程序包解压到 Kaggle 工作目录。
- **模型推理**：通过 Maya 启动 Inkling 2 Mini。
- **后台运行**：推理服务在后台运行，不占用 Notebook 单元格。
- **公网穿透**：通过 Cloudflare Quick Tunnel 暴露推理 API。
- **日志查看**：分别查看 Maya 和 Cloudflare Tunnel 运行日志。
- **进程管理**：提供独立的服务关闭和穿透关闭代码单元格。

## 二、项目结构

```text
maya-inkling2-kaggle/
│
├── README.md
└── maya_inkling2_mini_kaggle.ipynb
```

## 三、运行环境

| 项目 | 配置 |
|---|---|
| 运行平台 | Kaggle Notebook |
| 推理框架 | Maya |
| 推理模型 | Inkling 2 Mini |
| Python | Kaggle Python 环境 |
| 模型下载 | Hugging Face |
| 公网穿透 | Cloudflare Tunnel |
| 推理端口 | 8088 |

需要注意：实际 GPU 兼容性取决于 Maya 程序包及其底层推理引擎的支持情况。

## 四、快速开始

### 1. 打开 Notebook

下载本仓库中的：

`maya_inkling2_mini_kaggle.ipynb`

上传至 Kaggle Notebook，启用 Internet 和适用的 GPU 运行环境。

### 2. 下载 Maya 程序包

Notebook 自动安装 Hugging Face Hub：

```python
%pip install -U huggingface_hub
```

从 Hugging Face 下载程序包：

```bash
hf download sfewr/mine \
  maya-inkling2-mini-kaggle.tar.gz \
  --repo-type model \
  --local-dir /kaggle/working
```

解压：

```bash
!tar -xvf /kaggle/working/maya-inkling2-mini-kaggle.tar.gz \
  -C /kaggle/working
```

解压后，Maya 默认位于：

```text
/kaggle/working/maya
```

### 3. 启动 Inkling 2 Mini

进入 Maya 目录：

```python
import os
import subprocess

os.chdir("/kaggle/working/maya")
```

后台启动推理服务：

```python
log_path = "/kaggle/working/maya_remote.log"
log = open(log_path, "w")

proc = subprocess.Popen(
    [
        "python3",
        "tools/maya_remote.py",
        "inkling-2-mini",
        "--port", "8088"
    ],
    stdout=log,
    stderr=subprocess.STDOUT,
    start_new_session=True
)

print("Maya 后台进程已启动")
print("PID:", proc.pid)
print("日志:", log_path)
```

默认使用 `inkling-2-mini` 配置，监听本地 `8088` 端口。

### 4. 启动 Cloudflare 公网穿透

Notebook 自动下载 Cloudflared：

```text
https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
```

启动穿透：

```bash
cloudflared tunnel \
  --url http://127.0.0.1:8088 \
  --no-autoupdate
```

Notebook 会自动读取 Cloudflared 日志，提取生成的公网地址。

公网地址示例：

```text
https://example-name.trycloudflare.com
```

将生成的地址作为推理服务的公网 Base URL。

注意：具体 API 请求路径、模型名称和鉴权方式，以 Maya 实际启动的服务为准。

## 五、日志管理

Notebook 提供独立的日志查看单元格。

| 服务 | 日志路径 |
|---|---|
| Maya 推理服务 | `/kaggle/working/maya_remote.log` |
| Cloudflare Tunnel | `/kaggle/working/cloudflared.log` |

当模型下载、初始化或推理服务启动失败时，可以通过 Maya 日志排查问题。

当公网地址无法生成或 Tunnel 连接失败时，可以通过 Cloudflared 日志排查问题。

## 六、关闭服务

Notebook 提供两个独立的关闭单元格。

**1. 关闭 Cloudflare Tunnel**

停止公网穿透进程。

**2. 关闭 Maya 推理服务**

停止 Maya 后台推理进程，并检查 `8088` 端口是否释放。

建议关闭顺序：先关闭 Cloudflare Tunnel，再关闭 Maya 推理服务。

## 七、GPU 使用说明

本项目当前使用 Maya 的默认 GPU 配置。

如果需要使用多张 GPU，需要确认当前 Maya 版本和 Inkling 2 Mini 底层推理引擎是否支持对应的 GPU 分配方式。

需要区分：

- 多 GPU 分层加载：将模型不同层分配到不同 GPU。
- 按比例分配：例如 GPU 0 与 GPU 1 按 6:4 分配模型权重。

支持多 GPU 加载不代表一定支持精确的 6:4 权重分配。本项目目前不保证该功能。

## 八、注意事项

1. Kaggle Notebook 有运行时间和资源限制，运行时结束后后台服务可能被终止。
2. Cloudflare Quick Tunnel 提供的是临时公网地址，重启后地址可能发生变化。
3. 公网 URL 应妥善保管，避免未经授权的访问。
4. 如果推理服务没有配置 API Key，获得公网地址的人可能直接访问服务。
5. 模型下载和使用需要遵守 Hugging Face 仓库及模型本身的许可协议。
6. 本项目提供部署自动化，不包含 Maya 原始源码及模型权重。

## 九、相关项目

- [Maya 推理框架](https://github.com/)
- [Hugging Face](https://huggingface.co/)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

## 十、项目定位

本项目旨在简化 Maya 在 Kaggle Notebook 环境中的部署过程，让用户能够通过 Notebook 完成：

**下载 → 解压 → 启动推理 → 公网穿透 → 日志管理 → 关闭服务**

欢迎提交 Issue 和改进建议。
