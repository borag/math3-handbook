---
title: Çeyrekler açıklığı
source: content/S13-data-and-chance/04-range-quartiles/03-spr-iqr.md
source_hash: "6e506b4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ödev sürelerinin açıklığı $44 - 20 = 24$ dakikadır. Bu değer yalnızca iki öğrenciye bağlıdır: en hızlı olana ve en yavaş olana. Çeyrekler sınıfın ortadaki yarısını anlatır ve aralarındaki uzaklık, yayılımın ikinci bir ölçüsüdür. @fig:spr-iqr ikisini de gösteriyor.

::: figure fig:spr-iqr {fig=s13-spr-iqr width=1}
12 öğrencinin ödev süreleri. 24 dakikalık açıklık bütün veriyi kapsar. 10 dakikalık çeyrekler açıklığı, $Q_1 = 26$ ile $Q_3 = 36$ arasındaki boyalı orta yarıyı kapsar.
:::

## Ortadaki yarının yayılımı

::: definition def:spr-iqr (Çeyrekler açıklığı) {lean="none: the school name for the upper quartile minus the lower quartile of data"}
Nicel verinin **çeyrekler açıklığı**, üst çeyrek ile alt çeyreğin farkıdır: $Q_3 - Q_1$.
:::

Ödev süreleri için çeyrekler açıklığı $36 - 26 = 10$ dakikadır. @prop:spr-order gereğince bu değer hiçbir zaman negatif olmaz ve açıklıktan büyük olmaz.

Bir öğrenci çok daha uzun çalışsaydı ne olurdu? @fig:spr-outlier en uzun süreyi 44 dakikadan 80 dakikaya çıkarıyor. Açıklık 24'ten 60'a büyür ama çeyrekler açıklığı 10 olarak kalır.

::: figure fig:spr-outlier {fig=s13-spr-outlier width=1}
Üstte: 12 ödev süresi, açıklık 24 ve çeyrekler açıklığı 10. Altta: en uzun süre 44 yerine 80. Açıklık 60'a büyür, çeyrekler açıklığı 10 olarak kalır.
:::

::: proposition prop:spr-iqr-resists (Çeyrekler açıklığı bir aykırı değerden etkilenmez)
Verinin $n \geq 6$ değeri var. En büyük değer $d$ kadar arttığında açıklık $d$ kadar artar; çeyrekler, ortanca ve çeyrekler açıklığı değişmez.
:::

::: proof
En küçük değer aynı kalır, en büyük değer $d$ kadar büyür, bu yüzden açıklık $d$ kadar büyür. En büyük değer en büyük olarak kalır, bu yüzden bütün değerler sıralarını korur. Alt yarı ve ortanca son sırayı kullanmaz, bu yüzden $Q_1$ ve ortanca değişmez. $n \geq 6$ olduğundan üst yarıda en az 3 değer vardır. Bu yarının en büyük değeri $d$ kadar büyür ama üst yarının ortancası yalnızca ortadaki sıraları kullanır. 3 ya da daha fazla değer olduğunda ortadaki sıralar son sıra değildir. Böylece $Q_3$ değişmez, $Q_3 - Q_1$ de değişmez.
:::

Aynı ispat, en küçük değer küçüldüğünde de işler. Demek ki çeyrekler açıklığı, ortanca gibi, aykırı değerlerden az etkilenir. Ortanca ile çeyrekler açıklığının iyi bir çift olmasının nedeni budur: verinin ortasını ve ortanın yayılımını anlatırlar ve birkaç garip değer onları yerinden oynatmaz.

::: example ex:spr-compare (İki sınıfı karşılaştırmak)
Bir atlama testinde A sınıfının çeyrekleri 142 cm ve 168 cm, açıklığı 70 cm'dir. B sınıfının çeyrekleri 150 cm ve 162 cm, açıklığı 80 cm'dir. Hangi sınıf daha düzenli atlıyor?

Adım 1. A sınıfının çeyrekler açıklığı $168 - 142 = 26$ cm'dir. B sınıfı için $162 - 150 = 12$ cm'dir.

Adım 2. B sınıfının ortadaki yarısı 12 cm içine sığar. Bu, A sınıfının 26 cm'sinin yarısından azdır.

Adım 3. B sınıfının açıklığı daha büyüktür ama bu bir ya da iki öğrenciden gelebilir. Ortadaki yarılar B sınıfının daha düzenli atladığını gösterir.
:::

::: example ex:spr-not-half-range (Örnek olmayan bir durum: açıklığın yarısı)
Kim, çeyrekler açıklığının verinin yarısını kapsadığı için açıklığın yarısı olduğunu söylüyor. Ödev süreleri için açıklığın yarısı 12'dir ama çeyrekler açıklığı 10'dur. Süre 80 dakikaya değiştikten sonra açıklığın yarısı 30'dur ve çeyrekler açıklığı hâlâ 10'dur. Değerlerin ortadaki yarısı, sayı doğrusunun ortadaki yarısı değildir.
:::

::: pitfall pit:spr-iqr-two-numbers (Çeyrekler açıklığı tek bir sayıdır)
Leo şöyle yazıyor: “Çeyrekler açıklığı 26 ile 36 arasıdır.” Bunlar iki çeyrektir. Çeyrekler açıklığı bunların farkıdır, yani 10 dakikadır. Açıklıkta olduğu gibi, birimiyle birlikte tek bir sayı verin.
:::

::: check chk:spr-iqr
1. 4, 7, 8, 10, 12, 15, 16, 19 verisinin çeyrekler açıklığını bulun.
2. Bir veride $Q_1 = 35$ ve çeyrekler açıklığı 18'dir. $Q_3$ değerini bulun.
3. 2, 3, 5, 6, 7, 9, 10 verisinde 10 değeri 50 oluyor. Açıklık ile çeyrekler açıklığından hangisi değişir?
4. Çeyrekler açıklığı neden hiçbir zaman açıklıktan büyük olmaz?
:::
