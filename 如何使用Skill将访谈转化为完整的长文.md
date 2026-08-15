用途：把英文播客/视频访谈整理成完整的中文访谈长文。流程是：

```text
Transcript
→ interview-analysis
→ 素材包 + 提纲
→ 人工确认
→ interview-writing + writing-style
→ 中文访谈实录
```

把 `interview-analysis → interview-writing` 设计成串联工作流，`interview-writing` 写作前会读取 `writing-style`。

## 1. 下载

```cmd
D:
cd \
git clone https://github.com/JimLiu/Illustrated-Agent-Skills.git
```

需要三个原版 Skill：

```text
D:\Illustrated-Agent-Skills\
├── skills\
│   ├── interview-analysis\
│   │   └── SKILL.md
│   └── interview-writing\
│       └── SKILL.md
└── skill-templates\
    └── writing-style.md
```

`interview-analysis` 和 `interview-writing` 完整 Skills；`writing-style.md` 是配套写作风格模板。

## 2. 安装

### Claude Code

个人 Skill 目录：

```text
%USERPROFILE%\.claude\skills\
```

CMD：

```cmd
mkdir "%USERPROFILE%\.claude\skills"

xcopy /E /I /Y "D:\Illustrated-Agent-Skills\skills\interview-analysis" "%USERPROFILE%\.claude\skills\interview-analysis"

xcopy /E /I /Y "D:\Illustrated-Agent-Skills\skills\interview-writing" "%USERPROFILE%\.claude\skills\interview-writing"

mkdir "%USERPROFILE%\.claude\skills\writing-style"

copy /Y "D:\Illustrated-Agent-Skills\skill-templates\writing-style.md" "%USERPROFILE%\.claude\skills\writing-style\SKILL.md"
```

最终：

```text
%USERPROFILE%\.claude\skills\
├── interview-analysis\SKILL.md
├── interview-writing\SKILL.md
└── writing-style\SKILL.md
```

Claude Code 官方个人 Skill 路径就是 `~/.claude/skills/<skill-name>/SKILL.md`，可以自动触发，也可以用 `/skill-name` 显式调用。

### Codex

个人 Skill 目录：

```text
%USERPROFILE%\.agents\skills\
```

CMD：

```cmd
mkdir "%USERPROFILE%\.agents\skills"

xcopy /E /I /Y "D:\Illustrated-Agent-Skills\skills\interview-analysis" "%USERPROFILE%\.agents\skills\interview-analysis"

xcopy /E /I /Y "D:\Illustrated-Agent-Skills\skills\interview-writing" "%USERPROFILE%\.agents\skills\interview-writing"

mkdir "%USERPROFILE%\.agents\skills\writing-style"

copy /Y "D:\Illustrated-Agent-Skills\skill-templates\writing-style.md" "%USERPROFILE%\.agents\skills\writing-style\SKILL.md"
```

Codex 官方用户级目录为 `$HOME/.agents/skills`。Codex CLI / IDE 可用 `$skill-name` 显式调用，也可以根据 `description` 自动触发。

安装后如果没有识别到 Skill，重启对应 Agent。

## 3. 准备访谈

输入可以是完整 Transcript 文件，例如：

```text
D:\Interviews\dwarkesh-karpathy.md
```

也可以直接提供包含完整 Transcript 的网页 URL：

```text
https://www.dwarkesh.com/...
```

如果 Agent 能读取该网页正文，直接使用 URL；如果网页无法读取或内容抓取不完整，再把 Transcript 保存为本地文件。

## 4. 分析访谈

### Claude Code

```text
/interview-analysis
```

然后：

```text
分析这个访谈，提取素材并准备写作提纲：
<Transcript 文件或 URL>
```

### Codex CLI / IDE

```text
$interview-analysis
```

然后提供同样的 Transcript 文件或 URL。

`interview-analysis` 会输出素材包和详细提纲，包括核心信息、金句、叙事素材、对话动态、待补充背景和值得深挖的问题，并按原访谈顺序组织提纲。完成后会要求人工确认。

## 5. 确认提纲

检查分析结果。

没有问题就回复：

```text
提纲没问题，按这个提纲写访谈实录。
```

需要调整就先修改提纲，再进入写作。

## 6. 写正式文章

### Claude Code

```text
/interview-writing
```

### Codex CLI / IDE

```text
$interview-writing
```

然后：

```text
按刚才确认的素材包和提纲写访谈实录。
```

`interview-writing` 会使用上一阶段的素材包和提纲，并读取 `writing-style`。原版要求最终文章以中文为主体，按访谈原始顺序整理；不是逐字稿、不是评论文章、也不是摘要，而是保留具体细节和论证过程的结构化文字版。

## 最终流程

```text
英文访谈文件 / URL
        ↓
interview-analysis
        ↓
素材包 + 详细提纲
        ↓
人工检查
        ↓
interview-writing
        +
writing-style
        ↓
完整中文访谈长文
```
