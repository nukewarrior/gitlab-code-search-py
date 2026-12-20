<div align="center">
  <h1>GitLab Code Search</h1>
  <p>按关键字检索你有权访问的 GitLab 项目，把代码或提交消息命中导出成 Excel、CSV 或 JSON。</p>
  <p><a href="https://github.com/nukewarrior/gitlab-code-search-py/releases/latest">下载可执行文件</a> · <a href="#quick-start">快速开始</a> · <a href="#search-options">搜索选项</a> · <a href="#web-ui">Web 界面与 Docker</a></p>
</div>

默认只搜目标项目的默认分支。需要时也能跨项目、跨分支检索。偶尔查一次用命令行；想在浏览器里提交任务、下载结果，再启动 `serve`。

<a name="quick-start"></a>

## 快速开始

从 [GitHub Releases](https://github.com/nukewarrior/gitlab-code-search-py/releases/latest) 下载与你的系统匹配的**可执行文件**，不用另外装 Python，也不用下载 Source code。

| 系统 | 下载文件 |
| --- | --- |
| macOS（Apple Silicon） | `gcs-macos-arm64` |
| macOS（Intel） | `gcs-macos-x86_64` |
| Linux（x86_64） | `gcs-linux-x86_64` |
| Windows（x86_64） | `gcs-windows-x86_64.exe` |

**先跑一个项目。** 需要一个能读取目标项目、设有到期时间的 GitLab 个人访问令牌（PAT）。优先用 [`read_api`](https://docs.gitlab.com/security/tokens/access_token_scopes/)，不用在一开始就给完整读写 API 权限。命令里的项目 URL 和关键字换成你自己的。

macOS / Linux：在下载文件所在目录打开终端。下面以 Apple Silicon 为例，其他系统替换第一行文件名。

```bash
GCS=./gcs-macos-arm64
chmod +x "$GCS"
"$GCS" --version
printf 'GitLab PAT: '; read -r -s GITLAB_TOKEN; printf '\n'
"$GCS" search -u 'https://gitlab.example.com/group/project' -t "$GITLAB_TOKEN" -w 'OrderService'
unset GITLAB_TOKEN
```

<details>
<summary>Windows PowerShell</summary>

同样在下载文件所在目录运行：

```powershell
$gcs = '.\gcs-windows-x86_64.exe'
& $gcs --version
$pat = Read-Host 'GitLab PAT' -AsSecureString
$token = [System.Net.NetworkCredential]::new('', $pat).Password
& $gcs search -u 'https://gitlab.example.com/group/project' -t $token -w 'OrderService'
Remove-Variable token, pat
```

</details>

有命中时，默认在**当前终端目录**生成 `YYYY_MM_DD_HH_MM.xlsx`。打开 Excel 就能看到关键字、分支、项目、文件、代码链接和命中内容。`--version` 打印程序内版本，它可能与 GitHub Release 标签不同。

<a name="search-options"></a>

## 按需要扩大搜索范围

在上面的 `search` 命令中替换或追加参数：

| 想做什么 | 参数 |
| --- | --- |
| 搜已获授权、PAT 可见的所有项目 | 把 `-u` 改成 GitLab 根地址，例如 `https://gitlab.example.com` |
| 搜指定分支 | `-b develop` |
| 搜全部分支 | `--all-branches`，会忽略 `-b` |
| 搜多个关键字 | `-w 'OrderService,InvoiceService'`，也可重复传 `-w` |
| 搜提交消息 | `--target commit`；代码和提交消息一起搜用 `--target code,commit` |
| 多种格式一起导出 | `--format xlsx,csv,json`，用相同时间戳命名 |
| 调整并发或隐藏进度 | 默认为 8 个 worker，可用 `--workers 4` 调低，`--no-progress` 关闭进度条 |

全分支和提交消息搜索可能明显更慢：提交消息需要按分支读取历史，再在本地匹配。包含提交消息命中的导出会增加结果类型和 commit 字段。没有命中时，先确认关键字、分支和项目 URL；如果 GitLab 返回 401/403，先检查令牌是否过期、授权范围和账号的项目访问权限。更多参数见 `search --help`。

<a name="web-ui"></a>

## Web 界面与 Docker

<details>
<summary>在本机运行 Web 界面</summary>

仍用下载的可执行文件。以 macOS / Linux 为例，先按快速开始设置 `GCS`，再输入作为**本应用初始管理员**的账号 PAT：

```bash
printf 'GitLab PAT: '; read -r -s GITLAB_TOKEN; printf '\n'
"$GCS" serve --workdir ./gcs_workspace --admin-token "$GITLAB_TOKEN" \
  --gitlab-url 'https://gitlab.example.com'
unset GITLAB_TOKEN
```

首次启动必须指定 GitLab 根地址。打开 [本机 Web 界面](http://127.0.0.1:8765/)，每位用户用自己的 GitLab PAT 登录。相同的 `--workdir` 绑定同一 GitLab 实例及初始管理员账号；更换令牌时仍要用原账号。旧版从 macOS Keychain 迁移后，旧 Web 会话会失效，重新登录即可。

</details>

<details>
<summary>用 Docker Compose 常驻运行</summary>

在仓库目录执行 `cp .env.example .env`，在本地 `.env` 中填写：

- `GCS_IMAGE`：可拉取的镜像，例如 `ghcr.io/nukewarrior/gitlab-code-search-py:latest`。
- `GCS_GITLAB_URL`：GitLab 根地址，首次启动必填。
- `GCS_ADMIN_TOKEN`：本应用初始管理员的 PAT。
- `GCS_WORKDIR_HOST`：宿主机上的私有持久化目录，映射到容器内 `/data`。

执行 `docker compose up -d`，再用 `docker compose logs -f gcs-serve` 查看启动日志。镜像的[发布流程](.github/workflows/release.yml)只构建 `linux/amd64`；Apple Silicon 使用 Docker 时走 amd64 模拟，有原生 CLI 需求请直接下载 Mac 版本。默认 Compose 会把 8765 发布到宿主机的网络接口，请先限制网络访问，不要直接暴露公网。

</details>

**权限与数据：** PAT 会随 API 请求发往你指定的 GitLab，搜索不会修改 GitLab 内容。CLI 示例在运行时读入 PAT，不要把真实值写进命令历史、截图或仓库；在共享机器上，进程参数仍可能被有权限的其他进程看到。`serve` 会在工作目录中保存登录 PAT、SQLite 数据和导出文件，限制该目录及 `.env` 的访问权限，不要分享或提交。令牌泄露后请在 GitLab 撤销或轮换。

## 从源码安装

<details>
<summary>Python 3.9+、本地打包和发布</summary>

在仓库根目录运行。以后把快速开始示例中的可执行文件路径换成对应的 `gcs` 路径即可。

```bash
# macOS / Linux
python3 -m venv .venv
.venv/bin/python -m pip install -e .
.venv/bin/gcs --version
```

```powershell
# Windows
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\gcs.exe --version
```

在 Mac 上本地打包：先在上述虚拟环境中执行 `.venv/bin/python -m pip install pyinstaller`，再运行 `./scripts/build_macos.sh`，产物是 `dist/gcs`。项目维护者推送 `v*` 标签会触发[发布工作流](.github/workflows/release.yml)：运行测试、构建并检查各平台可执行文件，再发布 GitHub Release 和 GHCR 镜像。

</details>

[MIT 许可证](LICENSE) · 本项目基于 [eryajf/gitlabCodeSearch](https://github.com/eryajf/gitlabCodeSearch) 改写为 Python，并扩展了跨分支搜索。
