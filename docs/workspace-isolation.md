# 工作区数据隔离

对应[学习路线](../ROADMAP.md)的数据库与后端服务阶段。目标是让同一个用户可以加入多个工作区，同时限制每次请求只能访问当前工作区的任务。

## 数据模型

- `workspaces` 使用 `id` 作为主键。
- `memberships` 使用 `(workspace_id, user_id)` 作为联合主键，防止重复加入。
- `tasks` 使用 `id` 作为主键，保存 `workspace_id`、`title` 和 `status`。为按状态筛选的列表建立 `(workspace_id, status)` 索引。
- 两张表的 `workspace_id` 均为非空外键，引用 `workspaces.id`。

## 查询练习

创建工作区 A 和 B，各放入一条任务 A1 和 B1。让小林只加入 A，小陈同时加入 A 和 B。下面的 PostgreSQL 参数化查询用来读取任务详情。后端从已验证的会话取用户 ID 作为 `$1`，将请求中的工作区 ID 和任务 ID 分别绑定到 `$2` 和 `$3`。

```sql
SELECT t.id, t.title, t.status
FROM tasks AS t
JOIN memberships AS m ON m.workspace_id = t.workspace_id
WHERE m.user_id = $1
  AND t.workspace_id = $2
  AND t.id = $3;
```

## 验收用例

| 用户 | 请求工作区 | 任务 | 预期结果 |
| --- | --- | --- | --- |
| 小林 | A | A1 | 返回 A1 |
| 小林 | B | B1 | 无结果，用户不是成员 |
| 小陈 | A | B1 | 无结果，任务不属于当前工作区 |
| 小陈 | B | B1 | 返回 B1 |

将同样的条件写入更新语句，重复上述用例。对于两条无结果的请求，检查受影响行数为零，再由有权限的成员读取任务，确认内容未变。
