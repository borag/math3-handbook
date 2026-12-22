---
title: "Bir dönmeyi hesaplamak"
source: content/C8-classical-mechanics/06-rigid-bodies/08-rigb-computing.md
source_hash: "c2e78840"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısa bir program bu bölümün denklemlerini çözer. $R$ dönmesi özen gerektirir, çünkü grupta kalması gerekir.

## Euler denklemleri

::: algorithm alg:rigb-euler (İki testle Euler denklemleri)
1. girdi: $I_1, I_2, I_3 > 0$ momentleri, $\boldsymbol{\Omega}_0$ başlangıcı, $h > 0$ adımı ve $n$ adım sayısı
2. $\boldsymbol{\Omega}_0$'ın $E$ ve $\lvert\mathbf{M}\rvert^2$ değerlerini @eq:rigb-integrals ile hesaplayın
3. $k = 0, 1, \dots, n - 1$ için:
4. $\quad$ $\boldsymbol{\Omega}' = \mathbb{I}^{-1}(\mathbb{I}\boldsymbol{\Omega} \times \boldsymbol{\Omega})$ için @alg:foe-rk4 algoritmasının bir adımıyla $\boldsymbol{\Omega}_{k+1}$'i bulun
5. $\quad$ $\boldsymbol{\Omega}_{k+1}$'in $E$ ve $\lvert\mathbf{M}\rvert^2$ değerlerini hesaplayın ve en büyük değişimleri kaydedin
6. $\boldsymbol{\Omega}_0, \dots, \boldsymbol{\Omega}_n$'yi ve iki en büyük değişimi döndürün
:::

Go paketi `rigidbody` bu adımı `EulerStep` içinde yapar. $I = (1, 2, 3)$, $\boldsymbol{\Omega}_0 = (1, 1, 1)$ ve $h = 10^{-3}$ için iki sabitin ikisi de $100$ süresi boyunca $10^{-11}$'den az değişir. Enerji $h = 0.1$ ile $3.3 \cdot 10^{-5}$, $h = 0.05$ ile $1.0 \cdot 10^{-6}$ kadar değişir. Bu testler polhod boyunca bir hatayı, yani zamandaki bir hatayı görmez.

## Grup içinde bir adım

$R' = R\hat{\boldsymbol{\Omega}}$'nın dokuz elemanı için bir Runge-Kutta adımı matrisleri toplar. Dönmelerin bir toplamı genel olarak bir dönme değildir, dolayısıyla sonuç $SO(3)$'ten ayrılır. $h = 0.1$ ile $100$ süresi boyunca $R^{\mathsf T}R - I$'nın bir elemanı $4.4 \cdot 10^{-4}$'e kadar büyür. Daha iyi yol çarpmaktır.

::: algorithm alg:rigb-lie-step (Grupta bir adım)
1. girdi: momentler, $\boldsymbol{\Omega}_k$, $R_k \in SO(3)$ ve $h > 0$ adımı
2. $\boldsymbol{\Omega}_k$'den başlayan, $h/2$ büyüklüğünde bir @alg:rigb-euler adımıyla $\bar{\boldsymbol{\Omega}}$'yı, $\bar{\boldsymbol{\Omega}}$'dan başlayan ikinci bir adımla $\boldsymbol{\Omega}_{k+1}$'i bulun
3. $\mathbf{w} = h\bar{\boldsymbol{\Omega}}$ ve $r = \lvert\mathbf{w}\rvert$ olsun
4. $r > 0$ ise $\alpha = \frac{\sin r}{r}$ ve $\beta = \frac{1 - \cos r}{r^2}$, $r = 0$ ise $\alpha = 1$, $\beta = \frac12$ olsun
5. $R_{k+1} = R_k\bigl(I + \alpha\hat{\mathbf{w}} + \beta\hat{\mathbf{w}}^2\bigr)$ olsun
6. $\boldsymbol{\Omega}_{k+1}$ ve $R_{k+1}$'i döndürün
:::

@prop:lgp-rodrigues gereğince 5. adımdaki çarpan, @alg:lgp-exp algoritmasının genel bir grup için hesapladığı $e^{\hat{\mathbf{w}}}$ dönmesidir. Demek ki $R_{k+1}$ dönmelerin bir çarpımıdır ve onu $SO(3)$'ten yalnızca yuvarlama çıkarabilir. `Exp` fonksiyonu bu çarpanı, küçük $r$ için basamak kaybettirmeyen $1 - \cos r = 2\sin^2(r/2)$ ile hesaplar.

```go file=examples/C8/rigidbody/rigidbody.go region=lie
// LieStep moves w and R by the time h: R is multiplied by the rotation with
// the angular velocity w(t + h/2) of the middle of the step.
func LieStep(I, w Vec, r Mat, h float64) (Vec, Mat) {
    mid := EulerStep(I, w, h/2)
    r = r.Mul(Exp(Vec{h * mid[0], h * mid[1], h * mid[2]}))
    return EulerStep(I, mid, h/2), r
}
```

$\boldsymbol{\Omega}$ sabitse adım kesindir. Genel olarak hatası $O(h^3)$'tür. Bunu görmek için, $t_0$ adımın ortası olmak üzere $S(\tau) = R(t_0)^{\mathsf T}R(t_0 + \tau)$ olsun. O zaman $t_0$'daki değerlerle $S(\tau) = I + \tau\hat{\boldsymbol{\Omega}} + \frac12\tau^2(\hat{\boldsymbol{\Omega}}^2 + \hat{\boldsymbol{\Omega}}') + O(\tau^3)$'tür. Kısa bir hesap $S(h/2) = S(-h/2)e^{h\hat{\boldsymbol{\Omega}}} + O(h^3)$ verir. Bir dönme önceki adımların hatalarının büyüklüğünü değiştirmez, dolayısıyla belirli bir süre üzerinde $n$ adımın hatası $O(nh^3) = O(h^2)$'dir.

$R_k\mathbb{I}\boldsymbol{\Omega}_k$ vektörü sabit olmalıdır, dolayısıyla $R$'yi test eder. $(1, 1, 1)$ başlangıcı ve $100$ süresi için bu vektörün en büyük hatası $h = 0.1$ ile $8.6 \cdot 10^{-3}$, $h = 0.05$ ile $2.1 \cdot 10^{-3}$'tür. $h = 0.01$ ile $10^5$ adımdan sonra $R^{\mathsf T}R - I$'nın her elemanı $10^{-12}$'nin altındadır.

## Birim kuaterniyonlar

İkinci yol, @thm:lgp-su2-so3 teoremindeki $\rho$ çift örtüsünü kullanır. $q$ bir birim kuaterniyon olmak üzere $R(t) = \rho(q(t))$ olsun ve $\boldsymbol{\Omega}$'yı bir saf kuaterniyon olarak okuyun. $d\rho_1(\mathbf{w}) = 2\hat{\mathbf{w}}$ olduğundan $R' = R\hat{\boldsymbol{\Omega}}$ denklemi $q' = \frac12q\,\boldsymbol{\Omega}$ olur. 5\. adım $q_{k+1} = q_k\bigl(\cos\frac r2 + \sin\frac r2\,\frac{\mathbf{w}}{r}\bigr)$ olur ve $r = 0$ için çarpan $1$'dir. $q_{k+1}$'i uzunluğuna bölmek, uzunluktaki yuvarlama hatasını giderir. $q$ ve $-q$ kuaterniyonları aynı dönmeyi verir, bu yüzden iki kuaterniyonu bileşen bileşen karşılaştırmayın. Bu adımı `QuatStep` fonksiyonu yapar.

## Topaç

::: algorithm alg:rigb-top (Euler açılarıyla Lagrange topacı)
1. girdi: $I_1$, $I_3$, $mgl$, $0 < \theta < \pi$ olan $\varphi, \theta, \psi$ başlangıcı, $\theta'$, $\varphi'$, $\psi'$ hızları, $h > 0$ adımı ve $n$ adım sayısı
2. $M_3$ ve $M_z$ sabitlerini @eq:rigb-top-integrals ile hesaplayın ve $\lvert M_z\rvert = \lvert M_3\rvert$ ise durun
3. $n$ kez yineleyin: $(\varphi, \theta, \psi, \theta')$ için, @eq:rigb-top-rates ve $I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$ ile, @alg:foe-rk4 algoritmasının bir adımı
4. durumları ve $E_*$'nin en büyük değişimini döndürün
:::

@prop:rigb-top-reduction gereğince $\theta$ açısı iki çember arasında kalır, dolayısıyla kesin harekette $\sin\theta$, $0$'a yaklaşmaz. $\lvert M_z\rvert$, $\lvert M_3\rvert$'e yakınsa eksen düşeyin yakınından geçebilir ve orada adımların küçük olması gerekir. Uyuyan bir topaç için cisimde @eq:rigb-heavy denklemlerini ve @alg:rigb-lie-step algoritmasını kullanın.

::: check chk:rigb-computing
1. @alg:rigb-lie-step algoritmasının 5. adımındaki yeni çarpan neden $R_k$'nin sağında durmalıdır?
2. $\mathbf{w} = \pi\mathbf{e}_3$ ve $q_k = 1$ için $q_{k+1}$ kuaterniyonunu hesaplayın. Bu hangi dönmedir?
3. Bir program $E$ ve $\lvert\mathbf{M}\rvert^2$'yi $10^{-12}$ duyarlıkla koruyor. Bu, $\boldsymbol{\Omega}(100)$'ün $10^{-12}$ duyarlıkla doğru olduğunu gösterir mi?
:::
