---
title: "İdeal alçak geçiren filtre"
source: content/C6-signal-processing/04-filters/02-fltr-ideal.md
source_hash: "bc782fbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kutunun katsayıları

::: definition def:fltr-ideal (İdeal alçak geçiren filtre) {lean="none: this library has only the function by which the filter multiplies, not the filter as a system"}
$0 < \omega_c < \pi$ olsun. Kesim frekansı $\omega_c$ olan **ideal alçak geçiren filtre** (ideal low-pass filter), $\hat x$'i, periyodu $2\pi$ olan ve $\lvert \omega \rvert \le \omega_c$ için $m(\omega) = 1$, $\omega_c < \lvert \omega \rvert \le \pi$ için $m(\omega) = 0$ olan $m$ fonksiyonuyla çarpan, $\ell^2$ üzerindeki sınırlı sistemdir.
:::

Bu, @thm:ltis-multiplier teoremindeki sistemlerden biridir. Darbe yanıtının örnekleri $m$'nin Fourier katsayılarıdır:
$$ h[n] = \frac{1}{2\pi} \int_{-\omega_c}^{\omega_c} e^{in\omega}\, d\omega = \frac{\sin \omega_c n}{\pi n} \quad (n \ne 0), \qquad h[0] = \frac{\omega_c}{\pi} . $$ {#eq:fltr-ideal-taps}
$\omega_c = \frac{\pi}{2}$ için filtre katsayıları $0$'da $\frac12$, sonra iki yanda $\frac1\pi, 0, -\frac{1}{3\pi}, 0, \frac{1}{5\pi}, \dots$'dir.

::: proposition prop:fltr-ideal (İdeal filtrenin yapabildikleri ve yapamadıkları) {lean="none: Mathlib has the Fourier basis of L^2 of the circle, but the Lean files do not identify l^2 signals with L^2 of the circle, which the ideal filter as an orthogonal projection needs"}
Kesim frekansı $\omega_c$ olan ideal alçak geçiren filtre, $\ell^2$'nin, $\omega_c < \lvert \omega \rvert \le \pi$ olan hemen hemen her $\omega$ için $\hat x(\omega) = 0$ olan $x$ sinyalleri üzerine dik izdüşümüdür. Ne nedensel ne de kararlıdır.
:::

::: proof
$m$ ile çarpma tam olarak bu kümenin sinyallerini olduğu gibi bırakır. Genel bir $x$ için $Tx$ ve $x - Tx$'in dönüşümleri $m \hat x$ ve $(1 - m) \hat x$'tir. Kümedeki $y$ için $\hat y = m \hat y$'dir, dolayısıyla $(1 - m) \hat x$ ile $\overline{\hat y}$'nin çarpımı $0$'dır. Parseval özdeşliği gereğince $x - Tx$, $y$'ye diktir, dolayısıyla $T$ bu izdüşümdür.

$h[-1] = \frac{\sin \omega_c}{\pi} > 0$ olduğundan filtre nedensel değildir. Kararlı olduğunu varsayın. O zaman @thm:ltis-stability gereğince $h \in \ell^1$'dir ve $\hat h$, sürekli fonksiyonların bir düzgün limitidir, dolayısıyla süreklidir. Ama hemen hemen her yerde $\hat h = m$'dir ve hiçbir sürekli fonksiyon, $m$'nin sıçramasının yakınında $m$'ye hemen hemen her yerde eşit değildir.
:::

İdeal filtre kaydın bütününü, geleceği de, gerektirir. Bir gecikme yardım etmez, çünkü katsayılar $-\infty$'a kadar sürer.

## Nedensel bir filtre bir bandı gideremez

Başka bir nedensel filtre bir bant üzerinde tam olarak $0$ olabilir mi? Tek tek frekanslarda bu kolaydır: üç komşunun ortalaması $\frac{2\pi}{3}$'ü giderir. Bir aralık üzerinde olanaksızdır.

::: theorem thm:fltr-causal-gap (Nedensel, kararlı bir filtrenin boşluğu yoktur) {lean="none: Mathlib has no theorem that a causal l^1 filter whose response vanishes on an interval is 0, which needs the boundary uniqueness of functions in the Hardy space"}
$h \in \ell^1$ ve $n < 0$ için $h[n] = 0$ olsun. Uzunluğu pozitif olan bir aralıktaki her $\omega$ için $\hat h(\omega) = 0$ ise $h = 0$'dır.
:::

::: proof
$F(z) = \sum_{n \ge 0} h[n]\, z^n$ koyun. Seri $\lvert z \rvert \le 1$ için düzgün yakınsar. Demek ki $F$ kapalı diskte sürekli, açık $\mathbb{D}$ diskinde holomorftur ve $F(e^{-i\omega}) = \hat h(\omega)$'dır. Varsayım gereğince çemberin açık bir yayı üzerinde $F = 0$'dır.

Bu yayın sonlu sayıda döndürülmüş kopyası, @fig:fltr-rotations içindeki gibi, çemberi örter. Demek ki öyle $\theta_1, \dots, \theta_m$ açıları vardır ki, $\lvert z \rvert = 1$ olan her $z$ için $e^{i\theta_j} z$ sayılarından biri yayın üzerindedir. O zaman
$$ G(z) = F(e^{i\theta_1} z)\, F(e^{i\theta_2} z) \cdots F(e^{i\theta_m} z) $$
çarpımı çemberin bütünü üzerinde $0$'dır. Ayrıca kapalı diskte sürekli, $\mathbb{D}$'de holomorftur. $\mathbb{D}$'de $G(z) = \sum_{n \ge 0} g_n z^n$ olsun. $0 < r < 1$ için terim terim integral alır ve şunu elde ederiz:
$$ g_n r^n = \frac{1}{2\pi} \int_0^{2\pi} G(re^{it})\, e^{-int}\, dt . $$
$r \to 1$ iken $G(re^{it})$ fonksiyonları $G(e^{it}) = 0$'a düzgün yakınsar. Demek ki her $n$ için $g_n = 0$ ve $\mathbb{D}$'de $G = 0$'dır.

Şimdi her $z \in \mathbb{D}$, $m$ çarpandan birinin bir sıfırıdır. Disk sayılamazdır, dolayısıyla bir çarpanın $\mathbb{D}$'de sayılamaz sayıda sıfırı vardır. $k = 2, 3, \dots$ için $\lvert z \rvert \le 1 - \frac1k$ diskleri $\mathbb{D}$'yi örter. Bunlardan biri bu sıfırlardan sonsuz tanesini içerir ve bunların o diskte bir yığılma noktası vardır. @thm:cif-identity gereğince bu çarpan $\mathbb{D}$'de $0$'dır. O zaman $F = 0$ ve bütün $h[n]$ katsayıları $0$'dır.
:::

::: figure fig:fltr-rotations {fig=c6-fltr-rotations width=0.8}
@thm:fltr-causal-gap teoreminin ispatı. (a) Birim çemberin, üzerinde $F$'nin sıfır olduğu bir yayı. (b) Döndürülmüş dört kopya çemberi örter.
:::

Demek ki @def:fltr-specification tanımındaki $\delta_s$ durdurma bandı hatası pozitif olmalıdır.

## Katsayıları kesmek

Yine de ideal katsayılardan başlayabilir, $\lvert n \rvert \le K$ olanları tutabilir ve onları $K$ adım geciktirebiliriz. Sonuç, $2K + 1$ katsayılı nedensel bir filtredir. Gecikmeden önceki yanıtı, gerçek olan şu fonksiyondur:
$$ A_K(\omega) = \frac{\omega_c}{\pi} + \frac{2}{\pi} \sum_{n=1}^{K} \frac{\sin \omega_c n}{n} \cos n\omega , $$ {#eq:fltr-cut}
yani $m$ kutusunun bir kısmi Fourier toplamı. Bir sıçramanın yakınındaki bir kısmi toplam [[gibbs-phenomenon|Gibbs olayı]]nı gösterir.

::: example ex:fltr-gibbs (Aşma kaybolmaz)
$\omega_c = \frac{\pi}{2}$ olsun. $w$, $(0, \pi)$ üzerinde değeri $1$, $(-\pi, 0)$ üzerinde $-1$ olan kare dalga olmak üzere, kutu $m(\omega) = \frac12 + \frac12 w\big(\omega + \frac{\pi}{2}\big)$'dir. Demek ki @thm:fejr-gibbs, $A_K$'nin en büyük değerini tam olarak verir. Çift sayı olan $K$ için bu değer $\omega = \frac{\pi}{2} - \frac{\pi}{K}$'de alınır. Tepeler 21, 101 ve 401 katsayı için $1.0912$, $1.0896$ ve $1.0895$'tir (@fig:fltr-gibbs). Limitleri şudur:
$$ \frac12 + \frac1\pi \int_0^\pi \frac{\sin t}{t}\, dt = 1.08949 . $$

Daha çok katsayı, aşmayı sıçramaya yaklaştırır, ama küçültmez. Simetri gereğince aynısı durdurma bandında geçerlidir. Demek ki kesim frekansının yakınındaki zayıflama, her katsayı sayısı için 21 dB'de kalır.
:::

::: figure fig:fltr-gibbs {fig=c6-fltr-gibbs width=1}
Kesim frekansı $\frac{\pi}{2}$ olan ideal alçak geçiren filtrenin (a) 21, (b) 101 ve (c) 401 katsayıya kesilmiş hâlinin $A_K$ yanıtı. Nokta, en büyük değeri işaretler.
:::

Öteki kesim frekansları aynı limiti verir. Kısım 4.4-4.6, hepsi simetrik katsayılarla, keskin kenardan üç yolla vazgeçer, bu yüzden önce simetriye bakıyoruz.

::: check chk:fltr-ideal
1. Kesim frekansı $\frac{\pi}{3}$ olan ideal alçak geçiren filtrenin $h[0], h[1], h[2], h[3]$ katsayılarını hesaplayın.
2. Kesim frekansı $\frac{\pi}{2}$ olan ideal filtre, $x[n] = \delta[n]$ için hangi sinyali döndürür? Enerjinin ne kadarını tutar?
3. @thm:fltr-causal-gap neden ideal alçak geçiren filtrenin varlığıyla çelişmez? Kararlı olup nedensel olmayan hangi filtrenin bir boşluğu vardır?
:::
