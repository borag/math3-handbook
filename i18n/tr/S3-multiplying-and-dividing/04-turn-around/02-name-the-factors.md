---
title: Çarpanlar
source: content/S3-multiplying-and-dividing/04-turn-around/02-name-the-factors.md
source_hash: "b3f5a4c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3 \times 7 = 21$ işleminde 3 ve 7 sayıları **çarpan**lardır, 21 ise çarpımdır. @fig:trn-factors çarpanları bir dizilimin kenarları boyunca gösteriyor: bir çarpan yan kenar boyunca, öbürü üst kenar boyunca. Çarpım, dizilimdeki nesnelerin sayısıdır.

::: figure fig:trn-factors {fig=s3-trn-factors width=0.9}
Bir dizilimin kenarlarındaki 3 ve 7 çarpanları ve altındaki 21 çarpımı.
:::

::: proposition prop:trn-factors (Çarpanların yerini değiştirin)
Bir çarpmanın iki çarpanının yerini değiştirebilirsiniz, çarpım aynı kalır.
:::

::: proof (Neden işe yarar)
Çarpanlar dizilimin kenarlarıdır. Yerlerini değiştirmek, dizilimi çeyrek tur döndürmekle aynıdır. @prop:trn-any-order gereğince nesnelerin sayısı aynı kalır.
:::

Bir sayı birden fazla biçimde çarpım olabilir. 12 sayısı $3 \times 4$, aynı zamanda $2 \times 6$ ve $1 \times 12$'dir. Bölüm 2'de bu dizilimleri 12 sayma pulu ile yapmıştınız (@sec:make-an-array).

::: example ex:trn-factors-of-ten (10'un çarpanları)
Hangi çarpanlar 10 çarpımını verir? 1'den başlayarak sayıları deneyin: $1 \times 10 = 10$, $2 \times 5 = 10$. Yerlerini değiştirin: $5 \times 2$ ve $10 \times 1$. 10'un çarpanları 1, 2, 5 ve 10'dur.
:::

::: pitfall pit:trn-same-story (Aynı çarpım, farklı hikâye)
Canan şöyle diyor: “Yedişer şekerli 3 torba ile üçer şekerli 7 torba aynı şeydir.” İkisinde de şeker sayısı aynı, 21. Ama ikisi aynı değildir: birinde 3 torba, ötekinde 7 torba var. Çarpım aynıdır, resim aynı değildir.
:::

::: check chk:trn-factors
1. $5 \times 8 = 40$ işlemindeki çarpanları ve çarpımı söyleyin.
2. Çarpımı 6 olan iki çarpan bulun.
3. 4, 12'nin bir çarpanı mıdır? Bunu göstermek için bir dizilim kullanın.
:::
