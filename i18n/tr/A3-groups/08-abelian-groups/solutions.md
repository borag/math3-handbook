---
title: Çözümler
source: content/A3-groups/08-abelian-groups/solutions.md
source_hash: "bc1eaa63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fab-additive
1. $\mathbb{Z}^2 \to \mathbb{Z}/4 \times \mathbb{Z}/6$, $(a, b) \mapsto (a \bmod 4, b \bmod 6)$ dönüşümü örtendir ve çekirdeği $4\mathbb{Z} \times 6\mathbb{Z}$'dir. Bu çekirdek, $(4, 0)$ ve $(0, 6)$ bağıntılarıyla üretilir.
2. $T(\mathbb{Z}^2 \times \mathbb{Z}/6) = \{0\} \times \{0\} \times \mathbb{Z}/6$ ve $T(\mathbb{R}^\times) = \{1, -1\}$'dir, çünkü $n \geq 1$ için $x^n = 1$ eşitliği $|x| = 1$ olmasını gerektirir.
3. $n(1, 1) = (n, n \bmod 2)$ olur. $n \neq 0$ için birinci koordinat $n \neq 0$'dır. Yani $(1, 1)$ sonsuz mertebelidir. $2(1, 1) = (2, 0)$ elemanı da aynı nedenle sonsuz mertebelidir.
:::

::: answer chk:fab-free
1. Determinant $3 \cdot 7 - 5 \cdot 4 = 1$'dir. Bu yüzden @prop:fab-unimodular gereğince satırlar bir taban oluşturur. Ters matris $\begin{pmatrix} 7 & -5 \\ -4 & 3 \end{pmatrix}$'dir ve birinci satırı $(1, 0) = 7(3, 5) - 5(4, 7)$ eşitliğini verir.
2. $n \geq 1$ elemanlı bir tabanı olan bir grup, sonsuz olan $\mathbb{Z}^n$'ye izomorftur. Boş tabanı olan grup ise aşikârdır. $\mathbb{Z}/3$ grubu sonludur ve aşikâr değildir.
3. $(1, 1) \in H$ olduğundan, $H$'nin elemanlarının son koordinatları $\mathbb{Z}$'nin tamamını oluşturur. Bu yüzden $d = 1$ ve $h = (1, 1)$'dir. $H$'nin son koordinatı $0$ olan elemanları, $x$ çift olmak üzere $(x, 0)$ biçimindedir ve tabanları $(2, 0)$'dır. Dolayısıyla $(2, 0), (1, 1)$, $H$'nin bir tabanıdır.
:::

::: answer chk:fab-smith
1. 2\. satırdan 1. satırın 3 katını çıkarmak $\begin{pmatrix} 2 & 4 \\ 0 & -4 \end{pmatrix}$ verir. 2. sütundan 1. sütunun 2 katını çıkarmak $\operatorname{diag}(2, -4)$ verir. 2. satırı $-1$ ile çarpmak $\operatorname{diag}(2, 4)$ verir. Minörler $\Delta_1 = 2$ ve $\Delta_2 = 8$ verir, dolayısıyla $d_2 = 4$'tür.
2. Elemanların $\gcd$ değeri $1$'dir, bu yüzden Smith biçimi $\begin{pmatrix} 1 & 0 & 0 \end{pmatrix}$'dir. İşlemlerle: $(6, 10, 15) \to (6, 4, 15) \to (2, 4, 15) \to (2, 0, 15) \to (2, 0, 1) \to (1, 0, 2) \to (1, 0, 0)$.
3. $\det A = \pm 1$ ise @prop:fab-smith-minors gereğince $d_1 \cdots d_n = \Delta_n(A) = 1$ olur. Bu yüzden her $d_i = 1$'dir.
:::

::: answer chk:fab-structure
1. $\Delta_1 = 3$ ve $\Delta_2 = |9 - 36| = 27$'dir. Smith biçimi $\operatorname{diag}(3, 9)$'dur ve grup $\mathbb{Z}/3 \times \mathbb{Z}/9$'dur.
2. Üçüncü bağıntı $z = -x - y$ verir. Böylece $x$ ve $y$ grubu üretir ve bağıntılar $2x = 0$ ile $3y = 0$'dır. Grup $\mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/6$'dır. Satırları $(2, 0, 0)$, $(0, 3, 0)$ ve $(1, 1, 1)$ olan bağıntı matrisinin Smith biçimi $\operatorname{diag}(1, 1, 6)$'dır.
3. @prop:fab-index-det gereğince $|\det A| = 144$ elemanı vardır. Grup $\mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12$'dir.
:::

::: answer chk:fab-elementary-divisors
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ ve $\mathbb{Z}/18 \cong \mathbb{Z}/2 \times \mathbb{Z}/9$'dur. Bu yüzden elemanter bölenler $2, 4, 3, 9$'dur. Sütunlar $2 \cdot 3$ ve $4 \cdot 9$ olur, dolayısıyla değişmez çarpanlar $6, 36$'dır.
2. $p(5) = 7$ grup vardır: $\mathbb{Z}/32$, $\mathbb{Z}/16 \times \mathbb{Z}/2$, $\mathbb{Z}/8 \times \mathbb{Z}/4$, $\mathbb{Z}/8 \times (\mathbb{Z}/2)^2$, $(\mathbb{Z}/4)^2 \times \mathbb{Z}/2$, $\mathbb{Z}/4 \times (\mathbb{Z}/2)^3$ ve $(\mathbb{Z}/2)^5$.
3. Üçünün de elemanter bölenleri $2, 4, 3, 5$'tir. Bu yüzden üçü de izomorftur ve değişmez çarpanları $2, 60$'tır.
:::

::: answer chk:fab-applications
1. Üs $\operatorname{lcm}(4, 6, 10) = 60$'tır ve $(1, 1, 1)$'in mertebesi 60'tır.
2. $2$'nin mertebesi $10$'u böler. $2^2 = 4$ ve $2^5 = 32 \equiv 10$ sayıları 11 modülünde $1$'e denk olmadığından mertebe $10$'dur.
3. $U(45) \cong U(9) \times U(5) \cong \mathbb{Z}/6 \times \mathbb{Z}/4 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$'dir ve devirli değildir. $50 = 2 \cdot 5^2$ olduğundan $U(50) \cong U(2) \times U(25) \cong \mathbb{Z}/20$ devirlidir.
:::

## Alıştırmalar

::: solution exr:fab-order-36
$36 = 2^2 \cdot 3^2$ olduğundan $p(2) \, p(2) = 4$ grup vardır:

| elemanter bölenler | değişmez çarpanlar |
| --- | --- |
| $4, 9$ | $36$ |
| $2, 2, 9$ | $2, 18$ |
| $4, 3, 3$ | $3, 12$ |
| $2, 2, 3, 3$ | $6, 6$ |
:::

::: solution exr:fab-which-iso
Elemanter bölenler şöyledir: $\mathbb{Z}/6 \times \mathbb{Z}/12$ için $2, 4, 3, 3$; $\mathbb{Z}/2 \times \mathbb{Z}/36$ için $2, 4, 9$; $\mathbb{Z}/4 \times \mathbb{Z}/18$ için $4, 2, 9$; $\mathbb{Z}/3 \times \mathbb{Z}/24$ için $3, 8, 3$. Yalnızca $\mathbb{Z}/2 \times \mathbb{Z}/36$ ile $\mathbb{Z}/4 \times \mathbb{Z}/18$ izomorftur. İkisinin de değişmez çarpanları $2, 36$'dır.
:::

::: solution exr:fab-convert
1. $2$ aynı kalır, $6 = 2 \cdot 3$ ve $60 = 4 \cdot 3 \cdot 5$'tir. Elemanter bölenler $2, 2, 4, 3, 3, 5$'tir.
2. Satırlar, sağa yaslanmış olarak, 2 asalı için $2, 4$; 3 için $3, 9$; 5 için $5$'tir. Sütunlar $2 \cdot 3 = 6$ ve $4 \cdot 9 \cdot 5 = 180$ verir. Değişmez çarpanlar $6, 180$'dir ve $6 \cdot 180 = 1080 = 2 \cdot 4 \cdot 3 \cdot 9 \cdot 5$'tir.
:::

::: solution exr:fab-smith-two
2\. satırdan 1. satırı çıkarmak $(4, 6)$ ve $(2, -2)$ satırlarını verir. Satırların yerini değiştirin ve 2. satırdan yeni 1. satırın 2 katını çıkarın: satırlar $(2, -2)$ ve $(0, 10)$ olur. 1. sütunu 2. sütuna ekleyin: satırlar $(2, 0)$ ve $(0, 10)$ olur. Yani $D = \operatorname{diag}(2, 10)$'dur. Minörler $\Delta_1 = 2$ ve $\Delta_2 = |16 - 36| = 20 = 2 \cdot 10$ verir. Grup, mertebesi 20 olan $\mathbb{Z}/2 \times \mathbb{Z}/10$'dur.
:::

::: solution exr:fab-torsion-examples
1. $\{0\} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\{1, -1\}$.
3. $\mathbb{C}^\times$'in burulma alt grubu, $e^{2\pi i k/n}$ biçimindeki bütün birim köklerin kümesidir. Mertebesi 4'ü bölen elemanlar $1, i, -1, -i$'dir.
:::

::: solution exr:fab-primitive-root
11 modülünde $2$'nin mertebesi 10'u böler. $2^2 = 4$ ve $2^5 \equiv 10$ sayıları $1$ olmadığından mertebe 10'dur. 13 modülünde mertebe 12'yi böler. $2^4 = 16 \equiv 3$ ve $2^6 = 64 \equiv 12$ sayıları $1$ olmadığından mertebe 12'dir. 7 modülünde $2^3 = 8 \equiv 1$ olduğundan mertebe 3'tür. 17 modülünde $3^8 \equiv 16 \equiv -1$ olduğundan $3$'ün mertebesi 16'dır ve $3$ bir ilkel köktür. $2^8 = 256 \equiv 1$ olduğundan $2$ ilkel kök değildir.
:::

::: solution exr:fab-count
$1000 = 2^3 \cdot 5^3$ için $p(3)^2 = 9$. $360 = 2^3 \cdot 3^2 \cdot 5$ için $p(3) \, p(2) \, p(1) = 3 \cdot 2 \cdot 1 = 6$. $p^2 q^3$ için $p(2) \, p(3) = 2 \cdot 3 = 6$.
:::

::: solution exr:fab-smith-three
1\. ve 3. satırların yerini değiştirerek $(1, 1)$ yerine pivot $2$'yi getirin: satırlar $(2, 6, 10)$, $(4, 8, 6)$, $(6, 4, 2)$ olur. 2. satırdan 1. satırın 2 katını, 3. satırdan 1. satırın 3 katını çıkarın, sonra ilk satırı sütunlarla temizleyin: geriye $\begin{pmatrix} -4 & -14 \\ -14 & -28 \end{pmatrix}$ kalır. İki satırın işaretini değiştirin: $\begin{pmatrix} 4 & 14 \\ 14 & 28 \end{pmatrix}$. 2. sütundan 1. sütunun 3 katını çıkarmak $\begin{pmatrix} 4 & 2 \\ 14 & -14 \end{pmatrix}$ verir. Sütunların yerini değiştirin, sonra 2. sütundan 1. sütunun 2 katını çıkarın ve 2. satıra 1. satırın 7 katını ekleyin: $\operatorname{diag}(2, 42)$ elde edilir. Yani $D = \operatorname{diag}(2, 2, 42)$ ve $\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/42$'dir. Mertebesi $168 = \det A$'dır.
:::

::: solution exr:fab-z3-quotient
2\. ve 3. sütundan 1. sütunu çıkarın, sonra 3. sütundan 2. sütunu çıkarın: $\operatorname{diag}(2, 4, 6)$ elde edilir. $4 \nmid 6$ olduğundan bu Smith biçiminde değildir. @thm:sdp-crt gereğince $\mathbb{Z}/4 \times \mathbb{Z}/6 \cong \mathbb{Z}/4 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$'dir. Yani değişmez çarpanlar $2, 2, 12$ ve elemanter bölenler $2, 2, 4, 3$'tür. Mertebe $48 = 2 \cdot 4 \cdot 6$'dır. $L$'nin elemanları $(2a, 2a + 4b, 2a + 4b + 6c)$ biçimindedir. $k(0, 1, 0)$ katı, $a = 0$, $k = 4b$ ve $4b + 6c = 0$ olduğunda, yani $k$ hem 4'ün hem 6'nın katı olduğunda $L$'dedir. Bu yüzden $(0, 1, 0)$'ın yan kümesinin mertebesi 12'dir ve bu sayı grubun üssüdür.
:::

::: solution exr:fab-units-small
@cor:sdp-units-crt ve @prop:fab-units-structure gereğince: $U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$; $U(24) \cong U(8) \times U(3) \cong (\mathbb{Z}/2)^3$. İlk üçü izomorftur. Sonuncusu değildir, çünkü bütün elemanlarının mertebesi en çok 2'dir.
:::

::: solution exr:fab-index-triangular
$(x, y)$ verilsin. $y = qc + y'$ ve $0 \leq y' < c$ olacak biçimde bölün ve $q(b, c)$'yi çıkarın: sonucun ikinci koordinatı $y'$ olur. Sonra birinci koordinatını $a$'ya bölün ve $(a, 0)$'ın bir katını çıkarın. Böylece $0 \leq x' < a$ olan $(x', y')$ elde edilir. Teklik için, böyle iki noktanın farkının $u(a, 0) + v(b, c)$ olduğunu varsayın. İkinci koordinatlar $vc$ kadar farklıdır ve $|vc| < c$ olduğundan $v = 0$'dır. Sonra birinci koordinatlar $ua$ kadar farklıdır ve $|ua| < a$ olduğundan $u = 0$'dır. Demek ki $ac$ nokta yan kümelerin temsilcileridir ve $[\mathbb{Z}^2 : L] = ac$'dir.
:::

::: solution exr:fab-q-not-fg
$q_1, \dots, q_n$ kesirler olsun ve $N$ bir ortak payda olsun. $q_i$'lerin her tam sayı bileşimi $m/N$ biçiminde bir kesirdir. $1/(2N)$ kesri bu biçimde değildir, bu yüzden $q_i$'ler $\mathbb{Q}$'yu üretmez.
:::

::: solution exr:fab-q-not-free
1. $a = r/s$ ve $b = t/u$ yazın, $r, t \neq 0$ olsun. O zaman $(ts) a - (ru) b = tr - rt = 0$ ve $ts \neq 0$'dır.
2. $\mathbb{Q}$ burulmasızdır, çünkü $n \neq 0$ için $n q = 0$ eşitliği $q = 0$ verir. 1. madde uyarınca bir tabanın en çok bir elemanı olur. Yani serbest bir $\mathbb{Q}$ devirli, dolayısıyla sonlu üreteçli olurdu. Bu, @exr:fab-q-not-fg ile çelişir. @cor:fab-torsion-free yalnızca sonlu üreteçli gruplar hakkındadır.
:::

::: solution exr:fab-exponent-small
$\mathbb{Z}/4 \times \mathbb{Z}/6$'nın üssü 12'dir ve $(1, 1)$'in mertebesi 12'dir. $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$'nın üssü 6'dır ve $2$'nin 21 modülündeki mertebesi 6'dır. $S_4$'teki mertebeler $1, 2, 3$ ve $4$'tür. Dolayısıyla üs 12'dir ama mertebesi 12 olan hiçbir eleman yoktur. İlk iki grup, @prop:fab-exponent-element önermesinin gerektirdiği gibi, değişmelidir.
:::

::: solution exr:fab-smith-compute
Smith biçimi $D = \begin{pmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$'dir ve `Structure` rank 2 ile değişmez çarpanlar $2, 2$'yi döndürür. Yani $\mathbb{Z}^4 / R(A) \cong \mathbb{Z}^2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$'dir. $P$ ve $Q$ matrisleri algoritmanın seçimlerine bağlıdır. Program $PAQ = D$ ve $\det P, \det Q = \pm 1$ koşullarını kontrol eder. $A$'nın üçüncü satırı ilk ikisinin toplamıdır. Bu yüzden satırlar rankı 2 olan bir alt grubu gerer ve $\Delta_3(A) = 0$'dır. Bu da $d_3 = 0$ olmasını gerektirir.
:::

::: solution exr:fab-rank-matrices
1. $\varphi(e_1), \dots, \varphi(e_m)$ vektörlerini $B$'nin satırları, $\varphi^{-1}(e_1), \dots, \varphi^{-1}(e_n)$ vektörlerini $C$'nin satırları yapın. $\mathbb{Z}^m$'den bir homomorfizma $e_i$'lerin görüntüleriyle belirlenir. Bu yüzden $\varphi(x) = xB$ ve $\varphi^{-1}(y) = yC$'dir.
2. Her $x$ için $x = \varphi^{-1}(\varphi(x)) = xBC$ olur. Bu yüzden $BC = I_m$'dir ve aynı biçimde $CB = I_n$'dir.
3. $\mathbb{Q}$ üzerinde bir çarpımın rankı her çarpanın rankından büyük olamaz. Bir $m \times n$ matrisin rankı da $\min(m, n)$'den büyük olamaz. $BC = I_m$ eşitliğinden $m \leq \min(m, n)$, yani $m \leq n$ çıkar. $CB = I_n$ eşitliğinden $n \leq m$ çıkar.
:::

::: solution exr:fab-full-rank
1. @thm:fab-subgroup-free gereğince $H$'nin $k \leq n$ vektörden oluşan bir tabanı vardır. Satırları bu vektörler olan $k \times n$ matrisi $A$ olarak alın ve $PAQ = D$ onun Smith biçimi olsun. @lem:fab-change-presentation lemmasının ispatına göre $H = R(A) = R(D) Q^{-1}$'dir. $D$'nin satırları $d_1 e_1, \dots, d_k e_k$'dir. Bu yüzden $d_i e_i Q^{-1}$ vektörleri $H$'yi gerer. $f_i = e_i Q^{-1}$ alın, yani $Q^{-1}$'in satırları. @prop:fab-unimodular gereğince bunlar $\mathbb{Z}^n$'nin bir tabanını oluşturur. $d_i$'ler $0$ değildir, çünkü $d_i f_i$ biçimindeki $k$ vektör rankı $k$ olan bir grubu gerer.
2. $f_1, \dots, f_n$ tabanında bölüm grubu $\mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_k \times \mathbb{Z}^{n-k}$'dir. Bu grup ancak ve ancak $k = n$ ise sonludur.
:::

::: solution exr:fab-subgroups-all-orders
$G$'yi $\mathbb{Z}/p_i^{a_i}$ gruplarının çarpımı olarak yazın. O zaman $m = \prod_i p_i^{b_i}$'dir ve $b_i$ üsleri $0 \leq b_i \leq a_i$ olacak biçimde seçilebilir, çünkü $m$'deki her asalın kuvveti $|G|$'deki kuvvetinden büyük değildir. Devirli $\mathbb{Z}/p_i^{a_i}$ grubunun mertebesi $p_i^{b_i}$ olan $\langle p_i^{a_i - b_i} \rangle$ alt grubu vardır ve bu alt grupların çarpımının mertebesi $m$'dir. Mertebesi 12 olan $A_4$'ün mertebesi 6 olan bir alt grubu yoktur (@exr:alt-a4-no-six).
:::

::: solution exr:fab-exponent-element
1. $mn(g + h) = n(mg) + m(nh) = 0$ olduğundan, $g + h$'nin mertebesi $r$, $mn$'yi böler. $r(g + h) = 0$ eşitliğinden $rg = -rh \in \langle g \rangle \cap \langle h \rangle$ çıkar. Bu alt grubun mertebesi $m$'yi ve $n$'yi böler, dolayısıyla alt grup $\{0\}$'dır. Yani $rg = 0$ ve $rh = 0$'dır, bu da $m \mid r$ ve $n \mid r$ demektir. $\gcd(m, n) = 1$ olduğundan $mn \mid r$'dir.
2. Üs, mertebelerin en küçük ortak katıdır. Bu yüzden bir $g$ elemanının mertebesi, $p_i^{a_i}$ ile bölünebilen $p_i^{a_i} s$ biçimindedir. O zaman @prop:grp-order-of-power gereğince $s g$'nin mertebesi tam olarak $p_i^{a_i}$'dir.
3. 2\. maddedeki elemanların mertebeleri ikişer ikişer aralarında asaldır. 1. madde $k - 1$ kez uygulanınca toplamlarının mertebesi $p_1^{a_1} \cdots p_k^{a_k} = e$ olur.
:::

::: solution exr:fab-units-two
1. $j = 0$ için $5 = 1 + 4$'tür. $u$ tek sayı olmak üzere $5^{2^j} = 1 + 2^{j+2} u$ ise şu elde edilir:
$$ 5^{2^{j+1}} = 1 + 2^{j+3} u + 2^{2j+4} u^2 \equiv 1 + 2^{j+3} u \pmod{2^{j+4}} , $$
çünkü $2j + 4 \geq j + 4$'tür. $u$ tek sayı olduğundan $2^{j+3} u \equiv 2^{j+3} \pmod{2^{j+4}}$'tür.
2. $j = k - 2$ ile 1. madde $5^{2^{k-2}} \equiv 1 \pmod{2^k}$ verir. $j = k - 3$ ile $5^{2^{k-3}} \equiv 1 + 2^{k-1} \not\equiv 1 \pmod{2^k}$ verir. Yani mertebe $2^{k-2}$'dir.
3. $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$ grubunda mertebesi 2 olan elemanlar $(1, 0)$, $(0, 2^{k-3})$ ve $(1, 2^{k-3})$'tür. Bunlar $2^k$ modülünde $-1$, $5^{2^{k-3}} \equiv 2^{k-1} + 1$ ve $-(2^{k-1} + 1) \equiv 2^{k-1} - 1$'dir.
:::

::: solution exr:fab-uniqueness-direct
$j = 1$ ile @thm:fab-uniqueness gereğince $|G[p]| = p^{c_1}$'dir. Burada $c_1$, $a_i \geq 1$ olan $a_i$'lerin sayısıdır, yani $p$'nin kuvveti olan elemanter bölenlerin sayısıdır. $\mathbb{Z}/2 \times \mathbb{Z}/8$ için $|G[2]| = 4$, $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$ için $|G[2]| = 8$'dir. Bu yüzden izomorf değildirler. $\mathbb{Z}/2 \times \mathbb{Z}/8$ ve $\mathbb{Z}/4 \times \mathbb{Z}/4$ için ikisinde de $|G[2]| = 4$'tür. Ama $|G[4]|$ birincide $2 \cdot 4 = 8$, ikincide $4 \cdot 4 = 16$'dır.
:::

::: solution exr:fab-smith-1861
1. $y = Q^{-1} x$ alın. Bu, ancak ve ancak $x$ tam sayı vektörü ise tam sayı vektörüdür. O zaman $Ax = b$ denklemi $D y = Pb$ olur, yani her $i$ için $d_i y_i = (Pb)_i$'dir. $\det A \neq 0$ olduğundan bütün $d_i \neq 0$'dır. Bu yüzden ancak ve ancak her $i$ için $d_i \mid (Pb)_i$ ise bir tam sayı çözümü vardır.
2. $N = |\det A|$ olsun. Sistemin ancak ve ancak $b$, sütunların gerdiği $A\mathbb{Z}^n$ alt grubunda ise bir tam sayı çözümü vardır. @prop:adjugate gereğince $A \operatorname{adj} A = (\det A) I$'dır, bu yüzden $N \mathbb{Z}^n \subseteq A \mathbb{Z}^n$'dir. $0 \leq b_i < N$ olan $b$'ler $N\mathbb{Z}^n$'nin $N^n$ yan kümesini temsil eder ve bunlardan $A\mathbb{Z}^n$'de olanlar, $A\mathbb{Z}^n$ içindeki yan kümeleri temsil eder. Sayıları, $A$'nın devriğine uygulanan @prop:fab-index-det gereğince $[A\mathbb{Z}^n : N\mathbb{Z}^n] = N^n / N = N^{n-1}$'dir.
3. İlk denklem $x = 3 - 2y$ verir ve ikinci denklem $18 - 4y = 10$ olur. Yani $y = 2$ ve $x = -1$'dir. İkinci sistemde $2x + 4y$ çifttir ve $1$ olamaz.
:::

::: solution exr:fab-basis-theorem
1. $G = \langle g \rangle + K$ ve $\langle g \rangle \cap K = \{0\}$ ise @thm:sdp-internal-direct gereğince $G \cong \langle g \rangle \times K$'dir. $K$ daha küçüktür. Bu yüzden tümevarımla devirli grupların çarpımıdır ve $G$ de öyledir.
2. $x \notin \langle g \rangle$ alın ve $k \geq 1$, $p^k x \in \langle g \rangle$ olan en küçük sayı olsun. Bu sayı vardır, çünkü $x$'in mertebesi $p$'nin bir kuvvetidir. $h = p^{k-1} x$ alın. $p \nmid c$ ise $cg$'nin mertebesi $p^a$'dır. O zaman $ph = cg$'nin mertebesi $p^a$ ve $h$'nin mertebesi $p^{a+1}$ olur. Bu, $g$'nin seçimiyle çelişir.
3. $p h' = ph - cg = 0$'dır ve $h \notin \langle g \rangle$ olduğundan $h' \notin \langle g \rangle$'dir. Bu yüzden $\langle h' \rangle$'nin mertebesi $p$'dir ve $\langle g \rangle$ ile yalnızca $0$'da kesişir. $p^{a-1} g \in \langle h' \rangle$ olsaydı, $\langle g \rangle \cap \langle h' \rangle = \{0\}$ içinde olurdu, ki bu yanlıştır. Böylece $g + \langle h' \rangle$, $\bar G = G / \langle h' \rangle$ içinde mümkün olan en büyük mertebeye, yani $p^a$'ya sahiptir. Tümevarımla $\bar G = \langle \bar g \rangle + \bar K$ ve $\langle \bar g \rangle \cap \bar K = \{0\}$'dır. $K$, $\bar K$'nın $G$'deki ters görüntüsü olsun. O zaman $\langle g \rangle + K = G$'dir. $mg \in K$ ise $m \bar g \in \bar K \cap \langle \bar g \rangle$ olur. Yani $m \bar g = 0$, dolayısıyla $p^a \mid m$ ve $mg = 0$'dır. Böylece $\langle g \rangle \cap K = \{0\}$'dır.
:::
