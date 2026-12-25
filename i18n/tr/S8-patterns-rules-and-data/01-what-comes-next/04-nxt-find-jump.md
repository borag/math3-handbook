---
title: Sıçramayı ve eksik sayıları bulun
source: content/S8-patterns-rules-and-data/01-what-comes-next/04-nxt-find-jump.md
source_hash: "db245fa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren yırtık bir sayfada bir liste buluyor: 12, 19, 26, 33. Kural nedir? @fig:nxt-gaps içindeki gibi komşu sayılar arasındaki farklara bakın. 12'den 19'a 7 var. 19'dan 26'ya 7 var, 26'dan 33'e de 7 var. Bütün farklar eşit, bu yüzden liste yedişer yedişer artıyor. Adım kuralı “12'den başlayın ve her seferinde 7 ekleyin” olur.

::: figure fig:nxt-gaps {fig=s8-nxt-gaps width=1}
Komşu sayılar arasındaki farklar altlarına yazılmış iki liste. (a) 12, 19, 26, 33 listesinin farklarının hepsi 7'dir. (b) 1, 3, 6, 10, 15 listesinin farkları 2, 3, 4 ve 5'tir, yani büyür.
:::

::: proposition prop:nxt-gaps (Eşit farklar)
Komşu sayılar arasındaki bütün farklar eşitse liste bir adım kuralına uyar. Sıçrama, farkın büyüklüğüdür.
:::

::: proof (Neden işe yarar)
Bir adım kuralı her yeni sayıyı bulmak için aynı sayıyı ekler. Bu yüzden her fark o sayıdır. Bütün farklar aynı sayı olduğunda da her yeni sayı, kendinden önceki sayı ile bu farkın toplamıdır.
:::

Bir listeyi kontrol etmek için yalnızca ilk farka değil, her farka bakın. @fig:nxt-gaps (b) içindeki liste 2 farkıyla başlar ama sonraki fark 3'tür. Farkları büyür, bu yüzden adım kuralı yoktur. Yine de bir kuralı var: önce 2, sonra 3, sonra 4, sonra 5 ekleyin. Bu sayılarla Bölüm 2'de yeniden karşılaşacaksınız.

Bazen bir listenin ortasındaki bir sayı eksiktir. O zaman boşluğu doldurmak için sıçramayı kullanın.

::: example ex:nxt-missing-one (Bir eksik sayı)
Boşluğu doldurun: 6, 10, $\square$, 18, 22. Gördüğünüz farklar 4'tür, bu yüzden sıçrama 4'tür. Eksik sayı $10 + 4 = 14$'tür. Kontrol: $14 + 4 = 18$.
:::

::: example ex:nxt-missing-two (Bir boşlukta iki sıçrama)
Boşlukları doldurun: 15, $\square$, 29, $\square$, 43. 15'ten 29'a iki sıçrama var. $29 - 15 = 14$ ve $14 \div 2 = 7$. Yani sıçrama 7'dir. Eksik sayılar $15 + 7 = 22$ ve $29 + 7 = 36$'dır. Kontrol: $36 + 7 = 43$.
:::

::: pitfall pit:nxt-one-gap (İki sıçrama bir sıçrama değildir)
Kim 15, $\square$, 29 listesini $15 + 14 = 29$ ile dolduruyor. Sıçramanın 14 olduğunu söylüyor. Ama 15'ten 29'a iki sıçrama var: biri kutuya, biri kutudan. Farkı bölmeden önce sıçramaları sayın.
:::

::: check chk:nxt-find-jump
1. Sıçramayı ve sonraki iki sayıyı bulun: 9, 17, 25, 33.
2. Boşlukları doldurun: 40, 34, $\square$, 22, $\square$.
3. Boşlukları doldurun: 8, $\square$, $\square$, 32. (İpucu: 8'den 32'ye kaç sıçrama var?)
:::
