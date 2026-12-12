# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的任务体系，本章进一步分析这些任务的技术实现。教学设计通过提示设计、知识关联和多智能体协作，衔接育人目标、专业内容与教学活动；资源开发围绕知识抽取、资源匹配与内容生成组织教学材料；教学与育人支持结合知识检索、多轮对话和学习者建模开展学习指导；学习分析与评价利用语义分析、认知诊断和自动评分形成学习反馈与教学改进依据。同一种技术可以服务于不同任务，同一项任务也可能需要多种方法配合。本章依此结构，依次梳理各类任务的主要技术方向与代表性工作。

## 1 教学设计任务的实现方法

教学目标与内容规划、教学活动设计共同面临育人要求如何落实到具体教学过程的问题：前者需要将总体要求细化到单元与课时，后者需要据此安排教学环节和师生参与方式。围绕这一问题，相关研究以教学理论组织提示，通过分步生成衔接目标与活动。提示词工程将课程主题、人才培养要求和输出格式写入模型输入，教学理论则规定目标层次与教学步骤。Zhou在外语课程中利用大语言模型，依据单元主题与人才培养要求生成思政目标，并安排讨论和写作活动，使文化自信、社会责任等要求落实到单元设计。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］LessonPlanner将布鲁姆分类与加涅九大教学事件纳入提示，先确定目标，再生成教案框架，并结合教师选定材料补充内容。在12名参与者的对照研究中，教案质量总分均值由ChatGPT条件下的26.33提高至32.25（六项指标，满分42分），主观心理负荷由4.58降至2.75（7分量表，分值越低表示负荷越小）。但专家访谈发现，生成材料有时引用学生尚未学习的知识，作者将其与输入中的已有知识描述过于简略联系起来，并建议补充课程知识图谱。［[23](https://doi.org/10.1145/3654777.3676390)］这表明，除目标层次和活动步骤外，备课系统还需表示学生的已有知识及课程先后关系，防止将待学概念作为已知条件。

在目标分解之外，教学内容规划还需要回答专业知识点为何能够承载特定思政要素，以及如何借助案例说明二者的联系。为呈现内容融合的依据，相关研究采用知识图谱表示要素关系，或通过检索与多智能体分析生成材料之间的关联解释。公衍超等在“视频压缩通信”课程中以TPACK为教学框架，采用多智能体协作设计专业课程思政建设方案，并用知识图谱呈现课程内容、思政要素等要素之间的逻辑关系。［[5](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］LitLinker在小学文学跨学科教学中采用向量检索与大语言模型多智能体协作，将情境库和阅读材料编码为向量，检索与材料相关的情境，再由情境分析、文本分析、文本审查和情境总结四类智能体分工完成关联分析、结果检查与教案生成，教师可以查看、追问和修改结果。［[24](https://doi.org/10.1145/3706598.3714111)］两项研究均采用多智能体协作，但知识关联的呈现方式不同：公衍超等利用知识图谱展示要素关系，LitLinker则给出情境与阅读原文的关联解释。

除初步方案生成外，教学活动设计还需要检查讲解、例题和活动是否满足教学要求，并将评价意见落实为内容修改。多智能体评价与优化、人机协同编辑分别将模型反馈和教师判断纳入方案生成过程。EduPlanner采用大语言模型多智能体协作生成数学教学方案，以Skill-Tree描述学习者能力，设置评价、优化和问题分析三个智能体，分别检查方案、修订讲解与例题、补充易错点，并根据反馈继续修改。［[25](https://doi.org/10.1109/TLT.2025.3561332)］LessonPlanner则采用人机协同方式，通过可编辑的教案环节和多轮交互，由教师选择需要补充或调整的内容。［[23](https://doi.org/10.1145/3654777.3676390)］前者将评价结果输入后续优化，后者由教师选择和编辑确定修改内容，分别通过多智能体协作和人机交互完成方案修订。

## 2 资源开发任务的实现方法

知识资源整理与匹配的主要问题是教材、专业教案与红色史料中的知识分散于不同文本，难以直接按知识点、关系或教学主题查找。围绕资源的识别、组织和选用，现有方法分别引入知识抽取、知识图谱、语义分类与向量检索。知识抽取首先从文本中识别课程与思政要素，例如，Gui和Sun将大语言模型知识蒸馏用于命名实体识别（NER），利用Qwen生成中间推理信息，从特征、内容和输出分布三个层面训练较小模型，识别课程思政材料中的课程、知识点和思政要素等实体。［[1](https://doi.org/10.4018/IJKM.372672)］对于人物、事件等关系型知识，图谱表示进一步保留实体之间的联系。杨思航等通过知识图谱构建，将百年党史大事记中的人物、事件及其关系结构化，并存入图数据库Neo4j。［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］对于按教学主题组织的资源，语义分类侧重依据文本特征归类。Chen采用预训练语言模型BERT-wwm提取语义特征，结合模糊聚类和教学相关性权重，对红色文化资源分类。［[21](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］在材料选用环节，LitLinker将情境和阅读材料编码为向量，从情境库检索与材料相关的候选内容。［[24](https://doi.org/10.1145/3706598.3714111)］上述研究分别形成实体标记、知识关系、资源类别与检索结果，对应已有资源的整理和匹配。

除已有资源的整理与匹配外，资源开发还需依据课程知识点和育人要求生成或改编教学内容。其中，案例制作需要使专业内容与思政要素形成合理衔接，相关研究因此将案例结构和融合质量纳入生成与判别过程。CF-IPG采用生成器与判别器协同的素材生成方法，依据认知流畅性，按“引入案例—知识链接—思政升华”组织案例，再由逻辑自洽性与语义衔接性两个判别器评价并优化生成内容；［[6](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学课程案例，由判别器评价案例与思政要素内涵的契合度。［[7](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］案例生成关注内容衔接，阅读材料配套问题的生成则还需使理解与推理要求符合目标难度。针对生成问题与目标难度不一致的问题，CrossQG采用对比增强与交叉过滤，先按不同难度生成问答对，再将其他难度的问题作为负例引导重新生成，并利用面向难度的向量表示过滤与其他等级过于相似的问题，无须微调生成模型。在SQuAD、RACE和FairytaleQA上，该方法提高了生成问题与目标难度的一致性。［[33](https://aclanthology.org/2025.findings-emnlp.151/)］生成与判别协同主要处理案例中的知识与价值融合，难度控制则用于形成符合不同理解要求的配套问题。

当教学材料从文本扩展到图像与音视频时，内容生成还需处理讲解步骤、视觉呈现与旁白之间的对应关系。将教学内容表示为可执行脚本，并结合程序化渲染与语音合成，是组织这些要素的一种实现方式。LASEV采用分层多智能体协作与可执行脚本生成，由协调智能体调度解题、图示和旁白智能体，结合语义检查、代码执行与规则检查修订输出，再通过动画渲染和语音合成制作同步视频。在小学语文与初中数学讲题视频测试中，专家评定达到基本可用标准的视频比例均为96%。［[34](https://doi.org/10.1145/3770855.3818323)］该方法以脚本和程序化渲染组织内容，使教学视频制作中的讲解步骤、画面与时间安排能够分别生成并联合检查。

## 3 教学与育人支持任务的实现方法

知识答疑与解释的首要问题是如何将学生用自然语言提出的疑问与教材、史料中的知识依据建立对应，并据此形成解释。围绕回答依据的获取，知识图谱问答通过问题解析与结构化查询，从实体及其关系中提取答案。例如，杨思航等将党史问句解析为Neo4j查询，返回相关党史信息。［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］对于以文档形式保存的知识，检索增强生成（RAG）将外部文本检索与语言生成结合，使模型根据检索材料组织回答。［[3](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］Xu的思政与就业咨询系统采用这一路线，根据问题意图选择知识范围，融合BM25与稠密向量检索，将检索文本与问题共同输入模型，并利用低秩适应（LoRA）对ChatGLM3-6B进行参数高效微调。在500题测试中，该系统的回答准确率为89.4%，基础模型为71.2%。［[4](https://www.nature.com/articles/s41598-026-66721-9)］除文本材料外，课程视频也可成为解释依据，EduVidQA利用视频问答数据与多模态微调生成相应回答。［[9](https://aclanthology.org/2025.emnlp-main.1760/)］在获取材料后，回答内容是否得到证据支持还需进一步检查。Self-RAG以特殊标记表示检索需求、材料相关性和证据支持程度，通过训练使模型在生成中预测这些标记并选择内容，在开放域问答与长文本实验中改善事实性和引用质量。［[28](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf)］

在组织有依据的回答之外，连续答疑还需要解决如何引导学生理解的问题：系统应根据错误和追问选择提问、提示与反馈方式，而这些教学行为需要在多轮交互中协调。对此，教学对话微调通过示范数据训练引导方式，多轮强化学习则根据完整对话的反馈优化回应策略。SocraticLM将多智能体协作用于教学对话数据生成，由大语言模型模拟指导者、教师和学生构建数学教学对话，再通过监督微调训练辅导模型学习分步提问；［[8](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html)］MathDial由真人教师与模拟常见错误的模型学生对话，以教学动作标签记录引导方式，再据此微调辅导模型。其交互实验中，微调模型在达到与直接提示的大模型相近的模拟学生解题成功率时，较少直接告知答案；但作者指出，模拟学生困惑可能存在代表不足或过度代表，说明训练数据中错误类型及其出现频率仍需结合真实学习情境检验。［[10](https://aclanthology.org/2023.findings-emnlp.372/)］除利用固定对话数据微调外，Dinucu-Jianu等采用多轮在线强化学习，由当前辅导模型与固定学生模型生成完整对话，将对话后解题表现、避免直接给出答案和提示有效性组合为奖励，通过组相对策略优化（GRPO）更新辅导模型。在BigMath模拟辅导实验中，调整奖励权重可在解题成功率与答案泄露之间形成不同取舍。［[35](https://aclanthology.org/2025.emnlp-main.15/)］

除即时答疑外，学习支持还需依据学生的学习记录选择后续资源并安排任务顺序。资源推荐与学习规划因此需要先估计阅读偏好或知识掌握情况，再将这些信息用于材料排序与路径决策。针对交互记录不足的情况，图推荐与属性特征学习分别利用借阅关系和资源元数据估计需求。GDNN针对思政相关图书，将图神经网络推荐与基于属性的深度神经网络匹配组成双分支结构：有借阅记录时，通过用户—图书图上的信息传播和潜在正样本挖掘推荐资源；缺少记录时，通过读者属性与图书元数据的特征表示进行匹配。在其借阅测试中，图推荐分支的Recall@20较LightGCN相对提高约10%，但作者指出该模型尚未刻画阅读兴趣的动态变化。［[12](https://www.mdpi.com/2079-9292/15/5/1086)］除阅读偏好外，练习安排还需了解知识掌握情况。知识追踪据此将题目、知识点和作答结果组织为学习序列，预测后续作答表现。AKT以随交互距离衰减的注意力处理历史记录并表示题目差异，simpleKT则采用题目差异表示和普通点积注意力，为练习安排提供知识掌握方面的参考。［[13](https://kdd.org/kdd2020/accepted-papers/view/context-aware-attentive-knowledge-tracing.html)、[14](https://dblp.org/rec/conf/iclr/0001L0H023)］对连续学习过程中的资源选择，Song等采用深度强化学习算法Soft Actor-Critic（SAC），以学习行为和资源特征构造状态，将资源选择作为动作，依据即时交互及后续学习反馈更新推荐策略；［[15](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin在模拟教学环境中，将知识图谱、图注意力网络与多智能体强化学习结合，以图谱及学习记录构造状态表示，通过QMIX协调教学策略、路径规划与评价三个智能体。［[11](https://www.nature.com/articles/s41598-026-65359-x)］图推荐利用用户—资源关系估计偏好，知识追踪利用作答序列估计知识状态，强化学习则将反馈引入后续选择；方法差异体现为学习者信息的表示及其参与决策的方式。

在知识解释与个别化学习指导之外，情境互动与讨论支持进一步关注学生如何比较不同立场并说明判断依据。其技术问题是如何围绕议题设置角色、组织不同视角的回应，并将模型对话纳入课堂研讨。角色提示将讨论立场与交互要求写入模型输入，再由教师组织学生质疑和回应。黄志芳等在高校思政课中采用提示词设计与角色扮演，让AI提出支持和反驳意见，参与讨论及模拟答辩；教师结合学习者画像和对话反馈调整分组、探究任务与追问安排。［[30](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］其中，角色设置用于产生不同视角的回应，学习者信息和交互反馈则供教师调整讨论的组织方式，将模型对话与课堂中的价值辨析活动衔接起来。

除在对话中比较观点外，学生还需通过叙事文本和项目作品表达对主题的理解。主题创作与表达支持由此涉及如何组织内容、检查论证并完成跨媒介制作，相关方法分别采用基于提示词的文本生成、论证挖掘和多模态素材生成，辅助构思与修订。Storyfier采用基于提示词的文本生成，将目标词纳入故事生成要求，在英语词汇学习中提供按需续写和局部填充；［[26](https://doi.org/10.1145/3586183.3606786)］ArgueTutor将论证挖掘与对话管理结合，利用BERT进行论证成分分类，识别文本中的主张与论据，再配合对话意图识别提供论证解释和修改建议。在德语同伴评阅写作实验中，使用该系统的学生形成了比静态写作工具组论证质量更好的文本。［[29](https://doi.org/10.1145/3411764.3445781)］当主题表达扩展到交互作品时，素材生成还需与学生的筛选、整合和修改配合。罗颖等在艺术编程课程中结合图像生成、文本生成和代码生成，分别利用Stable Diffusion制作视觉素材、ChatGPT辅助叙事、Copilot辅助编程，通过主题解构与创意构思明确叙事和视觉要求，再由学生将生成素材整合为汉服科普与虚拟体验作品。［[22](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要将知识运用、论证结构等任务要求表示为评分维度，并将成果分析用于生成修改建议。对于缺少唯一标准答案的作文和反思，相关研究通过分项评分、评分标准修订和反馈训练，使评价依据与反馈内容对应到具体文本。MTS采用基于大语言模型提示的多维分项评分，把写作能力拆分为不同维度，生成分项标准后分轮评分并汇总；在ASAP作文数据上，Llama2-13B-chat的评分一致性指标QWK由直接提示的0.205提高至0.560。［[18](https://aclanthology.org/2024.findings-emnlp.10/)］Reflect-and-Revise通过误差反馈迭代优化评分标准，根据模型评分与人工标签的差异归纳错误模式，再将修订后的标准用于后续评分。［[19](https://aclanthology.org/2026.conll-main.47/)］除给出分数外，学习反馈还需帮助学生修改作品。PROF结合学生模拟与偏好优化，利用经济学课程的初稿、同伴反馈与修订稿训练学生模拟器，比较不同反馈引出的模拟修订质量，构造偏好对，再通过直接偏好优化（DPO）训练反馈生成器，使反馈模型的训练与修订结果联系起来。［[27](https://aclanthology.org/2024.emnlp-main.928/)］Zhou的外语课程实践则采用人机协同反馈，将初稿、模型反馈、学生自主修改和师生共同评阅连接起来，呈现反馈在教学中的使用流程。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］评分分解和标准修订主要改变判断依据，反馈训练则利用修订结果优化修改建议，分别从评价标准和修订效果出发分析学习成果。

当学习表现分析从单次作品扩展到跨阶段记录时，还需要识别不同知识点的掌握差异，并综合反思与学习行为形成学情判断。以作答记录为对象的认知诊断，将题目与知识点的对应关系及正误记录用于掌握估计；面向反思文本的语义分析则提取价值主题与理解深度。对于前一类问题，ORCDF采用图卷积与一致性正则化改进认知诊断：根据题目—知识点对应矩阵和作答记录构建学生、题目与知识点之间的图，按答对、答错关系分别聚合信息，并对随机翻转作答边前后的表示施加一致性约束，减轻猜测与失误的干扰。该方法在Assist17、EdNet-1等数据上提高了作答预测性能及诊断结果与答题表现的一致性。［[36](https://doi.org/10.1145/3637528.3671988)］对于章节反思等文本，Tao等将大语言模型语义分析与关联规则挖掘结合，利用GPT-4分析章节反思中的国家认同、社会责任和科学精神等维度及理解深度，再采用FP-Growth挖掘关联规则，将反思、学习行为和测验信息用于动态学生画像及教学决策支持。［[31](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等构建基于智能体的课程思政评价系统，按多源数据采集、语义分析、价值判断和个性化反馈四层组织评价流程，结合学习材料与过程表现生成个人反馈报告和班级看板。［[32](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］认知诊断估计知识点掌握情况，反思语义分析提供主题与理解深度信息，关联规则挖掘联系不同学习表现，报告与看板则将分析结果组织为个体或班级反馈。

除面向学生的学习表现分析外，教学改进还需整理学生对课程内容、讲解方式与学习过程的意见。一条评论可能同时评价不同教学要素，因而既需要概括整体情感倾向，也需要识别各项意见的评价对象。围绕这两种分析粒度，相关研究分别采用整体情感分类与方面级情感分析。Zhang和Qin采用词向量与CNN-LSTM情感分类模型，以Word2Vec表示在线思政课程评论，结合卷积神经网络（CNN）提取局部特征、长短期记忆网络（LSTM）处理序列信息，识别整条评论的情感倾向；［[16](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］ACR-Net采用方面级情感分析，利用大语言模型提取评论涉及的教学方面，联合表示情感与立场，并通过词级加权和反思校准调整预测。［[17](https://doi.org/10.4018/IJDWM.402700)］整体分类汇总评论倾向，方面级分析将意见对应到具体教学内容与环节，分别用于概括体验反馈和定位教学问题。相关系统的技术性能、内容质量与教育效果如何评价，将在后文评价体系中展开。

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

