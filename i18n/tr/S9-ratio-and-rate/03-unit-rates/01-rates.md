---
title: Birimli oranlar
source: content/S9-ratio-and-rate/03-unit-rates/01-rates.md
source_hash: "2073960c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, bahçedeki bir tankı musluktan doldurur. 3 dakika sonra tankta 12 litre su vardır. @fig:urt-tap tankı her dakikanın sonunda gösteriyor. Her dakika su aynı miktarda, 4 litre yükselir.

::: figure fig:urt-tap {fig=s9-urt-tap width=1}
Bir musluk bir tankı dolduruyor. 0, 1, 2 ve 3 dakika sonra tankta 0, 4, 8 ve 12 litre su var. Her dakika aynı 4 litre eklenir.
:::

Su ve zaman bir oran oluşturur: her 3 dakikada 12 litre. Ama bu oran, Bölüm 1'deki oranlara benzemez. Orada iki uzunluğu aynı birimle yazabiliyordunuz, örneğin santimetre cinsinden $50 : 200$. Burada niceliklerden biri litre cinsinden su miktarı, öbürü dakika cinsinden zamandır. Hiçbir birim ikisini birden ölçemez. Bu yüzden iki birimi de cümlede tutmanız gerekir: 3 dakikada 12 litre.

## Birimli oran nedir

::: definition def:urt-rate (Birimli oran) {lean="none: school language for a ratio of two quantities of different kinds; the hidden layer states the facts about the numbers"}
Her birinin kendi birimi olan, farklı türde iki niceliğin oranına **birimli oran** denir. Birimli oranı iki birimiyle birlikte yazarız: “3 dakikada 12 litre”.
:::

“Başına” sözü “her ... için” ya da “her ... içinde” demektir. Yani “dakika başına 4 litre”, “her dakikada 4 litre” demektir. Eğik çizgi “başına” sözünün kısaltmasıdır: 4 L/dk dakika başına 4 litre, 60 km/sa de saat başına 60 kilometre demektir. Bir birimli oranın ikinci sayısı 1 olduğunda onu yazmayız: “1 dakikada 4 litre” değil, “dakika başına 4 litre” deriz.

::: example ex:urt-rates (Günlük hayatta birimli oranlar)
- Bir araba 2 saatte 150 km gider. Birimli oran 2 saatte 150 km'dir. Bölüm 4, yolun zamana birimli oranına hız der.
- Bir dükkân 3 kg elmayı 12 liraya satıyor. Birimli oran 3 kg için 12 liralık bir fiyattır.
- Leo 4 dakikada 180 sözcük yazıyor. Birimli oran 4 dakikada 180 sözcüktür.
- Bir araba her 100 km'de 6 litre yakıt harcıyor. Birimli oran 100 km'de 6 L'dir.
- Bir kalp 15 saniyede 18 kez atıyor. Birimli oran 15 saniyede 18 attır.
:::

Listedeki her birimli oran, farklı türde iki niceliği karşılaştırır: bir yol ile bir zamanı, bir fiyat ile bir kütleyi, bir sözcük sayısı ile bir zamanı. 50 cm'lik bir çubuğun 2 m'lik bir ipe oranı gibi iki uzunluğun oranı birimli oran değildir: iki nicelik de uzunluktur ve bunları aynı birimle yazabilirsiniz.

::: example ex:urt-not-rate (Birimli oran olmayan iki sayı)
Mai 12 yaşında ve boyu 150 cm. “12 yılda 150 cm” bir birimli oran mıdır? İki nicelik farklı türdendir. Ama gruplar hâlinde birlikte artmazlar. Mai hayatının her yılında $150 \div 12 = 12.5$ cm uzamadı: ilk yılında on ikinci yılından çok daha fazla uzadı. Bir birimli oran, ancak nicelikler tekrar eden gruplar hâlinde birlikte arttığında işe yarar. Bu yüzden bu sayı çifti işe yarar bir birimli oran değildir.
:::

## Sabit birimli oranlar

@fig:urt-tap içindeki musluk tankı sabit bir birimli oranla doldurur. Bu, eşit sürelerde eşit miktarda su verdiği anlamına gelir: her dakikada 4 litre, her yarım dakikada 2 litre ve böyle devam eder. Bu kitaptaki birimli oranların çoğu sabittir ya da onları sabit sayarız. Bir araba 2 saat boyunca tam olarak tek bir hızla gitmez ve elmanın fiyatı her elmayla değişmez. Ama sabit bir birimli oran birçok hikâye için iyi bir modeldir ve hesabı mümkün kılar.

Sabit bir birimli oranda ikinci niceliği eşit parçalara bölebilirsiniz, birinci nicelik de aynı sayıda eşit parçaya bölünür.

::: proposition prop:urt-steady (Sabit bir birimli oranı bölmek)
Sabit bir birimli oran, ikinci niceliğin $b$ biriminde birinci niceliğin $a$ birimidir. $b$ birimi $n$ eşit parçaya bölün. O zaman her parçaya birinci niceliğin $a \div n$ birimi karşılık gelir.
:::

::: proof
İkinci niceliğin $n$ parçası eşittir. Birimli oran sabit olduğu için ikinci niceliğin eşit parçalarına birinci niceliğin eşit miktarları karşılık gelir. Bu $n$ eşit miktar birlikte bütün $a$ birimi oluşturur. Bu yüzden her biri, $a$'nın $n$ eşit parçaya bölünmüş hâlidir, yani $a \div n$ birimdir.
:::

Musluk için 3 dakika, 1 dakikalık 3 eşit parçadır. Bu yüzden her dakikaya $12 \div 3 = 4$ litre karşılık gelir. @fig:urt-tap bunu gösteriyor. Bu önerme, bir sonraki kısmın 3 dakikada 12 litreden 1 dakikada 4 litreye geçebilmesinin nedenidir.

## Birimli oranı yazmak

Bir hikâyeden birimli oran yazmak için iki niceliği adlandırın, birimlerini bulun ve hikâyenin sırasını koruyun.

::: example ex:urt-write-rate (Bir yazıcı)
Bir yazıcı 3 dakikada 90 sayfa basıyor. Birimli oranı ve 1 dakikadaki sayfa sayısını yazın.

Adım 1. Nicelikleri ve birimlerini adlandırın. Birinci nicelik sayfa sayısıdır. İkincisi dakika cinsinden zamandır.

Adım 2. Birimli oranı hikâyenin sırasıyla yazın: 3 dakikada 90 sayfa.

Adım 3. Zamanı 1 dakikalık parçalara bölün. 3 dakika 3 eşit parçadır, bu yüzden @prop:urt-steady uyarınca her dakikaya $90 \div 3 = 30$ sayfa karşılık gelir.

Adım 4. Cevabı birimleriyle verin. Yazıcı dakika başına 30 sayfa basar, yani 30 sayfa/dk.
:::

Bazen bir zaman, 1 saat 30 dakika gibi iki birimle verilir. Bir birimli oranı yazmadan önce zamanı tek bir birimle yazın.

::: pitfall pit:urt-hours-minutes (1 saat 30 dakika, 1.3 saat değildir)
Bir tren 1 saat 30 dakikada 120 km gidiyor. Leo zamanı 1.3 saat diye yazıyor. Bu yanlıştır, çünkü bir saatte 100 değil, 60 dakika vardır. 30 dakika $\tfrac{30}{60} = \tfrac{1}{2}$ saattir, yani zaman 1.5 saat ya da 90 dakikadır. Birimli oran 1.5 saatte 120 km ya da 90 dakikada 120 km'dir. Bir zamanı ondalık gösterimle yazmadan önce dakikaları saatin bir kesrine çevirin.
:::

::: check chk:urt-rates
1. Bunlardan hangileri birimli orandır? (a) Her 2 yumurta için 3 su bardağı un. (b) 40 cm'lik bir çubuk ve 3 m'lik bir ip. (c) 5 dakikada 25 litre su.
2. Bir pompa sabit bir birimli oranla 4 dakikada 600 litre taşıyor. 1 dakikada kaç litre taşır?
3. 2 saat 15 dakikayı saat cinsinden ondalık gösterimle yazın.
4. Bir dükkân 5 kg patatesi 20 liraya satıyor. Bu birimli oranı “başına” sözüyle yazın.
:::
