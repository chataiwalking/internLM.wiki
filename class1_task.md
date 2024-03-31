InternLM 实战营第二期笔记01
书生·浦语大模型全链路开源体系+InternLM2技术报告

本次课程链接在GitHub上: https://github.com/imChenx/InternLM

第一次课程录播链接: https://www.bilibili.com/video/BV1Vx421X72D/?vd_source=39aa961652f56a2108d0e044c3c8f710

InternLM2技术报告: arxiv.org/pdf/2403.17297.pdf

一、第一次课程笔记
2024年1月，上海 AI Lab正式发布书生 · 浦语 2.0（InternLM2），包括1.8B、7B 及 20B 两种参数规格及Base、Chat等多个版本

InternLM2_Base：高质量、强可塑性的基座模型

InternLM2：在Base基础上，在多个能力进行了强化，更优秀的基座模型

Chat-SFT：在Base基础上，经过有监督微调SFT后的对话模型

InternLM2-Chat：在Chat-SFT基础上，再经过RLHF对齐后的对话模型

各个平台的开源地址

GitHub：github.com/InternLM/InternLM

HuggingFace：huggingface.co/internlm

ModelScope：modelscope.cn/organization/Shanghai_AI_Laboratory

OpenXLab：openxlab.org.cn/models/InternLM

回归语言建模的本质

众所周知，数据质量目前是对于LLM性能提升的最重要的因素。InternLM2 的核心理念在于回归语言建模的本质，通过提高语料质量及信息密度，实现base model在语言建模能力上的质的提升

开源数据集平台[OpenDataLab](https://opendatalab.com/)：OpenDataLab

image.png

主要亮点

相比较于1代的InternLM，2代的InterLM2实现了全方位的性能提升（吊打）

20w上下文，
推理数学代码能力提升，
结构化创作
工具调用能力
内生计算、代码解释
image.png

性能全方位提升

对于其他参数量类似的开源模型，基本是全方位的超越，特别是推理、数学、代码等方面的能力提升尤为显著

image.png

除了上面的量化指标，还有人文关怀、想象力创作、工具调用能力等，都实现了提升

image.png

强大的计算能力

这个比较有趣，InternLM2的数学计算能力已经很强了，在此基础上，再配合代码解释器，更上一层楼

比如对于难度更高的MATH数据集，借助代码解释器，精度从32.5大幅提高到51.2，甚至超过了GPT-4的表现

image-2.png

除此之外，还有实用的数据分析：可以读表格，分析数据、绘制统计图表、调用机器学习算法等

从模型到应用

从现实场景中大模型应用的全流程，包括从 模型选型 到 模型部署，引出了：开源了什么环节？如何进行开源？

image.png

全方位全流程的开源，数据-预训练-微调-部署-评测-应用

image.png

微调

开源的高效微调框架XTuner，一站式解决繁琐的步骤，比如：

支持多种任务（增量预训练, 指令微调）

支持多种输入数据的格式

支持优化加速（Flash Attention, DeepSpeed）

支持多种微调算法（LoRA, QLoRA, 全量微调）

image.png

image-2.png

Agent

另外对于Agent方向，开源提供了Lagent（应该类似于字节的coze和百度的灵境）和工具箱AgentLego。

智能体工具箱和框架本身做了解耦，让开发者可以聚焦于Agent本身

本人对Agent方向较为感兴趣，希望能够参与这方面的研究工作

image-2.png

