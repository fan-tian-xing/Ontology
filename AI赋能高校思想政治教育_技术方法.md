# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的任务体系，本章围绕教学设计、资源开发、教学与育人支持、学习分析与评价，进一步分析各项任务的技术实现。教学设计需要建立育人目标、专业知识与教学活动之间的联系；资源开发需要组织领域知识并生成适合教学使用的材料；教学与育人支持需要将知识依据、学习者信息与交互过程结合；学习分析与评价则需要从学习成果、过程记录与课程反馈中提取可供判断和改进的信息。相关研究通过提示设计、知识图谱、检索增强、多智能体协作、学习者建模与文本分析等方法回应这些问题。本章依此结构，依次梳理各类任务所涉及的主要技术方向与代表性工作。

## 1 教学设计任务的实现方法

教学目标与内容规划、教学活动设计都需要将育人要求、课程内容与教学环节转化为模型可执行的指令。课程主题本身并不规定教案的目标层次、内容范围和活动顺序，这些要求还需在模型输入中具体表达。这两类任务共享结构化提示与分步生成方法，将课程信息和教学理论写入提示，再依次生成目标、教案框架与具体材料。Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，并据此组织讨论和写作活动，体现了通过课程信息组织提示的实现方式。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］LessonPlanner将布鲁姆分类与加涅九大教学事件纳入提示，先确定目标，再生成教案框架，并结合教师选定材料补充内容。在12名参与者的对照研究中，教案质量总分均值由ChatGPT条件下的26.33提高至32.25（满分42分），主观心理负荷由4.58降至2.75（7分量表）。但专家访谈发现，部分材料引用了学生尚未学习的知识，作者将其与已有知识输入过于简略联系起来，并建议补充课程知识图谱。［[23](https://doi.org/10.1145/3654777.3676390)］这提示备课输入还需表示学生的已有知识和课程先后关系，为模型安排讲解步骤提供依据。

在教学目标与内容规划中，专业知识与思政要素融合还要求识别课程知识中的价值切入点，并结合案例说明其与育人目标的联系。围绕这些联系如何表示和分析，相关研究采用知识图谱组织要素关系、语义匹配寻找候选关联，以及多智能体协作生成关联解释，再据此安排教学内容。公衍超等以TPACK为教学框架，在“视频压缩通信”课程中采用多智能体协作设计课程思政建设方案，并以知识图谱呈现要素之间的逻辑关系。［[5](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］Jiang等将基于BERT的课程内容语义表示与教师采纳记录的协同过滤结果加权融合，推荐计算机课程的思政要素，并通过知识图谱路径和自然语言理由说明推荐依据，形成内容匹配与使用记录相结合的系统实现。［[38](https://doi.org/10.63313/JCSFT.9022)］LitLinker在小学文学跨学科教学中采用向量检索与大语言模型多智能体协作，将情境库和阅读材料编码为向量，检索与材料相关的情境，再由情境分析、文本分析、文本审查和情境总结四类智能体分工完成关联分析、结果检查与教案生成，教师可以查看、追问和修改结果。［[24](https://doi.org/10.1145/3706598.3714111)］这些研究分别通过关系表示、混合推荐和分工分析处理知识关联，并将关联依据呈现给教师。

教学活动设计进一步涉及方案的检查与修订：讲解、例题及活动需要符合既定教学要求，评价意见也需要落实为内容修改。相关研究将学习者能力、方案评价与反馈修订纳入生成过程，分别通过多智能体评价优化和教师交互编辑调整初步方案。EduPlanner以Skill-Tree表示学习者能力，在大语言模型多智能体系统中设置评价、优化和问题分析三个智能体，分别检查方案、修订讲解与例题、补充易错点，并将反馈输入后续修改。［[25](https://doi.org/10.1109/TLT.2025.3561332)］LessonPlanner采用人机协同方式，将教案组织为可编辑的环节，教师通过选择、追问和编辑决定需要补充或调整的内容。［[23](https://doi.org/10.1145/3654777.3676390)］两者都将初步生成与后续修订连接起来，区别在于修改依据分别主要来自智能体评价和教师操作。

## 2 资源开发任务的实现方法

知识资源整理与匹配首先需要从教材、史料和案例等非结构化材料中识别课程知识与思政要素，并建立便于查询和选择的组织方式。实体与概念的边界、知识之间的关系以及材料所属主题对应不同的处理要求，相关研究分别采用知识抽取、知识图谱、语义分类与向量检索完成识别和组织。Gui和Sun将大语言模型知识蒸馏用于命名实体识别（NER），利用Qwen生成中间推理信息，从特征、内容和输出分布三个层面训练较小模型，识别课程思政材料中的课程、知识点和思政要素等实体。［[1](https://doi.org/10.4018/IJKM.372672)］在思政理论知识组织中，李丹丹区分原理概念与一般描述、案例背景，结合思维链、自我验证与人工检查修正概念及其关系，并构建“马克思主义基本原理”课程知识图谱。［[37](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff)］对于主题归类，Chen以预训练语言模型BERT-wwm提取语义特征，结合模糊聚类与教学相关性权重划分红色文化资源。［[21](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］材料匹配还可采用向量检索，LitLinker将情境与阅读材料编码为向量，根据相关性从情境库返回候选内容。［[24](https://doi.org/10.1145/3706598.3714111)］实体标记、图谱关系、主题类别与检索向量承担不同的知识组织功能，可分别用于资源抽取、关联查询、归类与匹配。

教学内容生成与改编则面临如何使新材料中的专业知识、案例情节与思政要素合理衔接，并符合教学要求的问题。围绕内容怎样判别、评价结果怎样用于修改，相关研究采用生成器与判别器协同的方法，将逻辑、语义及价值内涵等要求转化为反馈。在案例融合中，CF-IPG依据认知流畅性，按“引入案例—知识链接—思政升华”组织案例，由逻辑自洽性和语义衔接性两个判别器评价并优化生成内容；［[6](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学课程案例，再由判别器判断案例与思政要素内涵的契合度，并提供反馈。［[7](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］前者将逻辑与语义判别用于生成器优化，后者依据价值内涵契合度组织审核与修改，判别要求与反馈用途有所区别。配套问题的生成则面临难度控制问题，需要区分不同的理解与推理要求。CrossQG先按不同难度生成问答对，再以其他难度的问题作为负例引导重新生成，随后利用面向难度的向量表示交叉过滤，无须微调生成模型。在SQuAD、RACE和FairytaleQA上，该方法提高了生成问题与目标难度的一致性。［[33](https://aclanthology.org/2025.findings-emnlp.151/)］

同属教学内容生成与改编的多模态素材开发，还需协调讲解内容、视觉演示与语音之间的关系。不同素材生成后，仍需确定呈现顺序并协调时间关系，相关研究因而将内容生成与脚本编排结合，通过可执行脚本组织视听素材，并在制作过程中检查和修订。LASEV通过分层多智能体协作，由协调智能体调度解题、图示和旁白智能体生成内容，结合语义检查、代码执行与规则检查修订输出，再以动画渲染和语音合成制作同步视频。在小学语文与初中数学讲题视频测试中，专家评定达到基本可用标准的视频比例均为96%。［[34](https://doi.org/10.1145/3770855.3818323)］该方案利用脚本执行和质量检查，将内容生成与视听编排连接起来，处理讲解步骤、视觉演示和旁白之间的对应关系。

## 3 教学与育人支持任务的实现方法

知识答疑与解释的核心问题是如何将自然语言提问对应到领域知识，并据此组织有依据的解释。问题表述需要与知识库中的概念或文档内容建立联系，返回的信息也需要适合用于回答。围绕这一问题，相关研究主要采用基于知识图谱的问答与检索增强生成。图谱问答通过问句理解和结构化查询获取知识，例如杨思航等将党史问句解析为Neo4j查询，返回相关党史信息。［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］检索增强生成（RAG）则将相关文档作为语言生成的上下文，使回答能够调用外部材料。［[3](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］在这一实现中，领域知识的匹配与模型适配可以结合：Xu采用意图识别、混合检索与领域微调，先依据问题意图选择知识范围，再融合BM25和稠密向量检索，将检索文本与问题共同输入模型，并利用低秩适应（LoRA）对ChatGLM3-6B进行参数高效微调。在500题测试中，该系统的回答准确率为89.4%，基础模型为71.2%。［[4](https://www.nature.com/articles/s41598-026-66721-9)］当回答依据扩展至视频时，还需处理画面与问题之间的联系，EduVidQA利用课程视频问答数据与多模态微调生成相应回答。［[9](https://aclanthology.org/2025.emnlp-main.1760/)］获取材料后，生成内容还需检查证据支持情况。Self-RAG通过特殊标记表示检索需求、材料相关性和证据支持程度，训练模型预测这些标记并选择生成内容，在开放域问答与长文本实验中改善事实性和引用质量。［[28](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf)］

知识答疑与解释延伸到连续交互时，多轮教学对话还需解决何时提问、提供何种提示以及怎样回应学生错误的问题。辅导模型既要推进解题，又要控制直接告知答案的程度，因而需要学习教学行为及其选择方式。相关研究通过监督微调从示范对话中学习引导方式，或通过在线强化学习依据完整交互结果优化回应策略。SocraticLM将多智能体协作用于训练数据生成，由大语言模型模拟指导者、教师和学生构建数学教学对话，再通过监督微调训练辅导模型学习分步提问。［[8](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html)］MathDial采用真人教师与模拟学生协作收集对话，并以教学动作标签记录引导方式，据此微调辅导模型。在交互实验中，该模型达到与直接提示的大模型相近的模拟学生解题成功率，同时较少直接告知答案；但作者指出模拟困惑存在代表不足或过度代表，提示训练数据中的错误类型与频率需要结合真实情境检验。［[10](https://aclanthology.org/2023.findings-emnlp.372/)］与固定示范数据上的微调相比，Dinucu-Jianu等采用多轮在线强化学习，由当前辅导模型与固定学生模型生成完整对话，将对话后解题表现、避免直接给出答案和提示有效性组合为奖励，通过组相对策略优化（GRPO）更新辅导模型。在BigMath模拟辅导实验中，调整奖励权重可在解题成功率与答案泄露之间形成不同取舍。［[35](https://aclanthology.org/2025.emnlp-main.15/)］

资源推荐与学习规划需要从学习记录中推断资源适配程度，但可用信息既包括借阅偏好，也包括知识掌握与后续交互反馈。如何表示这些信息，并将其转化为资源排序与连续选择，是相关方法处理的主要问题。图神经网络与属性特征学习用于偏好估计，知识追踪根据作答序列估计知识状态，强化学习则将反馈引入连续决策。GDNN针对思政相关图书构建双分支模型：有借阅记录时，通过用户—图书图上的信息传播与潜在正样本挖掘推荐资源；缺少记录时，利用深度神经网络学习读者属性与图书元数据之间的匹配。在其借阅测试中，图推荐分支的Recall@20较LightGCN相对提高约10%，但作者指出模型尚未刻画阅读兴趣的动态变化。［[12](https://www.mdpi.com/2079-9292/15/5/1086)］知识追踪提供另一类学习者表示，AKT以随交互距离衰减的注意力处理历史作答并表示题目差异，simpleKT则采用题目差异表示与普通点积注意力，预测后续作答表现。［[13](https://kdd.org/kdd2020/accepted-papers/view/context-aware-attentive-knowledge-tracing.html)、[14](https://dblp.org/rec/conf/iclr/0001L0H023)］当选择扩展到连续推荐时，Song等采用深度强化学习算法Soft Actor-Critic（SAC），以学习行为和资源特征构造状态，将资源选择作为动作，依据即时交互及后续学习反馈更新策略；［[15](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］另一项研究中，Yin结合知识图谱、图注意力网络与多智能体强化学习，在模拟教学环境中构造状态表示，通过QMIX协调教学策略、路径规划与评价三个智能体。［[11](https://www.nature.com/articles/s41598-026-65359-x)］前述方法分别从偏好、知识状态和交互反馈出发组织决策，推荐排序与路径选择因而依赖不同的学习者信息。

情境互动与讨论支持需要解决的技术问题在于如何使模型围绕同一议题呈现不同立场，并将交互反馈用于后续活动调整。角色提示通过规定议题、立场与回应要求控制模型输出，教师再结合学习者信息与对话记录组织追问和活动，由此衔接观点生成与教学过程。黄志芳等在高校思政课中让AI提出支持和反驳意见、参与讨论及模拟答辩，并由教师结合学习者画像和对话反馈调整分组、探究任务与追问安排。［[30](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这种实现以角色提示控制回应方式，以画像和交互记录为活动调整提供信息，形成模型生成意见与教师组织讨论相结合的人机协同过程。

主题创作与表达支持涉及相互联系的生成和分析问题：一方面需要使候选内容符合主题或词语要求，另一方面需要识别已有文本的论证结构，为修改提供依据。相关研究分别采用提示词控制文本生成，以及论证挖掘与对话管理组织反馈。Storyfier将目标词写入提示，在英语词汇学习中提供故事续写与局部填充，体现了按明确内容要求组织生成的方式；［[26](https://doi.org/10.1145/3586183.3606786)］ArgueTutor采用论证挖掘与对话管理，利用BERT分类文本中的主张与论据，再结合对话意图识别提供论证解释和修改建议。在德语同伴评阅写作实验中，使用该系统的学生形成了比静态写作工具组论证质量更好的文本。［[29](https://doi.org/10.1145/3411764.3445781)］跨媒介作品制作还需将叙事、视觉素材与交互程序组织为完整作品，相关实践因而组合文本、图像与代码生成，并由创作者筛选整合。罗颖等在艺术编程课程中利用Stable Diffusion制作视觉素材、ChatGPT辅助叙事、Copilot辅助编程，通过主题解构与创意构思明确叙事和视觉要求，再由学生筛选、整合生成素材，完成汉服科普与虚拟体验作品。［[22](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］这里的技术组合表现为不同生成工具承担素材和程序制作，人负责作品层面的组织与修订。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈首先涉及对具体学习成果的判断，其中开放式文本评价需要将评分要求转化为模型能够执行的标准，并据此给出针对性反馈。评价维度需要对应到具体文本，模型评分与人工判断之间的差异也需要反馈到后续处理。围绕这些问题，相关研究分别从分项评分、标准迭代和反馈模型训练改进评价过程。MTS通过大语言模型提示生成分项标准，按不同写作维度分轮评分并汇总；在ASAP作文数据上，Llama2-13B-chat的评分一致性指标QWK由直接提示的0.205提高至0.560。［[18](https://aclanthology.org/2024.findings-emnlp.10/)］Reflect-and-Revise根据模型评分与人工标签的差异归纳错误模式，反复修订评分标准，再将其用于后续评分，优化对象是评分依据。［[19](https://aclanthology.org/2026.conll-main.47/)］反馈生成则可利用修订结果训练。PROF依据经济学课程的初稿、同伴反馈与修订稿训练学生模拟器，比较不同反馈引出的模拟修订质量，构造偏好对，再通过直接偏好优化（DPO）更新反馈生成器，使修改建议的训练与修订结果联系起来。［[27](https://aclanthology.org/2024.emnlp-main.928/)］在人机协同的使用流程中，Zhou将初稿、模型反馈、学生自主修改与师生共同评阅衔接，使自动反馈进入作品修订过程。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］

当学习表现分析与反馈从单次成果延伸至综合学情诊断时，还需处理不同记录所包含的信息差异：作答对错可能受到猜测与失误影响，反思文本则需要进一步识别表达维度与理解深度。相关研究采用认知诊断估计知识掌握，或通过语义分析提取文本信息，并结合学习记录形成画像与反馈。ORCDF以题目—知识点对应矩阵和作答记录构建学生、题目与知识点之间的图，按答对、答错关系分别进行图卷积，并对随机翻转作答边前后的表示施加一致性正则化，减轻猜测与失误的干扰。在Assist17、EdNet-1等数据上，该方法提高了作答预测性能及诊断结果与答题表现的一致性。［[36](https://doi.org/10.1145/3637528.3671988)］面向反思文本，Tao等利用GPT-4识别国家认同、社会责任和科学精神等维度及理解深度，再结合FP-Growth关联规则挖掘，将反思、学习行为和测验信息用于动态学生画像与教学决策。［[31](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等的智能体评价系统则按多源数据采集、语义分析、价值判断与个性化反馈四层组织处理，结合学习材料与过程表现生成个人反馈报告和班级看板。［[32](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］这些实现分别以知识点掌握估计、文本标签、关联规则及汇总报告组织诊断结果，分析对象从单次成果延伸至跨阶段学习记录。

学习体验与教学质量分析主要利用课程反馈识别教学中的具体问题。课程评论可能同时包含对不同内容与环节的褒贬意见，因此需要确定评价对象并定位相应情感。现有研究包括整体情感分类与方面级情感分析：前者判断整条评论的倾向，后者识别具体评价对象及其情感，以处理同一评论中不同意见的对应关系。Zhang和Qin利用Word2Vec表示在线思政课程评论，由卷积神经网络（CNN）提取局部特征、长短期记忆网络（LSTM）处理序列信息，再输出整体情感类别。［[16](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］方面级分析进一步将意见对应到具体教学要素，ACR-Net利用大语言模型提取方面语义，联合表示情感与立场，并通过词级加权和反思校准调整预测。［[17](https://doi.org/10.4018/IJDWM.402700)］由整体分类转向方面级分析，改变的是课程反馈的定位粒度，使评价结果能够对应到教学内容与环节。相关系统的技术性能、内容质量与教育效果如何评价，将在后文评价体系中展开。

## 参考文献

[1] Baian Gui; Weiming Sun. [Multi-Perspective Knowledge Distillation of LLM for NER in IPE Courses](https://doi.org/10.4018/IJKM.372672). International Journal of Knowledge Management, 21(1): 1–17, 2025. DOI: 10.4018/IJKM.372672。

[2] 杨思航；郑晓梅；李刚. [基于百年党史知识图谱的智能问答系统设计与实现](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006). 情报探索，(2): 42–50, 2025.

[3] Patrick Lewis; Ethan Perez; Aleksandra Piktus; Fabio Petroni; Vladimir Karpukhin; Naman Goyal; Heinrich Küttler; Mike Lewis; Wen-tau Yih; Tim Rocktäschel; Sebastian Riedel; Douwe Kiela. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html). Advances in Neural Information Processing Systems 33: 9459–9474，主会, 2020.

[4] Xiaohua Xu. [RAG-enhanced large language model for ideological and political education: an intelligent Q&A system and its impact on college students’ employment cognition](https://www.nature.com/articles/s41598-026-66721-9). Scientific Reports；2026-09-16在线发表, 2026. DOI: 10.1038/s41598-026-66721-9。 期刊已在线发表，当前为Article in Press版本。

[5] 公衍超；杨春燕；杜文轩；公茂源；曾繁华；冯萍. [TPACK与多智能体驱动的专业课程思政建设研究](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022). 计算机技术与发展，35(12): 174–182, 2025. DOI: 10.20165/j.cnki.ISSN1673-629X.2025.0222。

[6] 何绯娟；王鑫平；夏悦；姬志国；陈皓然. [基于认知流畅性的课程思政素材生成方法](https://www.arocmag.cn/abs/2025.09.0366). 计算机应用研究，43(6): 1835–1844, 2026. DOI: 10.19734/j.issn.1001-3695.2025.09.0366。

[7] 李露琪；汪伦；侯丽. [基于大语言模型的“医学语义技术与应用”课程思政案例生成方法研究](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702). 医学信息学杂志，47(7): 8–15, 2026. DOI: 10.3969/j.issn.1673-6036.2026.07.002。

[8] Jiayu Liu; Zhenya Huang; Tong Xiao; Jing Sha; Jinze Wu; Qi Liu; Shijin Wang; Enhong Chen. [SocraticLM: Exploring Socratic Personalized Teaching with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html). Advances in Neural Information Processing Systems 37: 85693–85721，Main Conference Track, 2024. DOI: 10.52202/079017-2721。

[9] Sourjyadip Ray; Shubham Sharma; Somak Aditya; Pawan Goyal. [EduVidQA: Generating and Evaluating Long-form Answers to Student Questions based on Lecture Videos](https://aclanthology.org/2025.emnlp-main.1760/). Proceedings of EMNLP 2025: 34701–34727，主会, 2025. DOI: 10.18653/v1/2025.emnlp-main.1760。

[10] Jakub Macina; Nico Daheim; Sankalan Pal Chowdhury; Tanmay Sinha; Manu Kapur; Iryna Gurevych; Mrinmaya Sachan. [MathDial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems](https://aclanthology.org/2023.findings-emnlp.372/). Findings of the Association for Computational Linguistics: EMNLP 2023: 5602–5621，Findings，非主会论文集, 2023. DOI: 10.18653/v1/2023.findings-emnlp.372。

[11] Ruijun Yin. [Knowledge graph-enhanced multi-agent deep reinforcement learning for intelligent teaching decision-making in ideological and political theory practical courses](https://www.nature.com/articles/s41598-026-65359-x). Scientific Reports；2026-08-05在线发表, 2026. DOI: 10.1038/s41598-026-65359-x。 期刊已在线发表，当前为Article in Press版本。

[12] Yanli Liang; Hui Liu; Songsong Liu. [GDNN: A Practical Hybrid Book Recommendation System for the Field of Ideological and Political Education](https://www.mdpi.com/2079-9292/15/5/1086). Electronics, 15(5): 1086, 2026. DOI: 10.3390/electronics15051086。

[13] Aritra Ghosh; Neil T. Heffernan; Andrew S. Lan. [Context-Aware Attentive Knowledge Tracing](https://kdd.org/kdd2020/accepted-papers/view/context-aware-attentive-knowledge-tracing.html). Proceedings of ACM SIGKDD 2020: 2330–2339, 2020. DOI: 10.1145/3394486.3403282。

[14] Zitao Liu; Qiongqiong Liu; Jiahao Chen; Shuyan Huang; Weiqi Luo. [simpleKT: A Simple But Tough-to-Beat Baseline for Knowledge Tracing](https://dblp.org/rec/conf/iclr/0001L0H023). International Conference on Learning Representations（ICLR 2023），正式会议论文, 2023.

[15] Zixuan Song; Lianxin Geng; Xiao Wang; Xiaoke Gong. [Deep reinforcement learning-based resource recommendation system for ideological and political education](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf). Scientific Reports；2026-07-23在线发表, 2026. DOI: 10.1038/s41598-026-63860-x。 期刊已在线发表，当前为Article in Press版本。

[16] Xiang Zhang; Xiaobo Qin. [Research on Sentiment Analysis Algorithm for Comments on Online Ideological and Political Courses](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf). International Journal of Advanced Computer Science and Applications, 13(11): 174–179, 2022. DOI: 10.14569/IJACSA.2022.0131119。

[17] Jiale Kang; Jiayuan Kang. [Sentiment Analysis in Political Education Reviews Using Aspect-Level Coupled Reflective Network](https://doi.org/10.4018/IJDWM.402700). International Journal of Data Warehousing and Mining, 22(1): 1–21, 2026. DOI: 10.4018/IJDWM.402700。

[18] Sanwoo Lee; Yida Cai; Desong Meng; Ziyang Wang; Yunfang Wu. [Unleashing Large Language Models’ Proficiency in Zero-shot Essay Scoring](https://aclanthology.org/2024.findings-emnlp.10/). Findings of the Association for Computational Linguistics: EMNLP 2024: 181–198，Findings，非主会论文集, 2024. DOI: 10.18653/v1/2024.findings-emnlp.10。

[19] Keno Harada; Lui Yoshida; Takeshi Kojima; Yusuke Iwasawa; Yutaka Matsuo. [Automated Refinement of Essay Scoring Rubrics for Language Models via Reflect-and-Revise](https://aclanthology.org/2026.conll-main.47/). Proceedings of the 30th Conference on Computational Natural Language Learning: 771–789，主会, 2026. DOI: 10.18653/v1/2026.conll-main.47。

[20] Yuhua Zhou. [The Design and Implementation of a LLMs-Aided Ideological and Political Education Teaching System for Foreign Language Courses](https://www.scirp.org/journal/paperinformation?paperid=141890). Open Access Library Journal, 12: e13267, 2025. DOI: 10.4236/oalib.1113267。

[21] Lilan Chen. [Research on Fuzzy Intelligent Classification of Ideological and Political Red Culture Resources in College English Courses](https://www.atlantis-press.com/proceedings/isemss-25/126015549). Proceedings of the 2025 9th International Seminar on Education, Management and Social Sciences（ISEMSS 2025）: 50–59, 2025. DOI: 10.2991/978-2-38476-462-4_7。

[22] 罗颖；谢开；李辉鹏. [AIGC赋能艺术编程课程思政的融合路径与实践研究](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022). 设计艺术研究，15(6): 139–143，2025.

[23] Haoxiang Fan; Guanzheng Chen; Xingbo Wang; Zhenhui Peng. [LessonPlanner: Assisting Novice Teachers to Prepare Pedagogy-Driven Lesson Plans with Large Language Models](https://doi.org/10.1145/3654777.3676390). Proceedings of the 37th Annual ACM Symposium on User Interface Software and Technology（UIST 2024），正式全文论文，20页，2024. DOI: 10.1145/3654777.3676390。

[24] Haoxiang Fan; Changshuang Zhou; Hao Yu; Xueyang Wu; Jiangyu Gu; Zhenhui Peng. [LitLinker: Supporting the Ideation of Interdisciplinary Contexts with Large Language Models for Teaching Literature in Elementary Schools](https://doi.org/10.1145/3706598.3714111). Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems，正式全文论文，19页，2025. DOI: 10.1145/3706598.3714111。

[25] Xueqiao Zhang; Chao Zhang; Jianwen Sun; Jun Xiao; Yi Yang; Yawei Luo. [EduPlanner: LLM-Based Multiagent Systems for Customized and Intelligent Instructional Design](https://doi.org/10.1109/TLT.2025.3561332). IEEE Transactions on Learning Technologies，18: 416–427，2025. DOI: 10.1109/TLT.2025.3561332。

[26] Zhenhui Peng; Xingbo Wang; Qiushi Han; Junkai Zhu; Xiaojuan Ma; Huamin Qu. [Storyfier: Exploring Vocabulary Learning Support with Text Generation Models](https://doi.org/10.1145/3586183.3606786). Proceedings of the 36th Annual ACM Symposium on User Interface Software and Technology（UIST 2023），Article 46，1–16，2023. DOI: 10.1145/3586183.3606786。

[27] Inderjeet Jayakumar Nair; Jiaye Tan; Xiaotian Su; Anne Gere; Xu Wang; Lu Wang. [Closing the Loop: Learning to Generate Writing Feedback via Language Model Simulated Student Revisions](https://aclanthology.org/2024.emnlp-main.928/). Proceedings of EMNLP 2024，主会，16636–16657，2024. DOI: 10.18653/v1/2024.emnlp-main.928。

[28] Akari Asai; Zeqiu Wu; Yizhong Wang; Avirup Sil; Hannaneh Hajishirzi. [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf). International Conference on Learning Representations（ICLR 2024），正式会议论文，2024.

[29] Thiemo Wambsganss; Tobias Küng; Matthias Söllner; Jan Marco Leimeister. [ArgueTutor: An Adaptive Dialog-Based Learning System for Argumentation Skills](https://doi.org/10.1145/3411764.3445781). Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems，Article 683，正式全文论文，2021. DOI: 10.1145/3411764.3445781。

[30] 黄志芳；秦易；曹义志；肖奎；李志飞；张淼. [基于生成式人工智能的高校思政课对话式教学模式构建与行动研究](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307). 中国电化教育，(3): 10–20，2026.

[31] N. Tao; H. Yin; W. Li; Z. Li. [Intelligent Evaluation and Decision Support for Curriculum Ideological-Political Education via Association Rule Mining and LLM-Enhanced Dynamic Student Profiling](https://doi.org/10.1109/IDSAC70973.2026.11650688). Proceedings of the 2026 2nd International Conference on IOT, Data Science and Advanced Computing（IDSAC），IEEE，319–324，2026. DOI: 10.1109/IDSAC70973.2026.11650688。

[32] 苻玲美；符玲丽；王政锋. [基于智能体的高职课程思政评价模型构建与应用——以计算机应用基础课程为例](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435). 电脑知识与技术，22(24): 134–137，2026. DOI: 10.14004/j.cnki.ckt.2026.1188。

[33] Kunze Li; Yu Zhang. [CrossQG: Improving Difficulty-Controllable Question Generation through Consistency Enhancement](https://aclanthology.org/2025.findings-emnlp.151/). Findings of the Association for Computational Linguistics: EMNLP 2025，2783–2798，Findings，非主会论文集，2025. DOI: 10.18653/v1/2025.findings-emnlp.151。

[34] Lingyong Yan; Jiulong Wu; Dong Xie; Weixian Shi; Deguo Xia; Jizhou Huang. [Beyond End-to-End Video Models: An LLM-Based Multi-Agent System for Educational Video Generation](https://doi.org/10.1145/3770855.3818323). Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2（KDD 2026），Applied Data Science Track，正式会议论文，2026. DOI: 10.1145/3770855.3818323。

[35] David Dinucu-Jianu; Jakub Macina; Nico Daheim; Ido Hakimi; Iryna Gurevych; Mrinmaya Sachan. [From Problem-Solving to Teaching Problem-Solving: Aligning LLMs with Pedagogy using Reinforcement Learning](https://aclanthology.org/2025.emnlp-main.15/). Proceedings of EMNLP 2025，主会，272–292，2025. DOI: 10.18653/v1/2025.emnlp-main.15。

[36] Hong Qian; Shuo Liu; Mingjia Li; Bingdong Li; Zhi Liu; Aimin Zhou. [ORCDF: An Oversmoothing-Resistant Cognitive Diagnosis Framework for Student Learning in Online Education Systems](https://doi.org/10.1145/3637528.3671988). Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining（KDD 2024），2455–2466，2024. DOI: 10.1145/3637528.3671988。

[37] 李丹丹. [大语言模型与知识图谱协同下教学内容重构研究——以“马克思主义基本原理”课程为例](https://hjll.cbpt.cnki.net/portal/journal/portal/client/paper/67a47ce50416603d3543fbefe34ecaff). 黑龙江教育（理论与实践），(2): 1–10，2026.

[38] Rui Jiang; Yuan Jiang; Qianqian Le; Qiaoling Chen. [Intelligent Matching and Optimization of Ideological and Political Elements in Computer Science Courses Based on AI Agent](https://doi.org/10.63313/JCSFT.9022). Journal of Computer Science and Frontier Technologies，1(3): 33–44，2025. DOI: 10.63313/JCSFT.9022。

