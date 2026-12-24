---
title: Satır sayısı çarpı bir satırdaki kare sayısı
source: content/S3-multiplying-and-dividing/09-counting-squares/03-rows-times-squares.md
source_hash: "339a46bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük bir dikdörtgenin alanını bulmak için her kareyi tek tek saymanız gerekmez. Bir dikdörtgendeki kareler satırlar hâlindedir ve satırların uzunluğu aynıdır. Yani dikdörtgen, @sec:squared-paper kısmında gördüğünüz gibi bir dizilimdir. @fig:csq-rows içindeki dikdörtgende 5 kareden oluşan 3 satır var, bu yüzden alanı $3 \times 5 = 15$ karedir.

::: figure fig:csq-rows {fig=s3-csq-rows width=0.7}
5 kareden oluşan 3 satırı olan bir dikdörtgen: alanı 15 karedir.
:::

::: proposition prop:csq-rows (Dikdörtgenin alanı)
Karelerden oluşan bir dikdörtgenin alanı, satır sayısı ile her satırdaki kare sayısının çarpımıdır.
:::

::: proof (Neden işe yarar)
Dikdörtgen karelerden oluşan bir dizilimdir, yani eşit gruplardır: her satır için bir grup. Kare sayısı, satır sayısı ile her satırdaki kare sayısının çarpımıdır (@prop:arr-rectangle). Alan, bu kare sayısıdır.
:::

::: example ex:csq-turn (Dikdörtgeni çevirin)
@fig:csq-rows içindeki dikdörtgeni yan yatırın. Şimdi 3 kareden oluşan 5 satırı var. Alan $5 \times 3 = 15$ karedir, yani öncekiyle aynıdır. Yer değiştirme kuralı size $3 \times 5 = 5 \times 3$ olduğunu söyler.
:::

::: pitfall pit:csq-edge (Kenarı değil, bütün kareleri sayın)
Eren, dikdörtgenin kenarındaki kareleri sayıyor: üstte 5, altta 5 ve orta satırın her ucunda 1. 12 buluyor. Ama alan her kareyi sayar, ortadaki kareleri de. Dikdörtgenin 5 kareden oluşan 3 satırı var, yani 15 kare.
:::

::: check chk:csq-rows
1. 6 kareden oluşan 4 satırı olan bir dikdörtgenin alanını bulun.
2. Bir dikdörtgenin 3 kareden oluşan 7 satırı var. Alanını iki yolla bulun.
3. Bir dikdörtgenin alanı 20 karedir ve 4 satırı var. Her satırda kaç kare vardır?
:::
