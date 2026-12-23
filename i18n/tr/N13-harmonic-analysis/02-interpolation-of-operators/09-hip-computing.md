---
title: "Normları hesaplama"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/09-hip-computing.md
source_hash: "fc69ae47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen bir $A$ matrisinin $\ell^p$'den $\ell^q$'ya normu ne kadar büyüktür? Üç durumun formülü vardır. $\ell^1$'den $\ell^q$'ya, bir sütunun en büyük $\ell^q$ normudur. $\ell^p$'den $\ell^\infty$'a, bir satırın en büyük $\ell^{p'}$ normudur. $\ell^2$'den $\ell^2$'ye en büyük tekil değerdir. Genelde $\lVert Ax \rVert_q$'nun, $\ell^p$'nin birim küresi üzerinde birçok yerel maksimumu olabilir.

$y \ne 0$ vektörü ve $1 < q < \infty$ için $D_q(y)$, elemanları $\operatorname{sgn}(y_i) |y_i|^{q-1}$ olan vektörün $\ell^{q'}$'deki normuna bölünmüşü olsun. Bu, Hölder eşitsizliğindeki eşitlik durumudur: $D_q(y)$, $\lVert u \rVert_{q'} = 1$ ve $\sum_i y_i \overline{u_i} = \lVert y \rVert_q$ olan biricik $u$ vektörüdür.

::: algorithm alg:hip-norm (Bir norm için kuvvet yöntemi)
1. girdi: bir $A \ne 0$ matrisi, $1 < p, q < \infty$ üsleri, $\lVert x \rVert_p = 1$ ve $Ax \ne 0$ olan bir $x$ başlangıcı ve bir $N$ adım sayısı
2. $N$ kez yineleyin: $u = D_q(Ax)$, sonra $z = A^* u$, sonra $x = D_{p'}(z)$ olsun
3. $\lVert Ax \rVert_q$ ve $x$'i döndürün
:::

```go file=examples/N13/interpolation/interpolation.go region=power
value := Norm(Mul(a, x), q)
for k := 0; k < steps && value > 0; k++ {
    u := Dual(Mul(a, x), q)
    x = Dual(MulAdj(a, u), Conj(p))
    value = Norm(Mul(a, x), q)
}
```

$p = q = 2$ için bu, $A^* A$ matrisi için alışılmış kuvvet yöntemidir.

::: proposition prop:hip-power (Yöntem ne bulur) {lean="none: Mathlib has no norms of matrices between two different spaces of this kind computed by iteration"}
$1 < p, q < \infty$ olsun ve $\lVert A \rVert$, $A \ne 0$'ın $\ell^p$'den $\ell^q$'ya normu olsun.

1. $\lVert Ax \rVert_q$ değerleri bir adımdan sonrakine hiçbir zaman düşmez ve hiçbiri $\lVert A \rVert$'nın üstünde değildir.
2. $A$'nın elemanları en az $0$ ve $p \ge q$ olsun. Elemanları $x_j > 0$ ve $\lVert x \rVert_p = 1$ olan bir $x$ vektörü, $\lambda > 0$ ile ve kuvvetler eleman eleman alınarak $A^{T} (Ax)^{q-1} = \lambda^q x^{p-1}$'i sağlıyorsa $\lVert A \rVert = \lambda$'dır.
3. $A$'nın bütün elemanları pozitif ve $p \ge q$ ise değerler, elemanları en az $0$ olan her başlangıçtan $\lVert A \rVert$'ya yakınsar.
:::

::: proof
1. $y = Ax$, $u = D_q(y)$, $z = A^* u$ ve $x^+ = D_{p'}(z)$ olsun. Hölder eşitsizliği gereğince
$$ \lVert Ax \rVert_q = \sum_i y_i \overline{u_i} = \sum_j x_j \overline{z_j} \le \lVert z \rVert_{p'} = \sum_j x_j^+ \overline{z_j} = \sum_i (A x^+)_i \overline{u_i} \le \lVert A x^+ \rVert_q . $$ {#eq:hip-power}

2. $f$ bir vektör olsun. $|Af| \le A|f|$ olduğundan $f_j \ge 0$ alabiliriz. $y = Ax$ olsun. $t \mapsto t^q$ fonksiyonu dışbükeydir ve $\sum_j a_{ij} x_j = y_i$'dir. Demek ki Jensen eşitsizliği şunu verir:
$$ (Af)_i^q = \Big( \sum_j a_{ij} x_j \, \frac{f_j}{x_j} \Big)^q \le y_i^{q-1} \sum_j a_{ij} x_j \Big( \frac{f_j}{x_j} \Big)^q . $$
$i$ üzerinden toplam ve $x$ için denklem $\lVert Af \rVert_q^q \le \lambda^q \sum_j x_j^p (f_j / x_j)^q$ verir. $\sum_j x_j^p = 1$ ve $q \le p$ olduğundan bu toplam en çok $\big( \sum_j x_j^p (f_j / x_j)^p \big)^{q/p} = \lVert f \rVert_p^q$'dur. $f = x$ için bütün adımlar eşitliktir.

3. Bu, @exr:hip-hilbert-compute alıştırmasının birinci maddesidir.
:::

::: example ex:hip-power (Üç çalıştırma)
$(1, 0)$ başlangıcıyla $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$, $p = 3$ ve $q = 2$ olsun. Değerler $3.162278$, $6.089615$, $6.089672$'dir ve limit, $x = (0.719185, 0.856362)$'de, $6.089671801$'dir. 3. madde gereğince norm budur. $\ell^2 \to \ell^2$ ve $\ell^\infty \to \ell^2$ uç noktalarıyla @thm:hip-riesz-thorin, $5.4650^{2/3} \cdot 7.6158^{1/3} = 6.1042$ sınırını verir.

@ex:hip-real-complex içindeki matris, $p = 4$ ve $q = \frac43$ için, 20 gerçek başlangıcın en iyisi $1.732051$, 20 karmaşık başlangıcın en iyisi $2$ verir. Matrisin negatif bir elemanı vardır, dolayısıyla bir çalıştırma yalnızca bir alt sınır verir.

$\ell^2$'den $\ell^4$'e birim dönüşüm için $\frac{1}{\sqrt2} (1, 1)$ başlangıcı yerinden oynamaz. Değeri $0.8409$'dur, ama norm $1$'dir. Burada $p < q$'dur.
:::

::: check chk:hip-computing
1. $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$'ün $\ell^1$'den $\ell^2$'ye ve $\ell^2$'den $\ell^\infty$'a normu nedir?
2. İki işaretten de elemanları olan bir matris için bir çalıştırma $5$ değerinde biter. Norm hakkında ne biliyorsunuz?
3. 2\. maddenin ispatının hangi adımı $p < q$ için bozulur?
:::
