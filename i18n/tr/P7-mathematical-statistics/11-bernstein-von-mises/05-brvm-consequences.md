---
title: Teoremin verdikleri
source: content/P7-mathematical-statistics/11-bernstein-von-mises/05-brvm-consequences.md
source_hash: "9bdc469b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:brvm-main gereğince Ayşe'nin sonsal dağılımı ile Bob'un normal dağılımı neredeyse aynıdır.

::: corollary cor:brvm-credible (Güven kümesi olan inanılır kümeler) {lean="none: rests on thm:brvm-main"}
@thm:brvm-main teoreminin koşulları sağlansın ve $0 < \alpha < 1$ olsun.

1. $\mathbb{R}^k$'de $a \ne 0$ için $\psi = a^{\mathsf T} \theta$, $\psi_0 = a^{\mathsf T} \theta_0$ ve $\sigma_a^2 = a^{\mathsf T} I^{-1} a$ olsun ve $q_n(\beta)$, $\Pi_n$ altında $\psi$'nin $\beta$-kantili olsun. Her $\beta \in (0, 1)$ için şu sağlanır:
$$ \sqrt n \, ( q_n(\beta) - \psi_0 ) = a^{\mathsf T} I^{-1} \Delta_n + \sigma_a \Phi^{-1}(\beta) + o_P(1) . $$ {#eq:brvm-quantile}
Demek ki $[q_n(\frac\alpha2), q_n(1 - \frac\alpha2)]$ aralığı $\psi_0$'ı, $1 - \alpha$'ya giden bir olasılıkla içerir.
2. $T_n$ ve $\hat I_n$, @thm:brvm-main içindeki gibi olsun, $Q_n(\theta) = n (\theta - T_n)^{\mathsf T} \hat I_n (\theta - T_n)$ olsun ve $r_n$, $\Pi_n$ altında $Q_n(\theta)$'nın $(1 - \alpha)$-kantili olsun. O zaman $\{ \theta : Q_n(\theta) \le r_n \}$ elipsoidi $\theta_0$'ı, $1 - \alpha$'ya giden bir olasılıkla içerir.
:::

::: proof
$\delta_n$, @thm:brvm-main teoreminin 1. maddesindeki uzaklık, $\delta_n'$ ise 2. maddesindeki uzaklık olsun.

*Madde 1.* $z_n = a^{\mathsf T} I^{-1} \Delta_n$ olsun. Teoremin normal dağılımı altında $a^{\mathsf T} h$'nin dağılımı $N(z_n, \sigma_a^2)$'dir. Demek ki $\Pi_n$ altında $\sqrt n \, (\psi - \psi_0)$'ın dağılım fonksiyonu ile $\Phi((t - z_n)/\sigma_a)$ arasındaki fark, bütün $t$'ler için en çok $\delta_n$'dir. Bu, onun $t_n$ $\beta$-kantilinde $\lvert \Phi((t_n - z_n)/\sigma_a) - \beta \rvert \le \delta_n$ verir. Buradan @eq:brvm-quantile çıkar. Aralık $\psi_0$'ı, @eq:brvm-quantile ifadesi $\beta = \frac\alpha2$ için en çok $0$ ve $1 - \frac\alpha2$ için en az $0$ ise içerir. $z_n/\sigma_a \Rightarrow N(0, 1)$ olduğundan olasılık $1 - \alpha$'ya gider (@thm:wconv-slutsky).

*Madde 2.* $N(T_n, (n \hat I_n)^{-1})$ altında $Q_n(\theta)$ değişkeninin dağılımı $\chi^2_k$'dir. Demek ki onun $\Pi_n$ altındaki dağılım fonksiyonu $\chi^2_k$'ninkinden en çok $\delta_n'$ kadar farklıdır ve $r_n$ olasılıkta $\chi^2_k$'nin $(1 - \alpha)$-kantiline gider. Ayrıca @thm:lind-multivariate gereğince $Q_n(\theta_0) = \Delta_n^{\mathsf T} I^{-1} \Delta_n + o_P(1) \Rightarrow \chi^2_k$ olur.
:::

::: pitfall pit:brvm-any-set (Her inanılır küme değil)
Sonuç, sonsal kütlesi $1 - \alpha$ olan genel kümeler için yanlıştır. Bir para için Madde 1'deki aralığı alın ve $\frac12$ noktasını çıkarın. Sonsal kütle değişmez, ama hilesiz bir para için küme gerçek değeri hiçbir zaman içermez.
:::

## Sonsal dağılımdan kestiriciler

::: theorem thm:brvm-bayes-estimators (Sonsal ortanca ve sonsal ortalama) {lean="none: rests on thm:brvm-main"}
@thm:brvm-main teoreminin koşulları sağlansın ve $\psi = a^{\mathsf T} \theta$ ile $\psi_0$, @cor:brvm-credible içindeki gibi olsun.

1. $\psi$'nin $m_n$ sonsal ortancası $\sqrt n \, (m_n - \psi_0) = a^{\mathsf T} I^{-1} \Delta_n + o_P(1)$ eşitliğini sağlar.
2. $\int \lvert \theta \rvert \, d\pi < \infty$ ise $\bar\theta_n = \int \theta \, d\Pi_n$ sonsal ortalaması şunu sağlar:
$$ \sqrt n \, (\bar\theta_n - \theta_0) = I^{-1} \Delta_n + o_P(1) \Rightarrow N(0, I^{-1}) . $$ {#eq:brvm-mean}
:::

::: proof
*Madde 1*, $\beta = \frac12$ ile @eq:brvm-quantile eşitliğidir.

*Madde 2.* $\int \lvert \theta \rvert L_n \, d\pi$'nin $\mu^n$ üzerinden integrali sonludur, bu yüzden $\bar\theta_n$ $1$ olasılıkla vardır. $\delta_n$ önceki gibi olsun. @thm:brvm-main teoreminin ispatının 2. adımındaki gibi, $M_n \le \varrho \sqrt n$ olan ve olasılıkta $M_n \delta_n \to 0$ koşulunu sağlayan bir $M_n \to \infty$ dizisi vardır. $N_n = N(I^{-1} \Delta_n, I^{-1})$ olsun. $\tilde\Pi_n$ ve $N_n$'nin ortalamaları arasındaki fark en çok şudur:
$$ 2 M_n \delta_n + \int_{\lvert h \rvert \ge M_n} \lvert h \rvert \, \tilde\Pi_n(dh) + \int_{\lvert h \rvert \ge M_n} \lvert h \rvert \, N_n(dh) . $$
Son terim $0$'a gider, çünkü $\Delta_n$ olasılıkta sınırlıdır. Ortadaki terim için o ispatın 3. adımını ek $\lvert h \rvert$ çarpanıyla tekrarlarız. Oradaki parantezin yerine şunu elde ederiz:
$$ 2 \pi(\theta_0) \int_{\lvert h \rvert \ge M_n} \lvert h \rvert \, e^{-c \lvert h \rvert^2} \, dh + n^{(k + 1)/2} \, e^{-cn \varrho^2} \int \lvert \theta - \theta_0 \rvert \, d\pi \to 0 . $$
Ayrıca $\phi_n = 0$ olmasının olasılığı $1$'e gider. Demek ki ortadaki terim olasılıkta $0$'a gider.
:::

En çok olabilirlik kestiricisinin limit dağılımı, @cor:mzes-mle sonucunun koşulları altında aynıdır.

## Hipotezler

*Bir yarı doğru.* $k = 1$ olsun ve gerçek değer $\theta_0$, $\theta \le \theta_0$ hipotezinin sınırı olsun. @thm:brvm-main teoreminin 1. maddesi gereğince $\Pi_n \{ \theta \le \theta_0 \} = \Phi(-\Delta_n/\sqrt I) + o_P(1)$'dir. Birinci terim, $\Delta_n/\sqrt I$ skor istatistiğini ve onun normal limit dağılımını kullanan tek yönlü testin p-değeridir. $100$ atışta $59$ tura ve düzgün önsel için $\theta \le \frac12$'nin sonsal olasılığı $0.0364$'tür. Skordan gelen p-değeri $\Phi(-1.8) = 0.0359$'dur.

*Bir nokta.* $\theta = \theta_0$ hipotezi, $\theta_0$ noktasında pozitif kütlesi olan bir önsel gerektirir. O zaman @thm:brvm-main uygulanmaz ve p-değeri ile sonsal olasılık birbirinden ayrılır. Bu, Lindley paradoksudur (@ex:conj-lindley).

::: check chk:brvm-consequences
1. @thm:brvm-bayes-estimators teoreminin hangi maddesi $\int \lvert \theta \rvert \, d\pi < \infty$ koşulunu gerektirir ve bu koşul olmadan $\bar\theta_n$ neden var olmayabilir?
2. Sabit bir $\theta < \theta_0$ altında $\Pi_n \{ \theta \le \theta_0 \}$ nereye gider?
:::
