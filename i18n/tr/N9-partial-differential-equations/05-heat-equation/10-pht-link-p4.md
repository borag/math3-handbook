---
title: "Bağlantı: Brown hareketi"
source: content/N9-partial-differential-equations/05-heat-equation/10-pht-link-p4.md
source_hash: "4f7d5e7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ısı çekirdeğini bir olasılık yoğunluğu olarak okur.

## İki saat {#sec:pht-p4-link link=P4}

Suyun molekülleri mürekkebin bir parçacığını her yöne iter. Yolunun modeli Brown hareketidir (@def:brown-brownian). P3 onu kurar, P4 ise yollarını inceler. $n = 1$ için, $0$'da başlayan bir Brown hareketinin $B_t$ konumu, ortalaması $0$ ve varyansı $t$ olan normal dağılıma sahiptir (@prop:brown-increments). Demek ki @def:normal-law gereğince yoğunluğu şudur:
$$ \frac{1}{\sqrt{2\pi t}} \, e^{-x^2/(2t)} = K_{t/2}(x) . $$ {#eq:pht-brownian-density}
Bu, $\frac t2$ anındaki ısı çekirdeğidir. Analizde denklem $u_t = \Delta u$'dur ve bir boyutta uzaklığın karesinin ortalaması $2t$'dir (@prop:pht-kernel). Olasılıkta varyans $t$'dir ve $B_t$'nin $p$ yoğunluğu $p_t = \frac12 p_{xx}$ denklemini çözer. Bir formülü bir kitaptan ötekine taşırken önce saate bakın.

$B_t$'nin $n$ bağımsız koordinatının olduğu $\mathbb{R}^n$'de de aynısı geçerlidir, çünkü çekirdek bir çarpımdır: sağ tarafta bir boyuttaki çekirdek olmak üzere $K_t(x) = \prod_i K_t(x_i)$'dir. $x + \sqrt2 \, B_t$ parçacığının yoğunluğu $y \mapsto K_t(x - y)$'dir. Demek ki sınırlı verilerle @eq:pht-solution çözümü, bütün yollar üzerinden bir ortalamadır:
$$ u(x, t) = \mathbb{E} \, g\big( x + \sqrt2 \, B_t \big) . $$ {#eq:pht-mean}

::: example ex:pht-brownian (İki kez okunan üç olgu)
$K_s * K_t = K_{s+t}$ kuralı, yolun iki zaman aralığındaki bağımsız artışlarının toplamının, ikisinin birleşimindeki artış olduğunu söyler. $K_t$'ye göre $|x|^2$'nin ortalaması $2nt$'dir ve bu, $\mathbb{E}\, |\sqrt2 \, B_t|^2$'dir. Sınırlı veriler için maksimum ilkesi, yani $\inf g \le u \le \sup g$, bir ortalamanın değerlerin sınırları arasında olduğunu söyler.
:::

Albert Einstein 1905'te parçacıkların yoğunluğu için ısı denklemini, itmelerin bağımsızlığından türetti [@einstein1905]. Uzaklığın karesinin ortalamasının, bir moldeki molekül sayısını nasıl verdiğini gösterdi.

::: check chk:pht-p4-link
1. Bir Brown hareketi için $|B_1| \le 1$ olmasının olasılığı nedir? Onu $\operatorname{erf}$ ile yazın.
2. $u_t = \frac12 u_{xx}$ denkleminin, sınırlı sürekli $g$ verileriyle çözümünü bir ortalama olarak ve ısı çekirdeğiyle yazın.
3. @ex:pht-gaussian yardımıyla $\mathbb{E} \cos B_t$'yi hesaplayın.
:::
