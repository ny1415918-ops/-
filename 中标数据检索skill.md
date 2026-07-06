# -
检索中国医疗器械相关中标数据，可自行拓展检索相似产品
# medical-bid-search

> 一个 WorkBuddy 技能（Skill）：输入任意医疗设备关键词，自动扩展相关搜索词，从多个公开数据源检索中国医院中标记录，交叉验证后输出结构化 Excel。

## 能做什么

- 输入一个关键词（如 `关节机器人`、`CT`、`内窥镜`、`射频消融`），自动扩展出 5–10 个相关搜索词（别名、上位/下位概念、英文缩写、品牌+品类组合）
- **先确认关键词清单、再确认时间范围**，然后才开始检索——避免跑偏
- 从 120shop.cn（医价网）、中国政府采购网（ccgp.gov.cn）、医院官网公示、行业报告等多源检索
- 去重 + 交叉验证后，输出标准 7 列 Excel（品牌 / 产品系列 / 产品型号 / 招标单位 / 中标单位 / 中标金额 / 公示日期），按日期倒序

## 适用品类

任意医疗设备：骨科手术机器人、消融设备、内窥镜、CT/MRI、超声、手术导航系统、呼吸机等。

## 安装

### 方式一：放入 WorkBuddy 技能目录（推荐本地使用）

```bash
# 克隆后软链或复制进用户级技能目录
git clone https://github.com/<your-username>/medical-bid-search.git
cp -r medical-bid-search ~/.workbuddy/skills/
```

### 方式二：WorkBuddy 技能市场

在 WorkBuddy 对话中输入 `/install medical-bid-search` 或从推荐市场搜索安装（如已上架）。

## 使用

在 WorkBuddy 对话中直接说，例如：

> 搜索关节置换机器人

技能会：
1. 扩展出 `关节置换手术机器人` `骨科手术机器人` `膝关节置换机器人` `天智航 骨科` `MAKO 关节` 等搜索词，列给你确认
2. 确认检索时间范围（默认近 3 年）
3. 多源检索并交叉验证
4. 输出 Excel 文件

## 数据源与说明

| 数据源 | 角色 | 说明 |
|--------|------|------|
| 120shop.cn（医价网） | 主力 | 产品页含公开中标记录；搜索引擎对站内索引差，需从搜索结果找产品页 URL 再 WebFetch |
| ccgp.gov.cn（中国政府采购网） | 官方验证 | 中标公告权威，用于核定金额 |
| 医院官网公示 | 补充 | 补全前两级缺失条目 |
| 行业报告 | 核对 | 仅用于核对市场总量，不作单条数据源 |

**已知限制：**
- 120shop 每个产品页仅公开前 10 条，其后为付费数据
- 站内搜索接口返回加密数据，无法直接解析
- 军队采购、民营医院密采、试用/租赁装机通常不公开
- 部分记录来自媒体报道，金额/日期可能不够精确，已标注来源

## 示例输出

`examples/` 目录包含一个真实检索示例 `骨科手术机器人中标信息_2024-2026_v2.xlsx`（2024 年至今，33 条去重记录），展示 skill 最终产出的 Excel 形态与列结构（品牌 / 产品系列 / 产品型号 / 招标单位 / 中标单位 / 中标金额 / 公示日期）。

## 提交到 WorkBuddy 技能市场

本技能已通过 `skill-creator` 的 `quick_validate.py` 校验，并可用 `package_skill.py` 打包为 `.skill` 分发文件（zip 格式，顶层目录为 `medical-bid-search/`）。

**重要**：WorkBuddy 推荐市场（BuiltinMarket）是宿主方（WorkBuddy/CodeBuddy 团队）统一管理的**精选市场**，不是自助式 GitHub PR 上架。要上架通常需：

1. 准备好本仓库源码 + 打包好的 `medical-bid-search.skill`
2. 通过 WorkBuddy 官方的技能提交通道（提交表单 / 联系官方团队 / 官方审核流程）提交，由宿主侧完成上架与版本管理
3. 上架后，用户即可在 WorkBuddy 对话中输入 `安装 medical-bid-search`，从推荐市场一键安装

> 说明：仅把仓库推到 GitHub **不会**自动进入推荐市场——推荐市场的 `marketplace-skill-installer` 只检索 BuiltinMarket 索引，不索引任意 GitHub 仓库。GitHub 仓库的价值是作为公开源码托管与协作入口；其他用户若要本地使用，可 `git clone` 后把 `medical-bid-search/` 复制到 `~/.workbuddy/skills/`。

## 文件结构

```
medical-bid-search/
├── SKILL.md                    # 技能定义（必需）
├── README.md                   # 本文件
├── LICENSE                     # MIT
├── .gitignore
├── references/
│   └── known_products.md       # 已知产品型号与 120shop 产品页 URL 速查表
└── examples/
    ├── README.md               # 示例说明
    └── 骨科手术机器人中标信息_2024-2026_v2.xlsx  # 真实检索示例
```

## License

[MIT](./LICENSE) © 2026
