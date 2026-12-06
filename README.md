# eNSP 校园网综合实验 Campus Network Lab

> A full campus-network design and configuration lab built in Huawei eNSP: multi-VLAN segmentation, link aggregation, firewall HA (HRP), NAT publishing and a 20+ rule security-policy set.

在华为 eNSP 模拟器中完成的校园网综合组网实验：从拓扑规划、IP/VLAN 划分到交换机、防火墙的完整配置与联调。

![拓扑图](topology.png)

## 网络规划

| 区域 | VLAN | 网段 | 说明 |
|---|---|---|---|
| 办公区 | 10 | 192.168.10.0/24 | 教师/行政办公终端 |
| 教学区 | 20 | 192.168.20.0/24 | 教室终端 |
| 宿舍区 | 30 | 192.168.30.0/24 | 学生宿舍终端 |
| 管理区 | 40 | 192.168.40.0/24 | 设备管理网段 |
| DMZ | 100/101/102 | 192.168.100-102.0/24 | WEB / FTP / DNS 服务器 |

- 出口网段 172.16.1.0/24，双防火墙 USG 通过 VRRP 提供各网段虚拟网关（.254）
- 防火墙心跳线 GE1/0/6 ↔ GE1/0/6，HRP 双机热备

## 用到的技术

- **VLAN 与 Trunk**：接入/汇聚/核心三层结构，核心 LSW3 与汇聚 LSW6 之间 Eth-Trunk 静态 LACP（3 条成员链路）
- **防火墙安全区域**：自定义 zone（office / teaching / dorm / mgmt）+ DMZ + untrust
- **HRP 双机热备**：主备配对、心跳检测、会话同步
- **NAT Server**：将外网 Web 服务器发布到 172.16.1.254:80
- **安全策略**：20+ 条策略实现区域隔离，如「宿舍区禁止访问办公区」「宿舍区禁止 FTP 但可达服务器」等，并开启 `firewall detect ftp` 支持主动模式 FTP

## 实验需求与完成情况

1. ✅ 教学区与办公/宿舍区互通
2. ✅ 核心—汇聚静态 LACP 链路聚合
3. ✅ 管理 PC 可达全部网络设备
4. ✅ 教学/办公区可用主动模式 FTP，宿舍区禁止（可 ping 通服务器）
5. 🔄 防火墙双机热备：HRP 主备配对已完成；备机策略自动同步异常，故障切换测试待完成（见配置文件内断点记录）
6. ✅ 安全策略拦截宿舍区 → 办公区流量（已验证命中）
7. ✅ 外网 Web 经 NAT 发布，办公区可访问

## 文件

- `campus-network-config.md` — 全部设备的完整配置（分设备、分段粘贴版）与验证清单
- `topology.png` — 拓扑图

## 说明

本项目为计算机网络技术专业课程实训作品，配置由作者在 eNSP 中实际搭建调试。网段均为实验用私有地址，不涉及任何真实网络。
