---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/01-prime-spectrum/exercises.md
source_hash: "f10e99d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:prsp-primes-zn {level=1}
$\mathbb{Z}/12$'nin ve $\mathbb{Z}/30$'un asal ideallerini bulun. Bunların hangileri maksimaldir? $7$ elemanının iki spektrumun her noktasındaki değerini bulun.
:::

::: exercise exr:prsp-nilradical-examples {level=1}
$\mathbb{Z}/72$'nin nilradikalini bulun ve elemanlarını listeleyin. Sonra bir $k$ cismi için $k[x]/(x^3 - x^2)$'nin asal ideallerini ve nilradikalini bulun.
:::

::: exercise exr:prsp-field-product {level=1}
$k$ bir cisim olsun. $\operatorname{Spec} k$ ve $\operatorname{Spec}(k \times k)$'yi topolojileriyle birlikte bulun. Hangi noktalar kapalıdır?
:::

::: exercise exr:prsp-spec-z-topology {level=1}
1. $\operatorname{Spec}\mathbb{Z}$'nin boş olmayan herhangi iki açık kümesinin kesiştiğini gösterin.
2. Sıfırdan farklı asalların sonsuz bir kümesinin kapanışının $\operatorname{Spec}\mathbb{Z}$ olduğunu gösterin.
3. Sıfırdan farklı asalların kümesine alt küme topolojisini verin. Bu uzay kuazi kompakt mıdır? Farklı herhangi iki noktanın çevresinde ayrık açık kümeler var mıdır?
:::

::: exercise exr:prsp-closed-sets {level=2}
@prop:prsp-closed-sets önermesini ispatlayın.
:::

::: exercise exr:prsp-idempotents {level=2}
@prop:prsp-idempotents önermesini üç adımda ispatlayın.

1. $e$ ve $e'$, $D(e) = D(e')$ olan idempotentler olsun. $e(1 - e')$'nün idempotent olduğunu ve her noktada sıfır olduğunu gösterin. Buradan $e = ee' = e'$ olduğunu çıkarın.
2. $V(I) \cap V(J) = \emptyset$ olmak üzere $\operatorname{Spec} A = V(I) \cup V(J)$ olsun. $I + J = A$ ve $IJ \subseteq \operatorname{nil}(A)$ olduğunu gösterin.
3. $a \in I$ ve $b \in J$ olmak üzere $1 = a + b$ yazın ve $(ab)^n = 0$ olan bir $n$ seçin. $(a^n) + (b^n) = A$ olduğunu gösterin. Çin kalan teoremini kullanarak $V(1 - e) = V(J)$ olan bir $e$ idempotenti bulun.
:::

::: exercise exr:prsp-dual-numbers {level=2}
$\operatorname{Spec} k[x]/(x^2)$ ile $\operatorname{Spec} k$'nin, halkalar izomorf olmadığı hâlde homeomorf olduğunu gösterin. Daha genel olarak, her $A$ halkası için $A \to A/\operatorname{nil}(A)$ bölüm dönüşümünün spektrumlar arasında bir homeomorfizma verdiğini gösterin.
:::

::: exercise exr:prsp-real-line {level=2}
$\operatorname{ev}_z : \mathbb{R}[x] \to \mathbb{C}$, $z \in \mathbb{C}$'deki değerlendirme olsun.

1. $\ker\operatorname{ev}_z$'nin $\mathbb{R}[x]$'in bir maksimal ideali olduğunu gösterin ve bir üretecini bulun.
2. $\operatorname{Spec}\mathbb{R}[x]$'in her kapalı noktasının bir $z$ için $\ker\operatorname{ev}_z$ olduğunu gösterin.
3. Ancak ve ancak $w = z$ ya da $w = \bar{z}$ ise $\ker\operatorname{ev}_z = \ker\operatorname{ev}_w$ olduğunu gösterin. Dolayısıyla kapalı noktalar, gerçek noktalar ve karmaşık eşlenik noktaların ikilileridir.
:::

::: exercise exr:prsp-nil-polynomial {level=2}
$A[x]$'in nilradikalinin $\operatorname{nil}(A)[x]$, yani bütün katsayıları nilpotent olan polinomların kümesi olduğunu gösterin.
:::

::: exercise exr:prsp-basic-open {level=2}
$f, g \in A$ olsun.

1. Ancak ve ancak $f \in \operatorname{rad}(g)$ ise, yani bir $n \ge 1$ ve $a \in A$ için $f^n = ag$ ise $D(f) \subseteq D(g)$ olduğunu gösterin.
2. $D(f)$'nin kuazi kompakt olduğunu gösterin.
:::

::: exercise exr:prsp-correspondence {level=3}
@thm:prsp-correspondence teoreminin 2 ve 3. maddelerini ispatlayın.
:::

::: exercise exr:prsp-dim-zx {level=3}
Bu alıştırma $\mathbb{Z}[x]$'in asallarını türlerine göre listeler ve @prop:prsp-dim-zx önermesinin ispatını bitirir.

1. $P \neq 0$, $P \cap \mathbb{Z} = 0$ olan bir asal olsun. $f \in P$, sıfırdan farklı ve derecesi en küçük olsun. $f$'yi ilkel alabileceğinizi, $f$'nin indirgenemez olduğunu ve derecesinin pozitif olduğunu ve $P = (f)$ olduğunu gösterin. Gauss lemmasını (A4, @thm:pring-gauss-lemma) kullanın.
2. Böyle bir $(f)$'yi kesin olarak içeren her asalın bir asal sayı içerdiğini gösterin. İpucu: $\mathbb{Q}[x]$ içinde bir ortak bölen.
3. $P \cap \mathbb{Z} = (p)$ olsun. $P = (p)$ olduğunu ya da $p$ modülündeki indirgemesi indirgenemez olan monik bir $g$ için $P = (p, g)$ olduğunu gösterin.
4. $\mathbb{Z}[x]$'in her asalının @sec:prsp-opening kısmındaki dört türden birinden olduğunu ve $\dim\mathbb{Z}[x] = 2$ olduğunu çıkarın.
:::

::: exercise exr:prsp-reduced-dim-zero {level=3}
$A$, boyutu $0$ olan bir indirgenmiş halka ve $f \in A$ olsun.

1. $\mathfrak{p}$, $f \in \mathfrak{p}$ olan bir asal olsun. Bir $s \notin \mathfrak{p}$ için $sf = 0$ olduğunu gösterin. İpucu: $0$, $s \notin \mathfrak{p}$ olmak üzere $sf^n$ biçiminde değilse, @thm:prsp-nilradical içindeki gibi, $\mathfrak{p}$'nin içinde bütün bu elemanlardan kaçınan bir asal bulun.
2. $D(f)$'nin kapalı olduğunu çıkarın.
3. Bir $e$ idempotenti için $(f) = (e)$ olduğunu gösterin.
:::

::: exercise exr:prsp-localization-image {level=3}
$p$ bir asal sayı ve $\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$, $p \nmid b$ olan $a/b$ kesirlerinin halkası olsun.

1. $\mathbb{Z}_{(p)}$'nin asal ideallerinin $(0)$ ve $p\mathbb{Z}_{(p)}$ olduğunu gösterin.
2. $\mathbb{Z} \to \mathbb{Z}_{(p)}$ içerme dönüşümünün $\operatorname{Spec}\mathbb{Z}_{(p)}$'yi $\{(0), (p)\}$'nin üzerine götürdüğünü gösterin.
3. $\{(0), (p)\}$'nin $\operatorname{Spec}\mathbb{Z}$ içinde ne açık ne kapalı olduğunu gösterin. Dolayısıyla spektrumlar arasındaki sürekli bir dönüşümün görüntüsü açık ya da kapalı olmak zorunda değildir.
:::

::: exercise exr:prsp-hochster {level=4 source=hochster1969}
$\operatorname{Spec} A$'nın bir spektral uzay olduğunu ispatlayın. Yani onun kuazi kompakt ve $T_0$ olduğunu, kuazi kompakt açık kümelerinin bir taban oluşturduğunu ve sonlu kesişimler altında kapalı olduğunu ve her indirgenemez kapalı kümenin biricik bir jenerik noktası olduğunu gösterin.
:::

::: exercise exr:prsp-krull-transfinite {level=4 source=krull1929}
Bir $A$ halkasının her $I$ has idealinin bir maksimal idealin içinde olduğunu, Krull'un 1929'da yaptığı gibi, Zorn lemması yerine $A$'nın bir iyi sıralaması boyunca sonlu ötesi tümevarımla ispatlayın.
:::

::: exercise exr:prsp-compute-65 {level=2 compute=true}
@alg:prsp-fibre-zx algoritmasını kullanarak $\mathbb{Z}[x]$'in hem $65$'i hem $x^2 + 1$'i içeren asallarını listeleyin. Bunların dört tane olduğunu ve hepsinin maksimal olduğunu kontrol edin.
:::

::: exercise exr:prsp-lean {level=2 lean=true}
Mathlib'de bir `R` değişmeli halkasının nilradikali `nilradical R`'dir ve bir ideal kümesinin `sInf`'i onların kesişimidir. @thm:prsp-nilradical teoremini bu biçimde `nilradical_eq_sInf` ile ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  sorry
```
:::

::: lean exr:prsp-lean
:::
