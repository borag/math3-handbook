---
title: "Kazanç, faz ve gecikme"
source: content/C6-signal-processing/01-lti-systems/06-ltis-delay.md
source_hash: "acab7c77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Desibel cinsinden kazanç

$g(\omega) = \lvert \hat h(\omega) \rvert$ ile $\hat h(\omega) = g(\omega)\, e^{i\theta(\omega)}$ yazın. $g$ fonksiyonu filtrenin [kazanç]{.idx}ı, $g \ne 0$ olan yerde $2\pi$'nin katları farkıyla tanımlı olan $\theta$ ise [faz]{.idx}ıdır. Bir tonun gücü, yani örneklerinin karelerinin ortalaması, $g^2$ ile çarpılır. Demek ki [[decibel|desibel]] (@def:lsc-decibel) cinsinden kazanç $10 \log_{10} g^2 = 20 \log_{10} g$'dir. $\frac{1}{10}$'luk bir kazanç $-20$ dB, gücün yarısı ise $-3.01$ dB'dir. Bir filtre zincirinde desibeller toplanır. @fig:ltis-responses içindeki resim üç yumuşatıcının kazançlarını gösterir.

::: figure fig:ltis-responses {fig=c6-ltis-responses width=1}
Üç yumuşatıcının kazançları. (a) Yalın sayılar olarak. (b) Desibel cinsinden. İlk ikisinin, $\frac{2\pi}{3}$'te ve $\pi$'de, birer sıfırı vardır. Özyinelemenin en düşük kazancı $\pi$'de $-25.575$ dB'dir.
:::

Özyineleme gücü daha $\omega = 0.105$'te, yani yaklaşık 60 örneklik bir periyotta yarıya indirir.

## İki gecikme

Bir $e^{i\omega n}$ tonu $g\, e^{i(\omega n + \theta)} = g\, e^{i\omega(n + \theta/\omega)}$ olarak çıkar. Demek ki $\omega \ne 0$ için $-\theta(\omega)/\omega$ örnek gecikir; bu, [faz gecikmesi]{.idx}dir. $\theta(0) = 0$'dan başlayarak sürekli olan $\theta$'yı alıyoruz. @ex:ltis-smoothers örneğinde bu, $0.507/\omega = 8.07$ örnekti. Ama bir ton hiç başlamaz ve hiç bitmez. Bir ileti göndermek için bir şeyi, örneğin tonun büyüklüğünü, değiştirmek zorundayız. Değişiklik ne zaman ulaşır?

Birbirine yakın $\omega_0 \pm \varepsilon$ frekanslarında iki ton alın. Toplamları $2 \cos(\varepsilon n)\, e^{i\omega_0 n}$'dir: hızlı bir ton, yani [taşıyıcı]{.idx}, yavaş $2 \cos \varepsilon n$ [zarf]{.idx}ının içindedir. $\omega_0$ yakınında kazanç $1$ ise filtre $\theta(\omega_0 \pm \varepsilon) \approx \theta(\omega_0) \pm \varepsilon\, \theta'(\omega_0)$ fazlarını ekler. Demek ki zarf yaklaşık olarak $2 \cos\big( \varepsilon (n + \theta'(\omega_0)) \big)$ olur. $-\theta'(\omega_0)$ örnek gecikir.

::: definition def:ltis-group-delay (Grup gecikmesi)
$\sum_n \lvert n\, h[n] \rvert < \infty$ ve $\hat h(\omega) \ne 0$ olsun. $h$ filtresinin $\omega$'daki **grup gecikmesi** (group delay) şudur:
$$ \tau(\omega) = \operatorname{Re} \frac{i\, \hat h'(\omega)}{\hat h(\omega)} = \operatorname{Re} \frac{\sum_n n\, h[n]\, e^{-in\omega}}{\hat h(\omega)} . $$ {#eq:ltis-group-delay}
:::

::: lean def:ltis-group-delay
:::

$h$ üzerindeki koşul seriyi terim terim türevlememize izin verir; bu da ikinci biçimi verir. $\omega$ yakınında, türevlenebilir $g > 0$ ve $\theta$ ile $\hat h = g\, e^{i\theta}$'dır. O zaman $\frac{i\hat h'}{\hat h} = \frac{i g'}{g} - \theta'$ olur. Demek ki $\tau = -\theta'$'dür ve sanal kısım ancak ve ancak $g'(\omega) = 0$ ise $0$'dır.

::: proposition prop:ltis-group-delay (Filtre zarfı geciktirir) {lean="none: the envelope bound needs a Taylor expansion of the frequency response and of a twice differentiable envelope inside the convolution sum, which has no short proof from Mathlib"}
$\sum_n n^2 \lvert h[n] \rvert < \infty$, $\hat h(\omega_0) \ne 0$ ve $\lvert \hat h \rvert'(\omega_0) = 0$ olsun. $a \colon \mathbb{R} \to \mathbb{C}$, $\lvert a'' \rvert \le M$ olan, iki kez sürekli türevlenebilir bir fonksiyon ve $\varepsilon > 0$ olsun. $x[n] = a(\varepsilon n)\, e^{i\omega_0 n}$ girdisi, bütün $n \in \mathbb{Z}$'ler için şunu sağlayan bir $y$ çıktısı verir:
$$ \Big\lvert y[n] - \hat h(\omega_0)\, e^{i\omega_0 n}\, a\big( \varepsilon (n - \tau(\omega_0)) \big) \Big\rvert \le \frac{\varepsilon^2 M}{2} \Big( \sum_k k^2 \lvert h[k] \rvert + \lvert \hat h(\omega_0) \rvert\, \tau(\omega_0)^2 \Big) $$ {#eq:ltis-envelope-error}
:::

::: proof
$t = \varepsilon n$ ve $\tau = \tau(\omega_0)$ koyun. Çıktı $y[n] = e^{i\omega_0 n} \sum_k h[k]\, e^{-ik\omega_0}\, a(t - \varepsilon k)$'dir. Kalanı integral biçiminde olan Taylor formülü gereğince $\lvert R(s) \rvert \le \frac{M s^2}{2}$ ile $a(t - s) = a(t) - s\, a'(t) + R(s)$ olur. $s = \varepsilon k$ ile toplam şuna dönüşür:
$$ \hat h(\omega_0)\, a(t) - \varepsilon\, a'(t) \sum_k k\, h[k]\, e^{-ik\omega_0} + \sum_k h[k]\, e^{-ik\omega_0} R(\varepsilon k) . $$
Son toplam en çok $\frac{\varepsilon^2 M}{2} \sum_k k^2 \lvert h[k] \rvert$'dir. Ortadaki toplam $i \hat h'(\omega_0)$'dır. Kazancın $\omega_0$'daki türevi $0$ olduğundan $i\hat h'(\omega_0)/\hat h(\omega_0)$ oranı gerçektir, dolayısıyla $\tau$'dur. Demek ki ilk iki terim $\hat h(\omega_0) \big( a(t) - \varepsilon \tau a'(t) \big)$'dir. $s = \varepsilon \tau$ ile Taylor formülü gereğince bu, $\hat h(\omega_0)\, a(t - \varepsilon\tau)$'dan en çok $\lvert \hat h(\omega_0) \rvert \frac{M \varepsilon^2 \tau^2}{2}$ kadar farklıdır.
:::

::: example ex:ltis-recursion-delay (Özyinelemenin gecikmesi)
$\hat h(\omega) = \frac{0.1}{1 - 0.9\, e^{-i\omega}}$ olsun. O zaman $i\hat h'(\omega) = \frac{0.1 \cdot 0.9\, e^{-i\omega}}{(1 - 0.9\, e^{-i\omega})^2}$ ve şu geçerlidir:
$$ \tau(\omega) = \operatorname{Re} \frac{0.9\, e^{-i\omega}}{1 - 0.9\, e^{-i\omega}} = \frac{0.9 \cos \omega - 0.81}{1.81 - 1.8 \cos \omega} . $$
$\omega = 0$'da kazancın türevi $0$'dır ve $\tau(0) = \frac{0.09}{0.01} = 9$'dur. @ex:ltis-smoothers örneğindeki $\frac{2\pi}{100}$ frekansında grup gecikmesi şimdiden $6.51$'e inmiştir, faz gecikmesi ise $8.07$'dir. $\omega = \pi$'de grup gecikmesi $-\frac{0.9}{1.9} \approx -0.47$'dir.
:::

Gecikmeyi bir taşıyıcı üzerinde görmek için $h[n]$'yi $e^{i\omega_0 n}$ ile çarpın. Bu, frekans yanıtını $\omega_0$ kadar kaydırır, dolayısıyla yeni filtrenin $\omega_0$'da kazancı $1$, fazı $0$ ve grup gecikmesi $9$'dur (@fig:ltis-delay). Kaydırılmış zarfın en büyük hatası $0.026$'dır. @prop:ltis-group-delay önermesinin sınırı, $\varepsilon = \frac{1}{40}$, $M = 1$ ve $\sum_k k^2 \lvert h[k] \rvert = 171$ ile, $\frac{171 + 81}{3200} \approx 0.079$'dur.

::: figure fig:ltis-delay {fig=c6-ltis-delay width=1}
Bir taşıyıcı üzerinde yavaş bir zarf, orada grup gecikmesi 9 olan bir filtreden önce ve sonra. Girdi, $\omega_0 = \frac{2\pi}{10}$ ile $x[n] = e^{-(n/40)^2/2}\, e^{i\omega_0 n}$, filtre ise $y[n] = 0.9\, e^{i\omega_0} y[n-1] + 0.1\, x[n]$ özyinelemesidir. Paneller gerçek kısımları gösterir. Zarf 9 örnek kayar, içindeki taşıyıcı ise kaymaz.
:::

## Bütün tonları eşit geciktiren filtreler

$h$, filtre katsayıları $h[0], \dots, h[M]$ olan ve $h[n] = h[M - n]$ koşulunu sağlayan gerçek bir FIR filtre olsun. $n$ ve $M - n$ numaralı katsayıları birleştirin:
$$ \hat h(\omega) = e^{-i\omega M/2} A(\omega), \qquad A(\omega) = \sum_{n=0}^M h[n] \cos\big( \omega (n - \tfrac{M}{2}) \big) . $$ {#eq:ltis-linear-phase}
$A$ fonksiyonu gerçektir. $A(\omega) \ne 0$ olan yerde faz $-\frac{\omega M}{2}$ ya da bunun $\pi$ fazlasıdır. Demek ki grup gecikmesi tam olarak $\frac{M}{2}$ örnektir. Böyle bir filtre [doğrusal faz]{.idx}lıdır.

::: check chk:ltis-delay
1. Bir filtrenin bir frekansta kazancı $0.5$'tir. Bu kaç desibeldir? $-40$ dB hangi kazançtır?
2. $y[n] = x[n-3]$'ün faz gecikmesi ve grup gecikmesi nedir?
:::
