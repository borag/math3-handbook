---
title: Matris grupları
source: content/G4-manifolds/12-lie-groups/02-lgp-matrix-groups.md
source_hash: "569b13cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin dönmeleri $\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$ matrisleridir ve çarpımları, $e^{it} \in S^1$'de olduğu gibi açıları toplar. Yani $SO(2)$ ve $S^1$, biri $\mathrm{GL}_2(\mathbb{R})$ içinde, öbürü $\mathbb{C}$ içinde olmak üzere, aynı Lie grubunun iki biçimidir. Pek çok Lie grubu, seviye kümeleri olarak $\mathrm{GL}_n(\mathbb{R})$ içinde yaşar ve Bölüm 3 bunların birkaçını zaten bulmuştur.

## Altmanifold olan alt gruplar

$H$, aynı zamanda gömülü bir altmanifold olan, bir $G$ Lie grubunun alt grubu olsun. $H \times H \to G$ çarpımı $m$'nin kısıtlamasıdır, bu yüzden pürüzsüzdür ve değerleri $H$ içindedir. @thm:sie-immersed-smooth gereğince $H$'ye giden bir dönüşüm olarak da pürüzsüzdür ve aynısı tersi için de geçerlidir. Yani $H$ bir Lie grubudur.

::: definition def:lgp-matrix-lie-group (Matris Lie grubu)
$\mathrm{GL}_n(\mathbb{R})$'nin hem kapalı bir alt kümesi hem de gömülü bir altmanifoldu olan bir alt grubuna **matris Lie grubu** (matrix Lie group) denir.
:::

::: lean def:lgp-matrix-lie-group
:::

@sec:lgp-closed-subgroups kısmında görüleceği gibi ikinci koşul birinciden çıkar: $\mathrm{GL}_n(\mathbb{R})$'nin her kapalı alt grubu bir altmanifolddur. Karmaşık bir $A + iB$ matrisi, $\mathbb{C}^n = \mathbb{R}^{2n}$ üzerinde $\begin{pmatrix} A & -B \\ B & A \end{pmatrix}$ gerçek matrisi olarak etki eder. Bu, $\mathrm{GL}_n(\mathbb{C})$'yi $\mathrm{GL}_{2n}(\mathbb{R})$ içine kapalı bir alt grup olarak yerleştirir. Bu yüzden karmaşık matris grupları da matris Lie grubu sayılır.

Eşlenik devrik için $A^* = \bar{A}^{\mathsf{T}}$ ve $J = \operatorname{diag}(1, 1, -1)$ yazarız. Sonraki önermedeki gruplar ortogonal grup $O(n)$, özel ortogonal grup $SO(n)$ ve özel doğrusal grup $SL(n, \mathbb{R})$'dir. Bunlara ek olarak üniter grup $U(n) = \{ A \in \mathrm{GL}_n(\mathbb{C}) : A^* A = I \}$, özel üniter grup $SU(n) = \{ A \in U(n) : \det A = 1 \}$ ve @prop:sie-lorentz içindeki $O(2, 1)$ grubu da vardır.

::: proposition prop:lgp-dimensions (Klasik gruplar) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
Tablodaki her grup bir matris Lie grubudur. Boyutları ve $I$'daki teğet uzayları gösterilmiştir.

| grup | boyut | $I$'daki teğet uzay |
| --- | --- | --- |
| $O(n)$, $SO(n)$ | $n(n-1)/2$ | $B^{\mathsf{T}} = -B$ |
| $SL(n, \mathbb{R})$ | $n^2 - 1$ | $\operatorname{tr} B = 0$ |
| $U(n)$ | $n^2$ | $B^* = -B$ |
| $SU(n)$ | $n^2 - 1$ | $B^* = -B$ ve $\operatorname{tr} B = 0$ |
| $O(2, 1)$ | $3$ | $B^{\mathsf{T}} J + J B = 0$ |

$O(n)$, $SO(n)$, $U(n)$ ve $SU(n)$ grupları kompakttır. $n \ge 2$ için $SL(n, \mathbb{R})$ ve $O(2, 1)$ kompakt değildir.
:::

::: proof
Her grup, elemanlarındaki polinom denklemlerle tanımlanır, bu yüzden $\mathrm{GL}_n$ içinde kapalıdır. $O(n)$ ve $SO(n)$ grupları @prop:sie-orthogonal-group ile, $SL(n, \mathbb{R})$ bunu izleyen $\det$ seviye kümesiyle, $O(2, 1)$ ise @prop:sie-lorentz ile verilir. $\operatorname{diag}(t, 1/t, 1, \dots, 1)$ matrisleri $SL(n, \mathbb{R})$'nin sınırlı olmadığını gösterir.

$U(n)$ için $F(A) = A^* A$ olsun. Bu, $M(n, \mathbb{C}) = \mathbb{R}^{2n^2}$ uzayından, $C^* = C$ olan matrislerin gerçek boyutu $n^2$ olan $\mathrm{Herm}(n)$ uzayına giden bir dönüşümdür. O zaman $dF_A(B) = B^* A + A^* B$. $A \in U(n)$ ve $C \in \mathrm{Herm}(n)$ için $B = AC/2$ matrisi $B^* A + A^* B = C$ verir, tıpkı $O(n)$'de olduğu gibi. Yani $I$ bir regüler değerdir, $U(n)$'nin boyutu $2n^2 - n^2 = n^2$'dir ve $I$'daki teğet uzayı $\ker dF_I = \{ B : B^* + B = 0 \}$'dır. Üniter bir matrisin sütunları $\mathbb{C}^n$'in birim vektörleridir, bu yüzden $U(n)$ sınırlı ve kompakttır.

$SU(n)$ için $\det \colon U(n) \to S^1$ dönüşümünün değerleri $S^1$ içindedir, çünkü $|\det A|^2 = \det(A^* A) = 1$. $A \operatorname{diag}(e^{it}, 1, \dots, 1)$ eğrisi $U(n)$ içindedir ve determinantı $e^{it} \det A$, sıfırdan farklı hızla $S^1$ üzerinde dolaşır. Yani $d\det_A$, $T S^1$ üzerine örtendir ve $SU(n) = \det^{-1}(1)$, boyutu $n^2 - 1$ olan regüler bir seviye kümesidir. Teğet uzayı, $T_I U(n)$ üzerinde $d\det_I(B) = \operatorname{tr} B$ dönüşümünün çekirdeğidir.
:::

Tablo, $n = 1$ için $U(1) = S^1$ ve $n = 2$ için $SO(2) = S^1$ verir. İkisinin de boyutu $1$'dir. $SO(3)$ ve $O(2, 1)$'in ikisinin de boyutu $3$'tür ve @sec:lgp-link-g2 kısmı bunları karşılaştırır.

## SU(2) grubu küredir

$A \in SU(2)$ matrisinin ilk sütunu $\mathbb{C}^2$'de bir birim vektör $(\alpha, \beta)$'dır ve ikinci sütunu, birinciye ortogonal bir birim vektördür. Böyle bir vektör, $|\lambda| = 1$ olmak üzere $\lambda(-\bar{\beta}, \bar{\alpha})$ biçimindedir ve o zaman $\det A = \lambda(|\alpha|^2 + |\beta|^2) = \lambda$. Yani $\det A = 1$ koşulu şunu gerektirir:
$$ A = \begin{pmatrix} \alpha & -\bar{\beta} \\ \beta & \bar{\alpha} \end{pmatrix} , \qquad |\alpha|^2 + |\beta|^2 = 1 . $$ {#eq:lgp-su2}
$A \mapsto (\alpha, \beta)$ dönüşümü doğrusal bir dönüşümün kısıtlamasıdır ve $SU(2)$'den $S^3 \subset \mathbb{C}^2$ üzerine bir difeomorfizmadır. $S^3$'ün @sec:lgp-lie-groups kısmında bulunan grup yapısına uyar. $q = a + bi + cj + dk$ kuaterniyonunu şuna gönderin:
$$ \varphi(q) = \begin{pmatrix} a + bi & -c - di \\ c - di & a - bi \end{pmatrix} . $$ {#eq:lgp-quaternion-matrix}
$\varphi$ doğrusaldır ve doğrudan çarpma ile $\varphi(i)^2 = \varphi(j)^2 = \varphi(k)^2 = -I$ ve $\varphi(i)\varphi(j) = \varphi(k)$ bulunur. Yani $\varphi$, @eq:lgp-hamilton kurallarına uyar ve çarpımsaldır, $\det \varphi(q) = |q|^2$ olur. $\alpha = a + bi$ ve $\beta = c - di$ ile @eq:lgp-su2 biçimindedir. Böylece $\varphi$, birim kuaterniyonlardan $SU(2)$ üzerine bir Lie grubu izomorfizmasıdır.

## Bileşenler

$O(2)$ grubu iki çemberdir: dönmeler ve yansımalar (@fig:sie-orthogonal). Aynı biçimde $\det \colon O(n) \to \{ 1, -1 \}$ dönüşümü, $O(n)$'yi, ikisi de hem kapalı hem açık olan $SO(n)$ ve $\det^{-1}(-1)$ kümelerine ayırır. $n = 3$ için birincisi bağlantılıdır: her dönme, bir $\mathbf{n}$ ekseni için $R(\mathbf{n}, \theta)$'dır (@lem:smf-axis) ve $t \mapsto R(\mathbf{n}, t\theta)$ onu $I$'ya bağlar. $\operatorname{diag}(1, 1, -1)$ ile çarpma, $SO(3)$'ü öbür kümenin üzerine gönderir. Yani $O(3)$'ün tam iki bileşeni vardır. @fig:lgp-orthogonal bunları standart çatının görüntüleriyle gösterir: bir dönme çatıyı sağ elli tutar, öbür bileşen onu sol elli yapar.

::: figure fig:lgp-orthogonal {fig=g4-lgp-orthogonal width=1.0}
Ortogonal grupların iki bileşeni. (a) $\mathbf{e}_1, \mathbf{e}_2$ çatısına etki eden $O(2)$: dört dönmenin görüntüleri birinci vektörden ikinciye dönüş yönünü korur, dört yansımanın görüntüleri onu tersine çevirir. (b) $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ çatısına etki eden $O(3)$: bir dönme sağ elli bir çatı verir, dönmenin ardından $\operatorname{diag}(1, 1, -1)$ uygulamak sol elli bir çatı verir.
:::

Bir $G$ Lie grubunun $e$'yi içeren bileşenine $G$'nin birim bileşeni denir ve $G_e$ ile gösterilir. $O(3)$ için bu $SO(3)$'tür. Bir yol argümanı, $G_e$'nin $G$ içinde açık bir alt grup olduğunu gösterir. Sonraki lemma, bağlantılı bir grubun küçük bir parçasının bütün grubu nasıl belirlediğini gösterir.

::: lemma lem:lgp-generated (Bir komşuluk grubu üretir)
$G$ bağlantılı bir Lie grubu ve $U$, $e$'yi içeren açık bir küme olsun. O zaman $G$'nin her elemanı, $U$'nun elemanlarının ve terslerinin bir $u_1 u_2 \cdots u_k$ çarpımıdır.
:::

::: proof
$H$ bu çarpımların kümesi olsun. Bu, $G$'nin bir alt grubudur. $h \in H$ için $hU$ açık kümesi $H$ içindedir, bu yüzden $H$ açıktır. Her $gH$ yan kümesi de açıktır, çünkü $L_g$ difeomorfizması altında $H$'nin görüntüsüdür. $H$'nin tümleyeni yan kümelerin birleşimidir, bu yüzden açıktır ve $H$ kapalıdır. $G$ bağlantılı ve $H \ne \emptyset$ olduğundan $H = G$.
:::

::: lean lem:lgp-generated
:::

## Lorentz grubu ve hiperboloit

G2, hiperbolik düzlemi $\mathbf{H}^2 = \{ x^2 + y^2 - z^2 = -1, z > 0 \}$ üst yaprağı olarak kurdu (@def:hyb-hyperboloid) ve hareketlerini, $O(2, 1)$'in üst yaprağı koruyan matrislerinin $O^+(2, 1)$ grubunda buldu (@def:hyb-lorentz-group). @lem:hyb-keep-sheet gereğince bunlar $a_{33} > 0$ olan matrislerdir ve @prop:sie-lorentz gereğince $O(2, 1)$'in hem açık hem kapalı bir alt grubunu oluştururlar. Yani $O^+(2, 1)$, boyutu $3$ olan bir matris Lie grubudur. G2'deki $z$-ekseni etrafındaki $R_\theta$ dönmelerini ve $B_t$ boost dönüşümlerini içerir. @sec:lgp-actions kısmı, bu grubun $\mathbf{H}^2$ üzerinde, $SO(3)$'ün $S^2$ üzerinde etki ettiği gibi etki ettiğini gösterir.

::: check chk:lgp-matrix-groups
1. $SO(4)$, $SL(3, \mathbb{R})$ ve $U(3)$'ün boyutlarını bulun.
2. $\frac{1}{2}(1 + i + j + k)$ kuaterniyonunu @eq:lgp-quaternion-matrix ile bir $SU(2)$ matrisi olarak yazın ve determinantının $1$ olduğunu kontrol edin.
3. İlkinin bağlantılı olduğunu bilerek, $\mathrm{GL}_n(\mathbb{R})$'nin $\det > 0$ ve $\det < 0$ kümeleri olmak üzere iki bileşeni olduğunu gösterin. Hangisi birim bileşendir?
:::
