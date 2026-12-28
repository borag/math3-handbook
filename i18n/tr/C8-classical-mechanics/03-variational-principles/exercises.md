---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/03-variational-principles/exercises.md
source_hash: "b836f8f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:varp-lines {level=1}
$a \le x \le b$ üzerinde bir $y(x)$ grafiğinin uzunluğu $\int_a^b \sqrt{1 + y'^2} \, dx$'tir. Euler-Lagrange denklemini yazın ve $C^2$ sınıfından çözümlerin $y = mx + c$ fonksiyonları olduğunu gösterin.
:::

::: exercise exr:varp-oscillator-equation {level=1}
$L = \frac12 v^2 - \frac12 x^2$'nin Euler-Lagrange denklemini ve @eq:varp-beltrami ile verilen ilk integralini yazın. Hangi $T > 0$ için $x(0) = 0$ ve $x(T) = 1$ olan bir durağan eğri vardır ve bunlardan kaç tane vardır?
:::

::: exercise exr:varp-beltrami {level=1}
@prop:varp-beltrami önermesini ispatlayın. Önce @eq:varp-beltrami-identity özdeşliğini ispatlayın.
:::

::: exercise exr:varp-total-derivative {level=1}
$F(q, t)$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde $C^2$ sınıfından olsun ve $\tilde{L} = L + \sum_i \frac{\partial F}{\partial q^i} v^i + \frac{\partial F}{\partial t}$ olsun. $L$ ile $\tilde{L}$'nin durağan eğrilerinin aynı olduğunu gösterin. Euler-Lagrange denklemini hesaplamayın.
:::

::: exercise exr:varp-catenary {level=2}
@eq:varp-catenary denklemini, $y > 0$ ile $L = y\sqrt{1 + y'^2}$'nin Euler-Lagrange denkleminden türetin. Her çözümün, $c > 0$ olmak üzere, bir $y = c\cosh((x - x_0)/c)$ zincir eğrisinin bir parçası olduğunu gösterin.
:::

::: exercise exr:varp-half-circles {level=2}
$\int \sqrt{1 + y'^2}\,/y \, dx$'in bütün $y(x) > 0$ durağan eğrilerini bulun. Bunların, merkezi $x$ ekseni üzerinde olan çemberlerin yayları olduğunu gösterin.
:::

::: exercise exr:varp-fundamental {level=2}
@lem:varp-fundamental lemmasını ispatlayın. Bir $i$ ve $a < t_0 < b$ olan bir $t_0$ için $f^i(t_0) \ne 0$ olmasından başlayın ve @eq:pou-bump-rn tümsek fonksiyonunu kullanın.
:::

::: exercise exr:varp-great-circles {level=2}
Birim küre üzerindeki bir eğri, $\theta \in (0, \pi)$ kutup açısının bir fonksiyonu olarak $\varphi(\theta)$ boylamıyla verilir. Uzunluğu $\int \sqrt{1 + \sin^2\theta \, \varphi'^2} \, d\theta$'dır. Durağan eğrilerin merkezden geçen düzlemlerde bulunduğunu gösterin.
:::

::: exercise exr:varp-tautochrone {level=2 source=huygens1673}
Bir boncuk, $x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$ sikloidinin $\theta_0 \in [0, \pi)$ parametreli noktasında durgun hâlden başlar. Her $\theta_0$ için, boncuğun en alçak nokta olan $\theta = \pi$'ye $\pi\sqrt{r/g}$ süresi sonra ulaştığını gösterin. $w = \cos(\theta/2)$ değişken değiştirmesini yapın.
:::

::: exercise exr:varp-snell {level=2}
@prop:varp-snell önermesini ispatlayın. $T(x)$ süresinin kesin dışbükey olduğunu gösterin ve $T'(0)$ ile $T'(d)$'nin işaretlerine bakın.
:::

::: exercise exr:varp-short-minimum {level=3}
@prop:varp-short-minimum önermesini ispatlayın. $k \ge 1$ için $b_k = \frac2T\int_0^T h\sin\frac{k\pi t}{T} \, dt$ olsun.

1. $h'$'nün kosinüs katsayılarını $b_k$'ler cinsinden ifade edin ve $h'$ için Bessel eşitsizliğini (@prop:cip-bessel) kullanın.
2. @cor:sw-trigonometric ile $\int_0^T h^2 \, dt = \frac T2\sum_k b_k^2$ olduğunu gösterin. $h$'yi, tek fonksiyon olacak ve periyodu $2T$ olacak biçimde genişletin.
3. İki toplamı karşılaştırın ve üç durumu ele alın.
:::

::: exercise exr:varp-hamilton-principle {level=3}
@thm:varp-hamilton-principle teoremini ispatlayın. $[a, b]$'yi $a = t_0 < t_1 < \dots < t_k = b$ noktalarında, $\gamma$ her $[t_{i-1}, t_i]$'yi bir haritanın tanım kümesine gönderecek biçimde bölün. Haritalar farklı olduğu hâlde $t_1, \dots, t_{k-1}$'deki sınır terimlerinin birbirini götürdüğünü gösterin.
:::

::: exercise exr:varp-jacobi-metric {level=3}
@thm:varp-jacobi-metric teoremini ispatlayın. Bir $\gamma_s$ varyasyonu için $A = \sqrt{2(E - U(\gamma_s))}$ ve $B = \lvert\gamma_s'\rvert_g$ koyun. $s = 0$'da $\partial_s(AB)$ ile $\partial_s\big(\frac12(A^2 + B^2)\big)$'yi karşılaştırın.
:::

::: exercise exr:varp-isoperimetric-circle {level=3}
$(x, y)$, düzlemde $P$'de başlayıp biten, uzunluğu $\ell$ olan kapalı ve regüler bir $C^2$ eğrisi olsun. İşaretli alanı $A = \oint y \, dx$'tir; saat yönünde katedilen basit bir eğri için bu pozitiftir (@prop:area-line-integral).

1. Eğri, $P$'den geçen ve uzunluğu $\ell$ olan kapalı eğriler arasında $A$ için durağan olsun. @prop:varp-isoperimetric ile, bunun bir ya da daha çok kez katedilen bir çember olduğunu gösterin.
2. $\ell^2 \ge 4\pi A$ olduğunu ve eşitliğin tam olarak saat yönünde bir kez katedilen bir çember için sağlandığını ispatlayın. Eğriyi, uzunlukları $\ell/2$ olan iki yarıya bölün ve her biri için @prop:varp-semicircle önermesini kullanın.
:::

::: exercise exr:varp-bernoulli {level=4 source=bernoulli1696}
Johann Bernoulli brakistokron problemini 1696'da ortaya koydu. 1697'de, ışığın kırılmasını kullanan çözümünü yayımladı [@bernoulli1697]; Newton'ın çizimi ise adsız olarak çıktı [@newton1697].

1. Bir ortam ince yatay katmanlardan oluşur ve $y$ derinliğindeki katmanda ışığın hızı $\sqrt{2gy}$'dir. $\alpha$ düşeyle yapılan açı olmak üzere, bir ışın boyunca $\sin\alpha/\sqrt y$'nin bütün katmanlarda aynı olduğunu gösterin. İnce katmanlar limitinde pürüzsüz bir $y(x)$ ışını için, bir $r$ sabitiyle $y(1 + y'^2) = 2r$ sonucunu çıkarın.
2. $y = r(1 - \cos\theta)$ koyun ve orijinden çıkan ışının bir sikloit olduğunu bulun.
3. Newton, $A$'dan geçen yatay doğru üzerinde, $A$'dan başlayarak herhangi bir sikloidin bir kemerini çizer. $AB$ doğrusu bu kemeri $Q$'da keser. Sonra kemeri $A$'dan $AB/AQ$ çarpanıyla ölçekler. Bunun $B$'ye giden brakistokronu verdiğini ispatlayın.
4. Optik akıl yürütme @prop:varp-brachistochrone önermesinin hangi maddesini ispatlamaz?
:::

::: exercise exr:varp-euler {level=4 source=euler1744b}
Euler, kitabının ikinci ekinde, düzlemde $v$ hızı yalnızca bulunduğu yere bağlı olan bir cisim alır ve $\int v \, ds$'yi en küçük yapar [@euler1744b, Additamentum II]. Birim kütle, $v(r) = \sqrt{2(E - U(r))} > 0$ olan merkezî bir alanda hareket etsin.

1. Bir $r(\theta)$ yörüngesi için integrali yazın. @prop:varp-beltrami ile, $v\,r^2/\sqrt{r^2 + r'^2}$'nin durağan eğriler üzerinde sabit olduğunu gösterin.
2. $P$, merkezden yörüngenin teğetine uzaklık olsun. $vP$'nin sabit olduğunu gösterin. Bu, Euler'in merkezî bir kuvvet için bulduğu sonuçtur. Onu alanlar yasasıyla karşılaştırın.
3. $U = -1/r$ ve yalnızca yalıtılmış noktalarda $r' = 0$ olan bir yörünge için, yörüngeleri 1. maddeden $u = 1/r$ ile bulun.
4. Euler, ilkenin direnç gösteren bir ortamda geçerli olmadığını söyler. Hangi varsayım bozulur? Yol boyunca $-kv$ direncini kullanın.
:::

::: exercise exr:varp-compute {level=2 compute=true}
$q(0) = 0$ ve $q(2) = 1$ ile $q'' = -\sin q$ sarkacını alın.

1. $n = 20$ ve $n = 200$ için `DiscretePath` ile ayrık etkinin bir durağan noktasını bulun. $q(1)$'i ve $v_h = (q_1 - q_0)/h + \frac h2\sin q_0$ başlangıç hızını verin.
2. Hareketin başlangıç hızını atış yöntemiyle (@prop:bvp-shooting), `Shoot` kullanarak bulun ve karşılaştırın.
3. Bu uçlar arasında etkisi en küçük olan biricik eğrinin hareket olduğunu gösterin.
:::

::: exercise exr:varp-lean-stationary {level=2 lean=true}
Bir fonksiyonelin bir minimumunun durağan olduğunu Lean'de ispatlayın. Burada `S`, eğrilerin bir gerçek vektör uzayı üzerinde bir fonksiyon, `h` ise bir yöndür. Mathlib'de `IsLocalMin.hasDerivAt_eq_zero` vardır.

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 := by
  sorry
```
:::

::: lean exr:varp-lean-stationary
:::
