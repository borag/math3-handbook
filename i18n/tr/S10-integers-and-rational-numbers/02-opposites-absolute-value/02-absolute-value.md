---
title: Mutlak değer
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/02-absolute-value.md
source_hash: "59be0c60"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir kuş denizin 12 m üzerinde uçuyor, bir dalgıç da yüzeyin 12 m altında yüzüyor. Yükseklikleri $12$ m ve $-12$ m'dir. Ama her birinin yüzeyden ne kadar uzakta olduğunu sorarsanız, ikisi için de cevap 12 m'dir. 5 km doğuya ya da 5 km batıya giden bir taksi şoförü aynı ücreti ister. Çoğu zaman yalnızca 0'dan uzaklığı bilmek isteriz, sayının hangi tarafta olduğunu değil. Bu uzaklığı hangi sayı verir?

## 0'dan uzaklık

Uzaklık asla negatif değildir. İki nokta arasındaki birimleri sayar ve yönü önemsemez. Bir sayının 0'dan uzaklığının kendine özgü bir adı vardır.

::: definition def:opp-absolute-value (Mutlak değer) {lean="none: school language for the absolute value as a distance on the line; Lean has abs"}
Bir sayının **mutlak değer**i, sayı doğrusu üzerinde 0'dan uzaklığıdır. Bir $a$ sayısının mutlak değerini, her iki yanına birer düşey çizgi koyarak $\lvert a \rvert$ biçiminde yazarız.
:::

@fig:opp-distance üç mutlak değeri gösteriyor. $-5$ sayısı 0'dan 5 birim uzakta olduğu için $\lvert -5 \rvert = 5$. $5$ sayısı da 0'dan 5 birim uzakta olduğu için $\lvert 5 \rvert = 5$. $-2.5$ sayısı 0'dan 2.5 birim uzakta olduğu için $\lvert -2.5 \rvert = 2.5$.

::: figure fig:opp-distance {fig=s10-opp-distance width=1}
0'dan uzaklık olarak mutlak değer. $-5$ ve $5$ sayılarının ikisi de 0'dan 5 birim uzakta olduğu için $\lvert -5 \rvert = \lvert 5 \rvert = 5$. $-2.5$ sayısı 0'dan 2.5 birim uzakta olduğu için $\lvert -2.5 \rvert = 2.5$.
:::

::: example ex:opp-abs (Mutlak değerler)
1. $\lvert 7 \rvert = 7$ ve $\lvert -7 \rvert = 7$.
2. $\lvert -0.3 \rvert = 0.3$.
3. $\lvert -\tfrac{5}{6} \rvert = \tfrac{5}{6}$.
4. $\lvert 0 \rvert = 0$, çünkü 0'ın kendisine uzaklığı 0'dır.
5. $-12$ m'deki dalgıç, yüzeyden $\lvert -12 \rvert = 12$ m uzaklıktadır.
:::

::: example ex:opp-abs-non (Örnek olmayan bir durum)
$\lvert -5 \rvert = -5$ midir? Hayır. Uzaklık negatif olamaz. $-5$ sayısı 0'dan 5 birim uzakta olduğu için $\lvert -5 \rvert = 5$. Çizgiler sayıyı kopyalamaz; onun 0'dan uzaklığını sorar.
:::

## Mutlak değerin kuralları

Sayı doğrusunun resmi üç kuralı aynı anda verir.

::: proposition prop:opp-abs-rules (Mutlak değerin kuralları)
1. Her $a$ sayısı için $\lvert a \rvert \ge 0$ olur ve $\lvert a \rvert = 0$ eşitliği yalnızca $a = 0$ iken sağlanır.
2. Bir sayı ile ters işaretli sayısının mutlak değerleri aynıdır: $\lvert -a \rvert = \lvert a \rvert$.
3. $a$ pozitifse ya da 0 ise $\lvert a \rvert = a$ olur. $a$ negatifse $\lvert a \rvert = -a$, yani $a$'nın ters işaretli sayısı olur.
:::

::: proof
1. Uzaklık birim sayar, bu yüzden 0 ya da daha büyüktür. 0'a uzaklığı 0 olan tek nokta 0'ın kendisidir.
2. Ters işaretli sayı olan $-a$, ters işaretli sayı tanımı gereği 0'dan $a$ ile aynı uzaklıktadır. Bu yüzden iki mutlak değer aynıdır.
3. Pozitif ya da 0 olan bir $a$ sayısı, 0'ın $a$ birim sağında yer alır, bu yüzden 0'dan uzaklığı $a$'dır. Negatif bir $a$ sayısı 0'ın solunda yer alır. Ters işaretli sayısı $-a$ pozitiftir ve 2. kural gereği 0'dan aynı uzaklıktadır. Böylece $\lvert a \rvert = \lvert -a \rvert = -a$ olur.
:::

3\. kural ilk bakışta garip görünür: $\lvert a \rvert = -a$ nasıl pozitif olabilir? @sec:opposites içindeki yanılgıyı hatırlayın. $a$ negatifken $-a$ pozitiftir. Örneğin $a = -6$ ise $-a = 6$ olur ve $\lvert -6 \rvert = 6$'dır.

::: example ex:opp-abs-method (Mutlak değer çizgileri ve eksi işaretleriyle çalışmak)
$-\lvert -9 \rvert$ ifadesinin değerini bulun.

Adım 1. Önce çizgilerin içini hesaplayın. $-9$ sayısı 0'dan 9 birim uzakta olduğu için $\lvert -9 \rvert = 9$.

Adım 2. Mutlak değerin önündeki eksi işaretini uygulayın. Bu işaret ters işaretli sayıyı almak demektir. $9$'un ters işaretli sayısı $-9$'dur.

Adım 3. Cevabı yazın. $-\lvert -9 \rvert = -9$. Mutlak değer sayıyı pozitif yaptı, sonra eksi işareti onu yeniden negatif yaptı.
:::

Aynı şekilde $\lvert -(-4) \rvert = \lvert 4 \rvert = 4$ ve $-\lvert 4 \rvert = -4$ olur. Parantezlerde olduğu gibi önce içeriyi hesaplayın.

::: pitfall pit:opp-remove-sign (Çizgiler silgi değildir)
“Mutlak değer eksiyi kaldırır” sözü, 3. kuralı söylemenin kısa bir yoludur ama hatalara yol açar. Bu söz $-\lvert -4 \rvert = 4$ sonucunu verir ki bu yanlıştır: çizgilerin dışındaki eksi işareti içeride değildir, bu yüzden mutlak değer çizgileri ona dokunmaz. Uzaklığı düşünün: $\lvert -4 \rvert$ değeri 4'tür ve onun ters işaretli sayısı $-4$'tür.
:::

::: check chk:opp-absolute-value
1. $\lvert -11 \rvert$, $\lvert 0.75 \rvert$, $\lvert -\tfrac{1}{8} \rvert$ ve $\lvert 0 \rvert$ değerlerini bulun.
2. $-\lvert -3 \rvert$ ve $\lvert -(-3) \rvert$ değerlerini bulun.
3. Bir asansör $-4$ numaralı kattadır. 0 numaralı kattan kaç kat uzaktadır?
4. Mutlak değeri $-2$ olan bir sayı var mı? Açıklayın.
:::
