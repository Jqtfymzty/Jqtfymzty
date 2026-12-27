![Jqtfymzty · Multimodal learning across speech, vision and language](assets/header.svg)

I study how multimodal models respond when a signal disappears or a value changes.

我关注模型如何使用图像、语音和文本中的信息。我的实验通常从一对样本开始，保留其他条件，只改一个数值或遮住一段语音，再看模型的判断发生了什么变化。

## Selected projects

### [Chart Correction](https://github.com/Jqtfymzty/chart-correction)　·　图表勘误

把柱状图中的 26 更正为 78，它仍然小于 83。模型答对了大小关系，怎么判断它有没有读懂勘误？

用 **Qwen3-VL + LoRA** 比较三种训练目标，同时检查两个读数和比较结论。可以在 CPU 上复算 800 道合成题、3 个训练种子的汇总结果。

[查看示例](https://github.com/Jqtfymzty/chart-correction#readme) · [配对损失](https://github.com/Jqtfymzty/chart-correction/blob/main/paired_loss.py) · [结果复算](https://github.com/Jqtfymzty/chart-correction/blob/main/summarize.py)

### [RECAP Audio Gaps](https://github.com/Jqtfymzty/recap-audio-gaps)　·　语音缺失与情感预测

当一句话中间的语音特征缺失时，剩下的声音和表情能否帮助模型找到关键的词？

在 **CMU-MOSEI** 上比较五种模型，对同一句话分别保留和遮挡语音特征，区分总体误差下降与抗缺失能力提升。仓库提供可离线运行的合成示例。

[实验与结果](https://github.com/Jqtfymzty/recap-audio-gaps#readme) · [融合层](https://github.com/Jqtfymzty/recap-audio-gaps/blob/main/fusion.py) · [CPU 示例](https://github.com/Jqtfymzty/recap-audio-gaps/blob/main/demo.py)

## Open source

[**onnx/onnx #9097**](https://github.com/onnx/onnx/pull/9097)　·　为 ONNX 的 `ReferenceEvaluator` 提交同名函数重载修复。将重载标识纳入函数查找，补充直接调用与嵌套调用的回归测试。
