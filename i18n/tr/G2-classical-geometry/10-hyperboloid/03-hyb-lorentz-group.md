---
title: Lorentz grubu
source: content/G2-classical-geometry/10-hyperboloid/03-hyb-lorentz-group.md
source_hash: "2e4ee4ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kürenin hareketleri ortogonal matrislerdir. $\mathbf{H}^2$'nin hareketleri ise Lorentz formunu ve üst kanadı koruyan matrislerdir. Bu kısımda bunu ispatlıyoruz ve @sec:sph-isometries içindeki gibi her hareketi yansımaların çarpımı olarak yazıyoruz.

::: definition def:hyb-lorentz-group (Lorentz grubu)
$A^{\mathsf{T}} J A = J$ koşulunu sağlayan gerçek $3 \times 3$ $A$ matrislerinin kümesine **Lorentz grubu** (Lorentz group) denir ve bu küme $\mathrm{O}(2,1)$ ile gösterilir. Bunun $\mathrm{O}^+(2,1)$ alt kümesi, $\mathrm{O}(2,1)$'in $A(\mathbf{H}^2) = \mathbf{H}^2$ olan $A$ matrislerinden oluşur.
:::

::: lean def:hyb-lorentz-group
:::

Koşul, bütün $x$ ve $y$ için $\langle A x, A y \rangle = \langle x, y \rangle$ olduğunu söyler. Bundan $\det A = \pm 1$ ve $A^{-1} = J A^{\mathsf{T}} J$ çıkar, dolayısıyla $\mathrm{O}(2,1)$, $\mathrm{GL}(3, \mathbb{R})$'nin bir alt grubudur (@def:grp-general-linear). Bir matris ancak ve ancak $c_i$ sütunları $\langle c_i, c_j \rangle = \langle e_i, e_j \rangle$ koşulunu sağlıyorsa bu gruptadır.

::: lemma lem:hyb-keep-sheet (Kanadı korumak) {lean="none: this library has not stated it yet"}
$A$, $\mathrm{O}(2,1)$ içinde olsun. $A$, $\mathbf{H}^2$'nin bir noktasını $\mathbf{H}^2$ içine götürürse $A(\mathbf{H}^2) = \mathbf{H}^2$ olur. Yani $A$ ancak ve ancak $a_{33} > 0$ ise $\mathrm{O}^+(2,1)$ içindedir.
:::

::: proof
$p$ ve $A p$, $\mathbf{H}^2$ içinde olsun ve $x$ de $\mathbf{H}^2$ içinde olsun. O zaman $\langle A x, A x \rangle = -1$ ve $\langle A x, A p \rangle = \langle x, p \rangle < 0$ olur. @thm:hyb-reverse-cauchy-schwarz teoreminin 2. maddesi gereğince $A x$, $\mathbf{H}^2$ içindedir. Aynısı $A^{-1}$ için de geçerlidir. Son iddia için $p = e_3$ alın; bu noktanın görüntüsünün son koordinatı $a_{33}$'tür.
:::

İki aile örnek olarak yararlıdır:
$$R_\theta = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad B_t = \begin{pmatrix} \cosh t & 0 & \sinh t \\ 0 & 1 & 0 \\ \sinh t & 0 & \cosh t \end{pmatrix}.$$
$B_t$'nin sütunları $\langle c_1, c_1 \rangle = \cosh^2 t - \sinh^2 t = 1$, $\langle c_3, c_3 \rangle = -1$ ve $\langle c_1, c_3 \rangle = 0$ koşullarını sağlar, bu yüzden $B_t$, $\mathrm{O}^+(2,1)$ içindedir. $B_t$, $e_3$'ü $p(t)$'ye götürür ve toplam formülleri $B_s B_t = B_{s + t}$ verir. Fizikte $B_t$'ye boost denir.

::: lemma lem:hyb-transitive (Grup her noktayı her noktaya götürür) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{O}^+(2,1)$ grubu $\mathbf{H}^2$ üzerinde etki eder (@def:act-action) ve $e_3$'ün yörüngesi $\mathbf{H}^2$'nin tamamıdır. $e_3$'ün sabitleyeni, $Q \in \mathrm{O}(2)$ olmak üzere $\operatorname{diag}(Q, 1)$ blok matrislerinin grubudur.
:::

::: proof
$x$, $\mathbf{H}^2$ içinde olsun ve $r = d(e_3, x)$ olsun. O zaman bir $\phi$ açısı için $x_3 = \cosh r$ ve $(x_1, x_2) = \sinh r \, (\cos \phi, \sin \phi)$ olur. Dolayısıyla $x = R_\phi B_r e_3$ bulunur. $A e_3 = e_3$ ise $e_3^{\perp}$ içindeki $y$ için $\langle A y, e_3 \rangle = \langle A y, A e_3 \rangle = 0$ olur. Yani $A$, $x_3 = 0$ düzlemini kendi üzerine götürür. Bu düzlemde form standart iç çarpımdır ve $A$ bu düzlemde bir $Q$ ortogonal matrisiyle etki eder (@def:orthogonal-matrix).
:::

## İzometriler

::: definition def:hyb-isometry (Hiperbolik izometri)
Bütün $x$ ve $y$ için $d(f(x), f(y)) = d(x, y)$ olan bir $f : \mathbf{H}^2 \to \mathbf{H}^2$ dönüşümüne **hiperbolik izometri** (hyperbolic isometry) denir.
:::

::: lean def:hyb-isometry
:::

$\cosh$ fonksiyonu $[0, \infty)$ üzerinde birebir olduğundan, bir $f$ dönüşümü ancak ve ancak her nokta çiftinin formunu koruyorsa bir izometridir. $\mathrm{O}^+(2,1)$'in her matrisi bir izometri verir.

::: definition def:hyb-reflection (Hiperbolik yansıma)
$n$ bir birim normal olsun. $L_n$'ye göre **hiperbolik yansıma** (hyperbolic reflection) şu dönüşümdür:
$$r_n(x) = x - 2 \langle x, n \rangle n.$$
:::

::: lean def:hyb-reflection
:::

Bu, standart iç çarpım yerine Lorentz formunun kullanıldığı @def:sph-reflection tanımıdır. Matrisi, bir Householder yansımasında olduğu gibi (@def:householder-reflection), $I - 2 n n^{\mathsf{T}} J$'dir. Formu koruduğunu açarak kontrol edin:
$$\langle r_n x, r_n y \rangle = \langle x, y \rangle - 4 \langle x, n \rangle \langle y, n \rangle + 4 \langle x, n \rangle \langle y, n \rangle \langle n, n \rangle = \langle x, y \rangle.$$
Bu yansıma $n^{\perp}$ düzlemini ve dolayısıyla $L_n$'nin noktalarını sabit bırakır ve @lem:hyb-keep-sheet gereğince $\mathrm{O}^+(2,1)$ içindedir. $n$'yi $-n$'ye götürür, bu yüzden $r_n^2 = I$ ve $\det r_n = -1$ olur.

::: lemma lem:hyb-swap (İki noktanın yerini değiştiren yansıma) {lean="none: this library has not stated it yet"}
$x \ne y$, $\mathbf{H}^2$'nin noktaları olsun. O zaman $x - y$ uzay benzeridir ve $n = (x - y) / \sqrt{\langle x - y, x - y \rangle}$ için $r_n$ yansıması $x$ ile $y$'nin yerlerini değiştirir. Bir $z$ noktası ancak ve ancak $L_n$ üzerindeyse $d(z, x) = d(z, y)$ koşulunu sağlar.
:::

::: proof
$\langle x - y, x - y \rangle = -2 - 2 \langle x, y \rangle = 2(\cosh d(x, y) - 1) > 0$ olur ve $\langle x, x - y \rangle$ bunun yarısıdır. Yani $2 \langle x, n \rangle n = x - y$ ve $r_n(x) = y$ olur. $r_n^2 = I$ olduğundan $r_n(y) = x$ de olur. Son olarak $d(z, x) = d(z, y)$ koşulu $\langle z, x - y \rangle = 0$ demektir.
:::

Demek ki $L_n$, $x$'ten $y$'ye giden doğru parçasının orta dikmesidir (@fig:hyb-reflection).

::: figure fig:hyb-reflection {fig=g2-hyb-reflection width=0.62}
$x_2 = 0$ düzleminde $x = p(1.2)$ ve $y = p(-0.4)$ noktaları. Bunların yerlerini değiştiren yansımanın aynası $\langle v, x - y \rangle = 0$ düzlemidir. Bu düzlem çizimi, $0$ noktasından ve $m = p(0.4)$ orta noktasından geçen doğruda keser. Bu doğru, $x - y$ vektörünün doğrultusundaki doğrunun $x_3 = x_1$ ışık doğrusuna göre yansımasıdır.
:::

::: theorem thm:hyb-isometries (Hiperbolik düzlemin izometrileri) {lean="none: the proof is long and is left to a later pass"}
Her $f$ hiperbolik izometrisi için, öyle tek bir $A \in \mathrm{O}^+(2,1)$ matrisi vardır ki $\mathbf{H}^2$'deki bütün $x$ için $f(x) = A x$ olur. Yani izometriler, $\mathrm{O}^+(2,1)$'e izomorf bir grup oluşturur.
:::

::: proof
$\mathbf{H}^2$'nin doğrusal bağımsız üç $p_i$ noktasını seçin; örneğin $e_3$, $B_1 e_3$ ve $R_{\pi/2} B_1 e_3$. $P$ matrisinin sütunları $p_i$, $P'$ matrisinin sütunları $f(p_i)$ olsun. $f$ formu koruduğundan $P'^{\mathsf{T}} J P' = P^{\mathsf{T}} J P$ olur ve bunun determinantı $-\det(P)^2 \ne 0$'dır. Yani $P'$ tersinirdir. $A = P' P^{-1}$ alın. O zaman
$$A^{\mathsf{T}} J A = P^{-\mathsf{T}} (P'^{\mathsf{T}} J P') P^{-1} = J,$$
ve $A p_1$, $\mathbf{H}^2$ içindedir; bu yüzden $A$, $\mathrm{O}^+(2,1)$ içindedir. $g = A^{-1} \circ f$ izometrisi her $p_i$'yi sabit bırakır. $\mathbf{H}^2$ içindeki $x$ için her $i$'de $\langle g(x), p_i \rangle = \langle g(x), g(p_i) \rangle = \langle x, p_i \rangle$ olur. Form dejenere olmadığından $g(x) = x$ olur. Bir matris bir taban üzerindeki değerleriyle belirlenir, bu yüzden $A$ tektir.
:::

Küredeki gibi (@thm:sph-isometries), teorem $f$'nin doğrusal olduğunu varsaymaz.

::: theorem thm:hyb-three-reflections (Üç yansıma) {lean="none: the proof needs the isometries as matrices of the Lorentz group, which this library has not stated yet"}
Her hiperbolik izometri en çok üç hiperbolik yansımanın çarpımıdır.
:::

::: proof
$A$, $\mathrm{O}^+(2,1)$ içinde olsun. $A e_3 \ne e_3$ ise $r_1$, $A e_3$ ile $e_3$'ün yerlerini değiştiren yansıma olsun (@lem:hyb-swap), değilse $r_1 = I$ olsun. O zaman $r_1 A$, $e_3$'ü sabit bırakır, bu yüzden $x_3 = 0$ düzleminde bir $Q$ ortogonal matrisiyle etki eder. Bu düzlemin bir dönmesi, $0$ noktasından geçen doğrulara göre iki yansımanın çarpımıdır ve birim normali $(c, s)$ olan doğruya göre yansıma, $n = (c, s, 0)$ için $r_n$'dir. Yani $r_1 A$ en çok iki yansımanın çarpımıdır ve $A = r_1 (r_1 A)$ olur.
:::

Bu, kuzey kutbu yerine $e_3$ ile @thm:sph-three-reflections teoreminin ispatıdır. @sec:hyb-compute bunu bir programa dönüştürür.

::: check chk:hyb-lorentz-group
1. $J$, $\mathrm{O}(2,1)$ içinde mi? $\mathrm{O}^+(2,1)$ içinde mi?
2. $n = (0, 1, 0)$ olan yansımanın matrisini ve bunun $n = (1, 0, 0)$ olan yansımayla çarpımını yazın.
3. $e_3$ ile $(\sinh 2, 0, \cosh 2)$'nin yerlerini değiştiren yansımanın birim normalini bulun.
:::
