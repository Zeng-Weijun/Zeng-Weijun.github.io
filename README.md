# Zeng-Weijun.github.io

个人主页：<https://zeng-weijun.github.io/>（GitHub Pages，2026-11-28 上线）。

手写静态页：没有构建步骤，也没有依赖，仓库里的文件就是线上的文件。

```
index.html            中文版，默认首页
en.html               英文版（右上角 中文 | EN 两格开关，当前语言那格是实心的）
style.css             全部样式（亮色/暗色、手机适配、中文排版）
favicon.svg           浏览器标签页图标
assets/portrait.jpg   头像（640×640 正方形，不含照片元数据）
assets/cv.pdf         简历（**在 .gitignore 里，没有上传**，见下）
assets/papers/        论文配图（还没有；加图时新建这个目录）
fonts/                自托管字体（只含拉丁字符）
.nojekyll             关闭 Jekyll，文件原样发布
```

## 本地预览

```bash
cd ~/Zeng-Weijun.github.io && python3 -m http.server 8000 --bind 127.0.0.1
# 打开 http://localhost:8000/ ；改了 CSS 没生效就 Cmd+Shift+R 强制刷新
```

直接双击打开 `index.html` 也行，字体、切换按钮和 star 数刷新都正常。

## 页面结构（v3，2026-11-28）

版式参照了几个常见的学术主页：Jon Barron 的论文卡片和重点论文高亮、AcadHomepage 的左侧个人信息栏、Xingyao Wang 的按钮式链接和 star 数。

- 顶栏：名字、分区导航（滚动时高亮当前分区）、中英切换、亮/暗色切换。
- 中英是两个真实页面，不是一页里中英并排：各有自己的网址可以单独发给别人，`<html lang>` 和 `hreflang` 也才对得上。切换按钮是一个两格开关（`.lang-switch` 里两个 `.lang`），当前语言那格带 `aria-current="page"`，样式上填成实心。两个页面里这两格的顺序要保持一致（中文在左、EN 在右），否则切换时按钮会跳位。
- 左栏（手机上移到顶部）：头像、姓名、身份、研究方向标签、邮箱 / GitHub / 简历 / Google Scholar。
- 右栏从上到下：关于我 → 动态 → 教育经历 → 实习经历 → 荣誉奖项 → 开源项目（最下面）。
- **页面上没有论文栏**（2026-11-28 你最终决定不放）。样式（`.paper` / `.thumb` / `.badge`）还留在 `style.css` 里，要加回来见下文《怎么加内容》，三篇的完整信息见《内容来源和核实》。

「关于我」是 2026-11-28 你自己写的两段，**页面上一字未改**，英文版照它翻译。其余沿用 2026-11-14 的约定：不写实习经历；Coding Agent 项目不放；项目只放带 star 数的公开项目，角色写「主要负责人」。

上一版（v2，单栏极简版）备份在 `~/Zeng-Weijun.github.io-v2-backup/`。

## 待补

页面上黄色高亮的是占位，`grep -n 'class="todo"' index.html en.html` 能列出全部位置；全部替换完，页面顶部的「草稿」提示会自动消失。

- [ ] **GitHub 资料页的 Website 字段**（github.com/settings/profile）。仓库 About 里的链接 2026-12-05 已经用 API 设好了，但个人资料页那个要 `user` 权限：先 `gh auth refresh -h github.com -s user`，之后 `gh api -X PATCH /user -f blog='https://zeng-weijun.github.io/'`。同一个接口还能一起填 `name`、`location`、`twitter_username`（现在全是空的）。
- [ ] **Google Scholar 链接**（左栏）。档案要你本人登录 Google 账号创建，谷歌不会因为论文被录用就自动生成。建好后更新方式选「发邮件让我审核」，不要选自动更新——同名的人太多。
- [ ] **ORCID**（比谷歌学术更值得先办：不用翻墙、不会被同名污染）。注册后链接也加到左栏，并写进 `<head>` 里 JSON-LD 的 `sameAs`。
- [ ] **简历**：原版 `assets/cv.pdf` 含手机号 15527886718（微信同号）和 163 邮箱，2026-11-28 上线时决定不传，已写进 `.gitignore`。做好不含手机号的公开版后，删掉 `.gitignore` 里那一行，再把左栏的简历链接加回去：
  `<li><a href="assets/cv.pdf"><svg class="i" aria-hidden="true"><use href="#i-file"/></svg>简历</a></li>`（英文页写 CV）。
- [ ] 论文配图（可选，没有图时显示带论文简称的占位块，手机上自动隐藏）
- [ ] 可选：`assets/cv.pdf` 现在是原版简历，里面有手机号。上线前要换成公开版的话，直接覆盖这个文件
- [ ] 可选：做一张 1200×630 的链接预览图 `assets/og.png`，再加上 `og:image`

## 怎么加内容

两个页面结构完全一样，改内容时 `index.html` 和 `en.html` 要一起改。

- **动态**：复制 `#news` 里的一个 `<li>`，最新的放最上面。
- **论文**：页面上现在没有这一栏。要加回来，在 `#news` 之后、`#education` 之前插一段 `<section id="publications">`，里面放 `<ol class="papers">` + 每篇一个 `<li class="paper">`，再把 `<a href="#publications">论文</a>` 加进顶栏导航。
  - 你的名字用 `<span class="me">` 包起来会加粗；共同一作在名字后面加 `*`（三篇里只有 MinerU2.5-Pro 有）。
  - `.venue-line` 写会议和年份；Spotlight / Oral 之类写成 `<span class="badge">Spotlight</span>`，同时给 `<li>` 加上 `is-highlight`，整张卡片会浅色高亮。
  - 配图：放到 `assets/papers/`（建议 16:10、宽 800px 左右），在 `.thumb` 里加一行 `<img src="assets/papers/xxx.png" alt="">`，图会盖住占位块；`.thumb-venue` 是左上角的会议角标。
  - 按钮：`<a class="btn" href="…">arXiv</a>`，用不到的直接删。BibTeX 放在 `<details class="bibtex">` 里。
- **开源项目**：复制 `#projects` 里的一个 `<li class="repo">`，改仓库名、链接、角色和一句话简介。
- **GitHub star 数**：`<span class="stars" data-repo="owner/name">` 里写的是兜底值；页面打开时会调用 GitHub API 换成最新值，失败就保持兜底值。论文的「代码」按钮也可以这样带 star 数。
- **教育、荣誉**：复制一个 `<li>`。左边 `.when` 写时间，第二行小字用 `<span class="sub">`。
- **头像**：裁成正方形（640×640 就够），直接覆盖 `assets/portrait.jpg`。手机拍的原图先去掉 EXIF，里面可能带 GPS 位置。
- **图标**：页面开头的 `<symbol>` 里有邮箱、GitHub、简历、Scholar、星标、仓库六个，用 `<svg class="i"><use href="#i-mail"/></svg>` 引用。

中文页的两条排版约定：
- 数字和单位之间用 `&nbsp;`，比如 `3&nbsp;倍`，这样数字和单位不会被拆到两行。
- 带连字符的名字用 `<span class="nw">` 包起来，比如 `<span class="nw">MinerU2.5-Pro</span>`、`<span class="nw">EC-Final</span>`，避免在连字符处换行。

## 内容来源和核实

- MinerU2.5-Pro：会议版标题、作者顺序和 Spotlight 来自 NeurIPS 2026 官方录用数据。arXiv 2604.04771 首页上前 12 位作者标了同等贡献，其中包括你（第 9 位）。BibTeX 用的是 arXiv 版的元数据。
- 论文一共三篇，2026-11-28 全部用 arXiv API 核过作者顺序和录用状态：
  - **MinerU2.5-Pro**（arXiv 2604.04771 v2）43 位作者，你第 9 位，前 12 位标同等贡献；NeurIPS 2026 **Spotlight**（OpenReview JfJ4tqahba）。
  - **SEEK-VAU**（arXiv 2611.04554）5 位作者，你第 2 位，无同等贡献；arXiv 注释写明 "Accepted at NeurIPS 2026 (main conference track)"（OpenReview UzdlnV0B2v）。
  - **MinerU-Diffusion**（arXiv 2603.22458）6 位作者，你第 4 位；**ECCV 2026**——这条是你 2026-11-28 口头告诉我的，arXiv 上仍是 v1、没有录用注释，公开渠道也搜不到，所以页面上的 ECCV 2026 目前只有你本人作数据来源。建议去 arXiv 更新 comments 字段写上 "Accepted at ECCV 2026"，谷歌学术和 Semantic Scholar 会据此自动认领会议。这篇是 11-28 用 arXiv API 查作者顺序时才发现的，之前每一版主页都漏了。
  - 动态里 11-28 一度改成只说 MinerU2.5-Pro 的 Spotlight（当时论文栏撤掉了），现在论文栏回来了，这句没再动。
- 本科那行原来写了「排名前 5%」，2026-11-28 按你的要求去掉了。
- 实习经历：上海人工智能实验室，2025.12 – 至今，职位写的是「实习生」。2026-11-14 你说过不写实习，11-28 改成要写。
- 开源项目两张卡片：MinerU（2026-11-28 有 84,451 个 star）和 OmniDocBench v1.6（2,198 个 star），语言都是 Python。
- 角色：OmniDocBench 写「主要负责人」，是 2026-11-14 你定的。MinerU 写的是「MinerU2.5-Pro 共同一作」——因为 GitHub 上 `opendatalab/MinerU` 没有你的提交（OmniDocBench 有 2 条），写「主要负责人」对不上公开记录；共同一作则有 arXiv 2604.04771 为据。你在 MinerU 上具体负责哪块，告诉我再改。
- 「关于我」用你自己写的那两段，**只讲主旨，不写项目名，也不写实现细节**。内容对应 Repo2Env（环境构建）和 LOOM（通用数据管线），但页面上不出现这两个名字。论文摘要里蓝色 `\slot` 的数字（约 1000 个环境、约 1000 道题、提升约 5 个点）都是预估，不要写上主页。

## 字体

正文用 Inter Tight，名字用 Space Grotesk，标签用 JetBrains Mono，都是 SIL OFL 授权。字体文件取自 <https://empiriaai.github.io/>。

字体文件放在仓库里，没有链接 Google Fonts，因为 `fonts.googleapis.com` 在大陆加载不了。字体只含拉丁字符，中文用系统字体（苹方、微软雅黑等）。

## 发布

已经上线了，改完直接推就行，一两分钟后生效：

```bash
cd ~/Zeng-Weijun.github.io
git add -A && git commit -m "..." && git push
```

提交邮箱已经配成 `199615918+Zeng-Weijun@users.noreply.github.com`（仓库级 `git config`）。别改成别的，否则提交会记到同名的陌生人账号上。

Pages 配置：分支 `main`，目录 `/ (root)`，强制 HTTPS。
