---
title: Uzayın izometrileri
source: content/G2-classical-geometry/03-space-isometries/01-isp-space.md
source_hash: "b2dd9d73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tornavidayla bir vidayı çevirin. Vidanın her noktası hem eksenin etrafında döner hem de eksen boyunca ilerler ve vida biçimini değiştirmez. Bu hareketin düzlemde bir karşılığı yoktur. Bu kısımda uzayın bütün izometrilerini buluyoruz ve vida hareketi yeni türlerden biridir.

[Uzayın izometrisi]{.idx}, her $x$ ve $y$ noktası için $|f(x) f(y)| = |xy|$ olan bir $f \colon \mathbb{R}^3 \to \mathbb{R}^3$ dönüşümüdür. Burada $|xy| = \lVert x - y \rVert$. Tanım, @def:ipl-isometry tanımında $\mathbb{R}^2$ yerine $\mathbb{R}^3$ alınmış hâlidir. Bu uzaklıkla birlikte $\mathbb{R}^3$ uzayını $E^3$ ile gösteririz.

::: definition def:isp-orthogonal (Uzayın ortogonal grupları)
$O(3)$, ortogonal $3 \times 3$ matrislerin grubudur. $SO(3)$, determinantı $1$ olan matrislerden oluşan alt grubudur. $E(3)$, uzayın izometrilerinin grubudur.
:::

::: lean def:isp-orthogonal
:::

Bir $A$ ortogonal matrisi için $A^{\mathsf{T}} A = I$ olur, dolayısıyla $(\det A)^2 = 1$ ve $\det A = \pm 1$ bulunur.

::: proposition prop:isp-affine (Uzayın izometrileri afindir)
Bir $f \colon \mathbb{R}^3 \to \mathbb{R}^3$ dönüşümü ancak ve ancak $O(3)$ içinde bir $A$ matrisi ve bir $b$ vektörü için $f(x) = Ax + b$ ise bir izometridir. $(A, b)$ ikilisi tektir.
:::

::: proof
$A$ ortogonal olmak üzere $x \mapsto Ax + b$ dönüşümü uzaklıkları korur, çünkü $\lVert Ax - Ay \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$.

Tersine, $f$ bir izometri olsun, $b = f(0)$ ve $g(x) = f(x) - b$ alalım. O zaman $g$, $g(0) = 0$ olan bir izometridir, dolayısıyla her $x$ için $\lVert g(x) \rVert = \lVert x \rVert$ olur.
$$\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2\, x \cdot y + \lVert y \rVert^2$$
özdeşliğinden ve aynı özdeşliğin $g(x)$ ile $g(y)$ için yazılmasından $g(x) \cdot g(y) = x \cdot y$ elde ederiz. Yani $g(\mathbf{e}_1)$, $g(\mathbf{e}_2)$, $g(\mathbf{e}_3)$ ortonormaldir. Sütunları bunlar olan ortogonal matris $A$ olsun ve $h = A^{\mathsf{T}} g$ alalım. O zaman $h$ iç çarpımları korur ve her $\mathbf{e}_i$ vektörünü sabit tutar, dolayısıyla her $i$ için $h(x) \cdot \mathbf{e}_i = h(x) \cdot h(\mathbf{e}_i) = x \cdot \mathbf{e}_i$ olur. $h(x)$ ile $x$ vektörlerinin koordinatları aynıdır, yani $h(x) = x$ ve $f(x) = Ax + b$ bulunur. $b$ vektörü $f(0)$ değerine eşittir ve $A$ matrisinin sütunları $f(\mathbf{e}_i) - b$ vektörleridir, bu yüzden ikili tektir.
:::

::: lean prop:isp-affine
:::

Böylece Bölüm 2'deki $(A, b)(A', b') = (AA', Ab' + b)$ kuralı uzayda da geçerlidir ve $E(3)$, ötelemelerin ve $O(3)$ grubunun yarı direkt çarpımıdır. @def:ipl-direct tanımındaki gibi, $\det A = 1$ ise izometri yön koruyandır, $\det A = -1$ ise yön değiştirendir.

## Düzlemlere göre yansımalar

$\Pi$ bir düzlem, $P$ bu düzlemin bir noktası ve $\mathbf{n}$ de $\Pi$ düzleminin bir birim normal vektörü olsun. $\Pi$ düzlemine göre yansıma şu dönüşümdür:
$$\sigma_\Pi(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
Doğrusal kısmı, A1'deki $I - 2 \mathbf{n} \mathbf{n}^{\mathsf{T}}$ Householder matrisidir (@def:householder-reflection) ve determinantı $-1$'dir. @prop:ipl-reflection-facts önermesinin ispatı kelimesi kelimesine geçerlidir. $\sigma_\Pi$ dönüşümü yön değiştiren bir izometridir, sabit tuttuğu noktalar tam olarak $\Pi$ düzleminin noktalarıdır ve $\sigma_\Pi \sigma_\Pi = \mathrm{id}$ olur. $P \ne Q$ ise $|xP| = |xQ|$ olan noktalar bir düzlem oluşturur. Bu düzlem $PQ$ doğru parçasının orta dikme düzlemidir ve ona göre yansıma $P$ ile $Q$ noktalarının yerini değiştirir.

::: theorem thm:isp-four-reflections (Dört yansıma teoremi) {lean="none: the proof is long and is left to a later pass"}
Uzayın her izometrisi, düzlemlere göre en çok dört yansımanın çarpımıdır.
:::

::: proof
$f$ bir izometri olsun ve $p_0 = 0$, $p_1 = \mathbf{e}_1$, $p_2 = \mathbf{e}_2$, $p_3 = \mathbf{e}_3$ alalım. $g_0 = f$ olsun. Sırayla $k = 0, 1, 2, 3$ için, $g_k(p_k) = p_k$ ise $r_k = \mathrm{id}$ alalım. Değilse $r_k$, $g_k(p_k)$ ile $p_k$ noktalarının orta dikme düzlemine göre yansıma olsun. $g_{k+1} = r_k g_k$ olsun.

$g_{k+1}$ dönüşümünün $p_0, \ldots, p_k$ noktalarını sabit tuttuğunu tümevarımla gösteririz. Her $j < k$ için $g_k$ dönüşümünün $p_j$ noktasını sabit tuttuğunu varsayalım. O zaman $|p_j\, g_k(p_k)| = |g_k(p_j)\, g_k(p_k)| = |p_j p_k|$ olur, yani $p_j$ noktası $g_k(p_k)$ ve $p_k$ noktalarına aynı uzaklıktadır. Bu nokta $r_k$ yansımasının aynası üzerindedir ve $r_k$ onu sabit tutar. Ayrıca $r_k$, $g_k(p_k)$ noktasını $p_k$ noktasına taşır. Böylece $g_{k+1}$, $p_0, \ldots, p_k$ noktalarını sabit tutar.

Şimdi $g_4 = r_3 r_2 r_1 r_0 f$ dönüşümü $0$ noktasını ve üç taban vektörünü sabit tutar. @prop:isp-affine gereğince bu dönüşüm $x \mapsto Ax + b$ biçimindedir ve $b = g_4(0) = 0$, $A \mathbf{e}_i = \mathbf{e}_i$ olduğundan birim dönüşümdür. Dolayısıyla $f = r_0 r_1 r_2 r_3$ olur.
:::

İspat, dört yansımanın yeterli olduğunu gösterir, çünkü aynı düzlemde olmayan dört nokta bir izometriyi belirler. Böyle dört noktada aynı değerleri alan iki izometri eşittir ve ispat aynıdır.

$k$ yansımanın çarpımının determinantı $(-1)^k$'dır. Bu yüzden yön koruyan bir izometri $0$, $2$ ya da $4$ yansımanın çarpımıdır, yön değiştiren bir izometri ise $1$ ya da $3$ yansımanın çarpımıdır. @sec:isp-rotations kısmı, bazı yön koruyan izometriler için dördünün de gerektiğini gösterir.

## İzometri türleri

$\ell$ birim yön vektörü $\mathbf{u}$ olan bir doğru ve $P$ de $\ell$ üzerinde bir nokta olsun. Bir [doğru etrafında dönme]{.idx} şöyle tanımlanır: $\ell$ etrafında $\theta$ açısıyla dönme, $\ell$ üzerindeki her noktayı sabit tutar. $\ell$ doğrusuna dik her düzlemde noktaları, düzlemin $\ell$ ile kesiştiği nokta etrafında, $\mathbf{u}$ vektörünün ucundan bakıldığında saat yönünün tersine $\theta$ kadar döndürür. $\mathbf{v} \times \mathbf{w} = \mathbf{u}$ olan $\mathbf{v}, \mathbf{w}, \mathbf{u}$ ortonormal tabanında bu dönüşüm $x \mapsto P + R_{\mathbf{u}, \theta}(x - P)$ dönüşümüdür ve $R_{\mathbf{u}, \theta}$ doğrusal dönüşümünün matrisi şudur:
$$\begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$
Bu matris ortogonaldir ve determinantı $1$'dir. Aynı dönüşümün standart tabandaki matrisini de $R_{\mathbf{u}, \theta}$ ile göstereriz. $\mathbf{u}$ etrafında $\theta$ kadar dönme, $-\mathbf{u}$ etrafında $-\theta$ kadar dönmedir.

::: definition def:isp-screw (Vida hareketi)
**Vida hareketi** (screw motion), bir $\ell$ doğrusu etrafında $\theta \ne 0$ açısıyla dönmenin ardından, $\ell$ doğrusuna paralel bir $\mathbf{t} \ne 0$ vektörü kadar ötelemedir. $\ell$ doğrusu onun eksenidir.
:::

::: lean def:isp-screw
:::

::: definition def:isp-rotary-reflection (Dönel yansıma)
**Dönel yansıma** (rotary reflection), bir $\ell$ doğrusu etrafında $\theta \ne 0$ açısıyla dönmenin ardından, $\ell$ doğrusuna dik bir $\Pi$ düzlemine göre yansımadır. $\theta = \pi$ olan dönel yansıma, $\ell$ doğrusunun $\Pi$ ile kesiştiği $C$ noktasına göre **noktaya göre yansıma** (point reflection) olur, yani $x \mapsto 2C - x$ dönüşümüdür.
:::

::: lean def:isp-rotary-reflection
:::

İkinci tanımda iki dönüşüm değişmelidir, birinci tanımda dönme ile öteleme de öyledir. Noktaya göre yansıma için $C = 0$ ve $\ell$ doğrusunu $z$ ekseni alın: $\pi$ kadar dönme $(x, y, z) \mapsto (-x, -y, z)$ dönüşümüdür, ardından $xy$ düzlemine göre yansıma $(-x, -y, -z)$ verir.

Uzayda [kayan yansıma]{.idx sub="uzayda"}, bir $\Pi$ düzlemine göre yansımanın ardından $\Pi$ düzlemine paralel bir $\mathbf{t} \ne 0$ vektörü kadar ötelemedir. @fig:isp-screw içindeki resim bir vida hareketini ve kuvvetlerini gösterir. Şekil her adımda $\theta$ kadar döner ve $\mathbf{t}$ kadar yükselir, bu yüzden köşeleri eksen etrafında helisler üzerinde bulunur.

::: figure fig:isp-screw {fig=g2-isp-screw width=0.5}
Bir üçgen ve onun, $s$ vida hareketinin $s, s^2, \ldots, s^6$ kuvvetleri altındaki görüntüleri. Burada $s$, düşey $\ell$ ekseni etrafında $\pi/3$ kadar döner ve sabit bir adım kadar yükselir. Gri eğri, bir köşenin helisidir.
:::

Bir sonraki kısmın sonundaki @thm:isp-classification, listenin eksiksiz olduğunu gösterir. Uzayın yön koruyan bir izometrisi birim dönüşüm, öteleme, dönme ya da vida hareketidir. Yön değiştiren bir izometrisi ise yansıma, kayan yansıma ya da dönel yansımadır.

::: check chk:isp-space
1. $x + y + z = 3$ düzlemine göre yansımayı bir formül olarak bulun.
2. $(x, y, z) \mapsto (y, x, z)$ dönüşümü yön koruyan mı, yön değiştiren mi? Adını söyleyin.
3. $C = (1, 2, 3)$ noktasına göre yansımayı bulun ve onu bir dönel yansıma olarak yazın.
:::
