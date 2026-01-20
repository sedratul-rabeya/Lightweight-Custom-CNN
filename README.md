"# Lightweight-Custom-CNN" 
# MobileNetV2 Compression for Green AI

This repository presents an experimental study on **model compression and efficiency optimization** for convolutional neural networks, conducted as part of an **East West University term project on Green Computing**.  
The work focuses on reducing computational cost, model size, and carbon footprint while maintaining competitive classification performance.

---

## Abstract

Deep learning models often impose high computational and environmental costs.  
This project evaluates **structured pruning, parameter reduction, and INT8 quantization** on MobileNetV2 and compares them with a custom lightweight CNN architecture.  
Experiments are conducted on MNIST and CIFAR-10 to analyze trade-offs between accuracy, inference efficiency, and CO₂ emissions.

---

## Models

### Custom Lightweight CNN
- Depthwise separable convolutions
- Reduced channel width
- No batch normalization to minimize overhead
- Designed for low-resource environments

### Pretrained Models
- MobileNetV2 (compressed)
- ResNet18 (baseline comparison)

---

## Optimization Techniques

- **Parameter Reduction**
  - Width multiplier (`width_mult`)
- **Structured Pruning**
  - Channel pruning using `torch-pruning`
- **Quantization**
  - INT8 Post-Training Quantization (PTQ)
  - Quantization Aware Training (QAT)
  - CPU backend: `fbgemm`
- **Lottery Ticket Hypothesis**
  - Identification of sparse subnetworks

---

## Datasets

| Dataset | Description |
|-------|------------|
| MNIST | Handwritten digit classification |
| CIFAR-10 | 10-class natural image dataset |

> To use a custom dataset, replace **Cell 3** in the notebook.

---

## Evaluation Metrics

- Classification accuracy
- Model size (MB)
- GFLOPs
- Inference latency (CPU)
- Energy consumption
- CO₂ emissions (measured using CodeCarbon)

---

## Tools and Libraries

- Python
- PyTorch
- Torch-Pruning
- torchvision
- CodeCarbon
- NumPy
- Matplotlib

---

## Results Summary

The experiments demonstrate that:
- Structured pruning and quantization significantly reduce model size and inference cost
- INT8 quantization maintains competitive accuracy with substantial efficiency gains
- Lightweight CNNs can outperform larger models in energy efficiency
- Model compression contributes to measurable reductions in CO₂ emissions

Detailed results and visualizations are provided in the notebook.

---

## Author

Most Rabeya Begum  
East West University  
Last updated: December 2025

---

## References

- Sandler et al., *MobileNetV2: Inverted Residuals and Linear Bottlenecks*, CVPR 2018  
- Frankle & Carbin, *The Lottery Ticket Hypothesis*, ICLR 2019  
- CodeCarbon: https://github.com/mlco2/codecarbon
