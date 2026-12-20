---
title: Noktaları ve şekilleri kaydırmak
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/04-pog-move.md
source_hash: "f5ef128e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in noktası $(2, 1)$'de. Onu 3 kare sağa ve 2 kare yukarı kaydırıyor. Nokta $(5, 3)$'e geliyor. Birinci koordinat 3 arttı, ikinci koordinat 2 arttı.

::: proposition prop:pog-slide (Bir noktayı kaydırmak)
Bir noktayı $a$ kare sağa ve $b$ kare yukarı kaydırdığınızda birinci koordinatına $a$, ikinci koordinatına $b$ ekleyin. Sola ya da aşağı kaydırmak için eklemek yerine çıkarın.
:::

::: proof (Neden işe yarar)
Sağa giden her kare, bir kare daha sağ demektir, bu yüzden birinci koordinat her kare için 1 artar: toplamda $a$ artar. Sağa kaydırma yüksekliği değiştirmez. Aynı biçimde, yukarı kaydırma ikinci koordinata $b$ ekler ve birinci koordinatı değiştirmez.
:::

Bir şekli kaydırmak için köşelerinin her birini aynı biçimde kaydırın ve yeni köşeleri aynı sırayla birleştirin. @fig:pog-move içindeki üçgen 4 kare sağa ve 1 kare yukarı kayıyor.

::: figure fig:pog-move {fig=s8-pog-move width=0.9}
Köşeleri $(1, 1)$, $(3, 1)$ ve $(1, 4)$ olan üçgen 4 sağa ve 1 yukarı kayıyor. Yeni köşeleri $(5, 2)$, $(7, 2)$ ve $(5, 5)$ olur. Her köşe aynı ok boyunca hareket eder.
:::

::: example ex:pog-slide-triangle (Bir üçgeni kaydırmak)
@fig:pog-move içinde $(1, 1)$ köşesi $(1 + 4, 1 + 1) = (5, 2)$'ye gider. $(3, 1)$ köşesi $(7, 2)$'ye, $(1, 4)$ köşesi $(5, 5)$'e gider. Yeni üçgenin boyutu ve biçimi eskisiyle aynıdır: kaydırma bir şekli ne uzatır ne de döndürür.
:::

::: example ex:pog-slide-back (Sola ve aşağı kaydırmak)
$(6, 5)$ noktasını 2 kare sola ve 3 kare aşağı kaydırın. Çıkarın: $(6 - 2, 5 - 3) = (4, 2)$.
:::

::: pitfall pit:pog-both-first (İki sayıyı da birinci koordinata eklemek)
$(2, 1)$ noktasını 3 sağa ve 2 yukarı kaydırmak için Ben iki sayıyı da birinci koordinata ekliyor ve $(7, 1)$ buluyor. Yukarı kaydırma ikinci koordinatı değiştirir. Doğru cevap $(5, 3)$'tür.
:::

::: check chk:pog-move
1. $(3, 4)$ noktasını 5 kare sağa ve 1 kare yukarı kaydırın.
2. $(8, 6)$ noktasını 3 kare sola ve 6 kare aşağı kaydırın. Nokta nereye gelir?
3. Bir kaydırma $(1, 2)$ noktasını $(4, 7)$ noktasına götürüyor. Aynı kaydırma $(2, 2)$ noktasını nereye götürür?
:::
