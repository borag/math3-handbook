---
title: Matris normları
source: content/C3-numerical-linear-algebra/01-norms-conditioning/03-cond-matrix-norms.md
source_hash: "dda19191"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, kare bir matrisin [[operator-norm|operatör normunu]] tanımladı (@def:man-operator-norm) ve 1, 2 ve $\infty$ normlarını buldu (@prop:man-norm-formulas). Aynı tanım, $F^n$ ve $F^m$ üzerinde normlar verilmiş $m \times n$ türünden bir $A$ matrisi için de geçerlidir:
$$ \lVert A \rVert = \max_{x \ne 0} \frac{\lVert Ax \rVert}{\lVert x \rVert} . $$ {#eq:cond-operator-norm}
İki tarafta da $p$-norm kullanırsak $\lVert A \rVert_p$ yazarız. A2'deki formüller dikdörtgen matrisler için aynı ispatlarla geçerlidir: $\lVert A \rVert_1$, $|A|$ matrisinin en büyük sütun toplamıdır, $\lVert A \rVert_\infty$ en büyük satır toplamıdır ve $\lVert A \rVert_2 = \sigma_1(A)$'dır. Burada $|A|$, $|a_{ij}|$ modüllerinden oluşan matristir. $A$'nın sütun toplamları $A^*$'ın satır toplamları olduğundan $\lVert A \rVert_1 = \lVert A^* \rVert_\infty$ olur.

Rankı bir olan matrislerin operatör normu basittir.

::: lemma lem:cond-rank-one (Rankı bir olan bir matrisin normu)
$a \in F^m$ ve $b \in F^n$ olsun. $F^n$ ve $F^m$ üzerinde normlar verilmiş olsun ve $\lVert \cdot \rVert_D$, $F^n$ üzerindeki normun dual normu olsun. O zaman $\lVert a b^* \rVert = \lVert a \rVert \, \lVert b \rVert_D$ olur.
:::

::: proof
Her $x$ için $ab^* x = (b^* x) a$ olduğundan $\lVert ab^* x \rVert = |b^* x| \, \lVert a \rVert$ bulunur. @def:cond-dual-norm gereğince $\lVert x \rVert = 1$ üzerinde $|b^* x|$'in en büyük değeri $\lVert b \rVert_D$'dir.
:::

::: lean lem:cond-rank-one
:::

$\infty$-norm için $\lVert ab^* \rVert_\infty = \lVert a \rVert_\infty \lVert b \rVert_1$ olur. Bu, olması gerektiği gibi $|ab^*|$'in en büyük satır toplamıdır.

## Tutarlı normlar

Matrisler üzerindeki bazı yararlı normlar operatör normu değildir. Matrisler üzerindeki bir normdan istediğimiz şey, çarpımlar için geçerli kuraldır.

::: definition def:cond-consistent-norm (Tutarlı norm)
Her $m$ ve $n$ için $m \times n$ matrisler üzerinde birer norm içeren bir norm ailesine, $AB$ çarpımı tanımlı olduğu her durumda $\lVert AB \rVert \le \lVert A \rVert \, \lVert B \rVert$ oluyorsa **tutarlı** (consistent) denir.
:::

::: lean def:cond-consistent-norm
:::

$p$-normların operatör normları tutarlıdır, çünkü $\lVert ABx \rVert_p \le \lVert A \rVert_p \, \lVert B \rVert_p \, \lVert x \rVert_p$ olur. Bir vektör $n \times 1$ türünden bir matristir. Bu yüzden tutarlı bir norm $\lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$ eşitsizliğini de sağlar. Burada vektör normu, $n \times 1$ matrisler üzerindeki aynı ailedir. $\lVert A \rVert_F = (\sum_{i,j} |a_{ij}|^2)^{1/2}$ Frobenius normu tutarlıdır. $AB$'nin her elemanı, $A$'nın bir satırı ile $B$'nin bir sütununun çarpımıdır. Bu yüzden Cauchy-Schwarz eşitsizliğiyle şunu buluruz:
$$ \lVert AB \rVert_F^2 = \sum_{i,j} \Big| \sum_k a_{ik} b_{kj} \Big|^2 \le \sum_{i,j} \Big( \sum_k |a_{ik}|^2 \Big) \Big( \sum_k |b_{kj}|^2 \Big) = \lVert A \rVert_F^2 \, \lVert B \rVert_F^2 . $$
Frobenius normu bir operatör normu değildir, çünkü $\lVert I_n \rVert_F = \sqrt n$ iken her operatör normunda $\lVert I \rVert = 1$'dir.

Karşı örnek: en büyük modül $\lVert A \rVert_{\max} = \max_{i,j} |a_{ij}|$ matrisler üzerinde bir normdur ama tutarlı değildir. Birlerden oluşan $2 \times 2$ matris $J$ için $J^2 = 2J$ olduğundan $\lVert J^2 \rVert_{\max} = 2 > 1 = \lVert J \rVert_{\max}^2$ olur.

## Normları karşılaştırmak

Sonlu boyutlu bir uzaydaki bütün normlar denktir (@def:equivalent-norms) ve matrisler için sabitler basittir. @thm:norm-sigma gereğince $\lVert A \rVert_2 = \sigma_1$ ve $\lVert A \rVert_F^2 = \sigma_1^2 + \dots + \sigma_r^2$ olur, burada $r$ ranktır. Böylece
$$ \lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt r \, \lVert A \rVert_2 . $$ {#eq:cond-two-frobenius}
2-norm için tekil değerler gerekir. 1 ve $\infty$ normları ise elemanlar üzerinden tek bir geçişe mal olur. Sıradaki sonuç, pahalı normu ucuz normlarla sınırlar.

::: proposition prop:cond-two-norm-bound (2-norm için sınırlar) {lean="none: Mathlib has the infinity and 2 operator norms of matrices only as separate instances, with no 1-norm and no comparison between them"}
$m \times n$ türünden bir $A$ matrisi için
$$ \lVert A \rVert_2^2 \le \lVert A \rVert_1 \, \lVert A \rVert_\infty , \qquad \frac{1}{\sqrt n} \lVert A \rVert_\infty \le \lVert A \rVert_2 \le \sqrt m \, \lVert A \rVert_\infty . $$ {#eq:cond-two-norm-bound}
:::

::: proof
$A^* A$ matrisi Hermitsel ve pozitif yarı tanımlıdır ve en büyük özdeğeri $\sigma_1^2 = \lVert A \rVert_2^2$'dir. Spektral yarıçap hiçbir operatör normundan büyük değildir (@prop:man-rho-norm). Bu yüzden
$$ \lVert A \rVert_2^2 = \rho(A^* A) \le \lVert A^* A \rVert_\infty \le \lVert A^* \rVert_\infty \, \lVert A \rVert_\infty = \lVert A \rVert_1 \, \lVert A \rVert_\infty . $$
Öbür sınırlar için, @eq:man-norm-compare içindeki $y \in F^k$ için $\lVert y \rVert_\infty \le \lVert y \rVert_2 \le \sqrt k \, \lVert y \rVert_\infty$ eşitsizliğini kullanırız. O zaman şunlar bulunur:
$$ \lVert Ax \rVert_2 \le \sqrt m \, \lVert Ax \rVert_\infty \le \sqrt m \, \lVert A \rVert_\infty \lVert x \rVert_\infty \le \sqrt m \, \lVert A \rVert_\infty \lVert x \rVert_2 , $$
ve
$$ \lVert Ax \rVert_\infty \le \lVert Ax \rVert_2 \le \lVert A \rVert_2 \, \lVert x \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \, \lVert x \rVert_\infty . $$
:::

Örnek: satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $\lVert A \rVert_1 = 6$ ve $\lVert A \rVert_\infty = 7$ olduğundan $\lVert A \rVert_2 \le \sqrt{42} \approx 6.48$ olur. Gerçek değer, satırları $(10, 14)$ ve $(14, 20)$ olan $A^{\mathsf T} A$ matrisinin en büyük özdeğerinin karekökündür: $\lVert A \rVert_2 = ((30 + \sqrt{884})/2)^{1/2} \approx 5.4650$.

@fig:cond-ellipse normlardan ikisini resim olarak gösteriyor. 2-norm, birim çemberin görüntüsünün en uzun yarı eksenidir (@prop:ellipse). $\infty$-norm ise birim karenin görüntüsünü içeren, $0$ merkezli en küçük karenin yarı kenarıdır.

::: figure fig:cond-ellipse {fig=c3-cond-ellipse width=0.95}
Satırları $(1, 0.5)$ ve $(0.25, 1)$ olan $A$ matrisi. (a) $A$, birim çemberi bir elipse götürür ve yarıçapı $\lVert A \rVert_2 = \sigma_1 \approx 1.3828$ olan çember ona uzun eksenin uçlarında değer. (b) $A$, $\infty$-normun birim karesini bir paralelkenara götürür. Köşesi $A(1, 1) = (1.5, 1.25)$, yarı kenarı $\lVert A \rVert_\infty = 1.5$ olan karenin üzerindedir.
:::

$\lVert A \rVert_2$'yi tam tekil değer ayrışımı olmadan hesaplamak için $A^* A$'ya kuvvet yöntemini uygulayın. En büyük özdeğeri $\sigma_1^2$'dir ve özvektörü ilk sağ tekil vektör olan $v_1$'dir. Başlangıç $v_1$'e ortogonal değilse ve $\sigma_1 > \sigma_2$ ise hata her adımda $(\sigma_2 / \sigma_1)^2$ katına iner.

::: algorithm alg:cond-norm-two (Kuvvet yöntemiyle 2-norm)
1. $v \leftarrow (1, \dots, 1)/\sqrt n$, $s \leftarrow 0$
2. tekrarlayın:
3. | $w \leftarrow A^{\mathsf T} (A v)$
4. | $s_{\text{old}} \leftarrow s$, $s \leftarrow \lVert w \rVert_2^{1/2}$, $v \leftarrow w / \lVert w \rVert_2$
5. $|s - s_{\text{old}}| \le \text{tol} \cdot s$ olana kadar
6. $\lVert A v \rVert_2$ değerini döndürün
:::

$\lVert v \rVert_2 = 1$ iken dönen $\lVert Av \rVert_2$ değeri hiçbir zaman $\sigma_1$'den büyük değildir, yani yöntem bir alt sınır verir. `norms` paketindeki `TwoNorm` fonksiyonu yöntemi gerçek matrisler üzerinde çalıştırır. Yukarıdaki örneğin matrisi için 20'den az adımda $5.4649857$ döndürür ve `TestTwoNorm` testi rastgele matrisleri, bir Jacobi yönteminin tekil değerleriyle karşılaştırarak kontrol eder.

```go file=examples/C3/norms/norms.go region=norm-two
n := A.Cols
v = make([]float64, n)
for i := range v {
    v[i] = 1 / math.Sqrt(float64(n)) // a fixed start; a random one avoids a start orthogonal to v₁
}
for steps = 1; steps <= maxit; steps++ {
    w := A.MulTVec(A.MulVec(v)) // w = AᵀA v
    nw := mat.Norm2(w)
    if nw == 0 {
        return 0, v, steps
    }
    for i := range v {
        v[i] = w[i] / nw
    }
    s := math.Sqrt(nw) // ‖AᵀAv‖ ≤ σ₁², with equality at v = v₁
    if math.Abs(s-sigma) <= tol*s {
        return mat.Norm2(A.MulVec(v)), v, steps
    }
    sigma = s
}
```

## Üniter değişmez normlar

2-norm ve Frobenius normu, $A$ bir üniter matrisle çarpıldığında değişmez.

::: definition def:cond-unitarily-invariant (Üniter değişmez norm)
$m \times n$ matrisler üzerindeki bir norma, her $A$ için ve $m$ mertebeli her üniter $U$ ile $n$ mertebeli her üniter $V$ için $\lVert UAV \rVert = \lVert A \rVert$ oluyorsa **üniter değişmez** (unitarily invariant) denir.
:::

::: lean def:cond-unitarily-invariant
:::

$A = U \Sigma V^*$ tekil değer ayrışımı ise (@thm:svd), üniter değişmez bir norm için $\lVert A \rVert = \lVert \Sigma \rVert$ olur. Yani böyle bir norm tekil değerlerin bir fonksiyonudur ve başka hiçbir şeyin değildir. Karşı örnek: $\infty$-norm üniter değişmez değildir. $\pi/4$ açısıyla dönme $Q$ için $\lVert Q \rVert_\infty = \sqrt 2$ iken $\lVert I \rVert_\infty = 1$'dir.

::: definition def:cond-schatten (Schatten ve Ky Fan normları)
$A$'nın tekil değerleri $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_\nu \ge 0$ olsun, burada $\nu = \min(m, n)$. $1 \le p \le \infty$ için $A$'nın **Schatten p-norm**u, tekil değerlerinin vektörünün $p$-normudur:
$$ \lVert A \rVert_{S_p} = \Big( \sum_{i=1}^\nu \sigma_i^p \Big)^{1/p} , \qquad \lVert A \rVert_{S_\infty} = \sigma_1 . $$ {#eq:cond-schatten}
$1 \le k \le \nu$ için **Ky Fan k-norm**u, en büyük $k$ tekil değerin toplamıdır: $\lVert A \rVert_{(k)} = \sigma_1 + \dots + \sigma_k$.
:::

::: lean def:cond-schatten
:::

Schatten $\infty$-normu ve Ky Fan 1-normu, 2-normdur. @thm:norm-sigma gereğince Schatten 2-normu Frobenius normudur. Schatten 1-normu ile Ky Fan $\nu$-normu aynıdır: bütün tekil değerlerin toplamıdır ve nükleer norm ya da iz normu diye adlandırılır. Örnek: $A = \operatorname{diag}(3, 2, 1)$ için $p = 1, 2, \infty$ olduğunda Schatten normları $6$, $\sqrt{14} \approx 3.742$ ve $3$'tür, Ky Fan normları ise $3$, $5$ ve $6$'dır. @fig:cond-schatten bu matrisin Schatten normunu bütün $p$ değerleri için gösteriyor.

::: figure fig:cond-schatten {fig=c3-cond-schatten width=0.8}
Tekil değerleri $3$, $2$ ve $1$ olan matrisin $1/p$'ye göre Schatten normu. $1/p = 0$ noktasında spektral norm $3$'ten başlar, $1/p = \frac12$ noktasında Frobenius normu $\sqrt{14}$'ten geçer ve $1/p = 1$ noktasında nükleer norm $6$'ya yükselir. Kesikli çizgiler $3$, $5$ ve $6$ olan Ky Fan normlarını gösterir.
:::

Bu fonksiyonların üçgen eşitsizliğini sağladığı açık değildir. İspat, ispatsız vereceğimiz bir von Neumann eşitsizliğini kullanır (@exr:cond-trace-inequality). Tekil değerleri $\sigma_i(A)$ ve $\sigma_i(B)$ olan $m \times n$ türünden $A$ ve $B$ matrisleri için
$$ |\operatorname{tr}(B^* A)| \le \sum_{i=1}^\nu \sigma_i(A) \, \sigma_i(B) . $$ {#eq:cond-trace-inequality}
$A = U \Sigma V^*$ ve $1/p + 1/p' = 1$ olsun. @eq:cond-trace-inequality ve @thm:cond-holder gereğince $|\operatorname{tr}(B^* A)| \le \lVert A \rVert_{S_p} \lVert B \rVert_{S_{p'}}$ olur. $y$, $(\sigma_1, \dots, \sigma_\nu)$ vektörü için Hölder eşitsizliğinde eşitlik veren vektör olmak üzere $B = U \operatorname{diag}(y) V^*$ alırsak $\operatorname{tr}(B^* A) = \sum_i y_i \sigma_i$ buluruz ve sınıra ulaşılır. Böylece
$$ \lVert A \rVert_{S_p} = \max \{ |\operatorname{tr}(B^* A)| : \lVert B \rVert_{S_{p'}} = 1 \} . $$
Bu, $A$'nın doğrusal fonksiyonlarının modüllerinin bir maksimumudur. Bu yüzden @eq:cond-p-norm-max içindeki gibi üçgen eşitsizliğini sağlar. Aynı biçimde Ky Fan $k$-normu, $\lVert B \rVert_2 \le 1$ olan ve rankı en çok $k$ olan $B$ matrisleri üzerinde $|\operatorname{tr}(B^* A)|$'nın en büyük değeridir [@fan1951]. $UAV$'nin tekil değerleri $A$'nınkilerle aynı olduğundan her iki aile de üniter değişmezdir. `TestTwoNorm` testi, tekil değerlerden hesaplanan Schatten 2-normunun Frobenius normuyla uyuştuğunu kontrol eder.

::: check chk:cond-matrix-norms
1. Satırları $(2, -1)$ ve $(0, 3)$ olan $A$ için $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ ve $\lVert A \rVert_F$ değerlerini bulun ve $\lVert A \rVert_2^2 \le \lVert A \rVert_1 \lVert A \rVert_\infty$ eşitsizliğini kontrol edin.
2. $a = (1, 2)$ ve $b = (3, -1)$ için $\lVert ab^{\mathsf T} \rVert_1$ değerini bulun.
3. Bir matrisin tekil değerleri $4$ ve $3$'tür. Schatten 1, 2 ve $\infty$ normlarını bulun.
:::
