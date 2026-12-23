---
title: "Örnekleri yuvarlamak"
source: content/C6-signal-processing/02-sampling/06-smpl-quantization.md
source_hash: "419790ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar bir örneği sonlu sayıda bitle saklar. $16$ bitle $2^{16} = 65\,536$ değer vardır ve her örnek bunlardan birine yuvarlanır. Bu kısım hatayı ölçer, sonra da niteliğini değiştirir.

## Merdiven

::: definition def:smpl-quantizer (Düzgün niceleyici)
$\Delta > 0$ olsun. Adımı $\Delta$ olan **düzgün niceleyici** (uniform quantizer), $x$'i $\Delta$'nın en yakın katına gönderen $Q(x) = \Delta \lfloor \frac x\Delta + \frac12 \rfloor$ fonksiyonudur. $x$'in **niceleme hatası** (quantization error) $Q(x) - x$'tir. $B$ bitlik bir niceleyicinin $2^B$ değeri vardır, dolayısıyla uzunluğu $2^B \Delta$ olan bir aralığı kapsar.
:::

::: lean def:smpl-quantizer
:::

Taban fonksiyonunun tanımı gereğince $-\frac\Delta2 < Q(x) - x \le \frac\Delta2$'dir. İki katın tam ortasındaki bir değer yukarı gider. Girdinin, $2^B$ değerin aralığı içinde kaldığını her zaman varsayıyoruz. @fig:smpl-quantizer içindeki resim merdiveni ve hatayı gösterir.

::: figure fig:smpl-quantizer {fig=c6-smpl-quantizer width=0.9}
(a) Düzgün niceleyici. İnce çizgi $y = x$'tir. (b) $Q(x) - x$ hatası, $-\frac\Delta2$ ile $\frac\Delta2$ arasında bir testere.
:::

Girdi birçok adımdan geçtiğinde hata, testerenin dişleri boyunca ilerler. Bu yüzden hataya, uzunluğu $\Delta$ olan bir aralık üzerinde düzgün dağılmış rastgele bir sayı gibi davranılır. Bu bir modeldir, bir teorem değildir. [[variance|Varyansı]] $\frac{\Delta^2}{12}$'dir.

::: proposition prop:smpl-quantization-snr (Her bit için altı desibel)
Girdi, genliği $2^{B-1} \Delta$ olan, yani $B$ bitlik bir niceleyicinin aralığının yarısı kadar olan bir sinüs olsun. Hatanın karesel ortalamasının, $(-\frac\Delta2, \frac\Delta2]$ üzerinde düzgün dağılmış rastgele bir sayınınki kadar olduğunu varsayın. O zaman sinüsün karesel ortalamasının hatanınkine oranı $\frac32 \cdot 4^B$'dir. Desibel cinsinden bu
$$ 10 \log_{10}\Big( \frac32 \cdot 4^B \Big) = 6.02\, B + 1.76 , $$ {#eq:smpl-snr}
olur; burada iki sayı da iki ondalığa yuvarlanmıştır.
:::

::: proof
Genliği $A$ olan bir sinüsün karesel ortalaması $\frac{A^2}{2}$, burada $\frac{4^{B-1} \Delta^2}{2} = \frac{4^B \Delta^2}{8}$'dir. Hatanın karesel ortalaması $\frac1\Delta \int_{-\Delta/2}^{\Delta/2} e^2 \, de = \frac{\Delta^2}{12}$'dir. Oran $\frac{12}{8} \cdot 4^B$'dir. Son olarak $10 \log_{10} 4 = 6.0206$ ve $10 \log_{10} \frac32 = 1.7609$'dur.
:::

::: lean prop:smpl-quantization-snr
:::

@eq:smpl-snr içindeki oran sinyal-gürültü oranıdır. Fazladan bir bit adımı yarıya indirir ve $6.02$ dB ekler. $16$ bitle oran $98.09$ dB'dir. $8$ bitle $49.93$ dB'dir ve programımız $50.02$ dB ölçtü.

::: example ex:smpl-quiet-tone (Sessiz bir ton)
$\Delta = 1$ ve girdi $0.4 \sin(2\pi \nu t)$ olsun. Yuvarlanmış her değer $0$'dır. Ton yok olmuştur ve hata, eksi işaretiyle tonun kendisidir; bu da rastgele olmaktan çok uzaktır. Daha yüksek sesli bir ton olan $0.75 \sin(2\pi \nu t)$, $-1$, $0$ ve $1$ değerlerinin bir listesine dönüşür. Spektrumunda $3\nu$'de, $5\nu$'de ve birçok katlanmış frekansta yeni tonlar vardır (@fig:smpl-dither). Bunların en güçlüsü yuvarlanmış tonun yalnızca yaklaşık $12$ dB altındadır.
:::

## Yararlı gürültü

Çare şaşırtıcıdır: yuvarlamadan önce gürültü ekleyin.

::: definition def:smpl-dither (Titretme gürültüsü)
$D$, $[-\frac\Delta2, \frac\Delta2)$ üzerinde düzgün dağılmış ve $X$ girdisinden bağımsız rastgele bir sayı olsun. Çıkarılan **titretme gürültüsü** (dither) kullanan niceleyicinin çıktısı $Y = Q(X + D) - D$'dir.
:::

::: lean def:smpl-dither
:::

Uygulamada $D$ bir rastgele sayı üretecinden gelir ve alıcı aynı üreteci aynı tohumla çalıştırır.

::: theorem thm:smpl-dither (Titretme gürültüsü hatayı bağımsız kılar) {lean="none: the independence of the error and the input needs a computation with the law of a sum of independent variables and the uniform law modulo the step, which Mathlib does not give as a short proof"}
$X$ herhangi bir gerçek rastgele değişken, $D$ ve $Y$ de @def:smpl-dither tanımındaki gibi olsun. O zaman $Y - X$ hatası $(-\frac\Delta2, \frac\Delta2]$ üzerinde düzgün dağılmıştır ve $X$'ten bağımsızdır.

Aynısı, her birinin kendi titretme gürültüsü varsa ve bu gürültüler birbirinden ve listenin bütününden bağımsızsa, ortak dağılımı ne olursa olsun bir girdi listesi için de geçerlidir. O zaman hatalar düzgün dağılmıştır ve birbirinden ve listenin bütününden bağımsızdır.
:::

::: proof
$\psi(u) = Q(u) - u$ olsun. O zaman $Y - X = Q(X + D) - (X + D) = \psi(X + D)$ olur. $\psi$ fonksiyonunun periyodu $\Delta$'dır ve $-\frac\Delta2 \le u < \frac\Delta2$ için $\psi(u) = -u$'dur.

Bir $x$ sayısını ve sınırlı bir $h$ Borel fonksiyonunu sabitleyin. $D$ kendi aralığını tararken $u = x + D$, $\psi$'nin bir periyodunu tarar. Demek ki $h(\psi(x + D))$'nin beklenen değeri $c(h) = \frac1\Delta \int_{-\Delta/2}^{\Delta/2} h(-u) \, du$'dur. Bu, $h$'nin $(-\frac\Delta2, \frac\Delta2]$ üzerindeki düzgün dağılım altındaki beklenen değeridir ve $x$'i içermez.

Şimdi $k$ başka bir sınırlı Borel fonksiyonu olsun. $X$ ve $D$ bağımsız olduğundan, önce $X = x$ sabit tutularak $D$ üzerinden beklenen değer alabiliriz (@thm:fub-fubini). Bu, $\mathbb{E}[k(X)\, h(\psi(X + D))] = \mathbb{E}[k(X)]\, c(h)$ verir. $k$ ve $h$ gösterge fonksiyonları olduğunda bu, hatanın düzgün dağıldığını ve $X$'ten [[independent-random-variables|bağımsız]] olduğunu söyler.

Bir liste için bütün girdileri sabitleyin. O zaman $\psi(x_j + D_j)$ hataları farklı bağımsız sayıların fonksiyonlarıdır, dolayısıyla bunların fonksiyonlarının bir $h_1 \cdots h_m$ çarpımının beklenen değeri, $x_j$'ler ne olursa olsun, $c(h_1) \cdots c(h_m)$'dir. Gerisi aynıdır.
:::

Bütün örneklerin hataları, varyansı $\frac{\Delta^2}{12}$ olan [[white-noise|beyaz gürültüdür]] (@def:ltis-white-noise) ve bu artık bir model değildir.

::: figure fig:smpl-dither {fig=c6-smpl-dither width=0.95}
$1000$ örnek ve $\nu = 0.051 F$ için, $1$ adımıyla yuvarlandıktan sonra $0.75 \sin(2\pi \nu t)$'nin spektrumu. (a) Titretme gürültüsü olmadan hata bir yeni tonlar kümesidir (siyah çizgiler). (b) Çıkarılan titretme gürültüsüyle hata düz bir tabandır. Düzeyler girdi tonuna görelidir. (b)'de bunlar $200$ çalıştırmanın ortalamasıdır.
:::

::: example ex:smpl-dithered-tone (Yine sessiz ton)
@ex:smpl-quiet-tone örneğindeki $0.4 \sin(2\pi \nu t)$ girdisini titretme gürültüsüyle alın. Yuvarlanmış tek bir $Q(X + D)$ değeri yine $-1$, $0$ ya da $1$'dir, ama şimdi $1$ dalganın tepesine yakın yerlerde daha sıktır. $0.4$ girdisi için $0.4 + D$ toplamı, $D \ge 0.1$ olduğunda en az $\frac12$'dir ve bunun olasılığı $0.4$'tür. Demek ki yuvarlanmış değerlerin beklenen değeri $0.4$'tür. Ton oradadır, bir gürültünün altındadır.
:::

::: pitfall pit:smpl-no-subtract
Titretme gürültüsü çıkarılmazsa çıktı $Q(X + D)$'dir ve @thm:smpl-dither onu betimlemez. Beklenen değer yine doğrudur, ama $Q(X + D)$'nin varyansı girdiye bağlıdır (@exr:smpl-constant-input).
:::

::: check chk:smpl-quantization
1. Bir dönüştürücünün aralığı $-1$ volttan $1$ volta kadardır ve $12$ biti vardır. Adım ve en büyük yuvarlama hatası ne kadardır?
2. Girdi her zaman $0.3\, \Delta$'dır. Titretme gürültüsü olmadan hata nedir ve çıkarılan titretme gürültüsüyle hatanın dağılımı nedir?
:::
