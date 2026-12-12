# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的任务体系，本章进一步讨论这些任务的技术实现。教学设计通过提示组织、知识关联与协同分析，将育人要求落实到课程目标和活动方案；资源开发通过知识抽取、结构化表示与生成审核，连接已有知识资源与新教学材料；教学与育人支持结合领域知识、学习记录与角色设置，完成答疑、推荐和交互；学习分析与评价则利用文本语义、行为记录与课程评论，为成果反馈和教学调整提供依据。这些方法的领域适配分别体现在思政概念及其关系的表示、专业知识与价值内容的融合、讨论情境与角色的设置，以及价值表达和教学意见的分析。本章依此结构，依次梳理各类任务的主要技术方向与代表性工作。

## 1 教学设计任务的实现方法

教学目标与内容规划需要建立课程主题、专业知识与育人要求之间的联系，并将总体目标细化为单元与课时安排。大语言模型的提示设计为这些要求提供了明确的输入形式：将课程背景、目标维度和输出格式写入指令，再依据生成结果逐步细化。谢竞贤在“英语口笔译”课程中，将价值、知识、能力与素养四类总体目标及章节内容共同写入提示，先生成章节目标，经教师调整后继续生成课时目标。［[1](https://doi.org/10.20139/j.issn.1001-5795.20240311)］ Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，并据此组织讨论和写作活动。［[2](https://www.scirp.org/journal/paperinformation?paperid=141890)］两项研究均通过课程信息与目标要求组织提示，并由教师结合教学实际修订结果，其技术实现主要是提示设计与分步生成。

目标细化之外，专业知识与思政要素融合还需要识别知识点中的价值切入点，并说明这些联系在具体材料中的依据。相关实现包括利用大模型提出关联建议、用知识图谱呈现要素关系，以及通过检索与协同分析解释材料间的联系。沙风等利用DeepSeek V3关联有机化学原理与绿色伦理、科技报国等内容，形成课程规划对照条目。［[3](https://doi.org/10.12461/PKU.DXHX202602003)］公衍超等以TPACK为教学框架，采用多智能体协作设计“视频压缩通信”课程思政建设方案，并以知识图谱呈现课程内容与思政要素之间的逻辑关系。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］跨学科教学中的LitLinker则提供了依据原始材料解释关联的实现方式：系统先通过向量检索查找与阅读材料相关的情境，再由情境分析、文本分析、文本审查和情境总结四类智能体分工分析联系、检查相关性与准确性，并组织教学方案。其小学文学教学研究显示，相比通用大模型聊天工具，教师设计的跨学科情境具有更深的学科融合程度。［[5](https://doi.org/10.1145/3706598.3714111)］对于课程思政，可借鉴这一流程，将专业案例、科学家事迹与社会实践材料组织为情境库，把课程知识点和育人要求写入分析与审查提示，要求模型结合原文给出关联理由，再由教师筛选融入方案。

在此基础上，教学活动设计需要将知识关联转化为讨论议题与任务步骤，并根据实施反馈修订方案。相关研究通过提示编排活动流程、通过智能体分工生成方案，再由教师结合学情进行调整。Zhou将课程主题与思政目标纳入提示，生成小组讨论、跨文化辩论等活动；［[2](https://www.scirp.org/journal/paperinformation?paperid=141890)］公衍超等利用多智能体协作组织技术对比与价值辨析相结合的双议题辩论方案，使专业分析与价值讨论在同一活动中展开。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］黄志芳等进一步结合五维学习者画像、聚类与认知网络反馈，调整分组方式、探究任务梯度与追问安排。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］前两类实现主要处理活动草案的生成，后一项研究将学习者分析用于教师的后续修订，将活动草案生成与实施后的调整衔接起来。

## 2 资源开发任务的实现方法

知识资源整理与匹配需要从教材、史料和案例中识别课程知识与思政要素，再组织概念关系和资源类别，供后续查询与选择。知识抽取、图谱表示与语义聚类分别处理这些环节。Gui和Sun将大语言模型知识蒸馏用于命名实体识别，利用Qwen生成推理信息，从特征表示、推理内容与输出分布三个层面向较小模型蒸馏知识，识别课程、知识点和思政要素等实体。［[7](https://doi.org/10.4018/IJKM.372672)］在概念及关系整理方面，李丹丹区分原理概念与一般描述、案例背景，结合思维链、自我验证与人工检查构建“马克思主义基本原理”课程知识图谱。［[8](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff)］图谱还可进一步转化为向量表示：Tian采用TransE表示实体与关系，并引入DeepWalk学习图中节点的路径与邻域信息，用于思政知识资源的组织和推荐。［[9](https://doi.org/10.61091/jcmcc127b-194)］与关系表示不同，Chen采用BERT-wwm提取语义特征，结合模糊聚类与教学相关性权重划分红色文化资源，主要解决资源归类问题。［[10](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］这些实现分别将领域中的实体类型、概念关系与教学相关性引入处理过程，为资源检索和匹配建立依据。

教学内容生成与改编进一步要求专业知识、案例情节与思政要素衔接合理，因而需要将生成要求落实为内容结构与质量检查。相关研究采用生成器与判别器协同、跨模型审核等方式，将初步生成与反馈修改连接起来。CF-IPG依据认知流畅性，按“引入案例—知识链接—思政升华”组织案例，由逻辑自洽性和语义衔接性两个判别器评价并优化生成内容。［[11](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学情境案例，再由判别器评价案例与思政要素内涵的契合度，反馈理由与修改建议。［[12](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］段松爽和秦胜伟则采用基于提示词工程的跨模型流程，由DeepSeek生成治水主题案例、文心一言审核事实准确性、教育性与适用性等内容。［[13](https://www.rjdk.org.cn/zh/article/doi/10.11907/rjdk.251677/)］三项研究将不同要求纳入质量控制：逻辑与语义判别处理内容衔接，价值契合度判别关注专业情境与思政内涵的联系，跨模型审核则检查案例的多方面教学要求。内容衔接之外，生成材料中的人物、时间与事件等事实还可采用分步核验。Dhuliawala等提出的验证链（Chain-of-Verification，CoVe）先生成初稿，再规划核验问题，独立回答这些问题后修订原文；其独立核验版本在作答时不读取初稿，以减少重复原有错误。该方法在通用问答与传记生成实验中减少了事实性错误。［[14](https://aclanthology.org/2024.findings-acl.212/)］在思政案例开发中，可借鉴其核验步骤，将史实陈述拆分为具体问题，并以教材、政策文件和史料原文作为核对依据，再据此修改生成内容，使事实检查与前述融合质量审核共同进入材料制作。

当案例需要以人物叙事和视觉情境呈现时，资源开发还涉及文本生成与图像生成的配合。相关实践先确定叙事内容，再据此制作相应视觉素材，将人物事迹与教学主题贯穿不同媒介。李婷婷等在“临床免疫学检验技术”课程中围绕汤飞凡事迹，先利用通义千问生成第一人称叙事案例，再借助即梦制作虚拟人物形象与教学情境图，形成配套的文字和视觉材料。［[15](https://doi.org/10.13865/j.cnki.cjbmb.2025.12.1341)］这一实现通过生成工具的分工和素材组织支持科学家精神教育，其方法重点是叙事生成与视觉制作的衔接。

## 3 教学与育人支持任务的实现方法

知识答疑与解释需要将学生提问对应到准确的领域概念、史实和理论依据，避免回答仅依赖模型已有知识。基于知识图谱的问答通过问句理解与结构化查询获取答案，例如杨思航等将党史问句解析为Neo4j查询，返回相关党史信息。［[16](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］图谱与生成式交互也可共同进入课程支持：曾兰等构建护理伦理学知识、能力与问题之间的关联，在课程中设置AI助教，提供概念溯源、案例类比和理论对比等解答。［[17](https://cjournal.hep.com.cn/1001-8565/CN/10.12026/j.issn.1001-8565.2026.08.16)］针对文档中的知识，检索增强生成（RAG）将外部检索材料纳入生成上下文，其基础机制是将检索与语言生成连接起来。［[18](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］Xu据此构建思政问答系统，以BERT识别问题意图并选择知识范围，融合BM25与稠密向量检索，将检索文本与问题共同输入模型，并利用低秩适应（LoRA）微调ChatGLM3-6B。在500题测试中，完整系统的回答准确率为89.4%，基础模型为71.2%。［[19](https://www.nature.com/articles/s41598-026-66721-9)］这项结果对应意图识别、混合检索与领域微调的联合实现；图谱查询则侧重利用已明确表示的实体与关系组织回答。

与答疑中的知识定位不同，资源推荐与学习规划需要从学习记录推断材料适配程度，并决定后续内容与任务顺序。已有研究分别从交互图、读者属性与连续反馈构造学习者表示。GDNN针对思政相关图书设置双分支：有借阅记录时，在用户—图书图上进行信息传播与潜在正样本挖掘；缺少记录时，利用深度神经网络学习读者属性与图书元数据之间的匹配。其图推荐分支的Recall@20为0.0637，高于LightGCN的0.0579，但作者指出模型尚未刻画阅读兴趣的动态变化。［[20](https://www.mdpi.com/2079-9292/15/5/1086)］针对连续推荐，Song等采用Soft Actor-Critic（SAC）强化学习，以学习行为和资源特征构造状态，将资源选择作为动作，结合即时交互及后续学习反馈更新策略。［[21](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin则结合知识图谱、图注意力网络与多智能体强化学习，在模拟教学环境中表示学习状态，通过QMIX协调教学策略、路径规划与评价三个智能体。［[22](https://www.nature.com/articles/s41598-026-65359-x)］上述方法分别处理借阅信息稀疏、推荐过程中的反馈利用，以及教学策略与路径选择的协调，其验证也分别对应资源排序、推荐交互和模拟环境中的决策表现。

情境互动与讨论支持还需让模型围绕具体问题承担角色、呈现不同立场，并对学生的理由作出回应。角色提示通过人物身份、背景和任务要求组织生成，教学中的分工则决定学生是获取解释还是主动论证。叶蕾等在护理伦理学课程中让学生扮演伦理专家，与AI模拟的普通护理工作者讨论案例，要求学生依据伦理原则解释意见，并获得分析、沟通与价值体现等方面的反馈。［[23](https://jy.zhhlzzs.com/CN/10.3761/j.issn.1672-9234.2026.06.007)］阿力塔围绕坦赞铁路援建设置中国工程师、非洲发展问题专家与西方观察员等模拟角色，引导学生比较不同叙述。［[24](https://pdf.hanspub.org/ces_3095512.pdf)］黄志芳等则让AI提出支持和反驳意见，参与讨论与模拟答辩，并由教师结合画像和交互反馈安排追问。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这些实现利用角色与立场设置形成对话差异，以伦理原则、发展议题或课程讨论要求限定回应内容，再将生成意见交由学生辨析和教师组织讨论。当支持从模拟角色扩展到真实小组讨论时，还需汇总学生意见并保留可供继续讨论的分歧。Tessler等的Habermas Machine在公共议题协商中，以监督微调的生成模型提出群体陈述，再用个性化奖励模型预测成员偏好、汇总排序选择结果，并根据成员的批评意见继续修订；英国参与者实验中，其陈述比人类调解者撰写的陈述更受参与者偏好。［[25](https://www.science.org/doi/10.1126/science.adq2852)］这一“个人观点—意见汇总—质疑—修订”的流程可用于思政议题的小组讨论：收集学生的观点与理由，生成包含共识和分歧的讨论摘要，再让学生补充证据、质疑遗漏，由教师依据课程理论和案例材料审阅汇总内容。

讨论形成的观点还需转化为主题作品，主题创作与表达支持因此侧重如何把文化内容、叙事视角与表达要求共同纳入生成和修订。杨林在“西方文明史”课程中将生成式AI用于文化创意与商务叙事，依据产品类别生成中西文化融合创意，并针对开发信、直播等场景提供语言策略和案例优化建议，服务于“文明互鉴”与中国文化表达。［[26](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001)］当作品包含图像和交互程序时，则需要组合不同工具的生成结果。罗颖等在艺术编程课程中利用Stable Diffusion制作视觉素材、ChatGPT辅助叙事、Copilot辅助编程，通过主题解构与创意构思明确叙事和视觉要求，再由学生筛选、整合素材，完成汉服科普与虚拟体验作品。［[27](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］前者通过文化内容与表达场景组织语言生成，后者将文本、图像与代码辅助纳入作品制作，整体构思和成果修订均由教学活动中的创作者完成。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要从学生作业和反思中识别其对专业问题与价值要求的理解，仅以作答对错难以呈现开放式表达中的观点及理由。相关研究利用大语言模型进行语义标记，再结合学习记录组织分析结果。Tao等利用GPT-4分析章节反思，识别国家认同、社会责任、科学精神等维度与理解深度，并结合FP-Growth关联规则挖掘及行为、测验信息形成动态学生画像。［[28](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等则按多源数据采集、语义分析、价值判断与个性化反馈四层组织评价系统，结合学习材料与过程表现生成个人反馈报告和班级看板。［[29](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］两者分别以文本标签、关联规则及报告组织学情信息，将单次成果分析延伸至跨阶段记录；其中价值维度的识别对象是学生在材料中表达的内容。

从分析结果形成修改建议，还需要将具体任务要求与学生文本对应。相关实践通过提示模板和写作要求组织反馈，并将模型建议纳入学生修订与教师复核。Zhou将初稿、模型反馈、学生自主修改与师生共同评阅衔接，使自动反馈进入外语课程思政写作的修订过程。［[2](https://www.scirp.org/journal/paperinformation?paperid=141890)］姜曼等在“光科学文献阅读写作与交流”课程中，利用提示词模板、结构化写作导航等方式提供学术表达优化建议，并针对遗漏关键文献等问题给出规范提示，教师进一步审核研究意义中的价值导向。［[30](https://pdf.hanspub.org/ae_1880146.pdf)］两项研究分别将课程写作要求、学术规范与价值要求转化为反馈内容，由模型建议与人工审核共同支持成果修改。如果反馈进一步关注观点如何得到理由支撑，则可引入论证挖掘。ArgueTutor在德语同伴评阅写作中，利用基于BERT的模型识别主张、论据与非论证文本，并结合对话引导提供结构反馈；55名学生的对照实验显示，使用该系统的文本具有更好的形式论证质量。［[31](https://doi.org/10.1145/3411764.3445781)］这一方法可用于思政反思报告和议论文的表达反馈：以中文思政文本标注主张与论据，适配识别模型，向学生呈现论证成分及需要补充理由的位置，并结合教材和案例材料设计追问。论证结构分析由此为观点修改提供依据，价值理解的判断则结合教师对具体内容的审核。

学习体验与教学质量分析则需要从课程评论中识别具体教学问题。同一评论可能同时评价内容、活动与交互体验，整体褒贬与不同评价对象的意见因而需要分别处理。Zhang和Qin利用Word2Vec表示在线思政课程评论，由卷积神经网络（CNN）提取局部特征、长短期记忆网络（LSTM）处理序列信息，再输出整体情感类别。［[32](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］ACR-Net进一步开展方面级分析，利用大语言模型提取方面语义，联合表示情感与文本中表达的立场，并通过词级加权和反思校准调整预测。［[33](https://doi.org/10.4018/IJDWM.402700)］两类方法分别面向整条评论与具体评价对象，后者将课程反馈中的意见定位到相应方面，使情感分析结果能够对应不同教学内容与环节。

## 参考文献

[1] 谢竞贤. [AI辅助外语课程思政教学系统的设计与实施](https://doi.org/10.20139/j.issn.1001-5795.20240311). 外语电化教学，(3): 76–81, 119，2024. DOI: 10.20139/j.issn.1001-5795.20240311。

[2] Yuhua Zhou. [The Design and Implementation of a LLMs-Aided Ideological and Political Education Teaching System for Foreign Language Courses](https://www.scirp.org/journal/paperinformation?paperid=141890). Open Access Library Journal, 12: e13267, 2025. DOI: 10.4236/oalib.1113267。

[3] 沙风；赵佳华；张小钰；伍新燕；罗千福；盛骞莹；练成；张文清. [AI赋能的有机化学课程思政设计与实践](https://doi.org/10.12461/PKU.DXHX202602003). 大学化学，文章号2602003，2026（已在线发表）. DOI: 10.12461/PKU.DXHX202602003。

[4] 公衍超；杨春燕；杜文轩；公茂源；曾繁华；冯萍. [TPACK与多智能体驱动的专业课程思政建设研究](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022). 计算机技术与发展，35(12): 174–182, 2025. DOI: 10.20165/j.cnki.ISSN1673-629X.2025.0222。

[5] Haoxiang Fan; Changshuang Zhou; Hao Yu; Xueyang Wu; Jiangyu Gu; Zhenhui Peng. [LitLinker: Supporting the Ideation of Interdisciplinary Contexts with Large Language Models for Teaching Literature in Elementary Schools](https://doi.org/10.1145/3706598.3714111). Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems，正式全文论文，19页，2025. DOI: 10.1145/3706598.3714111。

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

[25] Michael Henry Tessler; Michiel A. Bakker; Daniel Jarrett; Hannah Sheahan; Martin J. Chadwick; Raphael Koster; Georgina Evans; Lucy Campbell-Gillingham; Tantum Collins; David C. Parkes; Matthew Botvinick; Christopher Summerfield. [AI can help humans find common ground in democratic deliberation](https://www.science.org/doi/10.1126/science.adq2852). Science，386(6719): eadq2852，2024. DOI: 10.1126/science.adq2852。

[26] 杨林. [中国式叙事融合智能体在《西方文明史》在线课程中的应用](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001). 创业与创新，10(1): 41–45，2026. DOI: 10.12184/wspcyycxWSP2516-413910.20261001。

[27] 罗颖；谢开；李辉鹏. [AIGC赋能艺术编程课程思政的融合路径与实践研究](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022). 设计艺术研究，15(6): 139–143，2025.

[28] N. Tao; H. Yin; W. Li; Z. Li. [Intelligent Evaluation and Decision Support for Curriculum Ideological-Political Education via Association Rule Mining and LLM-Enhanced Dynamic Student Profiling](https://doi.org/10.1109/IDSAC70973.2026.11650688). Proceedings of the 2026 2nd International Conference on IOT, Data Science and Advanced Computing（IDSAC），IEEE，319–324，2026. DOI: 10.1109/IDSAC70973.2026.11650688。

[29] 苻玲美；符玲丽；王政锋. [基于智能体的高职课程思政评价模型构建与应用——以计算机应用基础课程为例](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435). 电脑知识与技术，22(24): 134–137，2026. DOI: 10.14004/j.cnki.ckt.2026.1188。

[30] 姜曼；李俊；宋省身；周朴. [思政引领与AI赋能双轮驱动下的《光科学文献阅读写作与交流》课程教学改革与实践](https://pdf.hanspub.org/ae_1880146.pdf). 教育进展，15(8): 832–837，2025. DOI: 10.12677/ae.2025.1581513。

[31] Thiemo Wambsganss; Tobias Küng; Matthias Söllner; Jan Marco Leimeister. [ArgueTutor: An Adaptive Dialog-Based Learning System for Argumentation Skills](https://doi.org/10.1145/3411764.3445781). Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems，Article 683，正式全文论文，2021. DOI: 10.1145/3411764.3445781。

[32] Xiang Zhang; Xiaobo Qin. [Research on Sentiment Analysis Algorithm for Comments on Online Ideological and Political Courses](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf). International Journal of Advanced Computer Science and Applications, 13(11): 174–179, 2022. DOI: 10.14569/IJACSA.2022.0131119。

[33] Jiale Kang; Jiayuan Kang. [Sentiment Analysis in Political Education Reviews Using Aspect-Level Coupled Reflective Network](https://doi.org/10.4018/IJDWM.402700). International Journal of Data Warehousing and Mining, 22(1): 1–21, 2026. DOI: 10.4018/IJDWM.402700。

