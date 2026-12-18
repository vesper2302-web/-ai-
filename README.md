# 国行 Apple AI（Apple Intelligence）更换模型尝试与复盘

记录日期：2026-12-18  
测试设备：国行 iPhone 15 Pro Max（`CH/A`，`iOS 27.3`） / 国行 Apple Silicon Mac（`CH/A`，`macOS 27.2.1`）  
> 本仓库仅保存脱敏后的方案调研、配置模板、上游模块快照与实测复盘，**不包含任何 API Key、锁屏密码、手机号或订阅节点信息**。

---

## 目录结构

- `README.md` — 方案调研、iPhone 实操记录、排障复盘与彻底复原清单
- `modules/Siri.LLM.shadowrocket.sgmodule` — `SirilLM/siri-llm` v1.7.0 Shadowrocket 专用模块快照
- `modules/Siri.LLM.sgmodule` — `SirilLM/siri-llm` v1.7.0 Surge/Egern 模块快照
- `docs/siri-llm-USAGE.md` — `SirilLM/siri-llm` 官方使用说明备份
- `prompts/deepseek-custom-system-prompt.txt` — 避免 DeepSeek 被默认提示词诱导自称通义千问的自定义提示词
- `configs/deepseek-settings-template.json` — 脱敏后的 DeepSeek 配置参数模板

---

## 一、开源换模型方案全景对比

国行 Apple 智能在 iOS/macOS 27.3 正式版中系统级接入了阿里云千问作为云端扩展。开源社区共有三条路线：

| 路线 | 代表开源项目 | 能换成的模型 | 风险/门槛 | 系统版本限制 |
| :--- | :--- | :--- | :--- | :--- |
| **方案一：本地代理 MITM 替换千问（本次实测）** | [`SirilLM/siri-llm`](https://github.com/SirilLM/siri-llm) | DeepSeek / GPT / Claude / Gemini / Grok / 任意 OpenAI & Claude 兼容中转 | 不改系统、不越狱、不关 SIP；需代理工具本地 MITM | iOS / macOS 27.3+（已开放国行千问） |
| **方案二：底层区域伪装（`CH/A` → `LL/A`）切换海外原版** | Mac: `SkyBlue997/enableMacosAI`、`kanshurichard/enableAppleAI`<br>iOS: `Kianuni/Erosion-CN`、`huamidev/GestaltX`、`Nugget`、`Misaka26`<br>分流: `Kianuni/AppleFlow` | 海外原版 Apple 智能 + PCC + 官方 ChatGPT 扩展 | Mac 需降安全策略/关部分 SIP；iOS 改 `MobileGestalt` 有白苹果与保修风险 | iOS 27.3 正式版已封堵 `worse_query`，`Erosion-CN` 仅支持到 27.2.1 / 27.3 beta 1 |
| **方案三：绕过原生 Siri，直接用快捷指令/物理键调用大模型** | iOS 快捷指令 + 操作按钮（Action Button）/ 人声快捷指令；Mac 全局写作替代 `theJayTea/WritingTools` | 任意 API（DeepSeek 国内直连免代理）/ 本地 Ollama | 零系统改动、零代理依赖、100% 不走百度 | 全版本通用 |

---

## 二、方案一（iPhone + Shadowrocket + `siri-llm` + DeepSeek）实操步骤

### 1. 前置条件
- iPhone 已升级至 **iOS 27.3**，开启 **设置 → Apple 智能与 Siri** 与 **千问扩展**（设备语言与 Siri 语言保持一致）。
- Shadowrocket 版本 **≥ 2.2.83**（实测 `2.2.93`）。
- 准备开发者平台的 API Key（如 DeepSeek 开放平台的 `sk-` 开头密钥；网页版订阅账号无法直接登录）。

### 2. 开启 HTTPS 解密并信任 CA 证书
1. Shadowrocket → **配置** → 当前生效配置右侧 `i` → **HTTPS 解密** → **证书** → **生成新的 CA 证书** → **安装证书**（允许下载描述文件）。
2. iOS **设置 → 已下载描述文件**（或 **通用 → VPN 与设备管理**）→ 安装刚下载的 Shadowrocket 证书。
3. iOS **设置 → 通用 → 关于本机 → 证书信任设置** → 打开该 Shadowrocket 根证书的完全信任开关。
4. 回到 Shadowrocket → **HTTPS 解密** → 确认证书显示「系统已信任」→ 打开 **HTTPS 解密** 开关 → 点右上角 `✓` 保存。

> **macOS 特别注意**（如在 macOS 27.3 + Shadowrocket Mac 版使用）：  
> 实际请求千问的 `BlackPowderInferenceExtension` 以 `_modelmanagerd` 系统账户运行，必须通过命令行将 CA 证书写入系统级信任（钥匙串 GUI 点「始终信任」无效）：
> ```bash
> security find-certificate -c "完整证书名" -p ~/Library/Keychains/login.keychain-db > ~/ca.pem
> sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ~/ca.pem
> security dump-trust-settings -d
> ```

### 3. 导入小火箭专用模块
- Shadowrocket → **配置 → 模块 → 右上角 `+`**，下载并勾选启用（不要装 Surge 版）：
  ```text
  https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.shadowrocket.sgmodule
  ```
- 模块会自动附加 3 个千问 MITM 域名，**切勿手动添加 `*.apple.com` / `*.icloud.com`**。

### 4. 配置 DeepSeek 模型并测试
1. 保持 Shadowrocket 开启，打开 iOS **设置 → Apple 智能与 Siri → 千问 → 千问反馈与申诉…**，浏览器会自动跳进 `Siri 大模型` 本地设置面板（macOS 直接访问 `https://oauth2-open.qianwen.com/gateway/oauth/banned`）。
2. 切到 **模型** 页：
   - 服务商：`DeepSeek`
   - 模型：`deepseek-flash`（支持文本 + 识图 + 联网搜索）
   - 思考强度：**`自动 (推荐: none)`**（避免开启高思考强度导致与联网搜索冲突报错 400 或超时）
   - 联网搜索：开启
   - 密钥：填入真实 `sk-` 开头 DeepSeek API Key
3. 点 **保存**，切到 **概览** 点 **测试连接** 确认返回 `pong`（实测 `0.3s ~ 0.6s`）。

---

## 三、本次实测结果与关键踩坑复盘

1. **实测跑通数据**：
   - 真机 `Siri 对话` 连续 8 次成功经由 `siri-llm` 接管并调用 `deepseek-flash` 返回，平均耗时 `0.6s ~ 0.7s`，`原样交给千问 0 次`，余额识别正常。
   - 实测在 Shadowrocket 总开关开启、全局路由切为 **`直连`** 模式下，`Siri 对话` 同样成功拦截并走国内直连调用 DeepSeek（`0.3s` 测通），无需消耗海外代理流量。
2. **踩坑 1：小火箭剪贴板自动粘贴导致 URL 多字符报错 `not found`**：
   - 开启小火箭「剪贴板」自动读取时，点 `+` 会自动把剪贴板粘贴进输入框；如果再手动 `Cmd+V` 会导致末尾拼出多余字符（如 `...sgmodulev`），直接点下载即可。
3. **踩坑 2：误把模块 URL 填进密钥框**：
   - Siri 报 `401: Your api key: ****dule is invalid`，其中 `****dule` 即 `.sgmodule` 末尾四位，清空密钥重填真实 `sk-` Key 即可。
4. **踩坑 3（重大发现）：DeepSeek 被默认系统提示词诱导自称「通义千问」**：
   - `siri-llm` 默认系统提示词中包含 *「用户是对 Siri 说『问千问』『让千问……』来唤起你的…」*。
   - 通过直接 `curl https://api.deepseek.com/chat/completions` 对照实测：
     - **带默认提示词**时，DeepSeek 官方接口本身就返回：`我的底层大模型是通义千问，研发公司是阿里巴巴。`
     - **去掉该提示词**后，同一官方接口正常返回：`我是 DeepSeek，由深度求索公司（DeepSeek）研发。`
   - 解决办法：在面板 **提示词 → Siri 对话 → 自定义** 中替换为 `prompts/deepseek-custom-system-prompt.txt`。
5. **系统层局限（放弃继续沿用方案一的原因）**：
   - iOS 27.3 不允许彻底禁用 Siri 默认的百度网页搜索，也不允许把「长按电源键 / 喊嘿 Siri」直接替换成第三方大模型，短问题仍可能触发原生 Siri/百度，往往需带「问千问…」触发词；卡片底部蓝字「千问」为系统写死外壳。
   - 若追求**完全不触发 Siri、永不走百度、免挂代理**，建议改用 **iPhone 物理操作按钮（Action Button）或「辅助功能 → 人声快捷指令」+ 快捷指令直连 DeepSeek API**。

---

## 四、手机端彻底复原清单

1. **清空面板本地存储**：打开 `Siri 大模型` 面板 → **设置 → 恢复为默认值** & **清除统计**（清除保存的 API Key 与记录）。
2. **关闭 HTTPS 解密**：Shadowrocket → **配置 → 当前配置 `i` → HTTPS 解密** → 关闭开关并点 `✓` 保存（并可清除已生成的 CA 证书）。
3. **停用并删除模块**：Shadowrocket → **配置 → 模块** → 停用并删除 **`Siri 大模型`**。
4. **关闭代理连接**：Shadowrocket 首页确认全局路由为 **`配置`**，关闭顶部代理开关。
5. **撤销并删除系统证书**：
   - iOS **设置 → 通用 → 关于本机 → 证书信任设置** → 关闭 Shadowrocket 根证书完全信任。
   - iOS **设置 → 通用 → VPN 与设备管理** → 移除 Shadowrocket 配置描述文件。
