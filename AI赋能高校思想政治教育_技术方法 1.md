# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的任务体系，本章进一步讨论这些任务的技术实现。教学设计通过提示组织、知识关联与协同分析，将育人要求落实到课程目标和活动方案；资源开发通过知识抽取、结构化表示与生成审核，连接已有知识资源与新教学材料；教学与育人支持结合领域知识、学习记录与角色设置，完成答疑、推荐和交互；学习分析与评价则利用文本语义、行为记录与课程评论，为成果反馈和教学调整提供依据。这些方法的领域适配分别体现在思政概念及其关系的表示、专业知识与价值内容的融合、讨论情境与角色的设置，以及价值表达和教学意见的分析。前文提出的技术需求、教育任务与主要实现方法的对应关系见下表。本章依此结构，依次梳理各类任务的主要技术方向与代表性工作，重点讨论文本与知识资源处理、学习记录分析，以及文本、图像等素材的生成与审核。

**表：核心技术需求、教育任务与主要实现方法**

| 核心技术需求 | 对应教育任务 | 主要实现方法 | 对应小节与代表研究 |
| --- | --- | --- | --- |
| 价值对齐的可控生成；多模态生成审核 | 教学内容生成与改编；主题创作与表达支持 | 案例结构约束、生成与判别反馈；文本和图像生成、教师审核与素材整合 | 资源开发；教学与育人支持。［[11](https://www.arocmag.cn/abs/2025.09.0366)］［[15](https://doi.org/10.13865/j.cnki.cjbmb.2025.12.1341)］［[25](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001)］ |
| 领域知识表示与溯源生成 | 知识资源整理与匹配；知识答疑与解释 | 概念及关系表示、知识图谱；意图识别、混合检索与来源关联 | 资源开发；教学与育人支持。［[8](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff)］［[19](https://www.nature.com/articles/s41598-026-66721-9)］ |
| 跨学科适配 | 教学目标与内容规划；知识资源整理与匹配 | 结构化提示、知识点与思政要素关联；领域语义表示与资源聚类 | 教学设计；资源开发。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］［[10](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］ |
| 多轮情境对话；人机协同交互 | 教学活动设计；情境互动与讨论支持 | 角色与任务提示、智能体分工、案例对话；教师结合学情与交互反馈调整活动 | 教学设计；教学与育人支持。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］［[23](https://jy.zhhlzzs.com/CN/10.3761/j.issn.1672-9234.2026.06.007)］ |
| 多源数据融合与画像建模；个性化推荐规划 | 资源推荐与学习规划；学习表现分析与反馈 | 交互图与属性建模、学习记录和语义标签整合；图网络、强化学习与路径决策 | 教学与育人支持；学习分析与评价。［[20](https://www.mdpi.com/2079-9292/15/5/1086)］［[22](https://www.nature.com/articles/s41598-026-65359-x)］ |
| 细粒度语义与立场分析 | 学习表现分析与反馈；学习体验与教学质量分析 | 价值维度和反思层次识别；整体情感分类、方面级情感与立场联合分析 | 学习分析与评价。［[27](https://doi.org/10.1109/IDSAC70973.2026.11650688)］［[32](https://doi.org/10.4018/IJDWM.402700)］ |

## 1 教学设计任务的实现方法

教学目标与内容规划需要建立课程主题、专业知识与育人要求之间的联系，并将总体目标细化为单元与课时安排。相关方法以结构化提示明确输入要求，再通过分步生成控制目标粒度。谢竞贤在“英语口笔译”课程中，将英语教学专家的角色、价值与知识等总体要求、章节内容及输出维度共同写入提示，要求模型按价值、知识、能力与素养分别生成章节目标；教师结合教学实际筛选和调整后，再继续生成课时目标。这里的分步处理将章节规划与课时细化衔接，教师审核位于两次生成之间，修订后的目标成为后续设计的依据。［[1](https://doi.org/10.20139/j.issn.1001-5795.20240311)］Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，并据此组织讨论和写作活动；其提示同时要求建立各单元目标之间的关联，并以表格输出，使模型生成结果能够用于课程整体规划。［[2](https://www.scirp.org/journal/paperinformation?paperid=141890)］两项研究的实现重点是将课程信息、目标维度与输出格式明确写入输入，并通过教师介入逐层细化，目标分解与教学适用性判断共同影响最终方案。

目标细化之外，专业知识与思政要素融合还需要识别知识点中的价值切入点，并说明这些联系在具体课程中的依据。相关研究利用大模型提出知识关联建议，或通过知识图谱与多智能体协作组织课程内容和思政要素。沙风等利用DeepSeek V3关联有机化学原理与绿色伦理、科技报国等内容，形成课程规划对照条目，使课程知识点与价值融入建议可以逐项核对。［[3](https://doi.org/10.12461/PKU.DXHX202602003)］公衍超等以TPACK为教学框架，采用多智能体协作设计“视频压缩通信”课程思政建设方案，在Coze中配置教学角色、知识与工具，并以知识图谱呈现课程内容与思政要素之间的逻辑关系。其角色配置与分工用于组织教学方案生成，图谱则承担要素关系的表示与呈现。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］前者主要生成知识点的价值融入建议，后者将角色协作和关系表示结合；二者都需要把专业知识与育人要求纳入分析，但关联建议、图谱关系与可实施的课堂方案分别属于不同输出。

在此基础上，教学活动设计需要将知识关联转化为讨论议题与任务步骤，并根据实施反馈修订方案。相关研究通过提示编排活动流程、通过智能体分工生成方案，再由教师结合学情进行调整。汤川琪在产出导向法教学设计中，将“大学专业选择”主题、场景真实性、思政要素与口头或书面叙事要求写入提示，由DeepSeek生成候选交际场景及产出任务，并围绕给定场景生成英文故事样例；场景、任务与样例共同构成教师组织产出活动的材料。［[5](https://doi.org/10.61369/EDTR.2025040006)］公衍超等利用多智能体协作组织技术对比与价值辨析相结合的双议题辩论方案，使专业分析与价值讨论在同一活动中展开。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］黄志芳等进一步结合五维学习者画像、聚类与认知网络反馈，调整分组方式、探究任务梯度与追问安排，将学情分析结果转为教师修改活动的依据。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这些实现分别输出活动草案和可供教师使用的学情反馈，形成生成、实施与修订相衔接的流程。目标表述与活动步骤仍需由教师结合具体课程审查，生成内容结构完整并不直接说明它适合当前学生与课堂。

## 2 资源开发任务的实现方法

知识资源整理与匹配需要从教材、史料和案例中识别课程知识与思政要素，再组织概念关系和资源类别，供后续查询与选择。相关方法分别处理要素抽取、关系表示和资源归类，输出实体标签、图谱节点及关系、资源类别等不同形式的结果。Gui和Sun将大语言模型知识蒸馏用于命名实体识别（Named Entity Recognition，NER），其领域标签包含课程、知识点、思政要素、思政方法与思政目标等类型。方法利用Qwen14B与思维链生成中间分析，再通过特征、内容和输出分布三类对齐训练较小模型：以均方误差约束特征表示，以交叉熵监督教师给出的中间分析内容，并以Kullback–Leibler（KL）散度约束输出分布。这样既传递实体识别结果，也利用教师模型的分析过程与表示信息。［[7](https://doi.org/10.4018/IJKM.372672)］在概念及关系整理方面，李丹丹区分原理概念与一般描述、案例背景，结合思维链、自我验证与人工检查构建“马克思主义基本原理”课程知识图谱，主要通过概念边界检查修正图谱内容。［[8](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff)］图谱还可进一步转化为向量表示：Tian采用TransE学习实体与关系向量，以头实体和关系向量的平移关系表示三元组；再引入DeepWalk，通过图上的随机游走序列学习节点的邻域与路径信息，用于思政知识资源的组织和推荐。［[9](https://doi.org/10.61091/jcmcc127b-194)］与图谱关系表示不同，Chen采用BERT-wwm提取文本语义特征，结合模糊聚类与教学相关性权重划分红色文化资源。模糊聚类以隶属程度表示资源与类别的关系，使资源归类能够保留类别之间的交叉。［[10](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］这些路线分别利用领域实体类型、概念关系和教学相关性组织资源，识别性能、关系准确性与分类适用性需要对应各自的处理对象考察。

教学内容生成与改编进一步要求专业知识、案例情节与思政要素衔接合理，因而需要将生成要求落实为内容结构与质量检查。相关研究采用生成器与判别器协同、跨模型审核等方式，将初步生成与反馈修改连接起来。CF-IPG（cognitive fluency-driven ideological and political material generation）依据认知流畅性构建生成器与双判别器架构：生成器按“引入案例—知识链接—思政升华”组织案例，两个判别器分别评价逻辑自洽性和语义衔接性，再通过协同优化改善知识点与思政要素的衔接。该方法以知识点、思政要素及提示要求为输入，以结构化案例和两类质量反馈组织生成过程。［[11](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学情境案例，由判别器评价案例与思政要素内涵的契合度，并反馈理由与修改建议，其检查重点是专业情境与价值内容的联系。［[12](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］段松爽和秦胜伟则采用基于提示词工程的跨模型流程，由DeepSeek生成治水主题案例、文心一言审核事实准确性、教育性与适用性等内容，以另一模型的审核意见支持修改。［[13](https://www.rjdk.org.cn/zh/article/doi/10.11907/rjdk.251677/)］与生成内容的融合质量判别不同，Dhuliawala等提出的验证链（Chain-of-Verification，CoVe）先根据初稿规划核验问题，再独立回答并修订；其独立核验版本在作答时不读取初稿，以减少对原有错误的重复，但仍不能完全消除事实性错误。［[14](https://aclanthology.org/2024.findings-acl.212/)］双判别器、价值契合度判别、跨模型审核与分步核验分别处理不同质量要求，逻辑连贯、语义衔接与模型自核验结果不能相互替代。

当案例需要以人物叙事和视觉情境呈现时，资源开发还涉及文本生成与图像生成的配合。相关实践先确定叙事内容，再据此制作相应视觉素材，将人物事迹与教学主题贯穿不同媒介。李婷婷等在“临床免疫学检验技术”课程中围绕汤飞凡事迹，先利用通义千问生成第一人称叙事案例，再借助即梦制作虚拟人物形象与教学情境图，由教师审核形成配套的文字和视觉材料。文字与图像分别由不同生成工具制作，人物事迹与课程主题为素材组织提供共同依据。［[15](https://doi.org/10.13865/j.cnki.cjbmb.2025.12.1341)］这一实现通过叙事生成、视觉制作与教师审核支持科学家精神教育，体现的是多模态素材制作流程中的工具分工。与前述案例判别相联系，文本的逻辑与语义质量、史实依据及不同媒介内容的对应关系属于不同检查对象，需要在素材审核中分别判断。

## 3 教学与育人支持任务的实现方法

知识答疑与解释需要将学生提问对应到准确的领域概念、史实和理论依据，并把查询结果组织为可理解的回答。基于知识图谱的问答通过问句理解与结构化查询获取答案，例如杨思航等将党史问句经过分类和语义解析转为Neo4j查询，定位相关实体及关系后返回党史信息，其主要输出来自图谱中已有的结构化知识。［[16](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］图谱与生成式交互也可共同进入课程支持：曾兰等构建护理伦理学知识、能力与问题之间的关联，将知识节点与课程资源连接，并设置AI助教提供概念溯源、案例类比和理论对比等解答。［[17](https://cjournal.hep.com.cn/1001-8565/CN/10.12026/j.issn.1001-8565.2026.08.16)］针对文档中的知识，检索增强生成（Retrieval-Augmented Generation，RAG）将外部检索与文本生成结合。［[18](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］Xu据此构建思政问答系统：训练阶段以低秩适应（Low-Rank Adaptation，LoRA）微调ChatGLM3-6B，推理阶段以BERT识别问题意图并选择知识范围，融合BM25稀疏检索与稠密向量检索，再将检索文本、问题与回答要求共同组织为提示。BM25保留关键词匹配，稠密检索补充语义关联，领域微调则调整模型对领域问答的生成方式；生成答案中的引用还与原始知识片段关联。扩展变体在混合召回后增加跨编码器重排，对问题与候选片段重新评分。其500题测试中，完整系统的回答准确率为89.4%，基础模型为71.2%；加入重排后，检索Recall@5由0.93提高至0.96，每次查询额外增加约180毫秒。原文报告的剩余错误包括政策年份不匹配和答案跨多个未合并片段，表明知识召回之后仍需处理时效与上下文问题。［[19](https://www.nature.com/articles/s41598-026-66721-9)］图谱查询与检索生成分别侧重显式关系定位和文档知识组织，检索、领域微调与重排也对应不同的性能与开销取舍。

与答疑中的知识定位不同，资源推荐与学习规划需要从学习记录推断材料适配程度，并决定后续内容与任务顺序。已有研究分别从交互图、读者属性与连续反馈构造学习者表示。GDNN针对思政相关图书设置双分支：有借阅记录时，在用户—图书二部图上采用LightGCN传播邻域信息，并根据图书共现关系挖掘潜在正样本，补充稀疏交互中的监督信息；缺少记录时，以读者属性和图书元数据为输入，通过嵌入层与多层感知机学习匹配关系。两个分支分别输出适用于已有借阅记录和冷启动读者的推荐结果。其图推荐分支的Recall@20为0.0637，高于LightGCN的0.0579，但作者指出模型尚未刻画阅读兴趣的动态变化。［[20](https://www.mdpi.com/2079-9292/15/5/1086)］当推荐进一步依赖连续交互反馈时，Song等采用Soft Actor-Critic（SAC）强化学习：将浏览、学习时长、评分及资源特征用于状态表示，由策略网络选择推荐动作，依据执行后的反馈更新策略。奖励结合即时评分、停留等交互信号与30天重复学习反馈，熵正则项用于调节资源探索与已有偏好利用之间的平衡。其延迟反馈对应持续学习行为，不能直接解释为长期价值内化。［[21](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin则在模拟教学环境中结合知识图谱、图注意力网络（Graph Attention Network，GAT）与QMIX：由图结构聚合状态信息，三个智能体分别承担教学策略、路径规划与评价，通过单调混合局部动作价值形成联合决策。［[22](https://www.nature.com/articles/s41598-026-65359-x)］这些方法分别处理偏好估计、连续推荐与多项教学决策的协调，借阅排序结果、学习行为反馈与模拟环境中的优化结果具有不同的解释范围。

情境互动与讨论支持还需让模型围绕具体问题承担角色、呈现不同立场，并对学生的理由作出回应。角色提示通过人物身份、案例背景和任务要求组织生成，学生输入问题或判断理由后，模型按设定角色回应，教师再结合交互内容安排追问。叶蕾等在护理伦理学课程中让学生扮演伦理专家，与AI模拟的普通护理工作者讨论案例，要求学生依据伦理原则解释意见，并获得分析、沟通与价值体现等方面的反馈。其角色配置使学生承担解释原则和说明选择的任务，模型则提供讨论对象与反馈。［[23](https://jy.zhhlzzs.com/CN/10.3761/j.issn.1672-9234.2026.06.007)］阿力塔围绕坦赞铁路援建设置中国工程师、非洲发展问题专家与西方观察员等模拟角色，通过预设身份和语境生成不同叙述；学生比较意见，教师介入讨论生成内容的合理性。［[24](https://pdf.hanspub.org/ces_3095512.pdf)］黄志芳等则让AI提出支持和反驳意见，参与讨论与模拟答辩，并由教师结合画像和交互反馈安排追问。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这些实现主要通过角色与立场提示控制回应内容，通过伦理原则、发展议题或课程要求组织对话，再由教师处理需要进一步辨析的观点。角色回应提供了讨论材料，对意见是否有充分依据的判断仍需结合学生论证与教师引导。

主题创作与表达支持需要把文化内容、叙事视角与表达要求共同纳入生成和修订。杨林在“西方文明史”课程中将生成式AI用于文化创意与商务叙事，设置文化创意融合与商务叙事模拟两类辅助功能：前者依据产品类别生成中西文化融合创意，后者针对开发信、直播等场景提供语言策略和案例优化建议，服务于“文明互鉴”与中国文化表达。学生比较文案方案、修改叙事视角，并在作品中说明所用文化元素及其价值含义。研究亦观察到文化意象运用偏于常规，教学团队据反馈调整提示内容；作者指出生成内容可能强化文化刻板印象，需要教师引导与纠偏。［[25](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001)］当作品包含图像和交互程序时，则需要组合不同工具的生成结果。罗颖等在艺术编程课程中利用Stable Diffusion制作视觉素材、ChatGPT辅助叙事、Copilot辅助编程，通过主题解构与创意构思明确叙事和视觉要求，再由学生筛选、整合素材，完成汉服科普与虚拟体验作品。［[26](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］前者通过文化内容与表达场景组织语言生成和修订，后者将文本、图像与代码辅助纳入作品制作；不同输出之间的内容对应、整体构思与最终修改由创作者完成。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要从学生作业和反思中识别其对专业问题与价值要求的理解，仅以作答对错难以呈现开放式表达中的观点及理由。相关方法先将文本转为可分析的维度与标签，再结合学习记录组织反馈。Tao等利用GPT-4分析章节反思，识别国家认同、社会责任、科学精神等价值维度与理解深度，并结合FP-Growth（Frequent Pattern Growth，频繁模式增长）及行为、测验信息形成动态学生画像。语言模型承担反思内容的语义标记，FP-Growth则从记录中的共现信息识别频繁组合，为关联规则分析提供依据，二者分别处理文本理解与记录间的关联发现。［[27](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等按多源数据采集、语义分析、价值判断与个性化反馈四层组织评价系统：汇集学习材料与过程表现，经语义分析和价值判断形成诊断结果，再生成个人反馈报告与班级看板。［[28](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］两者分别以语义标签、关联规则和报告组织学情信息，将单次成果分析延伸至跨阶段记录；其输出是面向具体材料与过程的分析结果，标签定义与记录来源共同影响画像的解释范围。

从分析结果形成修改建议，还需要将评价要求与学生成果中的具体内容对应。相关实践通过预设评分标准或提示模板组织反馈，并将模型建议用于成果修订。吴雪梅等在能源化工类导论课程中，由教师发布工程思政案例任务与评分标准，学生完成案例PPT后，利用AI获得评分、批注与改进建议，再据此反复修改作品；反馈涉及思政内容与专业知识的融合、工程责任阐释、呈现方式及论证衔接等方面。任务要求、评分维度与学生作品共同确定反馈对象，批注和建议则成为下一次修改的依据。［[29](https://hggdjy.ecust.edu.cn/hggdjy/article/abstract/20260403)］姜曼等在“光科学文献阅读写作与交流”课程中，利用提示词模板、结构化写作导航等方式提供学术表达优化建议，并针对遗漏关键文献等问题给出规范提示，教师进一步审核研究意义中的价值导向。［[30](https://pdf.hanspub.org/ae_1880146.pdf)］前者将作品评分与反复修改衔接，后者将学术表达、引用规范和价值导向纳入写作反馈，分别支持工程思政案例与学术写作成果的完善。自动反馈与教师审核承担不同作用，评分或批注的生成效率与判断依据的可靠性需要分别考察。

学习体验与教学质量分析则需要从课程评论中识别具体教学问题。同一评论可能同时评价内容、活动与交互体验，相关研究分别采用整体情感分类与方面级联合分析。Zhang和Qin利用Word2Vec将在线思政课程评论转为词向量序列，由卷积神经网络（Convolutional Neural Network，CNN）提取局部表达特征、长短期记忆网络（Long Short-Term Memory，LSTM）处理序列信息，再输出整条评论的情感类别。［[31](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］ACR-Net（Aspect-level Coupled Reflective Network，方面级耦合反思网络）进一步以具体评价方面为分析单位：利用大语言模型提取方面语义，耦合该方面的情感与文本立场表示，再根据方面语境进行词级加权，并以反思校准修正否定、隐喻等表达引起的初始判断。其报告的方面级情感识别F1为0.857，去除情感—立场耦合模块后为0.825，说明该模块对其测试任务具有贡献。［[32](https://doi.org/10.4018/IJDWM.402700)］整体分类提供评论总体倾向，方面级分析则将意见定位到课程内容、教学方式等具体对象，情感与立场的联合表示也使不同语义信息能够共同参与预测。但对教学形式的满意度、当次反思中的价值表达与稳定的内在价值认同属于不同判断对象，情感极性、关键词或模型标签不能单独证明学生的真实、持久认同。评价结果仍需结合具体任务成果、过程记录与教师判断解释，学习者画像的形成和使用也需关注个人数据与真实表达的保护。

## 参考文献

[1] 谢竞贤. [AI辅助外语课程思政教学系统的设计与实施](https://doi.org/10.20139/j.issn.1001-5795.20240311). 外语电化教学，(3): 76–81, 119，2024. DOI: 10.20139/j.issn.1001-5795.20240311。

[2] Yuhua Zhou. [The Design and Implementation of a LLMs-Aided Ideological and Political Education Teaching System for Foreign Language Courses](https://www.scirp.org/journal/paperinformation?paperid=141890). Open Access Library Journal, 12: e13267, 2025. DOI: 10.4236/oalib.1113267。

[3] 沙风；赵佳华；张小钰；伍新燕；罗千福；盛骞莹；练成；张文清. [AI赋能的有机化学课程思政设计与实践](https://doi.org/10.12461/PKU.DXHX202602003). 大学化学，文章号2602003，2026（已在线发表）. DOI: 10.12461/PKU.DXHX202602003。

[4] 公衍超；杨春燕；杜文轩；公茂源；曾繁华；冯萍. [TPACK与多智能体驱动的专业课程思政建设研究](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022). 计算机技术与发展，35(12): 174–182, 2025. DOI: 10.20165/j.cnki.ISSN1673-629X.2025.0222。

[5] 汤川琪. [DeepSeek赋能的产出导向法教学设计探索](https://doi.org/10.61369/EDTR.2025040006). 教育理论观察，3(4): 7–10，2025. DOI: 10.61369/EDTR.2025040006。

[6] 黄志芳；秦易；曹义志；肖奎；李志飞；张淼. [基于生成式人工智能的高校思政课对话式教学模式构建与行动研究](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307). 中国电化教育，(3): 10–20，2026.

[7] Baian Gui; Weiming Sun. [Multi-Perspective Knowledge Distillation of LLM for NER in IPE Courses](https://doi.org/10.4018/IJKM.372672). International Journal of Knowledge Management, 21(1): 1–17, 2025. DOI: 10.4018/IJKM.372672。

[8] 李丹丹. [大语言模型与知识图谱协同下教学内容重构研究——以“马克思主义基本原理”课程为例](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff). 黑龙江教育（理论与实践），(2): 1–10，2026.

[9] Liming Tian. [Research on Intelligent Organization and Management Method of Civic and Political Education Content Based on Knowledge Map](https://doi.org/10.61091/jcmcc127b-194). Journal of Combinatorial Mathematics and Combinatorial Computing，127b: 3479–3492，2025. DOI: 10.61091/jcmcc127b-194。

[10] Lilan Chen. [Research on Fuzzy Intelligent Classification of Ideological and Political Red Culture Resources in College English Courses](https://www.atlantis-press.com/proceedings/isemss-25/126015549). Proceedings of the 2025 9th International Seminar on Education, Management and Social Sciences（ISEMSS 2025）: 50–59, 2025. DOI: 10.2991/978-2-38476-462-4_7。

[11] 何绯娟；王鑫平；夏悦；姬志国；陈皓然. [基于认知流畅性的课程思政素材生成方法](https://www.arocmag.cn/abs/2025.09.0366). 计算机应用研究，43(6): 1835–1844, 2026. DOI: 10.19734/j.issn.1001-3695.2025.09.0366。

[12] 李露琪；汪伦；侯丽. [基于大语言模型的“医学语义技术与应用”课程思政案例生成方法研究](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702). 医学信息学杂志，47(7): 8–15, 2026. DOI: 10.3969/j.issn.1673-6036.2026.07.002。

[13] 段松爽；秦胜伟. [基于提示词工程的治水主题思政课案例生成系统研究](https://www.rjdk.org.cn/zh/article/doi/10.11907/rjdk.251677/). 软件导刊，24(11): 185–192，2025. DOI: 10.11907/rjdk.251677。

[14] Shehzaad Dhuliawala; Mojtaba Komeili; Jing Xu; Roberta Raileanu; Xian Li; Asli Celikyilmaz; Jason Weston. [Chain-of-Verification Reduces Hallucination in Large Language Models](https://aclanthology.org/2024.findings-acl.212/). Findings of the Association for Computational Linguistics: ACL 2024，3563–3578，2024（Findings论文，非主会论文集）. DOI: 10.18653/v1/2024.findings-acl.212。

[15] 李婷婷；陆萍；齐玉山；高春艳. [生成式人工智能驱动下《临床免疫学检验技术》课程思政教学创新与实践](https://doi.org/10.13865/j.cnki.cjbmb.2025.12.1341). 中国生物化学与分子生物学报，42(4): 542–549，2026. DOI: 10.13865/j.cnki.cjbmb.2025.12.1341。

[16] 杨思航；郑晓梅；李刚. [基于百年党史知识图谱的智能问答系统设计与实现](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006). 情报探索，(2): 42–50, 2025.

[17] 曾兰；刘春娟；王磊；罗雅文；王东雨；朱佳怡；谢小凤；张凤英. [基于知识图谱的护理伦理学AI课程建设](https://cjournal.hep.com.cn/1001-8565/CN/10.12026/j.issn.1001-8565.2026.08.16). 中国医学伦理学，39(8): 1105–1112，2026. DOI: 10.12026/j.issn.1001-8565.2026.08.16。

[18] Patrick Lewis; Ethan Perez; Aleksandra Piktus; Fabio Petroni; Vladimir Karpukhin; Naman Goyal; Heinrich Küttler; Mike Lewis; Wen-tau Yih; Tim Rocktäschel; Sebastian Riedel; Douwe Kiela. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html). Advances in Neural Information Processing Systems 33: 9459–9474，主会, 2020.

[19] Xiaohua Xu. [RAG-enhanced large language model for ideological and political education: an intelligent Q&A system and its impact on college students’ employment cognition](https://www.nature.com/articles/s41598-026-66721-9). Scientific Reports；2026-09-16在线发表, 2026. DOI: 10.1038/s41598-026-66721-9。 期刊已在线发表，当前为Article in Press版本。

[20] Yanli Liang; Hui Liu; Songsong Liu. [GDNN: A Practical Hybrid Book Recommendation System for the Field of Ideological and Political Education](https://www.mdpi.com/2079-9292/15/5/1086). Electronics, 15(5): 1086, 2026. DOI: 10.3390/electronics15051086。

[21] Zixuan Song; Lianxin Geng; Xiao Wang; Xiaoke Gong. [Deep reinforcement learning-based resource recommendation system for ideological and political education](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf). Scientific Reports，16: 33472，2026（2026-07-23发表）. DOI: 10.1038/s41598-026-63860-x。

[22] Ruijun Yin. [Knowledge graph-enhanced multi-agent deep reinforcement learning for intelligent teaching decision-making in ideological and political theory practical courses](https://www.nature.com/articles/s41598-026-65359-x). Scientific Reports，16: 35498，2026（2026-08-05发表）. DOI: 10.1038/s41598-026-65359-x。

[23] 叶蕾；庄梦怡；何瑛；郭巧红；喻惠丹；梁芳；吕琴；杨冰香；郭佳. [护理伦理学智慧课程的建设与教学实践](https://jy.zhhlzzs.com/CN/10.3761/j.issn.1672-9234.2026.06.007). 中华护理教育，23(6): 683–689，2026. DOI: 10.3761/j.issn.1672-9234.2026.06.007。

[24] 阿力塔. [来华留学生课程思政创新：生成式人工智能的赋能路径](https://pdf.hanspub.org/ces_3095512.pdf). 创新教育研究，13(9): 664–671，2025. DOI: 10.12677/ces.2025.139744。

[25] 杨林. [中国式叙事融合智能体在《西方文明史》在线课程中的应用](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001). 创业与创新，10(1): 41–45，2026. DOI: 10.12184/wspcyycxWSP2516-413910.20261001。

[26] 罗颖；谢开；李辉鹏. [AIGC赋能艺术编程课程思政的融合路径与实践研究](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022). 设计艺术研究，15(6): 139–143，2025.

[27] N. Tao; H. Yin; W. Li; Z. Li. [Intelligent Evaluation and Decision Support for Curriculum Ideological-Political Education via Association Rule Mining and LLM-Enhanced Dynamic Student Profiling](https://doi.org/10.1109/IDSAC70973.2026.11650688). Proceedings of the 2026 2nd International Conference on IOT, Data Science and Advanced Computing（IDSAC），IEEE，319–324，2026. DOI: 10.1109/IDSAC70973.2026.11650688。

[28] 苻玲美；符玲丽；王政锋. [基于智能体的高职课程思政评价模型构建与应用——以计算机应用基础课程为例](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435). 电脑知识与技术，22(24): 134–137，2026. DOI: 10.14004/j.cnki.ckt.2026.1188。

[29] 吴雪梅；阮雪华；陈婉婷；李甜甜；孙晋；姜晓滨. [线上智慧教学设计初探——以能源化工类导论课程为例](https://hggdjy.ecust.edu.cn/hggdjy/article/abstract/20260403). 化工高等教育，43(4): 14–18, 29，2026。

[30] 姜曼；李俊；宋省身；周朴. [思政引领与AI赋能双轮驱动下的《光科学文献阅读写作与交流》课程教学改革与实践](https://pdf.hanspub.org/ae_1880146.pdf). 教育进展，15(8): 832–837，2025. DOI: 10.12677/ae.2025.1581513。

[31] Xiang Zhang; Xiaobo Qin. [Research on Sentiment Analysis Algorithm for Comments on Online Ideological and Political Courses](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf). International Journal of Advanced Computer Science and Applications, 13(11): 174–179, 2022. DOI: 10.14569/IJACSA.2022.0131119。

[32] Jiale Kang; Jiayuan Kang. [Sentiment Analysis in Political Education Reviews Using Aspect-Level Coupled Reflective Network](https://doi.org/10.4018/IJDWM.402700). International Journal of Data Warehousing and Mining, 22(1): 1–21, 2026. DOI: 10.4018/IJDWM.402700。

