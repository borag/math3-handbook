---
title: İzometrilerin afin dönüşümler olarak ifadesi
source: content/G2-classical-geometry/02-plane-isometries/03-ipl-affine.md
source_hash: "2e99e4b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x \mapsto Ax + b$ dönüşümleri, $A$ bir matris ve $b$ bir vektör olmak üzere, düzlemin afin dönüşümleridir; Bölüm 5 bunları inceler. Şimdi her izometrinin, ortogonal bir $A$ matrisiyle, böyle bir dönüşüm olduğunu gösteriyoruz.

::: theorem thm:ipl-affine (İzometriler afindir)
Bir $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ dönüşümü ancak ve ancak bir [[orthogonal-matrix|ortogonal matris]] $A$ ve bir $b$ vektörü için $f(x) = Ax + b$ ise bir izometridir. $(A, b)$ ikilisi tektir: $b = f(O)$ ve $A$'nın sütunları $f(1, 0) - b$ ile $f(0, 1) - b$'dir.
:::

::: proof
$A$ ortogonal ise $\lVert (Ax + b) - (Ay + b) \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$ olur, bu yüzden $x \mapsto Ax + b$ bir izometridir.

Tersine, $f$ bir izometri olsun, $b = f(O)$ ve $g(x) = f(x) - b$ alalım. O zaman $g$, $g(O) = O$ olan bir izometridir, dolayısıyla her $x$ için $\lVert g(x) \rVert = \lVert x \rVert$ olur. Şu eşitlikten
$$\lVert g(x) - g(y) \rVert^2 = \lVert g(x) \rVert^2 - 2\, g(x) \cdot g(y) + \lVert g(y) \rVert^2$$
ve $g$ olmadan yazılmış aynı eşitlikten $g(x) \cdot g(y) = x \cdot y$ buluruz. $\mathbf{e}_1 = (1, 0)$ ve $\mathbf{e}_2 = (0, 1)$ olsun. $g(\mathbf{e}_1)$ ve $g(\mathbf{e}_2)$ vektörleri ortonormaldir, bu yüzden bu vektörleri sütun olarak alan $A$ matrisi ortogonaldir. $g(x)$'in bu tabandaki koordinatları $g(x) \cdot g(\mathbf{e}_i) = x \cdot \mathbf{e}_i = x_i$'dir. Böylece $g(x) = x_1 g(\mathbf{e}_1) + x_2 g(\mathbf{e}_2) = Ax$ ve $f(x) = Ax + b$ olur. $b$ ve sütunlar için verilen formüller ikilinin tek olduğunu gösterir.
:::

::: lean thm:ipl-affine
:::

İspatta işi iç çarpım gördü. Stanisław Mazur ve Stanisław Ulam 1932'de, bir gerçek normlu uzaydan bir başkasının üzerine giden her izometrinin afin olduğunu, hiç iç çarpım kullanmadan ispatladı [@mazurulam1932].

::: definition def:ipl-orthogonal-group (Ortogonal gruplar)
Matris çarpımıyla birlikte ortogonal $2 \times 2$ matrislerin kümesine **ortogonal grup** (orthogonal group) denir ve $O(2)$ ile gösterilir. Bu grubun determinantı $1$ olan matrislerden oluşan alt grubuna **özel ortogonal grup** (special orthogonal group) denir ve $SO(2)$ ile gösterilir.
:::

::: lean def:ipl-orthogonal-group
:::

Bunlar gruptur: iki ortogonal matrisin çarpımı ortogonaldir ve $A$'nın tersi $A^{\mathsf{T}}$'dir. $\det(A^{\mathsf{T}} A) = 1$ olduğundan, bir ortogonal matrisin determinantı $1$ ya da $-1$'dir. Bir $\varphi$ açısı için şunu tanımlayalım:
$$S_\varphi = \begin{pmatrix} \cos 2\varphi & \sin 2\varphi \\ \sin 2\varphi & -\cos 2\varphi \end{pmatrix}.$$

::: proposition prop:ipl-o2 (O(2)'nin elemanları)
$SO(2)$'nin her elemanı bir $R_\theta$ dönme matrisidir. $O(2)$'nin determinantı $-1$ olan her elemanı bir $S_\varphi$ matrisidir ve $x \mapsto S_\varphi x$, $O$'dan geçen ve yönü $(\cos\varphi, \sin\varphi)$ olan doğruya göre yansımadır.
:::

::: proof
Bir ortogonal $A$ matrisinin ilk sütunu bir $(\cos\theta, \sin\theta)$ birim vektörüdür. İkinci sütun ona dik bir birim vektördür, yani $(-\sin\theta, \cos\theta)$ ya da $(\sin\theta, -\cos\theta)$'dır. Birinci durumda $A = R_\theta$ ve $\det A = 1$ olur. İkinci durumda $\det A = -1$ ve $\varphi = \theta/2$ için $A = S_\varphi$ olur. $\mathbf{u} = (\cos\varphi, \sin\varphi)$ ve $\mathbf{n} = (-\sin\varphi, \cos\varphi)$ olsun. İki kat açı formülleri $S_\varphi \mathbf{u} = \mathbf{u}$ ve $S_\varphi \mathbf{n} = -\mathbf{n}$ verir. $O$'dan geçen ve yönü $\mathbf{u}$ olan doğruya göre yansıma, $\mathbf{u}$ ve $\mathbf{n}$ üzerinde aynı etkiyi yapar, dolayısıyla iki doğrusal dönüşüm eşittir.
:::

::: lean prop:ipl-o2
:::

::: definition def:ipl-euclidean-group (Öklid grubu)
Çarpım olarak bileşke alınmak üzere, düzlemin izometrilerinin kümesine **Öklid grubu** (Euclidean group) denir ve $E(2)$ ile gösterilir.
:::

::: lean def:ipl-euclidean-group
:::

@thm:ipl-three-reflections gereğince her izometrinin tersi de bir izometridir, bu yüzden $E(2)$ bir gruptur. @thm:ipl-affine gereğince $E(2)$'nin bir elemanını $(A, b)$ ikilisi olarak yazarız. Önce $x \mapsto A'x + b'$, sonra $x \mapsto Ax + b$ uygulandığında bileşke $x \mapsto AA'x + (Ab' + b)$ olur, yani
$$(A, b)(A', b') = (AA', Ab' + b).$$
Bu, A3'teki [[semidirect-product|yarı direkt çarpımın]] kuralıdır.

::: proposition prop:ipl-semidirect (Yarı direkt çarpım olarak E(2)) {lean="none: this library has not stated it yet"}
Ötelemeler, $E(2)$'nin $\mathbb{R}^2$'ye izomorf bir $T$ normal alt grubunu oluşturur. $O$'yu sabit bırakan izometriler, $O(2)$'ye izomorf bir alt grup oluşturur. $E(2)$ grubu, $A$'nın $\mathbb{R}^2$ üzerinde $\mathbf{v} \mapsto A\mathbf{v}$ ile etki ettiği $\mathbb{R}^2 \rtimes O(2)$ yarı direkt çarpımıdır.
:::

::: proof
$(A, b) \mapsto A$ dönüşümü, çarpım kuralı gereğince $E(2)$'den $O(2)$ üzerine örten bir homomorfizmadır. Çekirdeği $(I, b)$ ikililerinin kümesidir, yani ötelemelerdir, bu yüzden $T$ normaldir. $(A, 0)$ ikilileri, $T$ ile yalnızca birim elemanda kesişen bir alt grup oluşturur. Her ikili bir çarpımdır: $(A, b) = (I, b)(A, 0)$. @thm:sdp-internal-semidirect gereğince $E(2)$, $T$'nin bu alt grupla yarı direkt çarpımıdır ve etki $(A, 0)(I, \mathbf{v})(A, 0)^{-1} = (I, A\mathbf{v})$ ile verilir.
:::

$A$'nın determinantı izometrileri iki türe ayırır.

::: definition def:ipl-direct (Yön koruyan ve yön değiştiren izometriler)
$\det A = 1$ ise $x \mapsto Ax + b$ izometrisine **yön koruyan izometri** (direct isometry), $\det A = -1$ ise **yön değiştiren izometri** (opposite isometry) denir.
:::

::: lean def:ipl-direct
:::

Öteleme ve dönme yön koruyandır. Yansıma yön değiştirendir: @prop:ipl-reflection-facts ispatında doğrusal kısmı, determinantı $-1$ olan $I - 2\mathbf{n}\mathbf{n}^{\mathsf{T}}$ Householder matrisidir. Yön koruyan bir izometri her üçgenin yönünü korur, yön değiştiren bir izometri ise @fig:ipl-opening içindeki resimde olduğu gibi onu ters çevirir.

::: corollary cor:ipl-orientation (Yansımaları saymak) {lean="none: this library has not stated it yet"}
$k$ yansımanın çarpımı, $k$ çift ise yön koruyan, $k$ tek ise yön değiştirendir. Dolayısıyla hiçbir izometri hem çift sayıda hem de tek sayıda yansımanın çarpımı olamaz.
:::

::: proof
$(A, b) \mapsto \det A$ dönüşümü $E(2)$'den $\{1, -1\}$ üzerine örten bir homomorfizmadır ve her yansımayı $-1$'e gönderir.
:::

Özellikle, bir yansıma hiçbir zaman iki yansımanın çarpımı değildir ve bir dönme hiçbir zaman bir ya da üç yansımanın çarpımı değildir.

::: check chk:ipl-affine
1. $P = (1, 2)$ etrafındaki $\rho_{P, \pi/2}$ dönmesini $x \mapsto Ax + b$ biçiminde yazın.
2. Satırları $(3/5, 4/5)$ ve $(4/5, -3/5)$ olan matris $SO(2)$'de midir? Değilse ayna doğrusunu bulun.
3. $E(2)$'de $(R_{\pi/2}, (1, 0))(I, (0, 1))$ çarpımını hesaplayın.
:::
