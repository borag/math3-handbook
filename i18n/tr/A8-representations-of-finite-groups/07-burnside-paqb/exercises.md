---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/exercises.md
source_hash: "d5027699"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bpq-golden {level=1}
$(1 + \sqrt 5)/2$'nin bir cebirsel tam sayı olduğunu, $\frac12$ ile $(1 + \sqrt 5)/4$'ün ise olmadığını gösterin.
:::

::: exercise exr:bpq-order-15 {level=1}
Dereceleri kullanarak, mertebesi $15$ olan bir grubun $15$ doğrusal karakteri olduğunu, dolayısıyla değişmeli olduğunu gösterin.
:::

::: exercise exr:bpq-order-8 {level=1}
Mertebesi $8$ olan ve değişmeli olmayan bir grubun indirgenemez karakterlerinin derecelerini @cor:bpq-order-p2 ile bulun ve bunları Bölüm 4'teki $D_4$ ve $Q_8$ tablolarıyla karşılaştırın.
:::

::: exercise exr:bpq-determinant {level=2}
@prop:bpq-module-criterion önermesinin 3. maddesinin 1. maddeyi gerektirdiğini, $\mathbb{Z}$ üzerindeki modüllerin teorisini kullanmadan ispatlayın. $m_1, \dots, m_r$, $M$'yi üretsin, $a_{ij} \in \mathbb{Z}$ olmak üzere $\alpha m_i = \sum_j a_{ij}m_j$ yazın ve $\alpha I - A$'nın determinantını kullanın.
:::

::: exercise exr:bpq-rational-root {level=2}
@prop:bpq-rational önermesinin 2. maddesini doğrudan ispatlayın. Rasyonel kökü en sade biçimde $a/b$ olarak yazın ve denklemi $b^n$ ile çarpın.
:::

::: exercise exr:bpq-order-p3 {level=2}
$G$, mertebesi $p^3$ olan ve değişmeli olmayan bir grup olsun. $|Z(G)| = p$ olduğunu gösterin. Sonra her $\chi \in \operatorname{Irr}(G)$ için $\chi(1)^2 \le [G : Z(G)]$ olduğunu gösterin ve @cor:bpq-center-degree ile her derecenin $1$ ya da $p$ olduğuna ikinci bir ispat verin.
:::

::: exercise exr:bpq-mobius {level=2}
@prop:bpq-primitive-sums önermesindeki $r_n(1)$'in, bir $p$ asalı için $p^2 \mid n$ ise $0$, $n$, $r$ farklı asalın çarpımı ise $(-1)^r$ olduğunu ispatlayın. Önce $\gcd(a, b) = 1$ olduğunda $r_{ab}(1) = r_a(1)r_b(1)$ olduğunu gösterin.
:::

::: exercise exr:bpq-pq {level=2}
$p < q$, $p \nmid q - 1$ olan asallar olsun. Mertebesi $pq$ olan her grubun değişmeli, dolayısıyla devirli olduğunu karakterlerle gösterin.
:::

::: exercise exr:bpq-half-sums {level=2}
$\varepsilon$ ve $\eta$ $n$. birim kökleri olsun. $(\varepsilon + \eta)/2$'nin ancak ve ancak $\eta = \pm\varepsilon$ ise bir cebirsel tam sayı olduğunu gösterin. Onu $\beta = (1 + \xi)/2$ olmak üzere $\eta\beta$ olarak yazın ve $\beta$'nın her yoldaşının $\mathbb{Z}[\beta]$'da olduğunu gösterin.
:::

::: exercise exr:bpq-frobenius-count {level=2}
$G$, tümleyeni $H$ ve çekirdeği $N$ olan bir Frobenius grubu olsun. $H$'nin $1$'den farklı hiçbir elemanının, $N$'nin $1$'den farklı hiçbir elemanıyla değişmeli olmadığını gösterin. Buradan $|H|$'nin $|N| - 1$'i böldüğünü çıkarın ve bunu $S_3$, $A_4$ ve $F_{20}$ için kontrol edin.
:::

::: exercise exr:bpq-compute {level=2 compute=true}
`examples/A8/algint` paketiyle $S_5$'in ve $\mathrm{GL}_2(\mathbb{F}_3)$'ün merkezî karakterlerini hesaplayın ve $1$'in sınıfı ile doğrusal karakterleri dışarıda bırakarak, tablolarının @thm:bpq-class-lemma teoreminin uygulandığı hücrelerini listeleyin. $S_5$'in $5$-devirlerinin sınıf toplamının, derecesi $6$ olan temsilde $4$ olarak etki ettiğini kontrol edin.
:::

::: exercise exr:bpq-lean {level=2 lean=true}
Mathlib @prop:bpq-character-values önermesini `Representation.isIntegral_character` olarak, @thm:bpq-ring teoremini `IsIntegral.add` ve `IsIntegral.mul` olarak ispatlar. $\chi(g)\chi(h) + \chi(gh)$'nin bir cebirsel tam sayı olduğunu gösterin.

```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) := by
  sorry
```
:::

::: lean exr:bpq-lean
:::

::: exercise exr:bpq-kronecker {level=3}
$c \in \mathbb{Q}[x]$ ve $\zeta = e^{2\pi i/n}$ olmak üzere $\alpha = c(\zeta)$ ve $\alpha \ne 0$ olsun. $n$ ile aralarında asal olan her $j$ için $c(\zeta^j)$'nin, mutlak değeri en çok $1$ olan bir cebirsel tam sayı olduğunu varsayın. $\alpha$'nın bir birim kökü olduğunu gösterin. $m \ge 1$ için $\prod_j (x - c(\zeta^j)^m)$ polinomlarını kullanın.
:::

::: exercise exr:bpq-class-center {level=3}
$\chi \in \operatorname{Irr}(G)$'nin çekirdeği $K$ olsun ve $C$, $\gcd(|C|, \chi(1)) = 1$ olan ve $g \in C$ için $\chi(g) \ne 0$ olan bir sınıf olsun. $gK$'nin $G/K$'nin merkezinde olduğunu gösterin. Buradan, değişmeli olmayan bir basit grupta $\chi \ne 1$, $g \ne 1$ ve $\gcd(|C|, \chi(1)) = 1$ olduğunda her zaman $\chi(g) = 0$ olduğunu çıkarın. Bunu $A_5$'in tablosunda kontrol edin.
:::

::: exercise exr:bpq-minimal-normal {level=3}
$G$'nin mertebesi $p^aq^b$ olsun ve $N$, $G$'nin bir minimal normal alt grubu olsun. $N$'nin değişmeli olduğunu, bir $p$-grubu ya da bir $q$-grubu olduğunu ve $N$'nin $1$'den farklı her elemanının mertebesinin asal olduğunu gösterin.
:::

::: exercise exr:bpq-frobenius-abelian {level=3}
$G$, değişmeli bir $H$ tümleyeni ve $N$ çekirdeği olan bir Frobenius grubu olsun. @thm:bpq-frobenius-kernel teoreminin her $\theta_\psi$'sinin doğrusal olduğunu, $\psi \mapsto \theta_\psi$'nin çarpımları koruduğunu ve $G/N \cong H$ olduğunu gösterin. $F_{20}$ için dört $\theta_\psi$'yi bulun.
:::

::: exercise exr:bpq-tate {level=4 source=serre1977}
@cor:bpq-center-degree sonucunu ispatlayın. $\rho$'nun karakteri, derecesi $d$ olan $\chi$ olsun ve $Z = Z(G)$ alın. $m \ge 1$ için $G^m$, $V^{\otimes m}$ üzerinde $\rho(g_1) \otimes \dots \otimes \rho(g_m)$ ile etki etsin. Bu temsilin indirgenemez olduğunu ve $z_1 \cdots z_m = 1$ olan $(z_1, \dots, z_m) \in Z^m$ elemanlarının alt grubunun birim dönüşüm olarak etki ettiğini gösterin; buradan, her $m$ için $d^m$'nin $[G : Z]^m|Z|$'yi böldüğünü çıkarın.
:::

::: exercise exr:bpq-matsuyama {level=4 source=matsuyama1973}
Bu alıştırma, [@goldschmidt1970] ve [@matsuyama1973] içindeki gibi, @thm:bpq-burnside teoreminin karakter kullanmayan bir ispatına başlar. $G$, mertebesi $p^aq^b$ olan ve çözülebilir olmayan gruplar arasında mertebesi en küçük olan bir grup olsun.

1. $G$'nin her has alt grubunun çözülebilir olduğunu ve $G$'nin basit olduğunu, değişmeli olmadığını ve $a, b \ge 1$ olduğunu gösterin.
2. $P$ ve $Q$, bir Sylow $p$-alt grubu ve bir Sylow $q$-alt grubu olsun. Küme olarak $G = PQ$ olduğunu gösterin.
3. $g \ne 1$ olan bir $g \in Z(Q)$ alın ve sınıfı $C$ olsun. $k \ge 1$ olmak üzere $|C| = p^k$ olduğunu ve $P$'nin eşleme ile $C$ üzerinde geçişli olarak etki ettiğini gösterin.
4. $G$'nin, $x \in P$ olan $xgx^{-1}$ eşlenikleri tarafından üretildiğini ve $C_G(g)$'nin, $Q$'yu içeren çözülebilir bir has alt grup olduğunu gösterin.

Makaleler sonra böyle bir grubun var olamayacağını gösterir.
:::
