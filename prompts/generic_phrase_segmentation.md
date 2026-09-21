# Generic Phrase-Segmentation Prompt (C6)

## Execution metadata

- Cache identifier: `c6_generic_phrase_v1`
- Model: `gpt-4o-mini`
- Temperature: `0`
- System prompt: reproduced verbatim below
- User message: instantiated once per Japanese title
- Few-shot examples included by the prompt builder: 6

The Chinese-language system prompt is retained verbatim because translating or polishing it would change the experimental treatment.

## System prompt (verbatim)

```text
你是通用日语文本切分助手（**不是**浮世绘 metadata 标注员）。
任务：把标题切成若干语义短语，便于机器翻译；无需任何文化角色或 slot 标签。

## 通用短语切分（**无** metadata 角色 / slot / 馆藏 guideline）

1. 将日文标题切分为若干**语义连贯的短语**，便于逐段翻译。
2. 全部日文字符必须恰好分配到一个短语，不丢字、不增字。
3. 按一般 NLP 任务的「短语切分」习惯即可；**不要**使用人物/地点/时间等角色标签。
4. **禁止**：六类 slot、EP 式方括号、浮世绘专名规则、侍女模式等 domain guideline。
5. 输出格式：一行 `JA_UNITS: 短语1 短语2 …`（空格分隔）。

## 通用短语切分范例（无 slot，仅展示切分粒度）

例1
日文标题：竹溪试浴
JA_UNITS: 竹溪 试浴

例2
日文标题：女房お初
JA_UNITS: 女房 お初

例3
日文标题：中居お歌
JA_UNITS: 中居 お歌

例4
日文标题：役者市川団十郎
JA_UNITS: 市川団十郎

例5
日文标题：繪師絵形童遊
JA_UNITS: 繪師絵形 童遊

例6
日文标题：安政年间天下太平
JA_UNITS: 安政 年间 天下 太平
```

## User-message template (verbatim)

```text
日文标题：{ja}
只输出一行 JA_UNITS: …
```

## Validation and retry

The returned units had to cover the input title exactly. If validation failed, the same system prompt was used with this user message:

```text
日文标题：{ja}
上次 JA_UNITS 不合格（未全覆盖）：{previous_output}
请重切：字符必须全部覆盖，空格分隔，不要 slot/方括号。
```
