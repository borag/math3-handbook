---
title: Özet
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/summary.md
source_hash: "63ba6091"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bu kitabın $\mathcal{H}^s$ ölçüsü, N6'daki ölçünün $\omega_s 2^{-s}$ katıdır (@def:hcov-hausdorff). Yuvarlarla yapılan örtüler en çok $2^s$ çarpanı kadar fazlasını verir (@prop:hcov-spherical).
- Steiner simetrizasyonu hacmi korur ve çapı artırmaz (@lem:hcov-steiner). Bu yüzden çapı aynı olan bütün kümeler arasında en büyük hacim yuvarınkidir (@thm:hcov-isodiametric). Bu yüzden $\mathbb{R}^n$ üzerinde $\mathcal{H}^n(A) = \mathcal{S}^n(A) = |A|$ olur (@thm:hcov-lebesgue).
- Yarıçapları sınırlı, merkezleri sınırlı bir $A$ kümesinde olan ve $A$'nın her noktasında bir ya da daha çok sayıda bulunan kapalı yuvarlar, ayrık yuvarlardan oluşan ve birlikte $A$'yı örten $9^n$ aile içerir (@thm:hcov-besicovitch). Bu yüzden küçük ayrık yuvarlar her kümeyi, bir Radon ölçüsünün bir sıfır kümesi farkıyla doldurur (@thm:hcov-fill-radon).
- $D_\mu \nu$ türevi $\mu$-hemen her yerde vardır ve $\nu$'nün mutlak sürekli kısmının yoğunluğudur (@thm:hcov-differentiation). Hemen her nokta bir Lebesgue noktasıdır (@cor:hcov-lebesgue-points).
- $A$ üzerinde üst yoğunluğun $\ge t$ olması $\mu(A) \ge t \, \mathcal{H}^s(A)$ verir, üst yoğunluğun $\le t$ olması ise $\mu(A) \le 2^s t \, \mathcal{H}^s(A)$ verir (@thm:hcov-density-comparison).
- Ölçüsü yerel sonlu olan bir kümenin üst yoğunluğu, kümenin hemen hemen bütün noktalarında $2^{-s}$ ile $1$ arasındadır (@cor:hcov-density-bounds). İçerik için alt sınır her kümede geçerlidir (@prop:hcov-content-density).
- Bir vektör Radon ölçüsü, bir birim vektör alanı ile kendi toplam değişiminin çarpımıdır (@prop:hcov-polar). Bu, $C_c(\Omega; \mathbb{R}^N)$ üzerinde yerel sınırlı bir fonksiyonel ile aynı şeydir (@thm:hcov-vector-riesz).
- Yerel sınırlar, zayıf yıldız yakınsak bir alt dizi verir (@thm:hcov-weak-compactness). Limitte değişim kaybolabilir ama ortaya çıkamaz (@prop:hcov-weak-limits).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\omega_n$ | $\mathbb{R}^n$ içindeki birim yuvarın hacmi | @eq:hcov-omega |
| $\mathcal{H}^s$ | $(\operatorname{diam} U_j)^s$ sayılarının toplamının önünde $\omega_s 2^{-s}$ sabiti bulunan Hausdorff ölçüsü; böylece $\mathcal{H}^n$, $\mathbb{R}^n$ üzerinde Lebesgue ölçüsüdür | @eq:hcov-hausdorff |
| $\mathcal{H}^s_\delta$ | $\omega_s 2^{-s}$ sabitiyle Hausdorff toplamları | @eq:hcov-hausdorff |
| $\mathcal{S}^s$ | yalnızca yuvarlarla yapılan örtülerden elde edilen, $s$ boyutlu küresel Hausdorff ölçüsü | @def:hcov-spherical |
| $A^s$ | bir $A$ kümesinin sabit bir yöndeki Steiner simetrizasyonu | @eq:hcov-steiner |
| $N(n)$ | $\mathbb{R}^n$ içinde Besicovitch örtü teoreminde yeterli olan ayrık yuvar ailelerinin sayısı, $9^n$ | @thm:hcov-besicovitch |
| $D_\mu \nu$ | bir $\nu$ Radon ölçüsünün bir $\mu$ Radon ölçüsüne göre türevi, $\nu(B(x, r))/\mu(B(x, r))$ oranının $r \to 0$ için limiti | @def:hcov-derivative |
| $\mu \llcorner A$ | bir ölçünün, bir formun ya da bir akımın bir kümeye kısıtlaması; $(\mu \llcorner A)(B) = \mu(A \cap B)$ | @sec:hcov-densities |
| $\Theta^s(\mu, x)$ | bir ölçünün bir noktadaki $s$ boyutlu yoğunluğu, $\mu(B(x, r))/(\omega_s r^s)$ oranının $r \to 0$ için limiti | @def:hcov-density |
| $\Theta^{*s}(\mu, x)$ | bir ölçünün bir noktadaki $s$ boyutlu üst yoğunluğu | @eq:hcov-density |
| $\Theta_*^s(\mu, x)$ | bir ölçünün bir noktadaki $s$ boyutlu alt yoğunluğu | @eq:hcov-density |
| $\lvert \nu \rvert$ | bir vektör Radon ölçüsünün toplam değişimi; bir küme için Lebesgue ölçüsü, bir vektör için uzunluktur | @eq:hcov-variation |
| $C_c(\Omega; \mathbb{R}^N)$ | bir $\Omega$ açık kümesinden $\mathbb{R}^N$'ye giden kompakt destekli sürekli dönüşümler | @thm:hcov-vector-riesz |
