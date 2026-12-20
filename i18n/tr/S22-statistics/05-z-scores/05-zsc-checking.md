---
title: "Liste normale yakın mı?"
source: content/S22-statistics/05-z-scores/05-zsc-checking.md
source_hash: "08c4e85f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:zsc-percents ve @sec:zsc-percentiles kısımlarındaki yöntemler, listenin normale yakın olduğunu varsayar. Bölüm 4, ortalamadan en çok bir ve iki standart sapma uzakta kalan yüzdelere dayanan ilk bir test verdi. Burada iki test daha ekliyoruz: çeyreklerle yapılan test ve listenin tamamının normal yüzdeliklere göre çizildiği bir grafik.

## Çeyrekler testi

Ortalaması $\bar{x}$ ve standart sapması $\sigma$ olan normal bir liste için @sec:zsc-percentiles, ortancayı $\bar{x}$, çeyrekleri de $\bar{x} \pm 0.674\sigma$ olarak verir. Bu yüzden üç sayı çiftini karşılaştırın: listenin ortancasını $\bar{x}$ ile, listenin çeyreklerini $\bar{x} - 0.674\sigma$ ve $\bar{x} + 0.674\sigma$ ile. Normale yakın bir listede her çift birbirine yakındır. Ayrıca kutunun iki yarısı, yani $Q_1$'den ortancaya ve ortancadan $Q_3$'e olan kısımlar, uzunluk olarak birbirine yakındır.

::: example ex:zsc-check-heights (Boy listesi testi geçer)
@ex:nor-heights örneğindeki 20 boyun ortalaması 170.5 cm, standart sapması 7.41 cm'dir. Normal değerler $170.5 - 0.674 \cdot 7.41 = 165.5$, 170.5 ve $170.5 + 0.674 \cdot 7.41 = 175.5$'tir. S13'teki kurala göre listede $Q_1 = 165.5$, ortanca 170 ve $Q_3 = 175$'tir. Üç çift en çok 0.5 cm farklıdır. Bu, standart sapmanın onda birinden azdır (@fig:zsc-check (a)).
:::

::: example ex:zsc-check-waits (Bekleme süreleri testi geçemez)
@ex:nor-waits örneğindeki 20 bekleme süresi 2, 3, 3, 4, 4, 5, 5, 5, 6, 6, 7, 8, 9, 10, 12, 14, 17, 21, 26, 33 dakikadır. Ortalamaları 10, standart sapmaları 8.15'tir. Normal değerler $10 - 0.674 \cdot 8.15 = 4.5$, 10 ve $10 + 0.674 \cdot 8.15 = 15.5$'tir.

Alt yarı 2, 3, 3, 4, 4, 5, 5, 5, 6, 6 olduğundan $Q_1 = 4.5$'tir. Üst yarı 7, 8, 9, 10, 12, 14, 17, 21, 26, 33 olduğundan $Q_3 = 13$'tür. Ortanca $\frac{6 + 7}{2} = 6.5$'tir. Alt çeyrek uyuşur ama ortanca ortalamanın 3.5 dakika altındadır. 4.5 ile 6.5 arasındaki kutu kısa, 6.5 ile 13 arasındaki kutu uzundur. Listenin sağ tarafında uzun bir kuyruk vardır (@fig:zsc-check (b)).
:::

::: figure fig:zsc-check {fig=s22-zsc-check width=0.95}
Her listenin çeyrekleri ve ortancası (üstteki kutu), ortalaması ve standart sapması aynı olan normal bir listenin $\bar{x} \pm 0.674\sigma$ ve $\bar{x}$ değerleriyle (alttaki kutu) karşılaştırılıyor. (a) Boylar: kutular neredeyse aynı. (b) Bekleme süreleri: veri kutusu dengesiz.
:::

## Normal yüzdelik grafiği

Çeyrekler testi listenin üç noktasını kullanır. Bir grafik ise hepsini kullanabilir. Fikir, sıralı listedeki her değeri, normal bir listenin aynı yerde alacağı değerle karşılaştırmaktır.

::: definition def:zsc-plot (Normal yüzdelik grafiği)
Bir listenin $n$ değerini sıraya koyun: $x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}$. $i = 1, \dots, n$ için $z_i$, $\Phi(z_i) = \frac{i - \frac12}{n}$ olan sayı olsun. Listenin **normal yüzdelik grafiği**, $\big(z_i, x_{(i)}\big)$ biçimindeki $n$ noktanın kümesidir.
:::

Neden $i - \frac12$? $n$ değerden $i - 1$ tanesi $x_{(i)}$'nin altında, $n - i$ tanesi üstündedir. $x_{(i)}$'yi yarı altta, yarı üstte sayın. O zaman listenin $x_{(i)}$'nin altında kalan kısmı $\frac{i - \frac12}{n}$ olur. Bu durumda $z_i$, standart normal eğride $x_{(i)}$'nin listedeki yerine karşılık gelen yerdir. Örneğin $n = 20$ iken en küçük değer $\frac{0.5}{20} = 0.025$ alanıyla, yani $z_1 = -1.96$ ile eşleşir.

Liste ortalaması $\bar{x}$, standart sapması $\sigma$ olan bir normal listeye yakınsa $x_{(i)}$, $\bar{x} + z_i \sigma$ yüzdeliğine yakındır. Bu yüzden noktalar eğimi $\sigma$ olan $x = \bar{x} + \sigma z$ doğrusuna yakın durur. Bir doğrudan sapıp eğilen grafik, normal olmayan bir listeyi gösterir.

::: example ex:zsc-plots (İki grafik)
@fig:zsc-qq, boyların ve bekleme sürelerinin normal yüzdelik grafiklerini, her biri $x = \bar{x} + \sigma z$ doğrusuyla birlikte gösterir. Boylar doğrularına baştan sona yakın durur. Bekleme süreleri iki uçta doğrunun üstünde, ortada altındadır. Solda noktalar yataya yakındır: en kısa beklemeler birbirine yakındır ve 0'ın altına inemez. Sağda noktalar hızla yükselir: en uzun beklemeler birbirinden uzaktır. Bu eğilme, uzun bir sağ kuyruğun işaretidir.
:::

::: figure fig:zsc-qq {fig=s22-zsc-qq width=0.95}
20 değerin normal yüzdelik grafikleri. $x_{(i)}$ değeri düşey eksende, $z_i$ yatay eksendedir. Gri doğru $x = \bar{x} + \sigma z$ doğrusudur. (a) Boylar doğruya yakın durur. (b) Bekleme süreleri yukarı doğru eğilir. Bu, uzun bir sağ kuyruğun işaretidir.
:::

::: remark rem:zsc-qq (Bilgisayarla grafik)
İstatistik programları bu grafiği her liste için çizer. Adı çoğu zaman “normal kantil grafiği” ya da “Q-Q grafiği”dir. Bazı programlar $z_i$ için biraz farklı bir kural kullanır, bazıları da $z_i$'yi düşey eksene, değerleri yatay eksene koyar. Yorum aynıdır: düz bir bant, normale yakın demektir.
:::

::: pitfall pit:zsc-small-lists (Kısa listeler sallanır)
Normal bir evrenden gelen 10 ya da 20 değerlik bir liste tam olarak bir doğru üzerinde durmaz. En çok uçları sallanır, çünkü onları birkaç değer belirler. Bir uçtaki tek bir nokta yüzünden normallikten vazgeçmeyin. @fig:zsc-qq (b) içindeki gibi, birçok noktadan geçen belirgin bir eğilme arayın.
:::

::: check chk:zsc-checking
8 değerlik bir liste 1, 2, 2, 3, 3, 4, 9, 16'dır. (a) Normal yüzdelik grafiği için $z_1$ ve $z_8$ değerlerini bulun. (b) Listenin ortalaması 5, standart sapması 4.74'tür. Çeyrekler testiyle listenin normale yakın olup olmadığına karar verin.
:::
