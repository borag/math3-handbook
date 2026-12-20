---
title: Sıklık tablosundan aritmetik ortalama
source: content/S13-data-and-chance/03-mean-median-mode/01-mid-mean.md
source_hash: "fd1daa1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo'nun futbol kulübü bu yıl 20 maç oynadı. Leo, kulübün her maçta attığı golleri yazdı ve bir sıklık tablosu yaptı. @fig:mid-table nokta grafiğini ve tabloyu gösteriyor. Aritmetik ortalamayı bulmak için 20 sayının hepsini yazıp toplayabilirdi. Ama tablo, ihtiyacı olan bilgileri zaten içeriyor.

::: figure fig:mid-table {fig=s13-mid-table width=0.9}
20 maçtaki goller. Tablonun üçüncü sütunu her gol sayısını, o kadar gol atılan maç sayısıyla çarpar. Toplamlar 20 maç ve 36 gol.
:::

## Tablo için kural

S8'den hatırlayın: $n$ veri değerinin aritmetik ortalaması, bu değerlerin toplamının $n$'ye bölünmesidir. Bir sıklık tablosunda eşit değerler birlikte sayılır. Üç maçta 0 gol, altı maçta 1 gol atıldı ve böyle devam eder.

::: proposition prop:mid-table (Sıklık tablosundan aritmetik ortalama)
Bir sıklık tablosunda $v_1, v_2, \ldots, v_k$ değerleri ve $f_1, f_2, \ldots, f_k$ sıklıkları var. Veri değerlerinin sayısı $n = f_1 + f_2 + \cdots + f_k$ ve verinin aritmetik ortalaması şudur:
$$\frac{v_1 \times f_1 + v_2 \times f_2 + \cdots + v_k \times f_k}{n}.$$
:::

::: proof
Her veri değeri tabloda tam olarak bir satırda yer alır, bu yüzden veri değerlerinin sayısı sıklıkların toplamıdır. Bütün veri değerlerini toplamak için eşit olanları gruplayın. $v_1$ değeri $f_1$ kez görünür ve $v_1$'in $f_1$ kopyasının toplamı $v_1 \times f_1$ eder. Aynısı her satır için geçerlidir. Böylece bütün veri değerlerinin toplamı $v_1 \times f_1 + v_2 \times f_2 + \cdots + v_k \times f_k$ olur. Aritmetik ortalama, bu toplamın $n$'ye bölünmesidir.
:::

::: example ex:mid-goals (Gol sayısının aritmetik ortalaması)
@fig:mid-table içindeki gol sayısının aritmetik ortalamasını bulun.

Adım 1. Her değeri sıklığıyla çarpın: $0 \times 3 = 0$, $1 \times 6 = 6$, $2 \times 5 = 10$, $3 \times 4 = 12$ ve $4 \times 2 = 8$.

Adım 2. Çarpımları toplayın: $0 + 6 + 10 + 12 + 8 = 36$. Kulüp toplam 36 gol attı.

Adım 3. Sıklıkları toplayın: $3 + 6 + 5 + 4 + 2 = 20$ maç.

Adım 4. Bölün: $36 \div 20 = 1.8$. Aritmetik ortalama, maç başına 1.8 gol.
:::

Hiçbir maçta 1.8 gol atılmadı. Aritmetik ortalamanın bir veri değeri olması gerekmez ve sayımlarda doğal sayı olması da gerekmez. Aritmetik ortalama, 20 maçta atılan 36 golün her maçta 1.8 gol atmakla aynı sayıda gol ettiğini söyler.

::: example ex:mid-not-table-mean (Örnek olmayan bir durum: birinci sütunun ortalaması)
Sam birinci sütundaki beş değeri toplar ve 5'e böler: $(0 + 1 + 2 + 3 + 4) \div 5 = 2$. Bu, verinin aritmetik ortalaması değildir. Her gol sayısını sanki tek bir maçta olmuş gibi ele alır. 1 gol atılan 6 maç, veride altı kez sayılır, Sam'in toplamında ise yalnızca bir kez.
:::

## Gruplandırılmış tablodan aritmetik ortalamayı tahmin etmek

Bölüm 2'de Leo, sınıfının 30 boyunu 5 cm'lik aralıklara ayırdı. Gruplandırılmış tablo, kesin boyları vermez. Ama aritmetik ortalamayı tahmin edebiliriz: her aralıktaki bütün değerler için aralığın ortasını alırız.

::: example ex:mid-estimate (Ortalama boyu tahmin etmek)
135 cm'den 175 cm'nin altına kadar olan aralıkların sıklıkları 2, 3, 7, 8, 4, 3, 2 ve 1'dir.

Adım 1. Aralıkların ortaları 137.5, 142.5, 147.5, 152.5, 157.5, 162.5, 167.5 ve 172.5'tir.

Adım 2. Her ortayı sıklığıyla çarpın ve toplayın: $137.5 \times 2 + 142.5 \times 3 + \cdots + 172.5 \times 1 = 4580$.

Adım 3. 30'a bölün: $4580 \div 30 \approx 152.7$ cm.
:::

Bölüm 2'deki kesin boyların toplamı 4560'tır, yani gerçek aritmetik ortalama $4560 \div 30 = 152$ cm'dir. Tahmin gerçeğe yakındır. Yine de yalnızca bir tahmindir, çünkü her aralıkta bazı boylar ortanın altında, bazıları üstündedir.

::: pitfall pit:mid-rows (Satır sayısına bölmek)
Kim, gol tablosundaki çarpımları toplar ve 36 bulur. Sonra satır sayısı olan 5'e böler ve maç başına 7.2 gol bulur. Hiçbir maçta 4'ten fazla gol atılmadı, bu yüzden 7.2 doğru olamaz. Veri değerlerinin sayısına, yani sıklıkların toplamına bölün.
:::

::: check chk:mid-mean
1. 10 öğrencinin evcil hayvanlarını gösteren bir tabloda şunlar yazıyor: 0 hayvan: 4 öğrenci, 1 hayvan: 3, 2 hayvan: 2, 3 hayvan: 1. Evcil hayvan sayısının aritmetik ortalamasını bulun.
2. Hiçbir maçta 1.8 gol atılmadığı hâlde gol sayısının aritmetik ortalaması neden 1.8 olabilir?
3. Bir sıklık tablosunun aritmetik ortalaması her zaman en küçük değerle en büyük değer arasındadır. Bunu goller için kontrol edin.
4. On paketten 4'ünün kütlesi 0 kg'dan 2 kg'ın altına kadar, 6'sının kütlesi 2 kg'dan 4 kg'ın altına kadardır. Ortalama kütleyi tahmin edin.
:::
