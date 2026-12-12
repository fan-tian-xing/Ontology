# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的应用任务。这些任务的实现还涉及课程知识的组织、教学内容的生成、师生交互与学习表现分析等技术问题。专业背景、育人目标和教学情境既影响材料选择，也参与提示设计、模型训练和反馈组织。同一教育任务可以由多种方法共同完成，例如答疑结合知识检索与语言生成，资源推荐结合学习记录分析与内容选择。本章沿用前文教学设计、资源开发、教学与育人支持、学习分析与评价四类任务，结合代表性研究说明不同方法的技术机制、领域适配方式与验证结果。

## 1 教学设计任务的实现方法

教学设计的核心问题是将宏观育人要求落实到单元与课时，并使目标、教学内容和课堂活动与学生基础相匹配。具体设计既要说明学生应掌握哪些知识、形成哪些能力，也要确定价值目标通过何种内容和活动体现。围绕这一问题，相关研究将课程主题、培养要求、学习对象和输出格式写入结构化提示，并借助教学理论组织目标与活动。Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，再组织讨论和写作活动，将文化自信、社会责任等要求落实到单元设计。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］LessonPlanner将布鲁姆分类与加涅九大教学事件纳入提示，先确定教学目标，再生成教案框架，并结合当前环节和教师选定材料补充内容。其用户研究显示，与直接使用ChatGPT相比，该系统提高了教案总体质量并减轻备课负担；研究同时发现，部分生成内容与学生已有知识不符。［[23](https://doi.org/10.1145/3654777.3676390)］

完整教学方案包含讲解、例题和活动等多项内容，初步生成后还需要依据教学要求检查并修订。相关系统将评价与修改纳入方案形成过程，利用学习者信息确定检查重点，再根据反馈调整具体内容。EduPlanner以Skill-Tree描述学习者能力，设置评价、优化和问题分析三个智能体，分别检查方案、修订讲解与例题、补充易错点，并根据反馈继续修改。［[25](https://doi.org/10.1109/TLT.2025.3561332)］这一实现把学习者信息和分项检查用于教学设计，使模型生成之后的评价与修订成为方案形成的一部分。LessonPlanner则通过可编辑的教案环节与多轮交互，由教师选择需要补充或调整的内容。［[23](https://doi.org/10.1145/3654777.3676390)］两项研究均支持方案修订，具体实现分别侧重智能体之间的反馈和教师对生成过程的直接控制。

专业课程中的思政教学设计还面临知识点与育人内容如何建立联系的问题。课程中的价值切入点需要结合专业概念、案例和教学目标加以说明，才能转化为具体的讲解或活动安排。相关研究因此引入知识图谱、材料检索和多智能体协作，组织知识关系，并对材料之间的联系进行分析与审查。公衍超等以TPACK为框架，通过学科内容与思政知识智能体协作提取知识节点，结合价值观图谱开展课程规划和活动设计。［[5](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］LitLinker在小学文学跨学科教学中，先从情境库检索与阅读材料有关的情境，再由情境分析、文本分析、文本审查和总结等角色协作，生成材料关联解释与教学活动，教师可以查看、追问和修改分析结果。［[24](https://doi.org/10.1145/3706598.3714111)］这些研究将知识关系、具体材料和内容审查引入教学设计，分别用于呈现专业知识与思政要素的联系，以及解释跨学科材料如何共同服务教学主题。

## 2 资源开发任务的实现方法

思政教材、专业教案与红色史料较为分散，教师选用材料时需要识别其中的课程知识，并了解材料之间的关系及其所属主题。知识资源整理与匹配因而涉及两个相互联系的问题：从文本中提取哪些课程相关信息，以及如何将这些信息组织为可查询、可筛选的资源。现有研究通过实体识别提取知识要素，利用知识图谱保留人物、事件和概念关系，并结合语义特征开展资源分类。Gui和Sun利用Qwen生成中间推理信息，通过多视角知识蒸馏训练较小模型，识别课程思政材料中的课程、知识点和思政要素等实体。［[1](https://doi.org/10.4018/IJKM.372672)］在知识组织方面，杨思航等将百年党史大事记结构化并存入Neo4j，保留人物、事件及其关系；［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］Chen结合BERT-wwm语义特征与模糊聚类，引入教学相关性权重，对红色文化资源分类。［[21](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］上述方法分别完成知识要素抽取、关系组织和主题归类，为资源查询与素材选用提供支持。

教学内容生成与改编需要依据教材、政策和案例表述知识，同时符合课程主题与教学要求。技术实现因而需要解决领域材料如何参与生成，以及模型如何按照领域示范组织回答的问题。检索增强生成（RAG）通过检索外部材料，为模型生成提供依据，Lewis等的研究将文档检索与生成模型相结合。［[3](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］在具体思政应用中，Xu构建教材、政策与就业指导知识库，根据问题意图选择检索范围，融合BM25与稠密检索，再将材料与问题共同输入生成模型，同时利用LoRA微调ChatGLM3-6B。在500题测试中，该系统的回答准确率为89.4%，基础模型为71.2%。［[4](https://www.nature.com/articles/s41598-026-66721-9)］这一系统同时采用知识检索与领域微调：检索过程提供当前回答所需的材料，微调过程利用领域问答样本训练模型。

生成内容有材料来源，并不意味着其中每项表述都得到材料支持；在课程思政案例中，还需要检查专业知识与思政要素的衔接。围绕这些问题，研究将材料相关性、证据支持、逻辑自洽性和语义衔接性等要求纳入生成与审核过程，使质量检查能够对应到具体内容。Self-RAG用特殊标记表示是否需要检索、材料是否相关及生成内容是否得到材料支持，训练模型在生成过程中预测这些标记并选择内容，在开放域问答与长文本实验中改善了事实性和引用质量。［[28](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf)］在课程思政素材生成中，CF-IPG依据认知流畅性，按“引入案例—知识链接—思政升华”组织案例，由逻辑自洽性与语义衔接性两个判别器协同优化生成；［[6](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等依据价值同构性生成医学课程案例，再由判别器评价案例与思政要素内涵的契合度。［[7](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］这些研究分别将材料对生成内容的支持、案例的逻辑与语义衔接，以及专业情境与价值内涵的联系，转化为生成过程中的检查内容。

当教学主题通过人物叙事、图像或交互作品呈现时，资源开发还涉及不同媒介内容的配合。文字构思、视觉素材和程序功能需要围绕同一主题完成，再由师生组织成可使用的作品。相关实践因而结合语言模型、视觉生成和代码辅助工具，支持不同环节的制作。罗颖等在艺术编程课程中，利用Stable Diffusion生成视觉素材、ChatGPT辅助叙事、Copilot辅助代码，由学生筛选和整合为汉服科普与虚拟体验作品。［[22](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］这一实践将主题解构、创意构思与技术实现联系起来，说明文本、图像和代码辅助如何参与多模态素材制作，也与前文的主题创作与表达支持相衔接。

## 3 教学与育人支持任务的实现方法

教学与育人支持既要回应学生的当前问题，也要随学习进展提供解释与反馈。对于知识答疑，核心问题是将自然语言提问与课程中的可靠知识联系起来，并据此组织解释。相关研究通过问句解析与知识检索获取回答材料，采用图谱查询或结合生成模型形成回答，同时将可处理的教学材料扩展到课程视频。杨思航等将党史问句分类与解析结果转化为Neo4j查询，返回相应人物、事件及关系信息；Xu则将检索材料与学生提问共同输入模型，生成与思政及就业问题相关的解释。［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)、[4](https://www.nature.com/articles/s41598-026-66721-9)］对于课程视频，EduVidQA构建视频问答数据，并通过多模态微调生成基于视频内容的长回答，将教学材料的处理范围扩展到视频。［[9](https://aclanthology.org/2025.emnlp-main.1760/)］这些实现根据所处理材料的形式，分别利用结构化知识、文本资料与视频信息组织回答。

教学对话的要求不仅是解答问题，还包括依据学生回应决定何时解释、提问或要求其重新思考。为使模型学习这些教学行为，相关研究将问题、学生错误和教师引导组织为示范对话，再通过微调调整辅导模型的回应方式。SocraticLM通过“指导者—教师—学生”流程构建数学教学对话，使模型学习分步提问与引导；［[8](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html)］MathDial由真人教师与模拟常见错误的模型学生对话，通过教学动作标注记录引导方式，再利用这些数据训练辅导模型。其交互实验显示，与直接提示的大模型相比，微调模型在保持相近模拟学生解题成功率的同时，减少了直接告知答案的情况；作者也指出，模型模拟的学生困惑可能存在代表不足或过度代表的问题。［[10](https://aclanthology.org/2023.findings-emnlp.372/)］在高校思政课中，黄志芳等采用提示和角色设置，让AI提出支持与反驳意见、参与模拟答辩，并结合学习者画像和对话反馈调整分组、探究任务与追问安排。［[30](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］这些研究从教学对话训练和课堂交互设计两个层面，将提问、反驳和反馈纳入学习过程。

资源推荐需要从学习记录中识别学生需求，同时处理交互记录不足和学习过程中需求变化的问题。相关研究将历史交互、读者属性及资源特征用于材料匹配，并将后续学习反馈用于推荐策略调整。GDNN针对思政相关图书采用双分支结构：有借阅记录时，通过用户—图书图上的信息传播与潜在正样本挖掘进行推荐；缺少记录时，结合读者属性与图书元数据完成匹配。在其借阅测试中，图推荐分支的Recall@20较LightGCN相对提高约10%；作者同时指出，该模型尚未刻画阅读兴趣的动态变化。［[12](https://www.mdpi.com/2079-9292/15/5/1086)］强化学习方法将学习过程中的反馈用于推荐策略调整。Song等采用Soft Actor-Critic（SAC），根据学习行为和资源特征选择内容，并依据后续反馈更新策略；［[15](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin在模拟教学环境中，利用知识图谱与图注意力表示学习状态，通过QMIX协调教学策略、路径规划和评价三个智能体。［[11](https://www.nature.com/articles/s41598-026-65359-x)］两项研究分别把资源选择和教学路径安排作为连续决策处理。

学习规划中的练习安排还需要了解学生在连续学习中的知识掌握变化，以及题目差异和历史作答对后续表现的影响。知识追踪将题目、知识点与作答结果组织为学习序列，通过建模历史交互预测后续作答表现，为判断学习情况提供依据。AKT通过随交互距离衰减的注意力处理历史记录，同时表示题目差异；simpleKT采用题目差异表示和普通点积注意力，作为知识追踪的简洁基线。［[13](https://kdd.org/kdd2020/accepted-papers/view/context-aware-attentive-knowledge-tracing.html)、[14](https://dblp.org/rec/conf/iclr/0001L0H023)］与借阅偏好和资源交互记录相比，这些方法利用题目、知识点及作答结果描述学习情况，为后续练习安排提供知识掌握方面的参考。

主题创作与表达支持需要同时处理构思和修改：学生既要围绕任务形成叙事与素材，也要检查观点是否有论据支持、文字是否表达清楚。相应方法将内容生成与学生的写作要求联系起来，或分析已有草稿中的表达结构，提供可用于继续创作和修订的帮助。Storyfier把目标词纳入故事生成要求，在英语词汇学习中提供按需续写与局部填充；［[26](https://doi.org/10.1145/3586183.3606786)］ArgueTutor利用BERT识别文本中的主张与论据，配合对话意图识别提供论证解释和修改建议。在德语同伴评阅写作实验中，使用该系统的学生形成了比静态写作工具组论证质量更好的文本。［[29](https://doi.org/10.1145/3411764.3445781)］两项研究分别通过提供创作内容和分析草稿中的论证成分，支持学生形成和修订表达。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要考察学生如何运用知识、组织论证和完成任务，而开放式作业、反思与讨论往往没有唯一标准答案。自动评分因此需要将整体任务要求细化为具体维度与分项标准，使模型能够依据明确要求判断表现。相关研究从评分过程和评分依据入手，分别通过分项判断、结果汇总和标准修订改善评分一致性。MTS将写作能力拆分为不同维度，生成分项标准后分轮评分并汇总；在ASAP作文数据上，Llama2-13B-chat的评分一致性指标QWK由直接提示的0.205提高至0.560。［[18](https://aclanthology.org/2024.findings-emnlp.10/)］Reflect-and-Revise则根据模型评分与人工标签的差异归纳错误模式，反复修订评分标准。［[19](https://aclanthology.org/2026.conll-main.47/)］两项研究分别从评分任务分解和评分标准修订入手，改善模型与人工评分的一致性，其验证对象均为作文评分。

学习反馈还需要将成果分析转化为具体修改建议，并考察学生能否据此完善作品。围绕这一要求，研究将初稿、反馈和修订稿联系起来，既用于训练反馈生成模型，也用于组织学生修改与师生评阅，使反馈进入作品完善的过程。PROF面向经济学课程写作，利用初稿、同伴反馈和修订稿训练学生模拟器，再比较不同反馈引出的模拟修订质量，构造偏好对，并通过直接偏好优化（DPO）训练反馈生成器。［[27](https://aclanthology.org/2024.emnlp-main.928/)］该方法将反馈引出的修订结果用于模型训练。Zhou的外语课程实践则将初稿、模型反馈、学生自主修改和师生共同评阅联系起来，展示模型反馈、学生修改与师生评阅相结合的教学流程。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］前者研究反馈模型的训练，后者组织学生与教师使用反馈，分别呈现了反馈生成和教学使用的具体实现。

课程评论可能同时涉及教学内容、教师讲解和学习体验，同一条评论中也可能包含针对不同方面的意见。学习体验与教学质量分析因而既需要概括整体评价倾向，也需要识别意见具体指向哪些教学要素。相关研究据此开展评论情感分类和方面级分析，为教师汇总体验反馈和定位教学问题提供支持。在评论整体层面，Zhang和Qin以Word2Vec表示在线思政课程评论，结合CNN提取局部特征、LSTM处理序列信息，识别情感倾向；［[16](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］方面级分析则将评价对应到具体教学要素。ACR-Net利用大模型提取方面语义，联合表示情感与立场，并通过词级加权和反思校准调整预测。［[17](https://doi.org/10.4018/IJDWM.402700)］整体情感分类用于概括评论倾向，方面级分析用于整理一条评论中针对不同内容的意见，分析粒度与其反馈用途相对应。

教师了解学生的学习情况，还需要联系不同阶段的反思、作答和学习行为。综合学情诊断因此关注分散记录如何共同用于描述学习表现，以及分析结果如何形成个人或班级层面的反馈。相关研究将文本语义分析与学习过程信息结合，以学习者画像、个人报告和班级看板呈现分析结果。Tao等利用GPT-4分析章节反思，并结合FP-Growth关联规则挖掘，将反思、学习行为和测验信息用于动态学生画像及教学决策支持。［[31](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等按多源数据采集、语义分析、价值判断和个性化反馈四层组织评价流程，结合学习材料与过程表现生成个人反馈报告和班级看板。［[32](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］这些研究将文本分析与学习过程信息共同用于学情诊断，并以画像、报告等形式支持学习表现反馈和后续教学调整。相关系统的评价维度与具体评价方法将在后文讨论。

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

