---
title: Ön koşullandırma
source: content/C1-numerical-analysis/08-iterative-methods/07-itm-preconditioning.md
source_hash: "94ea929d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşlenik gradyan yöntemi yaklaşık $\sqrt{\kappa}$ adım ister ve model problemde $\kappa \approx 0.4/h^{2}$ olur. $M \approx A$ ise ve $M^{-1}$ ucuza uygulanabiliyorsa, $M^{-1} A x = M^{-1} b$ sistemi aynı çözüme ve birim matrise yakın bir matrise sahiptir. $M = A$ seçimi tek adım ister, ama o adım $A$ ile yapılan bir çözümdür. $M = I$ seçimi ise hiçbir şeyi değiştirmez. İyi ön koşullandırıcılar ikisinin arasında yer alır ve büyük hesaplamalarda Krylov yönteminin seçiminden daha önemlidir.

## Ön koşullandırılmış eşlenik gradyan yöntemi

::: definition def:itm-preconditioner (Ön koşullandırıcı)
$A$ simetrik pozitif tanımlı olsun. $A$ için bir **ön koşullandırıcı** (preconditioner), $Mz = r$ sistemlerinin çözümü ucuz olan ve $M^{-1} A$ matrisinin özdeğerleri kümelenmiş olan, ya da $\kappa(M^{-1} A) = \lambda_{\max}(M^{-1} A) / \lambda_{\min}(M^{-1} A)$ oranı küçük olan simetrik pozitif tanımlı bir $M$ matrisidir.
:::

::: lean def:itm-preconditioner
:::

Örnek: köşegen elemanları birkaç büyüklük mertebesi boyunca değişen bir matris için $M = D$ köşegeni iyi bir ön koşullandırıcıdır. Buna [Jacobi ön koşullandırıcısı]{.idx} denir. Karşı örnek: Gauss-Seidel yönteminin alt üçgeni $M = D - L$'nin tersi ucuza alınır ve bu matris $A$'ya yakındır, ama simetrik değildir. Bu yüzden tanımdaki anlamda bir ön koşullandırıcı değildir. Simetrik sürümü, yani bir ileri taramayı bir geri tarama izleyen yöntem (SSOR), $0 < \omega < 2$ için simetrik pozitif tanımlı bir $M$ verir.

$M^{-1} A$ matrisi simetrik değildir, bu yüzden eşlenik gradyan yöntemini ona doğrudan uygulayamayız. $M = C C^{\mathsf T}$ biçiminde, örneğin Cholesky ile, çarpanlara ayırın ve bunun yerine simetrik $\hat{A} = C^{-1} A C^{-\mathsf T}$ matrisini kullanın. Bu matris $M^{-1} A = C^{-\mathsf T} \bigl( C^{-1} A C^{-\mathsf T} \bigr) C^{\mathsf T}$ matrisine benzerdir, bu yüzden aynı özdeğerlere sahiptir. $\hat{A} y = C^{-1} b$ sisteminin çözümü $y = C^{\mathsf T} x^{*}$ olur. Yararlı olan nokta, $C$'ye hiç gerek duyulmamasıdır.

::: proposition prop:itm-pcg (Ön koşullandırılmış eşlenik gradyan yöntemi) {lean="none: the proof is long: an induction on the steps that compares the two runs of the method"}
$A$ ve $M$ simetrik pozitif tanımlı olsun. $x_0 = 0$, $r_0 = b$, $z_0 = M^{-1} r_0$, $p_0 = z_0$ ile başlayın ve $k = 0, 1, \dots$ için şunları hesaplayın:
$$ \begin{gathered} \alpha_k = \frac{r_k^{\mathsf T} z_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \\[4pt] z_{k + 1} = M^{-1} r_{k + 1} , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} z_{k + 1}}{r_k^{\mathsf T} z_k} , \quad p_{k + 1} = z_{k + 1} + \beta_k p_k . \end{gathered} $$ {#eq:itm-pcg}
Her $M = C C^{\mathsf T}$ çarpanlara ayırması için $C^{\mathsf T} x_k$ vektörleri, $\hat{A} y = C^{-1} b$ sisteminin eşlenik gradyan yinelemeleridir. Böylece, $\hat{\kappa} = \kappa(M^{-1} A)$ olmak üzere,
$$ \lVert x^{*} - x_k \rVert_A \le 2 \left( \frac{\sqrt{\hat{\kappa}} - 1}{\sqrt{\hat{\kappa}} + 1} \right)^{k} \lVert x^{*} \rVert_A . $$
:::

::: proof
$\hat{x}_k = C^{\mathsf T} x_k$, $\hat{r}_k = C^{-1} r_k$ ve $\hat{p}_k = C^{\mathsf T} p_k$ alın. O zaman $z_k = M^{-1} r_k = C^{-\mathsf T} \hat{r}_k$ olur, dolayısıyla
$$ \hat{r}_k^{\mathsf T} \hat{r}_k = r_k^{\mathsf T} C^{-\mathsf T} C^{-1} r_k = r_k^{\mathsf T} z_k , \qquad \hat{p}_k^{\mathsf T} \hat{A} \hat{p}_k = p_k^{\mathsf T} C C^{-1} A C^{-\mathsf T} C^{\mathsf T} p_k = p_k^{\mathsf T} A p_k . $$
Böylece $\alpha_k$ ve $\beta_k$, $\hat{A}$ için @eq:nla-cg içindeki sayılardır. @eq:itm-pcg içindeki güncellemeleri $C^{\mathsf T}$ ya da $C^{-1}$ ile çarpın: $\hat{x}_{k + 1} = \hat{x}_k + \alpha_k \hat{p}_k$, $\hat{r}_{k + 1} = \hat{r}_k - \alpha_k \hat{A} \hat{p}_k$ ve $\hat{p}_{k + 1} = C^{\mathsf T} z_{k + 1} + \beta_k \hat{p}_k = \hat{r}_{k + 1} + \beta_k \hat{p}_k$. Başlangıçta $\hat{x}_0 = 0$ ve $\hat{p}_0 = C^{\mathsf T} C^{-\mathsf T} C^{-1} b = \hat{r}_0 = C^{-1} b$ olur. Böylece şapkalı vektörler, $\hat{A} y = C^{-1} b$ için @eq:nla-cg içindeki yinelemeyi izler. Hata $y - \hat{x}_k = C^{\mathsf T}(x^{*} - x_k)$ olur ve $\lVert C^{\mathsf T} v \rVert_{\hat{A}}^{2} = v^{\mathsf T} C \, C^{-1} A C^{-\mathsf T} C^{\mathsf T} v = \lVert v \rVert_A^{2}$ eşitliği geçerlidir. Şimdi @thm:itm-cg-chebyshev sonucunu, koşul sayısı $\hat{\kappa}$ olan $\hat{A}$ için uygulayın.
:::

Go kodu, eşlenik gradyan yönteminden iki satırda ayrılır: $M$ ile yapılan çözüm ve $r^{\mathsf T} r$ yerine $r^{\mathsf T} z$. Ön koşullandırıcı, $r$'yi $z = M^{-1} r$'ye götüren bir operatör olarak verilir:

```go file=examples/C1/iterative/iterative.go region=pcg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rz / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    Minv(r, z) // the preconditioned residual z = M^{-1} r
    rzNew := dot(r, z)
    beta := rzNew / rz
    for i := range p {
        p[i] = z[i] + beta*p[i]
    }
    rz = rzNew
    res = append(res, norm(r)/nb)
}
```

Bir adımın maliyeti, bir eşlenik gradyan adımının maliyeti artı $M$ ile yapılan bir çözümdür. Bölümdeki diğer her şey aynen geçerli kalır: @cor:itm-cg-distinct ve küme argümanı artık $M^{-1} A$ matrisinin özdeğerleriyle ilgilidir.

::: pitfall pit:itm-jacobi-constant
Jacobi ön koşullandırıcısı model problem için hiçbir işe yaramaz. Köşegeni $(4/h^{2}) I$ olup birim matrisin bir katıdır ve eşlenik gradyan yöntemi $A$ için de $cA$ için de aynı yinelemeleri verir. Go kodu, $m = 16$ için ikisinin de 28 adım sürdüğünü doğrular. Köşegen ölçekleme yalnızca köşegen değiştiğinde işe yarar, örneğin diferansiyel denklemin katsayıları malzemeler arasında sıçradığında.
:::

## Eksik Cholesky

Cholesky yöntemi $A = L L^{\mathsf T}$ ayrışımını kesin olarak verir, ama çarpan bandı doldurur (Bölüm 7). [Eksik Cholesky]{.idx} yöntemi $L$'nin elemanlarından yalnızca sabit bir desendekileri tutar, gerisini atar. IC(0) adı verilen en basit seçim, $A$'nın kendi alt üçgeninin desenini kullanır: $L$ yalnızca $A$'nın sıfır olmayan elemanı bulunan yerlerde sıfırdan farklı elemanlara sahiptir ve $L L^{\mathsf T}$ bu desende $A$ ile örtüşür. O zaman $M = L L^{\mathsf T}$ için gereken bellek $A$'nınkinden çok değildir ve $M$ ile çözüm, her biri yaklaşık $5n$ flop tutan bir ileri ve bir geriye doğru yerine koymadır.

$h^{2}$ ile ölçeklenmiş model problem için çarpanın köşegeni $d_k$ ve sol ile alt komşular için elemanları $-1/d_{k - 1}$ ve $-1/d_{k - m}$ olur. $L L^{\mathsf T}$ matrisinin $(k, k)$ elemanı 4 olmalıdır, bu da şu indirgeme bağıntısını verir:
$$ d_k^{2} = 4 - \frac{1}{d_{k - 1}^{2}} - \frac{1}{d_{k - m}^{2}} , $$
burada komşu sınırdaysa ilgili terim atlanır. Değerler $d = 2$ ile başlar ve $d^{2} = 4 - 2/d^{2}$ denkleminin pozitif kökü olan $\sqrt{2 + \sqrt{2}} \approx 1.848$ değerine doğru azalır, böylece bütün pivotlar pozitif kalır. Meijerink ve van der Vorst 1977'de, IC(0) yönteminin, ayrık Laplasyenleri içeren bir sınıf olan her M-matris için, pozitif $d_k^{2}$ ile var olduğunu gösterdi [@meijerink1977]. Genel simetrik pozitif tanımlı matrislerde bir pivot negatif olabilir ve yöntem çökebilir.

@fig:itm-preconditioning, model problemde eşlenik gradyan yönteminin adımlarını IC(0) ile ve onsuz gösterir. $m = 16, 32, 64, 128$ için sayılar 28, 59, 119 ve 239'a karşılık 17, 29, 52 ve 100'dür. İkisi de $h^{-1}$ gibi büyür: IC(0), hâlâ yaklaşık $h^{-2}$ olan $\kappa(M^{-1} A)$ değerinin mertebesini değiştirmez ama sabiti azaltır.

::: figure fig:itm-preconditioning {fig=c1-itm-preconditioning width=0.75}
Model problemde artığı $10^{8}$'de birine indirmek için gereken eşlenik gradyan adımları, $h$'ye karşı, logaritmik ölçeklerde; ön koşullandırıcısız (siyah) ve IC(0) ile (vurgulu). İki doğrunun da eğimi yaklaşık $-1$'dir. Ön koşullandırıcı adım sayısında 1.6 ile 2.4 arasında bir çarpan kazandırır.
:::

Bir IC(0) adımı $16n$'ye karşılık yaklaşık $26n$ flop tutar, bu yüzden iş kazancı $m = 128$ için yaklaşık $1.5$'tir. Daha iyi ön koşullandırıcılar daha çok dolgu tutar ya da modifiye eksik Cholesky yönteminde olduğu gibi köşegeni değiştirir. Bu, $\hat{\kappa}$ değerini $h^{-1}$ mertebesine indirir [@saad2003]. [Çok ızgaralı]{.idx} ön koşullandırıcılar onu $h$'den bağımsız kılar.

@fig:itm-work bölümü bir araya getirir. Model problemde artığı $10^{8}$'de birine indirmek için gereken $W$ işini flop cinsinden, $n = m^{2}$'ye karşı gösterir. Jacobi, Gauss-Seidel ve bant Cholesky yöntemleri $n^{2}$ gibi büyür. En iyi SOR, eşlenik gradyan ve IC(0) yöntemleri $n^{3/2}$ gibi büyür. $n = 16\,384$ için hızlı yinelemeli yöntemlerin maliyeti Cholesky'ninkinin yaklaşık dörtte biridir ve aradaki fark $n$ ile büyür.

::: figure fig:itm-work {fig=c1-itm-work width=0.85}
Model problemin artığını $10^{8}$'de birine indirmek için gereken $W$ işi, flop cinsinden; $m = 16, 32, 64, 128$ için $n = m^{2}$'ye karşı, logaritmik ölçeklerde. SOR, eşlenik gradyan ve IC(0) adımları ölçülmüştür. Jacobi ve Gauss-Seidel adımları spektral yarıçaptan öngörülmüştür. Bir adım $6n$ (Jacobi, Gauss-Seidel), $8n$ (SOR), $16n$ (eşlenik gradyan) ya da $26n$ flop (IC(0)) tutar. Bant Cholesky yaklaşık $n m^{2} + 4nm$ flop tutar.
:::

## Simetrik olmayan sistemler

Eşlenik gradyan yöntemi simetrik pozitif tanımlı bir matris ister ve @prop:itm-pcg ispatı da öyle. Bir diferansiyel denklemdeki konveksiyon terimleri matrisi simetrik olmaktan çıkarır. Bu tür sistemler için en çok kullanılan yöntem GMRES'tir.

::: definition def:itm-gmres (GMRES)
$A$ tersinir olsun. Genelleştirilmiş en küçük artık yöntemi, yani **GMRES**, $x_k$ olarak $\mathcal{K}_k(A, b)$ Krylov alt uzayının, $\lVert b - A x_k \rVert_2$ artığı en küçük olan vektörünü alır.
:::

::: lean def:itm-gmres
:::

GMRES, $\mathcal{K}_k(A, b)$ için ortonormal bir tabanı A2 cildindeki Arnoldi süreciyle (@prop:nla-arnoldi) kurar, sonra küçük bir en küçük kareler problemini çözer [@saad1986]. Eşlenik gradyan yöntemi gibi, kesin aritmetikte en çok $n$ adımda biter ve artığı $p \in \mathcal{P}_k$ üzerinden $\min \lVert p(A) b \rVert_2$ değerine eşittir. Eşlenik gradyan yönteminden farklı olarak kısa bir indirgeme bağıntısı yoktur: $k$. adım bütün $k$ taban vektörünü ister, bu yüzden iş ve bellek $k$ ile büyür. Uygulamada yöntem sabit sayıda adımdan sonra yeniden başlatılır ve yeniden başlatılan yöntem tıkanabilir.

Örnek: normal bir $A$ matrisi için GMRES artığı $\lVert r_k \rVert_2 \le \min_{p \in \mathcal{P}_k} \max_i \lvert p(\lambda_i) \rvert \, \lVert b \rVert_2$ eşitsizliğini sağlar. Karşı örnek: normal olmaktan uzak bir matris için bu sınır genel olarak geçerli değildir ve GMRES'in hızını özdeğerler belirlemez [@greenbaum1997].

::: check chk:itm-preconditioning
1. $M = A$ seçimi ön koşullandırılmış eşlenik gradyan yöntemini neden tek adımda bitirir ve neden işe yaramaz?
2. $\operatorname{diag}(1, 10, 100, 1000)$ matrisine uygulanan Jacobi ön koşullandırıcısı için $\hat{\kappa}$ kaçtır?
3. $n = 10^{6}$ için GMRES'in 50 adımdan sonra ne kadar belleğe ihtiyacı vardır?
:::
