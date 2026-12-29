---
title: Ne kadar hızlı?
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/01-jkbn-opening.md
source_hash: "7673df75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bernstein polinomlarının hızı

N1, Weierstrass teoremini [[bernstein-polynomial|Bernstein polinomlarıyla]] ispatlar. $f \in C[0, 1]$ ve $n \ge 1$ için
$$ B_n f(x) = \sum_{k=0}^n f \Big( \frac kn \Big) \, b_{n,k}(x) , \qquad b_{n,k}(x) = \binom nk x^k (1 - x)^{n-k} . $$
O zaman $B_n f \to f$ yakınsaması düzgündür (@thm:weierstrass-approximation). Verilen bir hata için $n$ ne kadar büyük olmalıdır? N1'deki gibi $f(x) = |x - \frac12|$ fonksiyonunu, burada çift $n$ sayılarıyla, deneriz (@fig:jkbn-bernstein).

::: figure fig:jkbn-bernstein {fig=n23-jkbn-bernstein width=0.72}
$[0, 1]$ üzerinde $f(x) = |x - \frac12|$ fonksiyonu ve $n = 4$ (noktalı), $16$ (kesikli) ve $64$ (düz çizgi) için $B_n f$ Bernstein polinomları. Hepsi uçlarda $f$'ye değer ve hata $\frac12$'de en büyüktür. Oradaki değerleri $0.1875$, $0.0982$ ve $0.0497$'dir.
:::

En büyük hata $x = \frac12$'dedir ve orada $2^{-n-1} \binom{n}{n/2}$'dir (@exr:jkbn-convex).

| $n$ | $4$ | $16$ | $64$ | $256$ |
| --- | --- | --- | --- | --- |
| $\lVert B_n f - f \rVert$ | $0.1875$ | $0.0981903$ | $0.0496734$ | $0.0249096$ |

Hatayı yarıya indirmek için $n$'yi dört katına çıkarmalıyız. Demek ki hatanın büyüklüğü $n^{-1/2}$'dir. En iyi polinomlar daha iyidir: 16. dereceden en iyi polinomun $[0, 1]$ üzerindeki hatası $0.00873$'tür. Bu, $E_{16}(|x|)$'in yarısıdır, çünkü $[0, 1]$'in uzunluğu $[-1, 1]$'inkinin yarısıdır.

Tabloyu iki teorem açıklar. $\omega(f, \delta)$, $f$'nin [[modulus-of-continuity|süreklilik modülü]] olsun; yani $|x - y| \le \delta$ için $|f(x) - f(y)|$'nin en büyük değeri (@def:mcont-modulus).

::: theorem thm:jkbn-popoviciu (Popoviciu) {lean="none: Mathlib has the uniform convergence as bernsteinApproximation_uniform and no rate; the proof comes with the Lean file of the volume"}
$f \in C[0, 1]$ ve $n \ge 1$ olsun. O zaman her $x \in [0, 1]$ için $|B_n f(x) - f(x)| \le \frac32 \, \omega \big( f, n^{-1/2} \big)$'dir.
:::

::: proof
$\delta = n^{-1/2}$ ve $x, y \in [0, 1]$ olsun. $x$ ile $y$ arasındaki aralığı $m$ eşit parçaya böleriz; burada $m$, $m \ge 1$ ve $m \delta \ge |y - x|$ olan en küçük tam sayıdır. O zaman $m \le 1 + \sqrt n \, |y - x|$'tir ve $f$ her parçada en çok $\omega(f, \delta)$ kadar değişir. Demek ki $|f(y) - f(x)| \le (1 + \sqrt n \, |y - x|) \, \omega(f, \delta)$'dır. $y = \frac kn$ alır, $b_{n,k}(x) \ge 0$ ile çarpar ve toplarız. $\sum_k b_{n,k}(x) = 1$ olduğundan
$$ |B_n f(x) - f(x)| \le \Big( 1 + \sqrt n \sum_{k=0}^n \Big| \frac kn - x \Big| \, b_{n,k}(x) \Big) \, \omega(f, \delta) . $$
Cauchy-Schwarz eşitsizliği ve @lem:fs-bernstein-moments gereğince toplam en çok şudur:
$$ \Big( \sum_{k=0}^n \Big( \frac kn - x \Big)^2 b_{n,k}(x) \Big)^{1/2} = \Big( \frac{x (1 - x)}{n} \Big)^{1/2} \le \frac{1}{2 \sqrt n} . $$
:::

$|x - \frac12|$ için teorem $\frac32 n^{-1/2}$ sınırını verir; gerçek hata yaklaşık $0.4 \, n^{-1/2}$'dir. Daha pürüzsüz bir fonksiyon için sonuç daha iyidir, ama yalnızca bir yere kadar.

::: theorem thm:jkbn-voronovskaya (Voronovskaya) {lean="none: Mathlib has no asymptotic formula for Bernstein polynomials; the proof comes with the Lean file of the volume"}
$f$, $[0, 1]$ üzerinde sınırlı olsun ve bir $x \in [0, 1]$ noktasında $f''(x)$'in var olduğunu varsayalım. O zaman
$$ \lim_{n \to \infty} n \big( B_n f(x) - f(x) \big) = \frac{x (1 - x)}{2} f''(x) . $$
:::

::: proof
$X = x(1 - x)$ olsun. $x$, 0 ya da 1 ise $B_n f(x) = f(x)$'tir ve iki taraf da 0'dır. $0 < x < 1$ olsun.

*Momentler.* $\mu_m = \sum_k (k - nx)^m \, b_{n,k}(x)$ olsun. @lem:fs-bernstein-moments gereğince $\mu_0 = 1$, $\mu_1 = 0$ ve $\mu_2 = nX$'tir. $X \, b_{n,k}'(x) = (k - nx) \, b_{n,k}(x)$ olduğundan toplamın türevi $\mu_{m+1} = X (\mu_m' + n m \, \mu_{m-1})$ verir. Demek ki
$$ \mu_3 = nX (1 - 2x) , \qquad \mu_4 = 3 n^2 X^2 + nX (1 - 6X) \le n^2 , $$
çünkü $X \le \frac14$'tür.

*Taylor formülü.* $f''(x)$ var olduğundan @thm:taylor-peano şunu verir:
$$ f(y) = f(x) + f'(x) (y - x) + \tfrac12 f''(x) (y - x)^2 + r(y) (y - x)^2 , \qquad r(y) \to 0 \ \text{ şu durumda: } y \to x . $$
$r(x) = 0$ alırız. $r$ fonksiyonu $x$ yakınında küçüktür. $x$'ten uzakta ise sınırlıdır, çünkü $f$ sınırlıdır. Demek ki bir $R$ için $[0, 1]$ üzerinde $|r| \le R$'dir. $y = \frac kn$ alır, $b_{n,k}(x)$ ile çarpar ve toplarız:
$$ n \big( B_n f(x) - f(x) \big) = \frac X2 f''(x) + n \sum_{k=0}^n r \Big( \frac kn \Big) \Big( \frac kn - x \Big)^2 b_{n,k}(x) . $$

*Son toplam.* $\varepsilon > 0$ olsun ve $|y - x| \le \delta$ için $|r(y)| \le \varepsilon$ olan bir $\delta > 0$ seçin. $|\frac kn - x| \le \delta$ olan terimler en çok $\varepsilon n \cdot \frac{\mu_2}{n^2} \le \varepsilon$ verir. Öteki terimlerde $(\frac kn - x)^2 \le \delta^{-2} (\frac kn - x)^4$'tür. Demek ki bunlar en çok $n R \, \delta^{-2} \, \frac{\mu_4}{n^4} \le \frac{R}{n \delta^2}$ verir ve bu 0'a yakınsar.
:::

::: example ex:jkbn-voronovskaya ($\frac12$'de üstel fonksiyon)
Binom teoremi gereğince $f(x) = e^x$ için $B_n f(x) = (1 - x + x e^{1/n})^n$'dir. $n (B_n f(\frac12) - e^{1/2})$ sayıları $n = 10$ için $0.207297$, $n = 100$ için $0.206218$'dir. Limit $\frac18 \sqrt e = 0.206090$'dır.
:::

Demek ki $B_n f$'nin hatasının büyüklüğü, $x^2$ gibi bir polinom için bile $\frac1n$'dir. Hiçbir pürüzsüzlük daha fazlasını vermez.

## Ne soruyoruz

Bernstein polinomları bir yöntemdir. Şimdi neyin mümkün olduğunu genel olarak soruyoruz ve en iyi yaklaşımın $E_n(f)$ sayılarını kullanıyoruz.

1. *Doğrudan teoremler.* $f$'nin belirli bir pürüzsüzlüğü varsa $E_n(f)$ 0'a ne kadar hızlı yakınsamak zorundadır?
2. *Ters teoremler.* $E_n(f)$ 0'a belirli bir hızla yakınsıyorsa $f$ ne kadar pürüzsüz olmak zorundadır?

Periyodu $2\pi$ olan fonksiyonlar ve trigonometrik polinomlar için iki cevap birbirine tam olarak uyar. Doğrudan teoremler adlarını Jackson'dan [@jackson1912], ters teoremler Bernstein'dan alır. Pürüzsüzlüğün iyi ölçüleriyle başlıyoruz.

::: check chk:jkbn-opening
1. $|x - \frac12|$ için $B_n f$'nin hatası $n = 256$'da $0.0249$'dur. Yaklaşık hangi $n$, $0.001$ verir?
2. Voronovskaya teoreminde $x(1 - x)$ çarpanı vardır. Bu, uçların yakınındaki hata hakkında ne söyler?
:::
