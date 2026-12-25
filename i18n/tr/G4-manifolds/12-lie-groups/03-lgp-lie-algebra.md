---
title: Lie cebiri
source: content/G4-manifolds/12-lie-groups/03-lgp-lie-algebra.md
source_hash: "1ca81017"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:lgp-affine ile verilen afin grup üzerinde @sec:lgp-lie-groups, bir tabanı $(1, 0)$ noktasında öteleyerek $E_1 = a \, \partial/\partial a$ ve $E_2 = a \, \partial/\partial b$ alanlarını bulmuştu. $E_1 = (a, 0)$ ve $E_2 = (0, a)$ ile @eq:vff-bracket-coordinates gereğince bunların parantezi şudur:
$$ [E_1, E_2] = DE_2 \cdot E_1 - DE_1 \cdot E_2 = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} a \\ 0 \end{pmatrix} - \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 0 \\ a \end{pmatrix} = \begin{pmatrix} 0 \\ a \end{pmatrix} = E_2 . $$
İki ötelenmiş alanın parantezi yine ötelenmiş bir alandır. Bu kısım bunun her zaman olduğunu gösterir ve $e$ noktasındaki teğet uzayı bir cebire dönüştürür.

## Sol değişmez alanlar

::: definition def:lgp-left-invariant (Sol değişmez vektör alanı)
Bir $G$ Lie grubu üzerindeki bir $X$ vektör alanı her $g, h \in G$ için $d(L_g)_h X(h) = X(gh)$ koşulunu sağlıyorsa, $X$'e **sol değişmez vektör alanı** (left-invariant vector field) denir. Başka bir deyişle, $X$ her $g$ için kendisiyle $L_g$-ilişkilidir.
:::

::: lean def:lgp-left-invariant
:::

$S^1$ üzerinde sol değişmez alanlar $\partial_\theta$'nın sabit katlarıdır, çünkü bir dönme bir noktadaki $\partial_\theta$'yı başka bir noktadaki $\partial_\theta$'ya taşır. Afin grupta $L_{(c, d)}$'nin Jacobi matrisi $cI$'dır, bu yüzden bir sol değişmez alan $X(ca, cb + d) = c X(a, b)$ eşitliğini sağlar. $(a, b) = (1, 0)$ ile bu, $X(c, d) = c X(1, 0)$ demektir. Dolayısıyla sol değişmez alanlar, $u$ ve $v$ sabit olmak üzere $u E_1 + v E_2$ bileşimleridir. @fig:lgp-left-invariant her grupta bir alan çizer.

::: figure fig:lgp-left-invariant {fig=g4-lgp-left-invariant width=1.0}
Sol değişmez alanlar. (a) $S^1$ üzerinde $\partial_\theta$ alanı, her noktada aynı uzunlukta. (b) Afin grup, yani $a > 0$ yarı düzlemi, üzerinde $E_1 + E_2 = a(\partial/\partial a + \partial/\partial b)$ alanı. Ötelemeler okları uzattığı için oklar $a$ ile büyür. $(1, 0)$ noktasından geçen eğri, $t \mapsto (e^t, e^t - 1)$ integral eğrisidir.
:::

$v \in T_eG$ için $v^L(g) = d(L_g)_e v$ alanını $v^L$ ile gösteririz. Bunlar @prop:lgp-orientable içindeki $E_k$ alanlarıdır ve sonraki teorem, bunların bütün sol değişmez alanlar olduğunu gösterir.

::: definition def:lgp-lie-algebra (Lie cebiri)
Çarpık simetrik, yani $[y, x] = -[x, y]$ olan ve aşağıdaki Jacobi özdeşliğini sağlayan bir $[\cdot, \cdot] \colon \mathfrak{g} \times \mathfrak{g} \to \mathfrak{g}$ çift doğrusal dönüşümüyle (parantezle) birlikte bir $\mathfrak{g}$ gerçek vektör uzayına **Lie cebiri** (Lie algebra) denir. Jacobi özdeşliği şudur:
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 . $$
:::

::: lean def:lgp-lie-algebra
:::

Bir manifold üzerindeki pürüzsüz vektör alanları $\mathfrak{X}(M)$, @thm:vff-bracket-jacobi gereğince sonsuz boyutlu bir Lie cebiri oluşturur. Vektörel çarpımla birlikte $\mathbb{R}^3$ uzayı, vektörel çarpımın @prop:vff-rotation-brackets ispatındaki Jacobi özdeşliği gereğince bir Lie cebiridir. Parantezi $0$ olan her vektör uzayı değişmeli bir Lie cebiridir. $[A, B] = AB - BA$ komütatörüyle birlikte $M(n, \mathbb{R})$ uzayı bir Lie cebiridir: Jacobi özdeşliğinin on iki çarpımını açın, altı çift hâlinde sadeleşirler.

::: theorem thm:lgp-lie-algebra (Bir Lie grubunun Lie cebiri)
$G$ bir Lie grubu olsun.

1. Her $v \in T_eG$ için $v^L$ alanı pürüzsüz ve sol değişmezdir. Her sol değişmez $X$ alanı $X(e)^L$'ye eşittir, bu yüzden $v \mapsto v^L$, $T_eG$'den sol değişmez alanlar uzayının üzerine bir doğrusal izomorfizmadır.
2. İki sol değişmez alanın parantezi sol değişmezdir.
3. Böylece $[v, w] = [v^L, w^L](e)$, $T_eG$ üzerinde bir Lie cebiri yapısı tanımlar ve $[v, w]^L = [v^L, w^L]$ olur.
:::

::: proof
1. $v^L$ alanı, $v_k = v$ için @prop:lgp-orientable içindeki $E_k$ alanıdır, dolayısıyla pürüzsüzdür. $g, h \in G$ için zincir kuralı ve $L_g \circ L_h = L_{gh}$ şunu verir:
$$ d(L_g)_h \, v^L(h) = d(L_g)_h \, d(L_h)_e \, v = d(L_{gh})_e \, v = v^L(gh) , $$
yani $v^L$ sol değişmezdir. $X$ sol değişmezse $X(g) = X(g e) = d(L_g)_e X(e) = X(e)^L(g)$ olur. $v \mapsto v^L$ dönüşümü doğrusaldır, $v^L(e) = v$ olduğundan birebirdir ve ispatladığımız üzere sol değişmez alanların üzerine örtendir.
2. $X$ ve $Y$ sol değişmez olsun. Her $g$ için ikisi de kendileriyle $L_g$-ilişkilidir. @thm:vff-bracket-jacobi içindeki 4. madde gereğince $[X, Y]$ kendisiyle $L_g$-ilişkilidir, yani sol değişmezdir.
3. 1\. ve 2. maddeler gereğince, $u = [v^L, w^L](e) = [v, w]$ için $[v^L, w^L] = u^L$ olur. Yani 1. maddedeki izomorfizma, $T_eG$'nin parantezini alanların parantezine taşır. Alanların parantezi çift doğrusal ve çarpık simetriktir, Jacobi özdeşliğini de sağlar (@thm:vff-bracket-jacobi), dolayısıyla $T_eG$'nin parantezi de bunları sağlar.
:::

::: lean thm:lgp-lie-algebra
:::

Bu parantezle birlikte $T_eG$ uzayına $G$ **Lie grubunun Lie cebiri** (Lie algebra of a Lie group) denir ve bu cebir $\mathfrak{g}$ ya da $\operatorname{Lie}(G)$ ile gösterilir. Boyutu $G$'nin boyutudur. Afin grup için kısmın başındaki hesap, $(1, 0)$ noktasında $v_1 = \partial/\partial a$ ve $v_2 = \partial/\partial b$ için $[v_1, v_2] = v_2$ olduğunu söyler. $T^n$ gibi değişmeli bir grupta sol değişmez alanlar, parantezleri sıfır olan açı alanlarının sabit bileşimleridir. Bu yüzden $\mathfrak{t}^n = \mathbb{R}^n$'nin parantezi $0$'dır.

## Matris grupları ve komütatör

Matris gruplarında parantezin bir formülü vardır.

::: proposition prop:lgp-commutator (Bir matris grubunun parantezi komütatördür) {lean="none: this library has not stated it yet"}
$\mathrm{GL}_n(\mathbb{R})$'nin Lie cebiri, $[A, B] = AB - BA$ parantezi ile $\mathfrak{gl}(n, \mathbb{R}) = M(n, \mathbb{R})$'dir. $H$ bir matris Lie grubu olsun. O zaman $\mathfrak{h} = T_I H$ komütatör altında kapalıdır ve $\mathfrak{h}$'nin parantezi komütatördür.
:::

::: proof
$\mathrm{GL}_n(\mathbb{R})$ grubu $M(n, \mathbb{R})$ içinde açıktır, bu yüzden her noktadaki teğet uzayı $M(n, \mathbb{R})$'dir. @sec:lgp-lie-groups gereğince $d(L_g)(A) = gA$, yani $A^L(g) = gA$. Bu, $M(n, \mathbb{R})$ üzerindeki bir doğrusal dönüşümün kısıtlamasıdır ve $g$ noktasındaki türevi $K$'yı $KA$'ya gönderir. @eq:vff-bracket-coordinates gereğince
$$ [A^L, B^L](g) = DB^L(g) \, A^L(g) - DA^L(g) \, B^L(g) = (gA)B - (gB)A = g(AB - BA) . $$
$g = I$ için bu $AB - BA$'dır.

$\iota \colon H \to \mathrm{GL}_n(\mathbb{R})$ içerme dönüşümü olsun ve $A \in T_I H$ alalım. $h \in H$ için $H$'nin sol ötelemesi, $\mathrm{GL}_n(\mathbb{R})$'nin sol ötelemesinin kısıtlamasıdır. Dolayısıyla $A$'nın $H$ üzerindeki sol değişmez alanı $h \mapsto hA$'dır ve $\mathrm{GL}_n(\mathbb{R})$ üzerindeki $A^L$ ile $\iota$-ilişkilidir. @thm:vff-bracket-jacobi içindeki 4. madde gereğince, $H$ üzerinde böyle iki alanın parantezi $[A^L, B^L]$ ile $\iota$-ilişkilidir. $I$ noktasında bu, $\mathfrak{h}$ içinde $A$ ile $B$'nin parantezinin $AB - BA$ olduğunu söyler. Dolayısıyla $AB - BA$, $T_I H$ içindedir.
:::

@prop:lgp-dimensions tablosu artık şu Lie cebirlerini verir: çarpık simetrik matrislerin $\mathfrak{so}(n)$ cebiri, izi $0$ olan matrislerin $\mathfrak{sl}(n, \mathbb{R})$ cebiri, $\mathfrak{u}(n)$ ve $\mathfrak{su}(n)$. Hepsinde parantez komütatördür. Doğrudan kontroller uyuşur: $A^{\mathsf{T}} = -A$ ve $B^{\mathsf{T}} = -B$ ise $(AB - BA)^{\mathsf{T}} = BA - AB$ olur ve $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ eşitliği her $A$ ve $B$ için $\operatorname{tr}[A, B] = 0$ verir. Afin grubun matris biçiminde $v_1 = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ ve $v_2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ için $v_1 v_2 - v_2 v_1 = v_2$ olur, kısmın ilk hesabında bulunduğu gibi.

## Boyutu üç olan üç Lie cebiri

$\mathbf{w} \in \mathbb{R}^3$ için $\hat{\mathbf{w}}$, $\hat{\mathbf{w}} \mathbf{x} = \mathbf{w} \times \mathbf{x}$ olan çarpık simetrik matris olsun (@sec:smf-rotations).

::: proposition prop:lgp-so3-cross (Dönme cebiri vektörel çarpımdır)
$\mathbf{w} \mapsto \hat{\mathbf{w}}$ dönüşümü, $\mathbb{R}^3$'ten $\mathfrak{so}(3)$'ün üzerine bir doğrusal izomorfizmadır ve $[\hat{\mathbf{a}}, \hat{\mathbf{b}}] = (\mathbf{a} \times \mathbf{b})^\wedge$ olur. Yani $\mathfrak{so}(3)$, vektörel çarpımla birlikte $\mathbb{R}^3$'tür.
:::

::: proof
Çarpık simetrik bir $3 \times 3$ matrisin köşegen üstünde üç serbest elemanı vardır. Bunlar işaret farkıyla $\mathbf{w}$'nin elemanlarıdır, dolayısıyla dönüşüm bir izomorfizmadır. $\mathbf{x} \in \mathbb{R}^3$ için vektörel çarpımın Jacobi özdeşliği şunu verir:
$$ [\hat{\mathbf{a}}, \hat{\mathbf{b}}] \mathbf{x} = \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) - \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) = (\mathbf{a} \times \mathbf{b}) \times \mathbf{x} . $$
:::

::: lean prop:lgp-so3-cross
:::

$A_1 = \hat{\mathbf{e}}_1$, $A_2 = \hat{\mathbf{e}}_2$, $A_3 = \hat{\mathbf{e}}_3$ ile bu şöyle yazılır:
$$ [A_1, A_2] = A_3 , \qquad [A_2, A_3] = A_1 , \qquad [A_3, A_1] = A_2 . $$ {#eq:lgp-so3-brackets}
Bölüm 5'teki $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$ dönme alanları, $\mathbf{x} \mapsto \hat{\mathbf{a}} \mathbf{x}$ doğrusal alanlarıdır. Ama @prop:vff-rotation-brackets onlara eksi işaretli $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ parantezini vermişti. $V_{\mathbf{a}}$ alanları grubun üzerinde değil, $\mathbb{R}^3$ üzerindedir ve işareti @sec:lgp-actions açıklar.

$SU(2)$ grubunun Lie cebiri, izi $0$ olan çarpık Hermitsel matrislerin $\mathfrak{su}(2)$ cebiridir. @eq:lgp-quaternion-matrix bunu, gerçek kısmı $0$ olan $bi + cj + dk$ kuaterniyonlarıyla özdeşleştirir. Bunlar üzerinde $ij - ji = 2k$ olur ve döngüsel olarak böyle sürer. Dolayısıyla $X_1 = \frac{1}{2}\varphi(i)$, $X_2 = \frac{1}{2}\varphi(j)$, $X_3 = \frac{1}{2}\varphi(k)$ için $[X_1, X_2] = X_3$, $[X_2, X_3] = X_1$, $[X_3, X_1] = X_2$ olur. Bunlar @eq:lgp-so3-brackets parantezleridir. $X_k \mapsto A_k$ dönüşümü, $SU(2) = S^3$ ile $SO(3)$ farklı manifoldlar olsa da, $\mathfrak{su}(2) \cong \mathfrak{so}(3)$ Lie cebirlerinin bir izomorfizmasıdır. Arkasındaki grup dönüşümünü @sec:lgp-su2-so3 bulur.

$\mathfrak{sl}(2, \mathbb{R})$ cebirinin tabanı şudur:
$$ H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} , \quad E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} , \quad F = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} , \qquad [H, E] = 2E , \quad [H, F] = -2F , \quad [E, F] = H . $$ {#eq:lgp-sl2-brackets}
Bu cebir $\mathfrak{so}(3)$'e izomorf değildir. $\mathfrak{sl}(2, \mathbb{R})$ içinde $Y \mapsto [H, Y]$ dönüşümünün $2$ özdeğerli bir $E$ özvektörü vardır. $\mathfrak{so}(3)$ içinde $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$ dönüşümünün $0$ dışında gerçek özdeğeri yoktur, çünkü $\mathbf{a} \times \mathbf{y}$, $\mathbf{y}$'ye ortogonaldir. Bir izomorfizma, bir dönüşümü aynı özdeğerlere sahip ötekine taşırdı.

## Değişmez formlar

$G$ üzerinde bir $k$-form $\omega$, her $g$ için $L_g^* \omega = \omega$ ise sol değişmezdir. Böyle bir form, alanlarda olduğu gibi, $e$ noktasındaki değeriyle, yani $\mathfrak{g}$ üzerinde alterne bir $k$-formla belirlenir. $d$ geri çekmelerle değişmeli olduğu için $d\omega$ da sol değişmezdir. Dolayısıyla sol değişmez formlar, de Rham kompleksinin içinde sonlu boyutlu bir komplekstir. $\mathfrak{g}$'nin $[v_i, v_j] = \sum_k c^k_{ij} v_k$ olan bir $v_1, \dots, v_n$ tabanını ve dual sol değişmez $1$-formlar $\theta^1, \dots, \theta^n$'yi alın. $\theta^k(v_j^L)$ fonksiyonları sabittir, bu yüzden @eq:dfm-invariant-formula, $d\theta^k(v_i^L, v_j^L) = -c^k_{ij}$ verir, yani
$$ d\theta^k = -\sum_{i < j} c^k_{ij} \, \theta^i \wedge \theta^j . $$ {#eq:lgp-maurer-cartan}
Kompakt ve bağlantılı bir Lie grubunda bu küçük kompleks, Bölüm 10'daki de Rham gruplarını hesaplar: $H^k(G)$, sol değişmez formların kohomolojisidir. Fikir Cartan'a dayanır [@cartan1929] ve ispatsız aktarıyoruz. İki örneğin gösterdiği gibi, topolojiden bir soruyu $\mathfrak{g}$ üzerinde doğrusal cebire indirger.

$T^n$ simidinde bütün $c^k_{ij}$ sıfırdır, bu yüzden değişmez formlar üzerinde $d = 0$ olur ve $H^k(T^n)$'nin boyutu, $\mathbb{R}^n$ üzerindeki alterne $k$-formların boyutu $\binom{n}{k}$'dir. $n = 2$ için bu, @prop:drc-torus ile verilen sonuçtur. Yukarıdaki $X_1, X_2, X_3$ tabanıyla $S^3 = SU(2)$ için @eq:lgp-maurer-cartan, $d\theta^1 = -\theta^2 \wedge \theta^3$, $d\theta^2 = -\theta^3 \wedge \theta^1$ ve $d\theta^3 = -\theta^1 \wedge \theta^2$ verir. Böylece $d$, değişmez $1$-formlar üzerinde birebirdir ve değişmez $2$-formların üzerine örtendir. O zaman $H^1 = H^2 = 0$ ve $H^3 \cong \mathbb{R}$ olur, $\theta^1 \wedge \theta^2 \wedge \theta^3$ sınıfı tarafından gerilir. @thm:drc-spheres bunu Mayer-Vietoris ile bulmuştu.

::: check chk:lgp-lie-algebra
1. Çarpma altında $\mathbb{R}_{>0}$ grubunun sol değişmez alanlarını bulun. $1$ noktasında değeri $1$ olan alanın $1$'den geçen integral eğrisini bulun.
2. $\mathbf{a} = (1, 0, 0)$ ve $\mathbf{b} = (0, 1, 1)$ için $[\hat{\mathbf{a}}, \hat{\mathbf{b}}]$'yi hem matrislerin komütatörü olarak hem de vektörel çarpımla hesaplayın.
3. @eq:lgp-sl2-brackets içinde $[E, F] = H$ olduğunu kontrol edin.
:::
