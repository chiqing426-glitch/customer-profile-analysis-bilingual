# 双语化变更清单 / Bilingualization Change Manifest

源 Skill / Source: `dist/customer-profile-analysis.zip`
Skill 名 / Name: `customer-profile-analysis`
生成时间 / Generated: 2026-12-17

## 翻译统计 / Translation summary

| 项 / Item | 数量 / Count |
|---|---|
| 文件总数 / Total files | 9 |
| 可译层 / Translatable | 9 |
| 谨慎层 / Cautious（frontmatter 值） | 0（description 在 en 版改写） |
| 冻结层 / Frozen (逐字节) | 0 |

## 翻译文件 / Translated files

| 文件 | 中文版 | 英文版 | 说明 |
|---|---|---|---|
| SKILL.md | 原文 | 全文英译 | name 保持 `customer-profile-analysis`；description 改英文触发词 + "This skill should be used when"；固定中文标签 `待补`/`主力`/置信度标签保留原文 |
| preferences.md | 原文 | 全文英译 | 表格结构与字段值口径保留，标签原文保留 |
| 商用说明.md | 原文 | 全文英译 | 作者署名「迟青 / NMO_chiqing」保留原文不翻译 |
| references/引导式提问链与三分分流.md | 原文 | 全文英译 | 八阶段结构、选项逻辑、类型标签保留 |
| references/校准反问工具箱.md | 原文 | 全文英译 | 八类校准结构与判据保留 |
| references/每轮反思与轮次进度.md | 原文 | 全文英译 | 播报格式与轮次规则保留 |
| references/B2五步分析.md | 原文 | 全文英译 | 五步顺序与置信度标签保留 |
| references/画像字段与置信度.md | 原文 | 全文英译 | 字段模板与标签原文保留 |
| references/营销建议与复诊.md | 原文 | 全文英译 | 四块结构、脱敏规则、话术模板保留 |

## 冻结层哈希比对 / Frozen layer hash check

源 skill 无脚本、无资产、无二进制文件，冻结层为 0；两版文件清单一致（各 9 个），逐文件存在对应。

## 保真校验结果 / Fidelity check

见 `verify_report.md`：**PASS**（FAIL 0 / WARN 0）
- 文件清单一致 ✓　- 与源清单一致 ✓　- name 一致且合规 ✓
- description 双语触发词 ✓　- 无 dotfile ✓　- 扩展名白名单 ✓

## 发布配置 / Publishing config

- 形态：双语双文件/目录
- 仓库内容：`skill/`（`zh/` + `en/`）+ `storefront/`（README 门面）
- 仓库策略：一 skill 一公开仓，目标账号 `chiqing426-glitch`
- 拟定仓库名：`customer-profile-analysis-bilingual`
- 发布节奏：先预览确认再推送

## 待用户确认 / Pending confirmation

- [x] 已预览中文版与英文版 SKILL.md
- [x] 已确认冻结层（本 skill 为空）与文件一一对应
- [ ] 已确认仓库名与公开可见性
- [ ] 同意推送到 GitHub

> 未勾选最后一项前不得推送。/ Do not push until the last item is checked.
