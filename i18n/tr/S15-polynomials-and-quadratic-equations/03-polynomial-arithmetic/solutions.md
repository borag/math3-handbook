---
title: Çözümler
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/solutions.md
source_hash: "3c88d4e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:poly-monomials
1. $-x^4$, derecesi 4 olan bir tek terimlidir. $\frac{x}{5} = \frac{1}{5}x$, derecesi 1 olan bir tek terimlidir. $\sqrt{3}\,x^2$, derecesi 2 olan bir tek terimlidir. $\frac{5}{x} = 5x^{-1}$ bir tek terimli değildir, $x^2 - 1$ ise iki tek terimlinin toplamıdır.
2. $7x^2y^5$ ifadesinin derecesi $2 + 5 = 7$'dir, $-y$ ifadesinin derecesi ise 1'dir.
3. $\left(-3x^2\right)\left(4x^5\right) = -12x^7$, $\left(2x^3\right)^3 = 8x^9$ ve $\frac{15x^6}{5x^2} = 3x^4$.
4. $6x^3 - 2x^3 + x^3 = 5x^3$. $6x^3 + 2x^2$ toplamının daha kısa bir biçimi yoktur, çünkü bu tek terimliler benzer değildir.
:::

::: answer chk:poly-polynomials
1. $4 - x + 3x^2 - 2x^2 + x = x^2 + 4$. Derece 2, baş katsayı 1 ve sabit terim 4'tür.
2. $\frac{x^2 - 4}{2} = \frac{1}{2}x^2 - 2$ bir polinomdur. $\frac{2}{x^2 - 4}$ bir polinom değildir, çünkü harf paydadadır.
3. $k \ne 1$ olan her $k$ için. $k = 1$ için polinom $3x - 2$ olur ve bu birinci derecedendir.
4. $p(0) = 5$, $p(2) = 8 - 4 + 5 = 9$ ve $p(-1) = -1 + 2 + 5 = 6$.
:::

::: answer chk:poly-adding
1. Toplam $4x^3 + x^2 - 3$'tür. Fark $4x^3 - x + 2 - x^2 - x + 5 = 4x^3 - x^2 - 2x + 7$'dir.
2. Eksi işareti $2x^2 - x + 1$ ifadesinin üç terimini de değiştirmelidir: $x^2 - 3x - 2x^2 + x - 1 = -x^2 - 2x - 1$.
3. 0'dan 5'e kadar herhangi bir derece ya da $p + q = 0$. Baş katsayılar toplamı 0 etmedikçe derece 5'tir.
4. $q = (x + 4) - \left(3x^2 - x\right) = -3x^2 + 2x + 4$.
:::

::: answer chk:poly-multiplying
1. $-4x^3 + 12x^2 - 8x$ ve $2x^2 + 6x - 5x - 15 = 2x^2 + x - 15$.
2. Altı hücre $x^3$, $x^2$, $-x^2$, $-x$, $2x$ ve $2$'dir. Çarpım $x^3 + x + 2$'dir.
3. Derece $3 + 2 = 5$, baş katsayı $2 \cdot 3 = 6$ ve sabit terim $(-1) \cdot 5 = -5$'tir.
4. Evet: $(x - 1)(x + 1) = x^2 + x - x - 1 = x^2 - 1$.
:::

::: answer chk:poly-place-value
1. $4x^3 + 0x^2 + 2x + 7 = 4x^3 + 2x + 7$.
2. $(x + 4)(x + 5) = x^2 + 9x + 20$. $x = 10$ için: $14 \cdot 15 = 100 + 90 + 20 = 210$.
3. $x = 1$ için: $(-1) \cdot 7 = -7$ ve $1 - 8 = -7$. $x = -1$ için: $(-3) \cdot 3 = -9$ ve $-1 - 8 = -9$. İki kontrol de tutar.
4. Rakamları toplamı 21'dir ve 21'in 9'a bölümünden kalan 3'tür. Yani 123 456 sayısının 9'a bölümünden kalan 3'tür.
:::

## Alıştırmalar

::: solution exr:poly-classify
(a) Derecesi 3, baş katsayısı 5 olan bir polinom. (b) $\frac{1}{4}x + 1$, derecesi 1 ve baş katsayısı $\frac{1}{4}$ olan bir polinomdur. (c) Polinom değil: $\frac{4}{x} = 4x^{-1}$. (d) Polinom değil: $2^x$ ifadesinde harf üs olarak kullanılmıştır. (e) Derecesi 2, baş katsayısı $\sqrt{5}$ olan bir polinom. (f) $(x + 1) - x = 1$, derecesi 0 ve baş katsayısı 1 olan bir polinomdur.
:::

::: solution exr:poly-standard
(a) $x^2 - 6x + 7$: derece 2, baş katsayı 1, sabit terim 7.

(b) $-x^4 + 5$: derece 4, baş katsayı $-1$, sabit terim 5.

(c) $x^2 - 6x + 9$: derece 2, baş katsayı 1, sabit terim 9.

(d) $2x^3 - 3x^3 + x = -x^3 + x$: derece 3, baş katsayı $-1$, sabit terim 0.
:::

::: solution exr:poly-values
$p(0) = -3$, $p(1) = 2 - 1 + 4 - 3 = 2$, $p(-1) = -2 - 1 - 4 - 3 = -10$, $p(2) = 16 - 4 + 8 - 3 = 17$ ve $p\!\left(\frac{1}{2}\right) = \frac{1}{4} - \frac{1}{4} + 2 - 3 = -1$. İç içe biçim $\left((2x - 1)x + 4\right)x - 3$'tür. $x = 2$ için: $2 \cdot 2 - 1 = 3$, sonra $3 \cdot 2 + 4 = 10$, sonra $10 \cdot 2 - 3 = 17$.
:::

::: solution exr:poly-add-subtract
$p + q = 4x^2 + 2x - 5$. $p - q = 3x^2 - 2x + 1 - x^2 - 4x + 6 = 2x^2 - 6x + 7$. $q - p = -(p - q) = -2x^2 + 6x - 7$. $2p - 3q = 6x^2 - 4x + 2 - 3x^2 - 12x + 18 = 3x^2 - 16x + 20$.
:::

::: solution exr:poly-multiply
(a) $-6x^4 + 3x^3 - 15x^2$.

(b) $x^2 - 2x + 7x - 14 = x^2 + 5x - 14$.

(c) $8x^2 - 4x - 6x + 3 = 8x^2 - 10x + 3$.

(d) Dokuz hücre $x^4 + x^3 - x^2 - 3x^3 - 3x^2 + 3x + 2x^2 + 2x - 2 = x^4 - 2x^3 - 2x^2 + 5x - 2$ verir.

(e) $x^5 + 3x^3 - x^3 - 3x + 2x^2 + 6 = x^5 + 2x^3 + 2x^2 - 3x + 6$.
:::

::: solution exr:poly-degree-quick
@prop:poly-degree-product ile ve bir çarpımın sabit teriminin sabit terimlerin çarpımı olduğunu kullanarak:

(a) derece 3, baş katsayı 6, sabit terim $-5$.

(b) derece 10, baş katsayı 1, sabit terim 1.

(c) $(1 - x)^3$ ifadesinin derecesi 3 ve baş katsayısı $(-1)^3 = -1$'dir. Bu yüzden çarpımın derecesi 5, baş katsayısı $-2$ ve sabit terimi $1 \cdot 3 = 3$'tür.

(d) derece 4, baş katsayı 1, sabit terim 0.
:::

::: solution exr:poly-box
(a) Tabanın kenarları $40 - 2x$ ve $25 - 2x$, yükseklik $x$'tir. Önce $(40 - 2x)(25 - 2x) = 1000 - 80x - 50x + 4x^2 = 4x^2 - 130x + 1000$. Sonra $V = x\left(4x^2 - 130x + 1000\right) = 4x^3 - 130x^2 + 1000x$.

(b) Bütün uzunluklar pozitif olmalıdır: $x > 0$ ve $25 - 2x > 0$. Yani $0 < x < 12.5$.

(c) $V(2) = 1512$, $V(4) = 2176$, $V(5) = 2250$, $V(6) = 2184$ ve $V(8) = 1728$. Bu kesimler içinde en büyük kutuyu $x = 5$ verir, hacmi $2250$ cm³'tür.
:::

::: solution exr:poly-frame
Çerçeveyle birlikte fotoğraf $x + 6$ cm genişliğinde ve $x + 2 + 3 = x + 5$ cm yüksekliğindedir. Çerçevenin alanı
$$ (x + 6)(x + 5) - x(x + 2) = x^2 + 11x + 30 - x^2 - 2x = 9x + 30 \text{ cm}^2. $$
Derece 1'dir. İki alan da baş katsayısı 1 olan ikinci dereceden ifadelerdir, bu yüzden $x^2$ terimleri birbirini götürür (@prop:poly-degree-sum).
:::

::: solution exr:poly-error
(a) İkinci çarpım bir bütün olarak çıkarılmalıdır: $-(x^2 - x - 6) = -x^2 + x + 6$. Doğru sonuç $2x^2 - 7x - 4 - x^2 + x + 6 = x^2 - 6x + 2$'dir.

(b) $\left(3x^2\right)^2 = 9x^4$ ve $2x \cdot 4x = 8x^2$. Doğru sonuç $9x^4 + 8x^2$'dir.

(c) Toplam $6$'dır, yani derecesi 0'dır. 1 ve $-1$ baş katsayılarının toplamı 0 eder.
:::

::: solution exr:poly-compare
(a) $(x + 3)(ax + b) = ax^2 + (3a + b)x + 3b$. Katsayıları karşılaştırırız: $a = 2$, $3b = -3$ ve $3a + b = 5$. Yani $a = 2$ ve $b = -1$ olur ve üçüncü denklem de sağlanır: $6 - 1 = 5$. $c$ sayısı görünmez.

(b) $(x - 1)\left(x^2 + ax + b\right) = x^3 + (a - 1)x^2 + (b - a)x - b$. Katsayıları $x^3 + c$ ile karşılaştırırız: $a - 1 = 0$, $b - a = 0$ ve $-b = c$. Yani $a = 1$, $b = 1$ ve $c = -1$.
:::

::: solution exr:poly-three
(a) $(x + 1)(x + 2) = x^2 + 3x + 2$ ve $\left(x^2 + 3x + 2\right)(x + 3) = x^3 + 6x^2 + 11x + 6$.

(b) Dört çarpanlı bir çarpımda $x^2$'yi, iki çarpandan $x$'i, öteki ikisinden sayıyı alınca elde ederiz. Öteki iki çarpanın sayıları çarpılır. Yani katsayı, 1, 2, 3, 4 sayılarından ikisinin çarpımlarının toplamıdır: $1 \cdot 2 + 1 \cdot 3 + 1 \cdot 4 + 2 \cdot 3 + 2 \cdot 4 + 3 \cdot 4 = 35$.
:::

::: solution exr:poly-mental
$(2x + 7)(3x + 8) = 6x^2 + 37x + 56$. $x = 10$ için eldeleri aktarırız: $6x^2 + 42x + 6$, sonra $10x^2 + 2x + 6$. Yani $27 \cdot 38 = 1026$. Dokuz sağlaması: 27'nin 9'a bölümünden kalan 0'dır, bu yüzden çarpımın kalanı da 0 olmalıdır ve $1 + 0 + 2 + 6 = 9$ sayısının kalanı 0'dır.

$\left(x^2 + 3\right)\left(x^2 + 7\right) = x^4 + 10x^2 + 21$. Eldeleri aktarırız: $x^4 + 10x^2 + 2x + 1$, sonra $x^4 + x^3 + 0x^2 + 2x + 1$. Yani $103 \cdot 107 = 11\,021$. Dokuz sağlaması: $4 \cdot 8 = 32$ sayısının kalanı 5'tir ve $1 + 1 + 0 + 2 + 1 = 5$.
:::

::: solution exr:poly-check
(a) $x = 1$ ($4 \cdot 7 = 28$) ve $x = -1$ ($2 \cdot 13 = 26$) için yapılan kontroller tutar. Açılım doğrudur: ızgara $x^3 - 3x^2 + 9x + 3x^2 - 9x + 27 = x^3 + 27$ verir.

(b) $x = 1$ için: $1$ ve $3$. Yani yanlıştır. Doğru çarpım $4x^2 - 4x + 1$'dir.

(c) $x = 1$ (iki taraf da 0) ve $x = 2$ ($1 \cdot 4 \cdot (-1) = -4$ ve $8 - 8 - 10 + 6 = -4$) için yapılan kontroller tutar. Açılım doğrudur: $(x^2 + x - 2)(x - 3) = x^3 - 2x^2 - 5x + 6$.
:::

::: solution exr:poly-degree-question
$4 \ne 2$ olduğu için @prop:poly-degree-sum gereği $p + q$ ve $p - q$ polinomlarının derecesi 4'tür. @prop:poly-degree-product gereği $pq$ polinomunun derecesi $4 + 2 = 6$, $p^2 = pp$ polinomunun derecesi $4 + 4 = 8$'dir. Başka durum yoktur.
:::

::: hint exr:poly-equal-quadratic
$d = p - q$ polinomuna bakın. Her sayıda değeri 0'dır. $d \ne 0$ ise derecesi 0, 1 ya da 2'dir (@prop:poly-degree-sum). Her durumda $d$'nin en çok iki sayıda 0 değerini aldığını gösterin. Böylece $d = 0$ olur ve bütün katsayıları 0'dır.
:::

::: hint exr:poly-four-consecutive
(a) Sonuçlar 25, 121 ve 361'dir. (b) İki tarafı da açın. Solda önce $n(n + 3) = n^2 + 3n$ ve $(n + 1)(n + 2) = n^2 + 3n + 2$ çarpımlarını yapın. İki taraf da $n^4 + 6n^3 + 11n^2 + 6n + 1$ olur.
:::

::: hint exr:poly-eleven
(a) $10 = 11 - 1$. $10^k - (-1)^k$ ifadesine bakın ve $10^{k+1} - (-1)^{k+1} = 10\left(10^k - (-1)^k\right) + 11 \cdot (-1)^k$ yazın. (b) $N = p(10)$ ve dönüşümlü toplam $p(-1)$'dir, bu yüzden $N - p(-1)$, $a_k\left(10^k - (-1)^k\right)$ terimlerinin toplamıdır. (c) $2 - 8 + 0 - 8 + 1 - 9 = -22$ sayısı 11'e bölünür, yani 918 082 sayısı 11'e bölünür. Gerçekten $918\,082 = 11 \cdot 83\,462$.
:::

::: hint exr:poly-coefficient
Seçilen terimlerin üsleri toplamı 2 olduğunda bir çarpım $x^2$ verir. Kare için: $x^2 \cdot 1$, $1 \cdot x^2$ ve $x \cdot x$, yani katsayı 3'tür. Küp için: bir çarpan $x^2$, öteki ikisi 1 verir (3 yol) ya da iki çarpan $x$, üçüncüsü 1 verir (3 yol). Katsayı 6'dır.
:::

::: hint exr:poly-zero-product
$pq = pr$ eşitliğinden $pq - pr = 0$ elde ederiz, yani $p(q - r) = 0$. $p \ne 0$ olduğu için @cor:poly-product-nonzero gereği $q - r = 0$ olur.
:::

::: hint exr:poly-even-coefficients
(a) Katsayıların toplamı $p(1) = 2^4 = 16$'dır. (b) Çift kuvvetlerin katsayıları toplamına $E$, tek kuvvetlerin katsayıları toplamına $O$ deyin. O zaman $p(1) = E + O$ ve $p(-1) = E - O$ olur. Burada $p(-1) = 6^4 = 1296$ olduğundan $E = \frac{16 + 1296}{2} = 656$'dır.
:::
