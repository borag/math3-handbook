---
title: En iyi yansız kestirici
source: content/P7-mathematical-statistics/03-unbiased-estimation/02-unbi-umvu.md
source_hash: "4e31db52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{P_\theta : \theta \in \Theta\}$, $X$ verisi için bir model ve $\psi \colon \Theta \to \mathbb{R}$ bir fonksiyon olsun. $\psi(\theta)$'nın bir [[unbiased-estimator|yansız kestiricisi]], her $\theta \in \Theta$ için $E_\theta \lvert \delta \rvert < \infty$ ve $E_\theta \delta = \psi(\theta)$ olan bir $\delta = \delta(X)$ istatistiğidir.

$\operatorname{Var}_{\theta_0} \delta < \infty$ ise ve $\psi(\theta)$'nın hiçbir yansız kestiricisinin $\theta_0$ noktasındaki varyansı daha küçük değilse, $\delta$'ya $\theta_0$ *noktasında en iyi yansız* deriz. Bu her $\theta_0 \in \Theta$ noktasında geçerliyse, $\delta$ bir *en iyi yansız* kestiricidir; bu, P2'deki [[umvu-estimator|en küçük varyanslı yansız kestirici]]dir.

## Sıfırın kestiricileri

::: definition def:unbi-zero (Sıfırın yansız kestiricisi)
Her $\theta \in \Theta$ için $E_\theta \lvert U \rvert < \infty$ ve $E_\theta U = 0$ olan bir $U = U(X)$ istatistiğine **sıfırın yansız kestiricisi** (unbiased estimator of zero) denir.
:::

$\delta$, $\psi(\theta)$'nın bir yansız kestiricisiyse, bütün ötekiler böyle bir $U$ ile $\delta + U$ biçimindedir. $\theta_0$ noktasında en iyi olan, bu kümedeki en kısa vektördür (@fig:unbi-zero-estimators).

::: theorem thm:unbi-zero-covariance (En iyi olmak, sıfırın kestiricileriyle korelasyonsuz olmaktır) {lean="none: an exercise has the algebraic part"}
$\delta$, $\psi(\theta)$'nın bir yansız kestiricisi, $\theta_0 \in \Theta$ ve $\operatorname{Var}_{\theta_0} \delta < \infty$ olsun.

1. $\delta$ kestiricisi ancak ve ancak sıfırın $E_{\theta_0} U^2 < \infty$ olan her yansız $U$ kestiricisi için $E_{\theta_0}(\delta U) = 0$ ise $\theta_0$ noktasında en iyi yansızdır.
2. $\delta$ ve $\delta'$ kestiricilerinin ikisi de $\theta_0$ noktasında en iyi yansızsa, $P_{\theta_0}$ altında hemen hemen kesin olarak $\delta = \delta'$ olur.
:::

::: proof
$U$, madde 1'deki gibi olsun. Gerçek $t$ için $\delta + tU$ istatistiği $\psi(\theta)$'nın bir yansız kestiricisidir ve $\theta_0$ noktasında
$$ \operatorname{Var}_{\theta_0} (\delta + tU) = \operatorname{Var}_{\theta_0} \delta + 2t \, E_{\theta_0}(\delta U) + t^2 E_{\theta_0} U^2 , $$ {#eq:unbi-parabola}
olur, çünkü $E_{\theta_0} U = 0$'dır. $\delta$, $\theta_0$ noktasında en iyi yansız olsun. O zaman sağ taraf hiçbir zaman $t = 0$'daki değerinin altına inmez, bu yüzden $t = 0$'daki türevi sıfırdır. Bu, $E_{\theta_0}(\delta U) = 0$ demektir.

Tersine, bütün bu $U$'lar için $E_{\theta_0}(\delta U) = 0$ olduğunu varsayın. $\delta'$, $\psi(\theta)$'nın $\theta_0$ noktasındaki varyansı sonlu olan bir yansız kestiricisi olsun. O zaman $U = \delta' - \delta$, sıfırın $E_{\theta_0} U^2 < \infty$ olan bir yansız kestiricisidir. $t = 1$ ile @eq:unbi-parabola gereğince $\delta'$'nün varyansı $\delta$'nınkinden $E_{\theta_0} U^2 \ge 0$ kadar büyüktür. İkisi eşitse $E_{\theta_0} U^2 = 0$ olur. Bu, madde 2'dir.
:::

::: figure fig:unbi-zero-estimators {fig=p7-unbi-zero-estimators width=0.7}
@ex:unbi-integers içindeki modelin $p = \frac12$ için, vektör olarak kestiricileri. Orijin $p$ sabitidir ve uzunluklar standart sapmalardır. Doğru, $p$'nin bütün yansız kestiricileri $\delta + aX$'i içerir. En iyisi, orijinden inilen dikmenin ayağıdır. Uzunluğu $0.354$, $\delta$'nın uzunluğu $0.5$'tir.
:::

::: example ex:unbi-integers ($-1$'den başlayan tam sayılar üzerinde bir model)
$0 < p < 1$ ve $q = 1 - p$ olsun; $X$'in değerleri $-1, 0, 1, 2, \ldots$ olsun ve şunlar geçerli olsun:
$$ P_p(X = -1) = p , \qquad P_p(X = j) = q^2 p^j \quad (j = 0, 1, 2, \ldots) . $$ {#eq:unbi-integers}

*Sıfırın bütün kestiricileri.* $U$, sıfırın bir yansız kestiricisi olsun. O zaman her $p \in (0, 1)$ için $\sum_{j \ge 0} U(j) p^j = -U(-1) \, p \, (1 - p)^{-2} = -U(-1) \sum_{j \ge 0} j p^j$ olur. İki kuvvet serisi de $\lvert p \rvert < 1$ için yakınsar ve farkları $(0, 1)$ üzerinde $0$'dır. $p \to 0$ olsun: farkın ilk katsayısı $0$'dır. $p$'ye bölün ve tekrarlayın. Böylece, @cor:ps-uniqueness içindeki gibi, bütün katsayılar aynıdır ve $U(j) = -U(-1) \, j$ olur. Demek ki sıfırın yansız kestiricileri $aX$ katlarıdır, başkası yoktur. $X$'in varyansı $p + q^2 \sum_j j^2 p^j = \frac{2p}{q}$'dur.

*Her $p$ noktasında en iyi kestiriciler.* $\delta$, bir $\psi(p)$ fonksiyonu için her $p$ noktasında en iyi yansız olsun. @thm:unbi-zero-covariance gereğince her $p$ için $E_p(\delta X) = 0$'dır. Demek ki $\delta X$, sıfırın bir yansız kestiricisidir ve bir $a$ için $\delta(j) j = aj$ olur. Buna göre $j \ne 0$ için $\delta(j) = a$'dır ve $\delta(0) = b$ serbesttir. Tersine, böyle her $\delta$ sınırlıdır ve $\delta X = aX$'in ortalaması $0$'dır, bu yüzden $\delta$ en iyi yansızdır. Ortalaması $a + (b - a) q^2$'dir. Demek ki en iyi yansız kestiricisi olan fonksiyonlar $a + c \, (1 - p)^2$ fonksiyonlarıdır, başkası yoktur.

*Parametrenin kendisi.* $\{X = -1\}$ olayının göstergesi $\delta$, $p$'nin bir yansız kestiricisidir ve varyansı $pq$'dur. Bütün ötekiler $\delta + aX$ biçimindedir. $E_p(\delta X) = -p$ olduğundan, bir $p_0$ noktasında en iyi olan için $a = \frac{p_0}{2p_0/q_0} = \frac{1 - p_0}{2}$'dir. Onun bu noktadaki varyansı $\frac12 p_0 q_0$, yani $\delta$'nın varyansının yarısıdır. Bu kestirici $p_0$'a bağlıdır, bu yüzden $p$'nin en iyi yansız kestiricisi yoktur.
:::

## Tam istatistikler

Bir [[sufficient-statistic|yeterli istatistik]] aynı zamanda [[complete-statistic|tam]] ise sıfırın hiçbir kestiricisi engel olmaz. P2'de sıradaki teorem gerçek değerli bir $\psi$ ve varyans için vardır (@thm:pest-lehmann-scheffe).

::: theorem thm:unbi-convex-loss (Her dışbükey kayıp için en iyi) {lean="none: Mathlib has no complete statistics"}
$T$ tam ve yeterli bir istatistik, $\psi \colon \Theta \to \mathbb{R}^m$ olsun ve $\psi(\theta)$'nın bir yansız kestiricisi bulunduğunu varsayın.

1. Öyle ölçülebilir bir $\eta$ vardır ki $\eta(T)$, $\psi(\theta)$'nın bir yansız kestiricisidir. $\eta_1(T)$ de böyle bir kestiriciyse, her $\theta$ için $P_\theta$ altında hemen hemen kesin olarak $\eta_1(T) = \eta(T)$ olur.
2. Her $\theta$ için $a \mapsto L(\theta, a)$, $\mathbb{R}^m$ üzerinde dışbükey bir kayıp ve $R$, @def:dcsn-risk içindeki risk olsun. O zaman her $\theta$ için ve $\psi(\theta)$'nın her yansız $\delta$ kestiricisi için $R(\theta, \eta(T)) \le R(\theta, \delta)$ olur.
3. Madde 2'de $L(\theta, \cdot)$ bir $\theta$ için kesin dışbükey ve $R(\theta, \eta(T)) < \infty$ olsun. $R(\theta, \delta) = R(\theta, \eta(T))$ ise $P_\theta$ altında hemen hemen kesin olarak $\delta = \eta(T)$ olur.
:::

::: proof
$\delta$, $\psi(\theta)$'nın herhangi bir yansız kestiricisi olsun. O zaman her $\theta$ için $E_\theta \lvert \delta \rvert < \infty$'dur ve eylemler kümesi $\mathbb{R}^m$'dir. Bu yüzden @thm:dcsn-rao-blackwell teoreminin 2. maddesi, her $\theta$ için $\eta_\delta(T) = E_\theta(\delta \mid T)$ ve $R(\theta, \eta_\delta(T)) \le R(\theta, \delta)$ olan ölçülebilir bir $\eta_\delta$ verir. $\eta_\delta(T)$'nin ortalaması $E_\theta \delta = \psi(\theta)$'dır.

$\eta(T)$ ve $\eta_1(T)$'nin ikisi de $\psi(\theta)$ için yansızsa, farklarının her koordinatının ortalaması her $P_\theta$ altında $0$'dır. Tamlık gereğince fark hemen hemen kesin olarak $0$'dır. Bu, madde 1'dir. Demek ki her $P_\theta$ altında hemen hemen kesin olarak $\eta_\delta(T) = \eta(T)$ olur ve madde 2 çıkar. Madde 3'te iki risk eşit ve sonludur; @thm:dcsn-rao-blackwell teoreminin 3. maddesi uygulanır.
:::

$m = 1$ ve kare kayıp için risk varyanstır. Varyans her $\theta$ için sonluysa $\eta(T)$ en iyi yansız kestiricidir. On sayım için $S$ yeterli ve tamdır (@thm:smod-full-rank-complete). Demek ki $0.9^S$ en iyi yansız kestiricidir; ortalama mutlak hata için de öyledir.

::: check chk:unbi-umvu
1. $\delta_1$ ve $\delta_2$, $\psi_1(\theta)$ ve $\psi_2(\theta)$'nın en iyi yansız kestiricileri olsun. $\delta_1 + \delta_2$ neden $\psi_1(\theta) + \psi_2(\theta)$ için en iyi yansızdır?
2. @ex:unbi-integers içinde $p(2 - p)$'nin en iyi yansız kestiricisini bulun.
3. $X$'in dağılımı $N(\theta, 1)$, $\theta \in \mathbb{R}$ olsun. $\theta^2$'nin bir yansız kestiricisini bulun ve bunun en iyisi olduğunu gösterin. Değerlerinden hangileri anlamsızdır?
:::
