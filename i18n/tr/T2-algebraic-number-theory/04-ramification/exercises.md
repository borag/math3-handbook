---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/04-ramification/exercises.md
source_hash: "04735884"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ramk-sqrt-5 {level=1}
$\mathbb{Z}[\sqrt{-5}]$'in $2$, $3$ ve $5$'in üstündeki asallarını @thm:ramk-kummer-dedekind ile bulun. Her biri için $e$ ve $f$'yi verin.
:::

::: exercise exr:ramk-sqrt-10 {level=1}
$\mathbb{Q}(\sqrt{10})$'un tam sayılar halkasında $(7)$ ve $(13)$'ü çarpanlarına ayırın. $(13)$'ün çarpanları esas mıdır?
:::

::: exercise exr:ramk-zeta-7 {level=1}
$\mathbb{Q}(\zeta_7)$'de $2$'nin kalan sınıfı derecesinin $3$ olduğunu, @thm:ramk-cyclotomic ile ve ayrıca $\Phi_7(x)$'i $2$ modülünde çarpanlarına ayırarak gösterin.
:::

::: exercise exr:ramk-sqrt-23 {level=1}
$\mathbb{Q}(\sqrt{-23})$'te hangi asallar dallanır? $2$, $3$ ve $5$ orada nasıl çarpanlarına ayrılır?
:::

::: exercise exr:ramk-cbrt7 {level=2}
$\mathbb{Z}[\sqrt[3]{7}]$'nin $\mathbb{Q}(\sqrt[3]{7})$'nin tam sayılar halkası olduğunu gösterin. $2$, $3$, $5$ ve $7$'yi onun içinde çarpanlarına ayırın.
:::

::: exercise exr:ramk-cbrt10 {level=2}
$\theta = \sqrt[3]{10}$, $K = \mathbb{Q}(\theta)$ ve $b = (1 + \theta + \theta^2)/3$ olsun. O zaman $\mathcal{O}_K = \mathbb{Z}[b]$'dir (@ex:nfld-power-basis). $b$'nin minimal polinomunu bulun ve $(3)$'ü çarpanlarına ayırın. $x^3 - 10$'un $3$ modülündeki ayrılışının akla getirdiği gibi, $3$ tam dallanır mı?
:::

::: exercise exr:ramk-tower {level=2}
@cor:ramk-tower sonucunu ispatlayın.
:::

::: exercise exr:ramk-composite {level=2}
$K$ ve $L$ sayı cisimleri olsun ve $p$, $K$'de ve $L$'de tam parçalansın. $p$'nin $KL$'de tam parçalandığını gösterin.
:::

::: exercise exr:ramk-i-sqrt5 {level=2}
$\mathbb{Q}(i, \sqrt5)$'te hangi asallar tam parçalanır? Öteki asallar için $e$, $f$ ve $g$ nedir ve neden hiçbir asal atıl değildir?
:::

::: exercise exr:ramk-eisenstein {level=2}
$K$'nin derecesi $n$ olsun ve $p$ bir asal olsun.

1. $a$'nın minimal polinomu $p$ asalında Eisenstein olmak üzere $K = \mathbb{Q}(a)$ olsun. $p$'nin $K$'de tam dallandığını gösterin.
2. $p\mathcal{O}_K = \mathfrak{p}^n$ olsun ve $a \notin \mathfrak{p}^2$ olmak üzere $a \in \mathfrak{p}$ olsun. $K = \mathbb{Q}(a)$ olduğunu ve $a$'nın minimal polinomunun $p$ asalında Eisenstein olduğunu gösterin.
:::

::: exercise exr:ramk-decomposition {level=3}
@prop:ramk-decomposition önermesini ispatlayın. 1. madde için $\bar a$, $\ell^\times$'i üretsin. $\bar a$ sınıfında olup her $\sigma \notin D$ için $\sigma\mathfrak{P}$'de bulunan bir $a \in \mathcal{O}_L$ seçin ve $\prod_{\sigma \in G}(x - \sigma(a))$ polinomunu $\mathfrak{P}$ modülünde inceleyin.
:::

::: exercise exr:ramk-unramified {level=3}
$K = \mathbb{Q}(\sqrt{-5})$ ve $L = K(i)$ olsun.

1. $K$'nin hiçbir asalının $L$'de dallanmadığını @cor:ramk-tower kullanmadan gösterin.
2. $K$'nin $2, 3, 5, 7, 11$ ve $29$'un üstündeki asalları için, bir asalın ancak ve ancak bir esas ideal ise $L$'de tam parçalandığını kontrol edin.
:::

::: exercise exr:ramk-frobenius-23 {level=3}
$L$, diskriminantı $-23$ olan $x^3 - x - 1$ polinomunun parçalanma cismi olsun.

1. $23$ dışındaki $p \leq 31$ asalları için Frobenius elemanlarının devir uzunluklarını bulun. Bunların her biri için $L$'deki $f$ ve $g$'yi verin.
2. $f$'nin ancak ve ancak $p$, $23$ modülünde bir kare değilse çift sayı olduğunu gösterin.
3. $p = 23$ için $L$'deki $e$, $f$ ve $g$'yi bulun.
:::

::: exercise exr:ramk-three-quadratics {level=3}
$(x^2 - 13)(x^2 - 17)(x^2 - 221)$'in her asal modülünde bir kökü olduğunu ve rasyonel kökü olmadığını gösterin. Bunu $\mathbb{Q}(\sqrt{13}, \sqrt{17})$'nin ayrışma gruplarıyla açıklayın.
:::

::: exercise exr:ramk-infinitely-many {level=3}
$K$ bir sayı cismi olsun. $K$'de sonsuz sayıda asalın tam parçalandığını Chebotarev teoremi olmadan gösterin. (Galois kapanışının bir üreteci için $f(m)$ değerlerinin asal bölenlerini düşünün.)
:::

::: exercise exr:ramk-root-everywhere {level=4 source=berendbilu1996}
$f(x) \in \mathbb{Z}[x]$, her asal modülünde bir kökü olan ve $\mathbb{Q}$'da kökü olmayan bir polinom olsun.

1. $(x^2 + x + 1)(x^3 - 2)$'nin bir örnek olduğunu gösterin.
2. $f$'nin Galois grubunun her elemanının $f$'nin bir kökünü sabit bıraktığını gösterin. Chebotarev teoremini kullanabilirsiniz.
3. $f$'nin derecesinin en az $5$ olduğunu gösterin. (Derecesi $n \geq 2$ olan indirgenemez bir polinomu Burnside lemması dışarıda bırakır.)
:::

::: exercise exr:ramk-compute-23 {level=2 compute=true}
$x^3 - x - 1$'in bir kökünün cisminde $p < 10\,000$, $p \neq 23$ asallarının parçalanma biçimlerini sayın. Oranları Chebotarev teoremiyle karşılaştırın ve tam parçalanan ilk beş asalı listeleyin.
:::

::: exercise exr:ramk-lean {level=2 lean=true}
$\mathbb{Z}[i]$'nin $(5)$ idealinin, $(2 + i)$ ve $(2 - i)$ ideallerinin çarpımı olduğunu ve bu ikisinin farklı olduğunu Lean'de ispatlayın.

```lean
import Mathlib

example :
    Ideal.span {(5 : GaussianInt)} =
        Ideal.span {(⟨2, 1⟩ : GaussianInt)} *
          Ideal.span {(⟨2, -1⟩ : GaussianInt)} ∧
      Ideal.span {(⟨2, 1⟩ : GaussianInt)} ≠
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} := by
  sorry
```
:::
