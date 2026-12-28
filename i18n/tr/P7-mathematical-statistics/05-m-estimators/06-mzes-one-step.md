---
title: Bir adım yeter
source: content/P7-mathematical-statistics/05-m-estimators/06-mzes-one-step.md
source_hash: "1047faa5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Denklemin birkaç sıfırı varsa, hatası $1/\sqrt n$ mertebesinde olan bir başlangıç alın ve Newton yönteminin bir adımını atın.

$\tilde\theta_n$ ölçülebilir kestiriciler olsun. $\tilde\theta_n$ başlangıcından elde edilen **tek adımlı kestirici** (one-step estimator) şudur:
$$ \hat\theta_n = \tilde\theta_n + \tilde V_n^{-1} P_n \psi_{\tilde\theta_n} , \qquad \tilde V_n = - P_n \dot\psi_{\tilde\theta_n} . $$ {#eq:mzes-one-step}
Matris yoksa ya da tersinir değilse $\hat\theta_n = \tilde\theta_n$ olsun.

::: theorem thm:mzes-one-step (Newton yönteminin bir adımı) {lean="none: Mathlib has no asymptotic theory of estimators"}
$\psi_\theta$, $\theta_0$'da klasik koşulları sağlasın ve $\sqrt n \, (\tilde\theta_n - \theta_0) = O_P(1)$ olsun. O zaman tek adımlı $\hat\theta_n$ kestiricisi @eq:mzes-linear bağıntısını sağlar, dolayısıyla limit dağılımı tutarlı bir sıfırınkiyle aynıdır.
:::

::: proof
@eq:mzes-local-lln gereğince $\tilde V_n \to V$ olur, bu yüzden $1$'e giden bir olasılıkla $\tilde V_n$ tersinirdir. @eq:mzes-segment içindeki gibi, olasılıkta $W_n \to V$ olmak üzere $P_n \psi_{\tilde\theta_n} = P_n \psi_{\theta_0} - W_n (\tilde\theta_n - \theta_0)$'dır. Böylece şu elde edilir:
$$ \hat\theta_n - \theta_0 = \big( \mathbf{1}_k - \tilde V_n^{-1} W_n \big) (\tilde\theta_n - \theta_0) + \tilde V_n^{-1} P_n \psi_{\theta_0} . $$ {#eq:mzes-one-step-error}
$\sqrt n$ ile çarparız. İlk terim $o_P(1) \cdot O_P(1) = o_P(1)$'dir. İkincisi $\tilde V_n^{-1} G_n \psi_{\theta_0} = V^{-1} G_n \psi_{\theta_0} + o_P(1)$'dir.
:::

@eq:mzes-one-step-error içinde başlangıcın hatasının çarpanı $0$'a gider. Aynı ispat, olasılıkta $V$'ye yakınsayan başka herhangi bir $\tilde V_n$ matrisine de izin verir, örneğin doğru bir modelde $I(\tilde\theta_n)$ bilgisine. Bir adım daha, kestiriciyi yalnızca $o_P(1/\sqrt n)$ kadar değiştirir.

::: example ex:mzes-cauchy-step (Ortancadan tam etkinliğe)
Cauchy dağılımı için ortancanın limit dağılımının varyansı $\frac{\pi^2}{4} = 2.467$'dir (@ex:mzes-quantiles). Olabilirlik $2$ varyansını verir (@ex:mzes-cauchy-law), bu yüzden ortancanın etkinliği $\frac{8}{\pi^2} = 0.811$'dir. $\tilde V_n$ yerine $\frac12$ bilgisi alınırsa $\tilde\theta$ ortancasından atılan adım $2 P_n s_{\tilde\theta}$ ekler. Adımdan sonra etkinlik $1$'dir (@fig:mzes-one-step). @pit:mzes-several-zeros içindeki altı değer için ortanca $0.55$'tir ve adım $0.515$'e götürür. Ortadaki sıfır $0.509$'dur.
:::

::: figure fig:mzes-one-step {fig=p7-mzes-one-step width=0.8}
Bir Cauchy dağılımından alınan, $n = 100$ değerlik $250$ örneklem için hataların $\sqrt n$ katı. Yatay eksen, adımların götürdüğü sıfırın hatasını gösterir. Düşey eksen, ortancanın (gri noktalar) ve ondan atılan bir adımın (renkli noktalar) hatasını gösterir. Doğrunun üzerinde iki hata eşittir. $2000$ örneklemde varyanslar ortanca için $2.40$, bir adım için $2.02$ ve sıfır için $2.01$'dir.
:::

::: check chk:mzes-one-step
1. $\psi_\theta(x) = x - \theta$ olsun. Başlangıç ne olursa olsun, tek adımlı kestirici nedir?
2. Başlangıcın hatası $n^{-1/3}$ mertebesindedir. @eq:mzes-one-step-error içindeki hangi terim artık denetim altında değildir?
3. Ortancanın etkinliği $0.811$'dir. $1000$ veriyle bir adımın sağladığı kesinliğe ulaşmak için ortancaya kaç veri gerekir?
:::
