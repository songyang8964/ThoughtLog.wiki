<html>
<body>
BGP 看起来有很多独立知识点：<code inline="">peer</code>、<code inline="">network</code>、iBGP、eBGP、Full Mesh、Synchronization、Next-Hop、<code inline="">next-hop-local</code>……但它们其实属于同一条逻辑链：</p><p><strong>先让两台设备能够建立 BGP 邻居，然后学习或产生 BGP 路由；BGP 从多条路径中选出 Best Path，再决定是否把它装入 IP 路由表以及是否继续通告给其他 Peer；真正转发数据时，则根据 BGP 路由中的 Next-Hop 找到实际下一跳。</strong></p><p>理解这条主线，比单独背每条命令重要得多。</p><h2>一、BGP 首先解决的是“和谁建立邻居、从哪里得到路由”</h2><p>BGP 不像 OSPF 那样通过 Hello 自动发现邻居。BGP Peer 是显式配置的，例如 Huawei：</p><pre><code class="language-text">bgp 65001
 peer 192.0.2.2 as-number 65002
</code></pre><p>它表达的是：“本机属于 AS 65001，我要和 <code inline="">192.0.2.2</code> 建立 BGP，会认为它属于 AS 65002。”</p><p>如果两端 AS 不同，这是 eBGP；如果 AS 相同，就是 iBGP。</p><p>BGP 使用 TCP 179，所以这里有一个很重要的前提：</p><p><strong>在建立 BGP 之前，Peer IP 必须已经 IP 可达。</strong></p><p>这也是理解后面“接口 IP 建邻”和“Loopback 建邻”的基础。</p><p>BGP 建邻之后，还需要有路由可以传播。BGP 的 <code inline="">network</code> 命令就是一种把本地已有路由放进 BGP 的方式。例如：</p><pre><code class="language-text">bgp 65001
 ipv4-family unicast
  network 203.0.113.0 255.255.255.0
</code></pre><p>这里的意思不是“让 <code inline="">203.0.113.0/24</code> 这个接口运行 BGP”，而是：</p><p><strong>去本机 IP 路由表中查找是否已经存在精确的 <code inline="">203.0.113.0/24</code>；如果存在，就把这条路由作为本地产生的 BGP 路由放进 BGP。</strong></p><p>这条原始路由可以来自 Direct、Static、OSPF、IS-IS 等，BGP 并不要求它必须是直连路由。</p><p>但是 Prefix 必须存在，而且需要精确匹配。例如本地只有：</p><pre><code class="language-text">203.0.113.0/25
203.0.113.128/25
</code></pre><p>仅仅配置：</p><pre><code class="language-text">network 203.0.113.0 255.255.255.0
</code></pre><p>并不会凭空产生一条 <code inline="">/24</code>。</p><p>这和 OSPF 的 <code inline="">network</code> 有本质区别。OSPF：</p><pre><code class="language-text">ospf 1
 area 0
  network 192.0.2.0 0.0.0.255
</code></pre><p>主要是在匹配本机接口 IP。一个接口地址如果落在这个范围里，这个接口就参与 OSPF，并属于相应 Area。</p><p>所以最简单的记忆方式是：</p>
命令 | 实际在找什么
-- | --
BGP peer | 对端 BGP Router
BGP network | 本机 IP 路由表中的路由
OSPF network | 本机接口

<p>邻居表首先看 Peer 是否进入：</p><pre><code class="language-text">Established
</code></pre><p>只有进入 Established，双方才能正常交换 BGP 路由。</p><p>BGP 路由表里，同一个 Prefix 可以有多条 Path。BGP 会在这些路径之间执行 Best Path Selection。</p><p>例如：</p><pre><code class="language-text">*&gt; 203.0.113.0/24    0.0.0.0    0    ...    i
</code></pre><p>其中：</p><pre><code class="language-text">*
</code></pre><p>表示这条 BGP 路由是 Valid，可以参与 BGP 选路。</p><pre><code class="language-text">&gt;
</code></pre><p>表示它是这个 Prefix 的 Best Path。</p><p>所以：</p><pre><code class="language-text">*&gt;
</code></pre><p>可以理解为：</p><p><strong>这条路由有效，而且 BGP 已经选中了它。</strong></p><p>但 <code inline="">*&gt;</code> 不能直接等同于“已经进入 IP Routing Table”。</p><p>BGP 先在自己的多条 Path 中选 Best；之后，这条 BGP Best 还可能和 Static、OSPF、IS-IS 等协议提供的同 Prefix 路由竞争。只有最终被设备采用的路由，才会出现在 IP Routing Table 中用于转发。</p><p>因此：</p><p><strong><code inline="">*&gt;</code> = BGP 自己选中了。</strong></p><p><strong><code inline="">display ip routing-table</code> 中存在对应 BGP 路由 = 整台设备最终也采用了。</strong></p><p>如果在 BGP 路由表中看到：</p><pre><code class="language-text">*&gt; 203.0.113.0/24    0.0.0.0    ...    i
</code></pre><p><code inline="">NextHop 0.0.0.0</code> 通常表示这条 BGP 路由是本机产生的。</p><p>最右边的：</p><pre><code class="language-text">i
</code></pre><p>则是 BGP 的 Origin Attribute，表示 <code inline="">IGP</code>。它不要和表示 iBGP/Internal 的状态标记混淆。</p><p>通过 BGP <code inline="">network</code> 命令产生的路由，典型的 Origin 就是 <code inline="">i</code>。</p><hr><h2>二、BGP 学到路由以后，为什么 iBGP 传播会受到限制</h2><p>BGP 不只是“学路由”，还必须决定：</p><blockquote><p>我学到的这条路，还能不能继续告诉其他 BGP Peer？</p></blockquote><p>这里最重要的规则之一就是 iBGP 水平分割：</p><p><strong>从一个普通 iBGP Peer 学到的路由，默认不能再通告给另一个普通 iBGP Peer。</strong></p><p>假设同一个 AS 内有三台 BGP Router：</p><pre><code class="language-mermaid">flowchart LR
    R1["R1"] --&gt;|"iBGP"| R2["R2"]
    R2 --&gt;|"iBGP"| R3["R3"]
</code></pre><p>R1 把某条路由通过 iBGP 告诉 R2。</p><p>R2 可以学习这条路由，但由于它是<strong>从 iBGP 学到的</strong>，R2 默认不能再把它通过普通 iBGP 告诉 R3。</p><p>于是路由传播到 R2 就停止了。</p><p>这就是为什么普通 iBGP 网络传统上要求 Full Mesh。</p><p>Full Mesh 并不是取消了这条规则，而是直接绕过它：</p><pre><code class="language-mermaid">flowchart TD
    R1["R1"] --- R2["R2"]
    R1 --- R3["R3"]
    R1 --- R4["R4"]
    R2 --- R3
    R2 --- R4
    R3 --- R4
</code></pre><p>现在 R1 不需要：</p><pre><code class="language-text">R1 → R2 → R3
</code></pre><p>而是可以直接：</p><pre><code class="language-text">R1 → R3
</code></pre><p>所以 R3 不需要依赖 R2 把 iBGP 学到的路由再次转发给自己，自然也就不会触发 iBGP 水平分割。</p><p>因此：</p><p><strong>Full Mesh 不是让 iBGP 路由可以继续 iBGP → iBGP 传播，而是让所有 Router 直接互相学习，不需要这种二次传播。</strong></p><p>如果一个 AS 中有 <code inline="">n</code> 台 iBGP Router，Full Mesh 需要：</p><pre><code class="language-text">n × (n - 1) / 2
</code></pre><p>条 Session。</p><p>规模大以后，这显然难以维护，因此才有 Route Reflector（RR）。RR 的本质就是允许特定 Router 对 iBGP 路由进行反射，从而不需要所有 Router 两两 Full Mesh。</p><hr><h3>BGP 为什么还有 Synchronization</h3><p>iBGP 水平分割解决的是“路由怎么在 BGP Router 之间传播”，而 Synchronization 解决的是另一个问题：</p><p><strong>BGP Router 知道路由，不代表 AS 内每一台真正负责转发的 Router 都知道。</strong></p><p>早期网络可能是这样的：</p><pre><code class="language-mermaid">flowchart LR
    EXT1["外部 AS"] --&gt;|"eBGP"| R1["R1&lt;br/&gt;运行 BGP"]
    R1 --&gt; R2["R2&lt;br/&gt;只运行 OSPF"]
    R2 --&gt; R3["R3&lt;br/&gt;运行 BGP"]
    R3 --&gt;|"eBGP"| EXT2["外部 AS"]
</code></pre><p>假设 R1 从外部学到：</p><pre><code class="language-text">203.0.113.0/24
</code></pre><p>然后通过 iBGP 告诉 R3。</p><p>于是 R1、R3 都知道这个 Prefix。</p><p>但 R2 根本不跑 BGP。</p><p>如果 <code inline="">203.0.113.0/24</code> 没有进入 OSPF，那么 R2 不知道这条路。</p><p>如果 R3 又把这个 Prefix 告诉右侧外部 AS，那么右侧流量进入 AS 后可能形成：</p><pre><code class="language-mermaid">flowchart RL
    EXT["外部流量"] --&gt; R3["R3"]
    R3 --&gt; R2["R2&lt;br/&gt;没有目的路由"]
    R2 -.-&gt; DROP["Drop"]
</code></pre><p>也就是说：</p><p><strong>控制平面的 BGP 认为这条路可以穿过这个 AS，但数据平面的中间 Router 实际不会转发。</strong></p><p>Synchronization 就是为了解决这个问题。</p><p>同步规则开启时，一台 Router 从 iBGP 学到：</p><pre><code class="language-text">203.0.113.0/24
</code></pre><p>还不够。</p><p>IGP 中也必须存在：</p><pre><code class="language-text">203.0.113.0/24
</code></pre><p>才能认为这条路已经“同步”。</p><p>这里一定要和现代网络中的 Next-Hop Reachability 区分。</p><p>Synchronization 要求的是：</p><blockquote><p>IGP 也知道 <code inline="">203.0.113.0/24</code> 这个<strong>业务 Prefix 本身</strong>。</p></blockquote><p>而现代 BGP 通常只要求：</p><blockquote><p>IGP 能够到达这条 BGP 路由的 <strong>Next-Hop</strong>。</p></blockquote><p>例如：</p><pre><code class="language-text">BGP Prefix: 203.0.113.0/24
Next-Hop: 10.0.0.10
</code></pre><p>现代设计通常只需要 OSPF/IS-IS 能到：</p><pre><code class="language-text">10.0.0.10
</code></pre><p>而不需要 OSPF 再学习：</p><pre><code class="language-text">203.0.113.0/24
</code></pre><p>因此现代网络通常关闭 Synchronization，例如 Huawei：</p><pre><code class="language-text">undo synchronization
</code></pre><p>IGP 主要负责 Loopback、内部链路和 BGP Next-Hop Reachability；大量业务 Prefix 则继续留在 BGP 中。</p><hr><h2>三、BGP Next-Hop：控制平面和数据平面真正连接起来的地方</h2><p>理解 Next-Hop 最关键的一句话是：</p><p><strong>BGP Peer 表示“谁告诉我这条路”；BGP Next-Hop 表示“真正转发数据时，我应该把包往哪里送”。</strong></p><p>这两个对象并不一定相同。</p><h3>为什么 eBGP 通告时通常把 Next-Hop 改成自己</h3><p>假设：</p><pre><code class="language-mermaid">flowchart LR
    NET["203.0.113.0/24"] --- R1["R1&lt;br/&gt;AS 65001"]
    R1 --&gt;|"eBGP"| R2["R2&lt;br/&gt;AS 65002"]
</code></pre><p>R1 把 <code inline="">203.0.113.0/24</code> 告诉 R2。</p><p>在典型的点到点 eBGP 场景中，R1 相当于告诉 R2：</p><blockquote><p>这个 Prefix 在我这一侧，你要过去就先把包交给我。</p></blockquote><p>因此 R2 学到的路由通常是：</p><pre><code class="language-text">203.0.113.0/24
Next-Hop = R1
</code></pre><p>从设计上看很自然：跨越 AS 边界时，当前 eBGP Router 就是对方进入下一 AS 的入口。</p><hr><h3>为什么 iBGP 默认不修改 Next-Hop</h3><p>继续上面的场景。</p><p>R2 属于 AS 65002，内部还有 R3：</p><pre><code class="language-mermaid">flowchart LR
    NET["203.0.113.0/24"] --- R1["R1&lt;br/&gt;AS 65001"]
    R1 --&gt;|"eBGP&lt;br/&gt;NH = R1"| R2["R2&lt;br/&gt;AS 65002"]
    R2 --&gt;|"iBGP&lt;br/&gt;默认NH不变"| R3["R3&lt;br/&gt;AS 65002"]
</code></pre><p>R2 从 R1 学到：</p><pre><code class="language-text">203.0.113.0/24
Next-Hop = R1
</code></pre><p>R2 再通过 iBGP 告诉 R3 时，默认仍然保留：</p><pre><code class="language-text">Next-Hop = R1
</code></pre><p>而不是自动改成 R2。</p><p>为什么？</p><p>因为 R2 在这里只是在<strong>传播路由信息</strong>。</p><p>“R2 告诉 R3 这条路存在”，并不意味着“数据一定应该先送到 R2”。</p><p>如果 AS 内部的 IGP 可以让 R3直接找到原始 BGP Next-Hop，那么 R3 可以根据自己的最优内部路径前往真正出口，而不是被迫经过告诉它这条路的 BGP Router。</p><p>这就是 BGP 一个很重要的设计思想：</p><p><strong>控制平面上的路由传播路径，不应该无条件决定数据平面的转发路径。</strong></p><p>所以完全可能出现：</p><pre><code class="language-text">BGP Peer     = R2
BGP Next-Hop = R1
</code></pre><p>这是正常的。</p><hr><h3>什么时候需要手动配置 <code inline="">next-hop-local</code></h3><p>问题出现在：</p><p><strong>内部 Router 虽然通过 iBGP 收到了路由，但它无法到达原来的 BGP Next-Hop。</strong></p><p>例如：</p><pre><code class="language-mermaid">flowchart LR
    NET["203.0.113.0/24"] --- EXT["R1&lt;br/&gt;AS 65001&lt;br/&gt;192.0.2.1"]
    EXT --&gt;|"eBGP&lt;br/&gt;NH=192.0.2.1"| EDGE["R2&lt;br/&gt;AS 65002&lt;br/&gt;边界Router"]
    EDGE --&gt;|"iBGP&lt;br/&gt;默认NH仍为192.0.2.1"| IN["R3&lt;br/&gt;内部Router"]
</code></pre><p>R3 学到：</p><pre><code class="language-text">203.0.113.0/24
Next-Hop = 192.0.2.1
</code></pre><p>但是 R3 的 IP 路由表里根本没有办法到：</p><pre><code class="language-text">192.0.2.1
</code></pre><p>那么这条 BGP 路由的 Next-Hop 就无法解析。</p><p>这时可以在 <strong>R2 上，针对 R3</strong> 配置：</p><pre><code class="language-text">peer 10.0.0.3 next-hop-local
</code></pre><p>它真正的意思是：</p><blockquote><p><strong>我 R2 在向这个 Peer 发送路由时，把这些路由的 Next-Hop 改成我自己。</strong></p></blockquote><p>配置以后：</p><pre><code class="language-mermaid">flowchart LR
    NET["203.0.113.0/24"] --- EXT["R1&lt;br/&gt;AS 65001"]
    EXT --&gt;|"eBGP&lt;br/&gt;NH=R1"| EDGE["R2&lt;br/&gt;AS 65002&lt;br/&gt;next-hop-local"]
    EDGE --&gt;|"iBGP&lt;br/&gt;NH改成R2"| IN["R3&lt;br/&gt;AS 65002"]
    IN -. "数据流量" .-&gt; EDGE
    EDGE -.-&gt; EXT
    EXT -.-&gt; NET
</code></pre><p>于是 R3 看到：</p><pre><code class="language-text">203.0.113.0/24
Next-Hop = R2
</code></pre><p>只要 R3 能通过 IGP 到 R2，路由就可以正常解析。</p><p>所以 <code inline="">next-hop-local</code> 的方向必须理解正确。</p><p>如果在 R2 上配置：</p><pre><code class="language-text">peer R3 next-hop-local
</code></pre><p>表示：</p><p><strong>R2 → R3 发送路由时，把 Next-Hop 改成 R2。</strong></p><p>它不是控制：</p><p><strong>R3 → R2 发路由时如何修改。</strong></p><p>因此最常见的使用场景之一，就是边界 Router 从 eBGP 学到外部路由，再向内部 iBGP Router 通告时，把自己设置为 Next-Hop。</p><p>但 <code inline="">next-hop-local</code> 并不是 iBGP 必须配置。</p><p>判断是否需要它，只需要问：</p><blockquote><p><strong>iBGP 接收端能不能到达当前 BGP Next-Hop？</strong></p></blockquote><p>能到，通常可以保留原 Next-Hop。</p><p>到不了，就必须解决 Next-Hop Reachability，而 <code inline="">next-hop-local</code> 是常见手段之一。</p><p>RR 上也可以修改 Next-Hop，但不能因为它是 RR 就无脑修改。RR 主要是控制平面的 Route Reflector，如果把自己设成 Next-Hop，就可能让实际数据流量也经过 RR，这未必符合网络设计。</p><hr><h3>BGP Next-Hop 不需要和本机直连</h3><p>假设 R1 的 BGP 路由表中有：</p><pre><code class="language-text">203.0.113.0/24
Next-Hop = 10.1.23.3
</code></pre><p>但是 <code inline="">10.1.23.3</code> 并不是 R1 的直连邻居。</p><p>这没有问题。</p><p>R1 会继续查询 IP Routing Table，解析：</p><pre><code class="language-text">10.1.23.3
</code></pre><p>假设 OSPF 告诉 R1：</p><pre><code class="language-text">10.1.23.0/24
via 10.1.12.2
</code></pre><p>而：</p><pre><code class="language-text">10.1.12.2
</code></pre><p>就在 R1 的直连网段上，那么实际解析过程就是：</p><pre><code class="language-mermaid">flowchart TD
    PREFIX["目的：203.0.113.0/24"]
    PREFIX --&gt; BGP["BGP Next-Hop：10.1.23.3"]
    BGP --&gt; LOOKUP["再次查询IP Routing Table"]
    LOOKUP --&gt; OSPF["OSPF：到10.1.23.3&lt;br/&gt;via 10.1.12.2"]
    OSPF --&gt; DIRECT["10.1.12.2是直接可达下一跳"]
    DIRECT --&gt; FWD["得到真正出接口并转发"]
</code></pre><p>这就是 <strong>Next-Hop Recursive Resolution（下一跳递归解析）</strong>。</p><p>所以“BGP Next-Hop 可达”并不意味着它必须直连。</p><p>它只需要：</p><p><strong>最终能够在 IP 路由表中一层层递归解析到真正的直接下一跳和出接口。</strong></p><hr><h2>四、为什么 eBGP 常用接口 IP，而 iBGP 经常用 Loopback</h2><p>这两个现象其实都来自一个问题：</p><blockquote><p><strong>我们希望这个 BGP Session 代表“一条链路”，还是代表“一台设备”？</strong></p></blockquote><h3>eBGP 为什么通常直接使用接口 IP</h3><p>经典 eBGP 默认 TTL 为 1，因此典型邻居就是直接连接的 Router：</p><pre><code class="language-mermaid">flowchart LR
    R1["R1&lt;br/&gt;AS 65001"] &lt;--&gt;|"eBGP&lt;br/&gt;TTL=1"| R2["R2&lt;br/&gt;AS 65002"]
</code></pre><p>双方直接使用链路接口 IP：</p><pre><code class="language-text">peer 192.0.2.1 as-number 65002
</code></pre><p>如果使用非直连地址，例如双方 Loopback 建 eBGP，除了必须先保证 Loopback 可达，还通常需要配置 eBGP Multihop，例如 Huawei：</p><pre><code class="language-text">peer x.x.x.x ebgp-max-hop n
</code></pre><p>所以经典模型可以记成：</p><p><strong>eBGP：通常直连、接口 IP、默认 TTL=1。</strong></p><hr><h3>数据中心 ToR–Agg 为什么特别喜欢这种方式</h3><p>很多数据中心 Clos/Fabric 中，ToR 到每台 Agg 本身就是一条独立的三层链路：</p><pre><code class="language-mermaid">flowchart TB
    A1["Agg1"]
    A2["Agg2"]
    TOR["ToR"]

    TOR &lt;--&gt;|"L3 + eBGP"| A1
    TOR &lt;--&gt;|"L3 + eBGP"| A2
</code></pre><p>于是可以直接形成：</p><p><strong>一条物理链路 = 一个三层邻接 = 一个 eBGP Session = 一条转发 Path。</strong></p><p>如果 ToR→Agg1 的链路坏了：</p><pre><code class="language-text">Link Down
    ↓
接口Peer不可达
    ↓
BGP Session Down
    ↓
通过Agg1学到的Path撤销
    ↓
ECMP中删除这条路径
</code></pre><p>Agg2 的 Session 则完全不受影响。</p><p>这正是数据中心 Fabric 需要的行为。</p><p>所以 ToR–Agg 使用接口 IP，并不是因为“没有必要使用更稳定的 Loopback”，而是：</p><p><strong>设计者本来就希望 BGP Session 和这一条物理链路绑定。</strong></p><p>某根线坏了，对应 BGP Path 就应该立即退出。</p><hr><h3>iBGP 为什么反而喜欢 Loopback</h3><p>传统 iBGP 通常希望表达的是：</p><blockquote><p>我要和“这台 Router”长期建立 BGP 控制平面关系。</p></blockquote><p>而不是：</p><blockquote><p>我要和“这台 Router 的某一个物理接口”绑定。</p></blockquote><p>假设 Router-A 和 Router-B 之间存在两条路径：</p><pre><code class="language-mermaid">flowchart LR
    A["Router-A&lt;br/&gt;Lo0: 10.0.0.1"] --&gt; P1["Path 1"]
    A --&gt; P2["Path 2"]
    P1 --&gt; B["Router-B&lt;br/&gt;Lo0: 10.0.0.2"]
    P2 --&gt; B
</code></pre><p>双方使用 Loopback 建 iBGP：</p><pre><code class="language-text">Peer = 10.0.0.2
</code></pre><p>Router-A 真正关心的是：</p><blockquote><p>我还能不能到 <code inline="">10.0.0.2</code>？</p></blockquote><p>平时 OSPF/IS-IS 可能选择 Path 1。</p><p>如果 Path 1 断了，只要 IGP 能通过 Path 2 重新到达：</p><pre><code class="language-text">10.0.0.2/32
</code></pre><p>BGP Peer 地址仍然没有改变。</p><p>所以使用 Loopback 的真正意义是：</p><p><strong>把 BGP 邻居关系从某一根具体物理链路中解耦出来。</strong></p><p>这里不能误解成：</p><blockquote><p>Loopback 永远不会不可达。</p></blockquote><p>Loopback 接口本身确实不会因为某一根物理链路 Down 就跟着 Down，但其他 Router 能否到达这个 Loopback，仍然取决于网络里有没有剩余路径。</p><p>如果两台 Router 之间只有唯一一条物理路径：</p><pre><code class="language-mermaid">flowchart LR
    A["Router-A"] --&gt;|"唯一链路"| B["Router-B&lt;br/&gt;Loopback"]
</code></pre><p>这条链路断掉以后，Router-B 的 Loopback 自己仍然是 Up，但 Router-A 已经没有任何路径能够到达它，因此 iBGP Session 还是会 Down。</p><p>Loopback 真正提供的优势是：</p><p><strong>如果存在冗余路径，Peer 地址可以保持不变，由 IGP 在底层重新选择路径。</strong></p><p>所以最终可以把两种设计压缩成一句话：</p><blockquote><p><strong>iBGP + Loopback：BGP Session 代表“这台设备”，希望屏蔽单条物理链路变化。</strong></p><p><strong>DC Fabric eBGP + Interface IP：BGP Session 代表“这条链路”，希望准确反映这条物理路径的状态。</strong></p></blockquote><hr><h2>把所有概念串起来</h2><p>一条 BGP 路由完整经历的过程可以概括为：</p><pre><code class="language-mermaid">flowchart TD
    A["Peer IP具备基础可达性"]
    A --&gt; B["建立BGP Session"]
    B --&gt; C["通过Peer学习路由&lt;br/&gt;或通过network等方式产生本地路由"]
    C --&gt; D["进入BGP路由选择过程"]
    D --&gt; E["检查Valid及Next-Hop可达性"]
    E --&gt; F["执行Best Path Selection"]
    F --&gt; G["选出BGP Best：&gt;"]
    G --&gt; H["与其他路由协议竞争&lt;br/&gt;决定是否进入IP Routing Table"]
    G --&gt; I["按照eBGP/iBGP传播规则&lt;br/&gt;和Route Policy决定是否通告"]
    H --&gt; J["数据转发"]
    J --&gt; K["递归解析BGP Next-Hop"]
    K --&gt; L["找到直接下一跳和出接口"]
</code></pre><p>因此实际排查 BGP 时，也可以沿着这条链逐层判断：</p><p><strong>Peer 没有 Established</strong>，先查 Peer IP 可达性、AS 配置以及 BGP Session。</p><p><strong>Peer 正常但没有 BGP 路由</strong>，查对端有没有发布、本端有没有过滤，以及 <code inline="">network</code> 是否真的匹配到了本地路由。</p><p><strong>BGP 路由存在但不是 Valid</strong>，重点检查 Next-Hop 是否能够解析。</p><p><strong>BGP 路由显示 <code inline="">*&gt;</code>，但 IP Routing Table 没有采用 BGP</strong>，说明 BGP 自己选中了它，但协议之间的最终路由选择由其他路由胜出。</p><p><strong>本机已经有 Best Path，但另一个 iBGP Peer 收不到</strong>，需要想到 iBGP 水平分割、Full Mesh 或 RR。</p><p><strong>内部 iBGP Router 收到了外部 Prefix，但 Next-Hop 不可达</strong>，就要检查 IGP 是否应该提供原始 Next-Hop 的可达性，或者是否应该由边界 Router 配置 <code inline="">next-hop-local</code>。</p><p>BGP 真正需要建立的整体认识不是一堆孤立命令，而是三个层次：</p><p><strong>邻居关系决定“和谁交换路由”；BGP 路由选择与传播规则决定“学什么、选什么、告诉谁”；Next-Hop 和 IP Routing Table 最终决定“数据包实际上往哪里走”。</strong></p></body></html><!--EndFragment-->
</body>
</html>