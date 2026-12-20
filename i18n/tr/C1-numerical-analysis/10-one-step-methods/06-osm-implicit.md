---
title: Kapalı tek adımlı yöntemler
source: content/C1-numerical-analysis/10-one-step-methods/06-osm-implicit.md
source_hash: "76861c14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler yöntemi, eğimi adımın sol ucunda alır. Eğimi sağ uçta almak, $y_{n + 1}$'in eşitliğin iki yanında da göründüğü bir yöntem verir; o zaman her adımda bir denklem çözmek gerekir. Bu daha pahalıdır, ama bazı problemlerde hiçbir açık yöntemin kullanamayacağı kadar büyük adımlara izin verir.

## İki kapalı yöntem

::: definition def:osm-implicit-euler (Kapalı Euler yöntemi ve yamuk yöntemi)
Şu adımı yapan yönteme **kapalı Euler yöntemi** (implicit Euler method) denir:
$$ y_{n + 1} = y_n + h f(t_{n + 1}, y_{n + 1}) , $$ {#eq:osm-implicit-euler}
şu adımı yapan yönteme de **yamuk yöntemi** (trapezoidal method) denir:
$$ y_{n + 1} = y_n + \tfrac{1}{2} h \big( f(t_n, y_n) + f(t_{n + 1}, y_{n + 1}) \big) . $$ {#eq:osm-trapezoid}
İkisinde de $y_{n + 1}$, denklemin çözümü olarak tanımlanır.
:::

Kapalı Euler yöntemine geri Euler yöntemi de denir. Yamuk yöntemi, [[trapezoidal-rule|yamuk kuralını]] $\int_{t_n}^{t_{n + 1}} f(t, y(t)) \, dt$ integraline uygular. Heun yöntemi ise sağ taraftaki $y_{n + 1}$'in yerine bir Euler adımı koyan açık yöntemdir. İki yöntem de Runge-Kutta yöntemidir. Kapalı Euler yönteminde $s = 1$, $a_{11} = 1$, $b_1 = c_1 = 1$ olur. Yamuk yönteminde $c = (0, 1)$, $a_{21} = a_{22} = \frac{1}{2}$, $a_{11} = a_{12} = 0$ ve $b = (\frac{1}{2}, \frac{1}{2})$ olur.

Önce denklemlerin çözümü olduğunu gösterelim.

::: proposition prop:osm-implicit-solvable (Kapalı denklemin bir çözümü vardır)
$f$, $L$ sabitiyle @eq:osm-lipschitz Lipschitz koşulunu sağlasın, $\theta \in \{ \frac{1}{2}, 1 \}$ ve $g \in \mathbb{R}^{n}$ olsun. $\theta h L < 1$ ise
$$ z = y_n + h \theta f(t_{n + 1}, z) + g $$ {#eq:osm-stage-equation}
denkleminin $z \in \mathbb{R}^{n}$ içinde tek bir çözümü vardır ve $z^{(k + 1)} = y_n + h \theta f(t_{n + 1}, z^{(k)}) + g$ sabit nokta yinelemesi her başlangıçtan bu çözüme yakınsar; üstelik $\lvert z^{(k)} - z \rvert \le (\theta h L)^{k} \lvert z^{(0)} - z \rvert$ olur.
:::

::: proof
$G(z) = y_n + h \theta f(t_{n + 1}, z) + g$ dönüşümü $\lvert G(z) - G(w) \rvert \le \theta h L \lvert z - w \rvert$ eşitsizliğini sağlar. Yani $G$, tam bir uzay olan $\mathbb{R}^{n}$ üzerinde bir [[contraction|büzülme dönüşümüdür]]; bu yüzden tek sabit noktayı ve yakınsama hızını @prop:nle-contraction-rn verir.
:::

$\theta = 1$ ve $g = 0$ için bu denklem kapalı Euler adımını, $\theta = \frac{1}{2}$ ve $g = \frac{1}{2} h f(t_n, y_n)$ için yamuk adımını verir.

::: theorem thm:osm-trapezoid-order (Kapalı yöntemlerin mertebeleri)
$f$, @eq:osm-lipschitz koşulunu sağlasın ve $hL \le \frac{1}{2}$ olsun. Çözümün ikinci türevi sınırlıysa kapalı Euler yönteminin mertebesi 1'dir. Üçüncü türevi sınırlıysa yamuk yönteminin mertebesi 2'dir.
:::

::: proof
$w$, yamuk yönteminin $y(t_n)$ noktasından attığı bir adımın sonucu olsun; yani $\tau_{n + 1} = y(t_{n + 1}) - w$ olur. Yamuk kuralının $\int_{t_n}^{t_{n + 1}} y'$ için hatasını her bileşene uygularsak şunu elde ederiz:
$$ y(t_{n + 1}) = y(t_n) + \tfrac{1}{2} h \big( f(t_n, y(t_n)) + f(t_{n + 1}, y(t_{n + 1})) \big) + \delta , \qquad \lvert \delta \rvert \le \tfrac{1}{12} h^{3} \max \lvert y''' \rvert . $$
$w$ için yazılan denklemi bundan çıkaralım: $\tau_{n + 1} = \frac{1}{2} h \big( f(t_{n + 1}, y(t_{n + 1})) - f(t_{n + 1}, w) \big) + \delta$. Böylece $\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h L \lvert \tau_{n + 1} \rvert + \lvert \delta \rvert$ olur. $\frac{1}{2} h L \le \frac{1}{4}$ ile $\lvert \tau_{n + 1} \rvert \le \frac{4}{3} \lvert \delta \rvert = O(h^{3})$ buluruz. Kapalı Euler yönteminde aynı akıl yürütme, hatası en çok $\frac{1}{2} h^{2} \max \lvert y'' \rvert$ olan sağ uç dikdörtgen kuralıyla yapılır ve $\lvert \tau_{n + 1} \rvert \le 2 \cdot \frac{1}{2} h^{2} \max \lvert y'' \rvert$ çıkar.
:::

Artım fonksiyonları da Lipschitz'tir: kapalı Euler yöntemi için $\Lambda = L / (1 - hL)$ olur (@exr:osm-implicit-newton). Bu yüzden @thm:osm-convergence uygulanabilir ve global hatalar $O(h)$ ile $O(h^{2})$ olur; bu mertebeler @fig:osm-order-check içindeki resimde ölçülmüştü. @sec:osm-long-time kısmında göreceğimiz gibi, osilatörde yamuk yöntemi enerjiyi tam olarak korur.

## Sabit nokta yinelemesi mi, Newton yöntemi mi

@prop:osm-implicit-solvable, denklemi sabit nokta yinelemesiyle çözmeyi akla getirir. Her yineleme $f$'nin bir kez değerlendirilmesini gerektirir ve hatayı $\theta h L$ çarpanıyla küçültür. Bu, $hL$ küçükken işe yarar. Ama o zaman bir açık yöntem de aynı işi görür ve kapalı yöntemin bir üstünlüğü kalmaz. Kapalı yöntemler $hL$ büyükken kazandırır, o zaman da sabit nokta yinelemesi ıraksar.

[[newton-method-systems|Newton yöntemi]] (@def:nle-newton-system) $hL < 1$ koşulunu istemez. $G(z) = z - y_n - h \theta f(t_{n + 1}, z) - g$ için Jacobi matrisi $I - h \theta J$ olur. Burada $J = \partial f / \partial y$ ifadesi $(t_{n + 1}, z)$ noktasında alınır. Her yineleme şunu çözer:
$$ (I - h \theta J) \, d = -G(z^{(k)}) , \qquad z^{(k + 1)} = z^{(k)} + d . $$ {#eq:osm-newton}
Yinelemeye $z^{(0)} = y_n$ ile başlanır. @thm:nle-newton-system gereğince yineleme, çözüme yeterince yaklaştıktan sonra karesel yakınsar; doğruluk için yeterince küçük bir adım da $y_n$'yi çözüme yakın kılar. $f$, $y$ cinsinden afin ise tek yineleme kesin çözümü verir. Program, düzeltme yuvarlama düzeyine inince durur:

```go file=examples/C1/ode/ode.go region=newton
fz := f(t+h, z)
r := make([]float64, n) // the residual r = z - y - h theta f(t + h, z) - g
for i := range r {
    r[i] = -(z[i] - y[i] - h*theta*fz[i] - g[i])
}
J := jac(t+h, z)
M := make([][]float64, n) // M = I - h theta J
for i := range M {
    M[i] = make([]float64, n)
    for j := range M[i] {
        M[i][j] = -h * theta * J[i][j]
    }
    M[i][i]++
}
d := solve(M, r)
for i := range z {
    z[i] += d[i]
}
```

```go file=examples/C1/ode/ode.go region=implicit-euler
zero := make([]float64, len(y))
z, _ := newton(f, jac, t, y, zero, h, 1) // z = y + h f(t + h, z)
return z
```

```go file=examples/C1/ode/ode.go region=trapezoid
g := f(t, y)
for i := range g {
    g[i] *= h / 2 // the known half of the step
}
z, _ := newton(f, jac, t, y, g, h, 0.5) // z = y + h/2 f(t, y) + h/2 f(t + h, z)
return z
```

Her yinelemede Jacobi matrisi ve bir doğrusal sistem çözümü gerekir. Bölüm 7'ye göre dolu bir matris için bu $O(n^{3})$ flop tutar. Bu yüzden programlar $J$'yi ve LU çarpanlarını birkaç yineleme ve birkaç adım boyunca saklar; Bölüm 12 bunu ele alır.

## İlk katı problem

Şu problemi ele alalım:
$$ y' = -50 \, (y - \cos t) , \qquad y(0) = 0 . $$ {#eq:osm-stiff-example}
Çözüm, yaklaşık $1/50$ kadar bir sürede $\cos t$'ye yakın bir eğriye çekilir. Sonra yavaş değişir, bu yüzden aralığın büyük bölümünde $0.1$ ya da daha büyük bir adım yeterince doğru olur. Burada $L = 50$'dir. Açık Euler yönteminde, $t_n$ anında $d_n$ kadar farklı olan iki çözüm, bir adım sonra $(1 - 50h) \, d_n$ kadar farklı olur. $h > 0.04$ ise $\lvert 1 - 50h \rvert > 1$ olur ve her küçük hata her adımda bu çarpanla büyür.

@fig:osm-implicit içindeki (a) resmi bunu gösterir. $h = 0.03$ ile çarpan $-0.5$'tir: açık çözüm hedefi aşar, salınır ve sonra $\cos t$'yi izler. $h = 0.042$ ile çarpan $-1.1$'dir: $0, 2.1, -0.21, 2.33, \dots$ değerleri $\cos t$ çevresinde büyüyen bir genlikle salınır ve $\lvert y_n \rvert$ yaklaşık $t = 1.47$ civarında 10'u geçer. Kapalı Euler yönteminde çarpan $1/(1 + 50h)$'dir ve her $h > 0$ için 1'den küçüktür. (b) resmi, $h = 0.1$ ve $h = 0.3$ ile kapalı Euler çözümlerini gösterir. İlk adım $y_1 = 5 \cos(0.1)/6 = 0.829$ ve $y_1 = 15 \cos(0.3)/16 = 0.896$ verir, sonra iki çalıştırma da $\cos t$'yi izler.

::: figure fig:osm-implicit {fig=c1-osm-implicit width=0.95}
Çözümleri $\cos t$ eğrisine (gri) yaklaşan $y' = -50 (y - \cos t)$, $y(0) = 0$ denklemi. (a) $h = 0.03$ ile Euler yöntemi (vurgu rengi) salınır ve durulur. $h = 0.042$ ile Euler yöntemi (siyah) büyüyen bir genlikle salınır. (b) $h = 0.1$ ve $h = 0.3$ ile kapalı Euler yöntemi: ikisi de çözümü izler ve hata $h$ ile birlikte küçülür.
:::

Sabit nokta yinelemesi aynı problemde başarısız olur. $h = 0.1$ ile $hL = 5$ olur ve Go programının testleri, yinelemenin 30 adımda $10^{10}$'u aştığını bulur. $h = 0.01$ ile $hL = 0.5$ olur ve yineleme yakınsar, ama o zaman bu adımla açık Euler yöntemi de kararlıdır. $f$, $y$ cinsinden afin olduğundan Newton yöntemi @eq:osm-stiff-example denkleminin her adımını tek yinelemede çözer.

Açık yöntemlerin kararlılığının doğruluktan çok daha küçük bir adım istediği böyle bir probleme katı problem denir. Büyük Lipschitz sabiti, çözümün hızlı değişmesinden değil, hızlı bir sönümden gelir. Bölüm 12 bunu kesinleştirir ve hangi yöntemlerin her adım uzunluğu için kararlı kaldığını gösterir.

::: check chk:osm-implicit
1. $y' = -y$, $y(0) = 1$ için $h = 0.5$ ile bir kapalı Euler adımı ve bir yamuk adımı yapın. Sonuçları $e^{-0.5}$ ile karşılaştırın.
2. $y' = -1000 y$ için kapalı Euler adımının sabit nokta yinelemesi hangi $h$ değerlerinde yakınsar?
3. $y' = A y$ için kapalı Euler adımında Newton yöntemi neden tek yinelemede yakınsar?
:::
