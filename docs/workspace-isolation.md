# 店铺数据隔离

对应[学习路线](../ROADMAP.md)的数据库与后端服务阶段。目标是让同一个用户可以加入多个店铺，同时限制每次请求只能访问当前店铺的采购单。这里将店铺视为租户工作区，示例使用全局唯一的内部主键。

## 数据模型

- `shops` 使用 `id` 作为主键。
- `memberships` 使用 `(shop_id, user_id)` 作为联合主键，防止重复加入。
- `purchase_orders` 使用 `id` 作为主键，保存 `shop_id`、`order_number` 和 `status`。店铺内采购单号唯一。为按状态筛选的列表建立 `(shop_id, status)` 索引。
- 两张表的 `shop_id` 均为非空外键，引用 `shops.id`。

## 查询练习

创建店铺 A 和 B，各放入一张采购单 PO-7 和 PO-8。让小林只加入 A，小陈同时加入 A 和 B。下面的 PostgreSQL 参数化查询用来读取采购单详情。后端从已验证的会话取用户 ID 作为 `$1`，将请求中的店铺 ID 和采购单号分别绑定到 `$2` 和 `$3`。

```sql
SELECT t.id, t.order_number, t.status
FROM purchase_orders AS t
JOIN memberships AS m ON m.shop_id = t.shop_id
WHERE m.user_id = $1
  AND t.shop_id = $2
  AND t.order_number = $3;
```

## 验收用例

| 用户 | 请求店铺 | 采购单 | 预期结果 |
| --- | --- | --- | --- |
| 小林 | A | PO-7 | 返回 PO-7 |
| 小林 | B | PO-8 | 无结果，用户不是成员 |
| 小陈 | A | PO-8 | 无结果，采购单不属于当前店铺 |
| 小陈 | B | PO-8 | 返回 PO-8 |

将同样的条件写入更新语句，重复上述用例。对于两条无结果的请求，检查受影响行数为零，再由有权限的成员读取采购单，确认内容未变。
