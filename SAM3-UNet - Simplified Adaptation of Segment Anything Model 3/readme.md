# Segment Anything Model 3 的简化适配
精简的 SAM3 编码器（Compact）
只保留 SAM3 的 image encoder，去掉其余组件（文本提示、记忆等），得到一个更简洁、易扩展的框架，同时保留强性能。
参数高效微调的适配器（Adapter）
冻结全部原始 ViT 参数不训练，在每个 Transformer 块之前插入一个可学习的 adapter 模块。每个 adapter 采用瓶颈（bottleneck）结构：下采样层 → GELU → 上采样层 → GELU。这样只训练很少的新增参数即可微调（bottleneck 通道设为 32）
