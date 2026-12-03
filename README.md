<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/cover-dark.jpg">
  <img src="images/cover.jpg" alt="压舱石 Ballast：加密永续合约的交易纪律账簿">
</picture>

# 压舱石 Ballast

**加密永续合约的交易纪律账簿。** 先写计划，再下单；持仓时守住纪律，平仓后用数据复盘。

压舱石是一个桌面应用：同步你在 Binance、OKX、Bybit 的持仓和成交，帮你把每一笔交易都放进「计划 → 执行 → 复盘」的流程里。所有数据只存在你自己的电脑上。

> 现在是**内测阶段**：安装包可以自由下载，但需要作者签发的序列码才能使用。

## 下载

到 [Releases](https://github.com/stubbornwdb/ballast-desktop/releases) 下载最新的内测版（当前：[v0.1.0-beta.1](https://github.com/stubbornwdb/ballast-desktop/releases/tag/v0.1.0-beta.1)）。

| 你的电脑 | 下载哪个文件 |
| --- | --- |
| macOS · Apple 芯片（M1/M2/M3/M4） | `…-mac-arm64.dmg` |
| macOS · Intel 芯片 | `…-mac-x64.dmg` |
| Windows 10/11（64 位） | `…-win-x64.exe` |
| Linux（x64） | `…-linux-x64.AppImage` |

不确定 Mac 是哪种芯片：苹果菜单 →「关于本机」，「芯片」写着 Apple M… 就选 Apple 芯片。

每个版本的发布页都写有完整的安装步骤和 `SHA256SUMS.txt` 校验方法。

## 功能一览

![今日：每天开盘前，先看这一页](images/today.png)

![交易计划：先写计划，再下单](images/plan.png)

![行情工作台：计划、关键点、提醒，都画在图上](images/market.png)

![关键点：只在确认突破后出手](images/pivots.png)

![统计年鉴：用数据复盘，而不是凭感觉](images/stats.png)

![实盘对账：每一笔成交，都对得上](images/live.png)

![交易手记：把教训写下来](images/journal.png)

![夜间账簿：夜里盯盘，也不刺眼](images/dark.png)

**还有这些：**

- **体检与一键下单（可选）**：下单前按交易所真实规则和你的纪律核对；入场成交后自动挂止损和止盈，挂不上会退避重试并告诉你原因。
- **纪律提醒与纪律分**：每日交易次数、日亏损上限、报复性交易、挪远或撤销止损，违规时实时提醒。
- **模拟账簿**：跟随真实行情的本地模拟交易，和实盘分开记账，可以对照两边的表现。
- **训练场**：在历史行情上逐根回放练习，可开盲测，成绩不进任何账簿。
- **⌘K / Ctrl+K 命令面板**、键盘优先的操作、中英文界面、应用锁。

## 安装

**macOS**：打开 dmg，把 Ballast 拖进「应用程序」。内测版没有经过苹果公证，第一次打开会提示「无法验证开发者」：到「系统设置 → 隐私与安全性」点「仍要打开」；或者在终端运行：

```bash
xattr -dr com.apple.quarantine /Applications/Ballast.app
```

**Windows**：运行安装包。SmartScreen 提示时点「更多信息 → 仍要运行」。关掉窗口后压舱石会留在右下角托盘里继续运行（同步、提醒、挂止损都靠它），完全退出请在托盘图标上右键 →「退出」；装新版本前也请先这样退出。

**Linux**：

```bash
chmod +x Ballast-*-linux-x64.AppImage
./Ballast-*-linux-x64.AppImage
```

提示缺少 FUSE 时安装 libfuse2（Ubuntu 22.04 及以后：`sudo apt install libfuse2`）。请先装好系统钥匙串服务（gnome-keyring 或 KWallet），压舱石用它保护交易所 API 密钥。

## 激活内测版

1. 把你的邮箱发给作者，收到一段以 `BETA-` 开头的序列码。
2. 打开压舱石，在激活页填上邮箱、粘贴序列码（带空格或换行都没关系），点「激活」。
3. 如果作者要把序列码限定在你这台电脑上，会再问你要「本机设备码」：激活页下方就有，点「复制」发过去即可。

序列码一般有效 90 天，到期前 7 天应用里会提醒，续期找作者换一个新的，数据都还在。

## 数据与隐私

- 计划、成交、手记等所有数据都只存在你自己的电脑上，不上传任何服务器。
- 交易所 API 密钥用系统钥匙串保护的主密钥加密保存，界面只显示前后四位。
- 只需要**只读** API Key 就能同步；一键下单是可选功能，需要另外添加交易 Key。请永远不要给 Key 开提现权限，并建议在交易所绑定 IP 白名单。
- 应用的后台服务不对外开放网络端口，其他设备连不到你的账簿。

## 反馈

使用中遇到问题或有建议，欢迎在本仓库的 [Issues](https://github.com/stubbornwdb/ballast-desktop/issues) 里提出（请不要贴出 API Key、序列码等敏感信息）。

---

本仓库只用于发布压舱石的安装包和说明，不包含源代码。
