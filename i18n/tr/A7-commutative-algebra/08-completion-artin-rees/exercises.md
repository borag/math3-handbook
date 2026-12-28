---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/08-completion-artin-rees/exercises.md
source_hash: "386f21f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:acmp-roots {level=1}
$x^2 \equiv -1$'in $5$, $25$ ve $125$ modülündeki bütün çözümlerini bulun ve bunları bir ağaç olarak çizin. Neden her düzeyde iki tane vardır?
:::

::: exercise exr:acmp-geometric {level=1}
$1 - x$'in $k[[x]]$'in tersinir bir elemanı olduğunu gösterin ve tersini verin. Sonra $1 - 2x$'in tersini bulun.
:::

::: exercise exr:acmp-six {level=1}
$\mathbb{Z}$ içinde $\bigcap_{n \ge 0} (6)^n = 0$ olduğunu, önce sayıların büyüklüğüyle, sonra @thm:acmp-krull-intersection ile gösterin.
:::

::: exercise exr:acmp-kx {level=2}
@prop:acmp-power-series önermesini $(x)$'te $k[x]$ için eksiksiz ispatlayın: $k[[x]] \to \varprojlim k[x]/(x^n)$ dönüşümünü verin ve bunun birebir ve örten bir halka homomorfizması olduğunu gösterin. $(x)$'in dışındaki elemanların tersinir olduğunu ve sıfırdan farklı her idealin bir $n$ için $(x^n)$ olduğunu gösterin.
:::

::: exercise exr:acmp-rees-noetherian {level=2}
1. @prop:acmp-rees-noetherian önermesini metne bakmadan ispatlayın.
2. $A = k[x, y]$ ve $I = (x, y)$ olsun. $u \mapsto xt$ ve $v \mapsto yt$ ile $A[It] \cong k[x, y, u, v]/(xv - yu)$ olduğunu gösterin.
:::

::: exercise exr:acmp-z-six {level=2}
$\mathbb{Z}$'nin $(6)$'daki tamlamasının $\mathbb{Z}_2 \times \mathbb{Z}_3$ olduğunu gösterin. $e^2 = e$ olan bir $e \neq 0, 1$ elemanının $6$ tabanındaki ilk iki basamağını bulun.
:::

::: exercise exr:acmp-nilpotent {level=2}
$I$, $A$'nın nilpotent bir ideali olsun. Her $A$-modülü $M$ için $\hat{M} = M$ olduğunu gösterin. Her yerel Artin halkasının bir tam yerel halka olduğunu çıkarın.
:::

::: exercise exr:acmp-local {level=2}
1. @prop:acmp-local önermesini ispatlayın ve $\hat{\mathfrak{m}}$, $\hat{A}$'nın maksimal ideali olmak üzere, $A \to \hat{A}$'nın kalan sınıfı cisimlerinin bir $A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$ izomorfizmasını indüklediğini gösterin.
2. $\mathbb{Z}$ ile $\mathbb{Z}_{(p)}$'nin $p$'deki tamlamasının aynı olduğunu gösterin.
:::

::: exercise exr:acmp-radical {level=2}
$A$, $I$-adik tam olsun.

1. Her $a \in I$ için $1 + a$'nın tersinir olduğunu gösterin. $I$'nın, $A$'nın Jacobson radikalinin içinde olduğunu çıkarın.
2. Bir $a \in A$'nın, ancak ve ancak $A/I$ içindeki sınıfı tersinir ise tersinir olduğunu gösterin.
3. $\mathbb{Z}_5$ içinde $1 + 5$'in tersini bir seri olarak ve ilk üç basamağını bulun.
:::

::: exercise exr:acmp-zp-power-series {level=2}
$x \mapsto p$ olan $\varphi : \mathbb{Z}[[x]] \to \mathbb{Z}_p$ halka homomorfizmasını ele alın.

1. $\varphi$'nin örten olduğunu gösterin.
2. $f = \sum a_nx^n$, $\varphi(f) = 0$ olan bir eleman olsun. $p^{n+1}$'in $a_0 + a_1p + \dots + a_np^n$'yi böldüğünü gösterin ve $f$'nin $x - p$'nin bir katı olduğunu çıkarın. Demek ki $\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$ olur.
:::

::: exercise exr:acmp-artin-rees {level=3}
@thm:acmp-artin-rees teoremini adım adım ispatlayın.

1. $M^* = \bigoplus I^nM\,t^n$'nin, $A[It]$ üzerinde $M$'nin üreteçleriyle üretildiğini gösterin.
2. $N^* = \bigoplus (N \cap I^nM)\,t^n$'nin, homojen üreteçleri olan, sonlu üreteçli bir $A[It]$-modülü olduğunu gösterin.
3. $c$, bu üreteçlerin en büyük derecesi olsun. @eq:acmp-artin-rees eşitliğini ispatlayın.
4. $M = A = k[x, y]$, $I = (x)$ ve $N = (y)$, $N = (xy)$, $N = (x^2, y)$ için en küçük $c$'yi bulun.
:::

::: exercise exr:acmp-exact {level=3}
@thm:acmp-exact teoremini adım adım ispatlayın.

1. @eq:acmp-level-n dizilerini çıkarın ve @lem:acmp-limit lemmasını ispatlayın.
2. İspatı bitirmek için @thm:acmp-artin-rees teoremini kullanın.
3. $0 \to p^n\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$ dizileri kuleler oluşturur. Üç limiti hesaplayın. @lem:acmp-limit lemmasının hangi koşulu bozulur?
:::

::: exercise exr:acmp-krull {level=3}
@thm:acmp-krull-intersection teoremini adım adım ispatlayın.

1. $N = \bigcap I^nM$'nin $IN = N$ eşitliğini sağladığını göstermek için @thm:acmp-artin-rees teoremini kullanın.
2. Teoremin 1, 2 ve 3. maddelerini ispatlayın.
3. $A = k[x]/(x^2 - x)$ ve $I = (x)$ olsun. $M = A$ için $N$'yi, 1. maddedeki gibi bir $r$'yi ve $\hat{A}$'yı bulun.
:::

::: exercise exr:acmp-hensel {level=3}
1. @eq:acmp-taylor eşitliğini, herhangi bir değişmeli halka üzerindeki bir polinom için ispatlayın.
2. @prop:acmp-hensel önermesini, biriciklikle birlikte, ispatlayın.
3. $x^2 - 2$'nin $7^3$ modülünde, $7$ modülünde $3$ olan kökünü elle bulun.
4. $p$ tek sayı ve $a \in \mathbb{Z}$, $p$ ile aralarında asal olsun. $a$'nın, ancak ve ancak $p$ modülünde bir kare ise $\mathbb{Z}_p$ içinde bir kare olduğunu gösterin. $5$'in $2$ modülünde ve $4$ modülünde bir kare olduğunu, ama $\mathbb{Z}_2$ içinde olmadığını gösterin.
:::

::: exercise exr:acmp-cohen {level=4 source=cohen1946}
$A$, kalan sınıfı cismi $k$'nin karakteristiği $0$ olan bir tam yerel Noether halkası olsun. $\mathfrak{m} = (a_1, \dots, a_n)$ olmak üzere $A \cong k[[x_1, \dots, x_n]]/J$ olduğunu ispatlayın.

1. $A$'nın $\mathbb{Q}$'yu içerdiğini ve Zorn lemması gereğince bir maksimal $K$ alt cismi olduğunu gösterin.
2. $k$'nin, $K$'nin görüntüsü üzerinde cebirsel olduğunu gösterin. Aşkın bir elemanı kaldırın.
3. $K \to k$'nin örten olduğunu gösterin. Bir minimal polinomun kökünü @prop:acmp-hensel ile kaldırın.
4. $x_i \mapsto a_i$'nin örten bir $K[[x_1, \dots, x_n]] \to A$ halka homomorfizması tanımladığını gösterin.
:::

::: exercise exr:acmp-rees {level=4 source=rees1956}
Rees, lemmayı ve kesişim teoremini daha büyük bir halka yoluyla ispatladı. $A$ Noether halkası, $I$ bir ideal, $u = t^{-1}$ ve $S = A[It, u] \subseteq A[t, t^{-1}]$ olsun.

1. $S$'nin Noether halkası olduğunu, $u$'nun $S$ içinde bir sıfır bölen olmadığını ve $n \ge 0$ için $u^nS \cap A = I^n$ olduğunu gösterin.
2. $u$, bir $S$ Noether halkasının sıfır bölen olmayan bir elemanı ve $r \in \bigcap u^nS$ olsun. $r = u^ns_n$ yazın ve $(s_1) \subseteq (s_2) \subseteq \cdots$ ideallerinin bir zincir oluşturduğunu gösterin. Bir $b \in S$ için $r = bur$ olduğunu çıkarın.
3. $r \in \bigcap I^n$ için, bir $a \in I$ ile $r = ar$ olduğunu çıkarın.
4. $J$, $A$'nın bir ideali olsun. Taban teoremini $JA[t, t^{-1}] \cap S$'ye uygulayın ve $M = A$ ve $N = J$ için @eq:acmp-artin-rees eşitliğini ispatlayın.
:::

::: exercise exr:acmp-compute {level=2 compute=true}
@alg:acmp-newton algoritmasını $f = x^2 + 1$, $p = 5$ ve $a = 2$ üzerinde $n = 2, \dots, 6$ için çalıştırın. Sonra kökün ilk altı basamağını @alg:acmp-digits ile ($b = 1$ alarak) hesaplayın ve karşılaştırın. $n = 1000$ durumu $f$'nin kaç kez hesaplanmasını gerektirir?
:::

::: exercise exr:acmp-lean {level=2 lean=true}
Bir yerel Noether halkası için Krull kesişim teoremini Mathlib ile ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ := by
  sorry
```
:::

::: lean exr:acmp-lean
:::
