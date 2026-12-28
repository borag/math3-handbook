---
title: Eşlenik gradyanların Lanczos'tan türetilmesi
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/02-cgm-derivation.md
source_hash: "b8efcd77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, eşlenik gradyan yöntemini daha iyi bir en dik iniş olarak tanıttı ve A2 onun optimalliğini tümevarımla ispatladı. Burada yöntemi Bölüm 10'daki Lanczos sürecinden türetiyoruz. Türetim, kısa indirgeme bağıntılarının nereden geldiğini açıklar ve bir CG çalışmasının Lanczos matrisini de bedavaya verir.

## Enerji normu

::: definition def:cgm-energy-norm (Enerji normu)
$A$ simetrik pozitif tanımlı olsun. Bir $x$ vektörünün **enerji normu** (energy norm) ya da **A-normu** (A-norm) $\lVert x \rVert_A = (x^{\mathsf T} A x)^{1/2}$ ile tanımlanır. Bu norm, $\langle x, y \rangle_A = x^{\mathsf T} A y$ iç çarpımından gelir.
:::

::: lean def:cgm-energy-norm
:::

Ad mekanikten gelir. Ayrık bir esnek sistemin enerjisi olan $f(x) = \tfrac12 x^{\mathsf T} A x - b^{\mathsf T} x$ için $2(f(x) - f(x^{*})) = \lVert x - x^{*} \rVert_A^{2}$ olur. Yani $\lVert x - x^{*} \rVert_A$'yı küçültmek enerjiyi küçültmektir ve bunu $x^{*}$'ı bilmeden yapabiliriz.

::: definition def:cgm-conjugate (Eşlenik doğrultular)
$p^{\mathsf T} A q = 0$ ise, yani $p$ ve $q$ vektörleri $\langle \cdot , \cdot \rangle_A$ içinde ortogonal ise bu vektörlere **A-eşlenik** (A-conjugate) denir. İkişer ikişer A-eşlenik olan sıfırdan farklı $p_0, \dots, p_{k - 1}$ vektörlerine **eşlenik doğrultular** (conjugate directions) denir.
:::

::: lean def:cgm-conjugate
:::

Eşlenik doğrultular, her ortogonal küme gibi doğrusal bağımsızdır. Enerji normunda minimizasyonu, tek boyutlu problemlerin toplamı hâline getirirler.

::: proposition prop:cgm-conjugate-directions (Eşlenik doğrultular boyunca minimizasyon) {lean="none: the minimization over x_0 plus the span of the directions needs a projection argument in the A-inner product and the residuals of the recurrence, a long proof that is not done here"}
$p_0, \dots, p_{k - 1}$ eşlenik doğrultular ve $x_0$ bir vektör olsun. $x_j$ vektörleri şöyle tanımlansın:
$$ x_{j + 1} = x_j + \alpha_j p_j , \qquad \alpha_j = \frac{p_j^{\mathsf T} r_j}{p_j^{\mathsf T} A p_j} , \qquad r_j = b - A x_j . $$
O zaman $x_k$, $x_0 + \operatorname{span} \{ p_0, \dots, p_{k - 1} \}$ üzerinde $\lVert x^{*} - x \rVert_A$'yı minimize eder.
:::

::: proof
$\lVert x^{*} - x_0 - \sum_j c_j p_j \rVert_A$'nın minimize edicisi, $e_0 = x^{*} - x_0$ vektörünün A-ortogonal izdüşümüdür ve $p_j$'ler $\langle \cdot , \cdot \rangle_A$ içinde ortogonal olduğundan $c_j = p_j^{\mathsf T} A e_0 / p_j^{\mathsf T} A p_j$ olur. Şimdi $A e_j = r_j$ ve $e_j = e_0 - \sum_{i < j} \alpha_i p_i$ olduğundan, eşleniklik gereğince $p_j^{\mathsf T} r_j = p_j^{\mathsf T} A e_j = p_j^{\mathsf T} A e_0$ olur. Böylece her $j$ için $\alpha_j = c_j$ bulunur.
:::

Soru, eşlenik doğrultuları ucuza nasıl üreteceğimizdir. $\langle \cdot , \cdot \rangle_A$ içinde Gram-Schmidt yöntemi bütün önceki doğrultuları gerektirirdi. Lanczos süreci iki vektörün yettiğini gösterir.

## Galerkin ve Lanczos

$A$ üzerinde $v_1 = b / \lVert b \rVert$ ile Lanczos sürecini (@def:arn-lanczos) çalıştırın. Bu bölümde $T_k$ Chebyshev polinomudur, bu yüzden Lanczos matrisi için $J_k$ yazıyoruz. Köşegeni $\delta_1, \dots, \delta_k$, yanındaki elemanları $\eta_1, \dots, \eta_{k - 1}$'dir. $\alpha$ ve $\beta$ harfleri CG'nin katsayıları için ayrılmıştır. Lanczos bağıntısı @eq:arn-lanczos-relation şöyle yazılır:
$$ A V_k = V_k J_k + \eta_k v_{k + 1} e_k^{\mathsf T} . $$ {#eq:cgm-lanczos}
$y^{\mathsf T} J_k y = \lVert V_k y \rVert_A^{2}$ olduğundan $J_k = V_k^{\mathsf T} A V_k$ pozitif tanımlıdır.

Galerkin koşulu, $r_k = b - A x_k$ vektörü $\mathcal{K}_k(A, b)$'ye ortogonal olacak şekilde $x_k \in \mathcal{K}_k(A, b)$ ister. $x_k = V_k y_k$ ile bu koşul $V_k^{\mathsf T} (b - A V_k y_k) = 0$ olur; yani şu eşitlikler sağlanır:
$$ J_k y_k = \lVert b \rVert e_1 , \qquad r_k = - \eta_k (e_k^{\mathsf T} y_k) \, v_{k + 1} . $$ {#eq:cgm-galerkin}
Burada $e_1$ ve $e_k$ birim vektörlerdir, hata değildir. İkinci formül, @eq:cgm-lanczos ve $b = \lVert b \rVert V_k e_1$ eşitliklerinden çıkar. Demek ki her artık bir Lanczos vektörünün katıdır ve artıklar ortogonaldir.

Galerkin vektörü en iyidir. $d \in \mathcal{K}_k$ olsun. O zaman $x^{*} - (x_k + d) = e_k - d$ ve $d^{\mathsf T} A e_k = d^{\mathsf T} r_k = 0$ olur. Dolayısıyla şu eşitlik elde edilir:
$$ \lVert e_k - d \rVert_A^{2} = \lVert e_k \rVert_A^{2} + \lVert d \rVert_A^{2} . $$ {#eq:cgm-pythagoras}
$x \in \mathcal{K}_k$ üzerinde $\lVert x^{*} - x \rVert_A$'nın minimumu $d = 0$ noktasında ve yalnızca orada alınır. Bu, Galerkin koşulundan yeniden ispatlanan @thm:nla-cg-optimal teoremidir.

## $L D L^{\mathsf T}$'den kısa indirgeme bağıntıları

$J_k y_k = \lVert b \rVert e_1$ sistemini her adımda yeniden çözmek $V_k$'nin tamamını gerektirirdi. $J_k$'nin ayrışımı bunu önler.

::: theorem thm:cgm-lanczos-cg (Lanczos'tan CG) {lean="none: the statement compares the Galerkin vectors of the Lanczos process with the iterates of the algorithm of Hestenes and Stiefel, which is pseudocode, and Mathlib has neither process"}
$A$ simetrik pozitif tanımlı, $b \ne 0$ olsun ve $b / \lVert b \rVert$ ile başlayan Lanczos süreci durmadan $k$ adım çalışsın. $x_j$, $j \le k$ için @eq:cgm-galerkin Galerkin vektörleri ve $x_0 = 0$ olsun.

1. $x_j$ ve $r_j = b - A x_j$, Hestenes ve Stiefel yöntemi olan @alg:cgm-cg algoritmasındakilerdir ve $r_j = (-1)^j \lVert r_j \rVert v_{j + 1}$ olur.
2. $J_k$'nin elemanları $\delta_1 = 1/\alpha_0$ ile $1 \le j < k$ için $\delta_{j + 1} = 1/\alpha_j + \beta_{j - 1}/\alpha_{j - 1}$ ve $\eta_j = \sqrt{\beta_{j - 1}}/\alpha_{j - 1}$'dir.
:::

::: proof
Birinci maddeyi ispatlıyoruz; ikinci madde @exr:cgm-lanczos-cg alıştırmasındadır. $J_k$ pozitif tanımlı olduğundan $J_k = L_k D_k L_k^{\mathsf T}$ yazılır. Burada $L_k$ birim alt iki köşegenli, $D_k$ pozitif elemanlı köşegen matristir. $J_k$'nin baştaki $(k - 1) \times (k - 1)$ bloğu $J_{k - 1}$'dir, bu yüzden $L_{k - 1}$ ve $D_{k - 1}$, $L_k$ ve $D_k$'nin baştaki bloklarıdır.

$P_k = V_k L_k^{-\mathsf T}$ olsun ve sütunları $\tilde p_1, \dots, \tilde p_k$ olsun. O zaman $P_k^{\mathsf T} A P_k = L_k^{-1} J_k L_k^{-\mathsf T} = D_k$ olur, yani $\tilde p_j$'ler eşlenik doğrultulardır. $V_k = P_k L_k^{\mathsf T}$ eşitliğinin $k$. sütunu $\tilde p_k = v_k - l_{k - 1} \tilde p_{k - 1}$ verir. Burada $l_{k - 1}$, $L_k$'nin $k - 1$. sütunundaki köşegen altı elemandır. Böylece $P_{k - 1}$, $P_k$'nin ilk kısmıdır.

Sonra $x_k = V_k J_k^{-1} \lVert b \rVert e_1 = P_k z_k$ ve $z_k = D_k^{-1} L_k^{-1} \lVert b \rVert e_1$ olur. $L_k$ alt üçgen olduğundan $z_k$'nin ilk $k - 1$ elemanı $z_{k - 1}$'dir. Dolayısıyla $z_k$'nin son elemanı $\zeta_k$ için $x_k = x_{k - 1} + \zeta_k \tilde p_k$ olur.

@eq:cgm-galerkin gereğince $v_k$, $r_{k - 1}$'in bir katıdır ve $\tilde p_k = v_k - l_{k - 1} \tilde p_{k - 1}$'dir. $\tilde p_k$'yi, $r_{k - 1}$'in katsayısı 1 olacak biçimde $p_{k - 1}$'e ölçekleyin. O zaman bir $\beta_{k - 2}$ sayısı için $p_{k - 1} = r_{k - 1} + \beta_{k - 2} p_{k - 2}$, bir $\alpha_{k - 1}$ için $x_k = x_{k - 1} + \alpha_{k - 1} p_{k - 1}$ ve $r_k = r_{k - 1} - \alpha_{k - 1} A p_{k - 1}$ olur.

İki sayı ortogonallikten bulunur. $r_k^{\mathsf T} r_{k - 1} = 0$ eşitliğinden $\alpha_{k - 1} = \lVert r_{k - 1} \rVert^{2} / r_{k - 1}^{\mathsf T} A p_{k - 1}$ elde ederiz ve eşleniklik gereğince $r_{k - 1}^{\mathsf T} A p_{k - 1} = p_{k - 1}^{\mathsf T} A p_{k - 1}$ olur. $p_k^{\mathsf T} A p_{k - 1} = 0$ ve $A p_{k - 1} = (r_{k - 1} - r_k)/\alpha_{k - 1}$ eşitliklerinden $\beta_{k - 1} = \lVert r_k \rVert^{2} / \lVert r_{k - 1} \rVert^{2}$ bulunur. Bunlar @alg:cgm-cg algoritmasının formülleridir. Artıkların işaretleri @exr:cgm-lanczos-cg alıştırmasının bir parçasıdır.
:::

::: algorithm alg:cgm-cg (Eşlenik gradyan yöntemi)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $p_0 \leftarrow b$
2. $\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$ olana kadar $k = 0, 1, 2, \dots$ için:
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow \lVert r_k \rVert^{2} / p_k^{\mathsf T} q$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$
5. | $\beta_k \leftarrow \lVert r_{k + 1} \rVert^{2} / \lVert r_k \rVert^{2}$, $\ p_{k + 1} \leftarrow r_{k + 1} + \beta_k p_k$
:::

Bir adım, $A$ ile bir çarpım, iki iç çarpım ve üç güncelleme gerektirir; çarpım dışında yaklaşık $10 n$ flop eder. Dört vektör saklar. `CG` Go fonksiyonu, @sec:cgm-finite kısmının ihtiyaç duyduğu $\alpha_k$ ve $\lVert r_k \rVert^{2}$ değerlerini saklar.

```go file=examples/C3/cg/cg.go region=cg
for k := 0; k < maxIter && rr[k] > stop; k++ {
    if iterates != nil {
        iterates(k, x)
    }
    q := A(p)
    a := rr[k] / dot(p, q)
    axpy(a, p, x)
    axpy(-a, q, r)
    alpha = append(alpha, a)
    rr = append(rr, dot(r, r))
    beta := rr[k+1] / rr[k]
    for i := range p {
        p[i] = r[i] + beta*p[i]
    }
}
```

Hestenes ve Stiefel her eşlenik doğrultuyu yeni artıktan kurdu [@hestenes1952]. @fig:cgm-conjugate, eşlenikliğin düzlemde yarattığı farkı gösterir.

::: figure fig:cgm-conjugate {fig=c3-cgm-conjugate width=0.85}
$A = R \operatorname{diag}(1, 8) R^{\mathsf T}$ ile $f(x) = \tfrac12 x^{\mathsf T} A x$ fonksiyonunun seviye eğrileri; $R$, $30$ derecelik dönmedir, dolayısıyla $\kappa = 8$. En kötü başlangıçtan en dik iniş zikzak çizer ve enerji normunu adım başına $7/9$ katına indirir, bu yüzden $10^{-3}$ için 28 adım gerekir; bu, @fig:itm-zigzag içindeki zikzaktır. CG, iki eşlenik doğrultu boyunca iki adımda minimuma ulaşır.
:::

::: check chk:cgm-derivation
1. $J_k$ neden pozitif tanımlıdır ve bu Galerkin vektörü için neden önemlidir?
2. @alg:cgm-cg algoritmasında $p_k^{\mathsf T} r_k = \lVert r_k \rVert^{2}$ olduğunu gösterin.
3. Düzlemde CG, her başlangıç için neden iki adımda biter?
:::
