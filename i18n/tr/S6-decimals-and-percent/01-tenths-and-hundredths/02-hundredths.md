---
title: Yüzde birler
source: content/S6-decimals-and-percent/01-tenths-and-hundredths/02-hundredths.md
source_hash: "3ad7665e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın atlayışı iki onda bir işaretinin arasında bitti. Onu adlandırmak için daha küçük parçalara ihtiyacımız var. Her onda biri yine 10 eşit parçaya böleriz.

## Yüzlük kare

Bir kare alın ve ona bir bütün deyin. Onu 10 eşit sütuna bölün. Her sütun karenin onda biridir. Şimdi her sütunu 10 eşit hücreye bölün. Karede $10 \times 10 = 100$ eşit hücre vardır. Bu bir yüzlük karedir. @fig:tenth-squares içindeki resme bakın.

::: figure fig:tenth-squares {fig=s6-tenth-squares width=1}
Üç yüzlük kare. Her kare, 100 eşit hücreye bölünmüş bir bütündür. (a) 1 hücre boyalı: yüzde bir, 0.01. (b) 10 hücrelik 1 sütun boyalı: onda bir, 0.1. (c) 3 sütun ve 5 hücre daha boyalı: 0.35.
:::

Bir bütünün 100 eşit parçasından birine **yüzde bir** denir. Yüzde biri $\frac{1}{100}$ ya da 0.01 olarak yazarız. Yüzde birler, ondalık noktadan sonraki ikinci basamakta yer alır. Yani 0.01 sayısında 0 bütün, 0 tane onda bir ve 1 tane yüzde bir vardır.

\(b) karesinde bir sütun boyalıdır. Sütunda 10 hücre vardır, bu yüzden bir onda bir, 10 tane yüzde birdir: $0.1 = \frac{10}{100}$.

\(c) karesinde 3 sütun ve 5 hücre daha boyalıdır. Bu sayıyı 0.35 diye yazarız. 3 onda birler basamağındaki rakam, 5 ise yüzde birler basamağındaki rakamdır. 0.35 sayısını “sıfır tam yüzde otuz beş” ya da “sıfır nokta üç beş” diye okuruz.

## Aynı hücreleri saymanın iki yolu

\(c) karesinde kaç yüzde bir boyalıdır? @fig:tenth-count içindeki resme bakın. Hücreleri sayarız.

::: figure fig:tenth-count {fig=s6-tenth-count width=0.9}
3 tam sütunu ve 5 hücre daha boyalı olan bir yüzlük kare. Tam sütunlar 10, 20, 30 diye sayılır. Fazladan hücreler 31'den 35'e kadar sayılır.
:::

Her tam sütunda 10 hücre vardır, bu yüzden 3 sütunda 30 hücre vardır. 5 hücre daha eklenince 35 hücre olur. Yani 0.35, 3 tane onda bir ve 5 tane yüzde birdir, aynı zamanda 35 tane yüzde birdir:
$$0.35 = \tfrac{3}{10} + \tfrac{5}{100} = \tfrac{30}{100} + \tfrac{5}{100} = \tfrac{35}{100}.$$
Bu yüzden 0.35 sayısını “sıfır tam yüzde otuz beş” diye okuruz. Bu okunuş, size hücre sayısını söyler.

::: proposition prop:tenth-ten-hundredths (Onda birler ve yüzde birler)
Bir onda bir, 10 tane yüzde birdir: $\frac{1}{10} = \frac{10}{100}$. Yani $a$ onda bir ve $b$ yüzde biri olan bir sayı, $10 \times a + b$ yüzde birdir. Örneğin $0.35 = \frac{35}{100}$ ve $0.08 = \frac{8}{100}$.
:::

::: proof (Neden işe yarar)
Yüzlük karede bir onda bir bir sütundur ve her sütunda 10 hücre vardır. Her hücre bir yüzde birdir, bu yüzden bir onda bir, 10 tane yüzde birdir. Bunu S5, Bölüm 3'ten de biliyorsunuz: $\frac{1}{10}$ kesrinin payını ve paydasını 10 ile çarparsanız $\frac{10}{100}$ elde edersiniz. Şimdi $a$ onda bir, $a$ sütundur, bu da $10 \times a$ hücre eder. $b$ yüzde bir ise $b$ hücre daha demektir. Toplam $10 \times a + b$ hücre vardır. @fig:tenth-count içinde bunu $a = 3$ ve $b = 5$ için görürsünüz.
:::

Demek ki 0.10, 10 tane yüzde birdir ve bu 1 tane onda bir ile aynıdır: $0.10 = 0.1$. Ondalık kısmın sonundaki bir 0 sayıyı değiştirmez.

::: example ex:tenth-read-cells (Boyalı kısmı yazın)
Bir yüzlük karede 6 tam sütun ve 4 hücre daha boyalıdır. Boyalı kısmı bir ondalık gösterim ve bir kesir olarak yazın.

*Cevap.* 6 tane onda bir ve 4 tane yüzde bir, 0.64 eder. $6 \times 10 + 4 = 64$ hücre vardır, bu yüzden kesir $\frac{64}{100}$'tür.
:::

## Onda birler ve yüzde birler aynı değildir

@fig:tenth-seven içindeki resme bakın. İki kare 0.7 ve 0.07 sayılarını gösteriyor. İki sayıda da 7 var ama bu sayılar birbirinden çok farklıdır.

::: figure fig:tenth-seven {fig=s6-tenth-seven width=0.8}
İki yüzlük kare. (a) 0.7: 7 tam sütun, yani 70 hücre. (b) 0.07: yalnızca 7 hücre.
:::

::: pitfall pit:tenth-seven (0.07, onda yedi değildir)
Eren, 0.07 sayısını “sıfır tam onda yedi” diye okuyor. Ama 7, noktadan sonraki ikinci basamaktadır, bu yüzden yüzde birleri gösterir. 0.07 sayısı 7 tane yüzde birdir: 7 hücre. Onda yedi ise 0.7'dir: 7 sütun, yani 70 hücre. 0.07 içinde noktadan sonraki 0, “onda bir yok” der ve 7'yi yüzde birler basamağında tutar.
:::

::: example ex:tenth-more-than-one (1'den büyük bir ondalık gösterim)
Eren bir tam yüzlük kareyi ve ikinci bir karenin 25 hücresini boyuyor. Ondalık gösterimi yazın.

*Cevap.* 1 bütünü ve 25 tane yüzde biri var, bu yüzden ondalık gösterim 1.25'tir. Tam sayılı kesir olarak bu $1\frac{25}{100}$ olur. Bu aynı zamanda Canan'ın atlayışının uzunluğudur, bunu sonraki kısımda göreceksiniz.
:::

::: check chk:tenth-hundredths
1. $\frac{9}{100}$, $\frac{47}{100}$ ve $\frac{60}{100}$ kesirlerini ondalık gösterim olarak yazın.
2. 0.4 için bir yüzlük karenin kaç hücresini boyarsınız? 0.04 için?
3. 0.83 sayısını önce onda birler ve yüzde birler olarak, sonra yalnızca yüzde birler olarak yazın.
:::
