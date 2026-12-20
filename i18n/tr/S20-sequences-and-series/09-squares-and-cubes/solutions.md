---
title: Çözümler
source: content/S20-sequences-and-series/09-squares-and-cubes/solutions.md
source_hash: "6291ba73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sqc-squares-guess
1. $P_{11} = 385 + 121 = 506$ ve $\frac{11 \cdot 12 \cdot 23}{6} = 506$.
2. $\frac{P_{12}}{T_{12}} = \frac{650}{78} = \frac{25}{3}$. Evet, ve $25 = 2 \cdot 12 + 1$.
3. $\frac{50 \cdot 51 \cdot 101}{6} = 42\,925$.
4. Evet: $P_{15} = \frac{15 \cdot 16 \cdot 31}{6} = 1240$.
:::

::: answer chk:sqc-squares-proof
1. $P_{30} = \frac{30 \cdot 31 \cdot 61}{6} = 9455$.
2. $P_{30} - P_{20} = 9455 - 2870 = 6585$.
3. $B(5, 2) = 5 - (5 - 2) = 2$.
4. $3 \cdot 91 = 273$ ve $13 \cdot 21 = 273$.
:::

::: answer chk:sqc-telescoping
1. $6^3 - 5^3 = 91$ ve $75 + 15 + 1 = 91$.
2. Katlayarak $11^3 - 1 = 1330$ buluruz. Kurallarla $3 \cdot 385 + 3 \cdot 55 + 10 = 1330$ buluruz.
3. $\frac{1000}{3} < 385 < \frac{1331}{3}$, yani $333\frac13 < 385 < 443\frac23$.
4. @prop:sqc-bounds uyarınca toplam $\frac{101^3}{3} < 343\,434$ değerinden küçüktür. Demek ki $350\,000$ daha büyüktür.
:::

::: answer chk:sqc-cubes
1. $T_{20}^2 = 210^2 = 44\,100$.
2. $43, 45, 47, 49, 51, 53, 55$. Toplamları $7 \cdot 49 = 343 = 7^3$ olur.
3. $C_{10} - C_5 = 3025 - 225 = 2800$.
4. $C_n = T_n^2$ her $n$ için bir karedir. $P_n$ ise değildir: $P_2 = 5$.
:::

::: answer chk:sqc-mixed
1. $\frac{10 \cdot 11 \cdot 12}{3} = 440$.
2. $\mathrm{Te}_{10} = 220$ ve $\mathrm{Te}_9 = 165$. Fark $55 = T_{10}$ olur.
3. $385 - 2 \cdot 55 = 275$.
4. $P_9 = 285 = 165 + 120 = \mathrm{Te}_9 + \mathrm{Te}_8$.
:::

## Alıştırmalar

::: solution exr:sqc-compute
(a) $\frac{15 \cdot 16 \cdot 31}{6} = 1240$. (b) $T_{15}^2 = 120^2 = 14\,400$. (c) $P_{30} - P_{20} = 9455 - 2870 = 6585$.
:::

::: solution exr:sqc-oranges
(a) $P_{12} = 650$. (b) En alttaki beş kat, 8. kat ile 12. kat arasındaki katlardır. Bu katlarda $P_{12} - P_7 = 650 - 140 = 510$ portakal vardır.
:::

::: solution exr:sqc-rules
(a) $P_{20} - T_{20} = 2870 - 210 = 2660$. (b) $(2k + 1)^2 = 4k^2 + 4k + 1$, bu yüzden toplam $4 \cdot 385 + 4 \cdot 55 + 10 = 1770$ olur. (c) $C_6 - 6T_6 = 441 - 126 = 315$.
:::

::: solution exr:sqc-find-n
(a) $P_{11} = \frac{11 \cdot 12 \cdot 23}{6} = 506$, yani 11 kat. (b) $T_n^2 = 2025 = 45^2$, bu yüzden $T_n = 45$ ve $n = 9$.
:::

::: solution exr:sqc-row-six
(a) 6. satır $36 - 6 + 1 = 31$ ile başlar: $31 + 33 + 35 + 37 + 39 + 41 = 216 = 6^3$. (b) 9. satır $81 + 9 - 1 = 89$ ile biter ve 10. satırda 91'den 109'a kadar olan sayılar vardır. Demek ki 99 sayısı 10. satırdadır.
:::

::: solution exr:sqc-tetra-count
(a) $T_8 = 36$. (b) $\mathrm{Te}_8 = \frac{8 \cdot 9 \cdot 10}{6} = 120$. (c) $\mathrm{Te}_{10} = \frac{10 \cdot 11 \cdot 12}{6} = 220$, yani 10 kat.
:::

::: solution exr:sqc-even-squares
$\sum_{k=1}^{n} (2k)^2 = 4P_n = \frac{2n(n + 1)(2n + 1)}{3}$. $n = 3$ için: $4 + 16 + 36 = 56 = \frac{2 \cdot 3 \cdot 4 \cdot 7}{3}$.
:::

::: solution exr:sqc-odd-induction
Başlangıç adımı: $1 = \frac{1 \cdot 1 \cdot 3}{3}$. Tümevarım adımı: tümevarım hipotezine göre $(2n + 1)^2$ terimine kadar olan toplam şudur:
$$ \frac{n(2n - 1)(2n + 1)}{3} + (2n + 1)^2 = \frac{(2n + 1)(2n^2 + 5n + 3)}{3} = \frac{(n + 1)(2n + 1)(2n + 3)}{3}, $$
bu da $n + 1$ için formüldür.
:::

::: solution exr:sqc-rect-pile
(a) @prop:sqc-neighbours uyarınca $\sum_{k=1}^{n} k(k + 1) = \frac{n(n + 1)(n + 2)}{3}$. (b) $n = 5$: $\frac{5 \cdot 6 \cdot 7}{3} = 70$.
:::

::: solution exr:sqc-chessboard
Kenarı $k$ olan bir karenin sol alt köşesi her yönde $n - k + 1$ yerde olabilir, bu yüzden böyle $(n - k + 1)^2$ kare vardır. $k = 1, \dots, n$ için bunlar $n^2, (n - 1)^2, \dots, 1^2$ olur, yani toplam $P_n$'dir. Bir satranç tahtasında $P_8 = 204$ kare vardır.
:::

::: solution exr:sqc-odd-cubes
Çift küpler $(2k)^3 = 8k^3$ biçimindedir. Bu yüzden toplam $C_{2n} - 8C_n = n^2(2n + 1)^2 - 2n^2(n + 1)^2 = n^2\left(4n^2 + 4n + 1 - 2n^2 - 4n - 2\right) = n^2(2n^2 - 1)$ olur.
:::

::: solution exr:sqc-reverse-product
Terim $k(n + 1 - k) = (n + 1)k - k^2$ olur. Toplam $(n + 1)T_n - P_n = \frac{n(n + 1)}{6}\left(3(n + 1) - (2n + 1)\right) = \frac{n(n + 1)(n + 2)}{6}$ olur. $n = 4$ için: $4 + 6 + 6 + 4 = 20$.
:::

::: solution exr:sqc-cubes-fold
Katlama $(n + 1)^4 - 1 = 4C_n + 6P_n + 4T_n + n$ verir. Bu yüzden $4C_n = (n + 1)^4 - (n + 1) - n(n + 1)(2n + 1) - 2n(n + 1)$ olur. $n + 1$ ortak çarpanını dışarı alın: parantezin içi $n^3 + 3n^2 + 3n - 2n^2 - n - 2n = n^3 + n^2$ olur. Demek ki $C_n = \frac{n^2(n + 1)^2}{4} = T_n^2$ olur.
:::

::: solution exr:sqc-cube-bounds
Toplam $\frac{n^2(n + 1)^2}{4}$ olur. $n^2 < (n + 1)^2$ olduğundan, toplam $\frac{n^2 \cdot n^2}{4}$ ile $\frac{(n + 1)^2(n + 1)^2}{4}$ arasındadır.
:::

::: solution exr:sqc-three-neighbours
$k(k + 1)(k + 2) = k^3 + 3k^2 + 2k$, bu yüzden toplam $C_n + 3P_n + 2T_n = \frac{n(n + 1)}{4}\left(n(n + 1) + 2(2n + 1) + 4\right)$ olur. Parantezin içi $n^2 + 5n + 6 = (n + 2)(n + 3)$ olur.
:::

::: hint exr:sqc-fourth
Katlama $(n + 1)^5 - 1 = 5\sum k^4 + 10C_n + 10P_n + 5T_n + n$ verir. $\sum k^4$ için çözün ve sonucunuzu $n = 1, 2, 3$ için kontrol edin: toplamlar 1, 17, 98'dir.
:::

::: hint exr:sqc-rectangles
Bir dikdörtgeni, $n + 1$ düşey doğrudan ikisi ve $n + 1$ yatay doğrudan ikisi belirler. Düşey doğru ikililerini sayın: sol doğru $i$ konumundaysa sağ doğru için $n - i$ seçenek vardır. Böylece $T_n$ ikili ve $T_n^2$ dikdörtgen olur.
:::

::: hint exr:sqc-spread
Açın: $(k - m)^2 = k^2 - 2mk + m^2$. Toplam $P_n - (n + 1)T_n + n\,m^2$ olur. $\frac{n(n + 1)}{12}$ ortak çarpanını dışarı alın.
:::
