---
title: "Özet"
source: content/N7-functional-analysis/05-baire-at-work/summary.md
source_hash: "494bad25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tam olmayan bir uzayda, bir sınırlı fonksiyoneller ailesinin, polinomlar üzerindeki fark bölümlerinin gösterdiği gibi, her noktada sınırlı değerleri ve sınırsız normları olabilir (@prop:omap-polynomials). Bir Banach uzayında düzgün sınırlılık ilkesi bunu yasaklar (@sec:omap-examples).
- Operatörler her noktada yakınsıyorsa kuvvetli yakınsar (@def:omap-strong-convergence). Banach uzayları arasında bu, ancak ve ancak normların ortak bir sınırı varsa ve operatörler yoğun bir küme üzerinde yakınsıyorsa sağlanır (@thm:omap-banach-steinhaus). Fourier kısmi toplamlarının normları $L_n \to \infty$'dur (@alg:omap-lebesgue). Kuadratür kuralları, ancak ve ancak $\sum_j |w_{n, j}|$ toplamlarının ortak bir sınırı varsa ve kurallar polinomlar üzerinde yakınsıyorsa, her sürekli fonksiyon için yakınsar (@prop:omap-quadrature) ve kapalı Newton-Cotes kuralları bu testi geçemez (@alg:omap-weights). Zayıf sınırlı bir küme bir yuvarın içindedir (@prop:omap-weakly-bounded) ve bir Banach uzayı üzerinde ayrı ayrı sürekli çift doğrusal bir dönüşüm süreklidir (@prop:omap-bilinear).
- Bir Banach uzayından bir Banach uzayı üzerine sınırlı bir operatör açık kümeleri açık kümelere gönderir (@thm:omap-open-mapping). İspat, $T(B_X)$'in kapanışında bir yuvar için Baire teoremini, kapanışı kaldırmak için ardışık yaklaşımı kullanır.
- Banach uzayları arasında sınırlı ve birebir örten bir dönüşümün sınırlı bir tersi vardır ve görüntü kümesi kapalı olan birebir bir $T$ operatörü, bir $c > 0$ için $\lVert T x \rVert \ge c \lVert x \rVert$ koşulunu sağlar (@thm:omap-bounded-inverse). İki tam normdan biri ötekinin en çok sabit bir katı ise normlar denktir (@prop:omap-equivalent-norms). $L^1[-\pi, \pi]$'den $c_0$ içine Fourier katsayıları dönüşümü birebirdir ve örten değildir (@prop:omap-fourier-not-onto). Her ayrılabilir Banach uzayı $\ell^1$'in bir bölüm uzayıdır (@prop:omap-quotient-ell1).
- Kapalı bir operatör, bir tanım kümesi üzerinde, grafiği kapalı bir küme olan bir operatördür (@def:omap-closed-operator). Bir Banach uzayının tamamında tanımlı kapalı bir operatör sınırlı bir operatördür (@thm:omap-closed-graph). $C^1[0, 1]$ üzerindeki türev kapalı bir operatördür, ama sınırlı değildir (@prop:omap-derivative-closed). Bir Hilbert uzayının tamamında tanımlı simetrik bir operatör sınırlı bir operatördür (@thm:omap-hellinger-toeplitz).
- Görüntü kümesi ve çekirdeği kapalı olan bir izdüşüm sınırlı bir operatördür, dolayısıyla kapalı bir alt uzayın, ancak ve ancak sınırlı bir izdüşümün görüntü kümesi ise kapalı bir tümleyeni vardır (@thm:omap-complemented). Bir Hilbert uzayının her kapalı alt uzayının kapalı bir tümleyeni vardır; $c_0$'ın ise $\ell^\infty$ içinde yoktur (@sec:omap-complemented).
- Ters fonksiyon teoreminde birebir örten bir türev yeter (@cor:omap-inverse-function). $C[0, 1]$ üzerinde $u + V(u^2) = g$ için her türev birebir örtendir ve Newton yöntemi karesel yakınsar (@alg:omap-newton).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B_X$ | $X$'in açık birim yuvarı | @sec:omap-open-mapping |
| $L_n$ | Lebesgue sabiti, $n$-inci Fourier kısmi toplamının normu | @sec:omap-banach-steinhaus |
| $C_{2\pi}$ | $[-\pi, \pi]$ üzerinde $f(-\pi) = f(\pi)$ olan sürekli fonksiyonlar | @sec:omap-banach-steinhaus |
| $\operatorname{dom} T$ | bir $T$ operatörünün tanım kümesi | @sec:omap-closed-graph |
| $\Gamma_T$ | $T$'nin $X \times Y$ içindeki grafiği | @sec:omap-closed-graph |
