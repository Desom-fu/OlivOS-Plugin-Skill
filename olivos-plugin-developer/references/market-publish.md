# 发布到 OlivOS 插件市场（OlivOSPluginHub）

只在用户要把插件「挂上插件市场 / 上架 / 更新版本 / 写 `olivos-plugin.json` 或 `entry.json` / 配 Release 自动同步」时读这一页。它不是插件运行时的规范，而是市场登记端的要求。

市场规则随时可能更新，动任何市场文件之前以 `https://github.com/OlivOS-Team/OlivOSPluginHub` 的当前内容为准：先读 `README.md`、`schemas/plugin-manifest.schema.json`、`schemas/registry-entry.schema.json`、`config/runtime-packages.json` 和 `scripts/validate_entry.py`。不要凭记忆编字段、枚举值、长度上限或报错文本。

## 流程总览

市场仓库只做登记，不存源码也不存 `.opk`。一个插件上架需要三样东西：

1. 插件仓库根目录（或指定路径）有一份 `olivos-plugin.json`；
2. 插件仓库发一个 Release，附件是裸 `<namespace>.opk`；
3. 向 `OlivOS-Team/OlivOSPluginHub` 提一个 PR，只新增 `plugins/<namespace>/entry.json`。

市场官网 `https://plugin.olivos.run/`（备用站 `https://plugins.olivos.run/`）。PR 合并后索引会自动重建，最迟按市场仓库每天北京时间 04:00 的定时刷新兜底。

## `namespace` 六处一致

`namespace` 是插件在市场里的唯一标识，以下六处必须逐字符一致（大小写敏感）：

- 插件目录名（例如 `MyPlugin/`）
- `.opk` 文件名去掉后缀（`MyPlugin.opk`）
- `app.json` 的 `namespace`
- `olivos-plugin.json` 的 `namespace`
- 市场仓库里的目录 `plugins/MyPlugin/`
- `entry.json` 的 `namespace`

`namespace` 必须是合法 Python 标识符（字母/下划线开头，后接字母数字下划线，长度 ≤ 128），不能是 Python 关键字，不能是 Windows 保留设备名（`CON`、`NUL`、`COM1` 等），不能含中文或非 ASCII。新插件一律用纯英文。

## 1. 前置条件

- 插件仓库必须是 **公开的 GitHub 仓库**。市场 CI 会匿名拉取 `olivos-plugin.json` 和 `.opk`；私有仓库直接 404。Gitee、GitLab、自建 Git 一律过不了校验。
- 本仓库需要有 `app.json`、`__init__.py`、`main.py` 及实际用到的模块/资源。多插件仓库要把每个插件放进子目录，并在 `entry.json` 里写实际的 `manifest_path`。
- `.opk` 用本 skill 的 `scripts/package_opk.py` 打包，不要手工压完就交：

  ```bash
  python scripts/package_opk.py <plugin-dir> -o dist --sha256
  python -m zipfile -l <plugin-dir>.opk
  ```

  `.opk` 是 ZIP，根目录必须直接是 `app.json`、`main.py`、`__init__.py`，不能套外层文件夹；不能有 `__pycache__`、`.git`、旧 `.opk`/`.zip`、反斜杠路径、大小写冲突成员、符号链接、加密成员、路径穿越；单文件 ≤ 100 MiB。`.exe` / `.dll` / `.pyd` / `.bat` / `.ps1` 会被列为告警并进入人工复核，非必要不要携带。

## 2. 核对 `app.json`

必须是 UTF-8 无 BOM 的严格 JSON（无注释、无尾逗号、无 `NaN` / `Infinity`），必填：

| 字段 | 要求 |
| --- | --- |
| `namespace` | 见上面六处一致 |
| `name` | 非空字符串 |
| `author` | 非空字符串 |
| `version` | 非空字符串，如 `"1.0.0"` |
| `svn` | 非负整数，每次发版必须递增；客户端判断更新只看 `svn` |
| `compatible_svn` | 非负整数，必须兼容当前 OlivOS 核心的 SVN |

发新版时 `version` 和 `svn` 两个都要改，只改 `version` 客户端不会提示更新。

## 3. 写 `olivos-plugin.json`

完整示例（字段以 Schema 为准）：

```json
{
  "$schema": "https://plugin.olivos.run/api/v1/feed/schemas/plugin-manifest.schema.json",
  "schema_version": 1,
  "namespace": "MyPlugin",
  "summary": "群聊与私聊关键词自动问候插件，支持自定义回复语与冷却时间",
  "description": "可选的详细说明，最多 8000 字符。",
  "category": "utility",
  "tags": ["工具", "问候"],
  "license": "MIT",
  "homepage": "https://github.com/ExampleAuthor/MyPlugin",
  "repository": "https://github.com/ExampleAuthor/MyPlugin",
  "docs": "https://github.com/ExampleAuthor/MyPlugin#readme",
  "issues": "https://github.com/ExampleAuthor/MyPlugin/issues",
  "compatibility": {
    "min_olivos_svn": 190,
    "min_olivos_version": "1.0.0"
  },
  "dependencies": {
    "plugins": [],
    "optional_plugins": [],
    "conflicts": [],
    "python": [
      {"package": "requests"}
    ]
  },
  "release": {
    "asset_name": "MyPlugin.opk"
  }
}
```

必填：`schema_version`（1）、`namespace`、`summary`、`category`、`license`、`repository`、`release.asset_name`。

- `summary`：10–120 字符、单行纯文本，不能含换行符。
- `category`：`core` / `trpg` / `utility` / `entertainment` / `admin` / `adapter` / `protocol` / `webui` / `other`。
- `tags`：≤ 8 个、不重复，每个 ≤ 24 字符，只允许小写字母、数字、中文、连字符 `-`，不能以 `-` 开头。
- `license`：SPDX 标识（如 `MIT`、`AGPL-3.0-only`）或 `Proprietary`；不能带空格。
- `repository`：公开 GitHub 仓库地址（`https://github.com/<owner>/<repo>`），必须是 https。
- 所有 URL 字段（`homepage` / `docs` / `issues` / `forum_url` 等）只允许 `https://`。
- `release.asset_name`：必须是 `<namespace>.opk`，且与 Release 附件名一致。
- `description` ≤ 8000 字符；`maintainers`、`icon`、`screenshots` 等可选字段按 Schema。
- Schema 开了 `additionalProperties: false`：`name`、`author`、`version`、`svn` 等从 `.opk` 的 `app.json` 读取，不要抄进 `olivos-plugin.json`。
- 放在仓库根目录时默认 `manifest_path` 为 `olivos-plugin.json`；放进子目录时必须在 entry 里写相对路径。

### `dependencies.python`

OlivOS 打包版不会在用户机上 `pip install`。一期准入只允许 Python 标准库 + `config/runtime-packages.json` 白名单里的内置库（如 `Flask`、`Werkzeug`、`gevent`、`Pillow`、`psutil`、`pystray`、`requests`、`urllib3`、`certifi`、`aiohttp`、`httpx`、`APScheduler`、`lxml`、`pyyaml`、`openpyxl`、`cryptography` 等，完整列表以仓库文件为准）。

- 用到白名单库就写入 `dependencies.python`，每项是对象 `{"package": "requests"}`；包名与 import 名不同时补 `import_name`（如 `Pillow` → `PIL`、`pyyaml` → `yaml`）。
- 白名单之外的必需第三方库（顶层 import，比如 `numpy`）会被 CI 直接拒绝，只能改用标准库或白名单库替代。
- 非核心的可选功能才可以用 `try ... except ImportError:` 包住，并在对应项加 `"optional": true`；CI 只警告不阻断。
- 这是「一期」规则，开发者群口径后续会允许非白名单第三方库；写文档/回答时可以提这个前瞻，但不要写成已经生效。

## 4. 发 Release

- 在插件仓库发正式 Release（不能是草稿），Tag 推荐 `v1.0.0`，附上 `<namespace>.opk`。
- 附件原名必须是 `<namespace>.opk`，不要上传 `xxx.opk.zip`（论坛附件才要求把 opk 套一层 zip，市场只收裸 opk）。
- `release.asset_name`、`entry.json` 里的 `asset_name`、`download_url` 的文件名都要对应这份附件。
- 下载地址规律：`https://github.com/<owner>/<repo>/releases/download/<tag>/<namespace>.opk`。
- Release 页面显示的 `14.2 KB` 是约数，不能拿来填 `size`。

## 5. 算最终 `.opk` 的 `sha256` 和 `size`

必须对最终上传的同一个 `.opk` 文件计算，重新打过包（哪怕代码没变，时间戳变了）就要重算：

```powershell
(Get-FileHash .\MyPlugin.opk -Algorithm SHA256).Hash.ToLower()
(Get-Item .\MyPlugin.opk).Length
```

```bash
shasum -a 256 MyPlugin.opk && stat -f%z MyPlugin.opk     # macOS
sha256sum MyPlugin.opk && stat -c %s MyPlugin.opk         # Linux
```

`sha256` 必须是 64 位小写十六进制，`size` 是精确字节整数字符串（JSON 数字，不加引号、不带单位）。

## 6. 写 `plugins/<namespace>/entry.json`

在你自己 fork 的 `OlivOSPluginHub` 里新建该文件（GitHub 网页输入 `plugins/MyPlugin/entry.json` 会自动建目录，注意大小写与 `namespace` 一致）。社区投稿模板：

```json
{
  "$schema": "../../schemas/registry-entry.schema.json",
  "schema_version": 1,
  "namespace": "MyPlugin",
  "repository": "https://github.com/ExampleAuthor/MyPlugin",
  "manifest_path": "olivos-plugin.json",
  "manifest_ref": "v1.0.0",
  "trust_tier": "community",
  "sync_policy": "pinned",
  "status": "active",
  "default_channel": "stable",
  "releases": [
    {
      "channel": "stable",
      "tag": "v1.0.0",
      "version": "1.0.0",
      "svn": 1,
      "asset_name": "MyPlugin.opk",
      "download_url": "https://github.com/ExampleAuthor/MyPlugin/releases/download/v1.0.0/MyPlugin.opk",
      "size": 12345,
      "sha256": "把真实的 64 位小写 sha256 填在这里",
      "changelog": "初始版本"
    }
  ],
  "override": {
    "direct_mirrors": []
  },
  "review_note": ""
}
```

- `$schema` 固定 `../../schemas/registry-entry.schema.json`；`schema_version` 固定 `1`。
- `manifest_path` 是插件仓库里 `olivos-plugin.json` 的相对路径；`manifest_ref` 用本次 Release 的 tag 或 commit SHA，社区 `pinned` 条目不要写 `main` 等浮动分支。
- `trust_tier` 社区作者一律 `community`；`official` / `verified` 由维护者评定。`sync_policy` 社区一律 `pinned`；`auto_release` 只面向官方或受信任仓库。
- `status` 正常填 `active`；`default_channel` 一般 `stable`（测试版可用 `beta`）。
- `releases` 至少 1 条、最多 20 条，**最新版本排在数组最前面**；每条的 `version`、`svn`、`asset_name` 必须和 `.opk` 内 `app.json` 完全一致。`channel`/`tag`/`download_url`/`sha256` 必填，`size` 建议填，`changelog` ≤ 4000 字符。
- 市场仓库里只放 `entry.json`，不要把 `.opk` 传进 OlivOSPluginHub。

## 7. 本地校验

把市场仓库克隆到本地（含你的 `entry.json`），在仓库根目录运行：

```bash
python scripts/validate_entry.py plugins/MyPlugin/entry.json
```

需要 Python 3.10+，只用标准库，不需要安装依赖。它和 CI 跑的是同一套检查：拉取 `olivos-plugin.json`、下载 `.opk`、核对 Schema / SHA-256 / 体积 / OPK 结构 / BOM / AST 导入白名单 / 依赖图。

- `--json` 看完整机器可读报告；`--skip-asset` 可先跳过资产下载做快速排错（正式提 PR 前仍要完整跑）。
- 输出以 `共校验 1 个条目，错误 0 个` 且条目行为 `OK [...]` 为准；`WARN:` 也尽量消掉。
- 没有本地终端时，至少把 JSON 和命令交给用户自己跑，不要声称「应该能过」。

## 8. 提 PR

1. Fork `OlivOS-Team/OlivOSPluginHub`，在 fork 的 `main` 建 `plugins/<namespace>/entry.json`。
2. 开 PR 时核对：base 仓库 `OlivOS-Team/OlivOSPluginHub`、base `main`、head 你的 fork、compare 分支正确。
3. `Files changed` 里只能有 `plugins/<namespace>/entry.json` 这一个新增文件。
4. 等 `PR Check` 里的 `validate` 变绿，再由维护者人工审核合并。维护者要求修改时在同一个 fork 分支上继续提交，不要关 PR 重开。
5. 合并后查 `https://plugin.olivos.run/api/v1/feed/plugins/<namespace>.json`（或市场搜索）确认上线；同步延迟时等北京时间 04:00 的定时刷新。

## 9. 更新版本

1. 改 `app.json`：`version` 和 `svn` 同时递增。
2. 重新打包，发新 Release（推荐新 tag，例如 `v1.1.0`）。不要原地覆盖旧 tag 的附件：覆盖瞬间现有 `entry.json` 里的旧 `sha256`/`size` 就失效了；确实要覆盖时必须马上重算并更新条目。
3. 更新 `plugins/<namespace>/entry.json`：`manifest_ref` 改新 tag；`releases` 顶部插入新版本对象，历史版本保留（超过 20 条就删最老的）；必要时同步 fork 的最新 `main` 避免冲突。
4. 重新本地跑 `validate_entry.py` 并提 PR。PR 标题如 `Update MyPlugin to v1.1.0`。

## 10. 可选：作者仓库自动同步 CI

市场仓库提供可复用的作者工作流 `templates/plugin-repo/README.md` 与 `.github/workflows/market-sync.yml`（细节以市场仓库当前为准）。配置前先劝用户：一年只发一两次版没必要上这套 CI。

- 复制 `.github/workflows/market-sync.yml` 到插件仓库，在 `Settings → Secrets and variables → Actions` 新建 Secret `MARKET_TOKEN`（作者本人的 PAT：经典 PAT 勾 `public_repo`；fine-grained 需对 fork 的 Contents/Pull requests 读写并允许向上游提交 PR，跨仓 403/422 时换经典 PAT）。不能用仓库自带的 `GITHUB_TOKEN`，它不能给其他仓库开 PR。
- 推荐在发布 job 后直接接可复用工作流 `OlivOS-Team/OlivOSPluginHub/.github/workflows/author-market-sync.yml@main`，传 `tag`、`manifest_path`（多插件仓库加 `namespace`）和 `MARKET_TOKEN`。原因：用默认 `GITHUB_TOKEN` 创建的 Release 不会触发其他 workflow 的 `release: published`。
- 手动验证：Actions 里跑 `Sync plugin to OlivOS Plugin Market`，填 tag 并勾 `dry_run` 检查生成的 `entry.json`。
- `auto_release` 模式只给维护者评定的官方/受信任仓库，社区投稿不要填。

## 常见报错

| 报错 / 现象 | 实际原因 | 修法 |
| --- | --- | --- |
| `OPK SHA-256 与声明不一致` / `体积与声明不一致` | 算完哈希后又重打包；填了大写哈希；抄了网页 KB 约数；原地替换了旧 tag 附件 | 对最终上传的 `.opk` 重算小写 64 位 SHA-256 和精确字节整数 |
| `namespace 与所在目录名 / manifest / app.json 不一致` | 六处 `namespace` 有拼错或大小写不一致 | 逐字核对六处，全部一致 |
| `OPK 缺少根目录 app.json` / `缺少 main.py` | 目录外右键把整个文件夹压成套娃包 | 进插件目录全选内部文件再压，用 `python -m zipfile -l` 确认第一层是 `app.json` |
| `ZIP 成员名包含反斜杠` / `不允许套娃/嵌套 ZIP` | 旧版 PowerShell `Compress-Archive` 写反斜杠；包里混入旧 opk/zip | 清掉旧包，用 `package_opk.py` 或 7-Zip 选 `zip` 重打 |
| `app.json 含 UTF-8 BOM` / `非严格 JSON` | 编辑器或 PowerShell 写入 BOM；JSON 有注释、尾逗号、`NaN` | 以 UTF-8 无 BOM 保存，删注释/尾逗号 |
| `存在未列入内置白名单的必需三方库导入` | 顶层 import 了白名单外的库 | 换标准库/白名单库；非核心功能用 `try/except ImportError` 并标 `optional: true` |
| `第三方库导入 xxx 未在 dependencies.python 中声明`（警告） | 用了白名单库但没声明，或包名/import 名不一致 | 补 `dependencies.python`，必要时补 `import_name` |
| `必需前置插件 xxx 未在市场仓库中登记` / `循环依赖` | `dependencies.plugins` 指向未上架插件、拼错 namespace 或相互依赖 | 核对真实 namespace；未上架不能写必需前置；解开循环 |
| `manifest schema: summary` 校验失败 | 少于 10 或超过 120 字符，或含换行 | 改成 10–120 字符单行纯文本 |
| `repository / download_url / homepage 非法` | 用了 `http://`、含空格、非 GitHub 仓库 | 全改 https，仓库必须是公开 GitHub |
| `下载 OPK 失败`（404） | 仓库私有、Release 是草稿、附件名不是 `<namespace>.opk` | 改 Public、Publish release、附件改名/重传 |
| PR 被要求清理无关改动 | 把 `.opk` 或无关文件提进市场仓库 | 删掉无关文件，只保留 `plugins/<namespace>/entry.json` |
| 新版上线但客户端不提示更新 | 只改了 `version`，没递增 `svn` | 同步递增 `app.json` / `entry.json` 的 `svn` 并重新发版 |

## 交付时同步给用户的信息

如果只是帮用户写/改市场文件，交付说明写清：新增/修改了哪些文件、`namespace`、版本号与 `svn`、`manifest_ref`、`sha256` 与 `size` 从哪里算出来、本地 `validate_entry.py` 的真实输出、还未做（提交 PR / 发 Release / 合并）的步骤。不要代替用户 push、开 PR 或合并，除非用户明确授权并要求。
