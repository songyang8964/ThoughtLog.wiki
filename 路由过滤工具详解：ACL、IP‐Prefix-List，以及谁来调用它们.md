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

## 九、全局视角：两层工具，两个平面

回顾前八节，已经出现了 ACL、IP-Prefix List、filter-policy、route-policy 四个名字。接下来还会出现 traffic-filter、traffic classifier、traffic behavior、traffic policy。名字一多就容易混，所以在继续之前，先把整个体系的骨架画出来。

### 9.1 整个体系只有两层东西

**底层：条件工具。** 只有两个——ACL 和 IP-Prefix List。它们的唯一职责是回答一个问题："这条路由 / 这个报文，符不符合我写的条件？" 它们自己不做任何处置（不丢弃、不放行、不改属性），只是被上层调用的"筛子"。

**上层：策略框架。** 策略框架调用条件工具，拿到"符合 / 不符合"的结果之后，再决定怎么处置。处置可以是放行、拒绝，也可以是改 cost、限速、改优先级等更复杂的动作。

这两层的关系是固定的：条件工具永远被策略框架调用，不能独立生效。你不可能只写一条 ACL 就过滤掉路由或报文——必须有一个策略框架去引用它。

验证这一点很直接：只配置 `acl 3000` 加一条 `rule 5 deny source 10.1.1.0 0.0.0.255`，不做任何后续引用。`display acl 3000` 能看到这条规则确实存在，但设备上没有任何接口、任何路由协议会因为这条规则改变行为——因为没有任何模块去引用它。规则的**存在**和规则的**生效**是两回事，让它生效的动作，就是用 filter-policy、route-policy、traffic-filter、traffic-policy 中的某一个去引用这条 ACL。

### 9.2 策略框架分布在两个平面

网络设备处理两种东西：**路由**（控制平面）和**报文**（数据平面）。过滤路由改的是"路由器知不知道去某个网段的路"，过滤报文改的是"路由器明明知道怎么走，但看到某类报文就是不转发"。两者互相独立。

每个平面各有策略框架,一个轻量、一个重型。控制平面上,轻量工具是 filter-policy,重型工具是 route-policy。数据平面上,轻量工具是 traffic-filter,重型工具是 traffic-policy(也叫 MQC)。

数据平面还有一个专用命令 `policy-based-route`(PBR),只做一件事:改变报文的转发路径。MQC 的 behavior 里也有 `redirect` 动作能做同样的事。两者都是"策略路由"这个概念的实现方式,第十二节会展开。

### 9.3 一层判断 vs 两层判断

这是整个体系里最容易翻车的地方，把这个规律记住，所有 permit/deny 的困惑都能解开。

**一层判断（filter-policy、traffic-filter）：**

框架直接把 ACL 的 permit/deny 当成最终处置结果。ACL 说 deny，路由就被拒绝 / 报文就被丢弃；ACL 说 permit，路由就被放行 / 报文就被转发。写 ACL 的时候，想拦什么就 deny 什么。

**两层判断（route-policy、MQC）：**

框架把"匹配"和"处置"拆成了两个独立步骤。第一层是 ACL 的 permit/deny，但这里 permit 只表示"我选中了这条路由 / 这个报文"，deny 只表示"我不选它，让它继续往下走"。第二层才是框架自己的处置动作——route-policy 里是 node 的 permit/deny 加 apply，MQC 里是 behavior 的 deny/car/remark 等。写 ACL 的时候，永远写 permit（表示"选中"），最终处置交给上层框架。

两层判断里把 ACL 也写成 deny 是常见错误。效果是：ACL 说"我不选这个"，框架就跳过当前节点继续往下走，这条路由/报文反而可能被后面的 permit 节点放行——与本意完全相反。

### 9.4 未命中任何规则时的缺省动作

ACL 自身没有任何隐含条目（第五节已说明），"一条规则都没匹配上"该算什么结果，由调用它的策略框架定义。两个平面的缺省动作恰好相反：

**控制平面（filter-policy / route-policy）：缺省拒绝**（理由见七.1）。

**数据平面（traffic-filter / MQC）：缺省放行。** 理由是转发是网络的基础功能，过滤是叠加在上面的例外。一条写漏的 ACL 最多少挡些流量；若缺省 deny，一条规则就足以让整个接口断流。

这直接决定了兜底规则要不要写：在 filter-policy 里用 ACL 挡一条路由，必须额外写 `rule permit source any` 兜底，否则其余路由全部消失（第八节的例子）。在 traffic-filter 里用 ACL 挡一类报文，不用写兜底放行，没命中的报文自动转发。

### 9.5 两个平面如何共同决定可达性

四个框架之间没有互相调用关系，是彼此独立运作的两个检查环节，但共同决定了一件事：可达 = 有路由 AND 报文能转发出去。

控制平面（filter-policy、route-policy）控制的是"有路由"这一步——它们决定一条路由能不能进入路由表（RIB），FIB 转发表本身也是从 RIB 派生出来的。数据平面（traffic-filter、traffic-policy、PBR）控制的是"报文能转发出去"这一步——它们检查的是接口 / VLAN / 全局上实际经过的报文，跟路由表里有没有这条路由完全无关。

一个报文的实际处理顺序是：先查 FIB 决定往哪个接口发（这一步依赖控制平面此前是否把路由放进了 RIB），FIB 查到出接口之后，报文被送到那个接口，这时候才轮到 traffic-filter 或 traffic-policy 检查要不要放行。控制平面在前，数据平面在后，但两者在配置层面互不知道对方的存在——它们不共享状态，不互相调用，分别独立判断，只是恰好共同构成了一次转发决策的两道关卡。

这也解释了第十二节排障入口里那条判断依据：路由表里有路由但 ping 不通，说明控制平面通过了、数据平面没通过（报文在接口上被 traffic-filter 或 traffic-policy 拦了）；路由表里压根没有这条路由，说明控制平面已经把路挡住了，报文连需要数据平面判断的那个出接口都到不了——控制平面的过滤本身就足以切断可达性，数据平面的过滤是另一条独立存在、随时可能单独生效的关卡。

同一个平面内部，轻量工具和重型工具也不是叠加使用的关系，而是同一个挂载点上的二选一：同一个 filter-policy import 挂载点，要么直接用 ACL / IP-Prefix 做黑白名单，要么换成 route-policy 处理更复杂的需求，不会在同一个点上同时挂两个。但同一台设备的不同挂载点（比如 OSPF 用 filter-policy import，BGP 用 route-policy）可以同时存在，各自管各自的过滤需求，互不影响。

---

## 十、数据平面的轻量工具：traffic-filter

理解了九.3 的一层/两层判断之后，数据平面的两个框架就只是控制平面的镜像。

### 10.1 traffic-filter 做什么

traffic-filter 是数据平面的一层判断工具，对应控制平面的 filter-policy。它做的事只有一件：在接口的某个方向上引用一个 ACL，命中 deny 规则的报文丢弃，命中 permit 规则的报文放行，全部未命中则放行（缺省动作是 permit，见 9.4）。

```
acl 3000
  rule 5 deny ip source 10.1.1.0 0.0.0.255

interface GigabitEthernet0/0/1
  traffic-filter inbound acl 3000
```

**inbound** 指从这个接口进入设备的报文，**outbound** 指从这个接口发出去的报文。同一接口两个方向互不影响。判断方向时以设备自身为参照：想挡住某台 PC 发过来的流量，就配在 PC 接入的那个接口的 inbound。

除了接口，还能挂在 VLAN 和全局上：

```
traffic-filter vlan 10 inbound acl 3000
traffic-filter global inbound acl 3000
```

注意这里没有写 `rule permit ip source any` 兜底——因为缺省动作是 permit，没命中的报文照常转发。对照第八节 filter-policy 的例子，那里必须写兜底放行，否则其余路由全部消失。同一份 ACL 挂在不同框架下，兜底规则的写法完全不同，原因就是两个平面的缺省动作相反。

### 10.2 traffic-filter 的天花板

traffic-filter 的处置结果只有丢弃和放行两种——因为它是一层判断，ACL 的 deny/permit 就是最终动作，没有额外的动作空间。

如果需求变成"这类流量不丢，但限速到 100M"，或者"打个 DSCP 优先级标记"，或者"复制一份送到抓包口"，它一概做不到。这和控制平面里 filter-policy 不能改 cost、不能改 tag 是同一个局限。

要突破这个限制，就需要把"匹配什么"和"匹配上之后做什么"拆成两个独立的东西——也就是从一层判断升级到两层判断。数据平面的两层判断工具就是 MQC。

---

## 十一、数据平面的重型工具：MQC

### 11.1 MQC 是什么

MQC 是 Modular QoS Command-line（模块化 QoS 命令行）的缩写，是数据平面的两层判断工具，对应控制平面的 route-policy。名字里带 QoS 是历史原因——它最早为 QoS 设计，但实际用途早已超出 QoS，报文过滤只是它的功能之一。

### 11.2 MQC 的三个部件

MQC 把一条策略拆成三个可独立定义的部件：

**traffic classifier（流分类）**：只回答"匹配哪些报文"。它不是一个新的条件工具，而是一个"容器"，里面通过 `if-match acl` 去引用 ACL。ACL 仍然是底层条件工具，classifier 只是在 ACL 和后续动作之间加了一层封装。这和 route-policy 的 node 里用 `if-match acl` 引用 ACL 是同一个道理。

**traffic behavior（流行为）**：只回答"匹配上之后做什么"。可以是 deny（丢弃）、permit（放行）、限速、改优先级等。这和 route-policy 的 node 里 permit/deny 加 apply 动作是同一个角色。

**traffic policy（流策略）**：把某个 classifier 和某个 behavior 绑成一对，再应用到接口。一条 traffic policy 里可以绑多对组合。

拆开的好处是复用：同一个 classifier 可以配不同 behavior，同一个 behavior 也能给多个 classifier 共用。

### 11.3 控制平面和数据平面的显式对比

为了看清两层判断的设计模式在两个平面完全一致，把 route-policy 和 MQC 逐项对照：

- 引用条件工具的地方：route-policy 在 node 里用 `if-match acl`；MQC 在 traffic classifier 里用 `if-match acl`。
- ACL 写 permit 的含义：在 route-policy 里表示"这条路由被我选中"；在 MQC 里表示"这个报文被我选中"。
- ACL 写 deny 的含义：在 route-policy 里表示"这条路由我不选，跳到下一个 node"；在 MQC 里表示"这个报文我不选，classifier 不匹配"。
- 处置动作写在哪里：route-policy 的处置动作是 node 的 permit/deny 加 apply；MQC 的处置动作是 traffic behavior 里的 deny/car/remark 等。
- 匹配和动作的组织方式：route-policy 把匹配条件和处置动作写在同一个 node 里；MQC 把匹配（classifier）和动作（behavior）拆成两个独立对象，再用 traffic policy 绑定。

唯一的结构差异是最后一条：route-policy 把匹配和动作写在同一处，MQC 把两者拆开是为了复用，逻辑本质相同。

### 11.4 同一个需求的两种写法

需求：在接口上丢弃源地址属于 10.1.1.0/24 的报文。

**traffic-filter 写法（一层判断）：**

```
acl 3000
  rule 5 deny ip source 10.1.1.0 0.0.0.255

interface GigabitEthernet0/0/1
  traffic-filter inbound acl 3000
```

ACL 说 deny，报文直接丢弃。不需要兜底放行（缺省 permit）。

**MQC 写法（两层判断）：**

```
acl 3000
  rule 5 permit ip source 10.1.1.0 0.0.0.255    ← 注意是 permit

traffic classifier C1
  if-match acl 3000
traffic behavior B1
  deny
traffic policy P1
  classifier C1 behavior B1

interface GigabitEthernet0/0/1
  traffic-policy P1 inbound
```

ACL 说 permit，意思是"这类报文被 classifier 选中"。选中之后做什么，由 behavior 里的 deny 决定——丢弃。

对照第八节控制平面的两种写法：filter-policy 里 ACL 写 deny（一层，动作即结果），route-policy 里 ACL 写 permit（两层，permit 只是选中）。数据平面完全一致。

如果这里把 ACL 写成 deny，就是 9.3 提到的那个常见错误——classifier 选不中，behavior 不会执行，报文照常转发。

### 11.5 behavior 里能配什么

这是 MQC 相对 traffic-filter 真正的价值，也是两层判断存在的理由：

- `deny` / `permit`：丢弃或放行
- `car`：限速（Committed Access Rate）
- `remark`：改 DSCP、802.1p 等优先级字段
- `redirect`：重定向到指定下一跳或接口（第十二节展开）
- `mirroring`：镜像到观察口（抓包分析）
- `statistic enable`：流量统计

对应控制平面，route-policy 的 apply 动作能改 cost、tag、preference、next-hop、local-preference、MED、community、as-path——这些都是路由属性，报文里没有对应字段，MQC 摸不到。两条判断标准是正交的：轻量 / 重型决定有没有 permit/deny 之外的动作；控制平面 / 数据平面决定这个动作作用在路由属性上，还是作用在报文本身上。

---

## 十二、策略路由：概念、命名和两种实现

### 12.1 先分清两个名字

**路由策略（route-policy）** 和**策略路由（policy-based routing）** 四个字完全一样,只是顺序反了,但分属不同平面:

路由策略在控制平面,操作对象是路由条目——决定一条路由能不能进路由表、进的时候改不改属性。它影响的是路由器"知不知道去某个网段的路",报文到来之前路由表就已经被改好了。


| 对比项  | 路由策略                         | 策略路由                                                    |
| ---- | ---------------------------- | ------------------------------------------------------- |
| 平面   | 基于控制平面，会影响路由表表项              | 基于转发平面，不会影响路由表表项。设备收到报文后先查找策略路由进行匹配转发，若匹配失败，则再查找路由表进行转发 |
| 匹配维度 | 只能基于目的地址进行策略制定               | 可基于源地址、目的地址、协议类型、报文大小等进行策略制定                            |
| 使用方式 | 与路由协议结合使用                    | 需手工逐跳配置，以保证报文按策略进行转发                                    |
| 常用工具 | Route-Policy、Filter-Policy 等 | Traffic-Filter、Traffic-Policy、Policy-Based-Route 等      |


策略路由在数据平面,操作对象是报文本身——报文到达接口时,不按目的地址查路由表,而是根据管理员定义的策略(源 IP、目的 IP、源端口、协议类型、源 MAC 等)强制改变转发路径。它不修改路由表,路由表里该有什么路由还是有。

### 12.2 策略路由解决什么问题

正常转发只看报文的目的地址,查路由表,一条路走到底。但有些场景需要"相同目的地址的报文走不同的路":

**引流场景：** 核心交换机旁挂了一台防火墙,正常情况下外部流量进入核心交换机后直接查路由表转发到内网。现在要求这些流量先绕到防火墙做安全检查,检查完再回到核心交换机,由核心交换机按路由表转发到内网。路由表里没有"去内网要先经过防火墙"这条路由,靠正常转发做不到,必须用策略路由强制指定:匹配到的流量,下一跳改成防火墙的地址。将流量牵引到别的设备进行安全检查这种行为,叫做"引流",策略路由是最常见的引流手段。

**多 ISP 出口选路：** 学生网段走 ISP1,教师网段走 ISP2。两个网段的目的地址可能完全相同(都是访问互联网),靠目的地址查路由表分不出来,但策略路由可以按源地址匹配,为不同源网段指定不同的出口下一跳。

### 12.3 两种实现方式

策略路由是需求,实现这个需求有两个工具:

**方式一：`policy-based-route` 命令（PBR）**

专门为策略路由设计的独立命令,结构和 route-policy 几乎一样——node + if-match + apply,是标准的两层判断:

```
acl 3000
  rule permit ip source 10.1.1.0 0.0.0.255    ← permit = 选中

policy-based-route PBR permit node 10
  if-match acl 3000
  apply ip-address next-hop 10.10.1.2          ← 强制走防火墙

interface GigabitEthernet0/0/1
  ip policy-based-route PBR                    ← 接口 PBR,对转发报文生效
```

ACL permit 表示"选中",node 的 apply 决定选中之后怎么走。ACL deny 或未命中任何 node 的报文,退回到正常查路由表转发。PBR 的 if-match 只支持 ACL 和 packet-length。

PBR 有两种调用方式:接口 PBR(`ip policy-based-route`)对经过该接口转发的报文生效;本地 PBR(`ip local policy-based-route`)对本机产生的报文生效。

**方式二：MQC 的 `redirect` 动作**

MQC 是通用型报文处置框架(第十一节),它的 behavior 里有一个 `redirect` 动作,效果和 PBR 完全一样——改变报文的转发路径:

```
acl 3000
  rule permit ip source 10.1.1.0 0.0.0.255

traffic classifier C1
  if-match acl 3000
traffic behavior B1
  redirect ip-nexthop 10.10.1.2
traffic policy P1
  classifier C1 behavior B1

interface GigabitEthernet0/0/1
  traffic-policy P1 inbound
```

### 12.4 PBR 和 MQC-redirect 怎么选

两者实现策略路由的效果相同,区别在于:

PBR 只能改转发路径,不能同时做别的事。但配置简单直接,一个命令框架搞定。

MQC 除了 redirect,同一个 behavior 里还能叠加限速、改优先级、镜像等其他动作。匹配维度也更多——classifier 除了 ACL,还支持 DSCP、VLAN、协议等。代价是配置量更大(classifier + behavior + policy 三件套)。

只需要改转发路径,用 PBR。需要改路径的同时还要限速、改优先级等,用 MQC。具体配置细节和案例见 HCIP-13 笔记。

---

## 十三、选型总结

### 13.1 选条件工具：ACL 还是 IP-Prefix List

只看一件事：需求是否涉及掩码长度。

只按网络地址区分路由，ACL 够用。需要区分掩码长度（比如只放行 /25 而拦住 /24 和 /30），或者按掩码长度范围批量放行，必须用 IP-Prefix List。

IP-Prefix List 只能用于控制平面。数据平面过滤的是报文，报文头里没有掩码字段，所以没有对应工具。

### 13.2 选策略框架：轻量还是重型

跨两个平面都适用的判断标准：

**用轻量工具（filter-policy / traffic-filter）的场景：** 需求是纯粹的黑白名单——这条路由要不要、这个报文丢不丢。不涉及属性修改，不涉及非前缀维度的匹配。一行命令搞定，意图清晰。

**用重型工具（route-policy / MQC）的场景：** 需求里出现了"改"字（改 cost、改优先级、限速、重定向），或者需要按非前缀维度匹配（tag、route-type、community、as-path），或者需要在引入环节就拦住 LSA 不让全网看到（`import-route ... route-policy`），就必须用重型工具。

### 13.3 排障入口

某网段不通时，先分清是路由被挡还是报文被挡：

1. `display ip routing-table` 看路由在不在。
2. 路由不在 → 去查 filter-policy 和 route-policy（控制平面）。
3. 路由在 → 去查接口上的 ACL 命中统计（数据平面），看是 traffic-filter、traffic-policy 还是 PBR 在影响转发。

两者入口完全不同，排障时必须先确定平面再查工具。

