# cet4-skills

给 AI 编程助手（支持 `SKILL.md` 的 agent，如 Claude Code）用的**大学英语四级**备考技能包，包含三个互相衔接的技能。

| 技能 | 启动词 | 计划 | 说明 |
|---|---|---|---|
| `english-grammar` | `语法` / `语法学习` | 45 天每日打卡 | 语法点讲解 + 复习检测 + 当堂检测 + 混合测试 + 错题本 |
| `cet4-writing` | `作文` / `作文学习` | 23 次隔天打卡 | 出题 → 用户先写 → 逐句批改、15 分制估分；另含例文背诵、仿写 |
| `cet4-translation` | `翻译` / `翻译学习` | 23 次每 2 天打卡 | 真题段落翻译 → 逐句批改；另含参考译文背诵、仿写 |

每个技能自带学习计划、题库索引、批改标准、进度/错题记录，跨天保持状态；三个技能共用 `skills/_shared/next-skill-rules.md` 做完成后的衔接提示。

## 目录结构

```text
cet4-skills/
├── skills/
│   ├── _shared/next-skill-rules.md      # 三个技能共用的衔接规则
│   ├── english-grammar/
│   ├── cet4-writing/
│   └── cet4-translation/
├── docs/
│   └── 四级使用说明.md
├── LICENSE
└── README.md
```

## 安装

以 Claude Code 为例，把 `skills/` 下的所有目录（含 `_shared/`）整体复制到用户级 skills 目录：

```bash
cp -R skills/* ~/.claude/skills/
```

也可以放到项目级目录 `.claude/skills/`。其他 agent 运行时按各自的 skills 目录放置即可。

> 注意：`_shared/` 是三个技能共用的规则文件，必须和其他技能保持在同一级目录。

## 使用

在对话里发送对应的启动词即可：

```text
语法        → english-grammar（45 天语法每日打卡）
作文        → cet4-writing（先选「例文背诵」或「作文写作」）
翻译        → cet4-translation
```

另见 [docs/四级使用说明.md](docs/四级使用说明.md)（补充指令、进度文件位置等）。

## 准备真题

本仓库**不包含任何真题 PDF**（版权原因）。请自行准备四级真题解析 PDF，放到工作区的 `真题/` 目录。

- 技能里的默认相对路径是 `../../../真题/`（相对于各技能目录）。按上面的方式安装到 `~/.claude/skills/cet4-writing/` 时，它指向 `~/真题/`。
- 如果你的目录层级不同，修改 `skills/cet4-writing/SKILL.md` 和 `skills/cet4-translation/SKILL.md` 第 9 行的路径即可。
- 没有真题 PDF 时，技能仍可用 `references/topics.md` 里的题目文字练习，只是范文/参考译文和「例文背诵」会受限。

## 自定义计划日期

计划日期直接写在 `skills/*/references/` 的 `schedule.md` / `syllabus.md` 以及各技能 `state/progress.md` 里，按需修改。

## 许可

本仓库采用**非商业使用许可**，详见 [LICENSE](LICENSE)：

- 个人学习、教学、研究等**非商业用途**免费，可自行修改；使用时请保留署名，并以相同许可分发衍生作品。
- **商业使用**（包括但不限于出售、付费分发、打包进付费产品或服务、商业培训/咨询）需事先取得作者书面授权。

商业授权请联系：liliwuwin@126.com

## 免责声明

题库中的真题题目文字来自公开考试题目，仅供学习交流；如涉版权问题请联系删除。本仓库不包含任何第三方版权 PDF 或教材。
