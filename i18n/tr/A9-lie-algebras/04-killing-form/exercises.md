---
title: "Alıştırmalar"
source: content/A9-lie-algebras/04-killing-form/exercises.md
source_hash: "1cfa4586"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kill-b2 {level=1}
$\mathfrak{b}_2$ üzerinde $\operatorname{ad} E_{11}$, $\operatorname{ad} E_{22}$ ve $\operatorname{ad} E_{12}$'nin $E_{11}$, $E_{22}$, $E_{12}$ tabanındaki matrislerini yazın. $\kappa$'yı bunlardan hesaplayın ve @ex:kill-b2 ile karşılaştırın. $\operatorname{rad} \kappa = \operatorname{Rad} \mathfrak{b}_2$ midir?
:::

::: exercise exr:kill-heisenberg {level=1}
1. $\mathfrak{n}_3$ gibi, her nilpotent Lie cebiri üzerinde $\kappa = 0$ olduğunu gösterin.
2. $L$'nin $\mathbb{C}$ üzerindeki tabanı $t, u, v$ olsun ve $[t, u] = u$, $[t, v] = iv$ ve $[u, v] = 0$ olsun. $\kappa = 0$ olduğunu, ama $L$'nin nilpotent olmadığını gösterin.
:::

::: exercise exr:kill-so3 {level=1}
Parantezi vektörel çarpım olmak üzere $L = k^3$ olsun. $k$'nin karakteristiği $2$ değilken bu, $\mathfrak{so}_3$'tür. $u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$ eşitliğini kullanarak $\kappa(u, v) = -2\, u \cdot v$ olduğunu gösterin. $e_1, e_2, e_3$ tabanındaki determinantı bulun.
:::

::: exercise exr:kill-invariant {level=2}
$k$'nin karakteristiği $0$ olsun ve $(\ ,\ )$, $\mathfrak{sl}_2$ üzerinde herhangi bir değişmez çift doğrusal form olsun. Bunun, $c = \tfrac14(e, f)$ olmak üzere $c\kappa$ olduğunu gösterin. Demek ki simetriktir. $k^2$'nin iz formu için $c$'yi bulun.
:::

::: exercise exr:kill-perp {level=2}
$(\ ,\ )$, $L$ üzerinde dejenere olmayan, simetrik, değişmez bir çift doğrusal form olsun.

1. $[L, L]^{\perp} = Z(L)$ olduğunu gösterin. Bunu karakteristik $0$'da $\mathfrak{gl}_n$ üzerindeki $\operatorname{tr}(xy)$ için kontrol edin.
2. $U$, $\mathbb{C}$ üzerindeki $\mathfrak{sl}_2$'de $h$ ve $e$'nin gerdiği uzay olsun. $\kappa$ için $U^{\perp}$'yi bulun. Bu bir ideal midir?
:::

::: exercise exr:kill-sl-n {level=2}
Bu, @prop:kill-sl-n önermesinin 2. maddesinin $\mathbb{C}$ üzerinde ikinci bir ispatıdır.

1. Köşegen bir $x \in \mathfrak{sl}_n$ için $\operatorname{ad} x$'in özdeğerlerini bulun ve $\kappa(x, x) = 2n\operatorname{tr}(x^2)$ olduğunu gösterin.
2. Bunu, birbirinden farklı $n$ özdeğeri olan her $x \in \mathfrak{sl}_n$ için, sonra her $x$ için gösterin. Önermeyi çıkarın.
:::

::: exercise exr:kill-gl-n {level=2}
Karakteristiği $0$ olan, karakteristiği bir $p$ tek sayısı olan ve karakteristiği $2$ olan bir cisim üzerinde $\mathfrak{gl}_n$ üzerindeki $\kappa$'nın radikalini bulun. Ne zaman $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$'dır?
:::

::: exercise exr:kill-real-forms {level=2}
1. $n \ge 2$ olmak üzere $\mathfrak{sl}_n(\mathbb{R})$ üzerindeki $\kappa$'nın imzasının $(\tfrac12n(n + 1) - 1, \tfrac12n(n - 1))$ olduğunu gösterin.
2. $\mathfrak{sl}_2(\mathbb{R}) \not\cong \mathfrak{so}_3$ olduğunun ikinci bir ispatını verin: ikisinden yalnız birinin $2$ boyutlu bir alt cebiri vardır.
:::

::: exercise exr:kill-affine {level=2}
$k \subseteq \mathbb{C}$ olsun. $L$, sol üst köşesinde bir $a \in \mathfrak{sl}_2$ bloğu, $(1, 3)$ ve $(2, 3)$ yerlerinde bir $v \in k^2$ sütunu ve başka her yerde sıfırlar olan $3 \times 3$ matrislerin cebiri olsun. $x$ ve $y$'nin blokları $a$ ve $b$ iken $\kappa(x, y) = 5\operatorname{tr}(ab)$ olduğunu gösterin. $\operatorname{rad} \kappa = \operatorname{Rad} L$'nin boyutunun $2$ olduğunu ve $[L, L] = L$ olduğunu gösterin.
:::

::: exercise exr:kill-compute-sl3 {level=2 compute=true}
`StructureConstants` ve `Gram` Go fonksiyonlarını kullanarak $\mathfrak{sl}_3$ üzerindeki $\kappa$'nın @ex:kill-sl3 örneğindeki tabandaki matrisini bulun. Bunun $6\operatorname{tr}(xy)$ olduğunu ve determinantının $-5038848$ olduğunu kontrol edin. $2$, $3$ ve $5$ modülünde rankı nedir?
:::

::: exercise exr:kill-lean {level=2 lean=true}
Mathlib'de `killingForm K L`, $\kappa$'dır ve `LieAlgebra.derivedSeries K L 1`, $[L, L]$'dir. @cor:kill-solvable-killing sonucunu `LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero` ile ispatlayın.

```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  sorry
```
:::

::: exercise exr:kill-char-two {level=3}
$K$, karakteristiği $2$ olan bir cisim olsun. O zaman $\mathfrak{sl}_3$ üzerinde $\kappa = 0$'dır. $\mathfrak{sl}_3$'ün yarı basit olduğunu gösterin. İpucu: $x \neq 0$ değişmeli bir idealin içinde olsun. Bütün $y$'ler için $[x^2, y] = 0$ olduğunu, sonra $x^2 = 0$ olduğunu gösterin ve $x$'i bir eşlenik almayla $E_{12}$'ye taşıyın.
:::

::: exercise exr:kill-trace-lemma {level=3}
1. @lem:kill-trace-lemma lemmasını, $\operatorname{diag}(f(a_1), \dots, f(a_m))$'nin yerinde $y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$ ile ispatlayın.
2. Lemmanın, $\mathbb{C}$'nin bir $k$ alt cismi üzerindeki bir $V$ vektör uzayı için de geçerli olduğunu gösterin.
:::

::: exercise exr:kill-simple-ideals {level=3}
$L$, $k \subseteq \mathbb{C}$ üzerinde yarı basit olsun ve $S$, $L$'nin bütün basit ideallerinin toplamı olsun. @thm:kill-simple-ideals teoreminin ikinci bir ispatını verin: $S^{\perp} = 0$ olduğunu ve basit ideallerin toplamının direkt olduğunu gösterin.
:::

::: exercise exr:kill-classical {level=3}
Bu, @prop:kill-classical önermesinin sabitlerine $\mathbb{C}$ üzerinde ikinci bir yoldur.

1. $n \ge 3$ olmak üzere $\mathfrak{so}_n$'de $M_{ab} = E_{ba} - E_{ab}$ olsun. $\kappa(M_{12}, M_{12}) = -2(n - 2)$ olduğunu gösterin. İşaretlerden oluşan bir köşegen matrisle eşlenik alarak $\{a, b\} \neq \{c, d\}$ için $\kappa(M_{ab}, M_{cd}) = 0$ olduğunu gösterin. 1. maddeyi çıkarın.
2. $\mathfrak{sp}_{2n}$'de $x = \operatorname{diag}(t_1, \dots, t_n, -t_1, \dots, -t_n)$ olsun. $\kappa(x, x)$'i $\operatorname{ad} x$'in özdeğerlerinden bulun.
:::

::: exercise exr:kill-derivations-inner {level=3}
$L$, $k \subseteq \mathbb{C}$ üzerinde yarı basit olsun.

1. $D \in \operatorname{Der} L$ olsun. Bütün $x$'ler için $\kappa(d, x) = \operatorname{tr}(D \operatorname{ad} x)$ olan bir $d \in L$ olduğunu gösterin. $E = D - \operatorname{ad} d$ koyun ve bütün $x$ ve $y$'ler için $\kappa(Ex, y) = 0$ olduğunu gösterin. Demek ki $D = \operatorname{ad} d$'dir.
2. $L$, bir $M$ Lie cebirinin bir ideali olsun ve $C$, $[m, L] = 0$ olan $m \in M$'lerin kümesi olsun. $M = L \oplus C$ olduğunu gösterin.
:::

::: exercise exr:kill-char-poly {level=4 source=killing1888}
$L$'nin $\mathbb{C}$ üzerindeki boyutu $d$ olsun ve $\det(T - \operatorname{ad} x) = \sum_i c_i(x)T^{d - i}$ yazın. $L$ üzerindeki bir $P$ polinomu, bütün $x, y \in L$ için $\frac{d}{ds}P(x + s[y, x])$, $s = 0$'da $0$ olduğunda değişmezdir.

1. Her $c_i$'nin değişmez olduğunu ve $L = [L, L]$ olduğunda $c_2(x) = -\tfrac12\kappa(x, x)$ olduğunu gösterin.
2. $\mathfrak{sl}_3$ üzerinde $\det(T - x) = T^3 + pT - q$ olsun. $c_2 = 6p$, $c_4 = 9p^2$ ve $c_6 = 4p^3 + 27q^2$ olduğunu gösterin. $c_2$ ve $c_6$'nın cebirsel bağımsız olduğunu gösterin.
:::

::: exercise exr:kill-cartan-thesis {level=4 source=cartan1894}
$L \neq 0$, herhangi bir cisim üzerinde, $\kappa$'sı dejenere olmayan bir Lie cebiri olsun.

1. $L$'nin her $I$ ideali için $I \cap I^{\perp}$'nin değişmeli bir ideal olduğunu, dolayısıyla $0$ olduğunu gösterin.
2. Cartan'ın, $L$'nin basit ideallerin bir direkt toplamı olduğunu söyleyen teoremini ispatlayın.
3. Kısım 4.6 ile karşılaştırın. Oradaki hangi adım karakteristik $0$ gerektirir?
:::
