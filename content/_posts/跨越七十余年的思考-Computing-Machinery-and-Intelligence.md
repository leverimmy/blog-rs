---
title: 跨越七十余年的思考：Computing Machinery and Intelligence 读书笔记
tags:
  - 读书笔记
  - 人工智能
categories:
  - 随笔
mathjax: true
toc: true
date: 2026-12-15 14:24:31
password:
id: Paper-Reading-Computing-Machinery-and-Intelligence
---

> Can machines think?

1950 年，Alan M. Turing 在 *Mind* 上发表了 [*Computing Machinery and Intelligence*](https://doi.org/10.1093/mind/LIX.236.433)。他在文章的第一句话里就抛出了这个让人琢磨至今的问题。

这学期，《人工智能基础理论选讲》的最后一项作业是写一篇读书报告，我就选了这篇文章。读着读着，我经常忍不住想，那些我以为是近几年才冒出来的想法，怎么七十多年前就已经有人想得这么具体了？

<!--more-->

## 1. 模仿游戏与大语言模型

Turing 测试大家应该都不陌生。在今天常见的三方测试里，询问者同时跟一个真人和一台机器打字聊天，聊完以后要猜哪一边是真人。如果询问者没法可靠地区分二者，就可以认为这台机器通过了测试。

让我意外的是，Turing 还在论文里做了一个相当具体的预测[^1]。按他的估计，再过五十年，一台存储容量约为 $10^9$ 比特的计算机就能把模仿游戏玩得相当好。经过五分钟的交谈，普通询问者正确分辨出谁是真人的概率不会超过 70%。

> I believe that in about fifty years’ time it will be possible to programme computers, with a storage capacity of about $10^9$, to make them play the imitation game so well that an average interrogator will not have more than 70 per cent. chance of making the right identification after five minutes of questioning.

读到这里我就很好奇，如今大语言模型已经这么厉害了，有没有人真的按 Turing 当年的设想，组织过这样一场实验？我 Google 了一下，还真有。Jones 和 Bergen 在 2026 年发表的一篇论文里介绍了两组限时五分钟的三方 Turing 测试[^2]。

仅是 vanilla model 当然没啥好测的，所以他们还加了 persona。于是，他们给 GPT-4.5 和 LLaMA-3.1-405B 各准备了两版 prompt。两版都要求模型想办法让对方相信自己是人，其中一版还要求它扮演一个有点内向、熟悉网络文化、说话爱用俚语的年轻人。

下表汇总了两组实验的结果。百分数表示**询问者把机器当成真人的比例**。

| 系统 | 无人设 | 有人设 |
| --- | ---: | ---: |
| ELIZA | 23% | — |
| GPT-4o | 21% | — |
| LLaMA-3.1-405B | 38% | 56% |
| GPT-4.5 | 36% | **73%** |

拿 100% 去减，说明遇上加了人设的 GPT-4.5，询问者的正确率只有 **27%**，远小于之前 Turing 预测的 70%。这还是挺让我意外的，主要是现在写论文啥的总觉得 GPT“AI 味儿很浓”，但是实际上的测试结果咋就这么好呢？

## 2. 大模型的黑箱问题

Turing 在讨论学习机器（Learning Machine）时提到，老师往往并不清楚自己教的那台机器内部究竟发生了什么，却仍然能在一定程度上预测它的行为[^1]。~~这不就是在说 LLM 是个黑盒吗？~~

为什么一个大语言模型能做出很难的数学题，转头又在一道简单题上出错？为什么只改了 prompt 里的几个词，回答就可能大变样？即使把模型做过的每一步矩阵运算都列出来，我也很难从中看出，究竟是哪一步让它想到了某个解法。

Turing 在文章开头模拟过一段对话。询问者让对方算 $34957 + 70764$，对方停了大约 30 秒，答 $105621$。其实正确答案是 $105721$。Turing 在后文还特意提到，机器为了让人认不出来，完全可以故意把算术题做错[^1]。

> Q: Add 34957 to 70764
> A: (Pause about 30 seconds and then give as answer) 105621.

~~（已思考 30 秒）：爆了~~

假如今天我把这道题交给一个 LLM，它也答了 $105621$，我怎么知道它是真的算错了，还是在努力扮演一个会算错的人？我当然可以追问它。~~可就算它回答“我是故意的”，我凭什么相信这句解释呢？这句话本身也是它生成的。~~

## 3. Deep Blue 和 NLP

文章写到最后，Turing 开始琢磨，既然希望机器最终能在各个智力活动领域里跟人竞争，那先从哪个领域入手比较好呢？

他想到了两条路，觉得都值得一试[^1]：

- 让机器从下国际象棋这类高度抽象的智力活动入手。
- 给机器配上尽可能好的感官，再像教小孩一样，教它听懂英语、开口说英语。

第一条路大家都很熟悉。1997 年，IBM 的 Deep Blue 击败了当时的国际象棋世界冠军 Garry Kasparov[^3]。2016 年，DeepMind 的研究者在 *Nature* 上介绍了 AlphaGo。AlphaGo 先通过监督学习模仿人类棋手的走法，再通过自我对弈进行强化学习。面对一个棋局，它用深度神经网络判断哪些走法值得一试、当前局面对谁更有利，再结合蒙特卡洛树搜索决定下一手棋怎么走[^4]。所以这条路其实已经走通了。

第二条路上，大语言模型已经完全颠覆了自然语言处理（Natural Language Processing，NLP）领域。2020 年，Brown 等人在 GPT-3 的论文里展示了大语言模型的上下文学习能力[^5]。想让模型做一项新任务，有时候直接用自然语言讲讲要求，再给几个例子，它就知道接下来该怎么做了。

## 4. 儿童机器与大模型的预训练、后训练

> Instead of trying to produce a programme to simulate the adult mind, why not rather try to produce one which simulates the child's?

Turing 在这里提出了一个思路。他认为，成年人的智能和出生时的初始状态、后来接受的教育，以及教育之外的经历都有关系。那么，与其想办法直接编写一个模拟成年人心智的程序，为什么不先造出一个能够学习的儿童机器（Child Machine），再想办法去“教育”它呢[^1]？

> If this were then subjected to an appropriate course of education one would obtain the adult brain. Presumably the child-brain is something like a note-book as one buys it from the stationers.
> Rather little mechanism, and lots of blank sheets. (Mechanism and writing are from our point of view almost synonymous.)
> Our hope is that there is so little mechanism in the child-brain that something like it can be easily programmed. The amount of work in the education we can assume, as a first approximation, to be much the same as for the human child.

“就像一张空白的笔记本，儿童机器里只有很少的机制，剩下的都是空白页。”Turing 认为，这样的儿童机器应该比较容易编程。然后，通过适当的教育，它就能成长为一个成年人。~~大道至简啊！~~

这和现在大语言模型的预训练（Pre-training）和后训练（Post-training）十分类似。预训练的时候，我们先让模型从大量的无标注数据中学习，获得语言能力和一些通用能力，并不急着让它按照人的要求去完成某个具体任务。到了后训练阶段，再通过 SFT、RL 等方法，让模型更好地遵循指令、进行推理和完成任务。当然，这和真正教育一个小孩还是不太一样的，但我觉得二者的思路有相似之处：不用把机器最终应该具备的每一种能力都直接写在程序里，而是想办法让它自己学出来。

但是，如果仅靠上一节说的奖惩信号来教，效率可能没那么高。Turing 举了个例子，你教一个小孩背诗，但不念给他听，只让他猜。猜对了就奖励，猜错了就打他。等他背好整首诗，那估计已经鼻青脸肿了（

> By the time a child has learnt to repeat ‘Casabianca’ he would probably feel very sore indeed, if the text could only be discovered by a ‘Twenty Questions’ technique, every ‘NO’ taking the form of a blow. It is necessary therefore to have some other ‘unemotional’ channels of communication.

所以，可以在奖惩之外增加其他信息交流的渠道，比如直接通过语言给机器指令、教给它一些知识，这样就能省去很多不必要的奖惩[^1]。

现在的 Instruction Fine-tuning 和 Few-shot Learning 就有点类似于这个思路。比如 Wei 等人在 2021 年提出的 FLAN，把不同的 NLP 任务写成自然语言指令，再用这些数据对模型进行指令微调（Instruction Tuning）。这样训练过的模型，即使遇到以前没见过的任务，零样本学习的效果也会更好[^8]。而 Brown 等人在 GPT-3 的工作中展示的 Few-shot Learning[^5]，甚至不用再更新模型的参数，只要在上下文里给模型几个例子，它就有可能学会怎么做这个任务。

## 5. 深度强化学习

Turing 在讨论如何教育儿童机器时，谈到了“奖励”和“惩罚”。如果机器收到了惩罚信号，就让它以后少做刚才导致惩罚的事。如果收到了奖励信号，就让它以后更有可能重复刚才的行为。他甚至拿一台这样的机器做过实验~~（哦牛逼）~~，还真教会了它一些东西。不过他自己也说，教法太不寻常，这次实验还算不上成功[^1]。

这和强化学习（Reinforcement Learning，RL）就很类似。2015 年，Mnih 等人在 *Nature* 上发表了 *Human-level Control Through Deep Reinforcement Learning*[^6]。借助深度 Q 网络（Deep Q-Network，DQN），智能体直接从游戏画面和得分中学习，就能在多款 Atari 游戏里玩得相当好。

## 6. RSI：递归自我改进

在之前，训练模型的流程是这样的：先训练一个模型，在测试集上跑一遍，看看哪些地方做得不好，然后分析原因，改改代码，再跑一轮实验。

这里面有多少工作可以交给 AI 自己做？比如，让它看完这一轮实验结果，自己琢磨问题出在哪儿，动手改一改代码，再跑一轮，看看自己的猜想对不对。

Turing 在 1950 年的这篇论文里就已经讨论过类似的事情。他设想机器可以把自己作为研究对象，比如参与编写自己的程序，预测改变自身结构会带来什么后果。机器甚至可以观察自己之前的行为和结果，再去修改自己的程序，让自己更好地完成某个目标[^1]。

在这之后，I. J. Good 于 20 世纪 60 年代提出了一个更加大胆的设想，即“智能爆炸”。如果有一天机器能够设计出一台比自己更聪明的机器，那么这台新的机器或许又能够设计出一台更聪明的机器[^9]。这也是现在讨论递归自我改进（Recursive Self-Improvement，RSI）时经常提到的一个思想。我理解的 RSI，关键其实在于“递归”两个字。机器不只是能够改进自己，而且经过一次改进之后，它改进自己的能力也变强了。这样反复做下去，机器就有可能通过不断地“左脚踩右脚”，很快地提升自己的能力。

现在已经有一些工作在尝试让 AI 改进自己的程序了。Zelikman 等人提出的 Self-Taught Optimizer（STOP）[^10] 就是一个比较直接的例子。既然这个工作中的优化器能够利用大语言模型来优化程序，而优化器本身也是一段程序，那为什么不能让它试试优化自己的代码呢？实验中，这样改进后的优化器确实能够在多个下游任务中产生更好的程序。

Zhang 等人在 2025 年做的 Darwin Gödel Machine（DGM）[^11] 则是让编程智能体自己去修改自己的代码。比如，智能体可以改一改自己的代码编辑工具或者上下文管理方式，再去做一些实际的编程任务，看看这样改了之后效果怎么样，有效的改动就保留下来。经过多轮这样的改进，它在 SWE-bench 上的表现从 20.0% 提升到了 50.0%。

还有 DeepMind 在 2025 年提出的 AlphaEvolve[^12]，它用大语言模型来生成算法，再通过自动化评价一轮轮地筛选、改进这些算法。我比较感兴趣的是，其中有些优化方案最后又用到了 Gemini 自身的训练过程中。

虽然离真正的 RSI 可能还有很长一段距离，但如果能让 AI 比较独立地做完这样一轮实验，再根据实验结果决定下一步怎么做，我觉得就已经很有意思了。

[^1]: Turing, A. M. [Computing Machinery and Intelligence](https://doi.org/10.1093/mind/LIX.236.433). *Mind*, 1950, 59(236): 433–460.

[^2]: Jones, C. R., & Bergen, B. K. [Large Language Models Pass a Standard Three-Party Turing Test](https://www.pnas.org/doi/10.1073/pnas.2524472123). *Proceedings of the National Academy of Sciences*, 2026, 123(21): e2524472123.

[^3]: Campbell, M., Hoane, A. J., & Hsu, F. H. [Deep Blue](https://www.sciencedirect.com/science/article/pii/S0004370201001291). *Artificial Intelligence*, 2002, 134(1–2): 57–83.

[^4]: Silver, D., et al. [Mastering the Game of Go with Deep Neural Networks and Tree Search](https://www.nature.com/articles/nature16961). *Nature*, 2016, 529: 484–489.

[^5]: Brown, T. B., et al. [Language Models Are Few-Shot Learners](https://proceedings.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html). *NeurIPS*, 2020, 33: 1877–1901.

[^6]: Mnih, V., et al. [Human-level Control Through Deep Reinforcement Learning](https://doi.org/10.1038/nature14236). *Nature*, 2015, 518: 529–533.

[^7]: Ouyang, L., et al. [Training Language Models to Follow Instructions with Human Feedback](https://proceedings.neurips.cc/paper_files/paper/2022/hash/b1efde53be364a73914f58805a001731-Abstract.html). *NeurIPS*, 2022, 35: 27730–27744.

[^8]: Wei, J., et al. [Finetuned Language Models Are Zero-Shot Learners](https://arxiv.org/abs/2109.01652). *ICLR*, 2022. arXiv:2109.01652.

[^9]: Good, I. J. [Speculations Concerning the First Ultraintelligent Machine](https://www.sciencedirect.com/science/article/pii/S0065245808604180). *Advances in Computers*, 1965, 6: 31–88.

[^10]: Zelikman, E., et al. [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304). *COLM*, 2024.

[^11]: Zhang, J., et al. [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954). arXiv:2505.22954, 2025.

[^12]: AlphaEvolve Team. [AlphaEvolve: A Gemini-powered Coding Agent for Designing Advanced Algorithms](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/). Google DeepMind, 2025.
