---
title: "Zaman ve frekans"
source: content/N8-fourier-analysis/11-uncertainty/07-uncp-gabor.md
source_hash: "61071583"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ezginin dönüşümü bütün notalarını içerir, ama her birinin ne zaman çalındığını göstermez. Bunu görmek için sinyale, zaman ekseni boyunca kayan bir pencereden bakarız.

::: definition def:uncp-stft (Kısa zamanlı Fourier dönüşümü)
$f, g \in L^2(\mathbb{R})$ olsun. $\mathbb{R}^2$ üzerindeki şu fonksiyona, $f$'nin $g$ pencereli **kısa zamanlı Fourier dönüşümü** (short-time Fourier transform) denir:
$$ V_g f(x, \xi) = \int_{\mathbb{R}} f(t) \, \overline{g(t - x)} \, e^{-2\pi i t \xi} \, dt . $$ {#eq:uncp-stft}
:::

::: lean def:uncp-stft
:::

İntegrali alınan fonksiyon $L^2(\mathbb{R})$'deki iki fonksiyonun bir çarpımıdır, dolayısıyla integral yakınsar. $g_{x, \xi}(t) = e^{2\pi i \xi t} g(t - x)$ ile $V_g f(x, \xi) = \langle g_{x, \xi}, f \rangle$ olur. $g_{x, \xi}$ fonksiyonuna *zaman-frekans atomu* denir. $g$'nin ortalamaları $\mu(g) = \mu(\hat g) = 0$ ise $g_{x, \xi}$'nin ortalaması $x$, dönüşümünün ortalaması $\xi$'dir ve yayılımları $g$'ninkilerdir. $|V_g f|^2$ fonksiyonuna $f$'nin *spektrogramı* denir. Bu kısımda, aksini söylemedikçe, $g(t) = 2^{1/4} e^{-\pi t^2}$'dir. Normu $1$'dir ve @prop:uncp-equality gereğince yayılımlarının çarpımı en iyi değerdedir.

::: proposition prop:uncp-stft-inversion (Enerji ve ters çevirme) {lean="none: Mathlib has no short-time Fourier transform and no inversion for it"}
1. $f, g \in L^2(\mathbb{R})$ olsun. O zaman $\iint |V_g f(x, \xi)|^2 \, d\xi \, dx = \lVert f \rVert^2 \lVert g \rVert^2$'dir.
2. $f, g \in \mathcal{S}(\mathbb{R})$ ve $\lVert g \rVert = 1$ olsun. O zaman her $t \in \mathbb{R}$ için şu geçerlidir:
$$ f(t) = \int_{\mathbb{R}} \Big( \int_{\mathbb{R}} V_g f(x, \xi) \, g(t - x) \, e^{2\pi i t \xi} \, d\xi \Big) \, dx . $$ {#eq:uncp-stft-inversion}
:::

::: proof
Sabit bir $x$ için $\xi \mapsto V_g f(x, \xi)$, $k_x(t) = f(t) \overline{g(t - x)}$'in dönüşümüdür. Tonelli teoremi (@thm:fub-tonelli) gereğince $\iint |f(t)|^2 |g(t - x)|^2 \, dx \, dt = \lVert f \rVert^2 \lVert g \rVert^2$'dir. Demek ki hemen her $x$ için $k_x \in L^1 \cap L^2$'dir ve $t$'ye göre Plancherel teoremi 1. maddeyi verir. 2\. maddede $k_x \in \mathcal{S}(\mathbb{R})$'dir. @thm:ftr-inversion gereğince içteki integral $g(t - x) \, k_x(t) = f(t) \, |g(t - x)|^2$'dir ve bunun $x$ üzerinden integrali $f(t)$'dir.
:::

::: example ex:uncp-chirp (Bir cıvıltının spektrogramı)
$c > 0$ ve $f(t) = e^{i\pi c t^2}$ cıvıltı (chirp) fonksiyonu olsun. $\pi c t^2$ fazının türevi $2\pi c t$'dir, dolayısıyla $t$ anında fonksiyon $ct$ frekansıyla salınır. $L^2(\mathbb{R})$'de değildir, ama @eq:uncp-stft integrali Gauss penceresi için yakınsar. $s = t - x$ ile şu geçerlidir:
$$ |V_g f(x, \xi)| = 2^{1/4} \Big| \int_{\mathbb{R}} e^{-\pi (1 - ic) s^2} e^{-2\pi i s (\xi - cx)} \, ds \Big| . $$
$\operatorname{Re} z > 0$ için $e^{-\pi z s^2}$'nin dönüşümü $z^{-1/2} e^{-\pi \xi^2 / z}$'dir (@exr:tdis-chirp). $z = 1 - ic$ için $|z| = \sqrt{1 + c^2}$ ve $\operatorname{Re} \frac1z = \frac{1}{1 + c^2}$'dir, dolayısıyla şunu elde ederiz:
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2}{1 + c^2}} \; \exp\!\Big( {-\frac{2\pi (\xi - cx)^2}{1 + c^2}} \Big) . $$ {#eq:uncp-chirp}
Spektrogram en büyük değerini, $x$ anındaki frekans olan $\xi = cx$ doğrusu üzerinde alır (@fig:uncp-spectrogram).
:::

::: figure fig:uncp-spectrogram {fig=n8-uncp-spectrogram width=0.95}
Solda: $c = 2$ olan cıvıltının $\cos 2\pi t^2$ gerçek kısmı. Sağda: $\xi = 2x$ doğrusuyla birlikte spektrogramı. Bantlar, $|V_g f|^2$'nin nerede en büyük değer olan $0.6325$'in en az $\frac34$, $\frac12$, $\frac14$ ve $\frac1{16}$ katı olduğunu gösterir.
:::

::: algorithm alg:uncp-stft (Gauss pencereli spektrogram)
1. girdi: $\mathbb{R}$ üzerinde $f$, bir $(x, \xi)$ noktası, pencerenin bir $T$ yarı uzunluğu ve bir $N$ sayısı
2. $j = 0, \dots, N$ için $h = \frac{2T}{N}$ ve $s_j = -T + jh$ alın; $V = 0$ alın
3. her $j$ için $h \, f(x + s_j) \, 2^{1/4} e^{-\pi s_j^2} e^{-2\pi i (x + s_j) \xi}$'yi $V$'ye ekleyin
4. $|V|^2$ döndürün
:::

```go file=examples/N8/uncertainty/uncertainty.go region=stft
h := 2 * t / float64(n)
var v complex128
for j := 0; j <= n; j++ {
    s := -t + float64(j)*h
    g := math.Pow(2, 0.25) * math.Exp(-math.Pi*s*s)
    v += complex(h*g, 0) * f(x+s) * cmplx.Exp(complex(0, -2*math.Pi*(x+s)*xi))
}
return real(v)*real(v) + imag(v)*imag(v)
```

$c = 2$ olan cıvıltı, $T = 6$ ve $N = 1200$ için program, @eq:uncp-chirp içindeki gibi, $(1, 2)$'de $0.6325$ ve $(1, 3)$'te $0.1800$ döndürür.

Daha uzun bir pencere daha keskin bir frekans ve daha az keskin bir zaman verir. @thm:uncp-heisenberg gereğince, yarı kenarları $\Delta(g)$ ve $\Delta(\hat g)$ olan bir atom kutusunun alanı en az $\frac1\pi$'dir. Demek ki hiçbir pencere zamanı ve frekansı birlikte keskin biçimde ayırt edemez.

## Gabor'un kafesi

Gabor 1946'da bir sinyali, $m, n \in \mathbb{Z}$ ve bir $g$ Gauss fonksiyonuyla, bir kafes üzerindeki $g_{m, n}(t) = e^{2\pi i n t} g(t - m)$ atomlarının bir toplamı olarak yazmayı önerdi [@gabor1946]. Alanı $1$ olan her hücre için bir atom vardır (@fig:uncp-gabor). Bu biçimde bir ortonormal taban olup olmadığını sormak doğaldır. $g = \mathbf{1}_{[0, 1)}$ kutusu için atomlar böyle bir taban oluşturur: bunlar $[m, m + 1)$ aralıklarının Fourier tabanlarıdır. Ama $\Delta(\hat g) = \infty$'dur.

::: figure fig:uncp-gabor {fig=n8-uncp-gabor width=0.95}
Solda: Gauss penceresi için $g_{0,0}$ ve $g_{2,3}$ atomlarının gerçek kısımları. Sağda: Gabor'un kafesi. Her kutunun merkezi $(m, n)$'de, yarı kenarları $\Delta(g) = \Delta(\hat g) = 0.2821$'dir ve soldaki iki atom doludur.
:::

Balian ve Low'un teoremi bunun bir rastlantı olmadığını söyler. $m, n \in \mathbb{Z}$ olmak üzere $e^{2\pi i n t} g(t - m)$ fonksiyonları $L^2(\mathbb{R})$'nin bir ortonormal tabanını oluşturuyorsa $\lVert tg \rVert \, \lVert \xi \hat g \rVert = \infty$'dur. Demek ki pencerenin zamanda ya da frekansta sonsuz bir yayılımı vardır. Teoremi ispatsız ifade ederiz. Balian [@balian1981] ve Low [@low1985] onu birbirinden bağımsız olarak buldu. İspatlarında, daha sonra kapatılan bir boşluk vardı ve [@benedetto1994] bir ispat verir. Özel olarak bu kafes üzerindeki Gauss atomları bir ortonormal taban değildir.

::: check chk:uncp-gabor
1. $f(t) = e^{2\pi i \nu t}$ olsun. Gauss penceresi için $|V_g f(x, \xi)|^2$'yi bulun.
2. $u(t) = f(t - 5)$ olsun. $|V_g u|$ ile $|V_g f|$ arasında nasıl bir ilişki vardır?
3. $g = \mathbf{1}_{[0, 1)}$ kutusuyla $e^{2\pi i nt/2} g(t - m)$ fonksiyonları için Balian-Low teoreminin hangi varsayımı bozulur?
:::
