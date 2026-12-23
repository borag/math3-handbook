---
title: "Değişen bir hız vektörü"
source: content/N9-partial-differential-equations/02-transport-characteristics/02-pfo-flow.md
source_hash: "58dedc82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nehir ortada hızlı, kıyılarında yavaş akar. Hız vektörü yere bağlı olsun: $b \colon \mathbb{R}^n \to \mathbb{R}^n$, $C^1$ sınıfından bir [[vector-field]]dır ve şu denklem geçerlidir:
$$ u_t + b(x) \cdot \nabla u = 0 . $$ {#eq:pfo-transport}
Akıntıdaki bir parçacık $x' = b(x)$'in bir çözümü boyunca hareket eder. Zincir kuralı şunu verir:
$$ \frac{d}{dt} u(x(t), t) = u_t + b(x(t)) \cdot \nabla u = 0 , $$
dolayısıyla $u$ yine her parçacığın yolu boyunca sabittir.

::: definition def:pfo-characteristic (Karakteristik eğri)
$\mathbb{R}^n \times \mathbb{R}$'de $x'(t) = b(x(t))$ olan bir $t \mapsto (x(t), t)$ eğrisine @eq:pfo-transport denkleminin bir **karakteristik eğri**si (characteristic curve) denir. Birinci mertebeden bir denklemi böyle eğriler boyunca bir adi diferansiyel denklemle çözmeye **karakteristikler yöntemi** (method of characteristics) denir.
:::

::: lean def:pfo-characteristic
:::

$\varphi_t$, $b$'nin [[ode-flow|akışı]] olsun; böylece $\varphi_t(\xi)$, $\xi$'den başlayan parçacığın $t$ anındaki yeridir.

::: theorem thm:pfo-transport (Bir akışla taşıma) {lean="none: Mathlib has no transport along the flow of a time-dependent vector field with the Jacobian of the flow"}
$b \colon \mathbb{R}^n \to \mathbb{R}^n$, $C^1$ sınıfından olsun ve $x' = b(x)$'in her maksimal çözümünün bütün $t \in \mathbb{R}$ için var olduğunu varsayın. $g \in C^1(\mathbb{R}^n)$ olsun. O zaman @eq:pfo-transport denkleminin, $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından ve $u(x, 0) = g(x)$ olan tek bir $u$ çözümü vardır; bu çözüm şudur:
$$ u(x, t) = g\big( \varphi_{-t}(x) \big) . $$ {#eq:pfo-flow-solution}
:::

::: proof
Teklik. $u$ bir çözüm ve $\xi \in \mathbb{R}^n$ olsun. $s \mapsto (\varphi_s(\xi), s)$ eğrisi karakteristiktir, dolayısıyla $u(\varphi_s(\xi), s)$, $s \ge 0$'a bağlı değildir ve şu elde edilir:
$$ u(\varphi_t(\xi), t) = g(\xi) \qquad (t \ge 0) . $$ {#eq:pfo-along}
@thm:exu-flow gereğince $\varphi_t$, $\mathbb{R}^n$'nin, tersi $\varphi_{-t}$ olan bir birebir örten dönüşümüdür. @eq:pfo-flow-solution formülünü elde etmek için $\xi = \varphi_{-t}(x)$ koyun.

Varlık. $k = 1$ ile @cor:dep-ck gereğince $(t, \xi) \mapsto \varphi_t(\xi)$ dönüşümü $\mathbb{R} \times \mathbb{R}^n$ üzerinde $C^1$ sınıfındandır. Demek ki @eq:pfo-flow-solution formülünün $u$ fonksiyonu $C^1$ sınıfındandır ve $u(x, 0) = g(x)$'tir. $\varphi_{-t}(\varphi_t(\xi)) = \xi$ olduğundan @eq:pfo-along eşitliğini sağlar. @eq:pfo-along eşitliğinin $t$'ye göre türevini alın:
$$ u_t(\varphi_t(\xi), t) + b(\varphi_t(\xi)) \cdot \nabla u(\varphi_t(\xi), t) = 0 . $$
Her $(x, t)$, $(\varphi_t(\xi), t)$ biçimindedir, dolayısıyla @eq:pfo-transport her noktada sağlanır.
:::

Akış üzerindeki varsayım, $A$ ve $B$ sabitleriyle $\lVert b(x) \rVert \le A + B \lVert x \rVert$ olduğunda (@prop:exu-linear-growth), dolayısıyla özel olarak $b$ sınırlı olduğunda sağlanır. Hız vektörü zamana da bağlıysa, $\varphi_t$'nin yerine $x' = b(x, t)$'nin çözüm dönüşümü konarak aynı ispat işler (@cor:dep-ck bu durumu kapsar).

Yöntemin iki yanını karşılaştırın. $x' = b(x)$ adi denklemi doğrusal olmayabilir ve çözmesi zor olabilir, oysa @eq:pfo-transport $u$'ya göre doğrusaldır. Bir akış, taşıma denklemini bütün $g$ başlangıç değerleri için birden çözer.

::: example ex:pfo-shear (Kaymalı dönme)
$n = 2$ ve $\omega(r) = \frac{2}{1 + r^2}$ ile $b(x) = \omega(|x|) (-x_2, x_1)$ olsun. $x \cdot b(x) = 0$ olduğundan bir parçacık kendi $|x| = r$ çemberi üzerinde kalır ve $\omega(r)$ açısal hızıyla döner. Demek ki $\varphi_t$, $r$ yarıçaplı çemberin $\omega(r) t$ açısı kadar dönmesidir. Alan $C^1$ sınıfındandır ve $\lVert b(x) \rVert \le 2 \lVert x \rVert$'tir, dolayısıyla @thm:pfo-transport uygulanır. Kutupsal koordinatlarda, $g = g(r, \theta)$ ile çözüm $u = g(r, \theta - \omega(r) t)$'dir. Merkeze yakın parçacıklar dıştakilerden daha hızlı döner. @fig:pfo-flow içindeki resim, düz bir parçacık sırasının nasıl bir spirale dönüştüğünü gösteriyor.
:::

::: figure fig:pfo-flow {fig=n9-pfo-flow width=0.95}
@ex:pfo-shear örneğinin akışı, $0$, $1$ ve $3$ zamanlarında. $(0, 0)$'dan $(3, 0)$'a uzanan doğru parçası üzerindeki bir parçacık sırası bir spirale dönüşür. Her parçacık kendi çemberi üzerinde kalır ve içtekiler daha hızlı döner.
:::

Durağan bir $b(x) \cdot \nabla u = 0$ denkleminde zaman yoktur, ama yöntem aynıdır: $u$, $x' = b(x)$'in çözümleri boyunca sabittir. O zaman $\mathbb{R}^n$'deki bu eğrilere de karakteristik eğriler denir.

::: example ex:pfo-rotation (Dönme)
Düzlemde $xu_y - yu_x = 0$'ı ele alın. Hız vektörü $(-y, x)$'tir ve yolları $(r \cos s, r \sin s)$'dir. Demek ki $u$ orijin merkezli her çember üzerinde sabittir ve düzlemdeki her $C^1$ çözüm, $f(r) = u(r, 0)$ ile $u(x, y) = f(\sqrt{x^2 + y^2})$ biçimindedir. $x = r \ge 0$, $y = 0$ yarı doğrusu üzerindeki $f(r)$ değerleri önceden verilebilir, çünkü her çember onunla bir kez buluşur. Bir $C^1$ çözüm için $f$, $f'(0) = 0$ olmak üzere $C^1$ sınıfından olmalıdır, çünkü $u$ orijinde türevlenebilirdir ve $u(-r, 0) = u(r, 0)$'dır. Bütün $x$ ekseni üzerindeki değerler ise önceden verilemez: bir çember eksenle iki noktada buluşur ve $u(-r, 0) = u(r, 0)$ zorunludur.
:::

::: pitfall pit:pfo-global (Sonsuzdan gelen bir akış)
Doğru üzerinde $u(x, 0) = 0$ ile $u_t + x^2 u_x = 0$ olsun. $x^2$ alanı pürüzsüzdür, ama @ex:exu-flow-quadratic örneğindeki gibi çözümleri sonlu zamanda patlar. Şu fonksiyon
$$ u(x, t) = \begin{cases} \big( t + \tfrac1x \big)^2 & \text{eğer } x < 0 \text{ ve } t + \tfrac1x > 0 , \\ 0 & \text{aksi hâlde} \end{cases} $$
$\mathbb{R} \times [0, \infty)$ üzerinde $C^1$ sınıfından ikinci bir çözümdür. Gerçekten, $t + \frac1x$, $x < 0$ olan karakteristik eğriler boyunca sabittir. Ayrıca $s \mapsto \max(s, 0)^2$, $C^1$ sınıfındandır ve her $(0, t)$ noktasının yakınında $u = 0$'dır. $x < -\frac1t$ olan noktalardan geçen eğriler hiçbir zaman $t = 0$'dan gelmez: geriye doğru izlendiklerinde, daha önce $-\infty$'a giderler. Başlangıç değerleri onlar hakkında hiçbir şey söylemez.
:::

@alg:pfo-characteristics, @eq:pfo-flow-solution formülünü bir hesaba dönüştürür. Parçacığı $(x, t)$'den geriye, $0$ anına kadar, N4'ün klasik Runge-Kutta yöntemiyle (@prop:dep-rk4-order) izler ve orada $g$'yi okur.

::: algorithm alg:pfo-characteristics (Bir noktadaki çözüm)
1. girdi: $b$ alanı, $g$ başlangıç değeri, bir $x$ noktası, bir $t > 0$ zamanı ve bir $N$ adım sayısı
2. $s = -t/N$ ve $y = x$ olsun
3. $N$ kez yineleyin: $k_1 = b(y)$, $k_2 = b(y + \frac s2 k_1)$, $k_3 = b(y + \frac s2 k_2)$ ve $k_4 = b(y + sk_3)$ değerlerini hesaplayın ve $y = y + \frac s6 (k_1 + 2k_2 + 2k_3 + k_4)$ olsun
4. $g(y)$ değerini döndürün
:::

```go file=examples/N9/transport/transport.go region=characteristics
y := append([]float64(nil), x...)
s := -t / float64(steps)
for k := 0; k < steps; k++ {
    k1 := b(y)
    k2 := b(along(y, s/2, k1))
    k3 := b(along(y, s/2, k2))
    k4 := b(along(y, s, k3))
    for i := range y {
        y[i] += s / 6 * (k1[i] + 2*k2[i] + 2*k3[i] + k4[i])
    }
}
return g(y)
```

$u_t + xu_x = 0$ için kesin çözüm $g(xe^{-t})$'dir. $g(x) = e^{-x^2}$, $(2, 1)$ noktası ve $N = 10$ adımla program $10^{-6}$'nın altında bir hata verir; $20$ adımla hata yaklaşık on altıda birine iner. Izgara gerekmez ve bir noktadaki değerin bedeli bir eğridir.

::: check chk:pfo-flow
1. $u(x, y, 0) = g(x, y)$ ile, $u(x, y, t)$ için $u_t + u_x + 2yu_y = 0$'ı çözün.
2. Düzlemde $2u_x + 3u_y = 0$'ın bütün $C^1$ çözümlerini bulun.
3. @ex:pfo-shear örneğinde bir parçacık $t = \pi$ anında $(1, 0)$'dadır. $t = 0$'dan beri ne kadarlık bir açı dönmüştür? $g(x) = x_1$ için $u(1, 0, \pi)$'yi hesaplayın.
:::
