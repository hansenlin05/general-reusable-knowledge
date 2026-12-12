> 来源：2026-12-05 从 `hansenlin05/agent-shared-knowledge` 迁入。原文为跨项目通用方法，与 AI 协作规范分库后归入本库。正文保持原样，不在此文件内独立维护迁移说明。

# 团队交付物与互评审计（跨项目可复用）

从 `AUDIT_METHODOLOGY.md` 拆出的团队协作审计簇，编号保留原节号便于旧指针解析。核心执行清单与过程证据立场留在主文件。

## 二十四、团队文档与个人提交物的递交前审计

- 团队报告审计先做"空/缺"扫描：逐节检查是否有标题无正文、占位符、零表格与图片、目录域缓存页码未刷新、参考条目无文内引用、整段事实无引文。这些比措辞问题更容易直接扣分，且都能用脚本只读查出。
- 用评分细则反查：作业原文写明的重要元素即使在正文里没人负责，也要作为独立项列出，并指明是哪一人的区块、是否只催告不代写。
- 用课程或项目材料给审计结论定权重：写作规范管措辞与证据，报告最佳实践管结构与受众分层，伦理沟通管是否把批评性事实与正面事实同等交代。
- 个人自评表审计只查机械项正确性与事实评语是否和当前共享文件一致；分数属于个人判断，不在未观察口头表现前替本人重算。
- 清理活动工作区时，把过时副本移入隐藏备份并在新档案里留一行指针，比直接删除更安全；活动目录只保留仍被现行文档引用的文件。

## 二十五、评估他人重做的交付物：先分类再定合并方向

成员用另一套方法从零重做海报或报告时，不是在当前版本上打补丁，而是一次完整重写。按四层取样，不能凭整体观感：

1. **结构层**：逐形状导出 id、名称、类型、位置、字号、图像哈希，做文本多重集差与逐索引 diff。命名体系全变、文本块数与表格数明显增减，即可判定从零重做；此时合并方向通常是以已验证版本为底，只挑设计层元素移植。
2. **内容层（一票否决）**：对新增的每个具体数字与每条新引文做来源检索。重点查三类——已被决议移除的文献是否复活、正文声称的稳健性数字是否在权威日志中出现、新引文是否真的支撑所挂理论模型。任一项无一手来源，就不应整包采纳，无论视觉多好。
3. **设计层（可挑可取）**：把版式改进拆成可独立移植的原子项。大量非整数字号说明是模板等比缩放而非有意排版，移植时按项目字号基线重设而不是照搬数值。
4. **渲染层**：导出 PDF 再转图片逐张看图。文本提取会漏掉标题重叠、页脚截断等视觉缺陷；这类缺陷即使内容正确也不可递交。

合并策略：若重做版存在一票否决项，方向固定为"以现行已验证版为底 + 移植设计层原子项"，不要反过来在重做版上修数字。理由是修数字要重跑整链并重新验证全部图；重做版图像哈希与权威图不一致，移植后仍要逐张替换；公式若被退回纯文本下标，重建成本高于在好底稿上加几个框。

附带检查：评估他人版本时顺手核对权威根文件本身（页数、标题位置、锁文件）。改动前仍要按主文件闸门一重新核对各端。

## 二十六、把他人设计原子项移植进排满的既有版面

难点通常不是审美而是空间：现行版面已排满，新元素无法简单叠加。按顺序处理：

1. **先做等价替换清单**：逐个设计项找承载它的既有区块，每项在原区块内替换，不新增区块、不移动栏边界。
2. **来源先于排版**：移植前把每项要显示的数字逐个追到一手日志。日志只给显著性标记时，如实写标记，不要从系数与标准误反推精确 p 值冒充原始输出。
3. **分版迭代渲染**：每完成一批改动存成独立版本，导出 PDF 与图片后逐张看图。常见失败模式：新表末行压到下一区块标题、文本框缩小后内容挤在顶部留下大片空白、字号整体偏小失去层级。发现问题回到上一版重分配该区块内部高度。
4. **不变量脚本化验收**：移植完成后用脚本比对新旧版的署名串、公式下标、每张图哈希、链接图哈希，并扫描禁用数字与禁用引文。图像哈希集合一致说明重排过程没有误替换权威图。
5. **渲染覆盖陷阱**：同名 PDF 已存在时，转换可能跳过不覆盖，导致"改了行高但渲染位置不变"的假象。复验前先删除旧 PDF 再转。

## 二十八、演讲分工与幻灯片制作要分开核对

- 口播稿里的 "Slide N - Name" 通常表示谁讲这一段，不是谁制作这张片子。审计缺页前先读任务说明原文，把演讲槽位归属和幻灯片制作职责分两栏列清；两者常被整合者一人承担，误读会凭空制造缺work指控。
- 同一份作业里不同交付物的视觉口径可能不同：报告的视觉常是软要求，演讲的视觉才可能独立占分。审计时分别引用各自原文，不混用一套标准。
- 补报告视觉优先用文档原生表格：可编辑、可进目录、导出保留文字层，且能直接复用已有参考表的数字，不引入新事实。
- 发现文档里的备份路径引用时，若用户要求删除备份，必须同步改写这些引用。

## 二十九、共享演示文稿的成员更新审计

- 判断共享演示文稿是否被改动，先比哈希与修改时间，再做逐形状 diff（键用页索引加形状 id），比对名称、类型、几何、文字、字号、表格六项。只报真正变化的形状，不要重述整份内容。
- 元数据是他人编辑的可靠信号：最后修改人被清空、修订号归 1、修改时间跳到次日，三者同时出现说明是另一台设备或另一工具保存的。
- 同目录其他文件的时间戳联动能定位改动意图：若讲稿与数据表在演示文稿前后几分钟内被改，把三者一起读，成员往往是把讲稿里的解释同步进幻灯片。
- 成员改动默认只审计不覆盖：先备份当前版本到本地隐藏目录并记哈希，再独立判断内容是否引入生成口径、是否与评分细则或反馈冲突、是否与讲稿一致。措辞小瑕疵如实列出，但不擅自改回共享文件。
- 渲染核对要看有无裁切与溢出，同时注意字号是否为容纳新增文字而被下调；可读性下降但不是错误，列为观察项而非缺陷。
- 痕迹词扫描要用精确词边界，避免把常见词里的子串当命中。

## 三十九、同伴互评表的评价范围

- 个人独立提交的作业不计入同伴互评的团队贡献。每人各自完成一份，交稿本身不构成对小组的协作贡献；把它写进评语或据此扣分，会把个人成绩混入团队评价。评语只写团队项目里的可观察区块、交付时点与质量问题。
- 若某人某一栏分数较低，评语必须指向团队区块的实况，并可在同句说明这对团队交付的影响。不要用个人作业未见这类理由。
- 低分理由要与实际可见状态一致：区块已从空白变为落地时，扣分理由应写成晚交或迟至某次检查才落地，而不是继续写未交；每次重填评语前回共享文件核对当前状态。
- 时限性数字配现在时会造成时效误读。旧报告数字要带期限限定，或用当前官网数字。
- 引语动词要逐字跟一手来源：原文用 said 就不要写 wrote 或 stated，改动归属措辞等于改写引用。

## 四十、自评份额的系统性低估

- 同伴互评里本人一栏常被低估，因为只数具名交付物，漏掉三类隐形工作：① 初期基础设施（分工说明、时间线、共享表格骨架、数据锁定表、审计手册、追踪日志本身）；② 整合与收尾（拼接各人区块、统一声音、参考表重建、全量引用与数字核实、被覆盖内容的恢复、演示文稿重设计、对比度与字号修复）；③ 质量把关（评分缺口审计、死链实测、一手来源复核、缺work催告）。这些都在工作日志里有时间戳，属于可验证的团队贡献。
- 用户要求不要谦虚时，按工作日志逐条取证再上调本人份额，不要凭印象估数；同时按比例下调其他成员，保持每栏合计正好百分之百，并在日志里写明新分数与依据。评语改成短清单式枚举各类工作。
- 自查方法：按文档建立、核心分工、整合收尾、质量把关四桶回顾整个项目时间线，每桶至少找一条带日期的证据；四桶都有内容才算没有漏计。

## 四十一、备考材料必须与当前交付物对齐

- 口试或答辩备考卡、题库、讲稿里的数字，唯一权威来源是当前交付物的已定稿版本，而不是旧日志、历史快照或前几轮记忆。交付物多次改版后，辅助材料最容易残留旧值。
- 对齐方法：先核对交付物文件哈希确认当前版本，再逐面板读全文，把辅助材料里的数字逐项比对。最易残留的三类是样本年份、头条量级、诊断检验的 p 值或 F 值；三类常同时残留，以当前版本为准替换。
- 只报交付物上可见的数字。日志里有、交付物未列的稳健性数值不进口头答案，避免听众追问时无法指认来源。
- 结果变量措辞也按交付物逐字统一，口头答案与海报字面不一致会被视为口径不严。
- 用扫描确认旧值归零，不要靠人工记忆判断应该都改了；改动说明里保留旧值作为修正记录是可以的，答案区一律不留旧值。
- 同一天交付物可能多次改版。每次开始对齐前重新核对哈希，不要把当天早些时候核对过当作当前版本。
- 对齐时不要只改被点名字段：交付物改了数据来源，辅助材料里所有引用该来源的地方都要跟着改。改完做一次同一事实多处出现的交叉扫描。
- 审计范围要如实界定：没有实际考题时只能审计题库内部一致性与交付物对齐度，不能评估预测命中率。

## 四十二、转述型评价的截断边界

- 用户转述第三方书面评价时，末尾可能在半句处截断。截断处的残句只记录原文，不补全、不推断褒贬，也不把推断写进审计结论。判断一个信号能否复用，只看完整句。
- 真实审阅者评语是一手质量信号，但对象若是另一份独立成果，复用的是写作习惯，不是评分条款或该成果的内容。写入手册时用独立标注类别，与评分原文、教学材料分开，避免外推为硬要求。
- 评语中的缺口项要转成可勾选动作才能落地。例如只说需要报价而不给预算量级，会让审批者看不到批准对象；指标只列名称不设阈值，会让继续或停止没有判定依据。两条都应并入检查表，而不是留在叙述里。
- 事实边界与不可判定项分开记录：评语明确说的算事实，截断残句算不确定；两者同一节并列但标注不同，后续检索不会误用。

## 四十五、按评分细则审计"是否只差某人交稿"

- "只差某人交稿"是全局判断，不能只看最显眼的空节。做法是逐节对照评分要素列一个覆盖矩阵：节、明文要求、当前文件是否有对应内容、缺口归属。
- 典型形态：最显眼的空节是某节，但逐节核对发现另一节的多家公司简介里，其中一家缺明文要求的栏位，构成第二个独立缺口。因此"只差某人"的结论不成立。
- 缺口要区分内容空与栏位缺：前者一眼可见，后者藏在正常段落里，需按评分细则逐栏点名才能发现。检查简介类结构时，对每家主体逐一核对全部要求栏位。
- 判断某人是否还需交稿时，把该成员负责的栏位逐一映射到最终文件：已在稿的算清，写错未采纳的算欠。个人提交物按协作边界不催不代写，与团队区块缺口分开计。

## 四十六、把两份文档合并为单一自包含文件

- 当用户明确表示"只想看一份"时，指定保留的主文件成为唯一权威，另一份降级为打印/朗读材料或归档；不要停在"主文件只放索引、答案仍在另一份"的指针式结构，那等于没合并。
- 合并前先备份两份原文件并记哈希，再用章节标题定位切分边界，按块装配，避免逐行编辑长文造成漏项。
- 被并入的长章节要重排编号并同步所有内部交叉引用；装配后扫描旧编号与"完整版见另一文件"类指针，残留必须为 0。
- 被合并材料的题量/条目数要分块计数核对（各小类分别数，不数总数），确保没有在搬运中丢题。
- 新增的结果/数据章节，数字须逐项抄自源输出文件并按源文件核对；注意 Unicode 减号（U+2212）会让 ASCII 负号的字符串匹配漏报，核对前先规范化。
- 更新目录/索引文件里对这两份文件的职责描述，明确哪份是唯一自包含版、哪份已并入；不要让索引继续指向旧的双文件结构。


## 四十七、用上一轮审阅意见回归检验下一份成果

- 拿到审阅者对上一份成果的真实评价后，下一份成果的独立审计应把评价逐条转成可检索的检查项，而不是凭印象判断"像不像"。做法：为每条评价写一个检索式或计数项（某类词命中数、某节词数、某字段是否齐全），把结果贴上，命中与未命中分开陈述。
- 审阅者指出的缺口最值得回归检验，因为它会在同一作者的下一次产出中复发。本轮实测：被指出"只说需要报价却不给预算量级，审批者看不到批准对象"，下一份报告的策略节里 budget/range/estimate/quote 命中全为 0、金额 token 为 0，完全重现且更严重，因为连金额这个动作都没有。缺口项若未在写作环节转成可勾选要求，复发概率极高。
- 判断"结构完整"不能只看标题齐不齐，要逐节实测正文词数，并把开篇承诺与逐节兑现对照。本轮实测：六节标题齐全，但其中一节正文 0 词，而开篇明写会讲该节内容，承诺与兑现断裂。标题齐备等于结构完整是常见误判。
- 复用上一轮成果的证据层做独立审计，既省重复联网，也保持口径一致。规则：凡既有档案已标为已核实的数字与断言，本轮只核对主稿是否与之一致；只有主稿出现档案未收录的新断言才需要新核。新审计章节追加在既有档案末尾，不重开新文件。
- 沿用上一轮审阅者认可的写法时也要逐项确认是否仍在。本轮实测：被肯定的"证据诚实"仍在（负面数据照实写、偏好不写成需求），但被肯定的"超出底线的社会政治维度"已完全消失，相关词命中 0。优点不会自动继承，要单独查。
- 匿名同伴贡献评分表的评语按"审阅者是不清楚组内分工的普通听众"写：删掉内部代号（工作区名、节号、工具名、自建表名），首次出现必要的非作业术语时给一句白话解释。每项极低或极高分数必须配可核查证据；未交稿按未交稿处理，但已交的部分要如实写出，不能写成完全零贡献。分数量表每列须重新加总到满分，改一人分数后其余人同步重分配。

## 五十、前置页审计与致谢内容边界

- 递交前把前置页当独立区块审计：标题页、摘要、导言摘要、序、出版信息、目录、表图清单逐块查空段、占位符、缩进与行距。占位符扫描用正则匹配 "to be supplied/insert/TODO/TBD" 一类方括号文字，比目视可靠。
- 致谢只写非作者贡献与资助披露：资助机构与编号、数据或技术协助、编辑/研讨评论、利益冲突与免责声明。不要把团队内部分工、工具使用或决策过程写进致谢或序；那属于过程元信息。
- 无外部资助的本科课程论文没有义务编造致谢内容。宁可留空或只写真实的课程指导与数据提供感谢，也不要虚构资助编号、姓名或许可。
- Front-matter conventions are jurisdiction-specific. A journal style guide may put acknowledgments in a first-page footnote and omit a preface, while a university thesis guide requires a preface with a student-contribution statement. When a reviewer asks whether to keep a preface, cite both sources, keep it if the university guide requires it, and write a short substantive-thanks acknowledgment rather than adding team division-of-labour detail.

## 五十一、分段词数与题注加粗的口径

- 稿件要求常给分段词数而不是全文总词数。封面总数合理不能替代逐节核算；占位符节可能只有几个词，必须单独报出。
- AEA 风格指南不要求 Table/Figure/Notes 关键词加粗。图表题注与注释全篇统一不加粗是稳妥默认，除非课程模板或目标期刊另有明文。
- 出版信息只放真实可核项目：通讯作者联系方式、分类码、关键词、致谢。资助与利益冲突只在真实存在时写，不为填满版面编造。
- Reviewer notes on a results section often target wording that implies a stronger claim than the estimate supports. Replace "survives a placebo test" with the concrete fact (the prior-year estimate stays negative after adding next-year spending, and the next-year coefficient is imprecise), and align the plain-language summary with the abstract on which side of the gap moves. When a control's predicted sign depends on the gap being defined as father minus mother, state the channel in that direction or leave the sign unsigned.
- A robustness note that justifies keeping the untrimmed model by "retaining all observations" is wrong when trimming only changes extreme values and both models use the same count. Justify instead with the small change in the estimate and the fit statistic to three decimals.
- When a table is described as adding controls one at a time, state whether the additions run across rows or columns and name the row that repeats the full model. A subgroup table that splits a sample should carry the full-sample row so the reader can compare against the split without opening another table.
- Reference-list URLs should be live hyperlinks even when the citation format displays them as plain text. Verify the DOI target by metadata (title, authors, year, venue), not just by a successful resolution; dataset landing pages often carry a generic title while resolving to the correct archive.
- In a course paper governed by an author-date style guide, keep citation grammar aligned with its explicit author-count rule, and attach a page number when citing a numerical result from another study. If the literature review is still a placeholder, uncited references can be legitimate pending sources; report them rather than deleting them.
- A reviewer's conditional suggestion to reorient a subset table should be checked against earlier scoring comments. If a prior rubric deduction explicitly required column titles to name the sample, convert the sample groups into columns and state that orientation in the note.
- Before adding a figure that a reviewer says is missing, inspect the current deliverable. A chart described as "on the poster" may already be embedded there; the useful action is then to add the same chart to the paper with its own caption, note, in-text pointer, and list entry.
- A confidential peer evaluation drafted mid-project can become factually false before its submission date: a member recorded as "not delivered" may deliver later, which invalidates both the comment and the low score justified by it. Re-read the delivery log against the evaluation on the submission date, not on the drafting date, and treat any past-tense absence claim as a live claim requiring fresh evidence.

## 五十二、终稿全文通读的机械与语义闸门

- 全文通读必须同时读提取文本和渲染页面。文本正确仍可能出现图题、Notes、表格注释跨页分离；图块用 `keepNext` 串联图片与题注，再用 `keepLines` 锁住注释，导出后按页核验。
- PDF 文本断言先做空白归一化再匹配。换行、断词和表格提取会把完整句子拆开，直接子串匹配会产生假失败；归一化后再报告缺失。
- 文风硬项要进入扫描器：百分比统一用 `%`、数字口径、禁用连接破折号、占位符、工具痕迹和 LaTeX 残留。官方数据集名、引文原题等逐字名称应列白名单，不能为了风格统一改掉专名。
- 表注和结果句要检查限定范围。表内某行报告隐含变化或斜率时，表注不能把所有行都描述为系数；不显著估计应写成一致性检查或方向性线索，不能写成证明某种机制不存在的强证据。
- 每次重导后重新记录页数、文件哈希、图表同页状态和远端 blob 哈希。只看提交成功或工作树干净，不能证明交付目录、源码和仓库是同一版本。
