---
title: Çizgiler arasındaki noktalar
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/05-pog-between.md
source_hash: "085dc893"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir nokta iki çizginin kesiştiği yerde durmak zorunda değildir. @fig:pog-between içinde $A$ noktası sağa doğru 2 ile 3'ün tam ortasında, 1 hizasındaki yatay çizginin üzerindedir. Bu yüzden koordinatları $(2.5, 1)$'dir. Koordinatlar, bir sayı doğrusundaki gibi ondalık gösterimler ya da kesirler olabilir.

::: figure fig:pog-between {fig=s8-pog-between width=0.8}
Çizgiler arasındaki noktalar: $A(2.5, 1)$, $B(1, 3.5)$ ve $C(4.5, 2.5)$. $M(3, 4)$ noktası, $(1, 4)$ ile $(5, 4)$ noktalarının tam ortasındadır.
:::

$C$ noktası iki düşey çizginin tam ortasında ve iki yatay çizginin de tam ortasında. Koordinatları $(4.5, 2.5)$'tir ve ızgaranın bir karesinin ortasında durur.

::: example ex:pog-halfway (Ortadaki nokta)
$(1, 4)$ ve $(5, 4)$ noktaları aynı yatay çizgi üzerindedir. 1 ile 5'in tam ortasındaki sayı 3'tür, çünkü $1 + 5 = 6$ ve $6 \div 2 = 3$. Böylece ortadaki nokta, @fig:pog-between içindeki gibi $M(3, 4)$ olur. Kontrol: iki uca da 2 kare uzaklıktadır.
:::

::: pitfall pit:pog-half-square (Yarım yanlış tarafta)
Eren $(2.5, 1)$'i 2 birim sağa ve 1.5 birim yukarıya işaretliyor. Yarım birinci koordinatındır, bu yüzden sağa doğru gidilir. Nokta, sağa doğru 2 ile 3'ün tam ortasında, 1 hizasındaki yatay çizginin üzerindedir.
:::

## Oyun: Amiral Battı

Her oyuncuya kareli kâğıt ve kalem gerekir. Oyun iki kişiyle oynanır.

1. Her oyuncu sağa ve yukarı doğru 0'dan 6'ya kadar giden iki ızgara çizer: biri kendi gemileri için, biri atışları için. @fig:pog-ships iki ızgarayı gösteriyor.
2. Her oyuncu kendi ızgarasındaki kesişme noktalarına 3 gemi saklar: 3 noktalık bir gemi, 2 noktalık bir gemi ve 1 noktalık bir gemi. Her gemi sağa ya da yukarı doğru düz bir çizgi üzerindedir. Izgaranızı göstermeyin.
3. Sırayla atış yapın. Bir nokta söyleyin, örneğin “$(4, 2)$”. Öbür oyuncu, o noktada gemilerinden biri varsa “vurdun”, yoksa “ıska” der.
4. Her atışı atış ızgaranızda işaretleyin: vurduysanız çarpı, ıska olduysa halka.
5. Öbür oyuncunun gemilerinin her noktasını ilk vuran oyuncu kazanır.

::: figure fig:pog-ships {fig=s8-pog-ships width=1}
Devam eden bir “Amiral Battı” oyunu. (a) Kim'in kendi gemileri. (b) Kim'in Eren'in gemilerine atışları; isabetler çarpı, ıskalar halka ile gösterilmiş.
:::

::: check chk:pog-between
1. $(0.5, 2)$, $(3, 1.5)$ ve $(5.5, 5.5)$ noktalarını işaretleyin.
2. $(2, 3)$ ile $(2, 9)$ noktalarının tam ortasındaki noktayı bulun.
3. @fig:pog-ships (b) içinde Kim, $(4, 2)$ ve $(4, 3)$ noktalarını vurdu. Sonra hangi noktaları denemeli? Açıklayın.
:::
