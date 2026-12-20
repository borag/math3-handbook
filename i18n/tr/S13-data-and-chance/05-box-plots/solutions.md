---
title: Çözümler
source: content/S13-data-and-chance/05-box-plots/solutions.md
source_hash: "90fdbc86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:box-five
1. Sıraya dizersek: 1, 3, 5, 7, 8, 9, 12. Ortanca 7'dir, alt yarı 1, 3, 5 için $Q_1 = 3$ olur, üst yarı 8, 9, 12 için $Q_3 = 9$ olur. Beş sayı özeti 1, 3, 7, 9, 12'dir.
2. Ortanca $(7 + 9) \div 2 = 8$'dir. Alt yarı 4, 6, 6, 7 için $Q_1 = 6$ olur, üst yarı 9, 10, 11, 15 için $Q_3 = (10 + 11) \div 2 = 10.5$ olur. Beş sayı özeti 4, 6, 8, 10.5, 15'tir.
3. Her uzunluk 10 ile çarpılır, bu yüzden @prop:box-scale uyarınca beş sayı özeti 120, 150, 180, 220, 300 mm olur.
4. Açıklık $20 - 3 = 17$'dir, çeyrekler açıklığı ise $14 - 8 = 6$'dır.
:::

::: answer chk:box-plots
1. Beş sayı özeti 12, 20, 26, 35, 50'dir. Çeyrekler açıklığı $35 - 20 = 15$'tir.
2. Değerlerin yaklaşık dörtte biri 12 ile 20 arasındadır, yaklaşık dörtte üçü 20 ile 50 arasındadır.
3. Hayır. Her bıyık değerlerin yaklaşık dörtte birini içerir. Sağ bıyıktaki değerler daha çok yayılmıştır.
4. Hayır. @fig:box-same içinde A verisinde hiçbir değer bir başkasından daha sık görülmez, B verisinin ise 2 ve 8 olmak üzere iki tepe değeri vardır. Yine de kutu grafikleri aynıdır.
:::

::: answer chk:box-outliers
1. Çeyrekler açıklığı 6'dır ve $1.5 \times 6 = 9$ olur. Sınırlar $10 - 9 = 1$ ve $16 + 9 = 25$'tir.
2. 0 ve 30 değerleri. 3 ve 24 değerleri sınırların içinde kalır.
3. Ortanca 6.5'tir, $Q_1 = 5.5$ ve $Q_3 = 8.5$ olur. Çeyrekler açıklığı 3'tür ve sınırlar 1 ile 13'tür. 30 değeri aykırı değerdir ve sağ bıyık 9'da durur.
4. O zaman $Q_1 = Q_3$ olur ve iki sınır da bu sayıya eşittir. Bu sayıdan farklı her değer aykırı değerdir.
:::

::: answer chk:box-compare
1. Ortanca daha büyük olan grup Q'dur: 22'ye karşı 18. Çeyrekler açıklığı daha büyük olan da Q grubudur: $26 - 15 = 11$'e karşı $21 - 14 = 7$.
2. Q'nun ortancası olan 22, P'nin $Q_3$ değeri olan 21'den büyüktür. Bu yüzden Q'nun değerlerinin en az yarısı 21'den büyüktür.
3. İki farklı ölçekte sayfadaki aynı yer farklı değerleri gösterir, bu yüzden göz yanlış şeyleri karşılaştırır.
4. Örneğin: “İki grubun merkezi aynıdır ama ikinci grubun değerleri daha çok yayılmıştır.”
:::

::: solution exr:box-five-odd
Sıraya dizersek: 9, 11, 13, 14, 17, 19, 20, 22, 25. Ortanca beşinci değerdir, yani 17. Alt yarı 9, 11, 13, 14 için $Q_1 = (11 + 13) \div 2 = 12$ olur. Üst yarı 19, 20, 22, 25 için $Q_3 = (20 + 22) \div 2 = 21$ olur. Beş sayı özeti 9, 12, 17, 21, 25'tir.
:::

::: solution exr:box-five-even
Sıraya dizersek: 26, 28, 29, 30, 31, 33, 35, 38, 40, 45. Ortanca $(31 + 33) \div 2 = 32$'dir. Alt yarı 26, 28, 29, 30, 31 için $Q_1 = 29$ olur, üst yarı 33, 35, 38, 40, 45 için $Q_3 = 38$ olur. Beş sayı özeti 26, 29, 32, 38, 45'tir.
:::

::: solution exr:box-draw-one
5'ten 30'a kadar eşit adımlı bir ölçek çizin. Üstüne, 12'den 21'e giden ve 17'de bir çizgiyle bölünen bir kutu çizin. 9'dan 12'ye bir bıyık, 21'den 25'e bir bıyık çizin. Sağ bıyık sol bıyıktan biraz daha uzundur.
:::

::: solution exr:box-read
Beş sayı özeti 4, 9, 11, 15, 24'tür. Açıklık $24 - 4 = 20$'dir, çeyrekler açıklığı ise $15 - 9 = 6$'dır.
:::

::: solution exr:box-fences-find
Çeyrekler açıklığı 8'dir ve $1.5 \times 8 = 12$ olur. Sınırlar $20 - 12 = 8$ ve $28 + 12 = 40$'tır. Aykırı değerler 8'in altındaki 6 ve 40'ın üstündeki 41 olurdu. 9 ve 39 değerleri sınırların içinde kalır.
:::

::: solution exr:box-grams
Bir gram 0.001 kg'dır, bu yüzden @prop:box-scale uyarınca her sayı 0.001 ile çarpılır. Beş sayı özeti 0.15, 0.18, 0.2, 0.23, 0.26 kg olur.
:::

::: solution exr:box-true-false
1. Doğru. Kutu $Q_1$'den $Q_3$'e uzanır ve değerlerin yaklaşık yarısı çeyrekler arasında yer alır.
2. Yanlış. Her bıyık değerlerin yaklaşık dörtte birini içerir. Daha uzun bir bıyıkta değerler daha çok yayılmıştır.
3. Yanlış. Çizgi ortancadadır.
:::

::: solution exr:box-outliers-data
Sıraya dizersek: 2, 12, 15, 16, 17, 18, 18, 19, 20, 21, 35. Ortanca altıncı değerdir, yani 18. Alt yarı 2, 12, 15, 16, 17 için $Q_1 = 15$ olur, üst yarı 18, 19, 20, 21, 35 için $Q_3 = 20$ olur. Beş sayı özeti 2, 15, 18, 20, 35'tir.

Çeyrekler açıklığı 5'tir ve $1.5 \times 5 = 7.5$ olur. Sınırlar $15 - 7.5 = 7.5$ ve $20 + 7.5 = 27.5$'tir. Bu yüzden 2 ve 35 aykırı değerdir.

Kutu grafiğinde kutu 15'ten 20'ye uzanır ve ortanca 18'dedir. Sol bıyık 12'den 15'e, sağ bıyık 20'den 21'e gider. 2 ve 35 değerleri ayrı noktalardır.
:::

::: solution exr:box-make-two
Örneğin 1, 3, 5, 5, 6, 7, 7, 9, 12 ve 1, 4, 4, 4, 6, 8, 8, 8, 12. İkisinde de ortanca beşinci değerdir, yani 6. 1, 3, 5, 5 ve 1, 4, 4, 4 alt yarılarının ortancası da 4'tür, 7, 7, 9, 12 ve 8, 8, 8, 12 üst yarılarının ortancası da 8'dir.
:::

::: solution exr:box-typo
35 yerine 25 yazılınca veriler sıralı olarak 2, 12, 15, 16, 17, 18, 18, 19, 20, 21, 25 olur. Ortanca ve çeyrekler 18, 15 ve 20 olarak kalır. Yalnızca en büyük değer değişir: 35'ten 25'e. Sınırlar 7.5 ve 27.5 olarak kalır, bu yüzden 25 aykırı değer değildir, 2 ise hâlâ aykırı değerdir. Kutu grafiğinde sağ bıyık artık 20'den 25'e gider ve sağda nokta yoktur.
:::

::: solution exr:box-tests
8A'nın ortancası olan 61, 8B'nin ortancası olan 58'den biraz büyüktür. 8A'nın notları çok daha fazla yayılmıştır: çeyrekler açıklığı 18'e karşı 7, açıklığı ise 53'e karşı 37'dir. 8B'nin 55'ten 62'ye uzanan kutusu, 8A'nın 52'den 70'e uzanan kutusunun içinde kalır, bu yüzden orta yarılar büyük ölçüde örtüşür.
:::

::: solution exr:box-plants
1. Gübreli bitkilerde ortanca 28'dir, $Q_1 = (22 + 25) \div 2 = 23.5$ ve $Q_3 = (31 + 33) \div 2 = 32$ olur. Beş sayı özeti 18, 23.5, 28, 32, 35'tir. Çeyrekler açıklığı 8.5'tir ve $1.5 \times 8.5 = 12.75$ olur, bu yüzden sınırlar 10.75 ve 44.75'tir. Aykırı değer yoktur.

    Gübresiz bitkilerde ortanca 20'dir, $Q_1 = (15 + 17) \div 2 = 16$ ve $Q_3 = (24 + 25) \div 2 = 24.5$ olur. Beş sayı özeti 12, 16, 20, 24.5, 40'tır. Çeyrekler açıklığı 8.5'tir, bu yüzden sınırlar 3.25 ve 37.25'tir. 40 değeri aykırı değerdir.
2. İki kutu grafiğini de 10'dan 40'a kadar tek bir ölçeğin üstüne çizin. Gübresiz bitkilerde sağ bıyık 25'te durur ve 40 ayrı bir nokta olur.
3. Gübreli bitkilerin ortancası olan 28, gübresiz bitkilerin $Q_3$ değeri olan 24.5'ten büyüktür. Bu yüzden gübreli bitkilerin en az yarısı 24.5 cm'den uzundur. Gerçekten de 9 bitkiden 7'si bu kadar uzundur, gübresiz bitkilerde ise yalnızca 2 bitki bu kadar uzundur.
:::

::: solution exr:box-count
Her parça 40 öğrencinin yaklaşık dörtte birini, yani yaklaşık 10 öğrenciyi içerir. Yaklaşık 10 öğrencinin 12 dakikadan fazlaya ihtiyacı olmuştur ve yaklaşık 10 öğrencinin 10 ile 12 dakika arasında ihtiyacı olmuştur. Yaklaşık dörtte üçünün, yani 30 öğrencinin 7 dakikadan fazlaya ihtiyacı olmuştur.
:::

::: solution exr:box-shape
Sol bıyık ve kutu kısadır, 12'den 30'a uzanan sağ bıyık ise uzundur. Veri sağa çarpıktır: çoğu değer küçüktür ve birkaç büyük değer uzaklara yayılmıştır. Bölüm 3'te olduğu gibi, büyük değerler aritmetik ortalamayı yukarı çeker, bu yüzden aritmetik ortalamanın ortancadan büyük olmasını bekleriz.
:::

::: solution exr:box-cities
İki şehirde de ortanca 25 derecedir. X şehrinde çeyrekler açıklığı $27 - 22 = 5$, açıklık $31 - 18 = 13$'tür. Y şehrinde bunlar $30 - 19 = 11$ ve $38 - 10 = 28$'dir. X şehrinin sıcaklıkları çok daha az değişir, bu yüzden Leo X şehrinde yaşamayı tercih eder.
:::

::: solution exr:box-iqr-zero
Alt yarı 5, 5, 5, 5 için $Q_1 = 5$ olur, ortanca 5'tir, üst yarı 5, 5, 5, 9 için $Q_3 = 5$ olur. Beş sayı özeti 5, 5, 5, 5, 9'dur. Çeyrekler açıklığı 0'dır, bu yüzden iki sınır da 5'tir ve 9 değeri aykırı değerdir. Cevap bir bakımdan yerindedir: 9, diğerlerinden farklı olan tek değerdir. Ama kural 6'yı da aykırı değer sayardı. Orta yarıda hiç yayılma yoksa kural iyi bir rehber değildir.
:::

::: solution exr:box-metres
Bir santimetre 0.01 m'dir, bu yüzden @prop:box-scale uyarınca her sayı 0.01 ile çarpılır. Beş sayı özeti 1.28, 1.42, 1.52, 1.63, 1.82 m olur. 7A'nın santimetre cinsinden sınırları 110.5 ve 194.5'tir, metre cinsinden 1.105 ve 1.945 olur. @prop:box-units ile söylendiği gibi, metre cinsinden de santimetre cinsinden de hiçbir atlayış aykırı değer değildir.
:::

::: hint exr:box-five-unique
Değerlere sıralı olarak $a, b, c, d, e$ deyin. Bunlardan hangileri beş sayıdır ya da beş sayıyı verir?
:::

::: solution exr:box-five-unique
Sıralı değerler $a, b, c, d, e$ olsun. En küçük değer $a = 2$, en büyük değer $e = 12$ ve ortanca üçüncü değer olan $c = 7$'dir. Alt yarı $a, b$'dir, bu yüzden $Q_1 = (2 + b) \div 2 = 4$ ve $b = 6$ olur. Üst yarı $d, e$'dir, bu yüzden $Q_3 = (d + 12) \div 2 = 10$ ve $d = 8$ olur. Demek ki veri 2, 6, 7, 8, 12 olmalıdır. 5 değerde beş sayı her değeri belirler, bu yüzden 5 değerli iki farklı veri kümesinin kutu grafiği hiçbir zaman aynı olmaz. @prop:box-same-plot ispatı daha çok değere ihtiyaç duyar.
:::

::: hint exr:box-half-inside
Alt çeyrek, alt yarının ortancasıdır. Alt yarının kaç değeri en az $Q_1$ kadardır? @prop:box-median-above ispatını kullanın.
:::

::: solution exr:box-half-inside
Alt yarının ve üst yarının her birinde $h$ değer olsun. @prop:box-median-above ispatındaki gibi, alt yarının değerlerinin en az yarısı, yani en az $\dfrac{h}{2}$ değer, ortancası olan $Q_1$'e eşit ya da ondan büyüktür. Bu değerler aynı zamanda verinin ortancasından büyük değildir ve ortanca da $Q_3$'ten büyük değildir. Aynı biçimde üst yarının en az $\dfrac{h}{2}$ değeri $Q_3$'e eşit ya da ondan küçüktür ve bunlar ortancaya eşit ya da ondan büyüktür, yani en az $Q_1$ kadardır. Birlikte, en az $h$ değer $Q_1$ ile $Q_3$ arasındadır.

Değer sayısı $n$ çift olduğunda $h = \dfrac{n}{2}$ olur, bu da değerlerin yarısıdır. $n$ tek olduğunda $h = \dfrac{n - 1}{2}$ olur ve ortanca da $Q_1$ ile $Q_3$ arasında yer alır. O zaman orada en az $\dfrac{n + 1}{2}$ değer vardır, bu da yarıdan fazladır.

$Q_1$ ile $Q_3$ arasındaki bir değer hiçbir zaman aykırı değer değildir, çünkü alt sınır en çok $Q_1$ kadardır ve üst sınır en az $Q_3$ kadardır. Bu yüzden değerlerin en az yarısı aykırı değer değildir ve en çok yarısı aykırı değer olabilir.
:::

::: hint exr:box-mean-outside
Çok sayıda eşit değer ve çok uzakta bir değer alın.
:::

::: solution exr:box-mean-outside
1, 1, 1, 1, 1, 1, 1, 100 değerlerini alın. Üst yarı 1, 1, 1, 100'dür, bu yüzden $Q_3 = 1$ olur ve bütün kutu 1'dedir. Aritmetik ortalama $107 \div 8$, yani yaklaşık 13.4'tür ve $Q_3$'ten büyüktür. Tek bir büyük değer, aritmetik ortalamayı kutunun çok sağına çeker.

Ortanca hiçbir zaman kutunun dışında kalamaz. Bölüm 4'te olduğu gibi $Q_1 \leq$ ortanca $\leq Q_3$ olur, çünkü çeyrekler, ortancanın altındaki ve üstündeki değerlerin ortancalarıdır.
:::
