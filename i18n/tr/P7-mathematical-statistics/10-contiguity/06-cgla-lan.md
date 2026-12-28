---
title: Yerel asimptotik normallik
source: content/P7-mathematical-statistics/10-contiguity/06-cgla-lan.md
source_hash: "cc868641"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi pürüzsüz bir modelden büyük bir örneklem alır ve parametreyi $1/\sqrt n$ mertebesinde kaydırırız.

$X_1, X_2, \ldots$ bağımsız ve dağılımları $P_\theta$ olsun; $P_\theta^n$, $(X_1, \ldots, X_n)$'nin dağılımı olsun. $s = s_{\theta_0}$ ve $I = I(\theta_0)$ yazarız.

::: theorem thm:cgla-lan (Yerel asimptotik normallik) {lean="none: not in Mathlib"}
Model, $\Theta \subseteq \mathbb{R}^k$'nin bir iç noktası olan $\theta_0$'da karesel ortalamada türevlenebilir olsun. O zaman $P_{\theta_0}^n$ altında
$$ \Delta_n = \frac{1}{\sqrt n} \sum_{i=1}^n s(X_i) \Rightarrow N(0, I) , $$ {#eq:cgla-delta}
olur ve $\mathbb{R}^k$'deki bütün $h_n \to h$ vektörleri için şu sağlanır:
$$ \ln \frac{dP^n_{\theta_0 + h_n/\sqrt n}}{dP^n_{\theta_0}} = h^{\mathsf T} \Delta_n - \tfrac12 h^{\mathsf T} I h + o_P(1) . $$ {#eq:cgla-lan}
:::

@eq:cgla-delta ve @eq:cgla-lan, $E_{\theta_0} s = 0$ ve $E_{\theta_0} s s^{\mathsf T} = I$ olan bir $s$ fonksiyonu için sağlanıyorsa, modelin $\theta_0$ iç noktasında **yerel asimptotik normallik** (local asymptotic normality) özelliği vardır. $I$ matrisi tekil olabilir. Verilen bir $h$ için $\theta_0 + h/\sqrt n$'deki dağılımlar bütün büyük $n$'ler için vardır. Başka deney dizilerinin de, bu biçimde bir açılımla, bu özelliği vardır (@exr:cgla-regression).

*İspatın planı.* Verilen bir $x$'te $\ln p_\theta(x)$'in türevi olmayabilir. Bu yüzden $\sqrt{p_\theta}$ ile açarız. Birinci mertebe $h^{\mathsf T} \Delta_n$'yi ve ilk $-\frac14 h^{\mathsf T} I h$'yi, kareler de ikincisini verir.

::: proof
Bütün olasılıklar ve ortalamalar $P_{\theta_0}$ altındadır. $p = p_{\theta_0}$, $q_n = p_{\theta_0 + h_n/\sqrt n}$ ve $g(x) = h^{\mathsf T} s(x)$ olsun. @prop:cgla-dqm-score gereğince $E g(X_1) = 0$ ve $E g(X_1)^2 = h^{\mathsf T} I h$'dir. Merkezî limit teoremi (@thm:lind-multivariate) @eq:cgla-delta ifadesini verir.

*Adım 1.* $W_{ni} = 2 \big( \sqrt{q_n/p} \, (X_i) - 1 \big)$ koyalım. Şunu gösteririz:
$$ e_n = E \big( \sqrt n \, W_{n1} - g(X_1) \big)^2 \to 0 . $$ {#eq:cgla-w-close}
$W_{ni} \ge -2$ değişkeni $p(X_i) > 0$ olan yerde, yani $1$ olasılıkla tanımlıdır. @eq:cgla-dqm içindeki, $\{p > 0\}$ üzerinden ve $h$ yerine $h_n/\sqrt n$ ile alınan integrali $4n$ ile çarparız. Bu, $E \big( \sqrt n \, W_{n1} - h_n^{\mathsf T} s(X_1) \big)^2 = 4n \cdot o(\lvert h_n \rvert^2/n) \to 0$ verir. Ayrıca $E \big( (h_n - h)^{\mathsf T} s(X_1) \big)^2 \to 0$ olur.

*Adım 2.* $W_{n1}$'in ortalaması $2 \int \sqrt{q_n p} \, d\mu - 2 = - H^2(P_{\theta_0 + h_n/\sqrt n}, P_{\theta_0})$'dır. @eq:cgla-hellinger gereğince $E \sum_i W_{ni} \to - \frac14 h^{\mathsf T} I h$ olur. Bağımsız değişkenlerin bir toplamının varyansı şunu verir:
$$ \operatorname{Var} \Big( \sum_{i=1}^n W_{ni} - h^{\mathsf T} \Delta_n \Big) \le n \, E \Big( W_{n1} - \frac{g(X_1)}{\sqrt n} \Big)^2 = e_n \to 0 . $$
Chebyshev eşitsizliği gereğince şu sağlanır:
$$ \sum_{i=1}^n W_{ni} = h^{\mathsf T} \Delta_n - \tfrac14 h^{\mathsf T} I h + o_P(1) . $$ {#eq:cgla-w-sum}

*Adım 3.* Cauchy-Schwarz eşitsizliği ve @eq:cgla-w-close gereğince şu sağlanır:
$$ E \big\lvert n W_{n1}^2 - g(X_1)^2 \big\rvert \le \sqrt{e_n} \, \Big( E \big( \sqrt n \, W_{n1} + g(X_1) \big)^2 \Big)^{1/2} \to 0 . $$
Demek ki $\sum_i W_{ni}^2$ ile $\frac1n \sum_i g(X_i)^2$'nin farkı $o_P(1)$'dir. İkincisi büyük sayılar yasası (@prop:slaw-iid-truncation) gereğince $h^{\mathsf T} I h$'ye gider. Şimdi $\varepsilon > 0$ ve $c_n = \frac12 \varepsilon \sqrt n$ olsun. $\sqrt n \, \lvert W_{n1} \rvert > 2 c_n$ ise $\lvert g(X_1) \rvert > c_n$ ya da $\lvert \sqrt n \, W_{n1} - g(X_1) \rvert > c_n$'dir. Buradan şu çıkar:
$$ \begin{aligned} P \Big( \max_{i \le n} \lvert W_{ni} \rvert > \varepsilon \Big) &\le n P \big( \sqrt n \, \lvert W_{n1} \rvert > 2 c_n \big) \\ &\le \frac{n}{c_n^2} \Big( E \big[ g(X_1)^2 \, \mathbf{1} \{ \lvert g(X_1) \rvert > c_n \} \big] + e_n \Big) . \end{aligned} $$
Burada $n/c_n^2 = 4/\varepsilon^2$'dir ve parantezin içi baskın yakınsaklık gereğince $0$'a gider.

*Adım 4.* $\lvert x \rvert \le \frac12$ için $\ln(1 + x) = x - \frac12 x^2 + x^2 \varrho(x)$ yazalım. O zaman $\varrho$, $\varrho(0) = 0$ ile süreklidir. Adım 3 gereğince $\max_i \lvert W_{ni} \rvert \le 1$ olayının olasılığı $1$'e gider. Bu olayda verideki bütün $q_n/p$ oranları pozitiftir ve şu sağlanır:
$$ \ln \prod_{i=1}^n \frac{q_n}{p}(X_i) = 2 \sum_{i=1}^n \ln \big( 1 + \tfrac12 W_{ni} \big) = \sum_{i=1}^n W_{ni} - \tfrac14 \sum_{i=1}^n W_{ni}^2 + r_n , $$
Burada $\lvert r_n \rvert \le \frac12 \max_i \lvert \varrho(\frac12 W_{ni}) \rvert \, \sum_i W_{ni}^2$'dir. Adım 3 gereğince maksimum $o_P(1)$'dir ve toplam olasılıkta yakınsar. Demek ki $r_n = o_P(1)$'dir. @eq:cgla-w-sum ve kareler toplamının limitiyle birlikte bu, @eq:cgla-lan ifadesidir.
:::

::: example ex:cgla-laplace-lan (Laplace dağılımı)
@ex:cgla-laplace içindeki $\theta_0 = 0$ için teorem şunu söyler:
$$ \sum_{i=1}^n \Big( \lvert X_i \rvert - \Big\lvert X_i - \frac{h}{\sqrt n} \Big\rvert \Big) = \frac{h}{\sqrt n} \sum_{i=1}^n \operatorname{sgn} X_i - \frac{h^2}{2} + o_P(1) . $$
Sol taraf, $h$'nin, her $\sqrt n \, X_i$ noktasında bir köşesi olan bir fonksiyonudur. Limitte bütün köşeler birlikte bir parabol oluşturur (@fig:cgla-parabola).
:::

::: figure fig:cgla-parabola {fig=p7-cgla-parabola width=0.98 panels=2}
Laplace dağılımından gelen bir örneklem için, $h$'nin fonksiyonları olarak, olabilirlik oranının $\ln (dP^n_{h/\sqrt n}/dP^n_0)$ logaritması (düz) ve onun $h \Delta_n - \frac12 h^2$ parabolü (kesikli). (a) $n = 20$. (b) $n = 200$. Eksendeki işaretler, düz eğrinin köşelerinin bulunduğu $\sqrt n \, X_i$ noktalarıdır.
:::

## Bundan çıkanlar

::: corollary cor:cgla-linear (Yerel bir alternatif altında istatistikler) {lean="none: rests on thm:cgla-lan"}
Modelin, @eq:cgla-delta içindeki $\Delta_n$ ile, $\theta_0$'da yerel asimptotik normalliği olsun ve $h_n \to h$ olsun.

1. $P^n_{\theta_0 + h_n/\sqrt n}$ ve $P^n_{\theta_0}$ dağılımları karşılıklı bitişiktir.
2. $E_{\theta_0} \psi = 0$ ve $E_{\theta_0} \lvert \psi \rvert^2 < \infty$ olan bir $\psi \colon \mathcal{X} \to \mathbb{R}^m$ verilsin. $\theta_0$ altında $Y_n = n^{-1/2} \sum_i \psi(X_i) + o_P(1)$ olsun. O zaman $\theta_0 + h_n/\sqrt n$ altında şu sağlanır:
$$ Y_n \Rightarrow N \big( E_{\theta_0} [ \psi \, s^{\mathsf T} ] \, h , \; E_{\theta_0} [ \psi \, \psi^{\mathsf T} ] \big) . $$ {#eq:cgla-linear}
:::

::: proof
*Madde 1.* @eq:cgla-lan gereğince oranın logaritması, $\sigma^2 = h^{\mathsf T} I h$ ile, $N(-\frac12 \sigma^2, \sigma^2)$'ye yakınsar. Demek ki @cor:cgla-log-normal uygulanabilir.

*Madde 2.* $(\psi, s)(X_i)$ vektörleri için @thm:lind-multivariate gereğince $(n^{-1/2} \sum_i \psi(X_i), \Delta_n)$ çiftinin $\theta_0$ altında normal bir limit dağılımı vardır. @eq:cgla-lan gereğince $Y_n$ ile oranın logaritmasının da ortak normal bir limit dağılımı vardır ve kovaryansı $\tau = E_{\theta_0} [\psi \, s^{\mathsf T}] h$'dir. Şimdi @cor:cgla-shift sonucunu kullanın.
:::

- $\psi = s$ ile $\theta_0 + h_n/\sqrt n$ altında $\Delta_n \Rightarrow N(Ih, I)$ elde ederiz. $I$ tersinir ise $I^{-1} \Delta_n \Rightarrow N(h, I^{-1})$ olur.
- Sonlu sayıda $h_1, \ldots, h_J$ vektörü için oranların ortak bir limit dağılımı vardır, çünkü hepsi, $o_P(1)$ farkıyla, aynı $\Delta_n$'nin fonksiyonlarıdır.

::: check chk:cgla-lan
1. $N(\theta, 1)$ modeli için @eq:cgla-lan açılımını yazın. Hata ne kadar büyüktür?
2. $h^{\mathsf T} I h = 0$ olsun. @eq:cgla-lan iki dağılım hakkında ne söyler?
3. @eq:cgla-new-mass koşulu ispatın hangi adımında işe karışır?
:::
