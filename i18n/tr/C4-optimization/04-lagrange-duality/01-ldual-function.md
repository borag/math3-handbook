---
title: Dual fonksiyon
source: content/C4-optimization/04-lagrange-duality/01-ldual-function.md
source_hash: "6634c51c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün problemi Bölüm 3'teki @eq:kkt-problem problemidir:
$$ \text{minimize edin: } f(x) \quad \text{kısıtlar:} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , \quad h_j(x) = 0 \ (j = 1, \dots, p) . $$
Fonksiyonlar artık $+\infty$ değerini alabilir; böylece bir tanım kümesi fonksiyonların içine yerleştirilebilir. $D$, $f$ ile bütün $g_i$ ve $h_j$ fonksiyonlarının sonlu olduğu noktaların kümesi olsun ve $D$'nin boş olmadığını varsayın. Olurlu küme $S = \{ x \in D : g_i(x) \le 0, \ h_j(x) = 0 \}$, $p^* = \inf_{x \in S} f(x)$'tir ve $S$ boşsa $p^* = +\infty$ alınır. Bu bölümde bu probleme **primal problem** denir. [[lagrange-function|Lagrange fonksiyonu]] şudur:
$$ \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) , \qquad x \in D , \ \lambda \in \mathbb{R}^m , \ \nu \in \mathbb{R}^p . $$ {#eq:ldual-lagrange}

::: definition def:ldual-dual-function (Dual fonksiyon)
Problemin **dual fonksiyon**u (dual function) şudur:
$$ q(\lambda, \nu) = \inf_{x \in D} \mathcal{L}(x, \lambda, \nu) , \qquad \lambda \in \mathbb{R}^m , \ \nu \in \mathbb{R}^p . $$ {#eq:ldual-dual-function}
Bu fonksiyon $-\infty$ değerini alabilir.
:::

::: lean def:ldual-dual-function
:::

İnfimum, hiçbir kısıt olmadan bütün $D$ üzerinden alınır. Kısıtlar yalnızca $\lambda_i$ ve $\nu_j$ fiyatları aracılığıyla işe girer. $q$ harfi, $g$ harfi kısıtlara kalsın diye seçilmiştir.

::: proposition prop:ldual-concave (Dual fonksiyon içbükeydir)
$f$, $g_i$ ve $h_j$ fonksiyonları ne olursa olsun, dual fonksiyon içbükeydir.
:::

::: proof
Sabit bir $x \in D$ için $(\lambda, \nu) \mapsto \mathcal{L}(x, \lambda, \nu)$ dönüşümü afindir. Dolayısıyla $-q$, $-\mathcal{L}(x, \cdot, \cdot)$ afin fonksiyonlarının supremumudur ve @prop:cvxf-supremum gereğince dışbükeydir.
:::

::: lean prop:ldual-concave
:::

@fig:ldual-dual-function içindeki resim bunu @eq:ldual-running için çizer. Olurlu ya da olurlu olmayan her $x$, bir $\lambda \mapsto f(x) + \lambda g(x)$ doğrusu verir ve $q$, bu doğruların hepsinin alt kenarıdır. $g(x) > 0$ olan bir nokta yükselen bir doğru, $g(x) < 0$ olan bir nokta alçalan bir doğru verir.

::: figure fig:ldual-dual-function {fig=c4-ldual-dual-function width=0.75}
$x = 0, 1, 1.5, 2, 2.5$ ve $3$ için $\lambda \mapsto x^2 + 1 + \lambda (x - 2)(x - 4)$ doğruları ve alt zarfları $q(\lambda)$ (vurgulu). $x = 2$ doğrusu $5$ yüksekliğinde yataydır, çünkü kısıt orada aktiftir. Doğru, $q$'ya maksimumu olan $q(2) = 5$ noktasında değer.
:::

## Dört örnek

Birçok problem için dual fonksiyonun kapalı bir biçimi vardır. Aşağıdaki her örnekte $x$ üzerindeki minimizasyon kısıtsız bir minimizasyondur.

::: proposition prop:ldual-lp-dual (Doğrusal programın duali)
$m \times n$ boyutlu bir $A$ matrisiyle “$Ax = b$ ve $x \ge 0$ kısıtlarıyla $\langle c, x \rangle$ fonksiyonunu minimize edin” doğrusal programı için şu sağlanır:
$$ q(\lambda, \nu) = \begin{cases} -\langle b, \nu \rangle & \text{eğer } c + A^{\mathsf T} \nu - \lambda = 0 , \\ -\infty & \text{aksi hâlde.} \end{cases} $$
:::

::: proof
Kısıtlar, $\lambda_i$ çarpanlı $-x_i \le 0$ ve $\nu$ çarpanlı $Ax - b = 0$ kısıtlarıdır. Dolayısıyla
$$ \mathcal{L}(x, \lambda, \nu) = \langle c, x \rangle - \langle \lambda, x \rangle + \langle \nu, Ax - b \rangle = -\langle b, \nu \rangle + \langle c + A^{\mathsf T} \nu - \lambda, x \rangle . $$
$x$'in afin bir fonksiyonu $\mathbb{R}^n$ üzerinde yalnızca sabitse alttan sınırlıdır.
:::

::: lean prop:ldual-lp-dual
:::

*En küçük norm.* “$Ax = b$ kısıtıyla $\lVert x \rVert^2$ fonksiyonunu minimize edin” problemi için Lagrange fonksiyonu $\lVert x \rVert^2 + \langle \nu, Ax - b \rangle$, $x$'in dışbükey kuadratik bir fonksiyonudur. Gradyanı $2x + A^{\mathsf T} \nu$, $x = -\frac12 A^{\mathsf T} \nu$ noktasında sıfırdır, dolayısıyla
$$ q(\nu) = -\tfrac14 \lVert A^{\mathsf T} \nu \rVert^2 - \langle b, \nu \rangle . $$ {#eq:ldual-least-norm}
Bu, $\nu$'nün kısıtsız, içbükey kuadratik bir fonksiyonudur.

*Dışbükey bir kuadratik program.* $Q$ pozitif tanımlı olsun ve $Ax \le b$ kısıtıyla $\frac12 \langle x, Qx \rangle + \langle c, x \rangle$ fonksiyonunu minimize edin. Lagrange fonksiyonunun $x$'e göre gradyanı $Qx + c + A^{\mathsf T} \lambda$'dır ve $x(\lambda) = -Q^{-1}(c + A^{\mathsf T} \lambda)$ noktasında sıfırdır. Bunu yerine koyunca şu bulunur:
$$ q(\lambda) = -\tfrac12 \langle c + A^{\mathsf T} \lambda, Q^{-1} (c + A^{\mathsf T} \lambda) \rangle - \langle b, \lambda \rangle . $$ {#eq:ldual-qp-dual}
Dual yine kuadratik bir problemdir, yalnızca $Ax \le b$ yerine basit $\lambda \ge 0$ kısıtları vardır. Bir program $q$'yu tek bir doğrusal sistemi çözerek hesaplayabilir.

::: algorithm alg:ldual-dual-value (İç minimizasyonla dual fonksiyon) {lean="none: the routine solves a linear system in floating point, and Mathlib has no specification for its output"}
Girdi: $Q$ pozitif tanımlı, $c$, $A$, $b$ ve $\lambda \ge 0$ fiyatları.
1. $Q x = -(c + A^{\mathsf T} \lambda)$ sistemini çözün
2. $q \leftarrow \frac12 \langle x, Qx \rangle + \langle c, x \rangle + \langle \lambda, Ax - b \rangle$ olsun
3. $q$ değerini ve $q$'nun $\lambda$'daki gradyanı olan $Ax - b$ değerini döndürün
:::

Üçüncü adım doğrudur, çünkü $x(\lambda)$ noktasında $\nabla_x \mathcal{L} = 0$'dır. Dolayısıyla zincir kuralı, $\mathcal{L}$'nin $\lambda$'ya göre türevi olan $\nabla q(\lambda) = Ax(\lambda) - b$ sonucunu verir. Gradyanla birlikte `examples/C4/dual/` içindeki program, $q$ üzerinde $\lambda \leftarrow \max(\lambda + s (Ax - b), 0)$ adımlarıyla tırmanır. @exr:kkt-triangle alıştırmasındaki, üçgenin $(2, 1)$ noktasına en yakın noktası problemi $Q = I$ ve $c = -(2, 1)$ ile yazılırsa, $s = \frac13$ adım uzunluğuyla $200$ adımdan sonra $q(\lambda)$, $f(x^*) = -\frac32$ değerinin $10^{-8}$ yakınındadır. Ayrıca $\lambda$, Bölüm 3'teki $(0, 0, 1)$ çarpanlarına yakınsar.

```go file=examples/C4/dual/dual.go region=dual-value
r := make([]float64, len(p.C)) // r = −(c + Aᵀλ)
for k := range r {
    r[k] = -p.C[k]
}
for i, a := range p.A {
    addScaled(r, -lam[i], a)
}
x = f.Solve(r) // step 1: Qx = −(c + Aᵀλ)
q = 0.5*dot(x, matVec(p.Q, x)) + dot(p.C, x)
grad = make([]float64, len(p.A))
for i, a := range p.A {
    grad[i] = dot(a, x) - p.B[i] // g_i(x(λ)), the partial derivative of q in λ_i
    q += lam[i] * grad[i]
}
```

*İkiye bölüntüleme.* Dördüncü problem dışbükey değildir. $W$ simetrik bir $n \times n$ matris olsun ve her $i$ için $x_i^2 = 1$ kısıtlarıyla $\langle x, Wx \rangle$ fonksiyonunu minimize edin. Olurlu bir $x$'in elemanları $\pm 1$'dir, dolayısıyla $\{ 1, \dots, n \}$ kümesini iki parçaya ayırır ve $\langle x, Wx \rangle = \sum_{i, j} W_{ij} x_i x_j$ ifadesi $W_{ij}$ değerini bir parçanın içinde $+$ işaretiyle, parçalar arasında $-$ işaretiyle sayar. $2^n$ olurlu nokta vardır ve her $W$ için en iyisini hızla bulan bir yöntem bilinmemektedir. Yine de dual fonksiyon kolaydır:
$$ \mathcal{L}(x, \nu) = \langle x, Wx \rangle + \sum_i \nu_i (x_i^2 - 1) = \langle x, (W + \operatorname{diag} \nu) x \rangle - \sum_i \nu_i . $$
Bir kuadratik form ancak ve ancak matrisi [[positive-semidefinite|pozitif yarı tanımlı]] ise alttan sınırlıdır ve o zaman infimumu $0$'dır. Dolayısıyla
$$ q(\nu) = \begin{cases} -\sum_i \nu_i & \text{eğer } W + \operatorname{diag} \nu \text{ pozitif yarı tanımlı ise,} \\ -\infty & \text{aksi hâlde.} \end{cases} $$ {#eq:ldual-partition-dual}

::: proposition prop:ldual-partition-bound (Bölüntüleme için özdeğer sınırı) {lean="none: the eigenvalue bound on the quadratic form needs spectral theory of symmetric matrices in a form that is long to use"}
$\lambda_{\min}$, $W$'nin en küçük özdeğeri olsun. Burada $\lambda_{\min}$ ve $W$'nin $\lambda_k$ özdeğerleri çarpan değildir. O zaman her $x \in \{ -1, 1 \}^n$ için $\langle x, Wx \rangle \ge n \lambda_{\min}$ olur ve $\nu = -\lambda_{\min} (1, \dots, 1)$ noktasında $q(\nu) = n \lambda_{\min}$ olur.
:::

::: proof
Bu $\nu$ için $W + \operatorname{diag} \nu = W - \lambda_{\min} I$ matrisinin özdeğerleri $\lambda_k - \lambda_{\min} \ge 0$'dır, dolayısıyla @eq:ldual-partition-dual eşitliğinden $q(\nu) = n \lambda_{\min}$ olur. Eşitsizlik aynı zamanda Rayleigh teoremidir: $\lVert x \rVert^2 = n$ olduğundan @thm:rayleigh gereğince $\langle x, Wx \rangle \ge \lambda_{\min} \lVert x \rVert^2 = n \lambda_{\min}$.
:::

## Eşlenikler aracılığıyla dual fonksiyon

Kısıtlar doğrusal olduğunda dual fonksiyon kılık değiştirmiş hâliyle $f$'nin [[convex-conjugate|eşleniği]]dir. @def:cvxf-conjugate tanımından $f^*(y) = \sup_x ( \langle y, x \rangle - f(x) )$ olduğunu hatırlayın.

::: proposition prop:ldual-conjugate-form (Eşlenik aracılığıyla dual fonksiyon)
“$Ax \le b$ ve $Cx = d$ kısıtlarıyla $f(x)$'i minimize edin” problemi için
$$ q(\lambda, \nu) = -f^*(-A^{\mathsf T} \lambda - C^{\mathsf T} \nu) - \langle b, \lambda \rangle - \langle d, \nu \rangle . $$
:::

::: proof
$x$ içeren terimleri toplayın:
$$ q(\lambda, \nu) = \inf_x \big( f(x) + \langle A^{\mathsf T} \lambda + C^{\mathsf T} \nu, x \rangle \big) - \langle b, \lambda \rangle - \langle d, \nu \rangle , $$
ve $y = -A^{\mathsf T} \lambda - C^{\mathsf T} \nu$ için $\inf_x ( f(x) - \langle y, x \rangle ) = -f^*(y)$'dir.
:::

::: lean prop:ldual-conjugate-form
:::

Demek ki bir eşlenikler tablosu aynı zamanda bir dualler tablosudur. Herhangi bir norm ile “$Ax = b$ kısıtıyla $\lVert x \rVert$ fonksiyonunu minimize edin” problemi için normun eşleniği, @sec:cvxf-conjugate kısmındaki $\lVert \cdot \rVert_*$ dual normunun birim yuvarının gösterge fonksiyonudur. Dual fonksiyon, $\lVert A^{\mathsf T} \nu \rVert_* \le 1$ olduğunda $q(\nu) = -\langle b, \nu \rangle$, aksi hâlde $-\infty$'dur. $\nu$ yerine $-\nu$ yazarsanız dual problem “$\lVert A^{\mathsf T} \nu \rVert_* \le 1$ kısıtıyla $\langle b, \nu \rangle$ fonksiyonunu maksimize edin” biçimini alır.

::: check chk:ldual-function
“$2 - x \le 0$ kısıtıyla $x^2$'yi minimize edin” probleminin dual fonksiyonunu hesaplayın. En büyük değerini nerede alır ve bu en büyük değer nedir?
:::
