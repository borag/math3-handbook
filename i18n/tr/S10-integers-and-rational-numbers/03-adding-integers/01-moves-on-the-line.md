---
title: Sayı doğrusunda hareketler
source: content/S10-integers-and-rational-numbers/03-adding-integers/01-moves-on-the-line.md
source_hash: "93c294a1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir asansör 2. katta. 5 kat aşağı iniyor. Şimdi nerede? Bir dalgıç $-1$ m'de ve 4 m daha derine yüzüyor. Şimdi nerede? Önceki kitaplarda $2 + 3$ gibi bir toplam “2'den başlayın ve 3 birim sağa gidin” anlamına geliyordu. Şimdi hareketler sola da gidebilir. Sayılarından biri negatif olduğunda bir toplam ne anlama gelir?

## Başlangıç, hareket, bitiş

Bölüm 1'de işaretli değişimlerle tanıştınız: yukarı doğru değişim pozitif, aşağı doğru değişim negatiftir. Bir toplam, bir başlangıcı ve bir değişimi bir araya getirir. $a + b$ toplamını “$a$'dan başlayın ve $b$ kadar ilerleyin” diye okuruz. Yatay duran bir sayı doğrusunda yukarı yön sağ, aşağı yön sol olur.

1. $b$ pozitifse $b$ birim sağa ilerleyin.
2. $b$ negatifse $\lvert b \rvert$ birim sola ilerleyin.
3. $b$ 0 ise hareket etmeyin.

$a + b$ toplamı, hareketin bittiği yerdeki sayıdır. İki sayı da 0 ya da daha büyükse bu, bildiğiniz toplama işlemidir. @fig:iad-moves dört toplamı gösteriyor.

::: figure fig:iad-moves {fig=s10-iad-moves width=1}
Hareket olarak dört toplam. Dolu nokta başlangıç, halka ise bitiştir. Sağa hareket düz çizgiyle, sola hareket kesikli çizgiyle gösterilmiştir. (a) $2 + 3 = 5$. (b) $2 + (-5) = -3$. (c) $-3 + 5 = 2$. (d) $-1 + (-4) = -5$.
:::

Bir negatif sayıyı, $2 + (-5)$ örneğindeki gibi bir işlem işaretinden sonra geldiğinde parantez içine alırız. Parantezler iki işareti birbirinden ayırır. $-3 + 5$ örneğindeki gibi toplamın başında bulunan bir negatif sayı için parantez gerekmez.

::: example ex:iad-moves (Hareket olarak toplamlar)
1. Asansör: $2 + (-5)$. 2'den başlayın ve 5 birim sola ilerleyin. 2 birim sonra 0'ı geçersiniz ve 3 birim daha gidersiniz. Böylece $2 + (-5) = -3$. Asansör $-3$. kattadır.
2. Dalgıç: $-1 + (-4)$. $-1$'den başlayın ve 4 birim sola ilerleyin. Böylece $-1 + (-4) = -5$. Dalgıç $-5$ m'dedir.
3. @fig:iad-opening içindeki sabah: $-7 + 4$. $-7$'den başlayın ve 4 birim sağa ilerleyin. Böylece $-7 + 4 = -3$.
4. $-2.5 + 1.5$. $-2.5$'ten başlayın ve 1.5 birim sağa ilerleyin. Böylece $-2.5 + 1.5 = -1$.
:::

::: example ex:iad-moves-non (Örnek olmayan bir durum)
Leo şöyle diyor: “$2 + (-5)$ işleminin sonucu 7'dir, çünkü bir 2, bir 5 ve bir artı görüyorum.” Ama 5, sağa değil sola bir harekettir. 2'den 5 birim sola yapılan hareket 7'de değil, $-3$'te biter. İkinci sayının işareti hareketin yönünü belirler.
:::

## Daha büyük mü, daha küçük mü

Bir hareketin resmi, bir toplamın başlangıçtaki sayıdan büyük mü küçük mü olduğunu hemen söyleyen bir kural verir.

::: proposition prop:iad-direction (Pozitif ya da negatif bir sayı eklemek)
Her $a$ sayısı için:

1. $b$ pozitifse $a + b > a$ olur;
2. $b$ negatifse $a + b < a$ olur;
3. $a + 0 = a$.
:::

::: proof
$a + b$ toplamı, $a$'dan $b$ kadar yapılan hareketin bitişidir. $b$ pozitifse hareket sağa gider. Sağdaki nokta daha büyüktür, bu yüzden $a + b > a$ olur. $b$ negatifse hareket sola gider. Soldaki nokta daha küçüktür, bu yüzden $a + b < a$ olur. $b = 0$ ise hareket yoktur, bu yüzden bitiş $a$'nın kendisidir.
:::

Demek ki negatif bir sayı eklemek, sayıyı küçültür. Önceki kitaplarda toplama yapmak sayıyı her zaman büyütür ya da aynı bırakırdı. Bunun doğru olmasının tek nedeni, eklediğiniz her sayının 0 ya da daha büyük olmasıydı.

::: example ex:iad-move-method (Hareketle toplama)
$4 + (-9)$ toplamını bulun.

Adım 1. İlk sayıya, 4'e bir nokta koyun.

Adım 2. İkinci sayıyı okuyun. Negatiftir, bu yüzden hareket sola gider. Büyüklüğü $\lvert -9 \rvert = 9$ birimdir.

Adım 3. 0'ı geçiyorsanız hareketi iki parçada yapın. 4'ten 0'a 4 birimdir. Gidilecek $9 - 4 = 5$ birim kalır, bu yüzden 0'ı 5 birim geçin.

Adım 4. Bitişi okuyun. Hareket $-5$'te biter. Böylece $4 + (-9) = -5$.
:::

::: pitfall pit:iad-first-sign (Yönü ikinci sayı belirler)
Bir toplamın ilk sayısı nereden başlayacağınızı, ikinci sayısı nereye gideceğinizi söyler. Leo $-3 + 5$ toplamını görüyor ve “eksi yüzünden” sola ilerliyor. Ama eksi başlangıca, yani $-3$'e aittir. Hareket $+5$'tir, yani sağa doğrudur. Bu yüzden $-3 + 5 = 2$.
:::

::: check chk:iad-moves-on-the-line
1. $3 + (-7)$, $-4 + 6$ ve $-2 + (-3)$ toplamlarını bulmak için sayı doğrusu üzerinde hareketler çizin.
2. Hesap yapmadan, her toplamın kendi ilk sayısından büyük mü küçük mü olduğunu söyleyin: $8 + (-1)$, $-5 + 2$, $-5 + (-2)$.
3. Bir dalgıç $-6$ m'dedir. 4 m yukarı yüzüyor. Yeni yüksekliğini bir toplamla yazın ve bulun.
4. $-1.5 + 3$ ve $0.5 + (-2)$ toplamlarını bulun.
:::
