# Binary Segmentation Papers

A collection of advanced binary segmentation methods, codes, and datasets. It involves Segmentation Foundation Models, Salient Object Detection, Camouflaged Object Detection, Medical Image Segmentation.

If you have any suggestions,  please feel free to contact me. Keep updating....🚀

## Table of Contents

\- [Segmentation Foundation Models](https://github.com/dwzhangzjnu/Segmentation-Papers#Segmentation-Foundation-Models)

\- [Vision-Language Segmentation](https://github.com/dwzhangzjnu/Segmentation-Papers#Vision-Language-Segmentation)

\- [General Segmentation](https://github.com/dwzhangzjnu/Segmentation-Papers#General-Segmentation)

\- [Video Object Segmentation](https://github.com/dwzhangzjnu/Segmentation-Papers#Video-Object-Segmentation)

\- [Salient Object Detection](https://github.com/dwzhangzjnu/Segmentation-Papers#Salient-Object-Detection)

\- [Camouflaged Object Detection](https://github.com/dwzhangzjnu/Segmentation-Papers#Camouflaged-Object-Detection)

\- [Medical Image Segmentation](https://github.com/dwzhangzjnu/Segmentation-Papers#Medical-Image-Segmentation)

\- [Others](https://github.com/dwzhangzjnu/Segmentation-Papers#Others)


## Segmentation Foundation Models

[[Awesome-Segment-Anything](https://github.com/liliu-avril/Awesome-Segment-Anything)]

[[Awesome-Diffusion-Models](https://github.com/diff-usion/Awesome-Diffusion-Models)]

### 2027

- **AwSAM:** Deepank Kumar Singh, Anurag Nihal, Vedhus Hoskere.
   "AwSAM: One-Shot Vocabulary-Free Segmentation of Anything with SAM-3." ICLR (2027). [[paper](https://arxiv.org/abs/2612.33114)] 


### 2026

- **FLIP:** Manuel Traub, Martin V. Butz.
   "Looking Locally: Object-Centric Vision Transformers as Foundation Models for Efficient Segmentation." ICML (2026). [[paper](https://arxiv.org/abs/2502.02763)] [[code](https://cognitivemodeling.github.io/FLIP/)]
  
- **ParaX:** Meng Lou, Stanley Yu, Yizhou Yu.
   "Parameters as Experts: Adapting Vision Models with Dynamic Parameter Routing." ICML (2026). [[paper](https://arxiv.org/abs/2602.06862)] [[code](https://github.com/LMMMEng/ParaX)]
  
- **DA-W:** Zhaoming Xu, Chan-Wei Hu, Kuan-Ru Huang, Zihao Zhu, Renjie Li, Yang Zhou, Zhengzhong Tu.
   "Weather-Conditioned Depth Anything." ECCV (2026).
  [[paper](https://arxiv.org/abs/2609.04827)] [[project](https://zhaoming-tamu.github.io/WCDA/)] [[code](https://github.com/taco-group/DA-W)]

- **MoSA:** Weijian Jian, Xiaoyue Zhang, Bin Xiao, Chunyu Xie, Yixiao He, Yutao Liu, Dawei Leng, Yuhui Yin.
   "Seeing as Humans Do: Learning from Motion to Segment Anything Without Supervision." ECCV (2026).
  [[paper](https://arxiv.org/abs/2609.39785)] [[code](https://github.com/360CVGroup/MoSA)]

- **DA3:** Haotong Lin, Sili Chen, Junhao Liew, Donny Y. Chen, Zhenyu Li, Guang Shi, Jiashi Feng, Bingyi Kang.
   "Depth Anything 3: Recovering the Visual Space from Any Views." ICLR (2026).
  [[paper](https://arxiv.org/abs/2511.10647)] [[code](https://depth-anything-3.github.io/)]

- **DepthART:** Feng Xue, Wu Chen, Mingshuai Zhao, Guofeng Zhong, Anlong Ming, Haozhe Wang, Dianqiao Lei, Zhaowen Lin, Haiyang Zhang, Nicu Sebe.
   "DepthART: Scaling Foundation Monocular Depth to Tiny Models." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2607.17099)] [[project](https://xuefeng-cvr.github.io/DepthART/)] [[code](https://github.com/xuefeng-cvr/DepthART)]

- **MESAM:** Tianyu Zou, Shengwu Xiong, Rui Wu, Ruilin Yao, Yi Rong.
   "MESAM: Enhancing SAM2 for Few-Shot Segmentation through Semantic-Visual Memory Generation and Refinement." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2611.08943)] [[code](https://github.com/tianyu-zou/MESAM)]

- **SAM3-Adapter:** Runlong Cao, Yuming Zhang, Tianrun Chen, Xinda Yu, Ying Zang, Lanyun Zhu, Tong Zhang, Zhen Cui, Chunyan Xu.
   "SAM3-Adapter: Hierarchically Learning Task-Adaptive Prompts for Fine-Grained Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835622)] [[code]( )]

- **SAM 3:** Nicolas Carion, Laura Gustafson, Yuan-Ting Hu, et, al.
   "SAM 3: Segment Anything with Promptable Concept Segmentation." ICLR (2026).
  [[paper](https://openreview.net/forum?id=r35clVtGzw)] [[code](https://github.com/facebookresearch/sam3)]

- **SAM3-LoRA:** AI Research Group, KMUTT.
   "SAM3-LoRA: Efficient Fine-Tuning with Low-Rank Adaptation." Github (2026).
  [[paper](https://arxiv.org/abs/2609.00469)] [[code](https://github.com/Sompote/SAM3_LoRA)]

- **MobileSAM2:** Kai Jiang, Jiaxing Huang, Jingyi Zhang, Weiying Xie, Yunsong Li, Yufei Wang, Aoran Xiao, Dacheng Tao.
   "MobileSAM2: Lightweight Segment Anything for Spatial Intelligence." ECCV (2026).
  [[paper](https://arxiv.org/abs/2607.12297)] [[code]( )]
  
- **INSID3:** Claudia Cuttano, Gabriele Trivigno, Christoph Reich, Daniel Cremers, Stefan Roth.
   "INSID3: Training-Free In-Context Segmentation with DINOv3." CVPR (2026).
  [[paper](https://arxiv.org/abs/2603.28480)] [[code](https://github.com/visinf/INSID3)]

- **DC-SAM:** Mengshi Qi, Pengfei Zhu, Xiangtai Li, Xiaoyang Bi, Lu Qi, Huadong Ma, Ming-Hsuan Yang.
   "DC-SAM: In-Context Segment Anything in Images and Videos via Dual Consistency." TPAMI (2026).
  [[paper](https://arxiv.org/abs/2504.12080)] [[code](https://github.com/zaplm/DC-SAM)]
  
- **ConceptSeg-R1:** Yuan Zhao, Youwei Pang, Jiaming Zuo, Wei Ji, Kailai Zhou, Bin Fan, Yunkang Cao, Lihe Zhang, Xiaofeng Liu, Huchuan Lu, Weisi Lin, Dacheng Tao, Xiaoqi Zhao.
   "ConceptSeg-R1: Segment Any Concept via Meta-Reinforcement Learning." arXiv (2026).
  [[paper](https://arxiv.org/abs/2605.20385)] [[code](https://github.com/NTU-AI4X/ConceptSeg-R1)]
  
- **SAM-I2V++:** Haiyang Mei, Pengyu Zhang, Mike Zheng Shou.
   "SAM-I2V++: Efficiently Upgrading SAM for Promptable Video Segmentation." TPAMI (2026).
  [[paper](https://ieeexplore.ieee.org/document/11316399/)] [[code](https://github.com/showlab/SAM-I2V)]

- **X2SAM:** Hao Wang, Limeng Qiao, Chi Zhang, Lin Ma, Guanglu Wan, Xiangyuan Lan, Xiaodan Liang.
   "X2SAM: Any Segmentation in Images and Videos." ECCV (2026).
  [[paper](https://arxiv.org/abs/2605.00891)] [[code](https://github.com/wanghao9610/X2SAM)]

- **X-SAM:** Hao Wang, Limeng Qiao, Zequn Jie, Zhijian Huang, Chengjian Feng, Qingfang Zheng, Lin Ma, Xiangyuan Lan, Xiaodan Liang.
   "X-SAM: From Segment Anything to Any Segmentation." AAAI (2026).
  [[paper](https://arxiv.org/abs/2508.04655)] [[code](https://github.com/wanghao9610/X-SAM)]

- **Depth Pro 2:** Peiyun Hu, Marko Mihajlovic, Lyndon Duong, Lahav Lipson, Wei Dong, Amaël Delaunoy, Stephan R. Richter, Vladlen Koltun.
   "Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.26603)] [[code](https://apple-aiml-research.github.io/ml-depth-pro-2/)]

- **MARS:** Yufei Deng, Youmin Zhang, Junchao Yuan, Chenyang Fu, Yuchen Wan, Rong Xiao, Fabio Tosi, Matteo Poggi.
   "MARS: Segment Anything via Correspondence Matching." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.02457)] [[code](https://dyfffffer.github.io/mars/)]

- **FoRIS:** Ming Hu, Jianfu Yin, Mingyu Dou, Miaomiao Zhang, Yao Wang, Cong Hu, Bingliang Hu, Quan Wang.
   "FoRIS: Progressive Foreground Refinement for Training-Free In-Context Segmentation." ICLR (2027).
  [[paper](https://arxiv.org/abs/2609.03384)] [[code](https://github.com/Xi-Mu-Yu/FoRIS)]

- **FlexICS:** Duc T. Nguyen, Tien-Dat Tran, Huy-Hieu Pham, Kok-Seng Wong.
   "FlexICS: A Flexible Visual Prompting Framework for Training-Free In-Context Segmentation with DINOv3." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.01469)] [[code]( )]

- **SegPFN:** Jiajian Ma, Yihao Qiao, Ke Chen, Kaiyue Feng, Wushuang Rui, Abhishek Jha, Aarti Darji, Yiqiu Shen.
   "SegPFN: Training-Free In-Context Segmentation with Tabular Prior-Data Fitted Networks." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.32045)] [[code](https://github.com/nyu-shenlab/SegPFN)]

- **ReSA:** Dezhao Su, Bingxu Hou, Jingdi Lei, Lin Qian, Likai Wang, Yunyun Wan.
   "ReSA: Preserving Reference-Specified Foreground in In-Context Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.27341)] [[code]( )]

- **Diffuse2Seg:** Christoph Hümmer, Joachim Sicking, Fabian Hüger, Hanno Gottschalk.
   "Diffuse2Seg: Diffusion Models Can Segment Anything Without Supervision." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.06491)] [[code]( )]

- **SAM1K:** Kaining Ying, Henghui Ding.
   "Tracking over a Thousand Objects with Frozen SAM." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.01656)] [[code](https://github.com/FudanCVL/SAM1K)]

- **SAM24VSS:** Syed Ariff Syed Hesham, Yun Liu, Guolei Sun, Jing Yang, Henghui Ding, Xue Geng, Xudong Jiang .
   "Evaluating SAM2 for Video Semantic Segmentation." MIR (2026).
  [[paper](https://link.springer.com/article/10.1007/s11633-026-1638-9)] [[code]( )]

- **SegRGB-X:** Jiong Liu, Yingjie Xu, Xingcheng Zhou, Rui Song, Walter Zimmer, Alois Knoll, Hu Cao.
   "SegRGB-X: General RGB-X Semantic Segmentation Model." arXiv (2026).
  [[paper](https://arxiv.org/abs/2603.28023)] [[code]( )]

### 2025

- **EfficientTAM:** Yunyang Xiong, Chong Zhou, Xiaoyu Xiang, et, al.
   "Efficient Track Anything." ICCV (2025).
  [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Xiong_Efficient_Track_Anything_ICCV_2025_paper.html)] [[code](https://github.com/yformer/EfficientTAM)]

- **DINOv3:** Oriane Siméoni, Huy V. Vo, Maximilian Seitzer, Federico Baldassarre, et, al.
   "DINOv3." arXiv (2025). [[paper](https://arxiv.org/abs/2508.10104)] [[code](https://github.com/facebookresearch/dinov3)]

- **VDA:** Sili Chen, Hengkai Guo, Shengnan Zhu, Feihu Zhang, Zilong Huang, Jiashi Feng, Bingyi Kang.
   "Video Depth Anything: Consistent Depth Estimation for Super-Long Videos." CVPR (2025).
  [[paper](https://arxiv.org/abs/2501.12375)] [[code](https://videodepthanything.github.io/)]

- **SANSA:** Claudia Cuttano, Gabriele Trivigno, Giuseppe Averta, Carlo Masone.
   "SANSA: Unleashing the Hidden Semantics in SAM2 for Few-Shot Segmentation." NeurIPS (2025).
  [[paper](https://arxiv.org/abs/2505.21795)] [[code](https://github.com/ClaudiaCuttano/SANSA)]
  
- **DPSAM:** Peng Liu, Jinhong Deng, Lixin Duan, Wen Li, Fengmao Lv.
   "Segmenting Anything in the Dark via Depth Perception." TMM (2025).
  [[paper](https://ieeexplore.ieee.org/document/10948332)] [[code](https://github.com/liupeng3425/DPSAM)]
  
- **SAMs-CDConcepts-Eval:** Xiaoqi Zhao, Youwei Pang, Shijie Chang, et, al.
   "Inspiring the Next Generation of Segment Anything Models: Comprehensively Evaluate SAM and SAM 2 with Diverse Prompts Towards Context-Dependent Concepts under Different Scenes." arXiv (2025). [[paper](https://arxiv.org/abs/2412.01240)] [[code](https://github.com/lartpang/SAMs-CDConcepts-Eval)]

### 2024

- **SAM 2:** Nikhila Ravi, Valentin Gabeur, Yuan-Ting Hu, Ronghang Hu, et, al.
   "SAM 2: Segment Anything in Images and Videos." arXiv (2024).
  [[paper](https://arxiv.org/abs/2408.00714)] [[code](https://github.com/facebookresearch/sam2)]

- **Semantic-SAM:** Feng Li, Hao Zhang, Peize Sun, Xueyan Zou, Shilong Liu, Jianwei Yang, Chunyuan Li, Lei Zhang, Jianfeng Gao.
   "Semantic-SAM: Segment and Recognize Anything at Any Granularity." ECCV (2024).
  [[paper](https://arxiv.org/abs/2307.04767)] [[code](https://github.com/UX-Decoder/Semantic-SAM)]

- **Open-Vocabulary SAM:** Haobo Yuan, Xiangtai Li, Chong Zhou, Yining Li, Kai Chen, Chen Change Loy.
   "Open-Vocabulary SAM: Segment and Recognize Twenty-thousand Classes Interactively." ECCV (2024).
  [[paper](https://arxiv.org/abs/2401.02955)] [[project](https://www.mmlab-ntu.com/project/ovsam/)] [[code](https://github.com/HarborYuan/ovsam)]
  
- **EfficientSAM:** Yunyang Xiong, Bala Varadarajan, Lemeng Wu, Xiaoyu Xiang, Fanyi Xiao, Chenchen Zhu, Xiaoliang Dai, Dilin Wang, Fei Sun, Forrest Iandola, Raghuraman Krishnamoorthi, Vikas Chandra.
   "EfficientSAM: Leveraged Masked Image Pretraining for Efficient Segment Anything." CVPR (2024).
  [[paper](https://openaccess.thecvf.com/content/CVPR2024/html/Xiong_EfficientSAM_Leveraged_Masked_Image_Pretraining_for_Efficient_Segment_Anything_CVPR_2024_paper.html)] [[code](https://github.com/yformer/EfficientSAM)]

- **EfficientViT-SAM:** Zhuoyang Zhang,Han Cai,Song Han.
   "EfficientViT-SAM: Accelerated Segment Anything Model Without Performance Loss." CVPRW (2024).
  [[paper](https://arxiv.org/abs/2402.05008)] [[code](https://github.com/mit-han-lab/efficientvit)]
  
- **DA2:** Lihe Yang, Bingyi Kang, Zilong Huang, Zhen Zhao, Xiaogang Xu, Jiashi Feng, Hengshuang Zhao.
   "Depth Anything V2." NeurIPS (2024).
  [[paper](https://arxiv.org/abs/2406.09414)] [[code](https://depth-anything-v2.github.io/)]

- **DINOv2:** Maxime Oquab, Timothée Darcet, Théo Moutakanni, Huy Vo, et, al.
   "DINOv2: Learning Robust Visual Features without Supervision." arXiv (2024).
  [[paper](https://arxiv.org/abs/2304.07193)] [[code](https://github.com/facebookresearch/dinov2)]
  
### 2023

- **SAM:** Alexander Kirillov, Eric Mintun, Nikhila Ravi, Hanzi Mao, Chloe Rolland, Laura Gustafson, Tete Xiao, Spencer Whitehead, Alexander C. Berg, Wan-Yen Lo, Piotr Dollár, Ross Girshick.
   "Segment Anything." arXiv (2023).
  [[paper](https://arxiv.org/abs/2304.02643)] [[code](https://github.com/facebookresearch/segment-anything)]

- **MobileSAMv2:** Chaoning Zhang, Dongshen Han, Sheng Zheng, Jinwoo Choi, Tae-Ho Kim, Choong Seon Hong.
   "MobileSAMv2: Faster Segment Anything to Everything." arXiv (2023).
  [[paper](https://arxiv.org/abs/2312.09579)] [[code](https://github.com/ChaoningZhang/MobileSAM)]

- **MobileSAM:** Chaoning Zhang, Dongshen Han, Yu Qiao, Jung Uk Kim, Sung-Ho Bae, Seungkyu Lee, Choong Seon Hong.
   "Faster Segment Anything: Towards Lightweight SAM for Mobile Applications." arXiv (2023).
  [[paper](https://arxiv.org/abs/2306.14289)] [[code](https://github.com/ChaoningZhang/MobileSAM)]

- **FastSAM:** Xu Zhao, Wenchao Ding, Yongqi An, Yinglong Du, Tao Yu, Min Li, Ming Tang, Jinqiao Wang.
   "Fast Segment Anything." arXiv (2023).
  [[paper](https://arxiv.org/abs/2306.12156)] [[code](https://github.com/CASIA-LMC-Lab/FastSAM)]

- **EfficientViT:** Han Cai, Junyan Li, Muyan Hu, Chuang Gan, Song Han.
   "EfficientViT: Multi-Scale Linear Attention for High-Resolution Dense Prediction." ICCV (2023).
  [[paper](https://arxiv.org/abs/2205.14756)] [[code](https://github.com/mit-han-lab/efficientvit)]
  
- **SAM-Track:** Yangming Cheng, Liulei Li, Yuanyou Xu, Xiaodi Li, Zongxin Yang, Wenguan Wang, Yi Yang.
   "Segment and Track Anything." arXiv (2023).
  [[paper](https://arxiv.org/abs/2305.06558)] [[code](https://github.com/z-x-yang/Segment-and-Track-Anything)]
  
- **SEEM:** Xueyan Zou, Jianwei Yang, Hao Zhang, Feng Li, Linjie Li, Jianfeng Wang, Lijuan Wang, Jianfeng Gao, Yong Jae Lee.
   "Segment Everything Everywhere All at Once." NeurIPS (2023).
  [[paper](https://arxiv.org/abs/2304.06718)] [[code](https://github.com/UX-Decoder/Segment-Everything-Everywhere-All-At-Once)]
  
- **SAD:** Jun Cen, Yizheng Wu, Kewei Wang, Xingyi Li, Jingkang Yang, Ziwei Liu, Qifeng Chen.
   "SAD: Segment Any RGBD." arXiv (2023).
  [[paper](https://arxiv.org/abs/2305.14207)] [[code](https://github.com/Jun-CEN/SegmentAnyRGBD)]


## Vision-Language Segmentation

[[Awesome-Multimodal-Referring-Segmentation](https://github.com/henghuiding/Awesome-Multimodal-Referring-Segmentation)]

[[Awesome-Referring-Video-Object-Segmentation](https://github.com/Tavarich/Awesome-Referring-Video-Object-Segmentation)]

[[Awesome-Referring-Image-Segmentation](https://github.com/MarkMoHR/Awesome-Referring-Image-Segmentation)]

[[Awesome-Open-Vocabulary-Semantic-Segmentation](https://github.com/Qinying-Liu/Awesome-Open-Vocabulary-Semantic-Segmentation)]


### 2027

- **FER-Seg:** Shoulong Liu, Weiqing Min, Guorui Sheng, Shuqiang Jiang.
   "Functional Evidence Routing for Retrieval-Augmented Open-Vocabulary Segmentation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.21705)] [[code](https://github.com/LTaiQin/FER-Seg)]

- **DRA:** Jianhua Yang, Puze Wang, Junhui Yin, Muyi Sun, Man Zhang, Shengfeng He, Xinyu Zhang.
   "Distributional Residual Adaptation for Open-Vocabulary Segmentation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.36204)] [[code](https://github.com/skywalker11111/DRA)]

- **Tarot-SAM3:** .
   "Tarot-SAM3: Training-free SAM3 for Any Referring Expression Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=3vGg3lBGz0)] [[code]( )]

- **OWL-Net:** .
   "Open-Vocabulary Segmentation in the Dark." ICLR (2027).
  [[paper](https://openreview.net/forum?id=RxznlxGg8J)] [[code]( )]

- **DA-CoT:** Chanseul Cho, Jaesung Jun, Dongheon Lee, Youngmin Ro.
   "Attention Maps Know When to Think: Training-Free Difficulty-Aware Chain-of-Thought for Reasoning Segmentation." WACV (2027).
  [[paper](https://arxiv.org/abs/2610.41618)] [[code](https://github.com/chanseul01/DA-CoT)]

- **ATLAS:** Hamidreza Dastmalchi, Ali Cheraghian, Aijun An, Abdelwahed Khamis, Lars Petersson.
   "ATLAS: Learning to Adapt LVLM Attention for Reasoning Video Segmentation." WACV (2027).
  [[paper](https://arxiv.org/abs/2610.24783)] [[code](https://hamidreza-136.github.io/atlas/)]

- **TCoVP:** Junwei Wen, Deshui Miao, Guangming Lu, Ming-Hsuan Yang, Xin Li, Wenjie Pei.
   "Think Visually Across Space and Time: Grounded Reasoning for Video Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2610.25090)] [[code](https://victor-wjw.github.io/TCoVP/next/)]
  

### 2026

- **SAMTok:** Yikang Zhou, Tao Zhang, Dengxian Gong, Yuanzheng Wu, Ye Tian, Haochen Wang, Haobo Yuan, Jiacong Wang, Lu Qi, Hao Fei, Anran Wang, Zhuochen Wang, Yujing Wang, Cheng Chen, Shunping Ji, Xiangtai Li.
   "SAMTok: Representing Any Mask with Two Words." CVPR (2026).
  [[paper](https://arxiv.org/abs/2601.16093)] [[code](https://github.com/bytedance/Sa2VA)]

- **FSeg-LLaVA:** Bingfeng Zhang, Siyue Yu, Hui Li, Jiahua Lin, Wenwu Wang, Jimin Xiao.
   "The Power of Prior: Training-Free Open-Vocabulary Semantic Segmentation with LLaVA." CVPR (2026).
  [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_The_Power_of_Prior_Training-Free_Open-Vocabulary_Semantic_Segmentation_with_LLaVA_CVPR_2026_paper.html)] [[code](https://github.com/zbf1991/FSeg-LLaVA)]

- **AquaOV255/Earth2Ocean:** Bingyu Li, Tao Huo, Da Zhang, Zhiyuan Zhao, Junyu Gao, Xuelong Li.
   "Exploring the Underwater World Segmentation without Extra Training." CVPR (2026).
  [[paper](https://arxiv.org/abs/2511.07923)] [[code](https://github.com/LiBingyu01/Earth2Ocean)]

- **Pref-OVSS:** Hyun-Kurl Jang, Jihun Kim, Kuk-Jin Yoon.
   "Preference-Guided Adaptation for Open-Vocabulary Semantic Segmentation via Prompt Disagreement." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2609.34528)] [[code](https://github.com/blue-531/pref-ovss)]

- **EVOG:** Jun Huang, Junyang Zhang, Zijie Yue, Bingkun Wang, Yong Luo, Miaojing Shi.
   "Beyond Token Representations: Explicit Visual Object Grounding for Video Reasoning Segmentation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2611.04472)] [[code](https://github.com/viscom-tongji/EVOG)]

- **ARGenSeg:** Xiaolong Wang, Lixiang Ru, Ziyuan Huang, Kaixiang Ji, Dandan Zheng, Jingdong Chen, Jun Zhou.
   "ARGenSeg: Image Segmentation with Autoregressive Image Generation Model." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2510.20803)] [[code](https://github.com/inclusionAI/ARGenSeg)]

- **AdvPCS:** Ziqi Zhou, Yifan Hu, Yufei Song, Haowen Jiang, Xianlong Wang, Shengshan Hu, Dezhong Yao, Leo Yu Zhang.
   "Universal Cross-Prompt Adversarial Attacks on Promptable Concept Segmentation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2609.39265)] [[code](https://github.com/alphanull-cqu/AdvPCS)]

- **Early Semantic Grounding:** Jingxuan He, Xiyu Wang, Yunke Wang, Mengyu Zheng, Chang Xu.
   "Early Semantic Grounding in Image Editing Models for Zero-Shot Referring Image Segmentation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2605.13122)] [[code](https://jessie459.github.io/EarlySemanticGrounding/)]

- **SetCon:** Zhixiong Zhang, Yizhuo Li, Shuangrui Ding, Yuhang Zang, Shengyuan Ding, Long Xing, Yibin Wang, Qiaosheng Zhang, Jiaqi Wang.
   "SetCon: Towards Open-Ended Referring Segmentation via Set-Level Concept Prediction." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2605.20110)] [[code](https://github.com/rookiexiong7/SetCon)]

- **AGCL:** Tianrui Hui, Shaofei Huang, Qisong Han, Yaxiong Wang, Lechao Cheng, Zhedong Zheng, Zhun Zhong, Richang Hong, Meng Wang.
   "Acoustically Grounded Cost Learning for Open-Vocabulary Audio-Visual Semantic Segmentation." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2608.29121)] [[code](https://github.com/spyflying/AGCL)]

- **SCOPE:** Kuan Wang, Yanjun Qin, Haitao Fan, Mengge Lu, Xiaoming Tao.
   "From Decoupled Heads to Self-Correcting Inference: SCOPE for Training-Free Open-Vocabulary Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835983)] [[code](https://github.com/akuan1234/SCOPE)]

- **GUMix-RS:** Kuan Wang, Yanjun Qin, Zihao Zhu, Haitao Fan, Liejun Wang, Xiaoming Tao.
   "GUMix-RS: Training-Free, Zero-Shot Open-Vocabulary Segmentation for Remote Sensing Images." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3836168)] [[code](https://github.com/akuan1234/gumix_rs)]

- **VFSeg:** Tao Wang, Guiping Cao, Yipeng Zhang, Xiangyuan Lan, Qingfang Zheng, Dongmei Jiang, Feng Gao, Fan Yang, Jianguo Zhang.
   "Vocabulary-Free Segmentation via Multi-mask Category Generation with MLLMs." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3834920)] [[code]( )]

- **DINOde:** Sung-Hoon Yoon, Hoyong Kwon, Changgyoon Oh, Kuk-Jin Yoon.
   "DINOde: Continuous Vision-Text Alignment for Open-Vocabulary Semantic Segmentation." ECCV (2026).
  [[paper](https://arxiv.org/abs/2607.21371)] [[code](https://github.com/yoon307/DINOde)]

- **CROSS:** Tingzhang Luo, Ruizhong Liu, Yichao Liu, Cheng Fan, Yu Liu, Jianyuan Guo.
   "CROSS: Cascaded Distillation and Dual-Constraint Grounding for Remote Sensing Referring Segmentation." ECCV (2026).
  [[paper](https://arxiv.org/abs/2608.03147)] [[code](https://clarence-cv.github.io/CROSS/)]

- **WeatherReasonSeg:** Wanjun Du, Zifeng Yuan, Tingting Chen, Fucai Ke, Beibei Lin, Shunli Zhang.
   "WeatherReasonSeg: A Benchmark for Weather-Aware Reasoning Segmentation in Visual Language Models." ECCV (2026).
  [[paper](https://arxiv.org/abs/2603.17680)] [[code](https://github.com/dudu-147369/WeatherReasonSeg)]

- **HPI:** Xin Kun Lin, Ruoyu Guo, Jiaqi Guo, Maurice Pagnucco, Yang Song.
   "Hierarchical Prompt Injector for Domain Generalization Segmentation." ECCV (2026).
  [[paper](https://arxiv.org/abs/2609.05864)] [[code](https://github.com/MosukFate/HPI)]

- **ALRIS:** Junbeom Hong, Seonghoon Yu, Hyung Rok Jung, Sundong Kim, Jeany Son.
   "Cost-efficient Active Learning for Referring Image Segmentation and Grounding." EMNLP Findings (2026).
  [[paper](https://arxiv.org/abs/2608.30621)] [[code](https://github.com/junbum766/ALRIS)]

- **HyperCLIP++:** Zelin Peng, Zhengqin Xu, Changsong Wen, Yu Huang, Yaoming Wang, Xiaokang Yang, Wei Shen.
   "HyperCLIP++: Fine-tuning CLIP for Open-vocabulary Semantic Segmentation in Hyperbolic Space." TPAMI (2026).
  [[paper](https://arxiv.org/abs/2609.24564)] [[code](https://github.com/SJTU-DeepVisionLab/HyperCLIP-Plus-Plus)]

- **CorrCLIPv2:** Dengke Zhang, Fagui Liu, Quan Tang, C. L. Philip Chen.
   "CorrCLIPv2: Harnessing Unlabeled Images for Open-Vocabulary Semantic Segmentation." IJCV (2026).
  [[paper](https://arxiv.org/abs/2610.24757)] [[code](https://github.com/zdk258/CorrCLIP)]

- **DiffRES:** Tianchen Zeng; Sai Wang; Yu Wu; Bo Du.
   "DiffRES: Unleashing Text-to-Image Diffusion Models for Generative Referring Expression Segmentation Without Information Leakage." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11594029)] [[code](https://github.com/charon517-517/DiffRES)]

- **SegCoI:** Jing Yang; Penglei Wang; Yuan Gao; Jieming Yang; Laurence T. Yang; M. Jamal Deen.
   "SegCoI: Optimizing Training-Free Open-Vocabulary Segmentation for Categories of Interest." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11740658)] [[code](https://github.com/wedsadddq/Seg-COI)]

- **OV-Seg:** Jingzong Meng; Ying Zhang; Haopeng Zhang; Jie Hao; Cui-Hua Zhang; Jianqin Yin.
   "OV-Seg: Open-Vocabulary Segmentation with Structured Semantic Descriptors and Hierarchical Token Compression." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11827447)] [[code]( )]

- **DSFM:** Chang Liu; Junbao Zhuo; Jihuai Zhao; Bochao Zou; Qiankun Liu; Jiansheng Chen; Qianchuan Zhao; Huimin Ma.
   "Weather-Aware Routing and Spectral-Adaptive Fusion for RGB-T Semantic Segmentation." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11672784)] [[code]( )]

- **SegRAG:** Abderrahmene Boudiaf, Irfan Hussain, Sajid Javed.
   "SegRAG: Retrieval Augmented Spatial Prompting for Open Vocabulary Semantic Segmentation." IPM (2026).
  [[paper](https://arxiv.org/abs/2605.17630)] [[code](https://github.com/boudiafA/SegRAG)]

- **CoCo-SAM3:** Yanhui Chen, Baoyao Yang, Siqi Liu, Jingchao Wang.
   "CoCo-SAM3: Harnessing Concept Conflict in Open-Vocabulary Semantic Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2604.19648)] [[code](https://github.com/BaoyaoGroup/CoCo-SAM3)]

- **EmergeFuse:** Zehao Gao, Jie Feng, Wenda Zhao, Junpeng Zhang, Ronghua Shang, Weisheng Dong.
   "Fuse to Recognize the Unseen: Class-Relative Infrared-Visible Fusion for Open-Vocabulary Semantic Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.24316)] [[code]( )]

- **UOVSAM:** Heyu Sun, Hao Zhu, Xinyuan Liu, Wei Zhang, Wenbin Liao, Feng Dai.
   "Unifying Training-Free Underwater Open-Vocabulary Segmentation with SAM3." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.34499)] [[code](https://github.com/1upsteam1/UOVSAM)]

- **TailorSeg:** Sicen Guo, Kuan-Hsun Chen, Ruiheng Wang, Jiahang Li, Yukki Hong, Xiaoyu Tang, Wei Ye, Hanli Wang, Rui Fan.
   "TailorSeg: Frequency, Scale, and Geometry Calibration for Open-Vocabulary Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.38521)] [[code]( )]

- **SPiXSeg:** Piyush Tiwary, Sohini Dutta, Prathosh A.P.
   "SPiXSeg: Rethinking MLLM-based Image Segmentation as Superpixel Classification." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.33842)] [[code]( )]

- **DSRS:** Sicen Guo, Zhengfei Song, Kuanhsun Chen, Xu Huang, Ping Zhong, Wei Ye, Shaoyi Du, Rui Fan.
   "DSRS: Teaching MLLMs to Perceive, Reason, and Segment in Complex Driving Scenes." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.06160)] [[code]( )]

- **SCoSeg:** Linnan Zhao, Xu Liu, Lingling Li, Licheng Jiao, Fang Liu, Wenping Ma.
   "SCoSeg: What-Where Specialization with Semantic Conditioning for Reasoning Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.08867)] [[code]( )]

- **DTFormer:** Ziang Wei, Yinlong Liu, Yan Xia, Alois Knoll, Hu Cao.
   "DTFormer: Text-Guided Semantic Alignment for RGB-D Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.07014)] [[code]( )]

- **Qwen3-VL-Seg:** Yuan Yao, Qiushi Yang, Humen Zhong, Jiangning Wei, Yifang Men, Shuai Bai, Miaomiao Cui, Zhibo Yang.
   "Qwen3-VL-Seg: Unlocking Open-World Referring Segmentation with Vision-Language Grounding." arXiv (2026).
  [[paper](https://arxiv.org/abs/2605.07141)] [[code]( )]

- **MK-FSS:** Yijun Hu, Heng Fan, Libo Zhang.
   "Exploiting Target Knowledge from MLLMs for Robust Few-Shot Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.28949)] [[code]( )]

- **Aerial-R1:** Jisheng Dang, Huaiyuan Peng, Yixuan Wang, Kun Wang, Zhang Li, Tat-Seng Chua.
   "Aerial-R1: Reinforcing Aerial Reasoning and Segmentation in MLLMs." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.33056)] [[code](https://github.com/phy709/Aerial-R1)]

- **DRA-SAM:** Jisheng Dang, Huaiyuan Peng, Wencan Zhang, Bimei Wang, Jingwen Zhao, Wenjun Ma, Hong Peng, Bin Hu, Qi Tian, Tat-Seng Chua.
   "DRA-SAM: Disagreement-Driven Referential Active SAM for Low-Altitude Drone Referring Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.33057)] [[code](https://github.com/phy709/DRA-SAM)]

- **EOVSAM:** Haomin Peng, Yongkang Li, Zhaoxiang Liu, Xiaojie Jin, Shiguo Lian, Yunchao Wei, Xinggang Wang.
   "EOVSAM: Efficient Open-Vocabulary Segmentation with SAM 3 in One Pass." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.02284)] [[code](https://github.com/hustvl/EOVSAM)]

- **BRL:** Xiaoqiang Lu, Licheng Jiao, Lingling Li, Yuting Yang, Long Sun, Wenping Ma, Xu Liu, Fang Liu.
   "0.5%>100%: Bidirectional Reciprocal Learning for Referring Image Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.24510)] [[code](https://github.com/xiaoqiang-lu/BRL)]

- **RefAM:** Anna Kukleva, Enis Simsar, Alessio Tonioni, Muhammad Ferjad Naeem, Federico Tombari, Jan Eric Lenssen, Bernt Schiele.
   "RefAM: Attention Magnets for Zero-Shot Referral Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2509.22650)] [[code](https://refam-diffusion.github.io/)]

- **SCI-CLIP:** Mohamad Zamini, Diksha Shukla.
   "SCI-CLIP: Segment-Centric Inference with Reference Memory for Training-Free Open-Vocabulary Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.05627)] [[code](https://github.com/mzamini92/SCICLIP)]

- **ActiveSAM:** Tran Dinh Tien, Zhiqiang Shen.
   "ActiveSAM: Fast and Accurate Open-Vocabulary Semantic Segmentation with Frozen SAM 3." ICLR (2027).
  [[paper](https://arxiv.org/abs/2606.16996)] [[code](https://github.com/VILA-Lab/ActiveSAM)]

- **ROSE-SAM3:** Yanghui Song, Chengfu Yang, Yongpeng Wen, Zhanxuan Hu, Wei Lu, Qi Ming, Nanqing Liu, Heng-Chao Li.
   "ROSE-SAM3: Response-Oriented Prompt Selection for Open-Vocabulary Remote Sensing Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.28112)] [[code](https://github.com/YanghuiSong/ROSE-SAM3)]

- **VPRef:** Quanwei Liu, Tao Huang, Jiaqi Yang, Wei Xiang.
   "VPRef: A Cross-Domain Benchmark for Referring Remote Sensing Image Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.16486)] [[code](https://github.com/quanweiliu/VPRef)]

- **AeroReformer2:** Rui Li, Chenxi Duan, Haoyang Yang.
   "AeroReformer2: Spoken-Query Referring Segmentation for Aerial Images." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.08874)] [[code](https://github.com/lironui/AeroReformer2)]

- **ContourVLA:** Ruicheng Zhang, Kaiwen Shen, Jiaqi Hou, Shuhan Yang, Junchao Huang, Kewei Zhang, Jun Zhou, Li Jiang, Shen Zhao.
   "ContourVLA: A Closed-Loop Perception-Action Contour Policy for Generalized Referring Expression Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.12107)] [[code]( )]

  
### 2025

- **InstructSeg:** Cong Wei, Yujie Zhong, Haoxian Tan, Yingsen Zeng, Yong Liu, Hongfa Wang, Yujiu Yang.
   "InstructSeg: Unifying Instructed Visual Segmentation with Multi-modal Large Language Models." ICCV (2025).
  [[paper](https://arxiv.org/abs/2412.14006)] [[code](https://github.com/congvvc/InstructSeg)]

- **SAMWISE:** Claudia Cuttano, Gabriele Trivigno, Gabriele Rosi, Carlo Masone, Giuseppe Averta.
   "SAMWISE: Infusing Wisdom in SAM2 for Text-Driven Video Segmentation." CVPR (2025).
  [[paper](https://arxiv.org/abs/2411.17646)] [[project](https://claudiacuttano.github.io/SAMWISE/)] [[code](https://github.com/ClaudiaCuttano/SAMWISE)]

- **HyperCLIP:** Zelin Peng, Zhengqin Xu, Changsong Wen, Yu Huang, Wei Shen.
   "Understanding Fine-tuning CLIP for Open-vocabulary Semantic Segmentation in Hyperbolic Space." CVPR (2025).
  [[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Peng_Understanding_Fine-tuning_CLIP_for_Open-vocabulary_Semantic_Segmentation_in_Hyperbolic_Space_CVPR_2025_paper.pdf)] [[code](https://github.com/SJTU-DeepVisionLab/HyperCLIP)]

- **WeakMCN:** Silin Cheng, Yang Liu, Xinwei He, Sebastien Ourselin, Lei Tan, Gen Luo.
   "WeakMCN: Multi-task Collaborative Network for Weakly Supervised Referring Expression Comprehension and Segmentation." CVPR (2025).
  [[paper](https://arxiv.org/abs/2505.18686)] [[code](https://github.com/MRUIL/WeakMCN)]
  
- **SaSaSa2VA:** Quanzhu Niu, Dengxian Gong, Shihao Chen, Tao Zhang, Yikang Zhou, Haobo Yuan, Lu Qi, Xiangtai Li, Shunping Ji.
   "The 1st Solution for 7th LSVOS RVOS Track: SaSaSa2VA." ICCV (2025).
  [[paper](https://arxiv.org/abs/2509.16972)] [[full report](https://arxiv.org/abs/2510.11063?)] [[code](https://github.com/bytedance/Sa2VA/blob/main/projects/sasasa2va/README.md)]

- **SSP-SAM:** Wei Tang, Xuejing Liu, Yanpeng Sun, Zechao Li.
   "SSP-SAM: SAM with Semantic-Spatial Prompt for Referring Expression Segmentation." TCSVT (2025).
  [[paper](https://arxiv.org/abs/2603.18086)] [[code](https://github.com/WayneTomas/SSP-SAM)]

- **Sa2VA:** Haobo Yuan, Xiangtai Li, Tao Zhang, Yueyi Sun, Zilong Huang, Shilin Xu, Shunping Ji, Yunhai Tong, Lu Qi, Jiashi Feng, Ming-Hsuan Yang.
   "Sa2VA: Marrying SAM2 with LLaVA for Dense Grounded Understanding of Images and Videos." arXiv (2025).
  [[paper](https://arxiv.org/abs/2501.04001)] [[code](https://github.com/bytedance/Sa2VA)]


### 2024

- **GLaMM:** Hanoona Rasheed, Muhammad Maaz, Sahal Shaji Mullappilly, Abdelrahman Shaker, Salman Khan, Hisham Cholakkal, Rao M. Anwer, Erix Xing, Ming-Hsuan Yang, Fahad S. Khan.
   "GLaMM: Pixel Grounding Large Multimodal Model." CVPR (2024).
  [[paper](https://arxiv.org/abs/2311.03356)] [[code](https://github.com/mbzuai-oryx/groundingLMM)]

- **OMG-LLaVA:** Tao Zhang, Xiangtai Li, Hao Fei, Haobo Yuan, Shengqiong Wu, Shunping Ji, Chen Change Loy, Shuicheng Yan.
   "OMG-LLaVA: Bridging Image-level, Object-level, Pixel-level Reasoning and Understanding." NeurIPS (2024).
  [[paper](https://arxiv.org/abs/2406.19389)] [[code](https://github.com/lxtGH/OMG-Seg)]

- **Grounded SAM 2:** Tianhe Ren, Shuo Shen.
   "Grounded SAM 2: Ground and Track Anything in Videos with Grounding DINO, Florence-2 and SAM 2." arXiv (2024).
  [[paper](https://arxiv.org/abs/2401.14159)] [[code](https://github.com/IDEA-Research/Grounded-SAM-2)]

- **Grounded SAM:** Tianhe Ren, Shilong Liu, Ailing Zeng, et, al.
   "Grounded SAM: Assembling Open-World Models for Diverse Visual Tasks." arXiv (2024).
  [[paper](https://arxiv.org/abs/2401.14159)] [[code](https://github.com/IDEA-Research/Grounded-Segment-Anything)]


  
## General Segmentation


### 2027

- **SAM3-HFTR:** Boyang Hou, Yubin Gu, Wenting Luo, Yijuan Ye, Yuan Meng, Jiayi Ji, Xiaoshuai Sun.
   "Breaking the High-Frequency Transmission Bottleneck of SAM3 for Complex Scene Segmentation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.33088)] [[code](https://github.com/hby123123/SAM3-HFTR)]

- **CMM-Adapter:** Jinpeng Chen, Lingfeng Wang, Weiqing Min, Yaohui Zhu, Shuqiang Jiang.
   "CMM-Adapter: Cross-Modal Mixture of Adapters for RGB-X Semantic Segmentation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.36613)] [[code](https://github.com/buctz/CMM-Adapter)]


### 2026

- **DifferSeg:** Qiangqiang Zhou; Jiawei Xu; Yong Chen; Dandan Zhu; Yugen Yi; Xiaoqi Zhao.
   "DifferSeg: Towards Diverse Multimodal Binary Segmentation via Differential Perception and Frequency Guidance." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11552874)] [[code](https://github.com/jiaweiXu1029/DifferSeg)]

- **HVPNet:** Jiawei Xu, Qiangqiang Zhou, Zhouping Li, Yanjiao Shi, Yugen Yi, Jiacong Yu.
   "HVPNet: A Bio-Inspired Network for General Salient and Camouflaged Object Detection." NN (2026).
  [[paper](https://arxiv.org/abs/2606.31496)] [[code](https://github.com/jiaweiXu1029/HVPNet)]

- **LFNet:** Ke Chen, Ling Zhou, Guangqi Jiang, Gengshen Wu, Yi Liu, Shoukun Xu.
   "Liquid Fusion of Heterogeneous Representations Towards General Salient Object Detection." ECCV (2026).
  [[paper](https://arxiv.org/abs/2606.26849)] [[code](https://github.com/cke520/LFNet)]

- **DCR-SAM:** Wenbin Liao, Hao Zhu, Yike Ma, Hao Jiang, Feng Dai.
   "Efficient SAM3 Adaptation for Multi-Class Semantic Segmentation via Dense Competitive Representations." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.27960)] [[code](https://github.com/set-path/DCR-SAM)]

- **URNet:** Guoan Xu, Zhengxue Wang, Yang Xiao, Ligeng Chen, Guangwei Gao, Dongchen Zhu.
   "URNet: A Unified Reparameterized Network for Efficient RGB-D Semantic Segmentation." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2608.05671)] [[code](https://github.com/Wild-Stephen/URNet)]

- **UniDAS:** Yan Zhou.
   "Unified Depth-Aware Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835026)] [[code]( )]

- **H2Net:** Jinyu Han, Changguang Wu, Fuming Sun, Mengyin Wang, Jinhui Tang.
   "H²Net: Homo- and Heterogeneous Networks for Unified Segmentation." IJCAI (2026).
  [[paper](https://ijcai-preprints.s3.us-west-1.amazonaws.com/2026/5959.pdf)]  [[project](https://h2net-ijcai26.github.io/)]  [[code](https://github.com/hjy0518/H2Net)]

- **CLIP-Guided SAM:** Shayan Jalilian, Abdul Bais.
   "CLIP-Guided SAM: Parameter-Efficient Semantic Conditioning for Promptable Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2605.24807)] [[code]( )]

- **UNVEIL:** Yu-Huan Wu, Yun Liu, Liangli Zhen.
   "SAM 3 Sees More Than It Detects: Promptable Concept Maps Beyond Categories." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.25747)] [[code](https://github.com/yuhuan-wu/UNVEIL)]

- **UCD-SAM3:** Hao Wang, Yuxuan Zhang, Wei Yang.
   "Universal Concept Disruption for SAM3 Image Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.05983)] [[code]( )]

- **BiRefNet-V2:** Peng Zheng, Deng-Ping Fan, Binglu Wang, Nicu Sebe.
   "BiRefNet-V2: Rethinking Bilateral Reference for High-Resolution Dichotomous Image Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.11272)] [[code](https://github.com/ZhengPeng7/BiRefNet-V2)]

- **MAD:** Zhuo Dong, Chenxu Zhang, Lei Zhang.
   "Mask First, Attribute Second: Training-free Joint Salient and Camouflaged Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.19573)] [[code]( )]

- **SegDis:** Dingning Luo, Shuo Dou, Tong Jiang, Xianfeng Li.
   "SegDis: Foreground Segmentation Followed by Type Discrimination for Salient and Camouflaged Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.11378)] [[code]( )]

- **BED-SAM2:** Tyler Rust, Dara McNally, Kyle O'Donnell, Colin Kelly, Chandra Kambhamettu.
   "BED-SAM2: Boundary-Enhanced-Depth SAM2 via Monocular Geometric Priors." CVPRW (2026).
  [[paper](https://arxiv.org/abs/2605.24893)] [[code](https://github.com/TylerRust-1/BED-SAM2)]
  
- **RUAC:** Hongyou Zhou, Marc Toussaint, Ling Shao, Zihan Ye.
   "Segment Anything with Robust Uncertainty-Accuracy Correlation." ICML (2026). 
  [[paper](https://arxiv.org/abs/2605.10603)] [[code](https://hongyouzhou.github.io/ruac/)]
  
- **DiveSeg:** Zhiyang Chen, Chen Zhang, Hao Fang, Runmin Cong.
   "Empowering DINO Representations for Underwater Instance Segmentation via Aligner and Prompter." AAAI (2026).
  [[paper](https://arxiv.org/abs/2511.08334)] [[code](https://github.com/ettof/Diveseg)]

- **TAG:** Hao Zhu, Heyu Sun, Shuo Jin, Jiayu Xiao, Feng Dai.
   "TAG: Calibrating SAM3 for Universal Image Segmentation without Dense Supervision." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.14651)] [[code](https://github.com/MiSsU-HH/TAG_SAM3)]

- **VFMamba:** .
   "VFMamba: Multi-Token Visual Foreground Mamba for Foreground Segmentation." arXiv (2026).
  [[paper]( )] [[code](https://github.com/duan-song/VFMamba)]

- **UniRefDet:** .
   "UniRefDet: Universal Referring Detection of Salient and Camouflaged Objects in Unconstrained Scenes." Openreview (2026).
  [[paper](https://openreview.net/forum?id=4iqm0y67ff)] [[code]( )]

- **FuseAdapt:** Xin Zhang, Robby T. Tan.
   "FuseAdapt: Parameter-Efficient Multimodal Fusion for Semantic Segmentation with Missing Modalities." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.21779)] [[code](https://devinxzhang.github.io/FuseAdapt-Page/)]

- **UMSS:** Haitian Zhang, Thai Duy Nguyen, Xiangyuan Wang, Mohan Liu, Lin Wang.
   "UMSS: Towards Unsupervised Multi-modal Semantic Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2607.12372)] [[code]( )]

- **SPDA-SAM:** Yihan Shang, Wei Wang, Chao Huang, Xinghui Dong.
   "SPDA-SAM: A Self-prompted Depth-Aware Segment Anything Model for Instance Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2602.06335)] [[code]( )]

- **DFormer++:** Bo-Wen Yin; Jiao-Long Cao; Dan Xu; Ming-Ming Cheng; Qibin Hou.
   "DFormer++: Improving RGBD Representation Learning for Semantic Segmentation." TPAMI (2026).
  [[paper](https://ieeexplore.ieee.org/document/11365989)] [[code](https://github.com/VCIP-RGBD/DFormer)] [[DFormer-SOD](https://github.com/VCIP-RGBD/DFormer-SOD)]

- **LFX:** Fei Teng, Lingxin Huang, Buyin Deng, Kai Luo, Boyuan Zheng, Zheng Fang, Hong Zheng, Kunyu Peng, Jiaming Zhang, Yaonan Wang, Kailun Yang.
   "LFX: Fusion-Form-Flexible Light Field Modeling for Dense Semantic Segmentation and Salient Object Detection." TCSVT (2026).
  [[paper](https://arxiv.org/abs/2503.00747)] [[code](https://github.com/FeiT-FeiTeng/LFX)]

- **RGB-X Fusion:** Chen Yu, Lu Jialiang, Li Xuewei, Li Xi.
   "General Intelligence-Driven RGB-X Fusion： A Survey." JIG (2026).
  [[paper](https://www.cjig.cn/zh/article/doi/10.11834/jig.260229/)] [[code](https://github.com/yuyuxiazhu-pixel/RGB-X-fusion-technologies)]  

  
### 2025

- **SAM3-Adapter:** Tianrun Chen, Runlong Cao, Xinda Yu, Lanyun Zhu, Chaotao Ding, Deyi Ji, Cheng Chen, Qi Zhu, Chunyan Xu, Papa Mao, Ying Zang.
   "SAM3-Adapter: Efficient Adaptation of Segment Anything 3 for Camouflage Object Segmentation, Shadow Detection, and Medical Image Segmentation." TPAMI (2025). [[paper](https://arxiv.org/abs/2511.19425)] [[code](https://tianrun-chen.github.io/SAM-Adaptor/)]

- **SAM2-UNeXT:** Xinyu Xiong, Zihuang Wu, Lei Zhang, Lei Lu, Ming Li, Guanbin Li.
   "SAM2-UNeXT: An Improved High-Resolution Baseline for Adapting Foundation Models to Downstream Segmentation Tasks." arXiv (2025).
  [[paper](https://arxiv.org/abs/2508.03566)] [[code](https://github.com/WZH0120/SAM2-UNeXT)]

- **DSU-Net:** Yimin Xu, Fan Yang, Bin Xu.
   "DSU-Net:An Improved U-Net Model Based on DINOv2 and SAM2 with Multi-scale Cross-model Feature Enhancement." arXiv (2025).
  [[paper](https://arxiv.org/abs/2503.21187)] [[code](https://github.com/CheneyXuYiMin/SAM2DINO-Seg)]
  
- **SAM2-UNet:** Xinyu Xiong, Zihuang Wu, Shuangyi Tan, Wenxue Li, Feilong Tang, Ying Chen, Siying Li, Jie Ma, Guanbin Li.
   "SAM2-UNet: Segment Anything 2 Makes Strong Encoder for Natural and Medical Image Segmentation." VINT (2026).
  [[paper](https://arxiv.org/abs/2408.08870)] [[code](https://github.com/WZH0120/SAM2-UNet/)]

- **SAMRefiner:** Yuqi Lin, Hengjia Li, Wenqi Shao, Zheng Yang, Jun Zhao, Xiaofei He, Ping Luo, Kaipeng Zhang.
   "SAMRefiner: Taming Segment Anything Model for Universal Mask Refinement." ICLR (2026).
  [[paper](https://arxiv.org/abs/2502.06756)] [[code](https://github.com/linyq2117/samrefiner)]
  
- **Seg-R1:** Zuyao You, Zuxuan Wu.
   "Seg-R1: Segmentation Can Be Surprisingly Simple with Reinforcement Learning." arXiv (2025).
  [[paper](https://arxiv.org/abs/2506.22624)] [[code](https://geshang777.github.io/seg-r1.github.io/)]

- **EVP:** Weihuang Liu, Xi Shen, Chi-Man Pun, Xiaodong Cun.
   "Explicit Visual Prompting for Universal Foreground Segmentations." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/11197268/)] [[code](https://github.com/NiFangBaAGe/Explicit-Visual-Prompt)]
  
- **CamoDiffusion:** Ke Sun; Zhongxi Chen; Xianming Lin; Xiaoshuai Sun; Hong Liu; Rongrong Ji.
   "Conditional Diffusion Models for Camouflaged and Salient Object Detection." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/10834569)] [[code](https://github.com/Rapisurazurite/CamoDiffusion)]
  
- **VSCode-V2:** Ziyang Luo; Nian Liu; Xuguang Yang; Dingwen Zhang; Deng-Ping Fan; Fahad Shahbaz Khan.
   "VSCode-V2: Dynamic Prompt Learning for General Visual Salient and Camouflaged Object Detection With Two-Stage Optimization." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/11264365)] [[code](https://github.com/congvvc/InstructSeg)]

- **USCNet/USC12K:** Zhangjun Zhou, Yiping Li, Chunlin Zhong, Jianuo Huang, Jialun Pei, Hua Li, He Tang.
   "Rethinking Detecting Salient and Camouflaged Objects in Unconstrained Scenes." ICCV (2025).
  [[paper](https://arxiv.org/abs/2412.10943)] [[code](https://github.com/ssecv/USCNet)]

- **SENet:** Chao Hao, Zitong Yu, Xin Liu, Jun Xu, Huanjing Yue, Jingyu Yang.
   "A Simple yet Effective Network based on Vision Transformer for Camouflaged Object and Salient Object Detection." TIP (2025).
  [[paper](https://arxiv.org/abs/2402.18922)] [[code](https://github.com/Fanye12/SENet)]

- **DAD:** Jiepan Li; Wei He; Fangxiao Lu; Hongyan Zhang.
   "Toward Complex Backgrounds: A Unified Difference-Aware Decoder for Binary Segmentation." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/11175179)] [[code](https://github.com/Henryjiepanli/DAD)]
  
- **Seamless Detection:** Yi Liu, Chengxin Li, Xiaohui Dong, Lei Li, Dingwen Zhang, Shoukun Xu, Jungong Han.
   "Seamless Detection: Unifying Salient Object Detection and Camouflaged Object Detection." ESWA (2025).
  [[paper](https://arxiv.org/abs/2412.16840)] [[code](https://github.com/liuyi1989/Seamless-Detection)]
  
- **CPAL:** Ye Liu, Pengfei Wu, Miaohui Wang, Jun Liu.
   "CPAL: Cross-Prompting Adapter With LoRAs for RGB+X Semantic Segmentation." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/10857375)] [[code](https://github.com/abelny56/CPAL)]
  
- **FOCUS:** Zuyao You, Lingyu Kong, Lingchen Meng, Zuxuan Wu. 
   "FOCUS: Towards Universal Foreground Segmentation." AAAI (2025).
  [[paper](https://arxiv.org/abs/2501.05238)] [[project](https://geshang777.github.io/focus.github.io/)] [[code](https://github.com/geshang777/FOCUS)]

- **Controllable-LPMoE:** Yanguang Sun, Jiawei Lian, Jian Yang, Lei Luo. 
   "Controllable-LPMoE: Adapting to Challenging Object Segmentation via Dynamic Local Priors from Mixture-of-Experts." ICCV (2025).
  [[paper](https://arxiv.org/abs/2510.21114)] [[code](https://github.com/CSYSI/Controllable-LPMoE)]
  
- **OmniSegmentor:** Bo-Wen Yin, Jiao-Long Cao, Yuming Chen, Ming-Ming Cheng, Qibin Hou.
   "OmniSegmentor: A Flexible Multi-Modal Learning Framework for Semantic Segmentation." NeurIPS (2025).
  [[paper](https://openreview.net/forum?id=Kdqzbx8YGU)] [[code](https://github.com/VCIP-RGBD/DFormer)]
  
- **MixPrompt:** Zhiwei Hao, Zhongyu Xiao, Jianyuan Guo, Li Shen, Yong Luo, Han Hu, Dan Zeng.
   "MixPrompt: Efficient Mixed Prompting for Multimodal Semantic Segmentation." NeurIPS (2025).
  [[paper](https://openreview.net/forum?id=jt9iMeQQvM)] [[code](https://github.com/xiaoshideta/MixPrompt)]  

- **StitchFusion:** Bingyu Li, Da Zhang, Zhiyuan Zhao, Junyu Gao, Xuelong Li.
   "StitchFusion: Weaving Any Visual Modalities to Enhance Multimodal Semantic Segmentation." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2408.01343)] [[code](https://github.com/LiBingyu01/StitchFusion)]
  
- **Sigma:** Zifu Wan, Pingping Zhang, Yuhao Wang, Silong Yong, Yaqi Xie.
   "Sigma: Siamese Mamba Network for Multi-Modal Semantic Segmentation." WACV (2025).
  [[paper](https://arxiv.org/abs/2404.04256)] [[code](https://github.com/zifuwan/Sigma)]

### 2024

- **SAM2-Adapter:** Tianrun Chen, Ankang Lu, Lanyun Zhu, Chaotao Ding, Chunan Yu, Deyi Ji, Zejian Li, Lingyun Sun, Papa Mao, Ying Zang.
   "SAM2-Adapter: Evaluating & Adapting Segment Anything 2 in Downstream Tasks: Camouflage, Shadow, Medical Image Segmentation, and More." arXiv (2024).
  [[paper](https://arxiv.org/abs/2408.04579)] [[code](https://tianrun-chen.github.io/SAM-Adaptor/)]

- **Spider:** Xiaoqi Zhao, Youwei Pang, Wei Ji, Baicheng Sheng, Jiaming Zuo, Lihe Zhang, Huchuan Lu.
   "Spider: A Unified Framework for Context-dependent Concept Segmentation." ICML (2024).
  [[paper](https://arxiv.org/abs/2405.01002)] [[code](https://github.com/Xiaoqi-Zhao-DLUT/Spider-UniCDSeg)]

- **Conv-LoRA:** Zihan Zhong, Zhiqiang Tang, Tong He, Haoyang Fang, Chun Yuan.
   "Convolution Meets LoRA: Parameter Efficient Finetuning for Segment Anything Model." ICLR (2024).
  [[paper](https://arxiv.org/abs/2401.17868)] [[code](https://github.com/autogluon/autogluon/tree/master/examples/automm/Conv-LoRA)]
  
- **VSCode:** Ziyang Luo, Nian Liu, Wangbo Zhao, Xuguang Yang, Dingwen Zhang, Deng-Ping Fan, Fahad Khan, Junwei Han.
   "VSCode: General Visual Salient and Camouflaged Object Detection with 2D Prompt Learning." CVPR (2024).
  [[paper](https://arxiv.org/abs/2311.15011)] [[code](https://github.com/Sssssuperior/VSCode)]

- **OMG-Seg:** Xiangtai Li, Haobo Yuan, Wei Li, Henghui Ding, Size Wu, Wenwei Zhang, Yining Li, Kai Chen, Chen Change Loy.
   "OMG-Seg: Is One Model Good Enough For All Segmentation?." CVPR (2024).
  [[paper](https://arxiv.org/abs/2401.10229)] [[code](https://github.com/lxtGH/OMG-Seg)]
  
- **GateNet:** Xiaoqi Zhao, Youwei Pang, Lihe Zhang, Huchuan Lu, Lei Zhang.
   "Towards Diverse Binary Segmentation via A Simple yet General Gated Network." IJCV (2024).
  [[paper](https://arxiv.org/abs/2303.10396)] [[code](https://github.com/Xiaoqi-Zhao-DLUT/GateNet-RGB-Saliency)]

- **SAM-Not-Perfect:** Wei Ji, Jingjing Li, Qi Bi, Tingwei Liu, Wenbo Li, Li Cheng.
   "Segment Anything Is Not Always Perfect: An Investigation of SAM on Different Real-world Applications." MIR (2024).
  [[paper](https://link.springer.com/article/10.1007/s11633-023-1385-0)] [[code](https://github.com/LiuTingWed/SAM-Not-Perfect)]

- **BiRefNet:** Peng Zheng, Dehong Gao, Deng-Ping Fan, Li Liu, Jorma Laaksonen, Wanli Ouyang, Nicu Sebe.
   "Bilateral Reference for High-Resolution Dichotomous Image Segmentation." CAAI AIR (2024).
  [[paper](https://arxiv.org/abs/2401.03407)] [[code](https://github.com/ZhengPeng7/BiRefNet)]

- **MVGNet:** Xiaogang Song; Pengfei Zhang; Xiaofeng Lu; Xinhong Hei; Rongrong Liu.
   "A Universal Multi-View Guided Network for Salient Object and Camouflaged Object Detection." TCSVT (2024).
  [[paper](https://ieeexplore.ieee.org/document/10568109)] [[code](https://github.com/Otanh1900/MVGNet)]
  
  
### 2023

- **SAM-Adapter:** Tianrun Chen, Lanyun Zhu, Chaotao Ding, Runlong Cao, Yan Wang, Zejian Li, Lingyun Sun, Papa Mao, Ying Zang.
   "SAM Fails to Segment Anything? -- SAM-Adapter: Adapting SAM in Underperformed Scenes: Camouflage, Shadow, Medical Image Segmentation, and More." arXiv (2023).
  [[paper](https://arxiv.org/abs/2304.09148)] [[code](https://tianrun-chen.github.io/SAM-Adaptor/)]

- **UJSCOD:** Aixuan Li, Jing Zhang, Yunqiu Lv, Tong Zhang, Yiran Zhong, Mingyi He, Yuchao Dai.
   "Joint Salient Object Detection and Camouflaged Object Detection via Uncertainty-aware Learning." arXiv (2023).
  [[paper](https://arxiv.org/abs/2307.04651)] [[cvpr21](https://openaccess.thecvf.com/content/CVPR2021/papers/Li_Uncertainty-Aware_Joint_Salient_Object_and_Camouflaged_Object_Detection_CVPR_2021_paper.pdf)] [[project](https://npucvr.github.io/UJSCOD/)] [[code](https://github.com/baneitixiaomai/joint_sod_cod)]

- **CMX:** Jiaming Zhang, Huayao Liu, Kailun Yang, Xinxin Hu, Ruiping Liu, Rainer Stiefelhagen.
   "CMX: Cross-Modal Fusion for RGB-X Semantic Segmentation with Transformers." TITS (2023).
  [[paper](https://arxiv.org/abs/2203.04838)] [[code](https://github.com/huaaaliu/RGBX_Semantic_Segmentation)]


  
## Video Object Segmentation


[[Awesome-Video-Object-Segmentation](https://github.com/gaomingqi/Awesome-Video-Object-Segmentation)]


### 2027

- **MOSEv2:** Henghui Ding, Kaining Ying, Chang Liu, Shuting He, Xudong Jiang, Yu-Gang Jiang, Philip H.S. Torr, Song Bai.
   "MOSEv2: A More Challenging Dataset for Video Object Segmentation in Complex Scenes." TPAMI (2027).
  [[paper](https://arxiv.org/abs/2508.05630)] [[code](https://github.com/henghuiding/MOSE-api)]

- **TMR:** .
   "Boosting MLLM-SAM2 Referring Video Object Segmentation via Temporal Memory Reading." ICLR (2027).
  [[paper](https://openreview.net/forum?id=JL0wsKX7aw)] [[code]( )]

- **DTP:** .
   "Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=wHXCRJMtNq)] [[code]( )]

- **CER-RVS:** .
   "CER-RVS: Contrastive Evidence Reflection for Agentic Referring Video Object Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=ZURr9DUuu3)] [[code]( )]

- **CaReVOS:** .
   "CaReVOS: Causal Reasoning Across Missing Events for Video Object Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=YtvWJGtGzI)] [[code]( )]

- **MEMOIR:** .
   "MEMOIR: Region-Level Graph Memory for Long-Term Video Object Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=9kGzeI4Wgn)] [[code]( )]

- **MemCAM:** Andrea Marelli, Alessandro Ardenghi, Giacomo Boracchi, Luca Magri.
   "Unlocking Cross-Attention in Label-Scarce Regimes: A Weakly Supervised Approach for Video Semantic Segmentation." WACV (2027).
  [[paper](https://arxiv.org/abs/2611.18324)] [[code](https://github.com/andreamarelli99/MemCAM)]

- **MSI:** Hai-Anh Le, Le-Trung Nguyen, Enzo Tartaglione.
   "Efficient Memory-Constrained Video Object Segmentation via Subspace Optimization." WACV (2027).
  [[paper](https://arxiv.org/abs/2611.28087)] [[code](https://github.com/Hai-Anh-LE/MSI_WACV2027)]

- **E-MAPS:** Adonay Demewez Gebremedhin, Mohamad Alansari, Wessam Shehieb, Muzammal Naseer, Hasan AlMarzouqi, Sajid Javed, Naoufel Werghi.
   "E-MAPS: Event-Based Promptable Video Segmentation with Memory-as-Prompt." WACV (2027).
  [[paper](https://arxiv.org/abs/2611.33017)] [[code](https://github.com/adonaydem/emaps-wacv)]

- **SAM2-DA-CDS:** Adonay Demewez Gebremedhin, Mohamad Alansari, Wessam Shehieb, Muzammal Naseer.
   "Distractors are the Real Enemy: Visual Distraction Adversarial Perturbations on SAM2-Based Video Tracking and Segmentation." WACV (2027).
  [[paper](https://arxiv.org/abs/2611.32011)] [[code](https://adonaydem.github.io/sam2-da-page/)]



### 2026

- **RobustPVOS:** Sohyun Lee, Yeho Gwon, Lukas Hoyer, Konrad Schindler, Christos Sakaridis, Suha Kwak.
   "Robust Promptable Video Object Segmentation." CVPR (2026).
  [[paper](https://arxiv.org/abs/2605.12006)] [[code](https://sohyun-l.github.io/RobustPVOS_project_page/)]

- **VidEoMT:** Narges Norouzi, Idil Esen Zulfikar, Niccolò Cavagnero, Tommie Kerssies, Bastian Leibe, Gijs Dubbelman, Daan de Geus.
   "VidEoMT: Your ViT is Secretly Also a Video Segmentation Model." CVPR (2026).
  [[paper](https://arxiv.org/abs/2602.17807)] [[code](https://github.com/tue-mps/videomt)]

- **Dual-Agent:** Valay Bundele, Susmit Agrawal, Mehran Hosseinzadeh, The Nam Nguyen, Hendrik P.A. Lensch.
   "When Trackers Fail: VLM-Guided Verification and Recovery for Robust Video Object Segmentation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.15929)] [[code](https://valaybundele.github.io/Dual-Agent/)]

- **AUV:** Ruiqi Shen, Chang Liu, Henghui Ding.
   "Attack-Inference Aligned Universal Adversarial Attacks on Video Object Segmentation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2611.32658)] [[code](https://github.com/FudanCVL/AUV)]

- **CLEAR:** Tianlu Zhang, Guiguang Ding, Jungong Han.
   "Beyond [SEG] Tokens: Training-Free Video Reasoning Segmentation via Counterfactual Inference and Contrastive Concept." NeurIPS (2026).
  [[paper](https://openreview.net/forum?id=COCvlkVmrv)]  

- **STVG-R1:** Xiaowen Zhang, Zhi Gao, Licheng Jiao, Lingling Li, Qing Li.
   "STVG-R1: Incentivizing Instance-Level Reasoning and Grounding in Videos via Reinforcement Learning." ICLR (2026).
  [[paper](https://arxiv.org/abs/2602.11730)] [[code](https://stvg-r1.github.io/)]

- **FaVOS:** Jihwan Hong, Woohyeon Park, Jaeik Kim, Jaeyoung Do.
   "When Predicting Nothing Beats SAM 3: Revisiting Evaluation in Video Object Segmentation." NeurIPS E&D (2026).
  [[paper](https://arxiv.org/abs/2610.02946)] [[code](https://aidaslab.github.io/FaVOS/)]

- **QST-SAM:** Xin Liu, Weijia Li, Tao Chen, Hongsong Wang, Guo-Sen Xie, Caifeng Shan & Fang Zhao.
   "QST-SAM: Leveraging Cross-Modal Instructions for Few-Shot Referring Video Object Segmentation." ECCV (2026).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-032-37372-4_9)] [[code]( )]

- **EMC:** Yiwen Jiang, Zhengtong Zhu, Ruixin Zhang, Jiaqing Fan.
   "Unlocking Motion in Expressions: Temporal Calibration for Referring Video Object Segmentation." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2608.16332)] [[code](https://github.com/Jeven7/EMC)]

- **HyperVOS:** Aoran Yang, Xinnan Shi, Minyu Li, Jiaqing Fan.
   "HyperVOS: Video Object Segmentation via Hyperbolic Matching." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835633)] [[code](https://github.com/RaRYoMe/HyperVOS)]

- **PARSE-VOS:** Bingrui Zhao, Lin Yuanbo Wu, Xiangtian Fan, Ruyi He, Ximing Li.
   "Unleashing Hierarchical Reasoning: An LLM-Driven Framework for Training-Free Referring Video Object Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835939)] [[code]( )]

- **ProtoSAM2:** Yadang Chen, ZhengTao Yin, Dichao Li, Chuanyan Hao.
   "Beyond Visual Similarity: ProtoSAM2 for Long-Term VOS via Adaptive Motion and Prototype Refinement." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3836193)] [[code]( )]

- **POLAR:** Zhixuan Liu, Jiaqing Fan, Zhengtong Zhu, Fanzhang Li.
   "POLAR: Polarized Text Differentials for Referring Video Object Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3834973)] [[code](https://github.com/Louis-zxLiu/POLAR)]

- **OSBA:** Hao Fang; Runmin Cong; Baoyuan Wu; Sam Kwong.
   "One Shot, One Kill: One-Shot Backdoor Attacks on Video Object Segmentation." TIFS (2026).
  [[paper](https://ieeexplore.ieee.org/document/11844340)] [[code]( )]

- **M2-SAM2:** Le Liang; Fu Rong; Fengyuan Liu; Lefei Zhang.
   "M2-SAM2: Rethinking SAM2 with Mamba-MoE for Referring Video Object Segmentation." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11595846)] [[code]( )]

- **SMART:** Fang Gao; Lei Shi; Yan Jin; Hanbo Zheng; Qingbao Huang; Jun Yu.
   "Say, Move, and Remember: Enhancing SAM2 for Referring Video Segmentation via Motion Modeling and Key Action-Aware Memory." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11672817)] [[code](https://github.com/GXU-LIPE/SMART)]

- **ReVEAL:** Zhongyuan Bao, Cunjie He, Lejun Zhang, Zenglin Xu, Yanwei Fu.
   "ReVEAL: Eliciting Role-Aware Latent Visual Evidence from MLLMs for Reasoning Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2610.41257)] [[code](https://github.com/Lexarymade/ReVEAL)]

- **VIGIL:** Valay Bundele, Susmit Agrawal, Mehran Hosseinzadeh, Hendrik P. A. Lensch.
   "Evidence-Driven Failure Diagnosis and Recovery for Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.38601)] [[code](https://valaybundele.github.io/VIGIL/)]

- **AMaSa2VA:** Jingfeng Gou, Zhengyuan Cao, Chengrui Lu, Jisheng Dang, Bimei Wang, Hong Peng, Jingwen Zhao, Bin Hu, Qi Tian, Tat-Seng Chua.
   "Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.16148)] [[code](https://github.com/18180000/AMaSa2VA)]

- **ReSight:** Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi.
   "ReSight: Agentic Tracking for Referring Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.25148)] [[code]( )]

- **UAV-RVOS:** Kai Ye, Guangyue Meng, Jianghang Lin, Jiayi Ji, Pingyang Dai, Liujuan Cao.
   "UAV-RVOS: A Benchmark and Representation-Centric Adaptation for Online Aerial Referring Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2612.31850)] [[code]( )]

- **SGG:** Fu Rong, Fengyuan Liu, Meng Lan, Cong Yang, Qian Zhang, Lefei Zhang.
   "SGG: Semantically Grounded Generation for Referring Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.40670)] [[code]( )]

- **MoVISA:** Ruining Zhao, Ho Kei Cheng, Alexander G Schwing.
   "MoVISA: Multi-Token Reasoning for Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.28956)] [[code]( )]
  
- **ReflexTrack:** Yuanjia Li, Tianyang Xu, Tao Zhou, Zhangyong Tang, Xiao-Jun Wu, Josef Kittler.
   "ReflexTrack: A Feedback-Driven Agent for Training-Free Referring Video Object Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2607.24098)] [[code]( )]


### 2025

- **ReferDINO:** Tianming Liang, Kun-Yu Lin, Chaolei Tan, Jianguo Zhang, Wei-Shi Zheng, Jian-Fang Hu.
   "ReferDINO: Referring Video Object Segmentation with Visual Grounding Foundations." ICCV (2025).
  [[paper](https://arxiv.org/abs/2501.14607)] [[code](https://github.com/iSEE-Laboratory/ReferDINO)]

- **Tenet:** Ci-Siang Lin, Min-Hung Chen, I-Jieh Liu, Chien-Yi Wang, Sifei Liu, Yu-Chiang Frank Wang.
   "Temporal Prompting Matters: Rethinking Referring Video Object Segmentation." ICCV (2025).
  [[paper](https://arxiv.org/abs/2510.07319)] [[code]( )]

  
### 2024 and Before

- **ReferFormer:** Jiannan Wu, Yi Jiang, Peize Sun, Zehuan Yuan, Ping Luo.
   "Language as Queries for Referring Video Object Segmentation." CVPR (2022).
  [[paper](https://arxiv.org/abs/2201.00487)] [[code](https://github.com/wjn922/ReferFormer)]

  

## Salient Object Detection

[[Awesome-salient-object-detection](https://github.com/visionxiang/awesome-salient-object-detection)]

[[SOD-CNNs-based-code-summary](https://github.com/jiwei0921/SOD-CNNs-based-code-summary-)]

[[RGBD-SODsurvey](https://github.com/taozh2017/RGBD-SODsurvey)]


### 2027

- **SaliLLM/FOCUS:** Wenzhuo Zhao, Xiuzhi Li, Zhongkuan Mao, Ronghao Xian, Yao Jiang, Zhao Gao, Keren Fu, Qijun Zhao, Jian Cheng.
   "Is It Time for the Renaissance of Salient Object Detection in the Era of MLLMs?." AAAI (2027).
  [[paper](https://arxiv.org/abs/2607.29222)] [[code](https://github.com/wz-zhao/MLLM-SOD)]

- **ATR:** Kunpeng Wang, Shuo Zhang, Qiao Lin Ye.
   "Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.28143)] [[code](https://github.com/Angknpng/ATR)]

- **FMINet:** Guanqun Ding, Ziyi Chen, Weide Liu, Yuming Fang, Zizhi Huang.
   "FMINet: Frequency decoupled cross-modal interaction network for RGB-D salient object detection." PR (2027).
  [[paper](https://www.sciencedirect.com/science/article/pii/S003132032602368X)]

- **LAANet:** Anzhi Wang, Jintao Wu, Yun Liu.
   "Lightweight attention-aware fusion network based on state-space model for V-D-T salient object detection." NN (2027).
  [[paper](https://www.sciencedirect.com/science/article/pii/S089360802601035X)] [[code](https://github.com/GZNU-WJT/LAANet)]

- **MIE-SAM:** Ze Li, Ying Ying Zhang, Shuai Zhang, Zhi Peng Wang.
   "Multi-modal interaction enhanced segment anything model (MIE-SAM) for RGB-T salient object detection." NN (2027).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0893608026010439)] [[code](https://github.com/Aazzz66/MIE-SAM)]

- **THNet:** Xianyu Lu, Qiming Mai, Weixiong Wang, Haitao Chen.
   "THNet: Transformer-driven hierarchical feature perception network for UAV-based unregistered RGB-T image salient object detection." NN (2027).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0893608026013997)]

- **UCMNet:** Tong Zhu, Yingle Fan.
   "UCMNet: Dual spatial reliability-and-compalementarity modeling for RGB-D salient object detection." ASOC (2027).
  [[paper](https://www.sciencedirect.com/science/article/pii/S1568494626020545)] [[code]( )]


### 2026

- **S3AM:** Ruichao Hou, Boyue Xu, Tongwei Ren, Dongming Zhou, Gangshan Wu, Jinde Cao.
   "S3AM: A Single-Stream SAM with Reliability-Calibrated Frequency Adapter for Multi-modal Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.17475)] [[code](https://github.com/xuboyue1999/SSSAM)]

- **DISCNet:** Lin Hong, Chenhui Wang, Linan Deng, Yuning Cui, Yu Zhang, Xin Wang, Bojian Zhang, Xingchen Yang, Fumin Zhang.
   "Discrepancy-Informed Structural Coordination for Underwater Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2605.15535)] [[code](https://github.com/LinHong-HIT/DISCNet)]

- **DCGNet:** Hua Li, Yongjie Weng, Yutong Li, Zhiyuan Li, Runmin Cong, Sam Kwong.
   "Rethinking Conditional Generation for Underwater Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2607.01825)] [[code]( )]

- **OC-SOD:** Fuxi Zhang, Yifan Wang, Hengrun Zhao, Zhuohan Sun, Changxing Xia, Lijun Wang, Huchuan Lu, Yangrui Shao, Chen Yang, Long Teng.
   "Revisiting Salient Object Detection from an Observer-Centric Perspective." arXiv (2026).
  [[paper](https://arxiv.org/abs/2602.06369)] [[code](https://github.com/Dustzx/OC_SOD)]
  
- **Samba+:** Wenzhuo Zhao, Keren Fu, Jiahao He, Xiaohong Liu, Qijun Zhao, Guangtao Zhai.
   "Samba+: General and Accurate Salient Object Detection via A More Unified Mamba-based Framework." arXiv (2026).
  [[paper](https://arxiv.org/abs/2602.01593)] [[code](https://github.com/Jia-hao999/Samba)]

- **MIMONet:** Zhaojian Yao, Wei Gao, Tiesong Zhao, Hui Yuan, Sam Kwong.
   "MIMONet: Multi-scale Input and Multi-scale Output Network for Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.25733)] [[code]( )]

- **GeoDistill:** Xuehao Wang, Jiaxin Hua, Runmei Li, Zhenyu Wu, Chenglizhao Chen, Ke Gu, Aimin Hao.
   "When Depth Hurts: Reliability-Aware Geometry Distillation for Depth-Free RGB-D Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.03378)] [[code]( )]

- **FMRR:** Haifa Zhang, Yijing Wang, Zhiqiang Zuo.
   "Interference-Aware Frequency-Domain Fusion for Multi-Modal Saliency Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2611.37120)] [[code]( )]

- **RCSR:** Yuan Xiang, Matteo Rossi, Yingzhou Chen.
   "Rank-Consistent Set Reasoning for Co-Salient Object Detection." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.13706)] [[code]( )]

- **RDVSv2:** Tianyu Li, Jiahao He, Keren Fu, Qijun Zhao.
   "RDVSv2: A Large-scale Benchmark for RGB-D Video Salient Object Detection." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2607.25392)] [[code](https://github.com/ltynick/RDVSv2)]

- **S3OD:** Yanfeng Liu, Xingyu Chen, Lefei Zhang.
   "S3OD: Bridging Segment Anything Model and Semi-Supervised Learning for Salient Object Detection in Aerial Imagery." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3836228)] [[code](https://github.com/lyf0801/S3OD)]

- **RA-SOD:** Hongbo Gao, Zhengyu Li, Xueru Nie, Dihao Zhu, Lijun Zhao, Yunke Wang, Chang Xu.
   "RA-SOD: Reliability-Aware RGB-T Salient Object Detection under Modality Degradation." ECCV (2026).
  [[paper](https://arxiv.org/abs/2609.12622)] [[code](https://github.com/zaoxienian/RA-SOD)]

- **G-SalAlignMamba:** Haixiao Gao, Yimin Zheng, Mengke Song, Linyou Xiao, Tian-Tian Zhang, Zhi-Ri Tang.
   "G-SalAlignMamba: Geometry-Aware Vision Mamba for Dual-Modal Salient Object Detection." IJCAI (2026).
  [[paper](https://ijcai-preprints.s3.us-west-1.amazonaws.com/2026/3160.pdf)] [[code](https://github.com/PC1-99/G-SalAlignMamb)]

- **M4-SAM:** Jiyuan Liu, Jia Lin, Xiaofei Zhou, Runmin Cong, Deyang Liu, Zhi Liu.
   "M4-SAM: Multi-Modal Mixture-of-Experts with Memory-Augmented SAM for RGB-D Video Salient Object Detection." CVPR (2026).
  [[paper](https://arxiv.org/abs/2605.11760)] [[code](https://github.com/HankLiu2020/M4-SAM)]

- **UMFNet:** Mianzhao Wang, Fan Shi, Xu Cheng, Chen Jia, Shengyong Chen.
   "Uncertainty-Aware Modality Fusion for Unaligned RGB-T Salient Object Detection." CVPR (2026).
  [[arXiv](https://arxiv.org/abs/2612.00898)] [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Uncertainty-Aware_Modality_Fusion_for_Unaligned_RGB-T_Salient_Object_Detection_CVPR_2026_paper.html)] [[code](https://arxiv.org/abs/2612.00898)]
  
- **TF-SSD:** Zhijin He, Shuo Jin, Siyue Yu, Shuwei Wu, Bingfeng Zhang, Li Yu, Jimin Xiao.
   "TF-SSD: A Strong Pipeline via Synergic Mask Filter for Training-free Co-salient Object Detection." CVPR (2026).
  [[paper](https://arxiv.org/abs/2604.00549)] [[code](https://github.com/hzz-yy/TF-SSD)]
  
- **SimpleDiffusion:** Shuo Zhang, Jiaming Huang, Wenbing Tang, Jing Liu, LI HAN, Jiandun Li, Hongchun Yuan, Zizhu Fan.
   "SimpleDiffusion: A Lightweight and Efficient Conditional Diffusion Model for Multi-Modal Salient Object Detection." AAAI (2026).
  [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/38272)] [[code]( )]
  
- **CMoE:** Kunpeng Wang, Feifan Sun, Keke Chen.
   "Taming Cascaded Mixture-of-Experts for Modality-missing Multi-modal Salient Object Detection." AAAI (2026).
  [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/37959)] [[code](https://github.com/Angknpng/CMoE)]
  
- **SAM-DAQ:** Jia Lin, Xiaofei Zhou, Jiyuan Liu, Runmin Cong, Guodao Zhang, Zhi Liu, Jiyong Zhang.
   "SAM-DAQ: Segment Anything Model with Depth-guided Adaptive Queries for RGB-D Video Salient Object Detection" AAAI (2026).
  [[paper](https://arxiv.org/abs/2511.09870)] [[code](https://github.com/LinJ0866/SAM-DAQ)]
  
- **TPS-SCL:** Lupiao Hu, Fasheng Wang, Fangmei Chen, Fuming Sun, Haojie Li.
   "Breaking Alignment Barriers: TPS-Driven Semantic Correlation Learning for Alignment-Free RGB-T Salient Object Detection" AAAI (2026).
  [[paper](https://arxiv.org/abs/2512.21856)] [[code](https://github.com/HTUTU2/TPS-SCL)]

- **S2A:** Qiangqiang Zhou, Yang Luo, Yong Chen, Jiawei Xu.
   "S2A:Semantic-to-Spatial Alignment for Alignment-Free RGB-T Salient Object Detection" arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.27413)] [[code]( )]
  
- **S3OD:** Orest Kupyn, Hirokatsu Kataoka, Christian Rupprecht.
   "S3OD: Towards Generalizable Salient Object Detection with Synthetic Data." ICLR (2026).
  [[paper](https://arxiv.org/abs/2510.21605)] [[code](https://github.com/KupynOrest/s3od)]
  
- **GLASSNet:** Morteza Moradi, Mohammad Moradi, Simone Palazzo, Ali Borji, Concetto Spampinato.
   "Global-Local Feature Decoding with Adapter-Guided SAMv2 for Salient Object Detection." ICPR (2026).
  [[paper](https://arxiv.org/abs/2605.02616)] [[code]( )]
  
- **DGSSM:** Suklav Ghosh, Arijit Sur, Pinaki Mitra.
   "DGSSM: Diffusion guided state-space models for multimodal salient object detection." ICPR (2026).
  [[paper](https://arxiv.org/abs/2604.17585)] [[code]( )]
  
- **MMSOD:** Chaojun Cen; Fei Li; Zhenbo Li.
   "MMSOD: Mixture-of-experts with Adapter for Multimodal Salient Object Detection." IJCNN (2026).
  [[paper](https://ieeexplore.ieee.org/document/11228833)] [[code]( )]
  
- **HMaT-D:** Hanzhong Tan; Yedong Zhang; Lingfeng Zhang; Jun Li; Tao Hu; Fukui Wu.
   "Multi-Modal Hierarchical Fusion with Cross-Agent for RGB-D Salient Object Detection." ICASSP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11463330)] [[code](https://github.com/liangjiaxiaoqi/HMaT-D)]
  
- **MSANet:** Hanzhong Tan; Yedong Zhang; Lingfeng Zhang; Jun Li; Tao Hu; Fukui Wu. 
   "Multi-Scale and Multi-Modal Selective Fusion for RGB-D Video Salient Object Detection." ICASSP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11461712)] [[code](https://github.com/sa5uke/MSANet)]
  
- **PUTNet:** Jingyi Xu; Xin Deng; Minglang Qiao; Lai Jiang; Mai Xu.
   "Phase Consistency Prior Driven RGB-D Salient Object Detection." TPAMI (2026).
  [[paper](https://ieeexplore.ieee.org/document/11673835)] [[code](https://github.com/JingyiXu404/PUTNet)]

- **LiTR-2654/AFCRNet:** Chang Xu; Qingwu Li; Shukai Zhao; Hao Li.
   "Asymmetric Feature Consistency Reinforcement Network for Visual-Depth-Thermal Salient Object Detection and a New Benchmark." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11515002)] [[code](https://github.com/215HH/LiTR-2654)]

- **OV-USIS:** Zhiyuan Li; Hua Li; Chongyi Li; He Tang; Sam Kwong; Runmin Cong.
   "Beyond Known Categories: Exploring Open-Vocabulary Salient Instance Segmentation for Underwater Scenes." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11844473)] [[code](https://github.com/Linzy0227/OV-USIS)]

- **SAM2-RS:** Jing Sun; Siyu Liang; Yu Zhao.
   "Unleashing the Potential of Segment Anything Model 2 for Efficient ORSI Salient Object Detection." TGRS (2026).
  [[paper](https://ieeexplore.ieee.org/document/11503468)] [[code](https://github.com/wellMachine/SAM2-RS/)]

- **CLNet:** Mengyin Wang; Gaojie Xing; Junyu Ba; Bo Wang; Fasheng Wang; Fuming Sun.
   "Harnessing the Power of SAM2 for Weakly Supervised Salient Object Detection in Optical Remote Sensing Images." TGRS (2026).
  [[paper](https://ieeexplore.ieee.org/document/11854584)] [[code](https://github.com/xingggao/CLNet)]

- **SHP-SAM:**  Fen Xiao; Ruozhuo Huang; Zhenwei Wu; Xieping Gao. 
   "Scribble-guided Hierarchical Prompt for SAM-Based Weakly Supervised Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11479339)] [[code](https://github.com/XTU-ICIPL/SHP-SAM)]

- **SpikeSOD:**  Jingjie Shang; Bangning Luo; Guoqi Li; Xiaochen Bo; Yuan Wang. 
   "SpikeSOD: Directly Training Spiking Neural Network for Multimodal Saliency Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11653217)] [[code](https://github.com/luobnn/SpikeSOD)]
  
- **SPLG-Mamba:**  Yi Xu, Ruichao Hou, Tongwei Ren, Gangshan Wu. 
   "SPLG-Mamba: Structure-Preserving Local-Global Mamba Network for Salient Object Detection in Optical Remote Sensing Images." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.29626)] [[code](https://github.com/yxu9910/SPLG-Mamba)]

- **MambaDif:**  Jinsheng Yang; Bineng Zhong; Qihua Liang; Yufei Tan; Haiying Xia; Shuxiang Song. 
   "Mamba-Driven Diffusion Model for Salient Object Detection in Optical Remote Sensing Images." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11333347)] [[code]( )]
  
- **PRNet:**  Yunping Zheng; Ke Xu; Mudar Sarem. 
   "PRNet: Prior-Guided Rectification Network for RGB-D Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11770373)] [[code](https://github.com/permitor/PRNet)]

- **NESS-Net:**  Yunping Zheng; Hao Li; Shiqiang Shu; Ke Xu; Mudar Sarem. 
   "NESS-Net: An NAMLab Edge-Guided and Scribble-Supervised Swin-Transformer Net for RGB-D Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11430602)] [[code](https://github.com/EricLie-c/NESS-Net)]

- **TriFuse:**  Huan Yu; Jingru Yang; Jin Wang; Kaixiang Huang; Fengtao Deng; Guodong Lu. 
   "TriFuse: Revisiting Visible-Thermal-Depth Salient Object Detection through an Unbiased Quality Lens." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11775817)] [[code](https://github.com/FisherYuuri/TriFuse)]

- **UGNet:**  Huizhi Wang; Feng Shao; Hangwei Chen; Xiongli Chai; Zhiyi Mo; Qiuping Jiang. 
   "UGNet: A Unified Generative Network for RGB-D, RGB-T and V-D-T Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11816160)] [[code]( )]

- **RSONet:**  Bin Wan; Runmin Cong; Xiaofei Zhou; Hao Fang; Chengtao Lv; Sam Kwong. 
   "RSONet: Region-Guided Selective Optimization Network for RGB-T Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11428245)] [[code]( )]

- **CANet:**  Xiaogang Song; Hexiang Huang; Qin Zhao; Xinwei Guo; Xinhong Hei. 
   "Cross-Modal Alignment and High-Frequency Refinement for RGB-D Salient Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11739526)] [[code]( )]

- **DRNet:**  Nana Yu; Jie Wang; Yahong Han. 
   "Low-Light Salient Object Detection via Representation Decoupling." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11494060)] [[code]( )]
  
- **DiffRGBD:**  Shixiang Shi; Gongyang Li; Runmin Cong; Shunxin Xiao; Weisi Lin. 
   "Diffusion-driven RGB-D Salient Object Detection with Temporal Modulation." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11483127)]
  [[code](https://github.com/Shixiang02/DiffRGBD)]
  
- **WeakS2Diff_SOD:** Wenqi Si, Gongyang Li, Shixiang Shi, Weisi Lin. 
   "Weakly-Supervised RGB-D Salient Object Detection via SAM-driven Pseudo Annotation and State Space Interaction-based Diffusion." TMM (2026).
  [[paper](https://arxiv.org/abs/2607.15041)] [[code](https://github.com/Switch457/WeakS2Diff_SOD)]

- **PADNet:** Yuting Yang; Licheng Jiao; LingLing Li; Xu Liu; Fang Liu; Wenping Ma. 
   "Physics-inspired Anisotropic Diffusion Learning for Scribble-supervised RGB-D Salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11793831)]  [[code](https://github.com/yutinyang/PADNet)]

- **STENet:** Jianlin Chen, Gongyang Li, Zhijiang Zhang, Liang Chang, Dan Zeng. 
   "STENet: Superpixel Token Enhancing Network for RGB-D Salient Object Detection." TMM (2026).
  [[paper](https://arxiv.org/abs/2603.21999)]  [[code](https://github.com/Mark9010/STENet)]

- **FDNet:** Feng Yan; Xiaoheng Jiang; Yang Lu; Jiale Cao; Runmin Cong; Mingliang Xu. 
   "Frequency Decoupled Cross-Modal Network With Query Refinement for RGB-D Salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11718612)]  [[code]( )]

- **SAMSOD:**  Zhengyi Liu, Xinrui Wang, Xianyong Fang, Zhengzheng Tu, Linbo Wang. 
   "SAMSOD: Rethinking SAM Optimization for RGB-T Salient Object Detection." TMM (2026).
  [[paper](https://arxiv.org/abs/2510.03689)] [[code](https://github.com/liuzywen/SAMSOD)]

- **S3GNet:**  Yanyan Peng, Tingfa Xu, Yao Xiao, Peifu Liu, Shuyan Bai, Fengxiang Xu, Jianan Li. 
   "Spectral-Spatial Synergistic Guided Network for Hyperspectral Salient Object Detection." TMM (2026).
  [[paper](https://arxiv.org/abs/2607.21032)] [[code](https://github.com/pppyy0799/S3GNet)]

- **MFDR-Net:**  Liuxin Bao; Yuxuan Luo; Xiaofei Zhou; Runmin Cong; Jiuwen Cao; Yu Zhou. 
   "Lightweight Mamba-Based Frequency Decomposition-Reconstruction Network for V-D-T Salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11657529)] [[code](https://github.com/Lx-Bao/MFDR-Net)]

- **MAN:**  Yang Yang; Nianchang Huang; Qiang Zhang; Jungong Han; Jin Huang. 
   "Modality Adaptive Network for Arbitrary Modality Salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11341917)] [[code]( )]

- **CMFNet:**  Jingyu Wu; Fuming Sun; Mingyu Lu; Haojie Li. 
   "Cross-Modal Fusion with Mixture-of-Experts for Efficient RGB-D Salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11441976)] [[code]( )]
  
- **SMAFormer:** Yang Wu; Shenglong Hu; Kaihua Zhang; Lingyan Liang; Yaqian Zhao; Gang Dong. 
   "Learning Semantic-level Multi-modal Alignment Transformer for RGB-D Co-salient Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11427030)] [[code]( )]
  
- **SAM-CLNet:** Wujie Zhou; Beibei Tang; Xiena Dong; Fangfang Qiang. 
   "Prompt Then Refine: Prompt-Free SAM-Enhanced Collaborative Learning Network for Detecting Salient Objects in Underwater Images." TNNLS (2026).
  [[paper](https://ieeexplore.ieee.org/document/11436117)] [[code](https://github.com/BeibeiIsFreshman/SAM-USOD)]
  
- **DINOv3-SAM:** Wujie Zhou; Beibei Tang; Xiena Dong; Fangfang Qiang. 
   "Knowledge Distillation from DINOv3-Guided SAM for Lightweight Underwater Salient Object Detection." Under Review (2026).
  [[paper]( )] [[code](https://github.com/BeibeiIsFreshman/DINOv3_SAM)]
  
- **TCFNet:** Lisha Cui; Feidie Li; Zhaoyang Ge; Linlin Zhai; Luchao Ma; Xiaoheng Jiang. 
   "Text-Prompted Cross-Modal Feature Fusion Network for RGB-D Salient Defect Detection." TCE (2026).
  [[paper](https://ieeexplore.ieee.org/document/11396002)] [[code]( )]
  
- **CPENet:** Lina Gao; Haikun Chen; Yonggang Zhang; Yulong Huang. 
   "Collaborative Prior-Enhanced RGB-D Salient Object Detection Network for Intelligent IoT Perception Devicesn." IoTJ (2026).
  [[paper](https://ieeexplore.ieee.org/document/11370867)] [[code](https://github.com/blossom-lv/CPENet)]

- **TPCA-Net:** Haixiao Gao; Yimin Zheng; Linyou Xiao; Yanhua Chen; Kechen Song; Wenhao Wu. 
   "Thermal-Physics Inspired Cross-Modal Alignment for AAV-Based RGB-T Salient Object Detection." JSTARS (2026).
  [[paper](https://ieeexplore.ieee.org/document/11548681)] [[code](https://github.com/PC1-99/TPCA-Net)]

- **CRTFS:**  Zeyang Zhang, Hui Li, Tianyang Xu, Xiaojun Wu, Muhammad Awais, Josef Kittler. 
   "A Color Information Driven Collaborative Training of Dual Task Parallel Network for Visible and Thermal Infrared Image Fusion and Saliency Object Detection." IJCV (2026).
  [[paper](https://link.springer.com/article/10.1007/s11263-026-02793-4)] [[code](https://github.com/Yukarizz/CRTFS)]
  
- **TSOD:**  Zhihao Wu, Jie Wen, Linlin Shen, Xiaopeng Fan, Yong Xu, Jian Yang, David Zhang. 
   "Weakly Supervised Salient Object Detection with Text Supervision." IJCV (2026).
  [[paper](https://link.springer.com/article/10.1007/s11263-025-02728-5)] [[code]( )]
  
- **LiSalNet:** Habib Khan, Muhammad Talha Usman, JaKeoung Koo.
   "Efficient RGB-D saliency detection via hierarchical heterogeneous alignment with parallel focus units." PR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320326022557)] [[code](https://github.com/habib1402/LiSalNet)]

- **DENet:** Xiaogang Song, Xiaolong Zhang, Qin Zhao, Bingxing Wei, Xinwei Guo, Xinhong Hei.
   "Depth correction and edge guidance network for RGB-D salient object detection." PR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320326002438)] [[code]( )]
  
- **WXSOD:** Quan Chen, Xiong Yang, Bolun Zheng, Rongfeng Lu, Xiaokai Yang, Yu Liu, Xiaofei Zhou.
   "A benchmark for robust salient object detection in adverse weather conditions." PR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320326009684)] [[code](https://github.com/C-water/WXSOD)]
  
- **LESOD:** Mingyu Zhong , Jing Sun , Fasheng Wang, Fuming Sun. 
   "LESOD: Lightweight and Efficient Network for RGB-D Salient Object Detection." PR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320325007630)] [[code](https://github.com/mingyu6346/LESOD)]
  
- **BCNet:** Yang Yang, Nianchang Huang, Qiang Zhang, Jungong Han. 
   "Mitigating Fusion Bias for RGB-D Salient Object Detection." PR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320325007952)] [[code]( )]

- **SMFNet:** Jiahao He, Daerji Suolang, Keren Fu, Qijun Zhao.
   "Unleashing the Power of Motion and Depth: A Selective Fusion Strategy for RGB-D Video Salient Object Detection." KBS (2026).
  [[arXiv](https://arxiv.org/abs/2507.21857)] [[paper](https://www.sciencedirect.com/science/article/pii/S0950705126012359)] [[code](https://github.com/Jia-hao999/SMFNet)]

- **S2ANet:** Yaoqi Sun, Bin Wan, Wu Jian, Wenyao Zhu, Liaoliang Tao.
   "S2ANet: Semantic-Spatial Driven Alignment Salient Object Detection Network in UAV-based Unregistered RGB-T Image." NN (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0893608026008683)] [[code]( )]
  
- **SPGNet:** Haixiao Gao, Chong Li, Yimin Zheng, Zhi-Ri Tang, Guanghua Yang.
   "Unaligned RGB and Thermal Salient Object Detection via structure-aware prior guidance." EAAI (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0952197626009504)] [[code](https://github.com/ghx-2004/SPGNet)]
  
- **MPCANet:** Haixiao Gao, Yimin Zheng, Chong Li, Linyou Xiao, Tian-Tian Zhang, Yanhua Chen.
   "MPCANet: Multi-physical prior guided cross-modal attention and fusion network for RGB-T salient object detection." ESWA (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0957417426012200)] [[code](https://github.com/taromm/MPCANet)]
  
- **RGB-T SOD Survey:** Chunyuan Chen, Shujuan Li, Ji Du, Weiyun Liang, Bin Wang, Jing Xu.
   "RGB-thermal salient object detection: A survey." CSR (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S1574013726001097)] [[code](https://github.com/LLiSJ-web/Awesome-Salient-Object-Detection)]

- **DCNet:** Yuanfeng Liu, Shibai Yin, Jiaxin Zhu, Xin Liu, Taixiang Jiang, Ivan V. Bajić, Yee-hong Yang.
   "DCNet: Adapting segment anything model to RGB-D salient object detection via texture-semantic fusion guidance." ASOC (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S1568494626019824)] [[code]( )]

- **MVF:** Fangfang Liang, Lijuan Duan, Wei Ma, Bo Liu, Guanghui Zhang.
   "MVF: Multimodal Variational Fusion for RGB-D Salient Object Detection." ESWA (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0957417426038716)] [[code](https://github.com/LCVISLAB/MVF)]

- **DRMI:** Shengxia Gao, Weiyi Wei, Yongxin Shi, Zhou Huang.
   "Depth Reliability-aware Cross-modal Learning with Mutual Information Constraint for RGB-D Salient Object Detection." ESWA (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0957417426041722)] [[code]( )]

- **DEGFNet:** Hegui Zhu, Hongrui Tian, Ziyang Zhang.
   "Dual-stage enhancement and coarse-fine gating fusion for RGB-D salient object detection." ESWA (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0957417426004343)] [[code]( )]
  
- **TAWNet:** Jiazheng Wu, Zhenxue Chen, Qingqiang Guo, Chengyun Liu, Zhenyan Wang, Qinggang Meng.
   "TAWNet: Three-dimensional Adaptive Weighted Network for RGB-D Salient Object Detection." KBS (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0950705126005800)] [[code](https://github.com/Karry-Wu/TAWNet)]

- **PGFNet:** Tong Zhu, Yingle Fan.
   "PGFNet: A Precision-Guided Fusion Network Based on Conditional Precision Modeling for Multimodal Salient Object Detection." KBS (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0950705126020332)] [[code]( )]

- **GAPNet:** Yu-Huan Wu, Wei Liu, Zi-Xuan Zhu, Zizhou Wang, Yong Liu, Liangli Zhen.
   "GAPNet: A Lightweight Framework for Image and Video Salient Object Detection via Granularity-aware Paradigm." MIR (2026).
  [[paper](https://link.springer.com/article/10.1007/s11633-025-1593-x)] [[code](https://github.com/yuhuan-wu/GAPNet)]

- **CENet:** Deguo Yang, Xinyi Zhang, Jie Yan.
   "CENet: cross-modal bidirectional fusion and edge-aware refinement for RGB-D salient object detection." TVCJ (2026).
  [[paper](https://link.springer.com/article/10.1007/s00371-026-04791-6)] [[code](https://github.com/Shaonian235/CENet)]

- **CAGE-Net:** Haomin Liu, Lu Zhang, Yunzhi Zhuge, Huchuan Lu.
   "CAGE-Net: Cross-modal Alignment and Gated Enhancement Network for RGB-D Video Salient Object Detection." PRL (2026).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0167865526003387)] [[code]( )]

- **UDR-Mamba:** Ning Li, Jiaxin Li, Xiwen Yang, Jianhang Shi, Haojie Wu, Gaochao Yang.
   "UDR-Mamba: A Depth-Structured Reliability-Guided Mamba Framework for RGB-D Underwater Salient Object Detection." preprint (2026).
  [[paper](https://www.researchsquare.com/article/rs-10496350/v1)] [[code]( )]

- **PENet:** Chang Kou, Jinyu Han, Mengyin Wang.
   "Rethinking RGB-D salient object detection." MMSJ (2026).
  [[paper](https://link.springer.com/article/10.1007/s00530-025-02163-z)] [[code]( )]

### 2025

- **CSOD:** Runmin Cong; Zhiyang Chen; Hao Fang; Sam Kwong; Wei Zhang. 
   "Breaking Barriers, Localizing Saliency: A Large-scale Benchmark and Baseline for Condition-Constrained Salient Object Detection." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/11297835)] [[code](https://rmcong.github.io/proj_CSOD.html)]
  
- **STDNet:** Zhuo Su; Li Liu; Matthias Müller; Jiehua Zhang; Diana Wofk; Ming-Ming Cheng. 
   "Rapid Salient Object Detection With Difference Convolutional Neural Networks." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/11072100)] [[code](https://github.com/hellozhuo/stdnet)]
  
- **ConTriNet:** Hao Tang; Zechao Li; Dong Zhang; Shengfeng He; Jinhui Tang. 
   "Divide-and-Conquer: Confluent Triple-Flow Network for RGB-T Salient Object Detection." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/10778650)] [[code](https://github.com/CSer-Tang-hao/ConTriNet_RGBT-SOD)]

- **ASTE-AL:** Zhenyu Wu; Wei Wang; Lin Wang; Yacong Li; Fengmao Lv; Qing Xia. 
   "Pixel is All You Need: Adversarial Spatio-Temporal Ensemble Active Learning for Salient Object Detection." TPAMI (2025).
  [[paper](https://ieeexplore.ieee.org/document/10711208)] [[code](https://github.com/wuzhenyubuaa/ASTE-AL)]

- **OBB-SOD:** Zhihao Wu, Yong Xu, Jian Yang, David Zhang. 
   "Weakly Supervised Salient Object Detection With Oversize Bounding Box." IJCV (2025).
  [[paper](https://link.springer.com/article/10.1007/s11263-025-02482-8)] [[code](https://github.com/Horatio9702/OBB-SOD)]

- **UniSOD:** Kunpeng Wang; Zhengzheng Tu; Chenglong Li; Zhengyi Liu; Bin Luo.
   "Unified-Modal Salient Object Detection via Adaptive Prompt Learning." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/11082344)] [[code](https://github.com/Angknpng/UniSOD)]

- **HyPSAM:** Ruichao Hou; Xingyuan Li; Tongwei Ren; Dongming Zhou; Gangshan Wu; Jinde Cao.
   "HyPSAM: Hybrid Prompt-Driven Segment Anything Model for RGB-Thermal Salient Object Detection." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/11177578)] [[code](https://github.com/milotic233/HyPSAM)]

- **FreqSal:** Pengfei Lyu, Xiaosheng Yu, Pak-Hei Yeung, Chengdong Wu, Jagath C. Rajapakse.
   "Deep Fourier-Embedded Network for RGB and Thermal Salient Object Detection." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/11230613)] [[code](https://github.com/JoshuaLPF/FreqSal)]
  
- **HENet:** Haoran Gao, Fasheng Wang, Mengyin Wang, Fuming Sun, and Haojie Li.
   "Highly Efficient RGB-D Salient Object Detection With Adaptive Fusion and Attention Regulation." TCSVT (2025).
  [[paper](https://ieeexplore.ieee.org/document/10758288)] [[code](https://github.com/BojueGao/HENet)]
  
- **IFENet:** Liuxin Bao; Xiaofei Zhou; Bolun Zheng; Runmin Cong; Haibing Yin; Jiyong Zhang.
   "IFENet: Interaction, Fusion, and Enhancement Network for V-D-T Salient Object Detection." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/10841969)] [[code](https://github.com/Lx-Bao/IFENet)]
  
- **TwinsTNet:** Pengfei Lyu; Xiaosheng Yu; Jianning Chi; Hao Wu; Chengdong Wu; Jagath C. Rajapakse.
   "TwinsTNet: Broad-View Twins Transformer Network for Bi-Modal Salient Object Detection." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/10982382)] [[code](https://github.com/JoshuaLPF/TwinsTNet)]
  
- **SATNet:** Songsong Duan, Xi Yang, Nannan Wang, Xinbo Gao. 
   "Lightweight RGB-D Salient Object Detection from a Speed-Accuracy Tradeoff Perspective." TIP (2025).
  [[paper](https://arxiv.org/abs/2505.04758)] [[code](https://github.com/duan-song/SATNet)]
  
- **DualGazeNet:** Yu Zhang, Haoan Ping, Yuchen Li, Zhenshan Bing, Fuchun Sun, Alois Knoll.
   "DualGazeNet: A Biologically Inspired Dual-Gaze Query Network for Salient Object Detection." arXiv (2025).
  [[paper](https://arxiv.org/abs/2511.18865)] [[code](https://github.com/jeremypha/DualGazeNet)]
  
- **TripleNet:** Liyuan Chen, Ming-Hsuan Yang, Jian Pu, Zhonglong Zheng.
   "TripleNet: Exploiting Complementary Features and Pseudo-Labels for Semi-Supervised Salient Object Detection." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/11142954)] [[code]( )]
  
- **CSNet:** Huankang Guan; Jiaying Lin; Rynson W. H. Lau.
   "A Contrastive-Learning Framework for Unsupervised Salient Object Detection." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/10964591)] [[code]( )]
  
- **DiffSOD:** Mengke Song, Luming Li, Xu Yu, Chenglizhao Chen.
   "Pushing the Boundaries of Salient Object Detection: A Denoising-Driven Approach." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/11031107)] [[code](https://github.com/MengkeSong/DiffSOD)]
  
- **DPPNet:** Junbin Yuan, Yiqi Wang, Zhoutao Wang, Qingzhen Xu, Bharadwaj Veeravalli, Xulei Yang.
   "DPPNet: A Depth Pixel-Wise Potential-Aware Network for RGB-D Salient Object Detection." TMM (2025).
  [[paper](https://ieeexplore.ieee.org/document/10882929)] [[code](https://github.com/danielfaster/DPPNet)]

- **ORSIDiff:** Jinyu Han; Jing Sun; Fasheng Wang; Fuming Sun; Haojie Li.
   "ORSIDiff: Diffusion Model for Salient Object Detection in Optical Remote Sensing Images." TGRS (2025).
  [[paper](https://ieeexplore.ieee.org/document/11032144)] [[code]( )]

- **DiffORSINet:** Yaoyao Hou; Ting Li.
   "DiffORSINet: Salient Object Detection in Optical Remote Sensing Images via Conditional Diffusion Model." TGRS (2025).
  [[paper](https://ieeexplore.ieee.org/document/11300912)] [[code](https://github.com/hyy-qd/DiffORSINet/)]

- **SSLMRE:** Lina Gao, Bing Liu, Ping Fu, Mingzhu Xu, Yonggang Zhang, Yulong Huang.
   "Self-Supervised Pretraining With Multimodality Representation Enhancement for Salient Object Detection in RGB-D Images." TIM (2025).
  [[paper](https://ieeexplore.ieee.org/document/10909241)] [[code]( )]
  
- **DFINet:** Huizhi Wang; Hui Guo; Xiongli Chai; Baoyang Mu; Feng Shao.
   "Cognition-Inspired Dynamic Feature Integration Network for RGB-D and RGB-T Salient Object Detection." TIM (2025).
  [[paper](https://ieeexplore.ieee.org/document/11131311)] [[code]( )]

- **AGSS:** Chenglizhao Chen; Mengke Song; Shanchen Pang; Chong Peng.
   "Adapting Generic RGB-D Salient Object Detection for Specific Traffic Scenarios." TITS (2025).
  [[paper](https://ieeexplore.ieee.org/document/10952378)] [[code](https://github.com/MengkeSong/AGSS)]

- **IF-USOD:** Genji Yuan, Jintao Song, Jinjiang Li.
   "IF-USOD: Multimodal information fusion interactive feature enhancement architecture for underwater salient object detection." INFFUS (2025).
  [[paper](https://www.sciencedirect.com/science/article/pii/S1566253524005840)] [[code]( )]
  
- **STAMF:** Qianwen Ma Xiaobo Li, Bincheng Li, Zhen Zhu, Jing Wu, Feng Huang, Haofeng Hu.
   "STAMF: Synergistic transformer and mamba fusion network for RGB-Polarization based underwater salient object detection." INFFUS (2025).
  [[paper](https://www.sciencedirect.com/science/article/pii/S1566253525002556)] [[code](https://github.com/Kingwin97/STAMF)]
  
- **TFL-Net:** Liming Huang, Aojun Gong.
   "Trigonometric feature learning for RGBD and RGBT image salient object detection." KBS (2025). [[paper](https://www.sciencedirect.com/science/article/pii/S0950705124015697)] [[code](https://github.com/huanglm-me/TFL-Net)]
  
- **SSNet:** Gargi Panda, Soumitra Kundu, Saumik Bhattacharya, Aurobinda Routray.
   "SSNet: Saliency Prior and State Space Model-based Network for Salient Object Detection in RGB-D Images." arXiv (2025).
  [[paper](https://arxiv.org/abs/2503.02270)] [[code]( )] 

- **TCFNet:** Chengbang Yang, Anzhi Wang, Chunhong Ren, Yun Shao.
   "Enhancing Salient Object Detection in RGB-D Videos via Tri-modal Complementary Fusion." TVCJ (2025).
  [[paper](https://link.springer.com/article/10.1007/s00371-025-04239-3)] [[code](https://github.com/yangchengbang/TCFNet)]
  
- **Samba:** Jiahao He, Keren Fu, Xiaohong Liu, Qijun Zhao.
   "Samba: A Unified Mamba-based Framework for General Salient Object Detection." CVPR (2025).
  [[paper](https://www.kerenfu.top/sources/CVPR2025_Samba.pdf)] [[code](https://github.com/Jia-hao999/Samba)]
  
- **VCP:** Jie Wang, Nana Yu, Zihao Zhang, Yahong Han.
   "Visual Consensus Prompting for Co-Salient Object Detection." CVPR (2025).
  [[paper](https://arxiv.org/abs/2504.14254)] [[code](https://github.com/WJ-CV/VCP)]
  
- **UVT20K/PCNet:** Kunpeng Wang, Keke Chen, Chenglong Li, Zhengzheng Tu, Bin Luo.
   "Alignment-Free RGB-T Salient Object Detection: A Large-scale Dataset and Progressive Correlation Network." AAAI (2025).
  [[paper](https://arxiv.org/abs/2412.14576)] [[code](https://github.com/Angknpng/PCNet)]
  
- **DiMSOD:** Shuo Zhang, Jiaming Huang, Wenbing Tang, Yan Wu, Terrence Hu, Xiaogang Xu, Jing Liu.
   "DiMSOD: A Diffusion-Based Framework for Multi-Modal Salient Object Detection." AAAI (2025).
  [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/33096)] [[code]( )]
  
- **LFMamba:** Xinbo Geng, Fan Shi, Xu Cheng, Chen Jia, Meng Zhao, Shengyong Chen.
   "LFMamba: Focal Stack-aware State Space Modeling for Light Field Salient Object Detection." ACM MM (2025).
  [[paper](https://dl.acm.org/doi/10.1145/3746027.3755654)] [[code]( )]
  
- **LEAF-Mamba:** Lanhu Wu, Zilin Gao, Hao Fei, Mong-Li Lee, Wynne Hsu.
   "LEAF-Mamba: Local Emphatic and Adaptive Fusion State Space Model for RGB-D Salient Object Detection." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2509.18683)] [[code]( )]

- **UMMSOD:** Chaojun Cen, Fei Li, Zhenbo Li. 
   "Unified Multi-modal Salient Object Detection via Frequency Prompt and Adapter Tuning." ICMR (2025).
  [[paper](https://dl.acm.org/doi/abs/10.1145/3731715.3733459)] [[code]( )]
  
- **KAN-SAM:** Xingyuan Li, Ruichao Hou, Tongwei Ren, Gangshan Wu. 
   "KAN-SAM: Kolmogorov-Arnold Network Guided Segment Anything Model for RGB-T Salient Object Detection." ICME (2025).
  [[paper](https://arxiv.org/abs/2504.05878)] [[code](https://github.com/milotic233/KAN-SAM)]
  
- **SaliencyCLIP-SAM:** Ying Yuan, Yingying Zhang, Shuai Zhang, Hongjuan Wang.
   "SaliencyCLIP-SAM: Bridging Text and Image Towards Text-Driven Salient Object Detection." ICIG (2025).
  [[paper](https://link.springer.com/chapter/10.1007/978-981-95-3393-0_3)] [[code]( )]

### 2024

- **ViDSOD-100:** Junhao Lin, Lei Zhu, Jiaxing Shen, Huazhu Fu, Qing Zhang, Liansheng Wang. 
   "ViDSOD-100: A New Dataset and a Baseline Model for RGB-D Video Salient Object Detection." IJCV (2024). [[paper](https://link.springer.com/article/10.1007/s11263-024-02051-5)] [[code](https://github.com/jhl-Det/RGBD_Video_SOD)]
  
- **CPNet:** Xihang Hu, Fuming Sun, Jing Sun, Fasheng Wang, Haojie Li. 
   "Cross-Modal Fusion and Progressive Decoding Network for RGB-D Salient Object Detection." IJCV (2024). [[paper](https://link.springer.com/article/10.1007/s11263-024-02020-y)] [[code](https://github.com/hu-xh/CPNet)]
  
- **RDVS:** Ao Mou; Yukang Lu; Jiahao He; Dingyao Min; Keren Fu; Qijun Zhao. 
   "Salient Object Detection in RGB-D Videos." TIP (2024). [[paper](https://ieeexplore.ieee.org/document/10759589)] [[code](https://github.com/kerenfu/RDVS/)]
  
- **QSFNet:** Liuxin Bao, Xiaofei Zhou, Xiankai Lu, Yaoqi Sun, Haibing Yin, Zhenghui Hu, Jiyong Zhang, Chenggang Yan. 
   "Quality-aware Selective Fusion Network for V-D-T Salient Object Detection." TIP (2024). [[paper](https://arxiv.org/abs/2405.07655)] [[code](https://github.com/Lx-Bao/QSFNet)]
  
- **AM SOD:** Nianchang Huang, Yang Yang, Ruida Xi, Qiang Zhang, Jungong Han, Jin Huang. 
   "Salient Object Detection From Arbitrary Modalities." TIP (2024). [[paper](https://arxiv.org/abs/2405.03352)] [[code](https://github.com/nexiakele/AMSODFirst)]
  
- **DCMT:** Hao Chen; Feihong Shen; Ding Ding; Yongjian Deng; Chao Li. 
   "Disentangled Cross-Modal Transformer for RGB-D Salient Object Detection and Beyond." TIP (2024). [[paper](https://ieeexplore.ieee.org/document/10436554)] [[code]( )]
  
- **FasterSal:** Jin Zhang; Ruiheng Zhang; Lixin Xu; Xiankai Lu; Yushu Yu; Min Xu. 
   "FasterSal: Robust and Real-time Single-Stream Architecture for RGB-D Salient Object Detection." TMM (2024). [[paper](https://ieeexplore.ieee.org/document/10814716)] [[code]( )]
  
- **EM-Trans:** Geng Chen; Qingyue Wang; Bo Dong; Ruitao Ma; Nian Liu; Huazhu Fu. 
   "EM-Trans: Edge-Aware Multimodal Transformer for RGB-D Salient Object Detection." TNNLS (2024). [[paper](https://ieeexplore.ieee.org/document/10433541)] [[code]( )]
  
- **DWFPRNet:** Yi Luo; Feng Shao; Baoyang Mu; Hangwei Chen; Zhuo Li; Qiuping Jiang. 
   "Dynamic Weighted Fusion and Progressive Refinement Network for Visible-Depth-Thermal Salient Object Detection." TCSVT (2024). [[paper](https://ieeexplore.ieee.org/document/10556617)] [[code]( )]

- **LAFB:** Kunpeng Wang, Zhengzheng Tu, Chenglong Li, Cheng Zhang, Bin Luo. 
   "Learning Adaptive Fusion Bank for Multi-modal Salient Object Detection." TCSVT (2024).
  [[paper](https://arxiv.org/abs/2406.01127)] [[code](https://github.com/Angknpng/LAFB)]
  
- **DMSSN:** Haolin Qin; Tingfa Xu; Peifu Liu; Jingxuan Xu; Jianan Li. 
   "DMSSN: Distilled Mixed Spectral–Spatial Network for Hyperspectral Salient Object Detection." TGRS (2024).
  [[paper](https://ieeexplore.ieee.org/abstract/document/10475351)] [[code](https://github.com/q2479‍0‍36243/DMSSN)]
  
- **SACNet:** Kunpeng Wang, Danying Lin, Chenglong Li, Zhengzheng Tu, Bin Luo. 
   "Alignment-Free RGBT Salient Object Detection: Semantics-guided Asymmetric Correlation Network and A Unified Benchmark." TMM (2024). [[paper](https://arxiv.org/abs/2406.00917)] [[code](https://github.com/Angknpng/SACNet)]
  
- **DGFNet:** Fen Xiao, Zhengdong Pu, Jiaqi Chen, Xieping Gao. 
   "DGFNet: Depth-Guided Cross-Modality Fusion Network for RGB-D Salient Object Detection." TMM (2024). [[paper](https://ieeexplore.ieee.org/document/10202585/)] [[code]( )]
  
- **SI-SOD:** Feiran Li, Qianqian Xu, Zhiyong Yang, Runmin Cong, Xiaochun Cao, Qingming Huang. 
   "Size-invariance Matters: Rethinking Metrics and Losses for Imbalanced Multi-object Salient Object Detection." ICML (2024). [[paper](https://arxiv.org/abs/2405.09782)] [[code](https://github.com/Ferry-Li/SI-SOD)]
  
- **MambaSOD:** Yue Zhan, Zhihong Zeng, Haijun Liu, Xiaoheng Tan, Yinli Tian. 
   "MambaSOD: Dual Mamba-Driven Cross-Modal Fusion Network for RGB-D Salient Object Detection." arXiv (2024). [[paper](https://arxiv.org/abs/2410.15015)] [[code](https://github.com/YueZhan721/MambaSOD/)] 

### 2023

- **VDT-2048:** Kechen Song; Jie Wang; Yanqi Bao; Liming Huang; Yunhui Yan. 
   "A Novel Visible-Depth-Thermal Image Dataset of Salient Object Detection for Robotic Visual Perception." TMECH (2023).
  [[paper](https://ieeexplore.ieee.org/document/9931143)] [[code](https://github.com/VDT-2048/VDT-Dataset)]

- **USOD10K/TC-USOD:** Lin Hong; Xin Wang; Gan Zhang; Ming Zhao. 
   "USOD10K: A New Benchmark Dataset for Underwater Salient Object Detection." TIP (2023).
  [[paper](https://ieeexplore.ieee.org/document/10102831)] [[code](https://github.com/LinHong-HIT/USOD10K)]

- **CATNet:** Fuming Sun; Peng Ren; Bowen Yin; Fasheng Wang; Haojie Li. 
   "CATNet: A Cascaded and Aggregated Transformer Network for RGB-D Salient Object Detection." TMM (2023).
  [[paper](https://ieeexplore.ieee.org/document/10179145)] [[code]( )]

- **SDNet:** Yanfeng Liu; Zhitong Xiong; Yuan Yuan; Qi Wang. 
   "Transcending Pixels: Boosting Saliency Detection via Scene Understanding From Aerial Imagery." TGRS (2023).
  [[paper](https://ieeexplore.ieee.org/document/10193847)] [[code](https://github.com/lyf0801/SDNet)]

- **SCDL:** Chenglizhao Chen; Mengke Song; Wenfeng Song; Li Guo; Muwei Jian. 
   "A Comprehensive Survey on Video Saliency Detection With Auditory Information: The Audio-Visual Consistency Perceptual is the Key!." TCSVT (2023).
  [[paper](https://ieeexplore.ieee.org/document/9874810)] [[code](https://github.com/MengkeSong/SCDL)]

- **MIRV:** Aixuan Li, Yuxin Mao, Jing Zhang, Yuchao Dai. 
   "Mutual Information Regularization for Weakly-supervised RGB-D Salient Object Detection." TCSVT (2023).
  [[paper](https://arxiv.org/abs/2306.03630)] [[code](https://github.com/baneitixiaomai/MIRV)]

### 2022 and Before

- **U2-Net:** Xuebin Qin, Zichen Zhang, Chenyang Huang, Masood Dehghan, Osmar R. Zaiane, Martin Jagersand. 
   "U2-Net: Going Deeper with Nested U-Structure for Salient Object Detection." PR (2022).
  [[paper](https://arxiv.org/abs/2005.09007)] [[code](https://github.com/xuebinqin/U-2-Net)]

- **DSU:** Wei Ji, Jingjing Li, Qi Bi, chuan guo, Jie Liu, Li Cheng. 
   "Promoting Saliency From Depth: Deep Unsupervised RGB-D Saliency Detection." ICLR (2022).
  [[paper](https://openreview.net/forum?id=BZnnMbt0pW)] [[code]( )]

- **JL-DCF:** Keren Fu; Deng-Ping Fan; Ge-Peng Ji; Qijun Zhao; Jianbing Shen; Ce Zhu. 
   "Siamese Network for RGB-D Salient Object Detection and Beyond." TPAMI (2022).
  [[paper](https://ieeexplore.ieee.org/document/9406382)] [[code]( )]

- **MaD:** Mengke Song; Wenfeng Song; Guowei Yang; Chenglizhao Chen. 
   "Improving RGB-D Salient Object Detection via Modality-Aware Decoder." TIP (2022).
  [[paper](https://ieeexplore.ieee.org/document/9894275)] [[code](https://github.com/MengkeSong/MaD)]

- **SwinNet:** Zhengyi Liu, Yacheng Tan, Qian He, Yun Xiao. 
   "SwinNet: Swin Transformer drives edge-aware RGB-D and RGB-T salient object detection." TCSVT (2021).
  [[paper](https://arxiv.org/abs/2204.05585)] [[code](https://github.com/liuzywen/SwinNet)]


## Camouflaged Object Detection

[[Awesome-camouflage](https://github.com/Awesome-COD/awesome-camouflage)]

[[Awesome-camouflaged-object-detection](https://github.com/visionxiang/awesome-camouflaged-object-detection)]

[[Awesome Concealed Object Segmentation](https://github.com/ChunmingHe/awesome-concealed-object-segmentation)]

[[Awesome List for Camouflaged Object Detection](https://github.com/GewelsJI/SINet-V2/blob/main/AWESOME_COD_LIST.md)]


### 2027

- **CamoWorld:** .
   "CamoWorld: Towards Image World Modeling for Camouflaged Object Understanding." ICLR (2027).
  [[paper](https://openreview.net/forum?id=BsS6OGsjc6)] [[code]( )]

- **CCB:** .
   "Cluster-Consensus Bayes for Open-Vocabulary Camouflaged Object Segmentation." ICLR (2027).
  [[paper](https://openreview.net/forum?id=OngxuYvpoB)] [[code]( )]

- **DMRNet:** .
   "Discriminative Evidence Mining and Reconstruction for Efficient Camouflaged Object Detection." ICLR (2027).
  [[paper](https://openreview.net/forum?id=zJMIAeQ4kT)] [[code]( )]

- **UMBD:** Yuqi Shen, Fengyang Xiao, Sujie Hu, Youwei Pang, Chengyu Fang, Xiu Li, Chunming He.
   "Uncertainty-Masked Bernoulli Diffusion for Camouflaged Object Detection Refinement." WACV (2027).
  [[paper](https://arxiv.org/abs/2506.10712)] [[code](https://github.com/EricShenYuQi/UMBD)]


### 2026

- **GFR-SAM:** Yilong Yang, Jianxin Tian, Shengchuan Zhang, Liujuan Cao.
   "GFR-SAM: Training-Free Referring Camouflaged Object Segmentation via Cross-Image Prompting." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2607.11732)] [[code](https://github.com/ynulonger/GFR-SAM)]

- **CT-CLIP:** Guohui Zhang, Fuming Sun, Xingrui Zhou, Yang Cao, Jing Sun, Fasheng Wang.
   "CT-CLIP: Calibrating Semantic Occupancy Tokens for Class-Guided Camouflaged Object Detection." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835386)] [[code]( )]

- **SAM3-UCOD** Huafeng Chen, Yueming Lyu, Caifeng Shan.
   "From Language to Segmentation: Collaborative Category-Guided Unsupervised Camouflaged Object Detection with SAM3." IJCAI (2026).
  [[paper](https://ijcai-preprints.s3.us-west-1.amazonaws.com/2026/3100.pdf)] [[code]( )]

- **CODiff:** Xiaotong Fu, Qian Liu, Qihang Zhou, Wenchao Meng, Qinmin Yang, Shibo He.
   "CODiff: One-Step Diffusion Model for Camouflaged Object Detection." ICML (2026).
  [[paper](https://openreview.net/forum?id=eDlsO4kFaX)] [[code](https://github.com/KiiSooo/CODiff)]
  
- **CamoSAM2:** Xin Zhang, Keren Fu, Qijun Zhao.
   "CamoSAM2: SAM2-oriented Prompt Auto-Refinement for Video Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2504.00375)] [[code](https://github.com/zhangxin06/CamoSAM2)]

- **IP-SAM:** Huiyao Zhang, Jin Bai, Rui Guo, JianWen Tan, HongFei Wang, Ye Li.
   "IP-SAM: Rethinking Prompt-Conditioned Segmentation for Prompt-Absent Deployment." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2603.27250)]
  
- **DFMGNet:** Ke Chen, Yi Liu.
   "DFMGNet: RGB-D Camouflaged Object Detection With Mamba Fusion and Dynamic Frequency-aware Refinement." ArXiv (2026).
  [[paper]( )] [[code](https://github.com/cke520/DFMGNet)]

- **VCP-DCN:** Songsong Duan, Xi Yang, Nannan Wang.
   "VCP-DCN: Beyond Visual Concealed Property via Depth Collaborative Network for Camouflaged Object Detection." ECCV (2026).
  [[paper](https://arxiv.org/abs/2607.27843)] [[code](https://github.com/duan-song/VCPDCN)]

- **NUN:** Chunming He, Rihan Zhang, Longxiang Tang, Dingming Zhang, Bojian Zhang, Fengyang Xiao, Jingjia Feng, Sina Farsiu.
   "NUN: Nested Unfolding Network for Real-World Concealed Object Segmentation." ECCV (2026).
  [[paper](https://eccv.ecva.net/virtual/2026/poster/3842)] [[code](https://github.com/ChunmingHe/NUN)]

- **ISSR:** Fangyan Wang, Ge Jiao, Guowen Yue.
   "Iterative Refinement of Semantic and Spatial Representations for Open-Vocabulary Camouflaged Object Segmentation." ECCV (2026).
  [[paper](https://eccv.ecva.net/virtual/2026/poster/5124)] [[code]( )]

- **ViCo-SAM3:** Qiangqiang Zhou, Wenjun Tang, Yong Chen, Dandan Zhu, Jiawei Xu.
   "ViCo-SAM3: Vision-Conditioned Alignment for Open-Vocabulary Camouflaged Object Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.15418)] [[code]( )]

- **PASR:** Xinyu Wang, Jintang Xue, C.-C. Jay Kuo.
   "PASR: Pattern-Aware Scene-Conditioned Reasoning for Camouflaged Object Detection." ECCV (2026).
  [[paper](https://eccv.ecva.net/virtual/2026/poster/5521)] [[code]( )]

- **DepthSAM:** Jinyu Han, Changguang Wu, Fuming Sun, Jinhui Tang.
   "Beyond Appearance: Camouflaged Object Detection via Geometric Structure." CVPR (2026).
  [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Han_Beyond_Appearance_Camouflaged_Object_Detection_via_Geometric_Structure_CVPR_2026_paper.html)] [[code](https://github.com/hjy0518/DepthSAM)]

- **CamoBreak:** Dingming Zhang, Fengyang Xiao, Jingjia Feng, Chunming He, Sina Farsiu.
   "Look Where Camouflage Breaks: Concealment-Guided Observation for Camouflaged Object Detection." CVPR (2026).
  [[paper](https://arxiv.org/abs/2611.31392)] [[code]( )]

- **SDDF:** Jiaming Liang, Yifeng Zhan, Chunlin Liu, Weihua Zheng, Bingye Peng, Qiwei Liang, Boyang Cai, Xiaochun Mai, Qiang Nie.
   "SDDF: Specificity-Driven Dynamic Focusing for Open-Vocabulary Camouflaged Object Detection." CVPR (2026).
  [[paper](https://arxiv.org/abs/2603.26109)] [[code](https://github.com/Zh1fen/SDDF)]
  
- **FBAP:** Peng Ren, Cheng Jiang, Chuande Yang, Fuming Sun, Tian Bai.
   "Training-Free Open-Vocabulary Camouflaged Object Segmentation via Fine-Grained Object Binding and Adaptive Hybrid Prompt." CVPR (2026).
  [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.html)] [[code]( )]
  
- **BaCLIP:** Guohui Zhang, Fuming Sun, Yu Zhao, Yuqiu Kong, Jing Sun, Fasheng Wang.
   "Seeing Both Sides: Towards Bidirectional Semantic Alignment for Open-Vocabulary Camouflaged Object Segmentation." CVPR (2026).
  [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Seeing_Both_Sides_Towards_Bidirectional_Semantic_Alignment_for_Open-Vocabulary_Camouflaged_CVPR_2026_paper.html)] [[code](https://github.com/okmaybach/BaCLIP-CVPR2026)]
  
- **DSS:** Yilong Yang, Jianxin Tian, Shengchuan Zhang, Liujuan Cao.
   "Discover, Segment, and Select: A Progressive Mechanism for Zero-shot Camouflaged Object Segmentation." CVPR (2026).
  [[paper](https://arxiv.org/abs/2602.19944)] [[code](https://github.com/okmaybach/BaCLIP-CVPR2026)]

- **EReCu:** Shuo Jiang, Gaojia Zhang, Min Tan, Yufei Yin, Gang Pan.
   "EReCu: Pseudo-label Evolution Fusion and Refinement with Multi-Cue Learning for Unsupervised Camouflage Detection." CVPR (2026).
  [[paper](https://arxiv.org/abs/2603.11521)] [[code](https://github.com/JSLiam94/EReCu)]

- **UCOD-MKD:** Huafeng Chen, Chenguang Zhu, Yueming Lyu, Caifeng Shan.
   "Beyond Weak Supervision: MLLMs-Guided Graded Knowledge Distillation for Unsupervised Camouflaged Object Detection." CVPR (2026).
  [[paper](https://openaccess.thecvf.com//content/CVPR2026/papers/Chen_Beyond_Weak_Supervision_MLLMs-Guided_Graded_Knowledge_Distillation_for_Unsupervised_Camouflaged_CVPR_2026_paper.pdf)] [[code](https://github.com/2231122/UCOD-MKD)]

- **Bi-CamoDiffusion:** Patricia L. Suarez, Leo Thomas Ramos, Angel D. Sappa.
   "Bi-CamoDiffusion: A Boundary-informed Diffusion Approach for Camouflaged Object Detection." CVPRW (2026).
  [[paper](https://arxiv.org/abs/2603.13357)] [[code](https://github.com/plsuarez/Bi-CamoDiffusion)]

- **COP:** Pancheng Zhao, Deng-Ping Fan, Shupeng Cheng, Salman Khan, Fahad Khan, David Clifton, Peng Xu, Jufeng Yang.
   "Deep Learning in Concealed Dense Prediction." ACM Computing Surveys (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3820770)] [[code](https://github.com/PanchengZhao/Concealed-Dense-Prediction)]

- **CAMotion:** Siyuan Yao, Hao Sun, Ruiqi Yu, Xiwei Jiang, Wenqi Ren, Xiaochun Cao.
   "CAMotion: A High-Quality Benchmark for Camouflaged Moving Object Detection in the Wild." IJCV (2026).
  [[paper](https://arxiv.org/abs/2604.08287)] [[code](https://www.camotion.focuslab.net.cn/)]

- **OVCIS:** Tuan-Anh Vu, Duc Thanh Nguyen, Qing Guo, Nhat Chung, Binh-Son Hua, Ivor W. Tsang, Sai-Kit Yeung.
   "Catch Me If You Can Describe Me: Open-Vocabulary Camouflaged Instance Segmentation with Diffusion." IJCV (2026).
  [[paper](https://arxiv.org/abs/2312.17505)] [[code]( )]

- **ICL-COD:** Chunyuan Chen; Weiyun Liang; Ji Du; Jing Xu; Ping Li; Guiling Wang.
   "Learn From Examples: In-Context Learning for Camouflaged Object Detection." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11478656)] [[code](https://github.com/h0t-zer0/ICL-Camo)]

- **RA-COD:** Ji Du; Jiesheng Wu; Desheng Kong; Fangwei Hao; Jing Xu; Ping Li.
   "RA-COD: Retrieval-Augmented Camouflaged Object Detection." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11520593)] [[code](https://github.com/xiaohainku/RA-COD)]

- **SPEGNet:** Baber Jan; Saeed Anwar; Aiman H. El-Maleh; Abdul Jabbar Siddiqui; Abdul Bais.
   "SPEGNet: Synergistic Perception-Guided Network for Camouflaged Object Detection." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11646885)] [[code](https://github.com/Baber-Jan/SPEGNet)]

- **FEPAS:** Hongyu Chen; Yuqing Huang; Shaoguang Huang; Hongyan Zhang.
   "Camouflaged Object Detection with Frequency-Aware Adaptation and Automatic Prompting for SAM." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11744493)] [[code]( )]

- **CODIB:** Guanyi Li; Junjie Zhang; Rui Gao; Wubang Yuan; Gloria Jin; Dan Zeng.
   "Learning Compact Representations With an Information Bottleneck for Camouflaged Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11207512)] [[code](https://github.com/ShuCvlab/CODIB)]

- **CFCamo:** Suhang Li; Osamu Yoshie; Yuya Ieiri.
   "CFCamo: A Counterfactual Detect-or-Abstain Framework for Camouflaged Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11831648)] [[code](https://github.com/suhang2000/CFCamo)]

- **Fast-CamoDiff:** Tianyu Wang; Xinghua Xu; Changchong Sheng; Shaohua Qiu; Li Liu; Denghua Guo.
   "Fast Diffusion-Based Camouflaged Object Detection via Asynchronous Denoising and Linear Attention." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11417251)] [[code]( )]

- **ZoomingCOD:** Feng Xiao; Jianhua Zhang; Guang Yang; Ruyu Liu; Xu Cheng; Shengyong Chen.
   "ZoomingCOD: Zooming-like behavior for Camouflage Object Detection based on Cross-axis Perception and Adaptive Receptive Field." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11415376)] [[code]( )]

- **F2HI:** Peng Ren; Cheng Jiang; Fuming Sun; Tian Bai.
   "Depth-assisted Camouflaged Object Segmentation via Frequency-domain Fusion and High-order Interaction." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11417437)] [[code](https://github.com/ROC-Star/F2HI)]

- **BEI-Net:** Ruiheng Zhang; Kaizheng Chen; Lu Li; Daming Zhou; Yunqiu Xu; Zheng Lin.
   "Band-Mixed Edge-Aware Interaction Learning for RGB-T Camouflaged Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11563663)] [[code](https://github.com/RuihengZhang/BEI_Net)]

- **EVIAC/HCRNet:** Cheng Liu; Zheng Wang; Yahong Han; Meijun Sun; Qinghua Hu.
   "Hierarchical Cross-Modal Reasoning for Visible-Infrared Camouflaged Object Detection." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11573989)] [[code]( )]

- **VIAC/CGFINet:** Cheng Liu, Zheng Wang, Xinyu Yan, Meijun Sun, Qinghua Hu.
   "Visible-Infrared Camouflaged Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11159525)] [[code](https://github.com/tjuliucheng/Multimodal-Visual-Reasoning-Dataset)]

- **DGA-Net:** Yuetong Li, Qing Zhang, Yilin Zhao, Gongyang Li, Zeming Liu.
   "DGA-Net: Enhancing SAM with Depth Prompting and Graph-Anchor Guidance for Camouflaged Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11699085)] [[code](https://github.com/iuueong/DGA-Net)]

- **TVP-Diff:** Jin Yan; Houjie Li; Bo Cai; Jing Sun; Fuming Sun.
   "TVP-Diff: Text-aware Visual Prompt-driven Diffusion for Camouflaged Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11579381)] [[code](https://github.com/yanjin12321/TVP-Diff)]

- **UCAMNet:** Xuedong Guo; Lei Deng; Maoyong Li; Yingying Gao; Mingli Dong; Lianqing Zhu.
   "Universal Context-Modulated Asymmetric Multiscale Network for Camouflaged Object Segmentation." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11631723)] [[code](https://github.com/change68/UCAMNet)]

- **TACO:** Yuzhen Niu; Rongshen Wang; Ri Cheng; Yangqing Wang.
   "Text-Point Collaborative Pseudo-Labeling with Boundary-Semantic Guidance for Weakly Supervised Camouflaged Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11743939)] [[code]( )]

- **MINet:** Xiandong Wang; Tianqi Guo; Fengqin Yao; Qi Guo; Shengke Wang; Qing Cai.
   "Beyond Semantics: Multiscale Interaction Network for Referring Camouflaged Object Detection." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11419160)] [[code]( )]

- **VNS-SAM:** Guangqian Guo, Pengfei Chen, Yong Guo, Huafeng Chen, Boqiang Zhang, Shan Gao.
   "Boosting Segment Anything Model to Generalize Visually Non-Salient Scenarios." TIP (2026).
  [[paper](https://arxiv.org/abs/2601.00537)] [[code](https://guangqian-guo.github.io/VNS-SAM/)]
  
- **DFENet:** Fangmei Chen; Kaiwen Song; Kai Wei; Fasheng Wang; Fuming Sun; Haojie Li.
   "DFENet: Dual-Modal Feature Enhancement Network for Camouflaged Object Detection." TCE (2026).
  [[paper](https://ieeexplore.ieee.org/document/11599673)] [[code](https://github.com/Fat-kevin/DFENet_release)]

- **SAM-RNet:** Yanliang Ge; Yuxi Zhong; Qiao Zhang; Hongbo Bi; Tian-Zhu Xiang.
   "Weakly-Supervised Camouflaged Object Detection via SAM-Guided Resolution Iteration Learning." TBD (2026).
  [[paper](https://ieeexplore.ieee.org/document/11216034)] [[code](https://github.com/ZX123445/SAM-RNet)]

- **Context-measure:** Chen-Yang Wang, Ge-Peng Ji, Song Shao, Ming-Ming Cheng, Deng-Ping Fan.
   "Context-measure: Contextualizing Metric for Camouflage." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2512.07076)] [[code](https://github.com/pursuitxi/Context-measure)]

- **OPC16K/OPCNet:** Huafeng Chen, Yueming Lyu, Chenyang Si, Wende Tan, Liucheng Guo, Caifeng Shan.
   "Is There Really a Camouflaged Object? Towards Realistic Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2608.11135)] [[code](https://github.com/2231122/OPCOD)]

- **MSFormer:** Avi Gupta, Trasha Gupta.
   "Seeing the Unseen: Camouflaged Object Detection Beyond the Visible Spectrum." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2608.30355)] [[code](https://github.com/avigupta2798/MSFormer)]

- **Ref-VCOD:** Xin Zhang, Keren Fu, Qijun Zhao.
   "Reference-guided Video Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2612.40792)] [[code](https://github.com/zhangxin06/RefVCOD)]

- **Phantom-Insight:** Hua Zhang, Changjiang Luo.
   "Phantom-Insight: Adaptive Multi-cue Fusion for Video Camouflaged Object Detection with Multimodal LLM." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2509.06422)] [[code]( )]
  
- **SAMTeacher:** Xinglin Han, Qing Zhang, Luyang Tian, Jiayun Wu.
   "SAMTeacher: Student-Conditioned Online Pseudo-Label Regeneration for Weakly Supervised Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2612.08905)] [[code]( )]

- **CamoPoint:** Yanfeng Liu, Qiwei Ma, Quanlin Chen, Xichuan Zhang, Ke Yang, Puhong Duan, Xudong Kang.
   "CamoPoint: Learning Mask-Aware Corrective Point Prompting for Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2612.18055)] [[code]( )]

- **LAD-COD:** Shangye Song, Tianzhi Zhu, Syed Ariff Syed Hesham, Xin He, Yun Liu.
   "LAD-COD: Language-Aligned Dense Perception for Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2608.07941)] [[code]( )]

- **FUN:** Rihan Zhang, Fengyang Xiao, Yuhan Chen, Sina Farsiu.
   "Beyond Restoration: Content-Degradation Factor Unfolding for Real-World Concealed Object Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2611.25239)] [[code]( )]

- **FreeCam:** Haodong Yang, Zhongling Huang, Gong Cheng.
   "Rethinking Camouflage Image Generation towards a Training-Free Paradigm." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.14377)] [[code]( )]

- **LGFN:** Zhuangfan Huang, Xiaosong Li, Yang Liu, Tao Ye, Haishu Tan.
   "LGFN: Lightweight Gated RGB-Polarization Fusion with Modality-Availability Conditioning for Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.12798)] [[code](https://github.com/1hzf/LGFN)]

- **CAMF:** Junyang Xia, Luocheng Zhang, Wenwen Pan, Chifeng Zhu, Yang Yang, Xinchun Liu, Jiajun Ding.
   "Consensus-Aware Multi-Source Fusion for Reference-Guided Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.38747)] [[code]( )]

- **MGNet:** Xia Li, Xinran Liu, Lin Qi, Junyu Dong.
   "Weakly Supervised Camouflaged Object Detection Based on the SAM Model and Mask Guidance." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2605.25385)] [[code]( )]

- **MAPL:** Hao Wang, Jiqing Zhang, Xin Yang, Baocai Yin, Lu Jiang, Zetian Mi, Huibing Wang.
   "Modality-Agnostic Prompt Learning for Multi-Modal Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2604.12380)] [[code]( )]

- **AxisQ:** Chi Ruan, Tianqi Li, Xin He, Xue Geng, Ming-Ming Cheng, Yun Liu.
   "AxisQ: Depth-Adaptive Channel--Frequency Quantization for Camouflaged Object Detection." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2610.36844)] [[code](https://github.com/chi558/AxisQ)]

- **HyperCOD:** Shuyan Bai, Tingfa Xu, Peifu Liu, Yuhao Qiu, Huiyan Bai, Huan Chen, Yanyan Peng, Jianan Li.
   "HyperCOD: The First Challenging Benchmark and Baseline for Hyperspectral Camouflaged Object Detection." AAAI (2026).
  [[paper](https://arxiv.org/abs/2601.03736)] [[code](https://github.com/Baishuyanyan/HyperCOD)]
  
- **MHENet:** Yuzhen Niu, Yangqing Wang, Ri Cheng, Fusheng Li, Rongshen Wang, Zhichen Yang.
   "Modality-Specific Hierarchical Enhancement for RGB-D Camouflaged Object Detection." ICME (2026).
  [[paper](https://arxiv.org/abs/2604.02935)] [[code](https://github.com/afdsgh/MHENet)]
  
- **AEIFNet:** Dongdong Zhang, Huiying Wang, Chunping Wang, Qing Yang, Zhaorui Li, Qiang Fu.
   "AEIFNet: cross-modality asymmetric enhancement and interactive fusion network for RGB-D camouflaged object detection." MMSJ (2026).
  [[paper](https://link.springer.com/article/10.1007/s00530-026-02301-1)] [[code](https://github.com/zcc0616/AEIFNet)]
  
- **MambaCOD:** Huang Rongmei, Yu Hong, Xie Caiyun, Dai Xiaofang, Chen Ying, Dai Jingjie, Hong Ruxia.
   "RGB-D camouflaged object detection with state space model-guided multimodal fusion." JIG (2026).
  [[paper](https://www.cjig.cn/zh/article/doi/10.11834/jig.260176/)] [[code]( )]

  
### 2025

- **R2C7K/RefCOD:** Xuying Zhang, Bowen Yin, Zheng Lin, Qibin Hou, Deng-Ping Fan, Ming-Ming Cheng.
   "Referring Camouflaged Object Detection." TPAMI (2025).
  [[paper](https://arxiv.org/abs/2306.07532)] [[code](https://github.com/zhangxuying1004/RefCOD)]

- **CAMF:** Cheng Lei, Jie Fan, Xinran Li, Tianzhu Xiang, Ao Li, Ce Zhu, Le Zhang.
   "Towards Real Zero-Shot Camouflaged Object Segmentation without Camouflaged Annotations." TPAMI (2025).
  [[paper](https://arxiv.org/abs/2410.16953)] [[code](https://github.com/AVC2-UESTC/ZSCOS-CaMF)]

- **SEE:** Chunming He, Kai Li, Yachao Zhang, Ziyun Yang, Youwei Pang, Longxiang Tang, Chengyu Fang, Yulun Zhang, Linghe Kong, Xiu Li, Sina Farsiu.
   "Segment Concealed Objects with Incomplete Supervision." TPAMI (2025).
  [[paper](https://arxiv.org/abs/2506.08955)] [[code](https://github.com/ChunmingHe/SEE)]
  
- **UAT:** Ranwan Wu; Tian-Zhu Xiang; Guo-Sen Xie; Rongrong Gao; Xiangbo Shu; Fang Zhao.
   "Uncertainty-Aware Transformer for Referring Camouflaged Object Detection." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/11080234)] [[code](https://github.com/CVL-hub/UAT)]

- **EMIP:** Xin Zhang, Tao Xiao, Gepeng Ji, Xuan Wu, Keren Fu, Qijun Zhao.
   "Explicit Motion Handling and Interactive Prompting for Video Camouflaged Object Detection." TIP (2025).
  [[paper](https://arxiv.org/abs/2403.01968)] [[code](https://github.com/zhangxin06/EMIP)]
  
- **UpGen:** Ji Du; Jiesheng Wu; Desheng Kong; Weiyun Liang; Fangwei Hao; Jing Xu.
   "UpGen: Unleashing Potential of Foundation Models for Training-Free Camouflage Detection via Generative Models." TIP (2025).
  [[paper](https://ieeexplore.ieee.org/document/11131534)] [[code]( )]

- **UGDNet:** Jinsheng Yang; Bineng Zhong; Qihua Liang; Zhiyi Mo; Shengping Zhang; Shuxiang Song.
   "Uncertainty-Guided Diffusion Model for Camouflaged Object Detection." TMM (2025).
  [[paper](https://ieeexplore.ieee.org/document/10855518)] [[code]( )]

- **MM-SAM:** Guangyu Ren; Hengyan Liu; Michalis Lazarou; Tania Stathaki.
   "Multi-Modal Segment Anything Model for Camouflaged Scene Segmentation." ICCV (2025).
  [[paper](https://ieeexplore.ieee.org/document/11444230)] [[code](https://github.com/ic-qialanqian/Vision-Language-SAM)]

- **SAM-DSA:** Jiaming Liu, Linghe Kong, Guihai Chen.
   "Improving SAM for Camouflaged Object Detection via Dual Stream Adapters." ICCV (2025).
  [[paper](https://arxiv.org/abs/2503.06042)] [[code]( )]

- **SuCLIP:** Peng Ren, Tian Bai, Jing Sun, Fuming Sun.
   "Seeing the Unseen: A Semantic Alignment and Context-Aware Prompt Framework for Open-Vocabulary Camouflaged Object Segmentation." ICCV (2025).
  [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ren_Seeing_the_Unseen_A_Semantic_Alignment_and_Context-Aware_Prompt_Framework_ICCV_2025_paper.html)] [[code]( )]

- **RISE:** Ji Du, Xin Wang, Fangwei Hao, Mingyang Yu, Chunyuan Chen, Jiesheng Wu, Bin Wang, Jing Xu, Ping Li.
   "Beyond Single Images: Retrieval Self-Augmented Unsupervised Camouflaged Object Detection." ICCV (2025).
  [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Du_Beyond_Single_Images_Retrieval_Self-Augmented_Unsupervised_Camouflaged_Object_Detection_ICCV_2025_paper.html)] [[code](https://github.com/xiaohainku/RISE)]
  
- **SAM-ARM:** Xuehan Chen, Guangyu Ren, Tianhong Dai, Tania Stathaki, Hengyan Liu.
   "Enhancing Prompt Generation with Adaptive Refinement for Camouflaged Object Detection." ICCV (2025).
  [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_Enhancing_Prompt_Generation_with_Adaptive_Refinement_for_Camouflaged_Object_Detection_ICCV_2025_paper.html)] [[code]( )]

- **ESCNet:** Sheng Ye; Xin Chen; Yan Zhang; Xianming Lin; Liujuan Cao.
   "ESCNet: Edge-Semantic Collaborative Network for Camouflaged Object Detection." ICCV (2025).
  [[paper](https://ieeexplore.ieee.org/document/11444859)] [[code](https://github.com/suy9/ESCNet)]
  
- **SRR:** Yu'ang Feng, Shuyong Gao, Fuzhen Yan, Yicheng Song, Lingyi Hong, Junjie Hu, Wenqiang Zhang.
   "Scoring, Remember, and Reference: Catching Camouflaged Objects in Videos." ICCV (2025).
  [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Feng_Scoring_Remember_and_Reference_Catching_Camouflaged_Objects_in_Videos_ICCV_2025_paper.html)] [[code]( )]
  
- **EASE:** Ji Du, Fangwei Hao, Mingyang Yu, Desheng Kong, Jiesheng Wu, Bin Wang, Jing Xu, Ping Li.
   "Shift the Lens: Environment-Aware Unsupervised Camouflaged Object Detection ." CVPR (2025).
  [[paper](https://openaccess.thecvf.com/content/CVPR2025/html/Du_Shift_the_Lens_Environment-Aware_Unsupervised_Camouflaged_Object_Detection_CVPR_2025_paper.html)] [[code](https://github.com/xiaohainku/EASE)]

- **UCOD-DPL:** Weiqi Yan, Lvhai Chen, Huaijia Ko, Shengchuan Zhang, Yan Zhang, Liujuan Cao.
   "Unsupervised Camouflaged Object Detection via Dynamic Pseudo-label Learning." CVPR (2025).
  [[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Yan_UCOD-DPL_Unsupervised_Camouflaged_Object_Detection_via_Dynamic_Pseudo-label_Learning_CVPR_2025_paper.pdf)] [[code](https://github.com/Heartfirey/UCOD-DPL)]
  
- **CamSAM2:** Yuli Zhou, Yawei Li, Yuqian Fu, Luca Benini, Ender Konukoglu, Guolei Sun.
   "CamSAM2: Segment Anything Accurately in Camouflaged Videos." NeurIPS (2025).
  [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/500d8f70bd1f67476f683471354e3da7-Abstract-Conference.html)] [[code](https://github.com/zhoustan/CamSAM2)]

- **MMCSBench:** Jin Zhang, Ruiheng Zhang, Zhe Cao, Kaizheng Chen.
   "MMCSBench: A Fine-Grained Benchmark for Large Vision-Language Models in Camouflage Scenes." NeurIPS (2025).
  [[paper](https://openreview.net/forum?id=dJnzFlPUuO)] [[code](https://github.com/zhangjinCV/MMCSBench)]
  
- **MM-CamObj:** Jiacheng Ruan, Wenzhen Yuan, Zehao Lin, Ning Liao, Zhiyu Li, Feiyu Xiong, Ting Liu, Yuzhuo Fu.
   "MM-CamObj: A Comprehensive Multimodal Dataset for Camouflaged Object Scenarios." AAAI (2025).
  [[paper](https://arxiv.org/abs/2409.16084)] [[code](https://github.com/JCruan519/MM-CamObj)]

- **CGCOD:** Chenxi Zhang, Qing Zhang, Jiayun Wu, Youwei Pang.
   "CGCOD: Class-Guided Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2412.18977)] [[code](https://github.com/bbdjj/CGCOD)]

- **MCOD:** Yang Li, Tingfa Xu, Shuyan Bai, Peifu Liu, Jianan Li.
   "MCOD: The First Challenging Benchmark for Multispectral Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2509.15753)] [[code](https://github.com/yl2900260-bit/MCOD)]

- **SAM-TTT:** Zhenni Yu, Li Zhao, Guobao Xiao, Xiaoqin Zhang.
   "SAM-TTT: Segment Anything Model via Reverse Parameter Configuration and Test-Time Training for Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2509.11884)] [[code](https://github.com/guobaoxiao/SAM-TTT)]

- **ST-SAM:** Xihang Hu, Fuming Sun, Jiazhe Liu, Feilong Xu, Xiaoli Zhang.
   "ST-SAM: SAM-Driven Self-Training Framework for Semi-Supervised Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2507.23307)] [[code](https://github.com/hu-xh/ST-SAM)]

- **PRLNet:** Shuyong Gao, Qianyu Guo, Yu'ang Feng, Chunyuan Chen, Xujun Wei, Yan Wang, Wenqiang Zhang.
   "Progressive Representation Learning for Weakly-Supervised Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://dl.acm.org/doi/abs/10.1145/3746027.3754737)] [[code](https://github.com/shuyonggao/PRLNet)]

- **RDVP-MSD:** Chao Yin, Hao Li, Kequan Yang, Jide Li, Pinpin Zhu, Xiaoqiang Li.
   "Stepwise Decomposition and Dual-stream Focus: A Novel Approach for Training-free Camouflaged Object Segmentation." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2506.06818)] [[code](https://github.com/ycyinchao/RDVP-MSD)]
  
- **LiP:** Zihou Zhang, Hao Li, Zhengwei Yang, Zechao Hu, Liang Li, Zheng Wang.
   "From Language to Instance: Generative Visual Prompting for Zero-shot Camouflaged Object Detection." ACM MM (2025).
  [[paper](https://dl.acm.org/doi/10.1145/3746027.3755212)] [[code]( )]

- **FCT-SAM-WSCOD:** Zi-Jie Wu, Rongrong Gao, Tian-Zhu Xiang.
   "Scribble-Based Weakly Supervised Camouflaged Object Detection via SAM-Guided Feature Correlation Transformer." ECAI (2025).
  [[paper](https://ebooks.iospress.nl/volumearticle/75733)] [[code](https://github.com/farewellIamLoser/FCT-SAM-WSCOD)]

- **CIRCOD:** Avi Gupta, Koteswar Rao Jerripothula, Tammam Tillo.
   "CIRCOD: Co-Saliency Inspired Referring Camouflaged Object Discovery." WACV (2025).
  [[paper](https://www.computer.org/csdl/proceedings-article/wacv/2025/108300i320/25KnoFtUNIA)] [[code](https://github.com/avigupta2798/CIRCOD/)]
   
- **UTNet:** Fuming Sun, Jinyu Han, Weiyi Wu, Jing Sun, Mengyin Wang, Haojie Li.
   "A UNet-Like Transformer Network for Camouflaged Object Detection." TMM (2025). [[paper](https://ieeexplore.ieee.org/document/11175541)] [[code](https://github.com/hjy0518/UTNet)]

- **FGSA-Net:** Shizhou Zhang, Dexuan Kong, Yinghui Xing, Yue Lu, Lingyan Ran, Guoqiang Liang, Hexu Wang, Yanning Zhang.
   "Frequency-Guided Spatial Adaptation for Camouflaged Object Detection." TMM (2025). [[paper](https://ieeexplore.ieee.org/document/10844993)] [[code]( )]

- **SAM2-VCOS:** Yuli Zhou, Guolei Sun, Yawei Li, Guo-Sen Xie, Luca Benini, Ender Konukoglu.
   "When SAM2 Meets Video Camouflaged Object Segmentation: A Comprehensive Evaluation and Adaptation." VINT (2025).
  [[paper](https://arxiv.org/abs/2409.18653)] [[code](https://github.com/zhoustan/SAM2-VCOS)]

- **TG-COD:** Zefeng Chen, Yunqi Xue, Zhijiang Li, Philip Torr, Jindong Gu.
   "Text-guided camouflaged object detection." PR (2025).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320325007186)] [[code]( )]

- **COD-SAM:** Dongyang Gao, Yichao Zhou, Hui Yan, Chen Chen, Xiyuan Hu.
   "COD-SAM: Camouflage object detection using SAM." PR (2025).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0031320325004868)] [[code]( )]

- **RefOnce:** Yu-Huan Wu, Zi-Xuan Zhu, Yan Wang, Liangli Zhen, Deng-Ping Fan.
   "RefOnce: Distilling References into a Prototype Memory for Referring Camouflaged Object Detection." arXiv (2025).
  [[paper](https://arxiv.org/abs/2511.20989)] [[code](https://github.com/yuhuan-wu/RefOnce)]

- **PPT-net:** Guoying Liang, Su Yang.
   "Promoting SAM for Camouflaged Object Detection via Selective Key Point-based Guidance." arXiv (2025).
  [[paper](https://arxiv.org/abs/2505.09123)] [[code]( )]
  
- **MGNet:** Xia Li, Xinran Liu, Lin Qi, Junyu Dong.
   "Weakly supervised camouflaged object detection based on the SAM model and mask guidance." IVC (2025).
  [[paper](https://www.sciencedirect.com/science/article/pii/S0262885625001593)] [[code]( )]

- **PlantCamo:** Jinyu Yang, Qingwei Wang, Feng Zheng, Peng Chen, Aleš Leonardis, Deng-Ping Fan.
   "PlantCamo: Plant Camouflage Detection." CAAI AIR (2025).
  [[paper](https://arxiv.org/abs/2410.17598)] [[code](https://github.com/yjybuaa/PlantCamo)]
  
- **ZS-VCOS:** Wenqi Guo, Mohamed Shehata, Shan Du.
   "ZS-VCOS: Zero-Shot Video Camouflaged Object Segmentation By Optical Flow and Open Vocabulary Object Detection." arXiv (2025).
  [[paper](https://arxiv.org/abs/2505.01431)] [[code](https://github.com/weathon/vcos)]

- **RCOD/CAFR:** Zhimeng Xin, Tianxu Wu, Shiming Chen, Shuo Ye, Zijing Xie, Yixiong Zou, Xinge You, Yufei Guo.
   "Toward Realistic Camouflaged Object Detection: Benchmarks and Method." arXiv (2025).
  [[paper](https://arxiv.org/abs/2501.07297)] [[code](https://github.com/zhimengXin/RCOD)]

- **MSVCOD:** Shuyong Gao, Yu'ang Feng, Qishan Wang, Lingyi Hong, Xinyu Zhou, Liu Fei, Yan Wang, Wenqiang Zhang.
   "MSVCOD:A Large-Scale Multi-Scene Dataset for Video Camouflage Object Detection." arXiv (2025).
  [[paper](https://arxiv.org/abs/2502.13859)] [[code](https://github.com/shuyonggao/MSVCOD)]
  
- **FMNet:** Ming Deng, Sijin Sun, Zihao Li, Xiaochuan Hu, Xing Wu.
   "FMNet: Frequency-Assisted Mamba-Like Linear Attention Network for Camouflaged Object Detection." arXiv (2025).
  [[paper](https://arxiv.org/abs/2503.11030)] [[code](https://github.com/Chranos/FMNet)]

### 2024

- **CamoFormer:** Bowen Yin, Xuying Zhang, Qibin Hou, Bo-Yuan Sun, Deng-Ping Fan, Luc Van Gool. 
   "CamoFormer: Masked Separable Attention for Camouflaged Object Detection." TPAMI (2024).
  [[paper](https://arxiv.org/abs/2212.06570)] [[code](https://github.com/HVision-NKU/CamoFormer)]

- **ZoomNeXt:** Youwei Pang, Xiaoqi Zhao, Tian-Zhu Xiang, Lihe Zhang, Huchuan Lu. 
   "ZoomNeXt: A Unified Collaborative Pyramid Network for Camouflaged Object Detection." TPAMI (2024).
  [[paper](https://arxiv.org/abs/2310.20208)] [[code](https://github.com/lartpang/ZoomNeXt)]

- **Survey-COD:** Fengyang Xiao, Sujie Hu, Yuqi Shen, Chengyu Fang, Jinfa Huang, Chunming He, Longxiang Tang, Ziyun Yang, Xiu Li. 
   "A Survey of Camouflaged Object Detection and Beyond." CAAI AIR (2024).
  [[paper](https://arxiv.org/abs/2408.14562)] [[code](https://github.com/ChunmingHe/awesome-concealed-object-segmentation)]
  
- **COMPrompter:** Xiaoqin Zhang, Zhenni Yu, Li Zhao, Deng-Ping Fan, Guobao Xiao. 
   "COMPrompter: reconceptualized segment anything model with multiprompt network for camouflaged object detection." SCIS (2024).
  [[paper](https://arxiv.org/abs/2411.18858)] [[code](https://github.com/guobaoxiao/COMPrompter)]

- **SAM-COD+:** Huafeng Chen, Pengxu Wei, Guangqian Guo, Shan Gao. 
   "SAM-COD+: SAM-Guided Unified Framework for Weakly-Supervised Camouflaged Object Detection." TCSVT (2024).
  [[paper](https://ieeexplore.ieee.org/document/10789225)] [[code]( )]

- **OVCOS:** Youwei Pang, Xiaoqi Zhao, Jiaming Zuo, Lihe Zhang, Huchuan Lu.
   "Open-Vocabulary Camouflaged Object Segmentation." ECCV (2024).
  [[paper](https://arxiv.org/abs/2311.11241)] [[code](https://github.com/lartpang/OVCamo)]

- **COD-TAX/ACUMEN:** Hong Zhang, Yixuan Lyu, Qian Yu, Hanyang Liu, Huimin Ma, Ding Yuan, Yifan Yang.
   "Unlocking Attributes' Contribution to Successful Camouflage: A Combined Textual and Visual Analysis Strategy." ECCV (2024).
  [[paper](https://arxiv.org/abs/2408.12086)] [[code](https://github.com/lyu-yx/ACUMEN)]
  
- **SAM-COD:** Huafeng Chen, Pengxu Wei, Guangqian Guo, Shan Gao.
   "SAM-COD: SAM-guided Unified Framework for Weakly-Supervised Camouflaged Object Detection." ECCV (2024).
  [[paper](https://arxiv.org/abs/2408.10760)] [[code]( )]

- **FSEL:** Yanguang Sun, Chunyan Xu, Jian Yang, Hanyu Xuan, Lei Luo.
   "Frequency-Spatial Entanglement Learning for Camouflaged Object Detection." ECCV (2024).
  [[paper](https://arxiv.org/abs/2409.01686)] [[code](https://github.com/CSYSI/FSEL)]

- **P-COD:** Huafeng Chen, Dian Shao, Guangqian Guo, Shan Gao.
   "Just a Hint: Point-Supervised Camouflaged Object Detection." ECCV (2024).
  [[paper](https://arxiv.org/abs/2408.10777)] [[code]( )]
  
- **Noisy-COD:** Jin Zhang, Ruiheng Zhang, Yanjiao Shi, Zhe Cao, Nian Liu, Fahad Shahbaz Khan.
   "Learning Camouflaged Object Detection from Noisy Pseudo Label." ECCV (2024).
  [[paper](https://arxiv.org/abs/2407.13157)] [[code](https://github.com/zhangjinCV/Noisy-COD)]

- **CamoTeacher:** Xunfa Lai, Zhiyu Yang, Jie Hu, Shengchuan Zhang, Liujuan Cao, Guannan Jiang, Zhiyu Wang, Songan Zhang, Rongrong Ji.
   "CamoTeacher: Dual-Rotation Consistency Learning for Semi-Supervised Camouflaged Object Detection." ECCV (2024).
  [[paper](https://arxiv.org/abs/2408.08050)] [[code]( )]

- **LAKE-RED:** Pancheng Zhao, Peng Xu, Pengda Qin, Deng-Ping Fan, Zhicheng Zhang, Guoli Jia, Bowen Zhou, Jufeng Yang.
   "LAKE-RED: Camouflaged Images Generation by Latent Background Knowledge Retrieval-Augmented Diffusion." CVPR (2024).
  [[paper](https://arxiv.org/abs/2404.00292)] [[code](https://github.com/PanchengZhao/LAKE-RED)]

- **ACOD-12K/RISNet:** Liqiong Wang, Jinyu Yang, Yanfu Zhang, Fangyi Wang, Feng Zheng.
   "Depth-Aware Concealed Crop Detection in Dense Agricultural Scenes." CVPR (2024).
  [[paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_Depth-Aware_Concealed_Crop_Detection_in_Dense_Agricultural_Scenes_CVPR_2024_paper.pdf)] [[code](https://github.com/Kki2Eve/RISNet)]

- **Dual-SAM:** Pingping Zhang, Tianyu Yan, Yang Liu, Huchuan Lu.
   "Fantastic Animals and Where to Find Them: Segment Any Marine Animal with Dual SAM." CVPR (2024).
  [[paper](https://arxiv.org/abs/2404.04996)] [[code](https://github.com/Drchip61/Dual_SAM)]
  
- **TSP-SAM:** Wenjun Hui, Zhenfeng Zhu, Shuai Zheng, Yao Zhao.
   "Endow SAM with Keen Eyes: Temporal-spatial Prompt Learning for Video Camouflaged Object Detection." CVPR (2024).
  [[paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Hui_Endow_SAM_with_Keen_Eyes_Temporal-spatial_Prompt_Learning_for_Video_CVPR_2024_paper.pdf)] [[code](https://github.com/WenjunHui1/TSP-SAM)]
  
- **SAM-PM:** Muhammad Nawfal Meeran, Gokul Adethya T, Bhanu Pratyush Mantha.
   "SAM-PM: Enhancing Video Camouflaged Object Detection using Spatio-Temporal Attention." CVPRW (2024).
  [[paper](https://openaccess.thecvf.com/content/CVPR2024W/PVUW/html/Meeran_SAM-PM_Enhancing_Video_Camouflaged_Object_Detection_using_Spatio-Temporal_Attention_CVPRW_2024_paper.html)] [[code](https://github.com/SpiderNitt/SAM-PM)]

- **CamoDiffusion:** Zhongxi Chen, Ke Sun, Xianming Lin.
   "CamoDiffusion: Camouflaged Object Detection via Conditional Diffusion Models." AAAI (2024).
  [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/27890)] [[code](https://github.com/Rapisurazurite/CamoDiffusion)]

- **GenSAM:** Jian Hu, Jiayi Lin, Weitong Cai, Shaogang Gong.
   "Relax Image-Specific Prompt Requirement in SAM: A Single Generic Prompt for Segmenting Camouflaged Objects." AAAI (2024).
  [[paper](https://arxiv.org/abs/2312.07374)] [[code](https://github.com/jyLin8100/GenSAM)]
  
- **DSAM:** Zhenni Yu, Xiaoqin Zhang, Li Zhao, Yi Bin, Guobao Xiao.
   "Exploring Deeper! Segment Anything Model with Depth Perception for Camouflaged Object Detection." ACM MM (2024).
  [[paper](https://arxiv.org/abs/2407.12339)] [[code](https://github.com/guobaoxiao/DSAM)]

- **TPNet:** Zhentao He, Changqun Xia, Shengye Qiao, Jia Li.
   "Text-prompt Camouflaged Instance Segmentation with Graduated Camouflage Learning." ACM MM (2024).
  [[paper](https://dl.acm.org/doi/10.1145/3664647.3681132)] [[code](https://github.com/zertow/TPNet)]
  
- **MMCPF:** Lv Tang, Peng-Tao Jiang, Zhihao Shen, Hao Zhang, Jinwei Chen, Bo Li.
   "Chain of Visual Perception: Harnessing Multimodal Large Language Models for Zero-shot Camouflaged Object Detection." ACM MM (2024).
  [[paper](https://arxiv.org/abs/2311.11273)] [[code](https://github.com/luckybird1994/MMCPF)]

- **SSCOD:** Yuanbin Fu, Jie Ying, Houlei Lv, Xiaojie Guo.
   "Semi-supervised Camouflaged Object Detection from Noisy Data." ACM MM (2024).
  [[paper](https://dl.acm.org/doi/abs/10.1145/3664647.3680645)] [[code](https://github.com/ForawardStar/COD)]
  
### 2023

- **WS-SAM:** Chunming He, Kai Li, Yachao Zhang, Guoxia Xu, Longxiang Tang, Yulun Zhang, Zhenhua Guo, Xiu Li. 
   "Weakly-Supervised Concealed Object Segmentation with SAM-based Pseudo Labeling and Multi-scale Feature Grouping." NeurIPS (2023).
  [[paper](https://arxiv.org/abs/2305.11003)] [[code](https://github.com/ChunmingHe/WS-SAM)]

- **WSCOD-SA:** Ruozhen He, Qihua Dong, Jiaying Lin, Rynson W.H. Lau. 
   "Weakly-Supervised Camouflaged Object Detection with Scribble Annotations." AAAI (2023).
  [[paper](https://arxiv.org/abs/2207.14083)] [[code](https://github.com/dddraxxx/Weakly-Supervised-Camouflaged-Object-Detection-with-Scribble-Annotations)]

- **DCNet:** Naisong Luo, Yuwen Pan, Rui Sun, Tianzhu Zhang, Zhiwei Xiong, Feng Wu. 
   "Camouflaged Instance Segmentation via Explicit De-camouflaging." CVPR (2023).
  [[paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Luo_Camouflaged_Instance_Segmentation_via_Explicit_De-Camouflaging_CVPR_2023_paper.pdf)] [[code](https://github.com/USTCL/DCNet)]

- **PopNet:** Zongwei Wu, Danda Pani Paudel, Deng-Ping Fan, Jingjing Wang, Shuo Wang, Cédric Demonceaux, Radu Timofte, Luc Van Gool. 
   "Source-free Depth for Object Pop-out." ICCV (2023).
  [[paper](https://arxiv.org/abs/2212.05370)] [[code](https://github.com/Zongwei97/PopNet)]
  
- **DaCOD:** Qingwei Wang, Jinyu Yang, Xiaosheng Yu, Fangyi Wang, Peng Chen, Feng Zheng.
   "Depth-aided Camouflaged Object Detection." ACM MM (2023).
  [[paper](https://dl.acm.org/doi/10.1145/3581783.3611874)] [[code](https://github.com/qingwei-wang/DaCOD)]

- **FPNet:** Runmin Cong, Mengyao Sun, Sanyi Zhang, Xiaofei Zhou, Wei Zhang, Yao Zhao.
   "Frequency Perception Network for Camouflaged Object Detection." ACM MM (2023).
  [[paper](https://arxiv.org/abs/2308.08924)] [[code](https://github.com/rmcong/FPNet_ACMMM23)]

- **CoCOD:** Cong Zhang, Hongbo Bi, Tian-Zhu Xiang, Ranwan Wu, Jinghui Tong, Xiufang Wang. 
   "Collaborative Camouflaged Object Detection: A Large-Scale Dataset and Benchmark." TNNLS (2023).
  [[paper](https://arxiv.org/abs/2310.04253)] [[code](https://github.com/zc199823/BBNet--CoCOD)]

- **ZSCOD:** Haoran Li; Chun-Mei Feng; Yong Xu; Tao Zhou; Lina Yao; Xiaojun Chang. 
   "Zero-Shot Camouflaged Object Detection." TIP (2023).
  [[paper](https://ieeexplore.ieee.org/document/10234216)] [[code]( )]

- **PUENet:** Yi Zhang; Jing Zhang; Wassim Hamidouche; Olivier Deforges. 
   "Predictive Uncertainty Estimation for Camouflaged Object Detection." TIP (2023).
  [[paper](https://ieeexplore.ieee.org/document/10159663)] [[code](https://github.com/YeeZ93/PUENet)]

- **UEDG:** Yixuan Lyu; Hong Zhang; Yan Li; Hanyang Liu; Yifan Yang; Ding Yuan. 
   "UEDG:Uncertainty-Edge Dual Guided Camouflage Object Detection." TMM (2023).
  [[paper](https://ieeexplore.ieee.org/document/10183371)] [[code](https://github.com/lyu-yx/UEDG)]

- **SARNet:** Haozhe Xing; Shuyong Gao; Yan Wang; Xujun Wei; Hao Tang; Wenqiang Zhang. 
   "Go Closer to See Better: Camouflaged Object Detection via Object Area Amplification and Figure-Ground Conversion." TCSVT (2023).
  [[paper](https://ieeexplore.ieee.org/document/10065514)] [[code](https://github.com/Haozhe-Xing/SARNet)]

- **PAD:** Yinghui Xing, Dexuan Kong, Shizhou Zhang, Geng Chen, Lingyan Ran, Peng Wang, Yanning Zhang. 
   "Pre-train, Adapt and Detect: Multi-Task Adapter Tuning for Camouflaged Object Detection." arXiv (2023).
  [[paper](https://arxiv.org/abs/2307.10685)] [[code]( )]
  
- **CamDiff:** Xue-Jing Luo, Shuo Wang, Zongwei Wu, Christos Sakaridis, Yun Cheng, Deng-Ping Fan, Luc Van Gool. 
   "CamDiff: Camouflage Image Augmentation via Diffusion Model." CAAI AIR (2023).
  [[paper](https://arxiv.org/abs/2304.05469)] [[code](https://github.com/drlxj/CamDiff)]

- **AdvancesCOS:** Deng-Ping Fan, Ge-Peng Ji, Peng Xu, Ming-Ming Cheng, Christos Sakaridis & Luc Van Gool . 
   "Advances in deep concealed scene understanding." VINT (2023).
  [[paper](https://link.springer.com/article/10.1007/s44267-023-00019-6)] [[code](https://github.com/DengPingFan/CSU)]
  
### 2022

- **SINet-V2:** Deng-Ping Fan, Ge-Peng Ji, Ming-Ming Cheng, Ling Shao. 
   "Concealed Object Detection." TPAMI (2022).
  [[paper](https://arxiv.org/abs/2102.10274)] [[code](https://github.com/GewelsJI/SINet-V2)]

- **DepthCOD:** Mochu Xiang, Jing Zhang, Yunqiu Lv, Aixuan Li, Yiran Zhong, Yuchao Dai. 
   "Exploring Depth Contribution for Camouflaged Object Detection." arXiv (2022).
  [[paper](https://arxiv.org/abs/2106.13217)] [[code]( )]
  
- **SLT-Net:** Xuelian Cheng, Huan Xiong, Deng-Ping Fan, Yiran Zhong, Mehrtash Harandi, Tom Drummond, Zongyuan Ge. 
   "Implicit Motion Handling for Video Camouflaged Object Detection." CVPR (2022).
  [[paper](https://arxiv.org/abs/2203.07363)] [[code](https://github.com/XuelianCheng/SLT-Net)]

- **OSFormer:** Jialun Pei, Tianyang Cheng, Deng-Ping Fan, He Tang, Chuanbo Chen, Luc Van Gool. 
   "OSFormer: One-Stage Camouflaged Instance Segmentation with Transformers." ECCV (2022).
  [[paper](https://arxiv.org/abs/2207.02255)] [[code](https://github.com/PJLallen/OSFormer)]

  

## Medical Image Segmentation

[[SAM-for-Medical-Image-Segmentation](https://github.com/YichiZhang98/SAM4MIS)]

[[Awesome-Diffusion-Model-in-Medical](https://github.com/amirhossein-kz/Awesome-Diffusion-Models-in-Medical-Imaging)]

[[Awesome-Medical-Dataset](https://github.com/openmedlab/Awesome-Medical-Dataset)]

[[Awesome-U-Net](https://github.com/NITR098/Awesome-U-Net)]

### 2027

- **DHA-Net:** Jian Shi, Biren Xiao, Xiaopeng Dong, Junqin Bai, Pingping Zhang, Bo Zhang, Rui Xu, Haojie Li.
   "Disentangling What and Where: Distributional Hyperbolic Alignment for Language-Guided Medical Image Segmentation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2612.24295)] [[code](https://github.com/anaanaa/DHA-Net)]

- **EviATTA:** Jiayi Chen, Yasmeen George, Winston Chong, Jianfei Cai.
   "Enhancing Medical Segment Anything Models via Evidential Active Test-Time Adaptation." AAAI (2027).
  [[paper](https://arxiv.org/abs/2603.14666)] [[code](https://github.com/Jiayi-Chen-AU/EviATTA)]


### 2026

- **MIS-Survey:** Fares Bougourzi, Abdenour Hadid.
   "Recent Advances in Medical Imaging Segmentation: A Survey." arXiv (2026).
  [[paper](https://arxiv.org/abs/2505.09274)] [[code](https://github.com/faresbougourzi/Awesome-DL-for-Medical-Imaging-Segmentation)]

- **DA-SAM3:** Ying Chen, Jinyue Li, Kun Wang, Qiankun Li, Yang Liu.
   "Dual-Adaptive SAM3: Hierarchical Routing over Low-Rank Expert Layers for Parameter-Efficient Medical Image Segmentation." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2607.02571)] [[code](https://github.com/Reconsider80/DA-SAM3)]

- **Dino U-Net:** Haoyue Li, Yifan Gao, Feng Yuan, Xiaosong Wang, Xin Gao.
   "Dino U-Net: Exploiting High-Fidelity Dense Features from Foundation Models for Medical Image Segmentation." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2508.20909)] [[code](https://github.com/yifangao112/DinoUNet)]

- **ViPSAM:** San Lee, Nalee Kim, Jeong Il Yu, Hee Chul Park, Boah Kim.
   "ViPSAM: Visual Prompting Medical Image Segmentation Using Segment Anything Model." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2607.14328)] [[code](https://github.com/torchViPSAM/ViPSAM)]
  
- **SegMoTE:** Yujie Lu, Jingwen Li, Sibo Ju, Yanzhou Su, he yao, Yisong Liu, Min Zhu, Junlong Cheng.
   "SegMoTE: Token-Level Mixture of Experts for Medical Image Segmentation." CVPR (2026).
  [[paper](https://arxiv.org/abs/2602.19213)] [[code](https://github.com/InMyDreammer/SegMoTE)]

- **MambaLiteUNet:** Md Maklachur Rahman, Soon Ki Jung, Tracy Hammond.
   "MambaLiteUNet: Cross-Gated Adaptive Feature Fusion for Robust Skin Lesion Segmentation." CVPR (2026).
  [[paper](https://arxiv.org/abs/2604.20286)] [[code](https://github.com/maklachur/MambaLiteUNet)]

- **TP-Seg:** Jiawei Xu, Qiangqiang Zhou, Dandan Zhu, Yong Chen, Yugen Yi, Xiaoqi Zhao.
   "TP-Seg: Task-Prototype Framework for Unified Medical Lesion Segmentation." CVPR-F (2026).
  [[paper](https://arxiv.org/abs/2604.00684)] [[code](https://github.com/jiaweiXu1029/TP-Seg)]
  
- **SegDINO-V1:** Sicheng Yang, Hongqiu Wang, Zhaohu Xing, Sixiang Chen, Lei Zhu.
   "SegDINO: An Efficient Design for Medical and Natural Image Segmentation with DINO-V3." arXiv (2025).
  [[paper](https://arxiv.org/abs/2509.00833)] [[code](https://github.com/script-Yang/SegDINO)]

- **SegDINO-V2:** Sicheng Yang, Hongqiu Wang, Zhaohu Xing, Sixiang Chen, Qiuxia Yang, Yize Mao, Guang Yang, Lei Zhu.
   "SegDINO: Introducing Multi-Scale Structure into DINO for Efficient Medical Image Segmentation." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2606.17972)] [[code](https://github.com/script-Yang/segdino_v2)]

- **SD-SAM:** Haoran Yang, Jiachuan Hou, Pu Huang, Jianlei Liu.
   "SD-SAM: Synergizing SAM and DINOv3 for Parameter-Efficient Polyp Segmentation and a Challenging Benchmark Dataset." MICCAI (2026).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-032-38233-7_43)] [[code](https://github.com/xxxy0523/SD-SAM)]

- **KAN-AINet:** Watcharapong Timklaypachara, Monrada Chiewhawan, Abhiraj Pudhota, Stephanie Marie Aguilera, Sandeep Bodduluri, Titipat Achakulvisut.
   "KAN-AINet: Kolmogorov-Arnold Network with Adaptive Illumination Modulation for Generalizable Polyp Segmentation." MICCAI (2026).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-032-38072-2_29)] [[code](https://github.com/biodatlab/kanainet)]

- **DD-CMD:** Md Maklachur Rahman, Tracy Hammond.
   "Dual-Domain Cross-Modal Decoding for Clinical Text-Guided Medical Image Segmentation." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2608.11335)] [[code](https://github.com/maklachur/DD-CMD)]

- **MRSeg:** Md Maklachur Rahman, Md Hasan Al Banna, Saraf Anjum, Assame Arnob, Tracy Hammond.
   "Multimodal Routing and Region Refinement for Language-Guided Medical Image Segmentation." MICCAI (2026).
  [[paper](https://arxiv.org/abs/2609.28860)] [[code](https://github.com/maklachur/MRSeg)]

- **MedVTok:** Chenglong Ma, Yuanfeng Ji, Junzhi Ning, Jiyao Liu, Yujie Wei, Shaohao Rui, Chaoyang Zhang, Wenjie Li, Wenhao Tang, Cheng Tang, Wei Li, Shujian Gao, Yujie Zhang, Ying Chen, Zilong Li, Zongyuan Ge, Diping Song, Jin Ye, Ming Hu, Junjun He, Hongming Shan.
   "MedVTok: A General-Purpose Medical Visual Tokenizer." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.35842)] [[code](https://masaaki-75.github.io/medvtok/)]

- **RADAR:** Jie Gui, Hang Tu, Yunfeng Dou, Wen Sha, Xiuquan Du, Shuo Li.
   "Text-Guided Medical Image Segmentation via Residual Aggregation and Dense Alignment Representations." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.14944)] [[code](https://github.com/JGuiidev/RADAR)]

- **UniPro:** Bangwei Guo, Yunhe Gao, Meng Ye, Yang Zhou, Difei Gu, Guoning Zhang, Leon Axel, Dimitris Metaxas.
   "UniPro: Unified Multi-Mode Medical Image Segmentation from 2D Images to 3D Volumes via Propagation." NeurIPS (2026).
  [[paper](https://arxiv.org/abs/2610.06938)] [[code](https://github.com/bangwayne/UniPro)]

- **FST-SAM3:** Guanhao Wu, Guilian Chen, Huisi Wu, Jin Qin.
   "FST-SAM3: Taming SAM 3 with Frequency-Spatio-Temporal Refinement for Video Polyp Segmentation." ECCV (2026).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-032-37032-7_13)] [[code](https://github.com/GavonW/FST-SAM3)]

- **MSSA:** Lingrui Li, Nan Pu, Dong Zhao, Wenjing Li, Andrew P French, Zhun Zhong, Xin Chen.
   "Memory-Supported Synergistic Adaptation for Training-Free Test-Time Medical Image Segmentation." ECCV (2026).
  [[paper](https://arxiv.org/abs/2607.17693)] [[code](https://lingrayy.github.io/MSSA/)]
  
- **SAM+D:** Yu Song, Hao Sun, Shiyu Teng, Ikuko Nishikawa, Yen-wei Chen.
   "SAM+D: Parameter-Efficient Dimensional Lifting of SAM-Family Models via Depth-Routed LoRA and Depth Shifting." ECCV (2026).
  [[paper](https://arxiv.org/abs/2607.29033)] [[code](https://github.com/JerrySongCST/SAM-Plus-D)]

- **SAM-GPT:** Jinfu Wang, Qiyuan Wang, Yunfei Liang, Kaipeng Wang, Jinhua Zhao.
   "SAM-GPT: Hilbert Curve Enhanced Mamba for Brain Lesion Segmentation and VLM-based Analysis." IJCAI (2026).
  [[paper](https://ijcai-preprints.s3.us-west-1.amazonaws.com/2026/AI4H298.pdf)] [[code](https://github.com/1JF-Wang/sam-gpt)]

- **ReDi-FM:** Jianhang Ji, Zhiming Cheng, Jianxiang Zhao, Tingyu Wang, Bingtao Ma, Yuhan Gao, Zuobin Ying, Shuai Wang.
   "ReDi-FM: Frozen Foundation Model for Continual Test-Time Adaptation in Medical Image Segmentation." IJCAI (2026).
  [[paper](https://ijcai-preprints.s3.us-west-1.amazonaws.com/2026/1629.pdf)] [[code](https://github.com/M4cheal/ReDi-FM)]

- **CoReFuse:** Yuchen Pei, Xiaoyu Hu, Yixiong Zou, Dingwen Hu, Hui Chu, Yutao Ma, Shijun Qiu, Gang Li.
   "When Fusion Fails: Corruption-Aware Rebalanced Fusion for Multi-Modal Medical Image Segmentation." ACM MM (2026).
  [[paper](https://arxiv.org/abs/2609.10261)] [[code](https://github.com/lrever/CoReFuse)]

- **MoME-SAM:** Yuan Wang, Juan Liu.
   "MoME-SAM: A Mixture-of-Modality-Experts SAM for Multi-Modal Medical Image Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835203)] [[code]( )]

- **TIED-MedSAM2:** Liyuqiu Huang, Gaole Dai.
   "TIED-MedSAM2: Test-time Inference Enhancement and Distillation for Prompt-Efficient 3D Medical Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835515)] [[code]( )]

- **DSA:** Fan Zhang, Zhiwei Gu, Hua Wang.
   "Decoding with Structured Awareness: Integrating Directional, Frequency-Spatial, and Structural Attention for Medical Image Segmentation." AAAI (2026).
  [[paper](https://arxiv.org/abs/2512.05494)] [[code]( )]

- **EP-SAM:** Wenhao Li, Fangyi Liu, Bo Du.
   "An Edge-aware Prompt-enhanced SAM for Ultrasound Image Segmentation." ICME (2026).
  [[paper](https://arxiv.org/abs/2607.07240)] [[code]( )]

- **SurgSAM3:** Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Long Bai, Yanheng Li, Haoxuan Che, Hongliang Ren.
   "Parameter-Efficient Adaptation of SAM3 for Prompt-Driven Surgical Concept Segmentation." MICCAI EMA Workshop (2026).
  [[paper](https://arxiv.org/abs/2607.23694)] [[code](https://github.com/ChangjingLiu/SurgSAM3)]

- **Lingshu:** Weiwen Xu, Hou Pong Chan, Long Li, Mahani Aljunied, Ruifeng Yuan, Jianyu Wang, Chenghao Xiao, Guizhen Chen, Chaoqun Liu, Zhaodonghui Li, Yu Sun, Junao Shen, Chaojun Wang, Jie Tan, Deli Zhao, Tingyang Xu, Hao Zhang, Yu Rong.
   "Lingshu: A Generalist Foundation Model for Unified Multimodal Medical Understanding and Reasoning." TPAMI (2026).
  [[paper](https://arxiv.org/abs/2506.07044)] [[code](https://alibaba-damo-academy.github.io/lingshu/)]

- **UniUltra:** Yue Li; Qing Xu; Yixuan Zhang; Xiangjian He; Qian Zhang; Yuan Yao.
   "UniUltra: Interactive Parameter-Efficient SAM2 for Universal Ultrasound Segmentation." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11493746)] [[code](https://github.com/xq141839/UniUltra)]

- **MedSegAgent:** Ziyan Huang; Haoyu Wang; Jin Ye; Yuanfeng Ji; Xiaowei Hu; Lihao Liu.
   "MedSegAgent: A Universal and Scalable Multi-Agent System for Instructive Medical Image Segmentation." JBHI (2026).
  [[paper](https://ieeexplore.ieee.org/document/11455620)] [[code](https://github.com/uni-medical/MedSegAgent)]

- **MMPS-TTA:** Zhengyi Liu, Junnan Zhou, Zhiqiu Yu, Xianyong Fang, Zhengzheng Tu, Linbo Wang.
   "MMPS-TTA: Test-Time Adaptation for Multimodal Polyp Segmentation." JBHI (2026).
  [[paper](https://arxiv.org/abs/2612.36867)] [[code](https://github.com/liuzywen/MMPS-TTA)]

- **SemiSAM-O1:** Yichi Zhang, Le Xue, Bichun Xu, Judong Luo, Zhigang Wu, Yu Fu, Zixin Hu, Yuan Cheng, Yuan Qi.
   "SemiSAM-O1: Pushing the Boundary of Annotation-Efficient Medical Image Segmentation with Generalist Knowledge Fusion." MedIA (2026).
  [[paper](https://arxiv.org/abs/2604.24109)] [[code](https://github.com/YichiZhang98/SemiSAM-O1)]
  
- **UltraSAM3:** Bo Xu, Quanhao Zhu, Rui Lin, Boling Zhu, Chenyuan Wang, Hongfei Lin, Feng Xia, Chenhua Ji.
   "UltraSAM3: A Concept-Driven Foundation Model for Universal Ultrasound Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2607.29200)] [[code](https://github.com/zhuqh19/UltraSAM3)]

- **UniMedSeg:** Yunzhou Li, Jiesi Hu, Yanwu Yang, Hanyang Peng, Chenfei Ye, Jianfeng Cao, Yixuan Yuan, Ting Ma.
   "UniMedSeg: Unified In-Context Learning for Multi-Paradigm 2D/3D Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2607.12896)] [[code](https://github.com/Lii1228/UniMedSeg)]

- **MedVL-SAM2:** Yang Xing, Jiong Wu, Savas Ozdemir, Ying Zhang, Yang Yang, Wei Shao, Kuang Gong.
   "MedVL-SAM2: A unified 3D medical vision-language model for multimodal reasoning and prompt-driven segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2601.09879)] [[code](https://github.com/astlian9/MedVL-SAM2)]

- **SAM2-SGP:** Yang Xing, Jiong Wu, Yuheng Bu, Kuang Gong.
   "SAM2-SGP: Enhancing SAM2 for Medical Image Segmentation via Support-Set Guided Prompting." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2506.19658)] [[code](https://github.com/astlian9/SAM_Support)]

- **GroupMedSAM:** Anghong Du, Nay Aung, Theodoros N. Arvanitis, Colin Watts, Jonathan N. Townend, Richard P. Steeds, Joao A. C. Lima, Steffen E. Petersen, Alastair K. Denniston, Alejandro F. Frangi, Le Zhang.
   "GroupMedSAM: Lightweight Text-Guided Medical Image Segmentation via Group Fusion." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2612.14050)] [[code](https://github.com/AnghongDu/GroupMedSAM)]

- **OB-SAM:** Guilin Guan.
   "One-shot is Enough: Boosting SAM for Medical Image Segmentation through Structured Information Modeling." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2611.29278)] [[code]( )]

- **SegBanana:** Xiaoye Liang, Ye Yan, Mingze Yin, Shikun Feng, Mai Xu, Haiguang Liu, Lai Jiang, Yiheng Zhu.
   "SegBanana: Steering Unified Multimodal Models into Medical Segmenters." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.34235)] [[code]( )]

- **DistMedVL:** Jiaxuan Li, Qing Xu, Xiangjian He, Yue Li, Daokun Zhang, Fiseha B. Tesema, Rong Qu.
   "DistMedVL: Distributional Vision-Language Alignment for Uncertainty-Aware Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2608.05683)] [[code]( )]

- **GEG-SAM:** Ao Wang, Lei Zhang, Lituan Wang, Zhenwei Zhang, Xiangbao Gong, Zhiyi Zhang, Shunyao Wang, Xianglei Yuan, Zizhou Wang.
   "GEG-SAM: Gaze Exploration-Guided Segment Anything Model for Weakly Supervised Polyp Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2611.27183)] [[code]( )]

- **InstEditSeg:** Ziquan Liu, Zhewei Zhu, Xuyang Shi.
   "InstEditSeg: Instruction-Driven Image Editing for Polyp and Skin Lesion Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2609.02004)] [[code](https://github.com/wincharm001/InstEditSeg)] 
  
- **FAN-LoRA:** Ziquan Liu, Zhewei Zhu, Xuyang Shi.
   "FAN-LoRA: A Fourier-Adaptive Nonlinear Low-Rank Adaptor for Medical Foundation Model Domain Adaptation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2608.26531)]

- **DynoDINO:** Yu-Pu Hsu, Jen-Jee Chen, Yu-Chee Tseng.
   "DynoDINO: Harnessing Dynamic Latent Information from DINO Features for Multi-Phase Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2607.29568)]

- **SEG-SAM:** Shuangping Huang, Hao Liang, Qingfeng Wang, Chulong Zhong, Zijian Zhou, Miaojing Shi.
   "SEG-SAM: Semantic-Guided SAM for Unified Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2412.12660)]

- **SAMBA-UNet:** Chenchen Wang, You Zhou.
   "Segment Anything Model Based Context Guided Mamba Unet for Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2610.40029)]

- **FSAM:** Phuoc-Nguyen Bui, Van-Nguyen Pham, Duc-Tai Le, Junghyun Bum, Hyunseung Choo.
   "Frequency Adapter with SAM for Generalized Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2605.09925)]

- **PolypDiFoM:** Shivanshu Agnihotri, Snehashis Majhi, Deepak Ranjan Nayak, Debesh Jha.
   "From SAM to DINOv2: Towards Distilling Foundation Models to Lightweight Baselines for Generalized Polyp Segmentation." WACV (2026).
  [[paper](https://arxiv.org/abs/2512.09307)] [[code](https://github.com/lostinrepo/PolypDiFoM)]

- **LiteBounD:** Shivanshu Agnihotri, Snehashis Majhi, Deepak Ranjan Nayak.
   "Sharpening Lightweight Models for Generalized Polyp Segmentation: A Boundary Guided Distillation from Foundation Models." IJCNN (2026).
  [[paper](https://arxiv.org/abs/2604.17865)] [[code](https://github.com/lostinrepo/LiteBounD)]
  
- **Lite-Pi:** Shivanshu Agnihotri, Snehashis Majhi, Deepak Ranjan Nayak, Dwarikanath Mahapatra, Debesh Jha.
   "Induce to Empower: Improving Lightweight Baselines via Foundation Model Induction for Generalized Polyp Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2607.17208)] [[code](https://github.com/lostinrepo/Lite-Pi)]
  
- **MedSAM-Agent:** Shengyuan Liu, Liuxin Bao, Qi Yang, Wanting Geng, Boyun Zheng, Chenxin Li, Wenting Chen, Houwen Peng, Yixuan Yuan.
   "MedSAM-Agent: Empowering Interactive Medical Image Segmentation with Multi-turn Agentic Reinforcement Learning." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2602.03320)] [[code](https://github.com/CUHK-AIM-Group/MedSAM-Agent)]

- **Medical SAM3:** Chongcong Jiang, Tianxingjian Ding, Chuhan Song, Jiachen Tu, Ziyang Yan, Yihua Shao, Zhenyi Wang, Yuzhang Shang, Tianyu Han, Yu Tian.
   "Medical SAM3: A Foundation Model for Universal Prompt-Driven Medical Image Segmentation." ArXiv (2026).
  [[paper](https://arxiv.org/abs/2601.10880)] [[project](https://chongcongjiang.github.io/MedicalSAM3/)] [[code](https://github.com/AIM-Research-Lab/Medical-SAM3)]

### 2025

- **MM-DINOv2:** Daniel Scholz, Ayhan Can Erdur, Viktoria Ehm, Anke Meyer-Baese, Jan C. Peeken, Daniel Rueckert, Benedikt Wiestler.
   "MM-DINOv2: Adapting Foundation Models for Multi-Modal Medical Image Analysis." MICCAI (2025).
  [[paper](https://arxiv.org/abs/2509.06617)] [[code](https://github.com/daniel-scholz/mm-dinov2)]

- **SegMamba:** Zhaohu Xing, Tian Ye, Yijun Yang, Guang Liu, Lei Zhu.
   "SegMamba: Long-range Sequential Modeling Mamba For 3D Medical Image Segmentation." ICCV (2025).
  [[paper](https://arxiv.org/abs/2401.13560)] [[code](https://github.com/ge-xing/SegMamba)]

- **U-KAN:** Chenxin Li, Xinyu Liu, Wuyang Li, Cheng Wang, Hengyu Liu, Yifan Liu, Zhen Chen, Yixuan Yuan.
   "U-KAN Makes Strong Backbone for Medical Image Segmentation and Generation." AAAI (2025).
  [[paper](https://arxiv.org/abs/2406.02918)] [[code](https://github.com/CUHK-AIM-Group/U-KAN)]

- **Mobile U-ViT:** Fenghe Tang, Bingkun Nian, Jianrui Ding, Wenxin Ma, Quan Quan, Chengqi Dong, Jie Yang, Wei Liu, S. Kevin Zhou.
   "Mobile U-ViT: Revisiting large kernel and U-shaped ViT for efficient medical image segmentation." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2508.01064)] [[code](https://github.com/FengheTan9/Mobile-U-ViT)]
  
- **Medical SAM Adapter:** Junde Wu, Wei Ji, Yuanpei Liu, Huazhu Fu, Min Xu, Yanwu Xu, Yueming Jin.
   "Medical SAM Adapter: Adapting Segment Anything Model for Medical Image Segmentation." MedIA (2025).
  [[arxiv](https://arxiv.org/abs/2304.12620)] [[paper](https://www.sciencedirect.com/science/article/pii/S1361841525000945)] [[code](https://github.com/ImprintLab/Medical-SAM-Adapter)]

- **SemiSAM+:** Yichi Zhang, Bohao Lv, Le Xue, Wenbo Zhang, Yuchen Liu, Yu Fu, Yuan Cheng, Yuan Qi.
   "SemiSAM+: Rethinking Semi-Supervised Medical Image Segmentation in the Era of Foundation Models." MedIA (2025).
  [[paper](https://arxiv.org/abs/2502.20749)] [[SemiSAM](https://arxiv.org/abs/2312.06316)] [[code](https://github.com/YichiZhang98/SemiSAM)]

- **finetune-SAM:** Hanxue Gu, Haoyu Dong, Jichen Yang, Maciej A. Mazurowski.
   "How to build the best medical image segmentation algorithm using foundation models: a comprehensive empirical study with Segment Anything Model." MELBA (2025).
  [[paper](https://arxiv.org/abs/2404.09957)] [[code](https://github.com/mazurowski-lab/finetune-SAM)]
  
- **MedDINOv3:** Yuheng Li, Yizhou Wu, Yuxiang Lai, Mingzhe Hu, Xiaofeng Yang.
   "MedDINOv3: How to adapt vision foundation models for medical image segmentation?." arXiv (2025).
  [[paper](https://arxiv.org/abs/2509.02379)] [[code](https://github.com/ricklisz/MedDINOv3)]
  
- **UA-SAM:** Mingzhou Jiang, Jiaying Zhou, Junde Wu, Tianyang Wang, Yueming Jin, Min Xu.
   "Towards Collective Intelligence: Uncertainty-aware SAM Adaptation for Ambiguous Medical Image Segmentation." arXiv (2025).
  [[paper](https://arxiv.org/abs/2403.10931)] [[code](https://github.com/ImprintLab/Uncertainty-Aware-Adapter)]

- **MCANet:** Hao Shao, Quansheng Zeng, Qibin Hou, Jufeng Yang.
   "MCANet: Medical Image Segmentation with Multi-scale Cross-axis Attention." MIR (2025).
  [[paper](https://link.springer.com/article/10.1007/s11633-025-1552-6)] [[code](https://github.com/haoshao-nku/medical_seg)]

### 2024

- **MedSAM:** Jun Ma, Yuting He, Feifei Li, Lin Han, Chenyu You, Bo Wang.
   "Segment anything in medical images." Nature Communications (2024).
  [[paper](https://www.nature.com/articles/s41467-024-44824-z)] [[code](https://github.com/bowang-lab/MedSAM)]

- **I-MedSAM:** Xiaobao Wei, Jiajun Cao, Yizhu Jin, Ming Lu, Guangyu Wang, Shanghang Zhang.
   "I-MedSAM: Implicit Medical Image Segmentation with Segment Anything." ECCV (2024).
  [[paper](https://arxiv.org/abs/2311.17081)] [[code](https://github.com/ucwxb/I-MedSAM)]

- **VP-SAM:** Zhixue Fang, Yuzhi Liu, Huisi Wu, Jin Qin.
   "VP-SAM: Taming Segment Anything Model for Video Polyp Segmentation via Disentanglement and Spatio-Temporal Side Network." ECCV (2024).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-031-73337-6_21)] [[code](https://github.com/zhixue-fang/VPSAM)]

- **SAMUS:** Xian Lin, Yangyang Xiang, Li Yu, Zengqiang Yan.
   "Beyond Adapting SAM: Towards End-to-End Ultrasound Image Segmentation via Auto Prompting." MICCAI (2024).
  [[paper](https://arxiv.org/abs/2309.06824)] [[code](https://github.com/xianlin7/SAMUS)]

- **TextPolyp:** Yiming Zhao, Yi Zhou, Yizhe Zhang, Ye Wu, Tao Zhou.
   "TextPolyp: Point-Supervised Polyp Segmentation with Text Cues." MICCAI (2024).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-031-72120-5_66)] [[code](https://github.com/taozh2017/TextPolyp)]

- **DeSAM:** Yifan Gao, Wei Xia, Dingdu Hu, Wenkui Wang, Xin Gao.
   "DeSAM: Decoupled Segment Anything Model for Generalizable Medical Image Segmentation." MICCAI (2024).
  [[paper](https://link.springer.com/chapter/10.1007/978-3-031-72390-2_48)] [[code](https://github.com/yifangao112/DeSAM)]

- **nnU-Net Revisited:** Fabian Isensee, Tassilo Wald, Constantin Ulrich, Michael Baumgartner, Saikat Roy, Klaus Maier-Hein, Paul F. Jaeger.
   "nnU-Net Revisited: A Call for Rigorous Validation in 3D Medical Image Segmentation." MICCAI (2024).
  [[paper](https://arxiv.org/abs/2404.09556)] [[nnU-Net](https://www.nature.com/articles/s41592-020-01008-z)] [[code](https://github.com/MIC-DKFZ/nnUNet)]

- **TransUNet:** Jieneng Chen, Yongyi Lu, Qihang Yu, Xiangde Luo, Ehsan Adeli, Yan Wang, Le Lu, Alan L. Yuille, Yuyin Zhou.
   "TransUNet: Transformers Make Strong Encoders for Medical Image Segmentation." MedIA (2024).
  [[paper](https://arxiv.org/abs/2102.04306)] [[code](https://github.com/Beckschen/TransUNet)]

- **MedLSAM:** Wenhui Lei, Xu Wei, Xiaofan Zhang, Kang Li, Shaoting Zhang.
   "MedLSAM: Localize and Segment Anything Model for 3D CT Images." MedIA (2024).
  [[paper](https://arxiv.org/abs/2306.14752)] [[code](https://github.com/openmedlab/MedLSAM)]
  
- **VM-UNet:** Jiacheng Ruan, Jincheng Li, Suncheng Xiang.
   "VM-UNet: Vision Mamba UNet for Medical Image Segmentation." ACM TOMM (2024).
  [[paper](https://arxiv.org/abs/2402.02491)] [[code](https://github.com/JCruan519/VM-UNet)]
  
- **MemSAM:** Xiaolong Deng, Huisi Wu,Runhao Zeng, Jing Qin.
   "MemSAM: Taming Segment Anything Model for Echocardiography Video Segmentation." CVPR (2024).
  [[paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Deng_MemSAM_Taming_Segment_Anything_Model_for_Echocardiography_Video_Segmentation_CVPR_2024_paper.pdf)] [[code](https://github.com/dengxl0520/MemSAM)]

- **One-Prompt:** Junde Wu, Jiayuan Zhu, Yueming Jin, Min Xu.
   "One-Prompt to Segment All Medical Images." CVPR (2024).
  [[paper](https://arxiv.org/abs/2305.10300)] [[code](https://github.com/ImprintLab/one-prompt)]

- **UMIS:** Yunhe Gao, Zhuowei Li, Di Liu, Mu Zhou, Shaoting Zhang, Dimitris N. Metaxas.
   "Training Like a Medical Resident: Context-Prior Learning Toward Universal Medical Image Segmentation." CVPR (2024).
  [[paper](https://arxiv.org/abs/2306.02416)] [[code](https://github.com/yhygao/universal-medical-image-segmentation)]

- **Polyper:** Hao Shao, Yang Zhang, Qibin Hou.
   "Polyper: Boundary Sensitive Polyp Segmentation." AAAI (2024).
  [[paper](https://arxiv.org/abs/2312.08735)] [[code](https://github.com/haoshao-nku/medical_seg)]

- **MeLo/LoRA-ViT:** Yitao Zhu, Zhenrong Shen, Zihao Zhao, Sheng Wang, Xin Wang, Xiangyu Zhao, Dinggang Shen, Qian Wang.
   "MeLo: Low-rank Adaptation is Better than Fine-tuning for Medical Image Diagnosis." ISBI (2024).
  [[paper](https://arxiv.org/abs/2311.08236)] [[code](https://github.com/JamesQFreeman/LoRA-ViT)]
  
- **Medical SAM 2:** Jiayuan Zhu, Abdullah Hamdi, Yunli Qi, Yueming Jin, Junde Wu.
   "Medical SAM 2: Segment medical images as video via Segment Anything Model 2." arXiv (2024).
  [[paper](https://arxiv.org/abs/2408.00874)] [[code](https://github.com/ImprintLab/Medical-SAM2)]

- **SAM-Med3D:** Haoyu Wang, Sizheng Guo, Jin Ye, et, al.
   "SAM-Med3D: Towards General-purpose Segmentation Models for Volumetric Medical Images." arXiv (2024).
  [[paper](https://arxiv.org/abs/2310.15161)] [[code](https://github.com/uni-medical/SAM-Med3D)]

### 2023 and Before

- **UniverSeg:** Victor Ion Butoi, Jose Javier Gonzalez Ortiz, Tianyu Ma, Mert R. Sabuncu, John Guttag, Adrian V. Dalca.
   "UniverSeg: Universal Medical Image Segmentation." ICCV (2023).
  [[paper](https://arxiv.org/abs/2304.06131)] [[code](https://github.com/JJGO/UniverSeg)]

- **SAM4MIA:** Maciej A. Mazurowski, Haoyu Dong, Hanxue Gu, Jichen Yang, Nicholas Konz, Yixin Zhang.
   "Segment Anything Model for Medical Image Analysis: an Experimental Study." MedIA (2023).
  [[paper](https://arxiv.org/abs/2304.10517)] [[code](https://github.com/mazurowski-lab/segment-anything-medical-evaluation)]

- **SAM-Med2D:** Junlong Cheng, Jin Ye, Zhongying Deng, et, al.
   "SAM-Med2D." arXiv (2023).
  [[paper](https://arxiv.org/abs/2308.16184)] [[code](https://github.com/openmedlab/SAM-Med2D)]

- **SAMed:** Kaidong Zhang, Dong Liu.
   "Customized Segment Anything Model for Medical Image Segmentation." arXiv (2023).
  [[paper](https://arxiv.org/abs/2304.13785)] [[code](https://github.com/hitachinsk/SAMed)]

- **MedSegDiff:** Junde Wu, Rao Fu, Huihui Fang, Yu Zhang, Yehui Yang, Haoyi Xiong, Huiying Liu, Yanwu Xu.
   "MedSegDiff: Medical Image Segmentation with Diffusion Probabilistic Model." arXiv (2023).
  [[paper](https://arxiv.org/abs/2211.00611)] [[code](https://github.com/ImprintLab/MedSegDiff)]

- **MedSegDiff-V2:** Junde Wu, Wei Ji, Huazhu Fu, Min Xu, Yueming Jin, Yanwu Xu.
   "MedSegDiff-V2: Diffusion based Medical Image Segmentation with Transformer." arXiv (2023).
  [[paper](https://arxiv.org/abs/2301.11798)] [[code](https://github.com/ImprintLab/MedSegDiff)]
    
- **Swin-Unet:** Hu Cao, Yueyue Wang, Joy Chen, Dongsheng Jiang, Xiaopeng Zhang, Qi Tian, Manning Wang.
   "Swin-Unet: Unet-like Pure Transformer for Medical Image Segmentation." ECCVW (2022).
  [[paper](https://arxiv.org/abs/2105.05537)] [[code](https://github.com/HuCaoFighting/Swin-Unet)]
  



## Others

### 2026

- **SAM2Matting:** Ruiqi Shen, Guangquan Jie, Chang Liu, Henghui Ding.
   "SAM2Matting: Generalized Image and Video Matting." ECCV (2026).
  [[paper](https://arxiv.org/abs/2606.27339)] [[code](https://henghuiding.com/SAM2Matting/)]

- **ELVIS:** Joanne Lin, Ruirui Lin, Yini Li, David Bull, Nantheera Anantrasirichai.
   "ELVIS: Enhance Low-Light for Video Instance Segmentation in the Dark." CVPR (2026).
  [[paper](https://arxiv.org/abs/2512.01495)] [[code](https://joannelin168.github.io/research/ELVIS/)]

- **SAMA:** Zezhong Fan, Xiaohan Li, Topojoy Biswas, Kaushiki Nag, Kannan Achan.
   "Segment and Matte Anything in a Unified Model." AAAI (2026).
  [[paper](https://arxiv.org/abs/2601.12147)] [[code]( )]

- **UniCrack:** Jiaxin Cai, Ziliang Zhang, Weihao Lin, Qi Li, Huanqi Wu, Huangbiao Xu, Haoran Xie, Fu Lee Wang, Wenxi Liu.
   "UniCrack: An All-in-One Framework for Single- and Multi-Modal Crack Segmentation." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835930)] [[code]( )]

- **UniCrack:** Hui Liu, Chen Jia, Fan Shi, Xu Cheng, Mianzhao Wang, Shengyong Chen.
   "Compass: Degradation-Simulated Reciprocal Learning with Lightweight Needle RWKV for Multimodal Crack Segmentation under Missing Modalities." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3835195)] [[code](https://github.com/Karl1109/Compass)]

- **SFPSeg:** Shan Wu, Jun Hu, Chen Sun, Di Wang.
   "Scratch Defect Segmentation via Spatial-Frequency Prompt." ACM MM (2026).
  [[paper](https://dl.acm.org/doi/10.1145/3767308.3836143)] [[code](https://github.com/ShanWuJ/SFPSeg)]

- **FocusSeg:** Yuqing Wang; Hao Tang; Yi Shi; Kaihui Yang; Junwei Han; Dingwen Zhang.
   "Focus on the Hard: SAM-Based Prompt-Guided Refinement for RGB-T Semantic Segmentation." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11715949)] [[code](https://github.com/Wanda36/FocusSeg)]

- **Lighted-SAM:** Yuhan Jia; Lixin Duan; Wen Li; Fengmao Lv.
   "Lighted-SAM: Lightening Open-World SAM for Low-Light Segmentation." TIP (2026).
  [[paper](https://ieeexplore.ieee.org/document/11568962)] [[code](https://github.com/Jaaaahan/LightedSAM)]

- **H2GNet:** Zhiwei Zhang; Yixin Hu; Yisha Liu; Yan Zhuang.
   "Beyond Pairwise Relational Modeling: Hierarchical Hypergraph Fusion Network for RGB-T Semantic Segmentation." TMM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11718614)] [[code](https://github.com/zzw0803/H2GNet)]

- **MGD-SAM2:** Haoran Shen; Peixian Zhuang; Jiahao Kou; Yuxin Zeng; Haoying Xu; Jiangyun Li.
   "MGD-SAM2: Multi-view Guided Detail-enhanced Segment Anything Model 2 for High-Resolution Class-agnostic Segmentation." TCSVT (2026).
  [[paper](https://ieeexplore.ieee.org/document/11457996)] [[code](https://github.com/sevenshr/MGD-SAM2)]
  
- **HyperSAM:** Li Pang, Xinqiao Wu, Jing Yao, Pedram Ghamisi, Jun Zhou, Zhengchao Chen, Deyu Meng, Xiangyong Cao.
   "HyperSAM: A Promptable Foundation Model for Hyperspectral Remote Sensing." GRSM (2026).
  [[paper](https://arxiv.org/abs/2609.37340)] [[code]( )]

- **SDDNet:** Yu Zhao; Jing Sun; Guohui Zhang; Fuming Sun; Haojie Li.
   "Enhancing SAM2 for Industrial Defect Detection via Dual-Adapter Fine-Tuning." TIM (2026).
  [[paper](https://ieeexplore.ieee.org/document/11520404)] [[code](https://github.com/wellMachine/SDDNet/)]

- **P3-SAM:** Qian Xu, Hang Xiong, Anpeng Wang, Sam Kwong, Cong Zhang, Runmin Cong.
   "P3-SAM: SAM with Perceptual Parallel Prompt for Few-Shot Strip Steel Surface Defect Segmentation." ICME (2026).
  [[paper](https://arxiv.org/abs/2609.21424)] [[code]( )]

- **GlassFormer:** Suhani Grover, Astik Srivastava, Viswas Dinesh, Avinash Sharma, K. Madhava Krishna.
   "GlassFormer: Learning Real-time Glass Segmentation using Radar-Depth Fusion." IROS (2026).
  [[paper](https://arxiv.org/abs/2609.36844)] [[code](https://github.com/Suhani92/GlassFormer)]

- **XCT-SAM:** Md Mahedi Hasan, Md Mushfiqur Rahaman, Alan Pachkovskiy, Imtiaz Ahmed, Jeremy Dawson, Srinjoy Das.
   "XCT-SAM: Sequential Parameter-Efficient Domain Adaptation of SAM for Industrial XCT Defect Segmentation." ICPR (2026).
  [[paper](https://arxiv.org/abs/2607.14287)] [[code](https://github.com/Mahedi-61/XCT-SAM)]

- **SPARK-SAM:** Aji Mao, Zhenming Peng, Bailin Mu, Tian Pu.
   "SPARK-SAM: Self-Prompt Adaptation with Response Knowledge for SAM in Infrared Small Target Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2608.20754)] [[code](https://github.com/Sakauma/SPARK-SAM)] 

- **VQS-4K/VQ-SAM:** Bing Fan, Minghao Li, Hanzhi Zhang, Shaohua Dong, Naga Prudhvi Mareedu, Xiaoqiong Liu, Weishi Shi, Yunhe Feng, Yan Huang, Heng Fan.
   "Towards Visual Query Segmentation in the Wild." arXiv (2026).
  [[paper](https://arxiv.org/abs/2603.08898)] [[code](https://github.com/VAIL-Fan/VQS)]

- **CoRe-SAM3:** Shipeng Liu, Liang Zhao, Dengfeng Chen.
   "CoRe-SAM3: Conditional Semantic--Visual Reconciliation for SAM3 Crack Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.05816)] [[code](https://github.com/xauat-liushipeng/CoRe-SAM3)]

- **SAM-V:** Jiangshan Gong, Yuqun Wu, Qiqian Fu, Yao Xiao, Chuhang Zou, Shenlong Wang, Derek Hoiem.
   "SAM-V: Geometry-Aware Segment Anything for Multi-View Instance Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.25490)] [[code](https://github.com/gong208/SAM-V)]

- **RGBD20K:** Shaohua Dong, Zexuan Meng, Haiyan Sun, Bing Fan, Cuicui Zhang, Dylan Joseph, Kewei Sha, Yunhe Feng, Heng Fan.
   "RGBD20K: A Large-Scale Benchmark for RGB-D Semantic Segmentation." arXiv (2026).
  [[paper](https://arxiv.org/abs/2609.29028)] [[code](https://github.com/ShaohuaDong2021/RGBD20K/)]

- **ConD:** Xuchen Zhu, Yajuan Wei, Shuang Hao, Jiwei Jiang, Guanxiang Mao, Fang Ren.
   "Toward Reliable RGB-D Semantic Segmentation: Handling Missing Modalities via Condition Dropout." arXiv (2026).
  [[paper](https://arxiv.org/abs/2607.20326)] [[code]( )]


### 2025

- **SAUGE:** Xing Liufu, Chaolei Tan, Xiaotong Lin, Yonggang Qi, Jinxuan Li, Jian-Fang Hu.
   "SAUGE: Taming SAM for Uncertainty-Aligned Multi-Granularity Edge Detection." AAAI (2025).
  [[paper](https://arxiv.org/abs/2412.12892)] [[code](https://github.com/Star-xing1/SAUGE)]

- **LIDAR:** Hui Liu, Chen Jia, Fan Shi, Xu Cheng, Mengfei Shi, Xia Xie, Shengyong Chen.
   "LIDAR: Lightweight Adaptive Cue-Aware Fusion Vision Mamba for Multimodal Segmentation of Structural Cracks." ACM MM (2025).
  [[paper](https://arxiv.org/abs/2507.22477)] [[code](https://github.com/Karl1109/LIDAR-Mamba)]


