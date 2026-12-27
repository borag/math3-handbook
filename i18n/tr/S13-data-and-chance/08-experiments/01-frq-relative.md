---
title: Göreli sıklık
source: content/S13-data-and-chance/08-experiments/01-frq-relative.md
source_hash: "7421555e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo bir zarı 60 kez atıyor. Her atış aynı deneyin bir tekrarıdır ve Leo her atışın sonucunu bir çetele tablosuna yazıyor. Çetele tablosunu Bölüm 7'deki olasılıklarla karşılaştırmak istiyor.

## Deneme ve göreli sıklık

::: definition def:frq-relative (Deneme ve göreli sıklık) {lean="none: the school name for a repeat of an experiment, and the share of the repeats in which an event happens"}
Bir deneyin her tekrarına **deneme** denir. A olayının $n$ denemede $f$ kez gerçekleştiğini varsayalım. O zaman A olayı için **göreli sıklık** şudur:
$$\frac{f}{n} = \frac{\text{A olayının gerçekleştiği denemelerin sayısı}}{\text{bütün denemelerin sayısı}}.$$
:::

$f$ sayısı, Bölüm 1'deki gibi A olayının sıklığıdır. Göreli sıklık, bu sayıyı deneme sayısıyla karşılaştırır. Bir olasılık gibi, onu da kesir, ondalık gösterim ya da yüzde olarak yazabiliriz.

@fig:frq-die60, Leo'nun 60 atışının sıklıklarını gösteriyor.

::: figure fig:frq-die60 {fig=s13-frq-die60 width=0.85}
Leo'nun bir zarla yaptığı 60 atış. 1'den 6'ya kadar olan yüzler sırasıyla 8, 11, 9, 12, 7 ve 13 kez geldi. 10'daki kesikli çizgi, 60'ın altıda biridir.
:::

::: example ex:frq-die (Leo'nun 60 atışı)
6 yüzü 60 denemede 13 kez geldi, bu yüzden göreli sıklığı $\tfrac{13}{60} \approx 0.22$ olur. Olasılığı $\tfrac{1}{6} \approx 0.17$'dir. Çift sayı $11 + 12 + 13 = 36$ kez geldi, bu yüzden göreli sıklığı $\tfrac{36}{60} = 0.6$ olur. Olasılığı ise 0.5'tir. Göreli sıklıklar olasılıklara yakındır ama onlara eşit değildir.
:::

Olasılık, deneyden önce çıktılara bakarak bulduğumuz bir sayıdır. Göreli sıklık ise denemelerden sonra verilere bakarak bulduğumuz bir sayıdır. 60 atış daha yapılırsa başka göreli sıklıklar çıkar ama olasılıklar aynı kalır.

## Göreli sıklıklar olasılıklar gibi davranır

::: proposition prop:frq-rf (Göreli sıklıklar için kurallar)
Bir deneyin $n$ denemesini alın.

1. Her olayın göreli sıklığı 0 ile 1 arasındadır.
2. “A değil” olayının göreli sıklığı, 1 eksi A olayının göreli sıklığıdır.
3. Her deneme çıktılardan tam birini veriyorsa, bütün çıktıların göreli sıklıkları toplamı 1'dir.
:::

::: proof
1. A olayı $n$ denemenin $f$ tanesinde gerçekleşsin. O zaman $f$, $0 \leq f \leq n$ olan bir doğal sayıdır. Pozitif $n$ sayısına bölün: $0 \leq \tfrac{f}{n} \leq 1$.

2. Her denemede A olayı gerçekleşir ya da “A değil” olayı gerçekleşir, ikisi birden hiçbir zaman gerçekleşmez. Böylece “A değil” olayı $n - f$ denemede gerçekleşir ve göreli sıklığı $\tfrac{n - f}{n} = 1 - \tfrac{f}{n}$ olur.

3. Çıktılar $f_1, f_2, \ldots, f_k$ kez gerçekleşsin. Her deneme, çıktısının sıklığında bir kez sayılır, bu yüzden $f_1 + f_2 + \ldots + f_k = n$ olur. $n$'ye bölün: göreli sıklıkların toplamı $\tfrac{n}{n} = 1$ olur.
:::

İspat, Bölüm 7'deki @sec:prb-scale ve @sec:prb-not ispatlarının aynısıdır, yalnızca çıktıların yerine denemeler vardır. Bu yüzden bir göreli sıklık tablosunu, bir olasılık tablosuyla aynı kurallarla kontrol edebiliriz.

::: example ex:frq-one-toss (Örnek olmayan bir durum: tek atış)
Mai bir madenî parayı bir kez atıyor ve tura geliyor. Turanın göreli sıklığı $\tfrac{1}{1} = 1$ olur. Bu, turayı kesin bir olay yapmaz. Tek bir deneme 0 ya da 1 göreli sıklığı verir ve olasılık hakkında neredeyse hiçbir şey söylemez. Bir göreli sıklık, deneme sayısı büyük olduğunda daha çok şey söyler.
:::

::: example ex:frq-spinner (Dört renkli bir çark)
Mai bir çarkı 40 kez çeviriyor. 15 kez kırmızı, 11 kez mavi, 9 kez beyaz ve 5 kez siyah geliyor. Her rengin ve “kırmızı değil” olayının göreli sıklığını bulun.

Adım 1. Deneme sayısını bulun: $15 + 11 + 9 + 5 = 40$.

Adım 2. Her sıklığı 40'a bölün: kırmızı $\tfrac{15}{40} = 0.375$, mavi $\tfrac{11}{40} = 0.275$, beyaz $\tfrac{9}{40} = 0.225$ ve siyah $\tfrac{5}{40} = 0.125$.

Adım 3. @prop:frq-rf ile kontrol edin: $0.375 + 0.275 + 0.225 + 0.125 = 1$.

Adım 4. “Kırmızı değil” olayının göreli sıklığı $1 - 0.375 = 0.625$'tir. Kontrol: $11 + 9 + 5 = 25$ ve $\tfrac{25}{40} = 0.625$.
:::

::: pitfall pit:frq-wrong-total (Çıktı sayısına değil, deneme sayısına bölün)
Leo 6 yüzünü on üç kez getirdi. Göreli sıklığı $\tfrac{13}{6}$ diye yazıyor, çünkü bir zarın 6 yüzü var. Bu sayı 1'den büyüktür, bu yüzden @prop:frq-rf gereği bir göreli sıklık olamaz. Payda, çıktı sayısı değil, deneme sayısıdır, yani 60'tır.
:::

::: check chk:frq-relative
1. Bir madenî para 50 kez atılıyor ve 28 tura geliyor. Turanın ve yazının göreli sıklığını bulun.
2. Bir çark 80 çevirmede 34 kez kırmızı verdi. Kırmızının göreli sıklığını ondalık gösterim ve yüzde olarak bulun.
3. @fig:frq-die60 grafiğini kullanın. “3'ten küçük bir sayı” olayının göreli sıklığını bulun.
4. Mai, bir çarkın üç rengi için 0.4, 0.35 ve 0.3 göreli sıklıklarını yazıyor. Neden hata yaptığını açıklayın.
:::
