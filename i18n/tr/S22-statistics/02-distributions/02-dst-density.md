---
title: "Yoğunluk ölçeğinde histogramlar"
source: content/S22-statistics/02-distributions/02-dst-density.md
source_hash: "a43164ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mayıs ile Eylül 1973 arasında New York'taki bir istasyon, her öğleden sonra havadaki ozonu milyarda bir (ppb) birimiyle ölçtü. 116 güne ait ölçümlerimiz var [@chambers1983]. Ölçümlerin çoğu düşüktür ama birkaçı çok daha yüksektir. Bu yüzden veriyi, yoğun olduğu yerde dar gruplara, seyrek olduğu yerde geniş gruplara ayırmak doğaldır. Tabloda 0 ile 20, 20 ile 40, 40 ile 60, 60 ile 100 ve 100 ile 170 grupları kullanılıyor.

| Ozon (ppb) | 0 ile 20 | 20 ile 40 | 40 ile 60 | 60 ile 100 | 100 ile 170 |
| --- | --- | --- | --- | --- | --- |
| Sıklık | 33 | 37 | 15 | 24 | 7 |
| Yüzde | 28.4 | 31.9 | 12.9 | 20.7 | 6.0 |

## Eşit olmayan grupların sorunu

Bu sıklıkları sütunların yüksekliği olarak çizersek @fig:dst-unequal (a) elde edilir. 60 ile 100 arasındaki sütun ilk iki sütunun toplamı kadar büyük görünür ve 100 ile 170 arasındaki sütun 40 ile 60 arasındaki sütundan büyük görünür. Oysa 100'ün üzerinde yalnızca 7 gün vardır ve 40 ile 60 arasında 15 gün vardır. Göz bir sütunu alanına bakarak değerlendirir. Geniş bir grubun değerleri seyrek dağılmış olsa bile alanı büyük olur. S13'te bütün grupların genişliği aynıydı, bu yüzden her sütunun alanı sıklığıyla orantılıydı (@prop:dph-area). Genişlikler eşit değilse bu geçerli olmaz.

::: figure fig:dst-unequal {fig=s22-dst-unequal width=1}
1973'te New York'ta 116 güne ait ozon ölçümleri [@chambers1983]. (a) Sayıların yükseklik olarak çizilmesi geniş grupları fazla büyük gösterir. (b) Yoğunluk ölçeğinde her sütunun alanı onun yüzdesidir. 30 ile 50 ppb arasındaki taralı alan toplamın yaklaşık %22'sidir.
:::

## Yoğunluk ölçeği

Çare, alanlar doğru olacak biçimde yükseklikleri seçmektir.

::: definition def:dst-density (Yoğunluk ölçeği)
Bir histogram **yoğunluk ölçeği**nde çizildiğinde, bir grubun üzerindeki sütunun yüksekliği, grubun bağıl sıklığının grubun genişliğine bölünmesiyle bulunur. Bu yüksekliğe grubun yoğunluğu denir.
:::

Bağıl sıklık yüzde olarak alınırsa yüksekliğin birimi “değişkenin her birimi başına yüzde”dir. Ozon için 60 ile 100 arasındaki grupta günlerin %20.7'si vardır ve genişlik 40 ppb'dir, bu yüzden yüksekliği $20.7 \div 40 \approx 0.52$ yüzde/ppb olur. 0 ile 20 arasındaki grubun yüksekliği $28.4 \div 20 = 1.42$ yüzde/ppb'dir. @fig:dst-unequal (b) beş sütunun hepsini gösteriyor.

::: proposition prop:dst-area (Alan yüzdedir)
Yoğunluk ölçeğinde her sütunun alanı, grubunun bağıl sıklığıdır ve bütün sütunların alanları toplamı 1'dir. Yüzde olarak, alanlar grupların yüzdeleridir ve toplamları %100'dür.
:::

::: proof
Genişliği $w_j$ ve bağıl sıklığı $p_j$ olan bir grubun üzerindeki sütun, tabanı $w_j$ ve yüksekliği $\frac{p_j}{w_j}$ olan bir dikdörtgendir. Alanı $w_j \cdot \frac{p_j}{w_j} = p_j$ olur. Toplam alan $\sum_j p_j$ olur ve bu, @prop:dst-relative-sum gereğince 1'dir.
:::

Böylece yoğunluk ölçeği, gözün değerlendirdiği şeyi gözün önüne koyar. Böyle bir histogramın düşey ekseni sıklıkları ya da yüzdeleri göstermez. Verinin ne kadar kalabalık olduğunu gösterir: eksen boyunca her birime düşen yüzde. Grupların genişliği ne olursa olsun, verinin yoğun bölümleri yüksekte, seyrek bölümleri alçakta durur.

::: pitfall pit:dst-height (Yükseklik bir yüzde değildir)
Yoğunluk ölçeğinde 1.42 yüksekliği, günlerin %1.42'sinin 0 ile 20 arasındaki grupta olduğu anlamına gelmez. O grupta günlerin %28.4'ü vardır. Yüzdeyi bulmak için yüksekliği genişlikle çarpın.
:::

## Yüzdeleri alan olarak okumak

Yoğunluk ölçeğindeki bir histogram, verinin herhangi iki değer arasındaki yüzdesini tahmin etmemizi de sağlar. Değerlerin her grubun içinde eşit dağıldığını varsayarız. O zaman bir sütunun, grubunun bir bölümü üzerindeki kısmı, yüzdeden de aynı payı alır.

::: example ex:dst-between (30 ile 50 arası ozon)
Günlerin yüzde kaçında ozon 30 ile 50 ppb arasındaydı? Aralık, 20 ile 40 arasındaki grubun sağ yarısını ve 40 ile 60 arasındaki grubun sol yarısını kapsar. Tahmin, @fig:dst-unequal (b) içindeki taralı alandır:
$$ \tfrac12 \cdot 31.9\% + \tfrac12 \cdot 12.9\% = 22.4\% . $$
Listenin kendisinde 30 ile 50 arasında 26 ölçüm vardır ve bu da $\frac{26}{116} \approx \%22.4$ eder. Bu uyum şans eseridir. Değerler bir grubun bir ucunda yığılıyorsa tahmin yanlış olabilir.
:::

Veri bir ölçümden geliyorsa birçok kitap yalnızca histogramı çizer ve tablo vermez. O zaman elimizdeki tek şey alanlardır. Bölüm 4 sütunların yerine düzgün bir eğri koyar ve bu eğrinin altındaki alanlar aynı rolü oynar.

::: check chk:dst-density
1. 10 ile 25 arasındaki bir grup verinin %30'unu içeriyor. Yoğunluk ölçeğinde yüksekliği kaçtır?
2. Yoğunluk ölçeğinde 4 ile 6 arasındaki grubun üzerindeki bir sütunun yüksekliği birim başına %7.5'tir. Verinin yüzde kaçı bu gruptadır?
3. Ozon tablosunu kullanarak 80 ppb'den fazla ozonlu günlerin yüzdesini tahmin edin.
:::
