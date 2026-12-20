---
title: Çözümler
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/solutions.md
source_hash: "7929dd33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:pog-across-up
1. Gölet $(1, 5)$ noktasında, bank $(6, 2)$ noktasındadır.
2. $(2, 5)$, 2 sağda ve 5 yukarıdadır. $(6, 3)$, 6 sağda ve 3 yukarıdadır.
3. $(7, 0)$.
:::

::: answer chk:pog-order
1. Aralarında sağa doğru $6 - 2 = 4$ kare var.
2. Alt çizgi üzerinde, çünkü ikinci koordinatı 0'dır.
3. Hayır. $(3, 7)$ 3 sağda ve 7 yukarıdadır ama $(7, 3)$ 7 sağda ve 3 yukarıdadır. Sayıların sırası önemlidir.
:::

::: answer chk:pog-shapes
1. Uzunluğu 5 kare, yüksekliği 3 kare olan bir dikdörtgen. Alanı $5 \times 3 = 15$ karedir.
2. $6 - 1 = 5$ kare.
3. $(0, 4)$.
:::

::: answer chk:pog-move
1. $(3 + 5, 4 + 1) = (8, 5)$.
2. $(8 - 3, 6 - 6) = (5, 0)$, alttaki sayı doğrusu üzerinde.
3. Kaydırma 3 sağa ve 5 yukarı gider. $(2, 2)$ noktasını $(5, 7)$ noktasına götürür.
:::

::: answer chk:pog-between
1. $(0.5, 2)$, sağa doğru 0 ile 1'in tam ortasında ve 2 yukarıdadır. $(3, 1.5)$, 3 sağda ve yukarı doğru 1 ile 2'nin tam ortasındadır. $(5.5, 5.5)$ bir karenin ortasındadır.
2. $(2, 6)$, çünkü $3 + 9 = 12$ ve $12 \div 2 = 6$.
3. İki isabet aynı dikey çizgi üzerindedir, bu yüzden gemi de büyük olasılıkla yukarı doğru uzanıyor. $(4, 1)$ ya da $(4, 4)$ noktasını denemelidir.
:::

::: solution exr:pog-read
$A(2, 5)$, $B(5, 2)$, $C(0, 4)$, $D(6, 0)$, $E(3.5, 3)$ ve $F(7, 6)$.
:::

::: solution exr:pog-plot
$(3, 1)$ alt çizginin yakınındadır. $(0, 5)$ sol çizgi üzerindedir. $(6, 6)$ sağ üst köşedir. $(4, 0)$ alt çizgi üzerindedir.
:::

::: solution exr:pog-which-first
$(2, 7)$ noktası 2 sağda ve 7 yukarıdadır. Birinci sayı sağa gitmek içindir.
:::

::: solution exr:pog-on-line
Alt çizgi üzerinde: $(6, 0)$ ve $(0, 0)$. Sol çizgi üzerinde: $(0, 6)$ ve $(0, 0)$. Orijin iki çizginin de üzerindedir. $(3, 3)$ hiçbirinin üzerinde değildir.
:::

::: solution exr:pog-rectangle
Kenarların uzunlukları $6 - 1 = 5$ ve $5 - 2 = 3$'tür. Alan $5 \times 3 = 15$ karedir, çevre uzunluğu $5 + 3 + 5 + 3 = 16$ birimdir.
:::

::: solution exr:pog-letter
M harfi.
:::

::: solution exr:pog-square
Kenar uzunluğu $6 - 3 = 3$'tür, bu yüzden öbür köşeler 3 yukarıdadır: $(6, 4)$ ve $(3, 4)$.
:::

::: solution exr:pog-distance
(a) $9 - 2 = 7$. (b) $8 - 1 = 7$. (c) $5 - 0 = 5$.
:::

::: solution exr:pog-slide-square
$(5, 3)$, $(7, 3)$, $(7, 5)$ ve $(5, 5)$.
:::

::: solution exr:pog-find-slide
$7 - 2 = 5$ sağa ve $4 - 3 = 1$ yukarı gider. Orijini $(5, 1)$ noktasına götürür.
:::

::: solution exr:pog-halfway
(a) $(4, 6)$, çünkü $1 + 7 = 8$ ve $8 \div 2 = 4$. (b) $(3, 2.5)$, çünkü $0 + 5 = 5$ ve $5 \div 2 = 2.5$.
:::

::: solution exr:pog-same-height
Örneğin $(1, 4)$, $(3, 4)$ ve $(6, 4)$. Alt çizginin 4 yukarısındaki tek bir yatay çizgi üzerinde dururlar.
:::

::: solution exr:pog-sum-six
7 nokta vardır: $(0, 6)$, $(1, 5)$, $(2, 4)$, $(3, 3)$, $(4, 2)$, $(5, 1)$ ve $(6, 0)$. Sol çizgiden alt çizgiye doğru eğik inen tek bir doğru üzerinde dururlar. Sağa doğru her 1 adımda 1 aşağı inilir.
:::

::: solution exr:pog-equal
Noktalar orijinden başlayıp eğik olarak yukarı çıkan tek bir doğru üzerinde durur: her 1 sağa için 1 yukarı. $(2.5, 2.5)$ noktası aynı doğru üzerindedir, $(2, 2)$ ile $(3, 3)$ noktalarının tam ortasındadır.
:::

::: solution exr:pog-count
5 dikey çizgi (0'dan 4'e) ve 4 yatay çizgi (0'dan 3'e) var. Her dikey çizgi her yatay çizgiyi bir kez keser. Böylece $5 \times 4 = 20$ kesişim noktası vardır.
:::

::: solution exr:pog-tilted
$(3, 1)$ noktasından $(5, 3)$ noktasına kenar 2 sağa ve 2 yukarı gider. $(5, 3)$ noktasından $(3, 5)$ noktasına 2 sola ve 2 yukarı gider. Bu yüzden son kenar $(3, 5)$ noktasından $(1, 3)$ noktasına 2 sola ve 2 aşağı gider, sonra 2 sağa ve 2 aşağı giderek $(3, 1)$ noktasına döner. Dördüncü köşe $(1, 3)$ noktasıdır.
:::
