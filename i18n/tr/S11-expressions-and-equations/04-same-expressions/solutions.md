---
title: Çözümler
source: content/S11-expressions-and-equations/04-same-expressions/solutions.md
source_hash: "9c80423f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

::: answer chk:sam-agree
1. $x = 0, 1, 2, 3$ için iki satır da $-6, -3, 0, 3$ olur. Evet, aynı değerleri verirler. Dağılma özelliği, her $x$ için aynı değeri verdiklerini gösterir.
2. Hayır. $x = 2$ için $x + x + x = 6$ olur ama $x^3 = 8$ olur. $x + x + x$ ifadesi $3x$'tir.
3. Hayır. Tablo, diğer sayılar hakkında hiçbir şey ispatlamaz. Örneğin $x$ ve $x + x(x - 1)(x - 2) \cdots (x - 10)$ ifadeleri $x = 1, \ldots, 10$ için aynı değeri verir, $x = 11$ için farklı değerler verir.
:::

::: answer chk:sam-counter
1. $x = 0$: sol taraf $3$, sağ taraf $1$'dir.
2. $x = 2$ için iki taraf da $4$'tür, bu yüzden $x = 2$ bir karşı örnek değildir. $x = 5$ için taraflar $25$ ve $10$ olur, bu yüzden $x = 5$ bir karşı örnektir.
3. $a = 3$, $b = 1$: $(3 - 1)^2 = 4$ olur ama $9 - 1 = 8$ olur.
:::

::: answer chk:sam-linear
1. $4(x + 2) - x = 4x + 8 - x$ birinci derecedendir. $x = 0$ için ikisi de $8$'dir. $x = 1$ için ikisi de $11$'dir. Demek ki denktirler.
2. Hayır. $x = 0$ için değerler $1$ ve $3$'tür. Tek bir değerde aynı olmaları yeterli değildir.
3. $x^2$ birinci dereceden değildir. Test “denk” derdi, çünkü ikisi de $0$ ve $1$ için aynı değeri verir, ama $x = 2$ için değerler $4$ ve $2$'dir.
:::

::: answer chk:sam-proofs
1. $2(x + 4) + 3x = 2x + 8 + 3x$ (açma) $= 5x + 8$ (benzer terimleri toplama).
2. $(x + 1)^2 = (x + 1)(x + 1) = x(x + 1) + 1(x + 1) = x^2 + x + x + 1 = x^2 + 2x + 1$. $x = 3$ için: $4^2 = 16$ ve $9 + 6 + 1 = 16$.
3. Parantezin önündeki eksi işareti $x + 2$ ifadesinin tamamını çıkarır, bu yüzden ikinci satır $10 - x - 2$ olmalıdır, bu da $8 - x$ eder. $x = 0$ için başlangıç $8$'dir, ama $12 - x$ ifadesi $12$'dir.
:::

::: solution exr:sam-table-check
$x = -1, 0, 1, 2, 3$ için iki satır da $-6, -3, 0, 3, 6$ olur. Satırlar aynıdır. Dağılma özelliğine göre, her $x$ sayısı için $3(x - 1) = 3x - 3 \cdot 1 = 3x - 3$ eşitliği geçerlidir.
:::

::: solution exr:sam-which-equivalent
1. Denk değildir. $x = 1$ için: $x + x = 2$ ve $x^2 = 1$.
2. Denktir: bir toplamın terimlerinin sırası toplamı değiştirmez.
3. Denk değildir. $x = 0$ için: $2$ ve $1$.
4. Denktir: bir çarpımın çarpanlarının sırası çarpımı değiştirmez.
5. Denktir: $6x$'in $3$'e bölümü $2x$'tir.
:::

::: solution exr:sam-counter-1
$x = 0$ alın. Sol taraf $3 \cdot 4 = 12$ olur. Sağ taraf $4$'tür. Başka her sayı da bir karşı örnektir, çünkü sol taraf $3x + 12$'dir.
:::

::: solution exr:sam-value-two
$x = 2$ için ikisi de $9$'dur. Denk değildirler: $x = 0$ için değerler $5$ ve $3$'tür. İki doğru, @fig:sam-lines-meet içindeki gibi tek bir noktada kesişebilir.
:::

::: solution exr:sam-expand-check
$2(x + 5) + 3x = 2x + 10 + 3x$ (açma) $= 5x + 10$ (benzer terimleri toplama). $x = 1$ için: $2 \cdot 6 + 3 = 15$ ve $5 + 10 = 15$.
:::

::: solution exr:sam-linear-test
Açıldığında birinci ifade $6x - 12 + 12 - 3x$ olur. Yalnızca $x$'li terimler ve sayı terimleri içerdiği için birinci derecedendir. $3x$ birinci derecedendir. $x = 0$ için: $6 \cdot (-2) + 3 \cdot 4 = 0$ ve $0$. $x = 1$ için: $6 \cdot (-1) + 3 \cdot 3 = 3$ ve $3$. Değerler aynıdır, bu yüzden @prop:sam-two-values gereğince ifadeler denktir.
:::

::: solution exr:sam-linear-test-2
$x = 0$ için: $2 \cdot 1 - (-4) = 6$ ve $2$. Denk değildirler. Birinci ifadeyi sadeleştirin: $6x + 2 - x + 4 = 5x + 6$. $x = 1$ için kontrol edin: $2 \cdot 4 - (-3) = 11$ ve $5 + 6 = 11$.
:::

::: solution exr:sam-minus-bracket
$10 - (3 - x) = 10 - 3 + x$ (parantezin önündeki eksi iki işareti de değiştirir) $= 7 + x$ (hesaplama) $= x + 7$ (terimlerin sırası). $x = 2$ için: $10 - 1 = 9$ ve $2 + 7 = 9$.
:::

::: solution exr:sam-fractions
1. $x = 6$ alın. Sol taraf $3 + 2 = 5$ olur. Sağ taraf $\frac{12}{5}$'dir.
2. $\frac{x}{2} + \frac{x}{2}$ ifadesi iki tane $\frac{x}{2}$ demektir, bu da $2 \cdot \frac{x}{2} = x$ eder.
:::

::: solution exr:sam-square-diff
Karşı örnek: $a = 3$, $b = 1$ için $(3 - 1)^2 = 4$ ve $9 - 1 = 8$ olur. Taraflar $a = 5$, $b = 0$ için (ikisi de $25$) ve $a = 2$, $b = 2$ için (ikisi de $0$) aynı değeri verir. Taraflar, $b = 0$ ya da $a = b$ olduğunda aynı değeri verir ve başka hiçbir durumda vermez.
:::

::: solution exr:sam-two-letters
$2(a + b) - a = 2a + 2b - a$ (açma) $= a + 2b$ (benzer terimleri toplama). $a = 3$, $b = 5$ için: $2 \cdot 8 - 3 = 13$ ve $3 + 10 = 13$.
:::

::: solution exr:sam-puzzle-share
$10, 11, 12$ için: $121 - 120 = 1$. $1, 2, 3$ için: $4 - 3 = 1$. İspat: sayılar $n - 1$, $n$ ve $n + 1$'dir. Dağılma özelliğini iki kez uygulamak $(n - 1)(n + 1) = n(n + 1) - 1(n + 1) = n^2 + n - n - 1 = n^2 - 1$ verir. Böylece her $n$ için $n^2 - (n - 1)(n + 1) = n^2 - n^2 + 1 = 1$ olur.
:::

::: solution exr:sam-check-chain
$x = 2$ için birinci satır $2 \cdot (-1) - 3 \cdot 1 = -5$ olur. İkinci satır $4 - 6 - 6 - 3 = -11$ olur. İlk adım yanlıştır: $-3(x - 1)$ ifadesi $-3x + 3$'tür, $-3x - 3$ değil. Doğru zincir $2x - 6 - 3x + 3 = -x - 3$'tür ve $x = 2$ için $-5$ verir.
:::

::: solution exr:sam-match-triangles
$n = 4$ için sırada $9$ kibrit vardır. İki ifade de $9$ verir: $12 - 3$ ve $8 + 1$. İspat: $3n - (n - 1) = 3n - n + 1$ (parantezin önündeki eksi iki işareti de değiştirir) $= 2n + 1$ (benzer terimleri toplama).
:::

::: solution exr:sam-any-two-values
$x = 2$ için: $2a + b = 2c + d$, yani $2e + f = 0$. $x = 5$ için: $5a + b = 5c + d$, yani $5e + f = 0$. Birinci eşitliği ikinciden çıkarın: $3e = 0$, yani $e = 0$. Sonra $2e + f = 0$ eşitliğinden $f = 0$ olur. Böylece $a = c$ ve $b = d$ olur, ifadeler de denktir.
:::

::: solution exr:sam-product-trick
$(a - b)^2 = (a - b)(a - b) = a(a - b) - b(a - b) = a^2 - ab - ab + b^2 = a^2 - 2ab + b^2$. Sonra $(a + b)^2 - (a - b)^2 = a^2 + 2ab + b^2 - a^2 + 2ab - b^2 = 4ab$. $a = 5$, $b = 2$ için: $49 - 9 = 40$ ve $4 \cdot 10 = 40$.
:::

::: solution exr:sam-three-values
$x = 0, 1, 2$ için $x(x - 1)(x - 2)$ çarpımının bir çarpanı sıfırdır, bu yüzden iki ifade de $2x + 1$ olur. $x = 3$ için değerler $7$ ve $7 + 6 = 13$ olur. İkinci ifade birinci dereceden değildir, çünkü çarpım $x \cdot x \cdot x$ içerir. Bu yüzden @prop:sam-two-values burada uygulanamaz. Son kısım için bir cevap: $2x + 1 + x(x - 1)(x - 2)(x - 3)(x - 4)$.
:::

::: solution exr:sam-rectangle
$x = 0$ için iki taraf da $6$'dır, bu yüzden başka bir değer deneyin. $x = 4$ için: $7 \cdot 6 = 42$ ve $16 + 6 = 22$. Kenarları $x + 3$ ve $x + 2$ olan bir dikdörtgenin alan modeli dört parçadan oluşur: $x^2$, $3x$, $2x$ ve $6$. Böylece $(x + 3)(x + 2) = x^2 + 5x + 6$ olur. İspat: $(x + 3)(x + 2) = x(x + 2) + 3(x + 2) = x^2 + 2x + 3x + 6 = x^2 + 5x + 6$. $x = 4$ için kontrol: $16 + 20 + 6 = 42$.
:::

::: solution exr:sam-only-zero
@prop:sam-square-of-sum gereğince $(a + b)^2 = a^2 + 2ab + b^2$ olur. Bu ifade, $2ab = 0$ olduğunda, yani $a = 0$ ya da $b = 0$ olduğunda $a^2 + b^2$ ifadesine eşittir. Bunlar @fig:sam-counter-table içindeki çerçeveli sütunlardır.
:::
