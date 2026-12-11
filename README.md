# 居家办公（WFH）的随机对照实验：Bloom–Liang–Roberts–Ying 携程研究与远程工作生产率

- 日期 / date: 2026-12-11 17:20 (Asia/Shanghai)
- 学科 / field: Economics（诺贝尔经济学奖轨道）
- 状态 / status: Open — 形式化表述占位，未证明 / formal statement placeholder, NOT proved

> 诚实边界：本仓库把「本年度有望获得诺贝尔奖」作为基于公开热度与影响力的选题判断，**不构成获奖预测**，也不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 研究背景

远程办公（working from home, WFH）在新冠疫情前后成为组织管理与劳动经济学的核心议题：企业担心员工脱离现场监督后「在家偷懒」，员工则看重通勤节省与灵活安排。把这一问题从口号争论转向可信因果识别的里程碑，是 Nicholas Bloom（斯坦福大学）、James Liang（梁建章，携程）、John Roberts（斯坦福）与 Zhichun Jenny Ying 合作、2015 年发表于《经济学季刊》（Quarterly Journal of Economics, QJE 130(1): 165–218）的论文《Does Working from Home Work? Evidence from a Chinese Experiment》（居家办公有效吗？来自一项中国实验的证据）。

实验对象为纳斯达克上市、约 16000 名员工的中国旅行社携程（Ctrip）位于上海与南通的呼叫中心。2010 年 12 月 6 日启动、为期九个月：上海呼叫中心机票与酒店预订部门共 996 名客服中约 508 人自愿参加，经「至少六个月任期、家中有宽带、有独立办公房间」三项条件筛选后 249 人合格；按生日奇偶随机分组——偶数生日进入实验组居家、奇数生日留在办公室作为对照。实验组采取混合安排：每周四个班次在家、第五个班次回办公室；两组使用相同 IT 设备、相同工单流程、相同薪酬与晋升机制，唯一系统差异是工作地点，从而把 WFH（flexi-place）与弹性工时（flexi-time）等捆绑因素分离。

主要结果：九个月内居家员工绩效上升约 13%，其中约 9% 来自在岗登录分钟数增加（休息与病假减少、无需通勤），约 4% 来自每分钟呼叫量提高（归因于更安静便利的居家环境）；对照组未受溢出影响；居家员工离职率减半（下降约 50%）、工作满意度更高，通话质量未下降；唯一代价是在绩效相同条件下晋升率下降，作者归因于与团队主管面对面接触和培训机会减少。实验成功后携程向全公司推广并允许实验员工重新选择，过半员工改换选择，选择与学习效应使总增益进一步翻倍至约 22%。

需要划界：Nicholas Bloom 同时是经济政策不确定性（EPU，Baker–Bloom–Davis 报纸词频指数）研究的共同作者，该方向已在本系列另一仓库单独建仓；本仓库聚焦其 WFH 组织随机实验这条独立研究线。该远程工作方向本身迄今未获诺贝尔经济学奖；2026 年经济学奖已授予 Robert E. Hall 与 Michael Woodford（货币政策/信息经济学方向），本课题予以避让。

## 待解命题

本方向不是一个可被数学证明的定理，而是一个经验因果与组织评估意义上的开放议题（仓库仅以 Lean 4 占位 stub 表示）：

> 携程呼叫中心场景下测得的 WFH 生产率、留任与满意度收益，在何种职业类型、团队规模、居家环境与混合排班条件下可外推？在缺少面对面接触带来的晋升损失、协作弱化、创新外溢减少等代价被计入后，远程/混合办公对企业与劳动者的净效应如何随岗位与时期变化？

可被进一步考察的子问题包括：常规重复性任务岗位与需要协作/创造性岗位的 WFH 效应差异；混合排班比例（全居家 vs 每周 1–2 天到岗）与绩效、晋升、创新的关系；自选择效应与学习效应如何分解；疫情强制远程与自愿选择远程在生产率上的差异；远程办公对区域房价、通勤与劳动力地理分布的长期影响。

## 预期贡献

- 记录一项用企业内部随机对照试验识别 WFH 因果效应的里程碑研究：分组设计、混合排班、绩效分解（分钟数 vs 每分钟呼叫）、离职与晋升结果。
- 区分 WFH（工作地点）与弹性工时（工作时间），并与同作者的 EPU 不确定性研究线划清边界。
- 提供来源可追溯至 QJE 原文、J-PAL 评估与 AEA 工作论文的事实档案，供后续核对样本量、分组规则与效应量。

## 局限与风险

- 「有望获奖」是选题判断而非预测：WFH 实验与远程工作经济学本身迄今未获诺贝尔经济学奖，本仓库不对任何未来获奖作断言。
- 经验因果主张无法用定理证明，`candidateStatement` 仅为占位 `True`，`sorry` 是开放目标，不构成论证完成。
- 内部效度强（随机分组）但外部效度有限：样本为呼叫中心重复性电话服务岗位，效应不能直接外推到研发、管理、创意或强协作岗位；九个月期限、2010–2011 年环境与疫情后混合办公生态不同。
- 效应量（13%、50% 离职下降、22% 重选后增益）来自原文报告，不同转引口径（如每名员工年节省成本金额）应以 QJE 原文为准，引用前核对原始论文。

## 关键资料 References

1. 原文：Bloom N., Liang J., Roberts J., Ying Z. J. (2015), Does Working from Home Work? Evidence from a Chinese Experiment, *Quarterly Journal of Economics* 130(1): 165–218（Oxford Academic）：https://academic.oup.com/qje/article-abstract/130/1/165/2337855
2. J-PAL（Abdul Latif Jameel 贫困行动实验室）对该 Ctrip 评估的项目页（样本、分组、绩效与晋升结果）：https://www.povertyactionlab.org/es/print/pdf/node/1784
3. AEA 2013 年会工作论文 PDF（实验设计、996/508/249 样本链、五项主要结果）：https://www.aeaweb.org/conference/2013/retrieve.php?pdfid=495
4. IFPTE 远程办公—生产率文献综述（含 Choudhury et al. 2020 美国专利商标局 WFA 自然实验等后续证据）：http://www.ifpte98.org/uploads/1/2/5/6/125650919/teleworking_lit_review.pdf
5. Clarivate 2025 引文桂冠公告（经济学领域涵盖远程办公、自动化、不平等与文化/歧视的经济影响，Bloom 为不确定性方向得主）：https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
6. MIT Economics 2025 引文桂冠公告（Autor–Katz、Bertrand–Mullainathan、Bloom 三人组）：https://economics.mit.edu/news/david-autor-and-sendhil-mullainathan-named-2025-clarivate-citation-laureates

## 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 逐条对齐的英文摘要
├── Topic.lean       # Lean 4 开放命题占位 stub（经验课题无自然数学定理）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开资料的调研整理，不主张对期刊论文或研究事实的版权。
