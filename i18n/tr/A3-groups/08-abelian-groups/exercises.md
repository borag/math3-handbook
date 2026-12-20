---
title: Alıştırmalar
source: content/A3-groups/08-abelian-groups/exercises.md
source_hash: "dd1a28a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fab-order-36 {level=1}
Mertebesi 36 olan değişmeli grupları izomorfizma farkıyla sıralayın. Her birini elemanter bölenleriyle ve değişmez çarpanlarıyla verin.
:::

::: exercise exr:fab-which-iso {level=1}
Mertebesi 72 olan aşağıdaki gruplardan hangileri izomorftur?
$$ \mathbb{Z}/6 \times \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/36, \qquad \mathbb{Z}/4 \times \mathbb{Z}/18, \qquad \mathbb{Z}/3 \times \mathbb{Z}/24 . $$
:::

::: exercise exr:fab-convert {level=1}
1. Değişmez çarpanları $2, 6, 60$ olan grubun elemanter bölenlerini bulun.
2. Elemanter bölenleri $2, 4, 3, 9, 5$ olan grubun değişmez çarpanlarını bulun.
:::

::: exercise exr:fab-smith-two {level=1}
$A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ matrisinin Smith biçimini satır ve sütun işlemleriyle bulun ve minörlerle kontrol edin. $\mathbb{Z}^2 / R(A)$ hangi gruptur?
:::

::: exercise exr:fab-torsion-examples {level=1}
Her grubun burulma alt grubunu bulun.

1. $\mathbb{Z} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\mathbb{R}^\times$, sıfırdan farklı gerçek sayıların çarpma altındaki grubu.
3. $\mathbb{C}^\times$ ve bu grubun mertebesi 4'ü bölen elemanları.
:::

::: exercise exr:fab-primitive-root {level=1}
$2$'nin 11 ve 13 modülünde ilkel kök olduğunu, 7 modülünde ise olmadığını gösterin. 17 modülünde bir ilkel kök bulun.
:::

::: exercise exr:fab-count {level=1}
Mertebesi 1000 olan kaç değişmeli grup vardır? Mertebesi 360 olan kaç tane? Farklı $p$ ve $q$ asalları için mertebesi $p^2 q^3$ olan kaç tane?
:::

::: exercise exr:fab-smith-three {level=2}
Şu matrisin Smith biçimini bulun:
$$ A = \begin{pmatrix} 6 & 4 & 2 \\ 4 & 8 & 6 \\ 2 & 6 & 10 \end{pmatrix} , $$
ve $\mathbb{Z}^3 / R(A)$ grubunu bulun. Mertebesinin $\det A$ olduğunu kontrol edin.
:::

::: exercise exr:fab-z3-quotient {level=2}
$L \leq \mathbb{Z}^3$ alt grubu $(2, 2, 2)$, $(0, 4, 4)$ ve $(0, 0, 6)$ ile gerilsin. $\mathbb{Z}^3 / L$ grubunun değişmez çarpanlarını ve elemanter bölenlerini bulun. Ayrıca yan kümesinin mertebesi mümkün olan en büyük değeri alan bir $\mathbb{Z}^3$ vektörü bulun.
:::

::: exercise exr:fab-units-small {level=2}
$U(15)$, $U(16)$, $U(20)$ ve $U(24)$ gruplarını devirli grupların çarpımı olarak yazın. Bunlardan hangileri izomorftur?
:::

::: exercise exr:fab-index-triangular {level=2}
$a, c \geq 1$ ve $b$ tam sayılar olsun ve $L \leq \mathbb{Z}^2$ alt grubu $(a, 0)$ ve $(b, c)$ ile gerilsin. Smith biçimini kullanmadan doğrudan şunu gösterin: her $(x, y) \in \mathbb{Z}^2$ noktası $L$ modülünde, $0 \leq x' < a$ ve $0 \leq y' < c$ koşullarını sağlayan tek bir $(x', y')$ noktasına denktir. Buradan @prop:fab-index-det önermesinin söylediği gibi $[\mathbb{Z}^2 : L] = ac = \det$ olduğunu çıkarın.
:::

::: exercise exr:fab-q-not-fg {level=2}
$\mathbb{Q}$ toplamsal grubunun sonlu üreteçli olmadığını gösterin. İpucu: sonlu bir kesirler kümesinin ortak bir paydası vardır.
:::

::: exercise exr:fab-q-not-free {level=2}
1. $\mathbb{Q}$'nun sıfırdan farklı herhangi iki elemanının, ikisi birden $0$ olmayan $m, n$ tam sayılarıyla $ma + nb = 0$ bağıntısını sağladığını gösterin.
2. $\mathbb{Q}$'nun burulmasız ama serbest olmadığını çıkarın. Bu neden @cor:fab-torsion-free ile çelişmez?
:::

::: exercise exr:fab-exponent-small {level=2}
$\mathbb{Z}/4 \times \mathbb{Z}/6$, $U(21)$ ve $S_4$ gruplarının üssünü bulun. Bu üç grubun hangisinde mertebesi üse eşit olan bir eleman vardır?
:::

::: exercise exr:fab-smith-compute {level=2 compute=true}
`smith` paketini şu matris üzerinde kullanın:
$$ A = \begin{pmatrix} 4 & 6 & 8 & 2 \\ 2 & 6 & 4 & 8 \\ 6 & 12 & 12 & 10 \end{pmatrix} . $$

1. $PAQ = D$ olacak biçimde $P$, $D$ ve $Q$ matrislerini bulun ve $\det P$ ile $\det Q$ değerlerinin $\pm 1$ olduğunu elle kontrol edin.
2. `Structure` ile $\mathbb{Z}^4 / R(A)$ grubunu okuyun.
3. $D$ matrisinin köşegenindeki sıfırı, $A$'nın satırları arasındaki bir bağıntıyla açıklayın.
:::

::: exercise exr:fab-rank-matrices {level=3}
@thm:fab-rank-invariant için ikinci bir ispat verin. $\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$ bir izomorfizma olsun.

1. $\varphi(x) = xB$ ve $\varphi^{-1}(y) = yC$ olacak biçimde $m \times n$ boyutlu bir $B$ ve $n \times m$ boyutlu bir $C$ tam sayı matrisinin var olduğunu gösterin.
2. $BC = I_m$ ve $CB = I_n$ olduğunu gösterin.
3. $B$ ve $C$'yi $\mathbb{Q}$ üzerinde matris olarak düşünün ve A1'deki matrisin rankını kullanarak $m = n$ olduğu sonucunu çıkarın.
:::

::: exercise exr:fab-full-rank {level=3}
$H$, $\mathbb{Z}^n$'nin bir alt grubu olsun.

1. $d_1 f_1, \dots, d_k f_k$ listesi $H$'nin bir tabanı olacak biçimde, $\mathbb{Z}^n$'nin bir $f_1, \dots, f_n$ tabanının ve $k \leq n$, $d_i \geq 1$ olmak üzere $d_1 \mid \dots \mid d_k$ tam sayılarının var olduğunu gösterin.
2. $\mathbb{Z}^n / H$ grubunun ancak ve ancak $H$'nin rankı $n$ ise sonlu olduğunu çıkarın.
:::

::: exercise exr:fab-subgroups-all-orders {level=3}
$G$ sonlu bir değişmeli grup olsun ve $m$ sayısı $|G|$'yi bölsün. $G$'nin mertebesi $m$ olan bir alt grubu olduğunu gösterin. Elemanter bölenleri kullanın. Bunun değişmeli olmayan gruplar için geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:fab-exponent-element {level=3}
Yapı teoremini kullanmadan, sonlu bir değişmeli $G$ grubunun mertebesi $G$'nin üssüne eşit olan bir elemanı olduğunu ispatlayın.

1. $g$ ve $h$ elemanlarının mertebeleri $m$ ve $n$ olsun ve $\gcd(m, n) = 1$ olsun. $g + h$ elemanının mertebesinin $mn$ olduğunu gösterin.
2. $e = p_1^{a_1} \cdots p_k^{a_k}$ üs olsun. Her $i$ için mertebesi $p_i^{a_i}$ ile bölünen bir eleman olduğunu gösterin ve mertebesi tam olarak $p_i^{a_i}$ olan bir eleman bulun.
3. Bu elemanları toplayın.
:::

::: exercise exr:fab-units-two {level=3}
$k \geq 3$ olsun.

1. Her $j \geq 0$ için $5^{2^j} \equiv 1 + 2^{j+2} \pmod{2^{j+3}}$ olduğunu ispatlayın.
2. $5$'in $2^k$ modülünde mertebesinin $2^{k-2}$ olduğunu çıkarın.
3. $U(2^k)$ grubunun mertebesi 2 olan tam olarak üç elemanı olduğunu gösterin ve bu elemanları bulun.
:::

::: exercise exr:fab-uniqueness-direct {level=3}
$G$ sonlu bir değişmeli grup ve $p$ bir asal olsun. $G$'nin $p$'nin kuvveti olan elemanter bölenlerinin sayısının $\log_p |G[p]|$ olduğunu gösterin. Bunu kullanarak $\mathbb{Z}/2 \times \mathbb{Z}/8 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$ olduğunu gösterin. $\mathbb{Z}/2 \times \mathbb{Z}/8$ ve $\mathbb{Z}/4 \times \mathbb{Z}/4$ gruplarında $2$ ile sıfırlanan eleman sayısının aynı olduğunu gösterin ve ikisini birbirinden ayıran bir sayım bulun.
:::

::: exercise exr:fab-smith-1861 {level=4 source=smith1861}
Smith, tam sayılarda $Ax = b$ doğrusal denklem sistemlerini inceledi. $A$, $\det A \neq 0$ olan $n \times n$ boyutlu bir tam sayı matrisi olsun ve $b \in \mathbb{Z}^n$ bir sütun olsun.

1. $PAQ = D$ Smith biçimini kullanarak, $Ax = b$ sisteminin ancak ve ancak her $i$ için $d_i$ sayısı $Pb$'nin $i$. elemanını bölüyorsa bir $x \in \mathbb{Z}^n$ çözümü olduğunu gösterin.
2. Sistemin tam sayı çözümü olduğu $b$ vektörleri arasında, her $i$ için $0 \leq b_i < |\det A|$ olanların sayısının $|\det A|^{n-1}$ olduğunu gösterin.
3. $2x + 4y = 6$, $6x + 8y = 10$ sistemini tam sayılarda çözün ve $2x + 4y = 1$, $6x + 8y = 0$ sisteminin tam sayı çözümü olmadığını gösterin.
:::

::: exercise exr:fab-basis-theorem {level=4 source=frobeniusstickelberger1879}
Sonlu bir değişmeli $p$-grubu $G$ için @cor:fab-elementary sonucunun varlık kısmını matris kullanmadan, $|G|$ üzerinden tümevarımla ispatlayın.

1. $g \in G$, mertebesi en büyük olan bir eleman olsun ve mertebesi $p^a$ olsun. $\langle g \rangle \cap K = \{0\}$ ve $\langle g \rangle + K = G$ olacak biçimde bir $K$ alt grubu bulmanın yeterli olduğunu gösterin.
2. $G \neq \langle g \rangle$ olsun. $h \notin \langle g \rangle$ ve $ph \in \langle g \rangle$ olacak biçimde bir $h$ olduğunu gösterin. $ph = cg$ yazın ve $p^a$'nın en büyük oluşunu kullanarak $p \mid c$ olduğunu gösterin.
3. $h$ yerine $h' = h - (c/p) g$ alın. Böylece $h'$ elemanının mertebesi $p$ olur ve $h' \notin \langle g \rangle$ olur. $g + \langle h' \rangle$ elemanının mertebesi hâlâ $p^a$ olan $G / \langle h' \rangle$ grubuna tümevarımı uygulayın ve tümleyeni $G$'ye geri taşıyın.
:::
