<a id="top"></a>

# Python 程序设计刷题系统

**把教材第 3～5 章的实验题做成一个「写完按 F5 就知道差在哪一行」的刷题工具。**
139 道题 / 338 个测试用例，桌面版免安装，网页版打开即用，判题、单步追踪、错题本、学习热力图、模拟组卷一条龙。

[![CI](https://github.com/telling890/python-quiz-system/actions/workflows/selftest.yml/badge.svg)](https://github.com/telling890/python-quiz-system/actions/workflows/selftest.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4.svg)](#)
[![Tests](https://img.shields.io/badge/tests-338%20%E7%94%A8%E4%BE%8B%20%C2%B7%2078%20%E5%90%8E%E7%AB%AF-brightgreen.svg)](selftest.py)
[![项目主页](https://img.shields.io/badge/%E9%A1%B9%E7%9B%AE%E4%B8%BB%E9%A1%B5-telling890.github.io-7c5cff.svg)](https://telling890.github.io/python-quiz-system/)
[![在线刷题](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E5%88%B7%E9%A2%98-%E6%89%93%E5%BC%80%E5%8D%B3%E7%94%A8-22d3ee.svg)](https://telling890.github.io/python-quiz-system/app/)

[![项目介绍页](shots/site-preview.webp)](https://telling890.github.io/python-quiz-system/)

---

## 三条入口

| 想做什么 | 怎么做 | 需要装什么 |
| --- | --- | --- |
| **直接刷题** | <https://telling890.github.io/python-quiz-system/app/> | 什么都不用装，浏览器打开起个昵称就开始 |
| **离线 / 机房用** | [便携版 zip](https://github.com/telling890/python-quiz-system/releases/latest/download/Python-quiz-system-portable.zip)（约 9 MB）解压后双击 `Python刷题系统.exe`，或 clone 后跑 `dist/Python刷题系统/` 里的 exe | Windows 10/11，无需 Python |
| **改代码 / 二次开发** | `git clone` 后 `python main.py` | Python 3.8+（只用标准库） |

> 首次运行若弹出「Windows 已保护你的电脑」（未签名程序的默认提示），点 **更多信息 → 仍要运行** 即可，只需一次。
> 介绍页、功能说明、10 张截图都在 <https://telling890.github.io/python-quiz-system/>。

![功能巡览](shots/demo.gif)

---

## 这是什么

课程实验教材第 3 章（程序控制结构）、第 4 章（序列）、第 5 章（字符串）共 69 道实验题，练习时只能把代码写到文件里手动运行，
输入输出靠肉眼比对——既不知道有没有通过，也攒不下错题。这个项目把这些题做成可判题的题库，
又补了 40 道拓展练习与 30 道进阶算法，合计 **139 道题 / 338 个用例**。

写代码 → 按 `F5` 逐条用例比对 → 不通过时按 `F6` 逐行回放变量 → 错题自动进错题本 →
统计页看覆盖率、章节掌握度与学习热力图 → 模拟组卷限时自测、交卷看考点分布。

同一份题库有三种形态：**桌面版**（tkinter + PyInstaller）、**纯静态网页版**（Pyodide 在浏览器里跑真 Python）、
**多用户后端**（FastAPI + JWT），判题规则三者逐字一致。

---

## 界面

| 概览 | 刷题与判题 |
| --- | --- |
| ![概览](shots/frontend/02-dashboard.png) | ![刷题](shots/frontend/33-live-judge.png) |

| 单步执行追踪 | 学习热力图 |
| --- | --- |
| ![单步追踪](shots/frontend/11-trace.png) | ![学习热力图](shots/frontend/77-dark-stats.png) |

| 交卷报告与考点分布 | 手机竖屏 |
| --- | --- |
| ![考点分布](shots/frontend/74-exam-coverage-report.png) | ![移动端](shots/frontend/51-light-mobile.png) |

更多截图在 [`shots/`](shots/)，或直接看[介绍页](https://telling890.github.io/python-quiz-system/)的「界面巡览」（可切换、放大、键盘翻页）。

---

## 核心能力

| 能力 | 说明 |
| --- | --- |
| **逐用例判题** | 每条用例给出期望输出、实际输出与**第一个不一致的行**；6 秒超时看门狗，死循环不卡界面 |
| **单步执行追踪** | `sys.settrace` 逐行记录行号 / 局部变量 / 累计输出，时间轴可拖动回放（最多 800 步 / 5 秒） |
| **错题本与收藏** | 未通过自动进错题本、通过后自动移出；可一键跳题重做，导出成绩 CSV |
| **学习统计** | 覆盖率环形图、章节与难度掌握度、7 天提交趋势、提交结果分布、最需要复习的题 |
| **学习热力图** | 一格一天，半年 / 一年切换；连续打卡（今天没做但昨天做了不算断）、最长连续、每日目标 3/5/10 次 |
| **模拟组卷** | 题量 / 章节 / 难度 / 限时可选；策略有错题加权、**考点覆盖**、随机、顺序、只考没做过；交卷出得分、逐题明细与**考点分布** |
| **自由编程** | 没有题目和用例的空白草稿，`F5` 直接跑；草稿自动保存，可存成「我的片段」 |
| **自定义题库** | 导入 JSON 题库并入「自定义题库」，导入时先用参考答案跑一遍用例，对不上会告诉你哪几题 |
| **三端一致** | 桌面版 / 静态网页版 / 多用户后端共用同一份题库与同一套判题口径 |

---

## 题库

| 章节 | 题数 | 用例 | 内容 |
| --- | --- | --- | --- |
| 第 3 章 程序控制结构 | 35 | 78 | 分支、循环、图形输出、穷举、级数近似、登录流程 |
| 第 4 章 序列 | 17 | 30 | 列表 / 元组 / 字典 / 集合、切片、嵌套结构、队列模拟 |
| 第 5 章 字符串 | 17 | 54 | 回文、切片、字典计数、字符校验、同构字符串 |
| 拓展练习 | 40 | 89 | 提成计算、杨辉三角、约瑟夫环、凯撒密码、游程编码 |
| 进阶算法 | 30 | 87 | 冒泡 / 快排、二分查找、Kadane、LIS、背包、数字三角形、回溯 |
| **合计** | **139** | **338** | 教材三章 + 拓展 + 入门算法 |

每道题都带：题目描述、方法提示、参考答案、测试用例、解析与易错点（解析里会指出教材示范代码本身的问题）。
第 4 章的教材原文是 36 个零散小操作，这里按考点合并成 17 道可判题的完整题目；拓展练习参考公开题集
[Python100Cases](https://github.com/RichardFu123/Python100Cases) 的题型，题干重写、参考答案与用例自写。

**判题规则**

- 学习者的代码在受限环境里执行：`input()` 从用例取数据且**不回显提示语**，`print` 输出被捕获后比对
- 比对时**忽略**行尾空格、连续空格、空行，但字符、顺序、大小写必须一致；图形题用 **raw 模式**保留行首空格
- 单次运行 6 秒超时，判「运行超时」而不是卡死界面
- 单步执行限制更严：最多 800 步、追踪 5 秒，超限会明确告诉你是「循环太长」还是「死循环」
- `EOFError` / `NameError` / `SyntaxError` / `TypeError` 等给对应提示；练习环境禁止 `os.system`、`subprocess`、`ctypes` 等调用

**快捷键**

| 按键 | 作用 |
| --- | --- |
| `F5` / `Ctrl+Enter` | 运行测试（自由编程页是直接运行草稿） |
| `F6` | 单步执行（跟踪当前代码的执行过程） |
| `Alt+←` / `Alt+→` | 上一题 / 下一题 |
| `Ctrl+F` | 聚焦搜索框（按题号 / 标题 / 考点 / 题干搜题） |
| `Tab` | 插入 4 个空格 |

---

## 三种形态

| | 桌面版 | 纯静态网页版 | 多用户后端 |
| --- | --- | --- | --- |
| 判题在哪跑 | 本进程内（`judge.py`，6 秒看门狗） | 浏览器里（Pyodide / WASM 的 CPython） | 服务端独立子进程（超时 kill、输出截断、内存上限） |
| 进度存哪 | 程序旁 `data\state.json`，不可写时退到 `%LOCALAPPDATA%` | 浏览器 `localStorage` | 数据库，按账号隔离 |
| 适合谁 | 机房、无网、U 盘带走 | 评委 / 同学点开就用，手机也能刷 | 一个班共用，需要跨设备同步 |
| 入口 | `dist/Python刷题系统/Python刷题系统.exe` | <https://telling890.github.io/python-quiz-system/app/> | `docker compose up -d`（见 [backend/DEPLOY.md](backend/DEPLOY.md)） |

```powershell
# 桌面版（源码运行）
python main.py

# 网页版：本机起服务（桌面版侧栏「网页版」按钮也行）
.\启动网页版.bat

# 多用户后端（可选）：/ 是新前端，/app 也是它，/legacy 是旧单页
cd backend
py -3.10 -m uvicorn app.main:app --port 8000
```

> 静态版没有后端：题库在构建时打成 `bank.json` 随页面发布，首次判题需要下载约 10 MB 的 Python 运行时（CDN 缓存过之后很快），
> 死循环靠杀掉 Web Worker 兜底，换设备进度不通用。要跨设备就用后端版或导出 / 导入进度。

**数据存在哪**

- 桌面版默认写在程序旁边的 `data\state.json`：整个文件夹拷到 U 盘 / 另一台电脑，进度、自定义题库、代码片段一起带走
- 目录不可写（`Program Files`、压缩包里直接双击）时自动退回 `%LOCALAPPDATA%\PyQuizState\state.json`，统计页会写明实际路径
- 「学习统计」页顶部有 **打开文件夹 / 导出进度… / 导入进度…** 三个按钮，换机或备份用它们

---

## 文档

Word / PPT 原件与 PDF 并存（PDF 可直接在 GitHub 预览），由脚本生成，改完数据重跑即可：

| 文档 | 内容 | 链接 |
| --- | --- | --- |
| 需求说明书 | 15 条功能需求、非功能需求、数据设计、验收标准、追踪矩阵 | [PDF](docs/pdf/1-需求说明书.pdf) · [DOCX](docs/1-需求说明书.docx) |
| 设计文档 | 分层架构、模块设计、判题与组卷引擎、数据结构、三种交付形态、Pyodide 判题流程、发布链路 | [PDF](docs/pdf/2-设计文档.pdf) · [DOCX](docs/2-设计文档.docx) |
| 测试报告 | 题库自检、组卷自检、交互 / 边界 / 打包测试、缺陷记录 | [PDF](docs/pdf/3-测试报告.pdf) · [DOCX](docs/3-测试报告.docx) |
| 答辩演示 | 25 页 PPT：题库、判题、追踪、网页版与静态版、热力图、考点覆盖、架构、质量 | [PDF](docs/pdf/4-答辩演示.pdf) · [PPTX](docs/4-答辩演示.pptx) |
| 项目汇报 | 项目概况、建设内容、技术亮点、质量保障、展望 | [PDF](docs/pdf/5-项目汇报.pdf) · [DOCX](docs/5-项目汇报.docx) |
| 课程学习分析 | 章 → 考点 → 行为三级定位、问题归因、需求导出 | [PDF](docs/pdf/6-课程学习分析.pdf) · [DOCX](docs/6-课程学习分析.docx) |
| 学习策略分析 | 八环策略与教学依据、四周计划、五项度量指标 | [PDF](docs/pdf/7-学习策略分析.pdf) · [DOCX](docs/7-学习策略分析.docx) |
| 解说视频脚本 | 九镜分镜、逐字旁白、字幕文本、录制清单 | [PDF](docs/pdf/8-解说视频脚本.pdf) · [DOCX](docs/8-解说视频脚本.docx) |
| 提交清单 | 六项材料对照、三分钟评审路径、自查清单 | [PDF](docs/pdf/9-提交清单与作品说明.pdf) · [DOCX](docs/9-提交清单与作品说明.docx) |

另有一支 27 秒的 [演示视频](docs/演示视频.mp4)。文档索引见 [`docs/README.md`](docs/README.md)，
前端接口契约见 [`frontend/API-CONTRACT.md`](frontend/API-CONTRACT.md)。

---

## 常见问题

**双击后弹出「Windows 已保护你的电脑」？**
Win11 Smart App Control 对未签名程序的默认拦截，点「更多信息 → 仍要运行」即可。

**为什么是目录版而不是单个 exe？**
PyInstaller 单文件模式启动时要先解压到 `%TEMP%`，个别机器引导器建不了临时目录会直接报
`INTERNAL ERROR: cannot create temporary directory!`。目录版启动不解压，从根上避开这个问题。

**进度存在哪？换电脑怎么办？**
默认在程序旁的 `data\state.json`，拷走整个文件夹即可；不可写时退到 `%LOCALAPPDATA%\PyQuizState\`。
「学习统计」页第一行写着实际路径，并提供导出 / 导入。

**网页版能不能给同学用？**
可以，但别对公网开放。勾选「允许局域网访问」后地址会带 8 位随机口令，同一 Wi-Fi 下的手机 / 电脑可用；
服务会执行提交上来的代码，请当成教室内部工具。要多用户与账号请用 [后端版](backend/README.md)。

**怎么加自己的题？**
刷题页 / 主页点「导入题库」选 JSON 文件（格式见 [`docs/题库模板.json`](docs/题库模板.json)），
导入时会校验参考答案能否通过用例。要给所有人生效，就改 `bank_*.py` 后跑 `python build.py` 重新打包。

---

## 开发

```powershell
python main.py                # 桌面版（纯标准库 + tkinter）
python selftest.py            # 题库自检：139 题 / 338 用例
python _test_bank.py --refs   # 题库质量守卫：结构 + 参考答案
python build.py               # 打包（自检 → 图标 → PyInstaller --onedir）
```

```powershell
cd frontend
npm install
npm run build       # 有后端用：产物挂到 /app
npm run build:static  # 静态版：base 自动推成 /<仓库>/app/
node scripts/assemble-site.mjs  # 组装 Pages 站点（介绍页在根、应用在 app/）
npm run typecheck   # tsc --noEmit
```

```powershell
cd backend
py -3.10 -m pytest -q          # 78 项接口与单元测试
py -3.10 -m uvicorn app.main:app --port 8000
```

```powershell
python docs\build_docs.py        # 需求 / 设计 / 测试
python docs\build_report.py      # 项目汇报
python docs\build_ppt.py         # 答辩 PPT
python docs\build_submission.py  # 课程学习分析 / 策略 / 视频脚本 / 提交清单
python _pack_submission.py       # 干净源码包（排除 node_modules / pylibs / dist / .git）
pwsh -File docs\make_docs.ps1    # 两遍排版 + 导出 PDF（目录页码实测回填）
```

**CI**：每次推送跑四条工作流 —— 题库与组卷自检（Python 3.8 / 3.11，含题库质量守卫）、
前端构建检查（Node 20 / 22）、后端服务测试（Python 3.10 / 3.12）、发布网页版（推 `gh-pages`）。

---

## 目录结构

```
quiz_app/
├─ main.py / ui*.py / widgets.py / theme.py   桌面版入口与界面（七个页面）
├─ judge.py / tracer.py / exam.py             判题引擎 / 单步追踪 / 组卷评分
├─ qbank.py / bank_*.py                       题库（教材三章 + 拓展 + 进阶算法）
├─ store.py / webserver.py                    进度持久化 / 本机网页服务
├─ build.py / selftest.py / _test_*.py        打包、题库自检、各类自动测试
├─ site/                                      项目介绍页（纯静态，Pages 站点根）
├─ frontend/                                  React 18 前端（Vite + TS + Tailwind 4）
│  └─ scripts/                                build.mjs / assemble-site.mjs
├─ backend/                                   FastAPI 多用户后端（含 sandbox 判题 worker）
├─ web/                                       旧版单文件网页（/legacy）
├─ docs/                                      9 份文档 + PDF + 生成脚本
├─ shots/                                     截图（桌面版、前端、介绍页预览）
├─ downloads/                                 便携版 zip
└─ .github/workflows/                         四条 CI：自检 / 前端 / 后端 / Pages
```

---

## 版本与许可

- 当前版本 **v1.2**，变更见 [CHANGELOG.md](CHANGELOG.md)（v1.2：介绍页、学习热力图、考点覆盖、题库守卫、文档升版）
- 基于 [MIT License](LICENSE) 开源，可自由使用、修改与分发（保留版权声明即可）
- 题库中「拓展练习」「进阶算法」的题干为自行改写，参考答案与测试用例为自行编写，未直接复制他人代码
- 致谢：教材《Python 程序设计实验指导与习题解答》提供第 3～5 章实验素材；
  [Python100Cases](https://github.com/RichardFu123/Python100Cases) 提供拓展题题型参考
- 想加功能或一起开发，欢迎联系：[zz12@foxmail.com](mailto:zz12@foxmail.com) · [提 Issue](https://github.com/telling890/python-quiz-system/issues)

---

<a id="english"></a>

## English

[**中文 ↑**](#top) ｜ **English**

A quiz app for the lab exercises of *Python Programming* (chapters 3–5): write code, press `F5`, and every built-in
test case is checked instantly — passing questions are recorded, failures go into the wrong-answer book.

- **139 questions / 338 test cases** across 5 chapters (control structures 35, sequences 17, strings 17, extra exercises 40, intro algorithms 30)
- **Instant judging**: per-case expected vs actual output, first mismatching line highlighted, 6-second timeout guard
- **Step-by-step tracing**: `sys.settrace` replays line numbers, local variables and accumulated output (800 steps / 5 s)
- **Learning loop**: wrong-answer book, favourites, statistics, GitHub-style activity heatmap with streak and daily goal
- **Mock exams**: question count / chapters / difficulty / time limit; strategies include weighted, **topic coverage**, random, sequential, untouched;
  graded report with per-topic distribution
- **Three delivery forms**: Tkinter desktop build (no install), pure-static web version (Pyodide runs real CPython in the browser), and a FastAPI backend with accounts

**Try it**: <https://telling890.github.io/python-quiz-system/app/> (no install) · [project page](https://telling890.github.io/python-quiz-system/)
**Download**: [portable zip](https://github.com/telling890/python-quiz-system/releases/latest/download/Python-quiz-system-portable.zip) (~9 MB, unzip and run `Python刷题系统.exe`)

```bash
python main.py                # desktop app (Python 3.8+, stdlib + tkinter only)
python selftest.py            # question bank self-test (139 questions / 338 cases)
python _test_bank.py --refs   # question bank structural checks + reference answers
python build.py               # build the onedir executable
```

Docs (Chinese, PDFs render on GitHub) live in [`docs/`](docs/README.md). Licence: [MIT](LICENSE).
