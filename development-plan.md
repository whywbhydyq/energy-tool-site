# 家电耗电 / 电池续航 / 太阳能尺寸免费工具站完整开发计划

日期：2026-05-22

关联需求文档：`docs/energy-tool-site/requirements.md`

项目方向：Appliance Energy Cost / Battery Runtime / Inverter / Small Solar Sizing Calculator

目标站点定位：

> Energy calculator hub for appliance running cost, watts to kWh, battery runtime, inverter sizing, portable power stations, RV power, and small solar planning.

---

## 1. 开发原则

本开发计划严格按照需求分析文档执行。第一版不是电工设计工具、屋顶太阳能报价平台、医疗备电方案或专业安装设计软件，而是一个低敏感、无需登录、即时估算、可分享、可复用、可解释公式、可扩展长尾内容的 energy calculator hub。

第一版必须坚持以下边界：

- 不做专业电气安装设计。
- 不做 NEC / code-grade wire size、breaker size、transfer switch、service panel load calculation。
- 不做 whole-home electrical load calculation。
- 不做屋顶并网太阳能完整设计、许可、融资、税收、net metering 或回报承诺。
- 不做家庭全屋备用电系统最终方案。
- 不做医疗设备断电保障承诺。
- 不做电池安全、BMS、串并联保护、保险丝、接地的最终判断。
- 不做 battery pack design。
- 不做电费账单 OCR / 上传。
- 不要求用户上传地址、账单、设备序列号或账号。
- 不做实时电价 API。
- 不自动品牌推荐，不把第一版做成薄 affiliate 页。

第一版核心价值：

- 用户输入 watts、hours、electricity rate、battery Wh、battery Ah、voltage、efficiency、peak sun hours 等低敏感数据。
- 浏览器端即时输出 kWh、电费、电池续航、可用 Wh、逆变器 continuous/surge watts、太阳能板瓦数、充电时间。
- 所有 preset 可编辑，并显示来源、更新时间和假设。
- 用户可以复制结果、复制负载表、分享 URL、下载 CSV、浏览器打印保存 PDF。
- 每个页面都有公式、worked example、assumptions、what is included、what is not included、safety disclaimer、来源、FAQ 和相关工具。

---

## 2. 推荐技术栈

当前需求适合做静态优先、浏览器本地计算、内容友好、可部署到 Vercel 的英文工具站。

### 2.1 前端与工程

- 框架：Next.js App Router
- 语言：TypeScript
- UI：React
- 样式：Tailwind CSS
- 内容：MDX 或本地结构化内容文件
- 表单校验：Zod
- 负载清单：React state + typed row model
- CSV 导出：浏览器 Blob 或轻量 CSV 工具函数
- 分享链接：URL query encode / decode
- 打印：浏览器 print stylesheet
- 测试：Vitest
- E2E / 视觉检查：Playwright
- 代码质量：ESLint、TypeScript check、Prettier

### 2.2 部署与运营资源

- 本地开发：PowerShell
- 版本管理：Git
- 远程仓库：GitHub，用户名 `whywbhydyq`
- 部署：Vercel
- DNS：Cloudflare 或域名服务商
- 索引验证：Google Search Console
- 行为分析：Vercel Analytics、Plausible 或 GA4
- 广告准备：Google AdSense、`ads.txt`

### 2.3 资源使用优先级

开发过程中优先使用：

1. 本地需求分析文档。
2. 官方和高可信来源：美国能源部、EIA、ENERGY STAR、PVWatts、Samlex、Google。
3. 本地配置文件集中维护 appliance presets、electricity rate presets、battery presets、solar assumptions、source 和 last_checked_at。
4. Git 管理阶段性交付。
5. GitHub CLI 和 Vercel CLI 管理仓库、预览部署、正式部署。
6. Search Console、真实计算事件、copy/share/export 和模板下载数据决定后续扩展。

注意：能源、逆变器、太阳能和备电工具容易被用户误解为安全设计。实现和文案必须始终使用 estimate，并明确不替代 licensed electrician、solar installer、manufacturer documentation、local electrical code 或 medical backup-power planning。

---

## 3. 推荐项目目录结构

```text
project4/
  docs/
    energy-tool-site/
      requirements.md
      development-plan.md
  app/
    layout.tsx
    page.tsx
    sitemap.ts
    robots.ts
    watts-to-kwh-calculator/
      page.tsx
    appliance-running-cost-calculator/
      page.tsx
    electricity-cost-calculator/
      page.tsx
    battery-runtime-calculator/
      page.tsx
    portable-power-station-runtime-calculator/
      page.tsx
    inverter-size-calculator/
      page.tsx
    solar-panel-size-calculator/
      page.tsx
    rv-solar-calculator/
      page.tsx
    backup-power-calculator/
      page.tsx
    standby-power-cost-calculator/
      page.tsx
    appliances/
      refrigerator-running-cost-calculator/
        page.tsx
      space-heater-running-cost-calculator/
        page.tsx
      ac-running-cost-calculator/
        page.tsx
      tv-running-cost-calculator/
        page.tsx
      gaming-pc-running-cost-calculator/
        page.tsx
      dehumidifier-running-cost-calculator/
        page.tsx
    battery/
      ah-to-wh-calculator/
        page.tsx
      how-long-will-a-100ah-battery-run-a-fridge/
        page.tsx
    power-stations/
      how-long-will-a-1000wh-power-station-run-a-fridge/
        page.tsx
    inverters/
      what-size-inverter-for-a-refrigerator/
        page.tsx
    solar/
      what-size-solar-panel-to-charge-a-12v-battery/
        page.tsx
      100w-vs-200w-vs-400w-solar-panel-output/
        page.tsx
      solar-charge-time-calculator/
        page.tsx
    rv/
      rv-solar-load-worksheet/
        page.tsx
    backup/
      home-backup-power-checklist/
        page.tsx
    guides/
      watts-vs-kwh-vs-wh/
        page.tsx
      running-watts-vs-surge-watts/
        page.tsx
      battery-depth-of-discharge/
        page.tsx
      peak-sun-hours-explained/
        page.tsx
    templates/
      appliance-wattage-worksheet/
        page.tsx
    about/
      page.tsx
    contact/
      page.tsx
    privacy/
      page.tsx
    terms/
      page.tsx
    disclaimer/
      page.tsx
  src/
    components/
      layout/
      tool-shell/
      calculators/
      load-list/
      result/
      export/
      assumptions/
      seo/
      ui/
    content/
      guides/
      tools/
      faq/
      templates/
    lib/
      calculators/
        watts-to-kwh.ts
        electricity-cost.ts
        appliance-running-cost.ts
        battery-runtime.ts
        portable-power-station.ts
        inverter-size.ts
        solar-panel-size.ts
        solar-charge-time.ts
        rv-solar.ts
        backup-power.ts
        standby-power.ts
        unit-conversion.ts
      config/
        appliance-presets.ts
        electricity-rate-presets.ts
        battery-presets.ts
        solar-assumptions.ts
        inverter-assumptions.ts
        load-presets.ts
        sources.ts
      csv/
        export.ts
        load-table.ts
      share/
        encode.ts
        decode.ts
      validation/
        schemas.ts
      analytics/
        events.ts
      seo/
        metadata.ts
        structured-data.ts
      formatting/
        numbers.ts
        energy-units.ts
        currency.ts
    tests/
      calculators/
      config/
      csv/
      share/
```

---

## 4. 第一版页面范围

第一版以需求分析中的页面清单为准，优先完成 24 个核心页面。

### 4.1 工具页

1. `/watts-to-kwh-calculator/`
   - H1: Watts to kWh Calculator
   - 目标：最大众入口，解释 W / kW / kWh。

2. `/appliance-running-cost-calculator/`
   - H1: Appliance Running Cost Calculator
   - 目标：选择电器、输入时长和电价，算成本。

3. `/battery-runtime-calculator/`
   - H1: Battery Runtime Calculator
   - 目标：Wh / Ah / voltage / load watts 算续航。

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

### 4.2 Appliance 长尾页

1. `/appliances/refrigerator-running-cost-calculator/`
2. `/appliances/space-heater-running-cost-calculator/`
3. `/appliances/ac-running-cost-calculator/`
4. `/appliances/tv-running-cost-calculator/`
5. `/appliances/gaming-pc-running-cost-calculator/`
6. `/appliances/dehumidifier-running-cost-calculator/`

### 4.3 Battery / Inverter 长尾页

1. `/battery/ah-to-wh-calculator/`
2. `/battery/how-long-will-a-100ah-battery-run-a-fridge/`
3. `/power-stations/how-long-will-a-1000wh-power-station-run-a-fridge/`
4. `/inverters/what-size-inverter-for-a-refrigerator/`
5. `/guides/running-watts-vs-surge-watts/`

### 4.4 Solar / RV 长尾页

1. `/solar/what-size-solar-panel-to-charge-a-12v-battery/`
2. `/solar/100w-vs-200w-vs-400w-solar-panel-output/`
3. `/solar/solar-charge-time-calculator/`
4. `/rv/rv-solar-load-worksheet/`
5. `/backup/home-backup-power-checklist/`

### 4.5 需求文档中的补充 MVP 内容页

同时建议纳入第一版或紧随第一版发布：

- `/electricity-cost-calculator/`
- `/standby-power-cost-calculator/`
- `/guides/watts-vs-kwh-vs-wh/`
- `/battery/ah-to-wh-calculator/`
- `/kwh-to-watts-calculator/`
- `/appliance-wattage-chart/`
- `/templates/appliance-wattage-worksheet/`

### 4.6 支撑页

上线前必须完成：

- Home / Tool hub
- About
- Contact
- Privacy Policy
- Terms
- Disclaimer

---

## 5. 数据配置计划

### 5.1 Appliance Presets

结构：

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

- 所有 watts preset 必须可编辑。
- 不给出“唯一正确 wattage”。
- appliance library 是帮助用户开始，不是准确数据库。
- refrigerator、AC、space heater、TV、gaming PC、dehumidifier 等第一批长尾页必须复用该配置。

### 5.2 Electricity Rate Presets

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
- 州均价只是 convenience，不作为账单保证。
- 不默认包含固定月费、税费、tiered rate、time-of-use rate。
- 后续可按季度更新。

### 5.3 Battery Presets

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

原则：

- LiFePO4、Lithium-ion power station、Lead-acid 的 usable capacity 只做可编辑 preset。
- 页面必须说明标称容量不等于可用容量。
- 用户必须以产品说明书为准。

### 5.4 Solar Assumptions

结构：

```json
{
  "default_peak_sun_hours": 4,
  "default_system_efficiency": 0.75,
  "source_url": "https://pvwatts.nrel.gov/",
  "notes": "For detailed location-specific PV estimates, use PVWatts or a qualified solar designer."
}
```

原则：

- system efficiency 默认 0.70 到 0.85 范围内可编辑。
- peak sun hours 默认 4，但必须允许用户覆盖。
- 页面必须解释天气、遮挡、角度、温度、季节、控制器、电池状态都会影响结果。

---

## 6. 核心公式模块

### 6.1 Watts to kWh

```text
kWh = watts × hours ÷ 1000
daily_kWh = watts × hours_per_day × duty_cycle ÷ 1000
monthly_kWh = daily_kWh × days_per_month
yearly_kWh = daily_kWh × days_per_year
```

### 6.2 电费

```text
cost = kWh × electricity_rate
```

说明：

- 电价应允许用户手动输入。
- 美国州均价可以作为预设，但必须显示来源和更新时间。
- 不默认包含固定月费、税费、tiered rate、time-of-use rate。

### 6.3 Amps / Volts / Watts

```text
watts = volts × amps
amps = watts ÷ volts
volts = watts ÷ amps
```

仅用于低风险估算，不用于电线、断路器、插座安全判断。

### 6.4 Battery Ah to Wh

```text
battery_Wh = battery_Ah × battery_voltage
```

### 6.5 可用电池容量

```text
usable_Wh = battery_Wh × usable_capacity_percent
```

常见默认值只作为用户可编辑 preset：

- LiFePO4：80%-90%
- Lithium-ion power station：80%-90%
- Lead-acid：50%

### 6.6 AC 逆变器续航

```text
usable_AC_Wh = battery_Wh × usable_capacity_percent × inverter_efficiency
runtime_hours = usable_AC_Wh ÷ load_watts
```

### 6.7 DC 负载续航

```text
runtime_hours = usable_Wh ÷ load_watts
```

若 DC-DC 转换有损耗：

```text
runtime_hours = usable_Wh × dc_converter_efficiency ÷ load_watts
```

### 6.8 Duty Cycle

```text
average_watts = running_watts × duty_cycle
```

适合 refrigerator、freezer、air conditioner、dehumidifier、heater with thermostat、compressor-based appliances。

### 6.9 Inverter Sizing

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

- 必须要求用户输入 surge watts，或选择 device type 以显示启动浪涌提醒。
- 不根据单一规则保证能启动。

### 6.10 Solar Daily Production

```text
daily_solar_Wh = panel_watts × peak_sun_hours × system_efficiency
panel_watts_needed = daily_load_Wh ÷ (peak_sun_hours × system_efficiency)
```

### 6.11 Solar Charge Time

```text
charge_time_hours = battery_Wh_to_replace ÷ (panel_watts × system_efficiency)
days_to_charge = battery_Wh_to_replace ÷ daily_solar_Wh
```

### 6.12 Backup Load Duration

```text
required_battery_Wh =
  total_average_load_watts × target_runtime_hours
  ÷ usable_capacity_percent
  ÷ inverter_efficiency
```

如果包含 DC 与 AC 混合负载，应分别计算再合并。

---

## 7. 工具功能开发计划

### 7.1 全站通用输入

通用输入字段：

- Device name
- Quantity
- Watts
- Surge watts
- Hours per day
- Days per week
- Duty cycle
- Electricity rate
- Battery Wh
- Battery Ah
- Battery voltage
- Usable capacity
- Inverter efficiency
- Solar panel watts
- Peak sun hours
- System efficiency

输入校验：

- watts、hours、rate、battery Wh、Ah、voltage、panel watts 必须大于等于 0。
- duty cycle、usable capacity、efficiency 必须在合理百分比范围内。
- peak sun hours 必须大于 0。
- load list 中 quantity 必须为正整数。
- 对异常大的 watts、hours、runtime 显示检查提醒。
- 对 surge watts 缺失的压缩机、泵、电机类设备显示 warning。

### 7.2 通用输出

所有工具尽量输出：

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

### 7.3 负载清单

Battery、RV、Backup、Solar 工具都需要负载清单。

每行：

- Device
- Quantity
- Watts
- Hours/day
- Duty cycle
- AC/DC
- Surge watts
- Essential

输出：

- total running watts
- peak / surge watts
- daily Wh
- AC load Wh
- DC load Wh
- battery Wh needed
- inverter size estimate
- solar watts estimate

移动端要求：

- 负载行可折叠或卡片化编辑。
- 不依赖宽表格才能使用。
- 新增、复制、删除设备必须易用。

### 7.4 结果卡

每个结果卡必须包含：

- 主要数字。
- 公式。
- 假设。
- 不包含项目。
- 下一步建议。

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

### 7.5 Watts to kWh Calculator

路径：`/watts-to-kwh-calculator/`

输入：

- watts
- hours
- days per week
- electricity rate

输出：

- kWh per use
- daily kWh
- monthly kWh
- yearly kWh
- cost

验收标准：

- 解释 W、kW、Wh、kWh 的区别。
- 支持 cost calculator 模式。
- 链接到 Appliance Running Cost、Electricity Cost、Watts vs kWh vs Wh。

### 7.6 Appliance Running Cost Calculator

路径：`/appliance-running-cost-calculator/`

输入：

- appliance preset
- custom watts
- hours/day
- duty cycle
- electricity rate
- days/month

输出：

- daily / monthly / yearly cost
- daily / monthly / yearly kWh
- comparison
- assumptions

验收标准：

- 所有 appliance watts preset 可编辑。
- duty cycle 可编辑。
- 页面解释 nameplate wattage 和实际平均功率区别。
- 页面解释电价、税费、固定费和账单差异。

### 7.7 Battery Runtime Calculator

路径：`/battery-runtime-calculator/`

输入：

- battery Wh 或 Ah + V
- load watts
- inverter efficiency
- usable capacity / DoD

输出：

- runtime hours
- usable Wh
- losses
- warning notes

验收标准：

- 支持 Wh 输入和 Ah + V 输入。
- 区分 AC 逆变器负载和 DC 负载。
- 显示标称容量不等于可用容量。
- 显示温度、电池老化、BMS、放电倍率影响。

### 7.8 Portable Power Station Runtime Calculator

路径：`/portable-power-station-runtime-calculator/`

输入：

- power station Wh
- device watts
- AC/DC mode
- efficiency
- duty cycle
- surge warning

输出：

- estimated runtime
- recommended reserve
- example devices
- assumptions

验收标准：

- 面向购买前估算。
- 不自动品牌推荐。
- 对 refrigerator、pump、AC 等设备显示 surge warning。
- 链接到 1000Wh power station fridge 长尾页。

### 7.9 Inverter Size Calculator

路径：`/inverter-size-calculator/`

输入：

- loads list
- running watts
- surge watts 或 device type
- simultaneous usage
- safety margin

输出：

- minimum continuous watts
- surge watts
- recommended inverter class

验收标准：

- 必须处理 running watts 和 surge watts。
- 对冰箱、空调、泵、电机类设备显示启动浪涌可能更高的提醒。
- 明确说明不是电气安装建议。
- 不输出 wire size、breaker、fuse、cable length。

### 7.10 Solar Panel Size Calculator

路径：`/solar-panel-size-calculator/`

输入：

- daily Wh / kWh target
- peak sun hours
- system efficiency
- days of autonomy optional

输出：

- recommended panel watts
- daily production estimate
- charge time estimate

验收标准：

- 只做 small loads / preliminary sizing。
- 解释 peak sun hours。
- 解释 panel wattage 不等于全天输出。
- 链接 PVWatts 或专业建议。
- 不承诺实际发电量。

### 7.11 RV / Camping Power Calculator

路径：`/rv-solar-calculator/`

输入：

- load list with device, watts, hours/day, AC/DC, days off-grid

输出：

- daily Wh
- battery capacity
- solar watts
- inverter estimate

验收标准：

- 支持负载清单增加、删除、复制。
- 支持 AC/DC 分开计算。
- 输出电池容量、太阳能板瓦数和逆变器估算。
- 明确说明不是正式 RV 电气设计。

### 7.12 Backup Power Calculator

路径：`/backup-power-calculator/`

输入：

- critical loads
- runtime target
- battery type
- AC/DC mode
- inverter efficiency

输出：

- battery Wh / Ah needed
- inverter size
- load priority

验收标准：

- 支持 essential load 标记。
- 输出关键负载优先级。
- 明确说明不是医疗或生命安全保障。
- 不做 whole-home load calculation。

---

## 8. 分享、导出和模板

### 8.1 MVP 必做

- Copy result summary。
- Copy load table。
- Share URL with query params。
- Download CSV。
- Print / save as PDF。

### 8.2 分享链接要求

- 只包含用户主动输入的低敏感参数。
- 不保存地址、账单、设备序列号或个人身份信息。
- URL 参数可读，方便用户检查。
- 分享链接必须能还原输入和结果。

### 8.3 CSV 导出要求

CSV 至少包含：

- tool type。
- input assumptions。
- appliance / battery / solar presets。
- load table。
- kWh and cost results。
- battery runtime results。
- inverter sizing results。
- solar sizing results。
- warnings。
- disclaimer。

### 8.4 模板页

第一版模板 / worksheet：

- RV solar load worksheet。
- Home backup power checklist。
- Appliance wattage worksheet。

模板页必须：

- 有字段解释。
- 有示例行。
- 可复制或下载。
- 链接到相关工具。
- 下载按钮附近不放广告。

---

## 9. 内容开发计划

### 9.1 工具页统一模板

每个工具页必须包含：

1. H1。
2. 一句话说明。
3. 工具本体。
4. 结果摘要。
5. Copy / Share / Export。
6. Formula used。
7. Worked example。
8. Assumptions。
9. What is included。
10. What is not included。
11. Safety disclaimer。
12. Official or high-trust sources。
13. FAQ。
14. Related calculators。

### 9.2 长尾页统一模板

每个长尾页必须包含：

- 具体场景。
- 预填工具。
- 公式解释。
- 示例计算。
- 常见错误。
- 边界提醒。
- CTA 回主工具。
- 相关工具或模板。

### 9.3 第一批内容主题

第一版重点覆盖：

- Watts to kWh。
- Appliance running cost。
- Refrigerator / space heater / AC running cost。
- Battery runtime。
- Portable power station runtime。
- Ah to Wh。
- Running watts vs surge watts。
- Solar panel size。
- Solar charge time。
- RV solar load worksheet。
- Home backup checklist。

### 9.4 后续内容扩展储备

按 Search Console query 添加：

- appliance-specific pages。
- battery capacity pages。
- solar panel wattage pages。
- scenario pages。
- country / region electricity cost pages。
- comparison templates。

第一版只做英文，不做中英双语。

---

## 10. SEO 开发计划

### 10.1 基础 SEO

每个可索引页面必须有：

- 唯一 title。
- 唯一 meta description。
- 唯一 H1。
- canonical URL。
- Open Graph title / description。
- Breadcrumb。
- 相关工具内链。
- 相关 guide 和模板内链。

不使用 meta keywords。优先做好 title、H1、正文匹配、内部链接和真实工具行为。

### 10.2 结构化数据

按页面类型添加：

- 工具页：WebApplication。
- Guide 页：Article / FAQPage。
- 模板页：Article 或 CreativeWork。
- 全站：BreadcrumbList。

结构化数据必须与页面可见内容一致。

### 10.3 Sitemap 和 Robots

上线前必须完成：

- `/sitemap.xml` 返回 200。
- `/robots.txt` 返回 200。
- robots 中声明 sitemap。
- sitemap 包含工具页、指南页、模板页和支撑页。
- canonical、sitemap、Open Graph 使用最终正式域名。
- 所有核心页面不能带 `noindex`。
- 不把 Vercel preview 域名写进 sitemap、canonical、robots、Open Graph 或文档。

### 10.4 内链策略

首页链接到：

- Electricity Cost。
- Battery Runtime。
- Portable Power Stations。
- Inverter Size。
- Solar Size。
- RV & Camping。
- Backup Power。
- Appliances。
- Guides。
- Templates。

工具页之间互链：

- Watts to kWh -> Appliance Running Cost、Electricity Cost、Watts vs kWh vs Wh。
- Appliance Running Cost -> Refrigerator、Space Heater、AC、Standby Power。
- Battery Runtime -> Portable Power Station、Ah to Wh、Battery DoD。
- Portable Power Station -> Battery Runtime、1000Wh fridge guide、Inverter Size。
- Inverter Size -> Running Watts vs Surge Watts、Refrigerator Inverter、Backup Power。
- Solar Panel Size -> Solar Charge Time、12V Battery Solar、PVWatts note。
- RV Solar -> Solar Panel Size、Battery Runtime、RV Solar Load Worksheet。
- Backup Power -> Inverter Size、Battery Runtime、Home Backup Checklist。

长尾页必须回链到对应工具页，并至少链接 3 个相关页面。

---

## 11. 隐私、合规和可信度

### 11.1 隐私原则

- 不需要登录。
- 不上传账单、地址或设备序列号。
- 用户输入默认不保存到服务器。
- 分享 URL 只包含用户主动输入的低敏感参数。
- 不记录可识别家庭、地址或设备账号的信息。

### 11.2 Analytics 事件

只记录匿名事件：

- `calculate_clicked`
- `sample_loaded`
- `copy_result_clicked`
- `copy_load_table_clicked`
- `share_clicked`
- `csv_exported`
- `template_downloaded`

事件属性只允许：

- `tool_type`
- `appliance_type`
- `load_count_bucket`
- `has_warning`
- `energy_mode`
- `export_type`

禁止记录：

- 地址。
- 电费账号。
- 设备序列号。
- 用户完整负载表。
- 任何医疗设备安全结论。

### 11.3 准确性边界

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

### 11.4 独立性与安全声明

全站和高风险页面必须包含：

```text
This site provides educational estimates only. It does not replace a licensed electrician, solar installer, product manual, local electrical code, or medical backup-power planning. Always verify with your device label, manufacturer documentation, and qualified professionals for safety-critical uses.
```

---

## 12. AdSense 与变现计划

### 12.1 AdSense 位置原则

工具页适合：

- 工具结果后放一个横幅。
- 公式解释后放一个广告。
- FAQ 前放一个广告。

Guide 页适合：

- 首屏正文后。
- worked example 后。
- 相关工具 CTA 前后保持清晰距离。

模板页规则：

- 下载按钮附近不要放广告。
- 模板预览和工具结果区域不要混入广告。

禁止：

- 广告放在 Calculate、Copy、Download 按钮旁。
- 移动端把广告放在输入框和 Calculate / Copy / Download 按钮之间。
- 广告伪装成结果卡、模板、产品推荐或工具控件。
- 工具页只有表单和广告。

### 12.2 非 AdSense 变现路径

优先级：

1. 便携电源 / solar generator。
2. 太阳能板 / charge controller / battery。
3. 逆变器 / transfer switch / UPS。
4. 功率计 / smart plug / energy monitor。
5. 家电和节能产品。
6. RV / camping 设备。
7. 模板：RV solar load worksheet、Home backup power checklist、Appliance wattage spreadsheet、Power station comparison sheet。

### 12.3 不要依赖的路径

- 不一开始卖复杂 SaaS。
- 不承诺太阳能安装报价。
- 不承诺电气安全方案。
- 不用医疗设备备电恐惧做营销。
- 不做虚假的“最佳电池”薄 affiliate 榜单。

---

## 13. 开发阶段与任务拆分

## Phase 0：数据和公式骨架

目标：先把公式、preset、假设和安全边界做扎实。

任务：

- 初始化 Git 仓库。
- 初始化 Next.js + TypeScript 项目。
- 配置 Tailwind CSS。
- 配置 ESLint、TypeScript check、Prettier。
- 配置 Vitest。
- 配置 Playwright。
- 建立公式库。
- 建立 appliance preset library。
- 建立 battery preset library。
- 建立 electricity rate config。
- 建立 solar assumptions。
- 建立 assumptions / disclaimer 组件。
- 建立结果分享 URL 格式。
- 建立基础 layout、header、footer。
- 建立 About、Contact、Privacy、Terms、Disclaimer 空页面。

验收：

- 所有 preset 都可编辑。
- 所有公式都有单元测试。
- 每个结果显示假设。
- `npm run dev` 可启动。
- `npm run build` 通过。

## Phase 1：最大众入口

目标：先上线公式简单、搜索面最大、安全风险最低的家电和电费入口。

先做：

1. Watts to kWh Calculator。
2. Appliance Running Cost Calculator。
3. Refrigerator Running Cost Calculator。
4. Space Heater Running Cost Calculator。
5. AC Running Cost Calculator。
6. Electricity Cost Calculator。
7. Standby Power Cost Calculator。

任务：

- 实现 watts to kWh。
- 实现 electricity cost。
- 实现 appliance running cost。
- 实现 duty cycle。
- 开发 ToolShell、ResultCard、AssumptionList、WarningList。
- 开发 Copy result、Share URL、CSV export。
- 写单元测试。
- 写工具页正文、FAQ、来源和安全边界。

验收：

- 用户进入页面 5 秒内知道输入什么。
- 输入变化后结果即时更新。
- 结果卡显示主要结果、公式和假设。
- 结果可复制、分享、下载 CSV。
- 家电 preset 可编辑。

## Phase 2：电池与便携电源

目标：承接高商业意图的 runtime 和 inverter 搜索。

再做：

1. Battery Runtime Calculator。
2. Portable Power Station Runtime Calculator。
3. Ah to Wh Calculator。
4. Inverter Size Calculator。
5. What size inverter for refrigerator guide。
6. Running Watts vs Surge Watts guide。

任务：

- 实现 Ah to Wh。
- 实现 usable battery Wh。
- 实现 AC inverter runtime。
- 实现 DC runtime。
- 实现 inverter sizing。
- 实现 surge warnings。
- 开发负载清单组件第一版。
- 写相关长尾页。

验收：

- 支持 Wh 输入和 Ah + V 输入。
- AC/DC 负载分开计算。
- 对 surge watts 缺失显示 warning。
- 明确说明不替代电工、产品说明书或医疗备电方案。

## Phase 3：RV / Solar / Backup

目标：完成太阳能、RV 和备电工具，但严格限制为小负载初估。

再做：

1. Solar Panel Size Calculator。
2. Solar Charge Time Calculator。
3. RV Solar Calculator。
4. Backup Power Calculator。
5. Home Backup Checklist。
6. RV Solar Load Worksheet。

任务：

- 实现 solar daily production。
- 实现 panel watts needed。
- 实现 solar charge time。
- 实现 backup required battery Wh。
- 强化负载清单组件。
- 支持 AC/DC 分开统计。
- 写 solar、RV、backup 长尾页。
- 写模板页。

验收：

- 输出 daily Wh、battery capacity、solar watts、inverter estimate。
- RV 和 backup 工具移动端负载清单可编辑。
- 太阳能页面链接 PVWatts 或专业建议。
- 所有太阳能 / 逆变器 / 备电页面有安全边界。

## Phase 4：内容、SEO 和上线准备

目标：完成可索引、可部署、可审核的站点。

任务：

- 补首页 Tool hub。
- 补 Appliance wattage chart。
- 补 Watts vs kWh vs Wh。
- 补 Battery depth of discharge。
- 补 Peak sun hours explained。
- 补 Appliance wattage worksheet。
- 补 About、Contact、Privacy、Terms、Disclaimer。
- 每页配置 title、description、canonical。
- 每页配置 WebApplication / Article / FAQPage / BreadcrumbList schema。
- 创建 sitemap。
- 创建 robots。
- 检查所有页面 200。
- 检查移动端布局。
- 检查广告占位不靠近按钮。
- 运行 lint。
- 运行 typecheck。
- 运行 unit tests。
- 运行 build。
- 用 Playwright 检查核心流程。

验收：

- robots.txt 正常。
- sitemap.xml 正常。
- canonical 正常。
- 页面 200。
- WebApplication / FAQ / Article schema 正常。
- Core Web Vitals 不被大型脚本拖垮。
- About、Contact、Privacy、Terms、Disclaimer 完成。

## Phase 5：部署和验证

目标：发布可被索引、可验证的正式站点。

任务：

- 创建 GitHub 仓库。
- 推送代码到 GitHub。
- 创建 Vercel 项目。
- 配置环境变量。
- 部署 preview。
- 检查 preview 页面。
- 绑定正式域名。
- 检查正式域名 200。
- 检查 sitemap、robots、canonical 使用正式域名。
- 配置 Search Console。
- 提交 sitemap。
- 请求索引首页、核心工具页和主要长尾页。
- 配置 analytics。
- 配置 AdSense 准备项。
- 添加 `ads.txt`。

验收：

- 正式域名首页返回 200。
- 所有核心工具页返回 200。
- sitemap 返回 200 且格式正确。
- robots 指向 sitemap。
- Search Console 能提交 sitemap。
- analytics 能收到核心工具事件。
- 没有把 Vercel preview 域名写进 canonical、sitemap、robots、Open Graph 或文档。

## Phase 6：内容扩张

只在上线后数据证明有效时继续。

按 Search Console query 添加：

- appliance-specific pages。
- battery capacity pages。
- solar panel wattage pages。
- scenario pages。
- country / region electricity cost pages。
- comparison templates。

不扩展：

- wire / breaker / code。
- medical backup guarantee。
- whole-home electrical load calculation。
- rooftop solar quote。
- battery pack design。

---

## 14. 测试计划

### 14.1 单元测试

必须覆盖：

- watts to kWh。
- daily / monthly / yearly kWh。
- electricity cost。
- amps / volts / watts。
- Ah to Wh。
- usable battery Wh。
- AC inverter runtime。
- DC runtime。
- duty cycle average watts。
- inverter continuous watts。
- inverter surge watts。
- solar daily production。
- panel watts needed。
- solar charge time。
- days to charge。
- backup required battery Wh。
- load list total running watts。
- load list AC / DC Wh。
- share URL encode / decode。
- CSV export。

### 14.2 页面测试

必须覆盖：

- 首页能进入所有核心工具。
- Watts to kWh 可输出 kWh 和 cost。
- Appliance Running Cost 可选择 preset 并覆盖 watts。
- Refrigerator / Space Heater / AC 长尾页预填参数。
- Battery Runtime 可用 Wh 或 Ah + V。
- Portable Power Station 可切换 AC/DC。
- Inverter Size 可输出 continuous 和 surge。
- Solar Panel Size 可输出 panel watts。
- Solar Charge Time 可输出 hours / days。
- RV Solar 负载清单可增删改。
- Backup Power 可标记 essential load。
- Copy result 可用。
- Copy load table 可用。
- CSV export 可用。
- Share URL 可还原输入。
- 校验错误能显示。
- 移动端负载清单可操作。

### 14.3 SEO 和合规检查

必须覆盖：

- 每页只有一个 H1。
- 每页有 title 和 description。
- 每页有 canonical。
- sitemap 包含所有目标页面。
- robots 不阻止核心页面。
- FAQ structured data 与页面内容一致。
- WebApplication structured data 与工具功能一致。
- 所有结果标注 estimate。
- 所有太阳能、逆变器、备电页面有安全边界。
- 页面不是 thin content。

---

## 15. 验收标准

### 15.1 工具可用性

- 用户进入页面 5 秒内知道输入什么。
- 输入变化后结果即时更新。
- 负数、空值、极端值有错误提示。
- 结果卡显示主要结果、公式和假设。
- 结果可复制、分享、下载 CSV。
- 移动端负载清单可编辑。

### 15.2 内容质量

每个工具页必须有：

- 工具本体。
- 公式。
- worked example。
- assumptions。
- what is included。
- what is not included。
- safety disclaimer。
- official or high-trust sources。
- FAQ。
- related calculators。

每个长尾页必须有：

- 具体场景。
- 预填工具。
- 公式解释。
- 示例计算。
- 常见错误。
- 边界提醒。
- CTA 回主工具。

### 15.3 可信度

- 所有结果标注 estimate。
- 所有 preset 可编辑。
- 所有来源有链接。
- 所有太阳能 / 逆变器 / 备电页面有安全边界。
- 不出现电工、医疗、安装保证。
- 不使用 guaranteed runtime、exact solar output、safe for medical backup、code-compliant electrical design、electrician-approved。

### 15.4 SEO 技术

- robots.txt 正常。
- sitemap.xml 正常。
- canonical 正常。
- 页面 200。
- WebApplication / FAQ / Article schema 正常。
- Core Web Vitals 不被大型脚本拖垮。

### 15.5 AdSense 准备

- About、Contact、Privacy、Terms、Disclaimer 完成。
- 页面不是薄工具。
- 广告位不靠近按钮。
- 无广告状态下页面依然有独立价值。
- 模板下载按钮附近不放广告。

---

## 16. 上线后指标和决策

### 16.1 上线后 30 天

目标：

- Search Console 出现 500+ impressions。
- 至少 5 个页面有 impressions。
- 工具交互率 > 10%。
- 至少 50 次计算事件。
- 至少 10 次 copy / share / export。

行动：

- 修复未索引页面。
- 优化有 impressions 但 CTR 低的 title 和 description。
- 给有曝光页面补示例、FAQ、模板入口。
- 不急于扩展 wire / breaker / code、medical backup 或 roof solar quote。

### 16.2 上线后 90 天

目标：

- 月自然点击 > 300。
- 月计算次数 > 1,500。
- 至少 15 个长尾词有 impressions。
- 3 个以上页面有非品牌点击。
- 模板下载转化率 > 1%。

继续扩展条件：

- Watts to kWh、Appliance、Battery Runtime、Portable Power Station 或 Solar 至少一个主题形成稳定入口。
- copy / share / export 行为证明工具有复用价值。
- appliance 或 scenario 查询开始出现。
- 模板页有下载或点击。

### 16.3 上线后 180 天

目标：

- 月自然点击 > 2,000。
- 月计算次数 > 10,000。
- 至少一个页面进入核心长尾前 10。
- Affiliate 或模板有明确点击信号。
- 用户搜索查询开始暴露新的 appliance / scenario 长尾。

### 16.4 12 个月目标

- 80-120 个高质量页面。
- 月自然 PV 10,000-30,000 为现实目标。
- 月自然 PV 50,000+ 为做得好的目标。
- AdSense 作为底层现金流，真正上限来自 affiliate、模板和后续工具扩展。

### 16.5 硬停止条件

满足任意条件应暂停：

- 上线 60 天后 Search Console 几乎没有 impressions。
- 主要工具交互率低于 5%。
- 用户反馈集中在“结果不可信”且无法通过可编辑输入解决。
- 页面为了长尾批量生成但没有实际工具或示例。
- 需要进入 wire / breaker / code / medical safety 才能继续扩展。
- Affiliate 点击远高于工具交互，说明页面可能变薄。
- Google AdSense 或 Search Console 提示低价值内容，且无法补充实质内容。

---

## 17. 风险控制

### 17.1 安全边界风险

处理方式：

- 不做 wire / breaker / fuse / cable length calculator。
- 不做 whole-home electrical load calculation。
- 所有逆变器、太阳能、备电页面显示 safety disclaimer。
- 明确建议用户查产品说明书和咨询专业人士。

### 17.2 准确性风险

处理方式：

- 所有结果标注 estimate。
- 所有 preset 可编辑。
- 显示公式和假设。
- 明确说明实际 watts、duty cycle、电价、温度、效率差异很大。

### 17.3 医疗风险

处理方式：

- MVP 暂不做 CPAP 专页。
- 任何医疗设备相关内容只作为普通 runtime 估算。
- 必须提醒遵循医生、设备厂商、备用电源要求。
- 不承诺停电保障。

### 17.4 太阳能复杂度风险

处理方式：

- 只做 preliminary sizing。
- 链接 PVWatts 和专业建议。
- 不承诺实际发电量。
- 不做 rooftop solar quote、permit、net metering、financing。

### 17.5 搜索竞争风险

处理方式：

- 不硬抢所有头词。
- 用 appliance、battery capacity、scenario 长尾切入。
- 每页加入工具、公式、示例、限制、FAQ、相关页面和模板。

### 17.6 Affiliate 可信度风险

处理方式：

- 第一版不自动品牌推荐。
- 先建立工具可信度，再在结果后给 how to choose 导流。
- 不做虚假的最佳电池薄榜单。
- 产品导流不替代安全建议。

---

## 18. 推荐开发顺序

建议按以下顺序交付：

1. 初始化项目和基础布局。
2. 建立 appliance presets。
3. 建立 electricity rate presets。
4. 建立 battery presets。
5. 建立 solar assumptions。
6. 建立 assumptions / disclaimer 组件。
7. 实现 watts to kWh。
8. 实现 electricity cost。
9. 实现 duty cycle。
10. 实现 Ah to Wh。
11. 实现 battery runtime。
12. 实现 inverter sizing。
13. 实现 solar panel sizing。
14. 实现 solar charge time。
15. 实现 backup required battery Wh。
16. 实现 load list aggregation。
17. 写单元测试。
18. 做 Watts to kWh Calculator。
19. 做 Appliance Running Cost Calculator。
20. 做 Refrigerator、Space Heater、AC 长尾页。
21. 做 Battery Runtime Calculator。
22. 做 Portable Power Station Runtime Calculator。
23. 做 Ah to Wh Calculator。
24. 做 Inverter Size Calculator。
25. 做 Solar Panel Size Calculator。
26. 做 Solar Charge Time Calculator。
27. 做 RV Solar Calculator。
28. 做 Backup Power Calculator。
29. 做 Copy result、Copy load table。
30. 做 Share URL。
31. 做 CSV export。
32. 做 print stylesheet。
33. 补首页 Tool hub。
34. 补 24 个 MVP 页面正文。
35. 补模板和 checklist 页面。
36. 补 About、Contact、Privacy、Terms、Disclaimer。
37. 补 SEO metadata、structured data、sitemap、robots。
38. 跑测试、lint、typecheck、build。
39. 部署 preview。
40. 绑定正式域名。
41. 配置 Search Console 和 analytics。
42. 发布后观察 30 天数据。

---

## 19. 第一版完成定义

第一版完成不是指覆盖所有能源问题，而是指以下闭环完整：

- 有 8 个核心工具页。
- 有 Appliance、Battery / Inverter、Solar / RV 三类长尾页。
- 有 RV solar load worksheet、Home backup checklist、Appliance wattage worksheet。
- 有 appliance presets、electricity rate presets、battery presets、solar assumptions。
- 所有 preset 可编辑，并有来源和更新时间。
- 所有工具可即时计算、复制、分享、导出 CSV。
- 所有工具页有公式、worked example、assumptions、FAQ、来源和安全边界。
- 不登录、不上传账单、不处理地址、不做电工设计、不承诺医疗或安装安全。
- 有 sitemap、robots、canonical、结构化数据。
- 有 Privacy、Terms、Contact、About、Disclaimer。
- 有 Search Console 验证。
- 有 30 / 90 / 180 天继续或停止判断标准。

这个 MVP 的目标是验证：

> 用户在搜索电器耗电、电池能跑多久、便携电源够不够、需要多大逆变器或太阳能板时，是否会用这个工具站即时得到电费、续航、容量和小型太阳能估算，并实际复制、分享、导出负载表或模板。

