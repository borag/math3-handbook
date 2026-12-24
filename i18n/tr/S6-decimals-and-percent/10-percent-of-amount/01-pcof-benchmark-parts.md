---
title: Yarım, dörtte bir, beşte bir, onda bir
source: content/S6-decimals-and-percent/10-percent-of-amount/01-pcof-benchmark-parts.md
source_hash: "3312c5de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı yüzdeler kolay kesirlerdir. Yüzde, temel yüzdelerden biriyse miktarın o kesrini bulun.

## Kesir olan yüzdeler

Bölüm 9'da temel yüzdeleri öğrendiniz: $\%50 = \frac{1}{2}$, $\%25 = \frac{1}{4}$, $\%75 = \frac{3}{4}$, $\%20 = \frac{1}{5}$ ve $\%10 = \frac{1}{10}$. Yani bir miktarın %50'si onun yarısıdır, %25'i dörtte biridir. Bir sayının bir kesrini S5, Bölüm 8'deki gibi bulursunuz: paydaya bölün ve payla çarpın.

::: proposition prop:pcof-fraction-of (Bir miktarın temel yüzdeleri)
Her $A$ miktarı için $A$'nın $\%50$'si $A \div 2$, $\%25$'i $A \div 4$, $\%75$'i $3 \times (A \div 4)$, $\%20$'si $A \div 5$ ve $\%10$'u $A \div 10$'dur.
:::

::: proof (Neden işe yarar)
Her yüzde paydası 100 olan bir kesirdir ve bu kesrin daha sade bir adı vardır: $\frac{50}{100} = \frac{1}{2}$, $\frac{25}{100} = \frac{1}{4}$, $\frac{75}{100} = \frac{3}{4}$, $\frac{20}{100} = \frac{1}{5}$ ve $\frac{10}{100} = \frac{1}{10}$. Bir miktarın yüzdesi, miktarın o kesir kadarıdır. $A$'nın $\frac{1}{4}$'ini bulmak için $A$'yı 4 eşit parçaya bölüp bir parça alırız, yani $A \div 4$ olur. $A$'nın $\frac{3}{4}$'ünü bulmak için 4 parçanın 3'ünü alırız, yani $3 \times (A \div 4)$ olur. Öbür kesirler de aynı biçimde çalışır.
:::

## Bir deponun dörtte birleri

Bir su deposu 80 L alıyor. @fig:pcof-quarters depoyu 4 eşit parçaya bölünmüş bir şerit olarak gösteriyor. Her parça $80 \div 4 = 20$ L'dir.

::: figure fig:pcof-quarters {fig=s6-pcof-quarters width=1}
80 L'lik bir depo için üç şerit; her biri 20 L'lik 4 eşit parçaya bölünmüş. (a) 2 parça boyalı: %50'si 40 L. (b) 1 parça boyalı: %25'i 20 L. (c) 3 parça boyalı: %75'i 60 L.
:::

Yani 80 L'nin %50'si 2 parçadır, 40 L. %25'i 1 parçadır, 20 L. %75'i ise 3 parçadır, 60 L. %50'nin bütünün yarısı olduğunu ve %25'in %50'nin yarısı olduğunu kontrol edebilirsiniz.

::: example ex:pcof-half-quarter (Bir torba portakal)
Bir torbada 36 portakal var. Portakalların %50'sini, %25'ini ve %75'ini bulun.

*Cevap.* %50 yarıdır: $36 \div 2 = 18$ portakal. %25 dörtte birdir: $36 \div 4 = 9$ portakal. %75 dörtte üçtür: $3 \times 9 = 27$ portakal. Kontrol: $27 + 9 = 36$, yani %75 ile %25 bütün torbayı, yani %100'ü oluşturur.
:::

## Beşte birler ve onda birler

%20 beşte bir, %10 onda birdir. @fig:pcof-fifths-tenths 60 kg patatesi iki şerit olarak gösteriyor.

::: figure fig:pcof-fifths-tenths {fig=s6-pcof-fifths-tenths width=0.95}
60 kg patates için iki şerit. Üstteki şerit her biri 12 kg olan 5 eşit parçaya bölünmüş ve 1 parça boyalı: %20'si 12 kg. Alttaki şerit her biri 6 kg olan 10 eşit parçaya bölünmüş ve 1 parça boyalı: %10'u 6 kg.
:::

60 kg'ın %20'si $60 \div 5 = 12$ kg'dır. 60 kg'ın %10'u $60 \div 10 = 6$ kg'dır. Şeridin beşte biri onda birinin iki katı uzunluktadır, yani %20, %10'un iki katıdır: $2 \times 6 = 12$ kg.

::: pitfall pit:pcof-divide-by-twenty (%20 için 20'ye bölmeyin)
Eren, 60'ın %20'sini $60 \div 20 = 3$ diye buluyor. Bu doğru değil. %20, $\frac{20}{100}$ yani $\frac{1}{5}$'dir, bu yüzden 5'e bölersiniz: $60 \div 5 = 12$. 3 sayısı 60'ın $\frac{1}{20}$'idir, yani 60'ın %5'idir. Yalnızca %10 için yüzdeyle aynı sayıya bölersiniz, çünkü %10, $\frac{1}{10}$'dir.
:::

Bir miktarın %10'unu bulmak için onu 10'a bölün. Sonu 0 ile biten bir doğal sayıda bu, son 0'ı atmak demektir: 450'nin %10'u 45'tir.

::: example ex:pcof-tenths (Bir okulun onda birleri)
Bir okulda 250 çocuk var. Bunların %10'u davul çalıyor, %20'si koroda şarkı söylüyor. Kaç çocuk davul çalıyor? Kaç çocuk koroda şarkı söylüyor?

*Cevap.* 250'nin %10'u $250 \div 10 = 25$ çocuktur. %20 onun iki katıdır, $2 \times 25 = 50$ çocuk. Beşte birle kontrol edin: $250 \div 5 = 50$.
:::

::: check chk:pcof-benchmark-parts
1. 120'nin %50'sini, %25'ini ve %75'ini bulun.
2. 90'ın %10'unu ve %20'sini bulun.
3. Kim, 40'ın %20'sinin 2 olduğunu söylüyor. Ne yanlış yaptı? Doğru cevap nedir?
:::
