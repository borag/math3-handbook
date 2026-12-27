---
title: Çözümler
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/solutions.md
source_hash: "3da1e223"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dcfr-opening
1. $\sqrt2$'nin $x_1 = [2; 2, 2, \dots] = 1 + \sqrt2$ tam bölümü, $1 + \sqrt2$ sayısının kendisidir. Satırları $(1, 1)$ ve $(0, 1)$ olan matris $\sqrt2$'yi bu sayıya gönderir.
2. $(1, 5)$ ve $(0, 1)$ satırları $\xi + 5$ verir. $(0, 1)$ ve $(1, 0)$ satırları $1/\xi$ verir ve determinant $-1$'dir.
3. $P/Q$'nun $(-1)^{m-1} = PQ' - P'Q$ koşulunu sağlayan bir açılımı gerekir. İki açılımın uzunlukları arasındaki fark birdir, bu yüzden yalnız biri doğru işarete sahiptir.
:::

::: answer chk:dcfr-constant
1. Kuyruk, altın oranın kuyruğudur, bu yüzden $k(\xi) = 1/\sqrt5$.
2. Üst limit sonlu sayıda kısmi bölüme bağlı değildir, bu yüzden yine $k(\xi) = 1/\sqrt5$. $100$ elemanı bir tane iyi kesir verir, daha fazlasını vermez.
3. $2, 4, 6, \dots$ kısmi bölümleri sınırsızdır. @cor:dcfr-bounded gereğince sabit $0$'dır.
:::

::: answer chk:dcfr-spectrum
1. Birinci sayı $\varphi$'ye denktir, bu yüzden değer $\sqrt5$'tir. İkincisi $(2X - 1)^2 = 8$ denkleminin bir köküdür. Form $f(x, y) = 4x^2 - 4xy - 7y^2$ olur ve $D = 128$'dir. Bu form $(2, 1)$ noktasında $1$ değerini alır, bu yüzden $m(f) = 1$ ve $1/k(\xi) = \sqrt{128} = 11.31\ldots$ olur. $\sqrt2 + \frac12$ sayısı $\sqrt2$'ye denk değildir.
2. Sonsuz çoklukta $n$ için $a_{n+1} \geq 4$ ise bu $n$'ler için $x_{n+1} > 4$ olur ve $1/k(\xi) \geq 4$ bulunur.
3. $q_n/q_{n-1} < 3$ sınırı $a_n \leq 2$ koşulunu kullanır ve bu koşul yalnızca belli bir yerden sonra geçerlidir.
:::

::: answer chk:dcfr-markov
1. Bunlar şunlardır: $(1, 2, 5)$, çünkü $3\cdot2\cdot5 - 29 = 1$; sonra $(2, 29, 169)$, çünkü $3\cdot2\cdot29 - 5 = 169$; ve $(5, 29, 433)$, çünkü $3\cdot5\cdot29 - 2 = 433$.
2. Yol şudur: $(5, 29, 433)$, $(2, 5, 29)$, $(1, 2, 5)$, $(1, 1, 2)$, $(1, 1, 1)$.
3. $9 - \frac{4}{25} = \frac{221}{25}$ olduğundan sayı $\frac{\sqrt{221}}{5}$'tir. Bu, $2, 2, 1, 1$ periyodunun değeridir.
4. İspat, döngüdeki en büyük yüksekliği alır ve her iki komşunun daha alçakta olduğunu söyler. Yükseklikler eşit olabilseydi komşular için yalnızca daha yüksekte olmadıkları söylenebilirdi ve bir çelişki çıkmazdı.
:::

::: answer chk:dcfr-e
1. $2, 1, 2, 1, 1$ kısmi bölümleri $2$, $3$, $\frac83$, $\frac{11}{4}$, $\frac{19}{7}$ verir.
2. $g(x) = x(x-1)$ ile $g(0) = g(1) = 0$, $g'(0) = -1$, $g'(1) = 1$ ve $g'' = 2$ buluruz. Buna göre $Q = -z + 2$ ve $P = z + 2$ olur ve Padé yaklaşımı $\frac{2+z}{2-z}$'dir. $z = 1$ noktasında değeri $3$'tür, bu da $A_1$'e karşılık gelen yakınsayandır.
3. İspat yalnızca $q_je - p_j \to 0$ olduğunu gösterir. Sonsuz bir sürekli kesrin değeri irrasyoneldir, bu yüzden teorem $e$'nin irrasyonel olduğunu ispatlar.
:::

::: answer chk:dcfr-exponent
1. $\log a_{n+1} = 2\log(n+1)$ olur ve en az bir $c > 0$ için, büyük $n$'lerde $\log q_n \geq cn$ olur. Buna göre $\mu(\xi) = 2$. Kısmi bölümler sınırsızdır, bu yüzden $k(\xi) = 0$.
2. Değer $-\log(2.668\cdot10^{-7})/\log113 = 15.137/4.727 = 3.202$'dir.
3. $\log a_{n+1}/\log q_n = q_n\log2/\log q_n$ oranı $\infty$'a gider, bu yüzden $\mu(\xi) = \infty$.
:::

::: answer chk:dcfr-three-distances
1. Noktalar $0$, $0.6180$, $0.2361$, $0.8541$, $0.4721$'dir; sırasıyla $k = 0, 1, 2, 3, 4$ için. Buna göre $r = 2$ ve $s = 3$, ayrıca $\alpha = 0.2361$ ve $\beta = 0.1459$ olur. Uzunluğu $\alpha$ olan üç yay ve uzunluğu $\beta$ olan iki yay vardır. Burada $N = r + s$.
2. $r = 5$ ve $s = 8$ olur. $5 \leq 6 < 8$ olduğundan sonraki indis $6 + 5 - 8 = 3$'tür.
3. Cevap $n = 2$ ve $j = 1$'dir, çünkü $\max(5,\ 2 + 5) < 10 \leq 2 + 2\cdot5$.
:::

::: answer chk:dcfr-small
1. $\frac38 = [0; 2, 1, 2]$ olur ve her zaman $z(q) \geq 2$'dir, çünkü $a_n \geq 2$. Buna göre $z(8) = 2$. $q = 10$ için kesirler $\frac1{10} = [0; 10]$, $\frac3{10} = [0; 3, 3]$, $\frac7{10} = [0; 1, 2, 3]$ ve $\frac9{10} = [0; 1, 9]$'dur. Buna göre $z(10) = 3$.
2. $n = 3$ için $\frac{F_2}{F_3} = \frac12 = [0; 2]$ olur. $\frac{F_n}{F_{n+1}} = \frac{1}{1 + F_{n-1}/F_n}$ eşitliğinden $\frac{F_{n-1}}{F_n} = [0; 1, \dots, 1, 2]$ sonucunu bütün $n \geq 3$ için elde ederiz.
3. Bir $[0; a_1, a_2, \dots]$ sürekli kesri $a_1$ büyüyünce azalır, $a_2$ büyüyünce artar ve bu sırayla böyle sürer. Buna göre en küçük eleman $x = [0; 4, 1, 4, 1, \dots]$, en büyük eleman $y = [0; 1, 4, 1, 4, \dots]$'dir. $x = \frac{1+x}{5+4x}$ eşitliğinden $4x^2 + 4x - 1 = 0$ ve $x = \frac{\sqrt2-1}{2}$ elde ederiz. O hâlde $y = \frac{1}{1+x} = 2\sqrt2 - 2$.
:::

## Alıştırmalar

::: solution exr:dcfr-matrix-product
$$ \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 3 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 4 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 7 & 2 \\ 3 & 1 \end{pmatrix}\begin{pmatrix} 4 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 30 & 7 \\ 13 & 3 \end{pmatrix} . $$
Değer $\frac{30}{13}$'dur ve ondan önceki yakınsayan $\frac73$'dir. Determinant $90 - 91 = -1$'dir, yani her biri $-1$ olan üç determinantın çarpımıdır.
:::

::: solution exr:dcfr-root-three
$\sqrt3 = [1; 1, 2, 1, 2, \dots]$ olur. Periyot $1, 2$'dir ve @ex:dcfr-constants gereğince $1/k(\sqrt3) = \sqrt{12}$. Buna göre $k(\sqrt3) = \frac{1}{\sqrt{12}} = 0.2886\ldots$.
:::

::: solution exr:dcfr-neighbors
Yeni elemanlar $3\cdot1\cdot5 - 13 = 2$, $3\cdot1\cdot13 - 5 = 34$ ve $3\cdot5\cdot13 - 1 = 194$'tür. Buna göre komşular $(1, 2, 5)$, $(1, 13, 34)$ ve $(5, 13, 194)$ üçlüleridir.
:::

::: solution exr:dcfr-seven-points
$\{k\xi\}$ sayıları $k = 1, \dots, 6$ için $0.4142$, $0.8284$, $0.2426$, $0.6569$, $0.0711$, $0.4853$'tür. Buna göre $r = 5$ ve $s = 2$, ayrıca $\alpha = 0.0711$ ve $\beta = 0.1716$ olur. $r + s = N$ olduğundan iki uzunluk vardır: $7 - 5 = 2$ yayın uzunluğu $0.0711$, $7 - 2 = 5$ yayın uzunluğu $0.1716$'dır.
:::

::: solution exr:dcfr-hurwitz
$n \geq 0$ için $u_n = q_{n-1}/q_n$ koyalım; burada $u_0 = 0$'dır. $n \geq 1$ için yineleme bağıntısı $1/u_n = a_n + u_{n-1}$ verir. $x_n = a_n + 1/x_{n+1}$ ile şunu elde ederiz:
$$ S_{n-1} = x_n + u_{n-1} = \frac{1}{u_n} + \frac{1}{x_{n+1}}, \qquad S_n = x_{n+1} + u_n . $$
$S_{n-1}, S_n, S_{n+1}$ sayılarının hepsinin en çok $\sqrt5$ olduğunu varsayalım. O zaman $0 < \frac{1}{x_{n+1}} \leq \sqrt5 - \frac{1}{u_n}$ ve $0 < x_{n+1} \leq \sqrt5 - u_n$ olur. Bu iki eşitsizliğin çarpımı şudur:
$$ 1 \leq \Bigl(\sqrt5 - \frac{1}{u_n}\Bigr)(\sqrt5 - u_n) = 6 - \sqrt5\Bigl(u_n + \frac{1}{u_n}\Bigr) . $$
Buna göre $u_n + 1/u_n \leq \sqrt5$, yani $u_n^2 - \sqrt5u_n + 1 \leq 0$ olur. Bu polinomun kökleri $\frac{\sqrt5 \pm 1}{2}$'dir ve $u_n$ rasyoneldir, bu yüzden $u_n > \frac{\sqrt5-1}{2}$. Aynı akıl yürütme $S_n$ ve $S_{n+1}$ için $u_{n+1} > \frac{\sqrt5-1}{2}$ verir, bu yüzden $1/u_{n+1} < \frac{\sqrt5+1}{2}$. O zaman $a_{n+1} = 1/u_{n+1} - u_n < \frac{\sqrt5+1}{2} - \frac{\sqrt5-1}{2} = 1$ olur ve bu bir çelişkidir.

Demek ki sonsuz çoklukta $n$ için $S_n > \sqrt5$ ve $1/k(\xi) = \limsup S_n \geq \sqrt5$ olur.
:::

::: solution exr:dcfr-negative
Satırları $(-1, 0)$ ve $(0, 1)$ olan matrisin determinantı $-1$'dir ve bu matris $\xi$'yi $-\xi$'ye gönderir. $x_1 = [a_1; a_2, \dots]$ ve $x_2 = [a_2; a_3, \dots]$ olsun. O zaman şu elde edilir:
$$ -\xi = -a_0 - \frac{1}{x_1} = (-a_0 - 1) + \frac{x_1 - 1}{x_1} = (-a_0 - 1) + \cfrac{1}{1 + \cfrac{1}{x_1 - 1}} . $$
$a_1 \geq 2$ ise $x_1 - 1 = [a_1 - 1; a_2, \dots]$ ve $-\xi = [-a_0 - 1; 1, a_1 - 1, a_2, a_3, \dots]$ olur. $a_1 = 1$ ise $x_1 - 1 = 1/x_2$ ve $-\xi = [-a_0 - 1; 1 + a_2, a_3, \dots]$ olur. Her iki durumda da kuyruk, Serret teoreminin söylediği gibi, $\xi$'nin kuyruğudur.
:::

::: solution exr:dcfr-root-thirteen
$\xi = [3; 3, 3, \dots] = \frac{3+\sqrt{13}}{2}$ alalım. Periyot $3$'tür ve matrisin satırları $(3, 1)$ ve $(1, 0)$'dır. Buna göre $t = 3$, $s = 1$ ve $D = 9 + 4 = 13$. @prop:dcfr-period gereğince $1/k(\xi) = \sqrt{13}$.
:::

::: solution exr:dcfr-coprime
Bir $p$ asalının bir üçlünün iki elemanını böldüğünü varsayalım. Denklem gereğince $p$ üçüncü elemanın karesini böler, bu yüzden $p$ üçünü de böler. O zaman $p$ her komşunun bütün elemanlarını böler, çünkü yeni eleman $3xy - z$ biçimindedir. @thm:dcfr-markov-tree gereğince komşulardan oluşan bir yol $(1, 1, 1)$ üçlüsüne götürür. Buna göre $p$, $1$'i böler ve bu bir çelişkidir.
:::

::: solution exr:dcfr-edges
$n = 1$ için üçlüler $(1, 1, 2)$ ve $(2, 1, 5)$'tir. $(1, F_{2n-1}, F_{2n+1})$'in bir üçlü olduğunu varsayalım. Bunun ortadaki elemanı yeni olan komşusu $(1, F_{2n+1}, 3F_{2n+1} - F_{2n-1})$'dir. $F_{2n} = F_{2n+1} - F_{2n-1}$ olduğundan şu elde edilir:
$$ F_{2n+3} = F_{2n+2} + F_{2n+1} = 2F_{2n+1} + F_{2n} = 3F_{2n+1} - F_{2n-1} . $$
Pell sayıları için $P_{2n-1}$'in yerine $3\cdot2\cdot P_{2n+1} - P_{2n-1}$ koyun. $2P_{2n} = P_{2n+1} - P_{2n-1}$ olduğundan şu elde edilir:
$$ P_{2n+3} = 2P_{2n+2} + P_{2n+1} = 5P_{2n+1} + 2P_{2n} = 6P_{2n+1} - P_{2n-1} . $$
Demek ki her iki önerme de tümevarımla çıkar.
:::

::: solution exr:dcfr-first-integral
$J_k = \int_0^1x^ke^x\,dx$ olsun. O zaman $J_0 = e - 1$ ve kısmi integrasyonla $J_k = e - kJ_{k-1}$ olur. Buna göre $J_1 = 1$, $J_2 = e - 2$, $J_3 = 6 - 2e$ ve $J_4 = 9e - 24$. Dolayısıyla $A_1 = J_2 - J_1 = e - 3$ ve
$$ A_2 = \tfrac12(J_4 - 2J_3 + J_2) = \tfrac12(14e - 38) = 7e - 19 . $$
$A_2$'nin integrandı $(0, 1)$ içinde pozitiftir ve en çok $\frac12\cdot\frac{1}{16}e$'dir. Buna göre $0 < 7e - 19 \leq \frac{e}{32}$. Sol taraf $e > \frac{19}{7}$ verir. Sağ taraf $\frac{223}{32}e \leq 19$ verir, bu yüzden $e \leq \frac{608}{223} = 2.72645\ldots$.
:::

::: solution exr:dcfr-square
$\xi$ sayısı da irrasyoneldir. $0 < \nu < \mu(\xi)$ olsun. En sade biçimde yazılmış ve $0 < \lvert\xi - p/q\rvert < q^{-\nu} \leq 1$ koşulunu sağlayan sonsuz çoklukta $p/q$ vardır. Her $q$ için sonlu sayıda $p$ vardır, bu yüzden $q$ sınırsızdır. O zaman şu elde edilir:
$$ 0 < \Bigl\lvert\xi^2 - \frac{p^2}{q^2}\Bigr\rvert = \Bigl\lvert\xi - \frac pq\Bigr\rvert\,\Bigl\lvert\xi + \frac pq\Bigr\rvert < (2\lvert\xi\rvert + 1)\,(q^2)^{-\nu/2} . $$
Sol taraf $0$ değildir, çünkü $\xi^2$ irrasyoneldir. $p^2/q^2$ kesri en sade biçimdedir. Her $\nu' < \frac\nu2$ için, büyük $q$'larda sağ taraf $(q^2)^{-\nu'}$'nden küçüktür. Buna göre bütün $\nu < \mu(\xi)$ için $\mu(\xi^2) \geq \frac\nu2$ olur ve iddia budur.
:::

::: solution exr:dcfr-moebius
$\Delta = ad - bc$ ve $\eta = \frac{a\xi+b}{c\xi+d}$ koyalım. $\eta$ sayısı irrasyoneldir ve $\xi = \frac{d\eta-b}{-c\eta+a}$ olur; buradaki determinant da $\Delta$'dır. Bu yüzden $\mu(\eta) \geq \mu(\xi)$ olduğunu ispatlamak yeter, çünkü iki sayının yerlerini değiştirebiliriz.

$1 < \nu < \mu(\xi)$ olsun. En sade biçimde yazılmış ve $0 < \lvert\xi - p/q\rvert < q^{-\nu}$ koşulunu sağlayan sonsuz çoklukta $p/q$ vardır ve bunlar için $q \to \infty$ olur. $P = ap + bq$ ve $Q = cp + dq$ koyalım. O zaman $Q = q(c\xi + d) + c(p - q\xi)$ olur ve $\nu > 1$ olduğundan $p - q\xi \to 0$. Buna göre büyük $q$ için $\lvert Q\rvert \leq C_1q$ ve $C_2 > 0$ olmak üzere $\lvert Q\rvert \geq C_2q$ olur. Sabitler $\xi$'ye ve $a, b, c, d$ sayılarına bağlıdır. Bir hesap şunu verir:
$$ \eta - \frac PQ = \frac{(a\xi+b)Q - (c\xi+d)P}{(c\xi+d)Q} = \frac{\Delta(q\xi - p)}{(c\xi+d)Q} . $$
Buna göre $0 < \lvert\eta - P/Q\rvert \leq C_3q^{-\nu} \leq C_4\lvert Q\rvert^{-\nu}$. $Q'$, $P/Q$'nun en sade biçimindeki paydası olsun. O zaman $Q' \leq \lvert Q\rvert$ olur, bu yüzden hata en çok $C_4(Q')^{-\nu}$'dür. Hatalar $0$ değildir ve $0$'a gider, bu yüzden sonsuz çoklukta farklı kesir ortaya çıkar ve $\eta$ irrasyonel olduğundan $Q' \to \infty$ olur. $\nu' < \nu$ için, büyük $Q'$ değerlerinde $C_4(Q')^{-\nu} < (Q')^{-\nu'}$ olur. Buna göre $\mu(\eta) \geq \nu'$ ve dolayısıyla $\mu(\eta) \geq \mu(\xi)$.
:::

::: solution exr:dcfr-e-quotient
$C_n = B_n - A_n$ eşitliği bütün $n \geq 0$ için geçerlidir. $n \geq 1$ için $C_{n-1} = -A_n - B_{n-1}$ ve $C_{n-1} = B_{n-1} - A_{n-1}$ eşitliklerini toplayın. Bu, $2C_{n-1} = -A_n - A_{n-1}$ verir. Şimdi şunu elde ederiz:
$$ A_{n+1} = -B_n - C_n = A_n - 2B_n = A_n + 4nA_n - 2C_{n-1} = (4n+2)A_n + A_{n-1} . $$
$A_n$'nin integrandının işareti $(0, 1)$ içinde $(-1)^n$'dir. Bu yüzden $y_n = -A_n/A_{n-1}$, $n \geq 1$ için pozitiftir. Yineleme bağıntısını $A_n$'ye bölerek $\frac{1}{y_n} = 4n + 2 + y_{n+1}$ elde edin. Buna göre bütün $n \geq 1$ için $0 < y_n < 1$ olur ve $1/y_n$'nin tam kısmı $4n + 2$'dir. Dolayısıyla $y_1 = [0; 6, 10, 14, \dots]$. Son olarak $A_0 = e - 1$ ve $A_1 = e - 3$ olduğundan şu elde edilir:
$$ 2 + y_1 = 2 + \frac{3 - e}{e - 1} = \frac{e+1}{e-1} . $$
:::

::: solution exr:dcfr-third
$\xi$ ne $\varphi$'ye ne de $\sqrt2$'ye denk olsun. Sonsuz çoklukta $n$ için $a_n \geq 3$ ise $1/k(\xi) \geq 3$ olur. Aksi hâlde liste belli bir yerden sonra $1$ ve $2$'lerden oluşur ve @thm:dcfr-first-two ispatındaki gibi her ikisi de sonsuz kez geçer. Buna göre liste, sırayla gelen $1$ öbeklerinden ve $2$ öbeklerinden oluşur. Bir $2$'nin yerinde $S_n$ toplamı, $2$ ile $[0; \dots]$ biçimindeki iki sayının toplamıdır; her yan için bir sayı vardır. Bütün kestirimler büyük $n$ içindir, böylece geriye doğru liste yeterince uzun olur.

*Uzunluğu bir olan bir $2$ öbeği, sonsuz kez.* Bu yerde her iki yan da $[0; 1, \dots] > \frac12$'dir. Buna göre $S_n > 3$.

*Uzunluğu bir olan bir $1$ öbeği, sonsuz kez.* Yanındaki $2$'yi alın. Yanlardan biri $[0; 1, 2, \dots] > [0; 1, 2] = \frac23$'dir. Öbür yan en az $[0; 2, \dots] > \frac13$'dir. Buna göre $S_n > 3$.

Her iki durumda da $1/k(\xi) \geq 3$. Öbür durumlarda belli bir yerden sonraki bütün öbeklerin uzunluğu en az ikidir.

*Uzunluğu en az üç olan bir $1$ öbeği, sonsuz kez.* Yanındaki $2$'yi alın. Yanlardan biri, $1 < w < 2$ olmak üzere $[0; 1, 1, w]$'dir. Bu, $\frac{w+1}{2w+1} > \frac35$'tür. Öbür yan $[0; 2, v]$'dir; burada $v = [2; \dots] > 2$ ya da $v = [1; 1, w'] > \frac32$'tür. Bu yüzden öbür yan $\frac{1}{2 + 2/3} = \frac38$'ten büyüktür ve $S_n > 2 + \frac35 + \frac38 = 2.975$.

*Uzunluğu en az üç olan bir $2$ öbeği, sonsuz kez.* Bu öbeğin, bir $1$ öbeğinin yanındaki $2$'sini alın. $1$'in olduğu yanda $[0; 1, 1, w]$ vardır; burada $w = [1; \dots] < 2$ ya da $w = [2; 2, \dots] < \frac52$'dir. Bu yüzden bu yan $\frac{5/2 + 1}{5 + 1} = \frac{7}{12}$'den büyüktür. Öbür yan $[0; 2, 2, \dots] > [0; 2, 2] = \frac25$'dir. Buna göre $S_n > 2 + \frac{7}{12} + \frac25 = 2.983\ldots$.

Son durumda belli bir yerden sonraki bütün öbeklerin uzunluğu ikidir. O zaman $\xi$, $[\overline{2; 2, 1, 1}]$'e denktir ve @ex:dcfr-constants gereğince $1/k(\xi) = \sqrt{221}/5 = 2.9732\ldots$ olur. $\sqrt5$ ve $\sqrt8$ dışındaki bütün öbür değerler en az $2.975$'tir.
:::

::: solution exr:dcfr-uncountable
$r_1 < r_2 < \dots$ pozitif tam sayılar olsun. $\xi$ için $a_0 = 0$ olsun ve sonra $2, 2$ blokları gelsin; bu blokları önce $r_1$, sonra $r_2$, sonra $r_3$ tane $1$ elemanı ayırsın ve bu böyle sürsün. Farklı diziler farklı sayılar verir ve pozitif tam sayılardan oluşan sayılamaz çoklukta artan dizi vardır.

Bir $1$'in yerinde $S_n < 1 + 1 + 1 = 3$ olur. Bir $2$'nin yerinde yanlardan biri, bir $2$ ve ardından gelen uzun bir $1$ öbeğidir; öbür yan uzun bir $1$ öbeğidir. Öbeklerin uzunlukları $\infty$'a gider, bu yüzden iki yan şu sayılara gider:
$$ [0; 2, 1, 1, 1, \dots] = \frac{1}{2 + 1/\varphi} = \frac{1}{1 + \varphi} = \frac{1}{\varphi^2} \qquad\text{ve}\qquad [0; 1, 1, 1, \dots] = \frac1\varphi . $$
Toplamları $1$'dir, çünkü $\varphi + 1 = \varphi^2$. Buna göre $2$ elemanlarının yerleri boyunca $S_n \to 3$ olur. Dolayısıyla $\limsup S_n = 3$ ve $k(\xi) = \frac13$.
:::

::: solution exr:dcfr-prime-power
$m$ sayısı bir üçlüde geçer. En büyük eleman değilse ağaçta aşağı inin. Alttaki komşu en büyük elemanı değiştirir, bu yüzden $m$'yi yine içerir ve sonlu sayıda adımdan sonra $m$ en büyük eleman olur. Demek ki en az bir üçlü vardır.

@exr:dcfr-coprime gereğince bir üçlünün elemanlarının ikişer ikişer ortak böleni yoktur. $p = 2$ olsun ve $(a, b, m)$, en büyük elemanı $m$ olan bir üçlü olsun. O zaman $a$ ve $b$ tektir, bu yüzden $a^2 + b^2 \equiv 2 \pmod 4$. Ama $m$, $a^2 + b^2 = m(3ab - m)$ sayısını böler. Buna göre $m = 2$ ve $a = b = 1$.

Şimdi $p$ tek olsun ve $(a, b, m)$ ile $(a', b', m)$, en büyük elemanı $m$ olan iki üçlü olsun. $a, b, a', b'$ elemanlarının hiçbiri $p$ ile bölünmez. $a^2 = 3abm - m^2 - b^2$ ve $a'^2 = 3a'b'm - m^2 - b'^2$ eşitliklerini $a^2b'^2 - a'^2b^2$ ifadesinde yerine koyun. Bu şunu verir:
$$ (ab' - a'b)(ab' + a'b - 3mbb') = m^2(b^2 - b'^2) . $$
$a'$ ile $b'$'nün yerlerini değiştirirsek şunu elde ederiz:
$$ (aa' - bb')(aa' + bb' - 3mba') = m^2(b^2 - a'^2) . $$
$p$'nin ne $ab' - a'b$'yi ne de $aa' - bb'$'nü böldüğünü varsayalım. $p$ her iki sağ tarafı ve $m$'yi böldüğünden $ab' + a'b$ ve $aa' + bb'$ sayılarını böler. O zaman $b(a'^2 - b'^2) = a'(ab' + a'b) - b'(aa' + bb')$ sayısı $p$ ile bölünür, bu yüzden $p$, $a'^2 - b'^2$ sayısını böler. $p$ ayrıca $a'^2 + b'^2 = m(3a'b' - m)$ sayısını böler. Buna göre $p$, $2a'^2$ sayısını böler ve bu bir çelişkidir.

Demek ki $p$ iki farktan birini böler. $ab' - a'b$ farkını böldüğünü varsayalım. O zaman $ab' + a'b$ toplamını bölmez, çünkü aksi hâlde $2ab'$ sayısını böler. Dolayısıyla $m^2 = p^{2n}$, $ab' - a'b$ farkını böler. Her iki çarpım da $1$ ile $m^2$ arasındadır, bu yüzden farkın mutlak değeri $m^2$'den küçüktür. Fark $0$'dır ve $ab' = a'b$ olur. $a, b$'nin ortak böleni olmadığından ve $a', b'$ sayılarının da ortak böleni olmadığından $a = a'$ ve $b = b'$ olur. $p$, $aa' - bb'$ farkını bölerse aynı akıl yürütme $a = b'$ ve $b = a'$ verir. Her iki durumda da üçlüler sıra farkıyla eşittir. Zhang, [@zhang2007] çalışmasında elemanter bir ispat verdi.
:::

::: solution exr:dcfr-table
Tablonun ilk satırları şöyledir.

| $d$ | $\sqrt d$'nin periyodu | $D$ | $\min s_i$ | $1/k(\sqrt d)$ |
| --- | --- | --- | --- | --- |
| $2$ | $2$ | $8$ | $1$ | $2.8284$ |
| $3$ | $1, 2$ | $12$ | $1$ | $3.4641$ |
| $5$ | $4$ | $20$ | $1$ | $4.4721$ |
| $6$ | $2, 4$ | $96$ | $2$ | $4.8990$ |
| $7$ | $1, 1, 1, 4$ | $252$ | $3$ | $5.2915$ |
| $8$ | $1, 4$ | $32$ | $1$ | $5.6569$ |

$43$ değerin hepsi, $d \leq 50$ için, $1/k(\sqrt d) = 2\sqrt d$ ile uyuşur ve `examples/T8/spectrum` paketi bunları test eder. İspat için kökü $\sqrt d$ ve diskriminantı $4d$ olan $f(x, y) = x^2 - dy^2$ formunu alın; bu diskriminant bir kare değildir. Formun katsayıları tam sayıdır ve form $(0, 0)$ dışındaki tam sayı noktalarında $0$ değildir. $f(1, 0) = 1$ olduğundan $m(f) = 1$ olur. @prop:dcfr-form gereğince $k(\sqrt d) = \frac{1}{\sqrt{4d}}$.
:::

::: solution exr:dcfr-lean
Denklem $z(3xy - z) = x^2 + y^2$ verir, bu yüzden yeni eleman pozitiftir. En az $y$ olsaydı $(z - y)(3xy - z - y) \geq 0$ olurdu. Bu, $x^2 + 2y^2 \geq 3xy^2 \geq 3y^2$ demektir ve $x < y$ ile çelişir.

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

example (x y z : ℤ) (hx : 0 < x) (hxy : x < y) (hyz : y < z)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 3 * x * y * z) :
    x ^ 2 + y ^ 2 + (3 * x * y - z) ^ 2 = 3 * x * y * (3 * x * y - z) ∧
      0 < 3 * x * y - z ∧ 3 * x * y - z < y := by
  have hy : 0 < y := hx.trans hxy
  have hz : 0 < z := hy.trans hyz
  have hprod : z * (3 * x * y - z) = x ^ 2 + y ^ 2 := by linarith [h]
  refine ⟨by linarith [h], ?_, ?_⟩
  · have hpos : 0 < z * (3 * x * y - z) := by
      rw [hprod]
      positivity
    exact (mul_pos_iff_of_pos_left hz).1 hpos
  · by_contra hle
    have h1 : 0 ≤ (z - y) * (3 * x * y - z - y) :=
      mul_nonneg (by linarith) (by linarith)
    have h2 : x ^ 2 < y ^ 2 := by nlinarith
    have h3 : 0 ≤ (x - 1) * y ^ 2 := mul_nonneg (by linarith) (sq_nonneg y)
    nlinarith
```
:::
