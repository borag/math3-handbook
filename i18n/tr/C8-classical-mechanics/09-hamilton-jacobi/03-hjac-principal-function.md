---
title: "Uç noktanın bir fonksiyonu olarak etki"
source: content/C8-classical-mechanics/09-hamilton-jacobi/03-hjac-principal-function.md
source_hash: "cedd4ee1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hamilton-Jacobi denkleminin, anlamı doğrudan olan bir çözümü vardır. Bu, Bölüm 3'ün, gerçek hareketler boyunca hesaplanan ve ucun bir fonksiyonu sayılan etkisidir [@landau1976, Bölüm VII], [@arnold1989, §46].

## Hamilton'ın baş fonksiyonu

$L(q, v, t)$, $\mathbb{R}^n$'deki konumlardan oluşan bir açık küme üzerinde hiperdüzenli bir Lagranjiyen (@def:hmec-hyperregular) ve $H$ onun Hamilton fonksiyonu olsun. Bir $(q_0, t_0)$ başlangıcını sabit tutun. $q_0$'dan çıkan hareketi $p_0$ ilk momentumu belirler. Hareketin $t$ anındaki konumu, $p_0$ ve $t$'nin pürüzsüz bir fonksiyonudur.

::: definition def:hjac-principal-function (Hamilton'ın baş fonksiyonu)
$V$, $t > t_0$ olan $(q, t)$ noktalarından oluşan bir açık küme olsun. Her $(q, t) \in V$ için $\gamma_{q, t}$, $[t_0, t]$ üzerinde $q_0$'dan $q$'ya giden ve ilk momentumu $(q, t)$'nin pürüzsüz bir fonksiyonu olan bir hareket olsun. Bu ailenin **Hamilton'ın baş fonksiyonu** (Hamilton's principal function) şudur:
$$ \mathcal{S}(q, t) = \int_{t_0}^tL\bigl( \gamma_{q, t}(s), \gamma_{q, t}'(s), s \bigr)\,ds . $$ {#eq:hjac-principal}
:::

::: lean def:hjac-principal-function
:::

Bölüm 3'te $S$ harfi herhangi bir eğrinin etkisi demektir (@def:varp-action). Burada yalnızca hareketlere izin verilir ve $\mathcal{S}$, bir eğriler uzayı üzerinde değil, $V$ üzerinde bir fonksiyondur.

Böyle bir aile ne zaman vardır? $q$ ucunun $p_0$'a göre türevi bir harekette tersinirse, @thm:inverse-function onun yakınında bir aile verir. Kısa süreler için durum budur. Gerçekten de $q = q_0 + (t - t_0)\,\partial H/\partial p(q_0, p_0, t_0) + O((t - t_0)^2)$'dir ve aynısı, $p_0$'ların kompakt kümeleri üzerinde düzgün olarak, $p_0$'a göre türevler için de geçerlidir. $L$ hiperdüzenli olduğundan $\partial^2H/\partial p^2$ matrisi tersinirdir. Demek ki $q$'nun türevi, küçük $t - t_0 > 0$ için tersinirdir. Tam $t = t_0$'da bütün hareketler $q_0$'dadır ve $\mathcal{S}$'nin orada bir tekilliği vardır.

::: theorem thm:hjac-principal-function (Baş fonksiyon denklemi çözer)
$V$ üzerinde $\mathcal{S}$ fonksiyonu pürüzsüzdür ve
$$ d\mathcal{S} = p\,dq - H\,dt , $$ {#eq:hjac-dprincipal}
burada $p$, $\gamma_{q, t}$'nin son momentumudur ve $H$, $(q, p, t)$'de alınır. Demek ki $\mathcal{S}$, @eq:hjac-time Hamilton-Jacobi denklemini çözer.
:::

::: lean thm:hjac-principal-function
:::

Bunu @exr:hjac-principal-function alıştırmasında ispatlarsınız. $\partial\mathcal{S}/\partial q$ formülü, hareket eden bir uçla, birinci varyasyondan (@thm:varp-first-variation) gelir. Bir hareket için @eq:varp-first-variation-parts içindeki integral $0$'dır ve geriye yalnızca $L_v \cdot h = p \cdot h$ uç terimi kalır.

::: example ex:hjac-principal-free (İki baş fonksiyon)
$m = 1$ ve $t_0 = 0$ olsun.

- Serbest parçacık için $(q, t)$'ye giden hareketin hız vektörü sabittir ve $(q - q_0)/t$'dir, dolayısıyla $\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$'dir. O zaman $\partial\mathcal{S}/\partial q = (q - q_0)/t$ momentum, $-\partial\mathcal{S}/\partial t = \lvert q - q_0 \rvert^2/(2t^2)$ ise enerjidir.
- $H = \frac12(p^2 + \nu^2q^2)$ osilatörü için $q(0) = q_0$ ve $q(t) = q$ olan hareket $0 < \nu t < \pi$ için vardır ve biriciktir ve
$$ \mathcal{S}(q, t) = \frac{\nu}{2\sin\nu t}\Bigl( (q^2 + q_0^2)\cos\nu t - 2qq_0 \Bigr) . $$ {#eq:hjac-principal-oscillator}
$q_0 = 0$ ve $q = \nu = 1$ için bu, @ex:varp-oscillator örneğinin $\frac12\cot t$ değeridir.
:::

## Hareketlerin kesiştiği yer

$\nu t = \pi$'de @eq:hjac-principal-oscillator formülü bozulur. $q_0$'dan çıkan hareketler $q(t) = q_0\cos\nu t + \frac{p_0}\nu\sin\nu t$'dir ve $t = \pi/\nu$'de, her $p_0$ için, hepsi $-q_0$'dadır (@fig:hjac-principal). Bu noktaya giden sonsuz sayıda hareket vardır; bu andaki başka hiçbir noktaya giden hareket ise yoktur. Demek ki $\mathcal{S}$ orada $q$'nun bir fonksiyonu olarak tanımlı değildir. Bölüm 3'te aynı an, etkinin bir minimumu olduğu aralığın sonu olarak karşımıza çıktı (@prop:varp-short-minimum).

::: figure fig:hjac-principal {fig=c8-hjac-principal width=0.85}
$\nu = 1$ olan osilatörün, $t = 0$'da $q_0 = \frac12$'den çıkan, ilk momentumları $-2$'den $2$'ye kadar olan hareketleri. $q$ ekseni ile kesikli doğru arasında her $(q, t)$ noktası tek bir hareketin üzerindedir. $t = \pi$'de bütün hareketler $q = -\frac12$'de buluşur.
:::

## Karakteristikler

Herhangi $S(q, t_0) = \sigma(q)$ başlangıç değerleriyle de başlayabiliriz. Her $q$ noktası $p = \partial\sigma/\partial q$ momentumuyla başlasın ve Hamilton denklemlerine göre hareket etsin; $S$ de hareket boyunca $p \cdot q' - H = L$ hızıyla artsın. $q$ başlangıcından $t$ anındaki konuma giden dönüşüm bir difeomorfizma olduğu sürece, bu, her noktada bir değer verir ve sonuç @eq:hjac-time denklemini çözer. Hareketler, kısmi diferansiyel denklemin karakteristikleridir. Demek ki Hamilton denklemleri ile Hamilton-Jacobi denklemi bir problemin iki biçimidir [@evans2010, Kısım 3.3].

## Karakteristik fonksiyon

$L$ ve $H$, $t$'ye bağlı olmasın ve $t_0 = 0$ olsun. O zaman, verilen bir süre yerine verilen bir $E$ enerjisiyle $q_0$'dan $q$'ya giden hareketi sorabiliriz.

::: definition def:hjac-characteristic-function (Hamilton'ın karakteristik fonksiyonu)
$V$'nin bir noktasında $\partial^2\mathcal{S}/\partial t^2 \ne 0$ olduğunu varsayın. Onun yakınında $-\partial\mathcal{S}/\partial t(q, t) = E$'yi $t = t(q, E)$ için çözün. **Hamilton'ın karakteristik fonksiyonu** (Hamilton's characteristic function) şudur:
$$ W(q, E) = \mathcal{S}(q, t(q, E)) + E\,t(q, E) . $$ {#eq:hjac-characteristic}
:::

::: lean def:hjac-characteristic-function
:::

@eq:hjac-dprincipal gereğince $E = -\partial\mathcal{S}/\partial t$ sayısı hareketin enerjisidir. Demek ki $W$, $-\mathcal{S}$'den, $H$'yi $L$'den yapan aynı adımla, bu kez $(t, E)$ çiftinde çıkar. $dW = d\mathcal{S} + E\,dt + t\,dE$'den şunu elde ederiz:
$$ dW = p\,dq + t\,dE , \qquad \text{dolayısıyla} \qquad H\Bigl( q, \frac{\partial W}{\partial q} \Bigr) = E , \qquad \frac{\partial W}{\partial E} = t . $$ {#eq:hjac-dw}
Hareket boyunca $L + H = p \cdot q'$'dür, dolayısıyla $W = \int_0^tp \cdot q'\,ds$'dir. Bu, @def:varp-reduced-action tanımının, hareket boyunca alınan indirgenmiş etkisidir.

::: example ex:hjac-characteristic-free (Serbest parçacık)
$\mathcal{S} = \lvert q - q_0 \rvert^2/(2t)$ için enerji $E = \lvert q - q_0 \rvert^2/(2t^2)$'dir. Demek ki $t = \lvert q - q_0 \rvert/\sqrt{2E}$ ve $W = \sqrt{2E}\,\lvert q - q_0 \rvert$'dir. $E$'ye göre türevi $\lvert q - q_0 \rvert/\sqrt{2E} = t$'dir.
:::

::: pitfall pit:hjac-three-s (Üç fonksiyon)
Bir $S(q, P)$ üreteç fonksiyonu, @eq:hjac-mixed koşulunu sağlayan herhangi bir fonksiyon olabilir. Bir tam integral, Hamilton-Jacobi denklemini de çözen bir üreteç fonksiyondur. $\mathcal{S}(q, t)$ baş fonksiyonu tek bir çözümdür ve bir başlangıca aittir.
:::

::: check chk:hjac-principal
1. Kütlesi $m$ olan serbest bir parçacık için $\mathcal{S}(q, t)$'yi hesaplayın ve @eq:hjac-time denklemini kontrol edin.
2. $\partial\mathcal{S}/\partial q$'nun hareketin son momentumu olduğunu @eq:hjac-principal-oscillator formülünden kontrol edin.
3. $\nu = 1$, $q_0 = \frac12$ olan osilatör için $\frac{3\pi}2$ sürede $q_0$'dan $q$'ya kaç hareket gider?
:::
