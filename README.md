# Vision2Radio

### Generalizable Radio Propagation Prediction from Multi-View Images

**Chaozheng Wen · Chenghong Bian · Hongze Chen · Yumeng Zhang · Jiajia Guo · Jun Zhang**

[📄 论文 / Paper](https://arxiv.org/abs/2612.07512)

**看见场景，预测无线传播。** Vision2Radio 从带相机位姿的多视角图像出发，在未见过的室内场景中预测路径增益（PG）与归一化功率角谱（PAS），无需显式估计电磁材料参数。

![Vision2Radio predicts radio propagation from multi-view images](vision2radio-overview.png)

*论文图 1：在未见过的场景中，模型根据多视角图像预测 PG 和 PAS。图中展示不同高度的 PG 切片，以及按接收位置和方向查询的 PAS。*

## 一眼看懂 / At a glance

**从图像到无线场：** 将照片中提取的几何和视觉特征与发射端位置结合，构建可复用的场景表示，再以接收端查询预测传播响应。

**面向新场景：** 跨场景训练后，可在未见过的室内场景预测，无需目标场景的射频测量或参数更新。

**从链路到空间：** 复用场景表示查询多个接收位置，生成稠密三维无线地图，推理时无需显式传播路径追踪。

## 结果 / Results

在留出的仿真场景中，与基于相同视觉重建的射线追踪相比，Vision2Radio 的 **PG 平均绝对误差降低约 42%**。论文还使用真实射频测量评估预训练模型的场景特定适配；详细设置与结果请见论文。

On held-out simulated scenes, Vision2Radio reduces PG MAE by approximately **42%** relative to ray tracing on the same visual reconstruction. Real-world RF measurements further evaluate scene-specific adaptation of the pretrained model.

## 宣传短片 / Video

仿真场景演示；无线结果由模型离线预测。画面中的材质标注为概念示意，Vision2Radio 不显式估计电磁材料参数。具体实验设置和结果请见论文。



https://github.com/user-attachments/assets/051f88fb-abe1-4618-b408-38a11b7a8bc4



如果这个项目对你有启发，欢迎点个 ⭐ Star，关注后续进展！
