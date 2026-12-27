---
title: Alıştırmalar
source: content/A5-galois-theory/04-separability-normality/exercises.md
source_hash: "8d526b3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sepn-multiple-roots {level=1}
$f = x^4 - 2x^3 + 2x - 1$ polinomunun $\mathbb{Q}$ üzerindeki katlı köklerini $\gcd(f, f')$ hesaplayarak bulun. Sonra $f$'yi çarpanlarına ayırın ve her kökün katlılığını verin.
:::

::: exercise exr:sepn-f3-cubic {level=1}
$x^3 + x + 1$ polinomu $\mathbb{F}_3$ üzerinde ayrılabilir mi? İndirgenemez mi? Onu $\mathbb{F}_3$ üzerinde çarpanlarına ayırın.
:::

::: exercise exr:sepn-sqrt23-normal {level=1}
$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ genişlemesinin normal ve ayrılabilir olduğunu gösterin. Bu genişlemenin $\mathbb{C}$ içine giden bütün K-gömmelerini sıralayın ve @prop:sepn-aut-equality önermesini kontrol edin.
:::

::: exercise exr:sepn-derivatives {level=1}
$\mathbb{F}_5$ üzerinde $x^{10} + x^5 + 1$, $\mathbb{F}_3$ üzerinde $x^6 + x^3 + x$ ve $\mathbb{F}_2$ üzerinde $x^4 + x^2$ polinomlarının formal türevlerini hesaplayın. Bu üç polinomdan hangileri ayrılabilirdir?
:::

::: exercise exr:sepn-artin-schreier {level=2}
$p$ bir asal sayı olsun. $f = x^p - x - 1$ polinomunun $\mathbb{F}_p$ üzerinde ayrılabilir olduğunu gösterin. $\alpha$ bir kök ise $\alpha + 1$'in de kök olduğunu gösterin ve bütün kökleri $\alpha$ cinsinden sıralayın.
:::

::: exercise exr:sepn-primitive-i-fourth-root {level=2}
$\alpha = \sqrt[4]{2}$ ve $L = \mathbb{Q}(\alpha, i)$ olsun. $[L : \mathbb{Q}] = 8$ olduğunu ve $\alpha + i$'nin $L/\mathbb{Q}$ için bir ilkel eleman olduğunu gösterin. ($i^a\alpha \pm i$ biçimindeki sekiz değeri sıralayın ve hepsinin birbirinden farklı olduğunu gösterin.)
:::

::: exercise exr:sepn-degree-two {level=2}
İkinci dereceden her genişlemenin normal olduğunu gösterin. Karakteristiği 2 olmayan durumda genişlemenin ayrıca ayrılabilir olduğunu ve $K(\sqrt d)$ biçiminde olduğunu gösterin. Karakteristik 2 durumunda, ayrılabilir olmayan ikinci dereceden bir genişleme verin.
:::

::: exercise exr:sepn-normal-closure-fourth-root {level=2}
$\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$ genişlemesinin $\mathbb{C}$ içindeki normal kapanışı $M$'yi ve onun $\mathbb{Q}$ üzerindeki derecesini bulun. $\mathbb{Q}(\sqrt[4]{2})$'nin $M$ içine giden kaç K-gömmesi ve kaç otomorfizması vardır?
:::

::: exercise exr:sepn-squarefree-compute {level=2 compute=true}
$\mathbb{Q}$ üzerinde $x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2$ polinomunun ve $\mathbb{F}_3$ üzerinde $x^9 + x^6 + 2x^3 + 2$ polinomunun karesiz çarpanlara ayrılışlarını bulmak için `examples/A5/separable` paketinin `SquareFree` ve `SquareFreeFp` fonksiyonlarını kullanın. Her cevabı çarpıp açarak kontrol edin.
:::

::: exercise exr:sepn-lean-separable {level=2 lean=true}
$x^3 - 2$ polinomunun $\mathbb{Q}$ üzerinde ayrılabilir olduğunu Lean'de ispatlayın. `Polynomial.separable_X_pow_sub_C` lemması, cisimde $n \neq 0$ ve $a \neq 0$ ise $x^n - a$ polinomunun ayrılabilir olduğunu söyler ve `norm_num` her iki olguyu da ispatlar.

```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  sorry
```
:::

::: lean exr:sepn-lean-separable
:::

::: exercise exr:sepn-higher-multiplicity {level=3}
$K$'nin karakteristiği $p$ olsun ve $\alpha$, $f$'nin katlılığı $m$ olan bir kökü olsun. $\alpha$'nın $f'$'nin katlılığı en az $m - 1$ olan bir kökü olduğunu, $p \nmid m$ ise eşitliğin sağlandığını, $p \mid m$ ise katlılığın en az $m$ olduğunu gösterin. $\alpha$'nın $f'$'nin katlılığı $m$'den büyük olan bir kökü olduğu bir örnek verin.
:::

::: exercise exr:sepn-normal-embeddings {level=3}
$L/K$ sonlu olsun ve $M$, $L$'yi içeren, $K$ üzerinde normal bir genişleme olsun. $L/K$'nin ancak ve ancak her $\sigma \colon L \to M$ K-gömmesi için $\sigma(L) = L$ ise normal olduğunu gösterin.
:::

::: exercise exr:sepn-bad-c {level=3}
$\theta = \sqrt[3]{2}$ olsun. $a \in \{0, 1, 2\}$ ve $b \in \{1, 2\}$ için $\omega^a\theta + c\omega^b$ biçimindeki altı sayıdan ikisinin çakıştığı bütün $c \in \mathbb{C}$ değerlerini bulun. $c = 0$ dışında bunların hiçbirinin rasyonel olmadığını gösterin. Böylece sıfırdan farklı her $c \in \mathbb{Q}$ için $\theta + c\omega$'nın $\mathbb{Q}(\theta, \omega)$ için bir ilkel eleman olduğunu görün.
:::

::: exercise exr:sepn-infinitely-many {level=3}
@prop:sepn-no-primitive önermesinde, $c \in K$ için $K(s + ct)$ cisimlerinin ikişer ikişer farklı olduğunu gösterin. ($c \neq c'$ iken $K(s + ct) = K(s + c't)$ ise $s$ ve $t$'nin bu cisimde olduğunu gösterin ve dereceleri karşılaştırın.) Buradan $L/K$'nin sonsuz sayıda ara cisim içerdiği sonucunu çıkarın.
:::

::: exercise exr:sepn-perfect-extension {level=3}
$K$ mükemmel bir cisim ve $L/K$ cebirsel bir genişleme olsun. $L/K$'nin ayrılabilir olduğunu gösterin. $L/K$ sonlu ise $L$'nin de mükemmel olduğunu gösterin.
:::

::: exercise exr:sepn-steinitz {level=4 source=steinitz1910}
Steinitz teoremini ispatlayın: sonlu bir $L/K$ genişlemesinin ancak ve ancak sonlu sayıda ara cismi varsa bir ilkel elemanı vardır. Bir yön için @exr:sepn-artin alıştırmasını kullanın. Öbür yön için sonlu $K$'yi ayrı ele alın. Sonsuz $K$ için $c \in K$ olmak üzere $K(\alpha + c\beta)$ cisimlerinin hepsinin farklı olamayacağını gösterin.
:::

::: exercise exr:sepn-artin {level=4 source=artin1944}
$L = K(\gamma)$ sonlu olsun ve $E$ bir ara cisim olsun. $g = m_{\gamma, E}$ olsun ve $E_0$, $K$ üzerinde $g$'nin katsayıları tarafından üretilen cisim olsun. $[L : E_0]$ ile $[L : E]$'yi karşılaştırarak $E_0 = E$ olduğunu gösterin. Buradan, $L/K$'nin ara cisimlerinin sayısının en çok $m_{\gamma, K}$'nin $L[x]$ içindeki monik bölenlerinin sayısı kadar olduğu sonucunu çıkarın. İlkel eleman teoremine Artin'in yolu budur.
:::
