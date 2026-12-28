---
title: ADMM
source: content/C4-optimization/10-proximal-methods/06-prox-admm.md
source_hash: "a2b7aef9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Proksimal gradyan yöntemi için bir pürüzsüz parça ve kolay bir proksimal operatörü olan bir parça gerekir. Birçok problemde iki pürüzsüz olmayan parça vardır ya da yalnızca başka değişkenlerde kolay olan bir parça vardır. Şu problemi ele alalım:
$$ \text{minimize edin:} \quad f(x) + g(z) \quad \text{kısıtlar:} \quad Ax + Bz = c , $$ {#eq:prox-admm-problem}
burada $x \in \mathbb{R}^n$, $z \in \mathbb{R}^m$, $A$ ve $B$ matrisleri $p$ satırlıdır, $c \in \mathbb{R}^p$ ve $f$ ile $g$ has, dışbükey ve kapalıdır. Lasso bir örnektir: $f(x) = \frac12 \lVert Dx - b \rVert^2$ (veri matrisine artık $D$ diyoruz), $g(z) = \lambda \lVert z \rVert_1$ ve kısıt da $x - z = 0$ olur.

## Yöntem

Bölüm 9, @eq:prox-admm-problem probleminin Lagrange fonksiyonuna bir ceza terimi ekler ve $\rho > 0$ için genişletilmiş Lagrange fonksiyonunu elde eder:
$$ \mathcal{L}_\rho(x, z, y) = f(x) + g(z) + \langle y, Ax + Bz - c \rangle + \frac{\rho}{2} \lVert Ax + Bz - c \rVert^2 . $$ {#eq:prox-augmented}
Bölüm 9'daki çarpanlar yöntemi, $\mathcal{L}_\rho$ fonksiyonunu $x$ ve $z$ üzerinden birlikte minimize eder, sonra $y$ çarpanını artığın $\rho$ katı kadar kaydırır. Bu ortak minimizasyon, problemin kendisi kadar zordur. ADMM bunun yerine iki blok üzerinde tek bir tarama yapar.

::: definition def:prox-admm (ADMM)
$z_0$ ve $y_0$ ile başlayıp $k = 0, 1, 2, \dots$ için şunları alan yönteme **çarpanların alternatif yön yöntemi** (alternating direction method of multipliers) denir:
$$ \begin{aligned} x_{k+1} &= \operatorname*{argmin}_x \mathcal{L}_\rho(x, z_k, y_k) , \\ z_{k+1} &= \operatorname*{argmin}_z \mathcal{L}_\rho(x_{k+1}, z, y_k) , \\ y_{k+1} &= y_k + \rho (A x_{k+1} + B z_{k+1} - c) . \end{aligned} $$ {#eq:prox-admm}
:::

::: lean def:prox-admm
:::

ADMM, 1970'lerin ortasına dayanır [@glowinski1975; @gabay1976]. $y$ güncellemesi, çarpanlar yönteminin güncellemesidir. @eq:prox-augmented ifadesindeki doğrusal ve kuadratik terim tek bir karede birleşir.

::: proposition prop:prox-scaled-admm (Ölçekli biçim)
$u_k = y_k / \rho$ alın. O zaman @eq:prox-admm yöntemi şu biçimi alır:
$$ \begin{aligned} x_{k+1} &= \operatorname*{argmin}_x \Big( f(x) + \frac{\rho}{2} \lVert Ax + Bz_k - c + u_k \rVert^2 \Big) , \\ z_{k+1} &= \operatorname*{argmin}_z \Big( g(z) + \frac{\rho}{2} \lVert Ax_{k+1} + Bz - c + u_k \rVert^2 \Big) , \\ u_{k+1} &= u_k + A x_{k+1} + B z_{k+1} - c . \end{aligned} $$ {#eq:prox-admm-scaled}
:::

::: proof
Her $r$ vektörü için $\langle y, r \rangle + \frac{\rho}{2} \lVert r \rVert^2 = \frac{\rho}{2} \lVert r + u \rVert^2 - \frac{\rho}{2} \lVert u \rVert^2$ olur, burada $u = y/\rho$. $r = Ax + Bz - c$ alın. Son terim $x$'e ya da $z$'ye bağlı değildir, bu yüzden iki minimizasyon değişmez. $y$ güncellemesini $\rho$'ya bölün.
:::

::: lean prop:prox-scaled-admm
:::

$u_k$ vektörü artıkların birikimli toplamıdır: $u_k = u_0 + \sum_{j=1}^k r_j$, burada $r_j = Ax_j + Bz_j - c$. $A = I$, $B = -I$ ve $c = 0$ olduğunda iki minimizasyon proksimal adımlardır: $x_{k+1} = \operatorname{prox}_{f/\rho}(z_k - u_k)$ ve $z_{k+1} = \operatorname{prox}_{g/\rho}(x_{k+1} + u_k)$. Yani ADMM için $f$ ve $g$ fonksiyonlarının proksimal operatörleri gerekir, gradyan gerekmez.

## Yakınsama

Yöntemi durdurmak için iki sayı gerekir. Primal artık $r_k = Ax_k + Bz_k - c$ kısıtı ölçer. Dual artık $s_k = \rho A^{\mathsf T} B (z_k - z_{k-1})$, $x$ için optimallik koşulunu ölçer: $x_{k+1}$'in minimallik özelliği gereğince $-A^{\mathsf T} y_{k+1} + s_{k+1}$ vektörü $f$'nin $x_{k+1}$'deki bir alt gradyanıdır ve bir çözümde $-A^{\mathsf T} y_{k+1}$ olurdu. $z$ için koşul her adımdan sonra sağlanır: $-B^{\mathsf T} y_{k+1} \in \partial g(z_{k+1})$.

::: theorem thm:prox-admm-convergence (ADMM'nin yakınsaması) {lean="none: Mathlib has no convergence results for the ADMM method"}
$f$ ve $g$ has, dışbükey ve kapalı olsun, @eq:prox-admm içindeki minimizasyonların çözümleri olsun ve @eq:prox-admm-problem probleminin Lagrange fonksiyonu $\mathcal{L}_0$'ın bir eyer noktası $(x^*, z^*, y^*)$ olsun. O zaman her $\rho > 0$ için $k \to \infty$ iken:

1. artıklar $0$'a yakınsar: $r_k \to 0$ ve $s_k \to 0$;
2. değerler optimal değere yakınsar: $f(x_k) + g(z_k) \to p^* = f(x^*) + g(z^*)$;
3. $y_k$ çarpanları dual problemin bir çözümüne yakınsar.
:::

İspatın planı iki adımdan oluşur ve ayrıntıları S. Boyd ile ortak yazarlarından alırız [@boyd2011, Ek A].

1. $k$ adımındaki iki minimizasyonun optimallik koşullarını ve eyer noktası koşullarını yazın, bunları alt diferansiyellerin monotonluğuyla (@sec:prox-moreau) birleştirin. Buradan $V_k = \frac{1}{\rho} \lVert y_k - y^* \rVert^2 + \rho \lVert B(z_k - z^*) \rVert^2$ enerjisinin $V_{k+1} \le V_k - \rho \lVert r_{k+1} \rVert^2 - \rho \lVert B(z_{k+1} - z_k) \rVert^2$ eşitsizliğini sağladığı çıkar.
2. $k$ üzerinden toplayın. $\lVert r_k \rVert^2$ ve $\lVert B(z_{k+1} - z_k) \rVert^2$ toplamları sonludur, bu yüzden bu terimler $0$'a yakınsar, $s_k$ de öyle. $f(x_k) + g(z_k) - p^*$ için $r_k$, $s_k$ ve $y_k$ cinsinden iki sınır, değerlerin yakınsamasını verir. $V_k$ sınırlı olduğu için $y_k$ dizisi sınırlıdır ve onun her yığılma noktası dual optimaldir. Aynı enerjiyle yapılan ek bir argüman, bütün dizinin yakınsadığını gösterir.

$V_k$ enerjisi, @prop:nest-lyapunov önermesindeki $E_k$ enerjisinin rolünü oynar. Teorem her $\rho$ için geçerlidir ama $\rho$ hızı değiştirir. Uygulamada ADMM birkaç on adımda orta düzeyde bir doğruluğa ulaşır, sonra yavaşlar.

::: algorithm alg:prox-admm (Ölçekli biçimde ADMM) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: @eq:prox-admm-problem problemi ve @eq:prox-admm-scaled içindeki iki minimizasyon için çözücüler, bir $\rho > 0$ parametresi, bir $\varepsilon$ toleransı ve bir $n$ adım sayısı.
1. $z = z_0$ ve $u = 0$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $x = \operatorname{argmin}_x \big( f(x) + \frac{\rho}{2} \lVert Ax + Bz - c + u \rVert^2 \big)$ olsun
4. | $z^- = z$ ve $z = \operatorname{argmin}_z \big( g(z) + \frac{\rho}{2} \lVert Ax + Bz - c + u \rVert^2 \big)$ olsun
5. | $r = Ax + Bz - c$, $s = \rho A^{\mathsf T} B (z - z^-)$ ve $u = u + r$ olsun
6. | $\lVert r \rVert \le \varepsilon$ ve $\lVert s \rVert \le \varepsilon$ ise: $x$, $z$ ve $y = \rho u$ döndürün
7. $x$, $z$ ve $y = \rho u$ döndürün
:::

## Lasso ve uzlaşma

*Lasso.* $f(x) = \frac12 \lVert Dx - b \rVert^2$, $g(z) = \lambda \lVert z \rVert_1$ ve $x - z = 0$ kısıtıyla @eq:prox-admm-scaled adımları şunlardır:
$$ x_{k+1} = (D^{\mathsf T} D + \rho I)^{-1} \big( D^{\mathsf T} b + \rho (z_k - u_k) \big) , \qquad z_{k+1} = S_{\lambda/\rho}(x_{k+1} + u_k) , \qquad u_{k+1} = u_k + x_{k+1} - z_{k+1} . $$
Birinci adım @eq:prox-quadratic formülüdür. $D^{\mathsf T} D + \rho I$ matrisi pozitif tanımlıdır ve tek bir Cholesky ayrışımı bütün adımlara yeter. `ADMMLasso` fonksiyonunun döngü gövdesi şudur:

```go file=examples/C4/proximal/proximal.go region=admm
r := make([]float64, nv)
for i := range r {
    r[i] = atb[i] + rho*(z[i]-u[i])
}
x = cholSolve(C, r) // minimize f(x) + (ρ/2)‖x − z + u‖²
zold := z
v := make([]float64, nv)
for i := range v {
    v[i] = x[i] + u[i]
}
z = SoftVec(v, p.Lam/rho) // minimize g(z) + (ρ/2)‖x − z + u‖²
for i := range u {
    u[i] += x[i] - z[i] // the scaled multiplier collects the residual
}
```

@sec:prox-fista kısmındaki lasso probleminde $\rho = 1$ ile iki artık da $403$ adımdan sonra $10^{-6}$'nın altına düşer ve FISTA'nın bulduğu çözüme ulaşılır (`TestLassoCounts`). Her adımda $200 \times 200$ boyutlu bir Cholesky çarpanıyla sistem çözülür; bu yaklaşık $2 \cdot 200^2$ işlemdir, FISTA'nın bir adımı ise $4 \cdot 50 \cdot 200$ işlemdir. Burada FISTA daha iyi bir seçimdir.

*Uzlaşma.* $N$ etmenin her biri verinin bir parçasını, $f_i(x) = \frac12 \lVert A_i x - b_i \rVert^2$ fonksiyonunu tutsun ve veriyi taşımadan $\sum_i f_i(x)$ toplamını minimize edelim. Her etmene kendi $x_i$ kopyasını verin ve $x_i = z$ kısıtlarını ekleyin. Ölçekli biçimde her etmen kendi verisi üzerinde $f_i(x_i) + \frac{\rho}{2} \lVert x_i - z_k + u_{i,k} \rVert^2$ ifadesini minimize eder, merkez $z_{k+1}$ vektörünü $x_{i,k+1} + u_{i,k}$ vektörlerinin ortalaması olarak belirler ve her etmen $u_{i,k}$ vektörüne $x_{i,k+1} - z_{k+1}$ ekler. Etmenler yalnızca uzunluğu $n$ olan vektörleri paylaşır. Primal artık bütün $x_i - z$ farklarını toplar ve dual artık $\rho \sqrt{N} \lVert z_{k+1} - z_k \rVert$ olur.

@fig:prox-admm içindeki resim $\rho$'nun ne kadar önemli olduğunu gösterir. $z$'nin limiti, testin doğruluğu içinde, $50$ satırın hepsini içeren üst üste konmuş sistemin en küçük kareler problemini çözer (`TestConsensus`). $r_k$, $s_k$'dan çok büyük olduğunda $\rho$'yu artıran, tersi durumda azaltan kurallar iki artığı dengede tutar [@boyd2011, Kısım 3.4].

::: figure fig:prox-admm {fig=c4-prox-admm width=1}
$N = 10$ bloklu bir uzlaşma en küçük kareler probleminde ADMM; her blok $5 \times 3$ boyutunda bir $A_i$ matrisi ve bir $b_i$ vektörüdür, başlangıç $z = u_i = 0$. (a) $\rho = 1$ için primal artık $r_k$ ve dual artık $s_k$, logaritmik ölçekte. İkisi de $k = 46$'da $10^{-6}$'nın altına düşer. (b) $\rho = 0.1$, $1$ ve $10$ için iki artıktan büyük olanı. Bunlar $k = 413$, $46$ ve $109$'da $10^{-6}$'nın altına düşer. Küçük bir $\rho$ kopyaların uzun süre farklı kalmasına izin verir, büyük bir $\rho$ ise kopyaları veriye uymadan önce birbirine yaklaşmaya zorlar.
:::

*Başka adlar.* ADMM, Gabay'ın birkaç yıl sonra gösterdiği gibi, P.-L. Lions ve B. Mercier'nin Douglas-Rachford ayırmasının [@lions1979] dual probleme uygulanmasıdır. İki minimizasyonda $\rho = 0$ alınırsa ve $y$ güncellemesinde ayrı bir adım kullanılırsa, @eq:prox-admm güncellemeleri dual yükseliştir; bu, Bölüm 4'teki dual fonksiyon üzerinde bir gradyan yöntemidir. Dual yükseliş, tek çözümlü minimizasyonlar gerektirir ve genişletilmiş terim bu koşulu ortadan kaldırır.

::: check chk:prox-admm
“$x - z = 0$ kısıtıyla $\frac12 (x - 3)^2 + \lvert z \rvert$ ifadesini minimize edin” problemi üzerinde, $\rho = 1$ ve $z_0 = u_0 = 0$ ile @eq:prox-admm-scaled yönteminin üç adımını çalıştırın. $x_k$, $z_k$ ve $y_k = \rho u_k$ değerlerinin limitleri nedir? $y_k$ limitinin, $z_k$ limitinde $\lvert z \rvert$ fonksiyonunun bir alt gradyanı olduğunu kontrol edin.
:::
