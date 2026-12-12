# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的任务体系，本章进一步讨论这些任务的技术实现。教学设计通过提示词设计、知识图谱与多智能体协作，支持目标分解、专业知识与思政要素融合及活动设计；资源开发通过知识抽取、图谱表示和语义聚类整理已有资源，通过内容生成与审核制作教学材料；教学与育人支持结合知识查询、检索增强生成、推荐算法和角色提示，支持答疑解释、学习规划、情境讨论与主题创作；学习分析与评价则通过反思文本分析、作业反馈和课程评论分析，为学生修改学习成果与教师调整教学提供依据。本章依此结构，依次梳理各类任务的主要技术方向与代表性工作，说明其实现机制及针对思政教育内容与教学要求的处理方式。

## 1 教学设计任务的实现方法

教学目标与内容规划需要建立课程主题、专业知识与育人要求之间的联系，并将总体目标细化为单元与课时安排。相关方法将课程信息、目标要求和输出格式写入提示词，再通过分步生成将总体目标细化为章节与课时目标。谢竞贤为“英语口笔译”课程设计提示词，设定英语教学专家角色，提供课程总体目标与章节内容，要求模型分别生成价值、知识、能力与素养四类章节目标；教师结合教学实际筛选和调整后，再继续生成课时目标。［[1](https://doi.org/10.20139/j.issn.1001-5795.20240311)］Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，并据此组织讨论和写作活动；其提示同时要求建立各单元目标之间的关联，并以表格输出，使模型生成结果能够用于课程整体规划。［[2](https://www.scirp.org/journal/paperinformation?paperid=141890)］两项研究均通过课程信息、目标要求与输出格式约束生成结果，其中谢竞贤将教师审核纳入分步生成过程，以保持章节目标与课时设计之间的衔接。

目标细化之外，专业知识与思政要素融合还需要识别知识点中的价值切入点，并说明这些联系在具体课程中的依据。相关研究利用大模型提出知识关联建议，或通过知识图谱与多智能体协作组织课程内容和思政要素。沙风等利用DeepSeek V3关联有机化学原理与绿色伦理、科技报国等内容，形成课程知识点与思政要素的对照关系，供教师逐项核对。［[3](https://doi.org/10.12461/PKU.DXHX202602003)］公衍超等以TPACK为教学框架，采用多智能体协作设计“视频压缩通信”课程思政建设方案，在Coze中配置教学角色、知识与工具，并以知识图谱呈现课程内容与思政要素之间的逻辑关系。智能体分工用于生成教学方案，知识图谱则用于说明方案中的知识关联。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］前者主要根据专业知识点生成思政融入建议，后者结合多智能体协作和知识图谱组织课程方案，分别侧重关联内容的生成与要素关系的呈现。

在此基础上，教学活动设计需要将知识关联转化为讨论议题与任务步骤，并根据实施反馈修订方案。相关研究通过提示词规定活动要求，或由多个智能体分工生成方案，并结合学情分析调整活动安排。汤川琪在产出导向法教学设计中，将“大学专业选择”主题、场景真实性、思政要素与口头或书面叙事要求写入提示，由DeepSeek生成候选交际场景及产出任务，并围绕给定场景生成英文故事样例；场景、任务与样例共同构成教师组织产出活动的材料。［[5](https://doi.org/10.61369/EDTR.2025040006)］公衍超等利用多智能体协作组织技术对比与价值辨析相结合的双议题辩论方案，使专业分析与价值讨论在同一活动中展开。［[4](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］黄志芳等进一步结合五维学习者画像、聚类和认知网络分析结果，调整分组方式、探究任务难度与追问安排，将学情分析结果转为教师修改活动的依据。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］提示词设计与智能体协作主要用于生成活动方案，画像、聚类与认知网络分析则为教师调整活动提供依据。教师需要结合学生基础与课堂条件审查生成结果，判断议题、任务难度与活动步骤是否适当。

## 2 资源开发任务的实现方法

知识资源整理与匹配需要从教材、史料和案例中识别课程知识与思政要素，再梳理概念之间的关系并划分资源类别，供后续查询与选择。要素抽取用于识别文本中的知识点与思政要素，知识图谱表示概念及其关系，语义聚类则按内容特征对资源分类。Gui和Sun通过大语言模型知识蒸馏开展命名实体识别（NER），识别课程、知识点、思政要素、思政方法与思政目标等实体。该方法以Qwen14B为教师模型，借助思维链生成推理过程，再从特征、推理内容和输出概率分布三个方面训练较小模型：以均方误差缩小模型间的特征差异，以交叉熵学习教师模型的推理内容，并以KL散度缩小输出概率分布的差异。较小模型由此学习大模型的实体识别结果、推理过程与特征表示。［[7](https://doi.org/10.4018/IJKM.372672)］在概念及关系整理方面，李丹丹区分原理概念与一般描述、案例背景，结合思维链、自我验证与人工检查构建“马克思主义基本原理”课程知识图谱，主要通过概念边界检查修正图谱内容。［[8](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff)］图谱还可进一步转化为向量表示：Tian采用TransE学习实体与关系向量，使头实体向量与关系向量之和接近尾实体向量，以表示三元组；并引入DeepWalk，沿图结构随机游走生成节点序列，学习节点间的连接关系，用于思政知识资源的组织和推荐。［[9](https://doi.org/10.61091/jcmcc127b-194)］与图谱关系表示不同，Chen采用BERT-wwm提取文本语义特征，结合模糊聚类与教学相关性权重划分红色文化资源。模糊聚类以隶属度表示一项资源属于不同类别的程度，允许同一资源对应多个类别。［[10](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］这些方法分别识别文本中的知识要素、表示概念关系和划分资源类别，为资源整理与匹配提供不同形式的依据。

教学内容生成与改编进一步要求专业知识、案例情节与思政要素衔接合理，因而需要同时约束案例结构并检查生成质量。相关研究采用生成器与判别器协同、跨模型审核等方式，根据质量检查结果修改生成内容。CF-IPG依据认知流畅性构建生成器与双判别器架构：生成器按“引入案例—知识链接—思政升华”组织案例，两个判别器分别评价逻辑自洽性和语义衔接性，再通过协同优化改善知识点与思政要素的衔接。知识点、思政要素及提示词要求构成生成输入，判别器的评价结果则用于改进案例。［[11](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学情境案例，由判别器评价案例与思政要素内涵的契合度，并反馈理由与修改建议，重点检查专业情境所体现的价值内涵与思政要素是否一致。［[12](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］段松爽和秦胜伟则采用基于提示词工程的跨模型生成与审核，由DeepSeek生成治水主题案例、文心一言审核事实准确性、教育性与适用性等内容，根据审核意见修改案例。［[13](https://www.rjdk.org.cn/zh/article/doi/10.11907/rjdk.251677/)］与生成内容的融合质量判别不同，Dhuliawala等提出的验证链（CoVe）先根据初稿规划核验问题，再独立回答并修订；其独立核验版本在作答时不读取初稿，以减少对原有错误的重复，但仍不能完全消除事实性错误。［[14](https://aclanthology.org/2024.findings-acl.212/)］上述方法分别侧重案例的逻辑与语义衔接、专业情境与思政要素的价值契合，以及生成内容的审核与事实核验，质量检查的对象和反馈方式有所不同。

当案例需要结合人物叙事与图像呈现时，资源开发还涉及文本生成与图像生成的配合。相关实践先确定叙事内容，再据此制作相应视觉素材，使文字和图像围绕相同人物事迹与教学主题展开。李婷婷等在“临床免疫学检验技术”课程中围绕汤飞凡事迹，先利用通义千问生成第一人称叙事案例，再借助即梦制作虚拟人物形象与教学情境图，由教师审核形成配套的文字和视觉材料。［[15](https://doi.org/10.13865/j.cnki.cjbmb.2025.12.1341)］这一实践通过文字生成、图像制作与教师审核形成科学家精神教育素材。相较于单独生成文字案例，配套素材还需要检查图像是否与人物叙事相符，史实与内容审核仍由教师把关。

## 3 教学与育人支持任务的实现方法

知识答疑与解释需要将学生提问对应到准确的领域概念、史实和理论依据，并把查询结果组织为可理解的回答。基于知识图谱的问答通过问句理解与结构化查询获取答案，例如杨思航等先对党史问句分类，再经语义解析转为Neo4j查询语句，定位相关实体及关系后返回党史信息，回答主要依据图谱中已有的实体与关系。［[16](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］知识图谱还可与AI助教结合：曾兰等构建护理伦理学知识、能力与问题之间的关联，将知识节点与课程资源连接，并设置AI助教提供概念溯源、案例类比和理论对比等解答。［[17](https://cjournal.hep.com.cn/1001-8565/CN/10.12026/j.issn.1001-8565.2026.08.16)］针对文档中的知识，检索增强生成（RAG）将外部检索与文本生成结合。［[18](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］Xu据此构建思政问答系统：训练阶段以低秩适应（LoRA）微调ChatGLM3-6B，回答问题时以BERT识别问题意图并选择相应知识库，融合BM25稀疏检索与稠密向量检索，再将检索文本、问题与回答要求共同组织为提示。BM25根据关键词匹配文档，稠密检索根据向量相似度补充语义相关的材料，领域微调则使模型学习思政领域的问答方式；生成答案中的引用还与原始知识片段关联。该研究还在扩展方案中加入跨编码器重排，将问题与候选片段共同输入模型评分，重新排列检索结果。其500题测试中，完整系统的回答准确率为89.4%，基础模型为71.2%；加入重排后，前5条检索结果的召回率（Recall@5）由0.93提高至0.96，每次查询额外增加约180毫秒。研究仍发现政策年份不匹配，以及多步问题所需信息分散在未合并片段中等错误，说明检索后仍需处理政策时效与跨片段信息整合问题。［[19](https://www.nature.com/articles/s41598-026-66721-9)］图谱问答主要查询已存储的实体关系，RAG则检索文档片段并生成回答；在混合检索后增加重排能够改善该研究中的检索结果，同时也增加查询耗时。

资源推荐与学习规划需要依据学习记录判断资源与学生需求是否匹配，并确定后续学习内容与顺序。相关研究利用用户与资源的交互记录、用户属性及后续反馈学习资源偏好，并据此推荐材料或调整学习路径。GDNN针对思政相关图书设置双分支：有借阅记录时，以用户和图书为两类节点构建二部图，采用LightGCN聚合相连节点的信息，并根据图书共现关系挖掘用户可能感兴趣的其他图书，作为潜在正样本补充训练；缺少记录时，以读者属性和图书元数据为输入，通过嵌入层与多层感知机学习匹配关系。两个分支分别服务于已有借阅记录的读者与缺少记录的新读者。其图推荐分支前20项推荐的召回率（Recall@20）为0.0637，高于LightGCN的0.0579，但作者指出模型尚未刻画阅读兴趣的动态变化。［[20](https://www.mdpi.com/2079-9292/15/5/1086)］当推荐进一步依赖连续交互反馈时，Song等采用SAC强化学习：将浏览、学习时长、评分及资源特征用于状态表示，由策略网络选择推荐动作，依据执行后的反馈更新策略。奖励结合即时评分、停留等交互信号与30天重复学习反馈，熵正则项调节推荐策略的随机性，使推荐既考虑已有偏好，也保留尝试其他资源的机会。30天重复学习反馈反映的是持续学习行为，不能直接说明学生已经形成稳定的价值认同。［[21](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin则在模拟教学环境中结合知识图谱、图注意力网络（GAT）与QMIX：利用图注意力网络聚合相关节点信息、表示学习状态，由三个智能体分别承担教学策略、路径规划与评价，再通过QMIX的混合网络，将各智能体的动作价值整合为联合动作价值，协调决策。［[22](https://www.nature.com/articles/s41598-026-65359-x)］上述方法分别根据借阅关系学习偏好、根据连续反馈更新推荐策略，以及协调多项教学决策；相应结果来自图书排序、学习行为记录和模拟教学环境，需要结合各自的验证条件理解。

情境互动与讨论支持还需让模型围绕具体问题承担角色、呈现不同立场，并回应学生提出的观点与理由。相关方法在提示词中设定角色身份、案例背景和讨论任务，模型据此回应学生的问题与理由，教师再结合对话内容安排追问。叶蕾等在护理伦理学课程中让学生扮演伦理专家，与AI模拟的普通护理工作者讨论案例，要求学生依据伦理原则解释意见，并获得分析、沟通与价值体现等方面的反馈。这一角色安排要求学生主动解释伦理原则和判断依据，AI则扮演讨论对象并提供反馈。［[23](https://jy.zhhlzzs.com/CN/10.3761/j.issn.1672-9234.2026.06.007)］阿力塔围绕坦赞铁路援建设置中国工程师、非洲发展问题专家与西方观察员等模拟角色，通过预设身份和语境生成不同叙述；学生比较不同角色的意见，教师引导其判断生成内容是否合理。［[24](https://pdf.hanspub.org/ces_3095512.pdf)］黄志芳等则让AI提出支持和反驳意见，参与讨论与模拟答辩，并由教师结合画像和交互反馈安排追问。［[6](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这些研究通过角色与立场提示形成不同回应，并以伦理原则、发展议题或课程要求限定讨论范围。生成的意见为学生提供讨论材料，其观点和依据仍需由学生与教师进一步辨析。

主题创作与表达支持需要根据文化内容、叙事视角与表达要求生成材料，再对文案和作品进行修改。杨林在“西方文明史”课程中将生成式AI用于文化创意与商务叙事，设置文化创意融合与商务叙事模拟两类辅助功能：前者依据产品类别生成中西文化融合创意，后者针对开发信、直播等场景提供语言策略和案例优化建议，服务于“文明互鉴”与中国文化表达。学生比较文案方案、修改叙事视角，并在作品中说明所用文化元素及其价值含义。研究同时发现，生成内容采用的文化意象较为常见，教学团队据反馈调整提示内容；作者指出生成内容可能强化文化刻板印象，需要教师引导与纠偏。［[25](https://doi.org/10.12184/wspcyycxWSP2516-413910.20261001)］当作品包含图像和交互程序时，则需要组合不同工具的生成结果。罗颖等在艺术编程课程中利用Stable Diffusion制作视觉素材、ChatGPT辅助叙事、Copilot辅助编程，通过主题解构与创意构思明确叙事和视觉要求，再由学生筛选、整合素材，完成汉服科普与虚拟体验作品。［[26](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］前者主要提供文化创意与叙事表达建议，后者结合文本、图像和代码生成工具支持作品制作；素材之间的衔接、作品整体构思与最终修改均由学生完成。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要从学生作业和反思中识别其对专业问题与价值要求的理解，仅以作答对错难以呈现开放式表达中的观点及理由。相关方法先识别文本中的价值维度与理解深度，再结合行为、测验等记录分析学习表现并生成反馈。Tao等利用GPT-4分析章节反思，识别国家认同、社会责任、科学精神等价值维度与理解深度，并结合FP-Growth关联规则挖掘及行为、测验信息形成动态学生画像。语言模型识别反思文本中的价值维度与理解深度，FP-Growth挖掘记录中经常共同出现的标签或行为，分析它们之间的关联，分别用于理解文本内容和发现学习记录中的规律。［[27](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等按多源数据采集、语义分析、价值判断与个性化反馈四层组织评价系统：汇集学习材料与过程表现，经语义分析和价值判断形成诊断结果，再生成个人反馈报告与班级看板。［[28](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］前者结合反思标签与关联规则构建学生画像，后者通过分层分析生成个人和班级反馈，均将文本分析与学习过程记录结合。画像与报告能够反映的学习表现，取决于所用材料、标签定义和记录范围。

针对具体学习成果提供修改建议，还需要明确评价要求，并将反馈落实到作品内容。相关实践通过评分标准或提示词模板约束反馈内容，帮助学生修改案例作品与学术表达。吴雪梅等在能源化工类导论课程中，由教师发布工程思政案例任务与评分标准，学生完成案例PPT后，利用AI获得评分、批注与改进建议，再据此反复修改作品；反馈涉及思政内容与专业知识的融合、工程责任阐释、呈现方式及论证衔接等方面。任务要求与评分标准限定了AI的评价内容，批注和建议则为学生下一次修改提供依据。［[29](https://hggdjy.ecust.edu.cn/hggdjy/article/abstract/20260403)］姜曼等在“光科学文献阅读写作与交流”课程中，利用提示词模板、结构化写作导航等方式提供学术表达优化建议，并针对遗漏关键文献等问题给出规范提示，教师进一步审核研究意义中的价值导向。［[30](https://pdf.hanspub.org/ae_1880146.pdf)］前者将作品评分与反复修改衔接，后者将学术表达、引用规范和价值导向纳入写作反馈，分别支持工程思政案例与学术写作成果的完善。两项实践均以AI反馈辅助成果修改，并由教师规定评价要求或审核价值导向，反馈是否合理仍需结合具体作品判断。

学习体验与教学质量分析则需要从课程评论中识别具体教学问题。同一评论可能对课程内容、活动形式和交互体验表达不同意见，相关研究因而分别分析整条评论的情感倾向，或识别其针对具体教学方面的情感与立场。Zhang和Qin利用Word2Vec将在线思政课程评论转为词向量序列，由卷积神经网络（CNN）提取局部表达特征、长短期记忆网络（LSTM）处理序列信息，再输出整条评论的情感类别。［[31](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］ACR-Net进一步开展方面级分析，将评论涉及的具体教学内容或环节作为分析对象。该方法利用大语言模型提取相关语义，联合表示针对该方面的情感与立场，根据评价对象调整词语权重，再通过反思校准模块重新检查初次预测，处理否定、隐喻等容易引起误判的表达。其报告的方面级情感识别F1为0.857，去除情感—立场耦合模块后为0.825，说明该模块对其测试任务具有贡献。［[32](https://doi.org/10.4018/IJDWM.402700)］整体分类概括整条评论的情感倾向，方面级分析则进一步区分学生对课程内容、教学方式等不同对象的意见。但对教学形式的满意度、反思文本中的价值表达与稳定的内在价值认同并不等同，情感极性、关键词或模型标签不能单独证明学生的真实、持久认同。解释评价结果时仍需结合任务成果、过程记录与教师判断，采集和使用画像数据也需保护学生隐私。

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

