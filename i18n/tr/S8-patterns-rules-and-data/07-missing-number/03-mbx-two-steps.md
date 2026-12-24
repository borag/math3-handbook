---
title: İki adımı geri alın
source: content/S8-patterns-rules-and-data/07-missing-number/03-mbx-two-steps.md
source_hash: "37f15b9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim $3 \times \square + 4 = 19$ yazıyor. Sol tarafı elde etmek için kutuyla başlarsınız, onu 3 ile çarparsınız, sonra 4 eklersiniz. Bölüm 4'te bunun gibi bir makineyi geriye doğru çalıştırdınız (@sec:iro-backwards). İşte bunu görmenin başka bir yolu. Her adım, @fig:mbx-wrap içindeki gibi kutuyu bir katmana sarar. “$\times 3$” adımı ilk sarıldı, bu yüzden içeridedir. “$+ 4$” adımı en son sarıldı, bu yüzden dışarıdadır. Kutunun sargısını açmak için önce dıştaki katmanı çıkarın.

::: figure fig:mbx-wrap {fig=s8-mbx-wrap width=1}
Solda: kutu önce “$\times 3$” ile, sonra “$+ 4$” ile sarılmıştır ve bütün paket 19'dur. Sağda: sargıyı dıştan açın. “$+ 4$” adımını geri alın: $19 - 4 = 15$. “$\times 3$” adımını geri alın: $15 \div 3 = 5$.
:::

“$+ 4$” adımını geri alın: $19 - 4 = 15$, yani $3 \times \square = 15$. “$\times 3$” adımını geri alın: $15 \div 3 = 5$. Kutu 5'tir. Kontrol edin: $3 \times 5 + 4 = 15 + 4 = 19$. Her adım terazinin dengesini korur (@prop:mbx-level): önce iki taraftan da 4 çıkarın, sonra iki tarafı da 3'e bölün.

::: proposition prop:mbx-one-answer (Yalnızca bir sayı uyar)
$a \times \square + b = c$ denkleminde, $a$ sıfır değilse, kutuya yalnızca bir sayı uyar.
:::

::: proof (Neden işe yarar)
Kutuya daha büyük bir sayı koyun. O zaman $a \times \square$ daha büyük olur, $a \times \square + b$ de daha büyük olur. Yani kutudaki iki farklı sayı iki farklı sonuç verir ve bunlardan yalnızca biri $c$ olabilir. Uyan bir sayı bulduğunuzda, aranacak başka bir sayı yoktur.
:::

::: example ex:mbx-add-back (Çıkarma en sonda)
$\square \times 4 - 6 = 30$. Son adım “$- 6$” idi, bu yüzden önce onu geri alın: $30 + 6 = 36$. Sonra “$\times 4$” adımını geri alın: $36 \div 4 = 9$. Kontrol edin: $9 \times 4 - 6 = 36 - 6 = 30$.
:::

::: example ex:mbx-halve (Önce bölün)
$\square \div 2 + 7 = 15$. “$+ 7$” adımını geri alın: $15 - 7 = 8$. “$\div 2$” adımını geri alın: $8 \times 2 = 16$. Kontrol edin: $16 \div 2 + 7 = 8 + 7 = 15$.
:::

::: example ex:mbx-tiles (Bir harfle)
Bir karo örüntüsünün kuralı $4n + 2$'dir. Kaçıncı adımda 50 karo vardır? $4n + 2 = 50$ denklemini çözün. “$+ 2$” adımını geri alın: $50 - 2 = 48$. “$\times 4$” adımını geri alın: $48 \div 4 = 12$. 12. adımda 50 karo vardır. Kontrol edin: $4 \times 12 + 2 = 50$.
:::

::: pitfall pit:mbx-same-step (Aynı adımla geri almak)
$\square - 8 = 12$ için Eren yine 8 çıkarır ve 4 bulur. Kontrol edin: $4 - 8$, 12 değildir, yani 4 yanlıştır. “8 çıkarma” adımını ters adımla, yani “8 ekleme” ile geri alın: $12 + 8 = 20$. Kontrol edin: $20 - 8 = 12$.
:::

::: check chk:mbx-two-steps
1. Kutuyu bulun. (a) $5 \times \square + 3 = 38$ (b) $\square \times 6 - 4 = 32$ (c) $\square \div 3 + 2 = 9$
2. $5n + 1$ örüntüsünün kaçıncı adımında 76 karo vardır?
3. Eren, $3 \times \square + 4 = 19$ denkleminde kutuya hem 5'in hem 6'nın uyduğunu söylüyor. Haklı olabilir mi? Açıklayın.
:::
