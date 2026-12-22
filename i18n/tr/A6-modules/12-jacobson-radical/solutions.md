---
title: Çözümler
source: content/A6-modules/12-jacobson-radical/solutions.md
source_hash: "fce4321c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jrad-radical
1. Maksimal idealler $(2)$ ve $(3)$'tür, bu yüzden $J(\mathbb{Z}/12) = (2) \cap (3) = (6) = \{0, 6\}$.
2. $x = -12$ alın. O zaman $\mathbb{Z}/72$ içinde $x^2 = 144 = 0$ olur, bu yüzden $(1 - x)^{-1} = 1 + x = -11 = 61$. Kontrol: $13 \cdot 61 = 793 = 11 \cdot 72 + 1$.
3. $r = 1$ alın. O zaman $1 - r \cdot 3 = -2$, $\mathbb{Z}$'nin tersinir elemanı değildir.
:::

::: answer chk:jrad-examples
1. Maksimal idealler $(3)$ ve $(5)$'tir, bu yüzden $J = (15)$. O zaman $15^2 = 225 = 5 \cdot 45$, yani $J^2 = 0$ ve $m = 2$.
2. $J$, kesin üst üçgen matrislerdir ve boyutu $3$'tür. $J^2 = kE_{13}$'ün boyutu ise $1$'dir.
3. Burada $10 = 5 \cdot 2$, bu yüzden $q = 5$, $m = 2$ ve $J = (g^2 - 1)$. @prop:jrad-group-algebra gereğince her biri $2$ boyutlu beş katman $J^i/J^{i+1}$ vardır ve $\dim J = 8$.
:::

::: answer chk:jrad-nakayama
1. Evet. $J(\mathbb{Z}/9) = (3)$ ve $3$ modülünde görüntüler $(0, 1)$ ile $(1, 0)$'dır; bunlar $\mathbb{F}_3^2$'nin bir tabanıdır. @cor:jrad-lift-generators gereğince üretirler.
2. Hayır. Halka yereldir ve $\mathfrak{m} = 3\mathbb{Z}_{(3)}$'tür; $R/\mathfrak{m}R = \mathbb{F}_3$'ün boyutu $1$'dir. Bu yüzden minimal üreteç kümeleri tek elemanlıdır, örneğin $\{2\}$, çünkü $2$ tersinirdir.
3. $x^3 = x \cdot x^2$, bu yüzden ideal $(x^2)$'dir ve $\{x^2\}$ bir minimal üreteç kümesidir.
:::

::: answer chk:jrad-artinian
1. $J = (6)$, $J^2 = (36)$ ve $6^3 = 216 = 3 \cdot 72$, bu yüzden $k = 3$. Basit modüller $\mathbb{Z}/2$ ve $\mathbb{Z}/3$'tür, her maksimal ideal için bir tane.
2. $L_1$ birim dönüşümdür ve izi $3 = 0$'dır. $L_g$ ile $L_{g^2}$, $1, g, g^2$ tabanını sabit nokta bırakmadan permüte eder, bu yüzden izleri $0$'dır. Böylece her $\operatorname{tr}(L_{ax})$ sıfırdır, oysa $J$'nin boyutu $2$'dir. $\operatorname{char} k = 3$ olduğundan madde 2 geçersizdir.
:::

::: answer chk:jrad-hopkins
1. $R/J = \mathbb{Z}/6$'nın uzunluğu $2$'dir, $J/J^2 = (6)/(36)$'nın $6$ elemanı ve uzunluğu $2$'dir, $J^2 = \{0, 36\}$'nın uzunluğu $1$'dir. Böylece $\ell = 5$ olur; bu, $72 = 2^3 \cdot 3^2$'nin asal çarpanlarının sayısıdır.
2. Katmanların boyutları $2, 2, 2$'dir ve $R/J \cong \mathbb{F}_3[C_2] \cong \mathbb{F}_3 \times \mathbb{F}_3$ olduğundan basit modüllerin boyutu $1$'dir. Bu yüzden uzunluk $6$'dır.
3. Hayır. Noether değildir (@prop:flen-prufer), sonlu uzunluklu bir modül ise Noether'dir.
:::

::: answer chk:jrad-idempotents
1. Burada $n = 3^2 - 3 = 6$ ve $\mathbb{Z}/36$ içinde $n^2 = 0$, bu yüzden tek bir adım yeter: $3 \cdot 9 - 2 \cdot 27 = -27 = 9$. Kontrol: $81 = 9$ ve $9 \equiv 3 \pmod 6$.
2. $a^2 = E_{11} + E_{12}$, bu yüzden $a$ bir idempotenttir. $T_2(k)a = k(E_{11} + E_{12})$, bu da $kE_{11} = T_2(k)E_{11}$ değildir. Yine de izomorftur: $y \mapsto ya$ ve $z \mapsto zE_{11}$ birbirinin tersi dönüşümlerdir, çünkü $aE_{11} = E_{11}$ ve $E_{11}a = a$.
3. Bunlar $9\mathbb{Z}/72 \cong \mathbb{Z}/8$ (tepesi $\mathbb{Z}/2$) ve $64\mathbb{Z}/72 = 8\mathbb{Z}/72 \cong \mathbb{Z}/9$'dur (tepesi $\mathbb{Z}/3$).
:::

## Alıştırmalar

::: solution exr:jrad-z360
1. $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden maksimal idealler $(2)$, $(3)$, $(5)$'tir ve $J = (30)$'dur; $360/30 = 12$ elemanı vardır. $\gcd(900, 360) = 180$ olduğundan $J^2 = (900) = (180) \neq 0$. $30^3 = 27000 = 75 \cdot 360$, bu yüzden $J^3 = 0$ ve $m = 3$.
2. @thm:rcrt-crt gereğince $R/J \cong \mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$.
:::

::: solution exr:jrad-kx3
1. Tek maksimal ideal $(x)$'tir, bu yüzden $J = (x)$, $J^2 = (x^2)$ ve $J^3 = 0$.
2. $x^3 - x = x(x - 1)(x + 1)$. $\operatorname{char} k \neq 2$ ise üç kök farklıdır, bu yüzden @thm:rcrt-crt gereğince $R \cong k^3$ ve $J = 0$. $\operatorname{char} k = 2$ ise $x^3 - x = x(x + 1)^2$ olur, maksimal idealler $(x)$ ve $(x + 1)$'dir ve $J = (x^2 + x)$. O zaman $J^2 = (x^2(x + 1)^2) = 0$ ve $R/J \cong k \times k$.
:::

::: solution exr:jrad-one-minus
1. $x^2 = 3E_{13}$ ve $x^3 = 0$, bu yüzden
$$ (1 - x)^{-1} = 1 + x + x^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix} . $$
$(1 - x)(1 + x + x^2)$'nin ilk satırı $(1, 1 - 1, 5 - 3 - 2) = (1, 0, 0)$, ikincisi $(0, 1, 3 - 3) = (0, 1, 0)$, üçüncüsü $(0, 0, 1)$'dir.
2. $u + x = u(1 + u^{-1}x)$. $u^{-1}$ ile $x$ birbiriyle değişmeli olduğu için büyük $m$ değerlerinde $(u^{-1}x)^m = u^{-m}x^m = 0$ olur. @prop:jrad-unit-criterion gereğince $1 + u^{-1}x$ tersinirdir, $u + x$ de öyle.
3. $u + x = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$'in determinantı $0$'dır. Burada $ux = -E_{22}$ ve $xu = -E_{11}$, bu yüzden $u$ ile $x$ değişmeli değildir.
:::

::: solution exr:jrad-which
$\mathbb{Q}[x]$ için: $f \in J$ ise, @thm:jrad-characterizations içindeki 4. koşul ve $r = -x$ gereğince $1 + xf$ tersinirdir. Tersinir elemanlar sıfırdan farklı sabitlerdir, bu yüzden $xf$ sabittir ve $f = 0$. Aynı ispat, tersinir elemanları $\pm 1$ olan $\mathbb{Z}[x]$ için de geçerlidir. Yani iki radikal de $0$'dır. $k[[x]] \times k$ içinde maksimal idealler $(x) \times k$ ve $k[[x]] \times 0$'dır, bu yüzden $J = (x) \times 0$. @thm:artw-matrix-simple gereğince $M_2(\mathbb{F}_2)$ basittir ve $J \neq R$, bu yüzden $J = 0$.
:::

::: solution exr:jrad-product
1. $R \times S$ üzerindeki bir basit modülü $0 \times S$ ya da $R \times 0$ sıfırlar, çünkü $(1, 0)$ ve $(0, 1)$ toplamı $1$ olan merkezî idempotentlerdir. Yani basit modüller basit $R$-modülleri ve basit $S$-modülleridir; @thm:jrad-characterizations içindeki 2. koşul gereğince $J(R \times S) = J(R) \times J(S)$.
2. $J(\mathbb{Z}/8) = (2)$ ve $J(\mathbb{Z}/9) = (3)$. $(2) \times (3)$ içindeki çiftler, $72$ modülünde hem $2$'ye hem $3$'e bölünen sınıflara karşılık gelir, bu yüzden $J(\mathbb{Z}/72) = (6)$.
:::

::: solution exr:jrad-matrix
1. $A \in M_n(J(R))$ olsun. $1 - A$'nın köşe elemanı $1 - a_{11}$ tersinirdir, bu yüzden satır ve sütun işlemleri $1 - A$'yı köşesi $1 - a_{11}$ ve alt bloğu $1 - A'$ olan bir blok matrise çevirir. $A'$'nın elemanları $a_{ij} + a_{i1}(1 - a_{11})^{-1}a_{1j}$'dir ve $J(R)$ içindedir. Tümevarımla $1 - A$ tersinirdir. Her $Y$ için $YA \in M_n(J(R))$, bu yüzden $1 - YA$ tersinirdir ve $A \in J(M_n(R))$. Tersine, $X \in J(M_n(R))$ olsun ve $x = x_{ij}$ onun bir elemanı olsun. O zaman $xE_{11} = E_{1i}XE_{j1}$, $J(M_n(R))$ idealinin içindedir. $r \in R$ için $1 - (rE_{11})(xE_{11}) = \operatorname{diag}(1 - rx, 1, \dots, 1)$ tersinirdir. Tersinin köşe elemanı $v$ için $v(1 - rx) = (1 - rx)v = 1$ olur. Yani $x \in J(R)$.
2. $J(M_2(\mathbb{Z}/4)) = M_2(2\mathbb{Z}/4)$ ve $J(M_2(k[[x]])) = M_2(xk[[x]])$.
:::

::: solution exr:jrad-semilocal-fractions
1. $a/b$ ancak ve ancak $\gcd(a, 6) = 1$ ise tersinirdir. Yani tersinir olmayanlar $2R \cup 3R$'dir. $I$, $a \in I \setminus 2R$ ve $a' \in I \setminus 3R$ olacak şekilde bir ideal olsun. $I$ has ise $a \in 3R$ ve $a' \in 2R$ olur. Kesirler, tek sayı olan ortak bir paydayla yazılınca $a + a'$'nın payı $6$ ile aralarında asal olur, bu yüzden $a + a' \in I$ tersinirdir. Demek ki has bir ideal $2R$ ya da $3R$ içinde yer alır. $R/2R \cong \mathbb{Z}/2$ ve $R/3R \cong \mathbb{Z}/3$ olduğundan bunlar maksimaldir. Dolayısıyla $J(R) = 2R \cap 3R = 6R$. $b$, $6$ modülünde tersinir olduğundan $\mathbb{Z} \to R/6R$ dönüşümü örtendir ve çekirdeği $6\mathbb{Z}$'dir, bu yüzden $R/J(R) \cong \mathbb{Z}/6$.
2. $2$ ve $3$ tersinir değildir, ama $2 + 3 = 5$ tersinirdir. Yani tersinir olmayanlar bir ideal oluşturmaz. $J(\mathbb{Z}) = 0$, oysa $J(R) \cap \mathbb{Z} = 6\mathbb{Z}$; bu yüzden bir alt halkanın radikali $J(R) \cap \mathbb{Z}$ olmak zorunda değildir.
:::

::: solution exr:jrad-kxy
1. $\mathfrak{m}/\mathfrak{m}^2$'nin $k$ üzerinde $x$, $y$ tabanı vardır, bu yüzden @prop:jrad-minimal-generators gereğince her minimal üreteç kümesi $2$ elemanlıdır. Bir esas ideal tek bir elemanla üretilirdi.
2. $\mathfrak{m}^2$ modülünde $x + y^2 \equiv x$ ve $y + x^3 \equiv y$, bu yüzden görüntüleri bir taban oluşturur. @cor:jrad-lift-generators gereğince $\mathfrak{m}$'yi üretirler.
3. Minimal değildir, çünkü $x$ ve $y$ zaten üretir. $x$, $y$, $x + y$ içinden herhangi ikisinin $\mathfrak{m}/\mathfrak{m}^2$ içindeki görüntüleri bağımsızdır, bu yüzden iki elemanlı üç alt kümenin hepsi $\mathfrak{m}$'yi üretir.
:::

::: solution exr:jrad-nakayama-fails
1. $J^k = 0$ olsun. $JM = M$ ise $J^2 M = J(JM) = JM = M$ olur ve tümevarımla her $i \geq 1$ için $J^i M = M$. Yani $M = J^k M = 0$. $R$ sol Artin ise @thm:jrad-artinian-nilpotent gereğince $J$ nilpotenttir.
2. $\mathfrak{m}$ bir maksimal sol ideal olsun ve $M = R/\mathfrak{m}$ olsun; $M$ basittir ve tek elemanla üretilir. $IM$ bir alt modüldür, bu yüzden $0$ ya da $M$'dir. $M \neq 0$ olduğundan $M$ olamaz. Yani $I \subseteq \operatorname{Ann}(M) \subseteq \mathfrak{m}$. $\mathfrak{m}$ keyfî olduğundan $I \subseteq J(R)$.
:::

::: solution exr:jrad-lift-z
1. $5$ için: $\mathbb{Z}/100$ içinde $n = 20$ ve $n^2 = 0$, bu yüzden bir adım $3 \cdot 25 - 2 \cdot 125 = -175 = 25$ verir. $6$ için: $3 \cdot 36 - 2 \cdot 216 = -324 = 76$. O zaman $25 \cdot 76 = 1900 = 0$ ve $25 + 76 = 1$. $25 \equiv 1 \pmod 4$ ve $25 \equiv 0 \pmod{25}$ olduğundan $25$ kaldırması $\mathbb{Z}/4$'ün birimidir, $76$ ise $\mathbb{Z}/25$'in birimidir.
2. $\mathbb{Z}/1000$ içinde $n = 20$, $n^2 = 400 \neq 0$ ve $n^4 = 0$, bu yüzden en çok iki adım gerekir. Bunlar $5 \mapsto -175 = 825$ ve $825 \mapsto 3 \cdot 625 - 2 \cdot 625 = 625$'tir, çünkü $825^2 = 825^3 = 625$. İlk adım yetmez: $825^2 - 825 = 800$.
:::

::: solution exr:jrad-klein
1. $a^2 = 1 + g^2 = 0$ ve $b^2 = 0$ olduğundan $R' \cong \mathbb{F}_2[a, b]/(a^2, b^2)$. $\mathfrak{m}$, $a$, $b$, $ab$'nin gerdiği uzay olsun. O zaman $\mathfrak{m}^2 = \mathbb{F}_2 ab$ ve $\mathfrak{m}^3 = 0$, bu yüzden @prop:jrad-nil-in-radical gereğince $\mathfrak{m} \subseteq J(R')$. Ayrıca $R'/\mathfrak{m} \cong \mathbb{F}_2$ bir cisimdir, bu yüzden $\mathfrak{m}$ maksimaldir, $J(R') = \mathfrak{m}$ ve $R'$ yereldir.
2. $s = g + 1$ ile $R \cong \mathbb{F}_2[s]/(s^4)$ olur ve idealleri $0 \leq i \leq 4$ için $(s^i)$'dir. Bu $5$ idealdir. $R'$ içinde sıfırdan farklı $x = \alpha a + \beta b + \gamma ab$ için $ax = \beta ab$ ve $bx = \alpha ab$, bu yüzden sıfırdan farklı her ideal $ab$'yi içerir. İdealler $0$, $\mathbb{F}_2 ab$, $\mathfrak{m}/\mathfrak{m}^2 \cong \mathbb{F}_2^2$'nin $\mathbb{F}_2 v$ doğruları için üç tane $\mathbb{F}_2 v + \mathbb{F}_2 ab$ ideali, sonra $\mathfrak{m}$ ve $R'$'dir. Bu $7$ idealdir, bu yüzden $R \not\cong R'$.
:::

::: solution exr:jrad-commutative-artinian
1. $J = J(R)$ nilpotenttir (@thm:jrad-artinian-nilpotent) ve $k_i$ cisimleri için $R/J \cong k_1 \times \dots \times k_r$ (@thm:jrad-semisimple-quotient, @thm:artw-commutative). @prop:jrad-lift-orthogonal gereğince $k_i$'lerin birimleri tam ortogonal $e_i$ idempotentlerine kaldırılır ve $R \cong Re_1 \times \dots \times Re_r$. $Re_i$'nin bir maksimal ideali asaldır, bu yüzden nilpotent $Je_i$ idealini içerir. $Re_i/Je_i \cong k_i$ bir cisim olduğundan tek maksimal ideal $Je_i$'dir ve $Re_i$ yereldir.
2. Maksimal idealler $(x)$ ve $(x - 1)$'dir, bu yüzden $J = (x^2 - x)$ ve $x$, $J$ modülünde bir idempotenttir. Burada $n = x^2 - x$ için $n^2 = x^2(x - 1)^2 = 0$, bu yüzden tek bir adım yeter. $R$ içinde $x^3 = x^2$ olduğundan adım $e = 3x^2 - 2x^3 = x^2$ verir. O zaman $e \equiv 0 \pmod{x^2}$ ve $e \equiv 1 \pmod{x - 1}$, bu yüzden $R \cong R(1 - e) \times Re \cong k[x]/(x^2) \times k$.
:::

::: solution exr:jrad-lift-conjugate
1. $d = e - f$ olsun. O zaman $d^2 = e - 2ef + f$ ve $d^3 = d^2 d = e - f = d$. Yani $d(1 - d^2) = 0$. $d \in N$ nilpotent olduğundan $1 - d^2$ tersinirdir ve $d = 0$.
2. $u = 1 - bE_{12}$'nin tersi $1 + bE_{12}$'dir ve $E_{12}E_{11} = 0$ olduğundan $uE_{11}u^{-1} = E_{11}(1 + bE_{12}) = E_{11} + bE_{12}$.
3. $e(1 - e) = 0$ ve $(1 - f)f = 0$ olduğundan $eu = ef = uf$. $J(R)$ modülünde $u \equiv e^2 + (1 - e)^2 = 1$, bu yüzden @prop:jrad-unit-criterion gereğince $u$ tersinirdir. O zaman $yeu = yuf$ olduğundan $y \mapsto yu$, $Re$'yi $Rf$'ye götürür; tersi $z \mapsto zu^{-1}$'dir, çünkü $fu^{-1} = u^{-1}e$.
:::

::: solution exr:jrad-triangular-ring
1. $I$ sözü edilen küme olsun ve $\pi : T_2(R) \to R \times R$ köşegene giden halka dönüşümü olsun. O zaman $I = \pi^{-1}(J(R) \times J(R))$ bir idealdir. $X \in I$ için $1 - X$, köşegeni tersinir $u$, $v$ olan bir üst üçgen matristir, bu yüzden tersinirdir; tersi, $w$ bu matrisin köşe elemanı olmak üzere $\begin{bmatrix} u^{-1} & -u^{-1}wv^{-1} \\ 0 & v^{-1} \end{bmatrix}$'dir. $I$ bir ideal olduğundan her $Y$ için $YX \in I$, bu yüzden $1 - YX$ tersinirdir. Dolayısıyla @thm:jrad-characterizations içindeki 4. koşul gereğince $I \subseteq J(T_2(R))$. Tersine, $\pi$ örten olduğundan $J(T_2(R))$'yi @prop:jrad-quotient ve @exr:jrad-product gereğince $J(R \times R) = J(R) \times J(R)$ içine götürür.
2. $J(\mathbb{Z}) = 0$ olduğundan $J(T_2(\mathbb{Z})) = \mathbb{Z}E_{12}$. $J(T_2(\mathbb{Z}/4))$, köşegeni $2\mathbb{Z}/4$ içinde olan matrislerin kümesidir. $\begin{bmatrix} 2a & b \\ 0 & 2c \end{bmatrix}$ ile $\begin{bmatrix} 2a' & b' \\ 0 & 2c' \end{bmatrix}$'nün çarpımı $2(ab' + bc')E_{12}$'dir, bu yüzden $J^2 = (2\mathbb{Z}/4)E_{12} \neq 0$. O zaman $J^3 = J^2 J = 0$ ve $m = 3$.
:::

::: solution exr:jrad-jacobson1945
1. $(x \circ y) \circ z$ ve $x \circ (y \circ z)$ ikisi de $x + y + z - xy - xz - yz + xyz$'ye eşittir ve $x \circ 0 = 0 \circ x = x$. Ayrıca $(1 - x)(1 - y) = 1 - x - y + xy = 1 - x \circ y$.
2. $y \circ x = 0$ ancak ve ancak $(1 - y)(1 - x) = 1$ ise geçerlidir. Yani $x$ ancak ve ancak $1 - x$'in bir sol tersi varsa sol yarı düzenlidir ve bu sol ters $1 - y$'dir. @thm:jrad-characterizations içindeki 3. koşul gereğince $J(R)$, sol yarı düzenli elemanlardan oluşan bir sol idealdir. $L$ böyle bir sol ideal ve $x \in L$ ise her $rx \in L$, bu yüzden $1 - rx$'in bir sol tersi vardır ve $x \in J(R)$.
3. $y \circ x = 0$, $y(x - 1) = x$ demektir. $\gcd(x, x - 1) = 1$ olduğundan bu, $x - 1 = \pm 1$ gerektirir, yani $x \in \{0, 2\}$ ve $y = x$. $2\mathbb{Z}$'nin sıfırdan farklı bir ideali, sonsuz bir grup olan $2m\mathbb{Z}$'dir, bu yüzden $\{0, 2\}$ içindeki en büyük ideal $0$'dır.
:::

::: solution exr:jrad-hopkins1939
1. Her çarpım $0$'dır, bu yüzden her alt grup bir sol idealdir. @prop:flen-prufer gereğince sol idealler azalan zincir koşulunu sağlar, artan zincir koşulunu sağlamaz. $e$ bir $1$ olsaydı her $a$ için $a = ea = 0$ olurdu.
2. $R'$ birleşmelidir, çünkü üç elemanın iki çarpımı da ikinci bileşeni $mnc + mlb + nla$ olan $(mnl, \ \dots)$ biçimindedir. Birim $(1, 0)$'dır. $N = 0 \times \mathbb{Z}(p^\infty)$ için $(m, a)(0, b) = (0, mb)$ ve $N^2 = 0$. $\mathbb{Z}(p^\infty)$'nin her alt grubu katlar altında kapalıdır, bu yüzden $0 \times H_0 \subset 0 \times H_1 \subset \cdots$ durmayan bir sol ideal zinciridir. $2^j\mathbb{Z} \times \mathbb{Z}(p^\infty)$ sol idealleri sonsuza kadar inen bir zincir oluşturur.
3. @thm:jrad-hopkins-levitzki gereğince $R$ sol Noether'dir. $I$ içindeki her alt grup bir sol ideal olsaydı, $I$ içindeki $H_k$ grupları durmayan artan bir sol ideal zinciri verirdi.
:::

::: solution exr:jrad-compute
1. $\mathbb{F}_2$ üzerinde, $n = 1, \dots, 12$ için: $[1]$, $[1, 1]$, $[3]$, $[1, 1, 1, 1]$, $[5]$, $[3, 3]$, $[7]$, sekiz tane $1$, $[9]$, $[5, 5]$, $[11]$, $[3, 3, 3, 3]$. $\mathbb{F}_3$ üzerinde, $n = 1, \dots, 7$ için: $[1]$, $[2]$, $[1, 1, 1]$, $[4]$, $[5]$, $[2, 2, 2]$, $[7]$. $\mathbb{F}_5$ üzerinde, $n = 1, \dots, 5$ için: $[1]$, $[2]$, $[3]$, $[4]$, beş tane $1$. @prop:jrad-group-algebra gereğince her listede $m$'ye eşit $q$ eleman vardır.
2. İki katman $q = 2$ demektir, yani $n \equiv 2 \pmod 4$: $n = 2, 6, 10$.
3. $\mathbb{F}_2[C_2 \times C_2]$ için $[1, 2, 1]$, $\mathbb{F}_3[C_2 \times C_2]$ için $[4]$, $\mathbb{F}_2[S_3]$ için $[5, 1]$ ve $\mathbb{F}_3[S_3]$ için $[2, 2, 2]$. $3$, $4$'ü bölmediği için $[4]$ listesi $J = 0$ demektir.
:::

::: solution exr:jrad-lean
Mathlib sonucu her halka için `IsNilpotent.isUnit_one_sub` adıyla içerir.

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) :=
  hx.isUnit_one_sub
```
:::
