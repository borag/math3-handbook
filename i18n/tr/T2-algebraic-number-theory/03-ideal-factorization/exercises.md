---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/03-ideal-factorization/exercises.md
source_hash: "cab4f8fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:idfn-norm-three {level=1}
$\mathbb{Z}[\sqrt{-5}]$ içinde $\mathfrak{p}_3 = (3, 1 + \sqrt{-5})$ olsun. Normunun $3$ olduğunu gösterin. $\mathfrak{p}_3^2$'nin Hermite normal biçimini ve bu idealin bir üretecini bulun.
:::

::: exercise exr:idfn-minus-six {level=1}
$\mathbb{Z}[\sqrt{-6}]$ içinde $\mathfrak{a} = (2, \sqrt{-6})$ ve $\mathfrak{b} = (3, \sqrt{-6})$ olsun.

1. $\mathfrak{a}^2 = (2)$ olduğunu ve $\mathfrak{a}$'nın esas olmadığını gösterin.
2. $6 = 2 \cdot 3 = -(\sqrt{-6})^2$ iki ayrılışını açıklamak için $\mathfrak{a}$ ve $\mathfrak{b}$'yi kullanın.
:::

::: exercise exr:idfn-prime-norm {level=1}
$\mathcal{O}_K$'nin normu bir asal sayı olan bir idealinin bir asal ideal olduğunu gösterin. $K$'nin her asalının normu bir asal sayı mıdır?
:::

::: exercise exr:idfn-gauss-four {level=1}
$\mathbb{Z}[i]$ içinde normu $4$ olan bütün idealleri ve normu $5$ olan bütün idealleri bulun.
:::

::: exercise exr:idfn-primes {level=2}
@prop:idfn-primes önermesini ispatlayın. @exr:nfld-infinitely-many-primes alıştırmasını kullanabilirsiniz.
:::

::: exercise exr:idfn-norm-inside {level=2}
$\mathcal{O}_K$'nin sıfırdan farklı her $\mathfrak{a}$ ideali için $\operatorname{N}\mathfrak{a} \in \mathfrak{a}$ olduğunu gösterin. $\operatorname{N}\mathfrak{a}$ her zaman $\mathfrak{a}$'daki en küçük pozitif tam sayı mıdır?
:::

::: exercise exr:idfn-finite {level=2}
@prop:idfn-finite önermesini @exr:idfn-norm-inside ile ispatlayın.
:::

::: exercise exr:idfn-pid-gcd {level=2}
$R$ bir esas ideal bölgesi olsun ve $a, b \in R$ ile $(a, b) = (g)$ olsun.

1. $g$'nin $a$ ile $b$'nin bir en büyük ortak böleni olduğunu ve $r, s \in R$ ile $g = ra + sb$ olduğunu gösterin.
2. $\mathbb{Z}[\sqrt{-5}]$ içinde $2$ ile $1 + \sqrt{-5}$'in en büyük ortak böleninin $1$ olduğunu, ama $1$'in $2r + (1 + \sqrt{-5})s$ biçiminde olmadığını gösterin.
:::

::: exercise exr:idfn-prime-to-six {level=2}
$\mathbb{Z}[\sqrt{-5}]$'in, $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$'in sınıfında olan ve normu $6$ ile aralarında asal olan bir idealini bulun. Hangi $\lambda \in \mathbb{Q}(\sqrt{-5})$, $\mathfrak{p}_2$'yi ona götürür?
:::

::: exercise exr:idfn-minus-13 {level=2}
$y^2 + 13 = x^3$'ün tam sayı çözümlerinin yalnızca $(17, 70)$ ve $(17, -70)$ olduğunu gösterin. $\operatorname{Cl}(\mathbb{Q}(\sqrt{-13}))$'ün mertebesinin $2$ olduğunu kullanın (@prop:idfn-class-26).
:::

::: exercise exr:idfn-units-modulo {level=3}
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun.

1. $\mathcal{O}_K/\mathfrak{a}$'nın $\operatorname{N}\mathfrak{a}\prod_{\mathfrak{p} \mid \mathfrak{a}}\bigl(1 - \frac{1}{\operatorname{N}\mathfrak{p}}\bigr)$ birimi olduğunu gösterin.
2. Euler'in $a^{\varphi(m)} \equiv 1 \pmod m$ teoreminin idealler için benzerini ifade edin.
3. $\mathbb{Z}[\sqrt{-5}]/(6)$'nın kaç birimi vardır?
:::

::: exercise exr:idfn-class-prime-to {level=3}
$\mathfrak{b}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. $\operatorname{Cl}(K)$'nin her sınıfının, $\mathcal{O}_K$'nin $\mathfrak{b}$ ile aralarında asal bir idealini içerdiğini gösterin.
:::

::: exercise exr:idfn-minus-14 {level=3}
$81 = 3^4 = (5 + 2\sqrt{-14})(5 - 2\sqrt{-14})$ olan $\mathbb{Z}[\sqrt{-14}]$ halkasında çalışın.

1. $3$ ve $5 \pm 2\sqrt{-14}$'ün indirgenemez olduğunu gösterin. Demek ki $81$'in uzunlukları $4$ ve $2$ olan ayrılışları vardır.
2. $\mathfrak{p} = (3, 1 + \sqrt{-14})$ olsun. $\mathfrak{p}^4 = (5 + 2\sqrt{-14})$ olduğunu gösterin ve $[\mathfrak{p}]$'nin mertebesini bulun.
:::

::: exercise exr:idfn-extension {level=3}
@lem:idfn-extension lemmasını ispatlayın. İpucu: $x \in \mathfrak{a}\mathcal{O}_L \cap K$ için $x\mathfrak{a}^{-1}$'e bakın.
:::

::: exercise exr:idfn-gcd {level=3}
$a, b \in \mathcal{O}_K$, ikisi birden $0$ olmasın ve $(a, b)$ idealinin bir kuvvetinin esas olduğunu varsayın. $\operatorname{Cl}(K)$ sonlu olduğunda bu, bütün $a, b$ için böyledir.

1. $g$, $\mathcal{O}_L$ içinde $a$ ve $b$'yi bölecek ve $g = ra + sb$ olacak biçimde bir $L \supseteq K$ sayı cismi ve $g, r, s \in \mathcal{O}_L$ olduğunu gösterin.
2. $a$ ve $b$'nin $\mathcal{O}_L$ içindeki her ortak böleninin $g$'yi böldüğünü gösterin.
3. $a = 2$, $b = 1 + \sqrt{-5}$ ve $g = \sqrt 2$ için $r$ ve $s$'yi bulun.
:::

::: exercise exr:idfn-carlitz-converse {level=4 source=carlitz1960}
$\operatorname{Cl}(K)$'nin her sınıfının $K$'nin bir asalını içerdiğini varsayın.

1. $c \in \operatorname{Cl}(K)$'nin mertebesi sonlu ve $m \geq 3$ olsun. $c$'deki bir asalı ve $c^{-1}$'deki bir asalı kullanarak, uzunlukları $2$ ve $m$ olan ayrılışları bulunan bir tam sayı bulun.
2. $\operatorname{Cl}(K)$'nin, hepsi $c^2 = 1$'i sağlayan ikiden çok elemanı olsun. Uzunlukları $2$ ve $3$ olan ayrılışları bulunan bir tam sayı bulun.
3. Sonlu $\operatorname{Cl}(K)$ için şu sonuca varın: $\mathcal{O}_K$ bir yarı faktöriyel bölge ise $\operatorname{Cl}(K)$'nin en çok iki elemanı vardır.
4. $\mathbb{Z}[\sqrt{-26}]$ içinde uzunlukları $2$ ve $6$ olan ayrılışları bulunan bir rasyonel tam sayı bulun.
:::

::: exercise exr:idfn-compute {level=2 compute=true}
Sanal kuadratik cisimlerin idealleri için bir program yazın. $\mathbb{Q}(\sqrt{-23})$'ün tam sayılar halkasında normu en çok $50$ olan bütün idealleri bulun ve onları sınıflara ayırın. Kaç sınıf vardır ve her birinde kaç ideal vardır? Hangi $m \leq 50$ sayıları ideallerin normudur da elemanların normu değildir?
:::

::: exercise exr:idfn-lean {level=2 lean=true}
$a = x + yi$ için, $\mathbb{Z}[i]$'nin $(a)$ idealinin normunun $x^2 + y^2$ olduğunu ispatlayın. Kütüphanede bir esas idealin normu için `Ideal.absNorm_span_singleton`, bir tabandaki determinant olarak norm için ise `Algebra.norm_eq_matrix_det` vardır. $1, i$ tabanı verilmiştir.

```lean
import Mathlib.RingTheory.Ideal.Norm.AbsNorm
import Mathlib.NumberTheory.Zsqrtd.GaussianInt
import Mathlib.RingTheory.DedekindDomain.PID

/-- The basis `1, i` of the Gaussian integers. -/
noncomputable def basisOneI : Module.Basis (Fin 2) ℤ GaussianInt :=
  .ofEquivFun
    { toFun := fun z => ![z.re, z.im]
      invFun := fun v => ⟨v 0, v 1⟩
      map_add' := fun x y => by ext i; fin_cases i <;> simp
      map_smul' := fun c x => by ext i; fin_cases i <;> simp
      left_inv := fun x => by simp
      right_inv := fun v => by ext i; fin_cases i <;> simp }

example (a : GaussianInt) :
    Ideal.absNorm (Ideal.span {a}) = (a.re ^ 2 + a.im ^ 2).natAbs := by
  sorry
```
:::
