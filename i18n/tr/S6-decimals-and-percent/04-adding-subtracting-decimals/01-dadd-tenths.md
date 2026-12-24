---
title: Onda birleri ve yüzde birleri toplamak
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/01-dadd-tenths.md
source_hash: "8b0d7bda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ondalık gösterim, bir bütünün parçalarını sayar. Noktadan sonraki rakam onda birleri, onun yanındaki rakam yüzde birleri sayar. Bu yüzden ondalık gösterimleri elmaları toplar gibi toplayabiliriz: 3 tane onda bir ile 4 tane onda bir 7 tane onda birdir, tıpkı 3 elma ile 4 elmanın 7 elma olması gibi.

## Sayı doğrusunda onda birler

Kim parka 0.6 km yürüyor. Sonra arkadaşının evine 0.7 km yürüyor. Toplam ne kadar yürür? @fig:dadd-tenths-line içindeki resme bakın. Doğru üzerindeki her küçük adım bir onda birdir. 0.6'lık bir sıçrama 6 adımdır, 0.7'lik bir sıçrama da 7 adım daha.

::: figure fig:dadd-tenths-line {fig=s6-dadd-tenths-line width=0.9}
0'dan 2'ye kadar onda birlerle bölünmüş bir sayı doğrusu. 0.6'lık sıçrama 0'dan 0.6'ya, 0.7'lik sıçrama 0.6'dan 1.3'e gider.
:::

Sıçramalar birlikte onda bir uzunluğunda 13 adımdır. On onda bir 1 bütün eder, bu yüzden 13 tane onda bir, 1 bütün ve 3 tane onda birdir. Kim $0.6 + 0.7 = 1.3$ km yürür.

## Yüzlük karede onda birler

Aynı toplamı yüzlük karelerde de görebiliriz. Bir kare bir bütündür. Bir karenin bir sütunu bir onda birdir. @fig:dadd-tenths-squares içinde ilk karede 6 sütun boyalıdır: bu 0.6'dır. Sonra 0.7 için 7 sütunu tararız.

::: figure fig:dadd-tenths-squares {fig=s6-dadd-tenths-squares width=0.85}
İki yüzlük kare. İlk karede 6 sütun boyalı ve 4 sütun taralıdır. İkinci karede 3 sütun taralıdır.
:::

İlk karede yalnızca 4 sütun kaldı, bu yüzden tarama ikinci karede devam eder. İlk kare artık doludur: 1 bütün. İkinci karede 3 sütun taralıdır: 3 tane onda bir. Yani yine $0.6 + 0.7 = 1.3$ bulunur.

::: example ex:dadd-hundredths (İki kısa uzunluk)
Eren'in kurşun kalemi 0.12 m uzunluğunda. Boya kalemi 0.07 m uzunluğunda. Kalemleri uç uca koyuyor. Kurşun kalem bir metrenin 12 tane yüzde biri, boya kalemi 7 tane yüzde biridir. Birlikte $12 + 7 = 19$ tane yüzde bir eder, yani $0.12 + 0.07 = 0.19$ m.
:::

## Bu neden işe yarar

Bir ondalık gösterim, paydası 10 ya da 100 olan bir kesirdir. Yani $0.6 = \frac{6}{10}$ ve $0.7 = \frac{7}{10}$. S5, Bölüm 5'te paydaları eşit kesirleri toplamıştınız: payları toplayın ve paydayı koruyun.

::: proposition prop:dadd-same-place (Aynı büyüklükteki parçaları toplamak)
Onda birler onda birlere, yüzde birler yüzde birlere eklenir. $a$ ve $b$ doğal sayıları için
$$\frac{a}{10} + \frac{b}{10} = \frac{a + b}{10}, \qquad \frac{a}{100} + \frac{b}{100} = \frac{a + b}{100}.$$
$a$, $b$'den küçük değilse aynısı çıkarma için de doğrudur; bu durumda $a + b$ yerine $a - b$ yazılır.
:::

::: proof (Neden işe yarar)
@fig:dadd-tenths-line içindeki sayı doğrusunda $\frac{a}{10}$, onda bir uzunluğunda $a$ adımdır ve $\frac{b}{10}$ aynı büyüklükte $b$ adım daha demektir. Birlikte $a + b$ adım eder, bu yüzden toplam $\frac{a + b}{10}$ olur. Yüzde birler için her onda biri 10 daha küçük adıma bölün ve aynı biçimde sayın. $a$ adımdan $b$ adım çıkarmak $a - b$ adım bırakır.
:::

Demek ki noktadan sonra yalnız bir rakamı olan iki ondalık gösterimi toplamak için kaçar onda bir olduklarını toplayabilir, sonra cevabı yine onda birlerle yazabiliriz. 13 tane onda bir 1.3'tür, 25 tane onda bir 2.5'tir.

::: pitfall pit:dadd-point-seven (On üç onda bir 0.13 değildir)
Bazı öğrenciler $0.6 + 0.7 = 0.13$ yazar. “6 artı 7 on üç” diye görürler ve 13'ü noktadan sonra yazarlar. Oysa 13 tane onda bir, 1 bütün olan 10 tane onda birden fazladır. Yani toplam 1'den büyüktür. 0.13 cevabı 13 tane yüzde birdir ve 0.6'dan küçüktür. Toplam, topladığınız sayılardan birinden küçük olamaz.
:::

::: check chk:dadd-tenths
1. $0.4 + 0.5$ ve $0.8 + 0.9$ işlemlerini yapın. İkinci toplam için bir sayı doğrusu çizin.
2. $0.25 + 0.13$ ve $0.9 - 0.4$ işlemlerini yapın.
3. Eren $0.5 + 0.5 = 0.10$ diyor. Haklı mı? Nedenini söyleyin.
:::
