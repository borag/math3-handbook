---
title: Çözümler
source: content/A4-rings/09-pid-modules/solutions.md
source_hash: "48e9d519"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:snf-two-forms
1. $xI - A = \operatorname{diag}(x - 2, x - 2)$ matrisi zaten Smith normal biçimindedir, çünkü $x - 2$, $x - 2$'yi böler. Bu matris $\mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2)$ modülünü sunar. Bu modül, $x$'in $2$ ile çarpma olarak etki ettiği $\mathbb{Q}^2$'dir, yani $V_A$ modülüdür.
2. Elemanların en büyük ortak böleni $2$'dir ve determinant $36 - 16 = 20$'dir, bu yüzden biçim $\operatorname{diag}(2, 10)$'dur. Grup $\mathbb{Z}/2 \oplus \mathbb{Z}/10$'dur ve mertebesi $20$'dir.
3. 2\. satırdan 1. satırın $3$ katını çıkarın. Bu, $\begin{pmatrix} 1 & 2 \\ 0 & -2 \end{pmatrix}$ verir. 2. sütundan 1. sütunun $2$ katını çıkarın ve 2. satırı $-1$ ile çarpın. Bu, $\operatorname{diag}(1, 2)$ verir. $\mathbb{Q}$ üzerinde iki matris de tersinirdir ve tersinir bir $B$ matrisi için $B^{-1} B I = I$ olur. $\mathbb{Z}$ üzerinde denk matrislerin determinantları arasında bir $\pm 1$ tersinir eleman çarpanı farkı vardır. $-2$ ve $2$ determinantları $\pm 1$ değildir, bu yüzden iki matris de $I$'ya denk değildir.
:::

::: answer chk:snf-submodules
1. $N$'nin vektörlerinin son bileşenleri bütün $\mathbb{Z}$'yi oluşturur, çünkü $(-3, 0, 1) \in N$. Son bileşeni $0$ olan $N$ vektörleri $a + 2b = 0$ koşulunu sağlayan $(a, b, 0)$ vektörleridir ve ikinci bileşenleri $\mathbb{Z}$'yi oluşturur, $(-2, 1, 0)$ vektörüyle birlikte. Son iki bileşeni $0$ olan vektör yalnızca $0$'dır. Böylece $(-2, 1, 0)$ ve $(-3, 0, 1)$ bir taban oluşturur ve rank $2$'dir.
2. Evet. İdeal $(x - 1)$'dir, çünkü $x - 1$, $x^2 - 1$'i böler. Bir tamlık bölgesinin sıfırdan farklı bir esas ideali $(a)$, $a$ tabanıyla serbesttir, çünkü $ra = 0$ olması $r = 0$ demektir.
3. $2\mathbb{Z} \oplus \mathbb{Z}$ alt modülünün rankı $2$, indeksi $2$'dir. $\mathbb{Z}(1, 1)$ alt modülünün rankı $1$'dir.
:::

::: answer chk:snf-smith
1. Burada $g = 2 = 1 \cdot 10 + (-2) \cdot 4$ olduğundan $s = 1$, $t = -2$ ve $U = \begin{pmatrix} 1 & -2 \\ -2 & 5 \end{pmatrix}$'dir. O zaman $\det U = 5 - 4 = 1$ ve $U(10, 4) = (10 - 8, -20 + 20) = (2, 0)$ olur.
2. $2$ köşe elemanı, birinci satırın ve sütunun geri kalanını böler, çünkü onlar $0$'dır. Ama $3$ elemanını bölmez. İspatın 4. adımı 2. satırı 1. satıra ekler ve $\begin{pmatrix} 2 & 3 \\ 0 & 3 \end{pmatrix}$ verir. Sütunlar üzerinde bir Bézout adımı, en büyük ortak böleni $1$'i köşeye koyar. Sonuç $\operatorname{diag}(1, 6)$'dır, çünkü determinant işaret farkıyla $6$ kalır.
3. Elemanların en büyük ortak böleni $\Delta_1 = 1$'dir. $2 \times 2$ minörler $60$, $90$ ve $60$'dır ve en büyük ortak bölenleri $\Delta_2 = 30$'dur. Böylece biçim $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 30 & 0 \end{pmatrix}$'dir.
4. $xI - A$'nın determinantı, $n$. dereceden monik olan ve bu yüzden $0$ olmayan $\chi_A$ karakteristik polinomudur. Smith normal biçiminin köşegen elemanlarının çarpımı $\det(P(xI - A)Q)$'dur ve bu, $\chi_A$ ile bir tersinir elemanın çarpımıdır. Bu yüzden hiçbir köşegen eleman $0$ değildir.
:::

::: answer chk:snf-stacked
1. $(2, 3)$ ve $(1, 1)$ vektörleri $\mathbb{Z}^2$'nin bir tabanını oluşturur, çünkü $\det \begin{pmatrix} 2 & 1 \\ 3 & 1 \end{pmatrix} = -1$. $e_1 = (2, 3)$ ve $6e_2 = (6, 6)$ vektörleri $N$ içindedir. Tersine, $(2, 0) = -2e_1 + 6e_2$ ve $(0, 3) = 3e_1 - 6e_2$. Böylece $e_1$ ve $6e_2$, $N$'yi gerer ve bağımsızdırlar, bu yüzden $N$'nin bir tabanını oluştururlar.
2. $\mathbb{Z}^2$'nin her $e_1, e_2$ tabanı $d_1 = d_2 = 2$ ile çalışır: $2e_1$ ve $2e_2$ vektörleri $2\mathbb{Z}^2$'nin bir tabanını oluşturur, çünkü bir vektör ancak ve ancak $e_1, e_2$ tabanındaki iki koordinatı da çift ise $2\mathbb{Z}^2$ içindedir.
3. $r = n$ ile @cor:snf-quotient-of-stacked gereğince $\mathbb{Z}^n / N \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$ olur ve bunun $|d_1 \cdots d_n|$ elemanı vardır.
:::

::: answer chk:snf-invariant
1. Asal kuvvetler, $6$'dan $2, 3$, sonra $10$'dan $2, 5$ ve $15$'ten $3, 5$'tir. Her asal $1$ üssüyle iki kez görünür, bu yüzden değişmez çarpanlar $30, 30$'dur.
2. Matris zaten Smith normal biçimindedir, çünkü $x$, $x(x - 1)$'i böler. Değişmez çarpanlar $x$ ve $x(x - 1)$'dir ve @prop:snf-annihilator gereğince $\operatorname{Ann}(M) = (x(x - 1))$'dir.
3. Değişmez çarpanlar $2, 12$'dir, bu yüzden sıfırlayan $12\mathbb{Z}$'dir. $(1, 1)$ elemanının mertebesi $\operatorname{lcm}(4, 6) = 12$'dir, bu yüzden onun sıfırlayanı da $12\mathbb{Z}$'dir.
:::

::: answer chk:snf-elementary
1. Burada $12 = 4 \cdot 3$ ve $18 = 2 \cdot 9$ olduğundan elemanter bölenler $2, 4, 3, 9$'dur. Değişmez çarpanlar $2 \cdot 3 = 6$ ve $4 \cdot 9 = 36$'dır.
2. En büyük değişmez çarpan her asalın en büyük kuvvetini alır: $8 \cdot 9 = 72$. Sonra $4 \cdot 3 = 12$, sonra $2$. Böylece çarpanlar $2, 12, 72$'dir ve mertebe $2 \cdot 12 \cdot 72 = 1728 = 2 \cdot 4 \cdot 8 \cdot 3 \cdot 9$'dur.
3. $x^3 - x = x(x - 1)(x + 1)$ ve üç çarpan aralarında asaldır, bu yüzden elemanter bölenler $x$, $x - 1$ ve $x + 1$'dir.
:::

::: answer chk:snf-uniqueness
1. Evet. İkisinin de elemanter bölenleri $2, 3, 4$'tür.
2. $2$'nin kuvvetleri $8$ ve $2$'dir, yani $3$ ve $1$ kutuluk satırlar. Böylece $c_1(2) = 2$, $c_2(2) = 1$, $c_3(2) = 1$ ve $c_1(3) = 1$.
3. $T/3T$, birinci grup için $\mathbb{Z}/3 \oplus \mathbb{Z}/3$, ikinci grup için $\mathbb{Z}/3$'tür. $\mathbb{F}_3$ üzerindeki $2$ ve $1$ boyutları farklıdır, bu yüzden gruplar izomorf değildir.
:::

::: answer chk:snf-corollaries
1. $\mathbb{Z}/10 \oplus \mathbb{Z}/21$ devirlidir, çünkü $\gcd(10, 21) = 1$. $\mathbb{Z}/10 \oplus \mathbb{Z}/15$ devirli değildir, çünkü $\gcd(10, 15) = 5$. $\mathbb{Z} \oplus \mathbb{Z}/2$ devirli değildir, çünkü $s + t = 2$.
2. Burulma kısmının elemanter bölenleri $2, 4, 3, 9$ ve değişmez çarpanları $6, 36$'dır. Serbest kısımla birlikte $s + t = 1 + 2 = 3$ üreteç gerekir.
3. $F = \mathbb{Z}(1, 0)$ ve $F = \mathbb{Z}(1, 1)$. Her biri rankı $1$ olan serbest bir modüldür, $0 \oplus \mathbb{Z}/2$ ile yalnızca $0$'da kesişir ve onunla birlikte $M$'yi gerer.
:::

::: answer chk:snf-abelian
1. $72 = 2^3 \cdot 3^2$. Mertebesi $8$ olan kısım için $3$ seçenek, mertebesi $9$ olan kısım için $2$ seçenek vardır, yani $6$ grup.
2. $\sigma(6) = 1 + 2 + 3 + 6 = 12$. $6$'nın kare çarpanı olmadığı için bütün bölüm grupları devirlidir.
3. Evet, $a = 2$, $b = 2$ ve $d = 4$ ile, çünkü $0 \leq 2 < 4$. Burada $\gcd(2, 2, 4) = 2$, yani $d_1 = 2$ ve $d_2 = 8/2 = 4$. Bölüm grubu $\mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür.
:::

## Çözümler

::: solution exr:snf-two-by-two
1. $\Delta_1 = 3$ ve $\det = 36 - 54 = -18$, bu yüzden biçim $\operatorname{diag}(3, 6)$'dır ve grup $\mathbb{Z}/3 \oplus \mathbb{Z}/6$'dır.
2. $\Delta_1 = 2$ ve $\det = 56 - 60 = -4$, bu yüzden biçim $\operatorname{diag}(2, 2)$'dir ve grup $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir.
3. $\Delta_1 = 1$ ve $\det = 35$, bu yüzden biçim $\operatorname{diag}(1, 35)$'tir ve grup $\mathbb{Z}/35$'tir. Bu, Çin kalan teoremidir: $\mathbb{Z}/5 \oplus \mathbb{Z}/7 \cong \mathbb{Z}/35$.
:::

::: solution exr:snf-z4-z6-z9
1. Asal kuvvetler $4$, sonra $2$ ve $3$, sonra $9$'dur. Böylece elemanter bölenler $2, 4, 3, 9$'dur ve değişmez çarpanlar $2 \cdot 3 = 6$ ve $4 \cdot 9 = 36$'dır.
2. $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ grubunun elemanter bölenleri $4, 3, 2, 9$'dur, yani aynı liste. Bu yüzden gruplar @thm:snf-uniqueness gereğince izomorftur.
:::

::: solution exr:snf-order-60
$60 = 2^2 \cdot 3 \cdot 5$. Mertebesi $4$ olan kısım $\mathbb{Z}/4$ ya da $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir. Böylece iki grup vardır: elemanter bölenleri $4, 3, 5$ olan $\mathbb{Z}/60$ ve elemanter bölenleri $2, 2, 3, 5$ olan $\mathbb{Z}/2 \oplus \mathbb{Z}/30$.
:::

::: solution exr:snf-cyclic-sums
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/35 \cong \mathbb{Z}/210$ devirlidir, çünkü $\gcd(6, 35) = 1$. $\mathbb{Z}/6 \oplus \mathbb{Z}/9 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/18$ devirli değildir, çünkü $\gcd(6, 9) = 3$.
2. Devirlidir. $x^2 + 1$ ve $x - 1$ polinomları aralarında asaldır, bu yüzden toplam @prop:snf-crt-split gereğince $\mathbb{Q}[x]/((x^2 + 1)(x - 1))$'dir.
3. Devirli değildir. Değişmez çarpanlar $x - 1, x - 1$'dir, yani $t = 2$ ve @cor:snf-cyclic-test uygulanır.
:::

::: solution exr:snf-order-360
$360 = 2^3 \cdot 3^2 \cdot 5$. Mertebesi $8$ olan kısmın elemanter bölenleri $8$, ya da $2, 4$, ya da $2, 2, 2$'dir. Mertebesi $9$ olan kısmın elemanter bölenleri $9$ ya da $3, 3$'tür. Bu, $6$ grup verir; değişmez çarpanları şunlardır:
$$ 360; \quad 3, 120; \quad 2, 180; \quad 6, 60; \quad 2, 2, 90; \quad 2, 6, 30 . $$
Yalnızca birincisi devirlidir.
:::

::: solution exr:snf-qx-two
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$ matrisinde $-1$ elemanı vardır, bu yüzden $\Delta_1 = 1$ ve $\det = (x - 1)^2$'dir. Biçim $\operatorname{diag}(1, (x - 1)^2)$'dir ve $V_A \cong \mathbb{Q}[x]/((x - 1)^2)$ devirlidir.
2. $xI - A = \begin{pmatrix} x & 1 \\ -1 & x \end{pmatrix}$ için $\Delta_1 = 1$ ve $\det = x^2 + 1$'dir. Biçim $\operatorname{diag}(1, x^2 + 1)$'dir ve $V_A \cong \mathbb{Q}[x]/(x^2 + 1)$'dir.
3. $xI - A = \operatorname{diag}(x - 2, x - 3)$. Elemanların en büyük ortak böleni $1$'dir ve $\det = (x - 2)(x - 3)$'tür. Biçim $\operatorname{diag}(1, (x - 2)(x - 3))$'tür ve $V_A \cong \mathbb{Q}[x]/((x - 2)(x - 3)) \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$'tür. Matris köşegendir ama modül devirlidir.
:::

::: solution exr:snf-stacked-basis
Sütunları $(3, 1)$ ve $(1, 3)$ olan matrisin $\Delta_1 = 1$ ve $\det = 8$ değerleri vardır, bu yüzden $d_1 = 1$ ve $d_2 = 8$'dir. $e_1 = (1, 3)$ ve $e_2 = (0, 1)$ alın. Bunlar $\mathbb{Z}^2$'nin bir tabanını oluşturur, çünkü $\det \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix} = 1$. $e_1 = (1, 3)$ ve $8e_2 = (0, 8)$ vektörleri $N$ içindedir, çünkü $(0, 8) = 3 \cdot (1, 3) - (3, 1)$. Tersine, $(1, 3) = e_1$ ve $(3, 1) = 3e_1 - 8e_2$. Böylece $e_1$ ve $8e_2$, $N$'nin bir tabanını oluşturur ve @cor:snf-quotient-of-stacked gereğince $\mathbb{Z}^2 / N \cong \mathbb{Z}/8$'dir.
:::

::: solution exr:snf-z3-quotient
Elemanların en büyük ortak böleni $\Delta_1 = 2$'dir. @alg:snf-smith algoritmasının bir çalıştırılması $D = \operatorname{diag}(2, 6, 12)$ verir. Böylece $\mathbb{Z}^3 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/12$ olur ve elemanter bölenler $2, 2, 4, 3, 3$'tür. Mertebe $2 \cdot 6 \cdot 12 = 144$'tür ve birinci satır boyunca kofaktör açılımı $\det A = 2(-96 + 48) - 4(96 - 120) + 4(24 - 60) = -144$ verir.
:::

::: solution exr:snf-index-p
1. $\mathbb{Z}^n / N$ grubunun mertebesi $p$'dir, bu yüzden Lagrange teoremi gereğince $p$ her elemanını sıfırlar. Böylece her $v$ için $pv \in N$ olur ve $p\mathbb{Z}^n \subseteq N$'dir. Asal mertebeli bir grup devirlidir, bu yüzden $\mathbb{Z}^n / N \cong \mathbb{Z}/p$.
2. 1\. madde ve karşılık teoremi gereğince, indeksi $p$ olan alt gruplar, $\mathbb{Z}^n / p\mathbb{Z}^n = \mathbb{F}_p^n$ grubunun indeksi $p$ olan alt gruplarına karşılık gelir. $\mathbb{F}_p^n$'nin bir alt grubu $0, 1, \dots, p - 1$ skalerleriyle çarpmaya göre kapalıdır, bu yüzden bir alt uzaydır ve indeks $p$ olması boyut $n - 1$ demektir. Böyle bir alt uzay sıfırdan farklı bir doğrusal formun çekirdeğidir ve iki formun çekirdekleri ancak ve ancak biri diğerinin sıfırdan farklı bir katı ise aynıdır. $p^n - 1$ sıfırdan farklı form ve $p - 1$ sıfırdan farklı skaler vardır, bu yüzden $(p^n - 1)/(p - 1)$ alt uzay vardır.
3. $n = 2$ için sayı $p + 1 = \sigma(p)$'dir.
:::

::: solution exr:snf-not-pid
$P \begin{pmatrix} 2 & x \end{pmatrix} Q = \begin{pmatrix} d & 0 \end{pmatrix}$ olsun; burada $P$, $R$'nin bir tersinir elemanı ve $Q$ tersinirdir. $d$ elemanı $2$ ve $x$'in bir bileşimidir, yani $d \in (2, x)$. Ayrıca $\begin{pmatrix} 2 & x \end{pmatrix} = P^{-1} \begin{pmatrix} d & 0 \end{pmatrix} Q^{-1}$, bu yüzden $2$ ve $x$, $d$'nin katlarıdır. Böylece $(2, x) = (d)$. Ama $d \mid 2$ olması $d$'nin bir sabit, $\pm 1$ ya da $\pm 2$ olmasını gerektirir ve $d \mid x$ bu durumda $d = \pm 1$ demektir. O zaman $1 \in (2, x)$ olur. Bu yanlıştır: her $2f + xg$ elemanının sabit terimi çifttir.
:::

::: solution exr:snf-subgroups-q
1. $a_1/b_1, \dots, a_k/b_k$, $H \subseteq \mathbb{Q}$ alt grubunu üretsin ve $b = b_1 \cdots b_k$ olsun. O zaman $H \subseteq \frac{1}{b}\mathbb{Z}$ ve $q \mapsto bq$, $\frac{1}{b}\mathbb{Z} \to \mathbb{Z}$ izomorfizmasıdır. $\mathbb{Z}$'nin bir alt grubu devirlidir, bu yüzden $H$ devirlidir.
2. $\mathbb{Q}$ sonlu üreteçli olsaydı, 1. madde gereğince devirli olurdu: $q \neq 0$ için $\mathbb{Q} = \mathbb{Z}q$. Ama $q/2$, $q$'nun bir tam sayı katı değildir.
3. $n \neq 0$ için $nq = 0$ ise $q = 0$ olur. Böylece $\mathbb{Q}$ burulmasızdır. Sağlanmayan varsayım, $\mathbb{Q}$'nun sonlu üreteçli olmasıdır.
:::

::: solution exr:snf-unimodular-row
$a = \begin{pmatrix} a_1 & \dots & a_n \end{pmatrix}$ olsun. @thm:snf-smith gereğince bir $u$ tersinir elemanı ve tersinir bir $Q$ vardır ve $uaQ = \begin{pmatrix} d & 0 & \dots & 0 \end{pmatrix}$ olur. @prop:snf-minors gereğince $d \sim \Delta_1 = 1$, yani $d$ tersinir bir elemandır. Böylece $a = w \cdot (Q^{-1}\text{'in 1. satırı})$ olur ve $w = u^{-1}d$ tersinir bir elemandır. $Q^{-1}$'in birinci satırını $w$ ile çarpın. Sonucun birinci satırı $a$'dır ve determinantı $w \det Q^{-1}$'dir, yani tersinir bir elemandır.

$(6, 10, 15)$ için
$$ \begin{pmatrix} 6 & 10 & 15 \\ 1 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix} $$
matrisi uygundur: üçüncü satır boyunca kofaktör açılımı $\det = -(6 - 15) + 2(6 - 10) = 9 - 8 = 1$ verir.
:::

::: solution exr:snf-hom-count
1. Bir direkt toplamdan çıkan homomorfizma, toplam terimlerine kısıtlamalarıyla belirlenir ve bunlar herhangi homomorfizmalar olabilir. Bir direkt toplama giden homomorfizma koordinatlarıyla belirlenir ve bunlar herhangi homomorfizmalar olabilir. Böylece $\operatorname{Hom}(G, H)$, $\mathbb{Z}/m_i \to \mathbb{Z}/n_j$ dönüşümlerinin aileleriyle birebir eşlenir. @prop:modh-hom-cyclic gereğince her birinden $\gcd(m_i, n_j)$ tane vardır.
2. $\gcd(4, 6) \gcd(4, 8) \gcd(6, 6) \gcd(6, 8) = 2 \cdot 4 \cdot 6 \cdot 2 = 96$.
3. $G$'yi elemanter bölenleriyle yazın. $q = p^k$ için yalnızca mertebesi $p$'nin bir kuvveti olan toplam terimleri $1$'den farklı çarpanlar verir. Bir $\mathbb{Z}/p^e$ toplam terimi $p^{\min(k, e)}$ verir. Böylece $|\operatorname{Hom}(\mathbb{Z}/p^k, G)| = p^{c_1 + \dots + c_k}$ olur; burada $c_j = c_j(p)$, @fig:snf-young içindeki $j$. sütundaki kutu sayısıdır. $k = 1, 2, \dots$ için sayılar bütün $c_k(p)$ değerlerini verir ve bunlar, @thm:snf-uniqueness ispatındaki gibi elemanter bölenleri verir. Böylece $G \cong G'$.
:::

::: solution exr:snf-sublattice-count
1. $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$ ise, bölüm dönüşümü ve ardından izomorfizma, çekirdeği $N$ olan örten bir dönüşümdür. Tersine, çekirdeği $N$ olan örten bir $f$, $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$ verir. $f$ ve $g$, çekirdekleri aynı $N$ olan örten dönüşümler ise $\bar f, \bar g: \mathbb{Z}^2/N \to \mathbb{Z}/n$ izomorfizmalarını üretirler ve $\alpha = \bar g \circ \bar f^{-1}$ otomorfizmasıyla $g = \alpha \circ f$ olur. $f$ örten olduğundan farklı $\alpha$'lar farklı $\alpha \circ f$ verir.
2. Bir $f$ homomorfizması $(f(e_1), f(e_2)) = (x, y) \in (\mathbb{Z}/n)^2$ ile belirlenir ve $x$ ile $y$, $\mathbb{Z}/n$'yi ürettiğinde, yani $\gcd(x, y, n) = 1$ olduğunda örtendir. Çin kalan teoremi gereğince sayı $n$'ye göre çarpımsaldır. $n = p^k$ için ikilinin iki bileşeni birden $p$'nin katı olmamalıdır, bu da $p^{2k} - p^{2k - 2} = p^{2k}(1 - 1/p^2)$ ikili bırakır.
3. $\mathbb{Z}/n$'nin her tersinir elemanı için bir tane olmak üzere $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ otomorfizması vardır. Her alt grup tam olarak $\varphi(n)$ örten dönüşümün çekirdeğidir, bu yüzden sayı $n^2 \prod (1 - 1/p^2) / (n \prod (1 - 1/p)) = n \prod_{p \mid n} (1 + 1/p)$'dir. $n = 4$ için bu $4 \cdot 3/2 = 6$'dır; bunlar @ex:snf-index-four içindeki, bölüm grubu $\mathbb{Z}/4$ olan altı alt gruptur.
:::

::: solution exr:snf-smith1861
Smith, her mertebeden kare alt matrislerin determinantlarıyla ve bunların en büyük ortak bölenleriyle çalışır. Matrisin değişmezleri bu en büyük ortak bölenlerin bölümleridir, yani @prop:snf-minors içindeki $d_k = \Delta_k / \Delta_{k-1}$ değerleridir. Her iki yanda unimodüler bir değişikliğin matrisi bu değişmezlere sahip köşegen bir biçime getirdiğini gösterir. Bu bölümdeki @thm:snf-smith ispatı Bézout adımını ve $\ell(a)$ uzunluğunu kullanır, bu yüzden her esas ideal bölgesi üzerinde geçerlidir. $\mathbb{Z}$ üzerinde iki ispatın ortak bir gerçeği vardır: minörlerin en büyük ortak bölenleri satır ve sütunların tersinir değişimleriyle değişmez.
:::

::: solution exr:snf-frobenius1879
Frobenius, $d_k = \Delta_k / \Delta_{k-1}$ oranlarına matrisin elemanter bölenleri (Elementartheiler) der. Bu bölümde bunlar değişmez çarpanlardır ve elemanter bölenler, Weierstrass'ın polinom matrisleri üzerindeki çalışmasındaki gibi, onların asal kuvvet kısımlarıdır. Frobenius, $\Delta_k$ değerlerinin satır ve sütunların tersinir değişimleriyle değişmediğini, yani denk matrislerin değişmez çarpanlarının aynı olduğunu ve köşegen biçimin bunun karşıtını da verdiğini gösterir. @thm:snf-uniqueness ispatı ise değişmezleri $R^n / \operatorname{im} A$ modülüne bağlar ve bu, farklı boyutlu sunumları da kapsar.
:::

::: solution exr:snf-kaplansky1949
1. Bir esas ideal bölgesi üzerinde @thm:snf-smith her matrisi, $d_1 \mid d_2 \mid \dots$ olan köşegen Smith normal biçimine getirir. Böylece bir esas ideal bölgesi bir elemanter bölen halkasıdır.
2. $a, b \in R$ olsun. $\begin{pmatrix} a & b \end{pmatrix}$ matrisi $\begin{pmatrix} d & 0 \end{pmatrix}$ matrisine denktir. @exr:snf-not-pid çözümündeki gibi, $d$, $a$ ve $b$'nin bir bileşimidir ve $a$ ile $b$, $d$'nin katlarıdır. Böylece $(a, b) = (d)$ esastır.
:::

::: solution exr:snf-compute
1. $6 \times 6$ en büyük ortak bölen matrisinin Smith normal biçimi $\operatorname{diag}(1, 1, 2, 2, 2, 4)$'tür. Çarpım $32 = 1 \cdot 1 \cdot 2 \cdot 2 \cdot 4 \cdot 2$'dir, yani $\varphi(1), \dots, \varphi(6)$ değerlerinin çarpımı.
2. $8 \times 8$ için biçim $\operatorname{diag}(1, 1, 2, 2, 2, 2, 4, 12)$'dir ve çarpım $768 = \varphi(1) \cdots \varphi(8)$'dir. İlk değişmez çarpanlar aynı kalır, son olanlar değişir.
3. $20\,000$ rastgele matrisle yapılan bir çalıştırmada $19\,600$ matriste $\det A \neq 0$ idi ve bunların $17\,911$ tanesi, yani yaklaşık $0.914$'ü, devirli bir bölüm grubu verdi. @prop:snf-minors gereğince bölüm grubu ancak ve ancak dört elemanın en büyük ortak böleni $1$ ise devirlidir. Elemanlar küçük olduğu için tahmin $0.924$'ün biraz altındadır. Elemanlar $-1000$ ile $1000$ arasında olduğunda aynı sayım yaklaşık $0.925$ verir.
:::
