<p align="center">
  <img src="assets/logo.svg" width="104" alt="Crew-Workflow 标志：一张圆桌，中间的领头座位连着三个座位">
</p>

<h1 align="center">Crew-Workflow</h1>

<p align="center">
  <b>一组技能，让一队 AI 把软件活从“我想要这个”一路做到你点头通过的报告。</b><br>
  你在开头对齐、在结尾看结果。中间活自己往下走；任何“做完了”，都要由作者以外的人亲自复跑过才算数。
</p>

<p align="center">
  <a href="https://github.com/akitokunnn/Crew-Workflow/actions/workflows/ci.yml"><img src="https://github.com/akitokunnn/Crew-Workflow/actions/workflows/ci.yml/badge.svg" alt="Skill checks"></a>
  <img src="https://img.shields.io/badge/python-3.9%2B-3776ab" alt="Python 3.9+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f" alt="MIT 许可证"></a>
</p>

<p align="center">
  <a href="#安装">安装</a> ·
  <a href="#四种做法">四种做法</a> ·
  <a href="#技能">技能</a> ·
  <a href="#示例">示例</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="README.md">English</a>
</p>

---

Crew-Workflow 是一组技能，给 Claude Code、Codex 以及任何能加载 agent 技能的客户端用。技能是你的编码 AI
照着做的流程，再加几个启动脚本；没有服务要部署，也没有框架要跑。

| 技能 | 用来做什么 |
|---|---|
| [`crew`](skills/crew/SKILL.md) | 入口：选怎么做（solo、duo、mission、war）和用什么手段派 |
| [`crew-solo`](skills/crew-solo/SKILL.md) | 小事由对话的会话自己做完、自己验、自己关 |
| [`crew-duo`](skills/crew-duo/SKILL.md) | 一个主做一个审核；方向没定时两个各出一版，领头比较 |
| [`crew-mission`](skills/crew-mission/SKILL.md) | 一件事一个会话，从对齐一路做到交付：对齐、推进、复核、交付，你通过后收尾 |
| [`crew-war`](skills/crew-war/SKILL.md) | 大活拆成几块并行，有验收员和看门狗把关 |
| [`dispatch`](skills/dispatch/SKILL.md) | 把活派给 Codex、Gemini CLI 或 Claude Code 当执行方，亲自复跑过才收 |

## 安装

把 `skills/` 下的所有文件夹都复制到客户端的技能目录。`crew` 是入口；其余技能共用的规则互相引用，
起命令行执行方靠 `dispatch`。

```bash
git clone https://github.com/akitokunnn/Crew-Workflow.git ~/Crew-Workflow

# Claude Code（个人范围）
mkdir -p ~/.claude/skills
cp -r ~/Crew-Workflow/skills/* ~/.claude/skills/

# Codex（个人范围）
mkdir -p ~/.agents/skills
cp -r ~/Crew-Workflow/skills/* ~/.agents/skills/
```

| 客户端 | 项目范围 | 个人范围 | 调用 |
|---|---|---|---|
| Claude Code | `.claude/skills/<技能>` | `~/.claude/skills/<技能>` | `/crew`、`/crew-solo`、`/crew-duo`、`/crew-mission`、`/crew-war`、`/dispatch`，或直接描述要做的事 |
| Codex | `.agents/skills/<技能>` | `~/.agents/skills/<技能>` | `$crew`、`$crew-solo`、`$crew-duo`、`$crew-mission`、`$crew-war`、`$dispatch`，或直接描述要做的事 |

想用 `git pull` 直接更新，就改用软链接（`ln -s`）。Windows 上用资源管理器或 `Copy-Item -Recurse`
复制。删掉文件夹就是卸载。各客户端从哪里加载技能，见
[Claude Code 技能](https://code.claude.com/docs/en/skills)和
[Codex 技能](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

**环境要求**：Python 3.9+（启动脚本只用标准库）、Git、Bash（看门狗用，Windows 上用 Git Bash），
以及至少一个已登录的执行方 CLI：[Codex](https://github.com/openai/codex)、
[Gemini CLI](https://github.com/google-gemini/gemini-cli) 或 [Claude Code](https://code.claude.com/docs)。

## 四种做法

AI 先读 `crew`，挑最小的那种做法，用一句话告诉你选了哪种；你说了算。大多数请求都是 solo：派出去意味着
新开一个 AI 从头读一遍，你还要多看一份报告。

| 做法 | 什么时候选 | 你要做的 |
|---|---|---|
| **Solo** | 一个问题、查东西、配置、改一两个文件：几分钟，不用单独分支，不需要第二个人看 | 提问，看结果 |
| **Duo** | 派出去的一件明确的活：一个 AI 主做，领头或另一个没参与的 AI 审核，低风险的可以不审。方向还没定时，先让两个各出一版，领头比较 | 看结果；领头验收、关单。会定你方向的选择，带推荐来问你 |
| **Crew-mission** | 一件值得写下来、分阶段做的事：一个功能、一个难缠的 bug、重做一个模块 | 开头对齐，结尾试用并点通过 |
| **Crew-war** | 好几块要各自有 Leader、并行跑几小时到几天的大活 | 同上；中间只有五种情况会找你 |

mission 和 war 里的每个阶段、每一块，通常也按 duo 来做。对齐好的（或明显很小的）活，AI 直接开工，
不问"可以开工吗"；任务书写给 AI 看，给你看的是一段简短的人话，关键步骤一笔带过也不漏。

## 技能

### crew：总览

入口。写清哪种做法合适、用什么手段派（默认用应用自带的 worker；直接起命令行 AI 用 `dispatch`；
大面积翻资料用会话里的子代理；活归别的常驻 agent 管就交给它）、按活挑模型、怎么分 duo 和竞争、什么时候停下来问你。

### crew-solo：直接做

和你对话的会话自己做，像你一样检查（跑一下、打开看、看截图），然后自己关单。做着发现比想的大，就升到 duo 或 mission，并说一声。

### crew-duo：一个主做，一个审核

怎么分：做错了是"改一改"，就一个主做、没参与的人只读审真问题，主做修完，复审只看那几条。
默认由领头审；好坏靠主观判断或出错代价大时另派一个；风险低、对错一眼能看出来的可以不审。
做错了是"整条路走错、全部重来"，就先让两个各出一版，领头比较，挑定之后再按主做加审核。领头关单前自己复跑。

### crew-mission：一个会话负责一件事

你只和一个会话说话。一开始对齐，它就开一份**任务文档**，边聊边更新：你原话里的愿景、不能偏离的主轴、
已经定下的、明确不要的。该问的它都会问，每个都带建议答案，直到你们对目标的说法一致；你同意了才开工。

之后一口气做完。**进度文档**记下每个阶段的完成时间和产物；任务文档里还有一栏**发现**（已确认、待验证、试过的和结果），
每份任务书都指向它。互不依赖的步骤并行做，同一件事的 AI 互相知道谁在做什么。每个阶段按 duo 做：应用自带外派机制就优先用它，否则走 `dispatch`；会话自己复跑一切。

检查做完（自测、独立审查、改了 AI 行为的再真跑一次）就原样交给你，先不合并，附一份为这件事定制的**报告**：
结论先行，写清 AI 替你定了什么、怎么测的、在哪打开就能试。手测清单只列 AI 自己测不了的，
最好附一个能马上上手的体验版本，让你边用新功能边顺手测掉；靠品味判断的，交几个同条件的候选加一栏参考，你只管挑。
Crew-mission 只有你点通过才算完成；不满意就说一句，它接着改，你说的话记进项目的品味档案，同一句不用说第二遍。
你通过之后它自己收尾：合并、推送、删分支或 worktree、清临时文件，然后告诉你做完了。

git 不用你操心。你只看到三种状态：做着、待你验收、已完成；除非你问，汇报里不出现分支名和提交号。
小事更简单：AI 自己合并、推送，直接告诉你结果。

同时推进好几件？可以让一个主会话当**协调者**：你自己和各个分会话对齐、开推；对齐之后协调者盯到底，
谁停了、卡了就点名催，结果回来对照各自的任务文档帮你看是否到位。它不替你和分会话对齐方向。

### crew-war：大活，一个团队，你只在两头

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-zh-dark.svg">
    <img src="docs/images/flow-zh-light.svg" width="900" alt="作战室怎么运转：你只在开头和结尾和领头说话；领头开各块 Leader；Leader 给执行方写任务书并亲自复跑结果；验收员检查每一块；看门狗在没人干活时叫醒领头。">
  </picture>
</p>

主会话是**领头**：和 Crew-mission 一样和你对齐，然后写规划（每个功能的使用路径、按模块边界切里程碑、
先定接口、每条要求对应一条能判定的检查），每块开一个 **Leader**。Leader 给执行方写任务书，亲自复跑结果。
独立的**验收员**只挑真问题，有轮数上限；**看门狗**在没人干活、也没交成果时叫醒领头；另有一条
**测试线**只按你的使用路径写端到端测试，不看实现。

对齐之后，只有五种情况会找你：AI 之间谈不拢、不可逆、要花钱、对外（发布、发消息这类；例行的推送不算）、
要推翻你定过的方向。其余由 AI 定，写进报告。终审之后原样交给你审，这期间不动 git；你说 OK 之后，
领头自己合并集成分支、推送，清掉所有块的分支和 worktree。

### dispatch：执行方说“做完了”，要核对过才算

`dispatch` 用来直接起命令行 AI，适合应用没有自带 worker、或跑不了想要的那个 AI 的时候，而且不需要你在场：和你对齐过的主会话（或它手下的 Leader）照着对齐好的文档干，
拿不准的去问主会话，不来问你。派活的会话写一份任务书（目标直接引用任务文档、编号的范围、红线、
编码原则），在后台启动执行方，没亲自复跑过的一律不收。命令行 AI 没有应用给的固定开头，所以任务书里还要写清怎么汇报、共享记录在哪。唯一直接问你的是第一次用时：它会探测本机装了哪些执行方 CLI，
问你一次各类活交给谁，包括真 AI 实测用的便宜模型和中档模型各一个。

| 执行方 | 启动脚本 | 典型的活 | 说明 |
|---|---|---|---|
| Codex | [`run_codex.py`](skills/dispatch/scripts/run_codex.py) | 死板的长活：大面积盘点、批量修改、跑测试 | [codex.md](skills/dispatch/references/codex.md) |
| Gemini CLI | [`run_gemini.py`](skills/dispatch/scripts/run_gemini.py) | 看截图审视觉、小改动、第二意见 | [gemini.md](skills/dispatch/references/gemini.md) |
| Claude Code | [`run_claude.py`](skills/dispatch/scripts/run_claude.py) | 要判断力的活、带一块、独立审查 | [claude-code.md](skills/dispatch/references/claude-code.md) |

```bash
python3 run_<执行方>.py --task <任务书.md> [--mode read|write|full] \
    [--workdir 目录] [--model 模型] [--resume 会话] [--add-dir 目录] \
    [--require-closed 程序] [--keep-env 变量名] [--dry-run] [-- 其他 CLI 参数]
```

- 任务书从 stdin 传入；最后一条回复存成 `<任务书>_last.md`，日志在旁边，最后打印退出码。
- `--mode` 默认 `full`；要沙箱就传 `read` 或 `write`。`--workdir` 默认是调用方的当前目录。
- Codex 默认关掉电脑操作和浏览器插件以及 `node_repl` MCP 服务，传 `--allow-computer-use` 沿用已有配置；
  写完最终回复还不退出的，等 `--exit-grace` 秒（默认 60）后停掉它的进程树。
- 从 Claude Code 会话里启动时，Claude Code 的启动脚本会清掉父会话的 `ANTHROPIC_*`、`CLAUDE_CODE_*`
  环境变量，让子会话走自己的登录（`--keep-env 变量名` 可保留）。
- `python3 <技能目录>/scripts/detect.py [--json]` 列出 `PATH` 上的执行方、版本和 Codex 登录状态。

每份施工任务书还会带上[工作原则](skills/dispatch/references/working-principles.md)：先想清楚再写、
简单优先、外科式修改、目标驱动、模块化。前四条整理自
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)。

**发布前实测**（Windows，只读冒烟任务，各 CLI 最便宜的模型）：Codex CLI 0.172.0 和 Claude Code 2.1.333
端到端跑通，包括续用会话。Gemini CLI 0.65.0 能正确启动，但测试账号没有使用资格，所以 Gemini 这一路
**还没有端到端验证**，欢迎反馈。

## 示例

**先试一个执行方**，在随手建的目录里跑（只读；系统里叫 `python` 就把 `python3` 换掉，装给 Codex 的话路径是
`~/.agents/skills/...`）：

```bash
mkdir -p /tmp/awr-smoke && echo hello > /tmp/awr-smoke/a.txt
python3 ~/.claude/skills/dispatch/scripts/run_claude.py \
    --task ~/Crew-Workflow/examples/smoke/list-files_brief.md \
    --mode read --workdir /tmp/awr-smoke
```

应该看到 `claude exit=0 ...`，文件列表在 `examples/smoke/list-files_brief_last.md`。加 `--dry-run`
只打印命令、不调用任何 AI。

**然后用自己的话说要做什么**：

| 你说 | 会发生什么 |
|---|---|
| *“把这个仓库的编辑器设置改成保存时自动格式化。”* | Solo：会话里直接做完，不写任务书，不派 worker |
| *“同步服务里那个时好时坏的重试，开个分支修掉，找人检查一下。”* | Duo：一个修、一个审，领头复跑测试后关单 |
| *“报表页加个导出 CSV，交给你做到底，我最后看结果。”* | Crew-mission：问几个问题，开任务文档，最后交给你试用和一份报告 |
| *“按 crew-war 做：待办应用加共享清单，一边改了另一边几秒内看到，离线输入的不丢。”* | Crew-war：对齐、规划、每块一个 Leader |
| *“派给 Codex：把全仓的 `getUser` 改名成 `fetchUser`，跑一遍测试。”* | 一份任务书、一次执行，核对过才告诉你做完了 |

[`examples/`](examples/README.md) 里有冒烟任务书，以及一个虚构小作战室的几份文档。
[docs/case-study.md](docs/case-study.md)（英文）是一次真实运行：五个批次、约 30 块并行跑了约 17 小时，
以及后来变成这些原则的教训。

<p align="center">
  <a href="docs/case-study.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-zh-dark.svg">
      <img src="docs/images/timeline-zh-light.svg" width="900" alt="案例时间线：一个打底批次，四个交叠的批次，每批各有第二轮复验，最后统一集成和终审。">
    </picture>
  </a>
</p>

## 常见问题

**要用特定的工具或软件吗？**
不用。技能里说的是“主会话”和“分会话”；任何能同时跑几个 agent 会话的环境都行，比如 Claude Code
的主会话加子代理或其他会话。

**AI 会不会一直来问我？**
对齐阶段会：该问就问，带建议答案，问了就等你回答。对齐完、开始推进之后，只有上面那五种情况才会回来找你。

**用哪些模型？**
第一次用时你定。大原则：死板的长活给稳定、便宜一些的模型；难的、要创意的给手上最强的。技能里不写死模型名。

**什么时候算“做完”？**
Solo 和 duo，AI 做完并检查过就算，它自己合并、推送。Crew-mission 和 crew-war，只有你点通过才算；在那之前工作原样放着不合并，报告里写着在哪能试；不满意就说一句，它接着改。

**我的 git 会变成什么样？**
你不用看。大仓库默认在主工作区开一个短命分支，一件件做；只有必须同时改代码才开 worktree，放在项目里被忽略的临时文件夹下。
你没提交的改动，AI 不切走、不碰。你通过之后，AI 合并、推送，清掉这件事在 git 里留下的一切；只有来源不明的分支或 worktree 才会告诉你。

**改了 AI 行为的东西，会真跑一次吗？**
会。自动测试之后，用便宜模型（难的用中档模型）在隔离的 HOME 和工作目录里真跑一次，报告里写清 AI 实际做了什么。

## 仓库结构

```
skills/
  crew/SKILL.md                   总览：做法、手段、模型、任务书、什么时候问你
  crew-solo/SKILL.md              什么算小事、自己做自己验、怎么汇报
  crew-duo/SKILL.md               一个主做一个审核；方向没定先竞争
  crew-mission/
    SKILL.md                      档位、对齐、进度、git、交付、协调者
    references/mission-files.md   任务文档（含发现栏）和进度文档的骨架
  crew-war/
    SKILL.md                      角色、规划、施工、把关、看门狗、收工
    references/documents.md       war 标记、主轴、品味档案、板、原话记录、规划书、Leader 任务书
    references/build-rules.md     一批施工通用要求的起点
    scripts/watchdog.sh           没人动时叫醒领头
  dispatch/
    SKILL.md                      给命令行 AI 的任务书、编码要求、启动、验收
    references/working-principles.md  每份施工任务书都带的工作原则
    references/templates.md       读取任务书、施工任务书、交付、方案、纠偏
    references/drift.md           发现和纠正执行方偏航
    references/defensive-code.md  盘点和清理防御性代码
    references/codex.md、gemini.md、claude-code.md   各执行方特有的东西
    scripts/run_codex.py、run_gemini.py、run_claude.py、detect.py、_runner.py
docs/                             真实案例和插图
examples/                         冒烟任务书；一个虚构小作战室的文档
tests/                            启动脚本测试、内容检查、真客户端检查用的提示词
```

## 设计原则

- **写原则，不写配方。** 具体的命令和数字会被照搬，道理才带得走。
- **别把模型管死。** 守则讲为什么，机制只挡红线。
- **作者不当裁判。** 执行方干活，别人检查，检查要亲自复跑。
- **默认安静。** 不汇报过程，给你的永远是短版。
- **不留痕。** 测试和试跑不碰你的真实数据、桌面和历史记录。

## 参与

欢迎提 issue 和 PR：别的执行方 CLI 的说明、把某条原则写得更准、新的真实案例。脚本保持零依赖。

```bash
python3 -m unittest discover -s tests -v
```

CI 在 Linux、macOS 和 Windows 上跑同一套测试。[`tests/skill-prompts.md`](tests/skill-prompts.md)
列了手动检查真实客户端行为用的提示词。

## 许可证

MIT，见 [LICENSE](LICENSE)。
