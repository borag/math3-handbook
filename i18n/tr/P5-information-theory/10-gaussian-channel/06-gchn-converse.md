---
title: Karşıt
source: content/P5-information-theory/10-gaussian-channel/06-gchn-converse.md
source_hash: "192ae1c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son kısımdaki yuvarlar $2^{nC}$'den çok kelimenin sığmadığını düşündürür. İspat, çıktı kelimesi için iki dağılımı karşılaştırır. Biri, bir $x^n$ kelimesi gönderildiğindeki gerçek dağılımdır. Öteki, dağılımları $\mathcal{N}(0, P + N)$ olan $n$ bağımsız değişkenin $Q$ dağılımıdır ve mesaj hakkında hiçbir şey bilmez. @sec:cnvs-strong-converse kısmındaki, $q^*$ ile kurulan çarpım dağılımının rolünü oynar.

## n değişkenin yoğunlukları

$Y_1, \ldots, Y_n$ bağımsız olsun ve $Y_i$'nin yoğunluğu $w_i$ olsun. O zaman $Y^n$ kelimesinin @def:joint-density anlamında ortak yoğunluğu $w(y^n) = \prod_i w_i(y_i)$'dir. Bir kutu için iki taraf da bir değişkenli $n$ integralin aynı çarpımıdır. Böyle çarpımlar hakkında yalnızca üç olgu kullanıyoruz.

1. *Toplamların ortalaması.* Tek tek harflerin fonksiyonlarının $S = \sum_i s_i(Y_i)$ toplamının ortalaması $\sum_i \mathbb{E} \, s_i(Y_i)$'dir. Terimler bağımsızdır, bu yüzden varyanslar da toplanır. Her terim bir değişkenli bir integraldir.
2. *Bir küme üzerinde karşılaştırma.* $g(y^n) = \prod_i g_i(y_i)$, başka bir $Q$ çarpım dağılımının yoğunluğu olsun. Bir $A$ kümesi üzerinde $w \le c \, g$ ise $\mathbb{P}(Y^n \in A) \le c \, Q(A)$ olur.
3. *Dağılımın değiştirilmesi.* Bütün $w_i$ ve $g_i$ pozitif olsun ve $T$, sonlu sayıda değeri olan bir fonksiyon olsun. O zaman $T(Y^n) \, \frac{g(Y^n)}{w(Y^n)}$'nin ortalaması, $T$'nin $Q$ altındaki ortalamasıdır.

Olgu 2 ve 3, $\int_A w \le c \int_A g$ ve $T \cdot \frac gw \cdot w = T g$'den gelir. Burada $\mathbb{R}^n$ üzerinde hiçbir integral hesaplanmaz. Yalnızca integralin monoton olmasına ve bir yoğunluk için 1 olmasına ihtiyacımız vardır.

## Güçlü karşıt

$x$ bir harf ve $Y = x + Z$ olsun. $Y$'nin yoğunluğunu $\varphi_{P+N}$ yoğunluğuyla karşılaştırın:
$$ s(x; Y) = \log \frac{\varphi_N(Y - x)}{\varphi_{P+N}(Y)} = C - \frac{\log e}2 \Big( \frac{Z^2}N - \frac{(x + Z)^2}{P + N} \Big) . $$ {#eq:gchn-log-ratio}
Ortalaması, $s = N$ ve $t = P + N$ ile @eq:gchn-normal-divergence ıraksamasıdır, bu yüzden
$$ \mathbb{E} \, s(x; Y) = C + \frac{\log e}2 \cdot \frac{x^2 - P}{P + N} . $$ {#eq:gchn-mean-ratio}
Gücü $P$'den fazla olan bir harf $C$'den fazlasını, gücü daha az olan bir harf daha azını verir. Ama güç kısıtını sağlayan bir kelime üzerinden toplam en çok $nC$'dir.

Varyans için @eq:gchn-log-ratio içindeki rastgele terimleri bir araya getiririz. Bunlar $\frac{\log e}{P + N} \big( xZ - \frac P{2N} Z^2 \big)$'dir. $\operatorname{Var} Z = N$'dir. $Z^2$ değişkeninin varyansı $3N^2 - N^2 = 2N^2$'dir ve $Z$ ile korelasyonsuzdur, çünkü $\mathbb{E} Z^3 = 0$ ve $\mathbb{E} Z^4 = 3N^2$'dir (@ex:gf-mgf-moments). Demek ki
$$ \operatorname{Var} s(x; Y) = \frac{(\log e)^2}{(P + N)^2} \Big( x^2 N + \frac{P^2}2 \Big) . $$ {#eq:gchn-var-ratio}

::: theorem thm:gchn-strong-converse (Gauss kanalı için güçlü karşıt) {lean="none: not in Mathlib"}
$C = \frac12 \log(1 + \frac PN)$ olsun ve $V$ şu sayı olsun:
$$ V = \frac{(\log e)^2}4 \cdot \frac{4PN + 2P^2}{(P + N)^2} . $$ {#eq:gchn-dispersion}
Güç kısıtı $P$ ve oranı $R = \frac1n \log M$ olan her $(n, M)$ kodunun ortalama başarı olasılığı her $\delta > 0$ için en çok şudur:
$$ 2^{-n (R - C - \delta)} + \frac V{n \delta^2} . $$ {#eq:gchn-strong}
Demek ki sabit bir $R > C$ oranı için bütün bu kodların ortalama hatası $n \to \infty$ için 1'e yakınsar.
:::

::: proof
$x^n$, $m$ mesajının kelimesi ve $S = \sum_i s(x_i; Y_i)$ olsun. @eq:gchn-mean-ratio ve güç kısıtı gereğince
$$ \mathbb{E} S = nC + \frac{\log e}2 \cdot \frac{\sum_i x_i^2 - nP}{P + N} \le nC . $$
@eq:gchn-var-ratio gereğince $S$'nin varyansı en çok $\frac{(\log e)^2}{(P + N)^2} \big( nPN + \frac{nP^2}2 \big) = nV$'dir. $B$, $S > n(C + \delta)$ olan çıktıların kümesi olsun. Chebyshev eşitsizliği (@thm:chebyshev-inequality) $\mathbb{P}(Y^n \in B) \le \frac V{n \delta^2}$ verir.

$B$'nin dışında $Y^n$'nin yoğunluğu, $Q$'nun yoğunluğunun en çok $2^{n(C + \delta)}$ katıdır. Olgu 2 gereğince $m$ için başarı olasılığı en çok $\frac V{n \delta^2} + 2^{n(C + \delta)} Q(D_m)$'dir. $D_m$ kümeleri ayrıktır, bu yüzden $Q(D_m)$ sayılarının toplamı en çok 1'dir. $M = 2^{nR}$ mesaj üzerinden ortalama en çok @eq:gchn-strong kadardır. $R > C$ için $\delta = \frac12 (R - C)$ alın; o zaman sınır 0'a yakınsar.
:::

Teorem yalnızca gücü tam olan kelimeler için değil, sınırın altındaki her kelime için geçerlidir. $V$ sayısı $\frac{(\log e)^2}2 \big( 1 - \frac{N^2}{(P + N)^2} \big)$ olarak da yazılabilir. Demek ki her zaman $\frac12 (\log e)^2 = 1.041$'den küçüktür. @thm:gchn-coding ile birlikte artık iki yarıya da sahibiz.

::: corollary cor:gchn-capacity (Sınır) {lean="none: not in Mathlib"}
$\frac12 \log(1 + \frac PN)$ sayısı, gürültü gücü $N$ ve güç kısıtı $P$ olan Gauss kanalının ulaşılabilir oranlarının supremumudur.
:::

::: example ex:gchn-strong-numbers (Sınırın üstünde)
$P = N = 1$ olsun, demek ki $C = 0.5$ ve $V = 0.781$'dir. Her $n$ için en iyi $\delta$'yı alıyoruz. Sayılar ortalama başarı için sınırlardır ve yukarı yuvarlanmıştır.

| $n$ | $R = 0.6$ | $R = 0.75$ |
| --- | --- | --- |
| 100 | sınır yok | 0.2263 |
| 1000 | 0.0960 | 0.0141 |
| 10 000 | 0.0081 | 0.0013 |
| 100 000 | 0.0008 | 0.0002 |

Telefon hattı için bir saniyede $n = 6200$ kullanım vardır ve $V = 1.041$'dir.
:::

## Herhangi bir çarpım dağılımıyla bir sınır

Sonraki sınır büyük $n$ için daha zayıftır, ama daha esnektir. $Q$ dağılımı yoğunlukların herhangi bir çarpımı olabilir, kelimelerin güç kısıtına ihtiyacı yoktur ve gürültü yerden yere değişebilir. Onu sonraki kısımda kullanıyoruz, Bölüm 12 ise iki gönderici için kullanır.

::: lemma lem:gchn-product-bound (Bir çarpım dağılımıyla karşılaştırma) {lean="none: not in Mathlib"}
$M \ge 2$ olsun ve $m$ mesajı $\{1, \ldots, M\}$ üzerinde düzgün dağılsın. $i = 1, \ldots, n$ için $Y_i = x_i(m) + Z_i$ olsun; burada $Z_1, \ldots, Z_n$ birbirinden ve $m$'den bağımsızdır ve $Z_i$'nin dağılımı, $N_i > 0$ ile $\mathcal{N}(0, N_i)$'dir. Bir çözücünün ortalama hatası $e$ olsun. $Q_1, \ldots, Q_n$, her $i$ ve her mesaj için $\mathbb{E} \, |\log Q_i(Y_i)|$ sonlu olacak biçimde pozitif, parçalı sürekli yoğunluklar olsun. O zaman
$$ (1 - e) \log M - 1 \le \frac1M \sum_{m=1}^M \sum_{i=1}^n D\big( \mathcal{N}(x_i(m), N_i) \,\Vert\, Q_i \big) . $$ {#eq:gchn-product-bound}
:::

Normal $Q_i$ yoğunlukları için koşul geçerlidir, çünkü $\log Q_i$ 2. dereceden bir polinomdur. Tek bir Gauss kanalında bütün $N_i$'ler $N$'ye eşittir.

::: proof
$m$ mesajı için $S = \sum_i \log \frac{\varphi_{N_i}(Y_i - x_i(m))}{Q_i(Y_i)}$ olsun. Sabit bir $m$ için ortalaması sonludur ve @eq:gchn-product-bound içindeki iç toplamdır. Demek ki gürültü ve $m$ üzerinden $\mathbb{E} S$ ortalaması sağ taraftır.

*Çözücü için bir değişken.* Çözücü doğru cevap verirse $T = \frac M2$, yanlış cevap verirse $T = \frac12$ olsun. $Q$, $Q_i$ yoğunluklarının çarpım dağılımı olsun. Çıktının dağılımı $Q$ ise ve $m$'ye bağlı değilse çözücü $\frac1M \sum_m Q(D_m) \le \frac1M$ olasılıkla doğru cevap verir. Demek ki o zaman $T$'nin ortalaması en çok şudur:
$$ \frac12 + \Big( \frac M2 - \frac12 \Big) \frac1M \le 1 . $$

*Dağılımın değiştirilmesi.* Olgu 3, sabit bir $m$ için $T \cdot 2^{-S}$'nin gerçek ortalamasının $T$'nin $Q$ altındaki ortalaması olduğunu söyler. $m$ üzerinden ortalama alır ve $\mathbb{E} \, T \, 2^{-S} \le 1$ elde ederiz.

*Logaritma.* $t > 0$ için $\ln t \le t - 1$'dir. $t = T \, 2^{-S}$ ile bu $\mathbb{E} \log T - \mathbb{E} S \le 0$ verir. Ayrıca
$$ \mathbb{E} \log T = (1 - e)(\log M - 1) + e \cdot (-1) = (1 - e) \log M - 1 . $$
Demek ki $(1 - e) \log M - 1 \le \mathbb{E} S$ olur.
:::

## Ortalama güç için bir sınır

Bir radyo istasyonu daha azını isteyebilir: güç yalnızca bütün mesajlar üzerinden ortalamada sınırlıdır,
$$ \frac1M \sum_{m=1}^M \sum_{i=1}^n x_i(m)^2 \le nP . $$ {#eq:gchn-mean-power}
O zaman bazı kelimeler, ötekiler kısık sesliyse yüksek sesli olabilir. Bu, sınırı değiştirir mi? @lem:gchn-product-bound sonucunu $N_i = N$ ve $Q_i = \mathcal{N}(0, P + N)$ ile kullanın. @eq:gchn-mean-ratio gereğince sağ taraf $nC + \frac{\log e}2 \cdot \frac{a - nP}{P + N}$'dir; burada $a$, @eq:gchn-mean-power eşitsizliğinin sol tarafıdır. Demek ki $(1 - e) \log M - 1 \le nC$, yani
$$ e \ge 1 - \frac CR - \frac1{nR} . $$ {#eq:gchn-weak}
Bu, Bölüm 8'deki zayıf karşıttır (@thm:cnvs-weak-converse) ve $C$'nin üstündeki hiçbir oran ulaşılabilir değildir.

Güçlü karşıt geçerli değildir. $0 < \varepsilon < 1$ olmak üzere $\varepsilon$ ortalama hatasına izin verildiğini varsayalım. Yury Polyanskiy tezinde, en iyi oranın o zaman $\frac12 \log \big( 1 + \frac P{(1 - \varepsilon) N} \big)$'ye yakınsadığını gösterir [@polyanskiy2010b]. Bu $C$'den büyüktür. Nedeni şudur. Bazı mesajlar 0 kelimesini alır ve onlardan vazgeçilir, ötekiler onların gücünü paylaşır. @exr:gchn-mean-power sizden böyle bir kod kurmanızı ister.

::: check chk:gchn-converse
1. $P = N = 1$ için bir kodda $n = 10\,000$ ve oran 0.7'dir. Başarısını $\delta = 0.1$ ile sınırlayın.
2. $V$'yi $P = N$ için ve $\frac PN \to 0$ limitinde hesaplayın.
3. @lem:gchn-product-bound içinde bütün kelimeler 0 ve $Q_i = \mathcal{N}(0, N)$ olsun. Sınır ne söyler?
4. @thm:gchn-strong-converse ispatı, *her* kelimenin güç kısıtını sağladığını nerede kullanır?
:::
