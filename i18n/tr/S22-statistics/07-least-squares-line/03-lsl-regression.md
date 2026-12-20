---
title: "Regresyon etkisi"
source: content/S22-statistics/07-least-squares-line/03-lsl-regression.md
source_hash: "7633d4e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En küçük kareler doğrusunun z puanı biçimi bir sürprizi gizler. $-1 \le r \le 1$ olduğu için tahmin edilen $r z_x$ z puanı, 0'a hiçbir zaman $z_x$'ten daha uzak değildir. Tahmin, standart sapma cinsinden, geldiği değerden ortalamaya daha yakındır.

## Ortalamaya yaklaşmak

::: proposition prop:lsl-regression (Tahminler ortalamaya yaklaşır)
Çiftler için $\sigma_x > 0$, $\sigma_y > 0$ ve $-1 < r < 1$ olsun. $x$'in z puanı $z_x \ne 0$ ise en küçük kareler doğrusu $y$ için $r z_x$ z puanını tahmin eder ve $|r z_x| < |z_x|$ olur.
:::

::: proof
İlk iddia, @sec:lsl-line kısmındaki z puanı biçimidir. İkinci iddia için $|r z_x| = |r| \cdot |z_x|$ yazarız. $|r| < 1$ ve $|z_x| > 0$ olduğundan $|r| \cdot |z_x| < |z_x|$ elde edilir.
:::

::: definition def:lsl-regression-effect (Regresyon etkisi)
@prop:lsl-regression önermesindeki olguya **regresyon etkisi** denir: $x$ değeri ortalamasından uzak olan çiftlerin $y$ değeri, standart sapma cinsinden, ortalama olarak kendi ortalamasına daha yakındır.
:::

Regresyon etkisine ortalamaya dönüş de denir. Bu bir doğa yasası değildir. $|r| < 1$ olan her nokta bulutunun bir özelliğidir: noktalar doğrunun çevresine saçılmıştır, bu yüzden uç bir $x$ değerine uç bir $y$ değeri ancak kısmen karşılık gelir.

::: example ex:lsl-tests (İki sınav)
40 öğrencilik uydurma bir sınıfta iki sınavın puanlarının ortalamaları 59.7 ve 60.0, standart sapmaları 9.8 ve 9.9'dur; $r = 0.60$'tır. @fig:lsl-regression nokta bulutunu gösteriyor.

İlk sınavda 70 puan ya da daha fazla alan 8 öğrencinin o sınavdaki ortalaması 73.75'ti. İkinci sınavda ortalamaları 70.25 oldu: yine ortalamanın üstünde ama daha az. İlk sınavda 50 puan ya da daha az alan 6 öğrencinin ilk sınavdaki ortalaması 45.5, ikinci sınavdaki ortalaması 50.2'ydi. En iyi öğrencilerin puanları ortalamada düştü, en zayıflarınki ise yükseldi.
:::

::: figure fig:lsl-regression {fig=s22-lsl-regression width=0.6}
40 öğrencinin iki sınavdaki uydurma puanları, $r = 0.60$. Kesikli doğru, birinci sınavın her standart sapması için ikinci sınavın bir standart sapması kadar yükselir. Kesiksiz doğru en küçük kareler doğrusudur ve bunun yalnızca $r = 0.60$ katı kadar yükselir. Boş noktalar, birinci sınavın en güçlü ve en zayıf öğrencilerinin ortalamalarıdır.
:::

Bu neden olur? Bir sınav puanı kısmen beceri, kısmen o günkü şanstır. İlk sınavda en yüksek puanı alan öğrencilerin çoğu iyi öğrencidir ama birçoğunun o gün şansı da yaver gitmiştir. İkinci sınavda şansları yenidir ve ortalama olarak sıradandır. Aynı şey öbür uçta, şanssız öğrencilerde olur.

@fig:lsl-regression içindeki kesikli doğru, ortalamalar noktasından $\frac{\sigma_y}{\sigma_x}$ eğimiyle geçer. Bulutun doğal eğilim doğrusu gibi görünür. Oysa grafiğin her düşey şeridinde noktaların ortalaması, daha yatık olan kesiksiz doğrunun üzerindedir.

## Galton ve ailelerin boyları

Francis Galton, regresyon etkisini 1886'da anne babaların ve yetişkin çocuklarının boylarında buldu [@galton1886]. Uzun anne babaların çocukları ortalama olarak uzundu ama çocuklar ortalamadan anne babalar kadar uzak değildi. Kısa anne babaların çocukları kısaydı ama o kadar kısa değildi. Galton, bir çocuğun ortalamadan sapmasının ortalama olarak anne baba boylarının ortalamasının sapmasının yaklaşık üçte ikisi olduğunu ölçtü [@galton1886; @stigler1986]. Bu etkiye “regression towards mediocrity” (vasatlığa doğru gerileme) adını verdi ve regresyon adı bu doğrunun adı olarak kaldı.

::: remark rem:lsl-no-shrink
Regresyon etkisi, bir halkın boylarını kuşaktan kuşağa giderek birbirine benzer yapmaz. İki sınavda ikinci sınavın yayılımı olan 9.9, birinci sınavınkine, yani 9.8'e yaklaşık eşittir. Etki iki yönde de işler: ikinci sınavda 70 puan ya da daha fazla alan 6 öğrencinin o sınavdaki ortalaması 75.8'di ama ilk sınavdaki ortalaması yalnızca 69.2'ydi. Bir sınavda uçta olan öğrenciler, çoğunlukla öbür sınavda uçta olan öğrencilerden farklı öğrencilerdir.
:::

## Regresyon yanılgısı

::: pitfall pit:lsl-fallacy (Regresyon yanılgısı)
Uç bir sonuçtan sonra, arada ne yaparsak yapalım, bir sonraki sonuç genellikle daha az uçtur. Bu değişimi arada yapılan bir eyleme bağlamak bir hatadır. Bu hataya regresyon yanılgısı denir.
:::

::: example ex:lsl-coach (Övgü ve eleştiri)
Uydurma bir antrenör, oyuncuları en iyi maçlarından sonra över, en kötü maçlarından sonra eleştirir. Övgüden sonra oyuncuların çoğu zaman daha kötü, eleştiriden sonra çoğu zaman daha iyi oynadığını fark eder ve eleştirinin işe yaradığı sonucuna varır. Oysa en iyi maçlar kısmen şanstı, en kötü maçlar da öyle. Regresyon etkisi yüzünden bir sonraki maç her iki durumda da, övgüyle, eleştiriyle ya da hiçbir şeyle, ortalamaya daha yakındır.
:::

Aynı hata, kendini en kötü hissettiğinde tedaviye başlayan hastalarda ve en kötü yıllarından sonra yardım alan okullarda da görülür. Çok kaza olan bir yıldan sonra hız kamerası konan yollarda da görülür. Bir eylemin gerçek etkisini bulmak için, Bölüm 1'deki gibi, aynı uç başlangıca sahip ama hiçbir eylem uygulanmayan bir kontrol grubuyla karşılaştırırız.

::: check chk:lsl-regression
Büyük bir okulun öğrencileri için iki sınavın puanlarının ortalaması 60, standart sapması 10 ve korelasyon katsayısı $r = 0.5$'tir (uydurma sayılar). (a) İlk sınavda 80 alan bir öğrencinin ikinci puanını tahmin edin. (b) İlk sınavda 45 alan bir öğrencinin ikinci puanını tahmin edin. (c) Bir öğrenci ikinci sınavda 80 almıştır. İlk puanını tahmin edin.
:::
