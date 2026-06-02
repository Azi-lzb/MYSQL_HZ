# hzpbc 数据库项目说明

## 数据库表名对应关系

| 表名 | 业务描述 |
| :--- | :--- |
| `dwd_js_102_ftykhx_guangd` | 非同业客户信息 |
| `dwd_js_102_grkhxx_guangd` | 个人客户信息 |
| `dwd_js_201_cldwdk_guangd` | 存量单位贷款信息 |
| `dwd_js_201_clgrdk_guangd` | 存量个人贷款信息 |
| `dwd_js_201_dwdkfs_guangd` | 单位贷款发生额信息 |
| `dwd_js_201_grdkfs_guangd` | 个人贷款发生额信息 |
| `dwd_js_202_dwckfs_guangd` | 单位存款发生额信息 |
| `dwd_js_202_ftydwc_guangd` | 非同业单位存款信息 |

## 项目目录结构
- `data/`: 存放原始 SQL 导出文件 `hzpbc.sql`。
- `sqlSelect01/`: 存放各类业务查询 SQL 脚本。
- `agents.md`: SQL 专家助手角色定义。

## 码表离线网页版

- 生成脚本：`scripts/generate_codebook_html.py`
- 输出文件：`index.html`
- 数据来源：`rules/金融基础数据统计校验规则（通用）.xlsx`

### 使用方式

1. 重新生成页面

```bash
python scripts/generate_codebook_html.py
```

2. 打开页面

直接双击项目根目录下的 `index.html` 即可离线查询码表。

### 适用场景

- 按 `码表编号`、`码表名称`、`代码`、`名称/含义` 快速搜索
- 左侧选择码表，右侧查看明细
- 点击代码列可直接复制

### 更新方式

当 Excel 码表有更新时，只需要重新运行一次生成脚本，`index.html` 会同步刷新。

## CHM 法规帮助中心网页版

- 生成脚本：`scripts/generate_chm_help_center.py`
- 数据来源：`rules/金融统计法律法规和制度汇编20250615.chm`
- 输出文件：`laws_and_rules.html`
- 资源目录：`laws_and_rules_assets/`

### 使用方式

1. 重新生成法规帮助中心

```bash
python scripts/generate_chm_help_center.py
```

2. 打开页面

直接打开项目根目录下的 `laws_and_rules.html`。

### 页面能力

- 左侧目录树浏览法规和制度
- 顶部关键字搜索页面标题和正文摘要
- 右侧原文阅读区保留 CHM 解包后的页面内容
- 右上角 `关于` 悬停查看来源说明

### 更新方式

当 CHM 文件更新后，重新运行一次生成脚本即可同步刷新页面和资源目录。
