---
title: "Bir serbestlik derecesi"
source: content/C8-classical-mechanics/01-newton-two-body/03-nwtn-one-degree.md
source_hash: "be147ab2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğru üzerinde, yalnızca bulunduğu yere bağlı bir kuvvetin etkisindeki bir nokta, en basit korunumlu sistemdir. N4, Bölüm 11 onun faz portresini çizdi. Burada kütleyi ekliyor ve sarkacın periyodunu hesaplıyoruz [@arnold1989, §4]. Merkezî bir alan @sec:nwtn-central kısmında bu probleme indirgenir.

## Periyot

$U$ açık bir aralık üzerinde $C^2$ sınıfından olsun ve kütlesi $m > 0$ olan bir nokta şu denkleme göre hareket etsin:
$$ m x'' = -U'(x) . $$ {#eq:nwtn-one-degree}
Bu, $V = U/m$ potansiyeliyle, @def:phpl-conservative tanımındaki [[conservative-system|korunumlu sistem]]dir. Demek ki $E = \frac12 m x'^2 + U(x)$ enerjisi sabittir ve hareket $U(x) \le E$ olan yerde kalır.

::: proposition prop:nwtn-period (Kapalı bir yörüngenin periyodu)
$a < b$ için $U(a) = U(b) = E$, $a < x < b$ için $U(x) < E$ ve $U'(a) < 0 < U'(b)$ olsun. O zaman @eq:nwtn-one-degree denkleminin $a$ ile $b$ arasındaki, enerjisi $E$ olan hareketi şu periyotla periyodiktir:
$$ T = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$ {#eq:nwtn-period}
:::

::: proof
$V = U/m$ ve $e = E/m$ ile @prop:phpl-period önermesinin varsayımları sağlanır. Demek ki hareket şu periyotla periyodiktir:
$$ T = 2 \int_a^b \frac{dx}{\sqrt{2(e - V(x))}} = 2 \int_a^b \frac{\sqrt{m} \, dx}{\sqrt{2(E - U(x))}} = \sqrt{2m} \int_a^b \frac{dx}{\sqrt{E - U(x)}} . $$
:::

::: lean prop:nwtn-period
:::

## Sarkaç

$g$ yer çekiminde uzunluğu $\ell$ olan bir sarkacın en alçak konumdan ölçülen açısı $q$'dur ve $q'' = -(g/\ell) \sin q$'dur. Zaman biriminin değiştirilmesi $g/\ell = 1$ yapar:
$$ q'' = -\sin q , \qquad H(q, p) = \frac12 p^2 - \cos q , \qquad p = q' . $$ {#eq:nwtn-pendulum}
@fig:nwtn-pendulum-phase, $H$'nin düzey eğrilerini gösteriyor. $0 < A < \pi$ ile $H = -\cos A$ düzeyi, genliği $A$ olan salınımdır. $H = 1$ düzeyi, $\pm\pi$ dik konumlarından geçen ayırıcı eğridir. Onun üstünde sarkaç durmadan tepeden aşıp döner.

::: figure fig:nwtn-pendulum-phase {fig=c8-nwtn-pendulum-phase width=1.0}
Sarkacın faz portresi. Genlikleri $0.8$, $1.6$ ve $2.4$ olan salınımlar orijinin etrafını dolanır. $H = 1$ ayırıcı eğrisi (vurgu renginde) $\pm\pi$'deki eyerleri birleştirir; $H = 1.5$ ve $2.4$ olan dönmeler onun üstünden ve altından geçer. Her yörüngenin bir Runge-Kutta hesabı boyunca $H$, $10^{-8}$ duyarlıkla sabit kalır.
:::

$q'' = -q$ doğrusal denkleminin periyodu her genlik için $2\pi = 6.283185$'tir. Sarkaç daha yavaştır.
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad 0 \le k < 1 , $$ {#eq:nwtn-k}
birinci tür tam eliptik integral olsun.

::: proposition prop:nwtn-pendulum-period (Sarkacın periyodu)
@eq:nwtn-pendulum sarkacının genliği $0 < A < \pi$ olan salınımının periyodu $T(A) = 4 K(\sin(A/2))$'dir. Özel olarak $T(0.1) = 6.287115$, $T(1) = 6.699976$ ve $T(\pi/2) = 7.416299$'dur.
:::

::: proof
Salınımın enerjisi $E = -\cos A$'dır, salınım $\pm A$'da geri döner ve $U'(\pm A) = \pm\sin A \ne 0$'dır. $m = 1$ ile @prop:nwtn-period ve $U$'nun simetrisi gereğince
$$ T(A) = 2\sqrt{2} \int_0^A \frac{dq}{\sqrt{\cos q - \cos A}} . $$
$k = \sin(A/2)$ olsun. O zaman $\cos q - \cos A = 2(k^2 - \sin^2(q/2))$'dir. $0 \le \varphi \le \pi/2$ ile $\sin(q/2) = k \sin\varphi$ koyun. O zaman $\cos(q/2) = \sqrt{1 - k^2 \sin^2 \varphi}$ olmak üzere $\cos q - \cos A = 2k^2 \cos^2\varphi$ ve $\frac12 \cos(q/2) \, dq = k \cos\varphi \, d\varphi$'dir. Demek ki integrand $\sqrt2 \, d\varphi / \sqrt{1 - k^2\sin^2\varphi}$ olur ve $T(A) = 4K(k)$'dir. Sayılar bir sonraki paragraftan gelir.
:::

::: lean prop:nwtn-pendulum-period
:::

Bu, N4'teki @eq:phpl-pendulum-period eşitliğidir. Sayılar, @eq:nwtn-k için $400$ eşit adımlı yamuk kuralından gelir ve $200$ adım aynı yazılı basamakları verir. Daha hızlı bir yöntem $M$ aritmetik-geometrik ortalamasını kullanır: $K(\sin(A/2)) = \pi / (2 M(1, \cos(A/2)))$. Bu, Gauss'un bir teoremidir ve Go paketinin bir testi iki yöntemi karşılaştırır. $3$'e kadar her genlik için, ortalamaların beş adımı tam çift duyarlık verir. Go'daki `PendulumPeriod` fonksiyonu $T$'yi bu yolla hesaplar.

::: example ex:nwtn-pendulum-periods (Üç genlik)
$A = 0.1$ için $K = 1.571779$ ve $T = 6.287115$'tir; bu, $2\pi$'den yalnızca $\%0.06$ fazladır. $A = 1$ için $K = 1.674994$ ve $T = 6.699976$'dır; bu, $\%6.6$ fazladır. $A = \pi/2$ için $k = 1/\sqrt2$, $K = 1.854075$ ve $T = 7.416299$'dur; bu, $\%18$ fazladır. @fig:nwtn-period, $T(A)$'yı gösteriyor. $A = 3$'te $16.155539$'dur ve $A \to \pi$ iken $T \to \infty$ olur.
:::

::: figure fig:nwtn-period {fig=c8-nwtn-period width=0.85}
Sarkacın $T(A) = 4K(\sin(A/2))$ periyodu, genliğe karşı. $2\pi$'den (kesikli) başlar ve $A \to \pi$ iken sınırsız büyür. Noktalar $A = 0.1$, $1$ ve $\pi/2$'yi işaretler. Program $T$'yi bir kuadratürle ve Runge-Kutta yöntemiyle kontrol eder.
:::

::: pitfall pit:nwtn-small-angle (Küçük açı yasasının sınırları vardır)
$T = 2\pi$ yasası sarkaca değil, $q'' = -q$'ya aittir. Küçük $A$ için $T(A) \approx 2\pi(1 + A^2/16)$'dır; bu, $A = 0.1$'de $6.287112$ verir. Genliği $0.1$'den $0.2$'ye çıkan bir saat yaklaşık $\%0.19$, yani günde $2.7$ dakika geri kalır.
:::

::: check chk:nwtn-one-degree
1. Kütlesi 2 olan bir nokta $U(x) = x^2$ içinde hareket ediyor. Periyodunu @eq:nwtn-period ile hesaplayın.
2. Bir birim kütle $U(x) = x^4/4$ içinde $E = 1/4$ ile hareket ediyor. Nerede geri döner? Periyodunu $[0, 1]$ üzerinde bir integral olarak yazın.
3. $k \to 1$ iken $K(k)$'ye ne olur? Bu, ayırıcı eğri üzerindeki hareket hakkında ne söyler?
:::
