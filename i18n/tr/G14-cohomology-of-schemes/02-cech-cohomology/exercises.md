---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/exercises.md
source_hash: "e79715e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cech-one-set {level=1}
$\mathfrak{U}$ tek bir $U_1 = X$ kümesinden oluşsun ve $\mathcal{G}$ bir ön demet olsun. Sıralı kompleksi ve geniş kompleksi, diferansiyelleriyle birlikte yazın. İkisinin de kohomolojisini hesaplayın.
:::

::: exercise exr:cech-degree-zero {level=1}

1. $\mathcal{F}$ bir demet olsun. Her açık örtü için $\check{H}^0(\mathfrak{U}, \mathcal{F}) = \Gamma(X, \mathcal{F})$ olduğunu gösterin.
2. $X$, iki noktalı ve ayrık topolojili olsun. İki noktadan oluşan açık örtü ve $U \neq \varnothing$ için $\mathcal{G}(U) = \mathbb{Z}$ olan, kısıtlamaları birim dönüşümler olan iki ön demet için $\check{H}^0$'ı hesaplayın: birinde $\mathcal{G}(\varnothing) = 0$, ötekinde $\mathcal{G}(\varnothing) = \mathbb{Z}$'dir.
:::

::: exercise exr:cech-minus-four {level=1}
$H^1(\mathbb{P}^1_k, \mathcal{O}(-4))$'ün tek terimlilerden oluşan tabanını verin. $\frac{(x+y)^2}{x^3y^3}$'ün sınıfını bu tabanda yazın. $H^1(\mathbb{P}^1_k, \mathcal{O}(-4))$'ten $H^1(\mathbb{P}^1_k, \mathcal{O}(-3))$'e $x + y$ ile çarpmanın matrisini ve çekirdeğini bulun.
:::

::: exercise exr:cech-punctured-module {level=1}
$X = \mathbb{A}^2_k \setminus \{0\}$ ve $N = H^1(X, \mathcal{O}_X)$ olsun; bu, $k[x, y]$ üzerinde bir modüldür. $x$ ve $y$'nin taban üzerindeki etkisini betimleyin. $N$'nin her elemanını $(x, y)$ idealinin bir kuvvetinin sıfırladığını ve $N$'nin sonlu üretilmiş olmadığını gösterin. Hem $x$'in hem $y$'nin sıfırladığı elemanların $\frac{1}{xy}$'nin katları olduğunu gösterin.
:::

::: exercise exr:cech-two-sets {level=1}
$k$ üzerindeki şu şemaların hangilerini iki afin açık küme örtebilir: $\mathbb{P}^1$, $\mathbb{A}^2 \setminus \{0\}$, $\mathbb{A}^3 \setminus \{0\}$, $y^2z = x^3 + xz^2$ kübik eğrisi, $\mathbb{P}^1 \times \mathbb{P}^1$?
:::

::: exercise exr:cech-three-sets {level=2}
$\mathbb{P}^1_k$'yi $V_1 = D(x)$, $V_2 = D(y)$ ve $V_3 = D(x + y)$ ile örtün. @thm:cech-compare ile, bu açık örtünün ve $V_1, V_2$'den oluşan açık örtünün her $\mathcal{O}(m)$ için aynı $\check{H}^p$ gruplarını, $3$ indisini atan dönüşümle, verdiğini gösterin. @prop:cech-refinement neden yetmez? $\mathcal{O}(-2)$ için $c_{12} = \frac{1}{xy}$ olan bir $(c_{12}, c_{13}, c_{23})$ koçevrimi bulun.
:::

::: exercise exr:cech-own-cover {level=2}
$X = \mathbb{A}^2_k \setminus \{0\}$ ve $\mathfrak{V}$, $X$'in yalnızca $X$ kümesinden oluşan açık örtüsü olsun. $\check{H}^1(\mathfrak{V}, \mathcal{O}_X)$'i hesaplayın ve $H^1(X, \mathcal{O}_X)$ ile karşılaştırın. @thm:cech-compare teoreminin hangi hipotezi sağlanmaz? Şimdi $X$ ve $D(x)$'ten oluşan $\mathfrak{W}$ açık örtüsünü alın. $\check{H}^1(\mathfrak{W}, \mathcal{O}_X)$'i de hesaplayın.
:::

::: exercise exr:cech-punctured-space {level=2}
$n \geq 2$, $X = \mathbb{A}^n_k \setminus \{0\}$ ve $S = k[x_1, \dots, x_n]$ olsun. $H^0(X, \mathcal{O}_X) = S$ olduğunu, $i \neq 0, n - 1$ için $H^i(X, \mathcal{O}_X) = 0$ olduğunu ve $H^{n-1}(X, \mathcal{O}_X)$'in tabanının, bütün $a_i \geq 1$ olan $x_1^{-a_1} \cdots x_n^{-a_n}$'ler olduğunu gösterin. $X$'i örtmek için kaç afin açık küme gerekir?
:::

::: exercise exr:cech-complements {level=2}

1. $F \in k[x, y, z]$, derecesi $d \geq 1$ olan bir homojen polinom olsun. $\mathbb{P}^2_k \setminus V_+(F)$'nin afin olduğunu gösterin. Derecesi $d$ olan $m$ tek terimlileri için $m/F$ fonksiyonlarını kullanın.
2. $\mathbb{P}^2_k \setminus \{[1 : 0 : 0]\}$'ın afin olmadığını gösterin. $\frac{x^2}{yz}$'nin sınıfına bakın.
:::

::: exercise exr:cech-closed {level=2}
$X$ bir afin şema olsun. İki madde için de @thm:cech-serre-criterion teoremini kullanın.

1. $X$'in bir $Z$ kapalı alt şemasının afin olduğunu yeniden gösterin.
2. $f : Z \to X$ bir morfizma olsun ve $X$'in, bütün $f^{-1}(V_j)$'ler afin olan $V_j$ afin açık kümelerinden oluşan bir açık örtüsü olsun. $Z$'nin afin olduğunu yeniden gösterin (@thm:mph-affine-local).
:::

::: exercise exr:cech-quadric-cup {level=2}
$Q = \mathbb{P}^1_k \times \mathbb{P}^1_k$ olsun. $H^1(Q, \mathcal{O}(-2, 0)) \times H^1(Q, \mathcal{O}(0, -2)) \to H^2(Q, \mathcal{O}(-2, -2))$ kup çarpımının, boyutu $1$ olan uzayların sıfırdan farklı bir dönüşümü olduğunu gösterin. Dört $U_i \times U_j$ kümesinden oluşan açık örtü üzerinde çarpım için bir kozincir verin. $\alpha \in H^1(Q, \mathcal{O}(-2, 0))$ için $\alpha \cup \alpha$ nedir?
:::

::: exercise exr:cech-projection-fails {level=2}
$j : \mathbb{A}^2_k \setminus \{0\} \to \mathbb{A}^2_k$ içerme ve $\mathcal{E}$, orijindeki $\kappa(0)$ gökdelen demeti olsun. $\mathcal{F} = \mathcal{O}$ ve $i = 0, 1$ için @eq:cech-projection dönüşümünün iki yanını hesaplayın. $\pi^i$ hangi $i$'ler için bir izomorfizmadır?
:::

::: exercise exr:cech-curves {level=2 compute=true}
@ex:cech-double-cover örneğinde $q$'nun derecesi, $3 \leq n \leq 8$ olmak üzere $n$ ve $g$, $n \leq 2g + 2$ olan en küçük tam sayı olsun. $f^\ast\mathcal{O}(m)$'nin $h^0$ ve $h^1$'ini, sonlu sayıda $t^e$ ve $wt^e$ tek terimlisi üzerindeki bir matrisin rankından hesaplayan bir program yazın. Sonlu sayıda tek terimli neden yeter ve $q$ polinomu nerede devreye girer? $m = 0$ ve bütün $n$'ler için, ayrıca $-3 \leq m \leq 5$ ve $n = 5$ için sayıları verin.
:::

::: exercise exr:cech-chevalley {level=3}
$f : X \to Y$ sonlu ve örten bir morfizma, $X$ afin ve $Y$ Noether olsun. $Y$'nin afin olduğunu gösterin.

1. Noether tümevarımıyla, $Y$'nin, dayandığı küme daha küçük olan her kapalı alt şemasının afin olduğunu varsayabiliriz. @cor:cech-reduced ile indirgenmiş $Y$ durumuna, sonra bir bileşenin $\mathcal{I}_1$ idealiyle indirgenemez $Y$ durumuna indirgeyin.
2. $Y$ bir tamlık şeması olsun. $X$'in bir tamlık şeması olduğu duruma indirgeyin. $r \geq 1$ olmak üzere, jenerik noktada bir izomorfizma olan birebir bir $u : \mathcal{O}_Y^r \to f_\ast\mathcal{O}_X$ morfizması bulun.
3. $\mathcal{F}$, $Y$ üzerinde koherent olsun. $i > 0$ için $H^i(Y, \mathcal{H}om(f_\ast\mathcal{O}_X, \mathcal{F})) = 0$ olduğunu gösterin. Bu demeti $\mathcal{F}^r$ ile karşılaştırın ve $H^1(Y, \mathcal{F}) = 0$ sonucunu çıkarın.
:::

::: exercise exr:cech-codimension-two {level=3}
$A$ bir normal Noether bölgesi ve $Z \subseteq \operatorname{Spec} A$, $Z$'deki her asal idealin yüksekliği en az $2$ olan, boş olmayan bir kapalı küme olsun. $U = \operatorname{Spec} A \setminus Z$ olsun. $\Gamma(U, \mathcal{O}_U) = A$ olduğunu ve $U$'nun afin olmadığını gösterin. $A = k[x, y, z]/(xy - z^2)$ ve orijin olan $Z$ için $H^1(U, \mathcal{O}_U)$'da $0$ olmayan bir sınıf verin.
:::

::: exercise exr:cech-affine-factor {level=3}
$X$, $k$ üzerinde ayrılmış ve kuazi kompakt bir şema, $B$ bir $k$-cebiri ve $p : X \times_k \operatorname{Spec} B \to X$ izdüşüm olsun.

1. Kuazi koherent $\mathcal{F}$ için $H^i(X \times_k \operatorname{Spec} B, \mathcal{F}) \cong H^i(X, p_\ast\mathcal{F})$ olduğunu gösterin. $\mathcal{F} = \mathcal{G} \boxtimes \widetilde{N}$ için bu nedir?
2. $X = \mathbb{P}^1_k$, $B = k[s]$ ve $D$, $\mathbb{P}^1_k \times \mathbb{A}^1_k$'nin $x^2 = sy^2$ kapalı alt şeması olsun. $\Gamma(D, \mathcal{O}_D)$'yi $D$'nin dizisinden $k[s]$-modülü olarak hesaplayın ve $D$'nin doğrudan bir betimlemesiyle karşılaştırın.
:::

::: exercise exr:cech-two-planes {level=4}
Koordinatları $x, y, z, w$ olan $\mathbb{A}^4_k$'de $P_1 = \{x = y = 0\}$, $P_2 = \{z = w = 0\}$ ve $U = \mathbb{A}^4_k \setminus (P_1 \cup P_2)$ olsun.

1. $U_i = \mathbb{A}^4_k \setminus P_i$ olsun. $U_1 \cap U_2$ ve $U_1 \cup U_2$'yi bulun ve $i \geq 2$ için $H^i(U_1, \mathcal{O}) = H^i(U_2, \mathcal{O}) = 0$ olduğunu gösterin.
2. $H^2(U, \mathcal{O}) \cong H^3(\mathbb{A}^4_k \setminus \{0\}, \mathcal{O}) \neq 0$ olduğunu gösterin.
3. $P_1 \cup P_2$'nin, iki fonksiyonun ortak sıfırlarının kümesi olmadığı sonucunu çıkarın. Ortak sıfırlarının kümesi bu olan üç fonksiyon bulun.
:::

::: exercise exr:cech-lean {level=2 lean=true}
$f$ ve $g$, $A$ idealini üretsin ve $F$, $G$ ve $FG$, $A$'nın $f$, $g$ ve $fg$'deki yerelleştirmeleri olsun. $0 \to A \to F \times G \to FG$'nin tam olduğunu Lean 4'te ispatlayın.

```lean
import Mathlib.RingTheory.Localization.Away.Basic
import Mathlib.RingTheory.Coprime.Lemmas
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

variable {A F G FG : Type*} [CommRing A] [CommRing F] [CommRing G] [CommRing FG]
  [Algebra A F] [Algebra A G] [Algebra A FG] [Algebra F FG] [Algebra G FG]
  [IsScalarTower A F FG] [IsScalarTower A G FG]
  (f g : A) [IsLocalization.Away f F] [IsLocalization.Away g G]

include f g in
theorem standard_injective (h : IsCoprime f g) (a : A)
    (hf : algebraMap A F a = 0) (hg : algebraMap A G a = 0) : a = 0 := by sorry

theorem standard_exact [IsLocalization.Away (f * g) FG] (h : IsCoprime f g)
    (x : F) (y : G) (hxy : algebraMap F FG x = algebraMap G FG y) :
    ∃ a : A, algebraMap A F a = x ∧ algebraMap A G a = y := by sorry
```
:::

## Konuşalım

1. Bu bölümün hangi olguları her uzay üzerindeki her demet için geçerlidir, hangileri kuazi koherent demetler, hangileri ayrılmış bir şema gerektirir?
2. “Kohomolojiyi hesaplamak için bir açık örtü seçin ve lineer cebir yapın.” Açık örtü için ne doğru olmalıdır ve matrisler neden $\mathbb{P}^1$ için sonlu, orijini çıkarılmış düzlem için sonsuzdur?
3. $X$'i örtmek için gereken afin küme sayısı, kohomolojisi için bir sınır verir. $\mathbb{P}^n$, $\mathbb{A}^n \setminus \{0\}$ ve bir düzlem eğrisi bu sayı hakkında ne söyler?

Proje: @exr:cech-curves alıştırmasının programını @ex:cech-plane-curve örneğindeki gibi $F = 0$ düzlem eğrilerine genişletin. $5$'e kadar olan dereceler için $\mathcal{O}_C(m)$'nin $h^0$ ve $h^1$'ini hesaplayın, farklı $m$'ler için $h^0 - h^1$'i karşılaştırın ve bir formül tahmin edin.
