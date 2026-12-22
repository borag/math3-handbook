---
title: Cevapları saymak
source: content/S13-data-and-chance/01-asking-questions/03-ask-frequency.md
source_hash: "e90baa2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, sınıfındaki 25 öğrenciye şunu soruyor: “En sevdiğiniz meyve hangisi: elma, muz, mango ya da portakal?” Cevapları aldığı sırayla yazıyor: mango, elma, mango, muz, portakal, elma ve böyle devam ediyor. 25 sözcükten oluşan bir listeyi okumak zordur. Sınıfın neyi sevdiğini görmek için Kim, her meyvenin kaç kez söylendiğini saymalıdır. S2'deki gibi bir çetele tablosu yapıyor: her cevap için bir çizgi çiziyor ve çizgileri beşerli gruplara ayırıyor. Sonra @fig:ask-tally içindeki gibi her sayımı bir sayı olarak yazıyor.

::: figure fig:ask-tally {fig=s13-ask-tally width=0.85}
25 öğrencinin en sevdiği meyveler. Solda: her dört çizgilik grubun üzerinden beşinci çizginin geçtiği bir çetele tablosu. Sağda: aynı verinin sıklık tablosu; son satırda toplam var.
:::

## Sıklık

::: definition def:ask-frequency (Sıklık ve sıklık tablosu) {lean="none: the school names for the number of data values equal to a given value and for the table of these numbers"}
Bir değer için **sıklık**, o değere eşit olan veri değerlerinin sayısıdır. Olası değerleri bir sütunda, bu değerlerin sıklıklarını da yanındaki sütunda gösteren tabloya **sıklık tablosu** denir.
:::

Kim'in verisinde mangonun sıklığı 9, portakalın sıklığı 4'tür. Hiçbir öğrencinin seçmediği bir değerin sıklığı 0'dır. Veri yalnızca birkaç farklı değer içeriyorsa sıklık tablosu nicel veri için de işe yarar. Örneğin bir sınıftaki kardeş sayıları 0, 1, 2, 3 ve bazen 4'tür.

Bir sıklık tablosunun toplamı, hiçbir zaman atlamadığımız bir kontroldür.

::: proposition prop:ask-total (Sıklıkların toplamı veri değerlerinin sayısına eşittir)
Her veri değerinin bir sıklık tablosunun değerlerinden tam olarak birine eşit olduğunu varsayın. O zaman tablonun sıklıkları toplandığında veri değerlerinin sayısı bulunur.
:::

::: proof
Bir değerin sıklığı, o değere eşit olan veri değerlerini sayar. Her veri değeri tablonun değerlerinden tam olarak birine eşittir, bu yüzden tam olarak bir sıklıkta sayılır. Dolayısıyla bütün sıklıkları topladığımızda her veri değerini bir kez sayarız ve toplam, veri değerlerinin sayısıdır.
:::

Bir tablonun toplamı veri değerlerinin sayısına eşit değilse, bir veri değeri iki kez sayılmış ya da hiç sayılmamıştır. Kim'in tablosunda $7 + 5 + 9 + 4 = 25$ ve bu, öğrenci sayısıdır; yani sayım kontrolden geçer.

## Bütünün parçaları

Sıklık bize kaç tane olduğunu söyler. Çoğu zaman grubun ne kadarının bir cevap verdiğini bilmek isteriz. Mangonun sıklığı 25 öğrenci içinde 9'dur, bu yüzden sınıfın $\tfrac{9}{25}$'u en çok mangoyu sever. [[percent|Yüzde]] olarak bu $\tfrac{36}{100}$, yani $\%36$'dır. Bu, S9'daki bir [[part-to-whole-ratio|parçanın bütüne oranı]]dır: parça 9, bütün 25'tir.

::: proposition prop:ask-fractions (Parçalar bir bütün oluşturur)
$n$ veri değerinin her birinin bir sıklık tablosunun değerlerinden tam olarak birine eşit olduğunu varsayın. O zaman tablonun her $f$ sıklığı için bir tane olan $\tfrac{f}{n}$ kesirlerinin toplamı 1'dir ve yüzdelerin toplamı $\%100$'dür.
:::

::: proof
Bütün kesirlerin paydası $n$'dir, bu yüzden toplamları, sıklıkların toplamının $n$'ye bölünmesidir. @prop:ask-total gereğince sıklıkların toplamı $n$'dir. Böylece kesirlerin toplamı $\tfrac{n}{n} = 1$ olur. Her yüzde kendi kesrinin 100 katıdır, bu yüzden yüzdelerin toplamı $100 \times 1 = 100$'dür.
:::

::: example ex:ask-percents (Meyveler yüzde olarak)
Kim'in tablosundaki her sıklığı sınıfın yüzdesi olarak yazın.

Adım 1. Bütün 25 öğrencidir. Paydası 25 olan bir kesri paydası 100 olan bir kesre çevirmek için pay ile paydayı 4 ile çarpın.

Adım 2. Elma: $\tfrac{7}{25} = \tfrac{28}{100} = \%28$. Muz: $\tfrac{5}{25} = \tfrac{20}{100} = \%20$. Mango: $\tfrac{9}{25} = \%36$. Portakal: $\tfrac{4}{25} = \%16$.

Adım 3. @prop:ask-fractions ile kontrol edin: $28 + 20 + 36 + 16 = 100$.
:::

Bütün 100'ü bölmüyorsa yüzdeler doğal sayı olmaz. Onları yuvarlarız ve yuvarlanmış yüzdelerin toplamı $\%99$ ya da $\%101$ çıkabilir. Bu küçük hata yuvarlamadan gelir, sayımdan gelmez. Kesirlerin kendi toplamı ise her zaman tam olarak 1'dir.

::: example ex:ask-rounding (Örnek olmayan bir durum: yuvarlanmış yüzdeler)
30 öğrencilik bir sınıfta 10 öğrenci en çok futbolu, 10 öğrenci basketbolu, 10 öğrenci yüzmeyi seviyor. Her sporun kesri $\tfrac{10}{30} = \tfrac{1}{3}$'dir ve bu yaklaşık $\%33.3$'tür. Tam yüzdelere yuvarlanınca tabloda $\%33$, $\%33$ ve $\%33$ görünür ve toplam $\%99$ olur. Tablo yanlış değildir. Yuvarlama her satırda $\%1$'in $\tfrac{1}{3}$'ini kaybettirmiştir.
:::

::: pitfall pit:ask-overlap (Bir öğrenci iki satırda)
Leo şunu soruyor: “Hangi sporları yapıyorsunuz?” Bazı öğrenciler hem futbol hem yüzme yaptığı için iki satırda sayılıyor. Leo'nun sıklıkları, 28 öğrencilik bir sınıf için 34'e toplanıyor. Bu, @prop:ask-total ile çelişmez, çünkü önerme her veri değerinin tam olarak bir satırda olmasını ister. Ama Leo, sınıfın $\tfrac{12}{34}$'sinin futbol oynadığını söyleyemez. Her spor ayrı bir sorudur: 28 öğrencinin 12'si futbol oynuyor ve bu, sınıfın $\tfrac{12}{28} = \tfrac{3}{7}$'üdür.
:::

::: check chk:ask-frequency
1. 12 öğrencinin “Kaç evcil hayvanınız var?” sorusuna cevapları 0, 2, 1, 0, 1, 1, 3, 0, 1, 2, 1, 0'dır. Bir sıklık tablosu yapın.
2. 1\. sorudaki 12 öğrencinin kaçta kaçının evcil hayvanı yok? Bunu yüzde olarak yazın.
3. 40 cevaplık bir sıklık tablosunun sıklıkları 12, 9 ve 15'tir. Dördüncü ve son değerin sıklığı kaçtır?
4. Bir tablonun üç kesri $\tfrac{1}{4}$, $\tfrac{1}{3}$ ve $\tfrac{1}{6}$'dir. Bir değer daha var. Onun kesri kaçtır?
:::
