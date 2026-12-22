---
title: Matrislerin normları
source: content/A2-advanced-linear-algebra/13-matrix-analysis/01-man-norms.md
source_hash: "65b62864"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, bir matrisi spektral normu ve Frobenius normu ile ölçmüştü. Bu kısım ikisini tek bir çerçeveye, operatör normlarına yerleştirir ve hesaplaması daha ucuz iki norm daha ekler. N2, Bölüm 1, $\mathbb{R}^n$ üzerindeki normları daha ayrıntılı ele alır. Burada $F$, $\mathbb{R}$ ya da $\mathbb{C}$'dir ve $F^n$ içindeki vektörler sütundur.

::: definition def:man-norm (Norm)
$F$ üzerinde bir $V$ vektör uzayında norm, $V$'den $[0, \infty)$'a giden ve her $x, y \in V$ ile $c \in F$ için aşağıdakileri sağlayan bir $x \mapsto \lVert x \rVert$ fonksiyonudur:

1. $\lVert x \rVert = 0$ yalnızca $x = 0$ için geçerlidir;
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.
:::

::: lean def:man-norm
:::

$F^n$ üzerinde üç norm kullanırız:
$$ \lVert x \rVert_1 = \sum_{i=1}^n |x_i| , \qquad \lVert x \rVert_2 = \Big( \sum_{i=1}^n |x_i|^2 \Big)^{1/2} , \qquad \lVert x \rVert_\infty = \max_i |x_i| . $$ {#eq:man-p-norms}
2-norm, A1'deki ve Bölüm 8'deki uzunluktur. Kurallar 1-norm ve maksimum normu için hemen sağlanır. 2-norm için kural 3, Bölüm 8'deki üçgen eşitsizliğidir. @fig:man-unit-balls, $\mathbb{R}^2$ içindeki birim yuvarları gösterir.

::: figure fig:man-unit-balls {fig=a2-man-unit-balls width=0.5}
$\mathbb{R}^2$ içinde üç normun $\lVert x \rVert \le 1$ birim yuvarları: 1-normun eşkenar dörtgeni, 2-normun diski ve maksimum normunun karesi. $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$ olduğu için iç içedirler.
:::

Üç norm birbirine yakındır:
$$ \lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty . $$ {#eq:man-norm-compare}
İlk eşitsizlik geçerlidir, çünkü bir kareler toplamının tek bir terimi en çok toplamın kendisi kadardır. İkincisi geçerlidir, çünkü $(\sum |x_i|)^2$ bütün $|x_i|^2$ terimlerini içerir. Üçüncüsü geçerlidir, çünkü her $|x_i|$ en çok en büyük terim kadardır. Daha fazlası doğrudur. Sonlu boyutlu bir uzayda herhangi iki norm denktir: her $x$ için $c \lVert x \rVert \le \lVert x \rVert' \le C \lVert x \rVert$ olacak şekilde $c, C > 0$ sabitleri vardır. N2, Bölüm 1 bunu kompaktlıkla ispatlar ve biz onu ispatsız kullanırız. Başlıca sonucu şudur: bir vektör dizisi bir normda ancak ve ancak her normda, yani eleman eleman yakınsıyorsa yakınsar. Aynısı matrisler için de geçerlidir, çünkü $m \times n$ matrisler $mn$ boyutlu bir uzay oluşturur.

## Operatör normları

::: definition def:man-operator-norm (Operatör normu)
$\lVert \cdot \rVert$, $F^n$ üzerinde bir norm olsun. $n \times n$ bir $A$ matrisinin operatör normu şudur:
$$ \lVert A \rVert = \max_{x \ne 0} \frac{\lVert A x \rVert}{\lVert x \rVert} = \max_{\lVert x \rVert = 1} \lVert A x \rVert . $$ {#eq:man-operator-norm}
@eq:man-p-norms içindeki üç normun operatör normlarını $\lVert A \rVert_1$, $\lVert A \rVert_2$ ve $\lVert A \rVert_\infty$ ile yazarız.
:::

::: lean def:man-operator-norm
:::

Maksimum vardır, çünkü $x \mapsto \lVert Ax \rVert$ sürekli bir fonksiyondur ve birim küre kapalı ve sınırlıdır. Operatör normu, $A$'nın bir vektörü uzatabildiği en büyük çarpandır. @fig:man-operator-norm bunu 2-norm ve maksimum normu için gösterir. 2-norm için bu, A1'deki spektral normdur.

::: figure fig:man-operator-norm {fig=a2-man-operator-norm width=0.95}
$A = \begin{bmatrix} 1.5 & 0.5 \\ 0.3 & 1 \end{bmatrix}$ matrisinin uzatması. (a) $A$, birim çemberi bir elipse dönüştürür. Elipsin en uzun yarıçapı $\lVert A \rVert_2 = \sigma_1 = 1.73$'tür. (b) $A$, maksimum normunun birim karesini bir paralelkenara dönüştürür. Paralelkenar, $A(1, 1) = (2, 1.3)$ köşesinde, yarı kenarı $\lVert A \rVert_\infty = 2$ olan kareye kadar uzanır.
:::

::: proposition prop:man-operator-norm-rules (Operatör normunun kuralları)
Bir operatör normu, $n \times n$ matrisler üzerinde bir normdur ve her $A$, $B$ ve $x$ için
$$ \lVert A x \rVert \le \lVert A \rVert \, \lVert x \rVert , \qquad \lVert A B \rVert \le \lVert A \rVert \, \lVert B \rVert , \qquad \lVert I \rVert = 1 . $$
:::

::: proof
$\lVert A \rVert$ için bir normun üç kuralı, $\lVert A x \rVert$ için olanlardan maksimum alınarak çıkar. İlk eşitsizlik tanımın kendisidir. İkincisi için $\lVert ABx \rVert \le \lVert A \rVert \, \lVert Bx \rVert \le \lVert A \rVert \, \lVert B \rVert \, \lVert x \rVert$ yazarız. Son kural geçerlidir, çünkü $Ix = x$.
:::

::: lean prop:man-operator-norm-rules
:::

$\lVert AB \rVert \le \lVert A \rVert \, \lVert B \rVert$ sağlayan bir matris normuna alt çarpımsal denir. Frobenius normu bunlardan biridir ama bir operatör normu değildir, çünkü $\lVert I \rVert_F = \sqrt n$. @eq:man-p-norms içindeki üç operatör normunun formülleri vardır.

::: proposition prop:man-norm-formulas (Üç operatör normu)
$n \times n$ bir $A$ matrisi için
$$ \lVert A \rVert_1 = \max_j \sum_{i=1}^n |a_{ij}| , \qquad \lVert A \rVert_\infty = \max_i \sum_{j=1}^n |a_{ij}| , \qquad \lVert A \rVert_2 = \sigma_1(A) . $$ {#eq:man-norm-formulas}
Yani $\lVert A \rVert_1$, $|a_{ij}|$ değerlerinin en büyük sütun toplamıdır ve $\lVert A \rVert_\infty$ en büyük satır toplamıdır.
:::

::: proof
$\lVert x \rVert_\infty = 1$ olsun. O zaman $|(Ax)_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$ olur, bu yüzden $\lVert A \rVert_\infty$ en çok en büyük satır toplamı kadardır. $i$. satır en büyük toplama sahip olsun ve $x_j = \overline{a_{ij}} / |a_{ij}|$ alalım, $a_{ij} = 0$ ise $x_j = 1$ alalım. O zaman $\lVert x \rVert_\infty = 1$ ve $(Ax)_i = \sum_j |a_{ij}|$ olur, yani sınıra ulaşılır. $\lVert A \rVert_1$ formülü @exr:man-one-norm alıştırmasıdır. 2-norm için @cor:spec-svd gereğince $A = U \Sigma V^*$ yazın. $U$ ve $V$ üniter olduğundan $\lVert A x \rVert_2 = \lVert \Sigma V^* x \rVert_2$ ve $\lVert V^* x \rVert_2 = \lVert x \rVert_2$ olur. $\Sigma$'nın en büyük uzatması, @thm:norm-sigma içindeki gibi $\sigma_1$'dir.
:::

::: lean prop:man-norm-formulas
:::

@fig:man-operator-norm içindeki matris için sütun toplamları 1.8 ve 1.5, satır toplamları 2 ve 1.3'tür. Yani $\lVert A \rVert_1 = 1.8$ ve $\lVert A \rVert_\infty = 2$ olur. $\lVert A \rVert_2 = 1.73$ ise en büyük tekil değeri gerektirir. 1-norm ve maksimum normu, elemanların üzerinden tek bir geçişle hesaplanır ve `examples/A2/cond` paketi bunları bu şekilde hesaplar.

::: check chk:man-norms
1. $x = (3, -4, 0)$ için $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun.
2. $A = \begin{bmatrix} 1 & -2 \\ 3 & 4 \end{bmatrix}$ için $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ ve $\lVert A \rVert_F$ değerlerini bulun.
3. $A^2 = A \ne 0$ olsun. Her operatör normunda $\lVert A \rVert \ge 1$ olduğunu gösterin.
:::
