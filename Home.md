# Super Well Chess

<img src="icon.svg" width="128" height="128" style="float: right" alt="Super Well Chess icon"/>

双人同屏的井字棋变体：9 个 3×3 的宫格拼成棋盘，外加一个终极宫格。你的落点决定对手下一手必须下在哪个宫格；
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
- **界面**：深色 / 浅色主题，终极宫格与信息区可以放在棋盘的任意一侧，设置自动保存
- **规则与界面分开**：规则引擎（`src/game.js`）不依赖界面，可以单独拿来用

## 文档

- [[规则]] — 完整的游戏规则
- [[界面]] — 布局、标记、强制落子与狭义连锁反应、操作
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
