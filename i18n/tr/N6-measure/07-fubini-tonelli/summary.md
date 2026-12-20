---
title: Özet
source: content/N6-measure/07-fubini-tonelli/summary.md
source_hash: "7894f6b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A \times B$ ölçülebilir dikdörtgenleri $\mathcal{A} \otimes \mathcal{B}$ çarpım σ-cebirini üretir (@def:fub-product-sigma). Düzlemin Borel kümeleri $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$'dir (@prop:fub-borel-plane). Ölçülebilir bir kümenin her $E_x$ ya da $E^y$ kesiti ve ölçülebilir bir fonksiyonun her kesiti ölçülebilirdir (@def:fub-section, @prop:fub-sections).
- σ-sonlu $\mu$ ve $\nu$ için $\nu(E_x)$ ve $\mu(E^y)$ dilimleri ölçülebilirdir ve bunları toplamanın iki yolu aynı sayıyı verir (@thm:fub-product-measure). Bu sayı $(\mu \otimes \nu)(E)$ çarpım ölçüsüdür ve $(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$ eşitliğini sağlayan tek ölçüdür (@def:fub-product-measure). Borel kümeleri üzerinde $m \otimes m = m_2$ olur.
- Tonelli teoremi: ölçülebilir bir $f \ge 0$ için çift integral ve iki ardışık integral, $[0, \infty]$ içinde eşittir (@thm:fub-tonelli). Fubini teoremi: aynı sonuç integrallenebilir bir $f$ için de geçerlidir; bu durumda iç integraller hemen her noktada vardır (@thm:fub-fubini). Olağan yol, $|f|$ için Tonelli'yi, sonra $f$ için Fubini'yi uygulamaktır. Tam ölçüler ve çarpımın tamlaması için aynı sonuç hemen her kesit için geçerlidir (@thm:fub-complete).
- Her koşul gereklidir. Bir çift serinin ardışık toplamları $1$ ile $0$, birim kare üzerindeki bir fonksiyonun ardışık integralleri ise $\frac{\pi}{4}$ ile $-\frac{\pi}{4}$ olur (@prop:fub-double-series, @prop:fub-bad-function, @alg:fub-double-series). $[0, 1]$ üzerindeki sayma ölçüsü σ-sonlu değildir ve bu durumda köşegenin iki farklı alanı çıkar.
- $\int f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt$ katmanlı pasta formülü, bir integrali $\{f > t\}$ kümelerinin ölçülerinden hesaplar (@prop:fub-layer-cake). İntegrallenebilir fonksiyonların $f * g$ evrişimi integrallenebilirdir ve $\int f * g = \int f \int g$ olur (@def:fub-convolution, @prop:fub-convolution-l1). Tonelli teoremi, kutupsal koordinat kullanmadan $\int e^{-x^2} \, dx = \sqrt\pi$ sonucunu da verir (@ex:fub-gaussian).
- Bağımsız rastgele değişkenlerin ortak dağılımı, dağılımlarının çarpımıdır. Düzgün dağılan bir noktanın ikili basamakları, bağımsız ve hilesiz para atışlarıdır (@thm:fub-binary-digits). Basamakları dağıtmak, dağılımları istenildiği gibi seçilmiş bağımsız değişkenlerden oluşan bir dizi verir (@prop:fub-independent-sequences, @alg:fub-digits). Her $X \ge 0$ için $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$ kuyruk formülü geçerlidir (@prop:fub-tail-formula, @sec:fub-link-p1).
- Etemadi'nin ispatı, ortak bir dağılımı ve sonlu beklenen değeri olan ikişerli bağımsız değişkenler için büyük sayılar güçlü yasasını verir (@thm:fub-strong-law). İspat; kesmeyi, $k_n = \lfloor \alpha^n \rfloor$ boyunca Chebyshev eşitsizliğini, Borel ve Cantelli lemmasını ve monoton toplamları kullanır. Böylece hemen her sayı normaldir (@sec:fub-strong-law).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{A} \otimes \mathcal{B}$ | ölçülebilir dikdörtgenlerin ürettiği çarpım σ-cebiri | @sec:fub-rectangles |
| $E_x$, $E^y$ | $X \times Y$ içindeki bir $E$ kümesinin $x$ noktasındaki düşey kesiti ve $y$ noktasındaki yatay kesiti | @sec:fub-rectangles |
| $f_x$, $f^y$ | $X \times Y$ üzerindeki bir $f$ fonksiyonunun $y \mapsto f(x, y)$ ve $x \mapsto f(x, y)$ kesitleri | @sec:fub-rectangles |
| $\mu \otimes \nu$ | iki σ-sonlu ölçünün çarpım ölçüsü | @sec:fub-product-measure |
| $f * g$ | $\mathbb{R}^n$ üzerinde iki integrallenebilir fonksiyonun evrişimi | @sec:fub-uses |
| $d_k(x)$ | $x \in [0, 1)$ sayısının $k$'inci ikili basamağı | @sec:fub-link-p1 |
