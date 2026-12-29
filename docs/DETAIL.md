# SenseNova 文生图

本插件把商汤日日新 **SenseNova U 系列**图片模型接入 DeepSeek Harness，并用 **SenseNova Flash 系列**模型做生成后的视觉核对：

- `sensenova_generate_image`：根据文本提示生成图片，下载并保存到会话工作目录，返回绝对路径、字节数和可直接展示的 Markdown。
- `sensenova_edit_image`：输入 1–5 张参考图和编辑指令，完成图生图 / 图片改写；第一张为主图。
- `sensenova_decision`：调用 SenseNova Decision，完成 `choice` / `score` / `noul` / `box` 结构化决策。
- `sensenova_check_image`：用 Decision 对图片做清单式验收，返回每项概率与 pass/warn/fail。
- 图片模型可在设置页配置，默认 `sensenova-u1.6-lite`；视觉核对模型也可配置，默认 `sensenova-6.9-flash`。
- 图片、视觉核对和 Decision 共用同一套 API Key：默认使用 `SENSENOVA_API_KEY`；设置页保存自定义 Key 后优先使用它。

## 为什么不是聊天模型

U 系列图片模型服务端只提供 OpenAI 兼容的图像接口：

- 文生图：`POST https://token.sensenova.cn/v1/images/generations`
- 参考图编辑：`POST https://token.sensenova.cn/v1/images/edits`

它没有可用的 `/chat/completions` 路由，因此不能像普通对话模型一样挂在 `llm-pi-ai` 的 `models` 列表里。本插件按官方建议，通过自定义 Tool 的方式接入。

视觉核对使用的是 Flash 系列模型，它支持图片输入，走 `POST /v1/chat/completions`。核对请求把指令和图片放在同一条 user 消息里（该网关不接受带图片的 system 角色），并使用与图片生成相同的 API Key。

核对会先试临时 URL；返回 400 再试 Base64 Data URL。如果所有组合都返回 400（模型/载荷不支持），本次核对会安静跳过，不输出错误行；鉴权或网络等非 400 错误会显示 `error`。

当前默认值：图片模型 `sensenova-u1.6-lite`；视觉核对 `sensenova-6.9-flash`。这些是技术默认值，设置页可直接修改。

Decision 也不是聊天模型：它走专用端点 `POST https://token.sensenova.cn/sensenova-decision/v1/systemone`，模型固定为 `sensenova-decision`（可在设置页修改），返回 `answers` 里的概率、分数或归一化坐标，而不是自由文本或图片，因此同样只能通过自定义 Tool 接入。

> 官方文档已把文生图模型更新为 `sensenova-u1.6-lite` 与 `sensenova-u1-pro`。平台的 `GET /v1/models` 可能短暂滞后；以官方文档和实际调用为准。

## Decision 决策工具

`sensenova_decision` 支持四类问题：

| 类型 | 用途 | 输入约束 | 返回 |
| --- | --- | --- | --- |
| `choice` | 意图识别、工具选择、分类 | 2–255 个选项 | `choice`、`probabilities`、`confidence` |
| `score` | 等级评分 | 2–10 个有序等级 | `score`、`probabilities`、`legend`、`confidence` |
| `noul` | 条件判断、规则核对 | 可选 `criteria.true` / `criteria.false`，必须同时非空 | `noul`（为真的概率 0–1） |
| `box` | 单图目标定位 | 仅支持单图 | 归一化 `box.{left,top,right,bottom}`、`confidence` |

工具参数：`state`（string/object/array，必需）、`questions`（数组，必需）、`images`（可选，1–4 张）。图片项的 `id` 会用于 `<asset:id>` 引用；不填时按顺序分配 `img_0`、`img_1`……。`box` 与多图同时出现时插件在发请求前报错。

图片请求必须带官方实验性请求头：

```http
SenseNova-Danger-Zone-Images: true
```

插件会在有图片时自动添加。图片支持本地路径、base64 Data URL、公网 HTTPS URL；公网 URL 由插件下载（拒绝 `http://`、私网/回环地址，最多 3 次重定向）。官方限制：每次 1–4 张 PNG/JPEG，单张 ≤16 MiB，整个请求体 ≤32 MiB，宽高 1–8,192，总像素 ≤33,554,432，长短边比 ≤200:1；超过 1,638,400 像素时服务端会等比缩小。WebP/BMP/GIF 需转换；插件通过可选的 `sharp` 依赖转换格式、压缩并控制在限制内，未安装 `sharp` 时只接受 PNG/JPEG。请求使用 multipart/form-data（`request` 字段为 JSON Blob，图片为独立文件字段），避免 Base64 体积膨胀。

Decision 错误体通常是 `{"detail":{"error_type":"...","message":"..."}}` 或 `{"detail":"..."}`；插件解析后显示。Key 的 401/402/403/429 或额度限制复用现有自动切换逻辑；400（例如多图 + `box`）不会切换 Key。API 当前只支持文本和图像，不支持视频输入和视频时序定位。

`sensenova_check_image` 将一个检查清单转成多个 `noul` 问题：返回每项概率、状态、整体状态、失败项和 `repairInstructions`。它**不会自动编辑图片**；需要修复时由 agent 调用 `sensenova_edit_image`。状态规则：`noul >= passThreshold` 为 pass，`<= failThreshold` 为 fail，中间为 warn；关键项 fail 时整体 fail，非关键项 fail 或存在 warn 时整体 warn。默认阈值 `pass=0.85`、`fail=0.15`，可在设置页或工具参数覆盖；这是初始值，必须用真实样本校准。自动修复闭环由 0.6.1 的 `sensenova_generate_checked` 提供。

`sensenova_generate_checked` 按 `verifyMode` 选择核验方式（0.6.1）：

| 模式 | 行为 | 是否要求 checks | accepted 条件 |
| --- | --- | --- | --- |
| `flash` | 只做 Flash 视觉核对，不调用 Decision，不自动修复 | 否（忽略 checks） | Flash 核对为 `pass` |
| `decision` | 做 Decision 清单验收；失败则用当前图作为主参考调用 `/images/edits` 定向修复并复验 | 是 | Decision 最终为 `pass` |
| `both` | 先做 Decision 验收/修复，再对最终选中图做一次 Flash 校验 | 是 | Decision 与 Flash 均为 `pass` |

默认 `verifyMode` 来自设置页（默认 `both`），可用工具参数 `verifyMode` 覆盖；`maxRepairRounds` 默认来自设置页 `repairRounds`（默认 1，最大 2）。修复循环只针对 fail 项，直到通过、没有 fail 项或达到轮数上限；返回最佳尝试（关键失败数、总失败数、不确定项、概率和综合比较）、`image`、`decision`（decision/both）、`rounds` 和 `accepted`。未通过时返回剩余 `repairInstructions`。

每个检查项可以额外提供可选的 `repair` 字符串，作为该项失败时的定向编辑指令；省略时使用 `instruction` 作为修复提示。`flash` 模式不返回 `decision`，`rounds` 为空数组。

## 三个模型的调用关系

| 角色 | 模型/组件 | 何时调用 | 谁决定 |
| --- | --- | --- | --- |
| 会话主模型 | 例如 DeepSeek V4.1 Flash | 理解用户、生成提示词/检查清单、调用工具、解释结果 | DSH 当前会话模型 |
| 生图/编辑模型 | SenseNova U 系列 | `sensenova_generate_image`、`sensenova_edit_image`、`sensenova_generate_checked` 的生成/修复步骤 | 设置页 `model` / 工具调用 |
| 视觉核对（Flash 系列） | SenseNova Flash | 普通生图/编辑的 `verify`；`generate_checked` 在 flash/both 模式对最终图核对 | 设置页“视觉核对”开关；`generate_checked` 使用“默认核验方式” |
| 结构化决策 | SenseNova Decision | `sensenova_decision`、`sensenova_check_image`、`sensenova_generate_checked` 的验收步骤 | 显式工具调用；模型/阈值在设置页配置 |

页面新增 **默认核验方式（Flash / Decision / Both）** 与 **默认修复轮数**，用于 `sensenova_generate_checked`。普通 `sensenova_generate_image` / `sensenova_edit_image` 仍由“视觉核对（Flash 系列）”开关控制；`sensenova_decision` / `sensenova_check_image` 是显式的 Decision 工具。`sensenova_generate_checked` 可组合两者（`both` 模式：Decision 做验收/修复，Flash 做最终复核）；`decision` 模式只用 Decision，`flash` 模式只用 Flash。

## 提示词规范（sensenova-prompt）

插件注册了一个模型可调用的 skill：**sensenova-prompt**。生成/编辑图片前，agent 应先加载它：

1. 判断交付物：海报、信息图、插画、摄影、人像、产品图、编辑；
2. 用九维清单核对：用途、画幅、风格/媒介、主体/动作、构图/镜头、色彩/光线、文字/排版、氛围/受众、限制；
3. 只补缺失的关键维度，不编造品牌、人物、数据或精确文字；
4. 给出确认稿（画面目标、建议提示词、需要确认的选项）；
5. 用户确认或修改后再生成；只有用户明确说“直接生成/不用确认”才跳过确认；
6. 生成后用 `verification` 核对，不用会话模型读图。

规范内含海报、信息图、插画/摄影、人像、编辑五类模板，以及 U 系列画廊（153 个示例）的写法；其中摄影 42、插画 32、信息图 26，提示词中位数 367 字。

## 参考图输入

`sensenova_edit_image` 的 `images` 参数支持三种形式：

- 公网 HTTPS URL；
- Base64 Data URL（`data:image/png;base64,...`）；
- 本地文件路径（png/jpeg/webp，最大 10 MB）。

本地路径由插件在 Host 端读取并转成 Data URL，**会话模型不需要支持图片输入**，也不需要先调用 `read_image`。相对路径按会话工作目录解析；Windows 路径建议写成 `D:/path/ref.png` 或 `D:\\path\\ref.png`。

## API Key 自动切换

插件会同时保留配置的 `SENSENOVA_API_KEY` 与设置页保存的自定义 Key。设置页的 **优先使用自定义 Key** 开关决定先试哪个 Key；如果它触发限流或额度限制，本次请求会自动尝试另一个已配置 Key。

- 开关默认关闭（默认 Key 优先）；切换开关会**立即保存**，刷新页面不会回弹，下一次请求即按新顺序。
- 成功后记住的是“本次运行内哪套 Key 可用”，后续请求优先用它；**开关本身只由用户手动切换，不会被自动改写**。
- 记住的 Key 只存在于当前进程、当前工作区；DSH 重启后重新按开关顺序请求。
- 两个 Key 都保存在 DSH 凭据库；相同 Key 会去重。

## 插件内更新

0.5.0 起，设置页顶部有 **插件更新** 行：

- 读取当前安装版本（`pluginManager.listBundles`）；
- 拉取市场索引（Pages 主地址，jsDelivr 回退）；
- 有新版本时显示 **更新到 x.y.z**；
- 点击后调用 `pluginManager.updateBundle`，用目标 Git commit 覆盖安装，**无需卸载**；
- 更新期间显示检查/移除/安装/恢复步骤和安装日志尾部；
- 失败时显示管理错误码、诊断信息、pnpm 输出和网络提示；
- 目标 spec 按**已安装来源**构造，镜像/代理安装的副本也走同一来源；
- 更新期间页面可能重载。

限制：

- 只支持 Git 安装（市场索引安装的就是 Git 版本）；`link:` 本地目录会显示“不支持一键更新”。
- 0.5.0 是第一个带更新按钮的版本；0.4.1 及更早版本需要先从 Discover 安装一次 0.5.0，之后才能一键更新。

## 会话模型不要读图

插件已经在内部用 Flash 系列模型做视觉核对，并把结果放在 `verification`。工具结果不再返回 Markdown 图片嵌入，并明确提示会话模型不要调用 `read_image`。如果当前会话模型不支持图片输入，直接使用 `verification` 即可，不需要读图后重试。

## Agent 优先策略

DSH 没有全局“工具优先级”开关，模型是根据系统提示和工具描述来选工具的。本插件会在 profile 级注册一个全局系统提示段 **Image generation policy**，对所有 agent（含子代理 / 智能体团队）生效：

- 图片资产请求（插画、海报、封面、图标、信息图、产品图、照片、头像、视觉素材）优先调用 `sensenova_generate_image`；
- 有参考图或要求编辑/改写已有图片时，调用 `sensenova_edit_image`；
- 不要用 HTML/CSS/SVG/canvas 渲染或网页图片搜索替代生图请求；
- 网页 / UI 仍走前端/HTML 工作流；要放进页面的图片资产走本插件；
- 没配置 Key 或工具失败时明确说明，不要静默切换成 HTML 或搜索。

这是提示词层面的默认策略，不是硬性工具锁；用户明确要求“用 HTML 做海报”时仍以用户指令为准。

## prompt_extend / self_correction 实测

- `prompt_extend`：同一句“一只猫”，开启时 input_tokens 438、总 tokens 4407、耗时约 19.4s；关闭时 input_tokens 262、总 tokens 4231、耗时约 9.7s。开启确实让服务端多做了提示词扩写/加工。
- `self_correction`：插件会把参数原样发送，接口接受并正常出图；它没有客户端可见的 usage 字段，输出 tokens 也不一定变化，属于服务端文字/画质增强。同一张三行文字海报 A/B 中，开启/关闭都通过文字核对，开启耗时约 18.6s、关闭约 14.1s；简单文字场景差异不明显，复杂文字/海报才建议开启。

## 设置页（推荐）

在 Web GUI 的 **设置 → SenseNova 文生图** 中可以直接选择默认参数，保存后下一次工具调用生效：

| 选项 | 可选值 | 说明 |
| --- | --- | --- |
| API Key | 文本（密码输入） | 默认使用当前配置的 `SENSENOVA_API_KEY`；填写并保存后优先使用你的 Key。Key 保存在 DSH 凭据库，不写入插件配置；可随时清除恢复默认。图片生成和视觉核对共用这个 Key。 |
| 图片模型（U 系列） | 文本 | 模型 ID；默认 `sensenova-u1.6-lite`。 |
| 视觉核对模型（Flash 系列） | 文本 | 模型 ID；默认 `sensenova-6.9-flash`。 |
| 决策模型（Decision） | 文本 | 模型 ID；默认 `sensenova-decision`。 |
| 图片验收通过阈值 | 数字 0–1 | Decision `check_image` 概率达到或高于此值视为通过；默认 `0.85`，需校准。 |
| 图片验收失败阈值 | 数字 0–1 | Decision `check_image` 概率低于或等于此值视为失败；默认 `0.15`，必须小于通过阈值。 |
| 默认核验方式 | Flash / Decision / Both | `sensenova_generate_checked` 的默认核验方式；默认 `Both`。 |
| 默认修复轮数 | 整数 0–2 | `sensenova_generate_checked` 未传 `maxRepairRounds` 时的默认值；默认 `1`。 |
| 尺寸 / 分辨率 | auto（默认）、2048×2048（1:1，2K）、2720×1536（16:9，2K）、1536×2720（9:16，2K）、1664×2496（2:3，2K）、2496×1664（3:2，2K）、4096×4096（1:1，4K）、自定义 | 本接口没有单独的 `resolution` 参数，`size` 就是输出分辨率；`auto` 自动适配（编辑时跟随主图）；宽高需为 512–4096、32 的倍数、比例不超过 3:1。 |
| 生成张数 | 1–4 | 张数越多，耗时和配额消耗越高。 |
| 水印 | 开 / 关 | 开启后图片带平台水印；公测期关闭可生成无水印原图。 |
| 提示词自动润色/扩写（prompt_extend） | 开 / 关 | 服务端自动润色/扩写提示词；扩写失败时自动使用原始 prompt。与原来的“自动扩写”是同一个参数。 |
| 文字与画质增强（self_correction） | 开 / 关 | 提升图中文字的准确性和整体画质；默认开启。 |
| 视觉核对 | 开 / 关 | 控制普通生图/编辑是否用配置的 Flash 系列模型检查；`sensenova_generate_checked` 由“默认核验方式”控制。核对失败不会丢弃图片。 |
| 输出格式 | PNG / JPEG / WebP | PNG 无损、体积较大；JPEG / WebP 体积更小，适合网页和分享。 |
| 保存目录 | 文本 | 相对会话工作目录；默认 `generated-images`。 |

**优先级**：工具调用显式参数 > 设置页默认值 > 插件 schema 默认值。设置页写入的是 volatile 字段，修改后不需要重启，下一次工具调用读取新值。API Key 的优先级单独为：设置页自定义 Key > 配置的 `SENSENOVA_API_KEY`。

## 工具参数

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `prompt` | 是 | 图像描述，中英文均可。 |
| `size` | 否 | `auto`、`2K`、`4K` 或 `宽x高`；宽高 512–4096、32 的倍数、比例不超过 3:1。省略时用设置页默认值（默认 `auto`）。 |
| `n` | 否 | 生成张数，1–4。注意：官方文档目前仅支持 `n=1`。省略时用设置页默认值（默认 1）。 |
| `watermark` | 否 | 是否加水印。省略时用设置页默认值（默认 `false`，公测期无水印）。 |
| `prompt_extend` | 否 | 是否让服务端自动润色/扩写提示词；扩写失败时自动使用原始 prompt。省略时用设置页默认值（默认 `true`）。 |
| `self_correction` | 否 | 是否提升图中文字准确性和整体画质。省略时用设置页默认值（默认 `true`）。 |
| `verify` | 否 | 是否用配置的 Flash 系列模型做视觉核对。省略时用设置页默认值（默认 `true`）。 |
| `output_format` | 否 | `png`、`jpeg` 或 `webp`。省略时用设置页默认值（默认 `png`）。 |
| `filename` | 否 | 保存文件的基础名；扩展名和唯一后缀会自动追加。 |

## 图片编辑工具参数

`sensenova_edit_image` 使用 `POST /v1/images/edits`：

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `prompt` | 是 | 编辑指令，描述期望的最终画面。 |
| `images` | 是 | 1–5 张参考图；每项是公网 HTTPS URL、Base64 Data URL（`data:image/png;base64,...`）或本地文件路径（插件在 Host 端读取）。第一张为主图。 |
| `size` | 否 | `auto`（默认，跟随主图）、`2K`、`4K` 或 `宽x高`。 |
| `watermark` | 否 | 是否加水印。省略时用设置页默认值。 |
| `prompt_extend` | 否 | 是否自动润色/扩写编辑指令。省略时用设置页默认值。 |
| `self_correction` | 否 | 是否提升文字准确性和整体画质。省略时用设置页默认值。 |
| `verify` | 否 | 是否用配置的 Flash 系列模型做视觉核对。省略时用设置页默认值。 |
| `output_format` | 否 | `png`、`jpeg` 或 `webp`。 |
| `filename` | 否 | 保存文件的基础名。 |

## 结果

工具返回 `model`、`prompt`、`size` 和 `images[]`；每张图包含：

- `path`：本地绝对路径；
- `bytes`：文件字节数；
- `markdown`：`[SenseNova image](<path>)`，普通文件链接，不触发会话模型读图；视觉核对用 `verification`。
- `url`：服务端临时链接（24 小时有效，可能不存在）；
- `verification`：视觉核对结果（`verify` 开启时），包含：
  - `model`：实际使用的 Flash 系列模型 ID；
  - `status`：`pass` / `warn` / `fail` / `error`；
  - `summary`：一句话结论；
  - `issues`：发现的问题列表。

图片默认保存在会话工作目录的 `generated-images/` 下；可通过插件配置 `outputDir` 改为其他目录（相对路径按会话工作目录解析，也可用绝对路径）。

## 配置

```yaml
- id: sensenova-image
  name: dsh-sensenova-image
  config:
    apiKeyEnv: SENSENOVA_API_KEY
    baseURL: https://token.sensenova.cn/v1
    model: sensenova-u1.6-lite
    visionModel: sensenova-6.9-flash
    decisionModel: sensenova-decision
    decisionPassThreshold: 0.85
    decisionFailThreshold: 0.15
    verifyMode: both
    repairRounds: 1
    size: auto
    n: 1
    watermark: false
    prompt_extend: true
    self_correction: true
    verify: true
    output_format: png
    outputDir: generated-images
    requestTimeoutMs: 300000
    decisionTimeoutMs: 120000
```

`apiKeyEnv` 指向 DSH 凭据库中的引用名；默认使用模型页已保存的 `SENSENOVA_API_KEY`。密钥也可以在启动环境中导出，凭据库中的值优先。自定义 Key 会同时用于图片生成和视觉核对。

`decisionBaseURL` 可覆盖 Decision 端点基址（默认为空，自动由 `baseURL` 推导为 `/sensenova-decision/v1/systemone`）；`decisionTimeoutMs` 为决策请求超时。`sharp` 是可选依赖，用于 WebP/BMP/GIF 转换和尺寸/体积控制；未安装时 PNG/JPEG 仍可用。

## 限制

- 生成接口按次计费/消耗配额；公测期有免费额度，以平台控制台为准。
- 视觉核对会额外消耗 Flash 系列模型的 token；关闭“视觉核对”可跳过。
- Decision 按输入 token 计费，`usage.output_tokens` 恒为 0；每次 `check_image` 会增加一次决策调用，建议先用小样本校准阈值/确认收益。
- Decision 图片能力在官方 API 中标注为实验性，需要 `SenseNova-Danger-Zone-Images: true`；插件自动添加该请求头。
- 返回的临时 URL 24 小时后失效；插件已把图片下载到本地，长期使用请引用 `path`。
- U 系列图片生成/编辑耗时波动较大（512×512 实测约 90 秒，2048×2048 约 50 秒）；4K 或多张会更久。工具超时为 6 分钟，图片请求超时为 5 分钟。
- 官方文档目前 `n` 仅支持 1；插件按用户选择保留 1–4，超过 API 支持时以接口返回为准。
- 官方文档 `watermark` 默认 `true`；插件默认 `false`（公测期无水印）。
- `response_format` 由插件固定使用 `url` 以便下载保存，不暴露为 UI 选项。
