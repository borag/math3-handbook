---
title: Pi sayısı
source: content/S7-shapes-area-and-volume/08-around-a-circle/03-circum-pi.md
source_hash: "153a675f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki bölümdeki tablo her yuvarlak nesne için yaklaşık 3.14 verdi. Bu kısımda bu sayının neden her çember için aynı olduğunu ve neden 3 ile 4 arasında olması gerektiğini göreceksiniz.

## Her çember için aynı sayı

@fig:circum-double içindeki resme bakın. Küçük çemberin çapı 2 cm'dir. Büyük çemberin çapı 4 cm'dir. Büyük çember, küçük çemberin iki kat büyük çizilmiş hâlidir. İçindeki her uzunluk iki kat uzundur, bu yüzden çemberin uzunluğu da iki kat uzundur. Çemberin uzunluğu da çap da iki katına çıkar, bu yüzden çemberin uzunluğunun çapa bölümü değişmez.

::: figure fig:circum-double {fig=s7-circum-double width=0.8}
Genişliği 2 cm olan bir çemberin uzunluğu yaklaşık 6.28 cm'dir. Genişliği 4 cm olan bir çemberin uzunluğu yaklaşık 12.56 cm'dir. İki uzunluk da iki katına çıkar ve $C \div d$ aynı kalır.
:::

On kat büyük ya da yarı büyüklükte bir çember için de durum aynıdır. Demek ki her çember, uzunluğu çapına bölününce aynı sayıyı verir. Bu sayının bir adı vardır. Ona **pi sayısı** denir ve onu Yunan harfi $\pi$ ile yazarız:
$$\pi = C \div d.$$
Aynı sayının her çember için geçerli olduğunun tam ispatını S12'de göreceksiniz.

## 3 ile 4 arasında

$\pi$'nin 3'ten büyük ve 4'ten küçük olduğunu, kenarları düz olan iki şekille görebilirsiniz. @fig:circum-between içindeki resme bakın.

::: figure fig:circum-between {fig=s7-circum-between width=0.9}
(a) Bir çemberin içinde 6 kenarlı bir [[regular-polygon|düzgün çokgen]]. Kenarları yarıçap uzunluğundadır ve çevre uzunluğu $6 \times r = 3 \times d$'dir. (b) Aynı çemberin dışında bir kare. Kenarı $d$'dir ve çevre uzunluğu $4 \times d$'dir.
:::

::: proposition prop:circum-between (Pi sayısı 3 ile 4 arasındadır)
Her çemberin uzunluğu 3 çaptan uzun, 4 çaptan kısadır:
$$3 \times d < C < 4 \times d, \qquad \text{yani} \qquad 3 < \pi < 4.$$
:::

::: proof (Neden işe yarar)
(a) resminde bir [[hexagon|altıgen]]in altı köşesi çemberin üzerindedir. Her köşeye bir yarıçap çizin. Yarıçaplar altıgeni altı üçgene böler. Her üçgenin iki kenarı yarıçaptır ve merkezdeki açısı bir [[full-turn|tam dönüş]]ün altıda biridir. Bu yüzden her üçgen bir [[equilateral-triangle|eşkenar üçgen]]dir ve altıgenin her kenarının uzunluğu $r$'dir. Altıgenin çevre uzunluğu $6 \times r = 3 \times d$'dir. İki köşe arasında çember dışarı doğru kıvrılır; düz kenar ise iki köşe arasındaki en kısa yoldur. Bu yüzden çember altıgenden uzundur: $C > 3 \times d$. (b) resminde bir kare çemberin dışına oturur ve karenin her kenarının uzunluğu $d$'dir. Karenin çevre uzunluğu $4 \times d$'dir. Karenin her köşesinde çember köşeyi kestirmeden geçer, kare ise uzun yoldan dolaşır. Bu yüzden çember kareden kısadır: $C < 4 \times d$.
:::

## Giderek yaklaşmak

Altıgen 3 verdi. $\pi$'ye daha çok yaklaşmak için daha çok kenar kullanın. @fig:circum-polygons içindeki resme bakın. Her şeklin bütün köşeleri, genişliği 1 m olan bir çemberin üzerindedir. Şeklin kenarı ne kadar çoksa çembere o kadar iyi oturur ve çevre uzunluğu çemberin uzunluğuna o kadar yaklaşır.

::: figure fig:circum-polygons {fig=s7-circum-polygons width=0.8}
Genişliği 1 m olan bir çemberin içinde 6, 12 ve 24 kenarlı düzgün çokgenler. Çevre uzunlukları yaklaşık 3.00 m, 3.11 m ve 3.13 m'dir.
:::

Çevre uzunlukları 3.14 m'ye giderek yaklaşır. Bu fikri S6'da görmüştünüz. İki bin yıldan daha uzun zaman önce Arşimet, bir çemberin içinde ve dışında 96 kenarlı şekiller kullandı. $\pi$'nin $3\frac{10}{71}$ ile $3\frac{1}{7}$ arasında olduğunu gösterdi. Ondalık gösterimde ikisi de 3.14 ile başlar.

## Pi sayısının basamakları

$\pi$'nin basamakları hiç bitmez ve hiçbir düzen içinde tekrarlanmaz. Sayı şöyle başlar:
$$\pi = 3.14159265\ldots$$
Hiçbir kesir ve sonu olan hiçbir ondalık sayı $\pi$'ye tam olarak eşit değildir. Bu kitapta ona yakın iki sayı kullanırız:

- $\pi \approx 3.14$, 2 ondalık basamağa yuvarlanmış hâli;
- $\pi \approx \frac{22}{7}$, yani $3\frac{1}{7}$ ya da yaklaşık 3.1429. Çap 7'nin bir katı olduğunda kullanması kolaydır.

$\approx$ işareti “yaklaşık eşittir” anlamına gelir. 3.14 ya da $\frac{22}{7}$ ile bulunan bir cevap yakındır ama kesin değildir. Ölçme işleri için yeterince yakındır.

::: pitfall pit:circum-pi-exact (3.14, pi sayısı değildir)
Pi sayısı 3.14 değildir. Ondan biraz büyüktür: 3.14159... $C = 3.14 \times 10 = 31.4$ cm yazdığınızda gerçek çemberin uzunluğu 31.4 cm'den biraz fazladır. Bu yüzden “yaklaşık 31.4 cm” deyin.
:::

::: check chk:circum-pi
1. Bir çemberin çapı 10 cm'dir. Kural kullanmadan söyleyin: çemberin uzunluğu hangi iki uzunluk arasındadır?
2. Hangisi $\pi$'ye daha yakındır: 3.14 mü, $\frac{22}{7}$ mi? 3.14159 basamaklarını kullanın.
3. 12 eşit kenarlı bir şeklin köşeleri, genişliği 2 m olan bir çemberin üzerindedir. Şeklin çevre uzunluğu yaklaşık 6.21 m'dir. Çemberin uzunluğu 6.21 m'den fazla mı, az mı? Neden?
:::
