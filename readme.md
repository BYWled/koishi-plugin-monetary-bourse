<h1 align="center">koishi-plugin-monetary-bourse</h1>

<p align="center">
	为 Koishi 提供基于 <code>monetary</code> 通用货币系统的股票交易所功能。
</p>

<p align="center">
	<a href="https://www.npmjs.com/package/koishi-plugin-monetary-bourse"><img src="https://img.shields.io/npm/v/koishi-plugin-monetary-bourse?style=for-the-badge&logo=npm" alt="npm" /></a>
	<a href="https://github.com/BYWled/koishi-plugin-monetary-bourse"><img src="https://img.shields.io/github/stars/BYWled/koishi-plugin-monetary-bourse?style=for-the-badge&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/BYWled/koishi-plugin-monetary-bourse/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge" alt="GPLv3 License" /></a>
</p>

<p align="center">
	<a href="https://gitee.com/BYWled/koishi-plugin-monetary-bourse"><img src="https://img.shields.io/badge/Gitee-代码镜像-C71D23?style=for-the-badge&logo=gitee&logoColor=white" alt="Gitee Mirror" /></a>
	<a href="https://gitcode.com/BYWled/koishi-plugin-monetary-bourse"><img src="https://img.shields.io/badge/GitCode-代码镜像-2962FF?style=for-the-badge" alt="GitCode Mirror" /></a>
</p>

<p align="center">
	<a href="https://github.com/BYWled/koishi-plugin-monetary-bourse">GitHub</a> ·
	<a href="https://gitee.com/BYWled/koishi-plugin-monetary-bourse">Gitee</a> ·
	<a href="https://gitcode.com/BYWled/koishi-plugin-monetary-bourse">GitCode</a>
</p>

本插件模拟了一个具备自动宏观调控、25种经典K线形态、智能概率博弈和可视化交割单的深度拟真股票市场。用户可以使用机器人通用的货币（如信用点）进行股票买卖、炒股理财。

> 版本：**3.1.0**

## ✨ 特性

- **📈 拟真 K 线引擎**：
  - 海量形态库：内置 25 种 经典日内走势形态，分为 看涨/看跌/中性 三大类。包含红三兵、黑三鸦、跳空缺口、收敛/发散三角、箱体震荡等专业技术形态。
  - 智能剧本调度：不再是纯随机！系统根据宏观目标价格与当前价的偏离度，动态调整形态出现概率。当股价低估时，看涨形态概率自动提升，模拟市场的“估值修复”功能。
  - 周期末端修正：在宏观周期尾声（最后20%时间）自动加强回归力度，确保长周期趋势的有效性。
- **🖼️ 全可视化交互**：
  - **专业走势图**：复刻 TradingView 风格的深色玻璃拟态 K 线图，包含动态呼吸灯、渐变填充与详细指标。
  - **持仓资产卡片**：精美渲染个人持仓、成本分析、浮动盈亏比及排队中的挂单详情。
  - **交易交割单**：买卖成交瞬间生成**交易回单图片**，在 K 线图上精确标记买卖点位，直观展示单笔盈亏与买入成本线。
  - **内置字体**：使用 Roboto Mono 字体，确保图表中的数字和文本清晰易读。
  - **内置图标**：使用内置的箭头和标记图标，增强视觉效果，无需外部资源。
- **❄️ 资金冻结与挂单排队**：
  - 交易采用 T+0 机制，但大额资金/股票会根据金额计算**动态冻结时间**。
  - 挂单采用**串行排队模式**，同一用户的多个挂单需依次读秒，防止通过拆单绕过冻结机制，增加博弈深度。
- **💸 手续费与精度控制**：支持卖出手续费配置，回单展示净到账金额；可开启整数精度模式，适配不支持小数的货币体系。
- **📊 分红与新闻系统**：
  - 定期分红：根据持仓占比和预设利润率进行分红，支持分红播报。
  - 新闻触发：当价格偏离宏观目标超过设定阈值时，自动从利好/利空新闻库中随机选取并播报，增加市场氛围。
- **🧭 宏观周期固定刷新**：支持固定时刻刷新宏观目标周期，便于在活动时段塑造更清晰的趋势节奏。
- **💥 熔断机制**：模拟真实股市的熔断保护机制。当日跌幅超过配置阈值时自动触发熔断，暂停交易并冻结价格。支持配置触发阈值、持续时间和后期望模式（回弹/随机/持平）。管理员可通过 `stock.circuit` 命令查看或手动清除熔断状态。
- **💱 买卖价差**：模拟真实市场的买卖价差。卖出时实际成交价低于市价，买入时实际成交价高于市价，增加交易的真实感和博弈深度。
- **🏦 银行联动**：支持与[ `koishi-plugin-monetary-bank`](https://github.com/BYWled/koishi-plugin-monetary-bank)[![npm](https://img.shields.io/npm/v/koishi-plugin-monetary-bank?style=flat-square)](https://www.npmjs.com/package/koishi-plugin-monetary-bank) 联动，现金不足时自动扣除银行活期存款。

## 📦 依赖

本插件需要以下服务：

- `database`: 用于存储持仓、历史行情和挂单记录。
- `puppeteer`: 用于渲染股市行情图。
- `monetary`: (可选) 用于获取用户货币余额（本插件直接操作数据库表，monetary 插件需安装以建立表结构）。

## 🎮 指令说明

### 用户指令

- **`stock [interval]`**
  - 查看股市行情。
  - 参数 `interval`: 可选 `day` (日线)、`week` (周线)，不填默认为实时走势（最近100条）。
  - 实时视图使用折线图展示连续价格，`day` 按 2 小时一根 K 线聚合过去 24 小时，`week` 按 14 小时一根 K 线聚合过去 7 天。
  - 示例：`stock` (查看实时), `stock day` (查看日线)。

- **`stock.buy <amount>`**
  - 买入股票。
  - 参数 `amount`: 购买股数（整数）或 `all`（全部买入）。
  - 说明：扣除现金（优先）或银行活期，股票将在冻结时间结束后到账。使用 `all` 时自动计算最大可买股数。
  - _新特性：若无冻结时间（小额或配置设置），将直接返回一张包含买入点位标记的**交易交割单图片**。_
- **`stock.sell <amount>`**
  - 卖出股票。
  - 参数 `amount`: 卖出股数（整数）或 `all`（全部卖出）。
  - 说明：扣除持仓，获得的资金将在冻结时间结束后到账。使用 `all` 时卖出全部持仓。
  - _新特性：成交后返回**收益结算图**，包含本次交易的盈亏金额、盈亏百分比及买入成本线对比。_
- **`stock.my`**
  - 查看我的账户。
  - 显示当前持仓、市值以及正在进行中（冻结中）的买卖订单。

### 管理员指令 (权限等级 3)

- **`stock.control <price> [hours]`**
  - 设置宏观调控目标。
  - 说明：强行引导股价在指定时间内向目标价格移动。若目标涨跌超出±50%限幅，会自动调整至限幅边界后再应用。
  - 示例：`stock.control 5000 12` (在12小时内让股价涨/跌到5000)。

- **`stock.pattern`** _(Alpha 2 新增)_
  - 强制切换 K 线模型。
  - 说明：手动随机切换当前使用的日内走势剧本（如从“单边下跌”切换为“尾盘拉升”）。

- **`bourse.admin.market <status>`**
  - 设置股市开关状态。
  - 参数 `status`: `open` (开启), `close` (关闭), `auto` (自动)。
  - 说明：手动开市时会自动重置并切换一个新的日内 K 线形态。

- **`stock.circuit [action]`** _(3.1.0 新增)_
  - 查看或清除熔断状态。
  - 参数 `action`: 可选 `clear`（清除当前熔断状态）。
  - 说明：无参数时显示熔断机制配置和当前状态；传入 `clear` 可手动解除熔断。

- 【默认不开启】**`bourse.test.price [ticks]`**
  - 开发测试：推进价格更新若干次并返回当前价格。
  - 参数 `ticks`: 推进次数，默认 1，最大 500。
  - 需要在配置中启用 `enableDebug` 才可使用。

- 【默认不开启】**`bourse.test.run <ticks> [step]`**
  - 开发测试：按虚拟时间推进并统计价格分布。
  - 参数 `ticks`: 推进步数；`step`: 每步秒数（默认120秒）。
  - 需要在配置中启用 `enableDebug` 才可使用。

- 【默认不开启】**`bourse.test.manualThenAuto <target> [hours] [ticks]`**
  - 开发测试：测试手动调控后切回自动的连续性。
  - 需要在配置中启用 `enableDebug` 才可使用。

## 💡 常见问题

**Q：Alpha版本有什么区别？**

A：本插件在发布一个稳定版之前会进行测试，但是股票的走向和时间有关，即使通过开发调试，也难以测试出稳定的结果。因此，在新版本开发出来后（尤其是*算法*上的更新），我不确定是否存在非致命但影响体验的漏洞。

Alpha版本就是在新版本稳定之前的**过渡版**，它们具备了一些没有验证的新功能等更新，但与之一同的是未知的bug。如需使用Alpha版本，请备份数据库和配置文件，防止以外发生。

---

**Q: 为什么买了股票没有立刻到账？**

A: 本插件设计了基于交易金额的动态冻结机制。交易额越大，冻结时间越长（可配置）。请使用 `stock.my` 查看剩余解冻时间。

---

**Q: 股价是如何波动的？（2.0.0 算法升级）**

A: 股价采用 **"智能期望模型"** 驱动，更贴近真实博弈：

1. **宏观漂移 (Drift)**：价格总是倾向于向"宏观目标价"回归。
2. **形态博弈 (Pattern Gaming)**：
   - 系统内置了 **25种** K线形态（如：`bullish_three_soldiers` 红三兵, `bearish_three_crows` 黑三鸦, `neutral_converging` 收敛三角）。
   - **智能选择**：每隔一段时间，系统会计算当前价与目标价的**偏离度 (Deviation)**。
   - 如果当前价**严重低于**目标价，系统选中**看涨形态**的概率会大幅提升；反之则倾向于看跌形态。
3. **动态波动率**：开盘与收盘时段波动率高，午盘平稳（U型曲线）。
4. **随机游走**：叠加几何布朗运动噪音，模拟市场不可预测的随机性。

## 🔧 配置项

可以在控制台插件配置页进行设置：

### 基础设置

- **currency**: 货币单位名称（默认：`信用点`）。
- **stockName**: 股票名称（默认：`Koishi股份`）。
- **initialPrice**: 股票初始价格（默认：`1200`）。
- **maxHoldings**: 单人最大持仓限制（默认：`100000`）。

### 交易时间

- **openHour**: 每日开市时间（小时，0-23，默认 `8` 点）。
- **closeHour**: 每日休市时间（小时，0-23，默认 `23` 点）。

### 股市开关

- **marketStatus**: 股市总开关，可选 `open` (强制开启)、`close` (强制关闭)、`auto` (自动按时间)。

### 冻结机制

- **freezeCostPerMinute**: 每多少货币金额计为1分钟冻结时间（默认 `100`）。
- **minFreezeTime**: 最小冻结时间（分钟，默认 `10`）。
- **maxFreezeTime**: 最大冻结时间（分钟，默认 `1440` 即24小时）。

### 手续费与精度

- **sellFeeTiers**: 卖出手续费分档列表（默认 `[{ minAmount: 1, feePercent: 0 }]`）。
  - **minAmount**: 起始股数（含）。
  - **feePercent**: 手续费比例（%）。
- **precisionInteger**: 是否启用整数精度（默认 `false`）。
- **sellPriceDeduction**: 卖出时的价格扣减（默认 `1`，实际成交价 = 当前价 - 此值）。
- **buyPriceAddition**: 买入时的价格加价（默认 `1`，实际成交价 = 当前价 + 此值）。

### 熔断机制

- **circuitBreakerEnabled**: 是否启用熔断机制（默认 `false`）。
- **circuitBreakerThreshold**: 熔断触发阈值（日跌幅百分比，默认 `0.15` 即跌 15% 触发）。
- **circuitBreakerDuration**: 熔断持续时间（分钟，默认 `30`）。
- **circuitBreakerExpectation**: 熔断后期望模式（`rebound` 回弹 / `random` 随机 / `flat` 持平，默认 `rebound`）。

### 宏观调控高级设置

- **fixedUpdateTime**: 是否固定宏观目标的更新时间（默认 `false`）。
- **fixedUpdateHour**: 固定更新时间（小时，0-23，默认 `9`）。仅在 `fixedUpdateTime` 为 `true` 时生效。
- **biasMax**: 宏观期望上下偏倚的最大值（默认 `0.45`）。

### 分红机制

- **dividendIntervalDays**: 分红结算周期（天，默认 `7`）。
- **maxDividendRate**: 最大分红期望利润率（0-1，默认 `0.15`，超出部分用于除息而非派发）。

### 分红播报

- **dividendBroadcastChannels**: 分红播报的频道/群聊 ID 列表（支持 `onebot:123` 或 `123`）。

### 新闻播报机制

- **newsDeviationThreshold**: 触发新闻的偏离度阈值（默认 `0.15`，例如 `0.15` 表示偏离 15% 以上触发）。
- **broadcastChannels**: 播报新闻的频道/群聊 ID 列表（为空则仅后台日志，不发送群消息）。
- **positiveNews**: 利好新闻列表（表格配置）。
- **negativeNews**: 利空新闻列表（表格配置）。
  - **text**: 新闻文本，可使用 `{stockName}` 作为股票名称占位符。
  - **weight**: 权重（整数，最小 `1`，数值越大越容易被选中）。

### 开发者选项

- **enableDebug**: 是否启用调试模式（默认 `false`）。开启后可使用 `bourse.test.*` 系列调试指令。

### 配置示例

```yaml
sellFeeTiers:
  - minAmount: 1
    feePercent: 0.6
  - minAmount: 200
    feePercent: 0.3

newsDeviationThreshold: 0.15
broadcastChannels:
  - "123456789"
positiveNews:
  - text: "【财经快讯】{stockName} 宣布取得重大技术突破，预期利润大增！"
    weight: 3
  - text: "【市场异动】神秘巨头入局，{stockName} 获大额资本注资！"
    weight: 1
negativeNews:
  - text: "【黑天鹅】{stockName} 遭遇大规模不可抗力打击，市场恐慌情绪蔓延！"
    weight: 2
  - text: "【行业悲报】{stockName} 最新季度财报严重不及预期，高管集体减持！"
    weight: 1
```

## 📝 更新日志

详细的更新日志请查看 [CHANGELOG.md](./CHANGELOG.md)。

## 🙏 第三方资源/致谢

- Roboto Mono 字体（SIL OPEN FONT LICENSE Version 1.1）：[字体链接](https://fonts.google.com/specimen/Roboto+Mono)

---

**开发者**: BYWled
**仓库**: `koishi-plugin-monetary-bourse`

萌新编写，部分借助了AI的力量，若有纰漏，还望海涵QwQ
