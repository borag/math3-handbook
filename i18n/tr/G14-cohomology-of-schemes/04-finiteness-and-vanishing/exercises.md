---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/exercises.md
source_hash: "cda47e6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $k$ bir cisim, $C_d$ de Kısım 4.1'in $(s^d : s^{d-1}t : st^{d-1} : t^d)$ eğrisidir.

::: exercise exr:sfin-not-finite {level=1}
$U = \mathbb{A}^2_k \setminus \{0\}$ olsun. $H^0(\mathbb{A}^1_k, \mathcal{O})$ ve $H^1(U, \mathcal{O}_U)$'nun $k$ üzerinde sonsuz boyutlu olduğunu gösterin. $H^1(U, \mathcal{O}_U)$'nun, $k[x, y] = H^0(U, \mathcal{O}_U)$ üzerinde bile sonlu bir modül olmadığını gösterin. @thm:sfin-serre teoreminin hangi varsayımı eksiktir?
:::

::: exercise exr:sfin-skyscraper {level=1}

1. $P$, $k$ üzerinde has bir $X$ şemasının bir kapalı noktası olsun. $\chi(X, \kappa(P))$'yi bulun.
2. Derecesi $d \geq 1$ olan bir $F$ formu için $Z = V_+(F) \subset \mathbb{P}^1_k$ olsun. $\chi(\mathcal{O}_Z)$'yi bir tam diziden bulun. $F = x_0^2$ için, $F = x_0x_1$ için ve $k = \mathbb{R}$ üzerinde $F = x_0^2 + x_1^2$ için $Z$'nin noktalarını karşılaştırın.
:::

::: exercise exr:sfin-plane-curve {level=1}
$C \subset \mathbb{P}^2_k$, derecesi $d \geq 1$ olan bir düzlem eğrisi olsun. Ancak ve ancak $m \geq d - 2$ ise $H^1(\mathcal{O}_C(m)) = 0$ olduğunu gösterin. $\mathbb{P}^2_k$ üzerindeki $\mathcal{O}_C$ demetinin düzenliliğinin $d - 1$ olduğu sonucunu çıkarın.
:::

::: exercise exr:sfin-disjoint-lines {level=1}
$X \subset \mathbb{P}^3_k$, herhangi ikisi kesişmeyen $r \geq 1$ doğrunun birleşimi olsun. $p_a(X)$'i bulun. Hangi $r$'ler için derecesi $r$ olan bir düzlem eğrisinin aritmetik cinsi aynıdır?
:::

::: exercise exr:sfin-regularity-basic {level=1}
$n \geq 1$ olsun. $\mathbb{P}^n_k$ üzerinde, $a \in \mathbb{Z}$ için $\mathcal{O}(a)$'nın, bir $P$ kapalı noktası için $\kappa(P)$'nin ve bir $L$ doğrusu için $\mathcal{O}_L$'nin düzenliliğini bulun. $\mathcal{F}$'nin düzenliliği $r$ ise $\mathcal{F}(a)$'nın düzenliliği nedir?
:::

::: exercise exr:sfin-regularity-intersection {level=2}
$X \subset \mathbb{P}^3_k$, tipi $(a, b)$ olan bir tam kesişim olsun. $\operatorname{reg}\mathcal{I}_X = a + b - 1$ olduğunu gösterin. Bu, $a = 1$ için ne söyler? $X$'in idealinin üreteçleri hangi derecelerdedir?
:::

::: exercise exr:sfin-punctured-cone {level=2}
$X \subseteq \mathbb{P}^n_k$, $n \geq 1$ ile, boş olmayan bir kapalı alt şema olsun. $I$, $X$'in doygun ideali olmak üzere $T = S/I$ olsun. *Delinmiş koni* $U$, $\operatorname{Spec} T$'den bütün $x_j$'lerin $0$ olduğu noktanın çıkarılmış hâlidir.

1. Bütün $i \geq 0$ için $H^i(U, \mathcal{O}_U) \cong \bigoplus_{m \in \mathbb{Z}}H^i(X, \mathcal{O}_X(m))$ olduğunu gösterin.
2. $X = C_4$ için $H^0(U, \mathcal{O}_U)/T$'nin boyutunu ve bu modülü üreten bir eleman bulun.
3. $X$ tek bir rasyonel nokta ise $H^0(U, \mathcal{O}_U)$ sonlu bir $T$-modülü müdür?
:::

::: exercise exr:sfin-five-points {level=2}
$\Gamma \subset \mathbb{P}^2_k$, herhangi dördü bir doğru üzerinde olmayan beş rasyonel noktanın, indirgenmiş yapısıyla kümesi ve $\mathcal{I}$ onun ideal demeti olsun.

1. $P \in \Gamma$ olsun. Öteki dört noktada $0$ olan ve $P$'de $0$ olmayan, iki doğrusal formun bir çarpımını bulun.
2. Bütün $m$'ler için $h^1(\mathcal{I}(m))$'yi ve $\operatorname{reg}\mathcal{I}$'yı bulun.
3. $(1 : 0 : 0)$, $(0 : 1 : 0)$, $(0 : 0 : 1)$, $(1 : 1 : 1)$, $(1 : 1 : 0)$'ın her $k$ cismi üzerinde böyle bir küme olduğunu gösterin.
4. Dördü bir doğru üzerinde olan beş nokta için $h^1(\mathcal{I}(2)) > 0$ olduğunu gösterin.
:::

::: exercise exr:sfin-projections {level=2}
$d \geq 4$ ve $2 \leq a \leq d - 2$ olsun. $C \subset \mathbb{P}^{d-1}_k$, koordinatları $0 \leq e \leq d$, $e \neq a$ için $s^{d-e}t^e$ olan dönüşüm altında $\mathbb{P}^1_k$'nin görüntüsü olsun. Bu, rasyonel normal eğrinin bir noktadan izdüşümüdür.

1. Dönüşümün bir kapalı daldırma olduğunu gösterin.
2. $h^1(\mathcal{I}_C(m))$'nin $m = 1$ için $1$, öteki bütün $m$'ler için $0$ olduğunu gösterin. Demek ki $C$, hiçbir $d$ için projektif olarak normal değildir.
3. $\operatorname{reg}\mathcal{I}_C$'yi bulun. $C_d$ ile karşılaştırın.
:::

::: exercise exr:sfin-euler-tensor {level=2}
$X$, $k$ üzerinde has bir şema ve $\mathcal{E}$, $X$ üzerinde rankı $r$ olan bir yerel serbest demet olsun.

1. $\mathcal{F}$ koherent ve desteği sonlu olsun. $\chi(\mathcal{F} \otimes \mathcal{E}) = r \cdot h^0(\mathcal{F})$ olduğunu gösterin.
2. $X$, tamlık şeması olan bir eğri ve $\mathcal{L} \to \mathcal{M}$, tersinir demetlerin sıfırdan farklı bir morfizması olsun. Bunun birebir olduğunu ve $\chi(\mathcal{M} \otimes \mathcal{E}) - \chi(\mathcal{L} \otimes \mathcal{E}) = r(\chi(\mathcal{M}) - \chi(\mathcal{L}))$ olduğunu gösterin.
3. 1\. madde, $X = \mathbb{P}^1_k$'nin jenerik noktasında rankı $r$ olan her $\mathcal{E}$ koherent demeti için doğru mudur?
:::

::: exercise exr:sfin-global-functions {level=2}
$X$, $k$ üzerinde boş olmayan bir has şema ve $B = H^0(X, \mathcal{O}_X)$ olsun.

1. $X$'in, ancak ve ancak $B$ halkası yerel ise bağlantılı olduğunu gösterin.
2. $B$, $k$ üzerinde ayrılabilir olan bir cisim ve $\bar{k}$, $k$'nin bir cebirsel kapanışı olsun. $X_{\bar{k}}$'nin tam olarak $[B : k]$ bağlantılı bileşeni olduğunu gösterin.
3. $k = \mathbb{R}$ olsun. $\mathbb{R}$ üzerinde bir şema olarak bakılan $\mathbb{P}^1_{\mathbb{C}}$ için ve $X = V_+(x_0^2 + x_1^2) \subset \mathbb{P}^2_{\mathbb{R}}$ eğrisi için $B$'yi bulun. İkisi de tamlık şemasıdır. İkisini de $\mathbb{C}$ üzerinde betimleyin.
:::

::: exercise exr:sfin-monomial-curves {level=2 compute=true}
$0 < a < b < d$ sayılarının ortak böleni olmasın ve $C \subset \mathbb{P}^3_k$, indirgenmiş yapısıyla, $(s : t) \mapsto (s^d : s^{d-a}t^a : s^{d-b}t^b : t^d)$'nin görüntüsü olsun. $x_0 \neq 0$ haritasında $C$'nin halkasını, $e$, $\{a, b, d\}$'den sayıların bir toplamı olmak üzere, $u^e$ tek terimlileri gerer. $x_3 \neq 0$ haritasında $\{d - b, d - a, d\}$ ile aynısı geçerlidir.

1. $s^{md-e}t^e$ tek terimlisinin hangi $e$ üsleri için $\mathcal{O}_C(m)$'nin bir kesiti olduğunu söyleyen bir kural, bir kural da $H^1(\mathcal{O}_C(m))$ için bulun.
2. Derecesi $5$ ve $6$ olan böyle bütün eğriler için $h^1(\mathcal{I}_C(m))$, $p_a(C)$ ve $\operatorname{reg}\mathcal{I}_C$'yi hesaplayın.
3. Bu eğrilerin hangilerinin boşluğu yoktur? Düzenliliğe hangi grup karar verir?
:::

::: exercise exr:sfin-ample-descends {level=3}
$A$ bir Noether halkası, $X$, $A$ üzerinde has bir şema, $f : X' \to X$ örten bir sonlu morfizma ve $\mathcal{L}$, $X$ üzerinde $f^\ast\mathcal{L}$'si bol olan bir tersinir demet olsun. $\mathcal{L}$'nin bol olduğunu şu adımlarla gösterin.

1. $X$ ve $X'$'nün tamlık şeması olduğu ve $X$'in, altta yatan kümesi $X$ olmayan her $Z$ kapalı alt şeması için $\mathcal{L}|_Z$'nin bol olduğu duruma indirgeyin.
2. $\mathcal{I} \neq 0$, $X$ üzerinde bir koherent ideal demeti ve $r = [K(X') : K(X)]$ olsun. $X'$ üzerinde bir $\mathcal{G}$ koherent demeti ve $\mathcal{I}$'nın $r$ kopyasının direkt toplamına, $X$'in jenerik noktasında bir izomorfizma olan bir $\varphi : f_\ast\mathcal{G} \to \mathcal{I}^{\oplus r}$ morfizması kurun.
3. Bütün büyük $m$'ler için $H^1(X, \mathcal{I} \otimes \mathcal{L}^m) = 0$ olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:sfin-quasi-coherent {level=3}
$\mathbb{P}^n_k$, $n \geq 1$ üzerinde $\mathcal{F} = \bigoplus_{a \geq 0}\mathcal{O}(-a)$ olsun.

1. $\mathcal{F}$'nin kuazi koherent olduğunu ve bütün $m$'ler için $H^n(\mathcal{F}(m)) \neq 0$ olduğunu gösterin. @thm:sfin-serre teoreminin ispatındaki hangi adım yürümez?
2. $\mathcal{F}$, $\mathbb{P}^1_k$ üzerinde, jenerik noktadaki sapı $K(\mathbb{P}^1_k)$ üzerinde sonlu boyutlu olan bir kuazi koherent demet olsun. Bütün büyük $m$'ler için $H^1(\mathcal{F}(m)) = 0$ olduğunu gösterin.
3. 2\. maddenin, jenerik noktadaki sap $0$ olduğunda da, $\mathbb{P}^2_k$ üzerinde yanlış olduğunu gösterin.
:::

::: exercise exr:sfin-general-line {level=3}
$\mathcal{F}$, $\mathbb{P}^n_k$, $n \geq 1$ üzerinde $m$-düzenli bir koherent demet olsun. $H = V_+(h)$, $h$ ile $\mathcal{F}(-1) \to \mathcal{F}$ çarpması birebir olan bir hiperdüzlem olsun.

1. $\mathcal{F}|_H$'nin $H \cong \mathbb{P}^{n-1}_k$ üzerinde $m$-düzenli olduğunu gösterin. $k$ sonsuz ise böyle bir $H$'nin var olduğunu gösterin.
2. $\mathcal{I}$, $\mathbb{P}^2_k$'nin $r \geq 1$ rasyonel noktasından oluşan bir $\Gamma$ kümesinin ideal demeti olsun. $1 \leq \operatorname{reg}\mathcal{I} \leq r$ olduğunu gösterin. $L$ doğrusu $\Gamma$ ile kesişmiyorsa $\mathcal{I}|_L$'nin düzenliliğinin $0$ olduğunu gösterin.
3. $L$, $\Gamma$'nın tam olarak $c$ noktasını içersin. $\operatorname{reg}\mathcal{I} \geq c$ olduğunu gösterin. $\Gamma$'nın bütün noktaları bir doğru üzerindeyse $\operatorname{reg}\mathcal{I}$'yı bulun.
:::

::: exercise exr:sfin-class-group {level=3}
$X$ bir Noether şeması olsun. $G(X)$, $X$ üzerindeki koherent demetlerin her izomorfizma sınıfı için bir $[\mathcal{F}]$ üreteci ve her $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ tam dizisi için $[\mathcal{F}] = [\mathcal{F}'] + [\mathcal{F}'']$ bağıntısı olan Abel grubu olsun.

1. Tamlık şeması olan $Z$ kapalı alt şemalarının $[\mathcal{O}_Z]$ sınıflarının $G(X)$'i ürettiğini gösterin.
2. $X$ bir tamlık şeması olsun. Jenerik noktadaki rankın örten bir $G(X) \to \mathbb{Z}$ homomorfizması verdiğini ve $Z \neq X$ olan $[\mathcal{O}_Z]$ sınıflarının onun çekirdeğini ürettiğini gösterin.
3. Rank ile $G(\operatorname{Spec}\mathbb{Z}) \cong \mathbb{Z}$ olduğunu gösterin.
4. Rank ve $\chi$ ile $G(\mathbb{P}^1_k) \cong \mathbb{Z}^2$ olduğunu gösterin. Bir $Q$ rasyonel noktası için $[\mathcal{O}]$, $[\kappa(Q)]$ tabanında $[\mathcal{O}(m)]$'yi bulun.
:::

::: exercise exr:sfin-low-degree {level=4}
$k$ cebirsel kapalı ve $d \in \{3, 4, 5\}$ olsun. $C \subset \mathbb{P}^3_k$, tamlık şeması olan ve bir düzlemin içinde olmayan bir eğri olsun. En az bir $H$ düzlemi için $\Gamma = C \cap H$ şemasının indirgenmiş olduğunu ve herhangi üçü bir doğru üzerinde olmayan tam olarak $d$ noktası olduğunu varsayın. $\mathcal{I}$, $C$'nin ideal demeti ve $a_m = h^1(\mathcal{I}(m))$ olsun.

1. $\mathcal{I}$'nın, ancak ve ancak $a_{d-2} = 0$ ise $(d - 1)$-düzenli olduğunu gösterin. $a_1 \leq d - 3$ ve $a_1 \geq a_2 \geq a_3 \geq \cdots$ olduğunu gösterin.
2. $d = 3$ ve $d = 4$ için $a_{d-2} = 0$ olduğunu gösterin.
3. $d = 5$ ve $a_3 \neq 0$ olsun. $C$'nin, tipi $(2, 3)$ olan bir $X$ tam kesişiminin içinde bulunduğunu ve $X$'te $C$'nin ideal demetinin, $C \cap L$'nin uzunluğu $5$ olan bir $L$ doğrusu için $\mathcal{O}_L(-5)$ olduğunu gösterin. Bir çelişki elde edin.
4. Demek ki $\operatorname{reg}\mathcal{I} \leq d - 1$'dir. Her $d \geq 3$ için, derecesi $d$ olan ve $\operatorname{reg}\mathcal{I} = d - 1$ olan bir eğri adı verin.
:::

::: exercise exr:sfin-lean {level=2 lean=true}
Lean 4'te, vektör uzaylarının sonlu bir $0 \to V_0 \to V_1 \to \dots \to V_n \to 0$ tam dizisinde boyutların alterne toplamının $0$ olduğunu ispatlayın. Birinci ifade yardımcı olur: kısmi toplamlar son dönüşümün görüntüsünü sayar.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
import Mathlib.Algebra.Exact.Basic
import Mathlib.Algebra.BigOperators.Intervals

open Module

variable {K : Type*} [Field K] (V : ℕ → Type*) [∀ i, AddCommGroup (V i)]
  [∀ i, Module K (V i)] [∀ i, FiniteDimensional K (V i)]

theorem alternating_partial_sum (d : ∀ i, V i →ₗ[K] V (i + 1))
    (h0 : Function.Injective (d 0)) (hd : ∀ i, Function.Exact (d i) (d (i + 1))) (n : ℕ) :
    ∑ i ∈ Finset.range (n + 1), (-1 : ℤ) ^ i * finrank K (V i) =
      (-1) ^ n * finrank K (LinearMap.range (d n)) := by
  sorry

theorem alternating_sum_eq_zero (d : ∀ i, V i →ₗ[K] V (i + 1))
    (h0 : Function.Injective (d 0)) (hd : ∀ i, Function.Exact (d i) (d (i + 1))) (n : ℕ)
    (hn : Subsingleton (V (n + 1))) :
    ∑ i ∈ Finset.range (n + 1), (-1 : ℤ) ^ i * finrank K (V i) = 0 := by
  sorry
```
:::

## Konuşalım

1. Bu bölümün teoremleri $\mathbb{A}^1_k$ üzerinde yanlıştır. Projektif ya da has bir şema hangi ispatlara, hangi adımda girer?
2. Düzenlilik, sonsuz sayıda grup için tek bir sayıdır. Bir eğri hakkındaki hangi soruları cevaplar, hangilerini cevaplamaz?
3. Derecesi ve aritmetik cinsi aynı olan iki eğrinin boşlukları farklı olabilir. Bu bölümde örnekler arayın.

Proje: programı $\mathbb{P}^4_k$'deki tek terimli eğrilere genişletin. $8$'e kadar her derece için bunların en büyük düzenliliğini bulun. Onu dereceyle karşılaştırın ve bir sınır tahmin edin.
