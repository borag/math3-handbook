---
title: Sabit nokta yinelemesi
source: content/C1-numerical-analysis/02-nonlinear-equations/02-nle-fixed-point.md
source_hash: "dc3410ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x = \cos x$ denkleminin tek bir kökü vardır: $p = 0.7390851332151607$. $x_0 = 1$ noktasından başlayan $x_{n + 1} = \cos x_n$ yinelemesi, çift duyarlıkta $p$'ye ulaşmak için 87 adım ister. $N(x) = x - (x - \cos x)/(1 + \sin x)$ dönüşümünün yinelemesi ise üç adım sonra $p$'ye $3 \cdot 10^{-5}$'ten daha yakındır. Bu kısım farkı, dönüşümün $p$ noktasındaki türevleriyle açıklar ve yavaş yinelemeyi hızlandırır.

## Bir sabit nokta yinelemesinin mertebesi

$g$, bir aralığı kendi içine dönüştürsün. @thm:contraction-fixed-point gereğince bir [[contraction|büzülme dönüşümünün]] tek bir $p = g(p)$ [[fixed-point|sabit noktası]] vardır ve $x_{n + 1} = g(x_n)$ bu noktaya yakınsar. @cor:num-local-fixed-point gereğince, $0 < \lvert g'(p) \rvert < 1$ olduğunda yakınsama doğrusaldır ve $e_{n + 1}/e_n \to g'(p)$ olur. $g = \cos$ için oran $-\sin p = -0.6736$'dır, bu yüzden hatalar her adımda işaret değiştirir. @fig:nle-cobweb-orders içindeki sol örümcek ağı bunu gösterir. Sonraki tanım, doğrusal ile karesel arasındaki hızları adlandırır.

::: figure fig:nle-cobweb-orders {fig=c1-nle-cobweb-orders width=0.9}
$x = \cos x$ için örümcek ağları. Sol: $x_0 = 1$ noktasından $g = \cos$, $g'(p) = -0.6736$; ağ içe doğru spiral çizer. Sağ: $x_0 = 0$ noktasından Newton dönüşümü $N$; $N$, $p$ noktasında düzdür, bu yüzden üçüncü noktanın $p$'ye uzaklığı $2.8 \cdot 10^{-5}$'ten azdır.
:::

::: definition def:nle-superlinear (Süperlineer yakınsama)
$x_n \to p$ olsun ve $e_n = x_n - p \ne 0$ olsun. $e_{n + 1}/e_n \to 0$ ise dizi **süperlineer yakınsama** (superlinear convergence) gösterir. $q \ge 1$ ve
$$ \lim_{n \to \infty} \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^q} = \lambda \quad \text{ve} \quad 0 < \lambda < \infty , $$ {#eq:nle-aec}
ise $\lambda$, $q$ mertebesinin **asimptotik hata sabiti**dir (asymptotic error constant); $q = 1$ için $\lambda < 1$ isteriz.
:::

::: lean def:nle-superlinear
:::

Bu anlamda $q > 1$ mertebesi süperlineer yakınsama verir. $\lambda$ sabiti büyük $n$ için kazanılan basamakları belirler. @def:order-of-convergence içindeki $C$ sınırı ise tüm $n \ge N$ için geçerlidir. Bir karşı örnek: $e_n = 1/n!$ süperlineer yakınsar, ama her $q > 1$ için $\lvert e_{n + 1} \rvert / \lvert e_n \rvert^q \to \infty$ olur, bu yüzden 1'in üstündeki hiçbir mertebenin sonlu bir sabiti yoktur.

::: theorem thm:nle-fixed-point-order (Bir sabit nokta yinelemesinin mertebesi) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a limit of the error ratios, and it is long"}
$q \ge 2$ olsun, $g$ bir $p$ sabit noktası yakınında $q$ kez sürekli türevlenebilir olsun ve şu koşul sağlansın:
$$ g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p) . $$
O zaman $p$'ye yakın $x_0$ için yineleme $p$'ye yakınsar ve her $n$ için $e_n \ne 0$ ise
$$ \frac{e_{n + 1}}{e_n^q} \to \frac{g^{(q)}(p)}{q!} . $$ {#eq:nle-fp-order}
:::

::: proof
$g'(p) = 0$ olduğundan @cor:num-local-fixed-point, $p$ çevresinde yinelemenin yakınsadığı bir aralık verir. Lagrange kalanlı Taylor teoremi, $x_n$ ile $p$ arasında bir $\xi_n$ verir:
$$ e_{n + 1} = g(x_n) - g(p) = \frac{g^{(q)}(\xi_n)}{q!} e_n^q , $$
çünkü 1'den $q - 1$'e kadar mertebedeki terimler sıfırdır. $\xi_n \to p$ ve $g^{(q)}$ sürekli olduğundan oran @eq:nle-fp-order değerine yakınsar.
:::

$N(x) = x - f(x)/f'(x)$ Newton dönüşümü için bölüm kuralı $N'(x) = f(x) f''(x)/f'(x)^2$ verir. Bu yüzden basit bir kökte $N'(p) = 0$ olur: en az 2. mertebe. `FixedPoint` Go fonksiyonu, yinelemeyi $x = \cos x$ için çalıştırır. Aşağıdaki çıktısının ilk satırı adımları, son hatayı ve $e_{n + 1}/e_n$ oranını verir.

## Aitken yöntemi

$e_{n + 1} = C e_n$ tam olarak sağlanıyorsa $x_n = p + c C^n$ olur ve üç terim $p$'yi belirler. $\Delta x_n = x_{n + 1} - x_n$ ve $\Delta^2 x_n = x_{n + 2} - 2 x_{n + 1} + x_n$ ile **Aitken Δ² yöntemi** (Aitken's Δ² process), $x_n$ yerine şunu koyar:
$$ \hat{x}_n = x_n - \frac{(\Delta x_n)^2}{\Delta^2 x_n} . $$ {#eq:nle-aitken}
$x_n = p + c C^n$ için $\Delta x_n = c C^n (C - 1)$ ve $\Delta^2 x_n = c C^n (C - 1)^2$ bulunur, dolayısıyla $\hat{x}_n = p$ olur.

::: proposition prop:nle-aitken (Aitken yöntemi hızlandırır)
$e_{n + 1} = (C + \delta_n) e_n$ olsun; $\lvert C \rvert < 1$, $\delta_n \to 0$ ve $e_n \ne 0$ olsun. O zaman $\hat{x}_n$ büyük $n$ için tanımlıdır ve $(\hat{x}_n - p)/e_n \to 0$ olur.
:::

::: proof
$\Delta x_n = (C - 1 + \delta_n) e_n$ ve
$$ \Delta^2 x_n = e_n \bigl( (C + \delta_{n + 1})(C + \delta_n) - 2 (C + \delta_n) + 1 \bigr) = e_n \bigl( (C - 1)^2 + \varepsilon_n \bigr) $$
elde edilir; burada $\varepsilon_n \to 0$'dır. $C \ne 1$ olduğundan büyük $n$ için $\Delta^2 x_n \ne 0$ olur ve
$$ \frac{\hat{x}_n - p}{e_n} = 1 - \frac{(C - 1 + \delta_n)^2}{(C - 1)^2 + \varepsilon_n} \to 1 - 1 = 0 . $$
:::

::: lean prop:nle-aitken
:::

Go'da, $\Delta x_n$ ve $\Delta^2 x_n$ için `d1` ve `d2` ile:

```go file=examples/C1/roots/fixed.go region=aitken
d1 := x[n+1] - x[n]
d2 := x[n+2] - 2*x[n+1] + x[n]
if d2 == 0 {
    return y
}
y = append(y, x[n]-d1*d1/d2)
```

## Steffensen yöntemi

Aitken yöntemi bitmiş bir diziye bakar. **Steffensen yöntemi** (Steffensen's method) ise yinelemeyi her Aitken değerinden yeniden başlatır: $x_n$ noktasından $y = g(x_n)$ ve $z = g(y)$ hesaplar ve şunu alır:
$$ x_{n + 1} = S(x_n) , \qquad S(x) = x - \frac{(g(x) - x)^2}{g(g(x)) - 2 g(x) + x} . $$ {#eq:nle-steffensen}

```go file=examples/C1/roots/fixed.go region=steffensen
x := xs[n]
y := g(x)
z := g(y)
d := z - 2*y + x
if d == 0 {
    return xs
}
xn := x - (y-x)*(y-x)/d
```

::: theorem thm:nle-steffensen (Steffensen yönteminin mertebesi 2'dir) {lean="none: the proof needs Taylor's theorem with a remainder for g at two points and a limit as x tends to p, and it is long"}
$g$, bir $p$ sabit noktası yakınında iki kez sürekli türevlenebilir olsun ve $\lambda = g'(p) \ne 1$ olsun. O zaman $p$'ye yakın $x \ne p$ için @eq:nle-steffensen paydası 0 değildir ve
$$ \frac{S(x) - p}{(x - p)^2} \to \frac{\lambda \, g''(p)}{2 (\lambda - 1)} \qquad (x \to p) . $$
:::

::: proof
$h = x - p$, $a = g(x) - p$ ve $b = g(g(x)) - p$ koyun. Kısa bir hesap şunu verir:
$$ S(x) - p = \frac{h b - a^2}{b - 2a + h} . $$
$c = g''(p)/2$ ile Taylor teoremi $a = \lambda h + c h^2 + o(h^2)$ ve $b = \lambda a + c a^2 + o(a^2) = \lambda^2 h + c (\lambda + \lambda^2) h^2 + o(h^2)$ verir. Böylece $h b - a^2 = c \lambda (\lambda - 1) h^3 + o(h^3)$ ve $b - 2a + h = (\lambda - 1)^2 h + o(h)$ olur; bu, küçük $h \ne 0$ için 0 değildir. Bölün.
:::

Teorem yalnızca $g'(p) \ne 1$ ister, bu yüzden Steffensen yöntemi, $\lvert g'(p) \rvert > 1$ olan iten bir sabit nokta yakınında da yakınsar. Her adım $g$'nin iki değerine mal olur ve türev gerektirmez. $g = \cos$ için sabit $-0.1487$'dir ve $g$'nin 2, 4 ve 6 değeri hesaplandıktan sonraki hatalar $-1.1 \cdot 10^{-2}$, $-1.8 \cdot 10^{-5}$ ve $-4.9 \cdot 10^{-11}$'dir. Go örneği önce $x_n$ ve $\hat{x}_n$ hatalarını, sonra Steffensen yönteminin hatalarını yazdırır:

```text
87 steps, error -3.3e-16, rate -0.6736, -sin p = -0.6736
n =  0: x_n  2.61e-01  Aitken -1.11e-02
n =  5: x_n -3.77e-02  Aitken -2.09e-04
n = 10: x_n  5.15e-03  Aitken -3.96e-06
n = 20: x_n  9.93e-05  Aitken -1.47e-09
 2.6e-01 -1.1e-02 -1.8e-05 -4.9e-11 0.0e+00
```

@fig:nle-aitken içindeki resim üç diziyi $g$ değerlerinin sayısına göre çizer.

::: figure fig:nle-aitken {fig=c1-nle-aitken width=0.85}
$x = \cos x$ için hatalar, $\cos$ değerlerinin sayısına göre: sabit nokta yinelemesi (sürekli çizgi), Aitken değerleri (kesikli çizgi) ve Steffensen yöntemi (noktalı çizgi). $n = 20$ için Aitken hatası, $x_{20}$ hatasının $1.5 \cdot 10^{-5}$ katıdır. Steffensen yöntemi $p$'ye 8 değerden sonra ulaşır.
:::

::: pitfall pit:nle-aitken-noise
@eq:nle-aitken ifadesini yakınsamış bir dizinin terimlerine uygulamayın. O zaman $\Delta^2 x_n$ yuvarlama hatalarının farkıdır ve $\hat{x}_n$, $p$'den uzak olabilir; Go kodu $\Delta^2 x_n = 0$ olduğunda döner.
:::

::: check chk:nle-fixed-point
1. $x^2 = 2$ denkleminin sabit nokta biçimi $x = 2/x$'tir. $g'(\sqrt{2})$ değerini bulun ve $x_0 = 1$ noktasından başlayan yinelemeyi açıklayın.
2. @eq:nle-aitken ifadesini $1, 1/2, 1/4$ dizisine uygulayın.
3. Steffensen yöntemi neden türev gerektirmez, oysa mertebesi Newton yönteminin mertebesidir?
:::
