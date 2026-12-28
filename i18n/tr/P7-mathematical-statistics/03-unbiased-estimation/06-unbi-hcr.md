---
title: Türev kullanmayan sınırlar
source: content/P7-mathematical-statistics/03-unbiased-estimation/06-unbi-hcr.md
source_hash: "69fb2fa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cramér-Rao alt sınırı $P_\theta$'yı ona yakın dağılımlarla karşılaştırır. Tek bir başka $P_{\theta'}$ dağılımı için türev gerekmez.

## İki dağılım yeter

::: theorem thm:unbi-hcr (Hammersley-Chapman-Robbins sınırı) {lean="none: not in Mathlib"}
$\{P_\theta : \theta \in \Theta\}$ herhangi bir model, $\theta, \theta' \in \Theta$ olsun, $P_{\theta'}$, $P_\theta$'ya göre mutlak sürekli ve $L = \frac{dP_{\theta'}}{dP_\theta}$ olsun. Şu sayının pozitif ve sonlu olduğunu varsayın:
$$ \chi^2 = E_\theta (L - 1)^2 $$ {#eq:unbi-chi}
$T$, gerçek bir $\psi(\theta)$'nın $E_\theta T^2 < \infty$ olan bir yansız kestiricisi olsun. O zaman
$$ \operatorname{Var}_\theta T \ge \frac{(\psi(\theta') - \psi(\theta))^2}{\chi^2} . $$ {#eq:unbi-hcr}
Eşitlik ancak ve ancak bir $c$ sayısı için $P_\theta$ altında hemen hemen kesin olarak $T = \psi(\theta) + c \, (L - 1)$ ise geçerlidir.
:::

::: proof
$E_\theta (L - 1) = 0$'dır. $T$ ve $L$'nin kareleri $P_\theta$ altında integrallenebilir olduğundan $\psi(\theta') = E_{\theta'} T = E_\theta (T L)$ olur. Demek ki
$$ \psi(\theta') - \psi(\theta) = E_\theta ( T (L - 1) ) = E_\theta ( (T - \psi(\theta))(L - 1) ) . $$
@thm:cauchy-schwarz-expectation gereğince bunun karesi en çok $\operatorname{Var}_\theta T \cdot \chi^2$'dir. Eşitlik, $T - \psi(\theta)$'nın $L - 1$'in bir katı olması demektir, çünkü $\chi^2 > 0$'dır.
:::

$\chi^2$ sayısına $P_{\theta'}$'nün $P_\theta$'ya ki-kare uzaklığı denir. $\theta'$ üzerinden supremum alabiliriz. Hem @eq:unbi-hcr sınırına hem de bu supremuma **Hammersley-Chapman-Robbins sınırı** (Hammersley-Chapman-Robbins bound) denir [@hammersley1950; @chapmanrobbins1951].

::: example ex:unbi-hcr-poisson (Yine sessiz bir saniyenin olasılığı)
Toplamı $S$ olan $n \ge 2$ Poisson sayımı ve iki $\lambda$ ve $\lambda'$ hızı için
$$ L = e^{-n(\lambda' - \lambda)} \Big( \frac{\lambda'}{\lambda} \Big)^S , \qquad \chi^2 = E_\lambda L^2 - 1 = e^{n (\lambda' - \lambda)^2/\lambda} - 1 . $$ {#eq:unbi-chi-poisson}
$\psi(\lambda) = e^{-\lambda}$ ve $\lambda' = \lambda (1 - \frac1n)$ alın. @eq:unbi-hcr sınırının payı $e^{-2\lambda} (e^{\lambda/n} - 1)^2$'dir ve $\chi^2 = e^{\lambda/n} - 1$'dir. Demek ki sınır, en iyi yansız kestiricinin varyansına, yani $10$ yerine $n$ konmuş @eq:unbi-silent-variance değerine tam olarak eşittir. Bunun nedeni $L$'nin $(1 - \frac1n)^S$'nin bir katı olmasıdır.

$\lambda' \to \lambda$ iken sınır, Cramér-Rao alt sınırı olan $\frac{\lambda}{n} e^{-2\lambda}$'ya yakınsar (@fig:unbi-hcr (b)).
:::

## Ucu hareket eden bir yoğunluk

::: example ex:unbi-uniform (Bir aralık üzerinde düzgün dağılımlar)
$X_1, \ldots, X_n$ bağımsız ve $(0, \theta)$ üzerinde düzgün dağılımlı olsun, $\theta > 0$. $M$ maksimumu yeterlidir ve $(0, \theta)$ üzerindeki yoğunluğu $n m^{n - 1} \theta^{-n}$'dir. $M$ tamdır: her $\theta > 0$ için $\int_0^\theta g(m) m^{n - 1} \, dm = 0$ ise hemen her yerde $g = 0$'dır (@thm:ldiff-ftc). $E_\theta M = \frac{n}{n + 1} \theta$ ve $E_\theta M^2 = \frac{n}{n + 2} \theta^2$ eşitliklerinden, $\theta$'nın en iyi yansız kestiricisi şudur:
$$ \frac{n + 1}{n} M , \qquad \text{varyansı } \frac{\theta^2}{n(n + 2)} . $$ {#eq:unbi-uniform-variance}
$\theta' > \theta$ için $P_{\theta'}$ dağılımı $P_\theta$'ya göre mutlak sürekli değildir. Bu yüzden $0 < u < 1$ ile $\theta' = (1 - u) \theta$ olsun. O zaman $M \le \theta'$ ise $L = (1 - u)^{-n}$, değilse $0$'dır ve $\chi^2 = (1 - u)^{-n} - 1$ olur. Her yansız kestiricinin varyansı en az şudur:
$$ \theta^2 \sup_{0 < u < 1} \frac{u^2}{(1 - u)^{-n} - 1} . $$ {#eq:unbi-uniform-bound}
$n = 10$ için en büyük değer, $u = 0.131$ uzaklığında $0.00559 \, \theta^2$'dir. En iyi yansız kestiricinin varyansı $\frac{\theta^2}{120} = 0.00833 \, \theta^2$'dir (@fig:unbi-hcr (a)).
:::

::: figure fig:unbi-hcr {fig=p7-unbi-hcr width=1.0 panels=2}
$n = 10$ için, iki parametrenin uzaklığının fonksiyonu olarak sınır. Kesikli çizgi en iyi yansız kestiricinin varyansıdır. (a) $\theta = 1$ olan düzgün dağılımlar. Sınır en büyük değeri $0.00559$'u $u = 0.131$ noktasında alır (nokta). (b) $\lambda = 3.6$ olan Poisson sayımları ve $e^{-\lambda}$ hedefi, $10^{-4}$ birimiyle. Eğri $2.69$ olan Cramér-Rao alt sınırından başlar (içi boş nokta). $0.36$ uzaklığında (nokta) kesikli çizgiye ulaşır.
:::

Varyans $\frac1n$ değil, $\frac{1}{n^2}$ mertebesindedir. @eq:unbi-uniform-bound içindeki supremumun $n^2$ katı, @exr:unbi-hcr-constant gereğince $0.6476$'ya yakınsar. Cramér-Rao formülü, log-yoğunluğun sabit türevi $-\frac n\theta$'dan, $\frac{\theta^2}{n^2}$ “alt sınırını” verirdi. @eq:unbi-uniform-variance içindeki varyans bunun altındadır.

::: check chk:unbi-hcr
1. $X$'in dağılımı $N(\theta, 1)$ olsun. $\theta' = \theta + h$ için $\chi^2 = e^{h^2} - 1$ olduğunu gösterin ve $\psi(\theta) = \theta$ için en iyi @eq:unbi-hcr sınırını bulun.
2. $n = 1$ için @eq:unbi-uniform-bound sınırını hesaplayın. O zaman en iyi yansız kestiricinin varyansı nedir?
3. $\Theta$ tam sayılar kümesi ve $X$'in dağılımı $N(\theta, 1)$ olsun. @thm:unbi-hcr, $\theta$'nın bir yansız kestiricisinin varyansı için hangi sınırı verir?
:::
