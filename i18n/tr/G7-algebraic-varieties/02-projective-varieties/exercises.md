---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/02-projective-varieties/exercises.md
source_hash: "51b86bfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pvar-hyperbola-infinity {level=1}
$k$ üzerinde $x^2 - y^2 = 1$ hiperbolünün sonsuzdaki noktalarını bulun. Karakteristik $2$'de bunlardan kaç tane vardır?
:::

::: exercise exr:pvar-parabola-tangent {level=1}
$y = x^2$'nin $\mathbb{P}^2$'deki projektif kapanışını yazın ve kapanışın sonsuzdaki doğruyla bütün ortak noktalarını bulun. $y \ne 0$ parçasında sonsuzdaki doğrunun, eğrinin sonsuzdaki noktasındaki teğeti olduğunu gösterin.
:::

::: exercise exr:pvar-space-f3 {level=1}
$\mathbb{P}^3(\mathbb{F}_3)$'ün kaç noktası vardır? Bunların kaçı verilen bir düzlemdedir ve verilen bir noktadan kaç doğru geçer?
:::

::: exercise exr:pvar-rank-xyz {level=1}
$\mathbb{C}$ üzerinde $xy + yz + zx$'in rankını bulun. Bu form iki doğrusal formun çarpımı mıdır?
:::

::: exercise exr:pvar-homogeneous-ideal {level=2}
$S = k[x_0, \dots, x_n]$'nin bir $J$ idealinin ancak ve ancak formlar tarafından üretiliyorsa homojen olduğunu ispatlayın. Sonra $\operatorname{char} k \ne 2$ olduğunda ve $\operatorname{char} k = 2$ olduğunda $(x + y^2, \, x - y^2)$'nin homojen olup olmadığına karar verin.
:::

::: exercise exr:pvar-ideal-homogeneous {level=2}
1. $K$ sonsuz bir cisim ve $X \subseteq \mathbb{P}^n(K)$ olsun. $X$'in noktalarının bütün koordinat vektörlerinde sıfır olan polinomların $I(X)$ idealinin homojen olduğunu ispatlayın.
2. $K = \mathbb{F}_2$ ve $\mathbb{P}^1(\mathbb{F}_2)$'de $X = \{ [1 : 0] \}$ olsun. $I(X)$'in homojen olmadığını gösterin.
:::

::: exercise exr:pvar-linear {level=2}
@prop:pvar-linear önermesinin 2. maddesini ispatlayın. Doğru, $L$ ve $M$'nin hangi noktalarını içerir?
:::

::: exercise exr:pvar-irreducible-cone {level=2}
$X$ boş olmayan bir projektif varyete olsun. Şunların denk olduğunu ispatlayın: $X$ indirgenemezdir, $C(X)$ afin konisi indirgenemezdir ve $I(X)$ bir asal idealdir.
:::

::: exercise exr:pvar-closure-irreducible {level=2}
1. İndirgenemez bir afin varyetenin projektif kapanışının indirgenemez olduğunu ispatlayın.
2. $X \subseteq \mathbb{A}^n$, indirgenemez bileşenleri $X_1, \dots, X_r$ olan bir afin varyete olsun. $\overline{X}$'in indirgenemez bileşenlerinin $\overline{X_1}, \dots, \overline{X_r}$ olduğunu ve bunların hiçbirinin $H_\infty$'un içinde olmadığını ispatlayın.
:::

::: exercise exr:pvar-cubic-ideal {level=3}
$C$ burulmuş kübik, $Q_1, Q_2, Q_3$ ise @eq:pvar-three-quadrics eşitliğindeki formlar olsun.

1. $(Q_1, Q_2, Q_3)$ modülünde her tek terimlinin bir $x_0^ax_3^b$, $x_0^ax_1x_3^b$ ya da $x_0^ax_2x_3^b$ tek terimlisine eşit olduğunu gösterin.
2. $I(C) = (Q_1, Q_2, Q_3)$ olduğunu ispatlayın.
3. $I(C)$'nin asal olduğunu ispatlayın.
:::

::: exercise exr:pvar-frames {level=3}
1. $p_0, \dots, p_{n + 1}$, $\mathbb{P}^n$'nin genel doğrusal konumda $n + 2$ noktası olsun. Her $p_i$'yi sabit bırakan bir projektif dönüşümün birim dönüşüm olduğunu gösterin. @prop:pvar-frames önermesindeki dönüşümün biricik olduğu sonucuna varın.
2. $\mathbb{P}^2(\mathbb{F}_q)$'nun, hiçbir üçü bir doğru üzerinde olmayan dört noktasının listelerini sayın. $\mathrm{PGL}_3(\mathbb{F}_q)$'nun eleman sayısını bulmak için 1. maddeyi kullanın.
:::

::: exercise exr:pvar-char-two {level=3}
$\operatorname{char} k = 2$ ve $X$, $\mathbb{P}^2$'deki $x^2 + yz = 0$ koniği olsun.

1. $p = [1 : 0 : 0]$'dan geçen her doğrunun $X$'i yalnız bir noktada kestiğini gösterin.
2. $\operatorname{char} k \ne 2$ ise, rankı $3$ olan hiçbir konik için düzlemin bu özelliği taşıyan bir $p$ noktası olmadığını gösterin.
:::

::: exercise exr:pvar-transversals {level=3}
$L_1, L_2, L_3$, $\mathbb{P}^3$'te herhangi ikisi aykırı olan üç doğru olsun. Üçünü de kesen doğruların ikişer ikişer aykırı olduğunu, $L_1$'in her noktasından bunların yalnız birinin geçtiğini ve $\operatorname{char} k \ne 2$ olduğunda birleşimlerinin rankı $4$ olan bir kuadrik olduğunu ispatlayın.
:::

::: exercise exr:pvar-four-points {level=3}
$X$, $\mathbb{P}^2$'nin hiçbir üçü bir doğru üzerinde olmayan dört noktasından oluşan bir küme olsun. $I(X)$'in derecesi $2$ olan iki form tarafından üretildiğini ispatlayın.
:::

::: exercise exr:pvar-pappus {level=4 source=hartshorne1967}
$D$ bir *bölme halkası* olsun: $1 \ne 0$ olan ve sıfırdan farklı her elemanının bir tersi olan, ama $ab = ba$ olduğu varsayılmayan bir halka. $\mathbb{P}^2(D)$ düzleminin noktaları ve doğruları, $D^3$'ün boyutu $1$ ve $2$ olan sol alt uzaylarıdır. *Pappus teoremi* şu önermedir: $A_1, A_2, A_3$ bir $\ell$ doğrusunun, $B_1, B_2, B_3$ ise başka bir $m$ doğrusunun farklı noktalarıysa ve hepsi $\ell \cap m$'den farklıysa
$$ A_1B_2 \cap A_2B_1 , \qquad A_2B_3 \cap A_3B_2 , \qquad A_1B_3 \cap A_3B_1 $$
noktalarının üçü bir doğru üzerindedir. Pappus teoreminin $\mathbb{P}^2(D)$'de ancak ve ancak $D$ değişmeli ise geçerli olduğunu ispatlayın. $\mathbb{P}^2(D)$'nin doğrularının ve noktalarının boyut formülüne uyduğunu ve tersinir matrislerin satır vektörlerine $v \mapsto vM$ ile etki ettiğini kullanabilirsiniz.
:::

::: exercise exr:pvar-rational-normal-curve {level=4 source=harris1992}
$n \ge 2$ olsun. $\mathbb{P}^n$'de bir *rasyonel normal eğri*, $F_0, \dots, F_n$, $s$ ve $t$'nin derecesi $n$ olan formlarının bir tabanı olmak üzere $[s : t] \mapsto [F_0(s, t) : \dots : F_n(s, t)]$ dönüşümünün görüntüsüdür. $n = 2$ ve $n = 3$ için bunlar rankı $3$ olan konikler ($\operatorname{char} k \ne 2$ olduğunda) ve burulmuş kübiklerdir. $\mathbb{P}^n$'nin genel doğrusal konumda $n + 3$ noktasından yalnız bir rasyonel normal eğri geçtiğini ispatlayın.
:::

::: exercise exr:pvar-conics-f5 {level=2 compute=true}
$\mathbb{F}_5$ üzerindeki bütün konikleri, yani $\mathbb{P}^5(\mathbb{F}_5)$'in bütün noktalarını dolaşan ve onları ranka ve nokta sayısına göre sınıflandıran bir program yazın. Sonra rankı $1$ ve rankı $2$ olan koniklerin sayılarını elle türetin ve karşılaştırın.
:::

::: exercise exr:pvar-homogenize-product {level=2 lean=true}
1. @lem:pvar-homogenization lemmasının 3. maddesini ispatlayın: $k[x_1, \dots, x_n]$'de sıfırdan farklı $f$ ve $g$ için $(fg)^{\mathrm{h}} = f^{\mathrm{h}}g^{\mathrm{h}}$'dir.
2. Tek bir değişken için Mathlib'deki `Polynomial.homogenize`, bir polinom ve bir derece alır ve iki değişkenli bir form verir. Kuralı, sıfır polinomu için de, Lean'de ispatlayın.

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  sorry
```
:::

## Konuşalım

- İki paralel doğrunun projektif düzlemde nasıl kesiştiğini bir arkadaşınıza açıklayın.
- Tartışın: bir elips, bir parabol ve bir hiperbol, $\mathbb{P}^2$'de, koordinatlar farkıyla, tek ve aynı koniktir. Ne kaybedilir ve ne kazanılır?
- Ana fikri öğretin: homojen denklemlere neden ihtiyacımız var?
- Proje: $\mathbb{P}^2$'nin üç afin haritasında tek bir kübik eğri çizin ve başka bir okurun birbirine ait noktaları bulmasını isteyin.
