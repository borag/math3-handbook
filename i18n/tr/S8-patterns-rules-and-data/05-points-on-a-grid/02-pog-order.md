---
title: Sıra önemlidir
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/02-pog-order.md
source_hash: "13071f90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim $(1, 4)$ ve $(4, 1)$ noktalarını işaretliyor. İkisinde de 1 ve 4 sayıları var ama @fig:pog-swap içindeki resim bu noktaların birbirinden uzak olduğunu gösteriyor. Birinci nokta 1 sağda ve 4 yukarıda. İkinci nokta 4 sağda ve 1 yukarıda.

::: figure fig:pog-swap {fig=s8-pog-swap width=0.8}
$(1, 4)$ ve $(4, 1)$ noktalarında aynı sayılar farklı sırada. Bunlar farklı noktalardır.
:::

::: proposition prop:pog-one-pair (Bir nokta, bir çift)
Izgaranın çizgilerinin kesiştiği her noktanın tam olarak bir koordinat çifti vardır. İki çift, ancak birinci koordinatları eşit ve ikinci koordinatları eşitse aynı noktayı adlandırır.
:::

::: proof (Neden işe yarar)
Birinci koordinat, noktanın hangi dikey çizgi üzerinde olduğunu söyler. İkinci koordinat, noktanın hangi yatay çizgi üzerinde olduğunu söyler. Bir dikey çizgi ile bir yatay çizgi tam olarak bir noktada kesişir. Yani bir çift bir nokta verir. Birinci koordinatlar farklıysa noktalar farklı dikey çizgiler üzerindedir, bu yüzden farklı noktalardır. İkinci koordinatlar için de aynısı doğrudur.
:::

::: example ex:pog-same (Sıranın önemli olmadığı durum)
$(3, 3)$'ün sayılarının yerini değiştirin, yine $(3, 3)$ elde edersiniz: aynı nokta. @prop:pog-one-pair ile, yer değiştirme ancak iki sayı eşitse aynı noktayı verir.
:::

::: pitfall pit:pog-up-first (Önce yukarı gitmek)
Ben $(2, 5)$'i işaretliyor. Önce 2 yukarı, sonra 5 sağa gidiyor ve $(5, 2)$ noktasına varıyor. Her zaman önce sağa gidin. Birinci sayı sağa gitmek içindir.
:::

Bazı noktalar iki sayı doğrusunun üzerindedir. @fig:pog-edges bunlardan üçünü gösteriyor. Alt çizgi üzerindeki bir nokta 0 yukarı gitmiştir, bu yüzden ikinci koordinatı 0'dır, $(4, 0)$ gibi. Sol çizgi üzerindeki bir nokta 0 sağa gitmiştir, bu yüzden birinci koordinatı 0'dır, $(0, 3)$ gibi. Orijin $(0, 0)$'dır.

::: figure fig:pog-edges {fig=s8-pog-edges width=0.8}
İki sayı doğrusu üzerindeki noktalar: alt çizgide $(4, 0)$, sol çizgide $(0, 3)$ ve orijin $(0, 0)$.
:::

::: check chk:pog-order
1. $(2, 6)$ ve $(6, 2)$ noktalarını işaretleyin. Aralarında sağa doğru kaç kare var?
2. $(5, 0)$ alt çizgi üzerinde mi, sol çizgi üzerinde mi?
3. Lan “$(3, 7)$ ve $(7, 3)$ aynı noktadır, çünkü sayıları aynı” diyor. Haklı mı? Açıklayın.
:::
