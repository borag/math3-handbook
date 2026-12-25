---
title: Dengeyi koruyun
source: content/S8-patterns-rules-and-data/07-missing-number/02-mbx-balance.md
source_hash: "890b1c50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in terazisi, eşittir işaretinin ne demek olduğunu gösterir. İki kefede aynı ağırlık varsa terazi dengededir. Bütün küpler aynı ağırlıktadır ve her torbada aynı sayıda gizli küp vardır. (Boş torbaların ağırlığı yok denecek kadar azdır.)

Şimdi Kim sol kefeye 3 torba ve 2 tek küp, sağ kefeye 14 küp koyuyor. Terazi, @fig:mbx-balance (a) içindeki gibi dengededir. Bir torbada $\square$ küp varsa $3 \times \square + 2 = 14$ olur. Eren, (b) resmindeki gibi her iki taraftan 2 küp alıyor. Her taraf 2 küp hafifler, bu yüzden terazi dengede kalır ve $3 \times \square = 12$ olur. Sonra her tarafı 3 eşit parçaya ayırıyor. (c) resminde görüldüğü gibi, bir torba 12 küpün üçte birine, yani 4 küpe denk gelir. Demek ki her torbada 4 küp var.

::: figure fig:mbx-balance {fig=s8-mbx-balance width=1}
Terazi ile çözüm. (a) 3 torba ve 2 küp, 14 küpe denk. (b) Her taraftan 2 küp alın: 3 torba, 12 küpe denk. (c) Her tarafı 3 eşit parçaya ayırın: 1 torba, 4 küpe denk.
:::

::: proposition prop:mbx-level (Dengeyi koruyun)
İki taraf eşitse, şunları yaptığınızda eşit kalırlar:

- iki tarafa da aynı sayıyı eklemek;
- iki taraftan da aynı sayıyı çıkarmak;
- iki tarafı da aynı sayıyla çarpmak;
- iki tarafı da aynı sayıya bölmek, bu sayı 0 değilse.
:::

::: proof (Neden işe yarar)
İki taraf aynı sayıdır. Aynı sayıya aynı işlemi yaptığınızda her seferinde aynı sonucu elde edersiniz. Terazide, iki kefe de aynı ağırlığı kazanırsa ya da kaybederse aynı ağırlıkta kalır.
:::

::: example ex:mbx-write (Teraziden denkleme)
Bir terazinin bir tarafında 2 torba ve 5 küp, öbür tarafında 17 küp var. Denklem $2 \times \square + 5 = 17$ olur. Her taraftan 5 çıkarın: $2 \times \square = 12$. Her tarafı ikiye bölün: $\square = 6$. Kontrol edin: $2 \times 6 + 5 = 17$.
:::

::: example ex:mbx-both (İki tarafta da torbalar)
Sol kefede 5 torba ve 1 küp var. Sağ kefede 2 torba ve 13 küp var. Terazi dengede. Her taraftan 2 torba alın: 3 torba ve 1 küp, 13 küpe denk. Her taraftan 1 küp alın: 3 torba, 12 küpe denk. Demek ki her torbada 4 küp var. Kontrol edin: $5 \times 4 + 1 = 21$ ve $2 \times 4 + 13 = 21$. Geriye doğru çalıştırılan bir makine bunu yapamaz, çünkü bilinmeyen iki tarafta da vardır.
:::

::: pitfall pit:mbx-one-side (Yalnızca bir tarafı değiştirmek)
Eren, sol kefeden 2 küp alıyor ama sağ kefeden almıyor. Şimdi sağ kefe daha ağırdır ve terazi, @fig:mbx-tip içindeki gibi yana yatar. Taraflar artık eşit değildir. İki tarafa da her zaman aynı işlemi yapın.
:::

::: figure fig:mbx-tip {fig=s8-mbx-tip width=0.56}
Eren, 2 küpü yalnızca sol kefeden alıyor. Sağ kefe şimdi daha ağır ve terazi yana yatıyor.
:::

::: check chk:mbx-balance
1. 4 torba ve 3 küp, 23 küpe denk. Denklemi yazın ve bir torbadaki küp sayısını bulun.
2. 3 torba ve 7 küp, 1 torba ve 15 küpe denk. Bir torbada kaç küp var?
3. Kim şöyle diyor: “Dengede olan bir terazinin her kefesine 3 küp daha koyun. Terazi dengede kalır.” Haklı mı? Açıklayın.
:::
