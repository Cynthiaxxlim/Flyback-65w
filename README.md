# Flyback-65w
65 W 准谐振反激（QR Flyback）开关电源
# 65W Quasi-Resonant (QR) Flyback AC-DC Power Supply

![Status](https://img.shields.io/badge/Status-Preliminary_Review_(Rev_0.1)-orange)
![Tool](https://img.shields.io/badge/EDA-KiCad-blue)
![Input](https://img.shields.io/badge/Input-90--265_Vac-green)
![Output](https://img.shields.io/badge/Output-20V_/_3.25A_(65W)-brightgreen)

基于 **NCP1342** 原边准谐振（QR）控制器与 **UCC24612** 副边同步整流（SR）控制器的 **65W 隔离型反激式 AC-DC 开关电源**设计。支持全球宽电压输入（90–265 Vac），提供固定 20V / 3.25A 直流输出。

> **⚠️ 安全声明 (Safety Notice)**  
> 本项目包含市电高压（AC Mains）设计，`PRI_GND` 为危险热地（Hazardous Primary Ground），`SEC_GND` 为隔离安全地。本项目当前处于 **Preliminary（Rev 0.1）原理图评审阶段**，部分阻容参数（TBD）尚需进一步核算与仿真验证。切勿在未经过严格安规检查和隔离保护的情况下直接通电测试。

---

## 📋 核心规格 (Specifications)

| 参数 | 规格指标 | 备注 |
| :--- | :--- | :--- |
| **输入电压** | 90 – 265 Vac | 全球通用宽电压输入 |
| **输出电压 / 电流** | 20 V / 3.25 A | 固定输出 |
| **额定输出功率** | 65 W | - |
| **拓扑结构** | 准谐振反激 (QR Flyback) | 原边谷底开通 (ZCD) + 副边同步整流 (SR) |
| **原边控制器** | NCP1342 | 集成高压启动、X2 电容放电、Brown-in/out |
| **副边同步整流** | UCC24612 | 驱动 150V NMOS 替代肖特基二极管 |
| **变压器目标感量** | 180 μH | 励磁电感 $L_m$（ATQ2516 磁芯，待最终核算） |
| **反馈方式** | TL431 + PC817 光耦 | Type II 二型隔离电压反馈补偿 |

---

## 🏗️ 电路模块架构 (Circuit Architecture)

原理图（`Flyback65W.kicad_sch`）按功能清晰划分为 6 个模块：

1. **01 AC INPUT / EMI / RECTIFIER（输入滤波与整流）**
   - 包含保险丝（T2A/250VAC）、压敏电阻（MOV）、NTC 防浪涌电阻、共模电感与 X2 安规电容。
   - 采用整流桥（GBU4K）结合 **π 型 C-L-C 差模滤波**（双 68μF/450V 电解电容 + 220μH 电感），抑制传导噪声并分摊纹波电流。
2. **02 PRIMARY POWER STAGE / RCD（原边功率级与吸收钳位）**
   - 选用 650V 高压 NMOS 作为主开关管，搭配 RCD 漏感吸收钳位网络（抑制关断电压尖峰）与低感值电流采样电阻（0.22Ω）。
3. **03 NCP1342 / STARTUP / AUX SUPPLY（控制与辅助供电）**
   - 复用 `HV` 引脚通过双二极管（US1M）半波采样交流输入，实现**高压启动、Brown-in/out 欠压保护与 X2 电容自动泄放**。
   - 配合辅助绕组实现 ZCD 谷底检测、OPP 过功率补偿，并在 `FAULT` 引脚挂接 NTC 实现过温保护（OTP）。
4. **04 20V OUTPUT / SYNCHRONOUS RECTIFIER（副边同步整流）**
   - 采用 **UCC24612** 驱动 150V NMOS 进行主动同步整流，显著降低大电流输出下的导通发热，提升整机转换效率。
5. **05 ISOLATED VOLTAGE FEEDBACK（隔离反馈环路）**
   - 基于 **TL431 + PC817** 构建隔离稳压环路，采用 **Type II 补偿网络**（两极点一零点）确保系统稳态精度与动态响应稳定性。
6. **06 AUX OVP / DESIGN REVIEW（辅助过压保护与设计备注）**
   - 通过 22V 齐纳二极管构建辅助绕组过压保护（OVP）支路接入 `FAULT` 引脚，实现异常工况安全关断。
