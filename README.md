# 内质网未折叠蛋白反应（UPR）与 ER 应激信号通路

- 日期 / date: 2026-12-05 23:09 (Asia/Shanghai)
- 学科 / field: 生理学或医学 / Physiology or Medicine
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

真核细胞中，约三分之一的蛋白质在内质网（ER）中完成折叠、组装与成熟，再被分泌到胞外或转运到细胞表面。当 ER 内未折叠或错误折叠蛋白积累、折叠负载超过折叠能力时，细胞会启动一套从 ER 腔向细胞核传导的信号程序，即未折叠蛋白反应（unfolded protein response, UPR），用以提升折叠能力、降解错误折叠蛋白，或在适应失败时走向凋亡。

里程碑进展：

- 1992 年，森和俊（Kazutoshi Mori，当时在 Gething 与 Sambrook 位于 UT Southwestern 的实验室）在研究酵母 KAR2（BiP）基因时，鉴定出一段 22 bp、可被未折叠蛋白诱导的启动子元件（UPRE）。
- 1993 年，Mori 与 Peter Walter（加州大学旧金山分校，UCSF）两个实验室几乎同时、独立地鉴定出 ER 跨膜蛋白 IRE1（ERN1）：它兼具蛋白激酶与核糖核酸酶活性，是感知 ER 内未折叠蛋白并向胞质/细胞核传导信号的核心感受器。两组成果背靠背发表于 Cell。
- 1996 年，Mori 与 Walter 分别鉴定出酵母 UPR 的转录因子 Hac1p；IRE1 通过非经典的 mRNA 剪接激活 HAC1，使活性 Hac1p 进入细胞核激活 UPR 靶基因。
- 在哺乳动物中，UPR 分化为三条主要分支：IRE1α 剪接 XBP1 mRNA；PERK 磷酸化翻译起始因子 eIF2α，经 ATF4 重编程翻译程序；ATF6 被剪切后入核。三者协同上调分子伴侣、折叠酶、ER 相关降解（ERAD）与膜脂合成，重构 ER 的折叠容量；应激持续无法缓解时，程序转向细胞凋亡。

荣誉与公开认可：

- 2014 年拉斯克基础医学研究奖授予森和俊（京都大学）与 Peter Walter（UCSF），表彰他们发现 ER 错误折叠蛋白的细胞内质控系统及其向细胞核发出纠正信号的机制。
- 2014 年邵逸夫生命科学与医学奖由 Mori 与 Walter 共享，表彰他们对内质网未折叠蛋白反应的发现。
- Walter 另获 2018 年生命科学突破奖（Breakthrough Prize in Life Sciences）、2015 年 Vilcek 生物医学奖、2012 年 Paul Ehrlich 与 Ludwig Darmstaedter 奖；Mori 于 2005 年获 Wiley Prize。
- 公开检索未发现该方向已被授予诺贝尔生理学或医学奖；本仓库仅作为下一颁奖周期的前沿候选梳理，不做获奖预测。

## 待解命题

本仓库以开放命题（Open conjecture）形式记录这一方向，尚未给出可在 Lean 4 中编译通过的形式化证明。核心可表述为：当 ER 腔内未折叠蛋白负载超过折叠容量时，IRE1、PERK、ATF6 三条应激感受器分支协同把负载信息从 ER 腔传导至细胞核，先尝试恢复折叠稳态；若适应失败，则启动凋亡程序。

形式化 stub 见 Topic.lean：namespace NobelDaily 下以 candidateStatement : Prop := True 记录命题占位，theorem candidate 以 sorry 结束，表示开放目标，而非已完成证明。

## 预期贡献

理解 UPR 对基础细胞生物学与疾病治疗都有价值：

- 阐明细胞器稳态如何通过跨膜感受器与转录重编程被维持，是真核细胞质量控制的核心范式之一。
- 与蛋白折叠病、糖尿病、肿瘤、病毒感染及神经退行性疾病相关；靶向 IRE1、PERK-eIF2α 或 ATF6 分支被视为潜在干预方向，相关小分子（如整合应激反应抑制剂）已进入临床探索。
- 对生物制药有工艺意义：分泌型重组蛋白与抗体的产量、折叠与质量受宿主细胞 ER 折叠能力约束，理解 UPR 有助于优化生产细胞株与培养工艺。

## 局限与风险

- UPR 各分支在不同组织、疾病阶段中可双向作用（既有保护也可促凋亡/促病理），其因果权重与治疗窗口仍有争议，不能把某一方向的观察直接表述为确定结论。
- 本仓库不构成对任何候选者是否获奖的预测，也不代表原创科研成果；选题判断基于公开研究热度、影响力与既有奖项认可。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 是开放目标，不代表证明已完成。
- 临床转化部分尚在探索阶段，疗效与安全性以正式临床试验与监管结论为准。

## 关键资料 References

- Lasker Foundation: Unfolded protein response (2014 Albert Lasker Basic Medical Research Award) — https://laskerfoundation.org/winners/unfolded-protein-response/
- PMC: Kazutoshi Mori and Peter Walter receive the 2014 Albert Lasker Basic Medical Research Award — https://pmc.ncbi.nlm.nih.gov/articles/PMC4191004/
- UCSF Profiles: Peter Walter — awards and honors — https://profiles.ucsf.edu/Peter.Walter
- HHMI: Peter Walter Awarded Shaw Prize (shared with Kazutoshi Mori, 2014) — https://www.hhmi.org/news/peter-walter-awarded-shaw-prize
- PMC: The unfolded protein response: the dawn of a new field (Kazutoshi Mori profile) — https://pmc.ncbi.nlm.nih.gov/articles/PMC4754504/
- Cell: Unpacking the Unfolded Protein Response (UPRE, IRE1, HAC1 milestones) — https://www.cell.com/fulltext/S0092-8674(14)01095-2

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：英文摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）
- lakefile.toml：Lake 工程配置，defaultTargets 与 lean_lib 名为 NobelDaily
- lean-toolchain：固定工具链 leanprover/lean4:v4.37.0-rc1
- .gitignore：忽略构建产物
- CHANGELOG.md：版本变更记录（中英双语）

## 许可 / License

本仓库采用 Apache-2.0 许可。文献事实与观点归各自原始来源所有；仓库文本仅作研究梳理与形式化占位用途。
