# Super Well Chess

<img src="icon.svg" width="128" height="128" style="float: right" alt="Super Well Chess icon"/>

双人同屏（也可以和电脑下）的井字棋变体：9 个 3×3 的宫格拼成棋盘，外加一个终极宫格。你的落点决定对手下一手必须下在哪个宫格；
每赢下一个宫格（优势宫格），终极宫格里就多出一枚终极子。棋盘下满后按连线计分，分高者胜。

有网页版和桌面版（Electron），两者用同一套界面。

## 特性

- **落子规则**：必须下在“对手上一手在宫内的位置”对应的宫格里；目标宫格已满时可以任选
- **优势宫格**：一方已经连线、并且对方不可能再连线时，宫格立即归这一方，终极宫格的对应位置随即生成终极子
- **终极阶段**：常规宫格下满后，双方轮流在终极宫格剩下的空位里落子
- **计分**：常规宫格每条连线 1 分，终极宫格每条 2 分，终极宫格的优势方再加 2 分
- **强制落子**：只剩一个合法位置时自动落子（闪烁三下）；一连串强制落子是狭义连锁反应，点击任意位置可以跳过
- **预览**：鼠标悬停即以半透明显示整条连锁反应
- **标记**：绿框标出允许落子的宫格，红 / 蓝边框标出优势宫格
- **规则引导**：第一次打开时带着下一整局，边下边讲规则，点错时说明原因；这一局没遇到的情况用摆好的局面补上
- **回顾棋局**：对局结束后可以一步一步重看这一局（一次自己选的着连同它引起的连锁反应是一步），结果下方有「回顾棋局」小按钮；下完的一局不删除，下次打开还在
- **人机对弈**：电脑可以执红或执蓝，棋力分入门、普通、较强三档；规则与双人对弈完全相同，对局中途可以随时换对局方式或棋力
- **界面**：深色 / 浅色主题，终极宫格与信息区可以放在棋盘的任意一侧，设置自动保存
- **接着下**：没下完的一局自动保存，下次打开接着下
- **多语言**：界面有 11 种语言，默认跟随浏览器（桌面版跟随系统）的语言，可在工具栏的语言菜单里切换
- **规则与界面分开**：规则引擎（`src/game.js`）不依赖界面，可以单独拿来用；电脑棋手（`src/ai.js`）和界面都只读取它的答案

## 文档

- [[规则]] — 完整的游戏规则
- [[界面]] — 布局、标记、强制落子与狭义连锁反应、操作、规则引导、人机对弈、回顾棋局
- [[开发]] — 运行、测试、项目结构、发布

仓库里还有同样的两份文档：[Super_Well_Chess.md](https://github.com/IamFelix1111/Super_Well_Chess/blob/master/Super_Well_Chess.md)（规则）
与 [INTERFACE.md](https://github.com/IamFelix1111/Super_Well_Chess/blob/master/INTERFACE.md)（界面）。本 wiki 的 [[规则]]、[[界面]]
与它们内容一致，改动时记得两边一起改。

## 链接

- [在线游玩](https://iamfelix1111.github.io/Super_Well_Chess/) — 网页版
- [项目主页](https://iamfelix1111.github.io/SuperWellChess) — 功能介绍（多语言）
- [反馈问题](https://iamfelix.netlify.app/new-issue?project=SuperWellChess&back=https://iamfelix1111.github.io/Super_Well_Chess/) — 无需 GitHub 账号

## 许可证

[GNU Lesser General Public License v3.0 only](https://github.com/IamFelix1111/Super_Well_Chess/blob/master/LICENSE)
