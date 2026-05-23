# 家电耗电 / 电池续航 / 太阳能尺寸免费工具站需求分析文档

日期：2026-05-22

方向：Appliance Energy Cost / Battery Runtime / Inverter / Small Solar Sizing Calculator

目标：做一个面向家庭用户、租房者、RV/露营用户、便携电源购买者、小型备电用户和轻度 DIY solar 用户的英文免费工具站。核心不是做“电工设计工具”或“屋顶太阳能报价平台”，而是做一组低敏感、无需登录、即时估算、可分享、可复用、可解释公式、可扩展长尾内容的 energy calculator hub。

---

## 1. 结论先行

建议做，而且是当前候选中最优先的 AdSense 免费工具站方向之一。

推荐定位：

> Energy calculator hub for appliance running cost, watts to kWh, battery runtime, inverter sizing, portable power stations, RV power, and small solar planning.

不要一开始做：

- 专业电气安装设计
- NEC/code-grade wire size、breaker size、transfer switch、service panel load calculation
- 屋顶并网太阳能完整设计和财务回报承诺
- 家庭全屋备用电系统最终方案
- 医疗设备断电保障承诺
- 电池安全、BMS、串并联保护、保险丝、接地的最终判断
- 需要用户上传电费账单或家庭地址的工具
- 需要登录电力公司、太阳能报价平台或设备账号的工具

第一版应该做：

1. Watts to kWh Calculator
2. Appliance Running Cost Calculator
3. Electricity Cost Calculator
4. Battery Runtime Calculator
5. Portable Power Station Runtime Calculator
6. Inverter Size Calculator
7. Solar Panel Size Calculator for Small Loads
8. Battery Bank Size Calculator
9. RV / Camping Power Calculator
10. Backup Power Load Calculator
11. AC Running Cost Calculator
12. Refrigerator Running Cost Calculator

这个方向适合 AdSense 的核心原因：

- 用户已经在搜这些工具：`watts to kWh calculator`、`appliance running cost calculator`、`battery runtime calculator`、`portable power station runtime calculator`、`inverter size calculator`、`solar panel size calculator`、`rv solar calculator`、`backup power calculator`。
- 输入低敏感：watts、hours、electricity rate、battery Wh、battery Ah、voltage、inverter efficiency、peak sun hours，不需要隐私资料。
- 结果即时：kWh、日/月/年电费、电池续航、所需电池容量、逆变器瓦数、太阳能板瓦数、充电时间。
- 可重复使用：每个电器、每次露营、每个备电场景、每次购买便携电源/电池/太阳能板前都可能重新算。
- 20+ 长尾页非常自然，而且不是薄内容：每个电器、每个场景、每种电池、每种太阳能/备电问题都能写公式、例子、注意事项和产品导流。
- 变现路径强：便携电源、太阳能板、电池、逆变器、功率计、智能插座、节能插座、RV 设备、camping gear、home backup power、节能家电。

最大风险：

- 不能把工具做成电气安装建议，否则涉及安全和法规。
- 电池续航和太阳能发电受效率、温度、负载波动、天气、遮挡、老化影响，必须强调估算。
- 医疗设备如 CPAP 可以有搜索量，但不能承诺生命安全保障；这类页面要谨慎放到后期。
- 太阳能 sizing 容易被用户误解为完整系统设计，MVP 只做小负载/便携/离网初步估算。

最终判断：7/7 可以做。第一版优先做“家电成本 + 电池续航 + 小型备电/太阳能”的工具矩阵，不做专业安装、并网设计和安全承诺。

---

## 2. 调研依据

### 2.1 官方/高可信来源

- 美国能源部说明，用户可以通过 EnergyGuide 标签、插座式用电监测器、手动公式和全屋监测系统估算家电用电量与成本。该页面给出的核心公式是 `(Wattage × Hours Used Per Day) ÷ 1000 = Daily kWh`，年成本为 `annual kWh × utility rate`。来源：https://www.energy.gov/energysaver/estimating-appliance-and-home-electronic-energy-use
- 美国能源部还提醒，冰箱等设备并非一直以最大功率运行，估算时应考虑实际运行时间或 duty cycle；设备铭牌上的 watts 往往是最大功率。来源：https://www.energy.gov/energysaver/estimating-appliance-and-home-electronic-energy-use
- 美国能源部 standby power 页面说明，设备看似关闭时也可能耗电，standby power 可成为产品能耗的重要组成部分；IEC 62301 用于低功耗模式测量。来源：https://www.energy.gov/cmei/femp/measuring-standby-power
- 美国能源部 air conditioning 页面说明，美国 88% 家庭有空调，空调用电约占美国家庭电力使用 12%，且成本因地区变化。该页面也提醒空调选型和效率会影响用电。来源：https://www.energy.gov/energysaver/air-conditioning
- EIA Electricity Data Browser 提供电力价格、销售、收入等公开数据；美国能源部的家电用电页面也引用 EIA Average Retail Price of Electricity 作为电价来源。来源：https://www.eia.gov/electricity/data/browser/
- ENERGY STAR Product Finder 提供经过 ENERGY STAR 认证产品的能耗和效率信息，可作为家电能耗参考入口。来源：https://www.energystar.gov/productfinder/
- PVWatts Calculator 说明其用于估算 grid-connected photovoltaic systems 的发电量，面向 homeowners、small building owners、installers 和 manufacturers 做潜在 PV installation 性能估算。来源：https://pvwatts.nrel.gov/
- PVWatts 页面同时强调模型结果基于历史天气数据和假设，且模型不提供支持/咨询/保证。这对本站的太阳能估算边界非常重要：只能做估算，不能承诺实际发电量。来源：https://pvwatts.nrel.gov/
- Samlex inverter FAQ 说明逆变器选型要同时考虑 running power 和 starting surge power，压缩机、泵、电机类设备启动功率可能明显高于运行功率。来源：https://samlexamerica.com/resources-support/faq/inverters-general-information/
- Google AdSense 政策要求不能诱导点击，不能把广告放到误导位置，页面不能只是为了展示广告而存在。来源：https://support.google.com/adsense/answer/48182?hl=en
- Google Search helpful content 文档强调内容应面向用户、提供实质帮助、来源和可信度，不应主要为了搜索排名批量制造低价值内容。来源：https://developers.google.com/search/docs/fundamentals/creating-helpful-content

### 2.2 搜索和 autocomplete 信号

本地抓取 Google autocomplete 后，能源方向出现了 75 条相关长尾建议，代表用户确实在用这些表达搜索。输出文件：

`D:\桌面\project\project4\tools\seo-lite\outputs\energy_suggestions.csv`

典型长尾：

- `watts to kwh calculator solar`
- `watts to kwh cost calculator`
- `1000 watts to kwh calculator`
- `appliance running cost calculator uk`
- `fridge running cost calculator`
- `battery runtime calculator wh`
- `battery runtime calculator lifepo4`
- `battery runtime calculator watts 12v`
- `portable power station run time calculator`
- `inverter size calculator with battery`
- `inverter size calculator solar`
- `inverter sizing calculator for home`
- `solar panel size calculator 12v`
- `solar panel sizing calculator xls`
- `rv solar calculator excel`
- `camper solar calculator`
- `backup generator calculator`
- `battery backup power calculator`
- `home backup power calculator`

结论：用户不是只搜一个泛泛的 `energy calculator`，而是在具体任务前搜索：

- 这个电器一个月要花多少钱？
- 这个电池能跑多久？
- 这个便携电源能不能带动冰箱/CPAP/路由器？
- 需要多大的逆变器？
- 露营/RV 需要多少太阳能板和电池？
- 停电备电需要多大电池或发电机？

### 2.3 竞品/替代方案观察

竞品大致分为六类：

1. Watts to kWh / electricity cost 单页工具
   - 例：WattsToKwh 提供 watts to kWh、bill estimator、appliance cost、state electricity rates、fridge/AC/space heater guide。
   - 优点：证明搜索需求强。
   - 缺口：这类站常偏单点，电池续航、便携电源、RV solar、backup power 组合不够完整。
   - 来源：https://www.wattstokwh.com/

2. Appliance running cost 工具
   - 例：VoltFlow appliance energy calculator 支持选择常见电器、输入时长和电价，输出运行成本，并解释 duty cycle。
   - 优点：页面有公式和 worked example。
   - 缺口：家电成本与电池/太阳能/备电没有串成一条路径。
   - 来源：https://www.voltflow.net/appliance-energy-calculator

3. Battery / solar / electrical calculator hub
   - 例：VoltCalcs 做了 free battery, solar & electrical calculators。
   - 优点：方向被验证。
   - 缺口：仍可用更清晰的信息架构、更好的长尾页、更强的家电场景和购物前页面切入。
   - 来源：https://voltcalcs.com/

4. RV / van solar 专用工具
   - 例：Van Solar Calculator 提供 van life/off-grid battery & solar calculator。
   - 优点：场景强，用户愿意输入多个负载。
   - 缺口：垂直于 van/RV，不覆盖普通家电电费、便携电源和家庭备电。
   - 来源：https://vansolarcalculator.com/

5. Solar sizing / PV estimate 工具
   - 例：PVWatts 是权威 PV 发电估算工具。
   - 优点：可信度高。
   - 缺口：对于普通用户“一个冰箱/露营/小屋/备用电”问题过重，用户需要更轻的前置计算。
   - 来源：https://pvwatts.nrel.gov/

6. 品牌自带 runtime calculator
   - 便携电源、电池、逆变器品牌常提供自己的 runtime 或 sizing guide。
   - 优点：转化强。
   - 缺口：品牌工具通常偏向自家产品，不适合跨品牌比较，也不利于 SEO 内容矩阵。

竞品启发：

- 不要只做 `watts × hours ÷ 1000` 的薄工具。
- 要把“家电用电成本”和“电池/太阳能/备电购买前判断”串起来。
- 页面要允许用户从低门槛问题进入：电费、续航、逆变器、太阳能板。
- 每个工具都要输出可行动结果：月成本、年成本、所需 Wh、所需 Ah、所需 panel watts、所需 inverter continuous/surge watts。
- 长尾页面可以比竞品更具体：`how long will a 1000Wh power station run a fridge`、`how much does it cost to run a 1500W heater for 8 hours`、`what size solar panel for a 12V fridge`。

---

## 3. 7 个门槛问题

| 问题 | 判断 | 说明 |
|---|---|---|
| 用户是否已经在搜这个工具？ | 通过 | `watts to kWh calculator`、`appliance running cost calculator`、`battery runtime calculator`、`inverter size calculator`、`solar panel size calculator`、`rv solar calculator`、`backup power calculator` 都有公开搜索结果和 autocomplete 长尾。 |
| 前 10 个搜索结果有没有弱页面？ | 部分通过 | 头部词有成熟工具和品牌站，但仍有大量独立小站、单页工具、内容薄页、品牌偏置工具；机会在 appliance + runtime + scenario 长尾，不是硬抢所有头词。 |
| 能不能做 20+ 高质量长尾页？ | 通过 | 可按电器、功率、使用时长、电价、地区、便携电源容量、电池类型、RV/露营/备电场景、太阳能板瓦数拆出大量页面。 |
| 输入是否低敏感、无需登录？ | 通过 | 输入 watts、hours、kWh rate、battery Wh、Ah、voltage、efficiency、peak sun hours，不涉及身份、地址、账单、设备账号。 |
| 工具结果是否即时、可分享、可复用？ | 通过 | 所有公式都可即时计算；结果可复制、分享 URL、导出 CSV；用户会针对不同电器和不同设备反复使用。 |
| 页面是否能提供足够出版价值，不只是工具壳？ | 通过 | 可解释 watts/kWh/Wh/Ah、duty cycle、standby power、inverter efficiency、surge watts、DoD、solar loss、peak sun hours、worked examples。 |
| 广告不赚钱时是否还有 affiliate / 模板 / 导流路径？ | 通过 | 便携电源、太阳能板、电池、逆变器、智能插座、功率计、节能插座、RV 设备、家电、能源监测器均可延伸。 |

结论：7/7 可以做，但必须把安全边界写清楚。该站是估算和购买前判断工具，不是电气设计、太阳能安装或生命安全保障工具。

---

## 4. 目标用户

### 4.1 主要用户

1. 普通家庭用户
   - 痛点：不知道某个电器一天/月/年到底花多少钱。
   - 搜索词：`how much does it cost to run a space heater`, `fridge running cost calculator`, `watts to kwh cost calculator`。
   - 需要结果：日/月/年 kWh 和成本，是否值得换节能设备。

2. 租房者和预算敏感用户
   - 痛点：电费上涨，不知道哪些设备最耗电。
   - 搜索词：`appliance electricity cost calculator`, `how much electricity does a TV use`, `1500 watt heater cost per hour`。
   - 需要结果：低门槛估算、设备对比、节省建议。

3. 便携电源购买者
   - 痛点：不知道 300Wh、500Wh、1000Wh、2000Wh 能跑多久。
   - 搜索词：`how long will a 1000wh power station run a fridge`, `portable power station run time calculator`。
   - 需要结果：按负载、效率、DoD 估算 runtime，并看到“启动浪涌”提醒。

4. RV / vanlife / camping 用户
   - 痛点：需要估算冰箱、灯、风扇、路由器、笔记本、泵、加热毯的日耗电和太阳能需求。
   - 搜索词：`rv solar calculator`, `camper solar calculator`, `12v fridge battery runtime`。
   - 需要结果：每日 Wh、所需电池 Ah、所需太阳能板瓦数、充电时间。

5. 家庭停电备电用户
   - 痛点：想知道冰箱、路由器、灯、手机、sump pump 等能撑多久。
   - 搜索词：`backup power calculator`, `battery backup power calculator`, `what size inverter for refrigerator`。
   - 需要结果：负载清单、总运行瓦数、启动瓦数提醒、电池容量和逆变器估算。

6. 小型离网/小屋/棚屋用户
   - 痛点：想为少量 LED、风扇、充电器、路由器、小冰箱配置简单 solar。
   - 搜索词：`solar panel size calculator 12v`, `small solar system calculator`, `solar panel size calculation formula`。
   - 需要结果：日耗电、panel watts、battery capacity、charge time、loss assumptions。

### 4.2 非目标用户

- 正在做正式电气施工、配电箱、断路器、电线、接地、并网许可的人。
- 想要完整 rooftop solar quote、net metering、tax credit、financing、permit design 的人。
- 需要医疗设备应急供电安全保证的人。
- 需要商业设施、工业负载、三相电、数据中心、机房 UPS 设计的人。
- 需要精确到品牌型号老化曲线、电池 BMS、温度补偿、最大充放电倍率的人。

这些用户应咨询电工、太阳能安装商、设备厂商、医疗专业人士或工程顾问。

---

## 5. 网站定位

推荐英文定位：

> Free calculators for electricity cost, appliance energy use, battery runtime, inverter sizing, and small solar planning.

中文解释：

这是一个帮助用户在购买、使用和备电规划前快速估算能耗和续航的工具站。用户输入电器功率、使用时间、电价、电池容量、逆变器效率和太阳能条件，网站即时输出电费、续航、所需电池、所需太阳能板和基本风险提醒。

不要定位成：

- electrician calculator
- solar installer design software
- emergency medical backup planner
- whole-home electrical load calculator
- code compliance calculator
- professional PV design platform

推荐品牌表达：

- Know how much power you need before you buy.
- Estimate appliance cost, battery runtime, and small solar size in seconds.
- Practical power calculators for homes, RVs, camping, and backup power.

独立性声明：

> This site provides educational estimates only. It does not replace a licensed electrician, solar installer, product manual, local electrical code, or medical backup-power planning. Always verify with your device label, manufacturer documentation, and qualified professionals for safety-critical uses.

---

## 6. 到底该做什么内容

这个站应该做成三层内容矩阵，而不是一个单页电费计算器。

### 6.1 第一层：家电耗电和电费

目标：吃下最大众、低风险、搜索量最宽的入口。

核心问题：

- 多少 watts 等于多少 kWh？
- 这个电器运行一小时/一天/月/年花多少钱？
- 空调、冰箱、取暖器、电脑、电视、洗衣机、烘干机耗电多少？
- standby power 一年花多少钱？

应做工具：

- Watts to kWh Calculator
- kWh Cost Calculator
- Appliance Running Cost Calculator
- Standby Power Cost Calculator
- Appliance Wattage Lookup
- AC Running Cost Calculator
- Refrigerator Running Cost Calculator
- Space Heater Running Cost Calculator

出版价值：

- 解释 watts、kilowatts、kWh、Wh 的区别。
- 解释 nameplate wattage 和实际平均功率的区别。
- 解释 duty cycle，尤其是冰箱、空调、除湿机。
- 解释电价、税费、固定费和账单差异。
- 给出 worked examples。
- 提供常见电器 wattage range，但必须允许用户覆盖。

### 6.2 第二层：电池续航和便携电源

目标：承接购买前高商业意图搜索。

核心问题：

- 1000Wh 便携电源能跑冰箱多久？
- 12V 100Ah 电池能带 100W 负载多久？
- LiFePO4 和 lead-acid 可用容量有什么区别？
- 逆变器效率会损耗多少？
- 哪些设备有启动浪涌？

应做工具：

- Battery Runtime Calculator
- Portable Power Station Runtime Calculator
- Battery Ah to Wh Converter
- Battery Bank Size Calculator
- Inverter Size Calculator
- Inverter Efficiency Loss Calculator
- Backup Power Load Calculator

出版价值：

- 解释 Wh、Ah、V 的关系。
- 解释 depth of discharge、usable capacity、battery chemistry。
- 解释 inverter efficiency。
- 解释 running watts 和 surge watts。
- 解释为什么冰箱、空调、泵、电机类设备启动时需要更大逆变器。
- 提供“常见容量能跑多久”的示例表，但强调估算。

### 6.3 第三层：小型太阳能 / RV / 露营 / 备电

目标：把电池续航用户导向 solar panel、battery、inverter、portable power station affiliate。

核心问题：

- 每天用 1 kWh，需要多大太阳能板？
- RV 需要多少太阳能板和电池？
- 12V 冰箱需要多大电池和太阳能板？
- 100W / 200W / 400W solar panel 一天能发多少电？
- 1000Wh power station 用 200W solar panel 多久充满？

应做工具：

- Solar Panel Size Calculator
- Solar Charge Time Calculator
- RV Solar Calculator
- Camping Power Calculator
- Small Cabin Solar Calculator
- Backup Power Solar Calculator

出版价值：

- 解释 peak sun hours。
- 解释 panel wattage 不等于全天输出。
- 解释 charge controller、battery charging loss、inverter loss。
- 解释天气、遮挡、角度、温度、季节会改变结果。
- 推荐用户用 PVWatts 或当地安装商做正式 solar 估算。

### 6.4 第四层：模板、清单和对比页

这些页面是非广告变现的基础。

可做：

- Appliance wattage worksheet
- Home backup power checklist
- RV solar load worksheet
- Portable power station comparison spreadsheet
- Battery runtime table generator
- Electricity cost by state guide
- Off-grid load planning worksheet

这些页面可以用于：

- 邮件订阅
- 免费模板下载
- affiliate 商品列表
- 后续付费模板包
- 导流到品牌/电商/家居产品

---

## 7. MVP 范围

### 7.1 MVP 必做工具

1. Watts to kWh Calculator
   - 输入：watts、hours、days per week、electricity rate。
   - 输出：kWh per use、daily kWh、monthly kWh、yearly kWh、cost。
   - 目标关键词：`watts to kwh calculator`、`watts to kwh cost calculator`。

2. Appliance Running Cost Calculator
   - 输入：appliance preset、custom watts、hours/day、duty cycle、electricity rate、days/month。
   - 输出：daily/monthly/yearly cost、kWh、comparison。
   - 目标关键词：`appliance running cost calculator`、`appliance electricity cost calculator`。

3. Battery Runtime Calculator
   - 输入：battery Wh 或 Ah+V、load watts、inverter efficiency、usable capacity / DoD。
   - 输出：runtime hours、usable Wh、losses、warning notes。
   - 目标关键词：`battery runtime calculator`、`battery runtime calculator watts`、`battery runtime calculator lifepo4`。

4. Portable Power Station Runtime Calculator
   - 输入：power station Wh、device watts、AC/DC mode、efficiency、duty cycle、surge warning。
   - 输出：estimated runtime、recommended reserve、example devices。
   - 目标关键词：`portable power station run time calculator`。

5. Inverter Size Calculator
   - 输入：loads list、running watts、surge watts 或 device type、simultaneous usage、safety margin。
   - 输出：minimum continuous watts、surge watts、recommended inverter class。
   - 目标关键词：`inverter size calculator`、`what size inverter for refrigerator`。

6. Solar Panel Size Calculator
   - 输入：daily Wh/kWh target、peak sun hours、system efficiency、days of autonomy optional。
   - 输出：recommended panel watts、daily production estimate、charge time estimate。
   - 目标关键词：`solar panel size calculator`、`solar panel size calculator 12v`。

7. RV / Camping Power Calculator
   - 输入：load list with device, watts, hours/day, AC/DC, days off-grid。
   - 输出：daily Wh、battery capacity、solar watts、inverter estimate。
   - 目标关键词：`rv solar calculator`、`camper solar calculator`。

8. Backup Power Calculator
   - 输入：critical loads、runtime target、battery type、AC/DC mode、inverter efficiency。
   - 输出：battery Wh/Ah needed、inverter size、load priority.
   - 目标关键词：`backup power calculator`、`battery backup power calculator`。

### 7.2 MVP 必做内容页

第一批 24 个页面：

1. `/watts-to-kwh-calculator/`
2. `/appliance-running-cost-calculator/`
3. `/electricity-cost-calculator/`
4. `/battery-runtime-calculator/`
5. `/portable-power-station-runtime-calculator/`
6. `/inverter-size-calculator/`
7. `/solar-panel-size-calculator/`
8. `/rv-solar-calculator/`
9. `/backup-power-calculator/`
10. `/refrigerator-running-cost-calculator/`
11. `/space-heater-running-cost-calculator/`
12. `/ac-running-cost-calculator/`
13. `/how-long-will-a-1000wh-power-station-run-a-fridge/`
14. `/how-long-will-a-100ah-battery-run-a-fridge/`
15. `/what-size-inverter-for-a-refrigerator/`
16. `/what-size-solar-panel-to-charge-a-12v-battery/`
17. `/100w-vs-200w-vs-400w-solar-panel-output/`
18. `/watts-vs-kwh-vs-wh/`
19. `/ah-to-wh-calculator/`
20. `/kwh-to-watts-calculator/`
21. `/standby-power-cost-calculator/`
22. `/rv-solar-load-worksheet/`
23. `/home-backup-power-checklist/`
24. `/appliance-wattage-chart/`

### 7.3 MVP 必做能力

- 全部计算可在浏览器本地完成。
- 无登录、无账号、无账单上传。
- 输入支持 imperial/metric 但能耗单位以 W、Wh、kWh 为主。
- 电价默认可手动输入；美国州均价作为可选预设，必须显示来源和更新时间。
- 常见电器 wattage presets 可编辑。
- 负载清单支持增加/删除设备。
- 输出可复制、分享 URL、下载 CSV。
- 每页显示公式、假设、限制和来源。
- 所有电气/太阳能/备电页面有安全免责声明。

---

## 8. 第一版不做的功能

1. 不做 wire gauge / breaker / fuse / cable length calculator
   - 原因：涉及电气安全和 code，错误后果严重。

2. 不做 whole-home electrical load calculation
   - 原因：需要 panel、branch circuit、HVAC、appliance、local code 和专业判断。

3. 不做 rooftop solar quote
   - 原因：需要屋顶、遮挡、方位、许可、电价、net metering、税收、融资、当地安装商。

4. 不做 medical backup guarantee
   - 原因：CPAP、oxygen concentrator 等医疗设备不能用普通估算工具承诺安全。

5. 不做 battery pack design
   - 原因：串并联、BMS、热管理、保险丝和充放电倍率有安全风险。

6. 不做电费账单 OCR / 上传
   - 原因：账单包含地址、账号、用电历史，第一版不需要敏感数据。

7. 不做自动品牌推荐
   - 原因：早期应先验证工具流量和用户意图，避免变成薄 affiliate 页。

8. 不做实时电价 API
   - 原因：地区复杂，MVP 让用户手动输入电价，后续再考虑 EIA/API。

---

## 9. 信息架构

推荐 URL 结构：

```text
/
/watts-to-kwh-calculator/
/appliance-running-cost-calculator/
/electricity-cost-calculator/
/battery-runtime-calculator/
/portable-power-station-runtime-calculator/
/inverter-size-calculator/
/solar-panel-size-calculator/
/rv-solar-calculator/
/backup-power-calculator/
/standby-power-cost-calculator/
/appliances/refrigerator-running-cost-calculator/
/appliances/space-heater-running-cost-calculator/
/appliances/ac-running-cost-calculator/
/appliances/tv-running-cost-calculator/
/appliances/gaming-pc-running-cost-calculator/
/battery/ah-to-wh-calculator/
/battery/how-long-will-a-100ah-battery-run-a-fridge/
/power-stations/how-long-will-a-1000wh-power-station-run-a-fridge/
/inverters/what-size-inverter-for-a-refrigerator/
/solar/what-size-solar-panel-to-charge-a-12v-battery/
/solar/100w-vs-200w-vs-400w-solar-panel-output/
/rv/rv-solar-load-worksheet/
/backup/home-backup-power-checklist/
/guides/watts-vs-kwh-vs-wh/
/guides/running-watts-vs-surge-watts/
/guides/battery-depth-of-discharge/
/guides/peak-sun-hours-explained/
/templates/appliance-wattage-worksheet/
```

导航结构：

- Calculators
  - Electricity Cost
  - Battery Runtime
  - Portable Power Stations
  - Inverter Size
  - Solar Size
  - RV & Camping
  - Backup Power
- Appliances
  - Refrigerator
  - Air Conditioner
  - Space Heater
  - TV
  - Computer
  - Dehumidifier
  - Dryer
- Guides
  - Watts/kWh/Wh/Ah
  - Duty Cycle
  - Surge Watts
  - Battery DoD
  - Peak Sun Hours
- Templates
  - Appliance wattage worksheet
  - RV solar load worksheet
  - Backup power checklist

关键原则：

- 首页是工具入口，不是营销落地页。
- 每个页面第一屏直接可计算。
- 工具页和 guide 页互链。
- Appliance 页导向电池/备电页。
- Battery 页导向 solar / inverter / portable power station 页。
- Affiliate 入口只在结果后和 guide 中自然出现，不影响工具可信度。

---

## 10. SEO 内容矩阵

### 10.1 核心词

- watts to kWh calculator
- kWh cost calculator
- electricity cost calculator
- appliance running cost calculator
- battery runtime calculator
- portable power station runtime calculator
- inverter size calculator
- solar panel size calculator
- RV solar calculator
- backup power calculator

### 10.2 第一批长尾词 60 个

1. `watts to kwh calculator`
2. `watts to kwh cost calculator`
3. `1000 watts to kwh calculator`
4. `1500 watts to kwh cost`
5. `kwh to watts calculator`
6. `appliance running cost calculator`
7. `appliance electricity cost calculator`
8. `fridge running cost calculator`
9. `refrigerator running cost per month`
10. `space heater running cost calculator`
11. `1500 watt heater cost per hour`
12. `air conditioner running cost calculator`
13. `portable ac electricity cost calculator`
14. `tv electricity cost calculator`
15. `gaming pc electricity cost calculator`
16. `standby power cost calculator`
17. `phantom load calculator`
18. `battery runtime calculator`
19. `battery runtime calculator watts`
20. `battery runtime calculator wh`
21. `battery runtime calculator ah`
22. `battery runtime calculator lifepo4`
23. `battery runtime calculator 12v`
24. `100ah battery runtime calculator`
25. `how long will a 100ah battery run a fridge`
26. `how long will a 200ah battery last`
27. `portable power station runtime calculator`
28. `how long will a 1000wh power station run a fridge`
29. `how long will a 500wh power station last`
30. `power station runtime calculator CPAP`
31. `inverter size calculator`
32. `inverter size calculator with battery`
33. `what size inverter for refrigerator`
34. `what size inverter for microwave`
35. `inverter wattage calculator`
36. `running watts vs surge watts`
37. `solar panel size calculator`
38. `solar panel size calculator 12v`
39. `solar panel size calculation formula`
40. `what size solar panel to charge 12v battery`
41. `how long to charge battery with solar panel`
42. `100 watt solar panel output per day`
43. `200 watt solar panel output per day`
44. `400 watt solar panel output per day`
45. `rv solar calculator`
46. `rv solar panel calculator`
47. `rv solar battery calculator`
48. `camper solar calculator`
49. `motorhome solar calculator`
50. `rv solar calculator excel`
51. `backup power calculator`
52. `battery backup power calculator`
53. `home backup power calculator`
54. `backup generator calculator`
55. `ups backup power calculator`
56. `battery backup for router calculator`
57. `how much battery backup do I need`
58. `appliance wattage chart`
59. `watts vs watt hours`
60. `amp hours to watt hours calculator`

### 10.3 第一批内容标题

1. Watts to kWh Calculator: Convert Power Use to Energy Cost
2. Appliance Running Cost Calculator: Estimate Daily, Monthly, and Yearly Electricity Cost
3. Battery Runtime Calculator: How Long Will Your Battery Last?
4. Portable Power Station Runtime Calculator
5. Inverter Size Calculator: Running Watts and Surge Watts
6. Solar Panel Size Calculator for Small Loads
7. RV Solar Calculator: Battery, Panel, and Daily Load
8. Backup Power Calculator for Essential Loads
9. Refrigerator Running Cost Calculator
10. Space Heater Running Cost Calculator
11. AC Running Cost Calculator
12. Standby Power Cost Calculator
13. How Long Will a 1000Wh Power Station Run a Refrigerator?
14. How Long Will a 100Ah Battery Run a 12V Fridge?
15. What Size Inverter Do I Need for a Refrigerator?
16. What Size Solar Panel Do I Need to Charge a 12V Battery?
17. 100W vs 200W vs 400W Solar Panel Output
18. Watts vs kWh vs Wh: What They Mean
19. Ah to Wh Calculator: Battery Capacity Explained
20. Running Watts vs Surge Watts

### 10.4 可批量生成的页面类型

- 电器页：fridge、freezer、space heater、AC、portable AC、TV、gaming PC、laptop、microwave、coffee maker、dehumidifier、pool pump。
- 容量页：300Wh、500Wh、1000Wh、2000Wh power station；50Ah、100Ah、200Ah battery。
- 负载页：50W、100W、200W、500W、1000W load runtime。
- 太阳能板页：100W、200W、400W、800W panel output。
- 场景页：RV、camper、camping、vanlife、small cabin、router backup、fridge backup、storm outage。
- 公式页：W to kWh、Wh to Ah、Ah to Wh、battery runtime、solar charge time、inverter sizing。
- 模板页：load worksheet、appliance wattage chart、backup checklist、RV solar spreadsheet。

### 10.5 中文/英文是否都做

第一版只做英文。

原因：

- 英文搜索量、AdSense 单价和 affiliate 产品空间更强。
- 美国/加拿大/英国/澳洲等英语市场对便携电源、RV、solar、backup power 搜索需求明显。
- 中文可以后续做，但不建议一开始双语维护电价、单位和电器数据。

---

## 11. 功能需求

### 11.1 通用输入组件

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| Device name | text/select | Refrigerator | 电器名称，可自定义 |
| Running watts | number | 150 | 运行功率 |
| Surge watts | number | optional | 启动功率，可选 |
| Hours per day | number | 8 | 每日运行时长 |
| Days per week | number | 7 | 每周使用天数 |
| Duty cycle | percent | 100% 或 preset | 实际平均运行比例 |
| Electricity rate | number | manual | 用户电价 |
| Battery Wh | number | optional | 电池/便携电源容量 |
| Battery Ah | number | optional | 电池 Ah |
| Battery voltage | number | 12 | 电池标称电压 |
| Usable capacity | percent | 80% | 可用容量/DoD |
| Inverter efficiency | percent | 90% | AC 逆变损耗 |
| Solar panel watts | number | optional | 太阳能板额定瓦数 |
| Peak sun hours | number | 4 | 峰值日照小时 |
| System efficiency | percent | 75% | 太阳能系统综合效率 |

### 11.2 通用输出组件

所有工具应尽量输出：

- Wh per use
- kWh per day
- kWh per month
- kWh per year
- cost per hour
- cost per day
- cost per month
- cost per year
- usable battery Wh
- estimated runtime
- inverter continuous watts needed
- inverter surge watts needed
- solar panel watts needed
- solar charge time
- assumptions and warnings

### 11.3 负载清单

Battery、RV、Backup、Solar 工具都需要负载清单。

每行：

| 字段 | 说明 |
|---|---|
| Device | 设备名 |
| Quantity | 数量 |
| Watts | 每个设备运行瓦数 |
| Hours/day | 每日运行小时 |
| Duty cycle | 实际运行比例 |
| AC/DC | 是否需要逆变器 |
| Surge watts | 启动瓦数 |
| Essential | 是否关键负载 |

输出：

- total running watts
- peak/surge watts
- daily Wh
- AC load Wh
- DC load Wh
- battery Wh needed
- inverter size estimate
- solar watts estimate

### 11.4 结果说明

每个结果卡必须包含：

- 主要数字
- 公式
- 假设
- 不包含项目
- 下一步建议

示例：

```text
Estimated runtime: 8.1 hours

Formula:
usable battery Wh = 1000Wh × 0.90 usable capacity × 0.90 inverter efficiency
runtime = usable Wh ÷ load watts

Assumptions:
- 100W average AC load
- 90% inverter efficiency
- No startup surge problem
- Battery is healthy and near room temperature
```

### 11.5 分享和导出

MVP 必做：

- Copy result summary
- Copy load table
- Share URL with query params
- Download CSV
- Print/save as PDF

后续可做：

- Google Sheets template
- Compare power stations
- Save presets in localStorage
- Load library import/export
- Product shortlist

---

## 12. 非功能需求

### 12.1 性能

- 首屏工具 2 秒内可交互。
- 公式本地计算，不依赖 API。
- 页面可静态生成。
- 移动端输入表单必须可用。

### 12.2 隐私

- 不需要登录。
- 不上传账单、地址或设备序列号。
- 用户输入默认不保存到服务器。
- 分享 URL 只包含用户主动输入的低敏感参数。

### 12.3 准确性边界

所有工具都要显示：

```text
This is an estimate. Actual energy use and runtime depend on device model, settings, duty cycle, battery age, temperature, inverter efficiency, weather, shading, and manufacturer limits.
```

禁止使用：

- guaranteed runtime
- exact solar output
- safe for medical backup
- code-compliant electrical design
- electrician-approved

### 12.4 AdSense 合规

- 广告不要放在 Calculate、Copy、Download 按钮旁。
- 结果区和广告区视觉上明确分离。
- 工具页不能只有表单和广告。
- 每页需要公式、例子、FAQ、来源和限制。
- 必须有 About、Contact、Privacy、Terms、Disclaimer。

### 12.5 SEO

- 每页唯一 title、description、H1。
- 工具页使用 WebApplication schema。
- Guide 页使用 Article / FAQ schema。
- 页面要有 canonical。
- sitemap 包含工具页、指南页、模板页。
- 公式、输入、输出都要在页面正文可见。

---

## 13. 数据与公式

### 13.1 Watts to kWh

```text
kWh = watts × hours ÷ 1000
```

如果按天、月、年：

```text
daily_kWh = watts × hours_per_day × duty_cycle ÷ 1000
monthly_kWh = daily_kWh × days_per_month
yearly_kWh = daily_kWh × days_per_year
```

### 13.2 电费

```text
cost = kWh × electricity_rate
```

说明：

- 电价应允许用户手动输入。
- 美国州均价可以作为预设，但必须显示来源和更新时间。
- 不默认包含固定月费、税费、tiered rate、time-of-use rate。

### 13.3 Amps / volts / watts

```text
watts = volts × amps
amps = watts ÷ volts
volts = watts ÷ amps
```

仅用于低风险估算，不用于电线/断路器/插座安全判断。

### 13.4 Battery Ah to Wh

```text
battery_Wh = battery_Ah × battery_voltage
```

示例：

```text
100Ah × 12V = 1200Wh
```

注意：

- 标称容量不等于可用容量。
- 不同电池化学体系、BMS、温度、放电倍率会影响实际可用能量。

### 13.5 可用电池容量

```text
usable_Wh = battery_Wh × usable_capacity_percent
```

常见默认值只作为用户可编辑 preset：

- LiFePO4：80%-90%
- Lithium-ion power station：80%-90%
- Lead-acid：50%

页面必须说明：以产品说明书为准。

### 13.6 AC 逆变器续航

```text
usable_AC_Wh = battery_Wh × usable_capacity_percent × inverter_efficiency
runtime_hours = usable_AC_Wh ÷ load_watts
```

### 13.7 DC 负载续航

```text
runtime_hours = usable_Wh ÷ load_watts
```

若 DC-DC 转换有损耗：

```text
runtime_hours = usable_Wh × dc_converter_efficiency ÷ load_watts
```

### 13.8 Duty cycle

```text
average_watts = running_watts × duty_cycle
```

适合：

- refrigerator
- freezer
- air conditioner
- dehumidifier
- heater with thermostat
- compressor-based appliances

页面必须提示：没有实测数据时，duty cycle 只是估算。

### 13.9 Inverter sizing

```text
total_running_watts = sum(running_watts of simultaneous loads)
recommended_continuous_inverter_watts = total_running_watts × safety_margin
recommended_surge_watts = max(total_surge_combination)
```

推荐默认：

```text
safety_margin = 1.25
```

对冰箱、空调、泵、电机类设备：

- 必须要求用户输入 surge watts，或选择 device type 以显示“启动浪涌可能更高”的提醒。
- 不应该根据单一规则保证能启动。

### 13.10 Solar daily production

简化估算：

```text
daily_solar_Wh = panel_watts × peak_sun_hours × system_efficiency
```

反推 panel size：

```text
panel_watts_needed = daily_load_Wh ÷ (peak_sun_hours × system_efficiency)
```

推荐默认：

```text
system_efficiency = 0.70 to 0.85
```

注意：

- 这是小型系统初估。
- 真实发电受天气、遮挡、角度、温度、季节、控制器、电池状态影响。
- 正式 PV 估算应参考 PVWatts 或专业安装商。

### 13.11 Solar charge time

```text
charge_time_hours = battery_Wh_to_replace ÷ (panel_watts × system_efficiency)
```

如果按 peak sun hours：

```text
days_to_charge = battery_Wh_to_replace ÷ daily_solar_Wh
```

### 13.12 Backup load duration

```text
required_battery_Wh =
  total_average_load_watts × target_runtime_hours
  ÷ usable_capacity_percent
  ÷ inverter_efficiency
```

如果包含 DC 与 AC 混合负载，应分别计算再合并。

---

## 14. 数据配置

### 14.1 Appliance presets

示例结构：

```json
{
  "id": "refrigerator",
  "label": "Refrigerator",
  "typical_watts_min": 100,
  "typical_watts_max": 250,
  "default_watts": 150,
  "default_duty_cycle": 0.33,
  "notes": "Actual power varies by model, age, temperature, and compressor cycle.",
  "source_url": "https://www.energy.gov/energysaver/estimating-appliance-and-home-electronic-energy-use",
  "last_checked_at": "2026-05-22"
}
```

原则：

- 所有 watts preset 都必须可编辑。
- 不要给出“唯一正确 wattage”。
- appliance library 是帮助用户开始，不是准确数据库。

### 14.2 Electricity rate presets

结构：

```json
{
  "region": "US-CA",
  "label": "California",
  "residential_rate_usd_per_kwh": 0.30,
  "source": "EIA Electricity Data Browser",
  "source_url": "https://www.eia.gov/electricity/data/browser/",
  "last_checked_at": "2026-05-22",
  "notes": "State average. Your actual utility rate may differ."
}
```

原则：

- 默认优先让用户输入自己的电价。
- 州均价作为 convenience，不作为账单保证。
- 后续可以按季度更新。

### 14.3 Battery presets

结构：

```json
{
  "id": "lifepo4_12v_100ah",
  "label": "12V 100Ah LiFePO4",
  "voltage": 12.8,
  "amp_hours": 100,
  "nominal_wh": 1280,
  "default_usable_capacity": 0.9,
  "notes": "Use your battery manual for actual usable capacity and discharge limits."
}
```

### 14.4 Solar assumptions

结构：

```json
{
  "default_peak_sun_hours": 4,
  "default_system_efficiency": 0.75,
  "source_url": "https://pvwatts.nrel.gov/",
  "notes": "For detailed location-specific PV estimates, use PVWatts or a qualified solar designer."
}
```

---

## 15. AdSense 与变现策略

### 15.1 是否适合 AdSense

适合。

原因：

- 搜索意图明确且大众化。
- 页面停留时间可以通过交互、负载清单、解释和结果拆解拉长。
- 广告主范围广：家电、节能、太阳能、便携电源、能源监测、智能家居、RV、露营。
- 内容可以持续扩展，不依赖每天更新新闻。

风险：

- 如果只做单页计算器，RPM 和 SEO 都会弱。
- 太阳能/电气安全相关广告不能和安全建议混在一起。
- 过多 affiliate 会降低可信度。

### 15.2 广告位置建议

工具页：

- 工具结果后放一个横幅。
- 公式解释后放一个广告。
- FAQ 前放一个广告。
- 移动端不要把广告放在输入框和 Calculate / Copy / Download 按钮之间。

Guide 页：

- 首屏正文后放一个广告。
- worked example 后放一个广告。
- 相关工具 CTA 前后保持清晰距离。

模板页：

- 下载按钮附近不要放广告。
- 模板预览和工具结果区域不要混入广告。

### 15.3 Affiliate / 模板 / 导流路径

优先级：

1. 便携电源 / solar generator
   - Jackery、EcoFlow、Anker、Bluetti、Goal Zero 等。

2. 太阳能板 / charge controller / battery
   - 100W/200W/400W panels、LiFePO4 batteries、MPPT controllers。

3. 逆变器 / transfer switch / UPS
   - 只做产品导流，不做安装建议。

4. 功率计 / smart plug / energy monitor
   - Kill A Watt、Emporia、Kasa smart plug 等。

5. 家电和节能产品
   - ENERGY STAR appliances、space heater、AC、dehumidifier、LED bulbs。

6. RV / camping 设备
   - 12V fridge、fans、portable fridge、camping lights。

7. 模板
   - RV solar load worksheet
   - Home backup power checklist
   - Appliance wattage spreadsheet
   - Power station comparison sheet

### 15.4 不要依赖的变现

- 一开始就卖复杂 SaaS。
- 承诺太阳能安装报价。
- 承诺电气安全方案。
- 用医疗设备备电恐惧做营销。
- 做虚假的“最佳电池”薄 affiliate 榜单。

---

## 16. 风险与硬停止条件

### 16.1 主要风险

1. 安全边界风险
   - 用户可能把估算当成电气设计。
   - 应对：不做 wire/breaker/code 页面；所有逆变器和太阳能页显示 safety disclaimer。

2. 准确性风险
   - 实际 watts、duty cycle、电价、温度、效率差异很大。
   - 应对：所有 preset 可编辑，结果标注 estimate。

3. 医疗风险
   - CPAP 等设备有搜索量，但不能承诺停电保障。
   - 应对：可做普通 runtime 估算，但页面必须提醒遵循医生/设备厂商/备用电源要求；MVP 暂不做 CPAP 专页。

4. 太阳能复杂度风险
   - 小系统公式容易，真实 PV 产出复杂。
   - 应对：只做 preliminary sizing，链接 PVWatts 和专业建议。

5. 竞争风险
   - `watts to kwh calculator` 等头词已有竞品。
   - 应对：用 appliance、battery capacity、scenario 长尾切入。

6. 内容薄弱风险
   - 单纯公式页容易低价值。
   - 应对：每页必须有工具、公式、示例、限制、FAQ、相关页面和模板。

7. Affiliate 可信度风险
   - 过早推产品会让页面像返佣站。
   - 应对：先建立工具可信度，再在结果后给“how to choose”导流。

### 16.2 硬停止条件

满足任意条件应暂停：

- 上线 60 天后 Search Console 几乎没有 impressions。
- 主要工具交互率低于 5%。
- 用户反馈集中在“结果不可信”且无法通过可编辑输入解决。
- 页面为了长尾批量生成但没有实际工具或示例。
- 需要进入 wire/breaker/code/medical safety 才能继续扩展。
- Affiliate 点击远高于工具交互，说明页面可能变薄。
- Google AdSense 或 Search Console 提示低价值内容，且无法补充实质内容。

---

## 17. 成功指标

### 17.1 上线后 30 天

- Search Console 出现 500+ impressions。
- 至少 5 个页面有 impressions。
- 工具交互率 > 10%。
- 至少 50 次计算事件。
- 至少 10 次 copy/share/export。

### 17.2 上线后 90 天

- 月自然点击 > 300。
- 月计算次数 > 1,500。
- 至少 15 个长尾词有 impressions。
- 3 个以上页面有非品牌点击。
- 模板下载转化率 > 1%。

### 17.3 上线后 180 天

- 月自然点击 > 2,000。
- 月计算次数 > 10,000。
- 至少一个页面进入核心长尾前 10。
- Affiliate 或模板有明确点击信号。
- 用户搜索查询开始暴露新的 appliance/scenario 长尾。

### 17.4 12 个月目标

- 80-120 个高质量页面。
- 月自然 PV 10,000-30,000 为现实目标。
- 月自然 PV 50,000+ 为做得好的目标。
- AdSense 只是底层现金流，真正上限来自 affiliate、模板和后续工具扩展。

---

## 18. 推荐实施路线

### 第 0 阶段：数据和公式骨架

任务：

- 建立公式库。
- 建立 appliance preset library。
- 建立 battery preset library。
- 建立 electricity rate config。
- 建立 assumptions/disclaimer 组件。
- 建立结果分享 URL 格式。

验收：

- 所有 preset 都可编辑。
- 所有公式都有单元测试。
- 每个结果显示假设。

### 第 1 阶段：最大众入口

先做：

1. Watts to kWh Calculator
2. Appliance Running Cost Calculator
3. Refrigerator Running Cost Calculator
4. Space Heater Running Cost Calculator
5. AC Running Cost Calculator

原因：

- 公式最简单。
- 搜索面最大。
- 安全风险最低。
- 可以快速验证 SEO 和交互。

### 第 2 阶段：电池与便携电源

再做：

1. Battery Runtime Calculator
2. Portable Power Station Runtime Calculator
3. Ah to Wh Calculator
4. Inverter Size Calculator
5. What size inverter for refrigerator guide

原因：

- 商业意图更强。
- affiliate 空间更大。
- 可承接 appliance 页面流量。

### 第 3 阶段：RV / solar / backup

再做：

1. Solar Panel Size Calculator
2. Solar Charge Time Calculator
3. RV Solar Calculator
4. Backup Power Calculator
5. Home Backup Checklist

原因：

- 内容更复杂，但长尾强。
- 需要更强 disclaimer。
- 可做模板和 affiliate。

### 第 4 阶段：内容扩张

按 Search Console query 添加：

- appliance-specific pages
- battery capacity pages
- solar panel wattage pages
- scenario pages
- country/region electricity cost pages
- comparison templates

---

## 19. 第一版页面清单

### 19.1 工具页

1. `/watts-to-kwh-calculator/`
   - H1: Watts to kWh Calculator
   - 目标：最大众入口，解释 W/kW/kWh。

2. `/appliance-running-cost-calculator/`
   - H1: Appliance Running Cost Calculator
   - 目标：选择电器、输入时长和电价，算成本。

3. `/battery-runtime-calculator/`
   - H1: Battery Runtime Calculator
   - 目标：Wh/Ah/voltage/load watts 算续航。

4. `/portable-power-station-runtime-calculator/`
   - H1: Portable Power Station Runtime Calculator
   - 目标：购买前估算设备续航。

5. `/inverter-size-calculator/`
   - H1: Inverter Size Calculator
   - 目标：running watts + surge watts 初估。

6. `/solar-panel-size-calculator/`
   - H1: Solar Panel Size Calculator
   - 目标：小负载所需 panel watts。

7. `/rv-solar-calculator/`
   - H1: RV Solar Calculator
   - 目标：负载清单、日耗电、电池、太阳能板。

8. `/backup-power-calculator/`
   - H1: Backup Power Calculator
   - 目标：停电关键负载初估。

### 19.2 Appliance 长尾页

1. `/appliances/refrigerator-running-cost-calculator/`
2. `/appliances/space-heater-running-cost-calculator/`
3. `/appliances/ac-running-cost-calculator/`
4. `/appliances/tv-running-cost-calculator/`
5. `/appliances/gaming-pc-running-cost-calculator/`
6. `/appliances/dehumidifier-running-cost-calculator/`

### 19.3 Battery / inverter 长尾页

1. `/battery/ah-to-wh-calculator/`
2. `/battery/how-long-will-a-100ah-battery-run-a-fridge/`
3. `/power-stations/how-long-will-a-1000wh-power-station-run-a-fridge/`
4. `/inverters/what-size-inverter-for-a-refrigerator/`
5. `/guides/running-watts-vs-surge-watts/`

### 19.4 Solar / RV 长尾页

1. `/solar/what-size-solar-panel-to-charge-a-12v-battery/`
2. `/solar/100w-vs-200w-vs-400w-solar-panel-output/`
3. `/solar/solar-charge-time-calculator/`
4. `/rv/rv-solar-load-worksheet/`
5. `/backup/home-backup-power-checklist/`

---

## 20. MVP 验收标准

### 20.1 工具可用性

- 用户进入页面 5 秒内知道输入什么。
- 输入变化后结果即时更新。
- 负数、空值、极端值有错误提示。
- 结果卡显示主要结果、公式和假设。
- 结果可复制、分享、下载 CSV。
- 移动端负载清单可编辑。

### 20.2 内容质量

每个工具页必须有：

- 工具本体
- 公式
- worked example
- assumptions
- what is included
- what is not included
- safety disclaimer
- official or high-trust sources
- FAQ
- related calculators

每个长尾页必须有：

- 具体场景
- 预填工具
- 公式解释
- 示例计算
- 常见错误
- 边界提醒
- CTA 回主工具

### 20.3 可信度

- 所有结果标注 estimate。
- 所有 preset 可编辑。
- 所有来源有链接。
- 所有太阳能/逆变器/备电页面有安全边界。
- 不出现电工、医疗、安装保证。

### 20.4 SEO 技术

- robots.txt 正常。
- sitemap.xml 正常。
- canonical 正常。
- 页面 200。
- WebApplication / FAQ / Article schema 正常。
- Core Web Vitals 不被大型脚本拖垮。

### 20.5 AdSense 准备

- About、Contact、Privacy、Terms、Disclaimer 完成。
- 页面不是薄工具。
- 广告位不靠近按钮。
- 无广告状态下页面依然有独立价值。

---

## 21. 最终建议

这个方向应该作为最高优先级方向继续推进。

最推荐第一版组合：

1. Watts to kWh Calculator
2. Appliance Running Cost Calculator
3. Battery Runtime Calculator
4. Portable Power Station Runtime Calculator
5. Inverter Size Calculator
6. Solar Panel Size Calculator
7. RV Solar Calculator
8. Backup Power Calculator

内容策略：

- 用 `watts to kWh` 和 `appliance running cost` 拿大众搜索入口。
- 用 `battery runtime` 和 `portable power station runtime` 拿高商业意图。
- 用 `solar panel size`、`RV solar`、`backup power` 做 affiliate 和模板延伸。
- 每页必须工具 + 公式 + 示例 + 假设 + FAQ + 相关工具，不做薄页面。
- 所有专业电气安装、安全、医疗、并网太阳能内容都要避开或明确转给专业人士。

一句话方案：

> 用户在搜索电器耗电、电池能跑多久、便携电源够不够、需要多大逆变器或太阳能板时，用这个免费工具站即时得到电费、续航、容量和小型太阳能估算，不同点是把家电成本、电池续航、逆变器、RV/露营和备电规划串成一个可解释、可分享、可下载模板的工具矩阵。

