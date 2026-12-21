# Agent 沙箱

> 更新：2026-12-21  
> 标签：`agent` `sandbox`

## 速记

- 沙箱是**操作系统级的进程边界**，不是 Docker 容器。
- macOS 用 **Seatbelt**；Linux 用 **bubblewrap / Landlock**。
- 沙箱决定“运行后能碰什么”，审批决定“运行前要不要问”。
- 只包 shell ≠ 包住所有文件工具。
- 要隔离整个 agent 或不可信代码：容器、VM、sandbox runtime。

## 一句话理解

Agent 沙箱，是在 agent 执行工具时限制它启动的进程：能写哪些文件、能否联网、能看到哪些进程。

它不是 Docker 那种完整环境隔离，而是给**单个进程及其子进程**套一层策略。

## 三种常见 OS 原语

| 原语 | 平台 | 是什么 | 典型入口 |
| --- | --- | --- | --- |
| Seatbelt | macOS | 内核按策略过滤进程操作 | `sandbox-exec -p '<SBPL>'` |
| bubblewrap | Linux | namespace + bind mount，构造独立文件系统视图 | `bwrap` |
| Landlock | Linux | 内核 LSM，进程自己收紧权限 | syscall / liblandlock / CLI |

补充：

- 三者都共享宿主内核，不是镜像，不需要 daemon，也没有独立 rootfs。
- 三者的作用对象主要是**进程**：能包住 agent 启动的 shell 子进程；不能直接包住 agent 进程内部直接调用的 `write_file()`。
- 读取通常比较宽，写入和网络限制取决于具体实现。
- Windows 上：Codex 使用 MXC，DSH 使用受限令牌 + ACL，不是本文重点。

## 为什么不是 Docker

Docker/容器在更上层：镜像、rootfs、namespace、资源管理、网络等一整套环境。

Seatbelt / bubblewrap / Landlock 是更底层的**进程边界**，可以单独使用，也可以放在容器里面做第二层限制。

常见组合：

```text
容器 / VM（外层环境隔离）
  └─ Seatbelt / bubblewrap（容器内的进程级沙箱）
```

## 产品里的“沙箱模式”

沙箱和审批是两层：

- **沙箱**：这条命令运行后能访问什么；
- **审批**：这条命令运行前要不要询问用户。

| 产品 | 沙箱主要覆盖 | 备注 |
| --- | --- | --- |
| Codex | 本地命令；`apply_patch` 也走文件系统策略 | `workspace-write` 默认关闭网络；审批策略单独配置 |
| Claude Code | 内置 Bash 沙箱只包 Bash / PowerShell / Monitor 等 shell 工具 | Read / Edit / Write、MCP、hooks 不在 Bash 沙箱里；整进程隔离要用 sandbox runtime 或容器/VM |
| DeepSeek Harness | shell / PTC / agent terminal 进程 + 文件工具路径检查 | 沙箱模式只管文件影响；网络不在保证范围 |

## DSH 的三档权限

| UI | sandbox mode | approval | 效果 |
| --- | --- | --- | --- |
| 仅可查看 | `read-only` | `ask` | 不能写文件；仍可读，仍可联网 |
| 工作区内修改 | `workspace-write` | `ask` | 只能写工作区 + 临时目录；仍可读，仍可联网 |
| 完全权限 | `danger-full-access` | `never` | 不加沙箱；不再弹审批 |

注意几个容易误解的点：

- “仅可查看”不是绝对只读：模型请求更宽权限时会走审批，批准后当次调用可以突破。
- “完全权限”不是自动批准所有请求：它只是不弹审批，需要审批的请求会被拒绝。
- DSH 这三档**不控制网络**；`web_fetch` 在所有模式下都可用。
- 完全权限仍受操作系统用户权限限制，不是 root。
- 手动打开的 user terminal 不受 agent 沙箱限制；agent 打开的终端才受限制。

## 最小命令示例

macOS：

```bash
mkdir -p /private/tmp/agent-work

sandbox-exec -p '(version 1) (allow default) (deny network*) (deny file-write*) (allow file-write* (literal "/dev/null") (subpath "/private/tmp/agent-work"))' \
  /bin/bash -c 'echo hi > /private/tmp/agent-work/hello.txt'
```

Linux：

```bash
mkdir -p /tmp/agent-work

bwrap --ro-bind / / --dev /dev --unshare-pid --proc /proc --unshare-net \
  --tmpfs /tmp --bind /tmp/agent-work /tmp/agent-work \
  --chdir /tmp/agent-work -- /bin/bash -c 'echo hi > hello.txt'
```

## 记忆点

- 沙箱不是 Docker，是进程级边界。
- macOS → Seatbelt；Linux → bubblewrap / Landlock。
- 沙箱管“能做什么”，审批管“要不要问”。
- shell 沙箱不覆盖进程内的文件工具。
- 不可信代码、无人值守：容器 / VM / sandbox runtime 更稳。

## 参考

- [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/)
- [Claude Code: Bash sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Claude Code: Choose a sandbox environment](https://code.claude.com/docs/en/sandbox-environments)
