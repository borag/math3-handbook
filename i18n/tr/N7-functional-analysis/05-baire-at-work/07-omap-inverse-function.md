---
title: "Ters fonksiyon teoremi"
source: content/N7-functional-analysis/05-baire-at-work/07-omap-inverse-function.md
source_hash: "c397cf6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3'ün ters fonksiyon teoremi, tersinir olan, yani sınırlı bir tersi bulunan birebir örten bir $D f(a)$ türevi ister. N3'ün notları, birebir örtenliğin yeteceği sözünü vermişti. Örneklerde $D f(a) h = k$ doğrusal denklemini çözmek çoğu zaman kolay, çözümü sınırlamak ise zordur.

::: corollary cor:omap-inverse-function (Birebir örten türevle ters fonksiyon teoremi)
$X$ ve $Y$ Banach uzayları, $U \subseteq X$ açık, $f \colon U \to Y$ bir $C^1$ dönüşüm ve $a \in U$ olsun. $D f(a)$, $X$'ten $Y$ üzerine birebir örten bir dönüşüm ise $f$'nin $a$ noktasında bir $C^1$ yerel tersi vardır (@def:bder-local-inverse).
:::

::: proof
$D f(a)$, Banach uzayları arasında sınırlı ve birebir örten bir dönüşümdür, dolayısıyla tersi @thm:omap-bounded-inverse gereğince sınırlıdır. Demek ki $D f(a)$ tersinirdir ve @thm:bder-inverse-function uygulanır.
:::

::: lean cor:omap-inverse-function
:::

Aynı biçimde Newton yöntemi (@thm:bder-newton), $f$'nin, $D f(p)$'nin birebir örten ve $D f$'nin Lipschitz olduğu bir $p$ sıfırının yakınında yakınsar.

## Doğrusal olmayan bir Volterra denklemi

$X = C[0, 1]$, maksimum normuyla verilsin ve $(V f)(x) = \int_0^x f$, yani @def:bop-volterra tanımındaki Volterra operatörünün sürekli fonksiyonlar üzerindeki hâli olsun. O zaman $\lVert V f \rVert_\infty \le \lVert f \rVert_\infty$ olur. Şu denklemi çözüyoruz:
$$ u + V(u^2) = g , \qquad \text{yani} \qquad u(x) + \int_0^x u(t)^2 \, dt = g(x) , $$ {#eq:omap-volterra-equation}
burada $g \in C[0, 1]$ verilmiştir. $F(u) = u + V(u^2)$ olsun. O zaman $F(a + h) - F(a) = h + 2 V(a h) + V(h^2)$ ve $\lVert V(h^2) \rVert_\infty \le \lVert h \rVert_\infty^2$ olur. Demek ki $F$ türevlenebilirdir ve türevi şudur:
$$ D F(a) h = h + 2 V(a h) , $$
ve $\lVert D F(a) - D F(b) \rVert \le 2 \lVert a - b \rVert_\infty$ olur. Demek ki $F$ bir $C^1$ dönüşümdür ve $D F$ Lipschitz'dir.

$D F(a)$'nın birebir örten olduğunu göstermek için $k \in C[0, 1]$ olsun ve $h + 2 V(a h) = k$ olan bir $h$ arayın. $w = V(a h)$ olsun. O zaman $h = k - 2 w$ olur ve $w$, $w(0) = 0$ koşuluyla $w' = a h = a (k - 2 w)$ doğrusal diferansiyel denklemini çözer. $A = V a$ ile bunun tek çözümü şudur:
$$ w(x) = \int_0^x e^{-2 (A(x) - A(t))} \, a(t) \, k(t) \, dt . $$
Tersine, bu $w$ bir $C^1$ fonksiyondur ve $w(0) = 0$ ve $w' = a (k - 2 w)$ olur, dolayısıyla $h = k - 2 w$ süreklidir ve $V(a h) = w$ ve $h + 2 V(a h) = k$ olur. $k = 0$ ise aynı denklem $w = 0$ ve $h = 0$ verir. Demek ki $D F(a)$ her $a \in C[0, 1]$ için birebir örtendir. Tersini sınırlamamız gerekmedi. @cor:omap-inverse-function gereğince, her $a$ ve $F(a)$'ya yakın her $g$ için @eq:omap-volterra-equation denkleminin $a$'ya yakın tek bir $u$ çözümü vardır ve $u$, $g$'ye $C^1$ biçimde bağlıdır.

## Teorem yereldir

Sonuç her noktada $F$'nin bir yerel tersini verir ve yine de $F$ örten değildir. $g(x) = -3 x$ olsun ve $u \in C[0, 1]$, @eq:omap-volterra-equation denklemini çözsün. O zaman $u = g - V(u^2)$ bir $C^1$ fonksiyondur ve $u(0) = 0$ ve $u' = -3 - u^2$ olur. $v = \arctan(u / \sqrt3)$ fonksiyonu için $v(0) = 0$ ve şu olur:
$$ v' = \frac{\sqrt3 \, u'}{3 + u^2} = -\sqrt3 , $$
dolayısıyla $v(x) = -\sqrt3 \, x$ ve $u(x) = -\sqrt3 \tan(\sqrt3 \, x)$'tir. Ama $|v| < \frac{\pi}{2}$ ve $\sqrt3 > \frac{\pi}{2}$'dir, dolayısıyla $v(1)$, $-\sqrt3$ olamaz. Demek ki sürekli bir çözüm yoktur ve $g$, $F$'nin görüntü kümesinde değildir. Diferansiyel denklemin çözümü $x = \pi / (2 \sqrt3) \approx 0.907$'de $-\infty$'a ıraksar. $C[0, 1]$'in her noktasının, $F$'nin açık bir küme üzerine birebir gönderdiği bir komşuluğu vardır, ama bu açık kümeler $C[0, 1]$'i örtmez. $c > 0$ olmak üzere $g(x) = -c x$ için aynı akıl yürütme, ancak ve ancak $\sqrt{c} < \frac{\pi}{2}$, yani $c < \pi^2 / 4 \approx 2.47$ ise bir çözüm olduğunu gösterir. @fig:omap-blowup içindeki resim $c = 1, 2, 3$ için çözümleri gösteriyor.

::: figure fig:omap-blowup {fig=n7-omap-blowup width=0.6}
$u(0) = 0$ koşuluyla $u' = -c - u^2$'nin $u(x) = -\sqrt{c} \tan(\sqrt{c} \, x)$ çözümleri. $c = 1$ ve $c = 2$ için $[0, 1]$ üzerinde süreklidirler ve $u + V(u^2) = -c x$'i çözerler. $c = 3$ için çözüm, $x = \pi / (2 \sqrt3)$'teki kesikli doğruya varmadan $-\infty$'a ıraksar.
:::

Sonuç, komşulukların ne kadar büyük olduğunu söylemez. $a = 0$ yakınında doğrudan bir akıl yürütme bir büyüklük verir. Orada $F(0) = 0$ ve $D F(0) = I$'dır ve denklem, $\Phi(u) = g - V(u^2)$ olmak üzere $u = \Phi(u)$'dur. $\lVert g \rVert_\infty < \frac14$ ve $R = 2 \lVert g \rVert_\infty$ olsun ve $\bar B$, $0$ merkezli ve $R$ yarıçaplı kapalı yuvar olsun. $u, w \in \bar B$ için şunlar geçerlidir:
$$ \lVert \Phi(u) \rVert_\infty \le \lVert g \rVert_\infty + R^2 \le R , \qquad \lVert \Phi(u) - \Phi(w) \rVert_\infty \le \lVert u + w \rVert_\infty \lVert u - w \rVert_\infty \le 2 R \lVert u - w \rVert_\infty , $$
ve $2 R < 1$'dir. $\bar B$ yuvarı tamdır, dolayısıyla @thm:cmap-banach gereğince denklemin $\bar B$ içinde tek bir çözümü vardır. Yukarıdaki $g(x) = -3 x$ fonksiyonunun normu $3$'tür ve bu yuvarın çok dışındadır.

## Newton yöntemi

$u_k$'den bir Newton adımı $D F(u_k)(u_{k+1} - u_k) = g - F(u_k)$ denklemini çözer. İki tarafa $u_k + 2 V(u_k^2)$ eklemek ve $V(u_k^2)$ terimini sola taşımak şu doğrusal Volterra denklemini verir:
$$ u_{k+1} + V(2 u_k u_{k+1} - u_k^2) = g . $$
Bir ızgara üzerinde yamuk kuralı bunu soldan sağa tek bir geçişe dönüştürür. $x_i$'deki denklem yalnızca $x_0, \dots, x_i$'deki değerleri içerir. Demek ki her ızgara adımı, tek bilinmeyenli bir doğrusal denklem çözer; katsayısı $1 + \tau \, a(x_i)$'dir ve $\tau \lVert a \rVert_\infty < 1$ iken bu $0$ değildir.

::: algorithm alg:omap-newton (Volterra denklemi için Newton yöntemi)
1. girdi: $g$, ızgara adımlarının $m$ sayısı ve Newton adımlarının sayısı
2. $\tau = 1/m$, $x_i = i \tau$ ve $u_0 = 0$ olsun
3. her Newton adımı için $a = u_k$ olsun ve ızgara noktalarında $v = u_{k+1}$'i hesaplayın:
4. | $v(x_0) = g(0)$ olsun
5. | $i = 1, \dots, m$ için $\int_0^{x_i} (2 a v - a^2)$ yerine yamuk toplamını koyun ve doğrusal denklemi $v(x_i)$ için çözün
6. $u_0, u_1, \ldots$ yinelemelerini döndürün
:::

```go file=examples/N7/baire/baire.go region=newton
tau := 1 / float64(m)
a := make([]float64, m+1) // u_0 = 0
iterates := [][]float64{a}
for k := 0; k < steps; k++ {
    u := make([]float64, m+1)
    u[0] = g(0)
    sum := 0.0 // the trapezoid sum of 2 a u - a^2 up to the last point
    for i := 1; i <= m; i++ {
        f0 := 2*a[i-1]*u[i-1] - a[i-1]*a[i-1]
        sum += tau / 2 * f0
        // u_i + sum + (tau/2)(2 a_i u_i - a_i^2) = g(x_i)
        u[i] = (g(float64(i)*tau) - sum + tau/2*a[i]*a[i]) / (1 + tau*a[i])
        sum += tau / 2 * (2*a[i]*u[i] - a[i]*a[i])
    }
    iterates = append(iterates, u)
    a = u
}
return iterates
```

$g(x) = x/2$ için denklem $u(0) = 0$ ve $u' = \frac12 - u^2$ olduğunu söyler. Çözümü $u(x) = \tanh(x/\sqrt2)/\sqrt2$'dir. İlk adım $u_1 = g$ verir. $m = 16000$ ile $k = 0, 1, 2, 3$ için $\lVert u_k - u \rVert_\infty$ hataları $0.4305$, $0.0695$, $6.66 \cdot 10^{-4}$ ve $3.07 \cdot 10^{-8}$'dir. @thm:bder-newton teoreminin öngördüğü gibi, ızgaranın hatası baskın gelene kadar doğru basamakların sayısı her adımda yaklaşık iki katına çıkar. @fig:omap-newton içindeki resim yinelemeleri ve hataları gösteriyor.

::: figure fig:omap-newton {fig=n7-omap-newton width=0.95}
$u + V(u^2) = x/2$ için Newton yöntemi. Solda: ilk yineleme $u_1 = x/2$ ve $u(x) = \tanh(x/\sqrt2)/\sqrt2$ çözümü. Sağda: logaritmik ölçekte $\lVert u_k - u \rVert_\infty$ hataları karesel olarak azalır.
:::

::: check chk:omap-inverse-function
1. $C[0, 1]$ üzerinde $G(u) = u + V(u^3)$ için $D G(a)$'yı bulun.
2. Sabit $a = c$ için $h + 2 c V h = k$ denklemini, $w$ için verilen formülle, $h$ için çözün.
3. @cor:omap-inverse-function sonucunun ispatı, $Y$'nin tam olduğunu nerede kullanır?
:::
