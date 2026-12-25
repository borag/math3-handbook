---
title: "Alıştırmalar"
source: content/G13-schemes/02-spectrum-of-a-ring/exercises.md
source_hash: "11a11f78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:aff-eighty-four {level=1}
1. $84$'ün $\operatorname{Spec}\mathbb{Z}$ üzerindeki sıfırlarını mertebeleriyle ve $5$, $11$, $13$'teki ve $(0)$ noktasındaki değerlerini bulun.
2. Mertebelere bakılmaksızın sıfırları $84$'ünkilerle aynı olan ve $5$'teki değeri $1$ olan en küçük $n > 0$ sayısını bulun.
:::

::: exercise exr:aff-real-points {level=1}
1. $f = x^4 - 1$'in $\operatorname{Spec}\mathbb{R}[x]$ üzerindeki ve $\operatorname{Spec}\mathbb{C}[x]$ üzerindeki sıfırlarını kalan sınıfı cisimleriyle bulun.
2. $x^3$'ün $\operatorname{Spec}\mathbb{R}[x]$'in $(x^2 + x + 1)$ noktasındaki değerini bulun.
3. $f \in \mathbb{R}[x]$ ve $f \ne 0$ olsun. $x$ kapalı noktaları üzerinden $\operatorname{ord}_x(f) \, [\kappa(x) : \mathbb{R}]$ toplamının $\deg f$ olduğunu gösterin. Burada $\operatorname{ord}_x(f)$, $\mathfrak{p}_x$'i üreten monik polinomun $f$'deki üssüdür.
:::

::: exercise exr:aff-z12-open-sets {level=1}
$\operatorname{Spec}\mathbb{Z}/12$'nin her $U$ açık kümesi için $D(f) = U$ olan bütün $f \in \mathbb{Z}/12$'leri bulun. Sonra her $U$ üzerindeki fonksiyonların halkasını bulun. Hangi $f$'ler idempotenttir?
:::

::: exercise exr:aff-value-fraction {level=1}
$s = (x^2 + 1)/x$, $\operatorname{Spec}\mathbb{Q}[x]$'in $D(x)$ açık kümesi üzerinde olsun.

1. $s$'nin $(x - 2)$'deki ve $(x^2 - 2)$'deki değerlerini bulun.
2. $s$'nin değeri hangi noktalarda $0$'dır? Hangi noktalarda $2$'dir?
:::

::: exercise exr:aff-empty-basic {level=2}
$A$ bir halka ve $s, f \in A$ olsun.

1. $D(f)$'nin, ancak ve ancak $f$ nilpotent ise boş olduğunu gösterin. Daha fazlasını gösterin: $s$'nin $D(f)$'nin bütün noktalarındaki değeri, ancak ve ancak $fs$ nilpotent ise $0$'dır.
2. $s$'nin $D(f)$ üzerinde bir fonksiyon olarak, ancak ve ancak bir $n \ge 0$ için $f^ns = 0$ ise $0$ olduğunu gösterin.
3. $k[x, y]/(x^2, xy^3)$'te $s = x$ ve $f = y$ için $n$'yi bulun. Üzerinde $x$'in $0$ olduğu açık kümeyi betimleyin.
:::

::: exercise exr:aff-product {level=2}
$A$ ve $B$ halkalar olsun.

1. $\operatorname{Spec}(A \times B)$'nin, $\operatorname{Spec} A$'ya ve $\operatorname{Spec} B$'ye izomorf iki açık alt uzayın ayrık birleşimi olduğunu gösterin. Bunu halkaların sonlu çarpımlarına genişletin.
2. Sıfırdan farklı $A_i$ halkalarının sonsuz bir çarpımının spektrumunun, $\operatorname{Spec} A_i$ açık kümelerinin birleşiminin dışında noktaları olduğunu gösterin.
:::

::: exercise exr:aff-injective {level=2}
$f : \operatorname{Spec} B \to \operatorname{Spec} A$, $\varphi : A \to B$'nin morfizması olsun.

1. $\varphi$'nin, ancak ve ancak $f^\flat : \mathcal{O}_{\operatorname{Spec} A} \to f_\ast\mathcal{O}_{\operatorname{Spec} B}$ birebir ise birebir olduğunu gösterin.
2. O zaman $f$'nin görüntüsünün yoğun olduğunu gösterin. $f$'nin görüntüsü yoğun olduğunda $\varphi$ her zaman birebir midir?
:::

::: exercise exr:aff-contact {level=2}
$k$ bir cisim olsun.

1. $y = x^2$ ve $y = x^3$'ün şema anlamında kesişiminin halkasını bulun. Orijindeki yerel halkasının uzunluğunun $2$ olduğunu gösterin.
2. $F, G \in k[x]$ farklı ve $F(0) = G(0)$ olsun. $y = F(x)$ ve $y = G(x)$'in kesişiminin $(0, F(0))$'daki yerel halkasının uzunluğunu bulun.
:::

::: exercise exr:aff-reducible-curve {level=2}
$B = \mathbb{Z}[x]/(4x - 2)$ olsun. $\operatorname{Spec} B$'nin bütün noktalarını bulun. $B \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2]$ olduğunu gösterin ve $B$'nin bu çarpıma ait idempotentini bulun.
:::

::: exercise exr:aff-infinite-cover {level=3}
1. $(f_i)_{i \in I}$, $A$'da birim ideali üreten herhangi bir aile ve $M$ bir $A$-modülü olsun. @thm:aff-exact teoreminden $0 \to M \to \prod_i M_{f_i} \to \prod_{i, j} M_{f_if_j}$'nin tam olduğu sonucunu çıkarın.
2. $A = k[x]$ olsun ve yalnız $f_1 = x$ elemanından oluşan aileyi alın. Birinci dönüşümün birebir olmadığı bir modül ve dizinin ortada tam olmadığı bir modül bulun.
:::

::: exercise exr:aff-punctured-ring {level=3}
$A$ herhangi bir halka, $X = \operatorname{Spec} A[x, y]$ ve $U = D(x) \cup D(y)$ olsun.

1. $A[x, y] \to \Gamma(U, \mathcal{O}_X)$ kısıtlamasının bir izomorfizma olduğunu gösterin.
2. Hangi $A$ halkaları için $U$ bir afin şemadır?
:::

::: exercise exr:aff-quasi-compact {level=3}
$U$, $\operatorname{Spec} A$'nın açık bir alt kümesi olsun.

1. $U$'nun, ancak ve ancak sonlu sayıda temel açık kümenin bir birleşimi ise ve ancak ve ancak tümleyeni sonlu üreteçli bir $J$ ideali için $V(J)$ ise kuazi kompakt olduğunu gösterin.
2. $A$, $\mathbb{F}_2$'deki bütün $(a_1, a_2, \dots)$ dizilerinin halkası, $I$ ise sonlu sayıda bileşeni $1$ olan dizilerin ideali olsun. $U = \operatorname{Spec} A \setminus V(I)$'nın sonsuz bir ayrık uzay olduğunu ve kuazi kompakt olmadığını gösterin.
3. $A \to \Gamma(U, \mathcal{O})$ kısıtlamasının yine de bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:aff-ultrafilters {level=3}
Bir $S$ kümesi üzerinde bir *ultrafiltre*, $S$'nin alt kümelerinin üç özelliği taşıyan bir $F$ kümesidir. $P, Q \in F$ ise $P \cap Q \in F$'dir. $P \in F$ ve $P \subseteq Q \subseteq S$ ise $Q \in F$'dir. Her $P \subseteq S$ için $P$ ile $S \setminus P$'den yalnız biri $F$'dedir. $A$, bütün $\mathbb{N} \to \mathbb{F}_2$ fonksiyonlarının halkası, $1_P \in A$ ise $P$ üzerinde $1$, $P$ dışında $0$ olan fonksiyon olsun.

1. $\mathfrak{p} \mapsto \{ P : 1_P \notin \mathfrak{p} \}$'nin, $\operatorname{Spec} A$'dan $\mathbb{N}$ üzerindeki ultrafiltrelerin kümesine bir birebir eşleme olduğunu gösterin.
2. Hangi ultrafiltreler $D(1_P)$'dedir? Hangileri $n \in \mathbb{N}$ sayılarına aittir? Başkalarının da olduğunu gösterin.
:::

::: exercise exr:aff-unit-counit {level=3}
@thm:aff-adjunction gereğince, yerel halkalı uzaylardan halkalar kategorisinin karşıtına giden $\Gamma$ funktörünün sağ eşleniği $\operatorname{Spec}$'tir (@def:adj-adjunction).

1. $u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ birimini noktalar üzerinde ve kobirimi betimleyin. İki üçgen özdeşliğini kontrol edin.
2. $X$, $\operatorname{Spec}\mathbb{F}_2$'nin, her $n \in \mathbb{N}$ için bir tane olmak üzere, sonsuz sayıda kopyasının ayrık birleşimi olduğunda $u_X$'i bulun. $u_X$ açık bir dönüşüm müdür?
:::

::: exercise exr:aff-hausdorff {level=3}
1. $\operatorname{Spec} A$'nın, ancak ve ancak $A$'nın her asal ideali maksimal ise bir Hausdorff uzayı olduğunu gösterin. @exr:prsp-reduced-dim-zero alıştırmasını kullanabilirsiniz.
2. $A$, spektrumu Hausdorff olan indirgenmiş bir halka olsun. Yapı demetinin her sapının bir cisim olduğunu gösterin. $A$'nın cisimlerin bir çarpımı olduğu doğru mudur?
:::

::: exercise exr:aff-finite-space {level=4 source=hochster1969}
$X$ sonlu bir $T_0$ uzayı olsun. $X$'in bir $A$ halkası için $\operatorname{Spec} A$'ya homeomorf olduğunu gösterin. İpucu: $\mathbb{Q}$-cebirleriyle, nokta sayısı üzerinde tümevarım kullanın. $\{ w \}$ açık olacak biçimde bir $w$ noktası ve $X \setminus \{ w \}$ için bir $C$ halkası alın. Sonra $C$'yi, içinde $w$'nin $(0)$ asalı olduğu, sonlu sayıda maksimal ideali olan bir tamlık bölgesinin bir alt halkasıyla birleştirin.
:::

::: exercise exr:aff-five-fractions {level=2 compute=true}
@alg:aff-glue algoritmasını kullanın.

1. $\operatorname{Spec}\mathbb{Z}$ üzerinde $\frac{19\,635}{1155}$, $\frac{13\,090}{770}$, $\frac{7854}{462}$, $\frac{5610}{330}$, $\frac{3570}{210}$ beş kesrini yapıştırın. Bunlardan birini dışarıda bırakabilir misiniz?
2. $\mathbb{F}_7[x]$'te $i, j = 0, \dots, 4$ için $f_i = \prod_{j \ne i}(x - j)$ ve $g = 5x^3 + x^2 + 3$ olsun ve $\operatorname{Spec}\mathbb{F}_7[x]$ üzerinde $gf_i/f_i$'leri yapıştırın. Sonra $x(x - 1)(x - 2)(x - 3)(x - 4) = 0$ kapalı alt şeması üzerinde, $v = (3, 2, 5, 0, 3)$ ile $v_if_i/f_i$'leri yapıştırın. Sonuç neden aynıdır?
3. $m = 27\,720 = 8 \cdot 9 \cdot 5 \cdot 7 \cdot 11$ olsun. $\operatorname{Spec}\mathbb{Z}/m$ üzerinde $q = (8, 9, 5, 7, 11)$ ile $f_i = m/q_i$ alın ve $i = 1, \dots, 5$ için $i f_i/f_i$ kesirlerini yapıştırın. Sonuç hangi beş kongrüansı çözer?
:::

::: exercise exr:aff-lean {level=2 lean=true}
$D(fg) = D(f) \cap D(g)$'yi önce kâğıt üzerinde, sonra Lean'de ispatlayın. Mathlib'de `PrimeSpectrum R`'nin noktaları `x.asIdeal` asallarıdır ve `⊓` açık kümelerin kesişimidir. `PrimeSpectrum.basicOpen_mul`'u kullanmayın.

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  sorry
```
:::

::: lean exr:aff-lean
:::

## Konuşalım

- Bir sayının nasıl bir fonksiyon olabileceğini ve $7/12$'nin $3$'teki kutbunun ne olduğunu bir arkadaşınıza açıklayın.
- Grubunuzla tartışın: $(0)$'ı $\operatorname{Spec}\mathbb{Z}$'nin bir noktası saydığınızda ne kazanırsınız?
- $42/6$, $70/10$ ve $105/15$'in yapıştırılmasını, birimin ayrışımlarını analizden bilen birine öğretin. Tümsek fonksiyonlarının yerini ne alır?
- Proje: $13$'ü geçmeyen asallar üzerinde, $x^3 - x - 1 = 0$ eğrisiyle birlikte $\operatorname{Spec}\mathbb{Z}[x]$'i çizin. Noktalarını bir programla bulun. Sonra $23$ üzerindeki lifi de bulun ve gördüğünüzü açıklayın.
