---
title: "Kutuplar, sıfırlar ve biçimler"
source: content/C6-signal-processing/05-z-transform/05-ztrf-geometry.md
source_hash: "555209cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eski bir kayıtta 50 Hz'de, elektrik hattının frekansında, bir uğultu duyuluyor. Bu tek bir tonu gidermek ve geri kalanı korumak için sıfırları ve kutupları nereye koyarız?

## Bir kazancı cetvelle okumak

::: proposition prop:ztrf-distances (Uzaklıklardan kazanç) {lean="none: the gain and the phase from the distances to the zeros and poles need the factored transfer function on the unit circle, which has no short proof from Mathlib"}
$H = B/A$, en sade biçimde, kararlı bir özyineleme ve $b_K$, $0$ olmayan ilk filtre katsayısı olsun. $\zeta_1, \dots, \zeta_{M-K}$, $\mathbb{C} \setminus \{0\}$'daki sıfırlar ve $p_1, \dots, p_N$ oradaki kutuplar olsun; her biri mertebesi kadar yazılsın. O zaman şu geçerlidir:
$$ |\hat h(\omega)| = |b_K|\, \frac{\prod_i |e^{i\omega} - \zeta_i|}{\prod_j |e^{i\omega} - p_j|} . $$ {#eq:ztrf-distances}
:::

::: proof
$B$ ve $A$'yı $\frac1z$'nin polinomları olarak çarpanlarına ayırın: $H(z) = b_K z^{-K} \prod_i (1 - \zeta_i/z) \big/ \prod_j (1 - p_j/z)$. $|z| = 1$ için $|z^{-K}| = 1$ ve $|1 - \zeta/z| = |z - \zeta|$'dır.
:::

Birim çember boyunca $1$'den (frekans $0$) $-1$'e (frekans $\pi$) yürüyün. Bir kutbun yakınında kazanç yüksek, bir sıfırın yakınında alçaktır ve çemberin üzerindeki bir sıfır kendi frekansını giderir (@fig:ztrf-surface, @fig:ztrf-distances).

::: figure fig:ztrf-surface {fig=c6-ztrf-surface width=1}
(a) $H(z) = \frac{1 - 1/z^2}{1 - 1.8 \cos(\pi/4)/z + 0.81/z^2}$ için $20 \log_{10} |H(z)|$'nin, 1 değerine göre, 6 dB'lik adımlarla düzey eğrileri. Çarpılar: $0.9\, e^{\pm i\pi/4}$ kutupları. Çemberler: $\pm 1$ sıfırları. Birim çember kalındır ve 0 dB çizgisi siyahtır. (b) Birim çember boyunca yükseklik, 1'e göre desibel cinsinden, kazançtır.
:::

Bir **sayısal rezonatör** (digital resonator), çembere yakın tek bir kutup çifti olan şu özyinelemedir:
$$ y[n] = b_0\, x[n] + 2r \cos \omega_0\; y[n-1] - r^2\, y[n-2] , \qquad 0 < r < 1 , \; 0 < \omega_0 < \pi . $$ {#eq:ztrf-resonator}
Kutupları $re^{\pm i\omega_0}$, darbe yanıtı da $b_0\, r^n\, \frac{\sin (n+1)\omega_0}{\sin \omega_0}$, yani sönen bir tondur. $r = 0.95$, $\omega_0 = \frac{\pi}{4}$ ve $b_0 = 1$ alın. $\omega_0$'da uzaklıklar $1 - r = 0.05$ ve $|1 - re^{-2i\omega_0}| = \sqrt{1 + r^2} = 1.3793$'tür. Kazanç $\frac{1}{0.05 \cdot 1.3793} = 14.50$'dir. Keskin bir tepe, $1$'e yakın bir $r$ gerektirir ve o zaman ton yavaş söner.

::: figure fig:ztrf-distances {fig=c6-ztrf-distances width=0.95}
Uzaklıklar olarak $H(z) = \frac{1 - 1/z^2}{1 - 1.8 \cos(\pi/4)/z + 0.81/z^2}$'nin kazancı. (a) $\omega = 1$'de $e^{i\omega}$ noktası, iki sıfıra (kesikli) ve iki kutba (düz çizgi) uzaklıklarıyla. (b) Kesikli uzunlukların çarpımının düz çizgili uzunlukların çarpımına oranı, $\omega = 1$'deki kazançtır (nokta).
:::

## 50 Hz'de bir çentik

$\omega_0$ frekansını gidermek için $e^{\pm i\omega_0}$ sıfırları gerekir. Öteki frekansları korumak için her sıfırın yakınına bir kutup koyun. Çiftten uzakta iki uzaklık neredeyse eşittir ve sadeleşir.

::: definition def:ztrf-notch (Çentik filtre)
$0 < \omega_0 < \pi$ ve $0 < r < 1$ olsun. $\omega_0$'da, yarıçapı $r$ olan **çentik filtre** (notch filter), aktarım fonksiyonu şu olan özyinelemedir:
$$ H(z) = \frac{1 - 2\cos\omega_0\, z^{-1} + z^{-2}}{1 - 2r\cos\omega_0\, z^{-1} + r^2 z^{-2}} . $$ {#eq:ztrf-notch}
:::

::: lean def:ztrf-notch
:::

İlk katsayısı $1$'dir, dolayısıyla $\omega_0$'dan uzaktaki kazanç yalnızca $1$'e yakındır.

::: example ex:ztrf-notch (50 Hz'deki çentik)
Saniyede 8000 örnekte uğultu için $\omega_0 = 2\pi \cdot \frac{50}{8000} = 0.03927$'dir. $r = 0.99$ alın. 60 Hz'deki kazanç ne kadar güçlüdür? $e^{i\omega}$ noktası sıfırdan yaklaşık $d = 2\pi \cdot \frac{10}{8000} = 0.00785$ uzaktadır. Kutup çemberin $0.01$ içindedir, dolayısıyla uzaklığı yaklaşık $\sqrt{d^2 + 0.01^2} = 0.01272$'dir. Öteki sıfır ile öteki kutup neredeyse sadeleşir. Demek ki kazanç yaklaşık $\frac{0.00785}{0.01272} = 0.618$'dir ve program $0.6178$ verir.

$r = 0.9$ ile 60 Hz'deki kazanç yalnızca $0.0523$, 200 Hz'deki kazanç $0.7291$'dir. Bu, sesin alçak tonlarını da zayıflatır. Dar çentiğin bedeli zamandır. Uğultu başladıktan sonra çıktı, $r^n$ gibi sönen bir parça içerir (@fig:ztrf-notch). $r^n$'nin $\%1$'e inmesi $r = 0.99$ ile 459 örnek (57 ms), $r = 0.9$ ile 44 örnek sürer.
:::

::: figure fig:ztrf-notch {fig=c6-ztrf-notch width=1}
Saniyede 8000 örnek için 50 Hz'deki çentik. (a) $r = 0.99$ (düz çizgi) ve $r = 0.9$ (kesikli) için kazanç. Nokta, 60 Hz'deki $0.6178$ kazancını işaretler. (b) Aynı iki filtre için, 0 zamanında başlayan 50 Hz'lik bir uğultunun çıktısı.
:::

## Yalnızca fazı değiştiren filtreler

::: definition def:ztrf-all-pass (Tüm geçiren filtre)
Bir **tüm geçiren filtre** (all-pass filter), bütün $\omega$'lar için $|\hat h(\omega)| = 1$ olan kararlı bir filtredir.
:::

::: lean def:ztrf-all-pass
:::

$z^{-1}$ gecikmesi bunlardan biridir. Başkaları bir $p$ kutbunu, $p$'nin birim çemberdeki ayna görüntüsü olan $1/\bar p$'deki bir sıfırla eşler.

::: proposition prop:ztrf-all-pass (Tüm geçiren filtreler) {lean="none: this library has only part (b), not that the filter is all-pass"}
(a) $|p| < 1$ olsun.
$$ H_p(z) = \frac{z^{-1} - \bar p}{1 - p\, z^{-1}} $$ {#eq:ztrf-all-pass}
olan özyineleme nedensel bir tüm geçiren filtredir. Kutbu $p$'dir ve $p \ne 0$ için sıfırı $1/\bar p$'dir. Böyle çarpanların ve modülü $1$ olan sabitlerin çarpımları da tüm geçiren filtrelerdir.

(b) $|z| > 1$ için $|H_p(z)| < 1$, $z \ne 0, p$ olmak üzere $|z| < 1$ için $|H_p(z)| > 1$'dir.

(c) $H_p$'nin grup gecikmesi $\tau(\omega) = \dfrac{1 - |p|^2}{|e^{i\omega} - p|^2} > 0$'dır.
:::

İspat @exr:ztrf-all-pass alıştırmasıdır. Çember üzerinde $\bar z = z^{-1}$'dir, dolayısıyla $|z^{-1} - \bar p| = |\bar z - \bar p| = |z - p| = |1 - p z^{-1}|$'dir. @eq:ltis-inversion gereğince bir tüm geçiren filtre $\ell^2$'deki her sinyalin enerjisini korur. $p = 0.5$ için gecikme $0$ frekansında $3$ örnek, $\pi$'de $\frac13$ örnektir, dolayısıyla yavaş dalgalar hızlılardan daha geç gelir.

Bir tüm geçiren çarpan bir sıfırı da aynalar. $H$'nin $0 < |\zeta| < 1$ olan $\zeta$ sıfırı varsa, $H \cdot H_\zeta$'nın onun yerinde $1/\bar\zeta$ sıfırı ve aynı kazancı vardır.

::: check chk:ztrf-geometry
1. $\frac14(1 + z^{-1} + z^{-2} + z^{-3})$ ortalamasının sıfırları nerededir? Hangi frekansları giderir?
2. Mertebesi 2 olan hangi gerçek özyinelemenin $0$ ve $\pi$ frekanslarındaki kazancı $0$ ve kutupları $\pm 0.9i$'dir? Kazancı nerede en büyüktür?
3. Kararlı bir filtrenin $3$ sıfırı vardır. $H$'yi, sıfır çemberin içine taşınacak biçimde bir tüm geçiren çarpanla çarpın. Bu hangi çarpandır?
:::
