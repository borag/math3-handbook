---
title: "Örnekleme teoremi"
source: content/N8-fourier-analysis/07-poisson-summation/06-psum-sampling.md
source_hash: "83cba95f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mikrofon zamanın bir fonksiyonunu üretir, bir bilgisayar ise bir sayı listesi saklar. Liste fonksiyonu ne zaman belirler? İnsan yaklaşık $20\,000$ hertzin üstündeki frekansları duymaz. Bu yeterlidir: frekansları sınırlı olan bir fonksiyon, birbirine yeterince yakın noktalardaki değerleriyle belirlenir.

## Bant sınırlı fonksiyonlar

Bu kısımda $f \in L^2(\mathbb{R})$ ve $\hat f$ onun $\mathcal{F} f$ dönüşümüdür (@def:plch-transform-l2). @thm:plch-plancherel gereğince $\lVert \hat f \rVert_2 = \lVert f \rVert_2$'dir ve $f \in L^1 \cap L^2$ olduğunda $\hat f$ integralle çakışır.

::: definition def:psum-band-limited (Bant sınırlı fonksiyon)
$W > 0$ olsun. $|\xi| > \frac W2$ olan hemen her $\xi$ için $\hat f(\xi) = 0$ ise $f \in L^2(\mathbb{R})$ fonksiyonuna $[-\frac W2, \frac W2]$ aralığına **bant sınırlı** (band-limited) denir. Bu özelliği taşıyan en küçük $W \ge 0$ sayısına $f$'nin **Nyquist hızı** (Nyquist rate) denir.
:::

::: lean def:psum-band-limited
:::

Nyquist hızı, $f$'deki en yüksek frekansın iki katıdır ve birim zamandaki örnekleri sayar. Aynı sözü $\cos 2\pi\nu x$ ve $\sin 2\pi\nu x$ dalgalarının sonlu bir toplamı için de kullanırız. Böyle bir toplam $L^2(\mathbb{R})$'de değildir, ama frekansları okunabilir ve Nyquist hızı bunların en büyüğünün iki katıdır.

Bant sınırlı bir fonksiyon, sıfır ölçülü bir kümedeki değişiklik farkıyla, pürüzsüzdür. Cauchy-Schwarz eşitsizliği gereğince $\int |\hat f| \le \sqrt W \, \lVert \hat f \rVert_2$'dir, dolayısıyla $\hat f$ integrallenebilirdir. O zaman @thm:plch-plancherel gereğince ters dönüşümü integral verir ve hemen her $x$ için
$$ f(x) = \int_{-W/2}^{W/2} \hat f(\xi) \, e^{2\pi i x\xi} \, d\xi $$ {#eq:psum-band-inverse}
olur. Sağ taraf $x$'e göre süreklidir ve $f$'yi her zaman bu sürekli fonksiyon olarak alırız. O zaman tek tek noktalardaki değerlerinin bir anlamı vardır ve şu geçerlidir:
$$ |f(x)| \le \sqrt W \, \lVert f \rVert_2 \qquad (x \in \mathbb{R}) . $$ {#eq:psum-band-sup}
$0$'dan başka hiçbir bant sınırlı fonksiyon, sınırlı bir aralığın dışındaki her noktada $0$ olamaz. @eq:psum-band-inverse integrali $x \in \mathbb{C}$'nin bir tam fonksiyonunu tanımlar ve bu fonksiyon bir aralığın tamamında sıfır olamaz (@thm:cif-identity).

## Teorem

Şöyle yazın:
$$ \operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}, \qquad \operatorname{sinc}(0) = 1 . $$
Bu fonksiyon $0$'da $1$, öbür her tam sayıda $0$'dır. @ex:ftr-four ve @thm:plch-plancherel gereğince $\operatorname{sinc}$'in $L^2(\mathbb{R})$'deki dönüşümü $\mathbf{1}_{[-1/2, 1/2]}$'dir.

::: theorem thm:psum-sampling (Örnekleme teoremi) {lean="none: Mathlib has no band-limited functions and no sampling theorem"}
$f \in L^2(\mathbb{R})$, $[-\frac W2, \frac W2]$'ye bant sınırlı ve sürekli olsun. O zaman şu geçerlidir:
$$ f(x) = \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) \operatorname{sinc}(Wx - n) \qquad (x \in \mathbb{R}) . $$ {#eq:psum-sampling}
Seri her $x$'te mutlak yakınsar ve $|n| \le N$ üzerinden kısmi toplamları $f$'ye $\mathbb{R}$ üzerinde düzgün ve $L^2(\mathbb{R})$ içinde yakınsar. Ayrıca şu geçerlidir:
$$ \sum_{n \in \mathbb{Z}} \Big| f\Big( \frac nW \Big) \Big|^2 = W \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:psum-sampling-energy}
:::

::: proof
$B = [-\frac W2, \frac W2]$ ve $n \in \mathbb{Z}$ için $e_n(\xi) = e^{-2\pi i n\xi/W}$ olsun. @thm:hilb-trig-complete ve bir ölçek değişikliği gereğince $W^{-1/2} e_n$ fonksiyonları $L^2(B)$'de bir tam ortonormal sistem oluşturur. @eq:psum-band-inverse gereğince şu geçerlidir:
$$ \int_B \hat f(\xi) \, \overline{e_n(\xi)} \, d\xi = \int_B \hat f(\xi) e^{2\pi i n\xi/W} \, d\xi = f\Big( \frac nW \Big) . $$
Demek ki $\hat f$'nin $B$ üzerindeki Fourier serisi şudur:
$$ \hat f = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e_n \quad \text{şu uzayda: } L^2(B) , $$ {#eq:psum-band-series}
ve Parseval özdeşliği (@thm:hilb-parseval) $\lVert \hat f \rVert_2^2 = \frac1W \sum_n |f(\frac nW)|^2$ verir. $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ ile bu, @eq:psum-sampling-energy eşitliğidir.

$\frac1W e_n \mathbf{1}_B$'nin ters dönüşümü $\frac1W \int_B e^{2\pi i (x - n/W) \xi} \, d\xi = \operatorname{sinc}(Wx - n)$'dir. $f_N$, @eq:psum-sampling serisinin $|n| \le N$ üzerinden kısmi toplamı olsun. O zaman $\hat f_N$, $B$ üzerinde @eq:psum-band-series serisinin kısmi toplamı, $B$ dışında $0$'dır. Demek ki $f - f_N$, $B$'ye bant sınırlı ve süreklidir ve $\lVert f - f_N \rVert_2 = \lVert \hat f - \hat f_N \rVert_2 \to 0$ olur. @eq:psum-band-sup gereğince $\sup_x |f(x) - f_N(x)| \le \sqrt W \, \lVert f - f_N \rVert_2 \to 0$ olur.

Mutlak yakınsaklık için $x$'i sabitleyin. $\operatorname{sinc}(Wx - n)$ sayısı $\frac{1}{W}\int_B e^{2\pi i x\xi} e_n(\xi) \, d\xi$'dir, yani $B$ üzerinde modülü $1$ olan bir fonksiyonun bir katsayısıdır. Parseval özdeşliği şunu verir:
$$ \sum_{n \in \mathbb{Z}} \operatorname{sinc}(Wx - n)^2 = 1 . $$ {#eq:psum-sinc-squares}
@eq:psum-sampling-energy ve Cauchy-Schwarz eşitsizliğiyle $\sum_n |f(\frac nW) \operatorname{sinc}(Wx - n)| < \infty$ olur.
:::

@eq:psum-sampling özdeşliğine **örnekleme teoremi** (sampling theorem) denir. Birim zamanda $W$ örneğin yeterli olduğunu söyler. @fig:psum-sampling içindeki her terim, $\operatorname{sinc}$'in bir örneğe uyacak biçimde ölçeklenmiş bir kopyasıdır ve öbür bütün örnek noktalarında $0$'dır.

::: figure fig:psum-sampling {fig=n8-psum-sampling width=0.9}
$[-\frac12, \frac12]$'ye bant sınırlı, dolayısıyla $W = 1$ olan bir $f$ fonksiyonu (düz çizgi) ve tam sayılardaki örnekleri. Sıfırdan farklı örnekleri yalnızca $f(-1) = 0.5$, $f(0) = 1$, $f(1) = -0.6$ ve $f(2) = 0.8$'dir. Kesikli çizgiler: $n = 0, 1, 2$ için $f(n) \operatorname{sinc}(x - n)$ terimleri.
:::

## Sonlu sayıda örnekle hesap

Uygulamada toplam $|n| \le N$'de kesilir. @eq:psum-sinc-squares ve Cauchy-Schwarz eşitsizliği gereğince her $x$'teki hata şunu sağlar:
$$ |f(x) - f_N(x)| \le \Big( \sum_{|n| > N} \Big| f\Big( \frac nW \Big) \Big|^2 \Big)^{1/2} . $$ {#eq:psum-truncation}

::: algorithm alg:psum-sampling (Örneklerden yeniden kurma)
1. girdi: $W$, $|n| \le N$ için $a_n = f(\frac nW)$ örnekleri ve bir $x$ noktası.
2. $u = Wx$ değerini hesaplayın. $u$, $|u| \le N$ olan bir tam sayıysa $a_u$'yu döndürün.
3. $|n| \le N$ için $a_n \operatorname{sinc}(u - n)$ sayılarını toplayın.
4. çıktı: hatası en çok @eq:psum-truncation kadar olan toplam.
:::

```go file=examples/N8/poisson/poisson.go region=sampling
N := len(a) / 2
u := W * x
if u == math.Trunc(u) && math.Abs(u) <= float64(N) {
    return a[int(u)+N]
}
s := 0.0
for n := -N; n <= N; n++ {
    s += a[n+N] * Sinc(u-float64(n))
}
return s
```

::: example ex:psum-sampling
$f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$ olsun. $\Lambda$ üçgeni ile $\operatorname{sinc}^2$ birbirinin dönüşümüdür, dolayısıyla $\hat f(\xi) = \Lambda(2\xi)$ olur. Bu, $|\xi| > \frac12$ için $0$'dır ve $W = 1$'dir. Örnekler $f(0) = \frac12$, tek sayı olan $n$'ler için $f(n) = \frac{2}{\pi^2 n^2}$ ve öbür çift $n$'ler için $0$'dır. $x = \frac12$'de $n = 0, 1, -1$ terimleri $0.318310 + 0.129006 - 0.043002 = 0.404314$ verir; $f(\frac12) = \frac{4}{\pi^2} = 0.405285$'tir. Hata $0.00097$, @eq:psum-truncation sınırı ise $0.0347$'dir. $N = 9$ için hata $1.1 \cdot 10^{-5}$'tir.
:::

@fig:psum-truncation içindeki resim, örnekler yavaş küçüldüğünde hatanın da yavaş küçüldüğünü gösteriyor. $W$, Nyquist hızından büyükse spektrumdaki boşluk, $\operatorname{sinc}$'ten daha hızlı azalan bir çekirdeğe izin verir (@exr:psum-oversampling).

::: figure fig:psum-truncation {fig=n8-psum-truncation width=0.85}
$W = 1$ ile, logaritmik ölçeklerde, $N$'ye göre, $0.05$ adımlı bir ızgara üzerindeki en büyük $|f(x) - f_N(x)|$ hatası (noktalar) ve @eq:psum-truncation sınırı (çizgiler). Üstteki çift: örnekleri $\frac1n$ gibi küçülen $f(x) = \operatorname{sinc}(x - \frac12)$. Alttaki çift: örnekleri $\frac{1}{n^2}$ gibi küçülen $f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$. Sınırlar $N^{-1/2}$ ve $N^{-3/2}$ gibi küçülür.
:::

## Fazla yavaş örnekleme

$f$ bant sınırlı olmadığında ya da $W$ fazla küçük olduğunda, örneklerin ne içerdiğini Poisson toplama formülü söyler.

::: corollary cor:psum-aliasing (Frekansların katlanması) {lean="none: Mathlib has Poisson summation for Schwartz functions but not under the decay hypotheses of the book"}
$f$, @thm:psum-poisson teoreminin varsayımlarını sağlasın ve $W > 0$ olsun. O zaman her gerçek $\xi$ için şu geçerlidir:
$$ \sum_{k \in \mathbb{Z}} \hat f(\xi + kW) = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e^{-2\pi i n\xi/W} . $$ {#eq:psum-folding}
$Sf(x) = \sum_n f(\frac nW) \operatorname{sinc}(Wx - n)$ örnekleme serisi şunu sağlar:
$$ |f(x) - Sf(x)| \le 2 \int_{|\xi| > W/2} |\hat f(\xi)| \, d\xi \qquad (x \in \mathbb{R}) . $$ {#eq:psum-aliasing-bound}
:::

::: proof
$\xi$'yi sabitleyin ve $g(x) = \frac1W f(\frac xW) e^{-2\pi i \xi x/W}$ olsun. @prop:ftr-rules gereğince $\hat g(\eta) = \hat f(W\eta + \xi)$'dir. İki fonksiyon da @eq:psum-decay biçiminde sınırlar sağlar, dolayısıyla $g$ için @eq:psum-poisson-zero geçerlidir. Bu, @eq:psum-folding eşitliğidir.

@eq:psum-folding eşitliğindeki iki seri de $\xi \in B = [-\frac W2, \frac W2]$ için düzgün yakınsar. $e^{2\pi i x\xi}$ ile çarpın ve $B$ üzerinde integral alın. Sağ taraf, son ispattaki $\operatorname{sinc}$ integrali gereğince $Sf(x)$'i verir. Sol taraf şunu verir:
$$ Sf(x) = \sum_{k \in \mathbb{Z}} \int_B \hat f(\xi + kW) e^{2\pi i x\xi} \, d\xi . $$
@thm:ftr-inversion gereğince $f(x) = \int \hat f(\eta) e^{2\pi i x\eta} \, d\eta$'dır. Doğruyu $B + kW$ aralıklarına bölün ve $\eta = \xi + kW$ koyun:
$$ f(x) - Sf(x) = \sum_{k \ne 0} \int_B \hat f(\xi + kW) \big( e^{2\pi i k W x} - 1 \big) e^{2\pi i x\xi} \, d\xi . $$
$k = 0$ terimi yok olmuştur ve parantez içindeki çarpanın modülü en çok $2$'dir.
:::

$W$ hızındaki örnekler $\xi$ frekansını $\xi + kW$'den ayırt edemez. Yalnızca $\hat f$'nin bütün bu frekanslar üzerinden toplamını belirlerler ve $Sf$ serisi toplamın tamamını $[-\frac W2, \frac W2]$ içindeki frekansa koyar. Yüksek frekanslar banda geri katlanır ve alçak frekanslar olarak görünür. @fig:psum-aliasing içindeki resim iki sinüs gösteriyor.

::: figure fig:psum-aliasing {fig=n8-psum-aliasing width=0.9}
Frekansları $1$ ve $5$ olan $\sin 2\pi x$ (düz çizgi) ve $\sin 10\pi x$ (kesikli çizgi) dalgaları, birim başına $W = 4$ kez örneklenmiş. $5 = 1 + W$ olduğundan iki dalga her $\frac n4$ örnek noktasında çakışır.
:::

Nyquist hızı düşürülemez. $W' < W$ ise, $W' + 2\varepsilon < W$ olan bir $\varepsilon > 0$ ve $[-\varepsilon, \varepsilon]$'a bant sınırlı bir $g \ne 0$ fonksiyonu seçin. O zaman $f(x) = g(x) \sin(\pi W' x)$, $[-\frac W2, \frac W2]$'ye bant sınırlıdır. Bütün $f(\frac{n}{W'})$ örnekleri $0$'dır ve $f \ne 0$'dır.

Bandın ucu dikkat ister. $\sin(\pi W x)$ dalgasının frekansı $\frac W2$'dir ve $\frac nW$ noktalarındaki bütün örnekleri $0$'dır. Bu, @thm:psum-sampling ile çelişmez, çünkü bir sinüs $L^2(\mathbb{R})$'de değildir. Dalgaların toplamları için hız, en yüksek frekansın iki katından kesin olarak büyük olmalıdır (@exr:psum-sine-own).

::: check chk:psum-sampling
1. Bir sinyalde $3400$ hertzin üstünde frekans yoktur. @thm:psum-sampling saniyede kaç örnek ister?
2. Frekansı $7$ olan bir dalga saniyede $10$ kez örnekleniyor. $[-5, 5]$ içindeki hangi frekansın örnekleri aynıdır?
3. $f(x) = \operatorname{sinc}(x)^2$ olsun. Nyquist hızını bulun ve @eq:psum-sampling-energy eşitliğini kullanarak $\int \operatorname{sinc}(x)^4 \, dx$ integralini hesaplayın.
:::
