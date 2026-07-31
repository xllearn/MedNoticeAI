# htmldataconclusion 项目可迁移 Codex 数据备份设计

## 1. 目标

将旧电脑上属于 `C:\Users\admin\Documents\htmldataconclusion` 项目的 22 个已批准 Codex 对话和允许迁移的个人 Codex 定制安全迁移到新电脑，并通过 GitHub 私有仓库完成密文分发。这 22 个对话固定为最初统计快照中的 21 个顶层主对话，加上用户于 2026-07-31 明确批准的 1 个已索引子代理对话。具体线程标题和 ID 不进入 Git。

本次迁移只保证以下三项结果：

1. 22 个已批准对话的原始会话文件、索引和所引用资产具有可校验的完整备份。
2. 允许迁移的 `skills`、`rules`、`pets`、`automations` 和脱敏配置具有可校验的完整备份。
3. 新电脑可以通过交接文档和恢复脚本，将这些数据合并进新的 Codex 用户目录。

Codex 桌面端是否完全复原旧电脑的侧边栏排序、窗口状态等界面细节不作为验收条件，因为这些状态混合保存了其他项目数据，而且没有已确认的官方跨设备迁移保证。

## 2. 已确认范围

### 2.1 纳入

- `session_index.jsonl` 中有索引、且会话元数据 `cwd` 等于项目绝对路径的 21 个顶层主对话。
- 用户明确批准的 1 个已索引子代理对话。它只能通过存放在 Git 之外的精确线程 ID 白名单纳入，不能通过自动发现纳入。
- 这些会话在 `sessions` 与 `archived_sessions` 下对应的 JSONL 文件。
- 会话内容实际引用的附件、生成图片和可视化文件。
- 仅包含这 22 条记录的过滤后会话索引。
- `.codex/skills`、`.codex/rules` 和 `.codex/pets` 的当前内容。
- `.codex/automations` 中明确绑定本项目路径的条目；当前只读检查确认该目录为空，因此本次预期迁移 0 条自动化。
- 从 `.codex/config.toml` 生成的 `portable-config.toml`。该文件只保留经过白名单允许的非敏感设置，不是原配置的逐字副本。
- 备份清单、文件 SHA-256、归档 SHA-256、恢复脚本和新电脑交接文档。

最初只读统计为：11 个活动会话、11 个归档会话，原始 JSONL 合计 `297,743,314` 字节。最终归档使用 Git 外的精确 22-ID 白名单锁定该快照；后来进入索引的历史主对话和当前备份讨论线程均不纳入。任何 ID、数量、来源或文件漂移都必须停止上传并重新核对。

### 2.2 排除

- 除唯一显式批准线程之外的所有内部子代理、守护或派生线程，无论它们是否后来进入会话索引。
- 其他项目的任何会话、索引、记忆、附件和状态。
- 当前这次备份讨论线程。
- `.codex/memories`、`memories_1.sqlite*` 和 rollout summaries，因为其中混合包含其他项目内容。
- `auth*.json`、`.sandbox-secrets`、MCP OAuth 数据、浏览器数据和其他认证材料。
- `.codex-global-state.json`、`state_5.sqlite*`、全局 prompt history、其他项目映射和界面状态。
- 原始 `config.toml`、配置备份副本、MCP 密钥、环境变量值、HTTP headers、令牌、内部服务地址和旧电脑 trusted-project 绝对路径。
- `logs_2.sqlite*`、缓存、插件缓存、模型缓存、临时目录和沙箱运行时。
- 项目源代码本身。源代码继续由现有项目 Git 仓库管理，本备份仓库只负责 Codex 对话迁移。

## 3. GitHub 目标

- GitHub 账号：`xllearn`
- 新仓库：`xllearn/codex-htmldataconclusion-migration`
- 可见性：`PRIVATE`
- 当前公开仓库 `xllearn/MedNoticeAI` 不作为备份载体，也不提交任何会话数据。

私有仓库只保存非敏感说明、脚本、密文校验值和 Release 元数据。加密归档作为 GitHub Release 附件上传，避免普通 Git 对大文件的限制，也不消耗 Git LFS 配额。

## 4. 归档与加密设计

### 4.1 暂存结构

备份程序在工作区之外创建一次性暂存目录，结构如下：

```text
codex-htmldataconclusion-backup/
  manifest.json
  session_index.jsonl
  sessions/...
  archived_sessions/...
  attachments/...
  generated_images/...
  visualizations/...
  portable_codex/
    skills/...
    rules/...
    pets/...
    automations/...
    portable-config.toml
  SHA256SUMS.txt
```

会话文件保留相对于旧 `.codex` 根目录的路径，避免恢复时猜测日期目录。资产仅在 22 个会话中出现明确、本地可解析的引用时纳入；无法解析的外部 URL 不下载。

`skills`、`rules`、`pets` 和筛选后的 `automations` 复制进归档前进行文件类型、路径和敏感模式扫描。扫描用于阻断明显凭据进入备份，但不把扫描通过解释为内容绝对无敏感信息；这些目录仍只存在于加密归档中。

### 4.2 配置脱敏

`portable-config.toml` 使用以下固定白名单生成，并由测试覆盖：

- 根键：`model_reasoning_effort`、`disable_response_storage`、`personality`、`service_tier`。
- `desktop`：除 `defaultTerminalLocation` 之外的标量界面偏好；不复制任何 `perPath` 子节。
- `desktop.open-in-target-preferences.global`。
- `desktop.appearanceLightChromeTheme`、`desktop.appearanceLightChromeTheme.fonts` 和 `desktop.appearanceLightChromeTheme.semanticColors`。
- `windows.sandbox`。
- `plugins.*.enabled`，只保留插件标识和布尔启用状态。

当前配置中的 `model_provider`、`model`、`notify`、`model_providers.*`、`marketplaces.*`、`projects.*`、`memories.*`、`features.memories`、`shell_environment_policy.*`、`desktop.defaultTerminalLocation` 和所有 `perPath` 配置不在白名单内。

以下配置一律不复制：认证、MCP 服务定义及其环境变量、HTTP headers、API key、token、cookie、内部 URL、旧用户名绝对路径、trusted-project 映射、沙箱秘密和机器安装标识。

恢复时不直接覆盖新电脑 `config.toml`。恢复脚本输出差异预览，并只在目标键不存在时合并安全白名单键；目标键已有不同值时保留新电脑值并记录提示。

### 4.3 清单

`manifest.json` 至少记录：

- 格式版本。
- 创建时间和旧项目路径。
- 22 个已批准线程 ID、线程类型、原始 bucket、相对路径、字节数和 SHA-256。
- 资产相对路径、来源线程、字节数和 SHA-256。
- 可迁移定制文件的相对路径、分类、字节数和 SHA-256。
- 配置白名单版本和最终保留的配置键名，不记录被排除配置的值。
- 过滤索引的 SHA-256。
- 明确的排除项和工具版本。

清单位于加密归档内部。仓库外部只发布密文文件名、密文字节数和密文 SHA-256，不泄露线程标题、线程 ID 或项目内容。

### 4.4 加密

- 使用标准 `age` 文件加密，而不是自制加密算法。
- 生成独立的迁移密钥对；公钥用于加密，私钥不进入仓库、Release、日志、命令输出或交接文档。
- 私钥保存为旧电脑上的单独恢复密钥文件，并要求用户通过 U 盘或可信密码管理器转移到新电脑。
- 未确认私钥已有第二份可读副本前，不删除旧电脑数据。
- 上传前对密文执行一次本地解密测试，验证归档可读、清单可解析、全部文件哈希一致。

## 5. 仓库内容

```text
README.md
HANDOFF-NEW-PC.md
scripts/
  restore.ps1
SHA256SUMS.txt
```

Release 附件：

```text
codex-htmldataconclusion-portable-YYYYMMDD-HHMMSSZ.tar.age
```

其中时间部分使用归档创建完成时的 UTC 时间，例如 `20260731-083000Z`。

仓库文档不得包含原始对话、线程标题、内部地址、凭据或解密私钥。

## 6. 恢复流程

恢复脚本必须采用合并策略：

1. 检查 Codex 已安装且用户已登录同一个账号。
2. 要求用户彻底退出 Codex。
3. 定位新电脑 `.codex`，并先创建带时间戳的本地恢复前备份。
4. 验证 Release 密文 SHA-256。
5. 使用用户单独提供的 `age` 私钥解密。
6. 验证内部清单与每个文件 SHA-256。
7. 将会话和资产复制到对应相对路径；遇到同名不同哈希文件立即停止，不覆盖。
8. 将过滤后的 22 条索引按线程 ID 合并进新电脑 `session_index.jsonl`；已存在同 ID 同内容则跳过，不同内容则停止。
9. 将 `skills`、`rules`、`pets` 和筛选后的 `automations` 逐文件合并；同名同哈希跳过，同名不同哈希停止并要求人工选择。
10. 根据白名单合并 `portable-config.toml`；不覆盖目标机已有不同值。
11. 不覆盖新电脑的认证、全局状态、SQLite 状态库或其他项目会话。
12. 启动 Codex，打开项目并执行人工抽查。

如果新电脑 Windows 用户名不同，旧会话元数据仍保留原始 `cwd` 作为历史证据。恢复脚本不批量改写对话 JSONL；交接文档指导用户在 Codex 中重新添加新路径下的项目，并将“对话内容已恢复”和“旧项目关联是否自动显示”分开验收。

## 7. 安全与停止条件

出现以下任一情况必须停止上传：

- 目标仓库不是 `xllearn/codex-htmldataconclusion-migration` 或不是私有仓库。
- 选中线程数不是 22，顶层主线程数不是 21，或显式批准的子代理线程数不是 1。
- 实际线程 ID 与 Git 外锁定白名单不完全一致，或者发现白名单外子代理线程。
- 暂存目录包含认证、全局状态、其他项目路径或未归属资产。
- 可迁移定制目录出现疑似密钥、令牌、私钥或凭据文件，且尚未完成排除或人工确认。
- `portable-config.toml` 包含非白名单键、绝对用户路径、内部 URL 或任何疑似凭据值。
- 加密归档无法在本地成功解密和校验。
- 解密私钥出现在 Git 状态、归档、命令输出或待上传附件中。
- Release 已存在同名但不同 SHA-256 的附件。
- 当前项目工作树中的既有改动会被广泛暂存或提交。

## 8. 验收标准

### 8.1 旧电脑侧

- 私有仓库身份和可见性经过 GitHub API 再确认。
- 精确选中 21 个顶层主线程和 1 个显式批准的已索引子代理线程，0 个其他内部子代理线程。
- 可迁移定制目录的文件清单和哈希完整，敏感模式扫描无未处置命中。
- `portable-config.toml` 只包含锁定白名单键，并通过禁止项扫描。
- 全部入选文件具有 SHA-256，归档内清单校验通过。
- 密文完成本地解密测试。
- GitHub Release 附件上传完成，远端大小和 SHA-256 与本地一致。
- 仓库和 Release 中不存在私钥及原始会话内容。

### 8.2 新电脑侧

- 密文下载和 SHA-256 校验通过。
- 使用离线私钥成功解密。
- 恢复脚本未覆盖新电脑认证或其他会话。
- `session_index.jsonl` 合并后包含预期 22 个线程 ID。
- 可迁移的 `skills`、`rules`、`pets` 和 `automations` 完成合并或产生明确冲突报告。
- 安全配置键完成合并，目标机已有配置未被静默覆盖。
- 至少抽查 3 个活动对话和 3 个归档对话，内容可读。
- 至少抽查一个存在资产引用的对话，引用文件可访问。

新电脑实际界面验收由用户完成；旧电脑侧上传成功不能替代新电脑恢复验收。

## 9. 回滚与保留

- 上传前不删除或移动旧 `.codex` 原始文件。
- 新电脑恢复前创建本地快照；恢复失败时删除本次新增文件并还原索引快照。
- 用户完成新电脑验收前，保留旧电脑、离线私钥和 GitHub Release。
- 后续删除 Release、仓库、离线私钥或旧电脑数据均需要单独明确授权。
