---
title: Örtüşme ve doğruluk
source: content/C1-numerical-analysis/05-trigonometric-fft/02-tgi-aliasing.md
source_hash: "cae20389"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski filmlerde bir arabanın tekerlekleri bazen yavaşça geriye doğru dönüyor gibi görünür. Bunun nedeni, iki kare arasında tekerleğin neredeyse bir parmak aralığı daha dönmesidir. Örnekler de aynı etkiyi gösterir. @fig:tgi-aliasing, aynı 8 noktadan geçen $\cos x$ ve $\cos 9x$ dalgalarını gösterir.

::: figure fig:tgi-aliasing {fig=c1-tgi-aliasing width=0.95}
$[0, 2\pi]$ üzerinde $\cos x$ (siyah) ve $\cos 9x$ (vurgulu) dalgaları. $x_j = 2\pi j/8$ olan 8 noktada (noktalar) değerleri aynıdır, çünkü $e^{9ix_j} = e^{ix_j}$. Örnekler iki dalgayı birbirinden ayıramaz.
:::

$9 = 1 + 8$ olduğundan $e^{9ix_j} = e^{ix_j} \omega^{8j} = e^{ix_j}$ olur. Genel olarak, frekansı $k + mN$ olan dalga, $N$ noktada frekansı $k$ olan dalganın değerlerini alır. Yani $\cos 9x$ fonksiyonunun 8 noktadaki interpolasyon polinomu $\cos x$ olur: yüksek frekans, düşük bir frekansın adını almıştır. Buna **örtüşme** (aliasing) denir. Örtüşme nedeniyle $\tilde{c}_k$, frekansları $N$ modülünde $k$'ye denk olan bütün kesin katsayıları toplar.

## Örtüşme formülü

::: theorem thm:tgi-aliasing (Örtüşme formülü) {lean="none: Mathlib has Fourier series, but not their link with the discrete coefficients of the samples"}
$f(x) = \sum_{k \in \mathbb{Z}} c_k e^{ikx}$ ve $\sum_k \lvert c_k \rvert < \infty$ olsun. $\tilde{c}_k$, örneklerin $N$ noktadaki ayrık katsayıları olsun (@eq:tgi-coefficients). O zaman
$$ \tilde{c}_k = \sum_{m \in \mathbb{Z}} c_{k + mN} . $$ {#eq:tgi-aliasing}
$f$ fonksiyonunun trigonometrik interpolasyon polinomu $p$ için
$$ \lVert f - p \rVert_\infty \le 2 \sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert . $$ {#eq:tgi-alias-bound}
:::

::: proof
Seri mutlak yakınsak olduğundan toplama sırasını değiştirebiliriz:
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} \sum_{l \in \mathbb{Z}} c_l \, \omega^{jl} \omega^{-jk} = \sum_{l \in \mathbb{Z}} c_l \, \frac{1}{N} \sum_{j = 0}^{N - 1} \omega^{j(l - k)} . $$
İç toplam bir geometrik toplamdır. $l \equiv k \pmod N$ ise $N$ eder, değilse $(\omega^{N(l - k)} - 1)/(\omega^{l - k} - 1) = 0$ olur. Bu, @eq:tgi-aliasing eşitliğini verir.

Sınır için $f - p$ ifadesini $e^{ilx}$ dalgalarının serisi olarak yazın ve her kesin $c_l$ katsayısını izleyin. Önce $N = 2n + 1$ tek sayısını alalım. $\lvert l \rvert \le n$ ise $c_l$, $f$ içinde $e^{ilx}$ dalgasıyla, $\tilde{c}_l$ içinde de aynı dalgayla görünür ve ikisi birbirini götürür. $\lvert l \rvert > n$ ise $c_l$, $f$ içinde bir kez, $p$ içinde de $k \equiv l$ olan $\tilde{c}_k$ içinde bir kez görünür. Her dalganın modülü 1 olduğundan bu terimler $\lvert f(x) - p(x) \rvert$ değerine en çok $2 \lvert c_l \rvert$ ekler. Çift $N = 2n$ için $\lvert l \rvert < n$ ve $\lvert l \rvert > n$ durumlarında akıl yürütme aynıdır. $l \equiv n \pmod N$ olan bir katsayı $\tilde{c}_n$ içinde görünür ve $p$, modülü en çok $\lvert \tilde{c}_n \rvert$ olan $\tilde{c}_n \cos nx = \tilde{c}_n \cdot \frac{1}{2}(e^{inx} + e^{-inx})$ terimini içerir. Yani yine $c_l$ en çok $2 \lvert c_l \rvert$ ekler. Bir şey ekleyen bütün indislerde $\lvert l \rvert \ge N/2$ olur.
:::

Demek ki interpolasyon polinomu, yalnızca örnekler gerektirmesine ve integral gerektirmemesine rağmen, Fourier serisinin kuyruğu kadar iyidir.

@fig:tgi-coefficients, $N = 64$ için üç fonksiyonun ayrık katsayılarını gösterir. Fonksiyon ne kadar pürüzsüzse katsayılar o kadar hızlı azalır.

::: figure fig:tgi-coefficients {fig=c1-tgi-coefficients width=0.95}
$N = 64$ için ayrık katsayılar $\lvert \tilde{c}_k \rvert$, $k = 0, \dots, 32$ değerlerine karşı, 10'un kuvvetleri ölçeğinde: $e^{\sin x}$ (siyah), $1/(2 - \cos x)$ (vurgulu) ve $\lvert \sin x \rvert$ (içi boş, yalnızca çift $k$). $e^{\sin x}$ katsayıları $k = 14$ olduğunda $10^{-16}$ civarındaki yuvarlama düzeyine (kesikli çizgi) ulaşır. $1/(2 - \cos x)$ katsayıları her adımda $2 - \sqrt{3} = 0.268$ çarpanıyla azalır. $\lvert \sin x \rvert$ katsayıları ise $k^{-2}$ gibi azalır.
:::

$1/(2 - \cos x)$ için kesin katsayılar $c_k = (2 - \sqrt{3})^{\lvert k \rvert}/\sqrt{3}$ ve $\lvert \sin x \rvert$ için çift $k$'da $2/(\pi (1 - k^2))$ olur. Ayrık katsayılar bunlardan, @eq:tgi-aliasing içindeki katlanmış kuyruk kadar farklıdır.

## Geometrik yakınsama

@fig:tgi-coefficients içindeki hız, fonksiyonun gerçek eksenden ne kadar uzağa kadar analitik kaldığına bağlıdır. $1/(2 - \cos z)$ fonksiyonunun en yakın kutupları $\cos z = 2$ olan yerlerdedir, yani $a = \log(2 + \sqrt{3}) = 1.317$ olmak üzere $z = \pm i a$ noktalarındadır. Katsayıları $e^{-a \lvert k \rvert} = (2 - \sqrt{3})^{\lvert k \rvert}$ gibi azalır.

::: theorem thm:tgi-geometric (Geometrik yakınsama) {lean="none: the proof moves the path of the Fourier integral into the strip of analyticity, which Mathlib does not have for Fourier coefficients"}
$f$, $\mathbb{R}$ üzerinde $2\pi$-periyodik olsun ve $\lvert \operatorname{Im} z \rvert < a$ şeridinde analitik olan bir fonksiyona genişletilebilsin ve bu şeritte $\lvert f(z) \rvert \le M$ olsun. O zaman
$$ \lvert c_k \rvert \le M e^{-a \lvert k \rvert} \qquad (k \in \mathbb{Z}) , $$
ve $N$ noktadaki trigonometrik interpolasyon polinomu için
$$ \lVert f - p \rVert_\infty \le \frac{4M \, e^{-aN/2}}{1 - e^{-a}} . $$ {#eq:tgi-geometric}
:::

::: proof
$c_k$ için sınır, Cauchy teoremiyle @eq:cip-fourier-coefficient içindeki integral yolunu $[0, 2\pi]$ gerçek aralığından şeritteki paralel bir doğruya kaydırarak elde edilir. Bu, @exr:tgi-strip alıştırmasında yapılır. Sınır verildiğinde @eq:tgi-alias-bound uygulanır ve $k \ge N/2$ ile $k \le -N/2$ olan iki kuyruk $\lVert f - p \rVert_\infty \le 4M \sum_{l \ge 0} e^{-a(N/2 + l)}$ verir. Bu da @eq:tgi-geometric eşitsizliğidir.
:::

Böylece periyodik analitik bir fonksiyon için hata $e^{-aN/2}$ gibi azalır: eklenen her nokta çifti için sabit bir çarpanla. @fig:tgi-convergence bunu köşeli bir fonksiyonla karşılaştırır.

::: figure fig:tgi-convergence {fig=c1-tgi-convergence width=0.95}
$N = 4, 6, \dots, 64$ noktadaki trigonometrik interpolasyon polinomunun en büyük hatası, 10'un kuvvetleri ölçeğinde. $1/(2 - \cos x)$ için (vurgulu) hata, $N = 52$ civarında ulaşılan $10^{-15}$ yakınındaki yuvarlama düzeyine kadar kesikli çizgiyi $(2 - \sqrt{3})^{N/2} = e^{-aN/2}$ izler. $0$ ve $\pi$ noktalarında köşesi olan $\lvert \sin x \rvert$ için (siyah) hata yalnızca $1/N$ gibi azalır.
:::

$\lvert \sin x \rvert$ fonksiyonunun köşesi, $c_k$ katsayılarının $k^{-2}$ gibi azalmasına yol açar, bu yüzden @eq:tgi-alias-bound içindeki kuyruk $1/N$ büyüklüğündedir.

## Periyodik fonksiyonlar için yamuk kuralı

Sıfırıncı ayrık katsayı örneklerin ortalamasıdır ve $2\pi \tilde{c}_0$, $\int_0^{2\pi} f \, dx = 2\pi c_0$ için [[trapezoidal-rule|yamuk kuralı]]dır. Periyodik bir fonksiyonda iki uç nokta aynı noktadır ve her nokta $h = 2\pi/N$ ağırlığını alır. $k = 0$ için örtüşme formülü bunun hatasını hemen verir.

::: proposition prop:tgi-trapezoid-periodic (Periyodik fonksiyonlar için yamuk kuralı) {lean="none: the proof needs the aliasing formula, which this library has not stated yet"}
$T_N = \frac{2\pi}{N} \sum_{j = 0}^{N - 1} f(x_j)$ olsun. @thm:tgi-aliasing varsayımı altında
$$ T_N - \int_0^{2\pi} f(x) \, dx = 2\pi \sum_{m \ne 0} c_{mN} . $$
@thm:tgi-geometric varsayımı altında $\bigl\lvert T_N - \int_0^{2\pi} f \, dx \bigr\rvert \le 4\pi M/(e^{aN} - 1)$.
:::

::: proof
@eq:tgi-aliasing gereğince $T_N = 2\pi \tilde{c}_0 = 2\pi \sum_m c_{mN}$ olur ve $m = 0$ terimi integraldir. $\lvert c_{mN} \rvert \le M e^{-a \lvert m \rvert N}$ ile hata en çok $4\pi M \sum_{m \ge 1} e^{-amN} = 4\pi M/(e^{aN} - 1)$ olur.
:::

Bunu, bir aralıkta $O(h^2)$ veren @thm:trapezoidal-error ile karşılaştırın. $\int_0^{2\pi} dx/(2 - \cos x) = 2\pi/\sqrt{3}$ için $N = 4, 8, 16$ ile hatalar $3.8 \cdot 10^{-2}$, $1.9 \cdot 10^{-4}$ ve $5.1 \cdot 10^{-9}$ olur. $N = 32$ için yalnızca yuvarlama kalır. Bir aralıktaki $h^2$ terimi uçlardaki türevlerden gelir ve periyodik bir fonksiyonda bu terim sadeleşir. Trefethen ve Weideman [@trefethen2014] bu olguyu ve birçok kullanımını inceler. Bölüm 6, Euler-Maclaurin formülüyle bu konuya geri döner.

::: pitfall pit:tgi-not-periodic
Geometrik hız, türevleriyle birlikte periyodik olan bir fonksiyon ister. $f$, $[0, 2\pi]$ üzerinde pürüzsüz ama $f(0) \ne f(2\pi)$ ise periyodik genişlemesi sıçrar, katsayılar yalnızca $1/k$ gibi azalır ve interpolasyon polinomu her $N$ için sıçramanın yakınında fonksiyonu aşar. O zaman @sec:tgi-chebyshev içindeki gibi Chebyshev noktalarını kullanın.
:::

::: check chk:tgi-aliasing
1. $N = 8$ noktada, $\{-20, \dots, 20\}$ içindeki hangi frekanslar $k = 3$ frekansıyla örtüşür?
2. $\cos 9x$ fonksiyonunun 8 noktadaki ayrık katsayılarını bulmak için @eq:tgi-aliasing kullanın.
3. $e^{\sin x}$ için $N = 8$ ile yamuk kuralının hatası $1.3 \cdot 10^{-6}$'dır. Katsayılar $1/(2^{k} k!)$ gibi azalıyorsa $N = 12$ için hata yaklaşık ne kadardır?
:::
