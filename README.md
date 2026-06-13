# English Vocabulary Skill

一个用于 Codex 的英语词汇分析 Skill。输入英文单词后，Codex 会直接用中文分析词根、词源、根本意思、扩展意思、常见搭配、具体例句、易混词/同根词，并把结果记录到词汇日志。

## 功能

- 直接用中文分析英文单词
- 拆解词根、前缀、后缀和词源
- 说明单词的根本意思和扩展意思
- 提供 5-8 个常见搭配
- 提供基础、正式/学术、日常/口语例句
- 区分易混词、近义词和同根词
- 给出一句话记忆法
- 自动把分析结果记录到词汇日志
- 词源不确定时明确标注，不编造来源

## 目录结构

```text
skills/
└── english-vocabulary-analysis/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## 安装方式

把 `skills/english-vocabulary-analysis` 复制到你的 Codex skills 目录中：

```text
C:\Users\<你的用户名>\.codex\skills\english-vocabulary-analysis
```

安装后重启 Codex，或开启新的 Codex 会话，让 Skill 被重新发现。

## 使用方式

在 Codex 里直接输入：

```text
allocate
```

或：

```text
请直接用中文分析单词 "allocate"，并把回答结果记录到词汇日志。
```

Codex 会按以下结构回答：

```text
## 1. 单词
## 2. 词根 / 词源拆解
## 3. 根本意思
## 4. 扩展意思
## 5. 常见搭配
## 6. 具体用法例句
## 7. 易混词 / 同根词
## 8. 一句话记忆法
```

## 输出特点

### 词源谨慎

如果词源不确定，Skill 会明确写：

```text
词源不完全确定
可能来自……
常见解释认为……，但并非完全确定
```

它会区分：

- 确定词源
- 可能词源
- 现代记忆拆解
- 不可靠的民间词源

### 词汇日志

在本 Workspace 中，词汇日志优先使用 Word 文档：

```text
outputs/global-workbench/04-english-vocabulary-log.docx
```

Markdown 文件只作为内部源记录或备份：

```text
outputs/global-workbench/04-english-vocabulary-log.md
```

Word 版日志规则：

- 适配简体中文阅读
- 使用常见中文字体，如 Microsoft YaHei 或 SimSun
- 单词、音标、中文意思需要红色高亮
- 索引里的单词应可点击跳转到对应词条
- 索引尽量包含可点击页码引用

## 示例

输入：

```text
allocate
```

输出会包含：

- 单词：allocate
- 音标：/ˈæləkeɪt/
- 核心中文义：分配；划拨；配置
- 根本意思：把有限的东西安排到对应位置或用途上
- 常见搭配：allocate resources, allocate funds, allocate time
- 例句和中文说明
- 易混词：allot, assign, distribute
- 一句话记忆法

## 适用场景

- 英语单词学习
- 词根词源记忆
- 写作和阅读积累
- 建立个人词汇库
- 长期复习和复利学习

## License

Personal use by default. Add a license file if you want to publish it as an open-source project.
