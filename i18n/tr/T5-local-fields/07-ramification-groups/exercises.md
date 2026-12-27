---
title: "Alıştırmalar"
source: content/T5-local-fields/07-ramification-groups/exercises.md
source_hash: "8df17315"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lrmg-zeta-five {level=1}
$\mathbb{Q}_5(\zeta_5)$'in $\mathbb{Q}_5$ üzerindeki dallanma gruplarını ve Herbrand fonksiyonunu bulun. Aynısını herhangi bir $p$ asalı ile $\mathbb{Q}_p(\zeta_p)$ için yapın.
:::

::: exercise exr:lrmg-sqrt-three {level=1}
$\mathbb{Q}_3(\sqrt3)$'ün $\mathbb{Q}_3$ üzerindeki sıçramasını bulun. Sonra, $p$ tek sayı olmak üzere $\mathbb{Q}_p$'nin dallanan her kuadratik genişlemesinin sıçramasının $0$ olduğunu gösterin.
:::

::: exercise exr:lrmg-phi-nine {level=1}
$L = \mathbb{Q}_3(\zeta_9)$, $K = \mathbb{Q}_3$ ve $u = 0, 1, 2, 3$ için $\varphi_{L/K}(u)$'yu hesaplayın. $v = 1, 2$ için $\psi_{L/K}(v)$'yi hesaplayın. Grafiği çizin.
:::

::: exercise exr:lrmg-norms-unramified {level=1}
$\mathbb{Q}_2(\sqrt5)$'in norm grubunu kare sınıflarının bir birleşimi olarak bulun. $2$ bir norm mudur? Normu $-1$ olan bir eleman verin.
:::

::: exercise exr:lrmg-subgroup-upper {level=2}
$G$, $\mathbb{Q}_3(\zeta_9)$'un $\mathbb{Q}_3$ üzerindeki grubu ve $H$, onun mertebesi $3$ olan alt grubu olsun. Bütün $v \geq -1$'ler için $H^v$ ve $H \cap G^v$'yi bulun. Hangi $v$'ler için bunlar farklıdır? Sonra $\mathbb{Q}_3(\zeta_9)$'un kübik alt cisminin sıçramasını bulun.
:::

::: exercise exr:lrmg-biquadratic {level=2}
1. $\mathbb{Q}_2(\sqrt2, \sqrt3)$'ün üst ve alt sıçramalarını kuadratik alt cisimlerinden bulun.
2. Aynısını $\mathbb{Q}_2(\sqrt2, \sqrt5)$ için yapın.
3. $L/K$'nin grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$ olsun. $K$'nin $L$ içindeki üç kuadratik genişlemesinin sıçramalarının en büyük ikisinin eşit olduğunu gösterin.
:::

::: exercise exr:lrmg-tame {level=2}
$L/K$'nin ancak ve ancak $G_1 = 1$ ise uysal olduğunu gösterin. Sonra $L^{G_1}$'in $K$'nin uysal bir genişlemesi olduğunu ve $K$'nin $L$ içindeki her uysal genişlemesini içerdiğini gösterin.
:::

::: exercise exr:lrmg-artin-schreier {level=2}
$K = \mathbb{F}_p((t))$ ve $y^p - y = t^{-1}$ ile $L = K(y)$ olsun. @prop:kumm-artin-schreier gereğince $L/K$'nin otomorfizmaları $y$'yi, $a \in \mathbb{F}_p$ olmak üzere $y + a$'ya gönderir. $L/K$'nin tam dallandığını ve derecesinin $p$ olduğunu, $\frac1y$'nin bir yerel üreteç olduğunu ve sıçramanın $1$ olduğunu gösterin. Sonra $t^{-1}$'in yerine, $p$ ile aralarında asal olan bir $m \geq 1$ sayısıyla $t^{-m}$ koyun ve sıçramanın $m$ olduğunu gösterin.
:::

::: exercise exr:lrmg-a5-s4 {level=2}
1. $A_5$'in bir yerel cisim üzerindeki bir polinomun Galois grubu olmadığını gösterin.
2. $S_4$, $\mathbb{Q}_p$'nin bir genişlemesinin Galois grubu olsun. $p = 2$ olduğunu gösterin ve $G_0$ ile $G_1$'i bulun.
3. $x^4 + 2x + 2$'nin $\mathbb{Q}_2$ üzerindeki grubunun $S_4$ olduğunu gösterin. $x_1, \dots, x_4$ kökleri için $y = x_1x_2 + x_3x_4$ sayılarını kullanın. Bunlar $y^3 - 8y - 4$'ün kökleridir ve iki polinomun da diskriminantı $1616 = 16 \cdot 101$'dir.
:::

::: exercise exr:lrmg-psi-whole {level=2}
$v \geq -1$ bir tam sayı ise $\psi_{L/K}(v)$'nin bir tam sayı olduğunu gösterin. Bir $u$ tam sayısı için $\varphi_{L/K}(u)$'nun tam sayı olmadığı bir örnek verin. $\psi_{L/K}$'nin dışbükey olduğunu gösterin.
:::

::: exercise exr:lrmg-norm-squares {level=2}
Kuadratik bir $L/K$ genişlemesinin norm grubunun $K^{\times2}$'yi içerdiğini, $K$'nin karakteristiği $2$ değilse $L = K(\sqrt d)$ için $-d$'yi içerdiğini gösterin. $\mathbb{Q}_2(i)$'nin norm grubunu bulun. Tek sayı olan hangi tam sayılar $\mathbb{Q}_2$'de iki karenin toplamıdır?
:::

::: exercise exr:lrmg-commutator {level=3}
$i, j \geq 1$ ile $\sigma \in G_i$ ve $\tau \in G_j$ olsun. $\sigma\tau\sigma^{-1}\tau^{-1} \in G_{i + j}$ olduğunu gösterin. Daha kesin olarak, sabit tutulan bir yerel üreteç için şunu gösterin:
$$ \theta_{i + j}(\sigma\tau\sigma^{-1}\tau^{-1}) = (j - i)\,\theta_i(\sigma)\theta_j(\tau) . $$
İpucu: $\sigma(\Pi) = \Pi(1 + a)$ ve $\tau(\Pi) = \Pi(1 + b)$ yazın ve $\sigma\tau(\Pi)$'yi $\tau\sigma(\Pi)$ ile karşılaştırın.
:::

::: exercise exr:lrmg-breaks-congruent {level=3}
$k$'nin karakteristiği $p > 0$ olsun. Alt numaralamadaki herhangi iki $i, j \geq 1$ sıçramasının $p$ modülünde denk olduğunu gösterin. Bunu $\mathbb{Q}_p(\zeta_{p^n})$ için kontrol edin. İpucu: $j$ olarak en büyük sıçramayı alın ve @exr:lrmg-commutator alıştırmasını kullanın.
:::

::: exercise exr:lrmg-quaternion {level=3}
$L/K$, grubu $\{\pm1, \pm i, \pm j, \pm k\}$ kuaterniyon grubu olan, tam dallanan bir Galois genişlemesi olsun. $G_1 = G$, $G_2 = G_3 = \{\pm1\}$ ve $G_4 = 1$ olduğunu varsayın.

1. Üst sıçramaları hesaplayın. @thm:lrmg-hasse-arf ile neden bir çelişki yoktur?
2. $K$ ile $L$ arasındaki, $K$ üzerinde Galois olan cisimlerin sıçramalarını bulun.
3. $K$'nin kalan sınıfı cisminin en az $4$ elemanı olduğunu gösterin.
:::

::: exercise exr:lrmg-norm-tame {level=3}
$L/K$, yerel cisimlerin, tam dallanan, uysal ve derecesi $e$ olan devirli bir genişlemesi olsun ve $q$, $k$'nin elemanlarının sayısı olsun. $U_L \to U_K$ normunu, @lem:lrmg-norm-filtration lemmasındaki gibi, düzey düzey betimleyin. Buradan $[K^\times : N_{L/K}(L^\times)] = e$ olduğu sonucunu çıkarın.
:::

::: exercise exr:lrmg-hasse-arf {level=4 source=hasse1930}
$L/K$, grubu değişmeli bir $G$ olan bir Galois genişlemesi, $p > 0$, $k$'nin karakteristiği ve $m = \lvert G_0/G_1 \rvert$ olsun.

1. $t \geq 1$, alt numaralamadaki bir sıçrama olsun. $m$'nin $t$'yi böldüğünü gösterin. İpucu: $\sigma \in G_0$ ve $\tau \in G_t$ için $\theta_t(\sigma\tau\sigma^{-1})$'i hesaplayın.
2. $G_1$'in mertebesi $p^2$'yi bölüyorsa bütün üst sıçramaların tam sayı olduğunu gösterin.
3. $G_1$ devirli ve mertebesi $p^3$ ise bu akıl yürütme nerede durur?
:::

::: exercise exr:lrmg-small-degrees {level=2 compute=true}
$\mathbb{Q}_2$'nin ve $\mathbb{Q}_3$'ün bütün kuadratik ve bütün kübik Galois genişlemelerinin sıçramalarını hesaplayın. $\mathbb{Q}_3$'ün dallanan kübik genişlemeleri için, katsayıları $0$'dan $26$'ya kadar olan $x^3 + ax^2 + bx + c$ Eisenstein polinomlarından geçin ve diskriminantı bir kare olanları tutun. Sonra gördüğünüzü @eq:lrmg-polygon-points eşitliğinden ispatlayın.
:::

::: exercise exr:lrmg-lean-inertia {level=1 lean=true}
Mathlib'de `A.decompositionSubgroup K`, `L`'nin `K` üzerindeki, `A` değerleme halkasını kendisine gönderen otomorfizmalarının grubudur ve `A.inertiaSubgroup K` onun içindeki eylemsizlik grubudur. Eylemsizlik grubunun bir normal alt grup olduğunu ispatlayın.

```lean
import Mathlib.RingTheory.Valuation.RamificationGroup

example (K : Type*) {L : Type*} [Field K] [Field L] [Algebra K L]
    (A : ValuationSubring L) : (A.inertiaSubgroup K).Normal := by
  sorry
```

Daha yüksek gruplar için ana adımı ispatlayın: $g$, grubun kendisine gönderdiği bir $I$ ideali modülünde aşikâr ise $g$'nin her eşleniği de öyledir.

```lean
import Mathlib.RingTheory.Valuation.RamificationGroup

example {G R : Type*} [Group G] [CommRing R] [MulSemiringAction G R] (I : Ideal R)
    (hI : ∀ g : G, ∀ x ∈ I, g • x ∈ I) (g h : G) (hg : ∀ x : R, g • x - x ∈ I) (x : R) :
    (h * g * h⁻¹) • x - x ∈ I := by
  sorry
```
:::

::: lean exr:lrmg-lean-inertia
:::

## Konuşalım

- İki genişlemenin grubu aynı, $e$'si aynı ve $f$'si aynı, yine de sıçramaları farklı olabilir. Bir sıçrama size bir cismin aritmetiği hakkında, grubun söylemediği neyi söyler?
- Alt numaralar alt gruplar için, üst numaralar bölüm grupları için doğrudur. İkisi için de doğru olan bir numaralama var mıdır? $\mathbb{Q}_2(\zeta_8)$ ile bir neden bulmaya çalışın.
- Öğretin: bir otomorfizmanın birim dönüşüme bir başkasından daha yakın olmasının ne demek olduğunu, @fig:lrmg-opening içinde gösterilen, $x^4 + 1$'in dört köküyle bir arkadaşınıza açıklayın.
- Proje: $\mathbb{Q}_2$ üzerinde derecesi $4$ olan beş Eisenstein polinomu seçin. Dallanma çokgenlerini bir programla çizin. Bunların hangileri bir Galois genişlemesine ait olabilir?
