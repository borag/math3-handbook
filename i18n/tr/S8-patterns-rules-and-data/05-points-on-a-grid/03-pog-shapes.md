---
title: Izgara üzerinde şekiller
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/03-pog-shapes.md
source_hash: "1fb57b89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan dört nokta işaretliyor: $(1, 1)$, $(5, 1)$, $(5, 3)$ ve $(1, 3)$. Noktaları bu sırayla birleştiriyor, sonra son noktayı birinciyle birleştiriyor. @fig:pog-shapes (a) içindeki gibi bir dikdörtgen elde ediyor.

::: figure fig:pog-shapes {fig=s8-pog-shapes width=1}
(a) Köşeleri $(1, 1)$, $(5, 1)$, $(5, 3)$ ve $(1, 3)$ olan dikdörtgen. Alt kenarının uzunluğu $5 - 1 = 4$, sol kenarının uzunluğu $3 - 1 = 2$'dir. (b) Bir karenin üç köşesi. Dördüncü köşe nerede?
:::

Alt kenar ne kadar uzun? Uçlarının, $(1, 1)$ ve $(5, 1)$'in, ikinci koordinatları aynı, bu yüzden kenar dümdüz sağa gider. 1 sağda başlar ve 5 sağda biter. Yani $5 - 1 = 4$ kare uzunluğundadır. Sol kenar $(1, 1)$ noktasından $(1, 3)$ noktasına yukarı doğru gider. Yani $3 - 1 = 2$ kare uzunluğundadır.

::: proposition prop:pog-length (Sağa ve yukarı giden kenarlar)
İkinci koordinatları aynı olan iki nokta bir yatay çizgi üzerindedir. Aralarındaki uzaklık, büyük birinci koordinattan küçük olanı çıkarınca bulunur. Aynı biçimde, birinci koordinatları aynı olan iki nokta bir düşey çizgi üzerindedir ve aralarındaki uzaklık ikinci koordinatlarının farkıdır.
:::

::: proof (Neden işe yarar)
İki nokta aynı yüksekliktedir. Bu yüzden birinden öbürüne ızgaranın bir çizgisi boyunca, her seferinde bir kare ilerleyerek yürüyebilirsiniz. Her kare için birinci koordinat 1 artar. Bu yüzden karelerin sayısı, birinci koordinatların farkıdır.
:::

::: example ex:pog-area (Dikdörtgenin alanı)
Canan'ın dikdörtgeni 4 kare uzunluğunda ve 2 kare yüksekliğindedir. Alanı $4 \times 2 = 8$ karedir, çevre uzunluğu ise $4 + 2 + 4 + 2 = 12$ birimdir.
:::

::: example ex:pog-fourth (Dördüncü köşe)
@fig:pog-shapes (b) içinde bir karenin köşeleri $(2, 1)$, $(4, 1)$ ve $(4, 3)$'tür. Alt kenarın uzunluğu $4 - 2 = 2$'dir. Bu yüzden sol kenar $(2, 1)$'den 2 yukarı gider ve dördüncü köşe $(2, 3)$ olur.
:::

::: pitfall pit:pog-count-points (Noktaları değil, kareleri sayın)
Eren $(1, 1)$'den $(5, 1)$'e kadar noktaları 1, 2, 3, 4, 5 diye sayıyor ve kenarın 5 uzunluğunda olduğunu söylüyor. 5 nokta var ama aralarında yalnızca 4 kare var. Kareleri sayın ya da çıkarın: $5 - 1 = 4$.
:::

::: check chk:pog-shapes
1. $(2, 2)$, $(7, 2)$, $(7, 5)$ ve $(2, 5)$ noktalarını işaretleyin ve sırayla birleştirin. Nasıl bir şekil elde edersiniz? Alanını bulun.
2. $(3, 6)$ ile $(3, 1)$ arasındaki uzaklık kaçtır?
3. Bir dikdörtgenin köşeleri $(0, 0)$, $(6, 0)$ ve $(6, 4)$'tür. Dördüncü köşesini bulun.
:::
