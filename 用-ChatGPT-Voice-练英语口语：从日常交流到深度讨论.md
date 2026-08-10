<html>
<body>
如果英语已经到了 B2，日常交流通常不是最大的问题。真正困难的是：</p><ul><li><p>一个问题能回答，但很难连续讲几分钟；</p></li><li><p>有观点，但讲不到 <code inline="">Why / How / Example</code>；</p></li><li><p>自己讲还可以，一被追问或反驳就卡；</p></li><li><p>Podcast 能听懂，关掉以后却复述不出来；</p></li><li><p>技术中文很熟，换成英语就只能堆术语。</p></li></ul><p>所以 ChatGPT Voice 最有价值的用法，不是“每天陪我聊 20 分钟”，而是让同一个问题不断变难。</p><p>整套训练只需要记住：</p><blockquote><p><strong>Speak → Explain → Defend → Review → Replay</strong></p></blockquote><p>第一次完整说出来，GPT 再往深处追问，然后质疑你的薄弱点，最后复盘，再重新回答一次。</p><p>这一次练习里，本来就可以同时练“说长、说深、说活”，没有必要拆成三个独立模式。</p><hr><h2>1. 先把 GPT 调成一个真正的口语教练</h2><p>直接打开 Voice 随便聊，最容易出现这种情况：</p><blockquote><p>GPT 问一个问题<br>→ 我回答两句话<br>→ “That's a great point.”<br>→ GPT 换下一个问题</p></blockquote><p>聊了二十分钟，看起来说了不少英语，但始终没有一个问题被真正展开。</p><p>所以先固定 GPT 的行为。</p><p>可以把下面这段保存下来长期使用：</p><pre><code class="language-text">You are my B2-to-C1 English speaking coach.

The goal is not casual conversation. The goal is to make me express ideas clearly, deeply and naturally in English.

During each practice session:

1. Give me one question or let me choose a topic.
2. Let me give my first complete answer without interrupting me.
3. Stay on the same topic.
4. Ask one follow-up question at a time.
5. Push me to explain:
   - why I think something;
   - how it works or happens;
   - concrete examples;
   - possible exceptions or counterexamples.
6. After I have developed my position, challenge its weakest point with reasonable objections.
7. Make me answer the exact objection instead of avoiding it.
8. If I cannot remember a word, make me paraphrase it in English before giving me the word.
9. Do not correct small language mistakes during the exercise unless they block communication.
10. Do not give generic praise after every answer.

When I say "REVIEW":

- choose only the three most important problems from Language, Structure and Depth;
- explain them briefly;
- make me correct them myself;
- then ask me the original question again and let me answer it from scratch.

Do not write the final answer for me.
</code></pre><p>以后每次打开 Voice，不需要重新设计一套 Prompt。</p><p>只需要给它今天的材料：</p><pre><code class="language-text">Let's discuss whether AI will replace knowledge workers.

Run the full training loop.
</code></pre><p>或者：</p><pre><code class="language-text">I want to explain why microbursts can cause packet loss.

Run the full training loop.
</code></pre><p>规则固定，材料每天换。</p><hr><h2>2. 一轮完整练习到底怎么进行</h2><p>假设今天的问题是：</p><blockquote><p><strong>Will AI eventually replace most knowledge workers?</strong></p></blockquote><h3>第一步：Speak —— 先完整说</h3><p>GPT：</p><blockquote><p>Give me your position first. Speak for about two minutes. I won't interrupt you.</p></blockquote><p>这时候先不要追求完美。</p><p>目标是把自己的意思完整说出来。</p><p>即使中间卡词，也先尝试 paraphrase，不要马上切中文或者问单词。</p><p>第一遍可能只是：</p><blockquote><p>I think AI will replace many knowledge workers, especially junior workers. A lot of their work is repetitive, such as collecting information, writing reports or doing basic analysis. AI can already do many of these things...</p></blockquote><p>第一遍的作用不是展示英语水平，而是<strong>暴露问题</strong>。</p><hr><h3>第二步：Explain —— 往下追 Why / How / Example</h3><p>说完以后，GPT 不换题，而是继续往下挖：</p><blockquote><p>Why would better AI necessarily lead to fewer employees rather than higher output?</p></blockquote><p>回答以后继续：</p><blockquote><p>What would actually change inside a company?</p></blockquote><p>再继续：</p><blockquote><p>Can you give me a concrete example?</p></blockquote><p>如果我说：</p><blockquote><p>A consulting company may need fewer junior employees.</p></blockquote><p>GPT 可以继续：</p><blockquote><p>What happens five years later if companies stop hiring juniors? Where do future senior consultants come from?</p></blockquote><p>这时候，一个最开始只有两句话的观点会逐渐变成：</p><blockquote><p>Position<br>→ Reason<br>→ Mechanism<br>→ Example<br>→ Exception<br>→ Qualification</p></blockquote><p>这就是“说深”。</p><p>重点不是选择多么高级的话题，而是<strong>一个观点有没有被真正解释清楚</strong>。</p><hr><h3>第三步：Defend —— 开始真正追问和反驳</h3><p>解释得差不多以后，让 GPT 开始施压：</p><blockquote><p>Previous technologies also automated tasks, but accountants and programmers did not disappear. Why should AI be different?</p></blockquote><p>如果我回答：</p><blockquote><p>AI is different because it can do many cognitive tasks.</p></blockquote><p>GPT 可以继续抓漏洞：</p><blockquote><p>But that means AI replaces tasks. You originally said it would replace workers. Why are those the same thing?</p></blockquote><p>这时候真正需要训练的不是“赢辩论”，而是：</p><blockquote><p>听懂质疑<br>→ 直接回应<br>→ 给理由<br>→ 举例<br>→ 必要时承认对方说得对<br>→ 修改自己的观点</p></blockquote><p>比如最后我可能会说：</p><blockquote><p>You're right. Replacing tasks is not the same as replacing entire jobs. I would change my original position. AI may reduce the number of workers companies need rather than completely eliminate knowledge work.</p></blockquote><p>这就是“说活”。</p><p>真正成熟的英语表达不是永远坚持原观点，而是能够在 conversation 中<strong>澄清、限定和修正自己的意思</strong>。</p><hr><h2>3. 练习材料怎么选</h2><p>不需要为 Free Conversation、Podcast、Debate、Technical English、Storytelling 分别维护一套 Prompt。</p><p>它们只是不同材料。</p><p>训练循环始终一样：</p><blockquote><p><strong>Speak → Explain → Defend → Review → Replay</strong></p></blockquote><h3>日常经历</h3><p>例如：</p><pre><code class="language-text">I want to talk about a difficult situation I dealt with at work today.

Run the full training loop.
</code></pre><p>GPT 先让我把事情完整讲出来，再追问：</p><blockquote><p>What exactly happened?</p></blockquote><blockquote><p>Why did you make that decision?</p></blockquote><blockquote><p>Was there another option?</p></blockquote><p>这同时训练叙事、解释和即时回应。</p><h3>深度话题</h3><p>例如：</p><pre><code class="language-text">Let's discuss whether social media has made society worse.

Run the full training loop.
</code></pre><p>适合的话题包括：</p><ul><li><p>AI 是否会大规模取代工作；</p></li><li><p>Remote work 是否真的更好；</p></li><li><p>为什么成年人越来越难交朋友；</p></li><li><p>社交媒体是否让社会变得更极端；</p></li><li><p>金钱与幸福是什么关系；</p></li><li><p>历史是否真的会重复；</p></li><li><p>技术究竟让人更自由还是更依赖。</p></li></ul><p>这里最重要的不是话题本身，而是 GPT 不要问完一个就跳到下一个。</p><p><strong>一个问题往下挖十分钟，比十分钟回答十个问题更有用。</strong></p><h3>技术英语</h3><p>例如：</p><pre><code class="language-text">I want to explain why we use loopback interfaces for iBGP.

Run the full training loop.
</code></pre><p>GPT 可以继续：</p><blockquote><p>Why not use the physical interface address?</p></blockquote><blockquote><p>What happens if that physical interface goes down?</p></blockquote><blockquote><p>How does the router reach the loopback?</p></blockquote><blockquote><p>Can you give me a concrete topology example?</p></blockquote><blockquote><p>Is using a loopback alone enough to make iBGP resilient?</p></blockquote><p>技术英语尤其适合这种练法。</p><p>因为判断自己是否真的会解释一个技术，不是看能不能背：</p><blockquote><p>BGP is a path-vector routing protocol.</p></blockquote><p>而是别人连续问几次 <code inline="">Why?</code> 和 <code inline="">How?</code> 以后，是否还能把机制讲清楚。</p><h3>Podcast / YouTube / 文章</h3><p>听完以后不要先让 GPT 总结。</p><p>直接：</p><pre><code class="language-text">I just listened to a podcast about AI agents.

Do not summarize it for me.

First make me explain the main argument from memory.

Then run the full training loop.
</code></pre><p>训练顺序变成：</p><blockquote><p>听懂<br>→ 回忆<br>→ 自己总结<br>→ 解释<br>→ 表达观点<br>→ 应对质疑</p></blockquote><p>这一步很重要。</p><p><strong>能听懂不等于能主动说出来。</strong></p><hr><h2>4. 一次 20 分钟怎么练</h2><p>不需要复杂的每日课程表。</p><p>一轮 20 分钟可以固定成这样：</p>
时间 | 做什么
-- | --
0–2 分钟 | 选一个真正想聊的问题
2–6 分钟 | 第一次完整回答
6–11 分钟 | GPT 追问 Why / How / Example
11–15 分钟 | GPT 质疑、反驳、要求澄清
15–18 分钟 | REVIEW
18–20 分钟 | 重新回答最开始的问题

<p>整个 session 最好只围绕<strong>一个核心问题</strong>。</p><p>不要：</p><blockquote><p>AI<br>→ social media<br>→ travelling<br>→ hobbies<br>→ work</p></blockquote><p>而应该：</p><blockquote><p>一个问题<br>→ 往下挖<br>→ 暴露漏洞<br>→ 被挑战<br>→ 修正<br>→ 重说</p></blockquote><hr><h2>5. REVIEW：不要让 GPT 给我列 20 个语法错误</h2><p>B2 往 C1，问题往往已经不只是 grammar。</p><p>一句话可能完全符合语法，但仍然很弱：</p><blockquote><p>AI is dangerous because many people can lose their jobs.</p></blockquote><p>所以复盘固定看三个维度。</p><h3>Language</h3><blockquote><p>我哪里说得不自然？</p></blockquote><p>比如搭配、中式表达、重复用词，或者明明可以说得很简单，却说得很绕。</p><h3>Structure</h3><blockquote><p>我的答案哪里难跟？</p></blockquote><p>有没有遗漏背景、因果跳跃、重复或者想到哪里说到哪里。</p><h3>Depth</h3><blockquote><p>我的想法哪里没有解释完整？</p></blockquote><p>有没有只有结论，没有：</p><blockquote><p>Why<br>How<br>Example<br>Counterargument<br>Qualification</p></blockquote><p>直接说：</p><pre><code class="language-text">REVIEW
</code></pre><p>或者单独使用：</p><pre><code class="language-text">Review this session from three perspectives:

1. Language
2. Structure
3. Depth

Choose only the three most important problems.

Ignore minor one-off mistakes.

For each problem:

- briefly show me what went wrong;
- explain why it weakened my answer;
- make me correct or explain it myself.

Do not give me a polished final answer.

After the review, ask me the original question again and let me answer it from scratch.
</code></pre><p>最重要的是最后一步。</p><p>不要结束在：</p><blockquote><p>❌ 我的原句<br>✅ GPT 修改后的句子</p></blockquote><p>而要继续：</p><blockquote><p><strong>现在重新说一遍。</strong></p></blockquote><p>真正完整的训练循环是：</p><pre><code class="language-text">第一次表达
→ 追问
→ 卡住
→ 解释
→ 被反驳
→ 修正
→ REVIEW
→ 第二次表达
</code></pre><p>第二遍通常才是这一轮训练里最有价值的两分钟。</p><hr><h2>最后只需要记住这一套</h2><p>使用 ChatGPT Voice 时，不要把目标设成：</p><blockquote><p>今天我要说 20 分钟英语。</p></blockquote><p>改成：</p><blockquote><p><strong>今天我要把一个问题真正讲清楚。</strong></p></blockquote><p>然后让 GPT 做五件事：</p><pre><code class="language-text">Speak
→ Explain
→ Defend
→ Review
→ Replay
</code></pre><p>材料可以随便换：</p><blockquote><p>工作经历、AI、历史、社会问题、Podcast、网络技术、旅行、生活。</p></blockquote><p>训练系统不用换。</p><p>对于 B2 往 C1，真正要培养的不是“背更多口语句型”，而是：</p><blockquote><p><strong>面对一个没有提前准备过的问题，能够完整表达自己的想法；别人继续追问时能够解释清楚；别人不同意时能够继续回应；发现自己的表达有问题以后，还能重新组织，再说一次。</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>