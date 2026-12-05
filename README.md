# UAV Theory Quiz

A single-page web app for practicing UAV (drone) pilot theory. The page bundles a 500-question bank, scores practice and tests in the browser, and keeps your history on the device.

**Live demo:** https://lixiaoyu9429-blip.github.io/uav-theory-quiz/

[简体中文](#zh)

The interface is in Chinese. The header names the bank **2026 省部属工会复习题纲**: 500 questions, generation time 2026-06-20 11:01.

## Features

- **Practice (练习模式).** A single-choice or true/false question is scored as soon as you pick an option. A multiple-choice question is scored when the number of selected options reaches the length of the answer key, or when you press **判题**. **判题** stores the result when at least one option is selected. A single-choice click replaces the previous choice; multiple-choice options toggle. **看答案** shows the stored key and leaves the attempt count unchanged. You can answer again. Each stored try is kept, and the header accuracy is the share of attempted questions whose latest answer was correct.
- **Test (测试模式).** The paper is whatever the current filter and search show, so it can be the full bank or a subset. Right and wrong stay hidden until you press **交卷**. After a single-choice or true/false selection the page moves to the next question; a multiple-choice question stays put so you can select several options. The result line reports how many items were answered, how many of those were correct, how many of those were wrong, and the accuracy (correct ÷ answered, as a whole-number percent). Answered items are written into the same practice history. **重新测试** clears the round and returns to the first question in the set.
- **Scope.** Filter chips: 全部, 单选, 多选, 判断, 错题 (latest answer wrong), 收藏. Sort by global id (顺序), shuffle (随机), or unattempted first, with id order inside each group (未练优先). Search matches the stem and the option text. An empty match shows 没有匹配的题目. **重新打乱** turns on random order and shuffles again.
- **Moving through the bank.** The index grid jumps to any question in the current list. 上一题 / 下一题 and a position bar show where you are. The current item is highlighted. In practice, the grid colors the latest result green or red. A favorite elsewhere on the grid shows a small amber dot. During a test, answered items are marked until you submit; after 交卷 they switch to correct or wrong.
- **Wrong-question file.** **导出错题** downloads `无人机驾驶员理论错题.txt` when at least one question was last answered wrong. Each entry includes the type, the type-local number, the global id, the stem, the options, the key, and your last selection.
- **Header stats.** In practice: bank size (500), questions attempted, percent of those whose latest answer was correct, and the current wrong count. In a test: size of the set, number answered, accuracy (待交卷 until you submit), and either the unanswered count or, after submit, the wrong count.
- **Saved on this device.** Practice records, favorites, and the last mode are stored in `localStorage` under `uav-theory-quiz-2026-v1`. The record for a question keeps the attempt count, the last answer, and whether that answer was correct. Search text, the active filter, sort order, and an unfinished test remain until you reload the page. A history on GitHub Pages and a history on a local server are separate. **清空记录** asks 「清空所有练习记录？」 and then deletes both the practice history and the favorites.
- **Keyboard.** With focus outside the search box and the sort menu: Left and Right move between questions, Enter scores the current question in practice, and in test mode Enter submits the paper (or starts it over once it is already submitted). A–F selects that option when the question has it; on a multiple-choice question the same key toggles it.
- **Narrow windows.** At 920px and below, the scope panel stacks above the question and the page scrolls. At 620px and below, the four statistics wrap to two columns and the action buttons stretch to the row width.

## Question bank

| Type | Count | Global ids | Number within the type |
| --- | ---: | --- | --- |
| 单选题 (single-choice) | 320 | 1–320 | 1–320 |
| 多选题 (multiple-choice) | 80 | 321–400 | 1–80 |
| 判断题 (true/false, 对 / 错) | 100 | 401–500 | 1–100 |

Each question stores the stem, the options, and the answer key. Option letters start at A and stop at the last choice the question has, through F. The badge on a question shows both numbers, for example 单选第 1 题 and 总第 1 题.

## Screenshot

Practice mode, desktop width, served from this repository.

![Practice mode: question 1, the scope panel, stats, and the question index](screenshot.png)

## How to use

1. Open the [live demo](https://lixiaoyu9429-blip.github.io/uav-theory-quiz/).
2. Stay in **练习模式** to drill. Pick an answer, or press **看答案** to see the key first.
3. Narrow the list with the filter chips, search for a phrase, or jump from the number grid.
4. Switch to **测试模式** to score the set you are looking at, then press **交卷**.
5. Review misses under **错题**, keep items under **收藏**, and use **导出错题** when you want a text file of the misses.

## Run locally

The app is `index.html`. Clone the repository and serve this folder.

```bash
git clone https://github.com/lixiaoyu9429-blip/uav-theory-quiz.git
cd uav-theory-quiz
python3 -m http.server 8080
```

Open http://localhost:8080 . The question bank is inside the file, so the page also opens directly from `index.html`.

## Tech stack

- One static `index.html`: HTML, CSS, and JavaScript, with the bank embedded as JSON
- `localStorage` for practice records, favorites, and the selected mode
- Responsive CSS, with layout changes at 920px and 620px
- System fonts, including PingFang SC and Microsoft YaHei
- GitHub Pages, published from the repository root

## Built with AI assistance

The author works in power-engineering surveying and uses AI to make small tools for real study and field tasks. This quiz is one of those tools: a static page on GitHub Pages, with the bank, both modes, and the scoring running in the browser.

---

<a id="zh"></a>

# 简体中文

在浏览器里练习无人机驾驶员理论题。页面内置 500 道题，练习和测试都在本地判分，记录留在这台设备上。

**在线演示：** https://lixiaoyu9429-blip.github.io/uav-theory-quiz/

[English](#uav-theory-quiz)

界面为中文。页眉标明题库为 **2026 省部属工会复习题纲**，500 题，生成时间 2026-06-20 11:01。

## 功能

- **练习模式。** 单选题和判断题点选后立即判分。多选题在所选个数达到答案长度时判分，也可以按 **判题**。至少选中一项时，**判题** 会把结果记下来。单选再点另一项会换成新的选择；多选可以逐项勾掉。**看答案** 只显示题库里的答案，不增加练习次数。可以反复作答。每次记入的作答都会保存，页眉正确率是已练题目里最近一次答对的比例。
- **测试模式。** 试卷就是当前筛选和搜索之后的题目，可以是全部 500 题，也可以是其中一部分。按 **交卷** 之前不标对错。单选和判断选完会进入下一题；多选停在本题，方便继续勾选。结果行给出已答、答对、答错和正确率（答对 ÷ 已答，四舍五入为整数百分比）。交卷时答过的题写入同一套练习记录。**重新测试** 清掉这一轮，回到这套题的第一题。
- **范围。** 筛选：全部、单选、多选、判断、错题（最近一次答错）、收藏。排序：顺序（按总序号）、随机、未练优先（还没做过的排在前面，同一组内按总序号）。搜索匹配题干和选项文字。没有命中时题目区显示「没有匹配的题目」。**重新打乱** 会切到随机并重新排序。
- **做题导航。** 左侧序号格子可以跳到当前列表中的任意一题。上一题 / 下一题和进度条表示位置。当前题高亮。练习时，格子按最近一次结果标成绿或红。当前题以外的收藏题带一个琥珀色小圆点。测试交卷前，已选的题单独标出；交卷后改为对或错。
- **导出错题。** 至少有一道题最近一次答错时，**导出错题** 会下载 `无人机驾驶员理论错题.txt`。每题包含题型、题型内序号、总序号、题干、选项、答案和上次选择。
- **页眉统计。** 练习：题量（500）、已练、这些题里最近一次答对的百分比、当前错题数。测试：这套题的题量、已答、正确率（交卷前显示「待交卷」），以及未答数；交卷后这一格改为错误数。
- **只存在这台设备上。** 练习记录、收藏和上次使用的模式保存在 `localStorage`，键名为 `uav-theory-quiz-2026-v1`。每题记录练习次数、上次选择，以及上次是否答对。搜索词、当前筛选、排序和尚未交卷的测试在刷新后不会保留。GitHub Pages 和本地打开的页面各有一份记录。**清空记录** 会先询问「清空所有练习记录？」，确认后同时删掉练习记录和收藏。
- **键盘。** 焦点不在搜索框和排序菜单里时：左右方向键换题；回车在练习里判当前题，在测试里交卷，已经交卷后再按一次则重新测试。A–F 在该题有此选项时选中它；多选题上再按一次则取消。
- **窄屏。** 宽度在 920px 及以下时，范围面板叠到题目上方，页面改为整页滚动。620px 及以下时，四项统计排成两列，底部按钮拉满一行。

## 题库

| 题型 | 题量 | 总序号 | 题型内序号 |
| --- | ---: | --- | --- |
| 单选题 | 320 | 1–320 | 1–320 |
| 多选题 | 80 | 321–400 | 1–80 |
| 判断题（对 / 错） | 100 | 401–500 | 1–100 |

每题保存题干、选项和答案。选项字母从 A 起，直到该题的最后一项，最多到 F。题目标签同时给出两种序号，例如「单选第 1 题」和「总第 1 题」。

## 界面截图

练习模式，桌面宽度，由本仓库页面直接打开。

![练习模式：第 1 题、练习范围、统计和题目列表](screenshot.png)

## 怎么用

1. 打开[在线演示](https://lixiaoyu9429-blip.github.io/uav-theory-quiz/)。
2. 留在 **练习模式** 里刷题。直接作答，或先按 **看答案**。
3. 用筛选缩小范围，用搜索找词，或从序号格子跳题。
4. 换到 **测试模式**，对当前这套题计分，然后按 **交卷**。
5. 在 **错题** 里回看做错的，用 **收藏** 留下要再看的，需要文本时按 **导出错题**。

## 本地运行

整个应用就是 `index.html`。克隆仓库后，把这个目录当成静态站点打开即可。

```bash
git clone https://github.com/lixiaoyu9429-blip/uav-theory-quiz.git
cd uav-theory-quiz
python3 -m http.server 8080
```

在浏览器打开 http://localhost:8080 。题库写在文件里面，直接双击打开 `index.html` 同样可以做题。

## 技术栈

- 单个静态 `index.html`：HTML、CSS、JavaScript，题库以 JSON 嵌在页面里
- 用 `localStorage` 保存练习记录、收藏和当前模式
- 响应式布局，在 920px 和 620px 两处调整
- 系统字体，包括苹方和微软雅黑
- 由仓库根目录发布到 GitHub Pages

## 由 AI 协助完成

本页在 AI 协助下写成。作者从事电力工程测量，用 AI 把学习和现场里真正要用的东西做成小工具。这个刷题页就是其中之一：放在 GitHub Pages 上的一个静态页面，题库、两种模式和判分都在浏览器里完成。
