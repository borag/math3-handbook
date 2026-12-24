---
title: Onluğa tamamlayarak toplayın
source: content/S1-numbers-to-100/07-numbers-to-20/03-make-ten-to-add.md
source_hash: "3abb7763"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$8 + 5$ kaçtır? 8'den ileriye doğru sayabilirsiniz: dokuz, on, on bir, on iki, on üç. Ama toplamı 10 olan sayıları kullanan daha hızlı bir yol var.

@fig:make-ten-add içindeki (a) resmine bakın. İlk çerçevede 8 sayma pulu var, yani 2 yer boş. 5 pulun 2 tanesini (b)'deki gibi bu yerlere taşıyın. Şimdi ilk çerçeve dolu: bu bir onluktur. Öbür çerçevede 3 pul kalır. On ile 3, 13 eder. Demek ki $8 + 5 = 13$.

::: figure fig:make-ten-add {fig=s1-make-ten-add width=0.71}
(a) 8 pul ve 5 pul. (b) 2 pul boş yerlere taşınıyor. Şimdi bir onluk ve 3 pul var.
:::

Bu yola **onluğa tamamlama** denir. İkinci sayıyı iki parçaya ayırırsınız: bir parça onluğu doldurur, öbür parça artar. $8 + 5$ için 8'i 10'a tamamlayan sayı 2'dir ve $5 = 2 + 3$ olur.

::: proposition prop:make-ten (Onluğa tamamlama)
Bir toplam ondan büyükse önce ikinci sayının, birinci sayıyla onluğu tamamlayan parçasını toplayın. Sonra artan parçayı toplayın. Örneğin $8 + 5 = 8 + 2 + 3 = 10 + 3 = 13$.
:::

::: proof (Neden işe yarar)
5'i 2 ve 3 olarak ayırmak pulları değiştirmez: aynı 5 pul iki grup hâlindedir. 2 pulu ilk çerçeveye taşımak da pulların sayısını değiştirmez. Bu yüzden toplam aynı kalır ve artık okuması kolaydır: dolu bir onluk ve 3 pul daha.
:::

@fig:make-ten-line aynı toplamı sayı doğrusunda gösteriyor. 8'den 2 atlayarak 10'a ulaşın. Sonra kalan 3'ü atlayarak 13'e ulaşın.

::: figure fig:make-ten-line {fig=s1-make-ten-line width=0.97}
$8 + 5$ sayı doğrusunda: 10'a ulaşmak için 2 atlayın, sonra 3 daha atlayın.
:::

::: example ex:nine-plus-six (Dokuz ve altı)
$9 + 6$ kaçtır? 9'u 10'a tamamlayan sayı 1'dir, bu yüzden 6'yı 1 ve 5 olarak ayırın. Sonra $9 + 1 = 10$ ve $10 + 5 = 15$ olur. Demek ki $9 + 6 = 15$.
:::

## Oyun: 11'den 18'e bingo

1'den 9'a kadar sayı kartlarına, her sayıdan ikişer tane, ve birkaç sayma puluna ihtiyacınız var. Her oyuncu altı kareli bir tahta yapar ve @fig:teen-bingo içindeki gibi karelere 11'den 18'e kadar altı farklı sayı yazar. Kartları karıştırın ve yüzü aşağı koyun. Sıra size gelince iki kart çevirin ve toplayın. Toplamı bulmak için onluğa tamamlayın ve nasıl yaptığınızı söyleyin: “7 ile 3 on eder, 3 daha 13.” Toplam tahtanızdaysa üzerine bir pul koyun. Değilse sıranız biter. Altı karesinin hepsinde pul olan ilk oyuncu kazanır.

::: figure fig:teen-bingo {fig=s1-teen-bingo width=0.63}
İki bingo tahtası. Canan 7 ve 6'yı çevirdi. Toplam 13 olduğu için 13'ü kapatıyor.
:::

::: check chk:make-ten-to-add
1. 7'yi 10'a tamamlayan sayı kaçtır?
2. $7 + 5$ toplamını onluğa tamamlayarak bulun.
3. $9 + 4$ toplamını onluğa tamamlayarak bulun.
:::
