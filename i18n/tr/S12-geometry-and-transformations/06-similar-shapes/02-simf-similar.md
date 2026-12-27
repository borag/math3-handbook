---
title: Benzer şekiller
source: content/S12-geometry-and-transformations/06-similar-shapes/02-simf-similar.md
source_hash: "891ed922"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fotoğrafın ve büyütülmüş hâlinin biçimi aynıdır. Bir haritanın ve kasabanın biçimi aynıdır. Bölüm 5'te, hareketler bir şekli ötekinin üzerine taşıdığında iki şekil eşti. Şimdi buna bir büyütmeyi de ekliyoruz.

## Aynı biçim

::: definition def:simf-similar (Benzer şekiller)
Bir büyütme ve ardından gelen bir öteleme, yansıma ve dönme zinciri bir şekli ötekinin üzerine taşıyorsa iki şekil benzerdir. Bunlara **benzer şekiller** deriz. Büyütmenin ölçek çarpanı, ikinci şeklin uzunluklarının birinci şeklin uzunluklarına oranıdır. Buna benzerlik oranı da denir.
:::

$ABC$ üçgeni $DEF$ üçgenine benzerse ve hareketler $A$'yı $D$'ye, $B$'yi $E$'ye, $C$'yi $F$'ye taşıyorsa $ABC \sim DEF$ yazarız. Bölüm 5'teki $\cong$ gibi, harflerin sırası hangi köşelerin karşılık geldiğini söyler. @fig:simf-chain iki adımı gösteriyor.

::: figure fig:simf-chain {fig=s12-simf-chain width=0.85}
İki benzer üçgen. $O$ merkezli ve ölçek çarpanı 1.5 olan büyütme $ABC$'yi kesikli üçgene taşır. Sonra bir çeyrek dönüş ve bir öteleme kesikli üçgeni $DEF$'nin üzerine getirir. Yani $ABC \sim DEF$.
:::

Eş şekiller, ölçek çarpanı 1 olan benzer şekillerdir. $k = 1$ olan büyütme her noktayı yerinde bırakır ve yalnızca hareketler kalır. Yani @def:cng-congruent yeni tanımın bir parçasıdır.

## Benzer üçgenlerin ortak özellikleri

::: proposition prop:simf-parts (Benzer üçgenlerin açıları eşittir ve kenarları orantılıdır)
$ABC \sim DEF$ ve ölçek çarpanı $k$ ise
$$
\angle A = \angle D, \qquad \angle B = \angle E, \qquad \angle C = \angle F,
$$
ve
$$
DE = k \times AB, \qquad EF = k \times BC, \qquad FD = k \times CA.
$$
:::

::: proof
Büyütme her açıyı korur ve her kenarı $k$ ile çarpar, bunu @prop:simf-basic söyler. Öteleme, yansıma ve dönmeler her açıyı ve her uzunluğu korur, bunu @prop:mov-basic söyler. Bu yüzden $DEF$'nin her açısı $ABC$'nin karşılık gelen açısına eşittir ve $DEF$'nin her kenarı $ABC$'nin karşılık gelen kenarının $k$ katıdır.
:::

İkinci satırı eşit oranlardan oluşan tek bir zincir olarak yazabiliriz:
$$
\frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} = k.
$$
Kenarların [[proportion|orantılı]] olduğunu söyleriz. Eksik bir kenarı bulmak için bir çift karşılık gelen kenardan $k$'yi bulun, sonra çarpın.

::: example ex:simf-three-four-five (Kenarları 3, 4 ve 5 olan üçgen)
Bir üçgenin kenarları 3 cm, 4 cm ve 5 cm'dir. Benzer bir üçgenin en kısa kenarı 6 cm uzunluğundadır. Öteki kenarlarını bulun.

Adım 1. Ölçek çarpanı her kenarı aynı pozitif sayıyla çarpar, bu yüzden en kısa kenar en kısa kenara gider. Ölçek çarpanı $k = 6 \div 3 = 2$'dir.

Adım 2. Öteki kenarlar $2 \times 4 = 8$ cm ve $2 \times 5 = 10$ cm'dir.
:::

::: example ex:simf-letters (Harfleri okuyun)
$ABC \sim PQR$ olduğunu biliyoruz ve $AB = 6$ cm, $BC = 8$ cm, $PQ = 9$ cm, $RP = 12$ cm'dir. $QR$ ve $CA$'yı bulun.

Adım 1. Harfler $A$'yı $P$ ile, $B$'yi $Q$ ile, $C$'yi $R$ ile eşleştirir. Yani $PQ$, $AB$'ye karşılık gelir ve $k = 9 \div 6 = 1.5$'tir.

Adım 2. $QR$, $BC$'ye karşılık gelir, bu yüzden $QR = 1.5 \times 8 = 12$ cm'dir.

Adım 3. $RP$, $CA$'ya karşılık gelir, bu yüzden $12 = 1.5 \times CA$ ve $CA = 12 \div 1.5 = 8$ cm'dir.
:::

Sık yapılan bir hata, çarpmak yerine toplamaktır. 3, 4 ve 5 kenarlarının her birine 3 eklersek 6, 7 ve 8 elde ederiz. Bu üçgenin biçimi farklıdır: kenarları aynı oranda değildir, çünkü $6 \div 3 = 2$ ama $7 \div 4 = 1.75$'tir.

## Dört kenarlı şekillerde eşit açılar yetmez

Üçgenler için @sec:simf-two-angles, eşit açıların benzer şekiller için yeterli olduğunu ispatlar. Dörtgenler için bu yanlıştır ve yalnızca kenarlara dayanan bir kural da yanlıştır. @fig:simf-quads nedenini gösteriyor.

::: figure fig:simf-quads {fig=s12-simf-quads width=0.85}
(a) Bir kare ve bir dikdörtgen. Bütün açıları dik açıdır ama dikdörtgenin kenarları karenin kenarlarına aynı oranda değildir. (b) Bir kare ve bir eşkenar dörtgen. Her birinin dört kenarı da eşittir, bu yüzden kenarlar aynı orandadır ama açılar farklıdır.
:::

(a)'da bir karenin ve bir dikdörtgenin dört açısı aynıdır. Benzer olsalardı dikdörtgenin her kenarı karenin bir kenarının $k$ katı olurdu. O zaman dikdörtgenin dört kenarı da eşit olurdu ve o bir kare olurdu. (b)'de eşkenar dörtgenin kenarlarının hepsi karenin kenarının $k$ katıdır. Ama $60^\circ$'lik bir açısı olan eşkenar dörtgen kareye benzeyemez, çünkü benzer şekillerin açıları eşittir. Bu yüzden bir dörtgen için hem açıları hem de kenarların oranını kontrol etmeliyiz.

::: check chk:simf-similar
1. $ABC \sim XYZ$ olduğunu biliyoruz. $XYZ$'nin hangi açısı $\angle B$'ye eşittir? Hangi kenar $CA$'ya karşılık gelir?
2. İki üçgen ölçek çarpanı 3 ile benzerdir. Birincinin bir kenarı 7 cm uzunluğundadır ve bir açısı $40^\circ$'dir. İkincinin karşılık gelen kenarı ve açısı nedir?
3. İki kare her zaman benzer midir? İki dikdörtgen her zaman benzer midir?
:::
