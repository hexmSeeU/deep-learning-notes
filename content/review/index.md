{
  "title": "复习与学习记录",
  "description": "根据实际讨论逐步积累复习内容。",
  "draft": false,
  "ShowReadingTime": false
}

[第一篇：张量与 shape]({{< relref "/posts/tensors-and-shapes" >}}) 已根据讨论整理。复习时先确认每个轴的含义，再检查索引或切片后的 shape；文末保留了讨论中用过的自检问题。

[第二篇：张量运算与广播]({{< relref "/posts/tensor-operations-and-broadcasting" >}}) 已根据讨论整理。重点回顾：右对齐不等于长度必须相等、`keepdim` 如何配合广播，以及为什么最后得到标量也不能证明 loss 算对了。

[第三篇：矩阵乘法与线性层]({{< relref "/posts/matrix-multiplication-and-linear-layers" >}}) 已根据讨论整理。重点回顾：行列点积、PyTorch weight 的转置约定、最后一轴的特征变换、参数共享与参数量，以及线性层叠加的表达边界。

[第四篇：导数与梯度]({{< relref "/posts/derivatives-and-gradients" >}}) 用普通函数串起变化率、偏导数与梯度。重点回顾局部近似、负梯度方向，以及为什么零梯度不能直接证明函数值最小。

[第五篇：链式法则与计算图]({{< relref "/posts/chain-rule-and-computational-graphs" >}}) 继续使用普通函数。重点回顾路径内相乘、同一输入的路径贡献相加、独立输入分别求导，以及共享节点如何避免漏算。

[第六篇：反向传播]({{< relref "/posts/backpropagation" >}}) 重点回顾反向计算的依赖顺序、共享节点的贡献汇总，以及同一个中间导数如何供多个输入复用。求导本身不会修改输入值。

[第七篇：PyTorch autograd]({{< relref "/posts/pytorch-autograd" >}}) 重点区分前向记录、反向执行和梯度保存。结合计算图回顾 grad_fn、叶子与非叶子、梯度累加、no_grad 与 detach，以及 retain_grad、retain_graph、create_graph 的不同作用。第一章七篇笔记已根据讨论整理完成。

[第二章 · 第一篇：从函数到训练]({{< relref "/posts/training-objective" >}}) 用房价预测串起参数、标签与平均损失。重点回顾：整体损失下降不要求每条样本都改善；训练目标、评价指标与泛化表现需要分别判断。

[第二章 · 第二篇：梯度下降]({{< relref "/posts/gradient-descent" >}}) 从手算更新到最小训练循环。重点回顾学习率与调整量、backward 与 step、no_grad 与 zero_grad，以及参数更新后为什么必须重新前向。

[第二章 · 第三篇：Mini-batch 与 SGD]({{< relref "/posts/mini-batch-and-sgd" >}}) 重点区分 batch size、更新 step、epoch 和有效 batch size；回顾 shuffle 如何保持样本配对，以及梯度累积为何要按样本数加权。

[第二章 · 第四篇：Momentum]({{< relref "/posts/momentum" >}}) 重点回顾独立保存的动量状态、历史贡献的衰减，以及累积形式与平均形式的尺度差异。固定 β 时，累积形式学习率等于平均形式学习率乘 (1−β)。

[第二章 · 第五篇：Adam]({{< relref "/posts/adam" >}}) 重点回顾一阶矩记录方向趋势、二阶矩记录平方尺度、零初始化的偏差修正，以及 ε 和完整更新流程。区分当前梯度、优化器状态与实际调整量。

[第二章 · 第六篇：学习率调度与 warmup]({{< relref "/posts/learning-rate-scheduling-and-warmup" >}}) 回顾分段与余弦衰减、warmup 和偏差修正的区别。重点检查阶段进度与计数单位：梯度累积时，按更新次数的调度应跟实际参数更新同步。

[第二章 · 第七篇：梯度裁剪]({{< relref "/posts/gradient-clipping" >}}) 区分整体范数与逐元素裁剪、裁剪范围，以及裁剪梯度与降低学习率的区别。梯度累积时，先正确汇总本次更新的梯度，再统一裁剪一次。

[第二章 · 第八篇：泛化与正则化]({{< relref "/posts/generalization-and-regularization" >}}) 回顾训练、验证、测试的分工与早停的最佳参数保存。L2 是数据拟合与权重代价的折中，是否改善泛化，要按相同验证指标判断。

[第二章 · 第九篇：AdamW]({{< relref "/posts/adamw" >}}) 对比 Adam 加 L2 与解耦衰减。回顾学习率与衰减量、参数组范围，以及零梯度、历史状态和 .grad is None 的区别。

[第三章 · 第一篇：Linear 层]({{< relref "/posts/linear-output-units" >}}) 从输出单元理解加权组合与信息保留。重点回顾多输出对共享输入、多样本对共享权重的贡献汇总，以及 mean 已在计算图中加入平均因子。

[第三章 · 第二篇：激活函数]({{< relref "/posts/activation-functions" >}}) 用距离函数理解非线性，再对照输出、负区间放大与导数三张图。重点区分输出与斜率、零点约定与失活，以及逐元素非线性与特征混合。

[第三章 · 第三篇：MLP]({{< relref "/posts/mlp" >}}) 用一个完整小网络手算前向、隐藏层梯度和各层参数梯度，再对应 Sequential 与统一参数更新。区分参数和中间结果，以及隐藏层非线性和输出范围约束。

[第三章 · 第四篇：分类输出]({{< relref "/posts/classification-outputs" >}}) 区分 logits、概率与类别编号；回顾交叉熵如何把梯度传回输出层，以及二分类两种输出与损失、标签的配套方式。

[第三章 · 第五篇：卷积层]({{< relref "/posts/convolution-basics" >}}) 用单通道矩阵理解局部连接、共享核与偏置。重点区分输出值和输出梯度，以及核权重和重叠输入两处的路径汇总。

[第三章 · 第六篇：多通道卷积]({{< relref "/posts/multi-channel-convolution" >}}) 区分通道连接、输出空间与权重 shape，分别计算高宽；回顾 stride、padding 改变窗口位置但不改变既定核的参数量。

[第三章 · 第七篇：常见卷积变体]({{< relref "/posts/convolution-variants" >}}) 区分空间核与通道分组，按组数计算连接和参数量；深度卷积先提取各通道空间响应，普通 1×1 再混合中间结果。

[第三章 · 第八篇：池化、感受野与 CNN]({{< relref "/posts/pooling-receptive-fields-and-cnn" >}}) 回顾两种池化的数值和梯度，分开记录感受野与原图位置间隔；用小 CNN 对照 Flatten 和全局平均池化的形状、参数量与信息保留。

[第三章 · 第九篇：参数初始化]({{< relref "/posts/parameter-initialization" >}}) 先回顾打破对称性和稳定传播两个目的，再区分平方均值与方差；串起 ReLU 的减半、权重尺度补偿，以及 Xavier 的折中和分组卷积的 fan_in。

[第三章 · 第十篇：残差连接]({{< relref "/posts/residual-connections" >}}) 区分恒等旁路和投影旁路、相加与拼接；逐路计算再汇总输入梯度，重点回顾分支导数为零和分支输出为零分别意味着什么。

[第三章 · 第十一篇：BatchNorm]({{< relref "/posts/batch-normalization" >}}) 回顾按特征或通道统计的范围；区分可学习参数、运行状态、训练／评估模式与 no_grad，理解训练反向为何必须经过均值和方差。

[第三章 · 第十二篇：LayerNorm]({{< relref "/posts/layer-normalization" >}}) 区分每个 token 的独立统计与跨 token 的共享参数；回顾训练、评估行为一致，整体平移的影响，以及输入梯度的组内关联和参数梯度的汇总。

[第三章 · 第十三篇：RMSNorm]({{< relref "/posts/rms-normalization" >}}) 用均方根与标准差的对照区分尺度归一化和中心化；回顾 token 独立统计、共享 γ，以及分母的求导路径和全零输入处的非零梯度。

[第三章 · 第十四篇：Dropout 与模式切换]({{< relref "/posts/dropout-and-model-modes" >}}) 手算掩码、保留值缩放和反向梯度；区分逐元素期望与一次实际输出，以及计算模式、求导记录和参数冻结的独立作用。

[第三章 · 第十五篇：Embedding]({{< relref "/posts/embedding" >}}) 区分整数索引、可学习表与查表输出；回顾重复编号的梯度汇总、one-hot 与无偏置 Linear 的对应，以及查表本身不结合上下文的边界。第三章十五篇已根据讨论整理完成。

[第四章 · 第一篇：从 token 到序列]({{< relref "/posts/from-tokens-to-sequences" >}}) 区分 token 与词、tokenizer 词表与 Embedding 表；回顾特殊 token、补齐和 mask，以及词表大小、序列长度与向量维度的 shape 对照。

[第四章 · 第二篇：注意力的加权读取]({{< relref "/posts/attention-as-weighted-reading" >}}) 用矩阵行列理解谁读取谁，区分读取权重与来源向量；回顾输入相关权重、self-attention 与各样本独立计算的 shape。

之后根据我们的实际讨论，逐步记录讲清楚的问题、仍然困惑的地方，以及值得回顾的例子。私人学习记录请保存在公开仓库之外。
