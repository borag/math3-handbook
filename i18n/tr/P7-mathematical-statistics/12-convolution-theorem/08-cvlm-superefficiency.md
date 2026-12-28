---
title: Süper etkinliğin bedeli
source: content/P7-mathematical-statistics/12-convolution-theorem/08-cvlm-superefficiency.md
source_hash: "b24188c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kestirici, bir noktadaki kazanç için ne öder?

## Kesin risk

$T_n$, $N(\theta, 1)$ dağılımı için @eq:cvlm-hodges kestiricisi olsun. $\mu = \sqrt n \, \theta$ ve $c = n^{1/4}$ koyun. $Y = \sqrt n \bar X$ değişkeninin dağılımı $N(\mu, 1)$'dir ve $\sqrt n \, T_n$, $\lvert Y \rvert \ge c$ ise $Y$, değilse $0$'dır.

::: proposition prop:cvlm-hodges (Hodges kestiricisinin riski) {lean="none: rests on eq:cvlm-hodges-risk, an exercise in calculus"}
$p_0 = \Phi(c - \mu) - \Phi(- c - \mu)$ olsun. O zaman $n E_\theta (T_n - \theta)^2$ sayısı şu $r(\mu, c)$ değeridir:
$$ \begin{aligned} r(\mu, c) = 1 + (\mu^2 - 1) \, p_0 & + (c - \mu) \varphi_0(c - \mu) \\ & + (c + \mu) \varphi_0(c + \mu) . \end{aligned} $$ {#eq:cvlm-hodges-risk}
Bu sayı $n \to \infty$ iken, $\theta = 0$ ise $0$'a, her sabit $\theta \ne 0$ için $1$'e gider. Ama her $n$ için şu sağlanır:
$$ \sup_\theta \, n E_\theta (T_n - \theta)^2 \ge \tfrac12 \big( \sqrt n + 1 \big) . $$ {#eq:cvlm-hodges-worst}
:::

::: proof
$U = Y - \mu$ olsun, dolayısıyla $U \sim N(0, 1)$'dir. Ölçeklenmiş hata, olasılığı $p_0$ olan $- c - \mu < U < c - \mu$ olayı üzerinde $- \mu$, bu olayın dışında $U$'dur. $- x \varphi_0(x)$'in türevi $(x^2 - 1) \varphi_0(x)$'tir. Demek ki $E U^2$'nin bu olay üzerindeki parçası şudur:
$$ p_0 - (c - \mu) \varphi_0(c - \mu) - (c + \mu) \varphi_0(c + \mu) . $$
Bunu $E U^2 = 1$'den çıkarın ve $\mu^2 p_0$ ekleyin. Bu, @eq:cvlm-hodges-risk eşitliğidir.

*Limitler.* $\mu = 0$ için, $c \to \infty$ iken $r(0, c) = 1 - p_0 + 2 c \varphi_0(c) \to 0$ olur. $\theta \ne 0$ için $\lvert \mu \rvert - c$ sayıları $\sqrt n$ gibi büyür. Normal dağılımın kuyruğu, $\mu^2 p_0$'ın ve son iki terimin $0$'a gitmesini sağlar.

*En büyük değer.* $\mu = c$ alın. O zaman $p_0 = \frac12 - \Phi(-2c)$'dir ve şu sağlanır:
$$ r(c, c) = \tfrac12 (c^2 + 1) - (c^2 - 1) \Phi(-2c) + 2 c \varphi_0(2c) . $$
$x > 0$ için $\Phi(-x) \le \varphi_0(x)/x$ olduğundan ortadaki terimin mutlak değeri en çok $\frac{c}{2} \varphi_0(2c)$'dir ve bu, son terimden küçüktür. Demek ki $r(c, c) \ge \frac12 (c^2 + 1)$ ve $c^2 = \sqrt n$'dir.
:::

::: example ex:cvlm-hodges-100 (Yüz veri)
$n = 100$ olsun, dolayısıyla $c = 3.162$'dir. Kesim noktasında, yani $\mu = c$'de değer $5.50$'dir; bu, bu duyarlılıkta @eq:cvlm-hodges-worst alt sınırıyla aynıdır. En büyük değer $\mu = 2.966$'da $5.58$'dir.
:::

## 0'a giden bir riskin bedeli vardır

::: proposition prop:cvlm-price (0'a giden bir riskin bedeli sonsuz bir risktir) {lean="none: not in Mathlib"}
Modelin $\theta_0$'da yerel asimptotik normallik özelliği olsun ve $\psi \colon \Theta \to \mathbb{R}$'nin $\theta_0$'da bir $\dot\psi \ne 0$ türevi olsun. $n E_{\theta_0} (T_n - \psi(\theta_0))^2 \to 0$ olsun. O zaman her $h \in \mathbb{R}^k$ için şu sağlanır:
$$ \liminf_{n \to \infty} \, n E_{n,h} \big( T_n - \psi(\theta_0 + \tfrac{h}{\sqrt n}) \big)^2 \ge (\dot\psi h)^2 . $$ {#eq:cvlm-price}
Demek ki $n E_\theta (T_n - \psi(\theta))^2$'nin, $\theta_0$'ın her sabit komşuluğu üzerindeki supremumu $\infty$'a gider.
:::

::: proof
Chebyshev eşitsizliği gereğince $\theta_0$ altında olasılıkta $S_n = \sqrt n \, (T_n - \psi(\theta_0)) \to 0$ olur. $\theta_0 + h/\sqrt n$ altındaki dağılımlar $\theta_0$ altındakilere bitişiktir (@cor:cgla-linear), dolayısıyla $\theta_0 + h/\sqrt n$ altında da olasılıkta $S_n \to 0$ olur. @eq:cvlm-target gereğince yeni hedefe göre hata olasılıkta $- \dot\psi h$'ye gider. Şimdi $\ell(x) = x^2$ ile @eq:cvlm-lsc, @eq:cvlm-price eşitsizliğini verir.

Son iddia için $t > 0$ ile $h = t \dot\psi^{\mathsf T}$ alın. $\theta_0 + h/\sqrt n$ noktaları büyük $n$ için her komşuluktadır ve $(\dot\psi h)^2 = t^2 \lvert \dot\psi \rvert^4$ istediğimiz kadar büyüktür.
:::

*Kısmi bir kazanç.* Bir kestirici bir parça kazanıp sınırlı bir bedel de ödeyebilir. Normal modelde $\bar X$'i yalnızca, sabit bir $c$ ile, $\lvert \bar X \rvert < c/\sqrt n$ ise $0$'a değiştirin. Risk her $n$ için $r(\mu, c)$'dir:

| $c$ | $\theta = 0$'daki değer | en büyük değer | bulunduğu $\mu$ |
| --- | --- | --- | --- |
| $1$ | $0.801$ | $1.261$ | $1.73$ |
| $2$ | $0.261$ | $2.538$ | $2.19$ |

İki kural da $0$'da süper etkindir. En büyük değerleri $1$'in üstündedir. @thm:cvlm-minimax gereğince $1$'in altında olamaz.

## James ve Stein'ın kuralı

Verinin dağılımı $N(\theta, \mathbf{1}_3)$ olsun ve $T_n = \big( 1 - \frac{1}{n \lvert \bar X \rvert^2} \big) \bar X$ olsun. $\theta = h/\sqrt n$ için $\sqrt n \bar X \sim N(h, \mathbf{1}_3)$ olduğundan $\sqrt n \, T_n$ vektörü, bir normal vektör için James-Stein kuralıdır. @eq:dcsn-james-stein-risk gereğince riski her $n$ için şudur:
$$ n E_{n,h} \Big\lvert T_n - \frac{h}{\sqrt n} \Big\rvert^2 = 3 - E_h \frac{1}{\lvert X \rvert^2} , \qquad X \sim N(h, \mathbf{1}_3) . $$ {#eq:cvlm-stein}
@eq:dcsn-poisson eşitliğinden şu değerler elde edilir:

| $\lvert h \rvert^2$ | $0$ | $1$ | $4$ | $9$ | $25$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| risk | $2.000$ | $2.275$ | $2.680$ | $2.869$ | $2.958$ | $2.990$ |

$\bar X$'in riski her $h$ için $3$'tür. Demek ki $\bar X$ asimptotik etkin olduğu hâlde $T_n$ her $h$'de daha iyidir. Bu, hiçbir teoremle çelişmez:

- $T_n$, $0$'da düzenli değildir, çünkü hatasının dağılımı $h$'ye bağlıdır.
- $\lvert x \rvert^2$ kaybı için minimaks sınırı $E \lvert Z \rvert^2 = 3$'tür. @eq:cvlm-stein riskinin $h$ üzerinden supremumu da $3$'tür.
- Tek bir koordinat için sınır $1$'dir ve üçünün her biri için geçerlidir.

Sabit bir $\theta \ne 0$'da çarpan $\bar X$'i yalnızca $\frac1n$ mertebesinde bir terim kadar değiştirir, dolayısıyla $T_n$ yalnızca $0$'da kazanır. Model üzerinde @thm:cvlm-almost-all teoreminin koşulları altında, tek bir parametrenin her $\theta$'da limit dağılımı olan bir kestiricisi en çok, ölçüsü $0$ olan bir küme üzerinde süper etkindir.

::: check chk:cvlm-superefficiency
1. $n = 100$ olsun. @eq:cvlm-hodges-risk ifadesinin $\mu = 10$'daki değeri $1$'e yakındır. Neden?
2. @prop:cvlm-price içinde $\dot\psi = 0$ olsun. $n E_{\theta_0} (T_n - \psi(\theta_0))^2 = 0$ olan ve riski her $h$ için sınırlı kalan bir kestirici verin.
3. James-Stein kuralının riski, üç koordinattan biri için, her $h$'de $\bar X$'inkinden küçük olabilir mi?
:::
