---
title: Çözümler
source: content/S8-patterns-rules-and-data/04-input-rule-output/solutions.md
source_hash: "6ef2b5ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:iro-machines
1. 24, 42 ve 60.
2. $10 - 3 = 7$, sonra $7 \times 5 = 35$.
3. $10 \times 5 = 50$, sonra $50 - 3 = 47$. Sonuç aynı değil: adımların sırası önemlidir.
:::

::: answer chk:iro-tables
1. Çıktılar 7, 9, 11, 13 ve 25'tir.
2. “$\times 10$”.
3. Çıktılar 3, 6, 9, 12 ve 15'tir. Kural “$\times 3$”tür.
:::

::: answer chk:iro-find-rule
1. Çıktılar beşer beşer artıyor, bu yüzden 5 ile çarpın. O zaman $1 \times 5 = 5$ olur ve çıktı 6'dır, yani 1 ekleyin. Kural “$\times 5$, sonra $+ 1$”dir. 4 ile deneyin: $20 + 1 = 21$.
2. Çıktılar ikişer ikişer artıyor, bu yüzden 2 ile çarpın. O zaman $1 \times 2 = 2$ olur ve çıktı 1'dir, yani 1 çıkarın. Kural “$\times 2$, sonra $- 1$”dir.
3. Örneğin “$+ 8$” ve “$\times 5$”. “3 girince 11 çıkar” bilgisi “$+ 8$” kuralına uyar ama “$\times 5$” kuralına uymaz, çünkü $3 \times 5 = 15$.
:::

::: answer chk:iro-backwards
1. $48 - 3 = 45$ ve $45 \div 5 = 9$. Girdi 9'du.
2. Son adım “$\times 2$” idi, bu yüzden önce bölün: $30 \div 2 = 15$. Sonra $15 - 6 = 9$. Girdi 9'du. Kontrol: $9 + 6 = 15$ ve $15 \times 2 = 30$.
3. Hayır. 1 çıkarın: 19. Ama 19, 3'ün katı değildir, bu yüzden hiçbir doğal sayı 20 vermez.
:::

::: answer chk:iro-world
1. 4, 7 ve 16 çıktıları, girdi her 1 arttığında 3 artıyor. Bu yüzden 3 ile çarpın, sonra 1 ekleyin. Kural “$\times 3$, sonra $+ 1$”dir. 10 girdisinin çıktısı 31'dir.
2. “$\times 5$, sonra $+ 10$”. Altı gidiş $30 + 10 = 40$ lira tutar.
3. $27 - 3 = 24$ ve $24 \div 2 = 12$. 12 km'ydi.
:::

::: solution exr:iro-one-step
21, 35, 56 ve 0.
:::

::: solution exr:iro-two-steps
10, 19 ve 34.
:::

::: solution exr:iro-picture
4 için: $4 + 5 = 9$ ve $9 \times 2 = 18$. 10 için: $15 \times 2 = 30$.
:::

::: solution exr:iro-fill-table
| girdi | 1 | 2 | 3 | 4 | 5 | 20 |
|---|---|---|---|---|---|---|
| çıktı | 3 | 7 | 11 | 15 | 19 | 79 |
:::

::: solution exr:iro-cinema
Çıktılar 6, 12, 18, 24 ve 30'dur. Kural “$\times 6$”dır.
:::

::: solution exr:iro-find-add
“$+ 6$”. Deneme: $1 + 6 = 7$, $2 + 6 = 8$, $3 + 6 = 9$ ve $4 + 6 = 10$.
:::

::: solution exr:iro-find-two-step
(a) “$\times 2$, sonra $+ 3$”. (b) “$\times 5$, sonra $- 1$”. (c) “$\times 10$”.
:::

::: solution exr:iro-missing
3, 7, 11 çıktıları dörder dörder artıyor, bu yüzden 4 ile çarpın. O zaman $1 \times 4 = 4$ olur ve çıktı 3'tür, yani 1 çıkarın. Kural “$\times 4$, sonra $- 1$”dir. Boş kutular 15 (4 için) ve 39'dur (10 için).
:::

::: solution exr:iro-back
3 çıkarın, sonra 4'e bölün. 23 için: 5. 43 için: 10. 403 için: 100.
:::

::: solution exr:iro-back-add-first
Son adım “$\times 5$” idi, bu yüzden önce bölün: $40 \div 5 = 8$. Sonra $8 - 2 = 6$. Kontrol: $6 + 2 = 8$ ve $8 \times 5 = 40$.
:::

::: solution exr:iro-taxi-two
(a) 8, 11, 14, 17 ve 20. (b) $30 + 5 = 35$. (c) $35 - 5 = 30$ ve $30 \div 3 = 10$. Kim 10 km gitmiş.
:::

::: solution exr:iro-chain
(a) $4 \to 8 \to 11 \to 110$. (b) Önce son makineyi geri alın: $230 \div 10 = 23$, sonra $23 - 3 = 20$, sonra $20 \div 2 = 10$. Girdi 10'du.
:::

::: solution exr:iro-gaps
Girdiler ikişer ikişer, çıktılar dörder dörder artıyor. Yani girdi 1 arttığında çıktı 2 artar: 2 ile çarpın. O zaman $2 \times 2 = 4$ olur ve çıktı 5'tir, yani 1 ekleyin. Kural “$\times 2$, sonra $+ 1$”dir. 50 girdisinin çıktısı 101'dir.
:::

::: solution exr:iro-whole
1 çıkarın ve sonucun 4'ün çarpım tablosunda olup olmadığına bakın. 21 çıkabilir ($20 = 5 \times 4$, girdi 5). 41 çıkabilir (girdi 10). 30 ve 50 çıkamaz, çünkü 29 ve 49, 4'ün katı değildir.
:::

::: solution exr:iro-same-outputs
İki makine de 8, 10, 12 ve 26 verir. B makinesi önce 3 ekler, sonra iki katını alır, bu yüzden 3'ün de iki katı alınır ve sonunda 6 eklenmiş olur. Yani B, “$\times 2$, sonra $+ 6$” ile aynı işi yapar. Adımları farklı olan iki makinenin tablosu aynı olabilir.
:::

::: solution exr:iro-squares
Hayır. Çıktılar önce 3, sonra 5, sonra 7 artıyor. “$\times d$, sonra $+ c$” kuralında ise her seferinde aynı $d$ kadar artarlardı (@prop:iro-goes-up). Kural “sayıyı kendisiyle çarpın”dır ve Bölüm 2'deki kare sayıları verir. 10 girdisinin çıktısı 100'dür.
:::
