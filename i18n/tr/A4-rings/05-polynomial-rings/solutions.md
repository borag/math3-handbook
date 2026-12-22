---
title: Çözümler
source: content/A4-rings/05-polynomial-rings/solutions.md
source_hash: "80ac88b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pring-polynomials
1. $\mathbb{Z}[x]$ içinde çarpım $2 + 9x + 7x^2 + 12x^3$ olur ve derecesi $3$'tür. $(\mathbb{Z}/6)[x]$ içinde çarpım $2 + 3x + x^2$ olur ve derecesi $2$'dir, çünkü $12 = 0$ ve $9 = 3$. $(\mathbb{Z}/3)[x]$ içinde çarpım $2 + x^2$ olur ve derecesi $2$'dir.
2. $1 + 3x$ tersinir elemandır: $(\mathbb{Z}/9)[x]$ içinde $(1 + 3x)(1 - 3x) = 1 - 9x^2 = 1$.
3. $x^2 - 2$ çekirdektedir, çünkü $(\sqrt 2)^2 - 2 = 0$. $x - 2$ çekirdekte değildir, çünkü $\sqrt 2 - 2 \neq 0$.
:::

::: answer chk:pring-division
1. $x^3 + 2x + 5 = (x - 2)(x^2 + 2x + 6) + 17$. Kalan $f(2) = 8 + 4 + 5 = 17$'dir, @prop:pring-factor-theorem de bunu söyler.
2. $3x^3 + x = 3x(x^2 + 1) - 2x = 3x(x^2 + 1) + 2x$, bu yüzden $q = 3x$ ve $r = 2x$.
3. Kökler $2$, $4$, $8$ ve $10$'dur, çünkü $4$, $16$, $64$ ve $100$ sayılarının hepsi $12$ modülünde $4$'tür. Sonra $x^2 - 4 = (x - 2)(x - 10) = (x - 4)(x - 8)$, çünkü $(\mathbb{Z}/12)[x]$ içinde iki çarpım da $x^2 - 12x + 20 = x^2 + 8$ ve $x^2 - 12x + 32 = x^2 + 8$ olur ve $8 = -4$.
:::

::: answer chk:pring-several
1. $(x + y)^3 - (x - y)^3 = 6x^2 y + 2y^3$, toplam derecesi $3$.
2. $10$ tane vardır: $x^3, y^3, z^3$, altı tek terimli $x^2 y, x^2 z, y^2 x, y^2 z, z^2 x, z^2 y$ ve $xyz$.
3. $x^2 + xy = x(x + y)$, $(x, y)$ içindedir. $1 + xy$ içinde değildir, çünkü $(x, y)$ içindeki her elemanın sabit terimi $0$'dır.
:::

::: answer chk:pring-content
1. $15x^3 - 25x + 10 = 5(3x^3 - 5x + 2)$ ve $-8x^2 - 12 = -4(2x^2 + 3)$.
2. $9$ ile çarpın: $6x^2 + 4x - 18 = 2(3x^2 + 2x - 9)$. Böylece $\tfrac23 x^2 + \tfrac49 x - 2 = \tfrac29 (3x^2 + 2x - 9)$.
3. $\mathbb{Q}[x]$ içinde sıfırdan farklı her polinom ilkeldir, çünkü $2$ tersinir elemandır. $\mathbb{Z}[x]$ içinde ilkel değildir, çünkü içeriği $2$'dir.
:::

::: answer chk:pring-gauss-lemma
1. İçerikler $2$ ve $5$'tir, bu yüzden @prop:pring-content-product gereğince çarpımın içeriği $10$'dur.
2. $8x^2 + 2x - 3$ polinomunun kökleri $\tfrac12$ ve $-\tfrac34$'tür, bu yüzden $\tfrac14(8x^2 + 2x - 3) = (2x - 1)(x + \tfrac34)$. $\tfrac14$'ü yok etmek için ikinci çarpanı $4$ ile çarpın: $8x^2 + 2x - 3 = (2x - 1)(4x + 3)$.
3. $\mathbb{Z}[x]$ içinde $3x + 6 = 3(x + 2)$ olur ve iki çarpan da tersinir eleman değildir, bu yüzden indirgenemez değildir. $\mathbb{Q}[x]$ içinde derecesi $1$'dir, bu yüzden indirgenemezdir.
:::

::: answer chk:pring-ufd
1. $6x^2 - 6 = 2 \cdot 3 \cdot (x - 1)(x + 1)$.
2. $3$ indirgenemezdir (@prop:pring-irreducibles içindeki 1. tür), $3x + 1$ de öyledir (2. tür). $3x = 3 \cdot x$ ve $3x + 3 = 3(x + 1)$ indirgenemez değildir.
3. $\mathbb{Q}[x]$ üzerinde $y$ değişkenli bir polinom olarak $x - y$ polinomunun katsayıları $x$ ve $-1$'dir, bu yüzden ilkeldir. Derecesi $1$'dir, bu yüzden $\mathbb{Q}(x)$ üzerinde indirgenemezdir. @prop:pring-irreducible-over-fraction-field gereğince $\mathbb{Q}[x][y]$ içinde de indirgenemezdir.
:::

::: answer chk:pring-rational-roots
1. Adaylar $\pm 1$ ve $\pm \tfrac12$'dir. $2x^3 + x^2 - 2x - 1 = (2x + 1)(x^2 - 1)$ olduğundan kökler $1$, $-1$ ve $-\tfrac12$'dir.
2. Polinom monik olduğundan rasyonel kök, $1$'i bölen bir tam sayıdır. $1$ ve $-1$ noktalarındaki değerler $3$ ve $-1$'dir, bu yüzden rasyonel kök yoktur.
3. $\sqrt[3]{5}$, monik $x^3 - 5$ polinomunun köküdür. Rasyonel bir kök, $5$'i bölen bir tam sayı olurdu ve $\pm 1$, $\pm 5$ sayılarının hiçbirinin küpü $5$ değildir.
:::

## Alıştırmalar

::: solution exr:pring-degree-z6
1. $(2x + 1)(3x + 2) = 6x^2 + 7x + 2 = x + 2$, derecesi $1 < 1 + 1$. $(3x^2 + 1)(2x + 3) = 6x^3 + 9x^2 + 2x + 3 = 3x^2 + 2x + 3$, derecesi $2 < 2 + 1$.
2. $(2x)(3x) = 6x^2 = 0$. Ayrıca $(2x + 2)(3x + 3) = 6(x + 1)^2 = 0$.
3. $\deg fg = \deg f + \deg g$ formülü, baş katsayıların çarpımının sıfırdan farklı olmasını ister, yani bir tamlık bölgesi gerekir. $\mathbb{Z}/6$ içinde $2 \cdot 3 = 0$.
:::

::: solution exr:pring-divide-monic
1. $x^5 - 3x^3 + 2x + 7 = (x^2 + 2x - 1)(x^3 - 2x^2 + 2x - 6) + 16x + 1$. Çarpım $x^5 - 3x^3 - 14x + 6$ olur ve $16x + 1$ eklenince bölünen elde edilir.
2. $(\mathbb{Z}/5)[x]$ içinde $x^4 + 1 = (x^2 + 2)(x^2 + 3)$ olur ve kalan $0$'dır. Yani $x^4 + 1$, $\mathbb{F}_5$ üzerinde kökü olmadığı hâlde indirgenebilirdir: Fermat'nın küçük teoremi gereğince $a \neq 0$ olan her $a$ için $a^4 = 1$, bu yüzden $a^4 + 1 = 2$ ve $0^4 + 1 = 1$.
:::

::: solution exr:pring-content-compute
1. $18x^4 - 12x^2 + 30 = 6(3x^4 - 2x^2 + 5)$. $-14x^3 + 21x - 35 = -7(2x^3 - 3x + 5)$, işaret ilkel kısmın baş katsayısı pozitif olacak şekilde seçilmiştir. $20x^3 - 30x^2 + 45x = 5(4x^3 - 6x^2 + 9x)$.
2. $12$ ile çarpın: $9x^2 - 6x + 10$ bulunur ve bu ilkeldir. Böylece $\tfrac34 x^2 - \tfrac12 x + \tfrac56 = \tfrac1{12}(9x^2 - 6x + 10)$.
:::

::: solution exr:pring-rational-roots-find
$2x^4 - x^3 - 8x^2 + x + 6$ için adaylar $\pm 1, \pm 2, \pm 3, \pm 6, \pm \tfrac12, \pm \tfrac32$'dir. Kökler $1$, $-1$, $2$ ve $-\tfrac32$'dir ve
$$ 2x^4 - x^3 - 8x^2 + x + 6 = (x - 1)(x + 1)(x - 2)(2x + 3) . $$
$3x^3 - x^2 + 3x - 1$ için adaylar $\pm 1, \pm \tfrac13$'tür ve tek kök $\tfrac13$'tür. Gruplandırma $3x^3 - x^2 + 3x - 1 = (3x - 1)(x^2 + 1)$ verir. $x^2 + 1$ çarpanı, rasyonel kökü olmayan ve derecesi $2$ olan ilkel bir polinomdur, bu yüzden indirgenemezdir. Bütün çarpanlar ya derecesi $1$ olan ilkel polinomlardır ya da $\mathbb{Q}$ üzerinde indirgenemezdir, bu yüzden @prop:pring-irreducibles gereğince iki çarpanlara ayırma da indirgenemez elemanlara yapılmıştır.
:::

::: solution exr:pring-units-z4
1. $(1 + 2x)^2 = 1 + 4x + 4x^2 = 1$, bu yüzden $1 + 2x$ kendisinin tersidir.
2. $f = a_0 + n$ yazın, burada $n = a_1 x + a_2 x^2$. $n^2$'nin bütün katsayıları $4$'ün katıdır, bu yüzden $n^2 = 0$. $a_0^2 = 1$ olduğundan $f = a_0(1 + m)$ olur, burada $m = a_0 n$ ve $m^2 = 0$. Sonra $(1 + m)(1 - m) = 1$, bu yüzden $f$ tersinir elemandır. Böyle $2 \cdot 2 \cdot 2 = 8$ polinom vardır.
3. @prop:pring-units, $R$'nin tamlık bölgesi olduğunu varsayar ve $\mathbb{Z}/4$ tamlık bölgesi değildir, çünkü $2 \cdot 2 = 0$.
:::

::: solution exr:pring-roots-z15
1. Kökler $1$, $4$, $11$ ve $14$'tür, çünkü $1$, $16$, $121$ ve $196$ sayılarının hepsi $15$ modülünde $1$'dir. Sonra $x^2 - 1 = (x - 1)(x - 14) = (x - 4)(x - 11)$, çünkü $(\mathbb{Z}/15)[x]$ içinde $x^2 - 15x + 44 = x^2 - 1$.
2. $15 \mid a^2 - 1$ ancak ve ancak $3 \mid a^2 - 1$ ve $5 \mid a^2 - 1$ ise, yani $a \equiv \pm 1 \pmod 3$ ve $a \equiv \pm 1 \pmod 5$ ise geçerlidir. Dört işaret seçimi dört kökü verir: $1$ sayısı $(1, 1)$, $4$ sayısı $(1, -1)$, $11$ sayısı $(-1, 1)$ ve $14$ sayısı $(-1, -1)$'dir.
3. $\mathbb{Z}/15$ tamlık bölgesi değildir, çünkü $3 \cdot 5 = 0$.
:::

::: solution exr:pring-content-product
1. $fg = 36x^3 + 78x^2 + 54x + 12$ ve içeriği $6 = 2 \cdot 3 = \operatorname{cont}(f) \operatorname{cont}(g)$.
2. @prop:pring-content-product gereğince $\operatorname{cont}(f) \operatorname{cont}(g) \sim \operatorname{cont}(fg)$ ve bu bir tersinir elemandır. Tersinir bir elemanın böleni de tersinir olduğundan iki içerik de tersinirdir.
3. $p$ bir asal olsun, $m = \deg g$ olsun ve $i$, $p \nmid a_i$ olan en küçük indeks olsun. $fg$ içinde $x^{i + m}$'in katsayısı $\sum_k a_k b_{i + m - k}$'dir. $k < i$ olan terimler $p$ ile bölünür, $k > i$ olan terimler $0$'dır, çünkü $j > m$ için $b_j = 0$, ve $k = i$ terimi $a_i b_m = a_i$'dir. Böylece $p$ bu katsayıyı bölmez.
:::

::: solution exr:pring-x4-plus-1
1. Polinom monik olduğundan rasyonel kök $\pm 1$ olur ve $(\pm 1)^4 + 1 = 2$.
2. 1\. madde gereğince derecesi $1$ ya da $3$ olan çarpan yoktur. $\mathbb{Q}[x]$ içinde $x^4 + 1 = GH$ ve iki çarpanın derecesi $2$ olsaydı, @prop:pring-irreducible-over-fraction-field önermesinin 1. maddesi $\mathbb{Z}[x]$ içinde $\deg g = \deg h = 2$ olan $x^4 + 1 = gh$ verirdi. Baş katsayıların çarpımı $1$'dir, bu yüzden ikisi de $1$ ya da ikisi de $-1$'dir. İkinci durumda $g$ ve $h$ yerine $-g$ ve $-h$ alın.
3. O zaman $bd = 1$, $a + c = 0$, $b + d + ac = 0$ ve $ad + bc = 0$. Böylece $b = d = \pm 1$, $c = -a$ ve $a^2 = b + d = \pm 2$. Hiçbir tam sayının karesi $2$ ya da $-2$ değildir. Bu yüzden $x^4 + 1$, $\mathbb{Q}[x]$ içinde indirgenemezdir ve ilkel olduğundan $\mathbb{Z}[x]$ içinde de indirgenemezdir.
:::

::: solution exr:pring-two-x
1. $2g + xh$ elemanının sabit terimi $2g(0)$'dır ve bu çifttir. Tersine, $f$'nin sabit terimi $2c$ ise $f = 2c + x \cdot \tfrac{f - 2c}{x}$ olur ve $\tfrac{f - 2c}{x}$, $\mathbb{Z}[x]$ içindedir.
2. $(2, x) = (d)$ olsun. O zaman $d \mid 2$, bu yüzden $\deg d = 0$ ve $d \in \{\pm 1, \pm 2\}$. $d = \pm 1$ ise $1 \in (2, x)$ olur ve bu 1. maddeyle çelişir. $d = \pm 2$ ise $2 \mid x$ olur ve bu yanlıştır.
3. $f \mapsto f(0) \bmod 2$ dönüşümü $\mathbb{Z}[x]$'ten $\mathbb{F}_2$'ye giden örten bir homomorfizmadır ve 1. madde gereğince çekirdeği $(2, x)$'tir. @thm:rquo-first-isomorphism gereğince $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ bir cisimdir, bu yüzden $(2, x)$ maksimal idealdir (@thm:rquo-prime-maximal).
:::

::: solution exr:pring-evaluation-kernel
1. Monik $x - 3$ ile bölün: $f = (x - 3)q + f(3)$. Böylece $f(3) = 0$ ancak ve ancak $x - 3$, $f$'yi bölüyorsa geçerlidir ve çekirdek $(x - 3)$'tür. Görüntü $\mathbb{Z}$'dir ve cisim değildir.
2. $x^2 + 1$ ile bölün: $f = (x^2 + 1)q + a + bx$, burada $a, b \in \mathbb{Z}$, ve $f(i) = a + bi$. Bu, ancak ve ancak $a = b = 0$ ise $0$'dır, bu yüzden çekirdek $(x^2 + 1)$'dir. Görüntü $\mathbb{Z}[i]$'dir ve $2$'nin tersi olmadığından cisim değildir.
3. $x^2 - 2$ ile bölün: $f(\sqrt 2) = a + b\sqrt 2$, burada $a, b \in \mathbb{Q}$. $b \neq 0$ ise $\sqrt 2 = -a/b$ rasyonel olurdu ve bu yanlıştır. Böylece $f(\sqrt 2) = 0$ ancak ve ancak $a = b = 0$ ise geçerlidir ve çekirdek $(x^2 - 2)$'dir. $x^2 - 2$, $\mathbb{Q}$ üzerinde indirgenemez olduğundan görüntü $\{a + b\sqrt 2\}$ bir cisimdir, bu yüzden çekirdek maksimaldir (@cor:ufd-polynomial-field).
:::

::: solution exr:pring-gauss-proof
$fg$ içinde $x^{i + j}$'in katsayısı $\sum_k a_k b_{i + j - k}$'dir. $k < i$ için $p \mid a_k$. $k > i$ için $i + j - k$ indeksi $j$'den küçüktür, bu yüzden $p \mid b_{i + j - k}$. Geriye kalan terim $a_i b_j$'dir ve $p$ asal olduğundan Öklid lemması gereğince $p \nmid a_i b_j$. Böylece $p$ toplamı bölmez. İspat, $p$'nin asal eleman olduğu özelliğini kullanır. @sec:pring-gauss-lemma kısmındaki ispat aynı özelliği, $\mathbb{Z}/(p)$'nin tamlık bölgesi olması biçiminde kullanır. Yukarıdaki argüman, baş terimler yerine en düşük terimlerle okunan, $(\mathbb{Z}/(p))[x]$'in tamlık bölgesi olduğunun ispatıdır.
:::

::: solution exr:pring-ufd-proof
1. Gauss lemması üç yerde devreye girer. @prop:pring-content-product, asal bir sabitin $\mathbb{Z}[x]$ içinde asal olduğunu gösterir. @lem:pring-divides-primitive, $\mathbb{Q}[x]$ içindeki bir bölmeyi $\mathbb{Z}[x]$ içine indirir. @prop:pring-irreducible-over-fraction-field, $\mathbb{Z}[x]$ içindeki derecesi pozitif olan indirgenemez elemanları $\mathbb{Q}[x]$ içindekilerle eşler. Çarpanlara ayırmanın varlığı yalnızca dereceyi ve içeriği kullanır.
2. $R = F[x]$ üzerinde $y$ değişkenli bir polinom olarak $y^2 - x^3$ monik, dolayısıyla ilkeldir. $y$ bakımından derecesi $2$'dir, bu yüzden $K = F(x)$ üzerinde yalnızca $K$ içinde bir $r$ kökü varsa indirgenebilirdir. @cor:pring-rational-roots gereğince $r \in F[x]$ ve $r^2 = x^3$ eşitliği $2 \deg r = 3$ verir ve bu olanaksızdır. Böylece $y^2 - x^3$, $K$ üzerinde indirgenemezdir ve @prop:pring-irreducible-over-fraction-field gereğince $F[x][y]$ içinde de indirgenemezdir.
3. $x^3 y - x y^3 = xy(x^2 - y^2) = x \cdot y \cdot (x - y)(x + y)$. Her çarpanın toplam derecesi $1$'dir, bu yüzden bir çarpanlara ayırmada bir çarpanın toplam derecesi $0$'dır, yani sıfırdan farklı bir sabittir ve bu tersinir elemandır. Böylece her çarpan indirgenemezdir.
:::

::: solution exr:pring-pid-field
1. $f \mapsto f(0)$ dönüşümü $R[x]$'ten $R$'ye giden örten bir homomorfizmadır. Monik $x$ ile bölme $f = xq + f(0)$ verir, bu yüzden çekirdeği $(x)$'tir ve @thm:rquo-first-isomorphism gereğince $R[x]/(x) \cong R$.
2. $R$ tamlık bölgesi olduğundan $(x)$ asal idealdir (@thm:rquo-prime-maximal), bu yüzden $x$ asal elemandır (@prop:ufd-prime-ideal), dolayısıyla indirgenemezdir. Bir PID'de @prop:ufd-pid-irreducible-maximal, $(x)$'in maksimal olduğunu söyler. Böylece $R \cong R[x]/(x)$ bir cisimdir.
3. $R$ cisim ise @cor:ufd-polynomial-field gereğince $R[x]$ bir PID'dir. 2. madde karşıtını verir.
4. $(a, x)$ idealini alın. $(a, x) = (d)$ olsun. O zaman $d \mid a$, bu yüzden $\deg d = 0$ ve $d \in R$. Ayrıca $d \mid x$, bu yüzden $x = d h$ olur ve baş katsayıları karşılaştırmak $d$'nin tersinir olduğunu gösterir. Böylece $1 \in (a, x)$ olur; $1 = ag + xh$ yazılabilir. Sabit terimler $1 = a g(0)$ verir, bu yüzden $a$ tersinirdir ve bu $a$'nın seçimiyle çelişir.
:::

::: solution exr:pring-nilpotent-units
1. $a^N = 0$ olsun. O zaman $(1 + a)(1 - a + a^2 - \cdots + (-a)^{N - 1}) = 1 - (-a)^N = 1$.
2. Değişmeli bir halkada nilpotent elemanların toplamı nilpotenttir: $u^s = 0$ ve $v^t = 0$ ise binom teoremiyle $(u + v)^{s + t}$ açılımındaki her terim $u^s$ ya da $v^t$ içerir. Böylece $h = a_1 x + \dots + a_n x^n$, $R[x]$ içinde nilpotenttir. Sonra $f = a_0(1 + a_0^{-1} h)$ olur ve $a_0^{-1} h$ nilpotent olduğundan 1. madde gereğince $f$ tersinirdir.
3. $fg = 1$ olan $g = b_0 + \dots + b_m x^m$ alın ve $n \geq 1$ olsun. Sabit terimler $a_0 b_0 = 1$ verir. $0 \leq r \leq m$ için $fg$ içinde $x^{n + m - r}$'nin katsayısı $0$'dır, çünkü $n + m - r \geq n \geq 1$:
$$ a_n b_{m - r} + a_{n - 1} b_{m - r + 1} + \dots + a_{n - r} b_m = 0 , $$
burada $k < 0$ için $a_k = 0$. $a_n^r$ ile çarpın. Tümevarımla $s < r$ olan her $a_n^r b_{m - s}$ terimi $a_n^{r - s - 1} (a_n^{s + 1} b_{m - s}) = 0$ olur. Böylece $a_n^{r + 1} b_{m - r} = 0$. $r = m$ için bu $a_n^{m + 1} b_0 = 0$ olur ve $b_0$ tersinir olduğundan $a_n^{m + 1} = 0$. Sonra $f - a_n x^n$, bir tersinir eleman artı bir nilpotent eleman olduğundan tersinirdir ve derecesi $n$'den küçüktür. $n$ üzerinden tümevarımla katsayıları $a_1, \dots, a_{n - 1}$ nilpotenttir.
4. $\mathbb{Z}/4$ içinde tersinir elemanlar $1$ ve $3$, nilpotent elemanlar $0$ ve $2$'dir. Bu, @exr:pring-units-z4 içindeki tersinir elemanları verir.
:::

::: solution exr:pring-gauss-art42
1. $\mathbb{Q}[x]$ içinde $f$ ve $g$ monik olsun ve $fg \in \mathbb{Z}[x]$ olsun. $c, d \in \mathbb{Q}$ ve $\mathbb{Z}[x]$ içinde ilkel $f_1$, $g_1$ için $f = c f_1$ ve $g = d g_1$ yazın (@prop:pring-content-fraction). O zaman $fg = cd \, f_1 g_1$ olur ve @thm:pring-gauss-lemma gereğince $f_1 g_1$ ilkeldir. Ayrıca $fg$ monik olduğundan ilkeldir. @prop:pring-content-fraction içindeki teklik $cd = \pm 1$ verir. $\alpha$ ve $\beta$, $f_1$ ve $g_1$'in baş katsayıları olsun. O zaman $c \alpha = 1$ ve $d \beta = 1$, bu yüzden $\alpha \beta = \pm 1$. İkisi de bu durumda $\pm 1$'dir, yani $c = \pm 1$ ve $d = \pm 1$, ve $f = \pm f_1$ ile $g = \pm g_1$, $\mathbb{Z}[x]$ içindedir.
2. $f$, $\mathbb{Z}[x]$ içinde monik olsun ve $\mathbb{Q}[x]$ içinde $f = GH$ olsun. $G$'yi baş katsayısına bölün ve $H$'yi onunla çarpın, böylece $G$ ve $H$ monik olsun. Gauss'un ifadesi $G, H \in \mathbb{Z}[x]$ verir. Bu, monik $f$ için @prop:pring-irreducible-over-fraction-field önermesinin 1. maddesidir ve 2. madde metindeki gibi bundan çıkar. Monik olmayan ilkel bir $f$ için Gauss'un ifadesi doğrudan uygulanmaz ve içerik gerekir.
3. Kısaca, Gauss bir paydayı bölen bir $p$ asalını ve her çarpanın paydalarındaki $p$'nin en yüksek kuvvetlerini alır. Sonra paydası bu iki kuvvetin çarpımını koruyan bir çarpım katsayısı bulur. Paydalar yok edildikten sonra bu, @exr:pring-gauss-proof içindeki en küçük indeks argümanıdır.
:::

::: solution exr:pring-lagrange
1. Gauss, bir $a$ kökü için denkliği $x - a$ ile böler ve diğer her $b$ kökünün bölüm polinomunun da kökü olduğunu gösterir, çünkü $(b - a) q(b) \equiv 0$ ve $p \nmid b - a$ olduğundan $p \mid q(b)$. Bu, @thm:pring-roots teoreminin $\mathbb{F}_p$ tamlık bölgesi için denkliklerle yazılmış ispatıdır.
2. @eq:pring-fermat-product eşitliğini $x$'e bölün: $\mathbb{F}_p[x]$ içinde $x^{p - 1} - 1 = \prod_{a \neq 0} (x - a)$. Sabit terimler $-1 = (-1)^{p - 1} (p - 1)!$ verir. $p$ tek sayı ise $(-1)^{p - 1} = 1$, bu yüzden $(p - 1)! \equiv -1 \pmod p$. $p = 2$ için $1! = 1 \equiv -1 \pmod 2$.
3. $x^2 - 1$ polinomunun $8$ modülünde $1, 3, 5, 7$ olmak üzere dört kökü ve $15$ modülünde $1, 4, 11, 14$ olmak üzere dört kökü vardır. Bozulan adım sadeleştirmedir: $8$ modülünde $(3 - 1)(3 + 1) = 8 \equiv 0$ olur ama $2$ ve $4$'ün hiçbiri $0$ değildir.
:::

::: solution exr:pring-content-compute-go
1. `New` ile ve rastgele katsayılarla çiftleri oluşturun, `Mul` ile çarpın ve çarpımın `Content` değerini iki içeriğin çarpımıyla karşılaştırın. Paketin `TestGaussLemma` testi bunu yapar ve kontrol her durumda tutar.
2. Her $N$ için 200 000 polinomluk bir çalıştırmada ilkel polinomların oranı $N = 10$ için yaklaşık $0.958$, $N = 100$ için $0.963$ ve $N = 1000$ için $0.964$ çıktı. Küçük $N$ için katsayılar daha sık küçüktür ve ortak bir çarpanı paylaşır, $N$ büyüdükçe oran limite yaklaşır.
3. Kökler $k = 1, \dots, 8$ için $\tfrac{k + 1}{k}$'dir, yani $\tfrac98, \tfrac87, \dots, \tfrac32, 2$. Burada $a_0 = 9!$ sayısının $160$ pozitif böleni, $a_8 = 8!$ sayısının $96$ pozitif böleni vardır, bu yüzden arama en çok $2 \cdot 160 \cdot 96 = 30\,720$ kesiri dener ve en büyük ortak bölen testinden sonra daha azını dener.
:::
