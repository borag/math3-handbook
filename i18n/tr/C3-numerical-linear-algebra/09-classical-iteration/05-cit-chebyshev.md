---
title: Chebyshev hızlandırması
source: content/C3-numerical-linear-algebra/09-classical-iteration/05-cit-chebyshev.md
source_hash: "5ad1eae7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $A$ simetriktir ve özdeğerleri $0 < \lambda_{\mathrm{lo}} < \lambda_{\mathrm{hi}}$ olmak üzere $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ aralığında yer alır. $\kappa = \lambda_{\mathrm{hi}}/\lambda_{\mathrm{lo}}$ yazarız.

## Richardson yinelemesi

::: definition def:cit-richardson (Richardson yinelemesi)
$\alpha > 0$ adımıyla **Richardson yinelemesi** (Richardson iteration) $x_{k+1} = x_k + \alpha (b - A x_k)$ biçimindedir. Yineleme matrisi $I - \alpha A$'dır.
:::

::: lean def:cit-richardson
:::

C1 bu yöntemle @ex:itm-richardson örneğinde tanışmıştı. Bu yöntem, $M = \alpha^{-1} I$ matris parçalanışıdır. Bir adım, $A$ ile bir çarpıma mal olur.

::: algorithm alg:cit-richardson (Bir Richardson adımı)
1. $r \leftarrow b - A x$
2. $x \leftarrow x + \alpha r$
:::

```go file=examples/C3/classical/classical.go region=richardson
r := Residual(A, b, x)
for i := range x {
    x[i] += alpha * r[i]
}
```

::: proposition prop:cit-richardson-optimal (En iyi adım)
$I - \alpha A$ matrisinin spektral yarıçapı $\max(\lvert 1 - \alpha \lambda_{\min} \rvert, \lvert 1 - \alpha \lambda_{\max} \rvert)$ değerine eşittir. Bu değer $\alpha = 2/(\lambda_{\min} + \lambda_{\max})$ için en küçüktür ve o zaman $(\kappa - 1)/(\kappa + 1)$ olur. Burada $\kappa$, $[\lambda_{\min}, \lambda_{\max}]$ aralığına göre alınır.
:::

::: proof
$1 - \alpha \lambda$ özdeğerleri $1 - \alpha \lambda_{\max}$ ile $1 - \alpha \lambda_{\min}$ arasında yer alır. $\alpha \le 2/(\lambda_{\min} + \lambda_{\max})$ için mutlak değeri büyük olan $1 - \alpha \lambda_{\min}$'dir ve bu değer $\alpha$ ile azalır. Daha büyük $\alpha$ için büyük olan $\alpha \lambda_{\max} - 1$'dir ve bu değer artar. Bu, $\alpha$'nın değerini verir ve $1 - \alpha \lambda_{\min} = (\lambda_{\max} - \lambda_{\min}) / (\lambda_{\max} + \lambda_{\min})$ olur.
:::

::: lean prop:cit-richardson-optimal
:::

@fig:cit-richardson, $7 \times 7$ ızgara için üç $\alpha$ adımını gösteriyor.

::: figure fig:cit-richardson {fig=c3-cit-richardson width=0.85}
$7 \times 7$ ızgaranın 5 noktalı matrisi için $I - \alpha A$ matrisinin 49 özdeğeri. Matrisin özdeğerleri $[0.304, 7.696]$ aralığını doldurur. $\alpha = 0.15$ için yarıçap 0.954'tür. En iyi adım olan $\alpha = 0.25$ kümeyi 0 etrafında ortalar ve 0.924 verir. $\alpha = 0.28$ için yarıçap 1.155'tir ve yineleme ıraksar.
:::

Model problem için $\kappa \approx 4/(\pi h)^{2}$ olur, bu yüzden en iyi Richardson adımı Jacobi kadar yavaştır. Hatta burada ikisi aynı yöntemdir, çünkü $D = 4I$'dir.

## Polinom hızlandırması

$x_{k+1}$'i $x_0$ ve $r_0, \dots, r_k$ artıklarından sabit doğrusal bileşimlerle oluşturan her yöntemin hatası $e_k = x_k - x^{*} = p_k(A) e_0$ biçimindedir. Burada $p_k$, derecesi en çok $k$ olan ve $p_k(0) = 1$ sağlayan bir polinomdur. Richardson için $p_k(\lambda) = (1 - \alpha \lambda)^{k}$'dir. $A$ simetrik olduğundan,
$$ \lVert e_k \rVert_2 \le \max_{\lambda_{\mathrm{lo}} \le \lambda \le \lambda_{\mathrm{hi}}} \lvert p_k(\lambda) \rvert \, \lVert e_0 \rVert_2 . $$
Bu yüzden $p(0) = 1$ olan ve $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ üzerinde en küçük olan polinomu isteriz. $y(\lambda) = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}} - 2\lambda)/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$ dönüşümü $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ aralığını $[-1, 1]$ üzerine, 0'ı ise $\sigma = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}}) > 1$ noktasına gönderir. Chebyshev polinomunun minimallik özelliğine göre (@thm:bap-chebyshev-minimal, @exr:cit-chebyshev-optimal) en iyi seçim şudur:
$$ p_k(\lambda) = \frac{T_k(y(\lambda))}{T_k(\sigma)} , \qquad \max_{\lambda_{\mathrm{lo}} \le \lambda \le \lambda_{\mathrm{hi}}} \lvert p_k(\lambda) \rvert = \frac{1}{T_k(\sigma)} . $$ {#eq:cit-chebyshev-p}
@fig:cit-chebyshev bu polinomu beş Richardson adımıyla karşılaştırıyor.

::: figure fig:cit-chebyshev {fig=c3-cit-chebyshev width=0.8}
$[1, 9]$ aralığında (taralı) $p(0) = 1$ olan, derecesi 5 olan iki polinom. En iyi adım olan $1/5$ ile beş Richardson adımı $(1 - t/5)^{5}$ verir ve bu polinom $t = 9$'da mutlak değerce 0.328'e ulaşır. Ölçeklenmiş Chebyshev polinomu $T_5((10 - 2t)/8)/T_5(5/4)$ aralıkta en çok $1/T_5(5/4) = 1/16.015625 = 0.0624$ olur.
:::

## Chebyshev yinelemesi

$p_k$ polinomları sabit çarpanların çarpımı biçiminde değildir ama üç terimli bir indirgeme bağıntısını sağlar. Bu, iki vektörlü bir yineleme verir.

::: definition def:cit-chebyshev-iteration (Chebyshev yinelemesi)
$\gamma = 2/(\lambda_{\mathrm{lo}} + \lambda_{\mathrm{hi}})$ ve $\sigma = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$ olsun. **Chebyshev yinelemesi** (Chebyshev iteration) $x_1 = x_0 + \gamma r_0$ ve
$$ x_{k+1} = \omega_{k+1} \bigl( x_k + \gamma r_k - x_{k-1} \bigr) + x_{k-1} , \qquad k \ge 1 , $$
biçimindedir. Burada $r_k = b - A x_k$, $\omega_2 = 1/\bigl( 1 - 1/(2\sigma^{2}) \bigr)$ ve $\omega_{k+1} = 1/\bigl( 1 - \omega_k/(4\sigma^{2}) \bigr)$'dir.
:::

::: lean def:cit-chebyshev-iteration
:::

::: theorem thm:cit-chebyshev-semi (Chebyshev yarı yinelemesi) {lean="none: the bound needs the 2-norm of p_k(A) through an orthonormal eigenbasis of A, and Mathlib has the matrix 2-norm only as a scoped instance without this bound"}
Chebyshev yinelemesinde $e_k = p_k(A) e_0$ olur ve $p_k$, @eq:cit-chebyshev-p içindeki polinomdur. Dolayısıyla
$$ \lVert e_k \rVert_2 \le \frac{\lVert e_0 \rVert_2}{T_k(\sigma)} \le 2 \Bigl( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \Bigr)^{k} \lVert e_0 \rVert_2 . $$
:::

::: proof
$c_k = T_k(\sigma)$ olsun, yani $c_{k+1} = 2\sigma c_k - c_{k-1}$'dir. $y(\lambda) = \sigma (1 - \gamma \lambda)$ olduğuna dikkat edin. $T_{k+1}(y) = 2y T_k(y) - T_{k-1}(y)$ indirgeme bağıntısını (@def:bap-chebyshev-t) $c_{k+1}$'e bölersek şunu elde ederiz:
$$ p_{k+1}(\lambda) = \frac{2\sigma c_k}{c_{k+1}} (1 - \gamma \lambda) p_k(\lambda) - \frac{c_{k-1}}{c_{k+1}} p_{k-1}(\lambda) . $$
$\omega_{k+1} = 2\sigma c_k / c_{k+1}$ olsun. O zaman $c_{k-1}/c_{k+1} = \omega_{k+1} - 1$ olur, dolayısıyla
$$ p_{k+1}(\lambda) = \omega_{k+1} \bigl( p_k(\lambda) - \gamma \lambda p_k(\lambda) - p_{k-1}(\lambda) \bigr) + p_{k-1}(\lambda) . $$
$r_k = -A e_k$ olduğundan, @def:cit-chebyshev-iteration içindeki hatalar $\lambda$ yerine $A$ konarak aynı bağıntıyı sağlar. Başlangıçları da aynıdır: $p_0 = 1$ ve $p_1(\lambda) = 1 - \gamma \lambda = y(\lambda)/\sigma$. Parametreler de uyuşur: $\omega_2 = 2\sigma^{2}/(2\sigma^{2} - 1)$ ve $c_{k-1}/c_k = \omega_k / (2\sigma)$ olduğundan
$$ \omega_{k+1} = \frac{2\sigma c_k}{2\sigma c_k - c_{k-1}} = \frac{1}{1 - \omega_k/(4\sigma^{2})} . $$
Sınır için @eq:bap-chebyshev-outside, $T_k(\sigma) \ge \frac{1}{2} (\sigma + \sqrt{\sigma^{2} - 1})^{k}$ değerini verir ve @thm:itm-cg-chebyshev ispatındaki gibi $\sigma + \sqrt{\sigma^{2} - 1} = (\sqrt{\kappa} + 1)/(\sqrt{\kappa} - 1)$ olur.
:::

$[1, 9]$ üzerinde $\sigma = 5/4$, $\kappa = 9$ ve adım başına hız $1/(\sigma + \sqrt{\sigma^{2} - 1}) = 1/2$'dir. Richardson için bu değer $(\kappa - 1)/(\kappa + 1) = 0.8$'dir. Adım sayısı $\kappa$ mertebesinden $\sqrt{\kappa}$ mertebesine düşer.

::: algorithm alg:cit-chebyshev (Bir $M$ ön koşullandırıcısıyla Chebyshev yinelemesi)
1. $\gamma \leftarrow 2/(\lambda_{\mathrm{lo}} + \lambda_{\mathrm{hi}})$, $\sigma \leftarrow (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$, $x_{\mathrm{old}} \leftarrow x$
2. $k = 1, 2, \dots$ için:
3. | $z \leftarrow M^{-1} (b - A x)$
4. | $k = 1$ ise $\omega \leftarrow 1$; $k = 2$ ise $\omega \leftarrow 1/(1 - 1/(2\sigma^{2}))$; değilse $\omega \leftarrow 1/(1 - \omega/(4\sigma^{2}))$
5. | $(x_{\mathrm{old}}, x) \leftarrow (x, \ \omega (x + \gamma z - x_{\mathrm{old}}) + x_{\mathrm{old}})$
:::

```go file=examples/C3/classical/classical.go region=chebyshev
gamma := 2 / (lo + hi)
sigma := (hi + lo) / (hi - lo)
old, x := make([]float64, n), make([]float64, n)
omega := 1.0
for k := 1; k <= maxit; k++ {
    r := Residual(A, b, x)
    if k > 1 {
        hist = append(hist, Norm(r)/nb)
        if hist[len(hist)-1] <= tol {
            return x, k - 1, hist
        }
    }
    z := prec(r)
    switch k {
    case 1:
        omega = 1
    case 2:
        omega = 1 / (1 - 1/(2*sigma*sigma))
    default:
        omega = 1 / (1 - omega/(4*sigma*sigma))
    }
    for i := range x {
        next := omega*(x[i]+gamma*z[i]-old[i]) + old[i]
        old[i], x[i] = x[i], next
    }
}
```

Bir $M$ ön koşullandırıcısı varsa yineleme $M^{-1} A$ üzerinde çalışır ve $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ aralığı $M^{-1} A$'nın özdeğerlerini içermelidir. Jacobi için $M = D$ ve $M^{-1} A = I - G_J$'dir. $G_J$'nin spektrumu $[-\rho_J, \rho_J]$ içinde gerçekse $\lambda_{\mathrm{lo}} = 1 - \rho_J$ ve $\lambda_{\mathrm{hi}} = 1 + \rho_J$ alırız, dolayısıyla $\gamma = 1$ ve $\sigma = 1/\rho_J$ olur.

$\omega_2$'den başlayarak $\omega_k$ parametreleri, $\omega = 1/(1 - \omega/(4\sigma^{2}))$ denkleminin sabit noktasına doğru azalır. Bu nokta $2/(1 + \sqrt{1 - \rho_J^{2}}) = \omega_{\mathrm{opt}}$'tur, yani @eq:cit-omega-opt içindeki değerdir (@exr:cit-chebyshev-omegas). Adım başına hız $1/(\sigma + \sqrt{\sigma^{2} - 1}) = \rho_J / (1 + \sqrt{1 - \rho_J^{2}})$'dir ve bu $\sqrt{\omega_{\mathrm{opt}} - 1}$'e eşittir. Bu, @sec:cit-opening kısmındaki tablonun 0.9063 olan Chebyshev hızıdır. Jacobi'nin Chebyshev hızlandırması SOR'dan yavaştır: adım sayısı SOR'unkinin yaklaşık 2 katıdır. Ama hiçbir sıralama gerektirmez, her adım paraleldir ve aralığı bilinen her simetrik matris parçalanışı için çalışır.

Yöntem $\lambda_{\mathrm{lo}}$ ve $\lambda_{\mathrm{hi}}$ uç noktalarına ihtiyaç duyar. Kötü bir $\lambda_{\mathrm{hi}}$ yöntemi ıraksatabilir, kötü bir $\lambda_{\mathrm{lo}}$ ise yavaşlatır. Bölüm 12'deki eşlenik gradyan yöntemi aynı hızı aralığı hiç bilmeden elde eder ve C1 onun sınırını aynı polinomla ispatlamıştı (@thm:itm-cg-chebyshev).

::: check chk:cit-chebyshev
1. Özdeğerleri $[2, 10]$ aralığını dolduran ve bu aralığın uçları da özdeğer olan simetrik bir matris için en iyi Richardson adımı nedir ve hızı kaçtır?
2. Aynı aralık için $\sigma$ ve adım başına Chebyshev hızı nedir?
3. Chebyshev yinelemesi neden önceki iki vektöre ihtiyaç duyar da Richardson yalnızca bire ihtiyaç duyar?
:::
