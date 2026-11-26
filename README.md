# DSH 跨境电商助手（Amazon 运营 Agent）

一个跑在 **DeepSeek Harness（DSH）** 里的跨境电商运营 Agent：按 SOP + Python 脚本 + 发布门槛工作，覆盖从关键词/VOC、Listing、FBA、库存、广告，到合规、周报、发布放行和任务跟进。

> 它不登录后台、不自动改价/上架/否词、不刷单。所有对外内容发布前仍需人工复核。

当前版本：**v1.2.0**  
规模：**17 个技能 / 17 个工具脚本 / 28 条脚本回归 + 12 条 Agent 行为用例**

---

## 1. 仓库里有什么

```text
dsh-ecom-agent/
├─ ecom-agent-bundle/        # DSH 预设包（要在 DSH 里安装这个目录）
│  ├─ cordis.patch.yml       # persona + 工具 + 技能插件
│  ├─ skills/                # 17 个技能（源）
│  ├─ locale/ icon.svg docs/ # 卡片中文名/图标/详情
│  └─ package.json
├─ ecom-workspace/           # 工作区模板（DSH 里添加这个目录）
│  ├─ AGENTS.md              # 品牌上下文 + 10 条链路 + DoD
│  ├─ brand.md               # 品牌资料（需要你填）
│  ├─ .dsh/skills/           # 运行时技能（已随仓库提供，17 个）
│  ├─ tools/                 # 17 个 Python 脚本 + 规则 JSON
│  ├─ templates/             # Excel/JSON/MD 模板
│  ├─ eval/                  # 28 条脚本回归 + 12 条 Agent 行为用例
│  ├─ docs/                  # 全景图、LWA 联调、定时任务
│  ├─ scripts/               # 技能同步、定时拉数入口
│  └─ data/ reports/ listings/ tasks/ products/ ...
├─ install.ps1               # Windows 安装/同步脚本
├─ install.sh                # macOS/Linux 安装/同步脚本
└─ docs/INSTALL.md           # 详细安装与排错
```

**不要把仓库根目录当工作区。** 工作区是 `ecom-workspace/`。

---

## 2. 安装（5 步）

### 第 1 步：拿到文件

```bash
git clone <this-repo> dsh-ecom-agent
cd dsh-ecom-agent
```

或者直接下载 ZIP 解压。

### 第 2 步：安装 DSH 预设

DSH → 设置 / 插件页 → **安装本地插件** → 选择 `ecom-agent-bundle` 目录 → 启用。

> 不同 DSH 版本按钮文案可能是“安装插件 / 从文件夹安装 / 本地插件”。装完应看到「跨境电商助手」卡片，没有红色“加载失败”。

### 第 3 步：添加工作区

DSH 侧栏「工作区」→ 添加文件夹 → 选仓库里的：

```text
<repo>/ecom-workspace
```

如果想把工作区放到别处：

```powershell
# Windows
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Workspace D:\dsh-ecom-workspace
```

```bash
# macOS/Linux
./install.sh ~/dsh-ecom-workspace
```

安装脚本只复制工作区模板并同步技能，不改你的 DSH 配置。

### 第 4 步：重启 DSH

完全退出再打开。预设和技能需要重新加载。

### 第 5 步：新会话验收

新建会话 → 工作区选 `ecom-workspace` → 输入框上方选「跨境电商助手」→ 发：

```text
先读 AGENTS.md 和 brand.md，然后跑 python tools/doctor.py，把结果告诉我。
```

应看到：脚本 17/17、技能 17。品牌/API 凭证暂时 WARN 是正常的。

---

## 3. 下载后要改哪些文件

| 文件/变量 | 必改 | 说明 |
| --- | --- | --- |
| `ecom-workspace/brand.md` | ✅ | 品牌名、站点、语气、禁用词、售后、竞品 |
| `ecom-workspace/products/<SKU>.md` | ✅ | 参数、卖点、成本、认证、差评 |
| `ecom-workspace/templates/fba-fee-card.md` | ✅ | 当期 FBA 配送费/佣金/仓储，带生效日期与来源 |
| `ecom-workspace/templates/pull-config-example.json` | 可选 | 拉数报表类型、天数、盈亏平衡 ACOS |
| `ecom-workspace/templates/ads-report-payload-example.json` | 可选 | Ads API 报表字段 |
| `AMZ_*` 环境变量 | 可选 | 只有直连 SP-API/Ads API 才需要 |
| `ecom-workspace/brands/.active` | 可选 | 多品牌时指定当前品牌 |
| `ecom-agent-bundle/cordis.patch.yml` | 仅定制 | persona/工具列表；改完重装预设 |

**不需要改路径变量。** 技能从工作区 `.dsh/skills/` 读取；bundle 里的 `skills/` 是源。如果工作区复制到了别处，更新技能时加 `-Source`：

```powershell
powershell -File ecom-workspace\scripts\sync_skills.ps1 -Source <repo>\ecom-agent-bundle\skills
```

---

## 4. 直连 API 才需要的环境变量

只在需要直接拉 SP-API / Ads API 时设置；不设置也能用后台导出的 CSV/XLSX。

```text
AMZ_LWA_CLIENT_ID
AMZ_LWA_CLIENT_SECRET
AMZ_REFRESH_TOKEN
AMZ_PROFILE_ID          # Ads API 必填
AMZ_MARKETPLACE_ID      # 默认 ATVPDKIKX0DER（US）
AMZ_SP_ENDPOINT         # 如 https://sellingpartnerapi-na.amazon.com
AMZ_ADS_ENDPOINT        # 如 https://advertising-api.amazon.com
```

设置后先跑：

```powershell
python tools/data_pull.py --check --live
```

> 凭证只放环境变量；不要写进仓库、报告或聊天。DSH 每次 shell 都是新进程，设置用户级环境变量后需重启 DSH。

---

## 5. 常用命令

```powershell
# 在 ecom-workspace 下
python tools/doctor.py            # 工作区体检
python tools/demo.py --out reports/demo   # 一键演示（不需要凭证）
python eval/run_eval.py           # 28 条脚本回归
python eval/agent/check_transcript.py --list  # 12 条 Agent 行为用例
```

### 第一次用建议顺序

1. `python tools/doctor.py`
2. 填 `brand.md` + `products/`
3. 新会话发一句 Listing 需求
4. 看 `listings/` 与校验输出
5. 再试 FBA、广告、库存、合规、周报、发布

---

## 6. 常用指令示例

```text
按 amazon-listing 给 Amazon 美国站写 Listing。先出 JSON，跑 check_listing.py，0 error 后再给 Markdown。
```

```text
按 amazon-fba 算：售价 32.99，采购 6.2，头程 1.1，关税 7.5%，佣金 15%，FBA 配送费 6.43，仓储 0.35，包装 0.25，退货率 5%，退货成本 4，CVR 10%，目标净利 15%。
```

```text
这是广告报表 data/raw/20261126-amazon-ads.xlsx，盈亏平衡 ACOS 28%，按 ads-diagnosis 诊断，输出报告和操作单。
```

```text
按 amazon-weekly 把广告、库存、FBA 合成周报，只留本周三件事。
```

完整用法见 [ecom-workspace/QUICKSTART.md](ecom-workspace/QUICKSTART.md) 和 [ecom-workspace/使用说明书.md](ecom-workspace/使用说明书.md)。

---

## 7. 它能做什么

| 链路 | 技能 | 脚本 |
| --- | --- | --- |
| 关键词/VOC | keywords、voc | keyword_plan、voc_analyze |
| Listing | listing、walmart-listing、tiktok-shop-script | check_listing |
| 钱 | fba、inventory | fba_calc、restock_plan |
| 广告 | ads-diagnosis | ads_analyze |
| 合规/客服 | compliance、cs | compliance_check |
| 对账/周报 | data-quality、weekly | reconcile、weekly_review |
| 发布/任务 | launch、ops-board | release_gate、task_board |
| 多品牌/直连 | brands、api | brand_workspace、data_pull、parse_report、pull_pipeline |

---

## 8. 测试

```powershell
cd ecom-workspace
python eval/run_eval.py
```

预期：`28/28 passed`。

模型层（12 条）需要你手动跑：每个用例新开会话，把完整回复存到 `eval/agent/runs/`，再用 `check_transcript.py` 检查。见 [eval/agent/README.md](ecom-workspace/eval/agent/README.md)。

---

## 9. 已知边界

- **API 未真实联调**：`data_pull` / `pull_pipeline` 目前是 mock 测试；真实报表字段可能需调整 `parse_report.py`。
- **规则会过期**：Listing/合规/VOC 规则是索引，不是法律意见；需按官方更新。
- **模型行为仍需人工跑**：12 条用例是人工执行的评测工具，不是 CI 自动判分。
- **不做后台写操作**：不改价、不上架、不否词、不调预算。
- **不生成图片/视频**：只出文案、脚本、拍摄清单。
- **单机本地**：没有多用户权限/审批流。

---

## 10. License

MIT，见 [LICENSE](LICENSE)。

---

## 上传到 GitHub

```bash
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

仓库已初始化并提交；`main` 分支可直接推送。
