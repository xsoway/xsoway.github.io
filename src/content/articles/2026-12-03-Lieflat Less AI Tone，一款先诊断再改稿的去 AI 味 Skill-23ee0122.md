---
title: "Lieflat Less AI Tone，一款先诊断再改稿的去 AI 味 Skill"
created: "2026-12-03"
tags: ["- KnowledgeBase"]
category: "- Alan の开源"
published: true
---

# Lieflat Less AI Tone，一款先诊断再改稿的去 AI 味 Skill

把“赋能”“闭环”从一篇文章里删掉，读起来还是可能很别扭。比如同一个项目，在一段里轮流叫“基地”“节点”和“版图”。每个词单独看都通顺，读者却得一路猜它们是不是同一个东西。

Lieflat Less AI Tone 是一款给中文成稿做编辑的 Agent Skill。把稿子交给支持 Agent Skills 的助手，它会先标出可疑的句子，解释怎么判断、建议怎么改。等作者确认修改范围，再改稿、复测并生成前后对照。项目把不少篇幅花在了研究上，连哪些常见的删改建议该撤回，也写在 README 里。 [项目 README](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/README.md)

## 两轮研究改变了哪些规则

第一轮收了 629 篇文章。五个模型各写 60 篇，与 329 篇人类作者文章对照。这轮对照用来筛选候选特征，不过题材一换，数字、标点和句式的使用频率也可能变。第二轮把人类文章里的数字和事件提炼成事实卡，让模型按同题同事实写作，再做 270 对配对比较。生成侧由 GPT-5.6 和 Claude Opus 4.6 各写 135 篇。 [研究设计](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/RESEARCH.md)

有些特征要细分用法，有些连差异方向都会变。

- **冒号要看放在哪里。** 配对复测中，人类侧的冒号总密度更高。限定到“结论提示冒号”这一类，生成侧才是人类侧的约 2.1 倍。冒号用来给术语下定义，还是提前宣告一个结论，要读到句子才分得清。 [核心结果](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/README.md)
- **破折号的使用习惯随模型变化。** 在同一次配对复测中，GPT-5.6 用得比人类侧少，Claude Opus 4.6 则用得更多。项目把破折号放进“指纹”一类，供编辑检查具体用法。 [分模型结果](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/RESEARCH.md)
- **有些看起来该改的特征，经不起多算一次。** 项目曾发现，24.7% 的可比较段落在生成侧写得更概括。后来把反方向也算进去，发现有 26.0% 写得更具体，于是撤回了“概括替代”这条改写规则。小标题编号也进了保留清单，配对语料里人类侧反而更常用。 [规则修订](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/RESEARCH.md)

这些数字描述的是项目采用的语料和模型。仓库因版权与隐私没有公开原始语料，外部读者无法直接复算这批结果。作者还报告语义判断的抽样误判率为 15%–30%。看见一处命中，可以把它当作编辑的线索，单篇文章的作者身份需要其他证据。 [研究局限](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/README.md)

## 一份改前报告是怎么来的

脚本先找位置。仓库里的 `detect.py` 通过正则和结构统计，找出可疑句式，统计标点、句长和小标题等。能否直接删掉哪半句，还要看它在段落里起什么作用。遇到同一概念反复换名字、几段连续用同类句子承接，或相邻三句共用一个句式骨架，脚本会抽取候选，交给会话模型按规则复核。比喻贴不贴切留给人审，默认保留。 [检测协议](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/DETECT.md) · [语义判据](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/references/semantic-criteria.md)

改前报告会列出稿件里的指标、参照值、原句和建议。A 类可以局部机械处理，B 类可能需要重组句式，两类都先复核再提改法。C 类给出整篇的结构观察，H 类留给人审。X 类记录已撤回的规则，F 类呈现不同模型的写作偏好。这样，看到报告里有一项计数，作者也能知道它为什么被标出来、是否需要动笔。 [报告分级](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/DETECT.md)

拍板仍在作者手里。回复“按建议改”，或缩小范围，助手才开始改写。项目要求保留原有事实、数字、限定词和文章结构。改完重新检测，再由 `report.py` 把新旧稿和两次检测结果做成对照，默认输出 Markdown，也可以生成 HTML。 [改写与复测流程](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/SKILL.md)

## 安装后怎么用

在支持 Agent Skills 的环境里，可以按 README 提供的命令安装。 [安装说明](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/README.md#8-安装与使用)

```bash
npx skills add larashero3-dotcom/lieflat-less-ai-tone
```

把一篇中文成稿交给助手，让它用这个 Skill 先出改前报告。收到建议后，可以挑几处确认，也可以整批接受。拿到对照稿时，原句和改后句都能回查，尤其适合检查删掉提示语之后，原来的判断和条件是否还说得清楚。公开版采用 CC BY-NC 4.0，商业用途另有授权。 [许可](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/fe77df00a27cf94428632ad449a4aecdcb83db41/LICENSE) · [商业授权](https://lieflat.work/skills/less-ai-tone/#pricing)

写稿时有些句子改一行就能顺过来，有些得保留上下文才能读懂。Lieflat 把这两种判断放进改前报告，作者动笔之前，就看得到每处修改的理由。

https://github.com/larashero3-dotcom/lieflat-less-ai-tone

#去AI味 #AgentSkills #技术写作
