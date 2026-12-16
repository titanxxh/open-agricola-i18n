# Open Agricola i18n

Open Agricola 的独立语言仓库。游戏代码仓库只固定版本和消费语言包。

- `locales/<语言>.json`：每种语言唯一的译文维护入口；`$name` 是语言选择器中的名称。
- `packs/manifest.json`（`version: 2`）：可用语言，每种语言列出 `core` 与 `cards` 两个文件及各自的 SHA-256。
- `packs/<语言>.<内容哈希>.json`：核心语言包，包含 UI、行动、日志等首屏所需文本；应用启动只等待它。
- `packs/<语言>-cards.<内容哈希>.json`：卡牌文本包，包含 `cardFaces`、`occupations`、`minorImprovements`、`improvements`、`cards`、`parentFaces`。应用在启动时并行下载，展示卡牌的页面等它到达后再渲染。两个文件合起来是该语言完整、独立的运行时文本；浏览器只加载所选语言。
- `scripts/build-language-packs.ts`：从英文底稿和当前语言生成两个包；缺失译文在构建时用英文补齐。长卡牌文本只保留在 `cardFaces`，`occupations` / `minorImprovements` / `improvements` 只发布名称等运行时引用的键。
- `scripts/import-bga-card-translations.ts`：按英文来源核对 BGA 中文，并检查名称冲突、图标、资源数量、参数和卡牌引用。

```sh
pnpm install --frozen-lockfile
AGRICOLA_GAME_DIR=../open-agricola pnpm run build
pnpm test
AGRICOLA_GAME_DIR=../open-agricola pnpm exec tsx scripts/import-bga-card-translations.ts json/agricola.zh-cn.json
```

游戏目录需要先生成 `public/cards-manifest.json`。生成器只读取该纯数据投影，不执行游戏规则。
新增语言只需增加一个 `locales/<语言>.json`（包含 `$name`），重新构建并发布；游戏端更新 `i18n.ref`，无需增加语言分支。运行时包已经补齐英文，浏览器不再额外下载英文包。

工坊未发布内容的翻译属于用户卡牌数据；在预览、房间或回放的展示入口转换为同样的文本结构，不能覆盖全局官方包。

## 旧版卡牌命名与英文来源

旧版 ID 使用 `C` + 原牌组 + 三位卡号 + 英文名，例如 `CE203_Shepherd`、
`CI097_Slaughterhouse`。译文键和 `{card:...}` 引用使用同一 ID；图鉴牌组名称
维护于 `ui.encyclopedia.groups.CE` 等键，与新版 E 包分开。

旧牌导入记录共 1,024 张，其中 1,010 张保留在中文源；14 张 PI 牌的英文牌面
与其旧版 ID 不匹配（例如 `CPI001_Alchemist` 的牌面是 Museum Caretaker），
原样保留在 `reference/classic-unverified-zh.json`，核对原卡后才能恢复到语言包。
英文源已收录核对过牌图的牧羊人、屠宰场、撒尿女童像、梭形桌、灯笼奇观、方济会修士、安乐乡、三流作家、隐居者、弗拉芒爱国者、麦田迷宫、称金人、木制自行车、引火柴、布拉班特和仓促翻修。其余 1,008 张暂缓英文录入，不能把中文复制到英文源，
也不能仅凭旧 ID 的英文后缀猜测牌面内容。已有导入数据中部分 PI 牌名与 ID
后缀不同，因此原本是英文的那些条目也需核对原牌后再恢复。

带 `{card:CI239_CornProteer}` 引用的两个 `ui.cards` 提示暂不收录：当前两个
应用 PR 都没有迁入小麦奸商，应用无法解析该卡名引用。待该卡实现进入消费分支
后再恢复提示；已有中文牌面及不含卡名引用的交互文案继续保留。

语言包应使用实际消费分支生成的 `public/cards-manifest.json` 构建。
合入应用前，先合入并验证语言 PR，再将应用 `i18n.ref` 固定到语言仓库 main 的
对应提交及 `packs/manifest.json` 校验和。这里的文案不启用旧版游戏选项。

## 牌面行动引用

明确指向行动格或沼泽特殊行动的名称使用带目标的标记：

- `__space:fishing|Fishing__`、`__space:fishing|捕鱼__` 指向同一行动格。
- `__space:western-quarry,eastern-quarry|采石场__` 同时指向两个行动格。
- `__moor:cut-peat|挖泥炭__` 指向沼泽特殊行动。

竖线前的目标不翻译；竖线后保留该语言的显示名称。普通行动与其他卡名继续使用 `__文字__`，例如 `__Major Improvement__ action` 不指向行动格。游戏构建会核对目标是否存在；图鉴搜索只保留显示名称。

`AGRICOLA_GAME_DIR=<游戏目录> pnpm exec tsx scripts/annotate-action-references.ts` 按已核对的英文语义迁移现有中英文引用。脚本可重复运行，无法对应的中文引用会阻断写入。BGA 导入保留已审核的目标；译名改变导致无法保留目标时，导入报告 `action-reference-change`，由作者核对。

## BGA 来源记录

# BGA Agricola 语言包

从已登录浏览器打开的 [BGA 游戏桌](https://boardgamearena.com/tableview?table=932517202) 确认资源地址后，下载公开 CDN 上的语言包。

- `raw/`：BGA 原始 AMD JavaScript 文件。`lang_agricola.js` 包含英文基础词典和语言列表，其他文件分别对应各语言。
- `json/`：从原文件解析的词典，保留英文原文键、资源占位符及格式标记。
- `manifest.json`：来源 URL、下载时间、版本、文件大小、SHA-256、各语言条目数，以及相对基础词典缺少或增加的键。
- `download.log`：每个语言包的下载结果。
- `download.py`：可重复运行的下载程序。它从基础包读取全部语言声明，再下载每个语言包，不执行远端 JavaScript。

平台资源版本为 `261021-0945`，游戏桌加载的 Agricola 代码版本为 `261024-1403`。语言包 URL 使用页面当时的 `20261025` 查询版本。具体来源保存在清单中。

简体中文对应 `zh-cn`，繁体中文对应 `zh`。BGA 简体中文将 `Thresher` 译为“打谷者”。

文件下载完整不代表所有内容都已经翻译。各语言保留原始发布内容，未自动补齐缺少的键。与英文相同的值可能是未翻译文本，也可能是不需要翻译的内容。

阿拉伯语原文件包含 JavaScript 允许的反斜杠空格转义。导出 JSON 时按 JavaScript 语义将它解析为空格，原始文件保持不变。

重新下载此版本：

```bash
python3 ~/agricola-i18n/download.py
```

这些是 BGA 提供的翻译，来源和权利归属保留给原提供方。当前目录用于本地核对，未将内容合入 Open Agricola。
