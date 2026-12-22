---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/01-number-fields/exercises.md
source_hash: "51491078"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nfld-golden {level=1}
$(1 + \sqrt 5)/2$'nin bir cebirsel tam sayı olduğunu, $(1 + \sqrt 3)/2$'nin ise olmadığını gösterin. Her birinin minimal polinomunu verin.
:::

::: exercise exr:nfld-inverse {level=1}
$1 + \sqrt[3]{2}$'nin tersini, $\mathbb{Q}(\sqrt[3]{2})$'nin $1, \sqrt[3]{2}, \sqrt[3]{4}$ tabanında bulun.
:::

::: exercise exr:nfld-signature-fourth {level=1}
$\mathbb{Q}(\sqrt[4]{2})$'nin dört gömmesini yazın ve imzasını bulun.
:::

::: exercise exr:nfld-norm-six {level=1}
$\mathbb{Q}(\sqrt{-2})$'nin normu en çok $6$ olan bütün tam sayılarını listeleyin. Bunları düzlemde çizin.
:::

::: exercise exr:nfld-minpoly {level=2}
@prop:nfld-minimal-polynomial önermesini Gauss lemmasıyla ispatlayın. $\alpha$, monik bir $g \in \mathbb{Z}[x]$'in bir kökü olsun ve $\mathbb{Q}[x]$ içinde $g = m_\alpha h$ olsun.

1. $cm_\alpha$ ve $eh$, $\mathbb{Z}[x]$ içinde ilkel polinomlar olacak biçimde pozitif $c$ ve $e$ tam sayıları olduğunu gösterin.
2. $ce = 1$ olduğunu göstermek için A4, @thm:pring-gauss-lemma teoremini kullanın.
:::

::: exercise exr:nfld-square-root {level=2}
$a$, bir $K$ sayı cisminin bir tam sayısı, $u$ da $K$'nin bir genişlemesinde $x^2 - a$'nın bir kökü olsun.

1. $u$'nun bir cebirsel tam sayı olduğunu gösterin.
2. $a = 1 + \sqrt 2$ için $u$'nun minimal polinomunu ve $\mathbb{Q}(u)$'nun imzasını bulun.
3. $u^2 \in \mathcal{O}_K$ olan bir $u \in K$ alın. $u \in \mathcal{O}_K$ olduğunu gösterin. $u^2$ yerine $2u$ için de aynısı doğru mudur?
:::

::: exercise exr:nfld-roots-sqrt2-i {level=2}
$\mathbb{Q}(\sqrt 2, i)$'deki bütün birim kökleri bulun.
:::

::: exercise exr:nfld-infinitely-many-primes {level=2}
$K$ bir sayı cismi olsun.

1. $\mathcal{O}_K$'nin sıfırdan farklı her asal idealinin tek bir asal sayı içerdiğini gösterin.
2. $\mathcal{O}_K$'nin sıfırdan farklı sonsuz sayıda asal ideali olduğunu gösterin. A7, @thm:intx-lying-over teoremini kullanın.
3. $\mathcal{O}_K$'nin sıfırdan farklı her asal idealinin maksimal olduğunu gösterin. @cor:nfld-ideal-rank sonucunu kullanın.
:::

::: exercise exr:nfld-subring {level=2}
$S$, bir $K$ sayı cisminin, değişmeli grup olarak sonlu üreteçli bir alt halkası olsun.

1. $S \subseteq \mathcal{O}_K$ olduğunu gösterin. Demek ki $\mathcal{O}_K$, $K$'nin grup olarak sonlu üreteçli en büyük alt halkasıdır.
2. $\mathbb{Z}[\tfrac12]$'nin grup olarak sonlu üreteçli olmadığını 1. maddeyi kullanmadan gösterin.
:::

::: exercise exr:nfld-denominator {level=2}
$\alpha$, bir sayı cisminin derecesi $d$ olan bir elemanı ve $cx^d + c_1x^{d-1} + \dots + c_d$, $\mathbb{Z}[x]$ içinde kökü $\alpha$ olan ve $c > 0$ olan ilkel polinom olsun.

1. $c\alpha$'nın bir cebirsel tam sayı olduğunu gösterin.
2. $m$, $m\alpha$'yı bir cebirsel tam sayı yapan en küçük pozitif tam sayı olsun. $m \mid c$ ve $c \mid m^d$ olduğunu gösterin.
3. $\alpha = 1/\sqrt 8$ için $c$ ve $m$'yi bulun.
:::

::: exercise exr:nfld-roots-of-unity {level=3}
@prop:nfld-roots-of-unity önermesindeki sonluluğu @thm:nfld-bounded olmadan ispatlayın.

1. Her $m \geq 1$ için $\varphi(m) \geq \sqrt{m/2}$ olduğunu gösterin. Önce asal kuvvetlerini ele alın.
2. $K$'nin derecesi $n$ olsun. $K$'deki her birim kökün mertebesinin en çok $2n^2$ olduğunu ve $w_K \leq 2n^2$ olduğunu gösterin.
3. Derece $4$ iken $w_K$ hangi değerleri alabilir? Her değer için bir cisim verin.
:::

::: exercise exr:nfld-two-cos {level=3}
$\alpha$, bütün eşlenikleri gerçek olan ve $[-2, 2]$ içinde bulunan bir cebirsel tam sayı olsun. $\alpha$'nın her eşleniğinin, bir $r$ rasyonel sayısıyla $2\cos(r\pi)$ olduğunu gösterin. İpucu: $x^2 - \alpha x + 1$'in bir $\beta$ köküne bakın. Karşıtını da gösterin.
:::

::: exercise exr:nfld-plastic {level=3}
$f(x) = x^3 - x - 1$ olsun.

1. $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğunu, tek bir gerçek $\rho$ kökü olduğunu ve $\rho > 1$ olduğunu gösterin.
2. Öteki iki kökün birim çemberin içinde bulunduğunu gösterin.
3. $k \to \infty$ iken $\rho^k$'nin en yakın rasyonel tam sayıya uzaklığının $0$'a yakınsadığını gösterin.
:::

::: exercise exr:nfld-resultant-sum {level=3}
$\alpha$ ve $\beta$, minimal polinomları $f$ ve $g$ olan cebirsel tam sayılar olsun. A5, @prop:splf-resultant-sum önermesindeki resültantı kullanın.

1. $\alpha + \beta$'nın $\mathbb{Z}[y]$ içinde derecesi $\deg f \cdot \deg g$ olan monik bir polinomun kökü olduğunu gösterin. Bu, iki tam sayının toplamının bir tam sayı olduğunu yeniden ispatlar.
2. Bu polinomu $\sqrt 2 + \sqrt[3]{2}$ için bulun.
3. $\alpha\beta$ için böyle bir polinomu, kökler üzerinden bir çarpım olarak verin ve katsayılarının $\mathbb{Z}$'nin içinde olduğunu ispatlayın.
:::

::: exercise exr:nfld-smallest-house {level=4 source=schinzelzassenhaus1965}
$M_n$, derecesi $n$ olan bir cebirsel tam sayının $1$'den büyük en küçük evi olsun.

1. $M_n$'nin var olduğunu ve $M_n \leq 2^{1/n}$ olduğunu gösterin.
2. $M_1 = 2$ ve $M_2 = \sqrt 2$ olduğunu gösterin.
3. Schinzel ve Zassenhaus, bir $c > 0$ sabitiyle $M_n \geq 1 + c/n$ olduğu sanısını ortaya attı. Dimitrov $n > 1$ için $M_n \geq 2^{1/(4n)}$ olduğunu ispatladı [@dimitrov2019]. $n > 1$ için $n(M_n - 1)$'in iki pozitif sabit arasında bulunduğunu çıkarın.
4. $M_3$'ü hesaplayın ve $2^{1/3}$ ile karşılaştırın.
:::

::: exercise exr:nfld-four-squares {level=4 source=siegel1921}
Bir $K$ sayı cisminin bir $\alpha$ elemanına, her gerçek $\sigma$ gömmesi için $\sigma(\alpha) > 0$ ise tümüyle pozitif denir. Siegel, $K$'nin tümüyle pozitif her elemanının, $K$'nin dört elemanının karelerinin toplamı olduğunu ispatladı.

1. $K$ içinde sıfırdan farklı bir kareler toplamının tümüyle pozitif olduğunu gösterin.
2. $2 + \sqrt 2$'nin tümüyle pozitif olduğunu, $\mathbb{Z}[\sqrt 2]$ içinde bir kareler toplamı olmadığını ve $\mathbb{Q}(\sqrt 2)$ içinde iki karenin toplamı olduğunu gösterin.
3. $K = \mathbb{Q}$ için Siegel teoremini T1, @thm:sqs-four-squares ile ispatlayın.
4. Teoremi $K = \mathbb{Q}(i)$ için okuyun. Orada her elemanın iki karenin toplamı olduğunu gösterin.
:::

::: exercise exr:nfld-compute {level=2 compute=true}
@alg:nfld-bounded için bir program yazın. Derecesi en çok $3$ ve evi en çok $3/2$ olan bütün cebirsel tam sayıları bulun. Her derecede kaç tane vardır ve $1$'den büyük en küçük ev hangisidir?
:::

::: exercise exr:nfld-lean {level=2 lean=true}
`K`'nin tam sayılar halkası `NumberField.RingOfIntegers K`'dir ve `𝓞 K` diye yazılır. $\mathbb{Q}$'nun bir tam sayısının $\mathbb{Z}$'nin bir elemanı olduğunu ispatlayın. Kütüphane, $\mathbb{Z}$'nin tam kapalı olduğunu `IsIntegrallyClosed.isIntegral_iff` olarak bilir.

```lean
import Mathlib.NumberTheory.NumberField.Basic

open NumberField in
example (x : 𝓞 ℚ) : ∃ n : ℤ, (x : ℚ) = n := by
  sorry
```
:::
