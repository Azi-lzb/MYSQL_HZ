# MYSQL_HZ SQL 数据说明

本仓库用于保存本地 MySQL 模拟数据库 SQL，以及 MaxCompute（ODPS SQL）生产表结构参考文件。

本地开发环境使用 MySQL 进行数据模拟；生产环境查询需要按 MaxCompute 语法编写，并使用 `odps_guangddtc.` 项目前缀。

## 目录结构

### `data/`

MySQL 数据库脚本：

| 文件 | 用途 |
| :--- | :--- |
| `hzpbcbackup.sql` | 数据库备份 SQL |
| `mysql_create_tables.sql` | MySQL 建表语句 |
| `mysql_seed_data.sql` | 本地模拟数据 |

### `table/`

MaxCompute 表结构参考文件。每个 Excel 文件对应一张生产表，可用于核对字段名、数据类型和业务含义。

## 常用表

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

## MaxCompute SQL 注意事项

1. 生产环境表名应带项目前缀，例如：

```sql
odps_guangddtc.dwd_js_201_cldwdk_guangd
```

2. 查询必须包含分区字段过滤，通常为 `dt` 或 `ds`，避免全表扫描。例如：

```sql
WHERE dt >= 202507
```

3. MySQL 语法迁移到 MaxCompute 时，需要注意函数差异：

| MySQL | MaxCompute |
| :--- | :--- |
| `DATE_FORMAT(d, '%Y-%m-%d')` | `TO_CHAR(d, 'yyyy-mm-dd')` |
| `NOW()` | `GETDATE()` |
| `IFNULL(x, y)` | `NVL(x, y)` 或 `COALESCE(x, y)` |

4. MaxCompute 不支持 MySQL 风格的行级 `UPDATE`、`DELETE` 和事务操作。

5. 编写 SQL 前，建议先通过 `table/` 中的 Excel 文件核对生产表字段。
