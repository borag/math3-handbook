---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/09-hilbert-samuel/exercises.md
source_hash: "3925ebfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hsam-plane {level=1}
$k[x, y]$'nin Hilbert fonksiyonunun $n + 1$ olduğunu gösterin ve Hilbert polinomunu ve Hilbert serisini bulun. Aynısını $k[x, y]$'nin $(x, y)$ ideali için, dereceli bir modül olarak yapın.
:::

::: exercise exr:hsam-two-lines {level=1}
$k[x, y]/(xy)$'nin Hilbert serisinin $(1 + t)/(1 - t)$ olduğunu gösterin. Hilbert fonksiyonu Hilbert polinomundan hangi $n$'lerde farklıdır?
:::

::: exercise exr:hsam-extra-point {level=1}
$k[x, y]/(x^2, xy)$'nin Hilbert fonksiyonunun $1, 2, 1, 1$ ve sonra her derecede $1$ olduğunu gösterin. $k[x, y]$'nin, bölüm halkasının fonksiyonu $1, 2, 2, 1, 1, \dots$ olan bir homojen idealini bulun.
:::

::: exercise exr:hsam-cone {level=2}
$k[x, y, z]/(xz - y^2)$'nin Hilbert fonksiyonunun $2n + 1$ olduğunu, @eq:hsam-cone-basis dışında iki yolla ispatlayın: $xz - y^2$ ile çarpmanın tam dizisiyle ve $(y^2)$ için @eq:hsam-numerator özyinelemesiyle. İkincisi için, $(xz - y^2)$'ye ve $(y^2)$'ye göre bölüm halkalarının fonksiyonunun neden aynı olduğunu söyleyin.
:::

::: exercise exr:hsam-node-cusp {level=2}
$A$, düğümün ya da sivri noktanın orijindeki yerel halkası olsun.

1. @lem:hsam-lowest-form olmadan, $n \ge 1$ için $\mathfrak{m}^n = (x^n, x^{n - 1}y)$ olduğunu gösterin.
2. $n \ge 1$ için $\ell(\mathfrak{m}^n/\mathfrak{m}^{n + 1}) = 2$ olduğunu gösterin ve $n \ge 1$ için $\ell(A/\mathfrak{m}^n) = 2n - 1$ olduğunu çıkarın.
:::

::: exercise exr:hsam-independent {level=2}
@prop:hsam-independent önermesini ispatlayın ve iki soruyu daha yanıtlayın.

1. Baş katsayıları pozitif olan ve büyük $n$ için $F(n) \le G(n)$ olan $F, G \in \mathbb{Q}[n]$ polinomları için $\deg F \le \deg G$ olduğunu gösterin. Bununla önermeyi ispatlayın.
2. $k[x, y]_{(x, y)}$ içinde $\mathfrak{q} = (x^2, y^2)$ olsun. $\mathfrak{m}^N \subseteq \mathfrak{q}$ olan en küçük $N$'yi bulun.
3. Bu $\mathfrak{q}$ için $\ell(A/\mathfrak{q}^n)$'yi hesaplayın. $\chi_{\mathfrak{q}, A}$ ile $\chi_{\mathfrak{m}, A}$'nın baş katsayısı aynı mıdır?
:::

::: exercise exr:hsam-d-le-delta {level=2}
@prop:hsam-d-le-delta önermesini Hilbert teoremi olmadan doğrudan ispatlayın. $r$ eleman $\mathfrak{q}$ tanım idealini üretsin. $\ell(\mathfrak{q}^i/\mathfrak{q}^{i + 1})$'i, $\ell(A/\mathfrak{q})$ çarpı derecesi $i$ olan tek terimlilerin sayısıyla sınırlayın ve toplayın.
:::

::: exercise exr:hsam-cone-parameters {level=2}
$A$, $xz = y^2$ konisinin orijindeki yerel halkası olsun.

1. $(x, z)$'nin bir parametre sistemi olduğunu, $(x, y)$'nin ise olmadığını gösterin.
2. $\mathfrak{q} = (x, z)$'nin $n \ge 1$ için $\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$ eşitliğini sağladığını gösterin ve $e(\mathfrak{q}, A) = e(A)$ olduğunu çıkarın.
:::

::: exercise exr:hsam-powers {level=2}
$\mathfrak{q}$, $A$'nın bir tanım ideali, $d = \dim A$ ve $a \ge 1$ olsun. $e(\mathfrak{q}^a, M) = a^d e(\mathfrak{q}, M)$ olduğunu ispatlayın. $\mathfrak{m}^N \subseteq \mathfrak{q}$ ise $e(\mathfrak{q}, A) \le N^d e(A)$ olduğunu çıkarın.
:::

::: exercise exr:hsam-hilbert {level=3}
@thm:hsam-hilbert teoremini serisiz, ikinci bir yolla ispatlayın. $H_M$'nin büyük $n$ için derecesi en çok $r - 1$ olan bir polinom olduğunu göstermek için @eq:hsam-difference eşitliğini ve üreteçlerin $r$ sayısı üzerinde tümevarımı kullanın. İspat, üreteçlerin derecesinin $1$ olduğunu nerede kullanır? $x$'in derecesi $1$ ve $y$'nin derecesi $2$ olan $k[x, y]$ için doğru olan nedir?
:::

::: exercise exr:hsam-dim-le-d {level=3}
@prop:hsam-dim-le-d önermesini, $d(A) = 1$ olan bir $A$ tamlık bölgesi için her adımı yazarak ispatlayın; böylece asalların yalnızca $0$ ve $\mathfrak{m}$ olduğu ortaya çıksın. Sonra genel bir $A$ için tümevarım adımını verin. $x$'e bölmeden önce neden $A/\mathfrak{p}_0$'a geçmek gerekir?
:::

::: exercise exr:hsam-dimension {level=3}
@thm:hsam-dimension teoremini @prop:hsam-d-le-delta, @prop:hsam-dim-le-d ve @thm:kpit-converse sonuçlarından ispatlayın. Sonra teoremin @thm:kpit-height sonucunu geri verdiğini gösterin: bir $B$ Noether halkasının bir $\mathfrak{p}$ asalı, $n$ üreteci olan bir ideal üzerinde minimal ise $\operatorname{ht}(\mathfrak{p}) \le n$ olur.
:::

::: exercise exr:hsam-order {level=3}
$f \in k[x, y]$, mertebesi $s \ge 1$ olan, sıfırdan farklı bir polinom, $R = k[x, y]_{(x, y)}$ ve $A = R/(f)$ olsun. $e(A) = s$ olduğunu ilişkili dereceli halka olmadan ispatlayın. $n \ge s$ için $f$ ile çarpmanın
$$ 0 \longrightarrow R/\mathfrak{M}^{n - s} \longrightarrow R/\mathfrak{M}^n \longrightarrow A/\mathfrak{m}^n \longrightarrow 0 , $$
tam dizisini verdiğini gösterin ve uzunlukları hesaplayın.
:::

::: exercise exr:hsam-associativity {level=3}
$A$'nın boyutu $d$, $\mathfrak{q}$ bir tanım ideali ve $M$ sonlu üreteçli bir $A$-modülü olsun. $\mathfrak{p}$, $\dim A/\mathfrak{p} = d$ olan sonlu sayıdaki asalı dolaşmak üzere şunu ispatlayın:
$$ e(\mathfrak{q}, M) = \sum_{\mathfrak{p}} \ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})\, e(\mathfrak{q}, A/\mathfrak{p}) , $$
@prop:pdec-ass-finite önermesindeki zinciri kullanın. Formülü orijinde $k[x, y]/(x^2 y)$ üzerinde test edin.
:::

::: exercise exr:hsam-samuel-theory {level=4 source=samuel1951}
Samuel, kesişim teorisini $e(\mathfrak{q}, A)$ sayıları üzerine kurdu. Bir tanım idealini, parametre sistemlerinin ürettiği ideallerle nasıl karşılaştırdığını okuyun. $k$ sonsuz olsun. Kendi bulduğunuz bir örnekle ve sonra genel olarak düzlem eğrilerinin yerel halkaları için, bir $u$ parametresinin $e((u), A) = e(A)$ eşitliğini sağladığını gösterin.
:::

::: exercise exr:hsam-serre {level=4 source=serre1965}
A10'dan Koszul kompleksini bilen okur için. $x_1, \dots, x_d$ bir parametre sistemi, $\mathfrak{q}$ onun ideali ve $H_i$, $x_1, \dots, x_d$'nin $M$ üzerindeki Koszul kompleksinin homolojisi olsun. Serre, $e(\mathfrak{q}, M) = \sum_i (-1)^i \ell(H_i)$ olduğunu gösterir. Bunu $d = 1$ için ispatlayın. Sonra genel ispatı okuyun ve Artin-Rees lemmasının nerede devreye girdiğini bulun.
:::

::: exercise exr:hsam-compute {level=2 compute=true}
$k[x, y, z, w]$'nin $xz - y^2$, $xw - yz$, $yw - z^2$ minörleri modülünde Hilbert fonksiyonunu $6$. dereceye kadar, $6$ dahil, hesaplayın ve $3n + 1$ ile karşılaştırarak kontrol edin. Bunu bir kez doğrusal cebirle yapın: $n$. derecede, minörlerin derecesi $n - 2$ olan tek terimlilerle çarpımlarının rankını bulun. Bir kez de $(y^2, yz, z^2)$ için @alg:hsam-monomial algoritmasıyla yapın.
:::

::: exercise exr:hsam-lean {level=2 lean=true}
$p(t)/(1 - t)^d$ serisinin katsayıları büyük $n$ için tek bir polinomla çakışır. Bunu Lean'de, `invOneSubPow F d`'nin $1/(1 - t)^d$ yerine geçtiği Mathlib ile ispatlayın.

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  sorry
```
:::

::: lean exr:hsam-lean
:::
