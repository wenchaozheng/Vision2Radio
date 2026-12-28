# Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images

**Chaozheng Wen · Chenghong Bian · Hongze Chen · Yumeng Zhang · Jiajia Guo · Jun Zhang**

📄 **Paper (arXiv):** [Vision2Radio](https://arxiv.org/abs/2612.07512)

Vision2Radio predicts path gain (PG) and normalized power angular spectra (PAS) in unseen indoor scenes from posed multi-view images, without explicitly estimating electromagnetic material parameters.

![Vision2Radio predicts radio propagation from multi-view images](vision2radio-overview.png)

*Figure 1: Given multi-view images of unseen scenes, Vision2Radio predicts PG slices at different heights and PAS at queried receiver positions and directions.*

---

## What it does

Given posed multi-view images and a transmitter (TX) location, Vision2Radio combines geometric and visual features into a reusable scene representation. Receiver (RX) queries predict:

- **Path gain (PG)** — dense 3D coverage maps from multiple RX queries.
- **Power angular spectrum (PAS)** — normalized directional responses at queried RX positions.

After cross-scene training, the model predicts in unseen indoor scenes without target-scene RF measurements or parameter updates. Inference does not require explicit propagation-path tracing.

## Results

On held-out simulated scenes, Vision2Radio reduces PG mean absolute error by approximately **42%** relative to ray tracing on the same visual reconstruction. Real-world RF measurements further evaluate scene-specific adaptation of the pretrained model. See the paper for experimental settings and results.

## Video

<details>
  <summary>Project video (Chinese)</summary>
  
  This demonstration uses simulated scenes and offline model predictions. Material labels in the video are illustrative; Vision2Radio does not explicitly estimate electromagnetic material parameters. See the paper for the experimental details.

[Watch the project video (Chinese)](https://github.com/user-attachments/assets/051f88fb-abe1-4618-b408-38a11b7a8bc4)

</details>



## Citation

Please cite the [paper](https://arxiv.org/abs/2612.07512) if you use this work:

```bibtex
@misc{wen2026vision2radiogeneralizableradiopropagation,
      title={Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images}, 
      author={Chaozheng Wen and Chenghong Bian and Hongze Chen and Yumeng Zhang and Jiajia Guo and Jun Zhang},
      year={2026},
      eprint={2612.07512},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.07512}, 
}
```
