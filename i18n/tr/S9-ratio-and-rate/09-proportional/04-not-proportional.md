---
title: Orantılı olmadığında
source: content/S9-ratio-and-rate/09-proportional/04-not-proportional.md
source_hash: "39c177ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok nicelik, orantılı olmadan birlikte değişir. Bir taksi ücreti mesafeyle artar, bir karenin alanı kenarıyla artar, Eren'in yaşı da Leo'nun yaşıyla artar. Bunların hiçbiri orantılı değildir. Bu kısım, bunu söyleyen testleri bir araya getirir.

## Üç test

Son iki kısım üç test verir. Her test, iki niceliğin orantılı olduğunu göstermeye yeter; orantılı olmayan bir ilişkide ise her biri tutmaz.

- Tablo testi: $x$'i 0 olmayan her ikili için $y \div x$ değeri aynıdır (@def:prp-proportional).
- Denklem testi: Bir $k$ sayısı için $y = k \times x$ olur (@prop:prp-equation).
- Grafik testi: Noktalar orijinden geçen bir doğru üzerinde durur (@prop:prp-line ve @prop:prp-line-converse).

Bir ilişkinin orantılı olmadığını gösterebilecek hızlı bir test de vardır.

::: proposition prop:prp-zero (0 ile 0 birlikte gider)
$y$, $x$ ile orantılı olsun. O zaman $x = 0$ ile birlikte giden $y$ değeri 0'dır.
:::

::: proof
@prop:prp-equation uyarınca her ikili için $y = k \times x$ olur. $x = 0$ için $y = k \times 0 = 0$ olur.
:::

Yani $x$ 0 iken $y$ 0 değilse, ikisi orantılı değildir. 0 km'lik bir taksi yolculuğu bile açılış ücreti olan 5'i tutar. Bu yüzden ücret, mesafeyle orantılı değildir.

## Üç tür karşı örnek

@fig:prp-not-origin içindeki resim, orantılı olmayan iki ilişkiyi grafiklerle gösteriyor.

::: figure fig:prp-not-origin {fig=s9-prp-not-origin width=1}
Orantılı olmayan iki ilişki. (a) Açılışı 5, her kilometresi 2 olan bir taksi ücreti: noktalar bir doğru üzerinde durur ama doğru 0'dan değil 5'ten başlar. (b) Bir karenin kenarına göre alanı: noktalar yukarı doğru kıvrılan bir eğri üzerinde durur.
:::

### Bir başlangıç değeri

$d$ km için taksi ücreti $5 + 2 \times d$'dir. Grafiği bir doğrudur, çünkü her kilometre aynı 2'yi ekler. Ama doğru 5'ten başlar. Bölüm 8'de [[simple-interest|basit faizle]] bankadaki tutar da aynı türdendir: [[principal|anaparadan]] başlar.

### Sabit bir fark

Eren'in yaşı, Leo'nun yaşı $+ 3$'tür. Sabit kalan oran değil, farktır. Grafiği 3'ten başlayan bir doğrudur.

### Bir eğri

Kenarı $s$ olan bir karenin alanı $s \times s$'dir. Kenarı 1 cm olan karenin alanı 1 cm², kenarı 2 cm olanın alanı 4 cm², kenarı 3 cm olanın alanı 9 cm²'dir. $y \div x$ değerleri 1, 2 ve 3'tür. Bunlar eşit değildir ve noktalar bir eğri üzerinde durur. Bölüm 11'de başka bir eğri vardır: ters orantıda $x$ arttığında $y$ azalır.

::: example ex:prp-phone (Bir telefon tarifesi)
Bir telefon tarifesi her ay 10, her gigabayt veri için de 3 tutuyor. Bir ayın ücreti veriyle orantılı mıdır?

0 GB için ücret 0 değil 10'dur, bu yüzden @prop:prp-zero uyarınca ücret veriyle orantılı değildir. Bir tablo da bunu gösterir: 1 GB 13, 2 GB 16 tutar ve $13 \div 1$, $16 \div 2$'ye eşit değildir.
:::

::: example ex:prp-two-plans (Orantılı bir tarife)
Başka bir tarifenin aylık ücreti yok, her gigabayt için 4 tutuyor. Bu tarifenin ücreti veriyle orantılı mıdır? 8 GB için hangi tarife daha ucuzdur?

Evet: $g$ GB için ücret $4 \times g$'dir, yani $k = 4$ olan bir $y = k \times x$ denklemidir. 8 GB için bu tarife 32 tutar, @ex:prp-phone örneğindeki tarife ise $10 + 3 \times 8 = 34$ tutar. Yani 8 GB için bu tarife daha ucuzdur. 12 GB için bu tarife 48, öbürü 46 tutar.
:::

::: pitfall pit:prp-one-pair (Tek bir ikili hiçbir şeyi ispatlamaz)
Leo, birinci tarifede 2 GB'ın 16 tuttuğunu görüyor ve şöyle diyor: “$k = 16 \div 2 = 8$, o hâlde 4 GB 32 tutar.” Ama tarife orantılı değildir ve 4 GB $10 + 12 = 22$ tutar. $k$ değerini tek bir ikiliden yalnızca ilişkinin orantılı olduğunu bildiğinizde bulun.
:::

::: check chk:prp-not
1. Bir havuzda 500 L su var ve bir pompa her dakika 40 L ekliyor. Havuzdaki su, süreyle orantılı mıdır? Bir gerekçe verin.
2. Bunlardan hangileri orantılıdır: $y = 7 \times x$, $y = x + 7$, $y = x \times x$, $y = \tfrac{x}{7}$?
3. Bir tabloda $(2, 6)$, $(4, 12)$ ve $(5, 16)$ ikilileri var. $y$, $x$ ile orantılı mıdır?
:::
