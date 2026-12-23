---
title: "Bir tabanın diskriminantı"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/03-nrmd-basis.md
source_hash: "e7fe5fdd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:nrmd-opening kısmındaki, bir tabanın bütün çarpımlarının izlerinden alınan determinant, şimdi bir ad ve üç özellik kazanır. Gömmelerden kurulan bir determinantın karesidir, taban değişikliğinde bir kare çarpanla değişir ve $\mathcal{O}_K$'nin bir tabanı için tabana bağlı değildir.

## Tanım ve kare formülü

::: definition def:nrmd-discriminant (Bir tabanın diskriminantı)
$K$ derecesi $n$ olan bir sayı cismi, $w_1, \dots, w_n$ de $K$'nin $\mathbb{Q}$ üzerinde bir tabanı olsun. Çarpımların izlerinin determinantına bu **tabanın diskriminantı** (discriminant of a basis) denir:
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl(\operatorname{Tr}(w_i w_j)\bigr)_{1 \le i, j \le n} . $$ {#eq:nrmd-disc}
:::

::: lean def:nrmd-discriminant
:::

Bu, bir rasyonel sayıdır. Sıfır değildir, çünkü ayrılabilir bir genişlemenin iz formu dejenere değildir (A7, @lem:intx-trace-form). Bütün $w_i$'ler $K$'nin tam sayıları ise @prop:nrmd-embeddings gereğince $\mathbb{Z}$'nin içindedir. $w_i$'lerin sırasının etkisi yoktur, çünkü bir permütasyon satırları ve sütunları aynı biçimde değiştirir.

$K = \mathbb{Q}(\sqrt 5)$ ve $\omega = (1 + \sqrt 5)/2$ olmak üzere $1, \omega$ tabanı için @fig:nrmd-trace-form izler tablosunu gösterir. Burada $\omega^2 = \omega + 1$'in izi $3$, diskriminant ise $2 \cdot 3 - 1 \cdot 1 = 5$'tir.

::: figure fig:nrmd-trace-form {fig=t2-nrmd-trace-form width=0.62}
Solda $\mathbb{Q}(\sqrt 5)$'in $1, \omega$ tabanının çarpımları, sağda bunların izleri. Sağdaki tablonun determinantı $5$ diskriminantıdır.
:::

::: proposition prop:nrmd-square (Diskriminant bir determinantın karesidir)
$\sigma_1, \dots, \sigma_n$, $K$'nin $\mathbb{C}$'nin içine gömmeleri olsun. O zaman şu geçerlidir:
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl(\sigma_i(w_j)\bigr)^2 . $$ {#eq:nrmd-square}
:::

::: proof
$S$, $i$ satırı ve $j$ sütunundaki elemanı $\sigma_i(w_j)$ olan matris olsun. $S^{\mathsf T}S$'nin $j$ satırı ve $l$ sütunundaki elemanı $\sum_i \sigma_i(w_j)\sigma_i(w_l) = \sum_i \sigma_i(w_j w_l)$'dir. Bu, @eq:nrmd-absolute gereğince $\operatorname{Tr}(w_j w_l)$'dir. Demek ki diskriminant $\det(S^{\mathsf T}S) = \det(S)^2$'dir.
:::

::: lean prop:nrmd-square
:::

$\det(S)$ sayısı irrasyonel olabilir ya da gerçek olmayabilir. $1, \sqrt 2$ için $-2\sqrt 2$, $1, i$ için ise $-2i$'dir. Kareleri $8$ ve $-4$'tür.

::: example ex:nrmd-area (Bir alan)
$d > 0$ karesiz, $d \ne 1$ ve $K = \mathbb{Q}(\sqrt d)$ olsun. $\alpha$'yı düzlemin $(\sigma_1(\alpha), \sigma_2(\alpha))$ noktasına koyun. Bir $w_1, w_2$ tabanı iki vektör verir ve @eq:nrmd-square gereğince bunların paralelkenarının alanı $\lvert\det(S)\rvert = \sqrt{\operatorname{disc}(w_1, w_2)}$'dir. @fig:nrmd-area içinde alanlar $1, \omega$ için $\sqrt 5$, $1, \sqrt 2$ için $\sqrt 8$'dir.

$d < 0$ için $\alpha$'yı $(\operatorname{Re}\alpha, \operatorname{Im}\alpha)$ noktasına koyarız. $w_1 = a_1 + b_1 i$ ve $w_2 = a_2 + b_2 i$ için ikinci gömme birincinin karmaşık eşleniğidir ve $\det(S) = -2i(a_1 b_2 - a_2 b_1)$'dir. Demek ki diskriminant, alanın karesinin $-4$ katıdır. $1, i$ için alan $1$, diskriminant $-4$'tür.
:::

::: figure fig:nrmd-area {fig=t2-nrmd-area width=0.95}
$\mathbb{Q}(\sqrt 5)$'in ve $\mathbb{Q}(\sqrt 2)$'nin tam sayıları, $(\sigma_1(\alpha), \sigma_2(\alpha))$ noktalarında. $1, \omega$ ve $1, \sqrt 2$ tam tabanlarının paralelkenarlarının alanları $\sqrt 5$ ve $\sqrt 8$'dir. Bu alanların kareleri diskriminantlardır.
:::

## Taban değişikliği

::: proposition prop:nrmd-change (Taban değişikliği)
$w_1, \dots, w_n$ ve $v_1, \dots, v_n$, $K$'nin $\mathbb{Q}$ üzerinde $v_i = \sum_j p_{ij} w_j$ olan tabanları ve $P = (p_{ij})$ olsun. O zaman şu geçerlidir:
$$ \operatorname{disc}(v_1, \dots, v_n) = \det(P)^2 \operatorname{disc}(w_1, \dots, w_n) . $$ {#eq:nrmd-change}
Demek ki $K$'nin bütün tabanlarının diskriminantlarının işareti aynıdır. İki taban $K$'nin aynı alt grubunu geriyorsa diskriminantları eşittir.
:::

::: proof
Formül A7, @eq:intx-disc-change formülüdür. @prop:nrmd-square önermesinden de çıkar, çünkü $\sigma_i(v_j)$'lerin matrisi $S P^{\mathsf T}$'dir. $\det(P)$ sayısı rasyoneldir ve sıfır değildir, dolayısıyla karesi pozitiftir. İki taban aynı alt grubu geriyorsa $P$'nin ve $P^{-1}$'in elemanları $\mathbb{Z}$'nin içindedir. Demek ki $\det(P)$, $1$ ya da $-1$'dir ve karesi $1$'dir.
:::

::: lean prop:nrmd-change
:::

Örneğin $1, 5\sqrt 3$, ikinci elemanı $5$ ile çarpılmış $1, \sqrt 3$'tür. Demek ki diskriminantı $25 \cdot 12 = 300$'dür.

::: definition def:nrmd-field-discriminant (Bir sayı cisminin diskriminantı)
$K$'nin bir tam tabanının diskriminantına $K$ **sayı cisminin diskriminantı** (discriminant of a number field) denir. Onu $d_K$ ile yazarız.
:::

::: lean def:nrmd-field-discriminant
:::

@thm:nfld-integral-basis gereğince bir tam taban vardır ve herhangi iki tam taban aynı $\mathcal{O}_K$ grubunu gerer. Demek ki $d_K$ iyi tanımlıdır ve işareti olan, sıfırdan farklı bir tam sayıdır. $K = \mathbb{Q}$ için taban $1$'dir ve $d_{\mathbb{Q}} = 1$ olur. Karesiz bir $d \neq 0, 1$ için A7, @prop:intx-discriminant şunu verir:
$$ d_{\mathbb{Q}(\sqrt d)} = \begin{cases} d & \text{eğer } d \equiv 1 \pmod 4 , \\ 4d & \text{eğer } d \equiv 2, 3 \pmod 4 . \end{cases} $$ {#eq:nrmd-quadratic}
Demek ki $\mathbb{Q}(\sqrt 5)$, $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$, $\mathbb{Q}(i)$ ve $\mathbb{Q}(\sqrt{-5})$'in diskriminantları sırasıyla $5$, $8$, $12$, $-4$ ve $-20$'dir. Kuadratik cisimler için diskriminant cismi belirler, çünkü $d_K$, $d$'yi geri verir. Daha yüksek derecede farklı cisimlerin diskriminantı aynı olabilir.

::: pitfall pit:nrmd-not-a-basis (Yalnızca bir taban için)
Tanım, $K$'nin bir tabanı olan tam $n$ eleman ister. $\mathbb{Q}$ üzerinde doğrusal bağımlı $n$ eleman için @eq:nrmd-disc determinantı $0$'dır, çünkü satırlar arasında aynı bağımlılık vardır. $n$'den çok ya da az elemanı olan bir listenin diskriminantı yoktur.
:::

::: check chk:nrmd-basis
1. $\operatorname{disc}(1, \sqrt{-5})$'i izlerden, sonra yeniden gömmelerden hesaplayın.
2. $w_1, w_2, w_3$'ün diskriminantı $-23$ olsun. $\operatorname{disc}(w_1, w_2 + 4w_1, 2w_3)$'ü bulun.
3. $(\sigma_1(\alpha), \sigma_2(\alpha))$ noktalarının düzleminde $1, \sqrt 3$'ün paralelkenarının alanını bulun.
4. $\mathbb{Q}(\sqrt 5)$'in tam sayılarından oluşan bir tabanının diskriminantı $15$ olabilir mi?
:::
