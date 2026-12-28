---
title: Ön koşullandırmanın üç yolu
source: content/C3-numerical-linear-algebra/13-preconditioning/02-pcd-forms.md
source_hash: "4501093e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, simetrik pozitif tanımlı bir $A$ için bir ön koşullandırıcı tanımladı ve $M = C C^{\mathsf T}$ biçimindeki her ayrışım için PCG'nin $\hat{A} = C^{-1} A C^{-\mathsf T}$ üzerinde CG olduğunu ispatladı (@prop:itm-pcg, hatırlatma). Bunu yeniden ispatlamıyoruz. Bölüm 12'nin görünür kıldığı şeyleri ekliyoruz: PCG'nin taradığı uzay, artıklarının ortogonal olduğu iç çarpım ve katsayılarında gizli duran Lanczos matrisi. Sonra simetriyi bırakıp, $M$ solda, sağda ya da iki yanda durduğunda GMRES'in neyi en küçük yaptığını soruyoruz.

## Başka bir iç çarpımda CG olarak PCG

::: proposition prop:pcd-pcg (PCG neyi en küçük yapar) {lean="none: the statement is about the iterates of the PCG recurrence, and the CG iteration is not modelled in Lean"}
$A$ ve $M$ simetrik pozitif tanımlı olsun. $x_k$, $r_k$, $\alpha_k$ ve $\beta_k$, $x_0 = 0$ ile @eq:itm-pcg PCG indirgeme bağıntısından gelsin.

1. $x_k$, $x \in \mathcal{K}_k(M^{-1} A, M^{-1} b)$ üzerinde $\lVert x^{*} - x \rVert_A$ değerini en küçük yapar.
2. $i \ne j$ için $r_i^{\mathsf T} M^{-1} r_j = 0$ olur.
3. $\alpha_0, \dots, \alpha_{k - 1}$ ve $\beta_0, \dots, \beta_{k - 2}$ sayıları, @thm:cgm-lanczos-cg formülleriyle $\hat{A}$ matrisinin $J_k$ Lanczos matrisini verir ve $J_k$'nin özdeğerleri $[\lambda_{\min}(M^{-1} A), \lambda_{\max}(M^{-1} A)]$ aralığında yer alır.
:::

::: proof
$M = C C^{\mathsf T}$, $\hat{x}_k = C^{\mathsf T} x_k$ ve $\hat{r}_k = C^{-1} r_k$ yazın. @prop:itm-pcg gereğince $\hat{x}_k$, $\hat{b} = C^{-1} b$ olmak üzere $\hat{A} y = \hat{b}$ için CG yaklaşık çözümleridir ve $\alpha_k$, $\beta_k$ bunların katsayılarıdır.

Birinci iddia için @thm:cgm-lanczos-cg ve @prop:cgm-conjugate-directions, $\hat{x}_k$'nin $y \in \mathcal{K}_k(\hat{A}, \hat{b})$ üzerinde $\lVert y^{*} - y \rVert_{\hat{A}}$ değerini en küçük yaptığını söyler. $y = C^{\mathsf T} x$ koyun. O zaman C1'deki ispatta olduğu gibi $\lVert y^{*} - y \rVert_{\hat{A}} = \lVert x^{*} - x \rVert_A$ olur. Ayrıca şu eşitlik geçerlidir:
$$ C^{-\mathsf T} \hat{A}^{j} \hat{b} = C^{-\mathsf T} ( C^{-1} A C^{-\mathsf T} )^{j} C^{-1} b = ( M^{-1} A )^{j} M^{-1} b , $$ {#eq:pcd-krylov-map}
bu yüzden $C^{-\mathsf T}$, $\mathcal{K}_k(\hat{A}, \hat{b})$ uzayını $\mathcal{K}_k(M^{-1} A, M^{-1} b)$ üzerine taşır.

İkincisi için CG'nin artıkları ortogonaldir (@thm:cgm-lanczos-cg, 1. madde, bunların Lanczos vektörlerinin katları olduğunu söyler). Böylece $0 = \hat{r}_i^{\mathsf T} \hat{r}_j = r_i^{\mathsf T} C^{-\mathsf T} C^{-1} r_j = r_i^{\mathsf T} M^{-1} r_j$ olur.

Üçüncüsü için katsayılar $\hat{A}$ üzerindeki CG'nin katsayılarıdır, bu yüzden @thm:cgm-lanczos-cg, $\hat{A}$ için kelimesi kelimesine geçerlidir. Ortonormal $V_k$ için $J_k = V_k^{\mathsf T} \hat{A} V_k$ olduğundan özdeğerleri $\hat{A}$'nın uç özdeğerleri arasında kalır. Bunlar $M^{-1} A = C^{-\mathsf T} \hat{A} C^{\mathsf T}$ matrisinin özdeğerleridir.
:::

Üçüncü madde uygulamada işe yarar. PCG hiçbir zaman $\hat{A}$'yı oluşturmaz, ama bir çalıştırmadan sonra üç köşegenli $J_k$ hiçbir maliyet getirmez ve uç özdeğerleri $\kappa(M^{-1} A)$ değerini içeriden kestirir. Go paketi bunu Sturm sayımıyla yapar ve @fig:pcd-kappa-h değerlerini $2 \times 10^{-3}$'ten küçük bir bağıl hatayla verir.

::: algorithm alg:pcd-pcg (Ön koşullandırılmış eşlenik gradyan yöntemi)
1. $x_0 \leftarrow 0$, $r_0 \leftarrow b$, $z_0 \leftarrow M^{-1} r_0$, $p_0 \leftarrow z_0$
2. $\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$ olana kadar, $k = 0, 1, 2, \dots$ için:
3. | $q \leftarrow A p_k$, $\ \alpha_k \leftarrow r_k^{\mathsf T} z_k / p_k^{\mathsf T} q$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k q$
5. | $z_{k + 1} \leftarrow M^{-1} r_{k + 1}$, $\ \beta_k \leftarrow r_{k + 1}^{\mathsf T} z_{k + 1} / r_k^{\mathsf T} z_k$
6. | $p_{k + 1} \leftarrow z_{k + 1} + \beta_k p_k$ olsun ve $J_k$ için $\alpha_k$ ile $\beta_k$'yi saklayın
:::

```go file=examples/C3/precond/precond.go region=pcg
n := len(b)
x = make([]float64, n)
r := append([]float64(nil), b...)
z := Minv(r)
p := append([]float64(nil), z...)
rz, nb := dot(r, z), norm(b)
res = []float64{1}
for k := 0; k < maxIter && res[k] > tol; k++ {
    q := A(p)
    a := rz / dot(p, q)
    for i := range x {
        x[i] += a * p[i]
        r[i] -= a * q[i]
    }
    res = append(res, norm(r)/nb)
    z = Minv(r) // the preconditioned residual
    rzNew := dot(r, z)
    bk := rzNew / rz
    for i := range p {
        p[i] = z[i] + bk*p[i]
    }
    rz = rzNew
    alpha, beta = append(alpha, a), append(beta, bk)
}
```

## Soldan, sağdan ve parçalanmış

Simetrik olmayan bir $A$ için simetrik tutulacak bir $\hat{A}$ yoktur ve $M$ üç biçimde yerleştirilebilir.

::: definition def:pcd-split (Soldan, sağdan ve parçalanmış ön koşullandırma)
$A$ ve $M = M_1 M_2$ tersinir olsun. Bir Krylov yöntemini $M^{-1} A x = M^{-1} b$ denklemine uygulamaya **soldan ön koşullandırma** (left preconditioning) denir. Yöntemi $A M^{-1} u = b$ denklemine uygulayıp $x = M^{-1} u$ döndürmeye **sağdan ön koşullandırma** (right preconditioning) denir. Yöntemi $M_1^{-1} A M_2^{-1} u = M_1^{-1} b$ denklemine uygulayıp $x = M_2^{-1} u$ döndürmeye **parçalanmış ön koşullandırma** (split preconditioning) denir.
:::

::: lean def:pcd-split
:::

Soldan ve sağdan, parçalanmış biçimin sırasıyla $M_2 = I$ ve $M_1 = I$ durumlarıdır. PCG, $M_1 = C$ ve $M_2 = C^{\mathsf T}$ olan parçalanmış biçimdir. Simetrik bir $A$'yı simetrik tutan biçim budur (@exr:pcd-split-symmetric). $M^{-1} A$, $A M^{-1}$ ve $M_1^{-1} A M_2^{-1}$ matrislerinin üçü de benzerdir, bu yüzden özdeğerleri ortaktır. Bunlar üzerinde GMRES yine de aynı yöntem değildir.

::: proposition prop:pcd-left-right-norms (GMRES neyi en küçük yapar) {lean="none: the statement compares the iterates of GMRES on the three systems mapped back to x, a change of variables in the Krylov spaces that is not done here"}
@def:pcd-split içindeki her biçimde GMRES'i $u_0 = 0$ ile çalıştırın ve $x_k$, $x$'e geri taşınmış $k$. yaklaşık çözüm olsun. Üç biçimde de $x_k$, $\mathcal{K}_k(M^{-1} A, M^{-1} b)$ içindedir. Soldan ön koşullandırma bu uzayda $\lVert M^{-1} (b - A x) \rVert_2$ değerini en küçük yapar. Sağdan ön koşullandırma $\lVert b - A x \rVert_2$ değerini en küçük yapar. Parçalanmış ön koşullandırma $\lVert M_1^{-1} (b - A x) \rVert_2$ değerini en küçük yapar.
:::

::: proof
$G u = c$ üzerinde GMRES, $u \in \mathcal{K}_k(G, c)$ üzerinde $\lVert c - G u \rVert_2$ değerini en küçük yapar (@def:itm-gmres). Parçalanmış biçimi alın: $G = M_1^{-1} A M_2^{-1}$, $c = M_1^{-1} b$ ve $x = M_2^{-1} u$. O zaman şu eşitlikler geçerlidir:
$$ c - G u = M_1^{-1} (b - A x) , \qquad M_2^{-1} G^{j} c = ( M^{-1} A )^{j} M^{-1} b , $$
ikincisi, $M_2^{-1} M_1^{-1} = M^{-1}$ olduğu ve her $M_2^{-1} M_1^{-1} A$ çarpanı yeniden gruplandığı için doğrudur. Böylece $M_2^{-1}$, $\mathcal{K}_k(G, c)$ uzayını $\mathcal{K}_k(M^{-1} A, M^{-1} b)$ üzerine taşır ve en küçük yapılan norm $\lVert M_1^{-1} (b - A x) \rVert_2$ olur. Soldan biçim için $M_1 = M$, sağdan biçim için $M_1 = I$ koyun.
:::

Demek ki üç biçim aynı uzayı tarar ve yalnızca normda ayrılır. GMRES için olağan seçim sağdan ön koşullandırmadır. Artık normu gerçek normdur, bu yüzden durma testi söylediği şeyi gerçekten ifade eder. Soldan ön koşullandırılmış bir çalıştırma, küçük bir $\lVert M^{-1} r \rVert$ ile dururken $\lVert r \rVert$ bunun $\lVert M \rVert$ katına kadar çıkabilir. İki norm $\kappa(M)$'ye varan bir çarpanla farklı olabilir. $M$, $A$'ya yakın olduğunda bu çarpan büyüktür, bu yüzden soldan ön koşullandırılmış durma testi yanıltabilir (@exr:pcd-left-right).

## Esnek GMRES

Sağdan ön koşullandırmanın bir kullanımı daha vardır. Sağdan ön koşullandırmalı GMRES'te Arnoldi süreci $A M^{-1}$ üzerinde çalışır ve yaklaşık çözüm $x_k = M^{-1} V_k y_k$ olur. Saad, bunun yerine $z_j = M^{-1} v_j$ vektörlerini saklayıp ön koşullandırıcının $j$ ile değişmesine izin verilebileceğini fark etti [@saad1993].

::: definition def:pcd-flexible-gmres (Esnek GMRES) {lean="none: a definition of an algorithm by a change of the Arnoldi process, and Mathlib has no Arnoldi process"}
$M_1, M_2, \dots$ tersinir olsun. $z_j = M_j^{-1} v_j$ vektörünü hesaplayan ve $A z_j$ vektörünü Arnoldi'deki gibi $v_1, \dots, v_j$ vektörlerine karşı ortogonalleştiren yönteme **esnek GMRES** (flexible GMRES) denir. Bu, $Z_k = [z_1, \dots, z_k]$ ile $A Z_k = V_{k + 1} \tilde{H}_k$ verir. $x_k = Z_k y_k$ alınır; burada $y_k$, $\lVert \beta e_1 - \tilde{H}_k y \rVert_2$ değerini en küçük yapar ve $\beta = \lVert b \rVert_2$'dir.
:::

$V_{k + 1}$ ortonormal olmak üzere $b - A Z_k y = V_{k + 1} (\beta e_1 - \tilde{H}_k y)$ olduğundan $x_k$, $z_1, \dots, z_k$ vektörlerinin gerdiği uzayda gerçek artığı en küçük yapar. Bu uzay artık bir Krylov uzayı değildir ve bedeli, $V_{k + 1}$'in yanında $Z_k$'nin de saklanmasıdır.

::: algorithm alg:pcd-fgmres (Esnek GMRES)
1. $\gamma_1 \leftarrow \lVert b \rVert$, $v_1 \leftarrow b / \gamma_1$
2. $j = 1, 2, \dots$ için:
3. | $z_j \leftarrow M_j^{-1} v_j$, $\ w \leftarrow A z_j$
4. | $w$'yi $v_1, \dots, v_j$ vektörlerine karşı ortogonalleştirin: $\tilde{H}_k$'nin $j$. sütununu ve $v_{j + 1}$'i elde edin
5. | $G_1, \dots, G_{j - 1}$'i $j$. sütuna uygulayın, sonra $G_j$'yi @alg:gmr-gmres içindeki gibi seçin
6. | $\lvert \gamma_{j + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$ ise döngüden çıkın
7. $R_k y = (g_1, \dots, g_k)^{\mathsf T}$ denklemini çözün, $\ x_k \leftarrow Z_k y$
:::

Önemli nokta, $M_j^{-1}$'in herhangi bir iç çözücü olabilmesidir. @fig:pcd-flexible bir konveksiyon-difüzyon matrisi kullanır: $31 \times 31$ ızgarada $-u_{xx} - u_{yy} + 40 (u_x + u_y)$ operatörünün merkezî fark matrisinin $h^2$ katı. @sec:pcd-incomplete içindeki sabit ILU(0) ön koşullandırıcısıyla GMRES 15 adım ister. İç çözücü olarak ILU(0) ile ön koşullandırılmış GMRES'in 5 adımı kullanıldığında esnek GMRES 5 dış adım ister. İçinde sade GMRES'in 5 adımı kullanıldığında 19 adım ister, bu da ön koşullandırmasız GMRES'in 68 adımının hâlâ epey altındadır.

::: figure fig:pcd-flexible {fig=c3-pcd-flexible width=0.85}
Sabit ILU(0) ön koşullandırıcılı GMRES ($10^{-8}$'e 15 adım) ve ön koşullandırıcısı ILU(0) ile (5 dış adım) ya da ILU(0) olmadan (19 dış adım) GMRES'in 5 iç adımı olan esnek GMRES. Matris, $w = 40$ ile $31 \times 31$ ızgaranın konveksiyon-difüzyon matrisidir.
:::

::: check chk:pcd-forms
1. PCG'nin artıkları hangi iç çarpımda ortogonaldir?
2. Hangi ön koşullandırma biçimi GMRES'in gerçek artık normunu en küçük yapmasını sağlar?
3. Esnek GMRES'in sakladığı, ama sağdan ön koşullandırmalı GMRES'in yeniden hesaplayabildiği şey nedir?
:::
