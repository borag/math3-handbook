---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/06-class-group/exercises.md
source_hash: "bb341c75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fcls-minus-7 {level=1}
$\mathbb{Q}(\sqrt{-7})$'nin sınıf sayısının $1$ olduğunu gösterin.
:::

::: exercise exr:fcls-minus-6 {level=1}
$\mathbb{Q}(\sqrt{-6})$'nın sınıf sayısının $2$ olduğunu gösterin. İspatın her iki yarısını da verin.
:::

::: exercise exr:fcls-minus-two {level=1}
@thm:fcls-cubes teoreminden, $x^2 + 2 = y^3$'ün tam sayı çözümlerinin yalnızca $(\pm5, 3)$ olduğunu çıkarın. İspatı @prop:dio-mordell-minus-two önermesinin ispatıyla karşılaştırın.
:::

::: exercise exr:fcls-minus-163 {level=1}
$K = \mathbb{Q}(\sqrt{-163})$ için $M_K < 9$ olduğunu ve $h_K = 1$ olduğunu gösterin.
:::

::: exercise exr:fcls-generators {level=2}
@prop:fcls-generators önermesini ispatlayın.
:::

::: exercise exr:fcls-minus-21 {level=2}
$\mathbb{Q}(\sqrt{-21})$'in sınıf grubunun $\mathbb{Z}/2 \times \mathbb{Z}/2$ olduğunu gösterin.
:::

::: exercise exr:fcls-minus-47 {level=2}
$K = \mathbb{Q}(\sqrt{-47})$ ve $\omega = \frac12(1 + \sqrt{-47})$ olsun. $\omega$ ve $4 + \omega$ sayılarını kullanarak $\operatorname{Cl}(K)$'nin mertebesi $5$ olan devirli bir grup olduğunu gösterin.
:::

::: exercise exr:fcls-minus-146 {level=2}
$\mathbb{Q}(\sqrt{-146})$ cisminin sınıf sayısı $16$'dır. $x^2 + 146 = y^3$'ün bütün tam sayı çözümlerini bulun.
:::

::: exercise exr:fcls-cbrt-2 {level=2}
$\mathbb{Q}(\sqrt[3]{2})$'nin sınıf sayısının $1$ olduğunu gösterin.
:::

::: exercise exr:fcls-sqrt-82 {level=2}
$K = \mathbb{Q}(\sqrt{82})$ ve $\mathfrak{p}_3 = (3, 1 + \sqrt{82})$ olsun.

1. $1 + \sqrt{82}$ ve $10 + \sqrt{82}$ sayılarını kullanarak $[\mathfrak{p}_3]$'ün $\operatorname{Cl}(K)$'yi ürettiğini ve $[\mathfrak{p}_3]^4 = 1$ olduğunu gösterin.
2. $9 + \sqrt{82}$ birimini ve @lem:fcls-real-generator lemmasını kullanarak $[\mathfrak{p}_3]$'ün mertebesinin $4$ olduğunu gösterin.
3. $\pm9$ normu için hiçbir denklik neden 2. maddeyi ispatlayamaz?
:::

::: exercise exr:fcls-hurwitz {level=3}
@lem:fcls-hurwitz lemmasını, @eq:fcls-hurwitz-constant içindeki $T$ değeriyle ispatlayın.
:::

::: exercise exr:fcls-all-principal {level=3}
@cor:fcls-all-principal sonucunu ispatlayın. $\operatorname{Cl}(K)$'yi devirli grupların bir çarpımı olarak yazın ve her çarpan için bir kök alın.
:::

::: exercise exr:fcls-fails-26 {level=3}
$d = 26 = 3 \cdot 3^2 - 1$ olsun.

1. $x^2 + 26 = y^3$'ün @eq:fcls-cubes-solution ile verilen çözümlerini hesaplayın.
2. $(1, 3)$ çifti bir başka çözümdür. @thm:fcls-cubes teoreminin hangi varsayımı geçersizdir ve ispatın hangi cümlesi bu çift için yanlıştır?
3. $d > 1$ karesiz ve $d \not\equiv 3 \pmod 4$ olsun. $x^2 + d = y^3$'ün @eq:fcls-cubes-solution ile verilmeyen her tam sayı çözümünün, $\operatorname{Cl}(\mathbb{Q}(\sqrt{-d}))$'de mertebesi $3$ olan bir sınıf verdiğini gösterin.
:::

::: exercise exr:fcls-zeta-11 {level=3}
$\zeta = \zeta_{11}$ ile $K = \mathbb{Q}(\zeta)$ olsun. Minkowski sınırı $58.96\ldots$'dır.

1. Normu en çok $58$ olan asalların $(1 - \zeta)$ ve $23$'ün üstündeki on asal olduğunu gösterin.
2. $1 + \zeta + \zeta^3$'ün normunun $23$ olduğunu gösterin.
3. $h_K = 1$ olduğunu gösterin.
:::

::: exercise exr:fcls-nagell {level=3 source=nagell1922}
$m \geq 2$ olsun, $D = 2^{m+2} - 1$ karesiz olsun ve $K = \mathbb{Q}(\sqrt{-D})$ olsun.

1. $\alpha = \frac12(1 + \sqrt{-D})$'nin, $K$'nin normu $2^m$ olan bir tam sayısı olduğunu ve $2$'nin üstündeki bir $\mathfrak{p}$ asalı için $(\alpha) = \mathfrak{p}^m$ olduğunu gösterin.
2. $[\mathfrak{p}]$'nin $\operatorname{Cl}(K)$'deki mertebesinin $m$ olduğunu gösterin.
3. $m = 2, 3, 5$ için cisimlerin sınıf sayılarına bir alt sınır okuyun ve bunları doğru değerlerle, yani $2$, $3$, $5$ ile karşılaştırın.
:::

::: exercise exr:fcls-cohen-lenstra {level=4 source=cohenlenstra1984}
Cohen ve Lenstra'nın sanısına göre, tek sayı olan bir $p$ asalı için, $\lvert d_K\rvert$'ye göre sıralanan sanal kuadratik cisimler içinde $p \mid h_K$ olanların payı şu sayıya yakınsar:
$$ c_p = 1 - \prod_{k=1}^\infty\Bigl( 1 - \frac{1}{p^k} \Bigr) . $$
Bunun hiçbir durumu ispatlanmamıştır.

1. $\frac1p < c_p < \frac{1}{p - 1}$ olduğunu gösterin ve $c_3$, $c_5$ ve $c_7$'yi üç ondalık basamağa kadar hesaplayın.
2. $\lvert d_K\rvert < 10^3$ ve $\lvert d_K\rvert < 10^4$ için asıl payları hesaplayın ve karşılaştırın.
3. $2$ asalının dışarıda bırakılmasının bir nedeni vardır. Bir $K$ sanal kuadratik cismi için, $d_K$'yi en az iki asal sayı bölüyorsa $h_K$'nin çift sayı olduğunu gösterin.
:::

::: exercise exr:fcls-compute {level=2 compute=true}
@alg:fcls-class-group için bir program yazın. Karesiz $d$ ve $\lvert d\rvert \leq 200$ olan bütün $\mathbb{Q}(\sqrt d)$ kuadratik cisimlerinin sınıf gruplarını hesaplayın. Gruplardan hangileri devirli değildir? Mertebeleri ikinci bir yolla kontrol edin.
:::

::: exercise exr:fcls-lean {level=2 lean=true}
$\mathbb{Z}[\sqrt{-5}]$'in $(2, 1 + \sqrt{-5})$ idealinin esas olmadığını Lean'de ispatlayın. Mathlib'de halka `ℤ√(-5)`'tir, bir eleman bir tam sayı çiftidir ve `Zsqrtd.norm_mul` normun çarpımsal olduğunu söyler.

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.RingTheory.PrincipalIdealDomain

example : ¬ (Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}).IsPrincipal := by
  sorry
```
:::
