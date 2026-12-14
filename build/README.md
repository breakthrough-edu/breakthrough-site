# build/ 怎么用

`index.html`、`log/` 与 `roundtable/` 底下的每一张 `index.html`、`upcoming.json` 都是生成物, 不手改。改这里的东西, 然后从站根 (有 `index.html` 的那层) 跑:

```
python3 build/build.py
```

脚本读 `build/index.tpl.html`, 填进 `build.py` 顶部各张表、`events.json` 与 `records.json` 的内容, 写出首页和每一张子页。同一份输入跑几次, 出来的页面一个字节都不变。模板就是首页; 子页留着它的外壳 (head、CSS、顶上那条胶带、页头、页脚), 把中间 (`<!--@home-->` 两个记号之间) 换成自己的内容, 首页的动画脚本 (`<!--@homejs-->` 之间) 不带过去。需要 Python 3 和 Pillow (`pip install pillow`); Pillow 只用来读照片尺寸和 (需要时) 压照片。

## 改字

文案分两处住, 看你要改的是哪一段:

- **`build.py` 顶部的表**
  - `ROWS`: 第三节的行 (Breakthrough Live, 2nd Brain Intensive, Build Day, Circle, Brand Strategy Breakthrough, Brand Launch Off Challenge, Roundtable) 的段落 `para`、记录行 `rec`、按钮 `action` (`('link', url)` 出「了解更多」, `('soon',)` 出 Coming soon 印章), 以及每行三张照片 `pics` (档名、宽高比、alt 中文描述)。行的顺序就是表的顺序。带 `hidden=True` 的行留在表里但不上页 (2026-09-06 起 Circle / Challenge 这样藏着, Roundtable 2026-10-06 放回来当最后一行; 要放一行出来: 拿掉 flag, 补 `pics`, 页脚 `index.tpl.html` 加回那行的锚点, 跑 build)。
  - `SHEET_COPY` / `PRODUCT`: 第二节每张卡的印章字样、那一句话、go 链接 (字样与 href), 以及每种活动印哪个 lockup。卡上的字只住这里 (2026-09-24 起从模板搬来), 因为同一张表也印 `upcoming.json` (见下面「给 Portal 的 feed」)。Live 用 `live` 那句; 只有「同一个月里的第二场、而且在週六或週日」才用 `live-weekend` 那句 (它开头就写「同一个月的第二场」, JW 2026-12-13)。
  - `ENTRIES`: 顶上那条 build log 胶带的条目, `x` 是做过的, `o` 是排定的, `now` 是游标。⚠️ 2026-09-06 起不手打: 它从 `events.json` 生 (下面「改日期」)。
- **`build.py` 的 `VENUE` / `AT_KALOZ`**: 第三节 Live、2BI、Build Day 三行「下一场」前面印的地点。Kaloz EDU 装修, 从 2BI Cohort 03 (10 月) 起的活动都在 Wisma Peter's (JW 2026-10-20); 哪一场还在 Kaloz 办, 就写它的 id 进 `AT_KALOZ` (现在是空的), 不写日期, 那场过了就自己换掉。搬回 Kaloz 时手动改回。BSBB 那行、页脚地址、`records.json` 的 `where` 讲的是公司或办过的场, 不跟着搬。
- **`index.tpl.html`**: 页脚 (地址、链接); `<head>` 里的 title / description / og。CSS 和动画脚本也在这里, 但那是设计层, 不是改字。第二节的卡整张由 `build.py` 生 (模板里只剩 `{{SHEETS}}`), 卡上的日期与届次也不在这里 (见「改日期」)。

## Build log 那几页 (2026-10-06 起)

首页第 03 段「What's already been built.」、`/log/`、`/log/<key>/` 各张记录页、`/log/live/` 与 `/log/build-day/` 两张合起来的照片页、`/roundtable/`, 内容全部住 **`build/records.json`** (档头的 `_readme` 有逐项说明), 长相是模板 CSS 最后那一大段 (`x-` 开头的 class)。

- **加一场记录** (2BI 新的一届、一场不会每个月重来的活动): 在 `records` 加一笔 (`key` 就是它在 `/log/` 底下的夹名, 起讫日期, 届次, `copy` 指 `copy` 段里哪一份文案; 2BI 各届共用 `2bi` 那份), 照片放进 `assets/rec/`, 档名 `<key>-lead.jpg` (主图, 长边 1600px) 与 `<key>-01.jpg` 起 (长边 960px, JPEG 品质 78), 把每张的档名与像素宽高写进 `photos`。跑 build, 它的页、`/log/` 上的那一条、同一条产品线前后届的链接都自己出来。首页第 03 段那张 2BI 卡印的是 `home.latest_line` 那条线上最新的一笔, 所以新的一届会自己换上去; 横跨全宽的那张大卡是 `home.featured` 手动指定的, 不会被后来的场次挤走。
- **Live 与 Build Day 加照片**: 加进那个 collection 的 `photos`, 每张带 `cap` (是哪一场)。页上的场次范围 (Vol 01 to 04) 是从 `events.json` 数出来的, 办过几场就写到几场, 不手打; 照片标的场次要是已经办过的, 否则 build 会停下来说。
- **有短片**: 档放 `assets/film/<名字>.mp4` 与同名 `.jpg` 封面, 在那笔记录写 `"film": {"file": "<名字>", "duration": "0:45"}`。短片直接放站上, 压到几 MB (H.264 + AAC, `-movflags +faststart`), 不经 YouTube。
- **Roundtable 加一集**: 那一集在 YouTube 发了之后, 封面放 `assets/rt/<来宾名字>.jpg` (1280x720), 在 `roundtable.episodes` 加一笔 (YouTube 上的集数、来宾、封面档名、影片 id)。集数只照 YouTube 的编号, 对集数只认来宾名字。还没发的集数不放。
- **照片谁选**: 每一张都要站主点头。2026-12-15 起先由 Claude 挑好给站主看, 点头才上; 在那之前是站主自己在挑图页点选。照名单从原档压图, `orig` 记着原档在 Drive 资产库 (`~/Documents/Breakthrough-Assets/`) 里的位置。
- **照片的 alt**: build 自己写 (哪一场 + 现场 / 合照)。不要把照片索引里描述人的句子搬进页面。
- **分享预览**: 每张子页有自己的标题、描述 (卡上那句短文案) 与分享图。分享图在 `assets/og/<key>.jpg`, 第一次 build 时从那页的主图裁成 1200x630; 裁的位置不对就在那笔记录加 `og_focus` (0 是贴上缘, 1 是贴下缘), 删掉那张 og 图再跑 build。
- **改字**: 这几页的文案是站主逐段过的, 先改 vault 的 SOT, 再改 `records.json`。

## 介绍页 `/bloc/` (2026-11-10 起)

一个产品讲成一条路 (是什么、为什么有它、做过什么), 内容全部住 **`build/intro.json`** (档头 `_readme` 逐项说明), 每个 key 写出一张 `/<key>/`。现在只有 `bloc` (Brand Launch Off Challenge, 五站 journey); 之后 BSBB 介绍页照同一个形状加一笔就好。长相是模板 CSS 最后那段 (`j-` 开头的 class), 照片与短片借 `x-pin` / `x-film`。

- **不讲机制**: 堂数、Zoom、gate、退款、下一届都不准出现 (vault SOT「已定」); build 末尾会扫这几个字, 出现就停。
- **照片**: 每一站的 `photos` 写原档在资产库里的路径 (`orig`), build 第一次跑时压进 `assets/intro/` (页首大图长边 1600, 其余 960, q78), 之后不再碰。没照片的站就只有字, 不放空框。照片由站主挑 (2026-11-10 那一次是他明说「你帮我挑吧」, 草稿给他过目才推)。
- **影片**: 那一站加 `films` (`assets/film/<名字>.mp4` 与同名 `.jpg`); KY 的 Vlog 与 Promo Video 到了就照这样加一行。
- **Review**: 只放学员真讲过的话; 空着整段不出现。
- **首页那张大卡**: `records.json` 的 `home.featured_href` 有值时, 第 03 段的大卡改连那张页 (现在是 `bloc/`, 按钮字「了解更多 →」), 午宴记录页从 `/bloc/` 第五站与 `/log/` 都还进得去。

## 活动办完, 照片上站 (2026-10-23 起, 每一场都做)

几时做、谁交照片、谁挑, 住 vault 的 Event Prep 流程图「活动之后: 照片上官网」那节; 这里只讲工具 `build/event-photos.py`。前提: 那一场的照片已经在资产库 `<brand>/<YYYY-MM-event>/photos/`, 而且做过照片索引 (`_index.tsv`)。

```
# 1. 出 manifest 与挑图页 (那一场的全部照片; 平常只用 manifest, 站主要自己翻全部时才把挑图页发出去; 页面夹与它的 manifest 放资产库 Breakthrough-EDU/website/event-photos/<YYYY-MM-event>/)
python3 build/event-photos.py pick build-day <photos 夹> --name "Build Day 05 挑图" --title "Build Day No. 05 · 2026-11-14" --cap "No. 05" --want 6 --out <夹>/picker
#    写出 <夹>/picker/ (index.html · app.js · data.js · img/<id>.jpg) 与旁边的 <夹>/picker.manifest.json
#    平常: 照 vault 的规矩挑好, 拼成一张有号码的图给站主看, 点头的那几张就是 ids
#    站主要自己翻: 整个 picker/ 发成一个 artifact (见下), 站主点选; 选择存在 artifact 的 db, picks/<target> 的 ids
# 2. 照站主的名单压图进 repo, 写进 records.json
python3 build/event-photos.py add <夹>/picker.manifest.json --ids <逗号分隔>
#    2BI 新的一届第一次 add 要带: --like 2bi-cohort-02 --edition "Cohort 03" --start 2026-10-24 --end 2026-10-25 (--lead 指主图, 默认第一张)
# 3. python3 build/build.py, 本机看一眼, push
```

- target 是 `live` / `build-day` 就加进那张合起来的照片页 (每张带 `--cap` 的场次); 其他 key 是一笔自己的记录 (`/log/<key>/`)。
- 一个 `photos/` 底下分了几个夹 (例: Vol05 的 `camera/` 与 `phone/`), 全部列在 `pick` 后面, 挑图页会按夹分组。
- **挑图页怎么发**: 用 claude-artifacts 的 `publish_files`, `picker/` 里每个档各一行, `as` 就是它在夹里的路径 (`index.html` · `app.js` · `data.js` · `img/<id>.jpg`), `path` 是本机绝对路径; 发完 `declare_capabilities` 给 `{db:{}, user:{}}`。一次最多 256 个档、合计 64 MiB: 照片超过 253 张时, 第一次先发 `index.html`、两个 `.js` 和前面一批照片, 其余用同一个 slug 再发 (`patch`, 只加档)。发完先在站主自己的 Chrome 打开, 看到照片了才把链接递给他。
- ⛔ 别再发成单一 HTML (照片全部 base64 内嵌在页里): 2026-11-10 Live 06 那样发, 程序不跑, 页面停在「读取中」一张照片都没有。`pick` 从那天之后就写成上面那个夹 (`--out` 给 `.html` 结尾也照样写夹, 结尾的 `.html` 会被去掉)。页面的程序住 `build/picker.app.js`, 版面住 `build/picker.tpl.html`。
- 站主点头 (或自己在挑图页点完) 才推, 推之前不用再给他看排好的页; 特别活动有新文案时, 字也要先给他看。`add` 不覆盖任何已有的档, 同一张原档不会上两次。

## 个人名片页 `/jiawei/` (2026-12-04 起)

站主的个人介绍页, 他 AI passport 的 NFC 晶片写的就是 `https://project-breakthrough.com.my/jiawei/`, 所以这个网址不准改、不准搬。

- **手写的, 不经 build**: `jiawei/index.html` 不是 `build.py` 生的, build 不读它也不覆盖它; 末尾那串连结与照片检查也不包括它。改它就直接改这个档, 用本机 `http.server` 开 `/jiawei/` 看过再推。
- **照片与 logo 全在 `jiawei/assets/`** (品牌 logo 在 `jiawei/assets/logos/`, 原档与出处记录在 Drive 资产库 `Breakthrough-EDU/website/jiawei-card-2026-12-04/logos-raw/`); 首屏人像是 AI 处理过的版本, 原图与其他选项在同一夹的 `portrait-ai/`。wordmark 与 favicon 借站上的 `assets/logos/`。
- **Save my contact** 下载的是 `jiawei/jiawei.vcf`; 电话或 email 改了, 页面按钮与这个档两处一起改。
- **下一场 Live 那一条** 浏览器自己读站根的 `upcoming.json` (跟首页卡片同一份), 不用手改; 没有排定的 Live 就整条不出现。
- 改字前先读 vault 官网项目的 SOT 与 handoff: 这一页的文案与照片是站主一项一项拍板的。

## 改日期

页上所有日期 (胶带 · 三张卡的日期与届次 · 各行「下一场」· Rev 章) 都从 **`build/events.json`** 生, 而它的 `upcoming` 段是 **`build/sync-events.py`** 从 vault 的活动正本 (Event Prep skill 的 `overrides.json` → 各活动 brief 的 `started` / `due`) 刷出来的, 不手打。活动日期定了或改了, 从站根跑:

```
python3 build/sync-events.py --check   # 先看会改什么
python3 build/sync-events.py           # 写 events.json
python3 build/build.py                 # 重出 index.html, 预览, 再 push
```

`events.json` 里手写的只有两段: `history` (胶带上做过的往事) 和 `planned` (有日期还没 brief 的, 只上胶带不上卡; brief 开了就删那行)。⛔ 模板跟 build.py 里不准再打日期; 页要的日期 brief 没有, 去补 brief。这一步已经写进 Event Prep skill 的「Website sync」模式, 平常由它带着跑。

改完跑一次 `python3 build/build.py`。脚本末尾有一串检查 (`PHOTOS` 里每张照片、每个 lockup 各嵌一次; 每一页引用的档都在、站内的每一条链接都指得到一张真的页与真的锚点; `records.json` 里的每张照片都在它的页上出现一次; Roundtable 每一集各连一次; 外链只准白名单上的几个网域, YouTube 在内), 不过就会报错停下, 不会写出半成品。

## 给 Portal 的 feed: `upcoming.json`

每次 build 也在站根写 `upcoming.json` (上线后在 https://breakthrough-edu.github.io/breakthrough-site/upcoming.json , GitHub Pages 自带 `access-control-allow-origin: *`)。2BI Student Portal 的 Home 读它, 在右边那条「What's getting built next」印票根。

- 内容: `events.json` 里还没过 `now` 的活动, 只收站上有字 (`SHEET_COPY`) 的那些, 按日期排; 每条带 id、kind、英文产品名、期数、起讫日期、月份与星期 (照卡上印的)、时间、印章字样、卡上那句话、go 链接的字样与 href、lockup 的绝对网址、`onSheet` (是不是第二节那几张卡之一)。`schemaVersion` 现在是 1; `generatedAt` 是内容最后一次变的时间, 内容没变就不动, 所以重跑 build 不会平白多出 diff。
- 它跟卡永远一致: build 末尾把 feed 里标 `onSheet` 的那几条跟页面上实际印出的卡逐项比 (从 HTML 读回来比, 不是跟表比), 对不上就停下不写。卡的规则: 每种活动的下一场各一张, 加当月第二场 Live, 所以 feed 一定从一张卡开头。2BI 也一个月两届之后 (2026-11 起), 同一种活动的第二场可以夹在卡之间而不上卡 (例: 2026-10-20 时 Cohort 04 的 11/7 排在 Build Day 05 的卡前面); 满班的那一届 (Event Prep 的 `overrides.json` 那一笔写 `"full": true`, sync 带进 `events.json`) 也不上卡, 卡改印下一届有位子的, 它照旧留在胶带与 feed 里 (JW 2026-12-13)。只有这两种准许。夹在卡之间、却没有同种活动更早的卡的, build 会停下来说, 那时再决定卡的规则 (2026-10-20 定)。
- 改卡上的字 = 改 `SHEET_COPY`, 跑 build, 两处一起变。⛔ 别手改 `upcoming.json`。
- 改 feed 的形状 (加减栏位) 前先想 Portal: 它用 Zod 整份验, 不认得的形状整份丢掉只显示 motto。要改就把 `schemaVersion` 加一, Portal 那边先接好新版再推站。

## 换照片

**同名覆盖 `assets/img/` 里那张就好, 不用重 build。** 页面用相对路径引档, CSS 定框 (宽 100% 加固定宽高比, 用 object-fit 裁), 所以新照片比例不同也不会破版, 只是裁的位置不同。建议自己先缩到 1000px 宽以内、JPEG 品质 80 上下, 单张控制在 160KB 内。

要**加新照片或换档名**才动 `build.py`: 在 `PHOTOS` 表加一行 (`'新档名.jpg': ('原图相对路径', 目标宽度)`), 在 `ROWS` 对应那行的 `pics` 里引用它, 然后跑 build。`assets/img/` 里已经存在的档一律不动; 缺的那张会从原图夹压出来 (压之前照 EXIF 转正; 原图夹默认是 Drive 资产库的设计夹 `~/Documents/Breakthrough-Assets/Breakthrough-EDU/website/homepage-design-2026-09-06/assets`, 可用 `--source 路径` 或环境变量 `BT_SOURCE` 指别处)。`--refresh-photos` 会把全部照片从原图重压一遍, 覆盖现有档, 一般用不到。

Logo 同理: `assets/logos/` 里的档直接用, 缺了才从原图夹的 `logos/` 复制。

## 本机预览

```
python3 -m http.server 8080
```

从站根跑, 然后开 http://localhost:8080 。一定要经 http, 直接用 file:// 打开 index.html 不算数: 页面里的 lockup 是 SVG `<image>` 引外部 svg 档, file:// 下的跨源规则跟上线后不同, 看到的不是真实样子。看 1440 和 375 两个宽度, 375 不能有横向滚动; 改了页头或导航再多看 1000 上下 (导航四项加按钮要 1200px 才排得下, 以下只留按钮)。子页也各开一张看。本机这个服务器不支援影片拖进度条, 短片只能从头播, 上线后正常。

## 上线

站是 GitHub Pages 托管 (`.nojekyll` 在, 所以 Pages 原样出档, 不跑 Jekyll)。改完 `git push` 到 GitHub, 约一分钟后上线。推之前先本机预览一次。
