---
title: Kareli kâğıtta dizilimler
source: content/S3-multiplying-and-dividing/02-arrays/04-squared-paper.md
source_hash: "051bedc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareli kâğıda kareler dizilimi çizebilirsiniz. @fig:arr-grid (a) içindeki gibi, her birinde 5 kare olan 2 satırı boyayın. Kareler birbirine değer, bu yüzden dizilim bir dikdörtgendir. Dizilimde her birinde 5 kare olan 2 satır var, yani $2 \times 5 = 10$ kare var.

::: figure fig:arr-grid {fig=s3-arr-grid width=1}
Kare dizilimleri: (a) 5'er karelik 2 satır; (b) 3'er karelik 4 satır; (c) 6'şar parçalık 3 satırı olan bir çikolata.
:::

Bir çikolata da bir kare dizilimidir. @fig:arr-grid (c) içindeki çikolatanın 6'şar parçalık 3 satırı var. Altışar sayın: 6, 12, 18. Çikolatada 18 parça var.

::: proposition prop:arr-rectangle (Kareli bir dikdörtgen)
3'er karelik 4 satırı olan kareli bir dikdörtgende $4 \times 3$ kare vardır. Satır sayısını bulmak için bir kenar boyunca, her satırdaki kare sayısını bulmak için üst kenar boyunca kareleri sayın.
:::

::: proof (Neden işe yarar)
Dikdörtgende kareler aynı uzunlukta satırlar hâlindedir, bu yüzden bu bir dizilimdir. Bir kenar boyunca inen kareler her satırdan bir kareyi gösterir, bu yüzden onların sayısı satır sayısıdır. Üst kenar boyunca uzanan kareler tam bir satırdır.
:::

::: example ex:arr-tiles (Zemin karoları)
Bir zeminde 4'er karolu 5 satır kare karo var. Dörder sayın, 5 adım: 4, 8, 12, 16, 20. Demek ki $5 \times 4 = 20$ karo var. Her karoyu tek tek saymanız gerekmez.
:::

::: pitfall pit:arr-side-lines (Çizgileri değil, kareleri sayın)
Eren satırları bulmak için dikdörtgenin kenarındaki çizgileri sayıyor ve 4 satır için 5 çizgi buluyor. Çizgi sayısı her zaman kare sayısından bir fazladır, çünkü her karenin her iki yanında bir çizgi vardır. Kareleri sayın.
:::

::: check chk:arr-grid
1. Kareli bir dikdörtgende 3'er karelik 3 satır var. Kaç kare var?
2. 7'şer karelik 2 satırı olan bir kare dizilimi çizin. Çarpmasını yazın.
3. Bir çikolatanın 5'er parçalık 4 satırı var. Eren bir satırı yiyor. Kaç parça kalır?
:::
