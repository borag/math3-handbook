---
title: On fazla ve on eksik
source: content/S1-numbers-to-100/09-a-hundred/04-add-ten-chart.md
source_hash: "b83e0fbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parmağınızı yüzlük tabloda 34'ün üzerine koyun. Bir adım aşağı, bir sonraki satıra gidin. 44'ü bulursunuz. Bir adım daha aşağı inin, 54 olur. @fig:add-ten-chart içindeki resme bakın.

::: figure fig:add-ten-chart {fig=s1-add-ten-chart width=0.64}
34'ten bir satır aşağısı 44, bir satır daha aşağısı 54'tür.
:::

Tablonun her satırında on sayı vardır. Bu yüzden bir satır aşağı inince on sayı ilerlersiniz. Aynı şekilde, sağa doğru bir adım bir fazla, sola doğru bir adım bir eksiktir.

::: proposition prop:add-ten (Tabloda on fazla)
Yüzlük tabloda bir sayının hemen altındaki sayı, ondan on fazladır. Bir sayının hemen üstündeki sayı, ondan on eksiktir.
:::

::: proof (Neden işe yarar)
Her satırda on sayı vardır. 34'ten altındaki sayıya gitmek için satırın kalan kısmı boyunca, sonra bir sonraki satırda aynı sütuna kadar ileriye doğru sayarsınız. Bu toplam on sayı eder, yani $34 + 10 = 44$ bulursunuz. Birler basamağındaki rakam aynı kalır, onlar basamağındaki rakam bir artar.
:::

On eksiğini bulmak için on kez geriye doğru saymanız gerekmez. Bir satır yukarı çıkın: 54'ün 10 eksiği 44'tür ve $54 - 10 = 44$. 20 çıkarmak için iki satır yukarı çıkın. Böylece $54 - 20 = 34$ olur. 20 toplamak için iki satır aşağı inin.

::: example ex:two-rows (30 toplayın)
$26 + 30$ kaçtır? 26'dan başlayın. Üç satır aşağı inin: 36, 46, 56. Demek ki $26 + 30 = 56$.
:::

## Oyun: 100'e yarış

Bir arkadaşınızla oynayın. Bir zara, bir kutu çubuğa ve birkaç lastiğe ihtiyacınız var. Sırayla oynayın. Zarı atın ve zarın gösterdiği kadar çubuk alın. On tane tek çubuğunuz olunca çevrelerine bir lastik takıp bir deste yapın. Her turdan sonra sayınızı onluk ve birlik olarak söyleyin. @fig:race-to-100 içinde Eren'in 47 çubuğu var. Zarı atıyor, 5 geliyor ve 5 çubuk daha alıyor. Şimdi 12 tek çubuğu var, bu yüzden yeni bir deste yapıyor ve 52 çubuğu oluyor. On desteye, yani yüz çubuğa ilk ulaşan oyuncu kazanır.

::: figure fig:race-to-100 {fig=s1-race-to-100 width=0.96}
Eren'in 47 çubuğu var, zarı atıyor, 5 geliyor ve yeni bir deste yapıyor: 52.
:::

::: check chk:add-ten
1. 63'ün 10 fazlası kaçtır?
2. 80'in 10 eksiği kaçtır?
3. $45 + 20$ kaçtır?
:::
