---
title: Kiriş yöntemi
source: content/C1-numerical-analysis/02-nonlinear-equations/04-nle-secant.md
source_hash: "56abb1ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Newton yöntemi $f'$ ister. Çoğu zaman $f'$ için bir formül yoktur ya da $f'$'nün hesabı $f$'ninkinden pahalıdır. Son iki noktadan geçen doğrunun eğimi $f'$'nün yerini alır ve yöntem hızının büyük kısmını korur.

::: definition def:nle-secant (Kiriş yöntemi)
$x_0 \ne x_1$ olan iki başlangıç noktasından yola çıkan **kiriş yöntemi** (secant method)
$$ x_{n + 1} = x_n - f(x_n) \frac{x_n - x_{n - 1}}{f(x_n) - f(x_{n - 1})} \qquad (n \ge 1) , $$ {#eq:nle-secant}
adımını alır. Bu, $f(x_n) \ne f(x_{n - 1})$ olduğu sürece $(x_{n - 1}, f(x_{n - 1}))$ ve $(x_n, f(x_n))$ noktalarından geçen doğrunun sıfırıdır.
:::

::: lean def:nle-secant
:::

```go file=examples/C1/roots/newton.go region=secant
if f1 == f0 {
    break
}
dx := f1 * (xs[n] - xs[n-1]) / (f1 - f0)
xs = append(xs, xs[n]-dx)
if math.Abs(dx) <= tol {
    break
}
f0, f1 = f1, f(xs[n+1])
```

Bir karşı örnek: regula falsi de bir kirişin sıfırını alır, ama son iki noktadan değil, bir kök aralığının uçlarından geçen kirişin sıfırını alır. Bu, kök aralığını korur ama hızı kaybettirir. @prop:nle-regula-falsi-linear bunu gösterir. Kiriş yöntemi kök aralığı tutmaz.

$x^3 - 2x - 5$ için $x_0 = 3$ ve $x_1 = 2$ ile başlayınca Go örneği $n$, $x_n$, $e_n$ ve $e_{n + 1}/(e_n e_{n - 1})$ değerlerini yazdırır:

```text
1 2 -9.46e-02 0.4173
2 2.0588235294117645 -3.57e-02 0.5942
3 2.0965586368192448  2.01e-03 0.5707
4 2.0945105535565185 -4.09e-05 0.5625
5 2.0945514353309673 -4.62e-08 0.5631
```

Sonra $x_6$'nın hatası $1.1 \cdot 10^{-12}$ olur ve $x_7 = p$ bulunur. Oranlar, Newton yönteminin $C = f''(p)/(2 f'(p)) = 0.5630$ sabitine yakınsar.

## Kiriş yönteminin mertebesi

::: theorem thm:nle-secant-order (Kiriş yönteminin mertebesi φ'dir) {lean="none: the proof needs the error formula of linear interpolation at each step and an induction with the Fibonacci numbers, and it is long"}
$f$, $I = [p - r, p + r]$ üzerinde iki kez sürekli türevlenebilir olsun. $f(p) = 0$ olsun ve $I$ üzerinde $\lvert f' \rvert \ge m > 0$ ve $\lvert f'' \rvert \le M$ olsun. $K = M/(2m)$ alalım.

1. $x_{n - 1} \ne x_n$ noktaları $I$ içindeyse, bazı $\xi_n, \eta_n \in I$ için $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(\eta_n)} e_n e_{n - 1}$ olur.
2. $x_0, x_1 \in I$ ise ve $\delta = K \max(\lvert e_0 \rvert, \lvert e_1 \rvert) < 1$ ise, bütün noktalar $I$ içindedir ve $K \lvert e_n \rvert \le \delta^{F_n}$ olur. Burada $F_0 = F_1 = 1$ ve $F_{n + 1} = F_n + F_{n - 1}$'dir.
:::

::: proof
1. $L$, iki noktadan geçen doğru olsun. Ortalama değer teoremine göre eğimi $f'(\eta_n)$'dir ve $L(x_{n + 1}) = 0$'dır. $x_{n - 1}, x_n$'den farklı bir $x \in I$ seçelim ve $c$'yi, $\varphi(t) = f(t) - L(t) - c (t - x_n)(t - x_{n - 1})$ fonksiyonu $t = x$'te sıfır olacak biçimde seçelim. O zaman $\varphi$'nin üç sıfırı vardır. Rolle teoremine göre bazı $\xi \in I$ için $\varphi''(\xi) = f''(\xi) - 2c = 0$ olur. $x = p$ için bu, $-L(p) = \tfrac12 f''(\xi) e_n e_{n - 1}$ verir. Öte yandan $L(p) = L(p) - L(x_{n + 1}) = -f'(\eta_n) e_{n + 1}$'dir. $p$ iki noktadan biriyse iki taraf da sıfırdır.
2. $d_n = K \lvert e_n \rvert$ alalım. Noktalar $I$ içinde kaldığı sürece 1. madde $d_{n + 1} \le d_n d_{n - 1}$ verir. O zaman $\lvert e_{n + 1} \rvert \le d_{n - 1} \lvert e_n \rvert \le \lvert e_n \rvert$ olur, yani noktalar $I$ içinde kalır. Tümevarım $d_n \le \delta^{F_n}$ verir.
:::

$F_n$, altın oran $\phi = (1 + \sqrt{5})/2 = 1.618$ ile $\phi^{n + 1}/\sqrt{5}$ gibi büyüdüğü için, sınırdaki doğru basamak sayısı her adımda $\phi$ çarpanıyla artar. Aynı sayı $\lvert e_{n + 1} \rvert \approx A \lvert e_n \rvert^q$ tahmininden de çıkar. Bu tahmini $\lvert e_{n + 1} \rvert \approx \lvert C \rvert \lvert e_n \rvert \lvert e_{n - 1} \rvert$ içine koyun ve $\lvert e_n \rvert$'nin kuvvetlerini karşılaştırın: $q = 1 + 1/q$, yani $q = \phi$ ve $A = \lvert C \rvert^{1/\phi}$. Örneğimizde $A = 0.7011$'dir. @exr:nle-secant-full bunun asimptotik hata sabiti olduğunu ispatlar.

## Basamak başına maliyet

$f$'nin bir değerinin maliyeti 1, $f'$'nün bir değerinin maliyeti $\theta$ olsun. Bir Newton adımı $1 + \theta$'ya mal olur ve basamak sayısını 2 ile çarpar. Bir kiriş adımı 1'e mal olur ve basamak sayısını $\phi$ ile çarpar. Birim maliyet başına basamaklar $2^{1/(1 + \theta)}$ ve $\phi$ çarpanlarıyla artar. Kiriş yöntemi şu durumda kazanır:
$$ 1 + \theta > \frac{\log 2}{\log \phi} = 1.4404 , \qquad \text{yani} \qquad \theta > 0.44 . $$ {#eq:nle-cost}
@fig:nle-orders içindeki resim, $f$ ya da $f'$'nün her değerini 1 sayar, yani $\theta = 1$ alır.

::: figure fig:nle-orders {fig=c1-nle-orders width=0.9}
$x^3 - 2x - 5$ üzerinde altı yöntemin hataları, $f$ ve $f'$ değerlerinin sayısına göre. İkiye bölme ve regula falsi, $\tfrac12$ ve $0.3684$ oranlarıyla düz çizgiler boyunca düşer. Illinois, kiriş ve Newton eğrileri aşağı doğru kıvrılır. Brent yöntemi (noktalar) 8 değer ister.
:::

::: pitfall pit:nle-secant-form
Adımı, @eq:nle-secant içindeki gibi $x_n$'ye bir düzeltme olarak yazın. Buna eşit olan $(x_{n - 1} f(x_n) - x_n f(x_{n - 1}))/(f(x_n) - f(x_{n - 1}))$ biçimi kökün yakınında birbirine çok yakın iki çarpımı çıkarır ve sadeleşme yüzünden basamak kaybeder.
:::

::: check chk:nle-secant
1. $x^2 - 2$ için $x_0 = 1$ ve $x_1 = 2$ ile bir kiriş adımı yapın.
2. $F_n \ge 100$ olan ilk $n$'yi bulun. Bu, @thm:nle-secant-order içindeki sınır hakkında ne söylüyor?
3. $f'$ de $f$ kadar pahalıysa, birim maliyet başına hangi yöntem daha çok basamak verir?
:::
