---
title: Asal mı?
source: content/S4-big-numbers/09-prime-numbers/02-prime-test.md
source_hash: "f0249a0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayıyı denemek için karolara gerek yoktur. Karolar, ancak karo sayısı 2'ye kalansız bölünüyorsa 2 satır oluşturur. 3 satır, 4 satır ve sonrası için de böyledir. Bir sayının asal olup olmadığını anlamak için onu 2'ye, 3'e, 4'e ve böyle devam ederek bölmeyi deneyin. Bir bölmede kalan yoksa sayı bileşiktir. Her bölmede kalan varsa sayı asaldır.

## 29'u deneyelim

29 asal mı? @fig:prime-try-29 içindeki resimde 29 sayma puluyla üç deneme var.

::: figure fig:prime-try-29 {fig=s4-prime-try-29 width=1}
Yirmi dokuz sayma pulu 2 satırda, 3 satırda ve 5 satırda. Halkalar artan pullardır: 1, 2 ve 4.
:::

::: example ex:prime-29 (29 asal mı?)
29'u bölme ile deneyin.

*Cevap.* $29 \div 2 = 14$ kalan 1. $29 \div 3 = 9$ kalan 2. $29 \div 4 = 7$ kalan 1. $29 \div 5 = 5$ kalan 4. Şimdi durabiliriz. 29'un 6 ya da daha büyük bir çarpanı olan bir çarpan çiftinin ikinci çarpanı 5'ten küçük olmak zorundadır, çünkü $6 \times 5 = 30$ zaten 29'dan büyüktür. Bütün bu küçük çarpanları denedik ve hiçbiri tutmadı. Demek ki 29'un çarpanları yalnızca 1 ve 29'dur, bu yüzden 29 asaldır.
:::

Ne zaman durabilirsiniz? Bir çarpan çiftinde bir çarpan küçüktür, öbürü büyüktür ya da ikisi aynıdır. Yalnızca küçük olanı denemeniz yeter. Denediğiniz sayının kendisiyle çarpımı sayınızdan büyük olunca durun. 29 için $5 \times 5 = 25$, 29'dan küçüktür ama $6 \times 6 = 36$ büyüktür, bu yüzden 5'ten sonra durursunuz.

::: example ex:prime-17-21 (17 ve 21)
17 asal mı? 21 asal mı?

*Cevap.* 17 için: $17 \div 2 = 8$ kalan 1, $17 \div 3 = 5$ kalan 2 ve $17 \div 4 = 4$ kalan 1. Sonra, $5 \times 5 = 25$ sayısı 17'den büyüktür, o hâlde durun. 17 asaldır. 21 için: $21 \div 2 = 10$ kalan 1 ama $21 \div 3 = 7$ ve kalan yok. Yani $21 = 3 \times 7$ ve 21'in çarpanları 1, 3, 7 ve 21'dir. 21 bileşiktir.
:::

## Çift sayılar

Çift sayı, 2 eşit satır oluşturan sayıdır. @fig:prime-even içindeki resimde 4'ten 12'ye kadar çift sayılar 2 satır hâlinde.

::: figure fig:prime-even {fig=s4-prime-even width=1}
4, 6, 8, 10 ve 12 çift sayıları, her biri 2 satırda. Her biri, 1'den büyük bir sayının 2 katıdır.
:::

::: proposition prop:prime-even (Çift olan asal yalnızca 2)
2 asaldır. 2'den büyük her çift sayı bileşiktir. Yani çift olan asal sayı yalnızca 2'dir.
:::

::: proof (Neden işe yarar)
2'nin çarpanları 1 ve 2'dir, bu yüzden 2 asaldır. Şimdi 10 gibi, 2'den büyük bir çift sayı alın. @fig:prime-even içindeki gibi 2 eşit satır oluşturur. Sayı 2'den büyük olduğu için her satırda 1'den fazla karo vardır. Böylece karolar 2 satırlı bir dikdörtgen oluşturur ve 2 de sayının bir çarpanıdır. Çarpanları en azından 1, 2 ve sayının kendisidir, bu da ikiden fazladır. Yani sayı bileşiktir.
:::

Aynı düşünce 5 için de geçerlidir. 0 ya da 5 ile biten ve 5'ten büyük olan bir sayı 5'in katıdır, bu yüzden bileşiktir. Örneğin $35 = 5 \times 7$.

::: pitfall pit:prime-odd (Tek sayı olmak asal olmak demek değildir)
Eren, 9'un tek sayı olduğu için asal olduğunu söylüyor. Oysa $9 = 3 \times 3$: 9 karo, 3'erlik 3 satırdan oluşan bir kare yapar. Birçok tek sayı bileşiktir: 9, 15, 21, 25, 27 ve daha fazlası. Tek sayıların asal olup olmadığını anlamak için onları denemeniz gerekir.
:::

::: check chk:prime-test
1. 23 asal mı? Denemenizi gösterin.
2. 51 asal mı? İpucu: 3'ü deneyin.
3. Deneme yapmadan 74'ün neden asal olmadığını söyleyin.
:::
