---
title: Daha büyük sayılar
source: content/S4-big-numbers/05-long-multiplication/04-lmul-bigger.md
source_hash: "f979197a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci sayı üç basamaklı, dört basamaklı ya da daha uzun olabilir. Alt alta çarpmada ikinci sayının her rakamı için yine bir satır vardır. Yalnızca satırlar daha uzundur.

## Üç basamaklı sayı çarpı iki basamaklı sayı

Bir kutuda 128 boya kalemi var. 34 kutuda kaç boya kalemi vardır? $128 \times 34$'ü bulmamız gerekir. Önce @fig:s4-lmul-grid-six içindeki ızgaraya bakın. 128'i 100, 20 ve 8 diye, 34'ü de 30 ve 4 diye ayırın. Izgarada altı parça vardır.

::: figure fig:s4-lmul-grid-six {fig=s4-lmul-grid-six width=1}
$128 \times 34$ için ızgara. Parçalar gerçek büyüklüklerinde çizilmemiştir. 30'luk satırda $3000 + 600 + 240 = 3840$ var. 4'lük satırda $400 + 80 + 32 = 512$ var. Çarpım $3840 + 512 = 4352$'dir.
:::

4'lük satır $128 \times 4 = 512$'dir. 30'luk satır $128 \times 30 = 3840$'tır. Bunlar alt alta çarpmanın iki satırıdır.

1. *Birlerle çarpın.* $8 \times 4 = 32$: 2 yazın, 3 elde var. Sonra $2 \times 4 = 8$ ve $8 + 3 = 11$: 1 yazın, 1 elde var. Sonra $1 \times 4 = 4$ ve $4 + 1 = 5$. İlk satır 512'dir.
2. İkinci satırın birler basamağına *0 yazın.*
3. *Onlarla çarpın.* $128 \times 3 = 384$. İkinci satır 3840'tır.
4. *Satırları toplayın.* $512 + 3840 = 4352$.

Yani 34 kutuda 4352 boya kalemi vardır.

::: proposition prop:lmul-any-length (Üstte herhangi sayıda rakam)
Herhangi sayıda rakamı olan bir sayıyı iki basamaklı bir sayıyla çarpın. İlk satır, birinci sayı ile ikinci sayının birler basamağındaki rakamın çarpımıdır. İkinci satır, birinci sayı ile ikinci sayının onlar basamağındaki rakamın çarpımıdır. Birler basamağına 0 yazılır. Çarpım, iki satırın toplamıdır.
:::

::: proof (Neden işe yarar)
İkinci sayıyı onluklarına ve birliklerine ayırın, ama birinci sayıyı ayırmayın. O zaman ızgaranın iki satırı olur, @fig:s4-lmul-grid-six içindeki gibi: biri birlikler için, biri onluklar için. Her satır, birinci sayının ikinci sayının bir parçasıyla çarpımıdır. Onluklar satırı onluklardan oluşur, bu yüzden birler basamağındaki rakamı 0'dır. İki satır ızgaranın tamamını oluşturur, bu yüzden toplamları çarpımdır.
:::

## Dört basamaklı sayı çarpı iki basamaklı sayı

Dört basamaklı sayıda da adımlar aynıdır. Her satır bir rakam daha uzundur.

::: example ex:lmul-4836x27 (Dört basamaklı sayı çarpı iki basamaklı sayı)
Bir yazıcı her gün 4836 sayfa basıyor. 27 günde kaç sayfa basar? $4836 \times 27$'yi bulun. @fig:s4-lmul-4836x27 içindeki (a) resmine bakın.

- İlk satır: $4836 \times 7$. Birler: $6 \times 7 = 42$, 2 yazın, 4 elde var. Onlar: $3 \times 7 = 21$, $21 + 4 = 25$, 5 yazın, 2 elde var. Yüzler: $8 \times 7 = 56$, $56 + 2 = 58$, 8 yazın, 5 elde var. Binler: $4 \times 7 = 28$, $28 + 5 = 33$. İlk satır $33\,852$'dir.
- İkinci satır: 0 yazın. Sonra $4836 \times 2 = 9672$. İkinci satır $96\,720$'dir.
- Toplayın: $33\,852 + 96\,720 = 130\,572$.

Yani yazıcı 27 günde $130\,572$ sayfa basar.
:::

::: figure fig:s4-lmul-4836x27 {fig=s4-lmul-4836x27 width=0.85}
İki alt alta çarpma. (a) $4836 \times 27$: satırlar $33\,852$ ve $96\,720$, çarpım $130\,572$'dir. (b) $305 \times 42$: satırlar 610 ve $12\,200$, çarpım $12\,810$'dur. Basamak tutan sıfırlar işaretlidir.
:::

::: example ex:lmul-305x42 (Üstteki sayının içinde bir 0)
$305 \times 42$'yi bulun. @fig:s4-lmul-4836x27 içindeki (b) resmine bakın. İlk satır: $305 \times 2 = 610$. İkinci satır: 0 yazın, sonra $305 \times 4 = 1220$, yani satır $12\,200$'dür. Toplayın: $610 + 12\,200 = 12\,810$. 305'in 0'ı her satırda bir 0 verir: çarpılacak onluk yoktur.
:::

::: pitfall pit:lmul-lost-zero (Üstteki sayının 0'ını koruyun)
Eren $305 \times 2 = 61$ buluyor. 305'in 0 onluğunu atladı. Oysa 305, 3 yüzlük ve 5 birliktir, bu yüzden $305 \times 2$, 6 yüzlük ve 10 birliktir, yani 610'dur. Alt alta çarparken 0 onluk 0 onluk verir ve 0'ı yazarsınız. Kısa bir kontrol bu hatayı yakalar: $305 \times 2$, $300 \times 2 = 600$'den büyüktür, bu yüzden 61 çok küçüktür.
:::

::: check chk:lmul-bigger
1. $216 \times 34$'ü alt alta çarpmayla bulun. Altı parçalı ızgarayı da çizin.
2. $1205 \times 23$'ü bulun.
3. Bir kutuda 144 kurşun kalem var. 36 kutuda kaç kurşun kalem vardır?
:::
