---
title: Parayı sayın
source: content/S2-adding-and-subtracting/10-coins-and-notes/02-count-money.md
source_hash: "32511bf2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kesede ne kadar para var? Bütün parçaları çıkarın. En büyük parçayı başa koyun, sonra ondan bir küçüğünü koyun ve en küçüğüne kadar böyle devam edin. Sonra @fig:money-count içindeki gibi parça parça ileriye doğru sayın.

::: figure fig:money-count {fig=s2-money-count width=1}
En büyük parçadan başlayarak sayın. Her parçanın altında o ana kadarki tutar yazıyor: 50, 70, 80, 90, 95, 97, 98.
:::

50'lik kâğıt parayla başlayın. 20 ileri sayın: 70. Sonra onar onar ileriye doğru sayın: 80, 90. Sonra 5 daha: 95. Sonra 2 daha: 97. Sonra 1 daha: 98. Kesede 98 lira var.

::: proposition prop:money-biggest-first (En büyükten sayın)
Paranın tutarı, bütün parçaların değerlerinin toplamıdır. Değerleri istediğiniz sırayla toplayabilirsiniz. En büyük parçalarla başlarsanız önce büyük adımlarla, sonra küçük adımlarla ileriye doğru sayarsınız.
:::

::: proof (Neden işe yarar)
Tutar, $50 + 20 + 10 + 10 + 5 + 2 + 1$ gibi bir toplamdır. Sayıları istediğiniz sırayla toplayıp aynı toplamı bulabilirsiniz. Bunu ilk kitapta gördünüz. Demek ki sırayı siz seçebilirsiniz. En büyük parça başa gelince ilk adımlar kolay olan onluk adımlar olur, son adımlar ise küçüktür.
:::

::: example ex:money-skip (Aynı madenî paraları sayın)
Canan'ın 5'lik altı madenî parası var. Beşer beşer ritmik sayıyor: 5, 10, 15, 20, 25, 30. Canan'ın 30 lirası var. Eren'in 10'luk dört, 2'lik üç madenî parası var. Önce onar onar, sonra ikişer ikişer sayıyor: 10, 20, 30, 40, sonra 42, 44, 46. Eren'in 46 lirası var.
:::

::: pitfall pit:money-mixed-order (Karışık sırayla saymayın)
Kim, madenî paralarını masanın üzerinde durdukları sırayla sayıyor: 2, sonra 10 fazlası 12, sonra 5 fazlası 17, sonra 1 fazlası 18, sonra 10 fazlası 28. Kim'in sonucu doğru, ama her adım zor ve yanılmak kolay. Önce parçaları en büyükten en küçüğe doğru sıralayın. Sonra ileriye doğru sayın.
:::

::: check chk:money-count
1. Sayın: 10, 10, 10, 5, 2.
2. Sayın: 50, 20, 20, 5, 1, 1.
3. Eren'in 100'lük bir kâğıt parası, 20'lik bir kâğıt parası ve 10'luk üç madenî parası var. Eren'in ne kadar parası var?
:::
