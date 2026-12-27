---
title: Histogramlar
source: content/S13-data-and-chance/02-dot-plots-histograms/04-dph-histograms.md
source_hash: "535ed2a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo'nun Kısım 3'teki gruplandırılmış sıklık tablosunda 8 aralık ve 8 sıklık var. Tabloyu tek bakışta görmek için her aralığın üzerine, sıklığı kadar yüksek bir sütun çiziyor. Böylece bölümün başında @fig:dph-opening içinde gösterilen resim çıkar. Sütunlar birbirine değer, çünkü aralıklar birbirine değer: 145'ten 150'nin altına kadar olan aralık, sonraki aralığın başladığı yerde biter.

## Histogram çizmek

::: definition def:dph-histogram (Histogram) {lean="none: the school name for the picture of a grouped frequency table, drawn as touching bars on a number line"}
Aralıklarının genişliği eşit olan bir gruplandırılmış sıklık tablosunun **histogram**ı, bir sayı doğrusu üzerindeki bir resimdir. Her grup aralığının üzerinde, genişliği o aralık kadar, yüksekliği o aralığın sıklığı kadar olan bir sütun durur. Komşu sütunlar birbirine değer, aralarında boşluk kalmaz.
:::

Histogram bir sütun grafiğine benzer ama iki bakımdan ondan farklıdır. Yatay eksen, verinin değerlerini sırayla gösteren bir sayı doğrusudur. Ayrıca sütunlar birbirine değer, çünkü doğruda aralıklar arasında boşluk yoktur. Sıklığı 0 olan bir aralık verideki bir boşluktur ve doğru üzerinde boş bir yer olarak görünür.

::: example ex:dph-read (Bir histogramı okumak)
@fig:dph-opening içindeki histogramı okuyun. Kaç öğrenci 145 cm'den kısadır? Sınıfın kaçta kaçı en az 155 cm boyundadır?

Adım 1. 145 cm'den kısa olmak, 135'ten 140'ın altına kadar ve 140'tan 145'in altına kadar olan aralıkları kapsar. Bu, $2 + 3 = 5$ öğrencidir.

Adım 2. En az 155 cm olmak, son dört aralığı kapsar: $4 + 3 + 2 + 1 = 10$ öğrenci. Bu, sınıfın $\dfrac{10}{30} = \dfrac{1}{3}$'idir.

Adım 3. Kaç öğrencinin 152 cm'den kısa olduğunu söyleyemeyiz. 152 değeri bir aralığın içinde kalır ve histogram aralığın içindeki boyları göstermez.
:::

::: example ex:dph-not-histogram (Örnek olmayan bir durum: kategoriler için sütun grafiği)
Bölüm 1'deki sütun grafiği, öğrencilerin okula nasıl geldiğini gösterir: yürüyerek, otobüsle, bisikletle ve arabayla. Sütunları birbirinden ayrı durur ve onları istediğimiz sıraya koyabiliriz. Bu bir histogram değildir. Veri kategorik veridir, bu yüzden sayı doğrusu da aralık da yoktur. Histogram yalnızca nicel veri içindir.
:::

## Sütunların alanları

Göz bir sütunu yalnızca yüksekliğiyle değil, alanıyla da okur. Genişlikler eşitse bunun bir zararı olmaz.

::: proposition prop:dph-area (Alanlar sıklıklarla orantılıdır)
Hepsinin genişliği $w$ olan $K$ aralıklı ve sıklıkları $f_1, f_2, \ldots, f_K$ olan bir histogramda, $i$ numaralı sütunun alanı $w \times f_i$ olur. Yani iki sütunun alanlarının oranı, sıklıklarının oranıdır ve sütunların toplam alanı $w \times n$ olur. Burada $n$, veri değerlerinin sayısıdır.
:::

::: proof
$i$ numaralı sütun, genişliği $w$ ve yüksekliği $f_i$ olan bir dikdörtgendir, bu yüzden alanı $w \times f_i$ olur. İki sütun için $\dfrac{w \times f_i}{w \times f_j} = \dfrac{f_i}{f_j}$ olur, çünkü ortak çarpan $w$ sadeleşir. Toplam alan $w \times f_1 + w \times f_2 + \cdots + w \times f_K = w \times (f_1 + f_2 + \cdots + f_K)$ olur. Kısım 3'e göre her değer tam olarak bir aralığa düşer, bu yüzden sıklıkların toplamı $n$ olur. Toplam alan $w \times n$ olur.
:::

Demek ki bazı aralıklardaki verilerin bütün verilere oranı, bu aralıkların alanının toplam alana oranına eşittir. @fig:dph-opening içinde 145 ile 155 cm arasındaki sütunlar alanın $\dfrac{7 + 8}{30} = \dfrac{1}{2}$'ini kaplar, yani sınıfın yarısı bu aralıktadır.

## Genişliği seçmek

Genişlik resmi değiştirir. @fig:dph-widths aynı 30 boyu üç kez çiziyor.

::: figure fig:dph-widths {fig=s13-dph-widths width=1}
Aynı 30 boy, üç farklı genişlikle. (a) 2 cm: sütunlar inip çıkar ve biçim zor görülür. (b) 5 cm: biçim görünür, tek bir tepe vardır. (c) 20 cm: 2, 22 ve 6 değerli üç sütun vardır ve biçim kaybolur.
:::

2 cm ile sütunların çoğunda 0, 1, 2 ya da 3 öğrenci olur ve verinin küçük rastlantıları resmi belirler. 20 cm ile öğrencilerin neredeyse hepsi tek sütuna düşer ve çok az şey öğreniriz. 5 cm genişliği ikisinin arasında durur. En iyi genişliği veren bir kural yoktur. İki ya da üç genişlik deneyin ve biçimi en iyi gösteren genişliği seçin.

## Genişliği eşit olmayan aralıklar

Bazen aralıkların genişlikleri farklıdır. Bir müze, bir sabah gelen 40 ziyaretçisini yaşa göre sayıyor. 0'dan 10'un altına kadar 8, 10'dan 20'nin altına kadar 10 ziyaretçi var. 20'den 30'un altına kadar 7, 30'dan 60'ın altına kadar 15 ziyaretçi var. @fig:dph-unequal (a) içinde her sütunun yüksekliği kendi sıklığıdır. 30 ile 60 arasındaki geniş sütun, diğerlerinden çok daha büyük görünür. Oysa o sütun 30 yılı kapsar, yani diğerlerinin üç katı genişliktedir.

::: figure fig:dph-unequal {fig=s13-dph-unequal width=1}
40 müze ziyaretçisinin yaşları. (a) Yanlış: yükseklik sıklıktır ve geniş sütun gereğinden çok büyük görünür. (b) Doğru: yükseklik bir yaşa düşen sıklıktır, bu yüzden her sütunun alanı kendi sıklığıdır.
:::

@prop:dph-area ile gösterildiği gibi göz alanları karşılaştırır. Bu yüzden her sütunun alanını kendi sıklığına eşit yaparız: yükseklik, sıklığın genişliğe bölünmesiyle bulunur. Bu yükseklik bir [[rate|birimli orandır]]: bir yaşa düşen ziyaretçi sayısı. Dört aralık için bu değerler $\dfrac{8}{10} = 0.8$, $\dfrac{10}{10} = 1$, $\dfrac{7}{10} = 0.7$ ve $\dfrac{15}{30} = 0.5$ olur. @fig:dph-unequal (b) içinde son sütun en alçaktır. 30 ile 60 yaş arasında, bir yaşa düşen ziyaretçi sayısı diğer gruplardakinden azdı.

::: pitfall pit:dph-unequal (Yüksekliği sıklık olarak çizilen eşit olmayan genişlikler)
Genişlikler eşit değilse ve yükseklikler sıklıksa, geniş sütunlar gereğinden büyük görünür. Her sıklığı kendi aralığının genişliğine bölün ve bunu yükseklik olarak kullanın. O zaman her alan bir sıklık olur ve resim yanıltmaz. Genişlikler eşitken bütün yükseklikler aynı sayıya bölünür ve biçim değişmez.
:::

::: check chk:dph-histograms
1. @fig:dph-opening içindeki histogramı kullanın. Boyu en az 150 cm olup 160 cm'den kısa olan kaç öğrenci var?
2. Bir histogramın sütunları neden birbirine değer?
3. Bir histogramın aralıklarının genişliği 10 ve sıklıkları 3, 9, 6 ve 2'dir. Sütunların toplam alanı kaçtır?
4. 20'den 50'nin altına kadar olan bir aralıkta 12 değer var. Her sütunun alanı kendi sıklığı olduğuna göre bu sütun ne kadar yüksektir?
:::
