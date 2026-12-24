---
title: Bir ondalık gösterimi paylaştırmak
source: content/S6-decimals-and-percent/06-dividing-decimals/01-ddiv-sharing.md
source_hash: "fab019b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç çocuk 0.6 kg kirazı eşit olarak paylaşıyor. Her çocuğa ne kadar düşer? Bu bir paylaştırma sorusudur: $0.6 \div 3$.

## Onda birleri paylaştırın

0.6'yı 6 tane onda bir diye okuyun. Altı onda bir 3 kişiye paylaştırılınca her birine 2 tane onda bir düşer, tıpkı 6 elma 3 kişiye paylaştırılınca her birine 2 elma düşmesi gibi. @fig:ddiv-share-tenths içindeki resme bakın.

::: figure fig:ddiv-share-tenths {fig=s6-ddiv-share-tenths width=0.8}
10 tane onda bire bölünmüş, bir bütünü gösteren bir şerit. Altı onda bir boyalıdır. Bunlar 2 tane onda birlik 3 eşit grup oluşturur.
:::

Demek ki $0.6 \div 3 = 0.2$ ve her çocuğa 0.2 kg düşer. Bir çarpmayla kontrol edin: $3 \times 0.2 = 0.6$.

Aynı şekilde, $0.08 \div 4$ işlemi 8 tane yüzde birin 4'e paylaştırılmasıdır, bu da 2 tane yüzde bir eder. Demek ki $0.08 \div 4 = 0.02$.

::: proposition prop:ddiv-share-tenths (Onda birleri paylaştırmak)
Bir $a$ doğal sayısı $n$ doğal sayısına kalansız bölünüyorsa, $a$ onda birin $n$'ye bölümü $a \div n$ onda bir eder:
$$\frac{a}{10} \div n = \frac{a \div n}{10}.$$
Aynısı yüzde birler ve binde birler için de doğrudur.
:::

::: proof (Neden işe yarar)
Onda birler, @fig:ddiv-share-tenths içinde olduğu gibi, bir bütünün eşit parçalarıdır. $a$ onda biri $n$ eşit gruba paylaştırmak için $a$ nesneyi $n$ gruba paylaştırırız. Her gruba nesnelerin $a \div n$ tanesi düşer ve bu nesneler onda birlerdir. Bir çarpmayla kontrol edin: $a \div n$ onda birlik $n$ grup, $a$ onda bir eder.
:::

## Birlikler eşit paylaşılmayınca

Eren 5.2 m ipi 4 eşit parçaya bölüyor. Her parça kaç metre olur? Burada 5 birlik 4'e eşit olarak paylaşılmıyor. @fig:ddiv-exchange içindeki resme bakın.

::: figure fig:ddiv-exchange {fig=s6-ddiv-exchange width=1}
$5.2 \div 4$ için onluk taban blokları. Büyük bir kare birliktir, ince bir çubuk onda birdir. Üstte: 5.2, 5 birlik ve 2 tane onda birdir. Ortada: birliklerden biri 10 tane onda bire bölünür, böylece 4 birlik ve 12 tane onda birimiz olur. Altta: her biri 1 birlik ve 3 tane onda birden oluşan 4 eşit pay.
:::

1. Önce birlikleri paylaştırın. Her paya 1 birlik düşer ve 1 birlik artar.
2. Artan birliği 10 tane onda bire bölün. 2 tane onda birle birlikte şimdi 12 tane onda bir olur.
3. 12 tane onda biri paylaştırın. Her paya 3 tane onda bir düşer.

Demek ki $5.2 \div 4 = 1.3$ ve ipin her parçası 1.3 m uzunluğundadır. Bu, S2'den bildiğiniz onluk bozmadır: 1 onluk 10 birliktir. Şimdi 1 birlik 10 tane onda bir, 1 tane onda bir de 10 tane yüzde birdir.

## Noktalı yazılı bölme

Yazılı bölme bu adımları kısa biçimde yapar. @fig:ddiv-long-735 içindeki resme bakın. Resim $7.35 \div 3$ işlemini gösteriyor.

::: figure fig:ddiv-long-735 {fig=s6-ddiv-long-735 width=0.4}
$7.35 \div 3 = 2.45$ yazılı bölmesi. Bölümdeki nokta, 7.35 sayısının noktasının üstündedir.
:::

- 7 birliğin 3'e bölümü 2 birliktir, kalan 1 birliktir.
- 1 birlik ve 3 tane onda bir, 13 tane onda bir eder. 13 tane onda birin 3'e bölümü 4 tane onda birdir, kalan 1 tane onda birdir.
- 1 tane onda bir ve 5 tane yüzde bir, 15 tane yüzde bir eder. 15 tane yüzde birin 3'e bölümü 5 tane yüzde birdir.

Bölüm 2 birlik, 4 tane onda bir ve 5 tane yüzde birdir: $7.35 \div 3 = 2.45$. Bölümün her rakamı aynı basamağın rakamının üstünde durur, bu yüzden bölümün noktası 7.35 sayısının noktasının üstünde durur.

::: example ex:ddiv-long-zero (Bölümde bir sıfır)
$8.12 \div 4$ işlemini yapın. 8 birliğin 4'e bölümü 2 birliktir. 1 tane onda birin 4'e bölümü 0 tane onda birdir, kalan 1 tane onda birdir. 0'ı bölüme yazın. 1 tane onda bir ve 2 tane yüzde bir, 12 tane yüzde bir eder ve $12 \div 4 = 3$. Demek ki $8.12 \div 4 = 2.03$. Kontrol edin: $4 \times 2.03 = 8.12$.
:::

::: pitfall pit:ddiv-lost-zero (Sıfırı kaybetmeyin)
@ex:ddiv-long-zero örneğinde bazı öğrenciler $8.12 \div 4 = 2.3$ yazar. 0 tane onda biri unuturlar. Oysa $4 \times 2.3 = 9.2$ eder, 8.12 değil. 0 rakamı bir basamağı tutar, S4'teki $816 \div 8 = 102$ işleminde olduğu gibi. Hızlı bir tahmin de hatayı bulur: 8.12 yaklaşık 8'dir ve $8 \div 4 = 2$, bu yüzden cevap 2'den biraz büyüktür.
:::

::: check chk:ddiv-sharing
1. $0.9 \div 3$ ve $0.12 \div 4$ işlemlerini bulun.
2. $6.4 \div 4$ işlemini yapın. Neyi bozduğunuzu söyleyin.
3. $9.45 \div 5$ işlemini yazılı bölmeyle bulun. Bir çarpmayla kontrol edin.
:::
