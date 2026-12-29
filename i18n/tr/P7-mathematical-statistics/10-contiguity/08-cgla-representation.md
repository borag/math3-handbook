---
title: Limit deneyi
source: content/P7-mathematical-statistics/10-contiguity/08-cgla-representation.md
source_hash: "c2f84759"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:cgla-lan gereğince $\theta_0$ yakınındaki bütün olabilirlik oranları tek bir $\Delta_n$ vektörünün fonksiyonlarıdır. Bu, $\Delta_n$'nin fonksiyonu olmayan istatistikler hakkında ne söyler?

$I$, özdeğerleri pozitif olan simetrik bir $k \times k$ matris olsun. $N(h, I^{-1})$, $h \in \mathbb{R}^k$, dağılımlarının ailesine **Gauss öteleme deneyi** (Gaussian shift experiment) denir: tek bir $X$ vektörünü gözleriz ve yalnızca ortalaması bilinmez. Olabilirlik oranları şunlardır:
$$ \frac{dN(h, I^{-1})}{dN(0, I^{-1})}(x) = \exp \big( h^{\mathsf T} I x - \tfrac12 h^{\mathsf T} I h \big) . $$ {#eq:cgla-gauss-ratio}
Bu, $\Delta_n$ yerine $I X$ ile ve hatasız olarak, @eq:cgla-lan açılımıdır.

$H$'deki bütün $h_0, \ldots, h_J$ için aşağıdaki koşul sağlanıyorsa, $(P_{n,h} : h \in H)$ deneyleri $(P_h : h \in H)$ deneyine *yakınsar*. $P_{n, h_0}$ altında $dP_{n, h_j}/dP_{n, h_0}$ oranlarının vektörü, dağılımda, $P_{h_0}$ altındaki $dP_{h_j}/dP_{h_0}$'ların vektörüne yakınsar. O zaman $(P_h)$ **limit deneyi**dir (limit experiment).

Modelin, tersinir bir $I$ ile, $\theta_0$'da yerel asimptotik normalliği olsun. O zaman $(P^n_{\theta_0 + h/\sqrt n} : h \in \mathbb{R}^k)$ deneyleri Gauss öteleme deneyine yakınsar. @fig:cgla-limit-experiment parayı gösterir. Bunu ispatlamak için @eq:cgla-lan biçimindeki iki oranı bölün. Hata $\theta_0 + h_0/\sqrt n$ altında $o_P(1)$ olarak kalır, çünkü dağılımlar bitişiktir. Ayrıca @cor:cgla-linear gereğince orada $\Delta_n \Rightarrow N(I h_0, I)$ olur. Bu, $X \sim N(h_0, I^{-1})$ için $I X$'in dağılımıdır.

::: figure fig:cgla-limit-experiment {fig=p7-cgla-limit-experiment width=0.98 panels=3}
Tura olasılığı $\frac12 + \frac{h}{\sqrt n}$ olan $n$ atıştaki $S$ tura için, $h = 0$ (düz) ve $h = 1$ (kesikli) ile, $\sqrt n \, (\frac Sn - \frac12)$'nin dağılımları; olasılıklar, noktaların $1/\sqrt n$ aralığına bölünmüş olarak gösterilir. (a) $n = 10$. (b) $n = 100$. (c) Limit: $N(h, \frac14)$'ten tek bir gözlem. Tek bir atışın $\frac12$'deki bilgisi $4$'tür.
:::

## Her limit, limitte bir kuraldır

$X$'in bir *rastgeleleştirilmiş istatistiği*, Kısım 2.2'deki gibi, $\mathbb{R}^k$'den $\mathbb{R}^m$'ye bir $\kappa(x, dt)$ [[probability-kernel|olasılık çekirdeğidir]]: $X = x$'i gözler ve $T$'yi $\kappa(x, \cdot)$ dağılımından çekeriz. Sıradaki sonuç **asimptotik temsil teoremi**dir (asymptotic representation theorem).

::: theorem thm:cgla-representation (Asimptotik temsil) {lean="none: not in Mathlib"}
Modelin, $\Theta \subseteq \mathbb{R}^k$'nin bir iç noktası olan $\theta_0$'da, tersinir bir $I$ ile, yerel asimptotik normalliği olsun. $T_n$, değerleri $\mathbb{R}^m$'de olan istatistikler olsun. Her $h \in \mathbb{R}^k$ için $\theta_0 + h/\sqrt n$ altında $T_n \Rightarrow L_h$ olsun. O zaman $\mathbb{R}^k$'den $\mathbb{R}^m$'ye, bütün $h$'ler için ortak, öyle bir $\kappa$ olasılık çekirdeği vardır ki her $h \in \mathbb{R}^k$ ve her $B$ Borel kümesi için
$$ L_h(B) = E \, \kappa(X, B) , \quad X \sim N(h, I^{-1}) , $$ {#eq:cgla-representation}
eşitliğini sağlar.
:::

::: proof
*Ortak bir limit.* $\theta_0$ altında hem $T_n$ hem $\Delta_n$ dağılımda yakınsar. Demek ki @thm:wconv-prokhorov gereğince her birinin dağılımları sıkıdır ve $(T_n, \Delta_n)$ çiftlerinin dağılımları da öyledir. Aynı teorem gereğince, boyunca $\theta_0$ altında $(T_n, \Delta_n) \Rightarrow (S, \Delta)$ olan bir alt dizi vardır. Burada $\Delta \sim N(0, I)$'dır.

*$h$'ye geçiş.* $h$'yi sabitleyin. @eq:cgla-lan ve dönüşüm teoremi gereğince, alt dizi boyunca, şu sağlanır:
$$ \Big( T_n , \frac{dP^n_{\theta_0 + h/\sqrt n}}{dP^n_{\theta_0}} \Big) \Rightarrow \big( S , \, e^{h^{\mathsf T} \Delta - \frac12 h^{\mathsf T} I h} \big) \quad \text{şunun altında: } \theta_0 . $$
Dağılımlar @cor:cgla-linear gereğince bitişiktir. Demek ki @thm:cgla-third-lemma, alt dizi boyunca $T_n$'nin $\theta_0 + h/\sqrt n$ altındaki limit dağılımını verir. Bu $L_h$ olmak zorundadır:
$$ L_h(B) = E \big[ \mathbf{1}_B(S) \, e^{h^{\mathsf T} \Delta - \frac12 h^{\mathsf T} I h} \big] . $$ {#eq:cgla-all-h}
Alt dizi ve $(S, \Delta)$ çifti $h$'ye bağlı değildir.

*Çekirdek.* $X = I^{-1} \Delta$ olsun, dolayısıyla $X \sim N(0, I^{-1})$ ve $h^{\mathsf T} \Delta = h^{\mathsf T} I X$'tir. $\kappa$, $S$'nin $X$ verildiğinde bir düzenli koşullu dağılımı olsun (@lem:smod-regular-vector). @thm:cexp-disintegration gereğince $L_h(B)$, $\kappa(X, B) \, e^{h^{\mathsf T} I X - \frac12 h^{\mathsf T} I h}$'nin ortalamasıdır. @eq:cgla-gauss-ratio gereğince bu, $\int \kappa(x, B) \, N(h, I^{-1})(dx)$'tir.
:::

::: example ex:cgla-median (Ortanca, gözlem artı gürültüdür)
$\theta_0 = 0$ ile $N(\theta, 1)$'i alın ve $T_n$ örneklem ortancasının $\sqrt n$ katı olsun. Ortancanın hatasının dağılımı bir öteleme altında değişmez. Demek ki @prop:sdist-quantile-asymptotic gereğince $h/\sqrt n$ altında $T_n \Rightarrow N(h, \frac\pi2)$ olur. Burada $X \sim N(h, 1)$'dir ve $\kappa(x, \cdot) = N(x, \frac\pi2 - 1)$ çekirdeği bu dağılımları verir. Limitte ortanca, verinin $X$ ortalaması artı varyansı $0.571$ olan bağımsız bir hatadır.
:::

::: example ex:cgla-threshold (Sıfıra yuvarlayan bir kestirici)
Aynı modelde $\lvert \bar X \rvert \ge n^{-1/4}$ ise $\hat\theta_n = \bar X$, değilse $\hat\theta_n = 0$ olsun. Her $h$ için $\sqrt n \, \hat\theta_n$ istatistiği $h/\sqrt n$ altında olasılıkta $0$'a gider. Demek ki $L_h$ ve $\kappa(x, \cdot)$, $0$'daki $1$ kütlesidir. $h^2$ karesel hatası, $X$'in hatası olan $1$'in altında yalnızca $\lvert h \rvert < 1$ için kalır.
:::

*Teoremin verdiği.* $\hat\theta_n$, $T_n = \sqrt n \, (\hat\theta_n - \theta_0)$'ın her $\theta_0 + h/\sqrt n$ altında dağılımda yakınsadığı kestiriciler olsun. $\ell$, $\mathbb{R}^k$ üzerinde sınırlı ve sürekli bir kayıp fonksiyonu olsun. O zaman her $h$ için $E_{\theta_0 + h/\sqrt n} \, \ell(T_n - h)$ riski $\int \ell(t - h) \, L_h(dt)$'ye gider. Bu limit, tek bir normal gözlem için tek bir rastgeleleştirilmiş $\kappa$ kuralının riskidir, bütün $h$'ler için birden. Teorem, bir $h$ için limit dağılımı olmayan diziler hakkında hiçbir şey söylemez.

::: check chk:cgla-representation
1. $\theta_0 = 0$ ile $N(\theta, 1)$ modelinde ve $n$ çift sayı iken $T_n$, ilk $\frac n2$ verinin ortalamasının $\sqrt n$ katı olsun. $L_h$'yi ve bir çekirdek bulun.
2. Her $h$ için $L_h = N(0, 1)$ olsun. Bir çekirdek verin. $T_n$ limitte $h$ hakkında ne söyler?
3. İspat, $I$'nın tersinir olduğunu nerede kullanır?
:::
