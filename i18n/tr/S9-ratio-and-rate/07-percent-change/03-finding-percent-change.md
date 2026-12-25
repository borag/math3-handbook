---
title: Yüzde değişimi bulmak
source: content/S9-ratio-and-rate/07-percent-change/03-finding-percent-change.md
source_hash: "b29c38c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ayçiçeği pazartesi günü 40 cm boyundaydı. Bir hafta sonra boyu 52 cm oldu. Ayçiçeği yüzde kaç büyüdü? Burada eski değeri ve yeni değeri biliyorsunuz, yüzdeyi arıyorsunuz. @fig:pch-find içindeki resim iki boyu gösteriyor.

::: figure fig:pch-find {fig=s9-pch-find width=1}
Bir ayçiçeği 40 cm'den 52 cm'ye büyüyor. Değişim $52 - 40 = 12$ cm'dir. Yüzde değişim, 12 cm'lik değişimi eski boyla, yani 40 cm ile karşılaştırır.
:::

## Eski değere göre değişim

::: definition def:pch-change (Yüzde değişim) {lean="none: the name of a number; the proposition of this section states how to find it"}
Eski bir değerden yeni bir değere **yüzde değişim**, eski değerin yüzdesi olarak yazılan değişimdir. Yeni değer daha büyükse bu bir artıştır, yeni değer daha küçükse bir azalıştır.
:::

Değişim parçadır, eski değer ise bütündür. Bu yüzden yüzde değişim, @prop:pct-what önermesindeki gibi bir niceliğin başka bir niceliğin yüzde kaçı olduğunu söyler.

::: proposition prop:pch-change (Yüzde değişim)
Bir nicelik eski değeri $x$'ten yeni değeri $y$'ye değişiyor ve $x$ sıfır değil. O zaman yüzde değişim $\%(\tfrac{y - x}{x} \times 100)$'dür. Bu, $\tfrac{y}{x}$ değişim çarpanıyla $\%\left[\left(\tfrac{y}{x} - 1\right) \times 100\right]$ olarak da yazılır.
:::

::: proof
$y - x$ değişimi, $x$ bütününün bir parçasıdır. @prop:pct-what uyarınca bu değişim, $x$'in $\%(\tfrac{y - x}{x} \times 100)$'üdür. Ayrıca $\tfrac{y - x}{x} = \tfrac{y}{x} - \tfrac{x}{x} = \tfrac{y}{x} - 1$ olur. Negatif bir sonuç azalıştır: $y$, $x$'ten küçükse $y - x$ değişimi negatiftir.
:::

Ayçiçeğinde değişim 12 cm'dir ve $\tfrac{12}{40} = 0.3$ olur. Yani ayçiçeği %30 büyüdü. Değişim çarpanıyla: $\tfrac{52}{40} = 1.3$ ve $1.3 - 1 = 0.3$, bu da %30'dur.

::: example ex:pch-fall (Düşen bir fiyat)
Bir telefonun fiyatı geçen yıl 250 liraydı. Şimdi 200 lira. Yüzde değişim kaçtır?

Değişim $200 - 250 = -50$ liradır. $\tfrac{-50}{250} = -0.2$ olur, bu da $\%(-20)$'dir. Fiyat %20 azaldı. Değişim çarpanıyla: $\tfrac{200}{250} = 0.8$ ve $0.8 - 1 = -0.2$.
:::

::: example ex:pch-class (İki sınıf)
A sınıfı 20 öğrenciden 25 öğrenciye çıktı. B sınıfı 32 öğrenciden 38 öğrenciye çıktı. Hangi sınıf daha büyük yüzdeyle büyüdü?

A sınıfı: değişim 5'tir ve $\tfrac{5}{20} = 0.25$ olur, yani %25. B sınıfı: değişim 6'dır ve $\tfrac{6}{32} = 0.1875$ olur, yani %18.75. B sınıfı daha çok öğrenci kazandı ama A sınıfı daha büyük yüzdeyle büyüdü, çünkü eski öğrenci sayısı daha küçüktü.
:::

Yüzde değişim, farklı büyüklükteki niceliklerin değişimlerini karşılaştırır. 5 öğrencilik bir değişim 20 kişilik bir sınıf için büyük, 600 kişilik bir okul için küçük bir değişimdir.

::: pitfall pit:pch-wrong-whole (Eski değere bölün)
Bir fiyat 40 liradan 50 liraya çıkıyor. Leo değişimi yeni fiyata bölüyor: $\tfrac{10}{50} = 0.2$, yani %20. Oysa bir değişimin bütünü eski değerdir. Doğru cevap $\tfrac{10}{40} = 0.25$, yani %25'tir. Şunu sorun: “Neyden değişim?” “-den” ekini alan değer bütündür.
:::

::: pitfall pit:pch-points (Yüzde ve yüzde puan)
Bir banka geçen yıl yıllık %2 faiz ödedi, bu yıl yıllık %3 ödüyor. Oran 1 yüzde puan arttı, çünkü $3 - 2 = 1$. Ama oranın yüzde değişimi $\%(\tfrac{1}{2} \times 100) = \%50$'dir. Yüzde puan, iki yüzdenin farkıdır. Yüzde değişim ise eski değere göre bir [[ratio|orandır]].
:::

::: check chk:pch-change
1. Bir bitki 25 cm'den 33 cm'ye büyüyor. Yüzde değişimi bulun.
2. Bir arabanın fiyatı 9000 liraydı, şimdi 7200 lira. Yüzde değişimi bulun.
3. 80'den 140'a değişim için değişim çarpanını ve yüzde değişimi bulun.
:::
