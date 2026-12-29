---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/exercises.md
source_hash: "ffa96f33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:asxp-square-root {level=1}
$x \to \infty$ iken $\sqrt{x^2 + x}$'in açılımının ilk üç terimini bulun. Bunlardan $\sqrt{110}$'u hesaplayın ve hatayı sonraki terimle karşılaştırın.
:::

::: exercise exr:asxp-exponential {level=1}
1. $x \to \infty$ iken $e^{-x} \sim 0 + \frac0x + \frac{0}{x^2} + \cdots$ olduğunu gösterin.
2. $x \to \infty$ iken açılımı $1 + \frac1x + \frac{1}{x^2} + \cdots$ olan üç farklı fonksiyon bulun.
:::

::: exercise exr:asxp-exponential-integral {level=1}
$x > 0$ için $E(x) = \int_x^\infty \frac{e^{-t}}{t} \, dt$ olsun.

1. $x \to \infty$ iken bir açılımın ilk $N$ terimini, kalanı bir integral olacak biçimde bulmak için $N$ kez kısmi integrasyon yapın.
2. Kalanın büyüklüğünün atlanan ilk teriminkinden küçük olduğunu gösterin.
3. Dört ve beş terimli toplamlara göre $E(10)$ hangi iki sayının arasındadır?
:::

::: exercise exr:asxp-tan-x {level=1}
$k \ge 1$ için $x_k$, $\tan x = x$'in $(k\pi, k\pi + \frac\pi2)$ içindeki çözümü olsun ve $q = (k + \frac12) \pi$ olsun. Şunu gösterin:
$$ x_k = q - \frac1q - \frac{2}{3q^3} + O(q^{-5}) \qquad (k \to \infty) , $$
Ardından $x_1$'i bu yolla hesaplayın.
:::

::: exercise exr:asxp-erfc {level=2}
$\operatorname{erfc} x = \frac{2}{\sqrt\pi} \int_x^\infty e^{-v^2} \, dv$, @def:gmfn-erf içindeki fonksiyon olsun.

1. $x > 0$ için $\operatorname{erfc} x = \frac{e^{-x^2}}{x \sqrt\pi} \int_0^\infty \frac{e^{-u}}{\sqrt{1 + u/x^2}} \, du$ olduğunu gösterin.
2. Bundan $x \to \infty$ iken $\operatorname{erfc} x \sim \frac{e^{-x^2}}{x \sqrt\pi} \sum_{n \ge 0} (-1)^n (\frac12)_n \, x^{-2n}$ olduğunu çıkarın. $N$ terimden sonraki hatanın işaretinin atlanan ilk teriminkiyle aynı olduğunu ve hatanın büyüklüğünün bu teriminkinden küçük olduğunu gösterin.
3. $x = 3$'te en iyi terim sayısı kaçtır?
:::

::: exercise exr:asxp-derivative {level=2}
1. $x \to \infty$ iken $f \sim 0 + \frac0x + \frac{0}{x^2} + \cdots$ olan, ama türevi her $(r, \infty)$ aralığında sınırsız olan, $(0, \infty)$ üzerinde pürüzsüz bir $f$ fonksiyonu bulun.
2. $f$'nin $x \ge x_0$ için sürekli bir türevi olsun. $x \to \infty$ iken $f \sim \sum_{n \ge 0} a_n x^{-n}$ ve $f' \sim \sum_{n \ge 0} b_n x^{-n}$ olsun. $b_0 = b_1 = 0$ ve $n \ge 1$ için $b_{n+1} = -n a_n$ olduğunu gösterin.
:::

::: exercise exr:asxp-log-laplace {level=2}
1. $x \to \infty$ iken $F(x) = \int_0^\infty e^{-xt} \ln(1 + t) \, dt$'nin açılımını bulun.
2. $F(x) = \frac{1}{x^2} \, S \big( \frac1x \big)$ olduğunu gösterin. $N$ terimden sonraki hata için bundan ne çıkar?
3. $F(10)$'u en iyi terim sayısıyla hesaplayın.
:::

::: exercise exr:asxp-arctan-laplace {level=2}
$x > 0$ için $G(x) = \int_0^\infty \frac{e^{-xt}}{1 + t^2} \, dt$ olsun.

1. $x \to \infty$ iken $G(x) \sim \sum_{n \ge 0} \frac{(-1)^n (2n)!}{x^{2n+1}}$ olduğunu ve $N$ terimden sonraki hatanın en çok $\frac{(2N)!}{x^{2N+1}}$ olduğunu gösterin.
2. $x = 10$'da en iyi sınırı hangi $N$ verir? $G(10)$'u onunla hesaplayın.
3. $G'' + G = \frac1x$ olduğunu gösterin ve açılımı bu denklemden yeniden bulun.
:::

::: exercise exr:asxp-borel {level=2}
$(a_n)$ gerçek sayılardan oluşan bir dizi olsun. Bütün $n \ge 0$ için $f^{(n)}(0) = a_n$ olan pürüzsüz bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu kurmak için @thm:asxp-borel-ritt teoremini kullanın. (@exr:tay-borel karmaşık sayılar kullanmayan bir ispat içerir.)
:::

::: exercise exr:asxp-liouville {level=2}
$x > 0$ için $w'' = xw$ olsun. $\xi = \frac23 x^{3/2}$ ve $w(x) = x^{-1/4} \, W(\xi)$ koyun.

1. $\frac{d^2 W}{d\xi^2} = \big( 1 - \frac{5}{36 \xi^2} \big) W$ olduğunu gösterin.
2. Azalan bir $w$ çözümünün açılımını $\xi^{-2}$'li terime kadar bulun.
3. $w'' = xw$'nin gerçek çözümleri $x \to -\infty$ iken nasıl davranır?
:::

::: exercise exr:asxp-x-to-x {level=2}
$y > 1$ için $x(y) > 1$, $x^x = y$'nin çözümü olsun. $L = \ln y$, $\ell = \ln L$ ve $m = \ln \ell$ olsun.

1. Lambert $W$ fonksiyonuyla $x(y) = \frac{L}{W(L)}$ olduğunu gösterin.
2. $y \to \infty$ iken $x(y) = \frac L\ell \big( 1 + \frac m\ell + O \big( \frac{m^2}{\ell^2} \big) \big)$ olduğunu gösterin.
3. İki terimi, çözümü bildiğiniz $y = 10^{10}$ ile test edin.
:::

::: exercise exr:asxp-gamma-quotient {level=2}
$a, b$ gerçek olsun ve $s = b - a$ pozitif bir tam sayı olmasın. $c_n$, $e^{at} \big( \frac{e^t - 1}{t} \big)^{s-1} = \sum_{n \ge 0} c_n t^n$ açılımının 0 yakınındaki katsayıları olsun.

1. $H$, $\operatorname{Im} t = -1$ doğrusu üzerinde $-\infty - i$'den gelen, 0'ın çevresinden sağ taraftan dolanan ve $\operatorname{Im} t = 1$ doğrusu üzerinde $-\infty + i$'ye giden bir yol olsun. $x > -a$ için şunu gösterin:
$$ \frac{1}{\Gamma(1 - s)} \cdot \frac{\Gamma(x + a)}{\Gamma(x + b)} = \frac{1}{2\pi i} \int_H e^{(x + a) t} (e^t - 1)^{s-1} \, dt . $$
2. @thm:asxp-loop içindeki gibi, $x \to +\infty$ iken şunu çıkarın:
$$ \frac{\Gamma(x + a)}{\Gamma(x + b)} \sim x^{-s} \sum_{n=0}^{\infty} (-1)^n (s)_n \, c_n \, x^{-n} . $$
3. $c_1$'i hesaplayın ve $x = 10$'da $a = \frac13$, $b = -\frac13$ için iki terimi test edin.
:::

::: exercise exr:asxp-series-ends {level=3}
$a$ gerçek bir sayı olsun ve $x > 0$ için $w'' = \big( 1 + \frac{a}{x^2} \big) w$ olsun.

1. @thm:asxp-irregular içindeki seriler hangi $a$ için sona erer?
2. Bu türden en küçük üç $a \ge 0$ sayısı için $w_-$ çözümlerini yazın.
3. Öteki bütün durumlarda serilerin her $x$ için ıraksadığını gösterin.
:::

::: exercise exr:asxp-half {level=3}
@prop:asxp-euler-error gereğince $S(x)$'in en iyi kısmi toplamının hatası, atlanan ilk terimin yaklaşık $\frac12$ katı ile 1 katı arasındadır. Bu katın yaklaşık yarım olduğunu gösterin. $x = \frac1N$ için
$$ S \Big( \frac1N \Big) - s_N \Big( \frac1N \Big) = \frac12 \, (-1)^N \frac{N!}{N^N} \, (1 + \eta_N) \qquad \text{burada} \qquad |\eta_N| \le \frac{\sqrt{N + 2}}{N} . $$
En iyi kısmi toplamı iyileştirmek için bunu nasıl kullanabilirsiniz? $x = 0.1$'de deneyin.
:::

::: exercise exr:asxp-log-factor {level=3}
$f$, $(0, \infty)$ üzerinde yerel integrallenebilir olsun ve en az bir $c \ge 0$ için $\int_0^\infty |f(t)| e^{-ct} \, dt < \infty$ olsun. $0 < \lambda_0 < \lambda_1 < \cdots$ ve $\lambda_n \to \infty$ olsun ve her $N \ge 0$ için şu geçerli olsun:
$$ f(t) = \sum_{n=0}^{N-1} a_n t^{\lambda_n - 1} \ln t + O \big( t^{\lambda_N - 1} |\ln t| \big) \qquad (t \to 0+) . $$

1. $\lambda > 0$ ve $\operatorname{Re} z > 0$ için $\int_0^\infty e^{-zt} t^{\lambda - 1} \ln t \, dt = z^{-\lambda} \big( \Gamma'(\lambda) - \Gamma(\lambda) \operatorname{Log} z \big)$ olduğunu gösterin.
2. $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için $\int_0^\infty e^{-zt} f(t) \, dt$'nin açılımını, $N$ terimden sonraki hatasıyla bulun.
3. $f(t) = \frac{\ln t}{1 + t}$ için iki terim bulun ve onları $z = 10$'da test edin.
:::

::: exercise exr:asxp-watson-unique {level=4 source=watson1912}
$\delta \in (0, \frac\pi2)$ ve $r > 0$ olsun ve $f$, $0 < |z| < r$, $|\arg z| < \frac\pi2 + \delta$ için holomorf olsun. Şu koşulu sağlayan $C, A > 0$ sabitlerinin bulunduğunu varsayalım:
$$ |f(z)| \le C A^N N! \, |z|^N \qquad \text{şu değerlerin her biri için: } N \ge 0 \text{ ve bu türden bütün } z . $$

1. $f = 0$ olduğunu gösterin. Demek ki bu sektörde bir fonksiyon, $N$ terimden sonraki hata bütün $N$'ler için en çok $C A^N N! \, |z|^N$ ise, $\sum a_n z^n$ açılımı tarafından belirlenir.
2. İfadenin $|\arg z| < \frac\pi2 - \delta$ sektörü için yanlış olduğunu $e^{-1/z}$ ile gösterin.

Watson bunu 1911'de ispatladı [@watson1912]. Daha küçük bir bölge, 0'da sanal eksene teğet olan bir disk, yeterlidir [@sokal1980].
:::

::: exercise exr:asxp-table {level=2 compute=true}
1. $s_N(x)$ kısmi toplamları için bir program yazın ve onları $x = 0.05$, $x = 0.1$, $x = 0.2$ ve $N \le 25$ için hesaplayın.
2. $S(x)$'i, seriyi kullanmayan bir yolla, on iki ondalık basamakla hesaplayın.
3. Her $x$ için en iyi $N$'yi ve hatayı bulun. Hangi $N \le 25$ değerleri $S(x)$'in %1'inden büyük bir hata verir?
:::

::: exercise exr:asxp-lean {level=2 lean=true}
@prop:asxp-unique önermesini, $x \to \infty$ iken $\frac1x$'in kuvvetleri için Lean'de ispatlayın. $f \colon \mathbb{R} \to \mathbb{R}$ olsun ve $(a_n)$ ile $(b_n)$ gerçek diziler olsun. Her $N$ için $f(x) - \sum_{n<N} a_n x^{-n}$ ve $f(x) - \sum_{n<N} b_n x^{-n}$'nin ikisi de $x \to \infty$ iken $O(x^{-N})$ ise, bütün $n$'ler için $a_n = b_n$'dir. $O$ sembolü Mathlib'de, `Filter.atTop` filtresiyle, `Asymptotics.IsBigO`'dur.
:::

## Konuşalım

- Bir arkadaşınız ıraksak bir serinin anlamı olmadığını söylüyor. Önünüzde, bir sayfada, @sec:asxp-opening kısmındaki tablo var. Ne gösterirsiniz ve hangi soruyu sorarsınız?
- @thm:asxp-borel-ritt, her katsayı dizisinin bir fonksiyona ait olduğunu söyler. Bu, $f \sim \sum a_n x^n$ ifadesini beklediğinizden daha güçlü mü, daha zayıf mı yapar?
- Fizikte bir hesap çoğu zaman bir serinin ilk birkaç katsayısını verir ve serinin yakınsayıp yakınsamadığını kimse bilmez. Bu terimlerin toplamına güvenmeden önce ne bilmek istersiniz?
