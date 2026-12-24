---
title: Çözümler
source: content/S14-linear-functions/06-two-conditions/solutions.md
source_hash: "e0b72170"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:tcs-systems
1. Yalnızca $(4, 3)$: $4 + 3 = 7$ ve $4 - 3 = 1$. Öbür ikililer birinci denklemi sağlar ama ikincisini sağlamaz: $3 - 4 = -1$, $5 - 2 = 3$ ve $8 - (-1) = 9$.
2. $x + y = 20$ ve $x - y = 6$. @prop:tcs-steps önermesini $a = 1$ ve $b = -1$ ile uygularsak $x = \frac{6 + 20}{1 + 1} = 13$ ve $y = 7$ bulunur. Kontrol: $13 + 7 = 20$ ve $13 - 7 = 6$.
3. 1'lik madenî paraların sayısına $x$, 2'lik madenî paraların sayısına $y$ deyin. O zaman $x + y = 12$ ve $x + 2y = 19$. Buradan $x = \frac{19 - 24}{1 - 2} = 5$ ve $y = 7$. Kontrol: $5 + 14 = 19$.
4. $x + y = 5$ olan her ikili için $3x + 3y = 3(x + y) = 15$ olur. Bu yüzden birinci denklemin her çözümü, örneğin $(0, 5)$ ya da $(1, 4)$, sistemin de çözümüdür.
:::

::: answer chk:tcs-graph
1. Doğrular $(2, 3)$ noktasında kesişir. Kontrol: $2 + 1 = 3$ ve $-2 + 5 = 3$.
2. Doğrular $y = -2x + 4$ ve $y = x + 1$'dir. $(1, 2)$ noktasında kesişirler. Kontrol: $2 + 2 = 4$ ve $1 - 2 = -1$.
3. Evet: $4 \times 1 - 1 = 3$ ve $1 + 2 = 3$. Kesin çözüm $4x - 1 = x + 2$ denkleminden gelir: $3x = 3$, $x = 1$ ve $y = 3$. Burada grafikten okunan değer kesin çıktı.
4. $x = -2$ için ikinci doğruda $y = 3 \times (-2) + 4 = -2$ olur. Doğrular $(-2, -2)$ noktasında kesişir.
:::

::: answer chk:tcs-how-many
1. Çözüm yok: eğimlerin ikisi de 3'tür, y-kesişimleri olan 1 ve $-2$ ise farklıdır.
2. İki denklem de $y = \tfrac{1}{2}x - 2$ verir, bu yüzden sonsuz çoklukta çözüm vardır.
3. Tam olarak bir tane, çünkü 4 ve $-1$ eğimleri farklıdır. $4x = -x + 5$ denkleminden $x = 1$ ve $y = 4$ bulunur.
4. İkinci denklem $3y = 6x - 9$ verir, yani $y = 2x - 3$. $b = -3$ için sonsuz çoklukta çözüm vardır. Diğer her $b$ için doğrular paraleldir ve çözüm yoktur.
:::

::: answer chk:tcs-stories
1. $x + y = 25$ ve $y = 4x$. O zaman $x + 4x = 25$, yani $x = 5$ ve $y = 20$.
2. Tavukların sayısına $x$, ineklerin sayısına $y$ deyin. O zaman $x + y = 5$ ve $2x + 4y = 16$, yani $x + 2y = 8$. Buradan $x = \frac{8 - 10}{1 - 2} = 2$ ve $y = 3$. Kontrol: $4 + 12 = 16$ bacak.
3. 3'e bölün: $x + 2y = 7$. $(1, 3)$ ikilisi iki biçimi de sağlar: $3 + 18 = 21$ ve $1 + 6 = 7$.
4. Kalemlerin sayısına $x$, defterlerin sayısına $y$ deyin. O zaman $x + y = 8$ ve $3x + 5y = 30$. Buradan $x = \frac{30 - 40}{3 - 5} = 5$ ve $y = 3$. Kontrol: $15 + 15 = 30$.
:::

::: solution exr:tcs-check
Yalnızca $(2, 5)$: $6 + 5 = 11$ ve $2 + 5 = 7$. $(3, 4)$ için $9 + 4 = 13$. $(1, 7)$ için $3 + 7 = 10$. $(4, -1)$ için $12 - 1 = 11$ ama $4 - 1 = 3$, 7 değil.
:::

::: solution exr:tcs-write
1. $x + y = 30$ ve $x - y = 8$. Sayılar 19 ve 11'dir.
2. Bir sayıya $x$, öbürüne $y$ deyin: $y = 2x + 3$ ve $x + y = 18$. O zaman $x + 2x + 3 = 18$, yani $x = 5$ ve $y = 13$. Kontrol: $13 = 2 \times 5 + 3$ ve $5 + 13 = 18$.
:::

::: solution exr:tcs-graph1
1. $(2, 4)$. Kontrol: $2 + 2 = 4$ ve $-4 + 8 = 4$.
2. $y = -x + 3$ ve $y = 2x$ doğruları $(1, 2)$ noktasında kesişir. Kontrol: $1 + 2 = 3$ ve $2 \times 1 = 2$.
3. $(4, 3)$. Kontrol: $4 - 1 = 3$.
:::

::: solution exr:tcs-count1
1. Çözüm yok: doğrular paraleldir.
2. Tam olarak bir tane, $(2, 2)$.
3. Sonsuz çoklukta: ikinci denklem, birinci denklemin iki yanının 2 ile çarpılmış hâlidir.
4. Tam olarak bir tane, $(2, 5)$.
:::

::: solution exr:tcs-table
$x + y = 8$ için değer $3x + 5(8 - x) = 40 - 2x$ olur.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| $y$ | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| $3x + 5y$ | 40 | 38 | 36 | 34 | 32 | 30 | 28 | 26 | 24 |

$(4, 4)$ ikilisi 32 verir. Hiçbir doğal sayı ikilisi 29 vermez: $40 - 2x$ değeri her doğal sayı $x$ için çifttir ve 29 tektir.
:::

::: solution exr:tcs-vertical
Birinci sistemde $x = -1$, bu yüzden $-2 + 3y = 7$, $3y = 9$ ve $y = 3$. Çözüm $(-1, 3)$'tür. İkinci sistemde $y = -2$, bu yüzden $x + 2 = 5$ ve $x = 3$. Çözüm $(3, -2)$'dir.
:::

::: solution exr:tcs-scale
1. $2x + 3y = 5$. $(1, 1)$ ikilisi iki biçimi de sağlar: $4 + 6 = 10$ ve $2 + 3 = 5$.
2. $3x + 2y = 6$.
:::

::: solution exr:tcs-coins
2'lik madenî paraların sayısına $x$, 5'lik madenî paraların sayısına $y$ deyin. O zaman $x + y = 15$ ve $2x + 5y = 54$. @prop:tcs-steps önermesine göre $x = \frac{54 - 75}{2 - 5} = 7$ ve $y = 8$. Kontrol: $14 + 40 = 54$.
:::

::: solution exr:tcs-exact
Doğrular $(1, 1)$ yakınında kesişiyor gibi görünür. $3x - 2 = -2x + 4$ denkleminden $5x = 6$ bulunur, yani $x = \tfrac{6}{5}$ ve $y = \tfrac{18}{5} - 2 = \tfrac{8}{5}$. İkinci denklemi kontrol edin: $-\tfrac{12}{5} + \tfrac{20}{5} = \tfrac{8}{5}$. Çözüm $(\tfrac{6}{5}, \tfrac{8}{5})$'tir.
:::

::: solution exr:tcs-ages
Oğlun yaşına $x$, annenin yaşına $y$ deyin. O zaman $y = x + 26$ ve $x + y = 50$. Buradan $2x + 26 = 50$, $x = 12$ ve $y = 38$. Oğul 12, anne 38 yaşındadır.
:::

::: solution exr:tcs-perimeter
Genişliğe $x$ cm, uzunluğa $y$ cm deyin. O zaman $2x + 2y = 46$, yani $x + y = 23$, ve $y = 2x + 2$. Buradan $3x + 2 = 23$, $x = 7$ ve $y = 16$. Kontrol: $14 + 32 = 46$ ve $16 = 2 \times 7 + 2$. Genişlik 7 cm, uzunluk 16 cm'dir.
:::

::: solution exr:tcs-find-k
1. $k = 3$ için eğimler eşittir, y-kesişimleri olan 2 ve $-1$ ise farklıdır. Bu yüzden çözüm yoktur.
2. Hayır. Sonsuz çoklukta çözüm için eğimlerin de y-kesişimlerinin de eşit olması gerekir. 2 ve $-1$ ise hiçbir zaman eşit olmaz.
3. $x = 1$ için ikinci doğruda $y = 2$ olur. Birinci doğru, $k + 2 = 2$ olduğunda, yani $k = 0$ için $(1, 2)$ noktasından geçer.
:::

::: solution exr:tcs-standard
Birinci denklem $y = 3x - 4$'tür. $6x - 2y = 8$ ile, yani $y = 3x - 4$ ile sonsuz çoklukta çözüm vardır. $6x - 2y = 5$ ile, yani $y = 3x - \tfrac{5}{2}$ ile çözüm yoktur. $x + y = 4$ ile, yani $y = -x + 4$ ile tam olarak bir çözüm vardır: $3x - 4 = -x + 4$ denkleminden $x = 2$ ve $y = 2$ bulunur.
:::

::: solution exr:tcs-saving
$x$ hafta sonra Tuan'ın $5x + 20$, Canan'ın $7x + 12$ parası olur. $5x + 20 = 7x + 12$ denkleminden $2x = 8$ ve $x = 4$ bulunur. 4 hafta sonra ikisinin de 40 parası olur. Canan her hafta 5 biriktirirse $y = 5x + 12$ doğrusu Tuan'ın doğrusuna paralel olur. İkisinin parası hiçbir zaman eşit olmaz: Tuan hep 8 önde kalır.
:::

::: solution exr:tcs-nine
Fiyat $8p - 3$ ve aynı zamanda $7p + 4$'tür, yani $c = 8p - 3$ ve $c = 7p + 4$. O zaman $8p - 3 = 7p + 4$, yani $p = 7$ ve $c = 53$. Kontrol: $56 - 3 = 53$ ve $49 + 4 = 53$. 7 kişi vardır ve eşyanın fiyatı 53 madenî paradır.
:::

::: solution exr:tcs-rice
Karışımda birinci çeşitten $x$ kg, ikinci çeşitten $y$ kg olsun. O zaman $x + y = 20$ ve $3x + 5y = 76$. @prop:tcs-steps önermesine göre $x = \frac{76 - 100}{3 - 5} = 12$ ve $y = 8$. Kontrol: $36 + 40 = 76$. Karışımda birinci çeşitten 12 kg, ikinci çeşitten 8 kg vardır.
:::

::: solution exr:tcs-error
Birinci denklem sağlanır, $4 + 5 = 9$, ama ikincisi sağlanmaz: $8 + 20 = 28$, 26 değil. Bao, $x$ ile $y$'nin yerini değiştirmiş. @prop:tcs-steps önermesine göre $x = \frac{26 - 36}{2 - 4} = 5$ ve $y = 4$. Kontrol: $5 + 4 = 9$ ve $10 + 16 = 26$.
:::

::: hint exr:tcs-two-points
@prop:tcs-two-solutions önermesini kullanın, sonra $(1, 2)$ ve $(3, 6)$ noktalarından geçen doğruyu bulun.
:::

::: solution exr:tcs-two-points
Sistemin birbirinden farklı iki çözümü vardır, bu yüzden @prop:tcs-two-solutions gereği iki denklem de aynı doğruyu verir. Bu, $(1, 2)$ ve $(3, 6)$ noktalarından geçen doğrudur ve eğimi $\frac{6 - 2}{3 - 1} = 2$'dir. Denklemi $y - 2 = 2(x - 1)$, yani $y = 2x$'tir. $(5, 10)$ noktası bu doğru üzerindedir, bu yüzden $(5, 10)$ bir çözümdür. Çözümler, $(x, 2x)$ biçimindeki bütün ikililerdir.
:::

::: hint exr:tcs-sum-diff
1\. soru için @prop:tcs-steps önermesini $a = 1$ ve $b = -1$ ile kullanın. 2. soru için $s + d$'ye bakın.
:::

::: solution exr:tcs-sum-diff
1. @prop:tcs-steps önermesini $a = 1$, $b = -1$ ve $c = d$ ile uygularsak sistemin tam olarak bir çözümü olduğu görülür: $x = \frac{d + s}{2}$ ve $y = s - x = \frac{s - d}{2}$. Kontrol: $x + y = \frac{2s}{2} = s$ ve $x - y = \frac{2d}{2} = d$.
2. $x = \frac{s + d}{2}$ sayısı negatif değildir, bu yüzden doğal sayı olması için $s + d$'nin çift olması gerekir ve yeter. O zaman $s - d = (s + d) - 2d$ de çifttir. $y = \frac{s - d}{2}$ sayısının doğal sayı olması için $s - d$'nin çift olması ve $d \le s$ olması gerekir ve yeter. Demek ki çözümün bir doğal sayı ikilisi olması için $s$ ile $d$'nin ikisinin de çift ya da ikisinin de tek olması ve $d \le s$ olması gerekir ve yeter. Örneğin $s = 1$ ve $d = 3$ için $x = 2$ ve $y = -1$ bulunur.
3. Hayır: $15 + 4 = 19$ tek sayıdır. Çözüm $x = \tfrac{19}{2}$ ve $y = \tfrac{11}{2}$ olurdu.
:::

::: hint exr:tcs-three-lines
Üç denklemin de çözümü, ilk ikisinin de çözümüdür. Önce bu ikiliyi bulun.
:::

::: solution exr:tcs-three-lines
1. İlk iki denklem $x + 1 = -x + 5$ verir, yani $x = 2$ ve $y = 3$. Üçüncü denklem de sağlanır: $3 \times 2 - 3 = 3$. Demek ki $(2, 3)$ sistemin bir çözümüdür.
2. $y = x$ ve $y = -x$ doğruları $(0, 0)$ noktasında, $y = x$ ve $y = 1$ doğruları $(1, 1)$ noktasında, $y = -x$ ve $y = 1$ doğruları $(-1, 1)$ noktasında kesişir. Üçünün de çözümü ilk ikisini sağlardı, yani $(0, 0)$ olurdu. Ama $(0, 0)$, $y = 1$ denklemini sağlamaz. Bu yüzden üçünün birden oluşturduğu sistemin çözümü yoktur.
:::
