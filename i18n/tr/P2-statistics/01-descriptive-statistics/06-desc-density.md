---
title: Histogramlar ve çekirdek yoğunluk kestirimleri
source: content/P2-statistics/01-descriptive-statistics/06-desc-density.md
source_hash: "8c63edfc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$'nin bir $f$ yoğunluğu olduğunda, $f$'nin grafiği $F$'nin grafiğinden daha fazlasını gösterir: değerlerin nerede yığıldığını, bir tepe mi iki tepe mi olduğunu, kuyrukların ne kadar hızlı düştüğünü. Ampirik dağılım fonksiyonunun yoğunluğu yoktur, bu yüzden onu düzleştirmemiz gerekir. Bu kısım iki yaygın yolu inceliyor: histogram ve çekirdek yoğunluk kestirimi. Her birinde düzleştirme miktarını belirleyen tek bir sayı vardır ve her biri yanlılık ile varyans arasında bir ödünleşim kurar.

## Kestirim olarak histogram

S13'teki histogram, değerleri eşit genişlikteki grup aralıklarında sayar. Onu $f$'nin bir kestirimi yapmak için sayıyı $n$'ye ve $h$ aralık genişliğine bölün. Grup aralıkları, $j$ tam sayıları için $B_j = (a + (j-1)h, \, a + jh]$ aralıkları olsun ve $N_j$, $B_j$ içindeki örneklem değerlerinin sayısı olsun. Histogram kestirimi şudur:
$$ \hat{f}(x) = \frac{N_j}{nh} \quad \text{şu değerler için: } x \in B_j . $$
Bu, toplam alanı $\sum_j h \frac{N_j}{nh} = 1$ olan bir basamak fonksiyonudur, yani bir yoğunluktur.

$x$'i $B_j$ grup aralığında sabitleyin ve $p_j = F(a + jh) - F(a + (j-1)h)$ bu aralığın olasılığı olsun. @prop:desc-ecdf-moments önermesinde olduğu gibi $N_j$ sayısı $n$ ve $p_j$ parametreli binom dağılımına sahiptir. Böylece
$$ \mathbb{E}[\hat{f}(x)] = \frac{p_j}{h}, \qquad \operatorname{Var}(\hat{f}(x)) = \frac{p_j (1 - p_j)}{n h^2} . $$
$\frac{p_j}{h}$ ortalaması, $f$'nin grup aralığı üzerindeki ortalamasıdır, $f(x)$ değildir. $f$'nin sınırlı bir türevi varsa, bu ortalama $f(x)$'ten en çok $h \sup \lvert f' \rvert$ kadar farklıdır. Küçük bir $h$ için $p_j \approx f(x) h$ olur ve varyans yaklaşık $\frac{f(x)}{nh}$'dir.

İki hata zıt yönlere çeker. Dar bir grup aralığının yanlılığı küçüktür ama içinde az değer vardır, bu yüzden yükseklikler aralıktan aralığa sıçrar. Geniş bir grup aralığında çok değer vardır ama yanlılık büyüktür, bu yüzden tepeler yassılaşır. Hata kareler ortalaması yaklaşık $C_1 h^2 + \frac{C_2}{nh}$'dir ve $h$, $n^{-1/3}$ mertebesinde olduğunda en küçük olur. @fig:desc-histogram-bins içindeki resim üç durumu tek bir simüle örneklem üzerinde gösteriyor.

::: figure fig:desc-histogram-bins {fig=p2-desc-histogram-bins width=1}
İki normal dağılımın karışımından alınmış 200 değerlik tek bir simüle örneklemin üç histogramı. Ağırlıklar, ortalaması 0 olana 0.6 ve ortalaması 2 olana 0.4'tür; iki dağılımın da standart sapması 0.5'tir. Gerçek yoğunluk kesikli çizgiyle gösterilmiştir. (a) 0.1 aralık genişliği gürültülü bir resim verir. (b) 0.5 aralık genişliği iki tepeyi de gösterir. (c) 2 aralık genişliği iki tepeyi gizler.
:::

Histogramın iki kusuru daha vardır. Değeri grup aralıklarının başlangıcı $a$'ya bağlıdır ve $a$'yı $\frac{h}{2}$ kadar kaydırmak biçimi değiştirebilir. Basamakları, $f$'nin sıçramadığı yerlerde kestirime sıçramalar koyar.

## Çekirdek yoğunluk kestirimleri

Çekirdek kestirimi, her veri değerine küçük, pürüzsüz bir tümsek koyar ve tümsekleri toplar. Tümsek, bir $h$ genişliğiyle ölçeklenmiş bir $K$ yoğunluğudur; $K$'ye çekirdek denir.

::: definition def:desc-kde (Çekirdek yoğunluk kestirimi)
$K$, $\mathbb{R}$ üzerinde bir olasılık yoğunluğu ve $h > 0$ olsun. Şu fonksiyona $X_1, \ldots, X_n$ örnekleminin $K$ çekirdeği ve $h$ **bant genişliği** (bandwidth) ile **çekirdek yoğunluk kestirimi** (kernel density estimate) denir:
$$ \hat{f}_h(x) = \frac{1}{nh} \sum_{i=1}^n K\Bigl( \frac{x - X_i}{h} \Bigr) , \qquad x \in \mathbb{R} . $$
:::

::: lean def:desc-kde
:::

Olağan çekirdek, standart normal yoğunluk $K(u) = \frac{1}{\sqrt{2\pi}} e^{-u^2/2}$'dir. O zaman her tümsek, ortalaması $X_i$ ve standart sapması $h$ olan bir normal yoğunluktur ve kestirim bunların ortalamasıdır. Murray Rosenblatt ve Emanuel Parzen bu kestirimleri ortaya koydu ve ilk özelliklerini ispatladı [@rosenblatt1956; @parzen1962].

::: proposition prop:desc-kde-density (Çekirdek kestirimi bir yoğunluktur)
$\hat{f}_h$ fonksiyonu her örneklem için bir olasılık yoğunluğudur. $X_i$'lerin $f$ yoğunluğu varsa, her $x$ için
$$ \mathbb{E}[\hat{f}_h(x)] = \int_{\mathbb{R}} K(u) \, f(x - hu) \, du . $$
:::

::: proof
Her terim en az 0'dır, bu yüzden $\hat{f}_h \ge 0$. Tek bir terim için $u = \frac{x - X_i}{h}$, $dx = h \, du$ değişken değiştirmesi $\int \frac1h K(\frac{x - X_i}{h}) \, dx = \int K(u) \, du = 1$ verir. Böyle $n$ integralin ortalaması 1'dir. Beklenen değer için, bütün terimlerin dağılımı aynıdır, bu yüzden
$$ \mathbb{E}[\hat{f}_h(x)] = \frac1h \int K\Bigl(\frac{x - y}{h}\Bigr) f(y) \, dy = \int K(u) \, f(x - hu) \, du , $$
burada $y = x - hu$ değişken değiştirmesi kullanılmıştır.
:::

::: lean prop:desc-kde-density
:::

Beklenen değer, $f$'nin $x$ yakınındaki, yaklaşık $h$ genişliğindeki bir pencere üzerinde ağırlıklı ortalamasıdır. Dolayısıyla çekirdek kestiriminde de histogramdaki ödünleşim vardır. $K$ simetrik olsun ve normal çekirdekte olduğu gibi $\int u^2 K(u) \, du = 1$ olsun; $f$'nin de sınırlı bir ikinci türevi olsun. $f(x - hu)$'nun ikinci mertebeye kadar Taylor açılımı yaklaşık $\frac{h^2}{2} f''(x)$ kadar bir yanlılık verir; birinci mertebe terimi, $K$ simetrik olduğu için sadeleşir. Varyans yaklaşık $\frac{f(x)}{nh} \int K^2$'dir. Hata kareler ortalaması yaklaşık $C_1 h^4 + \frac{C_2}{nh}$'dir ve $h$, $n^{-1/5}$ mertebesinde olduğunda en küçük olur.

## Bant genişliğini seçmek

$n^{-1/5}$'in önündeki en iyi sabit, bilmediğimiz $f''$'ye bağlıdır. Bir pratik kural, onu standart sapması $\sigma$ olan normal bir $f$ için hesaplar. Normal çekirdek için sonuç $h = (\frac43)^{1/5} \sigma n^{-1/5} \approx 1.06 \, \sigma n^{-1/5}$'tir. Bernard Silverman, uçlardaki değerlere karşı da koruyan daha küçük bir sürüm önerdi [@silverman1986]:
$$ h = 0.9 \, \min\Bigl( s, \frac{Q_3 - Q_1}{1.34} \Bigr) \, n^{-1/5} . $$
Kural, tek tepeli bir dağılım için iyi bir başlangıçtır. İki tepeli bir dağılım için fazla düzleştirir ve değerin yarısını ve iki katını denemek akıllıcadır.

::: algorithm alg:desc-kde (Çekirdek yoğunluk kestirimi)
Girdi: $x_1, \ldots, x_n$ verisi, bir $h > 0$ bant genişliği ve $z_1, \ldots, z_m$ noktalarından oluşan bir ızgara. Çıktı: $\hat{f}_h$'nin ızgara noktalarındaki değerleri.

1. $h$ verilmemişse $s$'yi ve çeyrekleri hesaplayın ve $h$'yi Silverman değeri yapın.
2. Her $z$ ızgara noktası için $S = 0$ olsun.
3. Her $x_i$ veri değeri için $u = \frac{z - x_i}{h}$ olsun ve $\frac{1}{\sqrt{2\pi}} e^{-u^2/2}$ değerini $S$'ye ekleyin.
4. $\hat{f}_h(z) = \frac{S}{nh}$ değerini döndürün.
:::

```go file=examples/P2/describe/describe.go region=kde
sum := 0.0
for _, xi := range xs {
    u := (x - xi) / h
    sum += math.Exp(-u*u/2) / math.Sqrt(2*math.Pi)
}
return sum / (float64(len(xs)) * h)
```

::: example ex:desc-kde-sleep (Uyku verilerinin çekirdek kestirimi)
Uyku verileri için $s = 1.23$ ve doğrusal çeyrekler 1.05 ile 1.7'dir, bu yüzden $\frac{Q_3 - Q_1}{1.34} = 0.485$. Minimum 0.485'tir ve $h = 0.9 \cdot 0.485 \cdot 10^{-1/5} = 0.28$ olur. @fig:desc-kde içindeki resim, her birinin yüksekliği $\frac{1}{10 \cdot 0.28 \sqrt{2\pi}} = 0.14$ olan on tümseği ve toplamlarını gösteriyor. Kestirimin, altı değerin yığıldığı 1.3 yakınında yüksek bir tepesi ve 4.6'da küçük, ayrı bir tümseği vardır.
:::

::: figure fig:desc-kde {fig=p2-desc-kde width=1}
(a) Uyku verilerinin normal çekirdek ve $h = 0.28$ ile çekirdek kestirimi: ince çizgiyle on tümsek ve onların toplamı olan kestirim. (b) @fig:desc-histogram-bins içindeki örneklemin 0.09 (ince), 0.34 (kalın) ve 1.4 (noktalı-kesikli) bant genişlikleriyle çekirdek kestirimleri. Ortadaki, Silverman değeridir; gerçek yoğunluk kesikli çizgiyle gösterilmiştir.
:::

::: pitfall pit:desc-kde-support (Olası değerlerin dışındaki kütle)
Bekleme süreleri pozitiftir, ama 0'a yakın bir değerdeki normal çekirdek 0'ın altına bir miktar kütle koyar. O zaman kestirim 0 yakınında fazla düşük, $f$'nin 0 olduğu yerde ise pozitif olur. Sınırlı veriler için bir dönüşümün yoğunluğunu kestirin, örneğin pozitif $X$ için $\ln X$'inkini, sonra geri dönüştürün.
:::

::: check chk:desc-density
1. 500 değerlik bir histogramda genişliği 0.2 olan bir grup aralığında 40 değer var. Kestirimin o aralık üzerindeki yüksekliğini bulun.
2. $s = 2$ ve $Q_3 - Q_1 = 2.7$ olan $n = 1000$ normal değer için Silverman bant genişliğini bulun.
3. @fig:desc-kde (a) içindeki çekirdek kestirimi on tümsek içerdiği hâlde toplam alanı neden 1'dir?
:::
