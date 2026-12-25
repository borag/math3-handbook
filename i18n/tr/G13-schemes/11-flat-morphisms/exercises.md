---
title: "Alıştırmalar"
source: content/G13-schemes/11-flat-morphisms/exercises.md
source_hash: "d00cdc6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:flm-integers {level=1}
$\mathbb{Z}[x]/(2x)$, $\mathbb{Z}[x]/(2x - 1)$ ve $\mathbb{Z}[x]/(x^2 - 2)$ halkalarından hangileri $\mathbb{Z}$ üzerinde düzdür? Hangileri sadık düzdür?
:::

::: exercise exr:flm-two-points {level=1}
$k$ üzerindeki afin doğrunun $0$ ve $t$ noktalarının ve $k = \mathbb{Q}$ için $n$ tane $0, t, 2t, \dots, (n - 1)t$ noktasının $t \to 0$ için düz limitini bulun.
:::

::: exercise exr:flm-fibre-dimensions {level=1}
Cebirsel kapalı bir cisim üzerinde, $\mathbb{A}^2$'den $\mathbb{A}^2$'ye giden $(x, y) \mapsto (x, xy)$ ve $(x, y) \mapsto (x^2, xy)$ morfizmaları için, $\mathbb{A}^2$'nin kapalı noktaları üzerindeki liflerin boyutlarını hesaplayın. Bu morfizmalar düz müdür?
:::

::: exercise exr:flm-nodal-polynomial {level=1}
$F \in k[w, x, y]$, $F(1, 0, 0) = 0$ olan, $d \ge 1$ dereceli bir form ve $I = (z^2, xz, yz, F) \subseteq k[w, x, y, z]$ olsun. $I$'nın Hilbert polinomunu düz bir aile olmadan hesaplayın: önce $z$'nin katlarını sayın. @eq:flm-cubic-limit ile karşılaştırın.
:::

::: exercise exr:flm-closed-open {level=2}
1. $i : Z \to X$, düz ve sonlu sunumlu olan bir kapalı daldırma olsun. $i(Z)$'nin $X$'te açık olduğunu gösterin. Bir afin parçanın ideali için $I$ ile $I^2$'yi karşılaştırın.
2. @exr:flt-not-projective alıştırmasının $\prod_{n \ge 1}\mathbb{F}_2$ halkasıyla, düz bir kapalı daldırmanın açık olmak zorunda olmadığını gösterin.
:::

::: exercise exr:flm-node {level=2}
$k$ herhangi bir cisim ve $A = k[x, y]/(y^2 - x^2(x + 1))$ olsun. $x \mapsto s^2 - 1$, $y \mapsto s^3 - s$'nin birebir ve sonlu bir $A \to k[s]$ homomorfizması tanımladığını ve bunun düz olmadığını gösterin.
:::

::: exercise exr:flm-three-points {level=2}
Afin düzlemde $t \to 0$ için düz limitleri bulun.

1. $(0, 0)$, $(t, 0)$, $(0, t)$ üç noktası.
2. $\operatorname{char} k \neq 2$ için $(0, 0)$, $(t, t^2)$, $(-t, t^2)$ üç noktası.

İki limit şema olarak izomorf mudur?
:::

::: exercise exr:flm-generic-fibre {level=2}
$f : X \to S$, $X \neq \varnothing$ ve $S$ indirgenemez olmak üzere, sonlu tipli düz bir morfizma olsun. $f(X)$'in $S$'nin jenerik noktasını içerdiğini gösterin. “Sonlu tipli” gerekli midir? “Düz” varsayımının gerekli olduğunu gösteren bir örnek verin.
:::

::: exercise exr:flm-squares {level=2}
Herhangi bir $k$ cismi üzerinde $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$, $(x, y) \mapsto (x^2, y^2)$ olsun.

1. $f$'nin düz ve $k[x, y]$'nin $k[x^2, y^2]$ üzerinde rankı $4$ olan serbest modül olduğunu gösterin.
2. Orijin üzerindeki lifi betimleyin. $f$ nerede pürüzsüzdür? $\operatorname{char} k = 2$ durumunu ayırın.
:::

::: exercise exr:flm-degree {level=3}
$f : X \to S$ sonlu ve düz, $S$ ise bağlantılı ve yerel Noether olsun.

1. $f_\ast\mathcal{O}_X$'in yerel serbest olduğunu ve $\deg f = \dim_{\kappa(s)}\Gamma(X_s, \mathcal{O}_{X_s})$'nin $s$'ye bağlı olmadığını gösterin.
2. $X \neq \varnothing$ ise $f$'nin örten olduğunu ve $\deg f = 1$ ise $f$'nin bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:flm-sequence {level=3}
$A$, $B$, $M$ ve $\mathfrak{m}$, @lem:flm-slicing içindeki gibi ve $b_1, \dots, b_r \in \mathfrak{n}$ olsun. $0 \le i < r$ için $b_{i + 1}$, $M'/(b_1, \dots, b_i)M'$ üzerinde birebir ise dizi bir $M'$ modülü üzerinde *düzenlidir*.

1. Dizi $M/\mathfrak{m}M$ üzerinde düzenli olsun. $M$ üzerinde düzenli olduğunu ve $M/(b_1, \dots, b_r)M$'nin $A$ üzerinde düz olduğunu gösterin.
2. Tersine, dizi $M$ üzerinde düzenli olsun ve bütün $i$'ler için $M/(b_1, \dots, b_i)M$, $A$ üzerinde düz olsun. Dizinin $M/\mathfrak{m}M$ üzerinde düzenli olduğunu gösterin.
:::

::: exercise exr:flm-quotient {level=3}
$\operatorname{char} k \neq 2$ olsun ve $R$, $F(-x, -y) = F(x, y)$ olan bütün $F \in k[x, y]$'lerin halkası olsun.

1. $R = k[x^2, xy, y^2]$ olduğunu ve $\operatorname{Spec} k[x, y] \to \operatorname{Spec} R$'nin sonlu olduğunu ve düz olmadığını gösterin.
2. Tek bir noktanın dışında düz olduğunu gösterin.
:::

::: exercise exr:flm-isomorphism {level=3}
1. $A \to B$ sadık düz ve $q : \operatorname{Spec} B \to \operatorname{Spec} A$ olsun. $Z \subseteq \operatorname{Spec} A$, $q^{-1}(Z) = V(J)$ kapalı olacak biçimde bir küme olsun. $Z$'nin kapalı olduğunu gösterin. $I = J \cap A$ üzerinde minimal olan asalları ve aşağı inmeyi kullanın.
2. $K/k$ herhangi bir cisim genişlemesi ve $f : X \to Y$, $k$ üzerindeki şemaların, $f_K : X_K \to Y_K$ bir izomorfizma olacak biçimde bir morfizması olsun. $f$'nin bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:flm-finite {level=3}
$A \to A'$ sadık düz olsun.

1. $B$, $B \otimes_A A'$ sonlu bir $A'$-cebiri olacak biçimde bir $A$-cebiri olsun. $B$'nin sonlu bir $A$-cebiri olduğunu gösterin. Demek ki “sonlu” özelliği afin şemaların morfizmaları için iner.
2. “Serbest” özelliğinin inmediğini gösterin: bir $A \to A'$ ve serbest olmayan, ama $M \otimes_A A'$ serbest olan sonlu üreteçli bir $M$ $A$-modülü bulun.
:::

::: exercise exr:flm-real-forms {level=3}
$Y$, $\mathbb{P}^1_{\mathbb{R}}$'nin $\mathbb{C}$ üzerinde bir formu olsun. Bir $Y_{\mathbb{C}} \cong \mathbb{P}^1_{\mathbb{C}}$ izomorfizmasını sabit tutun.

1. $Y_{\mathbb{C}}$'nin eşlenik almasının, $\mathbb{P}^1_{\mathbb{C}}$ üzerinde, $M \in \operatorname{GL}_2(\mathbb{C})$ ve $M\overline{M} = \lambda \cdot 1$ olmak üzere $v \mapsto M\bar{v}$ olduğunu ve $\lambda$'nın gerçek olduğunu gösterin. $\lambda = \pm 1$ alabileceğimizi gösterin.
2. $\lambda = 1$ için $Y \cong \mathbb{P}^1_{\mathbb{R}}$ olduğunu gösterin.
3. $\lambda = -1$ için $Y$'nin, @ex:flm-conic örneğinin $Q$ koniğine izomorf olduğunu gösterin. Demek ki yalnız iki form vardır.
:::

::: exercise exr:flm-miracle {level=4 source=matsumura1986}
Bir $B$ yerel Noether halkasının bir parametre sistemi $B$ üzerinde bir düzenli dizi ise $B$'ye *Cohen-Macaulay* denir. O zaman her parametre sisteminin bir düzenli dizi olduğunu kullanabilirsiniz. $(A, \mathfrak{m}) \to (B, \mathfrak{n})$, $A$ düzenli, $B$ Cohen-Macaulay ve $\dim B = \dim A + \dim B/\mathfrak{m}B$ olmak üzere, yerel Noether halkalarının bir yerel homomorfizması olsun.

1. $\mathfrak{m}$'nin minimal bir $x_1, \dots, x_d$ üreteç sisteminin, $B$'nin bir parametre sisteminin bir parçasına gittiğini gösterin.
2. $B$'nin $A$ üzerinde düz olduğunu gösterin. $d$ üzerine tümevarım ve @exr:flt-local-criterion alıştırmasını kullanın.
3. $X$ ve $S$, bir $k$ cismi üzerinde sonlu tipli, indirgenemez pürüzsüz şemalar ve $f : X \to S$, boş olmayan bütün liflerinin boyutu $\dim X - \dim S$ olan bir morfizma olsun. $f$'nin düz olduğunu gösterin.
:::

::: exercise exr:flm-random {level=2 compute=true}
1. $w, x, y, z$'de, katsayıları $\mathbb{Q}[t]$'de derecesi $1$ olan rastgele polinomlar olan iki doğrusal form alın. $t = 0$'daki düz limiti ve Hilbert fonksiyonunu hesaplayın. Hangi Hilbert polinomları ortaya çıkar? Aynısını, bir doğrusal ve bir kuadratik formla verilen bir konik için yapın.
2. $t = 0$ için bağımlı hâle gelecek formlar seçin. O zaman denklemlerde $t = 0$ koymak yanlış bir yanıt verir. Program ne verir?
:::

::: exercise exr:flm-lean {level=2 lean=true}
Düz bir modülün bir taban değişiminden sonra düz kaldığını Lean'de ispatlayın ve bunu iki $A \to B \to C$ adımı için kullanın.

```lean
import Mathlib

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  sorry
```
:::

::: lean exr:flm-lean
:::

## Konuşalım

1. “Düz bir aile, sürprizi olmayan bir ailedir.” Düzlük hangi sürprizleri yasaklar ve hangilerine izin verir? $xy = t$, $tx = 1$ ve patlatmayı kullanın.
2. Burulmuş kübiklerin limitinin, bir yönü hatırlayan bir noktası vardır. Denklemlerin limitinin neden noktaların limitinden daha fazlasını gördüğünü bir arkadaşınıza açıklayın.
3. Bir demet parçalardan yapıştırılır ve karmaşık bir vektör uzayında, yarı doğrusal bir dönüşümle, gerçek bir vektör uzayı bulunur. Bunlar hangi anlamda aynıdır?

Proje: $\mathbb{P}^3$'te hareket eden ve $t = 0$'da kesişen iki eğri, örneğin bir doğru ve bir konik seçin. Birkaç kesişme biçimi için düz limiti programla bulun. Gömülü noktalar nerededir? Limitin Hilbert polinomunu indirgenmiş eğrininkiyle karşılaştırın ve farkı, eğrilerin kesiştiği noktaların sayısıyla açıklayın.
