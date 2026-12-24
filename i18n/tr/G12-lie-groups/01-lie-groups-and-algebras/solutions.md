---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/01-lie-groups-and-algebras/solutions.md
source_hash: "628928c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gliea-opening
1. $R_x(\pi)$ ve $R_y(\pi)$, $(1, -1, -1)$ ve $(-1, 1, -1)$ köşegen matrisleridir. Birbiriyle değişmelidirler ve her biri kendisinin tersidir. Demek ki $P(\pi) = I$'dır. Formül $4\arcsin 1 = 2\pi$ verir; bu bir tam turdur ve o da $I$'dır.
2. $\sin^2 30^\circ = \frac14$ ve $4\arcsin\frac14 = 57.9^\circ$'dir.
3. $\sin^2\frac t2 \le \sin 0.25^\circ = 0.004363$ gerekir, dolayısıyla $\sin\frac t2 \le 0.06606$ ve $t \le 7.57^\circ$'dir.
:::

::: answer chk:gliea-classical
1. $A^{\mathsf{T}}A = I$, $\sum_k a_{kj}^2 = 1$ olduğunu söyler ve karmaşık sayıların kareleri birbirini götürebilir. Örneğin bütün $t$ için $\cosh^2 t + (-i\sinh t)^2 = 1$'dir.
2. $\bar X = -X$ olan $X \in \mathbb{H}$, dolayısıyla $X = xi + yj + zk$. Bu $X$'lerin @eq:gliea-quaternionic ile verilen karmaşık matrisleri, izi $0$ olan çarpık Hermitsel matrislerdir ve bu $\mathfrak{su}(2)$'dir.
3. $SU(2, 1)$ için $m = 3$'tür, dolayısıyla boyut $8$'dir. $Sp(4, \mathbb{R})$ için $n = 2$'dir, dolayısıyla boyut $10$'dur.
:::

::: answer chk:gliea-components
1. İki. @prop:gliea-connected gereğince $SO(3)$ bağlantılıdır ve determinantı $-1$ olan matrisler $-SO(3)$ yan kümesidir. Yalnızca $SO(3)$, $I$'yı içerir, dolayısıyla alt grup odur.
2. $\mathbb{R}^\times$ bağlantılı değildir. Açık alt grup birim bileşeni içerir ve burada ona eşittir.
3. Böyle bir alt grup yoktur. Sonlu bir alt grup ayrıktır, dolayısıyla @prop:gliea-components önermesinin 3. maddesi gereğince $Z(G) = \{e\}$'nin içindedir.
:::

::: answer chk:gliea-functor
1. Çekirdek, boyutu $0$ olan $2\pi\mathbb{Z}$'dir. Rank $1$'dir ve $1 - 1 = 0$'dır.
2. Hayır. @prop:gliea-constant-rank önermesinin 3. maddesi gereğince diferansiyeli, boyutu $3$ olan bir uzaydan boyutu $2$ olan bir uzaya giden birebir bir doğrusal dönüşüm olurdu.
3. $\mathbb{R}^2$ ve $\mathbb{R} \times U(1)$.
:::

::: answer chk:gliea-semidirect
1. $(b, R)(-R^{-1}b, R^{-1}) = (b - b, I)$ olduğundan $(b, R)^{-1} = (-R^{-1}b, R^{-1})$'dir.
2. Çarpımlar, ancak ve ancak bütün $h$ ve $n'$ için $\alpha_h(n') = n'$ ise uyuşur, dolayısıyla yalnızca aşikâr etki için.
3. $\delta(A)b' = Ab'$'dür, dolayısıyla parantez $(Ab' - A'b, \, AA' - A'A)$'dır.
:::

::: answer chk:gliea-adjoint
1. $a = e^{tx'}$ koyun ve $b$'nin $t = 0$'daki türevi $y'$ olsun. $(x, ay - bx)$'in türevi $(0, x'y - y'x)$'tir. Bu, $\operatorname{ad}(x', y')(x, y)$'dir. İki vektörün adlarının yerini değiştirin.
2. $\operatorname{Ad}(\exp X)X = e^{\operatorname{ad}X}X = X + [X, X] + \cdots = X$'tir. Ayrıca $\exp X$, $\exp tX$ ile değişmelidir.
3. $SU(2)$ bağlantılıdır, dolayısıyla çekirdek $\{I, -I\}$ merkezidir (@ex:gliea-center-sun).
:::

::: answer chk:gliea-complex
1. Hayır. Bu, karmaşık bir alt uzaydır, dolayısıyla $\mathfrak{g} \cap i\mathfrak{g} = \mathfrak{g} \ne 0$'dır ve toplam direkt değildir.
2. $i\mathbb{R}$. $\mathbb{C}$'de $0$'dan geçen her gerçek doğru bir gerçek formdur, dolayısıyla sonsuz sayıda vardır. Her biri boyutu $1$ olan değişmeli bir Lie cebiridir, dolayısıyla izomorfizma farkıyla yalnız bir tane vardır.
3. $\operatorname{Ad}(G)$ sınırlı değildir. Köşegeni $(1, -1)$ olan $H$ için $\operatorname{Ad}(\exp tH)$ dönüşümünün $e^{2t}$ özdeğeri vardır.
:::

::: answer chk:gliea-computing
1. Form $x_1x_1'$'dür. $A$ onu, ancak ve ancak $A$'nın birinci satırı $(1, 0)$ ya da $(-1, 0)$ ise korur. İkinci satır, son elemanı $0$ olmamak üzere serbesttir. Boyut $2$'dir.
2. $Sp(5)$, $\mathbb{R}^{20}$ üzerinde etki eder. $400$ bilinmeyen vardır ve dört form $4 \cdot 400 = 1600$ denklem verir.
3. Hayır. $\mathbb{R}$, $\mathbb{R}^2$ üzerinde, köşegeni $(1, \lambda)$, $0 < \lambda \le 1$ olan $A$ ile etki etsin. $\mathbb{R}$'nin üretecinin $\kappa$ değeri $1 + \lambda^2$ olduğundan, $\mathbb{R}^2 \rtimes \mathbb{R}$ cebirinin merkezi $0$, imzası $(1, 0)$'dır. @exr:gliea-bianchi gereğince farklı $\lambda$'lar farklı cebirler verir.
:::

## Alıştırmalar

::: solution exr:gliea-dims
$\dim U(2) = 4$, $\dim SU(4) = 16 - 1 = 15$, $\dim Sp(3) = 3 \cdot 7 = 21$ ve $\dim SO(7) = 7 \cdot 6/2 = 21$'dir. $Sp(3)$ ve $SO(7)$ grupları izomorf değildir. $Sp(3)$, $-I \ne I$'yı içerir ve $-I$ onun merkezindedir. $SO(7)$'nin merkezinin bir $A$ elemanı, $SO(7)$ içindeki, tam olarak iki elemanı $-1$ olan köşegen matrislerle değişmelidir. $j \ne k$ için $e_j$ ve $e_k$'nin düzlemi, böyle bir matrisin $-1$ olduğu uzaydır, dolayısıyla $A$ onu korur. Böyle iki düzlem $e_j$'nin doğrusunda kesişir, dolayısıyla $A$ köşegendir. $A$ bu düzlemlerdeki çeyrek dönmelerle değişmelidir, dolayısıyla $A = \pm I$'dır ve $\det A = 1$, $A = I$ verir. (Bölüm 10, Lie cebirlerinin de farklı olduğunu gösterir.)
:::

::: solution exr:gliea-plane-motions
Kısım 1.5 gereğince her izometri, $R \in O(2)$ olmak üzere $x \mapsto Rx + b$'dir, dolayısıyla $E(2)$, $\mathbb{R}^2 \times O(2)$ manifoldudur. $SO(2)$ çemberi ve onun $O(2) \setminus SO(2)$ yan kümesi bağlantılı ve açıktır, dolayısıyla $E(2)$'nin iki bileşeni $\mathbb{R}^2 \times SO(2)$ ve $\mathbb{R}^2 \times (O(2) \setminus SO(2))$'dir. Birincisi, ötelemelerden ve bütün noktalar çevresindeki dönmelerden oluşur. İkincisi, yansımalardan ve kayan yansımalardan, yani yön değiştiren dönüşümlerden oluşur.
:::

::: solution exr:gliea-affine
$X = xv_1 + yv_2$ olsun. $k \ge 1$ için $X^k$ matrisinin birinci satırı $(x^k, x^{k-1}y)$, ikinci satırı $0$'dır. Demek ki $x \ne 0$ için
$$ \exp X = \Big( e^x, \, \frac{e^x - 1}{x} y \Big) , $$
$x = 0$ için ise $\exp X = (1, y)$'dir. @ex:gliea-ad-affine gereğince $\operatorname{Ad}(a, b)$'nin $v_1, v_2$ tabanındaki matrisi $\begin{pmatrix} 1 & 0 \\ -b & a \end{pmatrix}$, $\operatorname{ad} X$'inki $D = \begin{pmatrix} 0 & 0 \\ -y & x \end{pmatrix}$'tir. Burada $D^k$'nin ikinci satırı $(-x^{k-1}y, x^k)$'dir. $x \ne 0$ için $e^D$ serisinin ikinci satırı $\big( -\frac{e^x - 1}{x}y, e^x \big)$'tir ve bu $(-b, a)$'dır. $x = 0$ için $(-y, 1)$'dir; bu da yine $(-b, a)$'dır.
:::

::: solution exr:gliea-centers
*$U(n)$.* $A$ merkezde olsun. $A$, $SU(n)$ ile değişmelidir, dolayısıyla $n \ge 2$ için @ex:gliea-center-sun örneğinin argümanı, bu kez $|z| = 1$ dışında bir koşul olmadan, $A = zI$ verir. $n = 1$ için grup değişmelidir. Demek ki $Z(U(n)) = \{ zI : |z| = 1 \}$'dir, yani bir çemberdir.

*$SO(4)$.* @exr:gliea-dims çözümündeki $SO(7)$ argümanı her $n \ge 3$ için işler, çünkü $l \ne k$ olmak üzere $e_j, e_k$'nin ve $e_j, e_l$'nin düzlemleri $e_j$'nin doğrusunda kesişir. Demek ki merkezî bir $A$, $I$ ya da $-I$'dır. $n = 4$ için ikisinin de determinantı $1$'dir. $SO(4)$'ün merkezi $\{I, -I\}$'dır.
:::

::: solution exr:gliea-gl-components
1. $p(z) = \det(I + z(A - I))$ polinomu için $p(0) = 1$ ve $p(1) = \det A \ne 0$'dır. Bu, sıfır polinomu değildir, dolayısıyla sonlu sayıda sıfırı vardır. Sonlu sayıda noktası çıkarılmış $\mathbb{C}$ düzlemi yol bağlantılıdır: $0$'dan $1$'e giden sonsuz sayıda çember yayından yalnızca sonlu sayıda olanı bir sıfıra rastlar. $0$'dan $1$'e giden ve sıfırlardan kaçınan bir $z(t)$ yolu boyunca $I + z(t)(A - I)$, $GL(n, \mathbb{C})$ içinde $I$'dan $A$'ya giden bir yoldur.
2. $\det A = d > 0$ olsun ve $D_s$, $(s, 1, \dots, 1)$ köşegen matrisi olsun. O zaman $D_{1/d}A \in SL(n, \mathbb{R})$'dir. Bu grup @prop:gliea-connected gereğince bağlantılıdır. Demek ki $A$, $GL(n, \mathbb{R})$ içinde $D_d$'ye, $D_d$ de $s$, $1$ ile $d$ arasında olmak üzere $D_s$ ile $I$'ya bağlanır. $\det A < 0$ olan matrisler $D_{-1} \cdot \{ \det > 0 \}$ yan kümesidir. Demek ki iki küme de bağlantılıdır. $\det$ sürekli olduğundan açıktırlar ve ortak elemanları yoktur.
:::

::: solution exr:gliea-un-quotient
1. Skalerler matrislerle değişmelidir, dolayısıyla $F$ bir homomorfizmadır. $B \in U(n)$ olsun ve $z^n = \det B$ olan bir $z$ seçin. O zaman $|z| = 1$, $\det(z^{-1}B) = 1$ ve $F(z^{-1}B, z) = B$'dir. Çekirdek $\{ (z^{-1}I, z) : z \in U(1), \, z^{-n} = 1 \}$'dir. $(z^{-1}I, z) \mapsto z$ dönüşümü onu $n$. dereceden birim köklere götürür; bunlar $n$ mertebeli devirli bir gruptur.
2. $D(w)$, $(w, 1, \dots, 1)$ köşegen matrisi olsun. $U(n)$'den $SU(n) \times U(1)$'e giden $B \mapsto \big( B \, D(\det B)^{-1}, \det B \big)$ dönüşümü pürüzsüzdür ve $(A, w) \mapsto A \, D(w)$ onun pürüzsüz tersidir. $n \ge 2$ için bu bir homomorfizma değildir.
3. $SU(n) \times U(1)$'in merkezi, $n \ge 2$ çemberin birleşimi olan $\{ (\zeta I, z) : \zeta^n = 1 \}$'dir. @exr:gliea-centers gereğince $U(n)$'nin merkezi tek bir çemberdir. Bir izomorfizma, merkezlerin bir homeomorfizmasını verirdi.
:::

::: solution exr:gliea-o2-normal
$m \ge 3$ için $N_m$, $2\pi/m$'nin katlarıyla yapılan dönmelerin grubu olsun. Bir $S$ yansıması ve bir $R$ dönmesi için $SRS^{-1} = R^{-1}$'dir. Demek ki $N_m$, $O(2)$'de normaldir. Sonludur, dolayısıyla ayrıktır. Merkezdeki bir dönme $R = R^{-1}$ koşulunu sağlar, dolayısıyla $R = \pm I$'dır. $m \ge 3$ olduğundan $N_m$ başka dönmeler de içerir. $O(2)$ grubu bağlantılı değildir, dolayısıyla @prop:gliea-components ile çelişki yoktur.
:::

::: solution exr:gliea-sp-intersection
@prop:gliea-quaternionic gereğince $A \in Sp(n)$, karmaşık $B$ matrisinin $B^*B = I$ ve $BJ = JB$ koşullarını sağladığını söyler. $v \in \mathbb{C}^{2n}$ için @eq:gliea-j, $J(v) = -J_n\bar v$ demektir. Demek ki $BJ = JB$, bütün $v$ için $BJ_n\bar v = J_n\bar B\bar v$ demektir ve bu $BJ_n = J_n\bar B$'dir. Üniter $B$ için $\bar B = (B^{\mathsf{T}})^{-1}$'dir. Demek ki koşul $BJ_nB^{\mathsf{T}} = J_n$'dir. Bu, $B^{\mathsf{T}} \in Sp(2n, \mathbb{C})$ olduğunu söyler. İki tarafın da tersini alın ve $J_n^{-1} = -J_n$'yi kullanın: $(B^{\mathsf{T}})^{-1}J_nB^{-1} = J_n$, dolayısıyla $J_n = B^{\mathsf{T}}J_nB$ elde ederiz. Adımlar tersine çevrilebilir. Demek ki $Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$'dir.
:::

::: solution exr:gliea-heisenberg
$(x, y, z)$, ancak ve ancak $xy' = x'y$ ise $(x', y', z')$ ile değişmelidir. Bu, yalnızca $x = y = 0$ ise bütün $x', y'$ için geçerlidir. Demek ki merkez $\{ (0, 0, z) \}$'dir.

$(x, y, z)$'nin tersi $(-x, -y, -z + xy)$'dir. O zaman $(x, y, z)(a, b, c)(x, y, z)^{-1}$ şudur:
$$ (x + a, \, y + b, \, z + c + xb)(-x, -y, -z + xy) = (a, \, b, \, c + xb - ya) . $$
Son eleman $z + c + xb - z + xy - (x + a)y$'dir. Formül $(a, b, c)$'ye göre doğrusaldır, dolayısıyla $\mathbb{R}^3$ Lie cebiri üzerinde $\operatorname{Ad}(x, y, z)(a, b, c)$ de budur. Bu, ancak ve ancak $x = y = 0$ ise bütün $a, b$ için $(a, b, c)$'dir ve bu merkezdir. @eq:gliea-ad için $g(0) = e$ ve $g'(0) = (x, y, z)$ olan bir $g(t)$ eğrisi alın. $\operatorname{Ad}(g(t))(a, b, c)$'nin türevi $(0, 0, xb - ya)$'dır. Taban vektörleri için $[x, y] = z$ olan parantez de aynısını verir.
:::

::: solution exr:gliea-ker-ad
$\mathfrak{g} = \mathfrak{so}(2)$, $Q$ çeyrek dönmesinin gerdiği bir doğrudur. Bir $R$ dönmesi $Q$ ile değişmelidir, dolayısıyla $\operatorname{Ad}(R) = 1$'dir. Bir $S$ yansıması için $SQS^{-1} = Q^{-1} = -Q$'dur, dolayısıyla $\operatorname{Ad}(S) = -1$'dir. Demek ki $\ker \operatorname{Ad} = SO(2)$'dir. $R \ne \pm I$ olan bir $R$ dönmesi için $SRS^{-1} = R^{-1} \ne R$ olduğundan merkez hiçbir yansıma içermez. Aynı formül gereğince merkezî bir dönme $\pm I$'dır ve bunlar bütün matrislerle değişmelidir. Demek ki merkez $\{I, -I\}$'dır.

$R \in SO(2)$ için $C_R$ ile birim dönüşümün $e$'deki diferansiyelleri aynıdır. Bunlar yalnızca birim bileşen üzerinde uyuşur. “$G$ bağlantılı olduğundan eşittirler” adımı bozulur.
:::

::: solution exr:gliea-dim-two
Değişmeli $\mathbb{R}^2$ cebiri $\mathbb{R}^2$'ye ve $U(1) \times U(1)$ simidine aittir. Biri kompakttır, öteki değildir. $[v_1, v_2] = v_2$ olduğundan, $[x, y] = y$ olan cebir, $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubuna aittir. Bu grup, bir yarı düzlem olarak, bağlantılıdır.
:::

::: solution exr:gliea-aut-heisenberg
$D$ bir otomorfizma olsun. $\mathfrak{n}_3$'ün merkezini $z$ gerer, dolayısıyla $\lambda \ne 0$ olmak üzere $Dz = \lambda z$'dir. $Dx = ax + cy + ez$ ve $Dy = bx + dy + fz$ yazın. O zaman $[Dx, Dy] = (ad - bc)z$'dir ve bu, $D[x, y] = \lambda z$ olmak zorundadır. Demek ki $\lambda = ad - bc$'dir. Tabanın öteki parantezleri iki tarafta da $0$'dır. Demek ki otomorfizmalar şu matrislerdir:
$$ \begin{pmatrix} a & b & 0 \\ c & d & 0 \\ e & f & ad - bc \end{pmatrix} , \qquad ad - bc \ne 0 . $$
Bunlar, $GL(3, \mathbb{R})$ içinde kapalı olan bir grup oluşturur. Demek ki bu bir matris Lie grubudur. Bir manifold olarak, boyutu $4 + 2 = 6$ olan $GL(2, \mathbb{R}) \times \mathbb{R}^2$'dir. @exr:gliea-gl-components gereğince iki bileşeni vardır.
:::

::: solution exr:gliea-momentum
$c \in \mathbb{R}^{1,3}$ ve $\Lambda \in O(1, 3)$ olmak üzere $g = (c, \Lambda)$ olsun ve $X$, ötelemelerin $V = \mathbb{R}^{1,3}$ idealinde olsun. @eq:gliea-conjugation gereğince $(0, \Lambda)$ ile eşleme, $X$ kadar ötelemeyi $\Lambda X$ kadar ötelemeye götürür. $(c, I)$ ile eşleme ötelemeleri değiştirmez. Demek ki $V$ üzerinde $\operatorname{Ad}(g)X = \Lambda X$'tir. $p$, $\ell$'nin $V$'ye kısıtlamasının $(p_0, \dots, p_3)$ satır vektörü olsun. $g \cdot \ell$'nin satır vektörü $p' = p\Lambda^{-1}$'dir.

$S = I_{1,3}$ koyun. Alıştırmanın sayısı $pSp^{\mathsf{T}}$'dir. $S^2 = I$ olduğundan, $\Lambda^{\mathsf{T}}S\Lambda = S$'den $\Lambda^{-1} = S\Lambda^{\mathsf{T}}S$ elde ederiz. Demek ki
$$ \Lambda^{-1}S(\Lambda^{-1})^{\mathsf{T}} = S\Lambda^{\mathsf{T}}S \cdot S \cdot S\Lambda S = S\Lambda^{\mathsf{T}}S\Lambda S = S \cdot S \cdot S = S . $$
O zaman $p'S(p')^{\mathsf{T}} = pSp^{\mathsf{T}}$'dir. Fizikte bu sayı, ışık hızının $1$ olduğu birimlerde, kütlenin karesidir.
:::

::: solution exr:gliea-sl2-real-forms
$\mathfrak{g}$'nin $\kappa$ Killing formu $4\operatorname{tr}(XY)$'nin kısıtlamasıdır ve $\mathfrak{g}$ üzerinde dejenere değildir: $\mathfrak{g}$'nin bir tabanı, formun dejenere olmadığı $\mathfrak{sl}(2, \mathbb{C})$'nin bir karmaşık tabanıdır.

*Durum 1: bir $X \in \mathfrak{g}$ için $\kappa(X, X) > 0$.* Bir matris olarak $X$'in özdeğerleri, $8\mu^2 = \kappa(X, X) > 0$ olmak üzere $\mu, -\mu$'dür. Demek ki $\mu$ gerçektir ve gerçek bir çarpan $\mu = 1$ yapar. Sonuca $H$ deyin. $\mathbb{C}^2$'nin özvektörlerden oluşan bir tabanında $H$ köşegendir ve orada $\operatorname{ad} H$'nin $\mathfrak{sl}(2, \mathbb{C})$ üzerindeki özdeğerleri $2, 0, -2$'dir. $\operatorname{ad} H$'nin $\mathfrak{g}$ üzerindeki matrisi gerçektir ve özdeğerleri aynıdır. Demek ki $\mathfrak{g}$'nin, $[H, E] = 2E$ ve $[H, F] = -2F$ olan $E, F \ne 0$ vektörleri vardır. Jacobi özdeşliği gereğince $[H, [E, F]] = 0$'dır, dolayısıyla $c$ gerçek olmak üzere $[E, F] = cH$'dir. $\mathfrak{sl}(2, \mathbb{C})$ içinde $E$ ve $F$ vektörleri iki matris biriminin sıfırdan farklı katlarıdır, dolayısıyla $c \ne 0$'dır. $F$'nin yerine $F/c$ koyun. O zaman $H, E, F$'nin parantezleri $\mathfrak{sl}(2, \mathbb{R})$'ninkilerdir.

*Durum 2: bütün $X \in \mathfrak{g}$ için $\kappa(X, X) \le 0$.* Dejenere olmayan ve hiçbir yerde pozitif olmayan bir form negatif tanımlıdır. @eq:kill-skew gereğince her $\operatorname{ad} X$, $-\kappa$'nın ortonormal bir tabanında çarpık simetriktir. Demek ki $\operatorname{ad}$, $\mathfrak{g}$'den $\mathfrak{so}(3)$'e bir homomorfizmadır. Çekirdeği $\mathfrak{g}$'nin merkezidir ve bu $0$'dır, çünkü merkezî bir vektör $\kappa$'nın çekirdeğindedir. İki cebirin de boyutu $3$'tür. Demek ki $\mathfrak{g} \cong \mathfrak{so}(3)$'tür. $\mathfrak{su}(2)$ cebiri de durum 2'dedir, dolayısıyla $\mathfrak{su}(2) \cong \mathfrak{so}(3) \cong \mathfrak{g}$'dir.
:::

::: solution exr:gliea-schur-commuting
*Üçgen biçim.* Birbiriyle değişmeli karmaşık matrislerin bir ailesinin ortak bir özvektörü vardır. Hepsi $I$'nın katıysa her vektör böyledir. Değilse ailedeki bir $S$'nin, uzayın tümü olmayan bir özuzayı vardır. Ötekiler $S$ ile değişmeli olduğundan bu özuzay onların altında değişmezdir ve boyut üzerinde tümevarım kullanırız. Bunu ortak özvektöre göre bölüm uzayına uygulayın ve böyle sürdürün. Demek ki aynı taban $\mathcal{A}$'nın bütün matrislerini üst üçgen yapar.

*Sınır.* [@mirzakhani1998] kaynağını izleriz. Birbiriyle değişmeli üst üçgen matrislerin bir $\mathcal{A}$ uzayının boyutunun en çok $\lfloor n^2/4 \rfloor + 1$ olduğunu $n$ üzerinde tümevarımla gösteririz. $n = 1$ için sınır $1$'dir. $n \ge 2$ olsun. $A \in \mathcal{A}$ için $A'$, ilk satırı ve ilk sütunu atılmış blok, $A''$ ise son satırı ve son sütunu atılmış blok olsun. Üçgensel matrisler için $A \mapsto A'$ ve $A \mapsto A''$ çarpımları korur, dolayısıyla bütün bu blokların $\mathcal{A}'$ ve $\mathcal{A}''$ uzayları birbiriyle değişmeli üçgensel matrislerden oluşur. Tümevarım gereğince boyutları en çok $k = \lfloor (n-1)^2/4 \rfloor + 1$'dir.

$A \mapsto A'$'nün $\mathcal{T}$ çekirdeği, $\mathcal{A}$'nın, yalnızca birinci satırı $t$ sıfırdan farklı olabilen matrislerinden oluşur. $A \mapsto A''$'nün $\mathcal{S}$ çekirdeği, yalnızca son sütunu $s$ sıfırdan farklı olabilen matrislerden oluşur. $T \in \mathcal{T}$ ve $S \in \mathcal{S}$ için $TS$'nin $(1, n)$ yerindeki elemanı $t \cdot s = \sum_i t_is_i$, öteki elemanları $0$'dır. Ayrıca $n \ge 2$ için $T$'nin son satırı $0$ olduğundan $(ST)_{ij} = s_iT_{nj} = 0$'dır. $TS = ST$ olduğundan $t \cdot s = 0$'dır. Demek ki $t$ satırları ve $s$ sütunları, $\mathbb{C}^n$'nin birbirini sıfırlayan alt uzaylarını oluşturur ve $\dim \mathcal{T} + \dim \mathcal{S} \le n$'dir. İki boyuttan biri en çok $\lfloor n/2 \rfloor$'dir. Buna karşılık gelen dönüşüm için rank formülü şunu verir:
$$ \dim \mathcal{A} \le k + \lfloor n/2 \rfloor = \lfloor (n-1)^2/4 \rfloor + \lfloor n/2 \rfloor + 1 = \lfloor n^2/4 \rfloor + 1 . $$
Son adım: $n = 2m$ için $m(m - 1) + m = m^2$'dir, $n = 2m + 1$ için $m^2 + m$'dir.

*Sınıra ulaşılır.* $p = \lfloor n/2 \rfloor$ ve $q = n - p$ olsun. $N$'nin sağ üst köşesinde serbest bir $p \times q$ blok, öteki yerlerinde $0$ olmak üzere bütün $cI + N$ matrislerini alın. Böyle iki $N$'nin çarpımı $0$'dır. Demek ki bu, boyutu $pq + 1 = \lfloor n^2/4 \rfloor + 1$ olan değişmeli bir cebirdir.
:::

::: solution exr:gliea-bianchi
*$\dim \mathfrak{g}' = 0$.* $\mathfrak{g}$ değişmelidir, dolayısıyla $\mathfrak{g} \cong \mathbb{R}^3$'tür.

*$\dim \mathfrak{g}' = 1$.* $\mathfrak{g}' = \mathbb{R}z$ olsun ve $\mathfrak{g}$ üzerinde çarpık simetrik bir $\beta \ne 0$ formuyla $[x, y] = \beta(x, y)z$ olsun. Boyut 3'te çarpık simetrik bir formun rankı 2'dir, dolayısıyla radikali, yani $\mathfrak{g}$'nin merkezi, bir doğrudur. $z$ merkezdeyse $\beta(x, y) = 1$ olan $x, y$ seçin. O zaman $[x, y] = z$ ve $\mathfrak{g} \cong \mathfrak{n}_3$'tür. Değilse, ölçeklemeden sonra bir $x$ için $[x, z] = z$'dir. $x, z$'nin gerdiği uzay, boyutu 2 olan değişmeli olmayan cebirdir. $\beta$ bu uzay üzerinde dejenere olmadığından $\mathbb{R}c$ merkezi onun içinde değildir. Demek ki $\mathfrak{g}$, değişmeli olmayan cebir ile $\mathbb{R}$'nin çarpımıdır.

*$\dim \mathfrak{g}' = 2$.* Önce, $\mathfrak{g}'$ değişmelidir. Değilse $[u, v] = v$ olan bir $u, v$ tabanı vardır. Her $\operatorname{ad} x$, $\mathfrak{g}'$'nün bir türetmesine kısıtlanır ve bu cebirin bütün türetmelerinin değerleri $\mathbb{R}v$ içindedir (@exr:lalg-der-two). Demek ki üçüncü bir $x$ taban vektörü için $[x, u]$, $[x, v]$ ve $[u, v]$, $\mathbb{R}v$ içindedir ve $\mathfrak{g}'$ bir doğru olurdu. Şimdi $x \notin \mathfrak{g}'$ alın. O zaman $\mathfrak{g}' = [x, \mathfrak{g}']$'dür, dolayısıyla $\operatorname{ad} x$'in $\mathfrak{g}' = \mathbb{R}^2$'ye kısıtlaması olan $A$ tersinirdir. Cebir, $\delta(1) = A$ olmak üzere $\mathbb{R}^2 \rtimes \mathbb{R}$'dir. Tersine, her tersinir $A$ böyle bir cebir verir. $\mathfrak{g}'$'nün başka bir tabanı $A$'yı eşler. $c \ne 0$, $w \in \mathfrak{g}'$ olmak üzere başka bir $x' = cx + w$ seçimi $A$'nın yerine $cA$ koyar. Bir izomorfizma $\mathfrak{g}'$'yü korur. Demek ki $A$ ve $B$'nin cebirleri, ancak ve ancak bir $c \ne 0$ için $B$, $cA$'ya eşlenik ise izomorftur. $0 < \lambda \le 1$ olan $(1, \lambda)$ köşegen matrisleri için özdeğerlerin oranı, bütün bu cebirlerin birbirinden farklı olduğunu gösterir. Demek ki sonsuz sayıda cebir vardır.

*$\dim \mathfrak{g}' = 3$.* $\mathfrak{g}$'yi $\mathbb{R}^3$ ile özdeşleştirin. Taban vektörlerinin parantezleri, $[x, y] = L(x \times y)$ olan bir $L$ doğrusal dönüşümünü belirler. $L$ örtendir, dolayısıyla tersinirdir. $x \in \mathfrak{g}$ için $\operatorname{tr} \operatorname{ad} x$ iz olsun. Parantezler üzerinde $0$'dır, dolayısıyla $\mathfrak{g}' = \mathfrak{g}$ üzerinde $0$'dır. $y \mapsto L(x \times y)$'nin izi $\sum_i L^{\mathsf{T}}e_i \cdot (x \times e_i) = x \cdot \sum_i e_i \times L^{\mathsf{T}}e_i$'dir. Bu, yalnızca $L$ simetrik ise bütün $x$ için $0$'dır. Demek ki döndürülmüş bir $e_1, e_2, e_3$ tabanı özvektörlerden oluşur ve
$$ [e_1, e_2] = \lambda_3 e_3 , \quad [e_2, e_3] = \lambda_1 e_1 , \quad [e_3, e_1] = \lambda_2 e_2 , \qquad \lambda_1 \lambda_2 \lambda_3 \ne 0 . $$
$c_1 = |\lambda_2\lambda_3|^{-1/2}$ ve aynı biçimde $c_2, c_3$ olmak üzere $f_i = c_ie_i$ koyun. O zaman $\lambda_i$, eski işaretiyle $\lambda_i c_jc_k/c_i = \pm 1$ olur. $x \mapsto -x$ dönüşümü üç işareti de değiştirir. Demek ki işaretleri, döngüsel bir sıra farkıyla, $(+, +, +)$ ya da $(+, +, -)$ alabiliriz. Birincisi $\mathfrak{so}(3)$'tür. İkincisi $\mathfrak{sl}(2, \mathbb{R})$'dir: orada $\kappa$'nın pozitif bir değeri vardır, örneğin $\kappa(e_1, e_1) = -2\lambda_2\lambda_3 = 2$. $\mathfrak{sl}(2, \mathbb{R})$ cebiri için $\mathfrak{g}' = \mathfrak{g}$'dir ve bu cebir $\mathfrak{so}(3)$ değildir, dolayısıyla ikincisi olmak zorundadır.
:::

::: solution exr:gliea-cubic
$e^{tX}$ eğrisi, ancak ve ancak bütün $v$ için $f(e^{tX}v)$, $t$'ye göre sabit ise grubun içindedir. Bunun $t$'deki türevi, $w = e^{tX}v$'de $df_w(Xw)$'dir. Demek ki Lie cebiri, bütün $v$ için $df_v(Xv) = 0$ olan $X$'lerden oluşur. Sol taraf, on katsayısı $X$'in dokuz elemanına göre doğrusal olan, $v$'ye göre bir kübik formdur. Program bunları, bir form üslerden katsayılara giden bir eşlem olmak üzere, yazar:

```go file=examples/G12/liealgebra/groups.go region=cubic
func (f Cubic) Equations() Matrix {
    row := map[[3]int]int{}
    eqs := Matrix{}
    for e, coeff := range f {
        for i := 0; i < 3; i++ {
            if e[i] == 0 {
                continue
            }
            // the term d/dx_i of the monomial times X[i][j] x_j
            for j := 0; j < 3; j++ {
                m := e
                m[i]--
                m[j]++
                r, ok := row[m]
                if !ok {
                    r = len(eqs)
                    row[m] = r
                    eqs = append(eqs, New(1, 9)[0])
                }
                x := eqs[r][3*i+j]
                x.Add(x, big.NewRat(coeff*int64(e[i]), 1))
            }
        }
    }
    return eqs
}
```

O zaman `Algebra(3, f.Equations())` Lie cebirinin bir tabanıdır.

$xyz$ için koşul $yz(Xv)_1 + xz(Xv)_2 + xy(Xv)_3 = 0$'dır. $y^2z$'nin katsayısı $X_{12}$'dir ve aynı biçimde köşegenin dışındaki bütün elemanlar $0$'dır. $xyz$'nin katsayısı izdir. Demek ki boyut $2$'dir: izi $0$ olan köşegen matrisler. $x^3 + y^3 + z^3$ için koşul $\sum_{i,j} v_i^2X_{ij}v_j = 0$'dır. Bütün $v_i^2v_j$ tek terimlileri birbirinden farklıdır, dolayısıyla $X = 0$'dır. Sıfır uzayı, ancak ve ancak doğrusal sistemin bir $9 \times 9$ minörü $0$ değilse $0$'dır. Bu, $x^3 + y^3 + z^3$ için geçerlidir, dolayısıyla sıfır polinomu olmayan bir polinomun sıfırlarının dışında geçerlidir. Demek ki üç değişkenli kübik formların çoğunun grubu ayrıktır. `examples/G12/liealgebra` testleri, katsayıları $-9$ ile $9$ arasında rastgele olan $100$ form için de $0$ bulur. Kuadratik formlar için boyut en az $3$'tür.
:::

::: solution exr:gliea-lean
İki taraf da iki çarpıma açılır. Ortadaki $g^{-1}g$ çarpanları sadeleşir.

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  simp only [Ring.lie_def, mul_sub, sub_mul, mul_assoc, Units.inv_mul_cancel_left]
```

Matris grupları için bu, $\operatorname{Ad}(g)$'nin parantezleri koruduğu ifadesidir.
:::
