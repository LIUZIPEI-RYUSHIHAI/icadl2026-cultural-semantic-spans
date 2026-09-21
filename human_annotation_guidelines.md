# Human Annotation Guidelines

## Status and provenance

The Chinese instructions below were supplied to the two independent annotators in the blind study reported in the paper. The English section is a faithful rendering for readers; it is not a claim that the annotators received an English-language version.

Annotators received the title strings and these instructions only. They did not see the first author's reference segmentations, GPT outputs, Sudachi outputs, or other system outputs.

## English rendering

### Task

Segment each Japanese ukiyo-e title into **cultural spans**, using spaces between units. The task concerns catalog-level semantic units rather than ordinary Japanese morphological tokenization.

### Examples

| Original title | Expected annotation style |
|---|---|
| `中居お松` | `中居 お松` (attendant role + name) |
| `安政天下太平` | `安政 天下太平` or `安政 天下 太平` (era + theme) |
| `武者絵形子供遊` | `武者絵形 子供遊` (subject block + action block) |
| `磯貝十郎左衛門` | `磯貝十郎左衛門` (keep the proper name intact) |

Character-level fragmentation is not acceptable. For example, do not segment `雷獣のかみ合ヒ` as `雷 獣 の か み 合 ヒ` or `衆瞽探象之図` as `衆 瞽 探 象 之 図`.

### Rules

1. **Use cultural/catalog units, not grammatical tokens.** Segment a title into meaning-bearing blocks suitable for catalog alignment; do not mechanically reproduce Sudachi- or MeCab-style tokenization.
2. **Preserve complete coverage.** Removing the spaces from the annotation must reproduce the original title exactly. Do not add, delete, or alter characters.
3. **Use spaces only.** Do not add brackets, role labels, or Chinese translations.
4. **Keep compound proper names intact.** Actor names, place names, and fixed subject or series names should normally remain whole, for example `市川団十郎`, `東海道五十三次`, and `武者絵形`.
5. **Separate attendant/role constructions.** Segment patterns such as `女房お〜` and `中居お〜` into two units, for example `女房 お初` and `中居 お松`.
6. **Particles may stand alone or attach to a neighboring span.** A particle such as `の` may be annotated separately or joined to an adjacent span when this yields a clearer semantic analysis, but compound proper names must not be fragmented.
7. **Annotate independently.** Do not consult collection answers, another annotator's decisions, or system outputs.
8. `confidence` is optional: 1 = uncertain, 2 = moderate, 3 = confident.
9. `notes` is optional and may briefly record uncertain cases.

## Original instructions supplied to annotators

### 浮世绘日文题名 · 文化 Span 切分标注

本任务是按**馆藏 metadata / 文化单元**切分日文题名，**不是**普通日语分词（不要按 Sudachi/MeCab 那种语法词切碎）。

对每一行的 `ja_title`，在 `your_ja_units` 中用**空格**切开成若干**文化 span（语义/馆藏单元）**。

#### 正确方向

| 原题 | 期望风格 |
|---|---|
| `中居お松` | `中居 お松`（侍女称谓 + 名字，两段） |
| `安政天下太平` | `安政 天下太平` 或 `安政 天下 太平`（年号 + 主题） |
| `武者絵形子供遊` | `武者絵形 子供遊`（题材块 + 动作块） |
| `磯貝十郎左衛門` | `磯貝十郎左衛門`（专名整块，不拆） |

#### 不要这样做

| 原题 | 错误示例 |
|---|---|
| `中居お松` | `中 居 お 松` |
| `雷獣のかみ合ヒ` | `雷 獣 の か み 合 ヒ` |
| `衆瞽探象之図` | `衆 瞽 探 象 之 図`（过碎） |

#### 规则

1. **文化单元，不是语法词**：按“馆藏题名里一个可对齐的意义块”切，不要按助词/假名机械切开。
2. **全覆盖**：切分后去掉空格拼回去，必须等于原题（不增、不删、不改字）。
3. **只用空格分隔**；不要方括号，不要“人物/地点”等标签，不要译成中文。
4. **复合专名不拆**：役者名、地名专名、固定题材名尽量整块（如 `市川団十郎`、`東海道五十三次`、`武者絵形`）。
5. **侍女/角色模式**：`女房お〜`、`中居お〜` 拆成两段，如 `女房 お初`、`中居 お松`。
6. **助词可单独成段或并入前后**：如 `の` 可写成独立单元，也可并入相邻 span；以语义清晰为准，但不要把专名拆碎。
7. **独立标注**：不要查阅馆藏答案、其他人标注或论文系统输出。
8. （可选）`confidence`：1 = 不确定，2 = 一般，3 = 较有把握。
9. （可选）`notes`：拿不准时简短说明。
