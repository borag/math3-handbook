---
title: "Özet"
source: content/G5-algebraic-topology/10-cup-products/summary.md
source_hash: "d046f113"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $p$-kozincir ile bir $q$-kozincirin kup çarpımı, birincinin ön $p$-yüz üzerindeki değerini ikincinin arka $q$-yüz üzerindeki değeriyle çarpar. Leibniz formülünü sağlar, dolayısıyla kohomolojiye geçer (@def:cup-cup, @prop:cup-leibniz).
- $H^*(X; R)$ kohomoloji halkası birleşmelidir ve birim elemanı vardır, dönüşümler için doğaldır, bir Delta kompleksi üzerinde hesaplanabilir ve dereceli değişmelidir: $a b = (-1)^{p q} b a$. (@def:cup-ring, @thm:cup-properties, @thm:cup-commutative).
- Simit üzerinde $\alpha \beta = \gamma = - \beta \alpha$'dır ve kareler $0$'dır. $M_g$ üzerinde, $H^1$ üzerindeki çarpımın matrisinin $g$ bloğu vardır. $2$ modülünde $\mathbb{R}P^2$'nin $1$ dereceli sınıfının karesi $0$ değildir, Klein şişesinin bir sınıfınınki de öyledir (@prop:cup-torus, @prop:cup-surfaces, @ex:cup-rp2, @ex:cup-klein).
- Bir kama toplamında, farklı toplam terimlerinden gelen sınıfların çarpımları $0$'dır (@prop:cup-wedge, @prop:cup-torus-not-wedge). İki algoritma çarpımları ve $H^1$ üzerindeki matrisi hesaplar (@alg:cup-aw, @alg:cup-table).
- $a \times b = p_1^* a \smile p_2^* b$ çapraz çarpımı, $Y$'nin grupları sonlu ranklı ve serbest olduğunda $H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R)$ Künneth formülünü verir. Demek ki $H^*(T^n)$ bir dış cebirdir (@def:cup-cross, @thm:cup-kunneth, @prop:cup-tn).
- $H^*(\mathbb{R}P^n; \mathbb{Z}/2)$ ve $H^*(\mathbb{C}P^n)$ halkaları kesilmiş polinom halkalarıdır. (@thm:cup-projective, @lem:cup-local).
- Bir $S^n \to S^{n-1}$ tek dönüşümü, $\alpha^n$'yi $0$'a gönderen bir halka dönüşümü indüklerdi. Demek ki böyle bir dönüşüm yoktur ve her $S^n \to \mathbb{R}^n$ dönüşümü iki antipodal noktada aynı değeri alır. Bir hiperdüzlem $\mathbb{R}^n$'deki $n$ kümeyi ikiye böler (@thm:cup-borsuk-ulam, @cor:cup-ham-sandwich).
- $f \colon S^{2n-1} \to S^n$'nin Hopf değişmezi, $C_f$ uzayındaki $n$ dereceli sınıfın karesidir. Hopf'un $h$ dönüşümü için $C_h = \mathbb{C}P^2$'dir ve değişmez $\pm 1$'dir, dolayısıyla $h$ sıfıra homotop değildir. (@def:cup-hopf-invariant, @thm:cup-hopf-map).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi \smile \psi$ | iki kozincirin ya da iki sınıfın kup çarpımı | @sec:cup-product |
| $a \times b$ | $X$ ve $Y$'nin sınıflarının çapraz çarpımı, $X \times Y$'nin bir sınıfı | @sec:cup-kunneth |
| $H(f)$ | bir $f \colon S^{2n-1} \to S^n$ dönüşümünün Hopf değişmezi | @sec:cup-hopf |
