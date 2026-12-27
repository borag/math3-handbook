---
title: Tepe değer ve üç merkezî eğilim ölçüsü
source: content/S13-data-and-chance/03-mean-median-mode/03-mid-mode.md
source_hash: "b79378b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul dükkânı tişörtleri S, M, L ve XL bedenlerinde satıyor. Geçen ay S bedeninden 12, M bedeninden 31, L bedeninden 20 ve XL bedeninden 7 tane sattı. Dükkân sahibi yeni tişört siparişi vermek için en çok satan bedeni bilmek istiyor. Bedenler kategori olduğu için ortalama bedenin bir anlamı yoktur. Cevap M'dir, yani sıklığı en büyük olan bedendir.

## En sık görülen değer

::: definition def:mid-mode (Tepe değer ve merkezî eğilim ölçüsü) {lean="none: the school names for a value of greatest frequency in data, and for the mean, the median and the mode as one-number summaries of where the data lie"}
Bir veri kümesinin **tepe değer**i, sıklığı en büyük olan değerdir. İki ya da daha fazla değer en büyük sıklığı paylaşıyorsa verinin birden fazla tepe değeri olabilir. Aritmetik ortalama, ortanca ve tepe değerin her birine **merkezî eğilim ölçüsü** denir: verinin ortasının nerede olduğunu söyleyen tek bir sayı.
:::

Tepe değer hem kategorik veriler hem de nicel veriler için kullanılabilir. Aritmetik ortalama ve ortanca ise yalnızca nicel veriler için kullanılabilir, çünkü değerleri toplar ya da sıralar. @fig:mid-table içindeki gollerde tepe değer 6 maçla 1 goldür. Bölümün başındaki harçlıklarda tepe değer 10'dur.

::: example ex:mid-two-modes (İki tepe değer)
9 öğrencinin ayakkabı numaraları 35, 36, 36, 37, 38, 38, 39, 40, 41'dir. 36 ve 38 değerlerinin ikisinin de sıklığı 2'dir ve hiçbir değerin sıklığı bundan büyük değildir. Bu yüzden verinin iki tepe değeri vardır: 36 ve 38.
:::

::: example ex:mid-no-mode (Örnek olmayan bir durum: hiçbir şey söylemeyen bir tepe değer)
5 öğrencinin boyları 141, 147, 150, 153 ve 160 cm'dir. Her değerin sıklığı 1'dir, bu yüzden tanıma göre her değer bir tepe değerdir. Her değerin tepe değer olduğu bir durum, verinin ortası hakkında hiçbir şey söylemez. Birbirine eşit değerleri az olan veriler için ortancayı ya da aritmetik ortalamayı kullanın.
:::

## Bütün değerleri kaydırmak

Eren'in sınıfı bir sınava girdi ve öğretmen her öğrencinin notuna 3 puan ekliyor. Merkezî eğilimin üç ölçüsüne ne olur? @fig:mid-shift küçük bir veriyi önce ve sonra gösteriyor: bütün nokta grafiği 3 birim sağa kayar.

::: figure fig:mid-shift {fig=s13-mid-shift width=0.85}
2, 3, 3, 4, 6 verisi ve her değerine 3 eklenmiş aynı veri. Nokta grafiği 3 birim sağa kayar, aritmetik ortalama da 3.6'dan 6.6'ya kayar.
:::

::: proposition prop:mid-shift (Her değere bir sayı eklemek)
Veri değerlerinin her birine aynı $k$ sayısı eklendiğinde aritmetik ortalama, ortanca ve her tepe değer $k$ kadar artar.
:::

::: proof
Veri $x_1, x_2, \ldots, x_n$ olsun. Yeni toplam $(x_1 + k) + (x_2 + k) + \cdots + (x_n + k) = (x_1 + x_2 + \cdots + x_n) + n \times k$ olur. $n$'ye bölelim: yeni aritmetik ortalama, eski aritmetik ortalamaya $k$ eklenmiş hâlidir. $k$ eklemek değerlerin sırasını değiştirmez, çünkü $x_i \leq x_j$ olması ile $x_i + k \leq x_j + k$ olması aynı şeydir. Bu yüzden ortadaki sıralarda bulunan değerler, eski değerlere $k$ eklenmiş hâlidir. Ortanca da böyledir, iki değerin aritmetik ortalaması olduğunda da. Son olarak, $x + k$ değeri yeni veride, $x$ değerinin eski veride görüldüğü kadar sık görülür. Bu yüzden sıklığı en büyük olan değerler de $k$ kadar kayar.
:::

Aynı türden bir ispat, her değeri pozitif bir $k$ sayısıyla çarpmanın aritmetik ortalamayı, ortancayı ve her tepe değeri $k$ ile çarptığını gösterir. Örneğin lira cinsinden bütün fiyatlar $\%10$ artarsa hepsi 1.1 ile çarpılır. Aritmetik ortalama ve ortanca da 1.1 ile çarpılır.

::: example ex:mid-bonus (Kuralı kullanmak)
Bir sınavın notlarının aritmetik ortalaması 61, ortancası 58 ve tepe değeri 55'tir. Her öğrenci 3 puan ek alıyor. Veriye bakmadan yeni merkezî eğilim ölçülerini bulun.

Adım 1. Ek puan her değere $k = 3$ ekler.

Adım 2. @prop:mid-shift uyarınca yeni aritmetik ortalama $61 + 3 = 64$, yeni ortanca $58 + 3 = 61$ ve yeni tepe değer $55 + 3 = 58$ olur.
:::

::: pitfall pit:mid-mode-frequency (Tepe değer bir değerdir, sıklık değil)
Minh şöyle diyor: “Gollerin tepe değeri 6.” Ama 6, 1 gol atılan maçların sayısıdır, bir gol sayısı değildir. Tepe değer, yani 1 gol, bir değerdir. Sıklığı olan 6 ise tepe değerin ne kadar sık görüldüğünü söyler.
:::

::: check chk:mid-mode
1. Kırmızı, mavi, kırmızı, yeşil, mavi, kırmızı, sarı renklerinin tepe değerini bulun.
2. 4, 7, 7, 2, 4, 9, 1 verisinin tepe değerlerini bulun.
3. Bu kısımdaki dükkânın beden verisi için neden bir tepe değeri var ama aritmetik ortalaması yok?
4. Bazı sıcaklıkların aritmetik ortalaması 12 derece, ortancası 11 derecedir. Her sıcaklık 5 derece düşüyor. Yeni aritmetik ortalamayı ve ortancayı bulun.
:::
