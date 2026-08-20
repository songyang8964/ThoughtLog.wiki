## 一、从需求出发：为什么需要"抓取路由"

部署路由重发布（redistribute，把一个路由协议学到的路由引入另一个协议）时，往往不能一刀切地把所有路由无脑引入，而是要做差异化处理：

- 只放行汇总路由，过滤掉明细路由
- 给不同路由打上不同的 cost/metric
- 精确控制哪些路由能跨域传播，防止环路或次优路径

要做差异化，第一步永远是先把目标路由**精确识别出来**，这就是"抓取路由"。ACL 和 IP-Prefix List 是两种最常用的抓取工具，本文梳理它们的原理差异，以及 route-policy、filter-policy、traffic-filter 如何调用它们。

---

## 二、基础：通配符掩码与反掩码

### 2.1 按位匹配规则

两者语义完全相同，都是逐位判断：

- 某一位是 **0** → 这一位必须精确匹配
- 某一位是 **1** → 这一位不检查，随便

以 `192.168.1.0 0.0.0.255` 为例：

```
192.168.1.0   11000000.10101000.00000001.00000000
0.0.0.255     00000000.00000000.00000000.11111111
```

前 24 位必须精确等于 192.168.1，最后 8 位不检查。注意它实际匹配的是 **192.168.1.0 ~ 192.168.1.255 这一整段地址值**（256 个），而不是"一个网段"或"一条路由"——这个区别是后面所有问题的根源。

### 2.2 两者的差别在于允许的位模式

**通配符掩码（wildcard mask）**，用于 ACL 的 rule 语句。0 和 1 可以任意交替出现，不要求连续。例如 `0.0.5.0`，第三字节是 `00000101`，即第 0 位和第 2 位为"任意"，配合基地址可同时匹配第三字节为 0、1、4、5 的四个网段。这种"不连续匹配"是子网掩码结构性做不到的事。

**反掩码（inverse mask）**，用于 OSPF、EIGRP 的 network 命令等网段宣告类场景。它必须是某个合法子网掩码取反的结果，即连续 0 在前、连续 1 在后，不能交叉。写成 `0.0.5.0` 这样的非连续形式，设备会直接报错。

所以通配符掩码是更宽泛的概念，反掩码相当于它"位模式必须连续"的子集。能用反掩码表达的通配符掩码都能表达，反之不成立。

两者精确匹配单个地址时写法一致：全 0（`0.0.0.0`）。

### 2.3 与子网掩码的心智模型正好相反

子网掩码体系里 `255.255.255.255` 才是精确匹配、`0.0.0.0` 是任意匹配；通配符掩码和反掩码体系里恰好颠倒。这就是为什么 `network 192.168.23.2 0.0.0.0` 要写全 0——写成全 255 反而变成"匹配任意地址"，与本意完全相反。

之所以这些命令都不用正掩码，是因为它们做的是"从一批地址里挑出符合条件的"这种筛选动作，而不是"定义一个网段有多大"。用"哪些位必须一致、哪些位不用管"的语义表达筛选更贴切。Cisco IOS 最早在 ACL 里定下这个规矩，后续所有筛选类命令都沿用同一风格，华为 VRP 基本继承了这一习惯。区别只在于 ACL 保留了完整的通配符能力，而 network 命令被收窄成只接受连续位模式。

---

## 三、ACL 做路由过滤的两个局限

### 3.1 局限一：ACL 看不见掩码长度

一条完整的路由 = 网络地址 + 掩码长度，两个字段缺一不可。但 ACL 的匹配逻辑天生只针对 IP 地址部分设计——它的本职工作是过滤数据包，而数据包只有源/目的地址，根本没有掩码这个字段。

假设路由器上有三条路由，网络地址完全相同，只有掩码长度不同：

```
192.168.1.0/24
192.168.1.0/25
192.168.1.0/30
```

需求是只放行 /25。用 ACL 只能写：

```
rule permit source 192.168.1.0 0.0.0.0
```

这条规则的判断依据只有一句话："网络地址是不是等于 192.168.1.0"。三条路由在这个唯一维度上完全相同，于是**三条全部放行，一条都拦不住**。调整通配符掩码也无济于事——通配符掩码影响的始终是"地址匹配范围的大小"，而不是"要不要看掩码长度"。

### 3.2 局限二：模拟网段范围时容易误伤

很多人习惯照搬子网掩码的思路，想匹配 192.168.1.0/24 就写成：

```
rule permit source 192.168.1.0 0.0.0.255
```

看似是 255.255.255.0 取反，实际效果却是：只要一条路由的**网络地址字段**落在 192.168.1.0 ~ 192.168.1.255 区间内就算匹配，且完全不看它自己的掩码是多少。于是 192.168.1.1/32、192.168.1.128/25 这些原本无关的路由全被误伤。

正确写法是通配符掩码全 0，只精确匹配这一个地址值，不留任何"随便"的余地：

```
rule permit source 192.168.1.0 0.0.0.0
```

或简写为 `rule permit source 192.168.1.0 0`。

### 3.3 为什么不给 ACL 加一个掩码长度字段

技术上做得到，但不应该：

1. **数据包里天生没有掩码字段**。加一个只在路由过滤场景才有意义的字段，会让它在包过滤场景下纯属累赘。
2. **职责分离**。ACL 专心匹配地址，IP-Prefix List 专心匹配完整路由，看到用的是哪个工具，就能大致判断这条规则想干什么。
3. **向后兼容**。ACL 语法沿用几十年，大量设备配置、脚本、自动化工具基于现有格式解析，改结构风险极高。

---

## 四、IP-Prefix List：为路由过滤而生

### 4.1 语法

```
ip ip-prefix name [index index-number] { permit | deny } ip-address mask-length
    [greater-equal greater-equal-value] [less-equal less-equal-value]
```

关键在于 `ip-address` 和 `mask-length` 是两个独立参数分开写，天生具备识别掩码的能力。`index` 决定检查顺序，不写则默认从 10 开始、每条自动 +10。设备按 index 升序依次检查，命中一条即停止，不再往下匹配。

掩码长度范围的计算规则：

- 只写 `greater-equal X` → 范围 [X, 32]
- 只写 `less-equal Y` → 范围 [mask-length, Y]
- 两者都写 → 范围 [X, Y]
- 都不写 → 只精确匹配 mask-length 这一个值，不多不少

### 4.2 精确匹配示例

```
ip ip-prefix abcd index 10 deny   1.0.0.0 8
ip ip-prefix abcd index 20 permit 2.0.0.0 8
```

index 10 只匹配 1.0.0.0/8 这一条路由，1.0.0.0/9 或 1.0.0.0/7 都不会命中；index 20 同理精确匹配 2.0.0.0/8。

回到前面 ACL 束手无策的场景（三条 192.168.1.0，只放行 /25）：

```
ip ip-prefix P1 permit 192.168.1.0 25
```

/24 和 /30 地址虽对但掩码长度不符，直接落选，只有 /25 被放行。这正是 ACL 结构性做不到的事。

### 4.3 掩码长度范围示例

需求是"放行所有掩码长度在 20~24 之间、属于 10.0.0.0/8 范围内的路由"，一条表项即可，不用像 ACL 那样为每个可能的掩码长度单独写规则：

```
ip ip-prefix P2 permit 10.0.0.0 8 greater-equal 20 less-equal 24
```

---

## 五、隐含规则：IP-Prefix 有，ACL 没有

**IP-Prefix List 末尾隐含一条 deny all。** 这是它自身的属性，与谁调用无关。一条路由匹配不上任何表项就会被拒绝，这条规则不出现在配置里，但设备内部默认存在。

**ACL 自身没有任何隐含条目。** 在设备上执行 `display acl 2000`，只会列出手工配置过的 rule，看不到任何兜底行。ACL 在华为体系里只是一个"匹配条件的集合"，permit/deny 具体怎么解释、以及"一条规则都没匹配上"该算什么结果，由**调用它的业务模块**定义。华为官方对此的表述是：各业务模块中应用 ACL 时缺省动作各有不同。

这一点值得单独强调，因为 Cisco 的 ACL 自身末尾确实带 implicit deny，这个印象很容易被带到华为设备上。在华为体系里，"固有的隐含 deny"属于 ip-prefix 和 route-policy，不属于 ACL。

后面会看到两个方向完全相反的调用者：filter-policy 下未匹配的路由被拒绝，traffic-filter 下未匹配的报文被放行。

---

## 六、Route-Policy：抓到之后做什么

ACL 和 IP-Prefix List 只负责识别，真正决定"抓到之后做什么"（放行、拒绝、改 cost、改 tag、改优先级）的是 route-policy。

```
route-policy policy-name { permit | deny } node node-number
  if-match ...       ← 匹配条件，可引用 ACL 或 IP-Prefix
  apply ...          ← 匹配后执行的动作
```

多个 node 按编号从小到大依次尝试，命中哪个就执行该 node 的动作然后停止。route-policy 末尾同样隐含 deny all，未被任何 node 匹配的路由默认拒绝。

### 6.1 结合 ACL：按网段差异化设置 cost

R2 从 RIP 学到 192.168.1.0/24 和 192.168.2.0/24，重发布进 OSPF 时要打上不同的 cost：

```
acl 2001
  rule permit source 192.168.1.0 0
acl 2002
  rule permit source 192.168.2.0 0

route-policy RP permit node 10
  if-match acl 2001
  apply cost 10
route-policy RP permit node 20
  if-match acl 2002
  apply cost 20

ospf 1
  import-route rip route-policy RP
```

这两条路由的网络地址本身就不同，ACL 靠地址字段足以区分，不涉及掩码长度冲突，属于 ACL 能胜任的场景。

### 6.2 换成 IP-Prefix：只放行汇总路由

RIP 域中同时存在明细路由 192.168.0.0/24 和汇总路由 192.168.0.0/16，网络地址完全相同，要求只放行 /16：

```
ip ip-prefix P1 permit 192.168.0.0 16

route-policy RP permit node 10
  if-match ip-prefix P1

ospf 1
  import-route rip route-policy RP
```

P1 只精确匹配掩码长度 16，192.168.0.0/24 命中不了 P1，也命中不了任何其他 permit 节点，最终被末尾隐式 deny all 拦下。

---

## 七、Filter-Policy：只过滤，不改属性

如果需求纯粹是"这条路由不要"，不涉及任何属性修改，用 filter-policy 比 route-policy 更直接，一行命令搞定：

```
ospf 1
  filter-policy ip-prefix P1 import
```

它可以调用 ACL、ip-prefix，也可以调用 route-policy——但此时只有 route-policy 里的 if-match 生效，apply 动作不会执行，因为 filter-policy 这个位置本身就不具备修改属性的语义。

### 7.1 缺省动作是 deny

filter-policy 属于路由模块，未匹配上任何规则的路由会被拒绝。理由：路由多进来一条可能造成环路、次优路径或路由泄露，而少进来一条通常只是某个网段不可达，现象明显、容易定位。两害相权取其轻，路由过滤天然采用白名单语义。

### 7.2 import / export 在不同协议下含义不同

距离矢量协议（RIP、BGP）比较直观：import 过滤收到的路由，export 过滤发布出去的路由。

链路状态协议（OSPF、IS-IS）受限于协议本身——LSDB（链路状态数据库，存放全区域拓扑信息）必须在区域内保持同步，filter-policy 无法阻止 LSA 传播。import 实际过滤的是 SPF 计算完成后哪些路由能装进本地路由表，LSDB 里 LSA 仍然存在；export 也只对 import-route 引入的外部路由生效。

一句话：**在 OSPF 里 `filter-policy import` 影响的是本机路由表，不是链路状态数据库。** 想让全网都学不到某条外部路由，只能在引入环节动手（`import-route ... route-policy` 或 `filter-policy export`），否则会出现"邻居有这条路由、本机没有、LSDB 里却查得到"的排障现象。

---

## 八、同一个需求，两种写法

需求：OSPF 拒绝 10.1.1.0/24，其余路由正常放行。

**filter-policy 写法**——ACL 的动作就是最终动作，一层判断：

```
acl 2000
  rule 5  deny   source 10.1.1.0 0.0.0.255
  rule 10 permit source any

ospf 1
  filter-policy 2000 import
```

`rule 10` 这条兜底放行必须写。ACL 自身不带任何隐含条目（第五节），而 filter-policy 模块的缺省动作是 deny，所以只写 rule 5 的话，本意是"只挡 10.1.1.0/24"，实际效果却是"除了 10.1.1.0/24 之外的路由全部消失"，与预期完全相反。第九节会看到同一份 ACL 挂在接口上做报文过滤时，缺省动作变成 permit，那条 `permit source any` 就不需要写了。

**route-policy 写法**——ACL 只负责"选中谁"，node 负责"选中之后放行还是拒绝"，两层判断：

```
acl 2000
  rule 5 permit source 10.1.1.0 0.0.0.255    ← 注意这里是 permit

route-policy RP deny node 10
  if-match acl 2000
route-policy RP permit node 20               ← 兜底放行其余路由

ospf 1
  filter-policy route-policy RP import
```

对照着看，同样是拒绝一条路由，ACL 里一个写 deny、一个写 permit。这是初学最容易翻车的地方，记住判断层数就不会错：

- filter-policy 一层：ACL 说 deny 就是拒绝
- route-policy 两层：ACL 的 permit 表示"这条被我选中"，node 的 permit/deny 才是处置结果

route-policy 里两边都写 deny 是常见错误——被 ACL deny 的路由在本 node 视为不匹配，会继续往下走，反而可能被后面的 permit 节点放行。

### 8.1 route-policy 多出来的能力

在"放行/拒绝"之外，route-policy 还有三样 filter-policy 没有的东西：

**apply 动作**，改 cost、cost-type、tag、preference、next-hop，BGP 场景下还有 local-preference、MED、community、as-path。需求里只要出现"改"字，就只能用它。

**更多匹配维度**，if-match 除了 acl 和 ip-prefix，还能匹配 tag、cost、route-type（例如只抓 OSPF 的 Type-1/Type-2 外部路由）、interface、as-path-filter、community-filter、ip next-hop。前缀以外的维度只有 route-policy 有。同一 node 内多条 if-match 之间是逻辑与。

**可以挂在引入环节**，`import-route rip route-policy RP` 在路由引入的那一刻就过滤，被拒绝的路由不会生成 Type-5 LSA，全网都看不到。这正是 7.2 里 `filter-policy import` 做不到的事。

选型：纯按前缀做黑白名单用 filter-policy，一行命令、意图清晰；涉及改属性、非前缀维度匹配、或要在引入时就拦住 LSA，用 route-policy。

---

## 九、换个平面：用 ACL 过滤报文

### 9.1 报文过滤和路由过滤不是一回事

前面八节都在过滤路由，改的是路由器"知不知道去某个网段的路"。这一节换成过滤报文，改的是转发行为——路由器明明知道怎么走，但看到某类报文就是不转发，直接丢弃。

两者互相独立：路由被过滤掉，报文自然过不去；路由好端端在路由表里，报文也可能被单独丢弃。ACL 在两个场景下都能用，这正是它被反复借用的原因，也是排障时必须先分清的第一件事。

需求：在某台设备的某个接口上，丢弃源地址属于 10.1.1.0/24 的报文。

### 9.2 traffic-filter：把 ACL 直接挂到接口上

名字直译就是"流量过滤"，是华为对报文过滤的最简写法，一条命令搞定。它做的事只有一件：在接口的某个方向上引用一个 ACL，命中 deny 规则的报文丢弃。

```
acl 3000
  rule 5 deny ip source 10.1.1.0 0.0.0.255

interface GigabitEthernet0/0/1
  traffic-filter inbound acl 3000
```

**inbound** 指从这个接口进入设备的报文，**outbound** 指从这个接口发出去的报文。同一接口两个方向互不影响，要各配各的。判断方向时以设备自身为参照：想挡住某台 PC 发过来的流量，就配在 PC 接入的那个接口的 inbound。

除了接口，还能挂在 VLAN 和全局上，作用范围越小优先级越高：

```
traffic-filter vlan 10 inbound acl 3000
traffic-filter global inbound acl 3000
```

**注意这里没有写 `rule 10 permit ip source any`**，而第八节的 filter-policy 必须写。原因就是第五节说的：ACL 自身没有兜底规则，缺省动作由模块定。报文过滤模块的缺省动作是 permit，没命中任何 rule 的报文照常转发，所以只需要写要挡的那一条。

这个设计的理由：转发是网络的基础功能，过滤是叠加在上面的例外。缺省 permit 意味着一条写漏的 ACL 最多少挡些流量；若缺省 deny，一条规则就足以让整个接口断流，风险与收益不成正比。路由侧的取舍恰好相反（见 7.1）。

### 9.3 traffic-filter 的天花板

traffic-filter 的结果只有丢弃和放行两种。如果需求变成"这类流量不丢，但限速到 100M"，或者"打个 DSCP 优先级标记"，或者"复制一份送到抓包口"，它一概做不到——因为动作被写死在命令名里了。

要突破这个限制，就得把"匹配什么"和"匹配上之后做什么"拆成两个独立的东西来配置。这就是 MQC。

### 9.4 MQC：把匹配和动作解耦

MQC 是 Modular QoS Command-line（模块化 QoS 命令行）的缩写。名字里带 QoS 是历史原因——它最早为 QoS 设计，但实际用途早已超出 QoS，报文过滤只是它的功能之一。

"模块化"指的是把一条策略拆成三个可独立定义、自由组合的部件：

- **traffic classifier（流分类）**：只回答"匹配哪些报文"，用 if-match 引用 ACL
- **traffic behavior（流行为）**：只回答"匹配上之后做什么"，deny、限速、改优先级等
- **traffic policy（流策略）**：把某个 classifier 和某个 behavior 绑成一对，再应用到接口

拆开的好处是复用：同一个 classifier 可以配不同 behavior，同一个 behavior 也能给多个 classifier 共用，一条 traffic policy 里还能绑多对组合。

### 9.5 同一个需求的 MQC 写法

```
acl 3000
  rule 5 permit ip source 10.1.1.0 0.0.0.255    ← 注意这里是 permit

traffic classifier C1
  if-match acl 3000
traffic behavior B1
  deny
traffic policy P1
  classifier C1 behavior B1

interface GigabitEthernet0/0/1
  traffic-policy P1 inbound
```

和 9.2 对照，同样是丢弃 10.1.1.0/24 的报文，ACL 里一个写 deny、一个写 permit。判断层数的规律与第八节完全一致：

- traffic-filter 一层：ACL 说 deny 就是丢弃
- MQC 两层：ACL 的 permit 表示"这类报文被 classifier 选中"，behavior 里的 deny 才是处置结果

在 MQC 里把 ACL 写成 deny，等于告诉 classifier"这类报文不要选中"，结果是 behavior 根本不会执行，报文照常转发。

### 9.6 behavior 里能配什么

这是 MQC 相对 traffic-filter 真正的价值所在：

- `deny` / `permit` 丢弃或放行
- `car` 限速
- `remark` 改 DSCP、802.1p 等优先级字段
- `redirect` 重定向到指定下一跳或接口，即策略路由
- `mirroring` 镜像到观察口
- `statistic enable` 流量统计

选型与控制平面同理：只要通断用 traffic-filter，需要通断之外的动作才上 MQC。

---

## 十、选型总结

四个工具，两个平面，一套心智模型：轻量工具一层判断，重型工具两层判断。

| | 控制平面（过滤路由） | 数据平面（过滤报文） |
| --- | --- | --- |
| 轻量工具 | filter-policy | traffic-filter |
| 重型工具 | route-policy | traffic-policy (MQC) |
| ACL 在轻量工具里 | 动作即结果，写 deny | 动作即结果，写 deny |
| ACL 在重型工具里 | 只负责选中，写 permit | 只负责选中，写 permit |
| 未命中任何 rule | 拒绝 | 放行 |

选 ACL 还是 IP-Prefix，只看一件事：需求是否涉及掩码长度。只按网络地址区分，ACL 够用；需要区分掩码长度或按范围批量放行，必须用 IP-Prefix List——它只能用于控制平面，数据平面没有对应工具。

最后一条排障经验：某网段不通，先分清是路由被挡还是报文被挡。`display ip routing-table` 看路由在不在，在就去查接口上的 ACL 命中统计，不在就去查 filter-policy 和 route-policy。两者入口完全不同。
