---
title: "Özet"
source: content/N8-fourier-analysis/01-fourier-series/summary.md
source_hash: "f3579d62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $2\pi$ periyotlu bir fonksiyon, $\mathbb{T}$ çemberi üzerinde bir fonksiyondur ve $d\theta / 2\pi$ ölçüsünün kütlesi $1$'dir. $1 \le p < \infty$ için öteleme $L^p(\mathbb{T})$'de süreklidir (@lem:fser-translation).
- $\hat f(n) = \frac{1}{2\pi} \int f(\theta) e^{-i n \theta} \, d\theta$ katsayıları $f \in L^1(\mathbb{T})$ için tanımlıdır ve $|\hat f(n)| \le \lVert f \rVert_1$'dir (@def:fser-fourier-coefficient). Poisson çekirdeğinin katsayıları $r^{|n|}$'dir (@prop:fser-poisson-coefficients). Örneklerden hesaplanan katsayılar, bir ayrık Fourier dönüşümüdür (@alg:fser-coefficients).
- Öteleme $\hat f(n)$'yi $e^{-i n a}$ ile çarpar, $e_k$ ile modülasyon onu $\hat f(n - k)$'ye kaydırır (@prop:fser-symmetries).
- Türev almak katsayıları $i n$ ile çarpar (@prop:fser-derivative). $C^k$ sınıfından bir fonksiyon için $|n|^k \hat f(n) \to 0$ olur (@prop:fser-decay). Bir sıçrama $1/n$, bir köşe $1/n^2$ mertebesinde azalma verir (@ex:fser-jumps) ve değişimin sonlu bir $V$ sayısı olması $|\hat f(n)| \le V/(\pi |n|)$ verir (@prop:fser-bounded-variation).
- Riemann-Lebesgue lemması gereğince her $f \in L^1(\mathbb{T})$ için $\hat f(n) \to 0$ olur (@thm:fser-riemann-lebesgue), ama azalma istediğimiz kadar yavaş olabilir (@ex:fser-slow-decay).
- Çember üzerinde evrişim $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ ve $\widehat{f * g}(n) = \hat f(n) \hat g(n)$ koşullarını sağlar; $g$ sınırlıysa $f * g$ süreklidir (@thm:fser-convolution). Kısmi toplam $S_N f = D_N * f$'dir (@eq:fser-partial-sum-kernel).
- $L^1(\mathbb{T})$'nin katsayıları aynı olan iki fonksiyonu hemen her yerde eşittir (@thm:fser-uniqueness). Katsayılar toplanabilirse $S_N f$, $f$'ye düzgün yakınsar (@thm:fser-absolute-convergence) ve $f'$ parçalı $C^1$ olan $f \in C^1(\mathbb{T})$ için hata en çok $2 \lVert f'' \rVert_1 / N$'dir (@cor:fser-c2-convergence).
- Üçgen dalga $\sum_{k \text{ tek}} 1/k^2 = \pi^2/8$ ve $\sum 1/n^2 = \pi^2/6$ toplamlarını verir (@cor:fser-odd-squares); ayrıca $[0, 2\pi]$ üzerinde $\sum_{k \ge 1} \cos(k x)/k^2 = \pi^2/6 - \pi x/2 + x^2/4$ olur (@prop:fser-cosine-series).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e_n$ | bir $n$ tam sayısı için çember üzerindeki $e^{i n \theta}$ dalgası | @sec:fser-examples |
| $\mathbb{T}$ | kütlesi 1 olan $d \theta/2 \pi$ ölçüsüyle $\mathbb{R}/2\pi\mathbb{Z}$ çemberi | @sec:fser-circle |
| $\hat f(n)$ | $f$'nin $n$-inci Fourier katsayısı, $f(\theta) e^{-i n \theta}$'nın $[-\pi, \pi]$ üzerindeki integralinin $\frac{1}{2\pi}$ katı | @sec:fser-coefficients |
| $S_N f$ | $f$'nin Fourier serisinin $N$ mertebeli kısmi toplamı, $\hat f(n) e_n$'nin $\lvert n \rvert \le N$ üzerinden toplamı | @sec:fser-coefficients |
| $P_r$ | Poisson çekirdeği, $0 \le r < 1$ için katsayıları $r^{\lvert n \rvert}$ | @sec:fser-coefficients |
| $f * g$ | çember üzerinde evrişim, $f(\theta - \varphi) g(\varphi) \, d\varphi$ integralinin $(1/2 \pi)$ katı | @sec:fser-convolution |
