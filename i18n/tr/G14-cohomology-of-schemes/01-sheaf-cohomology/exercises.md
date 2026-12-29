---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/exercises.md
source_hash: "07165fe7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:shfc-double-points {level=1}
$Z$, $\mathbb{P}^1_k$'nin $x^2y^2 = 0$ kapalı alt şeması olsun. $\dim_k \Gamma(Z, \mathcal{O}_Z)$'yi bulun. $\mathcal{O}(d)|_Z$'yi, $x \neq 0$ üzerinde $x^d$ tabanıyla ve $y \neq 0$ üzerinde $y^d$ tabanıyla $\mathcal{O}_Z$ ile özdeşleştirin. $d = 0, 1, 2, 3$ için derecesi $d$ olan formlarda kaç boyutun eksik olduğunu bulun. $d = 0$ ve $d = 1$ için, $\mathcal{O}_Z$'nin bir kesitinin bir formdan gelmesinin koşullarını yazın.
:::

::: exercise exr:shfc-stalks {level=1}
$X = \mathbb{A}^1_k = \operatorname{Spec} k[t]$, $U$, orijini çıkarılmış $X$ ve $j : U \to X$ içerme olsun. $j_!\mathcal{O}_U \subseteq \mathcal{O}_X \subseteq j_\ast\mathcal{O}_U$ demetlerini karşılaştırın: her birinin orijindeki sapını ve global kesitlerini verin. Üçünün hangileri kuazi koherenttir?
:::

::: exercise exr:shfc-flasque {level=1}
$X = \mathbb{A}^1_k$, fonksiyon cismi $K$ olan afin doğru ve $U$, orijini çıkarılmış $X$ olsun. $\mathcal{O}_X$, $\underline{\mathbb{Z}}$, $\underline{K}$ ve $j_!\underline{\mathbb{Z}}_U$ demetlerinin hangileri gevşektir? $j_!\underline{\mathbb{Z}}_U$ için, her $i \geq 0$ iken $H^i = 0$ olduğunu gösterin.
:::

::: exercise exr:shfc-skyscraper {level=1}
$x$, bir $X$ uzayının, kapalı ya da kapalı olmayan bir noktası ve $A$ bir değişmeli grup olsun. Her $i$ için $H^i(X, x_\ast A)$'yı hesaplayın. $X = \mathbb{P}^1_k$ ve $x$ jenerik noktası için $x_\ast A$ hangi demettir?
:::

::: exercise exr:shfc-restriction {level=1}
$\mathcal{I}$ injektif bir $\mathcal{O}_X$-modülü ve $U \subseteq X$ açık olsun. $\mathcal{I}|_U$'nun injektif bir $\mathcal{O}_U$-modülü olduğunu gösterin. @exr:shfc-adjoint alıştırmasının 2. maddesini kullanın.
:::

::: exercise exr:shfc-connecting {level=2}
$X$ bir cisim üzerindeki afin doğru, $Y = \{0, 1\}$ ve $U = X \setminus Y$ olsun. $X$ üzerinde, $\mathbb{F}_2$ üzerindeki vektör uzaylarının, katmanları $j_!(\mathbb{F}_2)_U$ ve $i_\ast(\mathbb{F}_2)_Y$ olan bir filtrasyonu bulunan iki demetini bulun. Katmanlar arasındaki bağlantı dönüşümü bir demet için $0$ olmalı, öteki için $0$ olmamalıdır. $H^0$ ve $H^1$'in boyutlarını @lem:shfc-filtration lemmasının üst sınırıyla karşılaştırın.
:::

::: exercise exr:shfc-adjoint {level=2}
$j : U \to X$, bir halkalı uzayın bir açık kümesinin içermesi olsun.

1. $j_!$'nin $\mathcal{O}_U$-modüllerinden $\mathcal{O}_X$-modüllerine iki yandan tam bir funktör olduğunu gösterin.
2. $\mathcal{F}$'de ve $\mathcal{G}$'de doğal olarak $\operatorname{Hom}_{\mathcal{O}_X}(j_!\mathcal{F}, \mathcal{G}) \cong \operatorname{Hom}_{\mathcal{O}_U}(\mathcal{F}, \mathcal{G}|_U)$ olduğunu gösterin.
3. $\operatorname{Ext}^i_{\mathcal{O}_X}(j_!\mathcal{O}_U, \mathcal{G}) \cong H^i(U, \mathcal{G})$ sonucunu çıkarın.
:::

::: exercise exr:shfc-disjoint {level=2}
$X$, herhangi bir $S$ kümesindeki $a$'lar için, ikişer ikişer ayrık $X_a$ açık kümelerinin birleşimi olsun. $H^i(X, \mathcal{F}) \cong \prod_{a \in S} H^i(X_a, \mathcal{F})$ olduğunu gösterin.
:::

::: exercise exr:shfc-direct-sum {level=2}
$\bigoplus_n H^1(X, \mathcal{F}_n) \to H^1(X, \bigoplus_n \mathcal{F}_n)$ örten olmayacak biçimde bir $X$ uzayı ve $n \in \mathbb{N}$ için $\mathcal{F}_n$ demetleri bulun. @ex:drvf-finite-circle örneğinin dört noktalı uzayının kopyalarını kullanın.
:::

::: exercise exr:shfc-constant {level=2}
$X$ bir Noether uzayı olsun.

1. $\underline{\mathbb{Z}}$'nin $X$ üzerinde, ancak ve ancak $X$'in indirgenemez bileşenleri ikişer ikişer ayrık ise gevşek olduğunu gösterin.
2. $X$, bir kapalı noktada kesişen iki indirgenemez kapalı alt kümenin birleşimi olsun; kesişim bu noktadan ibaret olsun. $\underline{\mathbb{Z}}$'nin $X$ üzerinde asiklik olduğunu gösterin.
:::

::: exercise exr:shfc-baer {level=2}
$\mathcal{T}$ ve $\mathcal{T}'$, bir $\mathcal{F}$ değişmeli grup demetinin torsorları olsun. $\mathcal{T} + \mathcal{T}'$, $\mathcal{T} \times \mathcal{T}'$'nün, $\mathcal{F}$'nin $(t, t')\cdot f = (t + f, t' - f)$ etkisine göre bölüm demeti olsun.

1. $\mathcal{T} + \mathcal{T}'$'nün, sınıfı $c(\mathcal{T}) + c(\mathcal{T}')$ olan bir $\mathcal{F}$-torsoru olduğunu gösterin.
2. $\mathcal{F}$ bir $\mathcal{O}_X$-modülü, $\xi$ ve $\xi'$ ise $\mathcal{O}_X$'in $\mathcal{F}$ ile genişlemeleri olsun. $\xi + \xi'$ Baer toplamı, bölüm modülünün yerine bölüm demeti konarak, @def:exto-baer-sum içindeki gibi kurulur. Onun torsorunun, $\xi$ ile $\xi'$'nün torsorlarının toplamı olduğunu gösterin. $\delta_{\xi + \xi'}(1) = \delta_\xi(1) + \delta_{\xi'}(1)$ sonucunu çıkarın.
:::

::: exercise exr:shfc-two-components {level=2}
$C_1$ ve $C_2$, iki $P$ ve $Q$ kapalı noktasında kesişen indirgenemez kapalı eğriler, $X = C_1 \cup C_2$ ve $C$, $C_1$ ile $C_2$'nin ayrık birleşimi olsun.

1. $C$'nin tek bir noktaya dönüşümü ve $\underline{\mathbb{Z}}$ demeti için Leray dizisinin alt köşesindeki bütün grupları yazın.
2. Aynısını $f : C \to X$ doğal dönüşümü için yapın. Sonra $0 \to \underline{\mathbb{Z}} \to f_\ast\underline{\mathbb{Z}} \to \mathcal{Q} \to 0$ dizisinden $H^1(X, \mathbb{Z})$'yi hesaplayın.
:::

::: exercise exr:shfc-affine-picard {level=2}
$A$ bir halka, $I$, $I^2 = 0$ olan bir ideal, $X = \operatorname{Spec} A$ ve $X_0 = \operatorname{Spec} A/I$ olsun. Sonraki bölümlerin sonuçlarını kullanmayın.

1. $\operatorname{Pic} X \to \operatorname{Pic} X_0$'ın bir izomorfizma olduğunu gösterin. “Örten” için modülü bir idempotent matrisin görüntüsü olarak yazın.
2. Her $R$ halkası ve her $M$ $R$-modülü için $H^1(\operatorname{Spec} R, \widetilde{M}) = 0$ sonucunu çıkarın. $M^2 = 0$ olan $R \oplus M$ halkasını kullanın.
:::

::: exercise exr:shfc-four-points {level=2 compute=true}
$X = \{a, b, c, d\}$, @ex:drvf-finite-circle örneğinin uzayı olsun.

1. $X$ üzerinde $\mathbb{F}_2$ üzerindeki vektör uzaylarının bir demetinin dört uzayla ve dört $F_c \to F_a$, $F_c \to F_b$, $F_d \to F_a$ ve $F_d \to F_b$ matrisiyle verildiğini gösterin. $\dim H^0 - \dim H^1 = \dim F_c + \dim F_d - \dim F_a - \dim F_b$ olduğunu gösterin.
2. Dört uzayının her biri $0$'a ya da $\mathbb{F}_2$'ye eşit olan böyle kaç demet vardır? Her $(\dim H^0, \dim H^1)$ ikilisi için bunları bir programla sayın ve en büyük $\dim H^1$'i elle kontrol edin.
:::

::: exercise exr:shfc-products {level=3}
$a \in S$ için $\mathcal{F}_a$'lar bir $X$ uzayı üzerinde değişmeli grup demetleri ve $\mathcal{F} = \prod_a \mathcal{F}_a$ olsun.

1. Gevşek demetlerin bir çarpımının gevşek olduğunu gösterin.
2. $H^1(X, \mathcal{F}) \to \prod_a H^1(X, \mathcal{F}_a)$'nın birebir olduğunu ve görüntüsünün, ortak bir açık örtü üzerinde sıfır olan sınıf ailelerinden oluştuğunu torsorlarla gösterin.
3. Bu dönüşümün örten olmadığı bir örnek bulun. O zaman çarpımların hangi dizisi tam değildir?
:::

::: exercise exr:shfc-chain {level=3}
$S_n$, $2n + 2$ tane $a_0, b_0, \dots, a_n, b_n$ noktası olan uzay olsun. $a_m$'yi ya da $b_m$'yi içeren en küçük açık küme, bu noktadan ve $l < m$ olan bütün $a_l$, $b_l$'lerden oluşur. $S_n$'nin boyutunun $n$ olduğunu ve $n \geq 1$ için $H^i(S_n, \mathbb{Z})$ gruplarının $i = 0$ ve $i = n$ için $\mathbb{Z}$, öteki bütün $i$'ler için $0$ olduğunu gösterin. $S_1$ hangi uzaydır?
:::

::: exercise exr:shfc-injective-dimension {level=4}
$X$, boyutu $1$ olan bir Noether tamlık şeması olsun ve $x$ kapalı noktalarındaki $\mathcal{O}_x$ yerel halkaları, yerel üreteçleri $t_x$ olan ayrık değerleme halkaları olsun. $\eta$ jenerik nokta, $K$ fonksiyon cismi olsun. 1-3. maddelerde “modül”, kuazi koherent olsun ya da olmasın, herhangi bir $\mathcal{O}_X$-modülü demektir.

1. $\mathcal{M}$, her $x$ kapalı noktası için $\mathcal{M}_x \to \mathcal{M}_\eta$ dönüşümü örten ve çekirdeği bölünebilir bir $\mathcal{O}_x$-modülü olan bir modül olsun. $\mathcal{M}$'nin injektif olduğunu gösterin. Bir $\mathcal{J} \subseteq j_!\mathcal{O}_V$ alt modülü için bir $\mathcal{J} \to \mathcal{M}$ morfizmasını $j_!\mathcal{O}_V$'ye genişletin ve Zorn lemmasını kullanın.
2. Tersine her injektif modülün bu iki özelliği taşıdığını gösterin.
3. İnjektif bir modülün her bölüm modülünün injektif olduğu sonucunu çıkarın. Demek ki her $\mathcal{O}_X$-modülünün, uzunluğu en çok $1$ olan bir injektif çözülümü vardır.
4. $R = k[x, y]/(xy)$ ve $X = \operatorname{Spec} R$, orijini $o$ olmak üzere, olsun. $o_\ast k$'nin $\mathsf{Mod}(\mathcal{O}_X)$'te sonlu bir injektif çözülümü olmadığını gösterin. $R/xR$'nin $\cdots \xrightarrow{y} R \xrightarrow{x} R$ çözülümünü kullanın.
:::

::: exercise exr:shfc-lean {level=2 lean=true}
@ex:shfc-two-point örneğinin $\{\eta, s\}$ uzayı üzerindeki bir değişmeli grup demeti, `S` global kesitlerin grubu olmak üzere, bir `res : S →+ E` homomorfizmasıdır. Aşağıdaki kod morfizmaları ve bir `A` grubunun $\eta$'daki sıfırla genişletmesini tanımlar. Bu genişletmenin global kesitlerinin $0$ olduğunu ve ondan bir $\mathcal{G}$ demetine giden bir morfizmanın, `A`'dan $\mathcal{G}$'nin $\{\eta\}$ üzerindeki kesitlerine giden bir homomorfizmayla aynı şey olduğunu gösterin. Her `sorry`'nin yerine bir ispat koyun.

```lean
import Mathlib.Algebra.Group.Hom.Basic
import Mathlib.Algebra.Group.PUnit
import Mathlib.Logic.Equiv.Defs

/-- A sheaf of abelian groups on the space with the points `η` and `s`. -/
structure TwoSheaf where
  S : Type
  E : Type
  [groupS : AddCommGroup S]
  [groupE : AddCommGroup E]
  res : S →+ E

attribute [instance] TwoSheaf.groupS TwoSheaf.groupE

/-- A morphism: two homomorphisms that commute with the restriction. -/
structure TwoSheaf.Hom (F G : TwoSheaf) where
  onS : F.S →+ G.S
  onE : F.E →+ G.E
  comm : ∀ x, onE (F.res x) = G.res (onS x)

/-- The extension by zero of a group `A` at the open point. -/
def extendByZero (A : Type) [AddCommGroup A] : TwoSheaf where
  S := PUnit
  E := A
  res := 0

theorem extendByZero_sections (A : Type) [AddCommGroup A] (x : (extendByZero A).S) :
    x = 0 := by sorry

/-- Morphisms from the extension by zero are homomorphisms at the open point. -/
def extendByZeroEquiv (A : Type) [AddCommGroup A] (G : TwoSheaf) :
    TwoSheaf.Hom (extendByZero A) G ≃ (A →+ G.E) := by sorry
```
:::

## Konuşalım

1. “$H^1(X, \mathcal{F})$ grubu, her noktanın yakınında çözümleri olan problemlerin kümesidir.” Bu cümlede doğru olan nedir ve iki problem ne zaman aynıdır?
2. Bu bölümün hangi olguları her uzay üzerindeki her değişmeli grup demeti için geçerlidir, hangileri modüller, bir Noether uzayı ya da bir şema gerektirir?
3. Gevşek bir demetin kohomolojisi yoktur ve kuazi koherent bir demet neredeyse hiçbir zaman gevşek değildir. Gevşek demetleri neden ispatlarda kullanıyor, örneklerde kullanmıyoruz?

Proje: @exr:shfc-four-points alıştırmasının programını @exr:shfc-chain alıştırmasının $S_n$ uzaylarına genişletin. $n \leq 3$ için $H^i(S_n, \mathbb{F}_p)$'yi hesaplayın, sonra $S_2$'nin oklarından bazılarına kendi seçtiğiniz matrisleri koyun. Bütün sapların boyutu en çok $1$ ise $\dim H^2$ ne kadar büyük olabilir?
