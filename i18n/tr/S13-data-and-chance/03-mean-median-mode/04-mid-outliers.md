---
title: Aykırı değerler ve merkezî eğilim ölçüsü seçmek
source: content/S13-data-and-chance/03-mean-median-mode/04-mid-outliers.md
source_hash: "9994a72a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh okula yürüyüş sürelerini 9 gün boyunca ölçüyor: 6, 7, 7, 8, 8, 8, 9, 9 ve 10 dakika. Aritmetik ortalama 8 dakikadır, ortanca da öyle. Son gün bir yol kapalıdır ve yürüyüş 10 yerine 46 dakika sürer. @fig:mid-outlier bu tek günün iki merkezî eğilim ölçüsüne ne yaptığını gösteriyor.

::: figure fig:mid-outlier {fig=s13-mid-outlier width=1}
Minh'in 9 gündeki yürüyüş süreleri. Üstte: aritmetik ortalama ve ortanca ikisi de 8. Altta: son süre 10 yerine 46. Ortanca 8'de kalır, aritmetik ortalama 12'ye çıkar.
:::

## Diğerlerinden uzak değerler

::: definition def:mid-outlier (Aykırı değer) {lean="none: the school name for a data value that lies far from the other values; the book gives a rule for far in Chapter 5"}
Verinin diğer değerlerinden uzakta olan ve bu yüzden geri kalanın örüntüsüne uymayan bir veri değerine **aykırı değer** denir.
:::

46 dakikalık süre bir aykırı değerdir. Bölüm 5'te, bir değerin aykırı değer sayılması için yeterince uzak olup olmadığına karar veren bir kural vereceğiz. Şimdilik bir nokta grafiğine bakarak gözle karar veririz.

Bir aykırı değer, Bölüm 2'de olduğu gibi bir soru sorar. Bu, 4.6 yerine 46 yazılması gibi bir hata olabilir. O zaman onu düzeltiriz. Ya da Minh'in kapalı yolu gibi gerçek olabilir. O zaman onu tutarız ve ne olduğunu söyleriz.

::: proposition prop:mid-outlier (Bir aykırı değer aritmetik ortalamayı oynatır, ortancayı oynatmaz)
Verinin $n \geq 3$ değeri var. En büyük değer $d$ kadar artarsa aritmetik ortalama $\dfrac{d}{n}$ kadar artar ve ortanca değişmez.
:::

::: proof
Verinin toplamı $d$ kadar artar, bu yüzden toplamın $n$'ye bölümü olan aritmetik ortalama $\dfrac{d}{n}$ kadar artar. En büyük değer en büyük olarak kalır, yani son sırada, $n$ numaralı sırada kalır ve diğer değerler sıralarını korur. Ortanca yalnızca ortadaki sıraları kullanır: $n$ tek olduğunda $\dfrac{n + 1}{2}$ numaralı sırayı, $n$ çift olduğunda $\dfrac{n}{2}$ ve $\dfrac{n}{2} + 1$ numaralı sıraları. $n \geq 3$ için bu sıraların hepsi $n$'den küçüktür. Böylece ortanca daha önceki değerleri kullanır ve değişmez.
:::

Minh için $n = 9$ ve $d = 46 - 10 = 36$. Aritmetik ortalama $36 \div 9 = 4$ kadar artar, 8'den 12'ye çıkar. Ortanca 8'de kalır. Ortancanın aykırı değerlere karşı dirençli olduğunu, aritmetik ortalamanın ise dirençli olmadığını söyleriz.

::: example ex:mid-not-outlier (Örnek olmayan bir durum: bir kuyruktaki en büyük değer)
Bölümün başındaki harçlıklarda 25, ilk dokuz miktarın en büyüğüdür. Ama 20'den yalnızca 5 fazladır ve 5 ile 25 arasındaki değerler eşit biçimde dağılmıştır. 25 değeri örüntüye uyar, bu yüzden aykırı değer değildir. 120 değeri ise aykırı değerdir.
:::

## Biçim ve merkez

Simetrik verilerde aritmetik ortalama ve ortanca birbirine uyar.

::: proposition prop:mid-symmetric (Simetrik verinin aritmetik ortalaması)
Veri $c$ değerine göre simetrikse aritmetik ortalaması $c$'dir.
:::

::: proof
Her $d > 0$ sayısı için $c - d$ ve $c + d$ değerlerinin sıklığı aynıdır, buna $f$ deyin. Bu $2 \times f$ değer birlikte $f \times (c - d) + f \times (c + d) = 2 \times f \times c$ eder, sanki her biri $c$ imiş gibi. $c$'ye eşit olan değerler zaten $c$'dir. Böylece verinin $n$ değerinin toplamı $n \times c$ olur ve aritmetik ortalama $n \times c \div n = c$ olur.
:::

Bir alıştırmada simetrik verinin ortancasının da $c$ olduğunu göstereceksiniz. Çarpık verilerde aritmetik ortalama ile ortanca birbirinden ayrılır, bunu @fig:mid-shapes gösteriyor. Sağdaki bir kuyruğun birkaç büyük değeri, bir aykırı değer gibi aritmetik ortalamayı sağa çeker. Ortanca onları izlemez. Bu yüzden sağa çarpık verilerde aritmetik ortalama genellikle ortancadan büyüktür.

::: figure fig:mid-shapes {fig=s13-mid-shapes width=1}
Üç biçim için aritmetik ortalama ve ortanca. (a) Simetrik: ikisi de 5. (b) Sağa çarpık: 3.55 olan aritmetik ortalama, 3 olan ortancanın sağındadır. (c) Sola çarpık: 6.45 olan aritmetik ortalama, 7 olan ortancanın solundadır.
:::

## Merkezî eğilim ölçüsü seçmek

Her ölçü farklı bir soruyu cevaplar.

- Aritmetik ortalama şunu cevaplar: toplam eşit paylaşılsaydı herkese ne kadar düşerdi? Toplamın önemli olduğu ve verinin aykırı değeri ve uzun bir kuyruğu olmadığı durumlarda kullanın.
- Ortanca şunu cevaplar: grubun ortadaki üyesinde ne kadar vardır? Ev fiyatları ya da harçlıklar gibi çarpık verilerde ve aykırı değeri olan verilerde kullanın.
- Tepe değer şunu cevaplar: hangi değer en sık görülür? Nitel verilerde ve bir dükkândaki ayakkabı numaraları gibi en yaygın değerin önemli olduğu durumlarda kullanın.

::: example ex:mid-choose (Harçlıklar için seçim)
Bölümün başındaki harçlıkları hangi merkezî eğilim ölçüsü en iyi anlatır?

Adım 1. @fig:mid-opening içindeki biçime bakın. Dokuz değer 5 ile 25 arasındadır ve bir değer, 120, aykırı değerdir.

Adım 2. 25 olan aritmetik ortalamayı aykırı değer yukarı çeker. On öğrenciden dokuzu 25'ten azını alır.

Adım 3. 15 olan ortancanın her iki yanında beşer öğrenci vardır. Sıradan bir öğrenciyi anlatır, bu yüzden ortancayı seçeriz. Aritmetik ortalamayı da verebilir ve bir öğrencinin diğerlerinden çok daha fazla aldığını söyleyebiliriz.
:::

::: pitfall pit:mid-mean-skewed (Çarpık verinin aritmetik ortalamasını olağan değer sanmak)
Bir gazete şöyle yazar: “Bu sokaktaki bir dairenin aritmetik ortalama fiyatı 900 000 madenî paradır.” Çoğu daire yaklaşık 300 000 madenî paradır ama iki büyük daire birkaç milyona satılır. Aritmetik ortalama doğrudur ama okur onu olağan bir dairenin fiyatı sanır. Çarpık verilerde ortancayı verin ya da ikisini birden verin.
:::

::: check chk:mid-outliers
1. Veri 4, 5, 5, 6, 30. Aritmetik ortalamayı ve ortancayı bulun. Hangi değer aykırı değerdir?
2. 1\. soruda 30, 3 yerine yazılmış bir hatadır. Düzeltmeden sonra aritmetik ortalamayı ve ortancayı bulun.
3. Bir veri 7'ye göre simetriktir ve 11 değeri vardır. Aritmetik ortalaması nedir?
4. Bir şehirdeki ailelerin gelirleri için hangi merkezî eğilim ölçüsünü kullanırdınız? Neden?
:::
