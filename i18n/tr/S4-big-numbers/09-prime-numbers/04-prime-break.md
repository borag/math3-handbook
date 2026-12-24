---
title: Sayıları asal çarpanlara ayırmak
source: content/S4-big-numbers/09-prime-numbers/04-prime-break.md
source_hash: "d71b9ce2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bileşik sayı, daha küçük iki sayının çarpımına ayrılır. Bazen bu sayılar da yeniden ayrılır. Sonunda yalnızca asal sayılar kalır. Asal sayılar bir duvarın tuğlaları gibidir: 1'den büyük her doğal sayı, onların çarpımıyla kurulur.

## Küçük sayılar

@fig:prime-break-arrays içindeki resimde üç grup karo var.

::: figure fig:prime-break-arrays {fig=s4-prime-break-arrays width=1}
Dokuz karo üçerlik 3 satır oluşturur, yani $9 = 3 \times 3$. Yirmi bir karo yedişerlik 3 satır oluşturur, yani $21 = 3 \times 7$. On yedi karo yalnızca tek bir satır oluşturur, bu yüzden 17 asaldır.
:::

Dokuz karo, üçerlik 3 satırdan oluşan bir kare yapar. Yani $9 = 3 \times 3$ ve 3 asaldır. Yirmi bir karo yedişerlik 3 satır yapar. Yani $21 = 3 \times 7$ ve hem 3 hem 7 asaldır. Ama 17 karo yalnızca tek bir satır yapar. 17 sayısı asal olduğu için ayrılmaz. O zaten bir tuğladır.

## Adım adım

Şimdi daha büyük bir sayı alalım: 60. Bu sayı birçok yolla ayrılır. $60 = 6 \times 10$ ile başlayın. 6 da 10 da asal değildir, bu yüzden onları da ayırın: $6 = 2 \times 3$ ve $10 = 2 \times 5$. Artık bütün sayılar asaldır:

$$
60 = 6 \times 10 = 2 \times 3 \times 2 \times 5.
$$

Bu adımlar ve başlamanın ikinci bir yolu @fig:prime-break-60 içindeki resimde.

::: figure fig:prime-break-60 {fig=s4-prime-break-60 width=1}
60'ı asal sayılara ayırmanın iki yolu. (a) $60 = 6 \times 10$, sonra $6 = 2 \times 3$ ve $10 = 2 \times 5$. (b) $60 = 4 \times 15$, sonra $4 = 2 \times 2$ ve $15 = 3 \times 5$. İkisi de 2, 2, 3 ve 5 ile biter.
:::

İkinci yolda $60 = 4 \times 15$, sonra $4 = 2 \times 2$ ve $15 = 3 \times 5$ olur. Asal sayıları genellikle en küçüğünden en büyüğüne doğru yazarız:

$$
60 = 2 \times 2 \times 3 \times 5.
$$

İki yol da aynı asal sayılarla biter: iki tane 2, bir tane 3 ve bir tane 5. Üçüncü bir yolu, $60 = 2 \times 30$ yolunu deneyin, yine aynı asal sayıları bulursunuz. Bunun neden her zaman olduğunu S10 açıklar.

::: example ex:prime-break-36 (36'yı ayırın)
36'yı asal sayılara ayırın.

*Cevap.* $36 = 6 \times 6$. Her 6, $2 \times 3$'tür. Yani $36 = 2 \times 3 \times 2 \times 3$ olur, asal sayılar küçükten büyüğe yazılınca $2 \times 2 \times 3 \times 3$. Kontrol edin: $2 \times 2 = 4$, $3 \times 3 = 9$ ve $4 \times 9 = 36$.
:::

::: proposition prop:prime-break (Her sayı asal sayılara ayrılır)
1'den büyük her doğal sayı ya asaldır ya da asal sayıların çarpımıdır.
:::

::: proof (Neden işe yarar)
1'den büyük bir doğal sayı alın. Asal ise işimiz bitti. Bileşik ise, @fig:prime-break-60 içindeki $60 = 6 \times 10$ gibi daha küçük iki sayıya ayrılır. Bunların her biri 1'den büyüktür. Şimdi aynısını her küçük sayıyla yapın: asal ise tutun, bileşik ise ayırın. Her adımda sayılar küçülür ve hiçbir sayı 2'den küçük olamaz. Bu yüzden ayırma durmak zorundadır. Durduğunda hiçbir sayı ayrılamaz, yani geriye kalan her sayı asaldır.
:::

::: example ex:prime-break-84 (Küçük bir asal sayıyla başlayın)
84'ü asal sayılara ayırın.

*Cevap.* İşe yarayan en küçük asal sayıya bölün. 84 çifttir: $84 = 2 \times 42$. 42 çifttir: $42 = 2 \times 21$. 21 tek sayıdır ama $21 = 3 \times 7$. 7 de asaldır. Yani $84 = 2 \times 2 \times 3 \times 7$. Kontrol edin: $4 \times 3 = 12$ ve $12 \times 7 = 84$.
:::

::: pitfall pit:prime-not-finished (Hepsi asal olana kadar ayırın)
Eren, $60 = 2 \times 30$ yazıp duruyor. Ama 30 asal değildir: $30 = 2 \times 15$ ve $15 = 3 \times 5$. Eren, her sayı asal olana kadar devam etmelidir. Ayrıca çarpıma 1 yazmayın: 1 asal değildir ve $\times 1$ hiçbir şeyi değiştirmez.
:::

::: check chk:prime-break
1. 18'i asal sayılara ayırın.
2. 100'ü asal sayılara ayırın.
3. Canan, $48 = 6 \times 8$ yazıp işini bitirdiğini söylüyor. Bitirdi mi? Onun işini tamamlayın.
:::
