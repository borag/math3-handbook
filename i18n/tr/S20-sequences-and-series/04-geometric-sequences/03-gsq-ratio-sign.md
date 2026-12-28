---
title: "Oran ne söyler"
source: content/S20-sequences-and-series/04-geometric-sequences/03-gsq-ratio-sign.md
source_hash: "433c8340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aritmetik bir dizi artar, azalır ya da sabit kalır. Geometrik bir dizinin davranış biçimleri daha çoktur, çünkü oranı pozitif ya da negatif olabilir, mutlak değeri de 1'den büyük ya da küçük olabilir. @fig:gsq-six-cases altı durumu gösteriyor. Hepsinde ilk terim 1'dir.

::: figure fig:gsq-six-cases {fig=s20-gsq-six-cases width=0.9}
Altı oran için $a_n = r^{n-1}$ dizisinin ilk terimleri. (a) $r = 1.5$: giderek hızlanarak artar. (b) $r = 1$: sabit. (c) $r = 0.6$: 0'a doğru azalır. (d) $r = -0.6$: işaretler değişir, mutlak değerler küçülür. (e) $r = -1$: sırayla 1 ve $-1$ terimleri. (f) $r = -1.5$: işaretler değişir, mutlak değerler artar.
:::

## Artan mı, azalan mı

::: proposition prop:gsq-monotone (Artan mı, azalan mı)
$a_n$, $a_1 > 0$ ve oranı $r$ olan bir geometrik dizi olsun.

1. $r > 1$ ise dizi artandır.
2. $0 < r < 1$ ise dizi azalandır.
3. $r = 1$ ise dizi sabittir.
4. $r < 0$ ise terimler sırayla pozitif ve negatiftir, bu yüzden dizi ne artandır ne de azalandır.

$a_1 < 0$ için aynısı geçerlidir, yalnız “artan” ile “azalan” yer değiştirir.
:::

::: proof
@thm:gsq-nth gereğince $a_{n+1} - a_n = a_1 r^{n} - a_1 r^{n-1} = a_1 r^{n-1}(r - 1)$ olur. $r > 0$ ise $r^{n-1} > 0$ olur, bu yüzden fark her $n$ için $a_1(r - 1)$'in işaretini taşır. $a_1 > 0$ için bu fark, $r > 1$ iken pozitif, $r < 1$ iken negatif, $r = 1$ iken 0'dır. $r < 0$ ise $r^{n-1}$ tek $n$ için pozitif, çift $n$ için negatiftir. Bu yüzden $a_1 r^{n-1}$ terimleri her adımda işaret değiştirir ve sırayla artar, azalır. $a_1 < 0$ için $a_1(r - 1)$'in her işareti tersine döner.
:::

## Ne kadar büyük, ne kadar küçük

Bir terimin mutlak değeri $|a_n| = |a_1| \cdot |r|^{n-1}$ olur, bu yüzden terimlerin büyüyeceğine mi küçüleceğine mi $|r|$ karar verir. S18'de Bernoulli eşitsizliği, her azalmanın herhangi bir düzeyin altına düştüğünü göstermek için kullanıldı (@prop:dbl-decay-small). Aynı araç tam resmi de verir.

::: theorem thm:gsq-size (Büyük terimler ve küçük terimler)
$a_n$, oranı $r$ olan bir geometrik dizi olsun.

1. $|r| > 1$ ise her $L$ sayısı için, her $n \ge N$ olduğunda $|a_n| > L$ olacak şekilde bir $N$ vardır.
2. $|r| < 1$ ise her $\varepsilon > 0$ sayısı için, her $n \ge N$ olduğunda $|a_n| < \varepsilon$ olacak şekilde bir $N$ vardır.
:::

::: proof
1. $|r| = 1 + h$ yazın, burada $h > 0$ olur. @prop:dbl-bernoulli gereğince $|r|^{n-1} \ge 1 + (n - 1)h > (n - 1)h$ olur. Böylece $|a_n| > |a_1|(n - 1)h$ olur. $N - 1 > \frac{L}{|a_1| h}$ olacak şekilde bir $N$ doğal sayısı seçin. Her $n \ge N$ için $|a_n| > |a_1|(N - 1)h > L$ elde ederiz.

2. $\frac{1}{|r|} = 1 + h$ yazın, burada $h > 0$ olur. @prop:dbl-bernoulli gereğince $\frac{1}{|r|^{n-1}} \ge 1 + (n - 1)h > (n - 1)h$, dolayısıyla $n \ge 2$ için $|a_n| < \frac{|a_1|}{(n - 1)h}$ olur. $N - 1 > \frac{|a_1|}{h \varepsilon}$ olacak şekilde bir $N \ge 2$ doğal sayısı seçin. Her $n \ge N$ için $|a_n| < \frac{|a_1|}{(N - 1)h} < \varepsilon$ elde ederiz.
:::

İkinci kısım, terimlerin istediğimiz kadar 0'a yaklaştığını ve o kadar yakın kaldığını söyler, ama hiçbir terim 0 değildir. @fig:gsq-hops bunu $r = -\frac12$ için gösteriyor.

::: figure fig:gsq-hops {fig=s20-gsq-hops width=1}
$r = -\frac12$ olan $16, -8, 4, -2, 1, -\frac12, \frac14, \dots$ dizisi bir sayı doğrusu üzerinde. Her yay 0'ın öbür tarafına geçer ve terimler 0'a iki yandan yaklaşır.
:::

## Yine sıçrayan top

Açılıştaki top hiç duruyor mu? Modelde $2 \cdot 0.75^k$ yükseklikleri hiçbir zaman 0 olmaz, bu yüzden top sonsuza kadar sıçrar. Ama @thm:gsq-size gereğince sıçramalar çok geçmeden bir kum tanesinden bile küçük olur. Gerçek bir top durur, çünkü model çok küçük sıçramalar için tutmaz. Peki top bu durumda sonsuz bir yol mu alır? Hayır: Bölüm 11 yolun 14 m olduğunu gösterir.

## Çarpanlar adımları yener

S18'de bir çarpanla büyümenin her doğrusal kuralı yendiği ispatlandı (@prop:dbl-wins). Dizilerin diliyle: $a_n$, $a_1 > 0$ ve $r > 1$ olan bir geometrik dizi, $b_n$ de herhangi bir aritmetik dizi ise, belirli bir $N$'den itibaren her $n$ için $a_n > b_n$ olur.

::: example ex:gsq-race (Bir yarış)
Sara her yıl 1000 lira biriktiriyor. Tom'un birinci yılın sonunda 1 lirası var ve birikimi sonraki her yıl iki katına çıkıyor. $n$ yıl sonra Sara'nın $1000n$, Tom'un $2^{n-1}$ lirası olur. 10 yıl sonra ve 15 yıl sonra kimin birikimi daha fazladır?

10 yıl sonra Sara'nın $10\,000$, Tom'un $2^9 = 512$ lirası vardır. 15 yıl sonra Sara'nın $15\,000$, Tom'un $2^{14} = 16\,384$ lirası vardır. Tom, Sara'yı 15. yılda geçer. Kontrol edin: 14. yılda Sara'nın $14\,000$, Tom'un yalnızca $2^{13} = 8192$ lirası vardır.
:::

::: check chk:gsq-ratio-sign
1. $a_n = -3 \cdot 2^n$ dizisi artan mıdır, azalan mıdır?
2. $a_n = 5 \cdot (-1.2)^n$ ve $b_n = 5 \cdot (-0.9)^n$ dizilerinin terimlerini anlatın.
3. Logaritma kullanın: $0.95^n < 0.01$ eşitsizliği hangi $n$'den itibaren sağlanır?
4. Bir geometrik dizide $a_1 = 4$ ve $a_2 = 3$ olsun. $a_{100}$, 0.0001'den büyük müdür, küçük müdür?
:::
