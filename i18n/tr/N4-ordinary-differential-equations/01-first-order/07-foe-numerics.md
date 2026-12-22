---
title: Bir program ile çözmek
source: content/N4-ordinary-differential-equations/01-first-order/07-foe-numerics.md
source_hash: "b0301a6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitaptaki denklemlerin çoğunun çözümleri için bir formül yoktur ve süregelen örnek $y' = y^2 - t$ de bunlardan biridir. Bunun yerine bir program yaklaşık değerler hesaplar. N1 iki yöntem verdi (@alg:euler-method ve @alg:heun-method): [[euler-method]] birinci mertebedendir, yani adımı yarıya indirmek hatayı yarıya indirir; Heun yöntemi ise ikinci mertebedendir. Bu kısım, katı olmayan problemler için çoğu programın kullandığı yöntemi ekler ve üç yöntemi çözümü bilinen bir denklem üzerinde test eder.

## Klasik Runge-Kutta yöntemi

Euler yöntemi bir adımın başındaki eğimi alır. Heun yöntemi, baştaki ve tahmin edilen sondaki eğimlerin ortalamasını alır. Dördüncü mertebeden yöntem dört eğim alır: biri başta, ikisi orta noktada, biri sonda.

::: algorithm alg:foe-rk4 (Klasik Runge-Kutta yöntemi)
1. girdi: $f$ fonksiyonu, $(t_0, y_0)$ başlangıcı, $h > 0$ adımı ve $n$ adım sayısı
2. $k = 0, 1, \dots, n - 1$ için:
3. $\quad$ $s_1 = f(t_k, y_k)$ ve $s_2 = f(t_k + \tfrac12 h, y_k + \tfrac12 h s_1)$ olsun
4. $\quad$ $s_3 = f(t_k + \tfrac12 h, y_k + \tfrac12 h s_2)$ ve $s_4 = f(t_k + h, y_k + h s_3)$ olsun
5. $\quad$ $y_{k+1} = y_k + \tfrac16 h (s_1 + 2 s_2 + 2 s_3 + s_4)$ ve $t_{k+1} = t_0 + (k + 1) h$ olsun
6. $y_0, y_1, \dots, y_n$ değerlerini döndürün
:::

Bu cildin Go paketi `rk`, $\mathbb{R}^n$ içindeki $y$ için üç yöntemi içerir. Bir alan, $t$'nin ve bir $y$ diliminin bir `Field` fonksiyonudur ve bir yöntem tek bir adım atar. Algoritmanın 3., 4. ve 5. adımları, `RK4` fonksiyonunun şu satırlarıdır.

```go file=examples/N4/rk/rk.go region=rk4
k1 := f(t, y)
k2 := f(t+h/2, axpy(y, h/2, k1))
k3 := f(t+h/2, axpy(y, h/2, k2))
k4 := f(t+h, axpy(y, h, k3))
z := make([]float64, len(y))
for i := range y {
    z[i] = y[i] + h/6*(k1[i]+2*k2[i]+2*k3[i]+k4[i])
}
return z
```

Burada `axpy(y, a, x)`, $y + a x$ demektir. `Solve` fonksiyonu bir yöntemi ızgara üzerinde çalıştırır ve 2. adımdaki döngüdür.

```go file=examples/N4/rk/rk.go region=solve
h := (t1 - t0) / float64(n)
ts := make([]float64, n+1)
ys := make([][]float64, n+1)
ts[0], ys[0] = t0, append([]float64(nil), y0...)
for k := 0; k < n; k++ {
    ys[k+1] = m(f, ts[k], ys[k], h)
    ts[k+1] = t0 + float64(k+1)*h
}
return ts, ys
```

$\frac16, \frac26, \frac26, \frac16$ ağırlıkları bilinen bir kuraldan gelir. $f$ yalnızca $t$'ye bağlıysa denklem $y' = f(t)$ olur ve çözümü bir integraldir. O zaman $s_2 = s_3 = f(t_k + \frac12 h)$ olur ve adım şudur:
$$ y_{k+1} = y_k + \frac{h}{6} \Big( f(t_k) + 4 f\big(t_k + \tfrac{h}{2}\big) + f(t_k + h) \Big) , $$ {#eq:foe-rk4-simpson}
Bu, $[t_k, t_k + h]$ üzerinde [[simpson-rule]]dır. @thm:simpson-error gereğince bir adımdaki hata en çok bir sabit çarpı $h^5$, $n = (t_1 - t_0)/h$ adımdaki hata ise en çok bir sabit çarpı $h^4$ olur.

## Çözümü bilinen bir test

$y' = y$, $y(0) = 1$ için $t = 1$ noktasındaki kesin değer $e$'dir. Her yöntemin bir adımı $y$'yi $h$'nin bir polinomuyla çarpar:
$$ 1 + h , \qquad 1 + h + \frac{h^2}{2} , \qquad 1 + h + \frac{h^2}{2} + \frac{h^3}{6} + \frac{h^4}{24} . $$ {#eq:foe-rk-factors}
Bunlar $e^h$'nin $1$, $2$ ve $4$ dereceli Taylor polinomlarıdır. $h = 1/n$ ile hesaplanan değer, çarpanın $n$. kuvvetidir. Tablo, $h = 1/n$ uzunluğunda $n$ adım için $|y_n - e|$ hatalarını verir.

| $n$ | Euler | Heun | Runge-Kutta |
| --- | --- | --- | --- |
| 10 | $1.2454 \cdot 10^{-1}$ | $4.2010 \cdot 10^{-3}$ | $2.0843 \cdot 10^{-6}$ |
| 20 | $6.4984 \cdot 10^{-2}$ | $1.0908 \cdot 10^{-3}$ | $1.3580 \cdot 10^{-7}$ |
| 40 | $3.3218 \cdot 10^{-2}$ | $2.7788 \cdot 10^{-4}$ | $8.6662 \cdot 10^{-9}$ |
| 80 | $1.6797 \cdot 10^{-2}$ | $7.0127 \cdot 10^{-5}$ | $5.4731 \cdot 10^{-10}$ |
| 160 | $8.4463 \cdot 10^{-3}$ | $1.7614 \cdot 10^{-5}$ | $3.4385 \cdot 10^{-11}$ |

$n$ her ikiye katlandığında Euler yönteminin hatası yaklaşık $2$'ye, Heun yönteminin hatası yaklaşık $4$'e, Runge-Kutta yönteminin hatası yaklaşık $16$'ya bölünür. Demek ki üç yöntemin bu problemdeki mertebeleri $1$, $2$ ve $4$'tür. Adım başına dört $f$ hesabıyla, $40$ adımlı dördüncü mertebeden yöntem on milyon adımlı Euler yönteminden daha doğrudur. @fig:foe-rk-errors içindeki resim tabloyu logaritmik eksenlerde çizer; orada bir $C h^p$ hatası eğimi $p$ olan bir doğrudur.

::: figure fig:foe-rk-errors {fig=n4-foe-rk-errors width=0.8}
$h = 1/10, \dots, 1/320$ için tablodaki hataların logaritmik eksenlerde $h$ adımına karşı grafiği. Üç yöntemin noktaları eğimi $1$ (Euler), $2$ (Heun) ve $4$ (Runge-Kutta) olan doğruların yakınında yer alır.
:::

Paketin `TestOrder` Go testi üç yöntemi bu problem üzerinde çalıştırır ve ölçülen mertebeleri kontrol eder. `TestSpring` testi, $x(0) = 1$, $v(0) = 0$ için çözümü $(\cos t, -\sin t)$ olan $x' = v$, $v' = -x$ sistemini $\mathbb{R}^2$ içinde çözer. Adımlar yalnızca vektör toplamlarını ve katlarını kullandığı için yöntemler sistemlerde hiçbir değişiklik olmadan çalışır. Bölüm 2, $n$. mertebeden her denklemin birinci mertebeden $n$ denklemlik bir sistem olduğunu gösterir. Böylece aynı program daha yüksek mertebeden denklemleri de çözer.

::: pitfall pit:foe-blow-up-numerics
Bir program, hiçbir çözümün bulunmadığı yerde bile her adım için bir sayı verir. $y' = y^2$, $y(0) = 1$ probleminin çözümü $1/(1 - t)$'dir ve $t = 1$ noktasında sonsuza ıraksar. Runge-Kutta yöntemi $h = 0.1$ ile $y(1) \approx 82.0$, $h = 0.05$ ile $y(1) \approx 164.0$ verir. İkisi de sonludur ve hiçbiri çözümün bir değerine yakın değildir. Sorunun işareti, $h$ yarıya indirildiğinde sonucun büyük ölçüde değişmesidir. Yarım adımla yapılan bir çalıştırmayla karşılaştırılmamış bir hesaplanmış değere güvenilmemelidir.
:::

Tablo mertebeyi gösterir ama başka denklemler hakkında hiçbir şeyi ispatlamaz. $p$. mertebeden bir yöntemin hatası, sınırlı bir aralıkta neden en çok bir sabit çarpı $h^p$'dir ve bu sabit neye bağlıdır? Bir program, adımını hata tahmininden nasıl seçebilir? Bunlar, çözümlerin verilerine pürüzsüz biçimde bağlı olduğunu ispatlayan Bölüm 4'ün sorularıdır. Hata sınırlarını mümkün kılan bu teoridir.

::: check chk:foe-numerics
1. $y' = 2t$, $y(0) = 0$ için $h = 1$ ile Runge-Kutta yönteminin bir adımını atın. Sonuç neden kesindir?
2. $y' = -y$, $y(0) = 1$ için bir Runge-Kutta adımının çarpanını ve hesaplanan değerlerin azalması için $h$ üzerindeki koşulu bulun.
3. İkisi de Runge-Kutta yöntemiyle yapılan iki çalıştırmadan $n = 100$ ile olanı $2.4512$, $n = 200$ ile olanı $2.4513$ veriyor. İkinci çalıştırmanın hatasını tahmin edin.
:::
