---
title: Çözümler
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/solutions.md
source_hash: "7929dd33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:pog-across-up
1. Gölet $(1, 5)$ noktasında, bank $(6, 2)$ noktasındadır.
2. $(2, 5)$, 2 birim sağda ve 5 birim yukarıdadır. $(6, 3)$, 6 birim sağda ve 3 birim yukarıdadır.
3. $(7, 0)$.
:::

::: answer chk:pog-order
1. Aralarında sağa doğru $6 - 2 = 4$ kare var.
2. Yatay eksen üzerinde, çünkü ikinci koordinatı 0'dır.
3. Hayır. $(3, 7)$ 3 birim sağda ve 7 birim yukarıdadır ama $(7, 3)$ 7 birim sağda ve 3 birim yukarıdadır. Sayıların sırası önemlidir.
:::

::: answer chk:pog-shapes
1. Uzunluğu 5 kare, yüksekliği 3 kare olan bir dikdörtgen. Alanı $5 \times 3 = 15$ karedir.
2. $6 - 1 = 5$ kare.
3. $(0, 4)$.
:::

::: answer chk:pog-move
1. $(3 + 5, 4 + 1) = (8, 5)$.
2. $(8 - 3, 6 - 6) = (5, 0)$, yatay eksen üzerinde.
3. Öteleme 3 birim sağa ve 5 birim yukarı gider. $(2, 2)$ noktasını $(5, 7)$ noktasına götürür.
:::

::: answer chk:pog-between
1. $(0.5, 2)$, sağa doğru 0 ile 1'in tam ortasında ve 2 birim yukarıdadır. $(3, 1.5)$, 3 birim sağda ve yukarı doğru 1 ile 2'nin tam ortasındadır. $(5.5, 5.5)$ bir karenin ortasındadır.
2. $(2, 6)$, çünkü $3 + 9 = 12$ ve $12 \div 2 = 6$.
3. İki isabet aynı düşey çizgi üzerindedir, bu yüzden gemi de büyük olasılıkla yukarı doğru uzanıyor. $(4, 1)$ ya da $(4, 4)$ noktasını denemelidir.
:::

::: solution exr:pog-read
$A(2, 5)$, $B(5, 2)$, $C(0, 4)$, $D(6, 0)$, $E(3.5, 3)$ ve $F(7, 6)$.
:::

::: solution exr:pog-plot
$(3, 1)$ yatay eksenin yakınındadır. $(0, 5)$ düşey eksen üzerindedir. $(6, 6)$ sağ üst köşedir. $(4, 0)$ yatay eksen üzerindedir.
:::

::: solution exr:pog-which-first
$(2, 7)$ noktası 2 birim sağda ve 7 birim yukarıdadır. Birinci sayı sağa gitmek içindir.
:::

::: solution exr:pog-on-line
Yatay eksen üzerinde: $(6, 0)$ ve $(0, 0)$. Düşey eksen üzerinde: $(0, 6)$ ve $(0, 0)$. Orijin iki eksenin de üzerindedir. $(3, 3)$ hiçbirinin üzerinde değildir.
:::

::: solution exr:pog-rectangle
Kenarların uzunlukları $6 - 1 = 5$ ve $5 - 2 = 3$'tür. Alan $5 \times 3 = 15$ karedir, çevre uzunluğu $5 + 3 + 5 + 3 = 16$ birimdir.
:::

::: solution exr:pog-letter
M harfi.
:::

::: solution exr:pog-square
Kenar uzunluğu $6 - 3 = 3$'tür, bu yüzden öbür köşeler 3 birim yukarıdadır: $(6, 4)$ ve $(3, 4)$.
:::

::: solution exr:pog-distance
(a) $9 - 2 = 7$. (b) $8 - 1 = 7$. (c) $5 - 0 = 5$.
:::

::: solution exr:pog-slide-square
$(5, 3)$, $(7, 3)$, $(7, 5)$ ve $(5, 5)$.
:::

::: solution exr:pog-find-slide
$7 - 2 = 5$ birim sağa ve $4 - 3 = 1$ birim yukarı gider. Orijini $(5, 1)$ noktasına götürür.
:::

::: solution exr:pog-halfway
(a) $(4, 6)$, çünkü $1 + 7 = 8$ ve $8 \div 2 = 4$. (b) $(3, 2.5)$, çünkü $0 + 5 = 5$ ve $5 \div 2 = 2.5$.
:::

::: solution exr:pog-same-height
Örneğin $(1, 4)$, $(3, 4)$ ve $(6, 4)$. Yatay eksenin 4 birim yukarısındaki tek bir yatay çizgi üzerinde dururlar.
:::

::: solution exr:pog-sum-six
7 nokta vardır: $(0, 6)$, $(1, 5)$, $(2, 4)$, $(3, 3)$, $(4, 2)$, $(5, 1)$ ve $(6, 0)$. Düşey eksenden yatay eksene doğru eğik inen tek bir doğru üzerinde dururlar. Her 1 birim sağa gidişte 1 birim aşağı inilir.
:::

::: solution exr:pog-equal
Noktalar orijinden başlayıp eğik olarak yukarı çıkan tek bir doğru üzerinde durur: her 1 birim sağa için 1 birim yukarı. $(2.5, 2.5)$ noktası aynı doğru üzerindedir, $(2, 2)$ ile $(3, 3)$ noktalarının tam ortasındadır.
:::

::: solution exr:pog-count
5 düşey çizgi (0'dan 4'e) ve 4 yatay çizgi (0'dan 3'e) var. Her düşey çizgi her yatay çizgiyi bir kez keser. Böylece $5 \times 4 = 20$ kesişme noktası vardır.
:::

::: solution exr:pog-tilted
$(3, 1)$ noktasından $(5, 3)$ noktasına kenar 2 birim sağa ve 2 birim yukarı gider. $(5, 3)$ noktasından $(3, 5)$ noktasına 2 birim sola ve 2 birim yukarı gider. Bu yüzden son kenar $(3, 5)$ noktasından $(1, 3)$ noktasına 2 birim sola ve 2 birim aşağı gider, sonra 2 birim sağa ve 2 birim aşağı giderek $(3, 1)$ noktasına döner. Dördüncü köşe $(1, 3)$ noktasıdır.
:::
