---
title: 10, 100 ve 1000'e bölmek
source: content/S6-decimals-and-percent/02-decimal-places/05-divide-by-ten-hundred-thousand.md
source_hash: "f8c05791"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

10'a bölmek, 10 ile çarpmanın ters işlemidir. Çarparken rakamlar sola kayıyorsa, bölerken sağa kayar.

## Rakamlar sağa kayar

@fig:dpl-divide-chart içindeki tabloya bakın. Her satır, üstündeki satırın 10'a bölünmüş hâlidir. Her rakam bir basamak sağa kayar. Rakamlar ondalık noktayı geçince, nokta ile ilk rakam arasındaki boş basamaklara sıfır yazarız.

::: figure fig:dpl-divide-chart {fig=s6-dpl-divide-chart width=1}
45, 4.5, 0.45 ve 0.045 satırlarını içeren bir basamak tablosu. Her satır, üstündeki satırın 10'a bölünmüş hâlidir. Oklar her rakamı, bir basamak sağındaki aynı rakama bağlar. Sıfırlar rakamlardan önceki boş basamakları doldurur.
:::

::: proposition prop:dpl-divide-power (10, 100 ve 1000'e bölmek)
Bir ondalık gösterimi 10'a bölmek için her rakamı bir basamak sağa kaydırın. 100'e bölmek için her rakamı iki basamak sağa kaydırın. 1000'e bölmek için her rakamı üç basamak sağa kaydırın. Nokta ile rakamlar arasındaki boş basamaklara sıfır koyun.
:::

::: proof (Neden işe yarar)
Bölme, çarpınca bizi başladığımız sayıya geri götüren sayıyı arar. 45'in rakamlarını bir basamak sağa kaydırırsak 4.5 elde ederiz. @prop:dpl-times-power gereği $10 \times 4.5 = 45$ olur, çünkü rakamlar bir basamak sola geri kayar. Bu yüzden $45 \div 10 = 4.5$ olur. Aynı gerekçe 100 ve 1000 için de geçerlidir, yalnızca iki ve üç basamak kayar. Bunu kesirlerle de görebiliriz: 10'a bölmek, sayının $\frac{1}{10}$'ini bulmaktır ve 4 onluğun $\frac{1}{10}$'i 4 birliktir.
:::

::: example ex:dpl-one-sheet (Bir kâğıt ne kadar kalın?)
Daha kalın kâğıtlardan oluşan 1000 kâğıtlık bir paket 96 mm yüksekliğindedir. Bir kâğıt ne kadar kalındır? $96 \div 1000$ işlemini yapın. Onlar basamağındaki 9, üç basamak sağa kayarak yüzde birler basamağına gelir. 6, birler basamağından binde birler basamağına kayar. Birler ve onda birler basamakları boş kalır, oralara sıfır yazarız: $96 \div 1000 = 0.096$. Bir kâğıt 0.096 mm kalınlığındadır, yani 0.1 mm'den biraz azdır.
:::

::: example ex:dpl-whole-divided (100'e bölünen bir doğal sayı)
$3 \div 100$ işlemini yapın. 3'ü 3.00 diye düşünün. 3, birler basamağından yüzde birler basamağına, yani iki basamak sağa kayar. Bu yüzden $3 \div 100 = 0.03$ olur. Kontrol edin: $100 \times 0.03 = 3$.
:::

::: pitfall pit:dpl-missing-zeros (Basamakları tutan sıfırlar)
Eren $3 \div 100 = 0.3$ yazıyor. Oysa $100 \times 0.3 = 30$ eder, 3 değil. 3'ü yalnızca bir basamak kaydırmış. Rakamları kaydırırken basamakları sayın ve her boş basamağı 0 ile doldurun. Çarpmayla yapılan bir kontrol hatayı bulur.
:::

## Oyun: Hangi kart?

İki oyunculu bir oyun. Altı işlem kartı hazırlayın: $\times 10$, $\times 100$, $\times 1000$, $\div 10$, $\div 100$ ve $\div 1000$. 4.8, 0.36, 25, 7.05 ve 0.009 gibi ondalık gösterimlerle sayı kartları hazırlayın. @fig:dpl-game-cards kartlardan bazılarını gösteriyor.

::: figure fig:dpl-game-cards {fig=s6-dpl-game-cards width=0.85}
Boyalı altı işlem kartı. Altlarında 4.8 sayı kartı, yüzü aşağı bakan bir kart ve 0.048 cevabı.
:::

1. Sayı kartlarını yüzleri aşağı bakacak biçimde üst üste koyun. A oyuncusu en üstteki sayı kartını alır ve gösterir.
2. A oyuncusu bir işlem kartı seçer ve gizli tutar. A oyuncusu cevabı bulur ve kâğıda yazar. Sonra kartı resimdeki gibi yüzü aşağı koyar.
3. B oyuncusu gizli kartı söylemelidir. 4.8 ve 0.048 için kart $\div 100$'dür, çünkü her rakam iki basamak sağa kaymıştır.
4. B oyuncusu doğru bilirse 1 puan alır. A oyuncusu yanlış cevap yazmışsa B oyuncusu 2 puan alır.
5. Rolleri değiştirin. 10 puana ilk ulaşan oyuncu kazanır.

Oyunu bu kez art arda üç işlem kartıyla yeniden oynayın, örneğin önce $\times 100$, sonra $\div 1000$. İkisinin işini yapan tek bir kart bulabilir misiniz?

::: check chk:dpl-divide
1. $72 \div 10$, $72 \div 100$ ve $72 \div 1000$ işlemlerini yapın.
2. $5.6 \div 100$ işlemini yapın.
3. 1000 pirinç tanesinin kütlesi 25 g'dır. Bir tanenin kütlesi kaçtır?
:::
