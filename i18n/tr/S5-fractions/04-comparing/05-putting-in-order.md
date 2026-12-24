---
title: Kesirleri sıralamak
source: content/S5-fractions/04-comparing/05-putting-in-order.md
source_hash: "a8ad6585"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in dört kurdelesi var. Uzunlukları $\frac{3}{4}$ m, $\frac{3}{8}$ m, $\frac{1}{2}$ m ve $\frac{5}{8}$ m. Kurdeleleri en kısadan en uzuna doğru sırayla asmak istiyor. Sırayı nasıl bulabilir?

Paydalar 4, 8, 2 ve 8. 8 sayısı 2'nin, 4'ün ve 8'in katıdır. Bu yüzden 8, dört kesir için de ortak paydadır.

- $\frac{3}{4} = \frac{6}{8}$, çünkü her dörtte bir, 2 tane sekizde birdir.
- $\frac{1}{2} = \frac{4}{8}$, çünkü her yarım, 4 tane sekizde birdir.
- $\frac{3}{8}$ ve $\frac{5}{8}$ zaten sekizde birlerle yazılmıştır.

Şimdi 6, 3, 4 ve 5 paylarını karşılaştırın. Sıra $\frac{3}{8} < \frac{1}{2} < \frac{5}{8} < \frac{3}{4}$ olur. @fig:cmp-order-line dört kesri sayı doğrusunda, sekizde birlerle gösteriyor.

::: figure fig:cmp-order-line {fig=s5-cmp-order-line width=0.95}
0'dan 1'e kadar sekizde birlerle bölünmüş sayı doğrusu. Noktalar $\frac{3}{8}$, $\frac{1}{2}$, $\frac{5}{8}$ ve $\frac{3}{4}$ üzerinde.
:::

Noktalar soldan sağa doğru sıralıdır. Sayı doğrusunda noktaların sırası, sayıların sırasıdır.

## Çok sayıda kesir için adımlar

Birkaç kesri sıralamak için:

1. Hızlı grupları arayın. Hangi kesirler yarıdan küçük? Hangileri 1'den büyük?
2. Her grupta aynı paydayı ya da aynı payı arayın.
3. Hâlâ gerekiyorsa grup için bir ortak payda bulun ve payları karşılaştırın.
4. Sırayı bir sayı doğrusunda kontrol edin.

::: example ex:cmp-order-five (Beş kesir)
$\frac{2}{3}$, $\frac{1}{4}$, $\frac{5}{4}$, $\frac{1}{6}$ ve $\frac{5}{6}$ kesirlerini en küçükten başlayarak sıralayın. Önce gruplar. $\frac{5}{4}$, 1'den büyüktür, bu yüzden sonuncudur. $\frac{1}{4}$ ve $\frac{1}{6}$ yarıdan küçüktür. $\frac{2}{3}$ ve $\frac{5}{6}$ yarıdan büyük, 1'den küçüktür. Küçük grupta paylar aynıdır, bu yüzden $\frac{1}{6} < \frac{1}{4}$. Ortadaki grupta altıda birleri kullanın: $\frac{2}{3} = \frac{4}{6}$ ve $\frac{4}{6} < \frac{5}{6}$. Sıra $\frac{1}{6} < \frac{1}{4} < \frac{2}{3} < \frac{5}{6} < \frac{5}{4}$ olur.
:::

::: example ex:cmp-race (Bir yarış)
Üç çocuk 1 km'lik bir yarışta koşuyor. Beş dakika sonra Canan yarışın $\frac{4}{5}$ kadarını, Eren $\frac{7}{10}$ kadarını, Kim de $\frac{3}{4}$ kadarını koşmuş. Hangi çocuk önde? 5'in, 10'un ve 4'ün katı olan 20'yi kullanın. Canan: $\frac{4}{5} = \frac{16}{20}$. Eren: $\frac{7}{10} = \frac{14}{20}$. Kim: $\frac{3}{4} = \frac{15}{20}$. Demek ki önde Canan var, sonra Kim, sonra Eren.
:::

## Oyun: Kesir savaşı

İki oyunculu bir oyun. 30 kart hazırlayın. Her karta payı ve paydası 1'den 10'a kadar olan bir kesir yazın, örneğin $\frac{2}{3}$, $\frac{3}{5}$ ya da $\frac{7}{8}$. @fig:cmp-war-cards oyunun iki turunu gösteriyor.

::: figure fig:cmp-war-cards {fig=s5-cmp-war-cards width=0.85}
Kesir savaşının iki turu. 1. turda kartlar $\frac{2}{3}$ ve $\frac{3}{5}$. 2. turda $\frac{3}{8}$ ve $\frac{3}{4}$.
:::

1. Kartları karıştırın ve eşit olarak paylaşın. Her oyuncu kendi kartlarını yüzü aşağı bakan bir deste olarak tutar.
2. İki oyuncu da destesinin en üstteki kartını aynı anda çevirir.
3. Büyük kesri çeviren oyuncu iki kartı da alır. Oyuncu, bu bölümdeki yollardan biriyle kesrin neden büyük olduğunu söylemelidir. Gerekçe yanlışsa kartları diğer oyuncu alır.
4. İki kesir eşitse her oyuncu bir kart daha çevirir ve büyük kesri çeviren oyuncu bütün kartları alır.
5. Desteler bitince daha çok kartı olan oyuncu kazanır.

1\. turda $\frac{2}{3}$ kazanır: $\frac{2}{3} = \frac{10}{15}$ ve $\frac{3}{5} = \frac{9}{15}$. 2. turda $\frac{3}{4}$ kazanır, çünkü paylar aynıdır ve dörtte birler sekizde birlerden büyüktür.

::: check chk:cmp-putting-in-order
1. $\frac{1}{2}$, $\frac{1}{3}$ ve $\frac{1}{8}$ kesirlerini en küçükten başlayarak sıralayın.
2. $\frac{3}{5}$, $\frac{1}{2}$ ve $\frac{7}{10}$ kesirlerini en küçükten başlayarak sıralayın.
3. Kesir savaşında Eren $\frac{4}{6}$, Kim $\frac{2}{3}$ çeviriyor. Ne olur?
:::
