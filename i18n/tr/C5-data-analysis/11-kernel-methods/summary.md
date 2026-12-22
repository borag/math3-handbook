---
title: "Özet"
source: content/C5-data-analysis/11-kernel-methods/summary.md
source_hash: "8fe52775"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Veriyi yalnızca iç çarpımlar aracılığıyla kullanan bir yöntem, $k(x, y) = \langle \varphi(x), \varphi(y) \rangle$ çekirdeğiyle bir öznitelik uzayında çalışır (@sec:krn-opening).
- Pozitif tanımlı bir çekirdek, Gram matrisleri pozitif yarı tanımlı olan simetrik bir fonksiyondur (@def:krn-kernel). Çekirdeklerin toplamları, çarpımları ve limitleri çekirdektir (@thm:krn-schur, @prop:krn-closure); Gauss çekirdeği de öyledir (@prop:krn-gaussian).
- Pozitif tanımlı her çekirdeğin, $f(x) = \langle f, k(\cdot, x) \rangle$ olan tek bir RKHS'si vardır (@def:krn-rkhs, @thm:krn-moore-aronszajn). Değerlendirme normla sınırlıdır (@prop:krn-evaluation).
- Bir RKHS'deki cezalı bir uyumun minimum noktaları, $\sum_i \alpha_i k(\cdot, x_i)$ toplamları arasındadır (@thm:krn-representer). Çekirdek ridge regresyonunda $\alpha = (K + \lambda I)^{-1} y$'dir (@prop:krn-ridge, @alg:krn-ridge).
- Yumuşak marjinli destek vektör makinesi, menteşe kaybı ile $\frac12 \lVert f \rVert^2$'nin toplamını minimize eder. Duali, iç çarpımların yerinde Gram matrisi olan C4'ün dualidir (@thm:krn-svm-dual) ve onu SMO çözer (@alg:krn-svm-smo).
- Çekirdek temel bileşenleri, merkezlenmiş $J K J$ Gram matrisinin özvektörleridir (@def:krn-kpca, @prop:krn-centring).
- Rastgele Fourier öznitelikleri Gauss çekirdeği için, bir çiftte $2 \exp(-D \varepsilon^2 / 8)$ hata sınırıyla, $\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$ verir (@thm:krn-random-features).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\varphi$ | bir iç çarpım uzayına giden bir öznitelik dönüşümü | @sec:krn-opening |
| $k(x, y)$ | pozitif tanımlı bir çekirdek | @sec:krn-kernels |
| $K$ | verinin $(k(x_i, x_j))$ Gram matrisi | @sec:krn-kernels |
| $\sigma$ | Gauss çekirdeğinin genişliği | @sec:krn-kernels |
| $\mathcal{H}_k$ | $k$ çekirdeğinin RKHS'si | @sec:krn-rkhs |
| $\lambda$ | çekirdek ridge regresyonunun cezası | @sec:krn-representer |
| $C$ | destek vektör makinesinin çarpanları üzerindeki sınır | @sec:krn-svm |
| $K_c$ | merkezlenmiş $J K J$ Gram matrisi | @sec:krn-kpca |
| $z(x)$ | $x$'in rastgele Fourier öznitelikleri | @sec:krn-random-features |
