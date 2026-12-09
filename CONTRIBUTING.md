# 贡献指南

本仓库是纯 Markdown/JSON 的技能包，无运行时依赖。改动只有三类：改既有 skill、加新 skill、改仓库元数据与文档。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `mcu-dev-skill/skills/<name>/SKILL.md` | 技能本体；frontmatter 的 `name` 必须与目录名一致 |
| `mcu-dev-skill/skills/<name>/references/` | 按需参考文件，只在 SKILL.md 末尾用相对链接引用，不常驻上下文 |
| `mcu-dev-skill/commands/` | ZCode 斜杠命令 |
| `mcu-dev-skill/.zcode-plugin/plugin.json` | 插件清单 |
| `marketplace.json` | 市场条目，版本号必须与插件清单一致 |
| `docs/acceptance-examples.md` | A 系行为验收样例 |
| `docs/routing-tests.md` | description 层路由触发测试 |
| `templates/skill-template/SKILL.md` | 新清单模板 |
| `scripts/validate_repo.py` | 仓库自检，CI 在 push 到 `main` 与 PR 时执行 |

## 加新 skill

1. 复制 `templates/skill-template/SKILL.md` 到 `mcu-dev-skill/skills/<name>/SKILL.md`，把 `<...>` 占位全部替换掉——**残留占位等于没写完**
2. frontmatter：`name` 与目录名一致；`description` 写清触发词与不该加载的负向范围，它决定 skill 会不会被加载
3. 正文开头保留指向 `embedded-workflow` 阶段 4 的指针句，不重复定义严重度、证据等级与最小 diff 口径
4. 同步 README 技能表、`docs/routing-tests.md` 增加同名一节（`应触发：` 与 `不应触发：` 各不少于 3 条）、CHANGELOG「未发布」加一条
5. 跑 `python scripts/validate_repo.py`——技能清单与路由测试章节不一致会直接报错

## 改既有 skill

- **口径单一来源**：严重度定义、最小 diff 口径只在 `embedded-workflow` 阶段 4；其余 skill 写指针，不复述
- **手册事实要出处**：涉及寄存器、引脚复用、电气参数、时序的条目，附文档名与页码；只有二手来源时标注「需按手册复核」，不当作已核实结论改写原文
- **不写无法判定的条目**：「注意 XX」「确保 XX 正确」这类没有判定标准的提醒不进清单；每条要能回答"什么情况算不合格"
- **症状表给验证动作**：表里的原因是候选，写清用什么证据确认，不写"可能"了事
- 改 description 触发词后同步改 `docs/routing-tests.md` 对应节；预期以 description 为准，改 description 而不是改预期

## 验收样例与路由测试

- A 系样例只测**模式与路由边界**（阶段裁剪、清单加载顺序、取证纪律），不测某一节的具体内容；新增时编号连续，接在末尾
- 路由测试是人工执行：把原话贴进新会话，看该 skill 是否被加载
- README 的验收编号范围与条数必须与 `docs/acceptance-examples.md` 一致，校验脚本会核对

## 版本与发布

本地迭代不升版，改动只记在 CHANGELOG「未发布」；发布节点统一升版——功能级变化升次版本，修复合并进下一次发布；发布时同步 `plugin.json`、`marketplace.json`、CHANGELOG 顶部已发布版本、git tag 与 GitHub Release。

## 提交

提交前跑 `python scripts/validate_repo.py`（Python 3.10+ 标准库，无需安装依赖）。插件清单与市场条目不加 `license`、`homepage`、`keywords` 等字段——分发信息由市场侧提供。
