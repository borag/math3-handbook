---
title: Sıra önemlidir
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/02-pog-order.md
source_hash: "13071f90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim $(1, 4)$ ve $(4, 1)$ noktalarını işaretliyor. İkisinde de 1 ve 4 sayıları var ama @fig:pog-swap içindeki resim bu noktaların birbirinden uzak olduğunu gösteriyor. Birinci nokta 1 birim sağda ve 4 birim yukarıda. İkinci nokta 4 birim sağda ve 1 birim yukarıda.

::: figure fig:pog-swap {fig=s8-pog-swap width=0.8}
$(1, 4)$ ve $(4, 1)$ noktalarında aynı sayılar farklı sırada. Bunlar farklı noktalardır.
:::

::: proposition prop:pog-one-pair (Bir nokta, bir sıralı ikili)
Izgaranın çizgilerinin kesiştiği her noktayı tek bir sıralı ikili gösterir. Bir sıralı ikili, sırası önemli olan iki sayıdır. İki sıralı ikili, ancak birinci koordinatları eşit ve ikinci koordinatları eşitse aynı noktayı adlandırır.
:::

::: proof (Neden işe yarar)
Birinci koordinat, noktanın hangi düşey çizgi üzerinde olduğunu söyler. İkinci koordinat, noktanın hangi yatay çizgi üzerinde olduğunu söyler. Bir düşey çizgi ile bir yatay çizgi tek bir noktada kesişir. Yani bir sıralı ikili bir nokta verir. Birinci koordinatlar farklıysa noktalar farklı düşey çizgiler üzerindedir, bu yüzden farklı noktalardır. İkinci koordinatlar için de aynısı doğrudur.
:::

::: example ex:pog-same (Sıra önemli olmadığında)
$(3, 3)$'ün sayılarının yerini değiştirin, yine $(3, 3)$ elde edersiniz: aynı nokta. @prop:pog-one-pair ile, yer değiştirme ancak iki sayı eşitse aynı noktayı verir.
:::

::: pitfall pit:pog-up-first (Önce yukarı gitmek)
Eren $(2, 5)$'i işaretliyor. Önce 2 birim yukarı, sonra 5 birim sağa gidiyor ve $(5, 2)$ noktasına varıyor. Her zaman önce sağa gidin. Birinci sayı sağa gitmek içindir.
:::

Bazı noktalar eksenlerin üzerindedir. @fig:pog-edges bunlardan üçünü gösteriyor. Yatay eksen üzerindeki bir noktaya giderken hiç yukarı çıkılmaz, bu yüzden ikinci koordinatı 0'dır, $(4, 0)$ gibi. Düşey eksen üzerindeki bir noktaya giderken hiç sağa gidilmez, bu yüzden birinci koordinatı 0'dır, $(0, 3)$ gibi. Orijin $(0, 0)$'dır.

::: figure fig:pog-edges {fig=s8-pog-edges width=0.8}
Eksenler üzerindeki noktalar: yatay eksende $(4, 0)$, düşey eksende $(0, 3)$ ve orijin $(0, 0)$.
:::

::: check chk:pog-order
1. $(2, 6)$ ve $(6, 2)$ noktalarını işaretleyin. Aralarında sağa doğru kaç kare var?
2. $(5, 0)$ noktası yatay eksen üzerinde mi, düşey eksen üzerinde mi?
3. Canan “$(3, 7)$ ve $(7, 3)$ aynı noktadır, çünkü sayıları aynı” diyor. Haklı mı? Açıklayın.
:::
