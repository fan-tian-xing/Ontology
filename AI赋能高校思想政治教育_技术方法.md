# AI赋能高校思想政治教育的技术方法

前文从教育活动出发梳理了AI在高校思政教育中的应用任务。这些任务的实现还涉及课程知识的组织、教学内容的生成、师生交互与学习表现分析等技术问题。专业背景、育人目标和教学情境既影响材料选择，也参与提示设计、模型训练和反馈组织。同一教育任务可以由多种方法共同完成，例如答疑结合知识检索与语言生成，资源推荐结合学习记录分析与内容选择。本章沿用前文教学设计、资源开发、教学与育人支持、学习分析与评价四类任务，结合代表性研究说明不同方法的技术机制、领域适配方式与验证结果。

## 1 教学设计任务的实现方法

教学设计需要将宏观育人要求落实到单元与课时，并使教学目标、内容与活动适应学生基础。围绕这一问题，结构化提示将课程主题、培养要求、学习对象与输出格式纳入模型输入，教学理论则用于组织目标和活动。Zhou在外语课程中依据单元主题与人才培养要求生成思政目标，并安排讨论和写作活动，使文化自信、社会责任等要求落实到单元设计。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］LessonPlanner将布鲁姆分类与加涅九大教学事件纳入提示，先确定目标，再生成教案框架，并结合教师选定材料补充内容。在12名参与者的对照研究中，教案质量总分均值由ChatGPT条件下的26.33提高至32.25（六项指标，满分42分），主观心理负荷由4.58降至2.75（7分量表，分值越低表示负荷越小）。但专家访谈发现，生成材料有时引用学生尚未学习的知识，作者将其与输入中的已有知识描述过于简略联系起来，并建议补充课程知识图谱。［[23](https://doi.org/10.1145/3654777.3676390)］这表明，教案结构的改善仍需与学情适配配合：系统应将学生已有知识和课程先后关系纳入生成依据，避免把尚未学习的内容作为教学前提。

专业课程中的思政教学设计还需要说明知识点与育人内容如何联系，才能将价值切入点转化为具体讲解或活动。公衍超等在“视频压缩通信”课程中以TPACK为框架，通过学科内容与思政知识智能体协作提取知识节点，结合价值观图谱开展课程规划和活动设计。［[5](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=WJFZ202512022)］LitLinker在小学文学跨学科教学中，从情境库检索与阅读材料有关的情境，再由情境分析、文本分析、文本审查和总结等角色协作，生成材料关联解释与教学活动，教师可以查看、追问和修改结果。［[24](https://doi.org/10.1145/3706598.3714111)］两项研究都将知识关系与材料分析用于内容融合，但前者围绕专业知识与思政要素组织联系，后者依据具体阅读材料解释跨学科情境，体现了课程内容对关联分析的不同要求。

教学方案形成后，对讲解、例题和活动的检查与修订同样影响设计结果。EduPlanner面向数学教学方案生成，以Skill-Tree描述学习者能力，设置评价、优化和问题分析三个智能体，分别检查方案、修订讲解与例题、补充易错点，并根据反馈继续修改。［[25](https://doi.org/10.1109/TLT.2025.3561332)］LessonPlanner则通过可编辑的教案环节和多轮交互，由教师选择需要补充或调整的内容。［[23](https://doi.org/10.1145/3654777.3676390)］这两种实现分别将智能体之间的反馈和教师的直接修改纳入方案生成过程，使教学设计从初步内容生成延伸到依据要求持续修订。

## 2 资源开发任务的实现方法

思政教材、专业教案与红色史料较为分散，知识资源整理与匹配需要识别其中的课程信息，并将材料组织为可查询、可筛选的资源。相关研究据此开展知识抽取、知识图谱构建和语义分类。Gui和Sun利用Qwen生成中间推理信息，从特征、内容和输出分布三个层面进行知识蒸馏，训练较小模型，识别课程思政材料中的课程、知识点和思政要素等实体。［[1](https://doi.org/10.4018/IJKM.372672)］杨思航等将百年党史大事记结构化并存入Neo4j，保留人物、事件及其关系；［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)］Chen结合BERT-wwm语义特征、模糊聚类和教学相关性权重，对红色文化资源分类。［[21](https://www.atlantis-press.com/proceedings/isemss-25/126015549)］这些方法分别从知识要素、实体关系和主题类别组织材料，为资源查询与素材选用提供支持。

教学内容生成与改编不仅需要调用领域材料，还需要检查生成表述的事实依据及专业知识与思政要素的衔接。检索增强生成（RAG）将外部文档检索与语言生成结合，为模型提供材料依据；［[3](https://papers.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)］Xu的思政与就业咨询系统根据问题意图选择知识范围，融合BM25与稠密检索，并利用LoRA微调ChatGLM3-6B，在500题测试中达到89.4%的回答准确率，基础模型为71.2%。［[4](https://www.nature.com/articles/s41598-026-66721-9)］检索与微调在该系统中分别承担材料提供和领域示范学习，生成内容的检查则涉及不同要求：Self-RAG以特殊标记表示检索需求、材料相关性和证据支持程度，通过训练使模型在生成中预测这些标记并选择内容，在开放域问答与长文本实验中改善事实性和引用质量；［[28](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf)］CF-IPG依据认知流畅性，按“引入案例—知识链接—思政升华”组织案例，由逻辑自洽性与语义衔接性两个判别器协同优化生成；［[6](https://www.arocmag.cn/abs/2025.09.0366)］李露琪等则依据价值同构性生成医学课程案例，再由判别器评价案例与思政要素内涵的契合度。［[7](https://www.yxxxx.ac.cn/yxxxx/article/abstract/20260702)］前述研究将证据支持、逻辑衔接与价值内涵的联系分别落实为检查内容，使生成质量的处理对应到具体教学要求。

当教学主题通过叙事、图像或交互作品呈现时，资源开发还需要组织不同媒介的内容。罗颖等在艺术编程课程中利用Stable Diffusion生成视觉素材、ChatGPT辅助叙事、Copilot辅助代码，通过主题解构与创意构思明确叙事和视觉要求，由学生将生成素材筛选、整合为汉服科普与虚拟体验作品。［[22](https://cnki.istiz.org.cn/kcms/detail/detailall.aspx?dbcode=CJFD&dbname=CJFD2025&filename=jcgs202506022)］这一实践围绕共同主题，将文字构思、视觉生成与程序实现用于不同制作环节，再通过作品整合形成相互配合的教学素材，也与学生的主题创作与表达支持相衔接。

## 3 教学与育人支持任务的实现方法

教学与育人支持既要为学生的问题提供知识依据，也要根据其回应组织解释、提问和讨论。知识增强问答通过图谱查询或检索生成获取回答材料，杨思航等将党史问句解析为Neo4j查询，Xu则将检索文本与问题共同输入模型形成解释；［[2](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=QBTS202502006)、[4](https://www.nature.com/articles/s41598-026-66721-9)］EduVidQA利用课程视频问答数据与多模态微调，将回答依据扩展到视频内容。［[9](https://aclanthology.org/2025.emnlp-main.1760/)］教学引导则通过示范对话训练模型回应：SocraticLM以“指导者—教师—学生”流程构建数学教学对话，学习分步提问；［[8](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html)］MathDial由真人教师与模拟常见错误的模型学生对话，以教学动作标注记录引导方式，再训练辅导模型。其交互实验中，微调模型在达到与直接提示的大模型相近的模拟学生解题成功率时，较少直接告知答案；但作者也指出，模拟学生困惑可能存在代表不足或过度代表。［[10](https://aclanthology.org/2023.findings-emnlp.372/)］这一问题说明，对话示范的教学行为之外，还需关注模拟错误是否反映实际学习困难。在高校思政课中，黄志芳等采用提示和角色设置，让AI提出支持与反驳意见、参与模拟答辩，并依据学习者画像和对话反馈调整分组、探究任务与追问安排，将语言交互进一步用于课堂讨论。［[30](https://zdjy.cbpt.cnki.net/portal/journal/portal/client/paper/17db674ff23c7ca4ac62f1acac4eb307)］

资源推荐与学习规划需要依据学生的学习记录选择材料，并估计知识掌握与需求的变化。GDNN针对思政相关图书采用双分支结构：有借阅记录时，通过用户—图书图上的信息传播和潜在正样本挖掘推荐资源；缺少记录时，结合读者属性与图书元数据匹配。在其借阅测试中，图推荐分支的Recall@20较LightGCN相对提高约10%，但作者指出该模型尚未刻画阅读兴趣的动态变化。［[12](https://www.mdpi.com/2079-9292/15/5/1086)］对于知识掌握，知识追踪将题目、知识点和作答结果组织为学习序列，预测后续作答表现。AKT以随交互距离衰减的注意力处理历史记录并表示题目差异，simpleKT则采用题目差异表示和普通点积注意力，为练习安排提供知识掌握方面的参考。［[13](https://kdd.org/kdd2020/accepted-papers/view/context-aware-attentive-knowledge-tracing.html)、[14](https://dblp.org/rec/conf/iclr/0001L0H023)］对连续学习过程中的资源选择，Song等采用Soft Actor-Critic（SAC），以学习行为和资源特征构造状态，将资源选择作为动作，依据即时交互及后续学习反馈更新推荐策略；［[15](https://www.nature.com/articles/s41598-026-63860-x_reference.pdf)］Yin在模拟教学环境中，以知识图谱与图注意力表示状态，通过QMIX协调教学策略、路径规划与评价三个智能体。［[11](https://www.nature.com/articles/s41598-026-65359-x)］上述研究分别利用借阅偏好、作答记录和过程反馈提供个性化支持，其中推荐匹配、知识状态估计与连续决策承担不同作用。

主题创作与表达支持需要同时处理构思和修改，使学生既能形成叙事与素材，也能检查观点及其论据。Storyfier把目标词纳入故事生成要求，在英语词汇学习中提供按需续写和局部填充；［[26](https://doi.org/10.1145/3586183.3606786)］ArgueTutor利用BERT识别文本中的主张与论据，配合对话意图识别提供论证解释和修改建议。在德语同伴评阅写作实验中，使用该系统的学生形成了比静态写作工具组论证质量更好的文本。［[29](https://doi.org/10.1145/3411764.3445781)］两项研究分别将生成要求落实到目标词和故事内容，将表达分析落实到论证成分，为继续创作和针对草稿修订提供具体帮助。

## 4 学习分析与评价任务的实现方法

学习表现分析与反馈需要考察知识运用、论证和任务完成情况，而开放式作业与反思往往没有唯一标准答案，因此需要将任务要求转化为具体评分依据。MTS把写作能力拆分为不同维度，生成分项标准后分轮评分并汇总；在ASAP作文数据上，Llama2-13B-chat的评分一致性指标QWK由直接提示的0.205提高至0.560。［[18](https://aclanthology.org/2024.findings-emnlp.10/)］Reflect-and-Revise根据模型评分与人工标签的差异归纳错误模式，反复修订评分标准。［[19](https://aclanthology.org/2026.conll-main.47/)］除给出分数外，学习反馈还需帮助学生修改作品。PROF利用经济学课程的初稿、同伴反馈与修订稿训练学生模拟器，比较不同反馈引出的模拟修订质量，构造偏好对，再通过直接偏好优化（DPO）训练反馈生成器，使反馈模型的训练与修订结果联系起来。［[27](https://aclanthology.org/2024.emnlp-main.928/)］Zhou的外语课程实践则将初稿、模型反馈、学生自主修改和师生共同评阅连接起来，呈现反馈在教学中的使用流程。［[20](https://www.scirp.org/journal/paperinformation?paperid=141890)］这些研究从分项评分、标准修订和反馈生成处理学习成果，验证对象与输出用途各有区别。

综合学情诊断进一步关注不同阶段的反思、作答和学习行为如何共同用于描述学习表现，并形成个人或班级反馈。Tao等利用GPT-4分析章节反思中的国家认同、社会责任和科学精神等维度及理解深度，结合FP-Growth关联规则挖掘，将反思、学习行为和测验信息用于动态学生画像及教学决策支持。［[31](https://doi.org/10.1109/IDSAC70973.2026.11650688)］苻玲美等按多源数据采集、语义分析、价值判断和个性化反馈四层组织评价流程，结合学习材料与过程表现生成个人反馈报告和班级看板。［[32](https://jsafc.dps.qikan.cn/pc/maga/text-read?id=dnjl20262435)］这些实现将文本分析与过程记录共同用于学情诊断，并以画像和报告呈现结果，为学习表现反馈和后续教学调整提供依据。

学习体验与教学质量分析主要处理学生对教学内容、讲解方式和学习过程的意见。一条评论可能包含针对不同方面的评价，因此需要同时概括整体倾向并识别意见所指向的教学要素。Zhang和Qin以Word2Vec表示在线思政课程评论，结合CNN提取局部特征、LSTM处理序列信息，识别整条评论的情感倾向；［[16](https://thesai.org/Downloads/Volume13No11/Paper_19-Research_on_Sentiment_Analysis_Algorithm_for_Comments.pdf)］ACR-Net利用大模型提取方面语义，联合表示情感与立场，并通过词级加权和反思校准调整预测。［[17](https://doi.org/10.4018/IJDWM.402700)］整体分类用于汇总评论倾向，方面级分析则将意见对应到具体内容与教学环节，使体验反馈能够用于问题定位。本节讨论AI分析学生学习与教学反馈的实现方法，相关系统的评价维度与具体评价方法将在后文讨论。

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

