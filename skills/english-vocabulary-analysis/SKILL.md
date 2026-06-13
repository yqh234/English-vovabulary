---
name: english-vocabulary-analysis
description: Directly analyze and log English vocabulary in Chinese when the user provides an English word or phrase, especially when they ask for roots, etymology, root meaning, extended meanings, collocations, concrete usage, confusing words, cognates, memory aid, or vocabulary records. Also use when the user simply enters an English word in a vocabulary-learning context. Do not tell the user to ask Codex or create/use a skill; answer the vocabulary analysis directly.
---

# English Vocabulary Analysis

## Core Behavior

When the user inputs an English word, directly analyze it in Chinese. Do not ask the user to create a skill, invoke a skill, or ask Codex again.

Keep English words, phonetics, roots, prefixes, suffixes, collocations, and example sentences in English where useful.

If the user provides multiple words, repeat the full structure for each word.

## Required Output Structure

Use this exact structure unless the user explicitly asks for a shorter or different format:

```markdown
## 1. 单词
- 单词：
- 音标：
- 词性：
- 核心中文义：

## 2. 词根 / 词源拆解
- 前缀：
- 词根：
- 后缀：
- 来源：
- 字面含义：

注意：不要编造词源。如果词源不确定，要说明“词源不完全确定”或“可能来自……”。

## 3. 根本意思
用一句话说明这个词最底层的意思。

## 4. 扩展意思
解释这个词如何从根本意思延伸出不同含义，不要只罗列中文翻译。

## 5. 常见搭配
列出 5–8 个常见搭配，并给中文意思。

## 6. 具体用法例句
至少给 4 个例句：
- 2 个基础例句
- 1 个正式/学术语境例句
- 1 个日常/口语语境例句

每个例句包含：
- 英文句子
- 中文翻译
- 用法说明

## 7. 易混词 / 同根词
列出相关同根词、近义词或易混词，并说明区别。

## 8. 一句话记忆法
用一句简短中文帮助记忆。
```

## Etymology Caution

Do not invent uncertain etymology.

When the root, origin, or historical path is uncertain, explicitly say:

- `词源不完全确定`
- `可能来自……`
- `常见解释认为……，但并非完全确定`

Distinguish clearly between:

- confirmed etymology
- plausible etymology
- modern mnemonic decomposition
- misleading folk etymology

If a useful memory split is not historically accurate, label it as `记忆拆解，不是严格词源`.

If the word is not cleanly decomposable, say `这个词不适合强行拆成前缀/词根/后缀`.

## Vocabulary Log

After answering, record each analyzed word and the answer result in a centralized vocabulary log unless the user explicitly asks not to record it.

Use this location preference:

1. If the current Workspace has `outputs/global-workbench/`, use `outputs/global-workbench/04-english-vocabulary-log.docx` as the user-facing Word log and `outputs/global-workbench/04-english-vocabulary-log.md` only as an internal source/backup.
2. Otherwise, create or update `english-vocabulary-log.md` in the current Workspace root.
3. If file writing is unavailable, include a compact `待记录条目` block in the response so the user can preserve it.

For this workspace, the vocabulary log opening method is limited to Word: the `.docx` file is the primary log users should open and read. Make the Word log Simplified Chinese friendly by using common Chinese fonts such as Microsoft YaHei or SimSun, readable spacing, and red highlighted word headers.

In the Word `.docx` log, the index must work like a clickable navigation table:

- Add a Word bookmark at the start of each vocabulary entry, using a stable name such as `entry_allocate`.
- In the index table, make the word itself an internal hyperlink to that bookmark.
- Include a `页码` column where possible, using a Word `PAGEREF <bookmark> \h` field so the page number is clickable and jumps to the corresponding entry.
- Keep the linked word red, bold, and underlined so it is visibly clickable.

Create the log file if it does not exist. Keep all previously recorded words. If the word already exists, update the existing entry only when the new answer adds clearer root information, better usage, corrected uncertainty, or a more complete answer.

Use this log structure:

```markdown
# English Vocabulary Log

## Index

| Word | Core Meaning | Last Updated |
| --- | --- | --- |

In the index row, mark the word and core Chinese meaning in red:

```markdown
| <span style="color:#c62828;font-weight:700;">word</span> | <span style="color:#c62828;font-weight:700;">核心中文义</span> | YYYY-MM-DD |
```

## Entries

### word

<div style="border-left:6px solid #c62828;padding:10px 14px;margin:12px 0 16px;background:#fff5f5;">
  <div style="color:#c62828;font-size:22px;font-weight:800;">word</div>
  <div style="color:#c62828;font-weight:700;">音标：...</div>
  <div style="color:#c62828;font-weight:700;">中文意思：...</div>
</div>

---

- 日期：
- 音标：
- 词性：
- 词根 / 词源拆解：
- 根本意思：
- 扩展意思：
- 常见搭配：
- 例句：
- 易混词或同根词：
- 一句话记忆法：
- 词源确定性：
- 完整回答：
```

For `词源确定性`, use one of:

- `较确定`
- `可能`
- `词源不完全确定`

Keep the structured summary concise, then include the complete answer Markdown under `完整回答` so the result can be reviewed later without searching the chat.

In every log entry, the queried word itself, phonetic transcription, and core Chinese meaning must appear in the red header block before the detailed summary. Keep the red header visually separated from the following content with `---`.

When writing the log, use today's date. Preserve the user's existing notes and unrelated entries. If the filesystem is available, update the log directly after producing the answer. If file writing is not available, include a `待记录条目` block containing the log-ready Markdown.

When possible, update both the Word `.docx` user-facing log and the Markdown source. If only one can be updated, prioritize the Word `.docx` log.

## Style Rules

- Be clear, concrete, and useful for language learning.
- Prefer practical usage over academic detail.
- Explain meaning extension instead of only listing translations.
- Keep uncertain claims visibly qualified.
- Avoid meta-instructions such as telling the user to invoke this skill.
- If the user asks for deeper etymology, provide more historical detail and mark uncertainty carefully.
