---
title: "Kısa zamanlı Fourier dönüşümü"
source: content/C6-signal-processing/06-time-frequency/02-tfrq-stft.md
source_hash: "3f13594e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N8, ikisi de $L^2(\mathbb{R})$'de olan $f$ ve $g$ için, $f$'nin $g$ pencereli [[short-time-fourier-transform|kısa zamanlı Fourier dönüşümü]]nü tanımladı:
$$ V_g f(x, \xi) = \int_{\mathbb{R}} f(t) \, \overline{g(t - x)} \, e^{-2\pi i t \xi} \, dt = \langle g_{x, \xi}, f \rangle , \qquad g_{x, \xi}(t) = e^{2\pi i t \xi} g(t - x) . $$ {#eq:tfrq-stft}
$g_{x, \xi}$ atomu, $x$ zamanına ve $\xi$ frekansına taşınmış penceredir.

::: definition def:tfrq-spectrogram (Spektrogram)
$f, g \in L^2(\mathbb{R})$ ve $\lVert g \rVert = 1$ olsun. $\mathbb{R}^2$ üzerindeki $|V_g f|^2$ fonksiyonuna, $f$'nin $g$ pencereli **spektrogram**ı (spectrogram) denir.
:::

::: lean def:tfrq-spectrogram
:::

N8 bir Gauss penceresiyle çalıştı ve ters çevirmeyi yalnızca Schwartz fonksiyonları için ispatladı (@prop:uncp-stft-inversion). $L^2(\mathbb{R})$'deki her pencere iş görür ve ikinci bir pencereyle bile yeniden kurabiliriz.

::: theorem thm:tfrq-orthogonality (İki pencereyle enerji ve ters çevirme) {lean="none: Mathlib has the Plancherel theorem on L^2, but not the short-time Fourier transform as a map into L^2 of the plane with Fubini for the double integral, which the relations need"}
$f, u, g, h \in L^2(\mathbb{R})$ olsun.

1. $V_g f$ ve $V_h u$, $L^2(\mathbb{R}^2)$'dedir ve şu geçerlidir:
$$ \iint \overline{V_h u} \; V_g f \, dx \, d\xi = \langle u, f \rangle \, \langle g, h \rangle . $$ {#eq:tfrq-orthogonality}
2. $\lVert g \rVert = 1$ ise $f \mapsto V_g f$, $L^2(\mathbb{R})$'den $L^2(\mathbb{R}^2)$'nin içine bir izometridir.
3. $\langle g, h \rangle \ne 0$ ve $K_R = [-R, R]^2$ olsun. Şu integraller
$$ f_R = \frac{1}{\langle g, h \rangle} \iint_{K_R} V_g f(x, \xi) \, h_{x, \xi} \, dx \, d\xi $$ {#eq:tfrq-inversion}
$R \to \infty$ iken $L^2(\mathbb{R})$'de $f$'ye yakınsar.
:::

::: proof
Sabit tutulan $x$ için $\xi \mapsto V_g f(x, \xi)$, $k_x(t) = f(t) \overline{g(t - x)}$'in dönüşümüdür; $V_h u(x, \cdot)$ ise $l_x(t) = u(t) \overline{h(t - x)}$'in dönüşümüdür. Tonelli teoremi (@thm:fub-tonelli) gereğince $\iint |k_x(t)|^2 \, dt \, dx = \lVert f \rVert^2 \lVert g \rVert^2$'dir. Demek ki hemen her $x$ için $k_x \in L^1 \cap L^2$'dir ve aynısı $l_x$ için de geçerlidir. $\xi$'ye göre Plancherel teoremi (@thm:plch-plancherel) $\int |V_g f(x, \xi)|^2 \, d\xi = \int |k_x(t)|^2 \, dt$ verir, dolayısıyla $V_g f \in L^2(\mathbb{R}^2)$'dir. Teorem ayrıca şunu verir:
$$ \iint \overline{V_h u} \; V_g f \, d\xi \, dx = \int_{\mathbb{R}} \int_{\mathbb{R}} \overline{u(t)} f(t) \, h(t - x) \overline{g(t - x)} \, dt \, dx . $$
Son integralin içindeki fonksiyon düzlem üzerinde integrallenebilirdir. Fubini teoremi (@thm:fub-fubini) gereğince önce $x$ üzerinden integral alabiliriz. Sonuç $\langle g, h \rangle \int \overline{u} f \, dt$'dir. Bu, 1. maddedir. Madde 2, $u = f$, $h = g$ durumudur.

3\. maddede integral, iç çarpımlarıyla tanımlanan bir vektördür: $u \in L^2(\mathbb{R})$ için $\langle u, f_R \rangle = \frac{1}{\langle g, h \rangle} \iint_{K_R} V_g f \, \langle u, h_{x, \xi} \rangle \, dx \, d\xi$. Cauchy-Schwarz eşitsizliği ve 1. madde gereğince sağ taraf $\lVert u \rVert$'nun bir katıyla sınırlıdır, dolayısıyla @thm:hilb-riesz-frechet gereğince $f_R$ vardır. Şimdi $\langle u, h_{x, \xi} \rangle = \overline{V_h u(x, \xi)}$'dir, dolayısıyla @eq:tfrq-orthogonality gereğince şu geçerlidir:
$$ |\langle u, f - f_R \rangle| = \frac{1}{|\langle g, h \rangle|} \, \Big| \iint_{\mathbb{R}^2 \setminus K_R} \overline{V_h u} \, V_g f \Big| \le \frac{\lVert u \rVert \lVert h \rVert}{|\langle g, h \rangle|} \Big( \iint_{\mathbb{R}^2 \setminus K_R} |V_g f|^2 \Big)^{1/2} . $$
$u = f - f_R$ ile bu, $\lVert f - f_R \rVert$'yi bir sabit çarpı son kökle sınırlar; bu kök $0$'a yakınsar.
:::

Demek ki spektrogram, $\lVert f \rVert^2$ enerjisini zaman ve frekans düzlemine yayar.

## Bir pencerenin kutusu

::: proposition prop:tfrq-box (Bir değer ne görür) {lean="none: the time and frequency spread of one value needs the short-time Fourier transform of the Fourier transform and the spreads Delta of g and its transform, which Mathlib does not have"}
$f, g \in L^2(\mathbb{R})$ ve $\lVert g \rVert = 1$ olsun; $\Delta(g)$ ve $\Delta(\hat g)$ sonlu ve $\mu(g) = \mu(\hat g) = 0$ olsun.

1. $V_g f(x, \xi) = e^{-2\pi i x \xi} \, V_{\hat g} \hat f(\xi, -x)$'tir.
2. $g_{x, \xi}$ atomunun ortalaması $x$, yayılımı $\Delta(g)$'dir. Dönüşümünün ortalaması $\xi$, yayılımı $\Delta(\hat g)$'dir. Merkezi bu, yarı kenarları bunlar olan kutunun alanı $4 \Delta(g) \Delta(\hat g) \ge \frac1\pi$'dir ve eşitlik yalnızca $c \, e^{-\pi a t^2}$, $a > 0$ Gauss fonksiyonları için sağlanır.
3. $r > 0$ olsun. $|t - x| < r$ için $f(t) = 0$ ise $|V_g f(x, \xi)| \le \frac{\Delta(g)}{r} \lVert f \rVert$'dir. $|\eta - \xi| < r$ için $\hat f(\eta) = 0$ ise $|V_g f(x, \xi)| \le \frac{\Delta(\hat g)}{r} \lVert f \rVert$'dir.
:::

::: proof
Süreklilikle $L^2(\mathbb{R})$'ye genişletilen @prop:ftr-rules gereğince $g_{x, \xi}$'nin dönüşümü $\eta \mapsto e^{-2\pi i x (\eta - \xi)} \hat g(\eta - \xi)$'dir. Demek ki Plancherel teoremi şunu verir:
$$ V_g f(x, \xi) = \int_{\mathbb{R}} \hat f(\eta) \, \overline{\hat g(\eta - \xi)} \, e^{2\pi i x (\eta - \xi)} \, d\eta , $$
bu da 1. maddedir. $|g_{x, \xi}(t)| = |g(t - x)|$ ve $|\hat g_{x, \xi}(\eta)| = |\hat g(\eta - \xi)|$ olduğundan 2. maddedeki ortalamalar ve yayılımlar çıkar. Alanın sınırı @eq:uncp-heisenberg-spread eşitsizliğidir ve @prop:uncp-equality eşitlik durumunu verir. Madde 3 için Cauchy-Schwarz eşitsizliği şunu verir:
$$ |V_g f(x, \xi)|^2 \le \lVert f \rVert^2 \int_{|s| \ge r} |g(s)|^2 \, ds \le \lVert f \rVert^2 \int_{|s| \ge r} \frac{s^2}{r^2} |g(s)|^2 \, ds \le \lVert f \rVert^2 \, \frac{\Delta(g)^2}{r^2} . $$
İkinci sınır aynı yolla 1. maddeden çıkar.
:::

Demek ki spektrogram $(x, \xi)$'de $f$'yi, $(x, \xi)$ çevresindeki bir kutudan gösterir. Kutunun biçimini seçebiliriz, ama alanını $\frac1\pi$'den küçük yapamayız.

Gauss penceresini yayılımıyla vermek kullanışlıdır. $\sigma > 0$ için şunu alın:
$$ g_\sigma(t) = (2\pi\sigma^2)^{-1/4} \, e^{-t^2/(4\sigma^2)} , \qquad \Delta(g_\sigma) = \sigma , \qquad \Delta(\hat g_\sigma) = \frac{1}{4\pi\sigma} . $$ {#eq:tfrq-gauss}
Burada $|g_\sigma|^2$, ortalaması $0$ ve standart sapması $\sigma$ olan normal yoğunluktur; $|\hat g_\sigma|^2$ ise standart sapması $\frac{1}{4\pi\sigma}$ olan normal yoğunluktur.

::: example ex:tfrq-tones-clicks (İki ton ve iki tık)
$\nu_1 < \nu_2$ olmak üzere $f(t) = e^{2\pi i \nu_1 t} + e^{2\pi i \nu_2 t}$ olsun. $L^2(\mathbb{R})$'de değildir, ama @eq:tfrq-stft integrali yakınsar ve şu geçerlidir:
$$ |V_{g_\sigma} f(x, \xi)|^2 = \big| \hat g_\sigma(\xi - \nu_1) + e^{2\pi i x (\nu_2 - \nu_1)} \hat g_\sigma(\xi - \nu_2) \big|^2 . $$
$x$'in bir periyodu üzerinden ortalama $|\hat g_\sigma(\xi - \nu_1)|^2 + |\hat g_\sigma(\xi - \nu_2)|^2$'dir; bu, standart sapmaları $s = \frac{1}{4\pi\sigma}$ ve aralarındaki uzaklık $d = \nu_2 - \nu_1$ olan iki normal yoğunluğun toplamıdır. Tam ortada, toplamın ikinci türevinin işareti $\frac{d^2}{4 s^2} - 1$'in işaretidir. Demek ki $d > 2s$ olduğunda, yani şu koşulla, iki ton arasında bir çukur vardır:
$$ \sigma > \frac{1}{2\pi d} . $$ {#eq:tfrq-tones}
$t_1$ anındaki bir tık, pencerenin, üzerinde sabit kalacağı kadar kısa bir atımdır. Aralarındaki uzaklık $\tau$ olan eşit büyüklükte iki tık, frekanslar üzerinden ortalamadan sonra, standart sapmaları $\sigma$ olan iki normal yoğunluğun toplamını verir. $\sigma < \frac\tau2$ olduğunda aralarında bir çukur vardır.

$d = 20$ Hz için $\sigma > 7.96$ ms, $\tau = 10$ ms için $\sigma < 5$ ms gerekir. Hiçbir Gauss penceresi ikisini birden yapmaz. Genel olarak tek bir Gauss penceresi iki çifti de ancak $\tau d > \frac1\pi$ ise ayırabilir. Bu, bir kutunun alanı için Heisenberg sınırının başka bir biçimidir. @fig:tfrq-windows spektrogramı $\sigma = 24$ ms ve $\sigma = 2$ ms için gösterir.
:::

::: figure fig:tfrq-windows {fig=c6-tfrq-windows width=0.95}
$100$ ve $120$ Hz'deki iki ton ile $\pm 5$ ms'deki iki tıkın toplamı, iki pencereyle görülüyor. Solda: $\sigma = 24$ ms ile tonlar iki çizgidir, tıklar ise $100$ Hz periyoduyla sönüp geri gelen tek bir bulanıklıktır. Sağda: $\sigma = 2$ ms ile tıklar iki çizgidir ve iki ton, $50$ ms periyoduyla vuru yapan tek bir bantta kaynaşır. Her köşedeki kutu, pencerenin kutusudur.
:::

Sağda tonların bandı güçlenir ve söner. Kısa pencere, birbirine yakın iki tonu, gücü değişen tek bir ton olarak gösterir.

::: check chk:tfrq-stft
1. $\lVert f \rVert = 2$ ve $g$, normu $1$ olan bir pencere olsun. $\iint |V_g f|^2 \, dx \, d\xi$'yi bulun.
2. Normu $1$ olan hangi iki $g$, $h$ penceresi @eq:tfrq-inversion içinde birlikte kullanılamaz?
3. Bir Gauss penceresinin yayılımı $5$ ms'dir. Dönüşümünün hertz cinsinden yayılımı nedir?
:::
