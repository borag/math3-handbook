---
title: Krylov yöntemleri
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/04-nla-krylov.md
source_hash: "48023cb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilim ve mühendislikteki matrisler çoğu zaman büyük ve seyrektir: $n$ değeri $10^6$ olur ve her satırda yalnızca birkaç sıfırdan farklı eleman bulunur. O zaman $Av$ çarpımı $n$'nin birkaç katı kadar işleme mal olur, yoğun bir ayrışım ise $n^3$ işleme mal olur ve matrisi doldurur. Krylov yöntemleri $A$'yı yalnızca $Av$ çarpımları aracılığıyla kullanır ve cevabı bu çarpımların ürettiği vektörlerin germesinde arar.

::: definition def:nla-krylov-subspace (Krylov alt uzayı)
$A$, $n \times n$ boyutlu bir matris ve $b \neq 0$ olsun. $k$. mertebeden **Krylov alt uzayı** (Krylov subspace) şudur:
$$ \mathcal{K}_k(A, b) = \operatorname{span} \{ b, Ab, A^2 b, \dots, A^{k - 1} b \} . $$
:::

::: lean def:nla-krylov-subspace
:::

$A^j b$ vektörleri, kuvvet yönteminde olduğu gibi baskın özvektöre doğru döner, bu yüzden kötü bir taban oluştururlar. Arnoldi yöntemi [@arnoldi1951] bunun yerine Gram-Schmidt ile ortonormal bir taban kurar: $q_1 = b / \lVert b \rVert_2$ alır ve $j = 1, 2, \dots$ için $w = A q_j$, $i \le j$ olmak üzere $h_{ij} = q_i^{\mathsf T} w$, $w \leftarrow w - \sum_{i \le j} h_{ij} q_i$, $h_{j + 1, j} = \lVert w \rVert_2$ ve $q_{j + 1} = w / h_{j + 1, j}$ olarak belirler.

::: proposition prop:nla-arnoldi (Arnoldi bağıntısı) {lean="none: this library has only the last claim on the eigenvalues, not the Arnoldi relation itself"}
Arnoldi yöntemi $j < k$ için $h_{j + 1, j} \neq 0$ olmak üzere $k$ adım çalışırsa $q_1, \dots, q_k$ vektörleri $\mathcal{K}_k(A, b)$ için ortonormal bir tabandır. $Q_k = [q_1 \cdots q_k]$ ve $k \times k$ boyutlu üst Hessenberg $H_k = (h_{ij})$ matrisi için şu geçerlidir:
$$ A Q_k = Q_k H_k + h_{k + 1, k} \, q_{k + 1} e_k^{\mathsf T} , \qquad H_k = Q_k^{\mathsf T} A Q_k . $$ {#eq:nla-arnoldi}
$h_{k + 1, k} = 0$ ise $\mathcal{K}_k(A, b)$ alt uzayı $A$ altında değişmezdir ve $H_k$'nin her özdeğeri $A$'nın da bir özdeğeridir.
:::

::: proof
Vektörler, Gram-Schmidt kurulumu gereğince ortonormaldir. $q_j \in \mathcal{K}_j$ ise $A q_j \in \mathcal{K}_{j + 1}$ olur, bu yüzden tümevarımla $q_{j + 1} \in \mathcal{K}_{j + 1}$ bulunur ve $\mathcal{K}_k$ içindeki $k$ ortonormal vektör onu gerer. @eq:nla-arnoldi bağıntısının $j$. sütunu, yöntemdeki $h_{j + 1, j} q_{j + 1} = A q_j - \sum_{i \le j} h_{ij} q_i$ adımıdır. @eq:nla-arnoldi bağıntısını soldan $Q_k^{\mathsf T}$ ile çarpın ve $Q_k^{\mathsf T} q_{k + 1} = 0$ eşitliğini kullanın: $H_k = Q_k^{\mathsf T} A Q_k$ elde edilir. $h_{k + 1, k} = 0$ ise $A Q_k = Q_k H_k$ olur, yani $\mathcal{K}_k$ değişmezdir. Ayrıca $H_k y = \theta y$ eşitliği $A (Q_k y) = \theta Q_k y$ sonucunu verir.
:::

$H_k$'nin özdeğerleri Ritz değerleridir. $A$'nın özdeğerlerine, önce de spektrumun uçlarındakilere yaklaşırlar.

## Lanczos yöntemi

$A$ simetrik ise $H_k = Q_k^{\mathsf T} A Q_k$ hem simetrik hem Hessenberg'dir, dolayısıyla üç köşegenlidir. $\alpha_j = h_{jj}$ ve $\beta_j = h_{j + 1, j}$ yazın. O zaman Arnoldi yöntemindeki toplamın yalnızca iki terimi kalır ve şu bağıntı elde edilir:
$$ \beta_j q_{j + 1} = A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} . $$ {#eq:nla-lanczos}
Bu üç terimli indirgeme bağıntısı C. Lanczos'un [@lanczos1950] yöntemidir (@exr:nla-lanczos-from-arnoldi). Her adım bir $Aq_j$ çarpımına ve önceki iki vektöre ihtiyaç duyar. Kayan noktalı aritmetikte, Ritz değerleri yakınsadıkça $q_j$ vektörleri ortogonalliğini yitirir ve yakınsamış değerlerin kopyaları ortaya çıkar. Aşağıdaki kod, `reorth` açıksa her yeni vektörü önceki bütün vektörlere karşı yeniden ortogonalleştirir; bu daha pahalıdır ama tabanı ortonormal tutar.

```go file=examples/A2/lanczos/lanczos.go region=lanczos
for j := 0; j < k; j++ {
    w := make([]float64, n)
    for i := range a {
        w[i] = dot(a[i], q)
    }
    size := math.Sqrt(dot(w, w))
    al := dot(w, q)
    for i := range w {
        w[i] -= al*q[i] + b*prev[i]
    }
    if reorth {
        for _, u := range basis {
            d := dot(w, u)
            for i := range w {
                w[i] -= d * u[i]
            }
        }
    }
    alpha = append(alpha, al)
    b = math.Sqrt(dot(w, w))
    if j == k-1 || b <= 1e-12*size { // beta is 0 up to rounding
        break
    }
    beta = append(beta, b)
    prev = q
    q = make([]float64, n)
    for i := range q {
        q[i] = w[i] / b
    }
    basis = append(basis, q)
}
```

Üç köşegenli $T_k$ matrisi, $T_{k + 1}$'in sol üst köşesindeki bir bloktur, bu yüzden @cor:man-interlacing gereğince özdeğerleri iç içe geçer. En büyük Ritz değeri $k$ ile birlikte $\lambda_{\max}$'a doğru artar, en küçüğü ise $\lambda_{\min}$'e doğru azalır (@exr:nla-ritz-bounds). @fig:nla-ritz-values içindeki resim uçlardaki değerlerin önce yerine oturduğunu gösteriyor.

::: figure fig:nla-ritz-values {fig=a2-nla-ritz-values width=0.95}
100 özdeğeri $[0, 2]$ üzerine eşit aralıklarla dağılmış ve iki özdeğeri daha $2.5$ ile $3$ olan (sağdaki çentikler) 102. mertebeden bir köşegen matris için, $k = 1, \dots, 20$ olmak üzere $k$ Lanczos adımının Ritz değerleri. $k = 20$ olduğunda $3$ ve $2.5$'teki değerler özdeğerlerle on basamak uyuşur, $[0, 2]$ içindeki değerler ise hâlâ hareket eder.
:::

## Eşlenik gradyanlar

$A$ simetrik ve pozitif tanımlı, $x = A^{-1} b$ olsun. $\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$ olarak tanımlanan A-normu, $A$ pozitif tanımlı olduğu için bir normdur. M. Hestenes ile E. Stiefel'in [@hestenes1952] **eşlenik gradyan yöntemi** (conjugate gradient method) $x_0 = 0$, $r_0 = p_0 = b$ ile başlar ve $r_k \neq 0$ olduğu sürece $k = 0, 1, \dots$ için şunları hesaplar:
$$ \alpha_k = \frac{r_k^{\mathsf T} r_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} r_{k + 1}}{r_k^{\mathsf T} r_k} , \quad p_{k + 1} = r_{k + 1} + \beta_k p_k . $$ {#eq:nla-cg}
Go'da döngü her adımda $A$ ile bir çarpıma ve iki iç çarpıma ihtiyaç duyar:

```go file=examples/A2/cg/cg.go region=cg
for k := 1; k <= maxSteps && math.Sqrt(rr) > stop; k++ {
    for i := range a {
        ap[i] = dot(a[i], p)
    }
    alpha := rr / dot(p, ap) // the step that minimizes the A-norm of the error along p
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr // makes the next direction A-orthogonal to p
    for i := range p {
        p[i] = r[i] + beta*p[i]
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr))
    if visit != nil {
        visit(k, x)
    }
}
```

::: theorem thm:nla-cg-optimal (Eşlenik gradyanlar hatayı en küçük yapar) {lean="none: the proof needs the orthogonality of the residuals of conjugate gradients by an induction on the steps, and it is long"}
$r_0, \dots, r_{k - 1} \neq 0$ ise $x_k$, $\lVert x - y \rVert_A$ değerini $y \in \mathcal{K}_k(A, b)$ üzerinden en küçük yapan, $\mathcal{K}_k(A, b)$ içindeki tek vektördür. $r_0, \dots, r_k$ artıkları birbirine ortogonaldir, bu yüzden bir $k \le n$ için $r_k = 0$ olur ve o zaman $x_k = x$ olur.
:::

::: proof
$k$ üzerinden tümevarımla şunları gösteririz: (a) $\mathcal{K}_k = \operatorname{span}\{p_0, \dots, p_{k - 1}\} = \operatorname{span}\{r_0, \dots, r_{k - 1}\}$ ve $x_k \in \mathcal{K}_k$; (b) $j < k$ için $r_k^{\mathsf T} r_j = 0$; (c) $j < k$ için $p_k^{\mathsf T} A p_j = 0$. Madde (a), @eq:nla-cg eşitliklerinden çıkar, çünkü $r_k = r_{k - 1} - \alpha_{k - 1} A p_{k - 1}$ ve $p_k = r_k + \beta_{k - 1} p_{k - 1}$ olur. Ayrıca (b) gereğince $p_k^{\mathsf T} r_k = r_k^{\mathsf T} r_k > 0$ olur, dolayısıyla $p_k \neq 0$ ve $\alpha_k$ vardır.

Madde (b) için $r_k^{\mathsf T} r_j = r_{k - 1}^{\mathsf T} r_j - \alpha_{k - 1} p_{k - 1}^{\mathsf T} A r_j$ yazılır. $j < k - 1$ ise iki terim de 0'dır: birincisi tümevarımdan, ikincisi (c)'den gelir, çünkü $r_j$, $p_j$ ile $p_{j - 1}$ vektörlerinin germesindedir. $j = k - 1$ ise (c) gereğince $p_{k - 1}^{\mathsf T} A r_{k - 1} = p_{k - 1}^{\mathsf T} A p_{k - 1}$ olur ve $\alpha_{k - 1}$ seçimi farkı 0 yapar. Madde (c) için $p_k^{\mathsf T} A p_j = r_k^{\mathsf T} A p_j + \beta_{k - 1} p_{k - 1}^{\mathsf T} A p_j$ yazılır. $j < k - 1$ ise $A p_j = (r_j - r_{j + 1}) / \alpha_j$ vektörü (b) gereğince $r_k$'ye ortogonaldir ve ikinci terim tümevarımdan 0'dır. $j = k - 1$ ise birinci terim $-r_k^{\mathsf T} r_k / \alpha_{k - 1}$, ikinci terim $+r_k^{\mathsf T} r_k / \alpha_{k - 1}$ olur.

Şimdi $e_k = x - x_k$ olsun. O zaman $A e_k = b - A x_k = r_k$ olur ve bu vektör (a) ile (b) gereğince $\mathcal{K}_k$'ya ortogonaldir. $y \in \mathcal{K}_k$ için $\lVert x - y \rVert_A^2 = \lVert e_k + (x_k - y) \rVert_A^2$ ifadesindeki çapraz terim $2 (x_k - y)^{\mathsf T} r_k = 0$ olur. Böylece $\lVert x - y \rVert_A^2 = \lVert e_k \rVert_A^2 + \lVert x_k - y \rVert_A^2$ bulunur ve bu değer ancak ve ancak $y = x_k$ ise en küçüktür. $\mathbb{R}^n$ içinde birbirine ortogonal, sıfırdan farklı en çok $n$ vektör bulunabilir, bu yüzden $k \le n$ olan bir $r_k$ sıfırdır.
:::

Teorem, yöntemin hızını polinomlar hakkında bir soruya çevirir. Bir $y \in \mathcal{K}_k$ vektörü, derecesi $k$'den küçük bir $q$ polinomu için $q(A) b$ biçimindedir ve o zaman $p(t) = 1 - t q(t)$ ile $x - y = p(A) x$ olur. $x$'i $A$'nın ortonormal özvektörleri cinsinden yazarak $\lVert p(A) x \rVert_A \le \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A$ elde edin. Chebyshev polinomları maksimumu $[\lambda_{\min}, \lambda_{\max}]$ üzerinde küçük yapar (@exr:nla-cg-chebyshev) ve $\kappa = \lambda_{\max} / \lambda_{\min}$ ile bu şunu verir:
$$ \lVert x - x_k \rVert_A \le \min_{p(0) = 1, \ \deg p \le k} \ \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert x \rVert_A . $$ {#eq:nla-cg-bound}

Yani her basamak yaklaşık $\sqrt{\kappa}$ adımda kazanılır; en dik iniş yönteminde ise yaklaşık $\kappa$ adım gerekir. Yalnızca $m$ farklı özdeğeri olan bir matris en çok $m$ adım gerektirir, çünkü hepsinde sıfır olan $m$ dereceli bir $p$ polinomu vardır. @fig:nla-cg-convergence içindeki resim sınırı gerçek hatayla karşılaştırıyor. Uygulamada $M^{-1} A x = M^{-1} b$ sistemi, $\kappa$'yı küçük yapan bir $M$ ön koşullandırıcısıyla çözülür; bu, C3'ün bir konusudur.

::: figure fig:nla-cg-convergence {fig=a2-nla-cg-convergence width=0.95}
Özdeğerleri $[1, \kappa]$ üzerine eşit aralıklarla dağılmış 300. mertebeden köşegen matrisler için, $\kappa = 10$ ve $\kappa = 1000$ iken, eşlenik gradyan yönteminin bağıl A-normu hatasının $k$ adımına göre grafiği. Kesikli çizgiler @eq:nla-cg-bound sınırıdır. $\kappa = 1000$ için hata, sonraki adımlarda sınırdan daha hızlı düşer, çünkü sınır spektrumun yalnızca uçlarını kullanır.
:::

::: check chk:nla-krylov
1. $A e_j = e_{j + 1}$ ve $A e_4 = 0$ olan $4 \times 4$ kaydırma matrisi $A$ için $\mathcal{K}_3(A, e_1)$ alt uzayını bulun.
2. $A$ simetrik olduğunda Arnoldi yönteminin Hessenberg matrisi neden üç köşegenlidir?
3. @eq:nla-cg-bound eşitsizliğine göre, $\kappa = 10^4$ iken 10 basamak kazanmak için yaklaşık kaç eşlenik gradyan adımı gerekir?
:::
