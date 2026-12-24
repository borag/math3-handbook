---
title: "Formlarla hesaplama"
source: content/N12-spectral-theory/06-quadratic-forms/08-qfrm-computing.md
source_hash: "8de1a829"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:qfrm-representation teoreminin 1. maddesi gereğince $9.6397238440$, $\inf \{ q_U(u) : u \in Q_U, \ \lVert u \rVert = 1 \}$'dir. $Q_U$ içindeki basit fonksiyonlar üzerinden alınan infimum, $D(-\Delta_U)$'nun bir betimlemesini gerektirmeyen bir üst sınırdır.

## Doğrusal elemanlar

$U$ L biçimli bölge ve $\ell = 1/m$ olsun. $x = j \ell$ ve $y = k \ell$ doğruları $U$'yu karelere, sol alttan sağ üste giden köşegenler de kareleri üçgenlere böler. $V_\ell$, $\mathbb{R}^2$ üzerinde sürekli, her üçgen üzerinde doğrusal ve $U$'nun dışında $0$ olan fonksiyonlar olsun; tabanı, bir iç $p$ ağ noktasında $1$, ötekilerde $0$ olan $\varphi_p$ şapka fonksiyonlarıdır.

Her $u \in V_\ell$, $Q_U$'dadır. Bir $T$ üçgeni üzerinde $u$'nun gradyanı sabit bir $g_T$'dir ve $\psi \in C_c^\infty(\mathbb{R}^2)$ için diverjans teoremi şunu verir:
$$ \int u \, \partial_i \psi = \sum_T \Big( \int_{\partial T} u \psi \nu_i \, dS - \int_T g_{T,i} \psi \Big) . $$
Bir iç kenarın iki terimi birbirini götürür ve $\partial U$ üzerinde $u = 0$'dır. Demek ki $u$'nun zayıf gradyanı $T$ üzerinde $g_T$'dir, $u \in H^1(\mathbb{R}^2)$'dir ve @lem:qfrm-lattice lemmasının 2. maddesi gereğince $u \in Q_U$'dur. $u = \sum_p x_p \varphi_p$ için şunlar geçerlidir:
$$ q_U(u) = x^T K x , \quad \lVert u \rVert^2 = x^T M x , \qquad K_{pq} = \int \nabla \varphi_p \cdot \nabla \varphi_q , \quad M_{pq} = \int \varphi_p \varphi_q . $$
Köşeleri $(0, 0)$, $(\ell, 0)$ ve $(\ell, \ell)$ olan üçgen üzerinde $1 - x/\ell$, $(x - y)/\ell$ ve $y/\ell$ şapka fonksiyonlarının gradyanları $(-1, 0)/\ell$, $(1, -1)/\ell$ ve $(0, 1)/\ell$'dir ve alan $\ell^2/2$'dir. Bir ağ noktasındaki altı üçgen üzerinden toplamak beş noktalı şablonu verir:
$$ (K x)_p = 4 x_p - x_E - x_W - x_N - x_S , \qquad (M x)_p = \frac{\ell^2}{2} x_p + \frac{\ell^2}{12} (x_E + x_W + x_N + x_S + x_{NE} + x_{SW}) , $$
burada $p$'nin komşuları $E$, $W$, $N$, $S$ ile köşegenler boyunca $NE$ ve $SW$'dir ve $\partial U$ üzerinde $x = 0$'dır. Kütle matrisi $\int_T \varphi_p \varphi_q = \frac{|T|}{12} (1 + \delta_{pq})$ eşitliğinden çıkar.

## Azalan üst sınırlar

$K x = \lambda M x$'in en küçük $\lambda_\ell$ özdeğeri, $x^T K x / x^T M x$'in minimumudur, dolayısıyla
$$ \lambda_\ell = \min_{u \in V_\ell, \, u \ne 0} \frac{q_U(u)}{\lVert u \rVert^2} \ge \lambda_1 , $$
olur, çünkü $V_\ell \subset Q_U$'dur. $\ell$'yi yarıya indirmek her üçgeni dörde böler, dolayısıyla $V_\ell \subset V_{\ell/2}$ ve $\lambda_{\ell/2} \le \lambda_\ell$'dir. Sınırlar $\lambda_1$'e yakınsar: $\psi \in C_c^\infty(U)$ için, ağ noktalarında $\psi$'nin değerlerini alan $I_\ell \psi \in V_\ell$ fonksiyonu $\lVert \nabla (\psi - I_\ell \psi) \rVert_\infty \le C \ell \lVert D^2 \psi \rVert_\infty$ eşitsizliğini sağlar, dolayısıyla $\limsup \lambda_\ell \le q_U(\psi) / \lVert \psi \rVert^2$'dir ve $C_c^\infty(U)$ formun bir öz tanım kümesidir. Bölüm 9 aynısını $k$-inci özdeğer için yapar.

::: algorithm alg:qfrm-fem-eigen (Sonlu elemanlarla birinci özdeğer)
1. girdi: $\ell = 1/m$ ağ aralığı, bir $\tau$ toleransı
2. $U$'nun içindeki ağ noktalarını işaretleyin; vektörler bunların üzerinde yaşar ve ötekilerde $0$'dır
3. $x = (1, \dots, 1)$ ve $\lambda = \infty$ olsun
4. yineleyin: $x$'i $x^T M x = 1$ olacak biçimde ölçekleyin ve $\rho = x^T K x$ alın
5. $|\lambda - \rho| < \tau \rho$ ise $\rho$'yu ve $x$'i döndürün; değilse $\lambda = \rho$ alın
6. $x / \lambda$'dan başlayarak eşlenik gradyan yöntemiyle $K y = M x$'i çözün ve $x = y$ alın
:::

Bu, en büyük özdeğeri $1 / \lambda_\ell$ olan $K^{-1} M$ ile ters yinelemedir ve eşlenik gradyan yöntemi yalnızca şablonun çarpımlarını gerektirir. $K^{-1}$'in ve $M$'nin elemanları $\ge 0$ olduğundan Perron ve Frobenius teoremi, $e \ge 0$ ve $e \ne 0$ olan bir birinci özvektör $e$ verir. O zaman $x = (1, \dots, 1)$ için $e^T M x > 0$'dır, dolayısıyla $e$, başlangıç vektörüne $M$-ortogonal değildir. Her adım özvektörün hatasını $\lambda_\ell / \lambda_{2,\ell}$ çarpanıyla küçültür; bu çarpan L biçimli bölge için yaklaşık $9.64 / 15.20$'dir.

```go file=examples/N12/forms/forms.go region=inverse
for it := 0; it < 500; it++ {
    g.Mass(x, mx)
    s := math.Sqrt(dot(x, mx))
    for i := range x {
        x[i] /= s
        mx[i] /= s
    }
    g.Stiff(x, kx)
    rq := dot(x, kx) // x^T M x = 1
    if math.Abs(lambda-rq) < tol*rq {
        return rq, x
    }
    lambda = rq
    // solve K y = M x, starting from x / lambda
    y := make([]float64, n)
    for i := range y {
        y[i] = x[i] / lambda
    }
    g.CG(mx, y, 1e-10)
    x = y
}
```

## Köşe yakınsamayı yavaşlatır

Tablo, `examples/N12/forms` paketinin L biçimli bölge ve birinci özdeğeri $2\pi^2 \approx 19.73921$ olan birim kare için sonuçlarını verir (@ex:qfrm-box). Hız $\log_2 \big( (\lambda_{4\ell} - \lambda_{2\ell}) / (\lambda_{2\ell} - \lambda_\ell) \big)$'dir ve hiçbir kesin değer gerektirmez.

| $\ell$ | L bölgesi: $\lambda_\ell$ | hata | hız | kare: $\lambda_\ell$ | hata | hız |
| --- | --- | --- | --- | --- | --- | --- |
| $1/8$ | $9.91655$ | $0.27683$ | | $20.50555$ | $0.76634$ | |
| $1/16$ | $9.72837$ | $0.08865$ | | $19.92979$ | $0.19058$ | |
| $1/32$ | $9.66982$ | $0.03009$ | $1.68$ | $19.78679$ | $0.04758$ | $2.01$ |
| $1/64$ | $9.65042$ | $0.01069$ | $1.59$ | $19.75110$ | $0.01189$ | $2.00$ |
| $1/128$ | $9.64366$ | $0.00393$ | $1.52$ | $19.74218$ | $0.00297$ | $2.00$ |

Karede hata $\ell^2$ gibi azalır. L biçimli bölgede hız, köşenin $\frac43$ hızına doğru azalır (@fig:qfrm-fem). Özdeğerin hatası yaklaşık olarak, özfonksiyonun $V_\ell$'ye enerjideki uzaklığının karesidir. Köşenin yakınında, $\ell$ büyüklüğündeki bir üçgen üzerindeki doğrusal bir fonksiyonun $r^{2/3} \sin \frac{2\theta}3$'e enerjideki uzaklığı $\ell^{2/3}$'tür.

::: figure fig:qfrm-fem {fig=n12-qfrm-fem width=0.95}
(a) L biçimli bölgede, $U$'nun içindeki $33$ ağ noktasıyla, aralığı $\ell = \frac14$ olan ağ. (b) L biçimli bölge ve birim kare için $\lambda_\ell - \lambda_1$ hatası $\ell$'ye karşı, logaritmik eksenlerde, $\frac43$ ve $2$ eğimleriyle.
:::

::: check chk:qfrm-computing
1. Tablodaki bütün $\lambda_\ell$ sayıları neden kesin değerlerin üstündedir ve her sütunda aşağı doğru neden azalırlar?
2. Ağın bir üçgeninin katılık matrisini hesaplayın ve bir köşegenin uçlarındaki şapka fonksiyonlarının birbirini etkilemediğini kontrol edin.
:::
