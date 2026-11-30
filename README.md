
# 五子棋 Lovebell版 V1.4

五子棋 Lovebell版 的特点：五档难度、复盘功能、棋谱和历史对局、导入棋谱、防误触确认（针对手机操作）、暂时封盘功能；19 路五子棋，单文件 HTML，离线可用，AI 全在本地运行，不用联网，不用账号。

![五子棋界面](photo_2026-11-29_09-44-08.jpg)

## 示例对局

- [执黑 177 手胜祖师（2026-11-29）](examples/177-win-vs-grandmaster.md)：人机对战、祖师难度，36 分 47 秒取胜，附终局截图与可交互复盘页。

> English version below. / 英文说明见下文。

## 中文说明

### 玩法

- 棋盘 19×19，黑棋先行，白棋随后，轮流在交叉点落子。
- 先连成五子（横、竖、斜均可）的一方获胜；棋盘下满无人连成五子为和棋。
- 两种模式：人机对战、双人对战。

### 难度

难度共六档可选：

- **Lovebell（缺省）**：打开页面默认就是这一档。每一局从简单到祖师五档里随机抽一档，界面上不告诉你抽中了哪档，像开盲盒——这局可能很轻松，也可能很难。
- **简单、进阶、高手、专家、祖师**：五档固定难度，从简单到祖师，手动选定后整局就是这一档的强度。

AI 每局开局有变化：连续开两局，前几步不会完全相同。

### 防误触确认

历史对局下方有两个开关，第一个是防误触开关。

- 打开后，人类落子变成两步：点棋盘先出现带红圈的半透明预览子，棋盘下方弹出确认栏（带坐标），点「确认落子」才真正落下，点「取消」或改点别处可以换点。
- 双人对战时双方落子都要确认；电脑落子不受影响，直接落下。
- 待确认期间计时照常计入该手。
- 关掉开关恢复一点即落。

### 暂时封盘

第二个开关是暂时封盘，下到半途有事离开时用。

- 打开后棋盘被「已封盘」遮罩锁定，双方计时冻结，落子、悔棋、认输、复盘、切换模式、重新开始全部禁用。
- 关掉开关（解封）后续走计时，轮到电脑时电脑继续走。
- 封盘瞬间整局自动存入浏览器（棋子、棋谱、悔棋记录、双方用时、模式、难度、防误触设置、轮到谁），刷新或关页再打开后，该局以「已封盘」条目出现在历史对局里（带保存时间、红色描边），点「恢复封盘局」原样载回，仍为封盘状态，遮罩内有「解封，继续对局」按钮。
- 解封、删除该记录或清空历史都会清掉保存；同一时间只存最近封盘的一局。
- 保存只在同一台设备、同一个浏览器里有效，换设备或换浏览器看不到。

### 自动保存与恢复

- 每下一步、悔棋、切换模式或难度后，整盘棋与全部历史对局自动保存到浏览器。
- 刷新页面或重新打开后，正在下的棋盘自动恢复，历史对局列表也完整恢复，不用手动找。
- 只有点删除或清空才会删掉记录；保存失败时页面会明确提示，不会悄悄丢棋。

### 复盘、棋谱与历史对局

- 棋谱：记录整局每一步的落子顺序。
- 复盘：按棋谱一步一步回看整局。复盘时每颗棋子上标有手数序号（黑子白字、白子黑字），当前手以红圈标出。
- 历史对局：以往对局的列表，可以点开查看，也可以删除单条或清空全部。
- 导入棋谱：页面下方（两个开关之后）有「导入棋谱」，两种方式：点「从剪贴板粘贴」直接读剪贴板，或在输入框里粘贴棋谱文字再点「导入」。支持本页导出的棋谱格式，也支持每手写成「黑 (10,10)」的列表；须从第 1 手（黑棋）开始，黑白轮流。导入后摆到终局，按双人对局保存，可用复盘逐步回看，也能接着下，并存入历史对局。
- 比分与计时：双方比分、各自用时显示在棋盘上方，轮到谁、谁思考，计时只走那一方。

### 离线使用

1. 下载 `wu-zi-qi-lovebell.html` 到手机或电脑。
2. 用 Edge 或 Chrome 打开，不用联网，棋盘与 AI 全在本地跑。
3. iPhone 上注意：不要在「文件」里直接点开（系统预览不运行脚本，看不到棋盘）。正确做法是在文件里点分享，选择在 Edge 或 Chrome 中打开。
4. 棋谱与封盘保存在打开它的那个浏览器里，换个浏览器打开是看不到的。

### 版本

当前版本：V1.4 Lovebell版（2026-11-30：修复 Neon 审计 5 项——导入未结束局不再重复入库、用时解析支持 h:mm:ss 并防 NaN、三位数坐标报错、中段已五连校验、难度高亮与导入按钮禁用同步）

---

## English

Gomoku (Five in a Row) on a 19×19 board, in a single self-contained HTML file. Works offline. The AI runs entirely on your device — no internet, no account needed.

### Example game

- [Black wins in 177 moves against Grandmaster (2026-11-29)](examples/177-win-vs-grandmaster.md): human vs AI on Grandmaster difficulty, won in 36 minutes 47 seconds, with the final board screenshot and an interactive replay page.

### How to play

- The board is 19×19. Black moves first, White second, taking turns placing a stone on an intersection.
- The first side to get five stones in a row (horizontal, vertical, or diagonal) wins. If the board fills up with no five in a row, it is a draw.
- Two modes: play against the AI, or two players on the same device.

### Difficulty

Six difficulty options:

- **Lovebell (default)**: this is the default when the page opens. Each game randomly picks one of the five fixed levels, from Easy to Grandmaster, and the interface does not tell you which one was picked — like a blind box. A game can be relaxing or very tough.
- **Easy to Grandmaster (five fixed levels)**: pick one manually and the AI plays at that strength for the whole game.

The AI varies its opening: play two games in a row and the first few moves will not be identical.

### Anti-mistouch confirmation

Below the game history list there are two switches. The first is the anti-mistouch switch.

- When on, placing a stone takes two steps: tap the board and a semi-transparent preview stone with a red ring appears, with a confirmation bar (showing the coordinates) below the board. Tap "Confirm" to place it; tap "Cancel" or tap elsewhere to change your mind.
- In two-player mode, both sides confirm their moves. The AI is not affected and places its stones directly.
- The clock keeps running for that move while you are confirming.
- Turn the switch off to go back to one-tap placement.

### Temporary board seal

The second switch seals the board temporarily, for when you need to step away mid-game.

- When on, the board is locked under a "sealed" overlay, both clocks freeze, and placing stones, undo, resign, review, switching modes, and restarting are all disabled.
- Turn it off to unseal: the clocks resume and the game continues. If it is the AI's turn, the AI moves.
- The moment you seal the board, the whole game is saved in the browser (stones, move list, undo history, both clocks, mode, difficulty, anti-mistouch setting, whose turn it is). After a refresh or reopening the page, the game appears in the history list as a sealed entry (with the save time and a red outline). Tap "Restore sealed game" to load it back exactly as it was, still sealed, with an "Unseal and continue" button in the overlay.
- Unsealing, deleting that entry, or clearing the history removes the save. Only the most recent sealed game is kept.
- The save only exists on the same device and in the same browser. Switch devices or browsers and it will not be there.

### Auto-save and restore

- After every move, undo, mode change, or difficulty change, the current game and the full history list are saved to the browser automatically.
- After a refresh or reopening the page, the game in progress is restored automatically, along with the complete history list. Nothing to look for manually.
- Records are only removed when you delete or clear them. If saving fails, the page says so clearly — your game will not disappear silently.

### Review, move list, and game history

- Move list: every move of the game in order.
- Review: step through the whole game move by move.
- Game history: a list of past games. Open any of them to view it, delete a single entry, or clear all.
- Import a game record: below the two switches there is an "导入棋谱" (Import record) section. Two ways in: tap "从剪贴板粘贴" to read the clipboard directly, or paste the record text into the box and tap "导入". It accepts the format this page exports, or a plain list with one move per line such as "黑 (10,10)"; the record must start from move 1 (Black) with Black and White alternating. The imported game is placed on the board at its final position, saved as a two-player game, reviewable move by move, continuable, and stored in the game history.
- Score and clocks: both sides' scores and thinking time are shown above the board. Only the side whose turn it is has its clock running.

### Offline use

1. Download `wu-zi-qi-lovebell.html` to your phone or computer.
2. Open it with Edge or Chrome. No internet needed — the board and the AI run locally.
3. On iPhone: do not just tap the file in the Files app (the built-in preview does not run scripts, so the board will be blank). Instead, share the file and choose "Open in Edge" or "Open in Chrome".
4. Move lists and sealed games are stored in the browser you opened the file with. Open it in a different browser and they will not be there.

### Version

Current version: V1.4 Lovebell Edition (2026-11-30: fixed 5 Neon audit findings — unfinished imports no longer duplicate in history, time parsing supports h:mm:ss with NaN guard, 3-digit coordinates rejected, mid-game five-in-a-row detected, difficulty highlight and import-button disabling synced)
