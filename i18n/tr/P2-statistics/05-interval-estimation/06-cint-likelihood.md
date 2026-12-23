---
title: Olabilirlik aralıkları
source: content/P2-statistics/05-interval-estimation/06-cint-likelihood.md
source_hash: "502745d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Wald aralığı, [[log-likelihood]] fonksiyonunu tepe noktasındaki bir parabolle değiştirir. Log-olabilirlik çarpık olduğunda parabol kötü bir rehberdir. İkinci bir aralık log-olabilirliğin kendisini kullanır: olabilirliği maksimumun çok altında olmayan $\theta$ değerlerini tutar. Bölüm 4 bu fikri [[profile-likelihood|profil olabilirlik]] için (@def:mle-profile) 1.92 sayısıyla kullandı. Bu kısım o sayıyı açıklıyor.

::: definition def:cint-likelihood-interval (Olabilirlik aralığı)
$\hat\theta_n$, $\ell_n$ log-olabilirliğini maksimum yapsın. $1 - \alpha$ düzeyindeki **olabilirlik aralığı** (likelihood interval) şu kümedir:
$$ \bigl\{ \theta \in \Theta : 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta)\bigr) \le \chi^2_{1, \alpha} \bigr\} . $$
$\alpha = 0.05$ için $\chi^2_{1, 0.05} = 3.841 = 1.96^2$ olur, bu yüzden küme $\ell_n(\theta) \ge \ell_n(\hat\theta_n) - 1.92$ koşulunu sağlayan $\theta$ değerlerini tutar.
:::

::: lean def:cint-likelihood-interval
:::

$\ell_n$ içbükey ise, üstel ailede olduğu gibi (Bölüm 3), küme bir aralıktır. Genel durumda aralıkların birleşimi olabilir ve “aralık” adı yalnızca alışkanlıktan kullanılır.

::: proposition prop:cint-likelihood-asymptotic (Olabilirlik aralığı asimptotik düzeye sahiptir) {lean="none: rests on thm:mle-asymptotic-normal"}
@thm:mle-asymptotic-normal koşulları altında, $\theta_0$ gerçek değer olmak üzere,
$$ P_{\theta_0}\Bigl( 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr) \le \chi^2_{1,\alpha} \Bigr) \to 1 - \alpha . $$
:::

::: proof
$B_n$, @thm:mle-asymptotic-normal ispatındaki olay olsun. Bu olayda $S_n(\hat\theta_n) = 0$ ve $|\hat\theta_n - \theta_0| < \delta$ geçerlidir; $P(B_n) \to 1$. $B_n$ üzerinde, $\ell_n$ için $\hat\theta_n$ noktasındaki Taylor teoremi, $\hat\theta_n$ ile $\theta_0$ arasında şu eşitliği sağlayan bir $\tilde\theta_n$ noktası verir:
$$ \ell_n(\theta_0) = \ell_n(\hat\theta_n) + 0 + \tfrac12 \ell_n''(\tilde\theta_n)(\theta_0 - \hat\theta_n)^2 . $$
Böylece $\Lambda_n = 2(\ell_n(\hat\theta_n) - \ell_n(\theta_0)) = Y_n \cdot Z_n^2$ olur. Burada $Z_n = \sqrt{n I(\theta_0)} (\hat\theta_n - \theta_0)$ ve $Y_n = -\frac{\ell_n''(\tilde\theta_n)}{n I(\theta_0)}$ alınmıştır. Ortalama değer teoremiyle, arada bir $\theta_n^{**}$ noktası için $-\frac1n\ell_n''(\tilde\theta_n) = -\frac1n S_n'(\theta_0) - (\tilde\theta_n - \theta_0) \frac1n S_n''(\theta_n^{**})$ yazın. O ispatın 2. ve 3. maddeleri bunun olasılıkta $I(\theta_0)$'a yakınsadığını gösterir, dolayısıyla $Y_n \to 1$. O hâlde $Y_n > 0$ olan yerde $\sqrt{Y_n} \to 1$ de olur ve Slutsky teoremi (@thm:sdist-slutsky) $W_n = \sqrt{Y_n} Z_n \to \mathcal N(0, 1)$ yakınsamasını dağılımda verir. $\chi^2_{1,\alpha} = z_{\alpha/2}^2$ olduğundan $B_n$ üzerinde $\{\Lambda_n \le \chi^2_{1,\alpha}\} = \{|W_n| \le z_{\alpha/2}\}$ olur. Bunun olasılığı $1 - \alpha$'ya yakınsar ve $B_n$ dışındaki olaylar limiti değiştirmez.
:::

$2(\ell_n(\hat\theta_n) - \ell_n(\theta_0))$ istatistiği, Bölüm 6'daki olabilirlik oranı istatistiğidir. Oradaki Wilks teoremi, birkaç parametre için limit dağılımını verir.

::: example ex:cint-poisson-likelihood (Kenji'nin arabaları)
Kenji, penceresinin önünden geçen arabaları bir dakikalık on dönemde sayıyor ve toplam 12 araba buluyor. Poisson modelinde bir sabit farkıyla $\ell(\lambda) = 12 \ln\lambda - 10\lambda$ olur ve $\hat\lambda = 1.2$'dir. Olabilirlik aralığı şu eşitsizliği çözer:
$$ 12 \ln\frac{\lambda}{1.2} - 10(\lambda - 1.2) \ge -1.92 , $$
ikiye bölme yöntemi bunun çözümü olarak $[0.643, 2.013]$ aralığını verir. Wald aralığı $1.2 \pm 1.96 \sqrt{0.12} = [0.521, 1.879]$ olur ve 1.2 etrafında simetriktir. Olabilirlik aralığı, log-olabilirlik gibi sağda daha uzundur (@fig:cint-likelihood). Bir Poisson ortalaması için Clopper-Pearson aralığı gibi kurulan kesin aralık $[0.620, 2.096]$'dır ve olabilirlik aralığı ona daha yakındır.
:::

::: figure fig:cint-likelihood {fig=p2-cint-likelihood width=1}
Kenji'nin arabaları: $\ell(\lambda) - \ell(1.2)$ log-olabilirliği (vurgu rengi) ve Wald aralığının kullandığı, tepedeki parabolü (kesikli). $-1.92$ düzeyindeki yatay doğru log-olabilirliği 0.643 ve 2.013 noktalarında, parabolü 0.521 ve 1.879 noktalarında keser.
:::

## Değişmezlik

$g$ kesin monoton olmak üzere $\psi = g(\theta)$ olsun. $\psi$'nin $g(\theta)$ noktasındaki olabilirliği $\theta$'nın olabilirliğidir ve maksimum aynıdır. Bu yüzden $\psi$ için olabilirlik aralığı, $\theta$ için aralığın görüntüsüdür. Kenji'nin arabalarında, arabasız bir dakikanın olasılığı $e^{-\lambda}$'dır ve $\%95$'lik olabilirlik aralığı $[e^{-2.013}, e^{-0.643}] = [0.134, 0.526]$ olur. Wald aralığında bu özellik yoktur: delta yöntemini $e^{-\lambda}$'ya uygulamak, $\lambda$ için Wald aralığının görüntüsü olmayan bir aralık verir. Parabolün en iyi uyduğu parametreyi seçebiliriz ama olabilirlik aralığı bizi bu seçimden kurtarır.

::: pitfall pit:cint-wald-boundary (Wald aralığı parametre uzayının dışına çıkabilir)
On dakikada 2 araba için $\hat\lambda = 0.2$ olur ve Wald aralığı $0.2 \pm 0.277$ biçimindedir, yani negatif hızlar içerir. Aralığı 0'da kesmek sorunu gizler ama kapsamayı düzeltmez. Aynı veri için olabilirlik aralığı $[0.033, 0.618]$'dir. $\lambda \to 0$ iken $\ell(\lambda) \to -\infty$ olduğundan, bu aralık yapısı gereği $(0, \infty)$ içindedir.
:::

Birkaç parametre olduğunda $\ell_n$ yerine ilgilenilen parametrenin profil log-olabilirliğini kullanın. Bölüm 4'teki Sara'nın on ağırlığı için $\sigma$'nın profil aralığı $[0.85, 2.08]$'dir. Aynı veri için @prop:cint-variance-interval ile verilen kesin aralık $[0.904, 2.399]$'dur. Profil aralığı gereğinden kısadır ve sola kaymıştır: profil, $\mu$ yerine $\bar x$ kestirimini gerçek ortalamaymış gibi koyar ve böylece bir serbestlik derecesini yok sayar. On değerde fark görülür, yüz değerde küçüktür.

::: check chk:cint-likelihood
1. 20 denemede 7 başarı için, $p$'nin $\%95$'lik olabilirlik aralığını tanımlayan eşitsizliği yazın.
2. Toplamı $s$ olan $n$ değerden üstel hız için olabilirlik aralığının, ortalama $\frac1\lambda$ için aralığın $x \mapsto \frac1x$ altındaki görüntüsü olduğunu gösterin.
3. Toplam sayı pozitif olduğunda, bir Poisson ortalaması için olabilirlik aralığı neden hiçbir zaman 0'ı içermez?
:::
