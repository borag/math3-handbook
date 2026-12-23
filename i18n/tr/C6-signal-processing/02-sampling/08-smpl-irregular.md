---
title: "Bantlar ve düzensiz zamanlar"
source: content/C6-signal-processing/02-sampling/08-smpl-irregular.md
source_hash: "77ebecdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir radyo istasyonu $910$ kHz ile $930$ kHz arasındaki frekansları kullanır. Bant yalnızca $20$ kHz genişliğinde olduğu hâlde sinyalinin Nyquist hızı $1860$ kHz'dir. Saniyede $1\,860\,000$ örnek almak zorunda mıyız? Peki ya örneklerin zamanları düzensizse?

## Bir bandı örneklemek

Gerçek bir sinyalin bandı negatif frekanslarda da bulunur. Bu yüzden, dönüşümü $[-b, -a] \cup [a, b]$ dışında $0$ olan bir fonksiyona bakıyoruz. Onu $2b$'nin altında bir hızda örneklemeye **bant geçiren örnekleme** (bandpass sampling) denir.

::: proposition prop:smpl-bandpass (Bant geçiren örnekleme) {lean="none: the bandpass sampling formula needs the sampling theorem for functions with a spectrum in two bands, which Mathlib does not have"}
$0 \le a < b$ ve $B = b - a$ olsun ve $\frac aB$ bir tam sayı olsun. $f \in L^2(\mathbb{R})$ sürekli olsun ve $[-b, -a] \cup [a, b]$ dışındaki hemen her $\xi$ için $\hat f(\xi) = 0$ olsun. O zaman $F = 2B$ ve her gerçek $t$ için
$$ f(t) = \sum_n f(n/F)\, k(t - n/F) \quad \text{şununla: } k(t) = \frac1B \big( b \operatorname{sinc}(2bt) - a \operatorname{sinc}(2at) \big) , $$ {#eq:smpl-bandpass}
olur ve $|n| \le N$ üzerinden toplamlar $t$'ye göre düzgün yakınsar.
:::

::: proof
$m = \frac aB$ ve $T = [-b, -a] \cup [a, b]$ olsun. Doğruyu, $j \in \mathbb{Z}$ için $I_j = [jB, (j + 1)B]$ hücrelerine bölün. O zaman $[a, b] = I_m$ ve $[-b, -a] = I_{-m-1}$ olur. $F = 2B$'nin bir katı kadar kaydırma, bir hücrenin indisini bir çift sayı kadar değiştirir. $m$ ve $-m - 1$ sayılarından biri çift, öteki tek sayıdır. Demek ki $T$'nin kaydırılmış kopyaları her hücreyi bir kez örter ve yalnızca, sıfır ölçülü bir küme oluşturan uç noktalarda üst üste biner.

Demek ki $T$ üzerindeki bir fonksiyon, sıfır ölçülü kümeler farkıyla, doğru üzerinde periyodu $F$ olan bir fonksiyonla aynı şeydir ve $T$ üzerindeki integraller bir periyot üzerindekilerle aynıdır. $F^{-1/2} e^{-2\pi i n\xi/F}$ fonksiyonları bir periyot için, dolayısıyla $L^2(T)$ için de bir tam ortonormal sistemdir. Sürekli $f$ için ters dönüşüm formülü gereğince $\hat f$'nin katsayıları $F^{-1/2} \int_T \hat f(\xi)\, e^{2\pi i n\xi/F} \, d\xi = F^{-1/2} f(\frac nF)$'dir. Demek ki $L^2(T)$ içinde ve sonra, $T$ sınırlı olduğundan, $L^1(T)$ içinde $\hat f = \frac1F \sum_n f(\frac nF)\, e^{-2\pi i n\xi/F}$ olur. Bir terimin ters dönüşümü, $k(t) = \frac1F \int_T e^{2\pi i t\xi} \, d\xi$ ile $f(\frac nF) k(t - \frac nF)$'dir. Bu, @eq:smpl-bandpass içindeki $k$'dir. $L^1(T)$ içinde yakınsaklık $t$'ye göre düzgün yakınsaklık verir.
:::

Örnekler bandı aşağıya, $[0, B]$'ye katlar. $\frac aB$ tam sayı değilse bant bir hücrenin sınırını aşar ve kendi üzerine katlanır. O zaman onu genişletin: $m = \lfloor \frac aB \rfloor$ ve $a' = \frac{m}{m + 1} b$ olsun. O zaman $a' \le a$'dır ve $\frac{a'}{b - a'} = m$ bir tam sayıdır. Hız $2(b - a') = \frac{2b}{m + 1}$ olur.

::: example ex:smpl-radio (Radyo istasyonu)
$a = 910$ ve $b = 930$ kHz için $B = 20$ ve $\frac aB = 45.5$'tir. Demek ki $m = 45$ ve hız $\frac{1860}{46} = 40.43$ kHz'dir. Bu, Nyquist hızının $46$'da biridir.
:::

::: pitfall pit:smpl-band-edges
Bandın kenarındaki bir ton kaybolabilir. $a = mB$ için $\sin(2\pi a t)$'nin $\frac{n}{2B}$ zamanlarındaki örnekleri $\sin(\pi m n) = 0$'dır. Bir ton $L^2(\mathbb{R})$'de değildir, dolayısıyla bu @prop:smpl-bandpass ile çelişmez. Bu yüzden bandın her iki yanında boş bir şerit bırakın.
:::

## Düzensiz zamanlar

Şimdi bant yine $[-\frac W2, \frac W2]$'dir ve örnekler, $-\infty$'dan $\infty$'a artan $t_j$, $j \in \mathbb{Z}$, zamanlarındadır. $f$'yi $f(t_j)$ sayılarından bulma problemine **düzensiz örnekleme** (irregular sampling) denir. Bir ilk tahmin şudur: her örneği, kendisinden önceki orta noktadan sonraki orta noktaya kadar tutun ve bandın dışındaki frekansları giderin. Sonra tahminin değerlerini örneklerden çıkarın ve farklarla aynısını yapın.

Sürekli bir $h$ fonksiyonu için $m_j = \frac{t_j + t_{j+1}}{2}$ ve $Vh$, $m_{j-1} \le t < m_j$ için $Vh(t) = h(t_j)$ olan fonksiyon olsun. $P_W$, $[-\frac W2, \frac W2]$ bandı için ideal filtre olsun (@def:smpl-prefilter).

::: theorem thm:smpl-irregular (Düzensiz örnekler için iterasyon) {lean="none: the iteration needs the Paley-Wiener space, the projection P_W and the Wirtinger inequality for uneven samples, none of which Mathlib has in this form"}
$f$ sürekli ve $[-\frac W2, \frac W2]$'ye bant sınırlı olsun. $\delta W < 1$ olmak üzere bütün $j$'ler için $t_{j+1} - t_j \le \delta$ olsun. $f_0 = 0$ koyun ve şöyle tanımlayın:
$$ f_{k+1} = f_k + P_W V(f - f_k) \qquad (k \ge 0) . $$ {#eq:smpl-iteration}
O zaman $\lVert f - f_k \rVert \le (\delta W)^k\, \lVert f \rVert$ ve her $t$ için $|f(t) - f_k(t)| \le \sqrt W\, (\delta W)^k\, \lVert f \rVert$ olur. Norm $L^2(\mathbb{R})$'ninkidir.
:::

::: proof
$h$ sürekli ve $[-\frac W2, \frac W2]$'ye bant sınırlı olsun. $\lVert h - P_W V h \rVert \le \delta W \lVert h \rVert$ olduğunu gösteriyoruz.

Bir $t_j$ örneğinden bir sonraki $m_j$ orta noktasına kadar olan aralığı alın. Uzunluğu $\ell = \frac{t_{j+1} - t_j}{2} \le \frac\delta2$'dir. Üzerinde $Vh = h(t_j)$'dir, dolayısıyla $d = h - Vh$ farkı $t_j$'de $0$'dır. $m_j$'de $0$ olması gerekmez. Onu yansıtın: $0 \le s \le \ell$ için $d(m_j + s) = d(m_j - s)$ koyun. Şimdi $d$, uzunluğu $2\ell \le \delta$ olan bir aralık üzerinde sürekli ve parçalı $C^1$'dir ve her iki uçta $0$'dır. [[wirtinger-inequality|Wirtinger eşitsizliği]] (@prop:fwrk-wirtinger-interval) gereğince uzun aralık üzerinde $\int |d|^2 \le \big( \frac{2\ell}{\pi} \big)^2 \int |d'|^2$ olur. Her yarı, iki integrale de aynı katkıyı verir, dolayısıyla eşitsizlik, $d' = h'$ ile, kısa aralık üzerinde de geçerlidir. Aynısı $m_{j-1}$'den $t_j$'ye kadar da doğrudur. Bütün aralıkları toplayın: $\lVert h - Vh \rVert \le \frac\delta\pi \lVert h' \rVert$.

$h'$'nün dönüşümü, $|\xi| \le \frac W2$ ile $2\pi i \xi\, \hat h(\xi)$'dir, dolayısıyla Plancherel teoremi gereğince $\lVert h' \rVert \le \pi W \lVert h \rVert$ olur. İkisi birlikte $\lVert h - Vh \rVert \le \delta W \lVert h \rVert$ verir. Son olarak $h = P_W h$'dir ve $P_W$ bir normu artırmaz, dolayısıyla $\lVert h - P_W V h \rVert = \lVert P_W(h - Vh) \rVert \le \delta W \lVert h \rVert$ olur.

Bunu, tümevarım gereğince bant sınırlı olan $h = f - f_k$'ye uygulayın. @eq:smpl-iteration gereğince $f - f_{k+1} = h - P_W V h$'dir. Demek ki her adım hatanın normunu en çok $\delta W$ ile çarpar. Bir noktadaki sınır @eq:psum-band-sup eşitsizliğidir.
:::

Demek ki her boşluk, Nyquist hızının adımı olan $\frac1W$'den kısa olmalıdır. `examples/C6/sampling/` içindeki `Irregular` programı, periyodu $1$ ve frekansları $|k| \le K$ olan fonksiyonlar kullanır. İspat, dönüşümün yerine Fourier serileriyle ve $W = 2K$ ile aynıdır.

::: algorithm alg:smpl-irregular (Düzensiz örneklerden yeniden kurma)
1. girdi: bir periyottaki $t_j$ zamanları, $y_j = f(t_j)$ değerleri, $f$'nin yalnızca $|k| \le K$ frekanslarını içerdiği bir $K$ sayısı ve kaç adım atılacağı. Periyodun sonunu aşan boşluk da içinde olmak üzere en büyük boşluk $\frac{1}{2K}$'den küçüktür.
2. $0$ tahminiyle başlayın.
3. Her adımda tahminin $t_j$'deki değerini $y_j$'den çıkarın. Bu kalanları orta noktadan orta noktaya tutun ve bu basamak fonksiyonunun $|k| \le K$ için Fourier katsayılarını tahmine ekleyin.
4. çıktı: hatası her adımda en çok $2K\delta$ ile çarpılan tahmin.
:::

::: example ex:smpl-irregular (Dokuz düzensiz örnek)
Periyodu $1$ olan bir fonksiyonun frekansları $|k| \le 3$'tür, dolayısıyla $W = 6$'dır. Fonksiyon, en büyük boşluğu $\delta = 0.14$ olan dokuz zamanda verilmiştir, dolayısıyla $\delta W = 0.84$'tür. @fig:smpl-irregular içindeki resim ilk iki tahmini ve hataları gösterir. $8$ adım sonra sınır $\lVert f \rVert$'nin $0.84^8 = 0.25$ katı, hata ise $0.0006$ katıdır.
:::

::: figure fig:smpl-irregular {fig=c6-smpl-irregular width=0.95}
(a) Fonksiyon (düz), dokuz örneği, birinci tahmin (noktalı) ve ikinci tahmin (kesikli). (b) $k$ adım sonra hatanın normunun $\lVert f \rVert$'ye bölümü (noktalar) ve $(\delta W)^k$ sınırı (gri çizgi).
:::

## Kaç örnek gerekir

$T$, toplam uzunluğu $|T|$ olan sınırlı aralıkların sonlu bir birleşimi olsun. $t_j$ zamanlarının herhangi ikisi arasındaki uzaklık en az bir $d > 0$ olsun. Örneklemenin kararlı olduğunu varsayın: spektrumu $T$ içinde olan her fonksiyonun enerjisi, örneklerinin karelerinin toplamının en çok bir sabit katıdır. Uzunluğu $R$ olan aralıkların içerdiği örnek zamanlarının sayılarından en küçüğünü alın ve $R$'ye bölün. Landau, $R \to \infty$ için bu oranın alt limitinin en az $|T|$ olduğunu ispatladı [@landau1967]. Bu teoremi ispatsız ifade ediyoruz (@exr:smpl-landau).

Demek ki önemli olan spektrumun uzunluğudur, en yüksek frekansı değil. @prop:smpl-bandpass önermesindeki $2B$ hızı iki bandın uzunluğudur, dolayısıyla hiçbir kararlı yöntem daha az örnekle çalışmaz.

::: check chk:smpl-irregular
1. Bir sinyal $30$ kHz ile $40$ kHz arasındaki bantta bulunur. @prop:smpl-bandpass hangi hızı verir? $33$ kHz'lik bir ton hangi frekansa katlanır?
2. Her örneği orta noktadan orta noktaya değil de bir sonrakine kadar tutarsak $\delta W$ çarpanı nasıl değişir?
:::
