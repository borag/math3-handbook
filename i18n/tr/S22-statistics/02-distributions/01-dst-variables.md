---
title: "Değişkenler ve dağılımları"
source: content/S22-statistics/02-distributions/01-dst-variables.md
source_hash: "5109c5df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

25 öğrencilik bir sınıf kısa bir form dolduruyor. Her öğrenci okula nasıl gittiğini, kardeş sayısını ve santimetre cinsinden boyunu yazıyor. Bunların her biri bir değişkendir: her üye için kaydettiğimiz ve üyeden üyeye değişebilen bir özelliktir. S13'te iki tür veri tanıdık. Okula gidiş biçimi [[categorical-data|nitel]] bir veridir: değerleri “otobüs” ya da “yürüyerek” gibi adlardır. Kardeş sayısı ve boy [[numerical-data|nicel]] verilerdir: değerleri sayılardır ve bu sayılarla işlem yapmak anlamlıdır.

Nicel değişkenler de iki türdür. Kardeş sayısı bir sayımdır ve yalnızca doğal sayı değerleri alır. Boy ise bir ölçümdür: bir aralıktaki her değeri alabilir ve onu yalnızca cetvelimizin çizgileri olduğu için yuvarlarız. Bu fark, değerleri bir tablo ya da resim için nasıl gruplayacağımızı belirler.

## Dağılım

::: definition def:dst-distribution (Dağılım)
Bir veri listesindeki bir değişkenin **dağılım**ı, hangi değerlerin ortaya çıktığını ve ne sıklıkla çıktığını söyler. Nitel bir değişken ya da az değerli bir sayım için dağılım, her değerin bağıl sıklığıyla verilir. Bir ölçüm için dağılım, bir gruplamanın her grubunun bağıl sıklığıyla verilir.
:::

Bir değerin bağıl sıklığının, sıklığının $n$ üye sayısına bölünmesiyle bulunduğunu hatırlayın. Yüzde olarak bu sayının 100 katıdır.

::: example ex:dst-geyser-table (Gayzerin bekleme süreleri)
Old Faithful'ın 299 bekleme süresi [@azzalini1990] ölçümlerdir, bu yüzden onları 10 dakikalık gruplara ayırırız. Her grup sol ucunu içerir, sağ ucunu içermez.

| Dakika | 40 ile 50 | 50 ile 60 | 60 ile 70 | 70 ile 80 | 80 ile 90 | 90 ile 100 | 100 ile 110 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sıklık | 16 | 60 | 32 | 81 | 90 | 19 | 1 |
| Yüzde | 5.4 | 20.1 | 10.7 | 27.1 | 30.1 | 6.4 | 0.3 |

Sıklıkların toplamı 299 eder. Her yüzde bir ondalık basamağa yuvarlandığı için yüzdelerin toplamı 100 değil, 100.1 olur.
:::

::: proposition prop:dst-relative-sum (Bağıl sıklıkların toplamı 1'dir)
$n$ üyeli bir liste, birbiriyle kesişmeyen ve birlikte her üyeyi içeren $1, \ldots, k$ gruplarına ayrılsın ve sıklıkları $f_1, \ldots, f_k$ olsun. O zaman bağıl sıklıklar şunu sağlar:
$$ \sum_{j=1}^{k} \frac{f_j}{n} = 1 . $$
:::

::: proof
Her üye tek bir grupta bulunur, bu yüzden tek bir sıklıkta sayılır. Böylece $f_1 + \cdots + f_k = n$ olur. Ortak çarpan kuralına (@prop:sig-factor) göre $\sum_j \frac{f_j}{n} = \frac{1}{n} \sum_j f_j = \frac{n}{n} = 1$.
:::

Yüzde olarak toplam 100'dür. Örnekteki gibi toplamı 99.9 ya da 100.1 eden bir tablo yanlış değildir. Değerleri yuvarlanmıştır. Ama yüzdelerinin toplamı 130 eden bir tabloda gruplar kesişiyordur ya da bazı üyeler iki kez sayılmıştır.

::: pitfall pit:dst-overlap (Sınıflar kesişmemelidir)
“40 ile 50” ve “50 ile 60” gibi gruplar 50 ucunu paylaşır. Tam 50 dakikalık bir bekleme süresinin hangi gruba gireceğini söyleyin ve her grup için aynı kuralı kullanın. Yoksa bazı değerler iki kez sayılır ya da hiç sayılmaz.
:::

Nitel bir değişkenin değerlerinin bir sayı doğrusu üzerinde sırası yoktur. Dağılımını sütun grafiğiyle gösteririz. Bu grafikte sütunların sırasının ve genişliğinin bir anlamı yoktur. Nicel bir değişken histogramla gösterilir. Histogramın sütunları bir sayı doğrusu üzerinde durur ve birbirine değer. Sonraki kısım, her sütunun alanını anlamlı kılar.

::: check chk:dst-variables
1. Her değişken nitel mi, bir sayım mı, yoksa bir ölçüm mü: bir arabanın rengi, bir maçtaki gol sayısı, bir elmanın kütlesi?
2. 40 haneyle yapılan bir ankette 6 hanenin arabası yok, 22 hanenin bir arabası var, 12 hanenin iki ya da daha fazla arabası var. Bağıl sıklıkları verin ve toplamlarının 1 ettiğini kontrol edin.
3. Yüzdelerinin toplamı 112 eden bir tablo var. Buna yol açabilecek bir hatayı söyleyin.
:::
