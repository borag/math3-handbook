---
title: Çözümler
source: content/A4-rings/01-rings-ideals/solutions.md
source_hash: "b1e509ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rng-rings
1. Tek sayılar bir halka değildir: $1 + 1 = 2$ tek sayı değildir. $a * b = 0$ ile verilen tam sayılar da bir halka değildir: bir birim eleman $e$ olsaydı her $a$ için $a = e * a = 0$ olurdu.
2. Dağılma özellikleri ve @prop:rng-basic-rules ile $(a - b)(a + b) = a^2 + ab - ba - b^2$ olur. $ab = ba$ olduğu için $ab - ba$ terimleri birbirini götürür.
3. Madde 3'ten $(-2)(-3) = 2 \cdot 3 = 6 = 0$ bulunur. Doğrudan hesaplarsak $-2 = 4$ ve $-3 = 3$ olur, $4 \cdot 3 = 12 = 0$.
:::

::: answer chk:rng-examples
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$ ve $(1 + \sqrt{2})^2 = 3 + 2\sqrt{2}$.
2. $ij = k$ ve $ji = -k$ olduğu için $(1 + i)(1 + j) = 1 + i + j + k$ ve $(1 + j)(1 + i) = 1 + i + j - k$.
3. $\{1, 2\} + \{2, 3\} = \{1, 3\}$ ve $\{1, 2\}\{2, 3\} = \{2\}$. $A + A = \emptyset$ özelliğini kullanarak her iki tarafa $\{1, 2\}$ ekleyin: $X = \{3\} + \{1, 2\} = \{1, 2, 3\}$.
4. $A = E_{12}$ ve $B = E_{11}$ alın: @eq:rng-matrix-units ile $AB = 0$ ve $BA = E_{12} \neq 0$.
:::

::: answer chk:rng-units
1. Tersinir elemanlar $1, 2, 4, 7, 8, 11, 13, 14$'tür. Burada $2^{-1} = 8$, $7^{-1} = 13$ ve $1, 4, 11, 14$ kendi terslerine eşittir. Sıfır bölenler $3, 5, 6, 9, 10, 12$'dir.
2. $17 = 3 \cdot 5 + 2$ ve $5 = 2 \cdot 2 + 1$. Böylece $1 = 5 - 2 \cdot 2 = 5 - 2(17 - 3 \cdot 5) = 7 \cdot 5 - 2 \cdot 17$ ve $5^{-1} = 7$. Gerçekten $35 = 2 \cdot 17 + 1$.
3. $\mathbb{Z}/8$ içinde nilpotent elemanlar $0, 2, 4, 6$, idempotent elemanlar $0, 1$'dir. $\mathbb{Z}/10$ içinde tek nilpotent eleman $0$'dır, idempotent elemanlar $0, 1, 5, 6$'dır.
4. $(1, 1)$ birim elemandır, dolayısıyla tersinirdir. $(2, 1)$ tersinir değildir, çünkü $2$, $\mathbb{Z}$ içinde tersinir değildir. $(2, 0)$ bir sıfır bölendir: $(2, 0)(0, 1) = (0, 0)$.
:::

::: answer chk:rng-subrings
1. İlk küme bir alt halkadır: $1$'i içerir, farklara göre kapalıdır ve $(a + 2bi)(c + 2di) = (ac - 4bd) + 2(ad + bc)i$. İkinci küme $1$'i içermez, dolayısıyla bir alt halka değildir.
2. Hayır. $0$'ı içermez ve $I_2 + I_2$'nin determinantı $4$'tür.
3. Evet. $I_2$'yi içerir, farklara göre kapalıdır ve $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} \begin{bmatrix} c & d \\ 0 & c \end{bmatrix} = \begin{bmatrix} ac & ad + bc \\ 0 & ac \end{bmatrix}$. Bu çarpım iki çarpanda simetriktir, dolayısıyla alt halka değişmelidir.
4. $qi = -b + ai + dj - ck$ ve $iq = -b + ai - dj + ck$. Bunlar ancak ve ancak $c = d = 0$ ise eşittir.
:::

::: answer chk:rng-homomorphisms
1. $a \mapsto 2a$ bir halka homomorfizması değildir: $1$'i $2$'ye gönderir. $3$, $6$'yı böldüğü için $\mathbb{Z}/6 \to \mathbb{Z}/3$ indirgemesi iyi tanımlıdır ve bir halka homomorfizmasıdır.
2. Çekirdek sabit terimi $0$ olan polinomların idealidir, görüntü ise $\mathbb{Z}$'dir.
3. Hayır. $\mathbb{Z}/6$ içinde $6 \cdot 1 = 0$ olduğundan, $1$'in görüntüsü $\mathbb{Z}$ içinde $6 \cdot 1 = 0$ eşitliğini sağlamak zorunda kalırdı.
4. @ex:rng-homomorphisms içindeki hesap, $2$ yerine $3$ ile de çalışır, çünkü $\mathbb{Z}/5$ içinde $3^2 = 9 = -1$.
:::

::: answer chk:rng-ideals
1. $\{0, 3, 6, 9\} = (3)$ bir idealdir. $\{0, 4, 8, 1\}$ ideal değildir: tersinir eleman $1$'i içerir ama bütün halka değildir.
2. $6\mathbb{Z} + 15\mathbb{Z} = 3\mathbb{Z}$, $6\mathbb{Z} \cap 15\mathbb{Z} = 30\mathbb{Z}$ ve $(6\mathbb{Z})(15\mathbb{Z}) = 90\mathbb{Z}$.
3. Hayır. $2x$ ve $-2x + 1$ polinomları kümededir ama toplamları $1$ kümede değildir.
4. $(1) = \mathbb{Z}/18$ idealinin $18$, $(2)$ idealinin $9$, $(3)$ idealinin $6$, $(6)$ idealinin $3$, $(9)$ idealinin $2$ ve $(18) = 0$ idealinin $1$ elemanı vardır.
:::

::: answer chk:rng-simple
1. $\mathbb{Z}/7$ ve $\mathbb{R}$, yani cisimler. $\mathbb{Z}/8$ içinde $(2)$ ideali vardır ve $\mathbb{Z}[i]$ içinde $(2)$ ideali vardır.
2. İkisi için de hayır. Bir $\mathbb{R} \to \mathbb{Z}$ homomorfizması $\tfrac12$'yi $2y = 1$ olan bir tam sayı $y$'ye gönderirdi. Bir $\mathbb{Z}/5 \to \mathbb{Z}/10$ homomorfizması $0 = 5 \cdot 1$'i $5 \cdot 1 = 5 \neq 0$'a gönderirdi.
3. $E_{11} \cdot E_{11} \cdot E_{11} + E_{21} E_{11} E_{12} = E_{11} + E_{22} = I_2$.
:::

## Alıştırmalar

::: solution exr:rng-z18
1. Tersinir elemanlar $18$ ile aralarında asal olan sayılardır: $1, 5, 7, 11, 13, 17$. Tersleri $1^{-1} = 1$, $5^{-1} = 11$, $7^{-1} = 13$ ve $17^{-1} = 17$'dir, çünkü $55 = 3 \cdot 18 + 1$, $91 = 5 \cdot 18 + 1$ ve $17 = -1$.
2. Sıfır bölenler sıfırdan farklı diğer elemanlardır: $2, 4, 8, 10, 14, 16$ (her biri için $a \cdot 9 = 0$); $3, 15$ (her biri için $a \cdot 6 = 0$); $6, 12$ (her biri için $a \cdot 3 = 0$); ve $9$ ($9 \cdot 2 = 0$). Böylece $11 = 18 - 1 - \varphi(18)$ sıfır bölen vardır.
3. Nilpotent elemanlar $6$'nın katlarıdır: $0, 6, 12$. İdempotent elemanlar $0, 1, 9, 10$'dur, çünkü $81 = 4 \cdot 18 + 9$ ve $100 = 5 \cdot 18 + 10$.
:::

::: solution exr:rng-subring-sets
1. Evet. $1$'i içerir ve @sec:rng-examples içindeki formülle, rasyonel $a, b, c, d$ için farklara ve çarpımlara göre kapalıdır.
2. Evet. $1 = 1/1$'i içerir. $b$ ve $d$ tek sayılar olmak üzere $a/b$ ve $c/d$ için fark $(ad - bc)/(bd)$ ve çarpım $ac/(bd)$ olur; ikisinin de paydası olan $bd$ tek sayıdır.
3. Hayır. $1$ sabitini içermez. Bu bir idealdir, $(x)$ idealidir.
4. Evet. $1$'i içerir ve $(f - g)'(0) = 0$ ile $(fg)'(0) = f'(0)g(0) + f(0)g'(0) = 0$.
5. Evet. $I_2$'yi içerir, farklara göre kapalıdır ve böyle iki matrisin çarpımı $\begin{bmatrix} aa' + 4bc' & 2(ab' + bd') \\ 2(ca' + dc') & 4cb' + dd' \end{bmatrix}$'dir.
:::

::: solution exr:rng-kernel-product
Her koordinat bir indirgemedir, toplamlara ve çarpımlara uyar ve $\varphi(1) = (1, 1)$. Dolayısıyla $\varphi$ bir halka homomorfizmasıdır. Çekirdek, $6$'ya ve $4$'e bölünen tam sayılar kümesidir, yani $\operatorname{lcm}(4, 6)\mathbb{Z} = 12\mathbb{Z}$. Toplamsal gruplar arasında bir dönüşüm olarak $\varphi$, $12\mathbb{Z}$'nin her yan kümesini tek bir elemana götürür; bu yüzden A3'e göre görüntüsü $12$ elemanlıdır. Hedef $24$ elemanlıdır, dolayısıyla $\varphi$ örten değildir. Örneğin $(1, 0)$ görüntüde değildir, çünkü $a \equiv 1 \pmod 6$ ise $a$ tek sayı, $a \equiv 0 \pmod 4$ ise $a$ çift sayıdır.
:::

::: solution exr:rng-square-of-sum
$A = E_{12}$ ve $B = E_{21}$ alın. O zaman $A^2 = B^2 = 0$ ve $AB = E_{11}$, dolayısıyla $A^2 + 2AB + B^2 = 2E_{11}$. Ama $A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $(A + B)^2 = I_2$. Her halkada $(a + b)^2 = a^2 + ab + ba + b^2$ olur, bu yüzden $(a + b)^2 = a^2 + 2ab + b^2$ eşitliği ancak ve ancak $ab + ba = ab + ab$, yani $ba = ab$ ise doğrudur.
:::

::: solution exr:rng-nilpotents-zn
1. $\mathbb{Z}/n$ içinde $a^m = 0$ ise her $p_i$, $a^m$'yi böler, dolayısıyla Öklid lemması (@thm:euclid-lemma) gereğince $a$'yı böler. $p_i$ farklı asallar olduğundan çarpımları $a$'yı böler. Tersine, $p_1 \cdots p_r$ sayısı $a$'yı bölüyorsa ve $e$ en büyük $e_i$ ise, her $i$ için $p_i^{e_i}$ sayısı $a^e$'yi böler, dolayısıyla $n$, $a^e$'yi böler.
2. $0, 1, \dots, n - 1$ arasındaki $p_1 \cdots p_r$ katlarının sayısı $n/(p_1 \cdots p_r)$'dir. $12$, $36$ ve $72$ için asalların çarpımı $6$'dır ve sayılar $2$, $6$ ve $12$'dir.
3. Madde 1'den $a^e = 0$ çıkar. $n \geq p_i^{e_i} \geq 2^{e_i}$ olduğundan her $e_i$ en çok $\log_2 n \leq n$'dir. Bu yüzden @alg:rng-classify algoritmasının 5. adımı $a^n$'yi test edebilir.
:::

::: solution exr:rng-complement-idempotent
1. $(1 - e)^2 = 1 - 2e + e^2 = 1 - 2e + e = 1 - e$ ve $e(1 - e) = e - e^2 = 0$, aynı biçimde $(1 - e)e = 0$.
2. $\mathbb{Z}/12$ içinde: $0 \leftrightarrow 1$ ve $4 \leftrightarrow 9$, çünkü $1 - 4 = -3 = 9$. $\mathbb{Z}/36$ içinde: $0 \leftrightarrow 1$ ve $9 \leftrightarrow 28$. $\mathbb{Z}/72$ içinde: $0 \leftrightarrow 1$ ve $9 \leftrightarrow 64$.
3. Dönüşüm toplamlara ve çarpımlara uyar, çünkü $e^2 = e$ ve değişmelilik ile $(ab)e = (ae)(be)$ olur, aynısı $1 - e$ için de geçerlidir. $ae = 0$ ve $a(1 - e) = 0$ ise $a = ae + a(1 - e) = 0$ olur, dolayısıyla dönüşüm birebirdir. Aynı zamanda örtendir: $(xe, y(1 - e))$, $xe + y(1 - e)$'nin görüntüsüdür. Yani $R \cong Re \times R(1 - e)$. $\mathbb{Z}/12$ ve $e = 4$ için bu, $\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$ verir.
:::

::: solution exr:rng-gaussian-units
1. Eşlenik alma çarpımlara uyduğu ve $\mathbb{C}$ değişmeli olduğu için $N(zw) = zw\overline{zw} = z\bar z w \bar w = N(z)N(w)$.
2. $zw = 1$ ise $N(z)N(w) = N(1) = 1$ olur ve $N(z)$, $N(w)$ pozitif tam sayılar olduğundan $N(z) = 1$. Tersine, $N(z) = 1$ ise $z\bar z = 1$ ve $\bar z \in \mathbb{Z}[i]$.
3. Tam sayı $a, b$ için $a^2 + b^2 = 1$ ise $(a, b) = (\pm 1, 0)$ veya $(0, \pm 1)$ olur. Dolayısıyla tersinir elemanlar $\pm 1$ ve $\pm i$'dir. $i$'nin kuvvetleri $i, -1, -i, 1$'dir, yani grup, $i$ tarafından üretilen ve mertebesi $4$ olan devirli bir gruptur.
:::

::: solution exr:rng-finite-domain
$a \neq 0$ olsun. $ax = ay$ ise $a(x - y) = 0$ olur ve $R$'de sıfır bölen olmadığı için $x - y = 0$. Yani $x \mapsto ax$ birebirdir. Sonlu bir kümeden kendisine giden birebir dönüşüm örtendir, dolayısıyla bir $b$ için $ab = 1$ olur. $R$ değişmeli olduğundan $a$ tersinirdir. “Sonlu” koşulunun gerekli olduğunu $\mathbb{Z}$ halkası gösterir: sıfır böleni yoktur ama $2$ tersinir değildir.
:::

::: solution exr:rng-ideals-zn
1. $\pi(a), \pi(b) \in I$ ise $\pi(a - b) = \pi(a) - \pi(b) \in I$ ve $\pi(ra) = \pi(r)\pi(a) \in I$. $\pi(n) = 0 \in I$ olduğundan $n\mathbb{Z}$'yi içerir.
2. @thm:rng-ideals-of-z gereğince bir $d \geq 0$ için $J = d\mathbb{Z}$. $n \in J$ olduğundan $d$, $n$'yi böler, dolayısıyla $d \geq 1$. O zaman $I = \pi(J)$, $\mathbb{Z}/n$ içindeki $d$ katlarının kümesidir, yani $(d)$. $(d)$ ideali $n/d$ elemanlıdır, dolayısıyla farklı bölenler farklı idealler verir.
3. $30$'un bölenleri $1, 2, 3, 5, 6, 10, 15, 30$'dur, yani sekiz ideal vardır. $(d)$ ideali ancak ve ancak $e$, $d$'yi bölüyorsa $(e)$ içindedir. $30 = 2 \cdot 3 \cdot 5$ olduğundan resim, @fig:rng-subset-ring içindeki resmin sol kısmındaki gibi $\{2, 3, 5\}$ kümesinin alt kümelerinin küpüdür.
:::

::: solution exr:rng-nilpotent-unit
1. $a^m = 0$ olsun. O zaman $(1 + a)(1 - a + a^2 - \dots + (-1)^{m-1}a^{m-1}) = 1 + (-1)^{m-1}a^m = 1$ ve ters sıradaki çarpım da aynıdır. Dolayısıyla $1 + a$ tersinirdir. Bunu, o da nilpotent olan $-a$'ya uygulayın: $1 - a$ da tersinirdir.
2. $u + a = u(1 + u^{-1}a)$. $R$ değişmeli olduğundan $(u^{-1}a)^m = u^{-m}a^m = 0$, dolayısıyla madde 1 gereğince $1 + u^{-1}a$ tersinirdir, çarpım da öyledir.
3. $\mathbb{Z}/72$ içinde $6^3 = 216 = 0$, dolayısıyla $7^{-1} = 1 - 6 + 36 = 31$. Gerçekten $7 \cdot 31 = 217 = 3 \cdot 72 + 1$. Matris için $N^2 = E_{13}$ ve $N^3 = 0$, dolayısıyla $(I_3 + N)^{-1} = I_3 - N + N^2 = \begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$.
4. $u = E_{12} + E_{21}$ tersinirdir, çünkü $u^2 = I_2$; $a = -E_{12}$ ise nilpotenttir. Ama $u + a = E_{21}$ tersinir değildir.
:::

::: solution exr:rng-matrix-ideals
$I$, $M_n(F)$'nin sıfırdan farklı iki yanlı bir ideali olsun ve $A \in I$ için $A_{kl} = c \neq 0$ olsun. @eq:rng-matrix-units gereğince bütün $i, j$ için $E_{ik} A E_{lj} = cE_{ij}$ olur ve bu $I$ içindedir. $c^{-1}I_n$ ile çarpın: $E_{ij} \in I$. O zaman $I_n = E_{11} + \dots + E_{nn} \in I$ ve $I = M_n(F)$.

$R$ değişmeli bir halka ve $J$, $M_n(R)$'nin bir ideali olsun. $I$, $J$'nin matrislerinin $(1, 1)$ yerindeki elemanlarının kümesi olsun. Bu, $R$'nin bir idealidir: toplamlar ve $rI_n$ ile çarpımlar $J$ içinde kalır. $A \in J$ için $E_{1k}AE_{l1} = A_{kl}E_{11}$ elemanı $J$ içindedir, dolayısıyla $A$'nın her elemanı $I$ içindedir ve $J \subseteq M_n(I)$. Tersine, $c \in I$ için $A_{11} = c$ olan bir $A \in J$ vardır; o zaman $E_{i1}AE_{1j} = cE_{ij} \in J$. Böylece elemanları $I$ içinde olan her matris, yani bu tür terimlerin bir toplamı, $J$ içindedir. Demek ki $J = M_n(I)$. $M_n(I)$ kümesi ideal testini sağladığından bunlar bütün ideallerdir. $R = \mathbb{Z}$ için $M_2(\mathbb{Z})$'nin iki yanlı idealleri, $m \geq 0$ için $M_2(m\mathbb{Z})$ kümeleridir.
:::

::: solution exr:rng-boolean
1. $a + a = (a + a)^2 = a^2 + a^2 + a^2 + a^2 = a + a + a + a$, dolayısıyla $a + a = 0$.
2. $a + b = (a + b)^2 = a^2 + ab + ba + b^2 = a + ab + ba + b$, dolayısıyla $ab + ba = 0$. Madde 1 gereğince $ba = -ba$, yani $ab = -ba = ba$.
3. Her $a$ için $a(a - 1) = a^2 - a = 0$. Sıfır bölen olmadığından $a = 0$ veya $a = 1$. Dolayısıyla halka $1 + 1 = 0$ olan $\{0, 1\}$'dir, yani $\mathbb{Z}/2$.
:::

::: solution exr:rng-gaussian-to-z5
1. Bir halka homomorfizması $a + bi$'yi $a\varphi(1) + b\varphi(i) = a + bx$'e gönderir, dolayısıyla $x$ ile belirlenir. Ayrıca $x^2 = \varphi(i^2) = \varphi(-1) = -1$.
2. Dönüşüm toplamlara uyar. Çarpımlar için $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$, $ac - bd + (ad + bc)x$'e gider ve $(a + bx)(c + dx) = ac + (ad + bc)x + bdx^2$. $x^2 = -1$ olduğundan bunlar eşittir. Dönüşüm $1$'i $1$'e gönderir.
3. $\mathbb{Z}/5$ içinde $x^2 = 4$ denkleminin kökleri $2$ ve $3$'tür, dolayısıyla iki homomorfizma vardır. $\mathbb{Z}/3$ içinde kareler $0$ ve $1$'dir, dolayısıyla $x^2 = 2$ denkleminin kökü yoktur ve homomorfizma yoktur. $\mathbb{Z}/13$ içinde $x^2 = 12$ denkleminin kökleri $5$ ve $8$'dir, çünkü $25 = 26 - 1$, dolayısıyla iki homomorfizma vardır.
:::

::: solution exr:rng-quaternions-division
$\overline{pq} = \bar q \bar p$ eşitliğinin iki tarafı da $p$'de ve $q$'da toplamsaldır, dolayısıyla $p, q \in \{1, i, j, k\}$ için kontrol etmek yeter. Örneğin $\overline{ij} = \bar k = -k$ ve $\bar j \bar i = (-j)(-i) = ji = -k$. $v = bi + cj + dk$ olmak üzere $q = a + v$ için $\bar q = a - v$ olur, dolayısıyla @exr:rng-hamilton alıştırmasının 2. maddesiyle $q\bar q = a^2 - v^2 = a^2 + b^2 + c^2 + d^2$ ve $\bar q q$ de aynıdır. O zaman $N(pq) = pq\overline{pq} = p q \bar q \bar p = p N(q) \bar p = N(p)N(q)$, çünkü gerçek sayı $N(q)$, $p$ ile değişmelidir. $q \neq 0$ için $N(q) > 0$ ve $q^{-1} = \bar q / N(q)$. Böylece sıfırdan farklı her kuaterniyon tersinirdir ve $\mathbb{H}$ bir bölme halkasıdır. $q = 1 + i + j + k$ için $N(q) = 4$ ve $q^{-1} = (1 - i - j - k)/4$.
:::

::: solution exr:rng-hamilton
1. $i^2 = -1$ olduğundan $i$'nin tersi $-i$'dir, aynı biçimde $j^{-1} = -j$ ve $k^{-1} = -k$. $ijk = -1$ eşitliğini sağdan $k$ ile çarpın: $ij k^2 = -k$, yani $ij = k$. $ijk = -1$ eşitliğini soldan $i^{-1} = -i$ ile çarpın: $jk = i$. $ij = k$ eşitliğini soldan $i$ ile çarpın: $-j = ik$. Bunu sağdan $j$ ile çarpın: $-i = kj$. $jk = i$ eşitliğini soldan $j$ ile çarpın: $-k = ji$. Son olarak $ki = k(jk) = (kj)k = -ik = j$.
2. $v = bi + cj + dk$ için $v^2 = -(b^2 + c^2 + d^2) + bc(ij + ji) + bd(ik + ki) + cd(jk + kj)$ olur ve madde 1 gereğince her parantez $0$'dır. Dolayısıyla $b^2 + c^2 + d^2 = 1$ olan her $v$, $x^2 + 1$'in bir köküdür ve sonsuz sayıda böyle kök vardır. Bir cisimde derecesi $2$ olan bir polinomun en çok $2$ kökü vardır, çünkü bir $r$ kökü için $x^2 + 1 = (x - r)(x + r)$ olur ve bir cismin sıfırdan farklı elemanlarının çarpımı sıfırdan farklıdır.
3. Tam sayılar için $N(p)N(q) = N(pq)$ ve $p$, $q$ tam sayı katsayılı ise $pq$ de tam sayı katsayılıdır. Açık yazılırsa bu Euler'in dört kare özdeşliğidir: $(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2)$, $pq$'nun dört katsayısının karelerinin toplamıdır.
4. Gerçek $x, y, z$ için $ij = x + yi + zj$ yazın. Soldan $i$ ile çarpın. Sol taraf $i^2 j = -j$ olur. Sağ taraf $xi - y + z\,ij = (zx - y) + (x + zy)i + z^2 j$ olur. $j$'nin katsayılarını karşılaştırın: $z^2 = -1$ ve bunu sağlayan gerçek $z$ yoktur.
:::

::: solution exr:rng-wedderburn
1. @sec:rng-subrings kısmında gördüğümüz gibi merkez bir alt halkadır; ayrıca değişmelidir ve sıfırdan farklı merkezi bir $a$'nın tersi de merkezidir, çünkü $xa = ax$ eşitliği $a^{-1}x = xa^{-1}$ verir. Yani $Z$, $q \geq 2$ elemanlı sonlu bir cisimdir. $D$ halkası, çarpım skaler çarpma olmak üzere $Z$ üzerinde bir vektör uzayıdır. Boyutu $n$ ise $|D| = q^n$.
2. $C(a)$, $1$'i ve $Z$'yi içerir; farklara, çarpımlara ve sıfırdan farklı elemanların terslerine göre kapalıdır (madde 1'deki hesapla). Dolayısıyla bir bölme halkasıdır ve $Z$ üzerinde $q^d$ elemanlı bir vektör uzayıdır. Soldan çarpma $D$'yi $C(a)$ üzerinde bir $m$ boyutlu vektör uzayı yapar. Böylece $q^n = q^{dm}$ ve $d$, $n$'yi böler.
3. $D^{\times}$ grubunun merkezi, mertebesi $q - 1$ olan $Z^{\times}$'dir. $a$'nın $D^{\times}$ içindeki merkezleyeni mertebesi $q^{d_a} - 1$ olan $C(a)^{\times}$'dir, dolayısıyla @prop:act-class-size gereğince $a$'nın sınıfı $(q^n - 1)/(q^{d_a} - 1)$ elemanlıdır. Bir sınıf ancak ve ancak $a \notin Z$, yani $d_a < n$ ise birden fazla elemanlıdır. Sınıf denklemi (@thm:act-class-equation) verilen formüldür.
4. $n$'nin $d < n$ olan bir böleni için $x^n - 1 = \Phi_n(x) \cdot \prod_{e \mid n, e < n} \Phi_e(x)$ olur ve $x^d - 1$, $e \mid d$ olan $\Phi_e$'lerin çarpımıdır; bunların her biri ikinci çarpanda bulunur. Dolayısıyla $(x^n - 1)/(x^d - 1) = \Phi_n(x) g(x)$ ve $g$ tam sayı polinomlarının bir çarpımıdır. $x = q$ için $\Phi_n(q)$, toplamın her terimini ve $q^n - 1$'i böler, dolayısıyla $q - 1$'i böler.
5. Birim çember üzerinde $\zeta \neq 1$ için $|q - \zeta| > q - 1$ olur, çünkü $1$, birim çemberin $q$'ya en yakın noktasıdır. $n \geq 2$ için $\Phi_n$'nin bütün kökleri $1$'den farklıdır, dolayısıyla $|\Phi_n(q)| = \prod |q - \zeta| > (q - 1)^{\varphi(n)} \geq q - 1$. Bu, madde 4 ile çelişir, dolayısıyla $n = 1$ ve $D = Z$ değişmelidir.
:::

::: solution exr:rng-classify-compute
1. $n \leq 100$ olan her $n$ için program $\varphi(n)$ tersinir eleman, $n - 1 - \varphi(n)$ sıfır bölen, $n/(p_1 \cdots p_r)$ nilpotent eleman ve $2^r$ idempotent eleman bulur. Burada $p_1, \dots, p_r$, $n$'nin farklı asallarıdır.
2. En çok nilpotent eleman: $n = 64$, $32$ tane. En çok idempotent eleman: $8 = 2^3$, üç asal çarpanı olan sekiz sayı $30, 42, 60, 66, 70, 78, 84, 90$ için. $2 \cdot 3 \cdot 5 \cdot 7 = 210$ olduğundan $n \leq 100$ için dört asal çarpanlı sayı yoktur.
3. Böyle $44$ tane $n$ vardır: $6$ ile $100$ arasındaki, $2$'nin kuvveti olmayan çift sayılar. İspat: sıfır bölenlerin tersinir elemanlardan çok olması $\varphi(n) < (n - 1)/2$ demektir. $n = 2^k$ ise $\varphi(n) = n/2$ olur ve bu çok büyüktür. $n$ çift ise ve $n$'nin tek sayı olan bir $p$ asal çarpanı varsa, $n \geq 6$ için $\varphi(n) \leq n \cdot \tfrac12 \cdot \tfrac23 = n/3 < (n - 1)/2$. $n \leq 100$ tek sayı ise, $3 \cdot 5 \cdot 7 = 105$ olduğundan en çok iki asal çarpanı vardır. O zaman $\varphi(n) \geq n \cdot \tfrac23 \cdot \tfrac45 > n/2$.

Go ile kısa bir program:

```text
for n := 2; n <= 100; n++ {
    c := zn.New(n).Count()
    fmt.Println(n, c.Units, c.ZeroDivisors, c.Nilpotents, c.Idempotents)
}
```
:::
