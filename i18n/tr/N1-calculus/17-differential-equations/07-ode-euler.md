---
title: Euler yöntemi
source: content/N1-calculus/17-differential-equations/07-ode-euler.md
source_hash: "9f8c3a6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çözüm formülü olmayan bir denklem için de çözümü hesaplayabiliriz. Yön alanı yolu gösterir: başlangıç noktasından alanın doğru parçasını kısa bir adım boyunca izleyin, sonra yeni noktadaki doğru parçasını izleyin ve böyle sürdürün.

::: definition def:euler-method (Euler yöntemi)
$f : D \to \mathbb{R}$, $(x_0, y_0) \in D$ ve $h > 0$ olsun. $h$ adımıyla **Euler yöntemi** (Euler's method), $x_k = x_0 + kh$ noktalarını ve
$$ y_{k+1} = y_k + h\, f(x_k, y_k), \qquad k = 0, 1, 2, \dots , $$ {#eq:ode-euler-step}
değerlerini, $(x_k, y_k) \in D$ olduğu sürece hesaplar. $y_k$ değeri $y(x_k)$ için yaklaşık değerdir ve $(x_k, y_k)$ noktalarından geçen kırık çizgi Euler çokgenidir.
:::

::: lean def:euler-method
:::

::: algorithm alg:euler-method (Euler yöntemi)
1. girdi: $f$ fonksiyonu, $(x_0, y_0)$ başlangıcı, $h > 0$ adımı ve $n$ adım sayısı
2. $k = 0, 1, \dots, n - 1$ için: $x_k = x_0 + kh$ ve $y_{k+1} = y_k + h f(x_k, y_k)$ olsun
3. $y_0, y_1, \dots, y_n$ değerlerini döndürün
:::

::: lean alg:euler-method
:::

Bu bölümün Go programı tam da bunu yapar.

```go file=examples/N1/euler/euler.go region=euler
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    ys[k+1] = ys[k] + h*f(x, ys[k])
}
```

$y' = y$, $y(0) = 1$ için bir adım $y_{k+1} = (1 + h) y_k$ verir, yani $y_k = (1 + h)^k$ olur. $h = 1/n$ ile $x = 1$ noktasındaki değer $y_n = (1 + 1/n)^n$ olur ve bu değer @def:euler-number gereğince $e$'ye yakınsar. Bu, @ex:ode-interest örneğindeki faizin yılda $n$ kez eklenmesidir. @fig:ode-euler-method üç adım uzunluğu için Euler çokgenlerini gösteriyor.

::: figure fig:ode-euler-method {fig=n1-euler-method width=0.8}
$[0, 2]$ üzerinde $y' = y$, $y(0) = 1$ için $h = 0.5$, $0.25$ ve $0.1$ adımlarıyla Euler çokgenleri ve $e^x$ çözümü (renkli). $x = 2$ noktasında $1.5^4 = 5.06$, $1.25^8 = 5.96$ ve $1.1^{20} = 6.73$ verirler; gerçek değer $e^2 = 7.39$'dur. Her çokgen $e^x$'in altında kalır, çünkü $1 + h < e^h$ ve dolayısıyla $(1 + h)^k < e^{kh}$.
:::

## Euler yönteminin hatası

$x_k$ noktasındaki hatanın iki kaynağı vardır. Yöntem her adımda bir doğru boyunca ilerler, oysa çözüm eğrilir; bu yerel hatadır. İkinci adımdan itibaren yöntem, $(x_k, y(x_k))$ noktasındaki eğim yerine $(x_k, y_k)$ noktasındaki eğimi kullanır, bu yüzden önceki adımların hataları taşınır. İkinci kaynağı Lipschitz koşulu denetler.

::: proposition prop:euler-method-error (Euler yönteminin hatası)
$f$, $[x_0, x_0 + T] \times \mathbb{R}$ üzerinde $y$'ye göre $L > 0$ sabitiyle bir Lipschitz koşulunu sağlasın. $y$, @eq:ode-ivp probleminin $[x_0, x_0 + T]$ üzerinde iki kez türevlenebilen bir çözümü olsun ve orada $|y''| \le K$ olsun. $h > 0$ ve $nh \le T$ olsun. O zaman Euler değerleri, $k = 0, 1, \dots, n$ için şu eşitsizliği sağlar:
$$ |y(x_k) - y_k| \le \frac{Kh}{2L} \left( e^{L(x_k - x_0)} - 1 \right) . $$ {#eq:ode-euler-bound}
:::

::: proof
Lagrange kalanlı Taylor teoremine (@thm:taylor-lagrange) göre, her $k < n$ için $x_k$ ile $x_{k+1}$ arasında şu eşitliği sağlayan bir $\xi_k$ vardır:
$$ y(x_{k+1}) = y(x_k) + h\, y'(x_k) + \tfrac12 h^2 y''(\xi_k) = y(x_k) + h f(x_k, y(x_k)) + \tau_k, \qquad |\tau_k| \le \tfrac12 K h^2 . $$
@eq:ode-euler-step bağıntısını çıkarın ve $e_k = y(x_k) - y_k$ olsun. O zaman $e_{k+1} = e_k + h\big( f(x_k, y(x_k)) - f(x_k, y_k) \big) + \tau_k$ olur ve Lipschitz koşulu şunu verir:
$$ |e_{k+1}| \le (1 + hL)\, |e_k| + \tfrac12 K h^2 . $$
$e_0 = 0$ olduğundan, $k$ üzerinden tümevarım şunu verir:
$$ |e_k| \le \tfrac12 K h^2 \sum_{j=0}^{k-1} (1 + hL)^j = \tfrac12 K h^2\, \frac{(1 + hL)^k - 1}{hL} = \frac{Kh}{2L} \big( (1 + hL)^k - 1 \big) . $$
Son olarak $1 + hL \le e^{hL}$ olduğundan $(1 + hL)^k \le e^{Lkh} = e^{L(x_k - x_0)}$ olur.
:::

::: lean prop:euler-method-error
:::

Demek ki sabit bir $x$ noktasında hata en çok $h$'nin bir sabitle çarpımı kadardır: adım yarıya inerse sınır da yarıya iner. Bu özelliği taşıyan bir yöntemin mertebesi 1'dir. $[0, 1]$ üzerinde $y' = y$ için $L = 1$ ve $|y''| = e^x \le e$ olur, dolayısıyla $x = 1$ noktasındaki sınır $\tfrac12 e (e - 1)\, h = 2.34\, h$ değeridir. Gerçek hata $\tfrac12 e\, h = 1.36\, h$ değerine yakındır.

## Heun yöntemi

Euler yöntemi her adımın yalnızca sol ucundaki eğimi kullanır. Heun yöntemi önce sağ ucu tahmin etmek için bir Euler adımı atar, sonra iki uçtaki eğimlerin ortalamasıyla adım atar. Bu, @eq:ode-integral-equation içindeki integral için Bölüm 13'teki yamuk kuralıdır.

::: algorithm alg:heun-method (Heun yöntemi)
1. girdi: $f$ fonksiyonu, $(x_0, y_0)$ başlangıcı, $h > 0$ adımı ve $n$ adım sayısı
2. $k = 0, 1, \dots, n - 1$ için:
3. $\quad$ $s_1 = f(x_k, y_k)$ ve $s_2 = f(x_k + h, y_k + h s_1)$ olsun
4. $\quad$ $y_{k+1} = y_k + \tfrac12 h (s_1 + s_2)$ olsun
5. $y_0, y_1, \dots, y_n$ değerlerini döndürün
:::

::: lean alg:heun-method
:::

```go file=examples/N1/euler/euler.go region=heun
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    s1 := f(x, ys[k])             // the slope at the left end
    s2 := f(x+h, ys[k]+h*s1)      // the slope at the Euler guess for the right end
    ys[k+1] = ys[k] + h*(s1+s2)/2 // step with the mean slope
}
```

$f$ yeterince pürüzsüzse Heun yönteminin sabit bir $x$ noktasındaki hatası en çok $h^2$'nin bir sabitle çarpımı kadardır. İspat, @prop:euler-method-error ispatını izler ve yerel hata $h^3$ büyüklüğündedir. Örnek programın testleri $y' = y$, $y(0) = 1$ için iki yöntemi de hesaplar ve $h = 1/n$ için $x = 1$ noktasındaki hatayı yazdırır. Bu çalıştırma Go 1.26 yüklü bir Linux sunucusunda yapıldı:

| $n$ | $h$ | Euler hatası | oran | Heun hatası | oran |
| --- | --- | --- | --- | --- | --- |
| 10 | 0.1 | $1.2454 \times 10^{-1}$ | | $4.2010 \times 10^{-3}$ | |
| 20 | 0.05 | $6.4984 \times 10^{-2}$ | 1.916 | $1.0908 \times 10^{-3}$ | 3.851 |
| 40 | 0.025 | $3.3218 \times 10^{-2}$ | 1.956 | $2.7788 \times 10^{-4}$ | 3.925 |
| 640 | 0.0015625 | $2.1206 \times 10^{-3}$ | 1.997 | $1.1048 \times 10^{-6}$ | 3.995 |
| 1280 | 0.00078125 | $1.0611 \times 10^{-3}$ | 1.999 | $2.7636 \times 10^{-7}$ | 3.998 |

Tablo $n = 80, 160, 320$ satırlarını içermez. Oran, $2h$ adımı için hatanın $h$ adımı için hataya bölünmesidir. Euler için 2'ye, Heun için 4'e yakınsar. $n = 1280$ için program Euler'de $n \cdot \text{hata} = 1.3582$ yazdırır ($e/2 = 1.3591$), Heun'da $n^2 \cdot \text{hata} = 0.4528$ yazdırır ($e/6 = 0.4530$). @fig:ode-euler-error aynı hataları, eğimleri 1 ve 2 olan doğrular üzerinde yer aldıkları logaritmik ölçeklerde gösteriyor.

::: figure fig:ode-euler-error {fig=n1-euler-error width=0.8}
$y' = y$, $y(0) = 1$ için $x = 1$ noktasındaki hata, $h$ adımına karşı, logaritmik ölçeklerde: Euler yöntemi (dolu noktalar) ve Heun yöntemi (içi boş noktalar, renkli), $h = 0.1 \cdot 2^{-j}$, $j = 0, \dots, 7$ için. Kesikli doğruların eğimleri 1 ve 2'dir. Bir doğru basamak daha kazanmak için adım sayısının Euler'de 10 katına, Heun'da yaklaşık 3.2 katına çıkması gerekir.
:::

$y' = y(1 - y)$, $y(0) = 0.1$ lojistik denklemi de aynı durumu gösterir. Gerçek değer $y(4) = 0.858486$'dır. $h = 0.1$ ile aynı çalıştırma Euler için $1.96 \times 10^{-3}$, Heun için $3.46 \times 10^{-4}$ hatalarını, $h = 0.01$ ile $1.84 \times 10^{-4}$ ve $3.49 \times 10^{-6}$ hatalarını yazdırdı.

Her adım ayrıca `float64` içinde yaklaşık $10^{-16}$ büyüklüğünde bir yuvarlama hatası ekler. $y' = y$ için $n = 10^9$ adım bile $x = 1$ noktasında $1.359 \times 10^{-9}$ hatası verir; bu, dört basamağa kadar $\tfrac12 e h$ değerine eşittir, yani burada yuvarlama henüz önem taşımaz.

::: pitfall pit:ode-euler-unstable (Küçük bir adım yeterince küçük değildir)
$y' = -20y$, $y(0) = 1$ için $e^{-20x}$ çözümü hızla azalır. Euler yöntemi $y_k = (1 - 20h)^k$ verir. $h = 0.125$ ile bu değer $(-1.5)^k$ olur, salınır ve büyür: $x = 1$ noktasında $y_{8} = 25.6$ olur, oysa çözüm $2 \times 10^{-9}$'dur. Değerler yalnızca $h < 0.1$ için azalır. @eq:ode-euler-bound hata sınırı yine doğrudur, ama $L = 20$ ile $e^{20}$ çarpanı onu işe yaramaz kılar. Bu tür denklemlere katı denklemler denir ve başka yöntemler gerektirir (@exr:ode-euler-stability).
:::

::: check chk:ode-euler
1. $y' = x + y$, $y(0) = 1$ için $h = 0.5$ ile iki Euler adımı atın ve $x = 1$ noktasında $y = 2e^x - x - 1$ çözümüyle karşılaştırın.
2. $y' = y$ için Heun yönteminin bir adımının $y_1 = 1 + h + h^2/2$ verdiğini gösterin ve $e^h$ ile karşılaştırın.
3. Euler yönteminde bir doğru basamak kazanmak için $h$ kaça bölünmelidir? Heun yönteminde?
:::
