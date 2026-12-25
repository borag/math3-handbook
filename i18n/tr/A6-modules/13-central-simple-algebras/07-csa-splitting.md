---
title: Parçalanma cisimleri
source: content/A6-modules/13-central-simple-algebras/07-csa-splitting.md
source_hash: "a0ab17e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cebirsel kapanış üzerinde her merkezî basit cebir bir matris halkası olur (@prop:csa-dimension-square). Daha küçük bir cisim de çoğu zaman aynısını yapar. Bu kısım, $\mathbb{H}$ için ve her merkezî bölme cebiri için böyle cisimler bulur.

## Tanım

::: definition def:csa-splitting-field (Cebirin parçalanma cismi)
$A$, $k$ üzerinde derecesi $n$ olan bir merkezî basit cebir olsun. $K \supseteq k$ bir cisim olsun. $K$ üzerinde cebirler olarak $A \otimes K \cong M_n(K)$ ise $K$ cismi $A$'yı parçalar. Böyle bir cisme $A$ için bir **cebirin parçalanma cismi** (splitting field of an algebra) denir.
:::

::: lean def:csa-splitting-field
:::

Bir $\bar k$ cebirsel kapanışı, @prop:csa-dimension-square gereğince her $A$'yı parçalar. $k$ cismi $A$'yı ancak ve ancak $A \cong M_n(k)$ ise, yani $\operatorname{Br}(k)$ içinde $[A] = 1$ ise parçalar. $K$ cismi $A$'yı parçalıyorsa ve $L \supseteq K$ daha büyük bir cisimse, $L$ cismi de $A$'yı parçalar, çünkü $A \otimes_k L \cong (A \otimes_k K) \otimes_K L \cong M_n(K) \otimes_K L \cong M_n(L)$ olur.

## Karmaşık sayılar üzerinde kuaterniyonlar

Bu alt kısımda $\mathrm{i}$, $\mathrm{i}^2 = -1$ olan karmaşık sayıyı, $i$ ve $j$ ise kuaterniyonları gösterir.

::: proposition prop:csa-h-tensor-c (Karmaşık sayılar üzerinde kuaterniyonlar) {lean="none: the isomorphism needs explicit complex matrices and a dimension count, a long computation that is not in Lean yet"}
Şu matrisleri alın:
$$ I = \begin{bmatrix} \mathrm{i} & 0 \\ 0 & -\mathrm{i} \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & \mathrm{i} \\ \mathrm{i} & 0 \end{bmatrix} . $$
$i \otimes 1 \mapsto I$, $j \otimes 1 \mapsto J$ ve $1 \otimes z \mapsto z \cdot 1$ olan bir $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$ $\mathbb{C}$-cebir izomorfizması vardır. Yani $\mathbb{C}$, $\mathbb{H}$'yi parçalar.
:::

::: proof
Burada $I^2 = J^2 = -1$ ve $JI = \begin{bmatrix} 0 & -\mathrm{i} \\ -\mathrm{i} & 0 \end{bmatrix} = -IJ$ olur. Dolayısıyla @lem:csa-quaternion-maps, $f(i) = I$ ve $f(j) = J$ olan bir $f : \mathbb{H} \to M_2(\mathbb{C})$ $\mathbb{R}$-cebir homomorfizması verir. $g(z) = z \cdot 1$ skaler matrisleri her $f(x)$ ile değişmelidir. Bu yüzden @lem:csa-commuting, $h : \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$ dönüşümünü verir ve $h$, $\mathbb{C}$-doğrusaldır. Tanım kümesi @thm:csa-tensor gereğince basittir, bu yüzden $h$ birebirdir. İki tarafın da $\mathbb{R}$ üzerinde boyutu $8$'dir.
:::

Bunlar, @sec:rng-examples içindeki $\begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}$ matrisleridir. @fig:csa-splitting tabanı gösterir.

::: figure fig:csa-splitting {fig=a6-csa-splitting width=0.95}
$\mathbb{H}$'nin $1, i, j, ij$ tabanının $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \cong M_2(\mathbb{C})$ altındaki görüntüleri. Dört matris $\mathbb{C}$ üzerinde doğrusal bağımsızdır, bu yüzden $M_2(\mathbb{C})$'nin bir tabanıdır. Her biri, $(-1, -1)_{\mathbb{R}}$ tablosunun istediği gibi, karesi alınınca $\pm 1$ verir.
:::

## Maksimal alt cisimler parçalar

$\mathbb{C}$ cismi $\mathbb{H}$'nin maksimal bir alt cismidir. Genel durum da budur.

::: proposition prop:csa-subfield-splits (Maksimal bir alt cisim parçalar) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
$A$, $k$ üzerinde derecesi $n$ olan bir merkezî basit cebir olsun ve $K \subseteq A$, $[K : k] = n$ olan bir alt cisim olsun. O zaman $K$, $A$'yı parçalar. Özel olarak, merkezî bir $D$ bölme cebirinin her maksimal alt cismi $D$'yi parçalar.
:::

::: proof
$K$, $A$ üzerine sağdan $x \cdot c = xc$ ile etki etsin. Bu, $A$'yı $K$ üzerinde boyutu $n^2/n = n$ olan bir vektör uzayı yapar, dolayısıyla $\operatorname{End}_K(A) \cong M_n(K)$ olur. $a \in A$ ve $c \in K$ için $x \mapsto ax$ ve $x \mapsto xc$ dönüşümleri $K$-doğrusaldır, çünkü $K$ değişmelidir, ve bu dönüşümler birbiriyle değişmelidir. @lem:csa-commuting gereğince $h(a \otimes c)(x) = axc$ olan bir $h : A \otimes K \to \operatorname{End}_K(A)$ homomorfizması vardır ve $h$, $K$-doğrusaldır. Tanım kümesi @thm:csa-tensor gereğince basittir, bu yüzden $h$ birebirdir. İki tarafın da $k$ üzerinde boyutu $n^3$'tür. Son cümle @prop:csa-maximal-subfield önermesinden çıkar.
:::

Örneğin $a$ bir kare değilse, $k(\sqrt a) \cong k + ki$ cismi $(a, b)_k$'yi parçalar. $\operatorname{Br}(k)$ içindeki her sınıf, $k$ üzerinde sonlu dereceli bir cisim tarafından parçalanır: bu, sınıfın bölme cebirinin maksimal bir alt cismidir. $\mathbb{Q}$'nun sonlu bir genişlemesi üzerinde daha fazlası doğrudur. Albert, Brauer, Hasse ve Noether'in teoremi [@brauerhassenoether1932] gereğince her merkezî bölme cebiri devirlidir. Yani Galois grubu devirli olan bir Galois genişlemesi biçiminde bir maksimal alt cismi vardır.

::: check chk:csa-splitting
1. $\mathbb{Q}$ üzerinde derecesi $2$ olan ve $(-1, -1)_{\mathbb{Q}}$'yu parçalayan bir cisim söyleyin.
2. $\mathbb{R}$, $(2, 3)_{\mathbb{Q}}$'yu parçalar mı?
3. @prop:csa-h-tensor-c içindeki izomorfizma altında $1 + i + j + ij$ elemanının matrisini bulun.
:::
