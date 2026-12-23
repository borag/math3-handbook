---
title: Newton yöntemi
source: content/C1-numerical-analysis/02-nonlinear-equations/03-nle-newton.md
source_hash: "cf6d74c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[newton-method|Newton yöntemi]] $x_{n + 1} = x_n - f(x_n)/f'(x_n)$, @def:newton-iteration içindeki tanımla $x^3 - 2x - 5$ üzerinde $x_0 = 3$ noktasından başlayınca $p$'ye altı adımda ulaşır. Go örneği $n$, $x_n$, $e_n$ ve $e_{n + 1}/e_n^2$ değerlerini, ardından aşağıdaki ikinci bir örneğin çıktısını yazdırır:

```text
0 3  9.05e-01 0.3238
1 2.3599999999999999  2.65e-01 0.4633
2 2.1271967801588163  3.26e-02 0.5485
3 2.095136036933634  5.85e-04 0.5627
4 2.0945516738242675  1.92e-07 0.5645
 3.0e-04 6.8e-08 3.3e-15 -2.2e-16
```

Oranlar $f''(p)/(2 f'(p)) = 6p/(2(3p^2 - 2)) = 0.5630$ değerine yakınsar. Sonra $x_5$ için hata $2.1 \cdot 10^{-14}$ olur ve $x_6 = p$ bulunur. Go içindeki adım:

```go file=examples/C1/roots/newton.go region=newton
x := xs[n]
dx := f(x) / df(x)
xs = append(xs, x-dx)
if math.Abs(dx) <= tol || math.IsNaN(dx) {
    break
}
```

## Yerel teorem

@thm:newton-quadratic hataları $K e_n^2$ ile sınırlar. Sonraki teorem hatanın kesin ifadesini ve limitini verir.

::: theorem thm:nle-newton-local (Newton yönteminin yerel yakınsaması) {lean="none: the proof needs Taylor's theorem with a remainder at each step and an induction that keeps the points in the interval, and it is long"}
$f$, $I = [p - r, p + r]$ üzerinde iki kez sürekli türevlenebilir olsun. $f(p) = 0$ olsun, $I$ üzerinde $\lvert f' \rvert \ge m > 0$ ve $\lvert f'' \rvert \le M$ olsun ve $K = M/(2m)$ alın.

1. $x_n \in I$ ise, $x_n$ ile $p$ arasındaki bir $\xi_n$ için $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(x_n)} e_n^2$ olur.
2. $x_0 \in I$ ve $K \lvert e_0 \rvert < 1$ ise bütün $x_n$ noktaları $I$ içinde kalır, $\lvert e_{n + 1} \rvert \le K e_n^2$ olur ve $x_n \to p$ olur.
3. Ayrıca her $n$ için $e_n \ne 0$ ise $e_{n + 1}/e_n^2 \to f''(p)/(2 f'(p))$ olur.
:::

::: proof
1. $x_n$ noktasında Taylor teoremi $0 = f(p) = f(x_n) - f'(x_n) e_n + \tfrac12 f''(\xi_n) e_n^2$ eşitliğini verir. $f'(x_n)$'e bölün ve $x_{n + 1} = x_n - f(x_n)/f'(x_n)$ eşitliğini kullanın.
2. 1\. madde $\lvert e_{n + 1} \rvert \le K e_n^2 = (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert$ sonucunu verir. Bu yüzden $x_{n + 1} \in I$ ve $K \lvert e_{n + 1} \rvert < K \lvert e_n \rvert$ olur. Tümevarımla $K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} \to 0$ bulunur.
3. $\xi_n \to p$ ve $x_n \to p$ olur, $f''$ ve $f'$ ise süreklidir.
:::

$x^3 - 2x - 5$ ve $r = 0.5$ için $m = f'(p - r) = 5.628$, $M = f''(p + r) = 15.57$ ve $K = 1.383$ bulunur. O zaman $K r = 0.69 < 1$ olur, yani $[1.59, 2.59]$ aralığındaki her $x_0$ işe yarar. $x_0 = 3$ başlangıcı bu aralığın dışındadır ve onu sonraki önerme kapsar.

::: proposition prop:nle-newton-convex (Monoton yakınsaklık) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a monotone limit, and it is long"}
$f$, $[a, b]$ üzerinde iki kez türevlenebilir olsun ve bir $p$ köküne sahip olsun. $[a, b]$ üzerinde $f'$ hiçbir noktada sıfır olmasın ve $f''$ işaret değiştirmesin ($\ge 0$ ya da $\le 0$ olsun). $f' f'' \ge 0$ ise Newton yöntemi her $x_0 \in [p, b]$ için $p$'ye monoton olarak yakınsar; $f' f'' \le 0$ ise her $x_0 \in [a, p]$ için yakınsar.
:::

::: proof
$f' > 0$ ve $f'' \ge 0$ için bu, @prop:num-newton-convex ile aynıdır. Newton yöntemi $-f$ için $f$ ile aynı noktaları verir ve $-f$, $f'$ ile $f''$ işaretlerini değiştirir. $[-b, -a]$ üzerinde $\tilde{f}(x) = f(-x)$ için noktalar $-x_n$ olur ve $f'$ işaret değiştirirken $f''$ değiştirmez. Bu iki değişiklik diğer üç durumu ilk duruma indirger.
:::

$[2, 3]$ üzerinde $x^3 - 2x - 5$ için iki türev de pozitiftir, bu yüzden $x_0 = 3$ yukarıdan yakınsar. Bir karşı örnek: $f(x) = x^3 - 2x + 2$ için $x_0 = 0$ noktasından $x_1 = 1$ ve $x_2 = 0$ bulunur, yani hiç yakınsamayan bir döngü oluşur. Burada $f''$, 0'da işaret değiştirir.

## Bölme ve karekökler

$f(x) = 1/x - a$ için Newton yöntemi, bölme içermeyen $x_{n + 1} = x_n (2 - a x_n)$ adımını verir. $r_n = 1 - a x_n$ artığı $r_{n + 1} = r_n^2$ eşitliğini sağlar. $f(y) = 1/y^2 - a$ için adım $y_{n + 1} = y_n (3 - a y_n^2)/2$ olur ve $r_n = 1 - a y_n^2$ için $r_{n + 1} = (3 r_n^2 + r_n^3)/4$ olur. Sonra $\sqrt{a} = a \cdot (1/\sqrt{a})$ bulunur. $a = 2$ için $y_0 = 0.7$ noktasından başlarsak $r_0 = 0.02$ olur. Çıktının son satırı $r_1$, $r_2$, $r_3$ ve $r_4$ değerlerini gösterir ve bunlar üç adımda yuvarlama düzeyine ulaşır.

## Çekim havzaları

Newton yönteminin bir köke yakınsadığı başlangıç noktalarının kümesine o kökün çekim havzası denir. Karmaşık düzlemde havzalar karmaşık biçimler alabilir. @fig:nle-newton-basins içindeki resim bunu $z^3 = 1$ için gösterir.

::: figure fig:nle-newton-basins {fig=c1-nle-newton-basins width=0.6}
$z \leftarrow z - (z^3 - 1)/(3 z^2)$ Newton yöntemi için 1'in üç küpkökünün havzaları, her kök için bir renk tonu. Resim, $120^\circ$ dönme simetrisine sahiptir. İki havzanın buluştuğu her çizginin yakınında, her ölçekte üç ton da görünür.
:::

## Katlı kökler

$m \ge 2$ katlı bir kökte $f'(p) = 0$ olur ve @thm:nle-newton-local uygulanmaz.

::: proposition prop:nle-multiple-root (Katlı kökte Newton yöntemi)
$f(x) = (x - p)^m h(x)$ olsun; burada $m \ge 2$, $h$ sürekli türevlenebilir ve $h(p) \ne 0$ olsun. O zaman Newton dönüşümü $N$ için $(N(x) - p)/(x - p) \to (m - 1)/m$ olur, yani yakınsama doğrusaldır. Değiştirilmiş $N_m(x) = x - m f(x)/f'(x)$ dönüşümü şunu sağlar:
$$ \frac{N_m(x) - p}{(x - p)^2} \to \frac{h'(p)}{m h(p)} \qquad (x \to p) . $$
:::

::: proof
$e = x - p$ alın. O zaman $f'(x) = e^{m - 1} (m h + e h')$ olur, dolayısıyla $f/f' = e h/(m h + e h')$ bulunur. Buradan
$$ N(x) - p = e \Bigl( 1 - \frac{h}{m h + e h'} \Bigr) , \qquad N_m(x) - p = \frac{e^2 h'}{m h + e h'} , $$
çıkar; $h$ ve $h'$ değerleri $x$ noktasındadır. Sonra $x \to p$ alın.
:::

::: lean prop:nle-multiple-root
:::

$x_0 = 2$ noktasından başlayarak $x^4 - x^3 - 3x^2 + 5x - 2$ olarak saklanan $f(x) = (x - 1)^3 (x + 2)$ fonksiyonunu alın. Düz yöntemin hataları her adımda $2/3$ katına iner. Değiştirilmiş yöntemin hataları ise $h'(1)/(3 h(1)) = 1/9$ olduğundan $e_{n + 1} \approx e_n^2/9$ eşitliğini sağlar. Go örneği düz yöntemin $n = 10$ ve $30$ için hatalarını, $e_{20}/e_{19}$ oranını ve değiştirilmiş yöntemin hatalarını yazdırır:

```text
plain: 2.0e-02 5.9e-06 rate 0.6667
 7.7e-02 6.4e-04 4.5e-08 4.5e-08
```

İki çalıştırma da 1'e ulaşmaz. Kökün yakınında $f(x) \approx 3 e^3$ olur. Horner algoritmasının yuvarlama hataları ise @thm:flp-horner-backward gereğince $u \sum \lvert a_i \rvert = 12u$ mertebesindedir. Bu yüzden $\lvert e \rvert \lesssim (4u)^{1/3} = 7.6 \cdot 10^{-6}$ olduğunda hesaplanan $f$ gürültüden ibarettir. $m$ katlı bir kök ancak yaklaşık $u^{1/m}$ duyarlıkla bulunur; @fig:nle-multiple-root içindeki resme bakın.

::: figure fig:nle-multiple-root {fig=c1-nle-multiple-root width=0.85}
$x_0 = 2$ noktasından $(x - 1)^3 (x + 2)$ fonksiyonunun üç katlı kökünde Newton yöntemi. Düz yöntemin hataları (noktalar) her adımda $2/3$ katına iner ve $f$'nin 0 hesaplandığı $4.4 \cdot 10^{-6}$ değerinde durur. Değiştirilmiş adımlar üç adımda $4.5 \cdot 10^{-8}$ değerine ulaşır. Kesikli çizgi $(4u)^{1/3}$ değeridir.
:::

::: pitfall pit:nle-newton-unsafe
Newton yöntemini bir kök aralığı ya da adım sayısı sınırı olmadan çalıştırmayın. $f'$'nin bir sıfırı sonraki noktayı çok uzağa gönderir ve bir döngü hiç bitmez.
:::

::: check chk:nle-newton
1. $x_0 = 2$ noktasından $x^2 - 2$ için iki Newton adımı yapın.
2. Bölme adımı için $1 - a x_{n + 1} = (1 - a x_n)^2$ olduğunu gösterin.
3. Newton yöntemi çift katlı bir kökte hangi yakınsama oranına sahiptir ve 2. mertebeyi nasıl geri kazanırsınız?
:::
