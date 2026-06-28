# GreatSQL 双主复制集群 — 高可用运维手册

> 适用于 GreatSQL 8.4.4-4 双主复制集群  
> 节点A: 192.168.10.202:3306 | 节点B: 192.168.10.203:3306

---

## 一、快速参考

| 操作 | 命令 |
|---|---|
| 全量部署 | `ansible-playbook -i inventory.ini playbooks/site.yml` |
| 仅部署集群 | `ansible-playbook -i inventory.ini playbooks/deploy_cluster.yml` |
| 仅部署监控 | `ansible-playbook -i inventory.ini playbooks/deploy_monitoring.yml` |
| HA 测试 | `ansible-playbook -i inventory.ini playbooks/ha_test.yml` |
| 主A→主B切换 | `ansible-playbook -i inventory.ini playbooks/switch_master.yml -e target_master=B` |
| 主B→主A切换 | `ansible-playbook -i inventory.ini playbooks/switch_master.yml -e target_master=A` |

---

## 二、集群状态检查

### 2.1 复制状态

```bash
# 单节点
ansible -i inventory.ini greatsql_node_a -m command \
  -a "/usr/local/GreatSQL-8.4.4-4-Linux-glibc2.28-x86_64/bin/mysql \
      -u root -p'GreatSQL@2026' -S /data/GreatSQL/run/mysql.sock \
      -e 'SHOW REPLICA STATUS\G'"

# 所有节点
ansible -i inventory.ini greatsql_cluster -m command \
  -a "/usr/local/GreatSQL-8.4.4-4-Linux-glibc2.28-x86_64/bin/mysql \
      -u root -p'GreatSQL@2026' -S /data/GreatSQL/run/mysql.sock \
      -e 'SHOW REPLICA STATUS\G' | grep -E 'Replica_IO_Running|Replica_SQL_Running|Seconds_Behind_Source'"
```

### 2.2 健康检查关键指标

| 指标 | 正常值 | 检查命令 |
|---|---|---|
| IO 线程 | Yes | `SHOW REPLICA STATUS` → Replica_IO_Running |
| SQL 线程 | Yes | `SHOW REPLICA STATUS` → Replica_SQL_Running |
| 延迟 | 0 | `SHOW REPLICA STATUS` → Seconds_Behind_Source |
| 读写模式 | 双主均可写 | `SELECT @@read_only, @@super_read_only` |
| GTID | 一致 | `SELECT @@gtid_executed` |

### 2.3 监控面板

| 服务 | 地址 |
|---|---|
| Grafana Dashboard | http://192.168.10.201:3000 (admin/admin@2026) |
| Prometheus | http://192.168.10.201:9090 |
| Alertmanager | http://192.168.10.201:9093 |

---

## 三、计划内切换操作

### 3.1 主A → 主B 切换

```bash
cd /Users/monkey/greatsql-zhuzhu
ansible-playbook -i inventory.ini playbooks/switch_master.yml -e target_master=B
```

**执行过程**：
1. 主A 设为 READ_ONLY（停止写入）
2. 等待主B 复制延迟归零
3. 主B 设为可写（接管服务）
4. 验证切换后状态

### 3.2 主B → 主A 切换

```bash
ansible-playbook -i inventory.ini playbooks/switch_master.yml -e target_master=A
```

### 3.3 手动切换（不用 Ansible）

```sql
-- 步骤1: 在旧主上设置为只读
SET GLOBAL read_only = ON;
SET GLOBAL super_read_only = ON;

-- 步骤2: 在新主上检查延迟
SHOW REPLICA STATUS\G
-- 确认 Seconds_Behind_Source = 0

-- 步骤3: 在新主上设置为可写
SET GLOBAL read_only = OFF;
SET GLOBAL super_read_only = OFF;
```

---

## 四、故障应急处理

### 4.1 节点宕机

**现象**: 对端 `SHOW REPLICA STATUS` 显示 `Replica_IO_Running: Connecting`

**处理步骤**:
```bash
# 1. 检查宕机节点状态
ansible -i inventory.ini greatsql_cluster -m systemd -a "name=mysqld state=started"

# 2. 若节点已恢复，启动复制
ansible -i inventory.ini greatsql_node_a -m command \
  -a "/usr/local/GreatSQL-8.4.4-4-Linux-glibc2.28-x86_64/bin/mysql \
      -u root -p'GreatSQL@2026' -S /data/GreatSQL/run/mysql.sock \
      -e 'START REPLICA;'"

# 3. 验证恢复
# 检查 Replica_IO_Running = Yes, Replica_SQL_Running = Yes
```

### 4.2 复制中断

```sql
-- 查看错误原因
SHOW REPLICA STATUS\G
-- 关注: Last_IO_Error / Last_SQL_Error

-- GTID 模式下恢复（跳过错误需谨慎）
-- 1. 注入空事务跳过（若确认为可安全跳过的错误）
SET GTID_NEXT='<出错的 GTID>';
BEGIN; COMMIT;
SET GTID_NEXT='AUTOMATIC';

-- 2. 重启复制
START REPLICA;
```

### 4.3 复制延迟过大

```sql
-- 检查延迟原因
SHOW REPLICA STATUS\G
-- Seconds_Behind_Source 持续增长

-- 可能原因:
-- 1. SQL 线程单线程回放瓶颈 → 启用并行复制
SET GLOBAL replica_parallel_workers = 4;
SET GLOBAL replica_parallel_type = 'LOGICAL_CLOCK';

-- 2. 大事务阻塞 → 检查当前正在执行的 SQL
SHOW PROCESSLIST;
```

### 4.4 数据不一致

```sql
-- 对比两端 GTID 集合
-- 节点A:
SELECT @@gtid_executed;
-- 节点B:
SELECT @@gtid_executed;

-- 若 GTID 不一致，使用 pt-table-checksum 检查
-- 修复：pt-table-sync 或通过 Clone 重建从库
```

---

## 五、日常运维操作

### 5.1 查看连接数

```sql
-- 按来源 IP 统计
SELECT SUBSTRING_INDEX(HOST, ':', 1) AS ip, COUNT(*) AS cnt
FROM information_schema.processlist
GROUP BY ip ORDER BY cnt DESC;

-- 活跃连接
SELECT COUNT(*) FROM information_schema.processlist WHERE COMMAND != 'Sleep';
```

### 5.2 查看慢查询

```sql
-- Top 10 慢查询
SELECT DIGEST_TEXT, COUNT_STAR, SUM_ROWS_SENT,
       AVG_TIMER_WAIT/1000000000 AS avg_ms,
       MAX_TIMER_WAIT/1000000000 AS max_ms
FROM performance_schema.events_statements_summary_by_digest
ORDER BY AVG_TIMER_WAIT DESC LIMIT 10;
```

### 5.3 检查磁盘使用

```bash
# 数据目录
du -sh /data/GreatSQL/data/
# binlog 目录
du -sh /data/GreatSQL/log/
# binlog 数量
ls /data/GreatSQL/log/binlog.* | wc -l
```

### 5.4 Binlog 清理

```sql
-- 保留 7 天
SET GLOBAL binlog_expire_logs_seconds = 604800;

-- 手动清理指定时间点之前
PURGE BINARY LOGS BEFORE '2026-06-21 00:00:00';
```

---

## 六、备份恢复

### 6.1 备份脚本

在节点A（双主节点）上执行物理备份：

```bash
/usr/local/bin/xtrabackup_full.sh
```

备份存储位置: `/data/backup/`，保留 7 天。

### 6.2 从备份恢复

```bash
# 1. 停止 MySQL
systemctl stop mysqld

# 2. 清空数据目录
rm -rf /data/GreatSQL/data/*

# 3. 准备备份
xtrabackup --prepare --target-dir=/data/backup/latest

# 4. 恢复
xtrabackup --copy-back --target-dir=/data/backup/latest
chown -R mysql:mysql /data/GreatSQL/data

# 5. 启动 MySQL
systemctl start mysqld

# 6. 配置复制
# 获取恢复点的 binlog 文件和位置
cat /data/backup/latest/xtrabackup_binlog_info
```

---

## 七、安全加固检查

| 检查项 | 当前状态 |
|---|---|
| root 密码策略 | ✅ 强密码 |
| 防火墙 | ✅ 已关闭 (内网环境) |
| SELinux | ✅ 已关闭 |
| 匿名用户 | 需确认 |
| test 数据库 | 需确认 |
| 远程 root 登录 | 仅限内网 |
| SSL 连接 | 建议启用 |

---

## 八、版本升级注意事项

1. **GreatSQL 8.4.4-4** 使用新版 `REPLICA` / `SOURCE` 语法
2. `SHOW SLAVE STATUS` → `SHOW REPLICA STATUS`
3. `log_slave_updates` → `log_replica_updates`
4. `Seconds_Behind_Master` → `Seconds_Behind_Source`
5. 半同步变量：`rpl_semi_sync_master_*` → `rpl_semi_sync_source_*`

---
> 最后更新: 2026-06-28
