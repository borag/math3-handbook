---
title: Yüzey alanı
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/04-nets-surface-area.md
source_hash: "3960bc55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kutu yapmak için ne kadar karton gerekir? Bir hediyeyi kaplamak için ne kadar kâğıt gerekir? Bunu bulmak için bütün yüzlerin alanlarını toplayın. Açınım size yardım eder, çünkü her yüzü bir kez gösterir.

## Yüzleri toplayın

Bir cismin **yüzey alanı**, bütün yüzlerinin alanları toplamıdır. Açınımın alanına eşittir. Başka her alan gibi kare birimlerle ölçeriz: $\text{cm}^2$ ya da $\text{m}^2$.

::: example ex:nets-cube-squares (Ayrıtları 3 cm olan bir küp)
@fig:nets-cube-grid içindeki resme bakın. Küpün her yüzü 3 cm'ye 3 cm'lik bir karedir, bu yüzden alanı $3 \times 3 = 9\ \text{cm}^2$ olur. Görebildiğiniz her yüzde 9 küçük kare görürsünüz. Küpün 6 yüzü var, bu yüzden yüzey alanı $6 \times 9 = 54\ \text{cm}^2$ olur.
:::

::: figure fig:nets-cube-grid {fig=s7-nets-cube-grid width=0.4}
Ayrıtları 3 cm olan bir küp. Her yüz 1 cm'ye 1 cm'lik 9 kareye bölünmüştür.
:::

Aynı adımlar her küp için işe yarar. Ayrıt $a$ ise her yüzün alanı $a \times a$ olur. 6 yüz vardır, bu yüzden bir küpün yüzey alanı $6 \times a \times a$ olur.

## Bir kutunun yüzey alanı

Bir kutunun, @fig:nets-pairs içindeki gibi üç çift yüzü vardır. Kutunun uzunluğu $l$, genişliği $w$, yüksekliği $h$ olsun. Üst ve alt yüzler, kenarları $l$ ve $w$ olan dikdörtgenlerdir. Ön ve arka yüzlerin kenarları $l$ ve $h$ olur. Sol ve sağ yüzlerin kenarları $w$ ve $h$ olur.

::: figure fig:nets-pairs {fig=s7-nets-pairs width=1}
Uzunluğu $l$, genişliği $w$, yüksekliği $h$ olan aynı kutu üç kez çizilmiştir. (a) Üst ve alt yüzler boyalıdır. (b) Ön ve arka yüzler boyalıdır. (c) Sol ve sağ yüzler boyalıdır.
:::

::: proposition prop:nets-box-surface (Bir kutunun yüzey alanı)
Uzunluğu $l$, genişliği $w$, yüksekliği $h$ olan bir kutunun yüzey alanı şudur:
$$2 \times (l \times w + l \times h + w \times h).$$
Ayrıtı $a$ olan bir küpün yüzey alanı $6 \times a \times a$ olur.
:::

::: proof (Neden işe yarar)
Kutunun altı yüzü de dikdörtgendir ve her çiftte birbirinin aynısı olan iki yüz vardır. Her çiftin bir yüzünün alanı $l \times w$, $l \times h$ ya da $w \times h$ olur (Bölüm 6). Bu üç alanın toplamı yüzey alanının yarısıdır, bu yüzden onu 2 ile çarparız. Bir küpte üç uzunluğun hepsi $a$ olur ve $2 \times (a \times a + a \times a + a \times a) = 6 \times a \times a$ olur.
:::

::: example ex:nets-box-surface (@fig:nets-box-net içindeki kutu)
Kutunun uzunluğu 6 cm, genişliği 4 cm, yüksekliği 2 cm'dir. Üst yüz $6 \times 4 = 24\ \text{cm}^2$, ön yüz $6 \times 2 = 12\ \text{cm}^2$ ve yan yüz $4 \times 2 = 8\ \text{cm}^2$ olur. Bunların toplamı $24 + 12 + 8 = 44\ \text{cm}^2$ eder. Yüzey alanı $2 \times 44 = 88\ \text{cm}^2$ olur.
:::

::: pitfall pit:nets-units (Küp birimler değil, kare birimler)
Kim kutunun yüzey alanını bulur ve $88\ \text{cm}^3$ yazar. Ama yüzey alanı bir alandır. Dışını kaplayan kareleri sayar, bu yüzden birimi $\text{cm}^2$ olur. Kutunun hacmi onu dolduran küçük küpleri sayar (Bölüm 10) ve birimi $\text{cm}^3$ olur. Bu kutu için hacim $6 \times 4 \times 2 = 48\ \text{cm}^3$ eder, yani farklı bir birimle farklı bir sayıdır.
:::

## Prizmalar ve piramitler

Bir prizma ya da piramit için her yüzün alanını açınımdan bulun ve toplayın. Bazı yüzler üçgendir. Bir üçgenin alanı, taban çarpı yükseklik bölü 2 olur (Bölüm 7).

::: example ex:nets-tent (@fig:nets-prism-net içindeki çadır)
Her uç yüz, tabanı 6 cm ve yüksekliği 4 cm olan bir üçgendir, bu yüzden alanı $6 \times 4 \div 2 = 12\ \text{cm}^2$ olur. İki uç yüz $24\ \text{cm}^2$ eder. Üç dikdörtgen birleşince uzunluğu 8 cm ve genişliği 16 cm olan tek bir dikdörtgen olur. Bunun alanı $8 \times 16 = 128\ \text{cm}^2$ olur. Yüzey alanı $24 + 128 = 152\ \text{cm}^2$ olur.
:::

::: example ex:nets-pyramid (@fig:nets-pyramid-net içindeki piramit)
Taban, alanı $6 \times 6 = 36\ \text{cm}^2$ olan bir karedir. Her üçgenin tabanı 6 cm ve yüksekliği 5 cm'dir, bu yüzden alanı $6 \times 5 \div 2 = 15\ \text{cm}^2$ olur. Dört üçgen $4 \times 15 = 60\ \text{cm}^2$ eder. Yüzey alanı $36 + 60 = 96\ \text{cm}^2$ olur.
:::

::: pitfall pit:nets-which-height (Üçgenin yüksekliğini kullanın)
Bir piramidin yüzleri için, her üçgenin yüksekliğini kullanın: taban ayrıtının ortasından yüzün üzerinden tepeye kadar olan uzunluk. Piramidin yüksekliğini, yani tabanın ortasından dik olarak tepeye kadar olan uzunluğu kullanmayın. @fig:nets-pyramid-net içindeki piramit yalnızca 4 cm yüksekliğindedir ama her üçgenin yüksekliği 5 cm'dir.
:::

Bir teneke kutu için iki daireyi ve etiketi toplayın. Yarıçapı 4 cm ve yüksekliği 10 cm olan bir teneke kutuda her dairenin alanı $3.14 \times 4 \times 4 = 50.24\ \text{cm}^2$ olur (Bölüm 9). Etiketin alanı $25.12 \times 10 = 251.2\ \text{cm}^2$ olur. Yüzey alanı $50.24 + 50.24 + 251.2 = 351.68\ \text{cm}^2$ olur.

::: check chk:nets-surface
1. Ayrıtları 5 cm olan bir küpün yüzey alanını bulun.
2. Uzunluğu 10 cm, genişliği 5 cm ve yüksekliği 4 cm olan bir kutunun yüzey alanını bulun.
3. Bir kare piramidin taban kenarları 4 cm'dir. Her üçgenin yüksekliği 3 cm'dir. Yüzey alanını bulun.
4. Bir küpün yüzey alanı $150\ \text{cm}^2$'dir. Her ayrıt kaç cm uzunluğundadır?
:::
