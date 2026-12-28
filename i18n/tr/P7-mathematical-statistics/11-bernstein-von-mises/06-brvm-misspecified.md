---
title: Yanlış bir model
source: content/P7-mathematical-statistics/11-bernstein-von-mises/06-brvm-misspecified.md
source_hash: "949efa19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_i$'lerin dağılımı, modelde olmayan bir $P$ olsun ve $\theta^*$, Kısım 5.5'teki [[pseudo-true-parameter|sözde gerçek parametre]], yani $\theta \mapsto P \ln p_\theta$'nın en büyük değerini aldığı nokta olsun. $V = - P \dot s_{\theta^*}$ ve $S = P s_{\theta^*} s_{\theta^*}^{\mathsf T}$, oradaki gibi olsun.

::: example ex:brvm-wrong-variance (Yanlış varyans)
Model, düz bir önselle $N(\theta, 1)$'dir ve veri $N(\theta^*, 4)$'ten gelir. Sonsal dağılım $N(\bar X, \frac1n)$'dir, ama $\bar X$'in varyansı $\frac4n$'dir. Demek ki $\bar X \pm 1.96/\sqrt n$ aralığı $\theta^*$'ı her $n$ için $2 \Phi(\frac{1.96}{2}) - 1 = 0.6729$ olasılıkla içerir (@fig:brvm-wrong-model). Burada $V = 1$ ve $S = 4$'tür.
:::

::: figure fig:brvm-wrong-model {fig=p7-brvm-wrong-model width=0.98 panels=2}
$N(0, 4)$'ten, her biri $n = 25$ değerli yirmi örneklem. (a) Modelin $\%95$'lik $\bar X \pm 1.96/5$ inanılır aralıkları. (b) Gerçek standart hatayla $\bar X \pm 2 \cdot 1.96/5$ aralıkları. $0$'ı içermeyen aralıklar kesiklidir.
:::

Genel teorem de aynısını söyler.

::: theorem thm:brvm-misspecified (Kleijn ve van der Vaart, yalnızca ifade) {lean="none: not in Mathlib"}
$\Theta$'nın $\theta^*$ iç noktası $D(P \Vert P_\theta)$'yı en küçük yapsın ve bu en küçük değer sonlu olsun. Önsel yoğunluk $\theta^*$ yakınında sürekli ve pozitif olsun ve şunları varsayın:

1. $\theta \mapsto \ln p_\theta(X_1)$, $\theta^*$'da $P$-olasılıkta türevlenebilirdir ve türevi $s(X_1)$'dir; $\theta^*$ yakınında $P m^2 < \infty$ ile $\lvert \ln p_{\theta_1} - \ln p_{\theta_2} \rvert \le m \lvert \theta_1 - \theta_2 \rvert$ olur;
2. pozitif tanımlı bir $V$ matrisiyle, $\theta \to \theta^*$ iken $P \ln \frac{p_{\theta^*}}{p_\theta} = \frac12 (\theta - \theta^*)^{\mathsf T} V (\theta - \theta^*) + o(\lvert \theta - \theta^* \rvert^2)$ olur;
3. her $M_n \to \infty$ için $P$-olasılıkta $\Pi_n \{ \lvert \theta - \theta^* \rvert > M_n/\sqrt n \} \to 0$ olur.

O zaman $\sqrt n \, (\theta - \theta^*)$'ın $\Pi_n$ altındaki dağılımı ile $N(V^{-1} G_n s, V^{-1})$ arasındaki toplam varyasyon uzaklığı $P$-olasılıkta $0$'a gider.
:::

İspat [@kleijnvandervaart2012, Teorem 2.1 ve Lemma 2.1] kaynağındadır. $V^{-1} G_n s$ merkezinin kovaryansı $V^{-1} S V^{-1}$'dir, ama sonsal kovaryans $\frac1n V^{-1}$'e yakındır. Demek ki inanılır aralıklar fazla kısa ya da fazla uzun olabilir.

*İki onarım.* @prop:mzes-sandwich-consistent içindeki kestirimlerle $N(\hat\theta_n, \frac1n \hat V^{-1} \hat S \hat V^{-1})$ dağılımının genişliği doğrudur, ama bu, bir önselin ve bir modelin sonsal dağılımı değildir. Ya da $L_n$ yerine bir $L_n^\eta$ kuvveti konur. Bu, $V$'yi $\eta V$'ye değiştirir ve merkezi yerinden oynatmaz. @ex:brvm-wrong-variance içinde doğrusu $\eta = \frac14$'tür. Ama tek bir $\eta$ sayısı $V^{-1}$'i yalnızca $S = \frac1\eta V$ ise onarabilir. $\theta^*$ bilmek istediğimiz şey değilse hiçbir genişlik işe yaramaz.

::: check chk:brvm-misspecified
1. @ex:brvm-wrong-variance içinde verinin varyansı $\frac14$ olsun. Aralığın kapsaması nedir?
2. $k = 2$ ve $V = \mathbf{1}_2$ olsun ve $S$, köşegen elemanları $1$ ve $4$ olan köşegen matris olsun. İki koordinatın aralıklarının kapsaması $\eta = 1$ için ve $\eta = \frac14$ için nedir?
:::
