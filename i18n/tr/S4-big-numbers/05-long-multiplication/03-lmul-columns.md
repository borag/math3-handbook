---
title: Sütunlarda alt alta çarpma
source: content/S4-big-numbers/05-long-multiplication/03-lmul-columns.md
source_hash: "f29224a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ızgara, bir çarpımın neden işe yaradığını gösterir. Ama büyük sayılarda çok yer kaplar. Alt alta çarpma aynı kısmi çarpımları sütunlar hâlinde kısa bir biçimde yazar. Eren de bunu yapmaya çalıştı.

## İki satır

Yalnızca ikinci sayıyı ayırın. $46 \times 25$ için 25'i 20 ve 5 diye ayırın, 46'yı ayırmayın. O zaman ızgaranın iki satırı olur, @fig:s4-lmul-46x25 içindeki (a) resminde olduğu gibi. Alttaki satır kırk altışarlık 5 satırdır, yani $46 \times 5 = 230$. Üstteki satır kırk altışarlık 20 satırdır, yani $46 \times 20 = 920$. Bunlar, önceki kısmın sonunda topladığınız iki satırdır.

::: figure fig:s4-lmul-46x25 {fig=s4-lmul-46x25 width=0.85}
İki satırda $46 \times 25$. (a) Yalnızca enine ayrılmış ızgara: kırk altışarlık 20 satırda 920, kırk altışarlık 5 satırda 230 var. (b) Alt alta çarpma. İlk satır $46 \times 5 = 230$'dur. İkinci satır $46 \times 20 = 920$'dir ve içindeki 0, birler basamağının yerini tutar.
:::

**Alt alta çarpma**, kâğıt üzerinde sütunlar hâlinde çarpmanın bir yoludur. İkinci sayının her rakamı için bir satır yazın, sonra satırları toplayın. @fig:s4-lmul-46x25 içindeki (b) resmine bakın. Adımlar şunlardır.

1. *Birlerle çarpın.* $46 \times 5 = 230$. 230'u eldeleriyle birlikte ilk satıra yazın, ilk kısımdaki gibi.
2. *0'ı yazın.* 25'teki 2, 2 onluktur. Bir sayı çarpı onluklar onluk verir, yani birlik yoktur. İkinci satırın birler sütununa 0 yazın.
3. *Onlarla çarpın.* $46 \times 2 = 92$. 92'yi 0'ın soluna yazın. İkinci satır 920 olur, bu da $46 \times 20$'dir.
4. *Satırları toplayın.* $230 + 920 = 1150$.

Yani $46 \times 25 = 1150$'dir ve alt alta çarpmanın her satırı ızgaranın bir parçasıdır.

::: proposition prop:lmul-rows (Alt alta çarpmanın satırları)
İki basamaklı bir sayıyla yapılan alt alta çarpmada ilk satır, birinci sayı ile ikinci sayının birler basamağındaki rakamın çarpımıdır. İkinci satır, birinci sayı ile ikinci sayının onlar basamağındaki rakamın çarpımıdır ve onluk olarak yazılır: 0 ile biter. Çarpım, iki satırın toplamıdır.
:::

::: proof (Neden işe yarar)
İkinci sayı, onluklarının ve birliklerinin toplamıdır: $25 = 20 + 5$. Bu yüzden ızgara iki satıra ayrılır, @fig:s4-lmul-46x25 içindeki (a) resminde olduğu gibi, ve çarpım iki satırın toplamıdır. İkinci satır $46 \times 20$'dir. Bölüm 4'te $46 \times 20$'nin $46 \times 2$ onluk, yani 92 onluk olduğunu gördünüz. 92 onluk da 920'dir: 92'nin her rakamı bir basamak sola kayar ve birler basamağını bir 0 doldurur.
:::

::: example ex:lmul-24x15 (24 ile 15'in alt alta çarpımı)
$24 \times 15$'i bulun. Birlerle çarpın: $24 \times 5 = 120$. İkinci satırın birler basamağına 0 yazın. Onlarla çarpın: $24 \times 1 = 24$, yani ikinci satır 240 olur. Toplayın: $120 + 240 = 360$. Bu, @fig:s4-lmul-rect içindeki dikdörtgenin cevabıdır.
:::

::: example ex:lmul-37x46 (İki satırda da elde)
$37 \times 46$'yı bulun. İlk satır: $37 \times 6$. Birler: $7 \times 6 = 42$, 2 yazın, 4 elde var. Onlar: $3 \times 6 = 18$ ve $18 + 4 = 22$. İlk satır 222 olur. İkinci satır: 0 yazın. Sonra $37 \times 4$: birler $7 \times 4 = 28$, 8 yazın, 2 elde var; onlar $3 \times 4 = 12$ ve $12 + 2 = 14$. İkinci satır 1480 olur. Toplayın: $222 + 1480 = 1702$. İkinci satıra başlamadan önce ilk satırın eldelerinin üstünü çizin, böylece onları iki kez eklemezsiniz.
:::

## Eren'in hatası

Şimdi bölümün başında Eren'in yaptığı işleme bakın. İlk satıra 230, ikinci satıra 92 yazdı, @fig:s4-lmul-ben-error içindeki (a) resminde olduğu gibi.

::: figure fig:s4-lmul-ben-error {fig=s4-lmul-ben-error width=0.85}
Eren'in hatası. (a) İkinci satırı 92, bu yüzden toplamı 322. (b) 46'ya 25 karoluk zemin. 92 karo yalnızca koyu renkli 2 satırı doldurur. İşlemin ikinci satırı kırk altışarlık 20 satırı saymalıdır, bu da 920'dir.
:::

::: pitfall pit:lmul-missing-zero (İkinci satır onluklardır)
Eren ikinci satıra $46 \times 2 = 92$ yazdı. Ama 25'teki 2, 2 onluktur, bu yüzden ikinci satır $46 \times 20 = 920$ olmalıdır. @fig:s4-lmul-ben-error içindeki (b) resminde 92 karo zeminin yalnızca 2 satırını doldurur, oysa ikinci satır 20 satırı saymalıdır. 920 ile toplam $230 + 920 = 1150$ olur. İkinci bir satır yazmadan önce şunu sorun: “Bu rakamın değeri nedir?” Sonra önce 0'ı yazın.
:::

::: check chk:lmul-columns
1. $34 \times 23$'ü alt alta çarpmayla bulun. Her satırın ne olduğunu söyleyin.
2. $58 \times 46$'yı alt alta çarpmayla bulun.
3. Kim $63 \times 32$'yi buluyor. Satırları 126 ve 189, toplamı 315. Hatasını ve doğru cevabı bulun.
:::
