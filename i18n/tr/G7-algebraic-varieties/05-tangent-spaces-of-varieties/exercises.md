---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/exercises.md
source_hash: "a6dc4e51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:tspc-cone {level=1}
$X = V(xy - z^3) \subseteq \mathbb{A}^3$ olsun. $T_pX$'i orijinde ve $(1, 1, 1)$'de, her karakteristikte bulun. $X$'in hangi noktalarında teğet uzay, $k^3$'ün $(1, 1, 1)$'dekiyle aynı alt uzayıdır?
:::

::: exercise exr:tspc-singular-cubic {level=1}
$\mathbb{A}^2$ içindeki $y^2 = x^3 - 3x + 2$ eğrisinin tekil noktalarını her karakteristikte bulun. Tekil noktayı orijine taşıyın ve bir düğüm mü yoksa bir sivri nokta mı gördüğünüze karar verin.
:::

::: exercise exr:tspc-umbrella {level=1}
$\mathbb{P}^3$ içindeki $x^2w = y^2z$ yüzeyinin tekil noktalar kümesini her karakteristikte bulun.
:::

::: exercise exr:tspc-cusp-map {level=1}
$C = V(y^2 - x^3) \subseteq \mathbb{A}^2$ ve $\varphi : \mathbb{A}^1 \to C$, $t \mapsto (t^2, t^3)$ olsun. Her $t$ için $d_t\varphi$'yi bulun. Hangi $t$ için birebirdir ve hangi $t$ için $T_{\varphi(t)}C$ üzerine örtendir? $2$ ve $3$ karakteristiklerine de bakın.
:::

::: exercise exr:tspc-product {level=2}
@prop:tspc-product önermesini ispatlayın. *İpucu:* $x \mapsto (x, q)$ ve $y \mapsto (p, y)$ dönüşümlerini kullanın.
:::

::: exercise exr:tspc-chain {level=2}
@prop:tspc-chain önermesini ispatlayın.
:::

::: exercise exr:tspc-orthogonal {level=2}
$\mathrm{O}_n(k) = \{ A : A^{\mathsf{T}}A = E \} \subseteq \mathbb{A}^{n^2}$ olsun.

1. $\operatorname{char} k \ne 2$ olsun. $E$'deki teğet uzayın, $A^{\mathsf{T}} = -A$ olan matrislerin uzayı olduğunu gösterin ve $\dim_E \mathrm{O}_n(k)$'yi bulun. *İpucu:* bir alt sınır için denklemleri sayın.
2. $\operatorname{char} k = 2$ ve $n = 1$ olsun. Ne ters gider?
:::

::: exercise exr:tspc-linear-space {level=2}
$F$, $x_0, \dots, x_n$ değişkenli, derecesi $d \ge 2$ olan ve $\mathbb{P}^n$'nin boyutu $m \ge n/2$ olan bir doğrusal alt uzayı üzerinde sıfır olan bir form olsun. $F$'nin bir tekil form olduğunu ispatlayın. $\mathbb{P}^3$ içindeki, bütün bileşenlerinin boyutu $2$ olan hangi pürüzsüz yüzeyler bir düzlem içerir?
:::

::: exercise exr:tspc-euler {level=2}
$\operatorname{char} k = p > 0$ ve $F$, $n + 1$ değişkenli, derecesi $d \ge 2$ olan bir form olsun.

1. $p \nmid d$ olduğunu varsayın. $F$'nin tam olarak kısmi türevlerinin ortak sıfırlarında tekil olduğunu gösterin.
2. $p \mid d$ ve $d \ge 3$ olduğunu varsayın. Kısmi türevlerinin $\mathbb{P}^2$ içinde bir ortak sıfırı olduğu hâlde, $x^d + y^{d - 1}z + z^{d - 1}x$'in bir pürüzsüz form olduğunu gösterin.
3. $p \mid d$ olduğunu varsayın ve $q$, $F$'nin kısmi türevlerinin bir ortak sıfırı olsun. $F + G^p$'nin ve bütün türevlerinin $q$'da sıfır olduğu, derecesi $d/p$ olan bir $G$ formu bulun.
:::

::: exercise exr:tspc-one-equation {level=3}
$X \subseteq \mathbb{A}^n$ afin bir varyete ve $p \in X$ olsun. İki ifadenin denk olduğunu ispatlayın.

1. $p$, $X$'in pürüzsüz bir noktasıdır ve $\dim_p X = n - 1$'dir.
2. $\mathcal{O}_{\mathbb{A}^n,p}$ yerel halkasında $X$'in idealini üreten, $d_pf \ne 0$ olan bir $f \in I(X)$ polinomu vardır.
:::

::: exercise exr:tspc-determinantal {level=3}
$1 \le r < \min(m, n)$ ve $M_r \subseteq \mathbb{A}^{mn}$, rankı en çok $r$ olan $m \times n$ matrislerin varyetesi olsun. $\operatorname{Sing} M_r = M_{r - 1}$ olduğunu ispatlayın. *İpucu:* rankı daha küçük olan bir $A$ matrisi için $A + tE_{ij}$ doğrularına bakın. Rank $r$ için iki yanda tersinir matrisler kullanın.
:::

::: exercise exr:tspc-finite-iso {level=3}
$\varphi : X \to Y$, her $p \in X$ için $d_p\varphi$'nin birebir olduğu, birebir örten sonlu bir morfizma olsun. $\varphi$'nin bir izomorfizma olduğunu ispatlayın. Sivri noktalı eğrinin üzerine giden $t \mapsto (t^2, t^3)$ için hangi varsayım sağlanmaz?
:::

::: exercise exr:tspc-group {level=3}
Bir *cebirsel grup*, $G \times G \to G$ çarpması ve $G \to G$ ters alma dönüşümü morfizma olacak biçimde bir grup yapısı taşıyan kuazi projektif bir $G$ varyetesidir. $G$'nin pürüzsüz olduğunu, bileşenlerinin ayrık olduğunu ve hepsinin boyutunun aynı olduğunu ispatlayın.
:::

::: exercise exr:tspc-pencil {level=3}
$\operatorname{char} k \ne 2$, $n \ge 2$ ve $a_0, \dots, a_n \in k$ olsun. Farklı $a_i$'ler için şu varyetenin
$$ X = V\Big( \sum_{i = 0}^n x_i^2 , \ \sum_{i = 0}^n a_ix_i^2 \Big) \subseteq \mathbb{P}^n $$
pürüzsüz olduğunu ve saf boyutunun $n - 2$ olduğunu ispatlayın. $n = 3$, $a_0 = a_1$ ise ve $a_0, a_2, a_3$ farklı ise $X$'in tekil olduğunu gösterin.
:::

::: exercise exr:tspc-biduality {level=4 source=harris1992}
$\operatorname{char} k = 0$ ve $X \subsetneq \mathbb{P}^n$ boş olmayan indirgenemez bir projektif varyete olsun. $C_X \subseteq \mathbb{P}^n \times \check{\mathbb{P}}^n$, $p$, $X$'in pürüzsüz bir noktası ve $\mathbb{T}_pX \subseteq H$ olan $(p, H)$ ikililerinin kümesinin kapanışı olsun.

1. $C_X$'in indirgenemez olduğunu, boyutunun $n - 1$ olduğunu ve $\check{\mathbb{P}}^n$ içindeki görüntüsünün $X^*$ olduğunu gösterin.
2. $(p, H)$, $C_X$'in genel bir noktası olsun. $\mathbb{T}_HX^*$'ın, $p \in H'$ olan bütün $H'$'lerin hiperdüzleminin içinde olduğunu gösterin. *İpucu:* $\sum_i h_ip_i = 0$'ın türevini alın ve @lem:tspc-generic-surjective kullanın.
3. İki çarpan yer değiştirdikten sonra $C_X$ ile $C_{X^*}$'ın eşit olduğunu ve $X^{**} = X$ olduğunu çıkarın.
:::

::: exercise exr:tspc-kleiman {level=4 source=kleiman1974}
$\operatorname{char} k = 0$, $X, Y \subseteq \mathbb{P}^n$ pürüzsüz indirgenemez projektif varyeteler ve $G = \mathrm{GL}_{n + 1}(k)$ olsun. Her $g \in V$ için $gX$ ve $Y$ varyetelerinin transversal kesiştiği ya da hiç kesişmediği, boş olmayan bir $V \subseteq G$ açık kümesinin bulunduğunu ispatlayın. *İpucu:* $W = \{ (g, x) \in G \times X : gx \in Y \}$ olsun. $W$'nin pürüzsüz olduğunu gösterin ve $W \to G$ izdüşümünü inceleyin.
:::

::: exercise exr:tspc-cubic-count {level=2 compute=true}
$\mathbb{F}_q$ üzerinde $x, y, z$ değişkenli bir kübik formun $10$ katsayısı vardır. Sabit çarpan farkıyla böyle $(q^{10} - 1)/(q - 1)$ form vardır.

1. $F$, $\mathbb{F}_q$'nun cebirsel kapanışı üzerinde tekil olan bir form olsun. Koordinatları $\mathbb{F}_q$, $\mathbb{F}_{q^2}$ ya da $\mathbb{F}_{q^3}$ içinde olan bir tekil noktası bulunduğunu gösterin.
2. $q = 2$ ve $q = 3$ için pürüzsüz ve tekil kübik formları bir programla sayın. Tekil olanların payı nedir? Bunu $1/q$ ile karşılaştırın.
:::

::: exercise exr:tspc-fermat-lean {level=2 lean=true}
Cisimde $3 \ne 0$ ise $x^3 + y^3 + z^3$'ün kısmi türevlerinin yalnızca $0$ ortak sıfırı olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, koninin neden biri dışında her noktada bir teğet düzlemi olduğunu “limit” sözcüğünü kullanmadan açıklayın.
- Grubunuzla tartışın: bir eğrinin gerçek bir resmi köşe göstermez, ama eğri orada tekildir. Bu nasıl olabilir ve hangi teste güvenirsiniz?
- Ana fikri kendi sözlerinizle anlatın: (nokta, hiperdüzlem) ikililerinin bir sayımı, pürüzsüz bir yüzeyin düzlem kesitlerinin çoğunun pürüzsüz olduğunu neden ispatlar?
- Proje: $y^2 = x^3 + tx + 1$ gibi, tek bir $t$ parametreli bir düzlem eğrileri ailesi seçin. $\mathbb{C}$ üzerinde ve küçük $p$ için $\overline{\mathbb{F}}_p$ üzerinde eğrinin tekil olduğu $t$ değerlerini bulun. Ailenizin her eğrisinin tekil olduğu bir asal arayın.
