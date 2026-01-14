# ML-Based Speech Denoising using Adaptive Filtering

This project presents machine learning–based formulations of classical
adaptive noise cancellation techniques for speech denoising using a
reference noise signal.

The objective is to demonstrate how traditional DSP algorithms such as
NLMS, RLS, and Wiener filtering can be reformulated as supervised learning
problems and evaluated using objective performance metrics.

---

## Methods Implemented

- **ML-NLMS**  
  Linear regression–based noise estimation inspired by NLMS adaptive filtering

- **ML-RLS**  
  Ridge regression formulation mimicking RLS behavior with faster convergence

- **ML-Wiener Filtering**  
  STFT-domain supervised learning for clean spectral magnitude estimation

Each method estimates the noise component, which is subtracted from the
noisy speech to reconstruct the denoised signal.

---

## Technical Approach

- Reference-based adaptive noise cancellation
- Feature engineering in:
  - Time domain (NLMS, RLS)
  - Time–frequency domain (Wiener filtering)
- Supervised regression models using scikit-learn
- Performance evaluation using:
  - Mean Squared Error (MSE)
  - Signal-to-Noise Ratio (SNR) improvement

---

## Results Summary

| Method | MSE | SNR Improvement |
|------|-----|----------------|
| ML-NLMS | ~9 × 10⁻⁵ | ~10 dB |
| ML-RLS | ~1 × 10⁻⁶ | ~28 dB |
| ML-Wiener | ~1 × 10⁻⁴ | ~9 dB |

**ML-RLS achieved the best overall denoising performance**, delivering the
lowest MSE and highest SNR improvement due to faster convergence and
accurate noise estimation.

---

## Tools & Libraries

- Python
- NumPy, SciPy
- scikit-learn
- Matplotlib
- SoundFile

---

## Key Takeaways

- Classical adaptive filters can be expressed as supervised learning models
- ML-RLS provides superior denoising performance among the evaluated methods
- Integrating DSP domain knowledge with ML improves both interpretability
  and performance

---

## Future Work

- Deep learning–based speech enhancement (PyTorch)
- Objective intelligibility evaluation (STOI)
- Real-time and low-latency implementation
