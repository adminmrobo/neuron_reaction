**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 뉴런 반응 연구실 — 뉴런은 어떻게 반응하고 배울까 (비전공자판 v2.0)

신경망의 뉴런이 곱하고 더한 숫자를 '문'(활성화 함수)에 통과시키는 이유, 문끼리 겨루는 법, 틀린 만큼 거꾸로 고치는 역전파를 **직접 돌려 보며** 배우는 해설 시리즈입니다. 주판봇 USER팀(주판봇 · 조수 하루 · 인턴1 시아 · 인턴2 모아)과 초파리와 features팀(초파리 연구원 · X1 · X2 · X3)이 라운드마다 겨루고, 박사가 심판을 봅니다. [텐서 연구실](https://github.com/adminmrobo/what_is_tensor)에서 이어집니다.

- **바로 보기 (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/
- 글 · 안상선 ((주)M-Robo 대표) · 2026-11-22 · v2.0 · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 차례
| 편 | 페이지 | 핵심 질문 | 실험 도구 | 라운드 |
|---|---|---|---|---|
| 목차 | [index.html](index.html) | — | — | — |
| 1부 | [활성화 함수](01_activation.html) | 곱하고 더한 숫자를 그대로 넘기면 안 될까? | 뉴런 계산기, 곡선 따라 그리기, 포화 관찰기, 멈춘 뉴런 살리기, 마지막 문 고르기, 문 모양 비교판 + 대결 측정기 | 6 |
| 2부 | [연구실 반응속도 대회](02_reaction_race.html) | "가장 좋은 문"은 무엇으로 재느냐에 따라 바뀔까? | 속도 측정기, 신호 전달 레인(He), 학습 경주장(Adam), 시드 재경기표, 종합 점수판 | 4 + 종합 |
| 3부 | [역전파](03_backprop.html) | 손잡이가 수백만 개인데 어느 쪽으로 돌릴지 어떻게 알까? | 손잡이 하나 맞추기, 흔들기 vs 역전파 비용, 계산 그래프, 곱셈 줄, 방법 고르기 판정기 + 예산 대결장 | 6 |
| 마지막 장 | [실전 연습장](practice/index.html) | 배운 것을 현장에 놓으면? | 배송 회사 · 쇼핑몰 · 공장 시뮬레이터, 미션 9개 | — |

예전 판(v1.1, 2026-11-12)은 [old/v1](old/v1/index.html)에 그대로 있습니다. 예전 주소 `sp1_reaction_race.html`은 새 2부로 이동합니다.

## v2.0에서 바뀐 것
- "어렵다"는 의견을 반영해 1·2부를 비전공자판 연구실 스킬(ai-lab-explainer-plain)로 처음부터 다시 썼습니다. 단계마다 "왜 이 방법을 쓰나" 상자, 조수가 대신 묻는 수식 상자(학교 수학 연결 · 숫자로 한 번 해 보기), 일상·현장 비유, 단계 대화, 확인 퀴즈, AI 판단 코너.
- 진행 방식: 주판봇 USER팀 대 초파리와 features팀의 라운드 대결, 박사 심판. 판정 전에 독자가 먼저 예측하고 점수판에 적중 수가 쌓입니다.
- 흰 배경(낮의 연구실)과 실험 도구 20개. 3부 역전파와 실전 연습장 새로 작성.
- 페르소나 감사 결과와 반영 내역: [docs/REVIEW.md](docs/REVIEW.md) · 강의자용 가이드: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 저장소 구조
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 페이지에 들어 있는 것
- 모든 그림과 계산(최소제곱 맞춤, 작은 신경망의 앞으로·거꾸로 계산, Adam 학습, 흔들어 보기 기울기)을 페이지 안에서 직접 합니다. 데이터는 시드를 고정한 설명용 모형이고, 2부 종목 ①만 읽는 사람의 기기에서 실제 시간을 잽니다.
- 파일 하나로 동작하며 외부 요청은 웹 글꼴뿐입니다. 브라우저 저장소를 쓰지 않습니다.
- 편마다 지식 색인(개념 그래프 검색)과 온톨로지·서지 꾸러미(JSON-LD·Turtle·CSV, CSL-JSON·BibTeX·RIS)를 ZIP으로 내려받을 수 있습니다.

## 표지 그림 현황
| 키 | 상태 | 비고 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **반영 완료** (2026-11-22) | Genspark 16비트 RPG 픽셀아트, 낮의 연구실 — 페이지 표지에 내장, 원본 `assets/img/src/`, 목차 썸네일 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **반영 완료** | 받은 표지의 공유 미리보기(1200×630) |
| cover_01 · cover_SP1 (v1) | 보관 | old/v1 페이지에서 사용 |

## 출처와 참고
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 외 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 외 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 외 (2013), Salimans, T. 외 (2017), Chen, T. 외 (2016), Lillicrap, T. P. 외 (2020), Hinton, G. (2022) — 전체 목록은 각 편의 꾸러미 섹션에 있습니다.
- 캐릭터 그림: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 인용
안상선 (2026). 뉴런 반응 연구실 (1부·2부·3부·실전 연습장), v2.0. https://adminmrobo.github.io/neuron_reaction/

## 라이선스
저자가 정할 예정입니다. 정하기 전에는 개인 학습 목적의 열람만 허용합니다. 캐릭터 이름·설정·그림은 저작권자 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="en"></a>

# Neuron Reaction Lab — How neurons react and learn (plain-language edition v2.0)

This is an explainer series where you learn, **by running things yourself**, why a neuron passes the numbers it multiplied and summed through a 'bend' (activation function), how bends compete, and how backpropagation corrects things backward by the amount of error. The M-Robo USER team (AbaBot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly & features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with the Doctor as referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.en.html
- By Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translations.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to a Korean page, if the browser language is supported, it moves to that language version. Opening a translated address stays as is.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `index.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View now](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Core question | Experiment tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.en.html) | — | — | — |
| Part 1 | [Activation functions](01_activation.en.html) | Can't we just pass the multiplied-and-summed number through as is? | Neuron calculator, curve tracing, saturation observer, reviving a stuck neuron, choosing the final bend, bend comparison board + showdown meter | 6 |
| Part 2 | [Lab reaction race](02_reaction_race.en.html) | Does the answer to "which bend is best" change with what you measure? | Speed meter, signal-passing lane (He), training track (Adam), re-run schedule for seeds, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.en.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs. backprop cost, computation graph, multiplication line, method-choice judge + budget showdown | 6 |
| Final chapter | [Practice ground](practice/index.en.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous edition (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now redirects to the new Part 2.

## What changed in v2.0
- Responding to the feedback that it was hard, Parts 1 and 2 were rewritten from scratch with the plain-language lab skill (ai-lab-explainer-plain). Each step has a 'why this method' box, formula boxes where the assistant asks questions in place of you (school math links · try it with numbers), everyday and field analogies, step-by-step dialogue, check quizzes, and an AI judgment corner.
- Format: round-by-round showdowns between the AbaBot USER team and the Fruit Fly & features team, with the Doctor as referee. Before each verdict, readers make their own prediction first, and hits accumulate on the scoreboard.
- A white background (the daytime lab) and 20 experiment tools. Part 3 backpropagation and the practice ground were newly written.
- Persona audit results and what was incorporated: [docs/REVIEW.md](docs/REVIEW.md) · Guide for instructors: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What's on the page
- Every figure and calculation (least-squares fitting, forward and backward passes of a small neural network, Adam training, gradients by nudging) is done directly on the page. The data is an illustrative model with fixed seeds, and only Part 2 event ① measures real time on the reader's own device.
- It works as a single file, with the only external request being web fonts. It does not use browser storage.
- Each part can be downloaded as a ZIP with a knowledge index (concept-graph search) and an ontology & bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Incorporated** (2026-11-22) | Genspark 16-bit RPG pixel art, the daytime lab — embedded in the page cover; original in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Incorporated** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn, S. (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice ground), v2.0. https://adminmrobo.github.io/neuron_reaction/index.en.html

## License
The author will decide later. Until then, only personal study viewing is permitted. The character names, settings, and illustrations may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经元反应实验室 — 神经元如何反应、如何学习（非专业版 v2.0）

通过**亲手运行**，学习神经网络中神经元把乘加得到的数字通过“门”（激活函数）的原因、门之间的竞争方式，以及根据误差反向修正的反向传播。博士担任裁判，USER团队（主计算盘宝 · 助手 Haru · 实习生1 西娅 · 实习生2 茉雅）与果蝇与 features 团队（果蝇研究员 · X1 · X2 · X3）在每一轮展开较量。本系列将在[张量实验室](https://github.com/adminmrobo/what_is_tensor)中延续。

- **直接查看（GitHub Pages）：** https://adminmrobo.github.io/neuron_reaction/index.zh.html
- 作者 · 安相善（(株)M-Robo 代表）· 2026-11-22 · v2.0 · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，如果浏览器语言是受支持的语言，会自动跳转到该语言版本。若直接以译文地址进入，则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目录
| 部 | 页面 | 核心问题 | 实验工具 | 轮次 |
|---|---|---|---|---|
| 目录 | [index.html](index.zh.html) | — | — | — |
| 第1部 | [激活函数](01_activation.zh.html) | 把乘加得到的数字直接传下去不行吗？ | 神经元计算器、曲线拟合练习、饱和观察器、复活停滞神经元、最后的门选择、门形状对比板 + 对决测量仪 | 6 |
| 第2部 | [实验室反应速度大赛](02_reaction_race.zh.html) | “最好的门”会因用什么标准衡量而改变吗？ | 速度测量仪、信号传递赛道（He）、学习赛场（Adam）、重赛赛程表、综合记分牌 | 4 + 综合 |
| 第3部 | [反向传播](03_backprop.zh.html) | 旋钮有几百万个，怎么知道该往哪边转？ | 调节一个旋钮、逐个微调 vs 反向传播的成本、计算图、乘法线、方法选择判定器 + 预算对决场 | 6 |
| 最后一章 | [实战练习场](practice/index.zh.html) | 把学到的东西放到现场会怎样？ | 配送公司 · 购物商城 · 工厂模拟器，9个任务 | — |

旧版（v1.1，2026-11-12）保留在 [old/v1](old/v1/index.html)。旧地址 `sp1_reaction_race.html` 将转到新的第2部。

## v2.0 的变化
- 根据“太难了”的反馈，第1、2部用非专业版实验室技能（ai-lab-explainer-plain）从头重写。每个步骤都有“为什么用这种方法”的框、助手代为提问的公式框（连接中学数学 · 用数字算一遍）、日常与现场的比喻、步骤对话、确认小测验、AI判断角。
- 进行方式：主计算盘宝 USER 团队对果蝇与 features 团队的轮次对决，博士担任裁判。在判定前，读者先做预测，记分牌上会累积命中次数。
- 白色背景（白天的实验室）与20个实验工具。新编写第3部反向传播与实战练习场。
- 角色审查结果与采纳记录：[docs/REVIEW.md](docs/REVIEW.md) · 讲师指南：[docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## 仓库结构
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## 页面包含的内容
- 所有图和计算（最小二乘拟合、小神经网络的正向与反向计算、Adam 学习、逐个微调的梯度）都在页面内直接完成。数据是固定种子的说明用模型；只有第2部的赛道①会测量读者设备上的实际时间。
- 单个文件即可运行，外部请求只有网页字体。不使用浏览器存储。
- 每部都可以下载知识索引（概念图谱搜索）和本体·文献包（JSON-LD·Turtle·CSV、CSL-JSON·BibTeX·RIS）的 ZIP。

## 封面图状况
| 键 | 状态 | 备注 |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **已采纳**（2026-11-22） | Genspark 16位 RPG 像素风，白天的实验室 — 内嵌于页面封面，原件在 `assets/img/src/`，目录缩略图在 `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **已采纳** | 收到的封面的分享预览（1200×630） |
| cover_01 · cover_SP1 (v1) | 保存 | 在 old/v1 页面中使用 |

## 出处与参考
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. 等 (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. 等 (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. 等 (2013), Salimans, T. 等 (2017), Chen, T. 等 (2016), Lillicrap, T. P. 等 (2020), Hinton, G. (2022) — 完整列表见各部的文献包部分。
- 角色图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## 引用
安相善 (2026). 神经元反应实验室（第1部·第2部·第3部·实战练习场），v2.0。https://adminmrobo.github.io/neuron_reaction/index.zh.html

## 许可
作者将另行确定。确定之前，仅允许个人学习用途的阅览。角色名称、设定与图像未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neuron Reaction Lab — how neurons react and learn (for non-specialists, v2.0)

A series that teaches, by **running things yourself**, why neurons in a neural network pass the numbers they multiply and add through a 'gate' (activation function), how gates compete, and how backpropagation corrects things backward by the amount of error. Team USER from Abacus Bot (Abacus Bot · assistant Haru · intern 1 Sia · intern 2 Moa) and the Fruit Fly and Features team (Fruit Fly Researcher · X1 · X2 · X3) compete round by round, with Dr. as the referee. It continues in the [Tensor Lab](https://github.com/adminmrobo/what_is_tensor).

- **View now (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ja.html
- By Ahn Sangsun (CEO, M-Robo Co., Ltd.) · 2026-11-22 · v2.0 · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, it switches to that language version. If you arrive at a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open that language directly.
- Language version files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## 目次
| Part | Page | Core question | Lab tools | Rounds |
|---|---|---|---|---|
| Table of contents | [index.html](index.ja.html) | — | — | — |
| Part 1 | [Activation Functions](01_activation.ja.html) | Why not just pass along the numbers we multiplied and added? | Neuron calculator, curve-tracing, saturation observer, reviving dead neurons, final gate choice, gate-shape comparison board + duel meter | 6 |
| Part 2 | [Lab Reaction Speed Race](02_reaction_race.ja.html) | Does the 'best gate' change depending on what you measure it by? | Speed meter, signal transmission lane (He), learning track (Adam), seed rematch chart, overall scoreboard | 4 + overall |
| Part 3 | [Backpropagation](03_backprop.ja.html) | With millions of knobs, how do we know which way to turn them? | Tuning a single knob, nudging vs backprop cost, computation graph, multiplication lines, method-choice judge + budget duel arena | 6 |
| Final chapter | [Practice Arena](practice/index.ja.html) | What if you put what you learned into the field? | Delivery company · online shop · factory simulators, 9 missions | — |

The previous version (v1.1, 2026-11-12) remains at [old/v1](old/v1/index.html). The old address `sp1_reaction_race.html` now goes to the new Part 2.

## What changed in v2.0
- In response to the feedback that it was 'hard,' Parts 1 and 2 were rewritten from scratch using the non-specialist lab skill (ai-lab-explainer-plain). Each step has a 'why this method?' box, math boxes where the assistant asks questions for you (school-math links · try it once with numbers), everyday and field analogies, step dialogues, check quizzes, and an AI judgment corner.
- How it runs: a round-by-round match between team Abacus Bot USER and the Fruit Fly and Features team, with Dr. as referee. Before each verdict, readers predict first, and hits accumulate on the scoreboard.
- White background (a daytime lab) and 20 lab tools. Part 3 backpropagation and the Practice Arena newly written.
- Persona review results and what was adopted: [docs/REVIEW.md](docs/REVIEW.md) · Instructor guide: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repository structure
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## What the page contains
- Every figure and computation (least-squares fitting, forward and backward computation of a small neural network, Adam training, slope via nudging) is done directly on the page. The data are seed-fixed illustrative models; only Part 2 Event ① measures real time on the reader's device.
- It works as a single file, and its only external request is the web font. It does not use browser storage.
- Each part offers a knowledge index (concept-graph search) and an ontology and bibliography package (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) as a ZIP download.

## Cover image status
| Key | Status | Notes |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Adopted** (2026-11-22) | Genspark 16-bit RPG pixel art, daytime lab — built into the page cover; source in `assets/img/src/`, contents thumbnail in `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Adopted** | Share preview (1200×630) of the received cover |
| cover_01 · cover_SP1 (v1) | Archived | Used on the old/v1 pages |

## Sources and references
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. et al. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. et al. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. et al. (2013), Salimans, T. et al. (2017), Chen, T. et al. (2016), Lillicrap, T. P. et al. (2020), Hinton, G. (2022) — the full list is in each part's package section.
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Citation
Ahn Sangsun (2026). Neuron Reaction Lab (Parts 1, 2, 3, and Practice Arena), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ja.html

## License
The author will decide. Until then, only personal learning viewing is permitted. Character names, settings, and art may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron reaksiyasi laboratoriyasi — neyron qanday reaksiya beradi va oʻrganadi (noturgʻunlar uchun v2.0)

Neyronning koʻpaytirib-qoʻshgan sonini nega "eshik" (faollashtirish funksiyasi) orqali oʻtkazishini, eshiklar oʻzaro qanday bellashishini va xatoni qanchaga teskari tuzatuvchi teskari tarqalishni **oʻzingiz ishga tushirib** oʻrganadigan sharh seriyasi. Botning USER jamoasi (Doktor · yordamchi Haru · stajyor1 Sia · stajyor2 Moa) va meva pashshasi jamoasi (meva pashshasi tadqiqotchisi · X1 · X2 · X3) har raundda bellashadi, Doktor hakam. Davomi: [Tensor laboratoriyasi](https://github.com/adminmrobo/what_is_tensor).

- **Toʻgʻridan koʻrish (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-22 · v2.0 · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreys asl nusxasi va 6 ta tarjima tilida mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Toʻgʻridan koʻrish](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija
| Qism | Sahifa | Asosiy savol | Tajriba asboblari | Raundlar |
|---|---|---|---|---|
| Mundarija | [index.html](index.uz.html) | — | — | — |
| 1-qism | [Faollashtirish funksiyalari](01_activation.uz.html) | Koʻpaytirib-qoʻshilgan sonni shunday oʻtkazsak boʻlmaydimi? | Neyron hisoblagichi, egri chiziqni chizish, toʻyinish kuzatuvchisi, oʻchgan neyronni tiriltirish, oxirgi eshikni tanlash, eshik shakllari solishtirgichi + bellashuv oʻlchagichi | 6 |
| 2-qism | [Laboratoriya reaksiya tezligi musobaqasi](02_reaction_race.uz.html) | "Eng yaxshi eshik" qanday oʻlchashga qarab oʻzgaradimi? | Tezlik oʻlchagich, signal uzatish yoʻlagi (He), oʻqitish yoʻlagi (Adam), qayta poyga jadvali, umumiy hisob taxtasi | 4 + umumiy |
| 3-qism | [Teskari tarqalish](03_backprop.uz.html) | Tugmalar million boʻlsa, qaysi tomonga burashni qanday bilamiz? | Bitta tugmani sozlash, silkitish va teskari tarqalish xarajati, hisoblash grafigi, koʻpaytirish qatori, usul tanlash hakami + byudjet bellashuv maydoni | 6 |
| Oxirgi bob | [Amaliyot maydoni](practice/index.uz.html) | Oʻrgangan narsani real joyga qoʻllasak? | Yetkazib berish · doʻkon · zavod simulyatori, 9 ta topshiriq | — |

Eski versiya (v1.1, 2026-11-12) [old/v1](old/v1/index.html) da oʻz holicha turibdi. Eski `sp1_reaction_race.html` manzili yangi 2-qismga oʻtadi.

## v2.0 da nimalar oʻzgardi
- "Qiyin" degan fikrga javoban 1- va 2-qismlar noturgʻunlar uchun laboratoriya koʻnikmasi (ai-lab-explainer-plain) asosida boshidan qayta yozildi. Har bosqichda "nega bu usul" qutisi, yordamchi oʻrniga soʻraydigan formula qutisi (maktab matematikasi bilan bogʻlanish · raqamlarda bir marta hisoblash), kundalik va ish joyi oʻxshatishlari, bosqichli suhbatlar, bilimni tekshirish testlari, sun'iy intellekt haqida mulohaza boʻlimi.
- Jarayon: botning USER jamoasi va meva pashshasi jamoasi oʻrtasida raundli bellashuv, Doktor hakam. Hukmdan oldin oʻquvchi oʻzi bashorat qiladi va hisob taxtasida toʻgʻri javoblar yigʻiladi.
- Oq fon (kunduzgi laboratoriya) va 20 ta tajriba asbobi. 3-qism teskari tarqalish va amaliyot maydoni yangidan yozildi.
- Persona auditi natijalari va tuzatishlar: [docs/REVIEW.md](docs/REVIEW.md) · Oʻqituvchi uchun qoʻllanma: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Repozitoriy tuzilishi
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Sahifada nimalar bor
- Barcha rasmlar va hisoblar (eng kichik kvadratlar bilan moslash, kichik neyron tarmoqning oldinga va orqaga hisobi, Adam bilan oʻqitish, silkitish orqali gradiyent) sahifaning oʻzida bajariladi. Maʼlumotlar tasodifiy urugʻi belgilangan tushuntirish modelidir, faqat 2-qism poygasi 1 ni oʻquvchining qurilmasida haqiqiy vaqtda oʻlchanadi.
- Bitta fayl bilan ishlaydi, tashqi soʻrov faqat veb shriftlar uchun. Brauzer xotirasidan foydalanilmaydi.
- Har bir qismda bilimlar indeksi (tushunchalar grafigi boʻyicha qidiruv) va ontologiya-bibliografiya toʻplami (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS) ZIP holida yuklab olinadi.

## Muqova rasmlari holati
| Kalit | Holat | Izoh |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** (2026-11-22) | Genspark 16-bit RPG piksel-art, kunduzgi laboratoriya — sahifa muqovasiga joylangan, asl nusxa `assets/img/src/`, mundarija miniatyurasi `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Qoʻllangan** | Olingan muqovaning ijtimoiy tarmoq oldindan koʻrinishi (1200×630) |
| cover_01 · cover_SP1 (v1) | Saqlangan | old/v1 sahifalarida ishlatiladi |

## Manbalar
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. va boshq. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. va boshq. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. va boshq. (2013), Salimans, T. va boshq. (2017), Chen, T. va boshq. (2016), Lillicrap, T. P. va boshq. (2020), Hinton, G. (2022) — toʻliq roʻyxat har bir qismning toʻplam boʻlimida.
- Personaj rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Iqtibos
Ahn Sangsun (2026). Neyron reaksiyasi laboratoriyasi (1, 2, 3-qismlar va amaliyot maydoni), v2.0. https://adminmrobo.github.io/neuron_reaction/index.uz.html

## Litsenziya
Muallif keyinroq belgilaydi. Belgilangunga qadar faqat shaxsiy oʻquv maqsadida koʻrishga ruxsat. Personaj nomlari, sozlamalari va rasmlarini mualliflik huquqi egasining ruxsatisiz ishlatib boʻlmaydi.

---

<a id="ru"></a>

# Лаборатория реакции нейрона — как нейрон реагирует и учится (версия для непрофессионалов v2.0)

Серия объяснений о том, зачем нейрон пропускает сумму произведений и сложений через «дверь» (функцию активации), как двери соревнуются и как обратное распространение исправляет ошибку, пропорционально её величине. Всё вы проверяете **сами, запуская модели**. Команда Доктора Судьи (Doctor Judge): АбаБот — команда USER (АбаБот, ассистент Хару, стажёр 1 Сия, стажёр 2 Моа) и команда «Дрозофила и features» (исследователь-дрозофила, X1, X2, X3) соревнуются в каждом раунде, а Доктор судит. Продолжение — в [Лаборатории тензоров](https://github.com/adminmrobo/what_is_tensor).

- **Открыть сразу (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.ru.html
- Автор · Ahn Sangsun (генеральный директор M-Robo) · 2026-11-22 · v2.0 · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адрес переводной версии открывается как есть.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Языковые файлы называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Содержание
| Часть | Страница | Ключевой вопрос | Лабораторные инструменты | Раунды |
|---|---|---|---|---|
| Оглавление | [index.html](index.ru.html) | — | — | — |
| Часть 1 | [Функции активации](01_activation.ru.html) | Можно ли просто передать сумму произведений дальше без изменений? | Калькулятор нейрона, повторение кривой, наблюдатель насыщения, оживление мёртвого нейрона, выбор последней двери, сравнительная доска форм дверей + измеритель поединка | 6 |
| Часть 2 | [Гонка реакций в лаборатории](02_reaction_race.ru.html) | Зависит ли «лучшая дверь» от того, каким мерилом её мерить? | Измеритель скорости, дорожка передачи сигнала (He), трасса обучения (Adam), таблица переигровки seed, сводная таблица очков | 4 + итог |
| Часть 3 | [Обратное распространение](03_backprop.ru.html) | Рычагов миллионы — откуда знать, в какую сторону их крутить? | Подкрутка одного рычага, стоимость подкрутки против обратного распространения, граф вычислений, строка умножения, определитель метода + зал поединка по бюджету | 6 |
| Последняя глава | [Практикум](practice/index.ru.html) | Что будет, если выученное применить на практике? | Симуляторы службы доставки, магазина и завода, 9 миссий | — |

Прежняя версия (v1.1, 2026-11-12) осталась без изменений в [old/v1](old/v1/index.html). Старый адрес `sp1_reaction_race.html` перенаправляет на новую часть 2.

## Что изменилось в v2.0
- С учётом отзывов «сложно» части 1 и 2 переписаны с нуля по навыку для непрофессионалов (ai-lab-explainer-plain). На каждом шаге: блок «зачем этот метод», блоки с формулами, которые объясняет ассистент (связь со школьной математикой · попробуйте с числами), бытовые и производственные аналогии, пошаговые диалоги, проверочные вопросы, раздел про решения ИИ.
- Формат: раунды команды АбаБота (USER) против команды «Дрозофила и features», судья — Доктор. Перед вердиктом читатель сначала делает свой прогноз, и в таблице очков накапливаются попадания.
- Белый фон (дневная лаборатория) и 20 лабораторных инструментов. Часть 3 об обратном распространении и практикум написаны заново.
- Результаты аудита персонажей и внесённые изменения: [docs/REVIEW.md](docs/REVIEW.md) · Руководство для преподавателя: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Структура репозитория
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Что есть на странице
- Все графики и вычисления (подгонка МНК, прямой и обратный проход маленькой нейросети, обучение Adam, градиент через подкрутку) выполняются прямо на странице. Данные — учебные модели с фиксированным seed; только первый пункт гонки части 2 измеряет реальное время на устройстве читателя.
- Работает из одного файла, внешние запросы — только веб-шрифты. Браузерное хранилище не используется.
- В каждой части можно скачать ZIP с индексом знаний (поиск по графу понятий) и пакетом онтологии и библиографии (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Статус обложечных иллюстраций
| Ключ | Статус | Примечание |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Учтено** (2026-11-22) | Пиксель-арт в стиле 16-бит RPG от Genspark, дневная лаборатория — встроен в обложку страницы, оригинал `assets/img/src/`, миниатюры в оглавлении `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Внедрено** | Превью для соцсетей (1200×630) для полученной обложки |
| cover_01 · cover_SP1 (v1) | Архив | Используется на страницах old/v1 |

## Источники и литература
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. и др. (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. и др. (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. и др. (2013), Salimans, T. и др. (2017), Chen, T. и др. (2016), Lillicrap, T. P. и др. (2020), Hinton, G. (2022) — полный список в разделе пакета каждой части.
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Цитирование
Ан, С. (2026). Лаборатория реакции нейрона (части 1, 2, 3 и практикум), v2.0. https://adminmrobo.github.io/neuron_reaction/index.ru.html

## Лицензия
Будет определена автором. До этого разрешается только просмотр для личного обучения. Имена персонажей, сеттинг и изображения нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Phòng thí nghiệm Phản ứng Nơ-ron — Nơ-ron phản ứng và học như thế nào (bản cho người không chuyên v2.0)

Loạt giải thích học bằng cách **tự chạy thử**: vì sao nơ-ron mạng nơ-ron đưa tổng nhân-cộng qua một "cửa" (hàm kích hoạt), các cửa thi đấu với nhau như thế nào, và lan truyền ngược sửa ngược lại theo mức sai. Nhóm USER của Abacus Bot (Abacus Bot · trợ lý Haru · thực tập sinh 1 Sia · thực tập sinh 2 Moa) và nhóm Ruồi giấm & features (Nhà nghiên cứu Ruồi giấm · X1 · X2 · X3) thi đấu từng vòng, còn Tiến sĩ làm trọng tài. Tiếp nối tại [Phòng thí nghiệm Tensor](https://github.com/adminmrobo/what_is_tensor).

- **Xem trực tiếp (GitHub Pages):** https://adminmrobo.github.io/neuron_reaction/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · 22-11-2026 · v2.0 · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngôn­ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem |
|---|---|---|
| 한국어 | `index.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.html) |
| English | `index.en.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.en.html) |
| 中文 | `index.zh.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.uz.html) |
| Русский | `index.ru.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem](https://adminmrobo.github.io/neuron_reaction/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục
| Phần | Trang | Câu hỏi chính | Công cụ thí nghiệm | Vòng |
|---|---|---|---|---|
| Mục lục | [index.html](index.vi.html) | — | — | — |
| Phần 1 | [Hàm kích hoạt](01_activation.vi.html) | Có thể truyền thẳng tổng nhân-cộng đi không? | Máy tính nơ-ron, vẽ theo đường cong, máy quan sát bão hòa, cứu nơ-ron đã chết, chọn cửa cuối, bảng so sánh hình dạng cửa + máy đo đối đầu | 6 |
| Phần 2 | [Cuộc đua phản ứng của phòng thí nghiệm](02_reaction_race.vi.html) | "Cửa tốt nhất" có thay đổi tùy theo thước đo không? | Máy đo tốc độ, làn truyền tín hiệu (He), đường đua học (Adam), lịch đua lại theo hạt giống, bảng điểm tổng hợp | 4 + tổng hợp |
| Phần 3 | [Lan truyền ngược](03_backprop.vi.html) | Có hàng triệu núm vặn, làm sao biết nên vặn về phía nào? | Chỉnh một núm, chi phí lần lượt xê dịch so với lan truyền ngược, đồ thị tính toán, dòng nhân, máy phán định chọn phương pháp + sân đấu ngân sách | 6 |
| Chương cuối | [Phòng luyện tập thực chiến](practice/index.vi.html) | Đặt những điều đã học vào hiện trường thì sao? | Mô phỏng công ty giao hàng · cửa hàng trực tuyến · nhà máy, 9 nhiệm vụ | — |

Bản cũ (v1.1, 12-11-2026) vẫn còn tại [old/v1](old/v1/index.html). Địa chỉ cũ `sp1_reaction_race.html` chuyển sang Phần 2 mới.

## Thay đổi ở v2.0
- Phản hồi "khó quá" đã được phản ánh: Phần 1 và 2 được viết lại từ đầu theo kỹ năng giải thích cho người không chuyên (ai-lab-explainer-plain). Mỗi bước có hộp "vì sao dùng phương pháp này", hộp công thức mà trợ lý hỏi thay (liên hệ toán học phổ thông · thử bằng số), ví von đời sống và hiện trường, hội thoại từng bước, quiz kiểm tra và góc đánh giá của AI.
- Cách chơi: thi đấu theo vòng giữa nhóm USER của Abacus Bot và nhóm Ruồi giấm & features, Tiến sĩ làm trọng tài. Trước khi có phán định, người đọc tự dự đoán và số lần trúng được cộng dồn trên bảng điểm.
- Nền trắng (phòng thí nghiệm ban ngày) và 20 công cụ thí nghiệm. Viết mới Phần 3 lan truyền ngược và phòng luyện tập thực chiến.
- Kết quả đánh giá theo persona và nội dung đã phản ánh: [docs/REVIEW.md](docs/REVIEW.md) · Hướng dẫn cho người giảng: [docs/TEACHING_GUIDE.md](docs/TEACHING_GUIDE.md)

## Cấu trúc kho lưu trữ
```
index.html                    시리즈 목차
01_activation.html            1부 활성화 함수
02_reaction_race.html         2부 연구실 반응속도 대회
03_backprop.html              3부 역전파
practice/index.html           마지막 장 실전 연습장 (#delivery #shop #factory)
sp1_reaction_race.html        예전 2부 주소 → 새 2부로 이동
kg/{편}/                       지식 색인 원본(kg.json·refs.json·meta.json)과 점검 보고서
assets/img/                   표지 cover_v2_*.webp, 공유 미리보기 og_v2_*.jpg, 원본 src/, 썸네일 thumb/, 예전 표지
docs/                         감사 보고서, 강의자용 가이드, 그림 명세·프롬프트(IMG_v2_prompts.md)
old/v1/                       예전 판 페이지·지시문·데이터
_build/                       페이지 원본(src/)과 빌드 스크립트 (공통 엔진 lab.js·lab.css)
cover_manifest.json           표지·그림 목록 (ahnboat lab 표지 현황판이 읽음)
```

## Những gì có trong trang
- Mọi hình vẽ và phép tính (khớp bình phương tối thiểu, lan truyền xuôi-ngược của mạng nơ-ron nhỏ, học Adam, độ dốc bằng xê dịch thử) được thực hiện ngay trong trang. Dữ liệu là mô hình minh họa với hạt giống cố định; chỉ hạng mục ① của Phần 2 đo thời gian thật trên máy người đọc.
- Chạy bằng một tệp duy nhất, ngoài phông chữ web không có yêu cầu bên ngoài nào. Không sử dụng bộ nhớ lưu trữ của trình duyệt.
- Mỗi phần có thể tải về ZIP gồm chỉ mục tri thức (tìm kiếm đồ thị khái niệm) và gói bản thể học · thư mục (JSON-LD · Turtle · CSV, CSL-JSON · BibTeX · RIS).

## Tình trạng hình bìa
| Khóa | Trạng thái | Ghi chú |
|---|---|---|
| cover_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** (22-11-2026) | Pixel art RPG 16-bit do Genspark tạo, phòng thí nghiệm ban ngày — nhúng vào bìa trang, bản gốc `assets/img/src/`, ảnh thu nhỏ mục lục `assets/img/thumb/` |
| og_v2_index · 01 · 02 · 03 · practice | **Đã phản ánh** | Ảnh xem trước khi chia sẻ (1200×630) của bìa đã nhận |
| cover_01 · cover_SP1 (v1) | Lưu trữ | Dùng trong trang old/v1 |

## Nguồn và tài liệu tham khảo
- Goodfellow, I., Bengio, Y., Courville, A. (2016). *Deep Learning*. MIT Press.
- Rumelhart, D. E., Hinton, G. E., Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature*.
- Glorot, X., Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. *AISTATS*.
- Nair, V., Hinton, G. E. (2010). Rectified linear units improve restricted Boltzmann machines. *ICML*.
- He, K. và cộng sự (2015). Delving Deep into Rectifiers. *ICCV*. · He, K. và cộng sự (2016). Deep Residual Learning for Image Recognition. *CVPR*.
- Kingma, D. P., Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*.
- Hendrycks, D., Gimpel, K. (2016). Gaussian Error Linear Units (GELUs). arXiv:1606.08415.
- Pascanu, R. và cộng sự (2013), Salimans, T. và cộng sự (2017), Chen, T. và cộng sự (2016), Lillicrap, T. P. và cộng sự (2020), Hinton, G. (2022) — danh sách đầy đủ nằm trong mục gói của từng phần.
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

## Trích dẫn
Ahn Sangsun (2026). Phòng thí nghiệm Phản ứng Nơ-ron (Phần 1·2·3·Phòng luyện tập thực chiến), v2.0. https://adminmrobo.github.io/neuron_reaction/index.vi.html

## Giấy phép
Tác giả sẽ quyết định sau. Cho đến khi quyết định, chỉ cho phép đọc để học cá nhân. Tên, thiết lập và hình ảnh nhân vật không được sử dụng khi chưa có sự cho phép của chủ bản quyền.
