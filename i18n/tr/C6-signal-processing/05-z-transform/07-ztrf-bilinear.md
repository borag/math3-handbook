---
title: "Devrelerden özyinelemelere"
source: content/C6-signal-processing/05-z-transform/07-ztrf-bilinear.md
source_hash: "65248210"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.8'deki devrenin kazancının karesi, $\Omega = 2\pi RC\,\xi$ ile, $\frac{1}{1 + \Omega^2}$'dir. Bu yavaş azalır: yarı güç frekansının iki katında hâlâ $\frac15$'tir. S. Butterworth 1930'da $\Omega < 1$ için düz, $\Omega > 1$ için küçük olan bir filtre istedi ve kazancın karesi olarak $\frac{1}{1 + \Omega^{2N}}$'yi kullandı. Bu kısım onun filtresini bir özyinelemeye çevirir.

## Butterworth'un filtresi

Sürekli zamanda, sonlu sayıda bobin, kondansatör ve dirençten yapılmış bir filtrenin frekans yanıtı, $G$ karmaşık bir $s$ değişkeninin rasyonel bir fonksiyonu olmak üzere, $G(i\Omega)$'dır. Bir direnci ve bir kondansatörü olan devre için, $RC$ zaman biriminde, $G(s) = \frac{1}{1 + s}$'dir (@prop:ltis-rc). $G$, $\infty$'da sınırlıysa ve bütün kutupları $\operatorname{Re} s < 0$ yarı düzlemindeyse filtre kararlı ve nedenseldir, çünkü bir $s_k$ kutbu $t \ge 0$ için bir $e^{s_k t}$ yanıtı verir.

::: definition def:ztrf-butterworth (Butterworth filtresi)
Mertebesi $N \ge 1$ ve kesim frekansı $\Omega_c > 0$ olan **Butterworth filtresi** (Butterworth filter), $G(s) = \frac{1}{Q(s)}$ rasyonel fonksiyonudur; burada $Q$, derecesi $N$ olan, $Q(0) = 1$ ve bütün kökleri $\operatorname{Re} s < 0$'da olan gerçek bir polinomdur ve şu geçerlidir:
$$ |G(i\Omega)|^2 = \frac{1}{1 + (\Omega/\Omega_c)^{2N}} \qquad (\Omega \in \mathbb{R}) . $$ {#eq:ztrf-butterworth}
:::

::: lean def:ztrf-butterworth
:::

::: proposition prop:ztrf-butterworth (Butterworth filtresinin kutupları) {lean="none: the poles of the Butterworth filter come from the roots of 1 + (s / i Omega)^(2N) and the factorization of its left half plane part, which Mathlib does not give as a short proof"}
(a) Böyle tam olarak bir $G$ vardır. $\theta_k = \frac{(2k-1)\pi}{2N}$ ile kutupları
$$ s_k = \Omega_c\, (-\sin\theta_k + i\cos\theta_k) , \qquad k = 1, \dots, N , $$ {#eq:ztrf-butterworth-poles}
sayılarıdır; bunlar $|s| = \Omega_c$ çemberinin sol yarısında $\frac{\pi}{N}$'lik eşit adımlarla duran $N$ noktadır.

(b) $|G(i\Omega)|$, $\Omega = 0$'daki $1$'den $\Omega_c$'deki $\frac{1}{\sqrt2}$'ye ve $0$'a iner. $|G(i\Omega)|^2$'nin ilk $2N - 1$ türevi $\Omega = 0$'da sıfırdır.
:::

İspat @exr:ztrf-butterworth alıştırmasıdır. Kısım 5.6'daki gibi köklerin yarısını seçeriz: $1 + (s/(i\Omega_c))^{2N}$ polinomunun, bir çember üzerinde, sanal eksene göre simetrik $2N$ kökü vardır ve $Q$ sol yarıyı alır. $s_k$ ve $s_{N+1-k}$ kutupları eşleniktir. Birlikte $s^2 + 2\Omega_c \sin\theta_k\, s + \Omega_c^2$ gerçek çarpanını verirler ve $N$ tek sayıysa ortadaki kutup $s + \Omega_c$'yi verir.

## Diskten yarı düzleme bir dönüşüm

Bir [[mobius-transformation|Möbius dönüşümü]], kararlı devrelerin yarı düzlemini kararlı özyinelemelerin birim diskine götürür. **Bilineer dönüşüm** (bilinear transform) $s$'nin yerine $\frac{z-1}{z+1}$ koyar.

::: proposition prop:ztrf-bilinear (Bilineer dönüşüm) {lean="none: this library has only the inverse and the image of the disc, not the circle and the transfer function"}
$z \ne -1$ için $\beta(z) = \dfrac{z - 1}{z + 1}$ olsun.

(a) $\beta$, $\mathbb{C} \setminus \{-1\}$'den $\mathbb{C} \setminus \{1\}$'e, tersi $s \mapsto \frac{1+s}{1-s}$ olan bir birebir örten dönüşümdür. $|z| < 1$'i $\operatorname{Re} s < 0$'a, $-1$'i çıkarılmış çemberi sanal eksene, $|z| > 1$'i de $1$ noktası çıkarılmış $\operatorname{Re} s > 0$'a götürür. $z \to -1$ iken $|\beta(z)| \to \infty$ olur.

(b) $|\omega| < \pi$ için $\beta(e^{i\omega}) = i\tan\frac\omega2$'dir.

(c) $G = P/Q$, $\deg P \le \deg Q = N$ olan ve bütün kutupları $\operatorname{Re} s < 0$'da bulunan bir rasyonel fonksiyon olsun. O zaman $H(z) = G(\beta(z))$, en çok $N + 1$ filtre katsayısı ve en çok $N$ eski çıktısı olan kararlı bir özyinelemenin aktarım fonksiyonudur ve $|\omega| < \pi$ için $\hat h(\omega) = G(i\tan\frac\omega2)$'dir.
:::

İspat @exr:ztrf-bilinear alıştırmasıdır. $\operatorname{Re}\beta(z) = \frac{|z|^2 - 1}{|z + 1|^2}$ eşitliğinden başlar. Demek ki kararlılık korunur ve mertebe büyümez. $-\infty < \Omega < \infty$ ekseninin bütünü, her nokta bir kez olmak üzere, $-\pi < \omega < \pi$'ye gider, ama $\Omega = \tan\frac\omega2$ ile bükülür (@fig:ztrf-bilinear). $\Omega = \infty$ noktası $\omega = \pi$'ye gider. Bu yüzden $\omega_c$ kesim frekansı için $G$'yi $\Omega_c = \tan\frac{\omega_c}{2}$ ile tasarlayın.

::: figure fig:ztrf-bilinear {fig=c6-ztrf-bilinear width=1}
Bilineer dönüşüm. (a) $\operatorname{Re} s < 0$ yarı düzlemi, $\operatorname{Re} s = -0.25, -0.5, -1$ (kesikli) ve $\operatorname{Im} s = \pm 0.5, \pm 1$ (düz çizgi) doğruları ve $\Omega_c = 1$ olan, mertebesi 2 olan Butterworth filtresinin iki kutbu (çarpılar) ile. (b) Birim diskteki görüntüleri. (c) $\Omega = \tan\frac\omega2$ frekansı (düz çizgi) ve $0$'daki teğeti $\frac\omega2$ (kesikli).
:::

Payı $q$ olan tek bir çarpan için, $(1 + z^{-1})^2$ ile çarptıktan sonra şunu elde ederiz:
$$ \frac{q}{s^2 + ps + q} = \frac{q}{d} \cdot \frac{(1 + z^{-1})^2}{1 - \frac{2(1-q)}{d} z^{-1} + \frac{1 - p + q}{d} z^{-2}} , \qquad d = 1 + p + q . $$ {#eq:ztrf-bilinear-section}

::: algorithm alg:ztrf-bilinear (Alçak geçiren bir Butterworth özyinelemesi)
1. girdi: $N$ mertebesi ve $0 < \omega_c < \pi$ olan $\omega_c$ kesim frekansı.
2. $\Omega_c = \tan\frac{\omega_c}{2}$ olsun.
3. $k = 1, \dots, \lfloor N/2 \rfloor$ için: $p = 2\Omega_c \sin\frac{(2k-1)\pi}{2N}$ ve $q = \Omega_c^2$ ile @eq:ztrf-bilinear-section eşitliğini uygulayın.
4. $N$ tek sayıysa $\frac{\Omega_c}{1 + \Omega_c} \cdot (1 + z^{-1}) \big/ \big( 1 - \frac{1 - \Omega_c}{1 + \Omega_c} z^{-1} \big)$ çarpanını ekleyin.
5. çıktı: her biri mertebesi en çok 2 olan bir özyineleme olan çarpanlar.
:::

::: example ex:ztrf-butterworth (2 ve 4 mertebeleri)
$N = 2$ ve $\omega_c = \frac\pi2$ olsun. O zaman $\Omega_c = \tan\frac\pi4 = 1$, $p = 2\sin\frac\pi4 = \sqrt2$, $q = 1$ ve $d = 2 + \sqrt2$'dir. Filtre katsayıları $\frac{1}{2+\sqrt2} = 0.292893$, $0.585786$ ve $0.292893$'tür. Payda, $0.171573 = \frac{2 - \sqrt2}{2 + \sqrt2} = 3 - 2\sqrt2$ olmak üzere, $1 + 0 \cdot z^{-1} + 0.171573\, z^{-2}$'dir.

Şimdi kesim frekansı saniyede 8000 örnekte 1000 Hz olsun, dolayısıyla $\omega_c = \frac\pi4$ ve $\Omega_c = \tan\frac\pi8 = \sqrt2 - 1$'dir. 2000 Hz'lik bir ton, mertebesi 4 olan bir filtreden sonra ne kadar güçlüdür? Orada $\Omega = \tan\frac\pi4 = 1$ ve $\Omega/\Omega_c = \sqrt2 + 1$'dir. Kazancın karesi $\frac{1}{1 + (\sqrt2+1)^8} = \frac{1}{1155}$'tir; bu, $0$'daki kazanca göre $-30.6$ dB'dir.
:::

::: check chk:ztrf-bilinear
1. $\Omega_c = 1$ olan $G(s) = \frac{\Omega_c}{s + \Omega_c}$ devresini dönüştürün. Hangi özyinelemeyi elde edersiniz? $\omega = \pi$'deki kazancı nedir?
2. $\beta$; $z = 1$, $0$, $i$ noktalarını nereye götürür?
3. $\Omega_c = 1$ olan, mertebesi $N$ olan bir Butterworth filtresinin kazancının karesi $\Omega = 2$'de en çok $10^{-4}$ olmalıdır. $N$ ne kadar büyük olmalıdır?
:::
