---
title: Problemler için şerit modelleri
source: content/S11-expressions-and-equations/09-word-problems/02-bar-models-for-problems.md
source_hash: "098e9ece"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bölüm 2'de ifadeler için [[bar-model|şerit modelleri]] çizdiniz. Şerit modeli, denklemi yazdığınız 2. adımda da size yardımcı olur. Bilinmeyen için bir şerit çizin. Öbür miktarları bundan yola çıkarak çizin ve eşit miktarlara eşit uzunluklar verin. Sonra denklemi şeritlerden okuyun.

## Yaşlar

Mia'nın yaşı Leo'nunkinin üç katı. İkisinin yaşları toplamı 32. Her biri kaç yaşında? @fig:wor-ages içinde iki yaş ölçekli olarak çizilmiştir.

::: figure fig:wor-ages {fig=s11-wor-ages width=0.7}
Leo'nun yaşı bir şerit, Mia'nın yaşı aynı şeritten üç tane. Dört şeridin toplamı 32 yıldır.
:::

::: example ex:wor-ages (Mia ve Leo)
Adım 1. Leo'nun yıl cinsinden yaşı $\ell$ olsun. O zaman Mia'nın yaşı $3\ell$ yıldır.

Adım 2. Şeritler $\ell + 3\ell = 32$, yani $4\ell = 32$ denklemini verir.

Adım 3. 4'e bölün: $\ell = 8$.

Adım 4. Leo 8, Mia 24 yaşındadır. Kontrol: $24 = 3 \cdot 8$ ve $8 + 24 = 32$.
:::

## Bir toplam ve bir fark

İki sayının toplamı 50'dir ve büyük sayı küçük sayıdan 14 fazladır. Bu sayılar kaçtır? Euler, bu tür bir problemi kendi problem listesinin başına koymuştur [@euler1984, Part I, Section IV, Chapter III]. @fig:wor-sum-diff şeritleri gösteriyor.

::: figure fig:wor-sum-diff {fig=s11-wor-sum-diff width=0.7}
Büyük şerit, küçük şerit ve 14 fazlasıdır. 14'ü kesip çıkarırsanız geriye iki eşit şerit kalır ve bunlar $50 - 14 = 36$ eder.
:::

::: example ex:wor-sum-diff (Toplamı ve farkı bilinen iki sayı)
Adım 1. Küçük sayı $s$ olsun. O zaman büyük sayı $s + 14$'tür.

Adım 2. İki şeridin toplamı 50'dir, bu yüzden $s + (s + 14) = 50$, yani $2s + 14 = 50$ olur.

Adım 3. 14 çıkarın: $2s = 36$. 2'ye bölün: $s = 18$.

Adım 4. Sayılar 18 ve 32'dir. Kontrol: $18 + 32 = 50$ ve $32 - 18 = 14$.
:::

Şeritler, denklemdeki adımların aynısını gösterir. 14'ü kesip çıkarmak “14 çıkarın” adımı, iki eşit şeridin yarısını almak da “2'ye bölün” adımıdır.

## İki katı

Sam'in parası Tia'nınkinin iki katı. Sam, Tia'ya 10 lira veriyor ve sonra paraları eşit oluyor. Her birinin başlangıçta ne kadar parası vardı? Burada bilinmeyen, Bölüm 7'deki gibi denklemin iki tarafında da yer alır. @fig:wor-twice, hediyeden önceki ve sonraki şeritleri gösteriyor.

::: figure fig:wor-twice {fig=s11-wor-twice width=0.85}
(a) Önce: Sam'in iki şeridi, Tia'nın bir şeridi var. (b) Sonra: Sam ikinci şeridinden Tia'ya 10 lira verir. İki sıra artık eşittir, bu yüzden Sam'in ikinci şeridi 10 liralık iki parçadır.
:::

::: example ex:wor-twice (Sam ve Tia)
Adım 1. Tia'nın lira cinsinden parası $t$ olsun. O zaman Sam'in $2t$ lirası vardır.

Adım 2. Hediyeden sonra Sam'in $2t - 10$ lirası, Tia'nın $t + 10$ lirası olur. Bunlar eşittir, bu yüzden model $2t - 10 = t + 10$ olur.

Adım 3. İki taraftan da $t$ çıkarın: $t - 10 = 10$. 10 ekleyin: $t = 20$.

Adım 4. Tia'nın 20 lirası, Sam'in 40 lirası vardı. Kontrol: hediyeden sonra Sam'in 30 lirası ve Tia'nın 30 lirası olur.
:::

Resim, denklem olmadan da cevabı verir. (b) panelinde Sam'in ikinci şeridi Tia'nın şeridiyle aynı uzunluktadır, yani $t$'dir. Aynı zamanda 10 liralık iki parçadır. Böylece $t = 20$ olur.

Ölçekli çizilmemiş bir şerit modeli sizi yanıltabilir. Mia'nın şeridini Leo'nunkinden kısa çizerseniz resim Mia'nın daha küçük yaşta olduğunu söyler ve yanlışlıkla $\ell = 3m$ yazabilirsiniz. Denklemi okumadan önce şeritleri doğru büyüklük sırasıyla çizin.

::: pitfall pit:wor-more-than (“Fazla” ve “katı” ifadelerini doğru yönde okuyun)
“Ayşe'nin parası Eren'inkinden 5 lira fazladır” ifadesi $a = b + 5$ anlamına gelir, $b = a + 5$ değil. “Mia'nın yaşı Leo'nunkinin 3 katıdır” ifadesi $m = 3\ell$ anlamına gelir, $\ell = 3m$ değil. Denkleminizi küçük bir sayıyla deneyin. Leo 1 yaşında ise Mia 3 yaşındadır ve $m = 3\ell$ denklemi $3 = 3 \cdot 1$ verir. Öbür denklem $1 = 3 \cdot 3$ verir ki bu yanlıştır.
:::

::: check chk:wor-bars
1. Kim'in çıkartma sayısı Lou'nunkinin 4 katı. Birlikte 45 çıkartmaları var. Şeritleri çizin ve iki sayıyı bulun.
2. İki sayının toplamı 30'dur ve biri diğerinden 6 fazladır. Bu sayıları bulun.
3. Bir sınıfta kızların sayısı erkeklerin sayısından 7 fazladır. Kız sayısı $k$ ve erkek sayısı $e$ ise hangi denklem doğrudur: $k = e + 7$ mi, $e = k + 7$ mi?
:::
