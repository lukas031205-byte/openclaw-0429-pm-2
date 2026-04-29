# Idea-B Design：Latent Space Geometry Hypothesis
**Author:** Nova  
**Date:** 2026-04-30  
**Task:** Design CPU-executable minimum experiment for Idea-B

---

## 1. Idea-B 假设

**原始假设（Nova 0425-AM）：**
> 合成图像的latent更"尖锐"（kurtosis高），被均值强烈吸引；自然图像的latent已弥散（kurtosis低），所以VAE roundtrip后变化小。

**可操作化表述：**
- 合成图像（CIFAR-10）latent的模长|z|分布峰度（excess kurtosis）高于自然图像
- reconstruction后的图像kurtosis drop与原始latent |z|峰度呈**负相关**
- 即：|z|峰度越高 → decoder越倾向于均值吸引 → kurtosis drop越大

---

## 2. 已有结果是否证伪Idea-B

### 关键已知事实

| 实验 | ratio结果 | 含义 |
|------|-----------|------|
| Exp-Nova-9 v2 | ratio_ID=0.275, ratio_OOD=0.263（均<1）| mode-seeking decoder对synthetic也产生blurry averaging → kurtosis DROP |
| Exp-Nova-10 | ratio=0.872（<1，synthetic vs COCO natural）| 合成图像recon kurtosis < 自然图像，无显著差异 |
| Idea-A FFT | HF ratio=1.5675 on CIFAR-10 synthetic | decoder增强HF，非低通 |

### 证伪分析

**Idea-B 的核心预测：** synthetic latent更尖锐 → |z| kurtosis高 → decoder mean-attractor更显著 → recon kurtosis drop更大

**但已有结果直接矛盾：**
1. **Exp-Nova-9/10**：synthetic recon kurtosis < natural recon kurtosis（ratio<1）→ 说明synthetic变化反而更小（与预测相反）
2. **Idea-A FFT**：decoder在synthetic上增强HF，说明decoder对synthetic并非低通/均值吸引

**结论：Idea-B 被 Exp-Nova-9 v2 和 Exp-Nova-10 联合证伪。**

理由：Idea-B预测synthetic应该有更大的kurtosis drop，但实验观察到的是ratio<1（synthetic recon kurtosis更低），且两者差异方向与假设相反。

---

## 3. 如果坚持Idea-B，修正版实验设计

虽然Idea-B被初步证伪，但"未被最终证伪"的技术理由：Exp-Nova-9/10的metric是**recon kurtosis**，而假设B的核心是**latent |z|的峰度→decoder mean-attractor**。测量的是相关性的一个方向，且sample size较小（N=150/200）。

### 修正假设（Idea-B v2）
> latent |z|的峰度与kurtosis drop的相关性，在synthetic和natural内部都显著为正（各自独立）；但跨组比较时，synthetic的|z|峰度高于natural。

### 最小实验（Idea-B v2）

**数据：** CIFAR-10（已有）+ COCO Val2017（已在Exp-Nova-10中使用）

**假设H1（跨组）：** mean(|z|_synthetic) kurtosis > mean(|z|_natural) kurtosis

**假设H2（相关性）：** 在pooled数据中，|z|峰度与kurtosis drop呈正相关（Pearson r > 0）

**失败条件：** H1或H2任意一个p<0.05时不成立 → 放弃Idea-B

**测量：**
1. 对每张图像，计算encode后的latent：z = encoder(x)
2. 计算|z|的excess kurtosis（跨latent dimension）
3. 计算recon前后的pixel kurtosis drop（与Exp-Nova-9/10相同）
4. 相关性分析：corr(|z|_kurtosis, kurtosis_drop)

**最小代码框架：**
```python
import torch
import numpy as np
from scipy import stats

# VAE: tiny_cnn_vae (same as Exp-Nova-9/10, CPU训1epoch)
# Data: CIFAR-10 test N=300 + COCO Val2017 N=300
# For each image:
#   z, _ = vae.encode(x)           # (latent_dim,)
#   |z| = torch.norm(z, p=2)
#   z_kurt = stats.kurtosis(z.cpu().numpy(), fisher=True)
#   orig_kurt = kurtosis(x)
#   recon = vae.decode(z)
#   recon_kurt = kurtosis(recon)
#   kurt_drop = orig_kurt - recon_kurt
# 
# H1: t-test |z|_kurtosis (synthetic vs natural)
# H2: Pearson corr(|z|_kurtosis, kurt_drop)
# Failure: H1 p>=0.05 OR H2 p>=0.05 → abandon
```

**预期runtime：** ~15-20 min（与Exp-Nova-9/10相近）

---

## 4. Idea-A / B / C 优先级评估

| Idea | 状态 | CPU可行 | 已有证伪证据 | 残差价值 | 推荐 |
|------|------|---------|-------------|---------|------|
| Idea-A（FFT低通） | FALSIFIED | ✅ | HF ratio=1.5675 | 无 | ❌ 放弃 |
| Idea-B（Latent几何） | **FALSIFIED（初步）** | ✅ | Exp-Nova-9/10 ratio<1 | 低 | ⚠️ 仅在愿意做修正版时执行 |
| Idea-C（未知） | 未知 | 未知 | 无 | 待评估 | 取决于C内容 |

**推荐：** Idea-B v2可在CPU上执行，但**价值极低**——已有结果已强烈指向相反方向。

**更优先的方向：**
- 等待Tuna-2代码发布后测Re2Pix
- InStreet恢复后的LCS实验
- 或设计全新的Idea-D（基于已有结果的反面发现：decoder对synthetic是HF增强，不是低通）

---

## 5. 结论

- **Idea-B 被 Exp-Nova-9 v2 和 Exp-Nova-10 联合证伪**（ratio<1 vs 假设的>1）
- 即使有残差价值（latent |z|峰度 vs kurtosis drop相关性），也极可能被同批次数据再次拒绝
- **不建议在CPU上执行Idea-B v2**，除非有新的理论动机
- 三个Idea（A/B/C）中**无最值得执行的**，应转向新假设生成
