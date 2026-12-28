---
title: "Alıştırmalar"
source: content/C5-data-analysis/02-linear-models/exercises.md
source_hash: "aee6fed5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:linm-spline-dim {level=1}
Bir kübik regresyon spline'ının 5 iç düğümü vardır. Kaç katsayısı vardır? Kesik kuvvet tabanını yazın. Aynı düğümlere sahip doğrusal bir spline'ın kaç katsayısı vardır?
:::

::: exercise exr:linm-huber-value {level=1}
$c = 1.5$ olsun ve artıklar $-4$, $-1$, $0.5$ ve $3$ olsun. $\sum_i \rho_c(r_i)$ toplamını, $\psi_c(r_i)$ değerlerini ve $w_i = \min(1, c/\lvert r_i \rvert)$ IRLS ağırlıklarını hesaplayın.
:::

::: exercise exr:linm-median-compute {level=1 compute=true}
$y$, 392 eksiksiz otomobilin yakıt ekonomisi olsun. $\sum_i \lvert y_i - q \rvert$ toplamının bütün minimum noktalarını ve minimumunu bulun ve minimumu ortalamadaki değerle karşılaştırın. Sonra $\sum_i \rho_{0.1}(y_i - q)$ toplamının minimum noktasını bulun ve @thm:linm-quantile-minimizer teoreminin koşulunu kontrol edin.
:::

::: exercise exr:linm-centring {level=2}
@thm:linm-centring teoremini ikinci bir yoldan ispatlayın. $X^{\mathsf T} X$'in iki özdeğerini izinden ve determinantından hesaplayın ve $\kappa_2(X)$'i kapalı biçimde yazın. Sonra $x$ merkezlenmiş olsun ve onu $s > 0$ ile ölçekleyin. $\kappa_2([\mathbf{1} \ s x]) = 1$ olmasının ancak ve ancak $s = 1/\sqrt{v}$ ise sağlandığını gösterin ve @sec:linm-computing kısmındaki sayıları libre ve 1000 libre cinsinden ağırlık için kontrol edin.
:::

::: exercise exr:linm-huber-convex {level=2}
@prop:linm-huber-convex önermesini ispatlayın: $\rho_c' = \psi_c$'nin sürekli ve azalmayan olduğunu gösterin, $\rho_c$ ve $F$'nin dışbükey olduğunu çıkarın ve $F$'nin gradyanının bir sıfırının $F$'nin bir minimum noktası olduğunu gösterin.
:::

::: exercise exr:linm-breakdown-median {level=2}
@thm:linm-breakdown teoreminin 2. maddesini ispatlayın. $n$ sayıdan $\lceil n/2 \rceil$'den azı değiştirilirse ortancanın, eski sayıların en küçüğü ile en büyüğü arasında kaldığını gösterin. Değiştirilen $\lceil n/2 \rceil$ sayının onu istediğimiz kadar uzağa taşıyabildiğini gösterin. $n$ çift sayıysa ortanca, ortadaki iki değerin ortalamasıdır.
:::

::: exercise exr:linm-quantile-lp-write {level=2}
$(0, 1)$, $(1, 0)$ ve $(2, 4)$ noktalarını ve $\tau = 1/2$'yi alın. @eq:linm-quantile-lp programını, matrisi, sağ tarafı ve maliyetiyle, @def:lpsx-standard-form standart biçiminde yazın. Sonra @thm:linm-quantile-lp ile, iki noktadan geçen üç doğru arasından ortanca doğrusunu bulun ve mutlak artıkları toplamını en küçük kareler doğrusununkiyle karşılaştırın.
:::

::: exercise exr:linm-irls-general {level=3}
$\rho$ türevlenebilir bir çift fonksiyon olsun, $\rho(0) = 0$ olsun; $g(u) = \rho(\sqrt u)$'nun $[0, \infty)$ üzerinde içbükey olduğunu ve $w(r) = \rho'(r)/r$'nin pozitif olduğunu ve 0'da sonlu bir $w(0)$ limiti bulunduğunu varsayın. $X$'in rankı $p$ olsun. Bir IRLS adımının (@def:linm-irls) $\sum_i \rho(y_i - x_i^{\mathsf T} \beta)$ toplamını yükseltmediğini gösterin. Koşulun Huber kaybı, $\rho(r) = \sqrt{1 + r^2} - 1$ ve $\rho(r) = \log(1 + r^2)$ için sağlandığını kontrol edin ve her biri için $w$'yu bulun.
:::

::: exercise exr:linm-quantile-subgradient {level=3}
$F_\tau$, @eq:linm-quantile-objective içindeki gibi ve $r = y - X\beta$ olsun. C4 Bölüm 2'nin [[subgradient|alt gradyanlarını]] kullanarak, $\beta$'nın ancak ve ancak şu koşul sağlanıyorsa $F_\tau$'yu minimize ettiğini gösterin: $r_i > 0$ iken $a_i = 1$ ve $r_i < 0$ iken $a_i = 0$ olan öyle $a_i \in [0, 1]$ sayıları vardır ki $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$ olur. $X$'in birlerden oluşan bir sütunu varken @eq:linm-quantile-count eşitsizliğini bundan yeniden çıkarın.
:::

::: exercise exr:linm-quantile-dual {level=3}
@eq:linm-quantile-lp programının standart biçiminin @eq:linm-quantile-dual dualini @def:lpsx-dual tanımından türetin. $a = d + (1 - \tau)\mathbf{1}$'in $0 \le a_i \le 1$ ve $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$ koşullarını sağladığını gösterin. Sonra $X = \mathbf{1}$ olsun, $y_i$'ler birbirinden farklı olsun ve $y_i$'nin bunlar arasındaki rankı $R_i$ olsun. Her $\tau$ için optimal bir $a_i(\tau)$ bulun ve $\int_0^1 a_i(\tau)\, d\tau = (R_i - 1/2)/n$ olduğunu gösterin.
:::

::: exercise exr:linm-bases-same {level=3}
$B_{0,k}, \ldots, B_{K+k,k}$, basit iç düğümleri $\xi_1, \ldots, \xi_K$ olan ve uçları $k + 1$ kez yinelenen bir düğüm dizisi üzerindeki $k$. dereceden B-spline'lar olsun. Marsden'in [@marsden1970] şu özdeşliğini verilmiş kabul edin: her gerçek $y$ ve $[a, b]$ içindeki her $x$ için
$$ (x - y)^k = \sum_{j} \psi_j(y)\, B_{j,k}(x) , \qquad \psi_j(y) = (t_{j+1} - y) \cdots (t_{j+k} - y) . $$
$1, x, \ldots, x^k$'nin ve her $(x - \xi_m)_+^k$'nin B-spline'ların birer doğrusal bileşimi olduğunu gösterin. İkincisi için toplamı, $\psi_j(\xi_m)$'si 0 olan B-spline'larda ikiye ayırın. B-spline'ların doğrusal bağımsız olduğunu çıkarın.
:::

::: exercise exr:linm-koenker {level=4 source=koenker1978}
$\hat\beta(\tau; y, X)$, $F_\tau$'nun herhangi bir minimum noktası olsun. Minimum noktalarının şunlar sağlanacak biçimde seçilebileceğini gösterin:

1. $\lambda > 0$ için $\hat\beta(\tau; \lambda y, X) = \lambda \hat\beta(\tau; y, X)$;
2. $\hat\beta(\tau; -y, X) = -\hat\beta(1 - \tau; y, X)$;
3. her $\gamma \in \mathbb{R}^p$ için $\hat\beta(\tau; y + X\gamma, X) = \hat\beta(\tau; y, X) + \gamma$;
4. $p \times p$ boyutlu her tersinir $A$ matrisi için $\hat\beta(\tau; y, XA) = A^{-1} \hat\beta(\tau; y, X)$.

Sonra, $x_i$'ye bağlı olmayan hatalarla $y_i = x_i^{\mathsf T} \beta + e_i$ olduğunu varsayın. Evrenin farklı $\tau$'lar için regresyon kantili doğrularının o zaman neden paralel olduğunu ve @fig:linm-quantile içindeki doğruların otomobiller için bu model hakkında ne söylediğini açıklayın.
:::

::: exercise exr:linm-huber {level=4 source=huber1964}
$0 < \varepsilon < 1$ ve $c > 0$, $\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$ eşitliğini sağlasın; burada $\varphi$ ve $\Phi$ standart normal yoğunluk ve dağılım fonksiyonudur. $f_0(x) = (1 - \varepsilon)(2\pi)^{-1/2} e^{-\rho_c(x)}$ olsun. $f_0$'ın bir yoğunluk olduğunu ve bir $h$ yoğunluğu için $f_0 = (1 - \varepsilon)\varphi + \varepsilon h$ olduğunu gösterin. $f_0(x - \mu)$ yoğunluğu için bir $\mu$ konumunun en çok olabilirlik kestiricisinin, eşiği $c$ olan Huber kestiricisi olduğunu gösterin. $c = 1.345$ için $\varepsilon$'u hesaplayın. Huber, bu $f_0$'ın kirletilmiş normal ailesinin en elverişsiz üyesi olduğunu ispatladı.
:::

::: exercise exr:linm-poly-table {level=2 compute=true}
@sec:linm-basis kısmındaki tablonun RSS ve taşınmış koşul sayısı sütunlarını hesaplayın. Sonra ham koşul sayılarını çift duyarlıkla hesaplayın. Hangi dereceden başlayarak değerleriniz tabloyla uyuşmaz ve neden?
:::

::: exercise exr:linm-lean {level=2 lean=true}
Mathlib ile Lean'de `K`, ortogonal izdüşümü olan, gerçek bir `E` iç çarpım uzayının bir alt uzayı olsun. Her `y` için `y - K.starProjection y` artığının `Kᗮ` içinde olduğunu ve her `w ∈ K`'ya ortogonal olduğunu ifade edip ispatlayın; bu, @sec:linm-opening kısmındaki olgudur. Mathlib'in bunu veren lemmasını bulun.
:::

::: lean exr:linm-lean
:::

::: exercise exr:linm-log-log {level=2 compute=true}
$w$ libre cinsinden ağırlık olmak üzere, $\log y$'nin $\log w$ ve $\log \text{hp}$ üzerine, sonra yalnızca $\log w$ üzerine en küçük kareler uyumunu bulun. Katsayıları ve $R^2$'yi verin. Ağırlık $\%1$ arttığında yakıt ekonomisi yüzde kaç değişir?
:::

::: exercise exr:linm-model-year {level=2 compute=true}
Yakıt ekonomisinin 1000 libre cinsinden ağırlık ve beygir gücü üzerine uyumuna model yılını ekleyin. Katsayıları ve $R^2$'yi verin, sonra beygir gücünü çıkarıp yeniden uydurun. Sabit bir ağırlıkta yakıt ekonomisi yılda ne kadar iyileşti? Bu neden, ortalama yakıt ekonomisinin 1970'ten 1982'ye değişiminden farklıdır?
:::

::: exercise exr:linm-quantile-fuel-use {level=3 compute=true}
$100/y$ yakıt tüketiminin 1000 libre cinsinden ağırlık üzerine regresyon kantillerini $\tau = 0.1$, $0.5$ ve $0.9$ için uydurun. Doğruları, her birinin altındaki otomobil sayısını ve 0.9 ile 0.1 doğruları arasındaki 2000 ve 5000 libredeki farkı verin. @fig:linm-quantile ile karşılaştırın ve değişikliği açıklayın.
:::

## Konuşalım

1. 10\. dereceden polinomun $R^2$'si kübik spline'ınkinden yüksektir. Hangisini rapor ederdiniz ve neden?
2. Bir meslektaşınız, Cook uzaklığı en büyük olan beş otomobili çıkarıp yeniden uyduruyor. Bu ne zaman dürüsttür, ne zaman değildir?
3. Huber kestiricisi normal modelde etkinliğin $\%5$'inden vazgeçer. Bu ne zaman iyi bir bedeldir?
4. Bir otomobil dergisi hangi otomobillerin “ağırlığına göre kötü” olduğunu söylemek istiyor. En küçük kareler doğrusunu mu, Huber doğrusunu mu, yoksa 0.1 regresyon kantilini mi kullanmalıdır?
5. Dosya kodlarını açıklamadığı için bir otomobilin menşei adından çıkarıldı. Bir okur, böyle bir adıma dayanan bir sonuca ne kadar güvenmelidir?
