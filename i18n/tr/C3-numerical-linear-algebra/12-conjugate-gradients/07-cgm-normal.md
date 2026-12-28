---
title: En küçük kareler için CG
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/07-cgm-normal.md
source_hash: "54590e8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, tam sütun rankına sahip gerçek bir $m \times n$ matris olsun ve $x_{\mathrm{LS}}$, $\min_x \lVert b - A x \rVert$ probleminin çözümü olsun. $A^{\mathsf T} A x = A^{\mathsf T} b$ normal denklemlerinin matrisi simetrik pozitif tanımlıdır, bu yüzden CG bunlara uygulanabilir. Büyük ve seyrek bir $A$ için $A^{\mathsf T} A$ matrisini hiç oluşturmayız; $A$ ile ve $A^{\mathsf T}$ ile çarparız.

## CGNR ve CGNE

::: definition def:cgm-cgnr (CGNR) {lean="none: a definition of an algorithm by a change of the pseudocode of alg:cgm-cg"}
@alg:cgm-cg algoritmasının $x_0 = 0$ noktasından $A^{\mathsf T} A x = A^{\mathsf T} b$ denklemine uygulanmasına **CGNR** ya da **CGLS** denir. Her $A^{\mathsf T} A p$ çarpımı $A^{\mathsf T} (A p)$ olarak hesaplanır ve $A^{\mathsf T} r_k$ yerine $r_k = b - A x_k$ artığı güncellenir.
:::

@eq:cgm-pythagoras gereğince $x_k$, $\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$ üzerinde $\lVert x - x_{\mathrm{LS}} \rVert_{A^{\mathsf T} A} = \lVert A (x - x_{\mathrm{LS}}) \rVert$ değerini en küçük yapar. $b - A x_{\mathrm{LS}}$ vektörü $A$'nın görüntü kümesine ortogonal olduğundan şu eşitlik geçerlidir:
$$ \lVert b - A x \rVert^{2} = \lVert b - A x_{\mathrm{LS}} \rVert^{2} + \lVert A (x - x_{\mathrm{LS}}) \rVert^{2} , $$ {#eq:cgm-ls-pythagoras}
dolayısıyla CGNR, artık normunu bu uzay üzerinde en küçük yapar. CGNE, $x = A^{\mathsf T} y$ alarak CG'yi $A A^{\mathsf T} y = b$ denklemine uygular. Bu, tam satır rankına sahip bir $A$ ile tutarlı bir sistem içindir. CGNE bunun yerine $\lVert x - x^{*} \rVert$ hatasını en küçük yapar.

::: algorithm alg:cgm-cgls (CGLS)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $s_0 \leftarrow A^{\mathsf T} b$, $p_0 \leftarrow s_0$
2. $k = 0, 1, 2, \dots$ için:
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow \lVert s_k \rVert^{2} / \lVert q \rVert^{2}$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$, $\ s_{k + 1} \leftarrow A^{\mathsf T} r_{k + 1}$
5. | $\beta_k \leftarrow \lVert s_{k + 1} \rVert^{2} / \lVert s_k \rVert^{2}$, $\ p_{k + 1} \leftarrow s_{k + 1} + \beta_k p_k$
:::

Bunun bedeli koşul sayısıdır.

::: proposition prop:cgm-cgnr-rate (CGNR'nin hızı) {lean="none: it follows from the Chebyshev bound for CG, cor:cgm-kappa-bound, applied to A^T A, which is also not stated"}
$\kappa = \kappa(A) = \sigma_{\max}(A)/\sigma_{\min}(A)$ olsun. O zaman CGNR şu eşitsizliği sağlar:
$$ \lVert A (x_k - x_{\mathrm{LS}}) \rVert \le 2 \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{k} \lVert A x_{\mathrm{LS}} \rVert . $$
:::

::: proof
$A^{\mathsf T} A$ matrisinin özdeğerleri $A$'nın tekil değerlerinin karesidir, bu yüzden $\kappa(A^{\mathsf T} A) = \kappa^{2}$ ve $\sqrt{\kappa(A^{\mathsf T} A)} = \kappa$ olur. @cor:cgm-kappa-bound sonucunu $e_0 = x_{\mathrm{LS}}$ ile uygulayın.
:::

Yani CGNR, $\kappa(A)^{2}$ için CG hızına sahiptir. Aynı $\kappa$ değerine sahip simetrik pozitif tanımlı bir matris üzerinde CG $\sqrt{\kappa}$ adım isterken, CGNR yaklaşık $\kappa(A)$ adım ister.

## LSQR

C. C. Paige ve M. A. Saunders, aynı yaklaşık çözümleri üreten bir yöntemi Golub ve Kahan'ın iki köşegenleştirmesinden, onun Lanczos biçiminden çıkardılar [@paige1982]. Bölüm 5, $A$'yı yansımalarla iki köşegenli biçime indirgemişti (@thm:svdc-golub-kahan). Burada iki köşegenli matris, $A$ ve $A^{\mathsf T}$ ile yapılan çarpımlardan sütun sütun oluşturulur. Paige ve Saunders onun elemanları için $\alpha_j$ ve $\beta_j$ yazar. Bu bölümde bu harfler CG'ye ait olduğundan biz $\mu_j$ ve $\nu_j$ yazarız.

$\nu_1 u_1 = b$ ve $\mu_1 v_1 = A^{\mathsf T} u_1$ olsun ve $j \ge 1$ için şunlar tanımlansın:
$$ \nu_{j + 1} u_{j + 1} = A v_j - \mu_j u_j , \qquad \mu_{j + 1} v_{j + 1} = A^{\mathsf T} u_{j + 1} - \nu_{j + 1} v_j , $$ {#eq:cgm-gkl}
burada her $\mu_j, \nu_j > 0$, vektörü birim vektör yapacak biçimde seçilir. Kesin aritmetikte $u_j$ vektörleri ortonormaldir, $v_j$ vektörleri ortonormaldir ve şu eşitlik geçerlidir:
$$ A V_k = U_{k + 1} B_k , $$ {#eq:cgm-gkl-relation}
burada $B_k$, köşegeni $\mu_1, \dots, \mu_k$ olan ve onun altında $\nu_2, \dots, \nu_{k + 1}$ elemanlarını taşıyan $(k + 1) \times k$ boyutlu alt iki köşegenli matristir (@exr:cgm-lsqr-cgls).

::: definition def:cgm-lsqr (LSQR) {lean="none: a definition of an algorithm by the Golub-Kahan bidiagonalization and Givens rotations, and Mathlib has neither"}
$x_k = V_k y_k$ alan ve $y_k$'yi $\lVert \nu_1 e_1 - B_k y \rVert$ değerini en küçük yapacak biçimde seçen yönteme **LSQR** denir. LSQR bu küçük problemi, GMRES'in Bölüm 11'de yaptığı gibi, her adımda güncellenen Givens dönmeleriyle çözer.
:::

@eq:cgm-gkl-relation eşitliğinden ve $b = \nu_1 U_{k + 1} e_1$ ifadesinden $\lVert b - A V_k y \rVert = \lVert \nu_1 e_1 - B_k y \rVert$ bulunur. Yani LSQR, artık normunu $V_k$'nin gerdiği uzay üzerinde en küçük yapar.

::: theorem thm:cgm-lsqr-cgls (LSQR ile CGLS aynıdır) {lean="none: the statement compares LSQR and CGLS, def:cgm-lsqr and def:cgm-cgnr, which are algorithms in pseudocode and are not modelled in Lean"}
$A$ tam sütun rankına sahip olsun ve iki süreç de $k$. adımdan önce durmasın. Kesin aritmetikte LSQR'nin ve CGLS'nin $k$. yaklaşık çözümleri eşittir: ikisi de $\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$ üzerinde $\lVert b - A x \rVert$ değerini en küçük yapan tek vektördür.
:::

::: proof
CGLS için bu, @eq:cgm-ls-pythagoras eşitliğidir. LSQR için $v_1$, $A^{\mathsf T} b$'nin bir katıdır ve @eq:cgm-gkl eşitliği $A^{\mathsf T} A v_j = \mu_{j + 1} \nu_{j + 1} v_{j + 1} + (\mu_j^{2} + \nu_{j + 1}^{2}) v_j + \mu_j \nu_j v_{j - 1}$ verir. Bu, üç terimli bir indirgeme bağıntısıdır. Dolayısıyla $v_j$ vektörleri, $A^{\mathsf T} A$ matrisinin $A^{\mathsf T} b$'den başlayan Lanczos vektörleridir ve $V_k$, $\mathcal{K}_k(A^{\mathsf T} A, A^{\mathsf T} b)$ uzayını gerer. LSQR, $\lVert b - A x \rVert$ değerini aynı uzay üzerinde en küçük yapar. Bu değeri en küçük yapan vektör tektir, çünkü $x \mapsto A x$ birebirdir ve artık normunun karesi $A x$'in kesin dışbükey bir fonksiyonudur.
:::

Dönmeler her adımda yalnızca birkaç sayı ister.

::: algorithm alg:cgm-lsqr (LSQR)
1. $\nu_1 u_1 \leftarrow b$, $\ \mu_1 v_1 \leftarrow A^{\mathsf T} u_1$, $\ x \leftarrow 0$, $\ w \leftarrow v_1$, $\ \bar\rho \leftarrow \mu_1$, $\ \bar\varphi \leftarrow \nu_1$
2. $k = 1, 2, \dots$ için:
3. | $u_{k + 1}, \nu_{k + 1}, v_{k + 1}, \mu_{k + 1}$ değerlerini @eq:cgm-gkl ile bulun
4. | $\rho \leftarrow (\bar\rho^{2} + \nu_{k + 1}^{2})^{1/2}$, $\ c \leftarrow \bar\rho/\rho$, $\ s \leftarrow \nu_{k + 1}/\rho$
5. | $\varphi \leftarrow c \bar\varphi$, $\ \bar\varphi \leftarrow s \bar\varphi$, $\ \bar\rho \leftarrow -c \mu_{k + 1}$
6. | $x \leftarrow x + (\varphi/\rho) w$, $\ w \leftarrow v_{k + 1} - (s \mu_{k + 1}/\rho) w$
:::

```go file=examples/C3/cg/cg.go region=lsqr
for k := 0; k < maxIter; k++ {
    Av := A(v) // the next pair of Golub-Kahan vectors
    for i := range u {
        u[i] = Av[i] - alpha*u[i]
    }
    beta = norm(u)
    if beta > 0 {
        for i := range u {
            u[i] /= beta
        }
    }
    Atu := At(u)
    for i := range v {
        v[i] = Atu[i] - beta*v[i]
    }
    alpha = norm(v)
    if alpha > 0 {
        for i := range v {
            v[i] /= alpha
        }
    }
    rho := math.Hypot(rhoBar, beta) // the rotation that removes beta
    c, s := rhoBar/rho, beta/rho
    theta := s * alpha
    rhoBar = -c * alpha
    phi := c * phiBar
    phiBar = s * phiBar
    axpy(phi/rho, w, x)
    for i := range w {
        w[i] = v[i] - theta/rho*w[i]
    }
    xs = append(xs, append([]float64(nil), x...))
    if alpha == 0 || beta == 0 {
        break
    }
}
```

Kayan noktalı aritmetikte yöntemler birbirinden ayrılır. @fig:cgm-lsqr, $\kappa(A) = 1000$ olan $100 \times 50$ boyutlu bir problemi LSQR ile, CGLS ile ve oluşturulmuş $A^{\mathsf T} A$ matrisi üzerinde CG ile çözer. Üçü, 60. adıma kadar $\%10$ içinde uyuşur. Hata $10^{-6}$'nın altına LSQR için 260. adım, CGLS için 300. adım, $A^{\mathsf T} A$ oluşturulduğunda ise 310. adım civarında iner. 400. adımda hata LSQR için yaklaşık $10^{-13}$'tür, öteki ikisi için $10^{-12}$ ile $10^{-10}$ arasındadır. $A^{\mathsf T} A$ matrisini oluşturmak, $A$ cinsinden problemde bulunmayan yuvarlama hataları getirir. Ortogonal adımlara sahip LSQR ise en az kaybeder.

::: figure fig:cgm-lsqr {fig=c3-cgm-lsqr width=0.85}
Tekil değerleri $10^{-3j/49}$ olan $100 \times 50$ boyutlu bir matris için LSQR'nin, CGLS'nin (kesikli çizgi) ve oluşturulmuş $A^{\mathsf T} A$ üzerinde CG'nin bağıl hatası $\lVert x_k - x_{\mathrm{LS}} \rVert / \lVert x_{\mathrm{LS}} \rVert$. Eğriler 60. adıma kadar uyuşur, sonra ayrılır.
:::

::: check chk:cgm-normal
1. CGNR neden yalnızca $\lVert A (x - x_{\mathrm{LS}}) \rVert$ değerini değil, artık normunu da en küçük yapar?
2. $\kappa(A) = 10$ ve $\varepsilon = 10^{-6}$ için @prop:cgm-steps, CGNR için kaç adım verir?
3. $B_k^{\mathsf T} B_k$ neden üç köşegenlidir?
:::
