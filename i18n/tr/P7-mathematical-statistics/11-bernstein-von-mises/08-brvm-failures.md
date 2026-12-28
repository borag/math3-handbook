---
title: Teoremin geçerli olmadığı yerler
source: content/P7-mathematical-statistics/11-bernstein-von-mises/08-brvm-failures.md
source_hash: "09060e67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:brvm-main pürüzsüz bir model, bir iç nokta ve sabit, sonlu bir boyut gerektirir.

## Sıçraması olan bir yoğunluk

::: proposition prop:brvm-uniform (Düzgün bir dağılımın ucu) {lean="none: not in Mathlib"}
$P_\theta$, $(0, \theta)$ üzerindeki düzgün dağılım ve $\Theta = (0, \infty)$ olsun ve önselin $\theta_0$ yakınında, $\theta_0$'da sürekli olan ve $\pi(\theta_0) > 0$ koşulunu sağlayan bir yoğunluğu olsun. $M_n = \max(X_1, \ldots, X_n)$ olsun ve $\mathcal{E}_0$, ortalaması $\theta_0$ olan üstel dağılım olsun. $\theta$'nın dağılımı $\Pi_n$ ise, $t = n (\theta - M_n)$'nin dağılımı ile $\mathcal{E}_0$ arasındaki $d_{TV}$ uzaklığı $P_{\theta_0}$ altında $1$ olasılıkla $0$'a gider.
:::

::: proof
Olabilirlik, $\theta > M_n$ için $L_n(\theta) = \theta^{-n}$, $\theta < M_n$ için $0$'dır. $0 < \varepsilon < \theta_0$ için $P(M_n \le \theta_0 - \varepsilon) = (1 - \frac{\varepsilon}{\theta_0})^n$ olduğundan $1$ olasılıkla $M_n \to \theta_0$ olur (@thm:borel-cantelli-first). Bütün $n$'ler için $M_n < \theta_0$ olan böyle bir veri sabitleyin. $\varrho > 0$, $\lvert \theta - \theta_0 \rvert \le \varrho$ için $\pi(\theta) \le 2 \pi(\theta_0)$ olacak biçimde seçilsin ve $n$, $M_n > \theta_0 - \varrho$ olacak kadar büyük olsun.

*$M_n$'nin yakınında.* $M_n < \theta < M_n + \varrho$ için $t$'nin yoğunluğu şununla orantılıdır:
$$ w_n(t) = \frac{\pi(M_n + t/n)}{\pi(\theta_0)} \Big( 1 + \frac{t}{n M_n} \Big)^{-n} , \qquad 0 < t < n \varrho , $$
$t \ge n \varrho$ için $w_n(t) = 0$ alırız. O zaman $w_n(t) \to v(t) = e^{-t/\theta_0}$ olur. $x \ge 0$ için $(1 + \frac xn)^n$ sayıları $n$ ile artar ve $M_n < \theta_0$'dır. Bu yüzden $n \ge 2$ için $w_n(t) \le 2 (1 + \frac{t}{2 \theta_0})^{-2}$'dir ve bu fonksiyonun integrali sonludur. Baskın yakınsaklıkla $\int_0^\infty \lvert w_n - v \rvert \, dt \to 0$ ve $W_n = \int_0^\infty w_n \, dt \to \theta_0$ olur. @eq:brvm-weights gereğince, $t$'nin $\theta < M_n + \varrho$'ya kısıtlanmış ve normalleştirilmiş sonsal dağılımının $\mathcal{E}_0$'a uzaklığı $0$'a gider.

*$M_n$'den uzakta.* Aynı birimlerle olabilirliğin integralinin kalanı şudur:
$$ r_n = \frac{n}{\pi(\theta_0)} \int_{\{\theta \ge M_n + \varrho\}} \Big( \frac{M_n}{\theta} \Big)^n \pi(d\theta) \le \frac{n}{\pi(\theta_0)} \Big( \frac{\theta_0}{\theta_0 + \varrho} \Big)^n \to 0 . $$
Demek ki $\Pi_n \{ \theta \ge M_n + \varrho \} = \frac{r_n}{W_n + r_n} \to 0$ olur. @eq:brvm-condition gereğince kısıtlama sonsal dağılımı bu uzaklık kadar değiştirir.
:::

Genişlik $\frac1n$'dir ve limit normal değildir (@fig:brvm-uniform). $n (\theta_0 - M_n) \Rightarrow \mathcal{E}_0$ da geçerli olduğundan, $M_n$'den $\theta$'nın $(1 - \alpha)$-kantiline kadar olan aralık $\theta_0$'ı, $1 - \alpha$'ya giden bir olasılıkla içerir.

::: example ex:brvm-uniform-ten (Maksimumu $0.9$ olan on değer)
$\frac1\theta$ önsel yoğunluğunu alın. İntegrali sonlu değildir, ama sonsal dağılım bir olasılık dağılımıdır: $x \ge M_n$ için $\Pi_n \{ \theta > x \} = (M_n/x)^n$'dir. Burada $\Pi_n \{ \theta > 1 \} = 0.9^{10} = 0.3487$'dir ve ortalaması $0.9$ olan üstel dağılım $e^{-1/0.9} = 0.3292$ verir. Sonsal kütlesi $0.95$ olan aralık $(0.9, 1.214)$, üstel dağılıma göre ise $(0.9, 1.170)$'tir.
:::

::: figure fig:brvm-uniform {fig=p7-brvm-uniform width=0.98 panels=2}
$M_n = 0.9$ için $t = n (\theta - M_n)$'nin sonsal yoğunluğu: $\frac1\theta$ önsel yoğunluğu için (düz) ve ortalaması $2$, varyansı $0.2$ olan bir gama önseli için (noktalı). Ortalaması $0.9$ olan üstel yoğunluk kesiklidir. (a) $n = 10$. (b) $n = 100$.
:::

## Kenar ve daha çok parametre

*Bir sınır noktası.* $\Theta = [0, \infty)$ ve $\theta_0 = 0$ ile $P_\theta = N(\theta, 1)$ olsun. Büyük $n$ için $\sqrt n \, \theta$'nın dağılımı, $N(\sqrt n \, \bar X, 1)$'in $[0, \infty)$'a kısıtlamasına yakındır. İki kantil arasındaki aralık $0$'ı hiçbir zaman içermez, dolayısıyla gerçek değerdeki kapsaması $0$'dır (@exr:brvm-boundary).

*Sonsuz sayıda parametre.* O zaman sonsal kütlesi $1 - \alpha$ olan kümeler güven kümesi olmayabilir. İki sonucu ispatsız ifade ediyoruz.

- Dennis Cox, normal bir önselle bilinmeyen bir fonksiyonu inceledi. $1$ önsel olasılıkla şu geçerlidir: hangi $\varepsilon > 0$ alınırsa alınsın, böyle birçok bölgenin kapsaması $n \to \infty$ iken sonsuz sayıda kez $\varepsilon$'dan küçük olur [@cox1993].
- David Freedman, $i \ge 1$ için, $e_i$ ve $\theta_i$ bağımsız ve normal olmak üzere, $X_i = \theta_i + n^{-1/2} e_i$'yi inceledi; burada $\theta_i$'nin varyansı $\alpha > 1$ ile $i^{-\alpha}$ gibi azalır. Önsele göre hemen hemen herhangi bir gerçek değer alın. Büyük $n$ için, gerçek değer ile sonsal ortalama arasındaki uzaklığın karesinin varyansı, sabit gerçek değer altında, sonsal dağılım altındakinden küçüktür. Ayrıca bir $n$ dizisi boyunca iki merkezin standart sapma cinsinden farkı sonsuza gider [@freedman1999]. Daha basit bir durum @exr:brvm-sequence alıştırmasıdır.

*Büyüyen bir boyut.* $k$, $n$ ile birlikte büyüsün. Anya Katsevich, modele bağlı bir katsayı farkıyla, genelleştirilmiş doğrusal modellerde ve multinom verilerde teorem için $n \gg k^2$'nin yeterli olduğunu gösterdi [@katsevich2024]. İkinci bir makale Laplace yönteminin normal dağılımını inceler ve orada $n \gg k^2$ genel olarak gereklidir (Kasım 2026 sürümü, [@katsevich2023]).

::: check chk:brvm-failures
1. Düzgün aile @thm:brvm-main teoreminin hangi koşulunu sağlamaz?
2. @ex:brvm-uniform-ten içinde $n = 20$ ve $M_n = 0.9$ olsun. $\theta > 1$'in kesin sonsal olasılığını bulun.
:::
