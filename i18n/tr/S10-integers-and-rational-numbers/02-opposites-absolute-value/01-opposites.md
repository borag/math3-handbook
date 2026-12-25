---
title: Ters işaretli sayılar
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/01-opposites.md
source_hash: "c516a119"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir asansör 4 kat yukarı, sonra 4 kat aşağı gider. Bir dalgıç 6 m aşağı, sonra 6 m yukarı gider. Bir banka hesabına 50 lira yatırılır, sonra hesaptan 50 lira çekilir. Her durumda ikinci hareket birincinin tam tersidir ve başladığınız yere dönersiniz. Bu tür hareketler, birbirine ait çiftlerdir. Sayı doğrusunda $4$ ile bu şekilde eşleşen sayı hangisidir?

## 0'a göre ayna görüntüsü

Bölüm 1'de yarı doğrunun 0'a göre ayna görüntüsünü alarak sayı doğrusunun tamamını oluşturduk. 4'ün görüntüsü $-4$'tür. 0'a uzaklığı aynıdır, 4 birimdir, ama öbür taraftadır. @fig:opp-pairs, her biri 0'ın üzerinde kesikli bir yayla birleştirilen bu tür üç çifti gösterir. Yaylar, bir çiftteki iki sayının birbirine ait olduğunu gösterir.

::: figure fig:opp-pairs {fig=s10-opp-pairs width=1}
Üç ters işaretli sayı çifti: $1.5$ ve $-1.5$, $4$ ve $-4$, $6$ ve $-6$. Her yayın orta noktası 0'dadır, bu yüzden bir çiftteki iki sayı 0'dan aynı uzaklıktadır.
:::

::: definition def:opp-opposite (Bir sayının ters işaretli sayısı) {lean="none: school language for negation as the mirror image in 0; Lean has Neg.neg"}
Bir sayının **ters işaretli sayı**sı, 0'ın öbür tarafında, 0'dan aynı uzaklıkta bulunan sayıdır. 0'ın ters işaretli sayısı 0'ın kendisidir. Bir $a$ sayısının ters işaretli sayısını $-a$ diye yazar, onu “$a$'nın ters işaretli sayısı” diye okuruz.
:::

Yani $4$'ün ters işaretli sayısı $-4$, $-4$'ün ters işaretli sayısı $4$'tür. Bu iki sayı birbirinin ters işaretli sayısıdır. $4$ ve $-4$ için “ters işaretli sayılar” da deriz.

::: example ex:opp-opposites (Ters işaretli sayılar)
1. $9$'un ters işaretli sayısı $-9$'dur.
2. $-2.5$'in ters işaretli sayısı $2.5$'tir.
3. $\tfrac{3}{4}$'ün ters işaretli sayısı $-\tfrac{3}{4}$'tür.
4. $0$'ın ters işaretli sayısı $0$'dır, çünkü 0'ın kendisine uzaklığı 0'dır ve öbür tarafı yoktur.
:::

::: example ex:opp-not-opposite (Örnek olmayan bir durum)
Leo şöyle diyor: “4'ün ters işaretli sayısı $\tfrac{1}{4}$'dir, çünkü onu baş aşağı çevirirsiniz.” Ama $\tfrac{1}{4}$, 0'ın 4 ile aynı tarafındadır ve 0'dan aynı uzaklıkta değildir. Bu yüzden $\tfrac{1}{4}$, 4'ün ters işaretli sayısı değildir. $\tfrac{1}{4}$, 4'ün çarpmaya göre tersidir. Bununla kesirlerde bölmeyi öğrenirken karşılaşmıştınız.
:::

## Ters işaretli sayının ters işaretli sayısı

3'ün ters işaretli sayısını alın: bu $-3$'tür. Şimdi $-3$'ün ters işaretli sayısını alın. Bu, $-3$ ile 0'dan aynı uzaklıkta, öbür tarafta bulunan sayıdır, yani yine $3$'tür. @fig:opp-double iki adımı gösterir. Sembollerle $-(-3) = 3$.

::: figure fig:opp-double {fig=s10-opp-double width=1}
Ters işaretli sayının ters işaretli sayısı. Doğrunun üstünde 3, ayna görüntüsü $-3$'e gider. Doğrunun altında $-3$, ayna görüntüsü $3$'e geri döner. Böylece $-(-3) = 3$.
:::

::: proposition prop:opp-twice (Ters işaretli sayının ters işaretli sayısı)
Her $a$ sayısı için, $a$'nın ters işaretli sayısının ters işaretli sayısı $a$'dır:
$$-(-a) = a.$$
:::

::: proof
$-a$ ters işaretli sayısı, $a$ ile 0'dan aynı uzaklıkta, öbür taraftadır. $-a$'nın ters işaretli sayısı da yine 0'dan aynı uzaklıkta, $-a$'nın öbür tarafındadır. Bu, $a$'nın tarafıdır. Yani $a$'nın tarafında, 0'dan uzaklığı $a$'nın 0'dan uzaklığına eşit olan noktadır; bu nokta $a$'nın kendisidir. $a$ 0 olduğunda, her iki ters işaretli sayı da 0'dır.
:::

Bir ayna görüntüsünün ayna görüntüsü ilk resmi geri verir. Aynı şekilde ikinci adım sizi ilk sayıya geri götürür; tıpkı bu kısmın başındaki asansör ve dalgıç örneğinde olduğu gibi.

## Eksi işaretinin üç görevi

Eksi işaretinin bu kitapta üç görevi vardır.

1. $-4$ yazımında negatif işaretidir. Sayının 0'ın 4 birim solunda olduğunu söyler.
2. $-a$ ve $-(-3)$ yazımlarında “ters işaretli sayısı” anlamına gelir. 0'a göre ayna görüntüsünü almanızı söyler.
3. $7 - 4$ yazımında “çıkarma” anlamına gelir. İki sayının arasında durur. Bu kullanımı negatif sayılarla Bölüm 4'te göreceksiniz.

İlk iki görev tek bir görevdir. $-4$ sayısı 0'ın 4 birim solundadır ve $4$'ün ters işaretli sayısı da 0'ın 4 birim solundadır. Bu yüzden “negatif dört” ve “dördün ters işaretli sayısı” aynı sayının adlarıdır. İşte bu nedenle $-a$ ifadesini, $a$ negatif olduğunda da, her $a$ için “$a$'nın ters işaretli sayısı” diye okuyabiliriz. Birçok hesap makinesinde ilk iki görev için genellikle $(-)$ ile işaretlenmiş ayrı bir düğme, üçüncü görev için de $-$ düğmesi bulunur.

::: example ex:opp-chains (Ters işaretli sayı zincirleri)
$-(-(-7))$ ifadesinin değerini bulun.

Adım 1. Parantezin içinden başlayın. $-7$'nin ters işaretli sayısı $7$'dir, yani $-(-7) = 7$.

Adım 2. Sonraki ters işaretli sayıyı alın. $7$'nin ters işaretli sayısı $-7$'dir.

Adım 3. Cevabı yazın. $-(-(-7)) = -7$.

Ters işaretli sayıyı her alışta sayı 0'ın öbür tarafına geçer. Çift sayıda eksi işareti onu başladığı tarafa geri getirir, tek sayıda eksi işareti ise öbür tarafta bırakır.
:::

::: pitfall pit:opp-negative (Bir sayının ters işaretli sayısı negatif olmak zorunda değildir)
Leo, $-a$ ifadesini “negatif bir sayı” diye okur. Bu yalnızca $a$ pozitifken doğrudur. $a = -4$ ise $-a = -(-4) = 4$ olur ve bu pozitiftir. $-a$ ifadesindeki eksi işareti “0'ın sol tarafı” değil, “0'ın öbür tarafı” demektir. Böylece $-a$, $a$ pozitifken negatif, $a$ negatifken pozitif, $a$ 0 iken de 0'dır.
:::

::: check chk:opp-opposites
1. Her sayının ters işaretli sayısını yazın: $12$, $-0.4$, $-\tfrac{2}{3}$, $0$.
2. $-(-15)$ ve $-(-(-2.5))$ ifadelerinin değerini bulun.
3. $-a$ ifadesi hangi $a$ sayısı için $a$'ya eşittir?
4. $8 - (-3)$ işlemindeki her eksi işaretinin görevini söyleyin.
:::
