---
# Leave the homepage title empty to use the site title
title:
date: 2025-06-16
type: landing

sections:
  - block: hero
    id: home
    content:
      title: |
        Introduction 
      image:
        filename: new_logo.png
      text: |
        <br>

        Welcome to the Formal Methods and Intelligent Design Laboratory (**FORMiND Lab**), led by Dr. Min LI. Established in June 2025, FORMiND Lab is affiliated with both [NCTIEDA](https://www.nctieda.com/) and [the School of Integrated Circuits at Southeast University](https://ic.seu.edu.cn/); our research group is primarily based in Nanjing and Shenzhen, China.


        FORMiND Lab prioritizes **solid end-to-end improvements** in hardware design and verification, moving beyond paper/胶片-only "breakthroughs". Ultimately, our goal is to empower China's domestic hardware formal verification tools (with design considerations to follow) to achieve global leadership. 
  
  - block: news
    id: news
    content:
      title: News
      subtitle: ''
      items:
        - text: |-
            **Dec. 2026**: 🎉 We are delighted to have successfully completed our project with HiSilicon. We sincerely thank the HiSilicon hardware formal team for the collaboration and look forward to working together again in the future!
        - text: |-
            **Nov. 2026**: 🎉 Four papers have been accepted to **DATE 2027**: two from FORMiND Lab and two from collaborations with Prof. Qiang Xu and Prof. Hao Yan. Congratulations to all co-authors! We’ll release the code for our own bug hunter and datapath verifier later.
        - text: |-
            **Aug. 2026**: 🎉Our project *"Research on Hardware Formal Verification Across Abstraction Levels for Complex Datapaths"* has been funded by the **NSFC Young Scientists Fund C Class** (国家自然科学基金青年科学基金C类). 🎉We are also honored to have contributed as a co-author to the work led by the CURE Lab, which received the **Best Paper Award at DAC 2026**. Congratulations to **Jiaying** and all collaborators!
        - text: |-
            **Aug. 2026**: 🎉We are delighted to welcome **Shenghu Han** and **Yusen Mo** as Ph.D. students, and **Zixiang Fu**, **Yubin Jin**, **Zihan Ming**, **Yiting Yang**, and **Huitong Zhang** as master's students. All seven joined FORMiND Lab in 2026.
        - text: |-
            **May 2026**: 🎉We are pleased to share that our paper has been accepted to **IWLS 2026**. This work represents the first project independently led by FORMiND Lab members, showcasing the growing strength of our young research team. Warm congratulations to **Xudong** and **Yusen** on this accomplishment.
        - text: |-
            **Mar. 2026**: 🎉1x**DAC** and 1x**FSE-TD**, congratulations to Jiaying.
        - text: |-
            **Jan. 2026**: 🎉1x**ICLR** and 1x**TCAD**, many thanks for all co-authors. We officially launched a collaboration with the HiSilicon Formal Verification Group, aiming to develop efficient word-level solvers and a bug-hunting framework for multi-property hardware verification. We are also delighted to welcome **Shenghu Han**, **Yusen Mo**, **Yiting Yang** and **Zixiang Fu**, who will join the FORMiND Lab in Fall 2026. In addition, we have three openings for Master’s candidates in 2026, and interested students are warmly encouraged to contact us via email.
        - text: |-
            **Dec. 2025**: We have open‑sourced **EquivFusion**, a verification toolchain built on CIRCT. The main contributors are Mengxia, Baoqi, Jiaying and Min.
        - text: |-
            **Sept. 2025**:  🎉One paper (Dependency Matters: Enhancing LLM Reasoning with Explicit Knowledge Grounding) has been accepted by NeurIPS 2025. Congrats to Xiangyu Wen, our awesome intern at Huawei (co-supervised by Junhua and me).
        - text: |-
            **Aug. 2025**: 🎉Warmly welcoming five new students **Yan Jiang**, **Shibo Zhao**, **Jiongming Chen**, **Jieying Wu**, and **Yang Zhang**, who will join the FORMiND Lab as master’s students in Fall 2025. Looking forward to an exciting journey together!
        - text: |-
            **Jul. 2025**: Min has safely landed at SEU! With four master's spots open, he's welcoming students passionate about AI4Formal to join the journey.
        - text: |-
            **Jun. 2025**: 🎉Dr. Min Li departed from Huawei Noah's Ark Lab and just launched the FORMiND Lab website; he will join Southeast University this summer. 🎉Welcoming **Xudong Hu** as the inaugural member, who commences his Ph.D. program in Fall 2025.

  - block: people
    id: people
    content:
      title: People
      # Choose which groups/teams of users to display.
      #   Edit `user_groups` in each user's profile to add them to one or more of these groups.
      user_groups:
          - Faculty
          - Students
          - Graduate Students
          - Undergraduate Students
          #- Research Assistants
          - Visitors
          - Alumni
          # - Super-Supervisor
      # Graduate student last_name keys: YEAR_a_SURNAME (PhD), YEAR_b_SURNAME (Master).
      sort_by: Params.last_name
      sort_ascending: true
    design:
      show_interests: false
      show_role: true
      show_social: true

  - block: markdown
    id: tools
    content:
      title: Tools
      subtitle: ''
      text: |
        - [**NetX**](https://github.com/FORMiND-Lab/NetX) is an open-source tool for reverse engineering gate-level netlists. It helps large language models (LLMs) understand the semantics of gate-level circuits by recovering compact behavioral RTL and formally verifying its equivalence to the original netlist. The recovered semantics support downstream workflows such as formal verification, hardware security auditing, and functional ECO.
        - [**SECL (Signed Equivalence Contrastive Learning)**](https://github.com/FORMiND-Lab/SECL) is an open-source framework for learning node-level functional representations of Boolean circuits from SAT-proved signed equivalence relations. It uses contrastive learning to align equivalent nodes and distinguish inequivalent ones, supporting downstream logic synthesis and equivalence checking.
        - [**Arisca**](https://github.com/LittleBlackCQ/arisca) and [**Multiplier Benchmark**](https://github.com/FORMiND-Lab/Multiplier-Benchmark) support arithmetic circuit verification and evaluation. Arisca is an open-source, parameterized verification framework based on Symbolic Computer Algebra (SCA) for gate-level arithmetic circuits, including multipliers, adders, multiply-accumulators, and dot-product units. Multiplier Benchmark provides a comprehensive collection of arithmetic multiplier benchmarks in AIG (And-Inverter Graph) format for evaluating logic synthesis, formal verification, and arithmetic circuit optimization algorithms. Both projects are developed and maintained by [Kezhi Li](https://littleblackcq.github.io/) from CURE Lab and CUHK.
        - [**EquivFusion**](https://github.com/FORMiND-Lab/EquivFusion) aims to unify equivalence checking from algorithms to netlists for efficient sign‑off. The project is built on [CIRCT](https://github.com/llvm/circt) and is still in an early development stage, and we welcome feedback and collaboration as it continues to evolve.

  - block: markdown
    id: talks
    content:
      title: Talks
      subtitle: ''
      text: |
        - **Agentic Pathways for Solving Hard Instances in Hardware Formal Verification** [🎬](https://www.bilibili.com/video/BV1VR3X6iEqB?spm_id_from=333.788.videopod.episodes&vd_source=de3e205d459754fb14d7c47bd6cf0433&p=3)  
          07/2026: The 9th Workshop on Hard Computational Problems: Theories, Algorithms and Applications (HCP 2026), Shandong University.
        - **From Generation to Verified Synthesis: Bridging Industrial Reality via C-Guided Agents** [📄](files/talks/From_Generation_to_Verified_Synthesis.pdf)  
          01/2026: (Designer Forum 1) Toward Autonomous Chip Design: From Foundation Models to AgenticEDA, ASP-DAC26.
        - **Applications and Prospects of Formal Methods in Hardware Verification Tools** [📄](files/talks/ict_is_youth_202508.pdf) [🎬](https://www.bilibili.com/video/BV19NePzNEus?buvid=XU9CB8E97888E6317C8C629982ABDD4E78952&from_spmid=default-value&is_story_h5=false&mid=%2Bgp5S7io8OxAw1lwmhrOGA%3D%3D&plat_id=116&share_from=ugc&share_medium=android&share_plat=android&share_session_id=5ae10524-3e8d-4159-a3dd-8cc7f3c6c1e2&share_source=WEIXIN&share_tag=s_i&spmid=united.player-video-detail.0.0&timestamp=1755747203&unique_k=Z6McQfX&up_id=36888575&vd_source=de3e205d459754fb14d7c47bd6cf0433&p=9&spm_id_from=333.788.videopod.episodes)  
          08/2025: 2025 CCF Formal Methods Committee Youth Academic Forum — Symposium on the Application of Formal Methods in Foundational Software / IS, CAS.
        - **Opportunities and Challenges of Hardware Formal Verification in the Era of Large Language Models** [📄](files/talks/ict_ac_summer_school_202507.pdf)  
          07/2025: *LLM4xPU* Summer School, State Key Lab of Processors, ICT, CAS.


  - block: markdown
    id: research
    content:
      title: Research
      subtitle: ''
      text: |
        <section class="research-area">

        ## Hardware Formal Verification

        We develop formal methods for finding bugs across many hardware properties and proving equivalence between algorithmic models, RTL, and netlists. Our goal is to make these checks scale to complex industrial designs.

        - <span class="pub-badge">Preprint</span>**Arisca: A Parameterized Symbolic Algebra Framework for Arithmetic Circuit Verification**[🔗](https://arxiv.org/pdf/2607.10257)\
          Kezhi Li, **Min Li**, Qiang Xu
        - <span class="pub-badge" data-venue="date">DATE'27</span>**ReCAP: Boosting Multi-Property Bug Hunting via Similarity-Guided Counterexample Relaying** <a href="https://github.com/FORMiND-Lab/ReCAP" aria-label="ReCAP source code on GitHub" title="ReCAP source code on GitHub"><i class="fab fa-github" aria-hidden="true"></i></a>\
          Jieying Wu, Yan Jiang, Shenghu Han, Jiongming Chen, Wenji Fang, Xingtong Yang, Zhiyao Xie, **Min Li**\
          Design, Automation and Test in Europe Conference (CCF-B), 2027.
        - <span class="pub-badge" data-venue="date">DATE'27</span>**BUTTRESS: Converging Hard Datapath Equivalence Proofs from the Miter Alone**\
          Yang Zhang, Shibo Zhao, Wenji Fang, Jiongming Chen, Kezhi Li, Xingtong Yang, Zhiyao Xie, **Min Li**\
          Design, Automation and Test in Europe Conference (CCF-B), 2027.
        - <span class="pub-badge" data-venue="date">DATE'27</span>**Beyond Greedy Rewriting: State-Aware Beam Search for SCA-Based Multiplier Verification** <a href="https://github.com/FORMiND-Lab/BEAM" aria-label="BEAM source code on GitHub" title="BEAM source code on GitHub"><i class="fab fa-github" aria-hidden="true"></i></a>\
          Kezhi Li, **Min Li**, Zhengyuan Shi, Qiang Xu\
          Design, Automation and Test in Europe Conference (CCF-B), 2027.
        - <span class="pub-badge" data-venue="dac">DAC'26</span>**Miter-Aware LUT Mapping: Aligning Structure and Solvability for Efficient Logic Equivalence Checking**[🔗](https://arxiv.org/pdf/2607.07164)\
          Jiaying Zhu, Zhengyuan Shi, Mengxia Tao, Kezhi Li, **Min Li**, Qiang Xu  
          (**Best Paper Award**) Design Automation Conference (CCF-A), 2026.
        - <span class="pub-badge" data-venue="fse">FSE-TD'26</span>**EquivFusion: Unifying Hardware Equivalence Checking from Algorithms to Netlists via MLIR** [🔗](https://arxiv.org/abs/2604.16571)[📄](files/papers/EquivFusion_FSE2026.pdf)\
          Jiaying Zhu, Baoqi Zhang, Mengxiao Tao, Kezhi Li, Hao Yan, Qiang Xu, **Min Li**  
          ACM International Conference on the Foundations of Software Engineering - Tool Demonstrations Track (CCF-A), 2026.

        </section>

        <section class="research-area">

        ## AI for EDA

        We develop models that learn how logic circuits behave and apply AI to tasks such as RTL verification and generation.

        - <span class="pub-badge">Preprint</span>**FormalRTL: Verified RTL Synthesis at Scale**[🔗](https://arxiv.org/pdf/2603.08738)[📄](files/papers/FormalRTL.pdf)\
          Kezhi Li, **Min Li**, Xiangyu Wen, Shibo Zhao, Jieying Wu, Junhua Huang, Qiang Xu
        - <span class="pub-badge">Preprint</span>**Spec-Driven Hardware Evolution via Executable Contract Refinement and Proof-Guided RTL Update**[🔗](https://arxiv.org/pdf/2608.12684)[📄](files/papers/2608.12684v1.pdf)\
          Shibo Zhao, Yang Zhang, Mengxia Tao, Baoqi Zhang, Kezhi Li, Qiang Xu, Binwu Zhu, Hao Yan, **Min Li**
        - <span class="pub-badge" data-venue="date">DATE'27</span>**TEMPO: Reliable RTL Generation with Temporal Semantics Preservation**\
          Maoshuo He, Xiangfei Hu, Zhiyuan Ma, Yuchen Liu, Xi Chen, Yuyang Ye, **Min Li**, Hao Yan\
          Design, Automation and Test in Europe Conference (CCF-B), 2027.
        - <span class="pub-badge" data-venue="neurips">NeurIPS'26</span>**FuncFormer: Circuit Representation Learning via the Flow of Functional Propagation**\
          Yunjie Ji, Zhihai Wang, **Min Li**, Junhua Huang, Zhihao Shi, Feng Wu, Mingxuan Yuan, Jianye Hao, Jie Wang\
          Conference on Neural Information Processing Systems (CCF-A), 2026.
        - <span class="pub-badge" data-venue="tcad">TCAD'26</span>**From Contrastive to Generative Alignment: Large-Scale Hierarchical Multi-Modal Pre-training for Hotspot Detection**\
          Xinyun Zhang, Yuyang Chen, Yiwen Wu, Su Zheng, Ran Chen, **Min Li**, Hao Geng, Binwu Zhu, Mingxuan Yuan, Bei Yu  
          IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (CCF-A), 2026.

        </section>

        <section class="research-area">

        ## LLM/AI Reasoning and Deployment

        We study how explicit knowledge and structured reasoning can help large language models solve multi-step problems. We also explore how to run neural models efficiently on devices with limited computing power and memory.

        - <span class="pub-badge" data-venue="iclr">ICLR'26</span>**Reasoning Scaffolding: Distilling the Flow of Thought from LLMs** [🔗](https://arxiv.org/abs/2509.23619)[📄](files/papers/2509.23619v2.pdf)\
          Xiangyu Wen, Junhua Huang, Zeju Li, **Min Li**, Jianyuan Zhong, Zhijian Xu, Mingxuan Yuan, Yongxiang Huang, Qiang Xu  
          International Conference on Learning Representations (CCF-A), 2026.
        - <span class="pub-badge" data-venue="neurips">NeurIPS'25</span>**Dependency Matters: Enhancing LLM Reasoning with Explicit Knowledge Grounding** [🔗](https://openreview.net/forum?id=DlkM0q4Cvk)[📄](files/papers/12159_Dependency_Matters_Enhan.pdf)\
          Xiangyu Wen, **Min Li**, Junhua Huang, Jianyuan Zhong, Zhijian Xu, Zeju Li, Yongxiang Huang, Mingxuan Yuan, Qiang Xu  
          Conference on Neural Information Processing Systems (CCF-A), 2025.

        </section>


  - block: markdown
    id: sponsors
    content:
      title: Sponsors
      subtitle: ''
      text: |
        Our research is generously supported by the following funding agencies and industry partners:

        {{< sponsors >}}


  - block: markdown
    id: resources
    content:
      title: Resources
      subtitle: ''
      text: |
        {{< lab_resources >}}


  - block: contact
    id: contact
    content:
      email: min.li@seu.edu.cn
      # Automatically link email and phone or display as text?
      autolink: true
      title: Contact
      text: |
        Our lab is headquartered at **National EDA Innovation Center (NCTIEDA), Jiangbei, Nanjing**. We are looking for motivated students to join FORMiND Lab as research interns, master or Ph.D. students in Southeast University! 

        Min welcomes coffee discussions with students/researchers/engineers passionate about developing cutting-edge EDA tools! Please note that Min splits his time between **Shenzhen** and **Nanjing**; advance email coordination is preferred for on-site meetings.

        **Calendar**
        <br>
        <iframe src="https://calendar.google.com/calendar/embed?height=600&wkst=2&ctz=Asia%2FHong_Kong&showPrint=0&mode=WEEK&src=bWlubGkuYW1veUBnbWFpbC5jb20&src=ZW4uY2hpbmEjaG9saWRheUBncm91cC52LmNhbGVuZGFyLmdvb2dsZS5jb20&color=%23039be5&color=%230b8043" style="border:solid 1px #777" width="800" height="600" frameborder="0" scrolling="no"></iframe>    
    design:
      columns: '1'

---
