# eNSP 园区网实验 · 全套配置 v2（按你自己的连线重写）

> 来源：你 2026-11-25 发来的两张 eNSP 拓扑截图（自己连线的版本）。设备名、端口全部以你的截图为准。
> v1（按老师原图口号写的那份）作废，用这份。配置顺序：LSW3 核心 → LSW6 汇聚 → 各接入 → FW1/FW2 → AR1 → 终端。每配完一台 `save`。
> 模型假设：防火墙 USG6000V，交换机 S5700 系列，AR1 为 AR 系列（eNSP 默认型号命令通用）。

## 你的设备名 ↔ 功能对照

| 你的设备 | 功能 | 管理IP(VLAN40) |
|---|---|---|
| LSW1 | 出口交换机（FW 与 AR1 之间，不用配） | — |
| AR1 | 外网路由器 | — |
| LSW2 | 外网交换机（PC1、Server1，不用配） | — |
| FW1 / FW2 | 防火墙主 / 备 | 40.1 / 40.2 |
| LSW3 | 核心 | 40.3 |
| LSW6 | 汇聚 | 40.9 |
| LSW7 | 办公接入（PC5、PC6） | 40.4 |
| LSW8 | 宿舍接入（PC7、PC8、Client2） | 40.5 |
| LSW5 | 教学接入（PC2、PC3、PC4） | 40.6 |
| LSW4 | DMZ 接入（Server2、Server3、Server4） | 40.7 |
| LSW9 | 管理+教学PC4 接入（PC9、PC10、Cloud1） | 40.8 |

## 配之前先看这 5 处（都是我按图推定的，配错了改一行就行）

1. **Server2/Server3/Server4 按从上到下 = WEB/FTP/DNS**（和老师原图的顺序一致）。如果你的打算是别的顺序，把 LSW4 三个口的 access VLAN 对调即可。
2. **PC9 = 管理PC（VLAN40）、PC10 = 教学区PC4（VLAN20）**。如果反了，把 LSW9 的 GE0/0/2、GE0/0/3 两个口的 VLAN 对调。
3. **LSW5 上 PC3 的口（GE0/0/3）标签被设备名挡住了**，我是按 GE0/0/2、/3、/4 的顺序推定的，配的时候扫一眼。
4. **核心↔汇聚的聚合口按你的实际连线**：LSW3 的 GE0/0/5、0/0/6、0/0/7 ↔ LSW6 的 GE0/0/1、0/0/2、0/0/3，做静态 LACP（需求2 的实现方式不变，只是口号跟你连线走）。
5. **FW2 各 VLAN 真实地址按 `.2`、VRRP 虚拟网关 `.254`**（同 v1 的理由：两台不能都占 `.1`）；需求4 的 FTP 按"教学+办公整网段放行、宿舍禁访"处理（老师原图里"教学区Client"没有对应设备，若只要 Client1，把 permit_ftp 的源改成 192.168.10.102/32）。

## 地址总表

| 网段 | VLAN | 网关（VRRP 虚拟） | FW1 真实 | FW2 真实 |
|---|---|---|---|---|
| 办公区 192.168.10.0/24 | 10 | .254 | .1 | .2 |
| 教学区 192.168.20.0/24 | 20 | .254 | .1 | .2 |
| 宿舍区 192.168.30.0/24 | 30 | .254 | .1 | .2 |
| 管理区 192.168.40.0/24 | 40 | .254 | .1 | .2 |
| DMZ-WEB 192.168.100.0/24 | 100 | .254 | .1 | .2 |
| DMZ-FTP 192.168.101.0/24 | 101 | .254 | .1 | .2 |
| DMZ-DNS 192.168.102.0/24 | 102 | .254 | .1 | .2 |
| 防火墙出口 172.16.1.0/24 | — | 172.16.1.254（FW1 .1 / FW2 .2，AR1 .3） | | |
| 心跳 10.0.0.0/24 | — | FW1 10.0.0.1 / FW2 10.0.0.2（GE1/0/6 直连，心跳口划入 trust 区） | | |
| 外网 192.168.1.0/24 | — | AR1 192.168.1.254；PC1 .2；Server1 .1 | | |

终端 IP：PC5 10.100、PC6 10.101、Client1 10.102；PC2 20.100、PC3 20.101、PC4 20.102、PC10 20.103；PC7 30.100、PC8 30.101、Client2 30.102；PC9 40.100；Server2 100.100、Server3 101.100、Server4 102.100。网关一律填本网段 `.254`，DNS 填 192.168.102.100。

---

## 一、核心 LSW3

```text
system-view
sysname LSW3
vlan batch 10 20 30 40 100 101 102
#
interface Vlanif40
 ip address 192.168.40.3 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
# GE0/0/1 接 FW1、GE0/0/2 接 FW2（放行全部 VLAN）
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 10 20 30 40 100 101 102
quit
interface GigabitEthernet 0/0/2
 port link-type trunk
 port trunk allow-pass vlan 10 20 30 40 100 101 102
quit
# GE0/0/3 接 LSW4（DMZ + 管理）
interface GigabitEthernet 0/0/3
 port link-type trunk
 port trunk allow-pass vlan 40 100 101 102
quit
# GE0/0/4 接 LSW5（教学 + 管理）
interface GigabitEthernet 0/0/4
 port link-type trunk
 port trunk allow-pass vlan 20 40
quit
# GE0/0/8 接 LSW9（管理 + 教学PC4）
interface GigabitEthernet 0/0/8
 port link-type trunk
 port trunk allow-pass vlan 20 40
quit
# 与 LSW6 静态 LACP 聚合：本端 GE0/0/5、0/0/6、0/0/7
interface Eth-Trunk 1
 mode lacp-static
 port link-type trunk
 port trunk allow-pass vlan 10 20 30 40
quit
interface GigabitEthernet 0/0/5
 eth-trunk 1
quit
interface GigabitEthernet 0/0/6
 eth-trunk 1
quit
interface GigabitEthernet 0/0/7
 eth-trunk 1
quit
save
```

## 二、汇聚 LSW6

```text
system-view
sysname LSW6
vlan batch 10 20 30 40
#
interface Vlanif40
 ip address 192.168.40.9 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
# 与 LSW3 静态 LACP 聚合：本端 GE0/0/1、0/0/2、0/0/3
interface Eth-Trunk 1
 mode lacp-static
 port link-type trunk
 port trunk allow-pass vlan 10 20 30 40
quit
interface GigabitEthernet 0/0/1
 eth-trunk 1
quit
interface GigabitEthernet 0/0/2
 eth-trunk 1
quit
interface GigabitEthernet 0/0/3
 eth-trunk 1
quit
# GE0/0/4 接 LSW7（办公 + 管理）
interface GigabitEthernet 0/0/4
 port link-type trunk
 port trunk allow-pass vlan 10 40
quit
# GE0/0/5 接 LSW8（宿舍 + 管理）
interface GigabitEthernet 0/0/5
 port link-type trunk
 port trunk allow-pass vlan 30 40
quit
# GE0/0/6 直连 Client1（办公区）
interface GigabitEthernet 0/0/6
 port link-type access
 port default vlan 10
 description Client1-192.168.10.102
quit
save
```

## 三、接入 LSW7（办公区 PC5、PC6）

```text
system-view
sysname LSW7
vlan batch 10 40
#
interface Vlanif40
 ip address 192.168.40.4 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 10 40
quit
interface GigabitEthernet 0/0/2
 port link-type access
 port default vlan 10
 description PC5-192.168.10.100
quit
interface GigabitEthernet 0/0/3
 port link-type access
 port default vlan 10
 description PC6-192.168.10.101
quit
save
```

## 四、接入 LSW8（宿舍区 PC7、PC8、Client2）

```text
system-view
sysname LSW8
vlan batch 30 40
#
interface Vlanif40
 ip address 192.168.40.5 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 30 40
quit
interface GigabitEthernet 0/0/2
 port link-type access
 port default vlan 30
 description PC7-192.168.30.100
quit
interface GigabitEthernet 0/0/3
 port link-type access
 port default vlan 30
 description PC8-192.168.30.101
quit
interface GigabitEthernet 0/0/4
 port link-type access
 port default vlan 30
 description Client2-192.168.30.102
quit
save
```

## 五、接入 LSW5（教学区 PC2、PC3、PC4）

```text
system-view
sysname LSW5
vlan batch 20 40
#
interface Vlanif40
 ip address 192.168.40.6 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 20 40
quit
interface GigabitEthernet 0/0/2
 port link-type access
 port default vlan 20
 description PC2-192.168.20.100
quit
interface GigabitEthernet 0/0/3
 port link-type access
 port default vlan 20
 description PC3-192.168.20.101
quit
interface GigabitEthernet 0/0/4
 port link-type access
 port default vlan 20
 description PC4-192.168.20.102
quit
save
```

## 六、接入 LSW4（DMZ：Server2=WEB、Server3=FTP、Server4=DNS）

```text
system-view
sysname LSW4
vlan batch 40 100 101 102
#
interface Vlanif40
 ip address 192.168.40.7 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 40 100 101 102
quit
interface GigabitEthernet 0/0/2
 port link-type access
 port default vlan 100
 description Server2-WEB-192.168.100.100
quit
interface GigabitEthernet 0/0/3
 port link-type access
 port default vlan 101
 description Server3-FTP-192.168.101.100
quit
interface GigabitEthernet 0/0/4
 port link-type access
 port default vlan 102
 description Server4-DNS-192.168.102.100
quit
save
```

## 七、接入 LSW9（PC9=管理、PC10=教学PC4、Cloud1）

```text
system-view
sysname LSW9
vlan batch 20 40
#
interface Vlanif40
 ip address 192.168.40.8 24
quit
ip route-static 0.0.0.0 0.0.0.0 192.168.40.254
#
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 20 40
quit
interface GigabitEthernet 0/0/2
 port link-type access
 port default vlan 40
 description PC9-GuanLi-192.168.40.100
quit
interface GigabitEthernet 0/0/3
 port link-type access
 port default vlan 20
 description PC10-JiaoXuePC4-192.168.20.103
quit
# GE0/0/4 接 Cloud1：实验不涉及出云，不配
save
```

## 八、LSW1 / LSW2

不用配。默认 VLAN1 二层转发即可：LSW1 把 FW1、FW2 上行口和 AR1 串在 172.16.1.0/24 同一广播域；LSW2 把 AR1、PC1、Server1 串在 192.168.1.0/24。

---

> **区域设计（重要）**：四个业务 VLAN 必须拆成独立安全区域（office/teaching/dorm/mgmt），不能都塞进 trust——USG 对同一区域内部的流量默认放行、安全策略不生效，需求 6 的"宿舍禁访办公"只有拆区后才能拦住。FW2 上的建区和接口归属不会被 HRP 同步，必须在 FW2 上同样配一遍；安全策略只在 FW1 配，HRP 会同步。

> **2026-11-25 重建说明**：旧 FW1/FW2 的 HRP 从未配对成功——两台 Role 都是 active、peer 始终 unknown，FW2 策略只有 1 条 default；试过重启 HRP 进程、按序整机重启、把心跳换到 GE1/0/2，都没通。兜底办法是删掉两台、重建干净的 USG6000V：先另存工程备份 → 停机删除 FW1/FW2（其他设备不动）→ 拖入两台新 USG6000V 改名 FW1/FW2，**先连好线再开机**：FW1 GE1/0/0→LSW1 GE0/0/1、FW2 GE1/0/0→LSW1 GE0/0/2、FW1 GE0/0/0→LSW3 GE0/0/1、FW2 GE0/0/0→LSW3 GE0/0/2、心跳 FW1 GE1/0/1↔FW2 GE1/0/1 → 先粘 FW1 第 1–9 段、再粘 FW2 第 1–3 段，每段粘完等提示符刷完再粘下一段，出 Error 就停下截图。验：FW1 `display hrp state` peer 出现、FW2 `display security-policy rule all` Total 变 23（这是重建当时的目标——当时还没有下面那 3 条 hrp 策略；按现版配置应为 26）。
> **2026-11-25 心跳修正（依据老师指导书步骤 3 第五步）**：重建后 HRP 仍 peer unknown，原因是心跳报文在这台 USG 上按 trust 与 local 之间的流量处理、会被安全策略默认拒绝拦掉。老师的做法：心跳口用 GE1/0/6，划入 trust 区并 `service-manage all permit`；在 `hrp enable` 之前先建三条策略 `hrp`（trust→trust）、`hrp_local`（trust→local）、`local_hrp`（local→trust），两台都要配（同步开始前 FW2 靠本地这三条听心跳）。FW1/FW2 配置段已按此更新；配对成功后 FW2 策略 Total 应为 26（22 条业务 + 3 条 hrp + default）。 **已验证（2026-11-25 19:05）：按此法改完后 FW1 `display hrp state` 显示 peer: standby、状态由 abnormal 变为 normal，FW2 提示符为 HRP_S——HRP 配对成功，这是排查两小时后的最终根因与解法。**
> **2026-11-25 晚断点（19:33 用户暂停，明日再续）**：HRP 已配对（FW1 主 / FW2 备 / normal），业务流量已通。FW2 策略 Total 仍为 4：自动同步不推送，且备机状态下 `security-policy` 被锁（报错 `The device is in HRP standby state, so this command can not be executed.`）。**下一步（未执行）**：停 FW1 让 FW2 转主（HRP_M）→ 在 FW2 上先 `system-view` 再粘第 0 段（nat server WEB80 + firewall detect ftp）与策略 1/4~4/4 → Total 应为 26、`display nat server` 应有 WEB80 → 启动 FW1，等约 1 分钟抢占恢复（FW1 回 HRP_M、FW2 回 HRP_S）→ 做需求 5 拔 FW1 线的切换实测。其后依次验：需求 2（LSW3/LSW6 `display eth-trunk 1` 三成员 Selected）、需求 3（PC9 十五个目标完整重测）、需求 1 补测（PC2→PC5、PC5→PC7）、需求 4（Server3 开 FTP，Client1/PC2 主动模式应成功，PC7 应失败但能 ping 通服务器）、需求 7（PC5 浏览器开 http://172.16.1.254）。



> 以下 12 段与聊天里发的分段内容相同，只是 eNSP 单次粘贴放不下整台配置才拆开——照着文件粘和照着聊天粘是一样的。

## 九、FW1（主）

### FW1 第 1 段（接口上）

```text
system-view
sysname FW1
interface GigabitEthernet 1/0/0
 ip address 172.16.1.1 24
 service-manage ping permit
 vrrp vrid 1 virtual-ip 172.16.1.254 active
quit
interface GigabitEthernet 1/0/6
 ip address 10.0.0.1 24
 service-manage all permit
quit
interface GigabitEthernet 0/0/0.10
 vlan-type dot1q 10
 ip address 192.168.10.1 24
 service-manage ping permit
 vrrp vrid 10 virtual-ip 192.168.10.254 active
quit
interface GigabitEthernet 0/0/0.20
 vlan-type dot1q 20
 ip address 192.168.20.1 24
 service-manage ping permit
 vrrp vrid 20 virtual-ip 192.168.20.254 active
quit
```

### FW1 第 2 段（接口中）

```text
interface GigabitEthernet 0/0/0.30
 vlan-type dot1q 30
 ip address 192.168.30.1 24
 service-manage ping permit
 vrrp vrid 30 virtual-ip 192.168.30.254 active
quit
interface GigabitEthernet 0/0/0.40
 vlan-type dot1q 40
 ip address 192.168.40.1 24
 service-manage ping permit
 vrrp vrid 40 virtual-ip 192.168.40.254 active
quit
interface GigabitEthernet 0/0/0.100
 vlan-type dot1q 100
 ip address 192.168.100.1 24
 service-manage ping permit
 vrrp vrid 100 virtual-ip 192.168.100.254 active
quit
```

### FW1 第 3 段（接口下）

```text
interface GigabitEthernet 0/0/0.101
 vlan-type dot1q 101
 ip address 192.168.101.1 24
 service-manage ping permit
 vrrp vrid 101 virtual-ip 192.168.101.254 active
quit
interface GigabitEthernet 0/0/0.102
 vlan-type dot1q 102
 ip address 192.168.102.1 24
 service-manage ping permit
 vrrp vrid 102 virtual-ip 192.168.102.254 active
quit
```

### FW1 第 4 段（区域）

```text
firewall zone name office
 set priority 80
 add interface GigabitEthernet 0/0/0.10
quit
firewall zone name teaching
 set priority 75
 add interface GigabitEthernet 0/0/0.20
quit
firewall zone name dorm
 set priority 70
 add interface GigabitEthernet 0/0/0.30
quit
firewall zone name mgmt
 set priority 90
 add interface GigabitEthernet 0/0/0.40
quit
firewall zone dmz
 add interface GigabitEthernet 0/0/0.100
 add interface GigabitEthernet 0/0/0.101
 add interface GigabitEthernet 0/0/0.102
quit
firewall zone untrust
 add interface GigabitEthernet 1/0/0
quit
firewall zone trust
 add interface GigabitEthernet 1/0/6
quit
```

### FW1 第 5 段（热备/路由/NAT）

```text
vrrp virtual-ip ping enable
security-policy
 rule name hrp
  source-zone trust
  destination-zone trust
  action permit
  quit
 rule name hrp_local
  source-zone trust
  destination-zone local
  action permit
  quit
 rule name local_hrp
  source-zone local
  destination-zone trust
  action permit
  quit
quit
hrp enable
hrp interface GigabitEthernet 1/0/6 remote 10.0.0.2
hrp mirror session enable
ip route-static 0.0.0.0 0.0.0.0 172.16.1.3
nat server WEB80 protocol tcp global 172.16.1.254 80 inside 192.168.1.1 80
firewall detect ftp
```

### FW1 第 6 段（策略 1/4）

```text
security-policy
 rule name deny_dorm_to_office
  source-zone dorm
  destination-zone office
  source-address 192.168.30.0 24
  destination-address 192.168.10.0 24
  action deny
  quit
 rule name deny_dorm_to_ftp
  source-zone dorm
  destination-zone dmz
  source-address 192.168.30.0 24
  destination-address 192.168.101.100 32
  service ftp
  action deny
  quit
 rule name permit_teaching_to_office
  source-zone teaching
  destination-zone office
  action permit
  quit
 rule name permit_office_to_teaching
  source-zone office
  destination-zone teaching
  action permit
  quit
 rule name permit_teaching_to_dorm
  source-zone teaching
  destination-zone dorm
  action permit
  quit
 rule name permit_dorm_to_teaching
  source-zone dorm
  destination-zone teaching
  action permit
  quit
 rule name permit_office_to_dorm
  source-zone office
  destination-zone dorm
  action permit
  quit
quit
```

### FW1 第 7 段（策略 2/4）

```text
security-policy
 rule name permit_mgmt_to_office
  source-zone mgmt
  destination-zone office
  source-address 192.168.40.100 32
  action permit
  quit
 rule name permit_mgmt_to_teaching
  source-zone mgmt
  destination-zone teaching
  source-address 192.168.40.100 32
  action permit
  quit
 rule name permit_mgmt_to_dorm
  source-zone mgmt
  destination-zone dorm
  source-address 192.168.40.100 32
  action permit
  quit
 rule name permit_mgmt_to_dmz
  source-zone mgmt
  destination-zone dmz
  source-address 192.168.40.100 32
  action permit
  quit
 rule name permit_ftp
  source-zone office
  destination-zone dmz
  source-address 192.168.10.0 24
  destination-address 192.168.101.100 32
  service ftp
  action permit
  quit
 rule name permit_ftp_teaching
  source-zone teaching
  destination-zone dmz
  source-address 192.168.20.0 24
  destination-address 192.168.101.100 32
  service ftp
  action permit
  quit
quit
```

### FW1 第 8 段（策略 3/4）

```text
security-policy
 rule name permit_dns_office
  source-zone office
  destination-zone dmz
  destination-address 192.168.102.100 32
  service dns
  action permit
  quit
 rule name permit_dns_teaching
  source-zone teaching
  destination-zone dmz
  destination-address 192.168.102.100 32
  service dns
  action permit
  quit
 rule name permit_dns_dorm
  source-zone dorm
  destination-zone dmz
  destination-address 192.168.102.100 32
  service dns
  action permit
  quit
 rule name permit_office_to_extweb
  source-zone office
  destination-zone untrust
  source-address 192.168.10.0 24
  destination-address 172.16.1.254 32
  service http
  action permit
  quit
 rule name permit_office_to_extweb_real
  source-zone office
  destination-zone untrust
  source-address 192.168.10.0 24
  destination-address 192.168.1.1 32
  service http
  action permit
  quit
quit
```

### FW1 第 9 段（策略 4/4 + 保存）

```text
security-policy
 rule name permit_mgmt_to_local_ping
  source-zone mgmt
  destination-zone local
  service icmp
  action permit
  quit
 rule name permit_office_to_local_ping
  source-zone office
  destination-zone local
  service icmp
  action permit
  quit
 rule name permit_teaching_to_local_ping
  source-zone teaching
  destination-zone local
  service icmp
  action permit
  quit
 rule name permit_dorm_to_local_ping
  source-zone dorm
  destination-zone local
  service icmp
  action permit
  quit
quit
save
```

---

## 十、FW2（备）

### FW2 第 1 段（接口上）

```text
system-view
sysname FW2
interface GigabitEthernet 1/0/0
 ip address 172.16.1.2 24
 service-manage ping permit
 vrrp vrid 1 virtual-ip 172.16.1.254 standby
quit
interface GigabitEthernet 1/0/6
 ip address 10.0.0.2 24
 service-manage all permit
quit
interface GigabitEthernet 0/0/0.10
 vlan-type dot1q 10
 ip address 192.168.10.2 24
 service-manage ping permit
 vrrp vrid 10 virtual-ip 192.168.10.254 standby
quit
interface GigabitEthernet 0/0/0.20
 vlan-type dot1q 20
 ip address 192.168.20.2 24
 service-manage ping permit
 vrrp vrid 20 virtual-ip 192.168.20.254 standby
quit
```

### FW2 第 2 段（接口下）

```text
interface GigabitEthernet 0/0/0.30
 vlan-type dot1q 30
 ip address 192.168.30.2 24
 service-manage ping permit
 vrrp vrid 30 virtual-ip 192.168.30.254 standby
quit
interface GigabitEthernet 0/0/0.40
 vlan-type dot1q 40
 ip address 192.168.40.2 24
 service-manage ping permit
 vrrp vrid 40 virtual-ip 192.168.40.254 standby
quit
interface GigabitEthernet 0/0/0.100
 vlan-type dot1q 100
 ip address 192.168.100.2 24
 service-manage ping permit
 vrrp vrid 100 virtual-ip 192.168.100.254 standby
quit
interface GigabitEthernet 0/0/0.101
 vlan-type dot1q 101
 ip address 192.168.101.2 24
 service-manage ping permit
 vrrp vrid 101 virtual-ip 192.168.101.254 standby
quit
interface GigabitEthernet 0/0/0.102
 vlan-type dot1q 102
 ip address 192.168.102.2 24
 service-manage ping permit
 vrrp vrid 102 virtual-ip 192.168.102.254 standby
quit
```

### FW2 第 3 段（区域/热备/保存）

```text
firewall zone name office
 set priority 80
 add interface GigabitEthernet 0/0/0.10
quit
firewall zone name teaching
 set priority 75
 add interface GigabitEthernet 0/0/0.20
quit
firewall zone name dorm
 set priority 70
 add interface GigabitEthernet 0/0/0.30
quit
firewall zone name mgmt
 set priority 90
 add interface GigabitEthernet 0/0/0.40
quit
firewall zone dmz
 add interface GigabitEthernet 0/0/0.100
 add interface GigabitEthernet 0/0/0.101
 add interface GigabitEthernet 0/0/0.102
quit
firewall zone untrust
 add interface GigabitEthernet 1/0/0
quit
firewall zone trust
 add interface GigabitEthernet 1/0/6
quit
vrrp virtual-ip ping enable
security-policy
 rule name hrp
  source-zone trust
  destination-zone trust
  action permit
  quit
 rule name hrp_local
  source-zone trust
  destination-zone local
  action permit
  quit
 rule name local_hrp
  source-zone local
  destination-zone trust
  action permit
  quit
quit
hrp enable
hrp standby-device
hrp interface GigabitEthernet 1/0/6 remote 10.0.0.1
hrp mirror session enable
ip route-static 0.0.0.0 0.0.0.0 172.16.1.3
firewall detect ftp
save
```

## 十一、AR1（外网路由器）

```text
system-view
sysname AR1
#
interface GigabitEthernet 0/0/0
 ip address 172.16.1.3 24
 description to-LSW1-FW
quit
interface GigabitEthernet 0/0/1
 ip address 192.168.1.254 24
 description to-LSW2-ExtNet
quit
# 回程路由：内网各网段都走防火墙 VRRP 虚拟地址
ip route-static 192.168.0.0 255.255.0.0 172.16.1.254
save
```

## 十二、终端（在 eNSP 里逐台点开配）

| 设备 | IP | 网关 | 备注 |
|---|---|---|---|
| PC1（外网） | 192.168.1.2/24 | 192.168.1.254 | |
| Server1（外网Web） | 192.168.1.1/24 | 192.168.1.254 | 启动 HTTP 服务 |
| PC5 / PC6 / Client1（办公） | 192.168.10.100 / .101 / .102 | 192.168.10.254 | DNS 192.168.102.100 |
| PC2 / PC3 / PC4 / PC10（教学） | 192.168.20.100 / .101 / .102 / .103 | 192.168.20.254 | DNS 192.168.102.100 |
| PC7 / PC8 / Client2（宿舍） | 192.168.30.100 / .101 / .102 | 192.168.30.254 | DNS 192.168.102.100 |
| PC9（管理） | 192.168.40.100/24 | 192.168.40.254 | |
| Server2（WEB） | 192.168.100.100/24 | 192.168.100.254 | 启动 HTTP 服务 |
| Server3（FTP） | 192.168.101.100/24 | 192.168.101.254 | 启动 FTP 服务 |
| Server4（DNS） | 192.168.102.100/24 | 192.168.102.254 | 启动 DNS 服务 |

---

## 验证清单（按 7 条需求逐条打勾）

| # | 测试 | 预期 |
|---|---|---|
| 1 | PC2 ping PC5、PC7；PC4 ping PC8 | 通 |
| 2 | LSW3 和 LSW6 上 `display eth-trunk 1` | 两端各 3 个成员口 Up，LACP 协商成功 |
| 3 | PC9 依次 ping：40.254（虚拟网关）、40.1（FW1）、40.2（FW2）、40.3（LSW3）、40.9（LSW6）、40.4（LSW7）、40.5（LSW8）、40.6（LSW5）、40.7（LSW4）、40.8（LSW9）、100.100（Server2）、101.100（Server3）、102.100（Server4）、10.100（PC5）、20.100（PC2） | 全通 |
| 4 | Client1 用 FTP 主动模式连 192.168.101.100 传文件；PC2 同样；PC7 / Client2 连 FTP | 前两者通，宿舍不通 |
| 5 | FW1 上 `display hrp state verbose` 显示 Active、FW2 Standby；`display vrrp` 各组 FW1 为 Master；断开 FW1 的 GE1/0/0 后再 ping 网关 | 切换后网关仍通 |
| 6 | PC7 ping PC5 | **不通**（预期内的拒绝）；PC7 ping PC2 仍通 |
| 7 | PC5 浏览器访问 `http://172.16.1.254` | 打开 Server1 的 Web 页面；直访 `http://192.168.1.1` 也应能打开 |

**先排错三板斧**：`display ip interface brief`（接口 IP 有没有起来）、`display vlan` + `display port vlan`（trunk/access 有没有放错）、`display vrrp` / `display hrp state`（主备状态）。不通时把截图或报错发来，按这三处定位。

**本版存疑点（配时核对）**：① Server2/3/4 = WEB/FTP/DNS 按从上到下推定；② PC9 = 管理、PC10 = 教学PC4 按口位推定，反了就对调 LSW9 两个口的 VLAN；③ LSW5 上 PC3 的 GE0/0/3 标签被挡，按顺序推定；④ FW2 真实地址 `.2`（同 v1 理由）；⑤ 需求4 按整网段放行 FTP（同 v1 理由）。
