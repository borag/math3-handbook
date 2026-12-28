---
title: Newton yöntemi
source: content/N1-calculus/13-numerical/04-num-newton.md
source_hash: "a87909df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Newton yöntemi türevi kullanır. Türevlenebilir bir $f$ fonksiyonunun grafiği, $x_n$ noktasının yakınında teğet doğrusuna (@def:tangent-line) yakındır:
$$ y = f(x_n) + f'(x_n)(x - x_n) , $$
ve $f'(x_n) \ne 0$ olduğunda teğet doğru eksenle tek bir noktada kesişir. Bu nokta, @fig:num-newton-tangents ile gösterildiği gibi, bir sonraki yaklaşımdır.

::: definition def:newton-iteration (Newton yöntemi)
$f$ bir aralıkta türevlenebilir olsun. $f(x) = 0$ için **Newton yöntemi** (Newton's method) bir $x_0$ noktasından başlar ve $f'(x_n) \ne 0$ olduğu sürece şunu tanımlar:
$$ x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} , \qquad n = 0, 1, 2, \ldots $$ {#eq:num-newton}
Bu, $N(x) = x - f(x)/f'(x)$ fonksiyonunun sabit nokta yinelemesidir.
:::

::: lean def:newton-iteration
:::

::: figure fig:num-newton-tangents {fig=n1-newton-tangents width=1.0}
$f(x) = x^3 - x - 1$ için $x_0 = 2$ noktasından başlayan Newton yöntemi. Her panelde $(x_n, f(x_n))$ noktasındaki teğet doğru eksenle $x_{n+1}$ noktasında kesişir: $x_1 = 1.5455$, $x_2 = 1.3596$, $x_3 = 1.3258$. Her panel bir öncekini yakınlaştırır.
:::

$x_0 = 1.5$ noktasından başlayınca bu kısmın programı $n$, $x_n$ ve $\lvert x_n - p \rvert$ değerlerini yazdırır:

```text
0  1.5000000000000000  1.8e-01
1  1.3478260869565217  2.3e-02
2  1.3252003989509069  4.8e-04
3  1.3247181739990537  2.2e-07
4  1.3247179572447898  4.4e-14
5  1.3247179572447461  0.0e+00
```

Doğru basamak sayısı her adımda yaklaşık iki katına çıkar. Bu, karesel yakınsamadır (@def:order-of-convergence). İkiye bölme yöntemi, 5. adımın sonucuna ulaşmak için 52 adım ister.

::: example ex:num-heron-newton (Heron yinelemesi Newton yöntemidir)
$c > 0$ olmak üzere $f(x) = x^2 - c$ için @eq:num-newton şu hâli alır:
$$ x_{n+1} = x_n - \frac{x_n^2 - c}{2 x_n} = \frac12 \Bigl( x_n + \frac{c}{x_n} \Bigr) , $$
bu da Bölüm 3'teki Heron yinelemesidir (@alg:cpl-heron).
:::

İki katına çıkmayı Taylor teoremi açıklar: $x_n$ noktasındaki teğet doğru, grafiği $p$ noktasında $(x_n - p)^2$ büyüklüğünde bir miktarla ıskalar.

::: theorem thm:newton-quadratic (Newton yönteminin karesel yakınsaması)
$f$, $I = [p - r, p + r]$ aralığında iki kez türevlenebilir olsun ve $f(p) = 0$ olsun. $m > 0$ ve $M_2$ şu eşitsizlikleri sağlayan sabitler olsun:
$$ \lvert f'(x) \rvert \ge m \quad\text{ve}\quad \lvert f''(x) \rvert \le M_2 \qquad \text{şu değerlerin her biri için: } x \in I . $$
$K = M_2/(2m)$ alın. $x_0 \in I$ ve $K \lvert x_0 - p \rvert < 1$ ise bütün Newton yinelemeleri $I$ içinde kalır, $p$'ye yakınsar ve hataları $e_n = x_n - p$ şunları sağlar:
$$ \lvert e_{n+1} \rvert \le K e_n^2 \qquad\text{ve}\qquad K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} . $$ {#eq:num-newton-quadratic}
:::

::: proof
$x_n \in I$ ve $K \lvert e_n \rvert < 1$ olsun. $x_n$ noktasında 1. mertebeden Lagrange kalanlı Taylor teoremi (@thm:taylor-lagrange), $x_n$ ile $p$ arasında bir $\xi$ için şunu verir:
$$ 0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + \frac{f''(\xi)}{2} (p - x_n)^2 . $$
0'a eşit olmayan $f'(x_n)$ ile bölün ve @eq:num-newton formülünü kullanın:
$$ x_{n+1} - p = x_n - \frac{f(x_n)}{f'(x_n)} - p = \frac{f''(\xi)}{2 f'(x_n)} (x_n - p)^2 . $$ {#eq:num-newton-error}
$\xi$ ve $x_n$ noktaları $I$ içinde olduğundan $\lvert e_{n+1} \rvert \le K e_n^2$ elde edilir. Sonra $\lvert e_{n+1} \rvert \le (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert \le r$ olur, yani $x_{n+1} \in I$ ve $K \lvert e_{n+1} \rvert \le (K \lvert e_n \rvert)^2 < 1$ olur. Tümevarımla bütün yinelemeler $I$ içindedir ve $K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n}$ sağlanır. $K \lvert e_0 \rvert < 1$ olduğundan sağ taraf 0'a yakınsar, dolayısıyla $x_n \to p$ olur.
:::

::: lean thm:newton-quadratic
:::

$f(x) = x^3 - x - 1$ için $r = 0.12$ alın; böylece $I \subseteq [1.2, 1.45]$ olur. Bu aralıkta $f'(x) = 3x^2 - 1 \ge 3.32 = m$ ve $f''(x) = 6x \le 8.7 = M_2$ olduğundan $K = 8.7/6.64 \approx 1.31$ bulunur. $x_0 = 1.4$ için $\lvert e_0 \rvert = 0.0753$ ve $K \lvert e_0 \rvert = 0.0986 < 1$ olur. Teorem $\lvert e_2 \rvert \le 7.2 \cdot 10^{-5}$ ve $\lvert e_3 \rvert \le 6.8 \cdot 10^{-9}$ sınırlarını vaat eder; hesaplanan hatalar $2.1 \cdot 10^{-5}$ ve $4.2 \cdot 10^{-10}$'dur. @eq:num-newton-error formülüne göre $e_{n+1}/e_n^2 \to f''(p)/(2 f'(p)) \approx 0.932$ olur.

Teorem yereldir: $p$'ye yeterince yakın bir başlangıcın nasıl bulunacağını söylemez. Dışbükey artan bir fonksiyonda kökün sağındaki her başlangıç işe yarar.

::: proposition prop:num-newton-convex (Dışbükey artan bir fonksiyon için Newton yöntemi)
$f$, $[a, b]$ aralığında iki kez türevlenebilir olsun ve burada $f' > 0$ ve $f'' \ge 0$ olsun. $p \in [a, b]$ ve $f(p) = 0$ olsun. O zaman her $x_0 \in [p, b]$ için Newton yinelemeleri azalır ve $p$'ye yakınsar.
:::

::: proof
$x_n \in [p, b]$ olsun. O zaman $f(x_n) \ge f(p) = 0$ ve $f'(x_n) > 0$ olduğundan $x_{n+1} \le x_n$ olur. @thm:taylor-lagrange gereğince $p$ ile $x_n$ arasında bir $\xi$ için $0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + f''(\xi)(p - x_n)^2/2 \ge f(x_n) + f'(x_n)(p - x_n)$ olur. $f'(x_n)$ ile bölünce $p - x_n + f(x_n)/f'(x_n) \le 0$ bulunur, yani $x_{n+1} \ge p$. Demek ki yinelemeler azalır ve $[p, b]$ içinde kalır. @thm:monotone-convergence gereğince bir $q \in [p, b]$ limitleri vardır. $f$ ve $f'$ sürekli olduğundan, $x_{n+1} = x_n - f(x_n)/f'(x_n)$ üzerine uygulanan @cor:cont-sequential, $q = q - f(q)/f'(q)$ verir, yani $f(q) = 0$. $f$ kesin artan olduğundan $q = p$ olur.
:::

::: lean prop:num-newton-convex
:::

$[1, 2]$ aralığındaki $x^3 - x - 1$ için $f'(x) \ge 2$ ve $f''(x) = 6x > 0$ olduğundan $[p, 2]$ içindeki her başlangıç işe yarar. Sonraki önerme, programın durdurma kuralını verir.

::: proposition prop:num-newton-stop (Son adım hatayı sınırlar)
@thm:newton-quadratic teoreminin varsayımları altında, $K \lvert e_n \rvert \le \tfrac12$ ise
$$ \lvert x_n - p \rvert \le 2 \lvert x_{n+1} - x_n \rvert \qquad\text{ve}\qquad \lvert x_{n+1} - p \rvert \le 4 K \lvert x_{n+1} - x_n \rvert^2 . $$
:::

::: proof
Üçgen eşitsizliği ve @eq:num-newton-quadratic gereğince $\lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_{n+1} \rvert \le \lvert x_{n+1} - x_n \rvert + (K \lvert e_n \rvert) \lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_n \rvert/2$ olur. Bu, ilk sınırı verir. İkincisi $\lvert e_{n+1} \rvert \le K e_n^2$ eşitsizliğinden çıkar.
:::

::: lean prop:num-newton-stop
:::

::: algorithm alg:newton (Newton yöntemi)
1. girdi: $f$ ve $f'$, bir $x$ başlangıç değeri, bir $\tau > 0$ toleransı ve bir $N$ adım sınırı
2. $n = 1, 2, \ldots, N$ için:
3. | $f'(x) = 0$ ise yatay bir teğet olduğunu bildirin ve durun
4. | $y = x - f(x)/f'(x)$ ve $s = \lvert y - x \rvert$ olsun
5. | $x = y$ olsun
6. | $s \le \tau$ ise $x$ değerini döndürün
7. $N$ sınırına ulaşıldığını bildirin
:::

::: lean alg:newton
:::

Go sürümü, bir adım sonlu bir sayı olmayan bir değer verdiğinde de durur.

```go file=examples/N1/newton/newton.go region=newton
x = x0
for n = 1; n <= maxSteps; n++ {
    d := df(x)
    if d == 0 {
        return x, n, ErrFlat
    }
    next := x - f(x)/d
    if math.IsNaN(next) || math.IsInf(next, 0) {
        return x, n, ErrNoConvergence
    }
    step := math.Abs(next - x)
    x = next
    if step <= tol {
        return x, n, nil
    }
}
```

Köke uzakken Newton yöntemi, @fig:num-newton-failures ile gösterildiği gibi, başarısız olabilir. (a) durumunda yineleme, $-1.769$ kökünden uzakta 0 ile 1'i sonsuza kadar tekrarlar. (c) durumunda küpkök fonksiyonu $N(x) = -2x$ verir, bu yüzden her adım, $f'$ türevinin tanımlı olmadığı 0 köküne olan uzaklığı iki katına çıkarır.

::: figure fig:num-newton-failures {fig=n1-newton-failures width=0.9}
Newton yönteminin üç başarısızlığı. (a) Bir çevrim: $x^3 - 2x + 2$ için adımlar 0'dan 1'e ve tekrar 0'a gider. (b) Neredeyse yatay bir teğet: $x^3 - x - 1$ için $0.5$ noktasından atılan adım $-5$ noktasına düşer. (c) Kaçış: küpkök fonksiyonu için $1, -2, 4$ yinelemeleri 0 kökünden uzaklaşır.
:::

Katlı bir kök yöntemi yavaşlatır. $f(x) = (x - 1)^2$ için $f'(1) = 0$ ve $N(x) = x - (x - 1)/2 = (x + 1)/2$ olur. $x_0 = 2$ noktasından yinelemeler $2, 1.5, 1.25, 1.125$ olur: hata her adımda yarıya iner. Bu, oranı $\tfrac12$ olan doğrusal yakınsamadır ve ikiye bölme yönteminden daha iyi değildir.

::: pitfall pit:num-newton-local (Newton yöntemi yereldir)
@thm:newton-quadratic teoremi, karesel yakınsamayı yalnızca basit bir köke yakın bir başlangıçtan vaat eder. Herhangi bir başlangıçtan yöntem çevrim yapabilir, çok uzağa sıçrayabilir ya da başka bir kök bulabilir. Güvenli bir plan, varsayımlar sağlanana kadar ikiye bölme yöntemini kullanmak, son basamaklar için Newton yöntemine geçmektir.
:::

::: check chk:num-newton
1. $f(x) = x^2 - 5$ için Newton yöntemini yazın ve $x_0 = 2$ noktasından $x_1$ ile $x_2$ değerlerini kesir olarak hesaplayın.
2. Bir Newton yinelemesinde $K = 2$ ve $\lvert e_0 \rvert = 0.1$ olsun. $\lvert e_3 \rvert$ için bir sınır bulun.
3. $f(x) = x^2 + 1$ için Newton yöntemi $x_0 = 1$ noktasından başlayınca ne yapar?
:::
