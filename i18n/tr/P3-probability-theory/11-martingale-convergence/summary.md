---
title: Özet
source: content/P3-probability-theory/11-martingale-convergence/summary.md
source_hash: "cffceade"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Pólya torbasında kırmızı topların oranı bir martingaldir. Bu oran her çalıştırmada beta dağılımlı rastgele bir limite yakınsar (@prop:mconv-polya).
- Yakınsamayan bir yol, uç noktaları rasyonel olan bir aralığı sonsuz kez yukarı doğru geçer. Yukarı geçiş eşitsizliği, bir alt martingalin yukarı geçişlerinin ortalama sayısını sınırlar (@thm:mconv-upcrossing).
- $L^1$ içinde sınırlı bir alt martingal, integrallenebilir bir limite hemen hemen kesin yakınsar (@thm:mconv-doob). Negatif olmayan her üst martingal de öyle yakınsar (@prop:mconv-supermartingale). Yakınsama $L^1$ içinde geçerli olmak zorunda değildir (@prop:mconv-not-l1). $m \le 1$ ve $p_1 < 1$ olan bir dallanma süreci tükenir ve $Z_n / m^n$ yakınsar (@prop:mconv-branching).
- Bir martingal için düzgün integrallenebilirlik, $L^1$ içinde yakınsama ve integrallenebilir bir değişkenle kapalı olma birbirine denktir (@thm:mconv-ui). $p > 1$ için $L^p$ içinde sınırlı olmak, $L^p$ içinde yakınsama verir (@prop:mconv-lp). Durdurulmuş martingal düzgün integrallenebilir olduğunda isteğe bağlı durdurma geçerlidir (@prop:mconv-ui-stopping).
- Hemen hemen kesin olarak ve $L^1$ içinde $\mathbb{E}[X \mid \mathcal{F}_n] \to \mathbb{E}[X \mid \mathcal{F}_\infty]$ olur (@thm:mconv-levy-upward). İntegrallenebilir bir fonksiyonun dyadik ortalamaları ona yakınsar (@prop:mconv-dyadic) ve $\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$ olur (@prop:mconv-levy-01). Bu sonuç Kolmogorov 0-1 yasasını içerir.
- Geriye doğru bir martingal hiçbir koşul olmadan yakınsar (@thm:mconv-backward). Bu, ortalaması sonlu bağımsız ve aynı dağılımlı değişkenler için güçlü yasayı verir; yakınsama $L^1$ içinde de geçerlidir (@prop:mconv-slln).
- Ortalaması $1$ olan, bağımsız ve negatif olmayan çarpanların çarpımı, karekök ortalamalarının çarpımına göre ya düzgün integrallenebilirdir ya da $0$'a yakınsar (@thm:mconv-kakutani). Bu yüzden çarpanları denk olan iki çarpım dağılımı ya denktir ya da tekildir (@prop:mconv-kakutani-measures). Yoğunluklar da sonlu bölüntüler üzerindeki oranların limitleridir (@prop:mconv-radon-nikodym).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_n$ | Pólya torbasındaki kırmızı top sayısı | @sec:mconv-polya |
| $B_n$ | Pólya torbasındaki mavi top sayısı | @sec:mconv-zero-one |
| $M_n$ | Pólya torbasındaki kırmızı topların oranı | @sec:mconv-polya |
| $\beta_{r,b}$ | $r$ ve $b$ parametreli beta yoğunluğu | @sec:mconv-polya |
| $\Theta$ | dağılımı $\beta_{r,b}$ olan rastgele yanlılık | @sec:mconv-polya |
| $U_n[a, b]$ | $n$ anına kadar $[a, b]$ aralığının yukarı geçiş sayısı | @sec:mconv-upcrossings |
| $\sigma_j$, $\tau_j$ | $j$-inci alım satımın başladığı ve bittiği anlar | @sec:mconv-upcrossings |
| $H_k$, $(H \cdot X)_n$ | $k$ anında tutulan hisse sayısı ve alım satımların kazancı | @sec:mconv-upcrossings |
| $X_\infty$ | bir martingalin hemen hemen kesin limiti | @sec:mconv-doob |
| $\mathcal{F}_\infty$ | $\sigma\big(\bigcup_n \mathcal{F}_n\big)$ σ-cebiri | @sec:mconv-levy-upward |
| $\mathcal{G}_n$ | azalan bir σ-cebir dizisi | @sec:mconv-backward |
| $\mathcal{G}_\infty$ | $\mathcal{G}_n$ σ-cebirlerinin kesişimi | @sec:mconv-backward |
| $\mathcal{D}_n$ | uzunluğu $2^{-n}$ olan dyadik aralıkların σ-cebiri | @sec:mconv-levy-upward |
| $Z_n$, $m$ | bir dallanma sürecinin büyüklüğü ve ortalama çocuk sayısı | @sec:mconv-doob |
| $W_n$ | normlanmış dallanma süreci $Z_n / m^n$ | @sec:mconv-doob |
| $L_n$ | ilk $n$ koordinatın olabilirlik oranı | @sec:mconv-likelihood |
| $\xi_k$ | $g_k(X_k)$ biçiminde, ortalaması $1$ olan, $\ge 0$ bağımsız çarpanlar | @sec:mconv-likelihood |
| $\rho_k$ | $\mathbb{E}\sqrt{\xi_k}$ ortalaması ya da $\int \sqrt{g_k} \, d\mu_k$ | @sec:mconv-likelihood |
