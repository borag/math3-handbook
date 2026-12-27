---
title: Düzlemlerin yükseklikleri
source: content/T8-diophantine-approximation/09-subspace-theorem/05-dsub-heights.md
source_hash: "73875429"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiperdüzlemler için Roth lemması, @lem:dsub-vanishing içindeki $S(Q)$ hiperdüzlemlerinin yüksekliklerinin büyük olmasını gerektirir. Bu kısım, yüksekliklerin büyük olduğunu ya da $S(Q)$'nun hareket etmediğini gösterir.

## Rasyonel bir alt uzayın yüksekliği

$\mathbb{Q}^n$'nin bir $S$ alt uzayı için $S \cap \mathbb{Z}^n$ kümesinin noktaları $S \otimes \mathbb{R}$ içinde bir kafes oluşturur. Bu kafesin eş hacmine *yükseklik* denir ve $H(S)$ ile gösterilir. Bir $S$ hiperdüzleminin bir *ilkel normali* $N \in \mathbb{Z}^n$ vardır: $N$'nin elemanlarının ortak çarpanı yoktur ve $S = \{x : N \cdot x = 0\}$ olur. $N$ satırının minörleri kendi elemanlarıdır ve bunların en büyük ortak böleni $1$'dir. Bu yüzden @prop:dsie-kernel-lattice şunu verir:
$$ H(S) = \lvert N\rvert_2 . $$ {#eq:dsub-height}
Bağımsız $v_1, \dots, v_{n-1} \in \mathbb{R}^n$ için $v_1 \times \dots \times v_{n-1}$ *vektörel çarpımı*, $y \cdot (v_1 \times \dots \times v_{n-1}) = \det(y, v_1, \dots, v_{n-1})$ eşitliğini bütün $y$'ler için sağlayan vektördür. Elemanları, işaret farkıyla, sütunları $v_j$ olan matrisin $n - 1$ mertebeli minörleridir. Uzunluğu, $v_j$'lerin paralelyüzünün $(n - 1)$ boyutlu hacmidir. $v_j$'ler $S$ içinde tam sayı vektörleri ise vektörel çarpım, $\pm N$'nin $k$ katıdır; burada $k$, bu vektörlerin kafesinin $S \cap \mathbb{Z}^n$ içindeki indeksidir.

::: example ex:dsub-height (Uzayda bir düzlem)
$S$, $3x - 5y + 2z = 0$ düzlemi olsun; o hâlde $H(S) = \sqrt{38} = 6.164\ldots$ olur. $(5, 3, 0)$ ve $(2, 0, -3)$ noktaları bu düzlemdedir ve $(5, 3, 0) \times (2, 0, -3) = (-9, 15, -6) = -3\,(3, -5, 2)$ olur. Bu yüzden indeksi $3$ olan bir alt kafes gererler. $(1, 1, 1)$ ve $(5, 3, 0)$ noktaları $(-3, 5, -2)$ verir, bu yüzden $S \cap \mathbb{Z}^3$ için bir tabandırlar.
:::

@fig:dsub-height, düzlemi kafesinin bir hücresiyle birlikte gösterir.

::: figure fig:dsub-height {fig=t8-dsub-height width=0.8}
$3x - 5y + 2z = 0$ düzlemi ve bu düzlemin $0$ yakınındaki tam sayı noktaları. $(1, 1, 1)$ ile $(5, 3, 0)$ noktalarının boyalı paralelkenarı, alanı $\sqrt{38}$ olan bir hücredir; $(5, 3, 0)$ ile $(2, 0, -3)$ noktalarının paralelkenarının alanı ise bu alanın üç katıdır. $(3, -5, 2)$ normali bir ok olarak çizilmiştir.
:::

## İkilem

Formlar @sec:dsub-index kısmındaki gibi olsun ve $\lvert c_i\rvert \leq 1$ sağlansın. $\lambda_{n-1}(Q) \leq Q^{-\delta}$ koşulunu sağlayan $Q$ için $v_1, \dots, v_{n-1}$, $\Pi_c(Q)$'nun ilk $n - 1$ minimumuna ulaşan vektörler, $S(Q)$ bunların germesi, $N(Q)$ da $S(Q)$'nun ilkel normali olsun.

Vektörel çarpım, $N(Q)$'yu @sec:dsub-parametric kısmındaki $L^*_i$ dual formlarına bağlar. Her $M$ matrisi için $Mv_1 \times \dots \times Mv_{n-1} = (\det M)\,M^{-\mathsf T}(v_1 \times \dots \times v_{n-1})$ olur, çünkü her iki tarafın da $y$ ile çarpımı $\det M\det(M^{-1}y, v_1, \dots)$ olur. Sol tarafın $i$ numaralı elemanı, $(L_l(v_j))$ matrisinin $l = i$ satırı çıkarılmış hâlinin bir minörüdür. $\lvert L_l(v_j)\rvert \leq \lambda_jQ^{c_l}$ ve $\sum_{l\neq i}c_l = -c_i$ olduğundan şunu elde ederiz:
$$ \lvert L^*_i(N(Q))\rvert \leq \frac{(n-1)!}{\lvert D\rvert}\,\lambda_1\cdots\lambda_{n-1}\,Q^{-c_i} \leq C_1Q^{-c_i-\eta} , \qquad \eta = (n - 1)\delta . $$ {#eq:dsub-normal}
$I = \{i : c_i \geq -\eta/2\}$ olsun. Bu küme boş değildir, çünkü en az bir $c_i \geq 0$ vardır. $i \in I$ için sınır $C_1Q^{-\eta/2}$ olur. $V(I)$, $\mathbb{Q}^n$'nin, $L^*_i(y) = 0$ eşitliğini bütün $i \in I$ için sağlayan $y$ tam sayı noktalarının gerdiği alt uzayı olsun. $V(I)$ formlara, $c$'ye ve $\delta$'ya bağlıdır, ama $Q$'ya bağlı değildir.

::: proposition prop:dsub-dichotomy (Sabit düzlem ya da büyük yükseklik) {lean="none: Mathlib has no successive minima of a lattice"}
$\mathcal{Q}$, $\lambda_{n-1}(Q) \leq Q^{-\delta}$ koşulunu sağlayan $Q \geq 1$ sayılarının sınırsız bir kümesi ve $\gamma = \eta/(2d)$ olsun.

1. $V(I) \neq 0$ ise $V(I)$ bir doğrudur ve yeterince büyük bütün $Q \in \mathcal{Q}$ için $S(Q) = V(I)^\perp$ olur.
2. $V(I) = 0$ ise yeterince büyük bütün $Q \in \mathcal{Q}$ için $H(S(Q)) \geq Q^\gamma$ olur.

Her iki durumda da yeterince büyük bütün $Q \in \mathcal{Q}$ için $H(S(Q)) \leq Q^n$ olur.
:::

::: proof
*Madde 1.* $y_1, \dots, y_k$, $V(I)$'yı geren tam sayı noktaları olsun. O zaman $y_l \cdot v_j = \sum_{i\notin I}L^*_i(y_l)L_i(v_j)$ olur ve $i \notin I$ için $\lvert L_i(v_j)\rvert \leq Q^{c_i-\delta} < Q^{-\eta/2}$ sağlanır. Bu yüzden büyük $Q$ için $\lvert y_l \cdot v_j\rvert < 1$ olur ve bu tam sayı $0$'dır. Böylece $V(I)$, $S(Q)$'ya ortogonaldir, dolayısıyla $\mathbb{Q}N(Q)$ doğrusunun içindedir. Buradan $V(I) = \mathbb{Q}N(Q)$ ve $S(Q) = V(I)^\perp$ çıkar.

*Madde 2.* $V(I) = 0$ olduğundan en az bir $i \in I$ için $L^*_i(N(Q)) \neq 0$ olur. $M^{-\mathsf T}$ matrisinin elemanları $K$'dedir. @prop:dsub-reduction ispatındaki gibi, Liouville eşitsizliği $\lvert L^*_i(N)\rvert \geq c_2\lvert N\rvert^{-(d-1)}$ verir. @eq:dsub-normal ile birlikte $\lvert N(Q)\rvert^{d-1} \geq (c_2/C_1)Q^{\eta/2}$ elde ederiz. $d = 1$ için sol taraf $1$'dir, bu yüzden durum 2 ortaya çıkamaz. $d \geq 2$ için bu, büyük $Q$ için $\lvert N(Q)\rvert_2 \geq Q^{\eta/(2d)}$ verir.

*Üst sınır.* $\lambda_j \leq 1$ ve $\lvert c_i\rvert \leq 1$ olduğundan $\lvert v_j\rvert \leq AQ$ olur. $N(Q)$'nun uzunluğu en çok $v_1 \times \dots \times v_{n-1}$ vektörünün uzunluğu kadardır, bu uzunluk da en çok $\prod\lvert v_j\rvert_2 \leq (\sqrt n\,AQ)^{n-1}$ olur.
:::

$n = 2$ için hiperdüzlemler, iyi yaklaşımlardan geçen doğrulardır (@exr:dsub-dichotomy-lines).

::: check chk:dsub-heights
1. $(1, 2, 0)$ ve $(0, 1, 2)$ ile gerilen düzlemin ilkel normalini ve yüksekliğini bulun.
2. $I$ neden boş değildir?
3. İspatın Madde 1 ile ilgili parçasında $\lambda_{n-1}(Q) \leq Q^{-\delta}$ nerede kullanılır?
:::
