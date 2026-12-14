# SQL

MySQL 学习示例。

## 生成 10 万行测试数据

[`insert_data_by_sql`](insert_data_by_sql) 用存储过程生成 100,000 行数据。每次导入都会重建目标库中的
`foo` 表和 `load_foo_test_data` 存储过程，请使用专门的练习库。

在仓库目录运行下面的命令，将 `learner` 换成有权限创建和使用练习库的 MySQL 用户。
已经创建 `sql_practice` 时，从第二条命令开始。脚本使用 `DELIMITER`，请用 `mysql` 客户端导入。

```sh
mysql -u learner -p -e 'CREATE DATABASE sql_practice CHARACTER SET utf8mb4'
mysql -u learner -p --default-character-set=utf8mb4 --database=sql_practice < insert_data_by_sql
```

导入后查询行数，`row_count` 应为 `100000`。再次导入后预期行数相同。

```sh
mysql -u learner -p --database=sql_practice -e 'SELECT COUNT(*) AS row_count FROM foo'
```
