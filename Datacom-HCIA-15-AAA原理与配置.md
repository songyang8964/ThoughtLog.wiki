# Datacom-HCIA-15 AAA原理与配置

目录

- [AAA概述](#aaa概述)
  - [AAA基本概念](#aaa基本概念)
  - [AAA常见架构](#aaa常见架构)
  - [认证（Authentication）](#认证authentication)
  - [授权（Authorization）](#授权authorization)
  - [计费（Accouting）](#计费accouting)
  - [AAA实现协议 - RADIUS](#aaa实现协议---radius)
  - [AAA常见应用场景](#aaa常见应用场景)
    - [通过RADIUS提供上网用户的AAA](#通过radius提供上网用户的aaa)
    - [对管理用户进行本地认证和授权](#对管理用户进行本地认证和授权)
- [AAA配置实现](#aaa配置实现)
  - [AAA配置案例](#aaa配置案例)
- [AAA与NAS 学习梳理](#AAA与NAS 学习梳理)

对于任何网络，用户管理都是最基本的安全管理要求之一。  
AAA（Authentication, Authorization, and Accounting）是一种管理框架，它提供了授权部分用户访问指定资源和记录这些用户操作行为的安全机制。因其具有良好的可扩展性，并且容易实现用户信息的集中管理而被广泛使用。AAA可以通过多种协议来实现，在实际应用中，最常使用RADIUS （Remote Authentication Dial-In User Service）协议。

# AAA概述

## AAA基本概念

AAA是Authentication（认证）、Authorization（授权）和Accounting（计费）的简称，是网络安全的一种管理机制，提供了认证、授权、计费三种安全功能。

![](assets/datacom-hcia-15/image-001-af5dabb7bb.png)

## AAA常见架构

AAA常见网络架构中包括用户、NAS（Network Access Server）、AAA服务器（AAA Server）。NAS负责集中收集和管理用户的访问请求。  
在NAS上会创建多个域来管理用户。不同的域可以关联不同的AAA方案。AAA方案包含认证方案，授权方案，计费方案。  
当收到用户接入网络的请求时，NAS会根据用户名来判断用户所在的域，根据该域对应的AAA方案对用户进行管控。

![](assets/datacom-hcia-15/image-002-a9cc5d6654.png)

## 认证（Authentication）

AAA支持的认证方式有：不认证，本地认证，远端认证。

![](assets/datacom-hcia-15/image-003-12df5296a7.png)

## 授权（Authorization）

AAA支持的授权方式有：不授权，本地授权，远端授权。  
授权信息包括：所属用户组、所属VLAN、ACL编号等。

![](assets/datacom-hcia-15/image-004-1643720fa6.png)

## 计费（Accouting）

计费功能用于监控授权用户的网络行为和网络资源的使用情况。  
AAA支持的计费方式有：不计费，远端计费。

![](assets/datacom-hcia-15/image-005-4dd986c8c3.png)

## AAA实现协议 - RADIUS

AAA可以用多种协议来实现，最常用的是RADIUS协议。

![](assets/datacom-hcia-15/image-006-4009ecbca2.png)


## AAA常见应用场景

### 通过RADIUS提供上网用户的AAA

通过在NAS上配置AAA方案，实现NAS与RADIUS服务器的对接。  
用户在客户端上输入用户名和密码后，NAS可以将这些信息发送至RADIUS服务器进行认证。  
如果认证通过，则授予用户访问Internet的权限。  
在用户访问过程中，RADIUS服务器还可以记录用户使用  
网络资源的情况。

![](assets/datacom-hcia-15/image-007-7eef971cb3.png)

### 对管理用户进行本地认证和授权

在Router上配置本地AAA方案后，当网络管理员登录Router时，Router将网络管理员的的用户名密码等信息，与本地配置的用户名信息进行比对认证。  
认证通过后，Router将授予网络管理员一定的管理员权限。  
![](assets/datacom-hcia-15/image-008-80b9105117.png)

# AAA配置实现

1. 进入AAA视图  
   `[Huawei] aaa`  
   从系统视图进入AAA视图进行配置
2. 创建认证方案  
   `[Huawei-aaa] authentication-scheme authentication-scheme-name`  
   创建认证方案并进入相应的认证方案视图  
   `[Huawei-aaa-authentication-scheme-name] authentication-mode { hwtacacs | local | radius }`  
   配置认证方式,local指定认证方式为本地认证。缺省情况下,认证方式为本地认证。
3. 创建domain并绑定认证方案  
   `[Huawei-aaa] domain domain-name`  
   创建domain并进入相应的domain视图  
   `[Huawei-aaa-domain-name] authentication-scheme authentication-scheme-name`  
   在相应的domain视图下绑定认证方案
4. 创建用户  
   `[Huawei-aaa] local-user user-name password cipher password`  
   创建本地用户,并配置本地用户的密码:  
   如果用户名中带域名分隔符,如@,则认为@前面的部分是用户名,后面部分是域名  
   如果没有@,则整个字符串为用户名,域为默认域
5. 配置用户接入类型  
   `[Huawei-aaa] local-user user-name service-type { { terminal | telnet | ftp | ssh | snmp | http} | ppp | none}`  
   设置本地用户的接入类型。缺省情况下,本地用户关闭所有的接入类型。
6. 配置用户级别  
   `[Huawei-aaa] local-user user-name privilege level level`  
   指定本地用户的权限级别。

## AAA配置案例

![](assets/datacom-hcia-15/image-009-5a8b331c9e.png)

在设备R1上配置用户密码和级别，使主机A可以通过配置的用户名和密码远程登录到设备。

```
[R1]aaa
[R1-aaa]local-user huawei password cipher huawei123
[R1-aaa]local-user huawei service-type telnet
[R1-aaa]local-user huawei privilege level 0
[R1]user-interface vty 0 4
[R1-ui-vty0-4]authentication-mode aaa
```

AAA中，每个域都会与相应的认证授权和计费方案相关联，当前为默认域。

```
[R1]display domain name default_admin
 Domain-name: default_admin
 Domain-state: Active
 Authentication-scheme-name: default
 Accounting-scheme-name: default
 Authorization-scheme-name: -
 Service-scheme-name: -
 RADIUS-server-template: -
 HWTACACS-server-template: -
 User-group: -
```

用户正常登录并且下线之后可以看到用户的记录信息。

```
[R1]display aaa offline-record all
 -------------------------------------------------------------------
 User name: huawei
 Domain name: default_admin
 User MAC: 00e0-fc12-3456
 User access type: telnet
 User IP address: 10.1.1.2
 User ID: 1
 User login time: 2019/12/28 17:59:10
 User offline time: 2019/12/28 18:00:04
 User offline reason: user request to offline
```

# AAA与NAS 学习梳理

## 1. NAS是什么

**定义**：Network Access Server，网络接入服务器，位于用户终端与核心网络之间，负责接入控制。

**职责**：
- 接收用户接入请求（拨号、802.1X、Web认证等）
- 作为AAA协议的客户端，转发认证信息给AAA服务器
- 根据AAA服务器返回结果，放行/拒绝，下发VLAN、ACL等授权策略
- 采集计费信息，发送给计费服务器

**常见形态**：BRAS、无线控制器（AC）、802.1X交换机/AP、VPN网关

---

## 2. NAS vs AAA服务器

| | NAS | AAA服务器 |
|---|---|---|
| 角色 | AAA协议客户端 | AAA协议服务端 |
| 职责 | 接入控制执行者 | 认证/授权/计费决策者 |
| 是否做认证判断 | 不做，只转发 | 做，真正的"大脑" |
| 典型设备 | 交换机、AC、BRAS、VPN网关 | RADIUS Server、TACACS+ Server |

**类比**：NAS = 门卫（不认识你，但转交证件信息）；AAA服务器 = 后台核验系统（查库、决定放不放行）。

**通信协议**：RADIUS（UDP 1812/1813）或TACACS+（TCP 49）

```
终端 --请求--> NAS --RADIUS Access-Request--> RADIUS Server
终端 <--结果-- NAS <--RADIUS Access-Accept/Reject-- RADIUS Server
```

---

## 3. 为什么需要NAS（不让AAA服务器直接对接用户）

1. 接入方式多样：802.1X、PPPoE、WiFi、VPN等协议各异，NAS统一转换成标准RADIUS/TACACS+请求，AAA服务器只需理解一种协议
2. 接入点数量庞大：成千上万个边缘设备不可能各自维护用户库，凭证集中在AAA服务器，NAS只做转发+执行，避免同步噩梦和安全风险分散
3. NAS离用户更近：认证后的实时流量控制（放行/阻断/限速/打VLAN/检测下线）需要低时延本地执行，AAA服务器（数据中心）做不到

**本质**：职责分离——NAS管"执行"，AAA服务器管"决策"，系统可横向扩展、集中管理。

---

## 4. 域（Domain）机制

**作用**：NAS上按用户名给用户"分桶"，不同域绑定不同AAA方案，实现差异化管控。

**域的识别**：用户名格式 用户名@域名
- zhangsan@staff → staff域
- partner01@vpn → vpn域
- 不带@域名 → 归入NAS配置的缺省域（default domain）

**AAA方案 = 三个子方案组合**：

| 子方案 | 作用 |
|---|---|
| 认证方案 | 本地认证 / RADIUS认证 / 不认证 |
| 授权方案 | 下发VLAN、ACL、命令级别等权限 |
| 计费方案 | RADIUS计费 / 不计费 |

一个域引用一套认证+授权+计费方案，方案可被多个域复用。

**完整流程**：

```
用户 zhangsan@staff 发起接入
    ↓
NAS 解析用户名 → 识别域 staff
    ↓
查找 staff 域绑定的 AAA 方案
    ↓
认证方案 → 向指定RADIUS服务器认证
    ↓
认证通过 → 授权方案 → 下发VLAN/ACL
    ↓
接入期间 → 计费方案 → 发送计费报文
```

**一句话**：域 = NAS上的用户分组单位，每个域绑定一套完整AAA策略组合，实现"一台NAS，多种用户，差异化管控"。

---

## 5. 用户凭证存放在哪

**本地认证**：NAS本地维护用户名密码表，仅适合少量特权账号（如设备管理登录），不适合大规模用户

**远程认证（RADIUS/TACACS+，典型AAA场景）**：NAS不存凭证，只转发；密码真正存放在AAA服务器背后的用户数据源

| 数据源 | 说明 |
|---|---|
| RADIUS本地库 | 服务器自带用户表 |
| LDAP/AD | RADIUS Server作代理，转发给AD做真正校验，自己不存密码 |
| 外部SQL数据库 | 企业自建用户系统 |

```
用户终端 → NAS(不落库) → AAA服务器 → 用户数据源(本地库/LDAP/AD/SQL)
```

**为什么改密码能全网立即生效**：NAS从不缓存密码副本，每次认证都实时转发查询中心库；密码一改，下一次任意NAS发起的认证请求查到的必然是新值，不存在"某些设备还没同步"的中间态

**集中存放的好处**：
- 密码只在一处维护，无需推送到成千上万个NAS
- NAS被攻破也拿不到密码库，缩小攻击面
- 复用企业已有AD/LDAP，无需重复建库



**通信协议**：RADIUS（UDP 1812/1813）或TACACS+（TCP 49）
