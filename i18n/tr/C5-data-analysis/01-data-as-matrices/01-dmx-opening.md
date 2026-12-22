---
title: "Penguenlerin tablosu"
source: content/C5-data-analysis/01-data-as-matrices/01-dmx-opening.md
source_hash: "f081eaa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

K. B. Gorman ve çalışma arkadaşları, 2007'den 2009'a kadar, Antarktika'daki Palmer İstasyonu yakınındaki üç adada üç türden penguenleri ölçtüler [@gorman2014]. Dosyada 344 kuş vardır. Her kuş için türü, adayı, gaganın uzunluğunu ve derinliğini ve yüzgecin uzunluğunu milimetre cinsinden, vücut kütlesini gram cinsinden, cinsiyeti ve yılı verir. İki kuşun dört ölçümünün hiçbiri yoktur, bu yüzden her biri dört sayılı 342 kuş kalır.

## Veri matrisi

$i$ numaralı kuşun dört sayısını $i$ satırına yazın. Sonuç $342 \times 4$ bir matristir ve @fig:dmx-table onun ilk satırlarını gösterir. Bir satır bir kuş, bir sütun bir değişkendir.

::: figure fig:dmx-table {fig=c5-dmx-table width=0.85}
$342 \times 4$ penguen matrisinin ilk beş satırı. Gölgeli $x_2^{\mathsf T}$ satırı bir kuşun dört ölçümünü tutar. Gölgeli sütun bir değişkeni, yani yüzgeç uzunluğunu, bütün kuşlar için tutar. Dosyadaki dördüncü kuşun ölçümleri eksiktir, bu yüzden bu satırlar dosyanın 1, 2, 3, 5 ve 6 numaralı kuşlarıdır.
:::

C5'te bir [[data-matrix|veri matrisi]]nin $n$ satırı ve $p$ sütunu vardır, yani $X \in \mathbb{R}^{n \times p}$'dir ve $x_{ij}$, $i$ nesnesinin $j$ değişkenidir. $i$ satırı $x_i^{\mathsf T}$'dir, burada $x_i \in \mathbb{R}^{p}$'dir. A1 $N$ ve $d$ yazmıştı; istatistik $n$ ve $p$ yazar, biz de öyle yazarız. Penguenler için $n = 342$ ve $p = 4$'tür.

Verinin ortalaması $\bar{x} = \frac1n \sum_{i} x_i$'dir. [[centred-data|Merkezlenmiş veri]] $X_c = X - \mathbf{1} \bar{x}^{\mathsf T}$, [[sample-covariance|örneklem kovaryans matrisi]] ise şudur:
$$ S = \frac{1}{n - 1} X_c^{\mathsf T} X_c , \qquad s_{jk} = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k) . $$ {#eq:dmx-covariance}
A1, $S$'nin pozitif yarı tanımlı olduğunu (@thm:covariance-psd) ve özvektörlerinin en büyük varyansın doğrultuları olduğunu (@thm:pca-variance) ispatladı. Penguenler için
$$ \bar{x} = (43.92,\ 17.15,\ 200.92,\ 4201.75), \qquad \operatorname{diag}(S) = (29.81,\ 3.90,\ 197.73,\ 643131) . $$
Vücut kütlesinin varyansı, öteki sütunların herhangi birinin varyansının 3000 katından büyüktür, çünkü gram küçük bir birimdir. @sec:dmx-scaling kısmı bu konuya geri döner.

Pozitif $s_{34} = 9824$ elemanı, yüzgeci uzun olan kuşların ağır olma eğiliminde olduğunu söyler.

## Dokuz veri kümesi

C5 boyunca herkese açık dokuz veri kümesi kullanılır; aşağıdaki tablo onları listeler. Her biri `examples/C5/data/` içindeki bir CSV dosyasıdır. Bu klasörün README dosyası her dosyanın kaynağını, lisansını, kopyalanma tarihini, yapılan değişiklikleri ve bir sağlama toplamını kaydeder. `examples/C5/dataset` Go paketi dokuzunu da yükler.

| veri | satırlar | değişkenler | kaynak | lisans |
| --- | --- | --- | --- | --- |
| iris | 150 çiçek | 4 ölçüm, tür | [@fisher1936; @anderson1935] | CC BY 4.0 |
| penguenler | 344 kuş | 4 ölçüm, tür, ada, cinsiyet, yıl | [@gorman2014] | CC0 |
| Old Faithful | 299 püskürme | bekleme süresi ve püskürme süresi | [@azzalini1990] | GPL-2 ya da GPL-3 |
| kırmızı şaraplar | 1599 şarap | 11 kimyasal ölçüm, kalite | [@cortez2009] | CC BY 4.0 |
| meme kanseri | 569 tümör | hücre çekirdeklerinin 30 ölçümü, tanı | [@street1993] | CC BY 4.0 |
| rakamlar | 1797 görüntü | 64 piksel ve bit eşlem olarak 1024 piksel | [@alpaydin1998] | CC BY 4.0 |
| Auto MPG | 398 otomobil | 7 sayı ve bir ad | [@quinlan1993] | CC BY 4.0 |
| karate kulübü | 34 üye | 78 bağ | [@zachary1977] | BSD |
| şehirler | 20 şehir | enlem, boylam | [@geonames] | CC BY 4.0 |

Satırlarla ilgili birkaç bilgi ileride önem taşır.

- Iris dosyası, Fisher'ın tablosunun UCI deposundaki düzeltilmiş kopyası, yani A1 Bölüm 14'ün dosyasıdır [@bezdek1999].
- 344 penguenin 342'sinin dört vücut ölçümünün hepsi vardır, 333'ünün ayrıca cinsiyeti de vardır.
- Old Faithful, MASS R paketinden gelir. Gözlemciler geceleyin bazı süreleri yalnızca kısa, orta ya da uzun olarak kaydetti ve dosya bunları 2, 3 ve 4 dakika olarak kodlar. Süreler her kullanımda, süresi ölçülmüş 221 püskürmeyle sınırlanır.
- Meme kanseri verisinde 212 kötü huylu ve 357 iyi huylu tümör vardır. 30 sütunu, 10 niceliğin ortalaması, standart hatası ve en büyük üç değerinin ortalamasıdır.
- Rakamlar, Alpaydin ve Kaynak'ın 1797 test görüntüsüdür; 8'e 8 blokların sayımları ve 32'ye 32 piksellik ikili bit eşlemler olarak verilir.
- Auto MPG'nin 398 otomobilinden altısının beygir gücü eksiktir (@sec:dmx-missing).
- Karate kulübü, NetworkX'in dağıttığı biçimiyle, Zachary'nin 34 üyeli ve 78 bağlı ağıdır. Ağırlıkları yoktur.

Bir veri kümesi bir evrenden alınmış bir örneklemdir ve aynı tablo birçok soruya hizmet edebilir. Bölüm 2-12 bu soruları sorar: yakıt tüketiminin ağırlığa nasıl bağlı olduğunu, varyansı hangi doğrultuların taşıdığını, hangi tümörlerin kötü huylu olduğunu, rakamların nasıl kümelendiğini ve birkaç elemanın bütün bir matrisi nasıl belirlediğini.

::: check chk:dmx-opening
1. Penguen matrisi için $n$, $p$ ve $x_{23}$'ün anlamı nedir?
2. $X_c$'nin her sütununun toplamı neden 0'dır?
3. $s_{44} = 643\,131$ hangi birimle ölçülür?
:::
