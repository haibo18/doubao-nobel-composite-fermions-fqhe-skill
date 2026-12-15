# 复合费米子与分数量子霍尔效应的 Jain 序列理论

- **日期 / Date：** 2026-12-16 03:08（Asia/Shanghai）
- **学科 / Field：** 物理学（凝聚态理论，分数量子霍尔效应）
- **状态 / Status：** Open — formal statement, NOT proved
- **许可 / License：** Apache-2.0

> 诚实边界：「有望获奖」是基于公开研究热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；本仓库仅整理公开文献。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 1. 研究背景

将电子限制在二维半导体异质结的平面内，并施加极强磁场、冷却至极低温时，霍尔电阻不再随磁场连续变化，而是在一系列特殊值上形成量子化平台、平台间为零纵向电阻。整数量子霍尔效应（IQHE）在填充因子 ν 为整数时出现，可由无相互作用电子在分立朗道能级上的填充解释。

1982 年，实验在更低填充因子处发现一系列分数霍尔平台，即分数量子霍尔效应（FQHE）：霍尔电阻量子化为 h/(νe²)，ν 取 1/3、2/5、3/7、2/3 等分数，且低能激发携带分数电荷。1998 年诺贝尔物理学奖授予实验发现新量子流体及其分数电荷激发的崔琦（Daniel Tsui）、施特默（Horst Störmer）与劳克林（Robert Laughlin）；劳克林提出的多体波函数描述了 ν=1/3 等基态，但大量分数态为何按特定序列出现、强相互作用如何可被理解，仍是开放理论问题。

Jainendra K. Jain（1960-01-17 生于印度；1979 年斋浦尔 Maharaja College 本科，1981 年印度理工学院坎普尔分校物理硕士，1985 年石溪大学博士，导师 Philip B. Allen 与 Steven Kivelson；1988 年马里兰大学博后，1989 年耶鲁大学博后，同年回石溪任教，1998 年起任宾夕法尼亚州立大学 Erwin W. Mueller 讲席教授、后为 Evan Pugh University Professor 与 Eberly Chair）于 1988—1989 年提出复合费米子（composite fermion, CF）概念：电子俘获偶数个量子磁通管（2m 个磁通量子 Φ₀ = h/e），形成一种新的弱相互作用费米型准粒子；强相互作用电子系统被映射为复合费米子在有效磁场中近自由运动的系统，于是 FQHE 被重新解释为复合费米子的整数量子霍尔效应。

## 2. 待解命题（开放目标）

复合费米子方案把强相互作用二维电子气的 FQHE 映射为复合费米子在有效磁场 B* = B − 2mΦ₀n 下的 IQHE，从而给出 Jain 序列 ν = p/(2mp ± 1)（p 为整数、m 为正整数）。半满朗道能级 ν = 1/2 对应 B* = 0，复合费米子形成费米海。待解问题包括：

1. 复合费米子图像在何种参数范围（朗道能级混合、有限温度、无序、电子—电子相互作用强度）内定量成立，其有效质量、回旋半径与自旋极化如何由微观电子哈密顿量自洽给出；
2. 非阿贝尔分数量子霍尔态（如 ν = 5/2）能否纳入或需要超越复合费米子统计的描述，与马约拉纳零能模、拓扑量子计算的关系；
3. 零磁场下（无外磁场的石墨烯、狄拉克材料等）实现类复合费米子态的理论判据与实验证据是否充分一致；
4. 复合费米子金属、晶体、铁磁、超导等衍生相的统一分类。

本仓库的 `candidateStatement` 仅为占位命题 `True`，`sorry` 为开放目标，不代表上述命题已被证明。

## 3. 预期贡献

- 以统一框架解释 IQHE 与 FQHE：分数平台序列由复合费米子填充整数朗道能级产生，减少了逐一构造多体波函数的负担；
- 预言并组织 Jain 序列，与实验观测到的大量分数态对应；
- 为半满朗道能级的费米海、复合费米子回旋半径测量（磁聚焦、Shubnikov–de Haas 振荡周期）提供理论语言；
- 为后续非阿贝尔态、双层体系 BEC、零场复合费米子等研究提供概念基础。

## 4. 关键里程碑

1. **1989 PRL：** Jain, Composite fermion approach to the fractional quantum Hall effect, Phys. Rev. Lett. 63, 199–202（DOI 10.1103/PhysRevLett.63.199），提出电子绑定 2m 个磁通量子形成复合费米子、将 FQHE 映射为 CF 的 IQHE。
2. **1990 PRB：** Jain, Theory of the fractional quantum Hall effect, Phys. Rev. B 41, 7653–7665（DOI 10.1103/PhysRevB.41.7653），系统展开 CF 理论与 Jain 序列 ν = p/(2mp ± 1)。
3. **2002 APS Buckley 奖：** Jain 与 Nicholas Read、Robert Willett 共享美国物理学会 Oliver E. Buckley 凝聚态物理奖，授词为对理论与实验建立半满朗道能级及其他量子霍尔体系的复合费米子模型。
4. **2007 专著：** Jain, Composite Fermions, Cambridge University Press，系统整理 CF 理论。
5. **2025 Wolf 奖：** Jain 与魏茨曼研究所 Mordehai（Moty）Heiblum（复合费米子实验验证先驱）、加州理工 James Eisenstein（共同发现 5/2 分数量子霍尔态、双层体系 BEC）共享 2025 年沃尔夫物理学奖，表彰对强磁场二维电子系统独特性质的理论与实验理解。

## 5. 认可与获奖记录（非诺贝尔奖）

- 2002 年 APS Oliver E. Buckley 凝聚态物理奖（与 Read、Willett 共享）；
- 1997 年 APS Fellow；1991 年 Alfred P. Sloan Fellowship；1996 年 Guggenheim Fellowship；
- 2008 年当选美国艺术与科学院院士；2021 年当选美国国家科学院院士；2024 年当选印度国家科学院外籍院士；
- 2025 年沃尔夫物理学奖（与 Heiblum、Eisenstein 共享）；
- 迄今未获诺贝尔物理学奖；提名保密 50 年，无公开可核实正式提名。1998 年诺贝尔物理学奖（Laughlin、Störmer、Tsui）授予 FQHE 的实验发现与分数电荷激发，属不同贡献，不并入本仓主体。

## 6. 应用场景与研究/实验方法

- **研究方向：** 拓扑量子物态、任意子统计、非阿贝尔态与拓扑量子计算、强关联二维电子体系；
- **实验平台：** GaAs/AlGaAs 调制掺杂二维电子气、石墨烯与双层/转角二维材料；磁聚焦、Shubnikov–de Haas 振荡测复合费米子回旋半径，可压缩态测量，微波/输运谱学；
- **工艺要点（实验侧）：** 分子束外延（MBE）生长高质量调制掺杂异质结，低电子密度与高迁移率（10⁶–10⁷ cm²/V·s 量级），稀释制冷至 mK 温区，强磁场（十至数十特斯拉）下霍尔与纵向输运测量。

## 7. 局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不预测获奖、非原创成果；提名保密，无公开可核实正式提名，Jain、Heiblum、Eisenstein 迄今未获诺贝尔物理学奖；
- 复合费米子是有效准粒子图像，非微观第一性原理证明；有效质量与相互作用依赖朗道能级混合、温度、无序，定量预测需数值（对角化、张量网络、QMC）辅助；
- ν = 5/2 等非阿贝尔态的归属仍有争议，CF 图像并非全部量子霍尔相的最终描述；
- 零磁场复合费米子为近年新方向，实验证据与理论判据仍在积累；
- `candidateStatement` 占位 `True`、`sorry` 未证，云端无 Lean/Mathlib 不保证 `lake build`。

## 8. 关键资料 References

- Jain, Composite fermion approach to the fractional quantum Hall effect, Phys. Rev. Lett. 63, 199–202 (1989), DOI 10.1103/PhysRevLett.63.199.
- Jain, Theory of the fractional quantum Hall effect, Phys. Rev. B 41, 7653–7665 (1990), DOI 10.1103/PhysRevB.41.7653.
- Jain, Composite Fermions, Cambridge University Press, 2007（专著）.
- Penn State Eberly College: Science Matters: Jainendra Jain, https://science.psu.edu/impact/jain .
- Penn State News: Jainendra Jain named 2025 Wolf Prize laureate in physics, https://www.psu.edu/news/eberly-college-science/story/jainendra-jain-named-2025-wolf-prize-laureate-physics .
- IIT Kanpur DORA profile of Prof. Jainendra K. Jain（奖项与履历）, https://iitk.ac.in/dora/profile/prof-jainendra-k-jain .
- Wolf Foundation 2025 Physics laureates（Jain / Heiblum / Eisenstein）, https://wolffund.org.il/ .
- Nature India Q&A: Entirely new particles can be created in the laboratory (Jain 访谈), https://www.nature.com/articles/d44151-026-00120-x .
- 诺贝尔物理学奖名录（核对已获奖项避让）, https://www.nobelprize.org/prizes/lists/all-nobel-prizes-in-physics/all/ .

## 9. 仓库结构

```
.
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要（与中文章节逐条对齐）
├── Topic.lean         # Lean 4 开放命题占位 stub（sorry 未证）
├── lakefile.toml     # Lake 构建配置（lean_lib: NobelDaily）
├── lean-toolchain    # 工具链固定 leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 10. 许可

本仓库内容采用 Apache-2.0 许可证。`candidateStatement` 与 `theorem candidate` 为形式化占位，不构成数学证明或原创科研结论。
