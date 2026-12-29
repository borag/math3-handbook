---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/03-projective-space/exercises.md
source_hash: "504b8ea8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $k$ bir cisimdir.

::: exercise exr:cpsp-table-space {level=1}
$-7 \leq m \leq 2$ için $h^i(\mathbb{P}^3_k, \mathcal{O}(m))$ tablosunu yazın ve alterne toplamları $\binom{m+3}{3}$ ile karşılaştırın.
:::

::: exercise exr:cpsp-basis-line {level=1}
$H^1(\mathbb{P}^1_k, \mathcal{O}(-5))$'in bir tabanını verin. Bu uzaydan $H^1(\mathbb{P}^1_k, \mathcal{O}(-3))$'e, $x_0x_1$ ile çarpmanın matrisini ve çekirdeğini bulun. Formların hangi dönüşümünün devriğidir?
:::

::: exercise exr:cpsp-cubic {level=1}
$C \subseteq \mathbb{P}^2_k$ bir düzlem kübiği olsun. Bütün $m$'ler için $\mathcal{O}_C(m)$'nin $h^0$ ve $h^1$'ini hesaplayın.
:::

::: exercise exr:cpsp-type-product {level=1}
$\mathbb{P}^1_k$ üzerinde $(\mathcal{O}(1) \oplus \mathcal{O}(-2)) \otimes (\mathcal{O} \oplus \mathcal{O}(3))$'ün parçalanma tipini, $h^0$'ını ve $h^1$'ini bulun.
:::

::: exercise exr:cpsp-characteristic {level=1}
$\mathbb{P}^0_k = \operatorname{Spec} k$ olmak üzere $\chi_n(m) = \sum_i (-1)^ih^i(\mathbb{P}^n_k, \mathcal{O}(m))$ olsun. Bir hiperdüzlemin dizisini kullanarak $n \geq 1$ için $\chi_n(m) - \chi_n(m - 1) = \chi_{n-1}(m)$ olduğunu gösterin. Bu kuraldan ve $\chi_n(0) = 1$'den, grupların tabanlarını kullanmadan, bütün $m$'ler için $\chi_n(m) = \binom{m+n}{n}$ sonucunu çıkarın.
:::

::: exercise exr:cpsp-top-module {level=2}
$A \neq 0$ bir halka, $n \geq 1$ ve $E = \bigoplus_{m \in \mathbb{Z}} H^n(\mathbb{P}^n_A, \mathcal{O}(m))$, $S = A[x_0, \dots, x_n]$ üzerinde bir dereceli modül olsun.

1. $b_j \geq 1$ için $\frac{1}{x^b}$'nin sınıfının ürettiği alt modülü betimleyin.
2. $E$'nin her elemanını $(x_0, \dots, x_n)$ idealinin bir kuvvetinin sıfırladığını ve $E$'nin sonlu üreteçli olmadığını gösterin.
3. Bütün $x_j$'lerin sıfırladığı elemanların $\eta$'nın katları olduğunu gösterin.
:::

::: exercise exr:cpsp-disjoint {level=2}

1. $\mathbb{P}^2_k$'deki iki $V_+(F)$ ve $V_+(G)$ düzlem eğrisinin her zaman kesiştiğini @prop:cpsp-hypersurface ile gösterin.
2. $C, C' \subseteq \mathbb{P}^3_k$, boyutu $1$ olan, boş olmayan ayrık kapalı alt şemalar olsun. $C \cup C'$'nün bir tam kesişim olmadığını gösterin. $V_+(x_0, x_1)$ ve $V_+(x_2, x_3)$ doğruları için idealin üreteçlerini bulun.
:::

::: exercise exr:cpsp-trivial-canonical {level=2}
$X = V_+(F_1, \dots, F_c) \subseteq \mathbb{P}^n_k$, tipi $(d_1, \dots, d_c)$ ve boyutu $D \geq 1$ olan bir tam kesişim olsun. Her $i \leq c$ için $V_+(F_1, \dots, F_i)$'nin $k$ üzerinde pürüzsüz olduğunu varsayın. $\omega_X \cong \mathcal{O}_X(d_1 + \dots + d_c - n - 1)$ olduğunu gösterin. $D = 1, 2, 3$ için $d_i \geq 2$ ve $d_1 + \dots + d_c = n + 1$ olan bütün tipleri bulun. Onlar için $h^D(\mathcal{O}_X)$ nedir?
:::

::: exercise exr:cpsp-rational-quartic {level=2}
$C \subseteq \mathbb{P}^3_k$, $\mathbb{P}^1_k$'nin $(s : t) \mapsto (s^4 : s^3t : st^3 : t^4)$ altındaki görüntüsü olsun. Bu dönüşümün bir kapalı daldırma olduğunu gösterin. $C$'nin bir tam kesişim olmadığını ve tam olarak bir kuadrik üzerinde bulunduğunu gösterin.
:::

::: exercise exr:cpsp-exterior-square {level=2}
$\mathbb{P}^1_k$ üzerindeki $\mathcal{E}$'nin parçalanma tipi $(a_1, \dots, a_r)$ olsun. $\Lambda^2\mathcal{E}$'nin parçalanma tipini sıra farkıyla bulun. $r = 3$ için $\Lambda^2\mathcal{E}$'nin $\mathcal{E}$'yi belirlediğini gösterin. $(2, 0, 0, 0)$ ve $(1, 1, 1, -1)$ tiplerini karşılaştırın.
:::

::: exercise exr:cpsp-lattices {level=2}
$W = k[t, t^{-1}]^r$ olsun. $L_0$, $W$'nin bir $k[t]$-alt modülü, $L_1$ de bir $k[t^{-1}]$-alt modülü olmak üzere, ikisi de $W$'nin tabanlarıyla üretilen $(L_0, L_1)$ çiftlerini ele alın.

1. $\mathbb{P}^1_k$ üzerinde rankı $r$ olan yerel serbest demetlerin izomorfizma sınıflarının, $\operatorname{GL}_r(k[t, t^{-1}])$'in etkisi farkıyla bu çiftlere karşılık geldiğini gösterin.
2. $H^0(\mathcal{E}) \cong L_0 \cap L_1$ ve $H^1(\mathcal{E}) \cong W/(L_0 + L_1)$ olduğunu gösterin.
3. $L_0 = k[t]^2$ ve $L_1$'in tabanı $(t^{-1}, 0)$, $(1, t)$ olsun. $L_0 \cap L_1$'in bir tabanını bulun ve bunun hem $L_0$'ın hem de $L_1$'in bir tabanı olduğunu gösterin.
:::

::: exercise exr:cpsp-null-correlation {level=2}
$P = \mathbb{P}^3_k$ üzerinde $s = x_0\,dx_1 - x_1\,dx_0 + x_2\,dx_3 - x_3\,dx_2$, $\Omega^1(2)$'nin bir kesiti olsun. $s$'nin hiçbir noktada sıfır olmadığını gösterin. Demek ki $\mathcal{N} = (\Omega^1(2)/\mathcal{O}s) \otimes \mathcal{O}(-1)$, rankı $2$ olan bir yerel serbest demettir. Buna sıfır korelasyon demeti denir. $\det\mathcal{N} \cong \mathcal{O}$ ve $H^1(\mathcal{N}(-1)) \cong k$ olduğunu ve $m \neq -1$ için $H^1(\mathcal{N}(m)) = 0$ olduğunu gösterin. $\mathcal{N}$, doğru demetlerinin bir toplamı mıdır? $h^0(\mathcal{N})$ ve $h^0(\mathcal{N}(1))$'i hesaplayın.
:::

::: exercise exr:cpsp-end-tangent {level=2}
$n \geq 2$ ve $\mathcal{T}$, $\mathbb{P}^n_k$'nin teğet demeti olsun. Bütün $i$'ler için $h^i(\mathcal{T} \otimes \mathcal{T}^\vee)$'yi hesaplayın. $\mathcal{T}$'nin, sıfırdan farklı iki demetin direkt toplamı olmadığı sonucunu çıkarın.
:::

::: exercise exr:cpsp-random-types {level=2 compute=true}
$c_e \in \mathbb{F}_7$ ile $f = \sum_{e=-2}^{2} c_et^e$ ve $\mathcal{E}_f$, $\mathbb{P}^1$ üzerinde matrisi $\begin{pmatrix} t^{-3} & f \\ 0 & t^3 \end{pmatrix}$ olan vektör demeti olsun. $100$ rastgele $f$ için, sonra $7^5$ tanesinin hepsi için parçalanma tiplerini hesaplayın. $\rho$, $0 \leq i, j \leq 2$ olan $(c_{j-i})$ matrisinin rankı olmak üzere, tipin $(3 - \rho, \rho - 3)$ olduğunu gösterin.
:::

::: exercise exr:cpsp-family {level=3}
$A = k[s]$ ve $\mathcal{E}$, $\mathbb{P}^1_A$ üzerinde geçiş matrisi $\begin{pmatrix} t^{-1} & s \\ 0 & t \end{pmatrix}$ olan yerel serbest demet olsun. $c \in k$ için $\mathcal{E}_c$, $\mathbb{P}^1_k$ üzerinde $s = c$ olan vektör demeti olsun.

1. Her $c$ için $\mathcal{E}_c$'nin parçalanma tipini bulun.
2. $H^0(\mathbb{P}^1_A, \mathcal{E}(-1))$ ve $H^1(\mathbb{P}^1_A, \mathcal{E}(-1))$ $A$-modüllerini hesaplayın. $i = 0, 1$ için $H^i(\mathbb{P}^1_A, \mathcal{E}(-1)) \otimes_A A/(s)$'yi $H^i(\mathbb{P}^1_k, \mathcal{E}_0(-1))$ ile karşılaştırın.
:::

::: exercise exr:cpsp-hypersurface-pairing {level=3}
$n \geq 2$, $Y = V_+(F) \subseteq \mathbb{P}^n_k$ derecesi $d$ olan bir hiperyüzey, $R = S/(F)$ ve $e = d - n - 1$ olsun.

1. Her $m$ için bir $H^{n-1}(\mathcal{O}_Y(m)) \cong \operatorname{Hom}_k(R_{e-m}, k)$ izomorfizması kurun.
2. $H^0(\mathcal{O}_Y(m)) \times H^{n-1}(\mathcal{O}_Y(e - m)) \to H^{n-1}(\mathcal{O}_Y(e)) \cong k$ çarpımının mükemmel olduğunu gösterin.
3. $n = 2$ için sayıların hangi simetrisi çıkar? Bunu bir kübik için @exr:cpsp-cubic ile kontrol edin.
:::

::: exercise exr:cpsp-general-line {level=4}
$d \geq 1$ olsun. $\mathbb{P}^2_k$ üzerinde $\mathcal{E}$, $\mathcal{O}(-d) \to \mathcal{O}^3$, $g \mapsto (gx_0^d, gx_1^d, gx_2^d)$'nin koçekirdeği olsun. Bir $L$ doğrusu için $(a_1, a_2)$, $\mathcal{E}|_L$'nin parçalanma tipi olsun.

1. $\mathcal{E}$'nin, rankı $2$ olan bir yerel serbest demet olduğunu ve $a_1 + a_2 = d$ ve $a_2 \geq 0$ olduğunu gösterin. $a_2$'nin, $L$ üzerinde $Ax_0^d + Bx_1^d + Cx_2^d = 0$ olan, $L$ üzerindeki formlardan oluşan sıfırdan farklı bir $(A, B, C)$ üçlüsünün en küçük derecesi olduğunu gösterin.
2. $L$, $u_0u_1u_2 = 0$ olmak üzere $u_0x_0 + u_1x_1 + u_2x_2 = 0$ doğrusu olsun. Tipin $(d, 0)$ olduğunu gösterin.
3. $k$'nin karakteristiği $0$ ve $u_0u_1u_2 \neq 0$ olsun. $a_2 = \lfloor d/2 \rfloor$ olduğunu gösterin. 1\. maddedeki gibi bir bağıntı için, $f = Ax_0^d$, $g = Bx_1^d$ ve $L$ üzerindeki $x, y$ koordinatlarıyla $W = f_xg_y - f_yg_x$ formunu kullanın.
4. $k$'nin karakteristiği $p$ ve $d = p$ ise tipler nelerdir?
:::

::: exercise exr:cpsp-lean {level=2 lean=true}
Lean 4'te şunu ispatlayın: $n + 1$ değişkenli, derecesi $m$ olan $\binom{m+n}{n}$ tek terimli vardır ve en üst derecedeki grupta, derecesi $-m - n - 1$ olan $\frac{1}{x^b}$ sınıfları da aynı sayıdadır.

```lean
import Mathlib.Data.Sym.Card
import Mathlib.Data.Finsupp.Multiset
import Mathlib.SetTheory.Cardinal.Finite

theorem card_monomials (n m : ℕ) :
    Nat.card {a : Fin (n + 1) → ℕ // ∑ i, a i = m} = (m + n).choose n := by
  sorry

theorem card_top_classes (n m : ℕ) :
    Nat.card {b : Fin (n + 1) → ℕ // (∀ i, 1 ≤ b i) ∧ ∑ i, b i = m + n + 1} =
      (m + n).choose n := by
  sorry
```
:::

## Konuşalım

1. Bu bölümün hangi sonuçları her halka üzerinde geçerlidir, hangileri bir cisim gerektirir, hangileri karakteristiğe bağlıdır?
2. $\mathbb{P}^1$ üzerindeki bir vektör demetinin parçalanma tipi, bir esas ideal bölgesi üzerindeki bir matrisin normal biçimi gibi, satır işlemleriyle bulunur. Aynı olan nedir, farklı olan nedir?
3. Sıfırdan farklı bir $H^i$ grubu çoğu zaman bir şeyin mümkün olmadığını söyler. Bu bölümün örneklerini toplayın.

Proje: programı, $\mathbb{P}^1$ üzerinde rankı $3$ olan ve matrisleri rastgele elemanlı üst üçgen matrisler olan vektör demetleriyle genişletin. Hangi parçalanma tiplerinin, ne sıklıkta geçtiğini bulun. En sık geçen tipi dereceyle karşılaştırın.
