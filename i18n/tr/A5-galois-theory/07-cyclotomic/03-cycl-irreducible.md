---
title: Rasyonel sayılar üzerinde indirgenemezlik
source: content/A5-galois-theory/07-cyclotomic/03-cycl-irreducible.md
source_hash: "2f14ecac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, bir $p$ asalı için $\Phi_p$ polinomunun indirgenemez olduğunu, bir kaydırmadan sonra Eisenstein ölçütüyle ispatladı (@prop:irrt-cyclotomic-prime). Aynı kaydırma asal kuvvetleri de çözer (@lem:rcc-prime-power). $n = 15$ için hiçbir $x \mapsto x + a$ kaydırması Eisenstein türünde bir polinom vermez ve A4 başka bir ispat vaat etmişti. İşte o ispat. Birçok asal modülünde, birer birer, indirgeme yapar ve her birinde Frobenius dönüşümünü kullanır.

::: theorem thm:cycl-irreducible (Siklotomik polinomlar indirgenemezdir)
Her $n \geq 1$ için $\Phi_n$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. Yani $\Phi_n$, her ilkel $n$. dereceden birim kökün minimal polinomudur ve $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ olur.
:::

::: lean thm:cycl-irreducible
:::

İspat üç adımdan oluşur. $\zeta$ ilkel bir $n$. dereceden birim kök ve $f$ onun $\mathbb{Q}$ üzerindeki minimal polinomu olsun. Birinci adım $f$'yi $\mathbb{Z}[x]$ içine koyar. İkinci adım, $p \nmid n$ olan her $p$ asalı için $\zeta^p$'nin $f$'nin bir kökü olduğunu gösterir. Üçüncü adım, bu tür $p$. kuvvetlerden oluşan bir zincirle her ilkel köke ulaşır.

::: proof
*Adım 1.* $\Phi_n(\zeta) = 0$ olduğundan $f$, $\mathbb{Q}[x]$ içinde $\Phi_n$'yi böler. $\Phi_n = fg$ yazın; burada $g \in \mathbb{Q}[x]$ monik bir polinomdur. @thm:cycl-integer-coeffs ve @prop:pring-irreducible-over-fraction-field gereğince, bir $a \in \mathbb{Q}$ için $\Phi_n = (af)(a^{-1}g)$ olur ve iki çarpan da $\mathbb{Z}[x]$ içindedir. $a$ ve $a^{-1}$ baş katsayıları tam sayıdır, bu yüzden $a = \pm 1$ ve $f, g \in \mathbb{Z}[x]$ olur.

*Adım 2.* $p \nmid n$ olan bir $p$ asalı alın. $f(\zeta^p) = 0$ olduğunu gösteririz. Olmadığını varsayın. $\zeta^p$ ilkel bir $n$. dereceden kök olduğundan $\Phi_n = fg$ polinomunun köküdür ve $g(\zeta^p) = 0$ olur. O zaman $\zeta$, $g(x^p)$ polinomunun bir köküdür, yani $f$ polinomu $g(x^p)$'yi böler. $f$ monik olduğundan bölüm $\mathbb{Z}[x]$ içindedir.

$p$ modülünde indirgeyin ve $h$ polinomunun $\mathbb{F}_p[x]$ içindeki görüntüsünü $\bar h$ ile yazın. $\bar g = \sum c_i x^i$ için Frobenius dönüşümü (@prop:idom-frobenius-hom) ve $c_i^p = c_i$ eşitliği (@cor:idom-fermat) şunu verir:
$$ \bar g(x)^p = \sum c_i^p x^{ip} = \bar g(x^p) . $$
Demek ki $\bar f$, $\bar g^p$ polinomunu böler. $h$, derecesi $\deg f \geq 1$ olan $\bar f$ polinomunun indirgenemez bir çarpanı olsun. O zaman $h$, $\bar g$ polinomunu böler. Bu yüzden $h^2$, $\bar f\bar g = \bar\Phi_n$ polinomunu böler ve $\bar\Phi_n$ de $\mathbb{F}_p[x]$ içinde $x^n - 1$ polinomunu böler. @lem:irrt-squarefree gereğince $h$, $nx^{n-1}$ türevini böler. Ama $\mathbb{F}_p$ içinde $n \neq 0$ olduğundan $nx^{n-1}$ polinomunun tek indirgenemez çarpanı $x$'tir ve $x$, $x^n - 1$ polinomunu bölmez. Bu bir çelişkidir.

*Adım 3.* $\zeta^a$, $\gcd(a, n) = 1$ olan herhangi bir ilkel $n$. dereceden kök olsun. $a = p_1 p_2 \cdots p_r$ yazın; bu, hiçbiri $n$'yi bölmeyen asalların çarpımıdır. Adım 2'ye göre $\zeta^{p_1}$, $f$'nin bir köküdür. O, minimal polinomu $f$ olan ilkel bir $n$. dereceden köktür, bu yüzden Adım 2 ona da uygulanır ve $\zeta^{p_1p_2}$, $f$'nin bir köküdür. $r$ adım sonra $\zeta^a$, $f$'nin bir köküdür. Böylece $f$, $\Phi_n$'nin $\varphi(n)$ kökünün hepsine sahiptir ve $f = \Phi_n$ olur.
:::

İspat, $\Phi_n$'nin kendisini hiçbir zaman bir $p$ modülünde indirgenemez bir polinoma indirgemez. İndirgeyemezdi de, çünkü bazı $\Phi_n$ polinomları her asal modülünde çarpanlarına ayrılır.

::: pitfall pit:cycl-mod-p-test (p modülündeki test burada uygulanmaz)
@thm:irrt-mod-p teoremindeki test, ilkel bir $f \in \mathbb{Z}[x]$ polinomu, baş katsayısını bölmeyen bir asal modülünde indirgenemezse, $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlar. $\Phi_8 = x^4 + 1$ için böyle bir asal yoktur, çünkü $x^4 + 1$ her asal modülünde çarpanlarına ayrılır (@exr:ffld-x4-plus-1). Yukarıdaki ispat her asalla ilgili başka türden bir olgu kullanır: Frobenius dönüşümü $\zeta$'yı $\zeta^p$'ye götürür.
:::

::: example ex:cycl-phi15 (On beşinci köklerin cismi)
Teoreme göre $\Phi_{15}$ indirgenemezdir, derecesi $\varphi(15) = 8$'dir ve $[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}] = 8$ olur. Bu cisim $\zeta_{15}^5 = \zeta_3$ ve $\zeta_{15}^3 = \zeta_5$ elemanlarını içerir, dolayısıyla derecesi 2 olan $\mathbb{Q}(\zeta_3)$ cismini ve derecesi 4 olan $\mathbb{Q}(\zeta_5)$ cismini içerir. Tersine, $2 \cdot 5 - 3 \cdot 3 = 1$ olduğundan $\zeta_{15} = \zeta_{15}^{10}\zeta_{15}^{-9} = \zeta_3^2\zeta_5^{-3}$ olur. Böylece $\mathbb{Q}(\zeta_{15})$, $\mathbb{Q}(\zeta_3)\mathbb{Q}(\zeta_5)$ bileşik cismidir ve $8 = 2 \cdot 4$ derecesi, derecelerin çarpımıdır.
:::

::: check chk:cycl-irreducible
1. $\zeta_{12}$'nin $\mathbb{Q}$ üzerindeki derecesi kaçtır? $\zeta_{20}$'nin derecesi kaçtır?
2. Adım 2'de, $\zeta^p$'nin $f$'nin bir kökü olduğunu bildiğimizde, neden $\zeta$ ile aynı minimal polinoma sahip olur?
3. İspat $p \nmid n$ koşulunu nerede kullanır?
:::
