---
title: Bir tane artıyor
source: content/S3-multiplying-and-dividing/07-remainders/01-one-left-over.md
source_hash: "53de3d8c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim 13 çileğini 3 tabağa birer birer paylaştırıyor. @fig:rem-left sonucu gösteriyor. Her tabakta 4 çilek var ve 1 çilek kutuda kalıyor. Her tabağa bir tane daha veremez, çünkü bir tur için 3 çilek gerekiyor ve elinde yalnızca 1 çilek var.

::: figure fig:rem-left {fig=s3-rem-left width=0.8}
3 tabakta 13 çilek: her tabakta 4 çilek var, kutuda 1 çilek kalıyor.
:::

Kutuda kalan çilek kalandır. Paylar eşittir, çünkü her tabakta aynı sayıda çilek var.

::: proposition prop:rem-left (Tur yapılamayınca durun)
Her seferinde tam bir tur yaparak birer birer paylaştırın. Geriye kalan nesnelerin sayısı pay sayısından az olunca durun. O zaman her payda aynı sayıda nesne olur ve geriye kalan nesneler kalandır.
:::

::: proof (Neden işe yarar)
Her tam tur, her paya bir tane daha verir, bu yüzden paylar eşit kalır. Bir tur için her paya bir tane gerekir. Geriye kalan nesnelerin sayısı pay sayısından az olunca tam bir tur yapamazsınız, bu yüzden paylaşım orada biter.
:::

::: example ex:rem-marbles (Bilyeler)
Eren 11 bilyeyi 2 arkadaşı arasında paylaştırıyor. 5 turdan sonra her arkadaşın 5 bilyesi oluyor ve 1 bilye kalıyor. Bu bilye kalandır.
:::

::: pitfall pit:rem-one-more (Sonuncuyu tek bir paya vermeyin)
Canan son çileği kendi tabağına koyuyor. O zaman onun tabağında 5, diğerlerinde 4 çilek olur. Bu eşit paylaştırma değildir. Kalan, payların dışında kalır.
:::

::: check chk:rem-left
1. 7 sayma pulunu 2 tabağa paylaştırın. Her tabakta kaç tane olur ve kaç tane artar?
2. 10 sayma pulunu 3 tabağa paylaştırın. Her tabakta kaç tane olur ve kaç tane artar?
3. 12 sayma pulunu 4 tabağa paylaştırın. Artan bir şey var mı?
:::
