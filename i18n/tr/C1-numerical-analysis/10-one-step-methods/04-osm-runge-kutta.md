---
title: Runge-Kutta yöntemleri
source: content/C1-numerical-analysis/10-one-step-methods/04-osm-runge-kutta.md
source_hash: "771bfa38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Heun yöntemi, her adımda $f$'nin iki değerini kullanarak ve $f$'nin türevlerine gerek duymadan 2. mertebeye ulaşır. Bir Runge-Kutta yöntemi $f$'yi adımın içindeki birkaç noktada, yani aşamalarda değerlendirir ve eğimleri öyle birleştirir ki adım, çözümün Taylor polinomuyla $h$'nin yüksek bir kuvvetine kadar uyuşur.

## Aşamalar ve tablo

::: definition def:osm-runge-kutta (Runge-Kutta yöntemi)
$s \ge 1$ olsun, $A = (a_{ij})$ bir $s \times s$ matris ve $b, c \in \mathbb{R}^{s}$ olsun. Bu katsayılara sahip, $s$ aşamalı **Runge-Kutta yöntemi** (Runge-Kutta method) şu adımı yapar:
$$ k_i = f\Big( t_n + c_i h, \; y_n + h \sum_{j = 1}^{s} a_{ij} k_j \Big) \quad (i = 1, \dots, s) , \qquad y_{n + 1} = y_n + h \sum_{i = 1}^{s} b_i k_i . $$ {#eq:osm-runge-kutta}
$j \ge i$ için $a_{ij} = 0$ ise yönteme [açık]{.idx}, değilse [kapalı]{.idx} denir. $Y_i = y_n + h \sum_j a_{ij} k_j$ noktası $i$ numaralı [aşama değeri]{.idx}, $k_i$ ise bu noktadaki eğimdir.
:::

::: lean def:osm-runge-kutta
:::

Açık bir yöntemde $k_1 = f(t_n, y_n)$ olur ve her $k_i$ yalnızca $k_1, \dots, k_{i - 1}$'i kullanır, bu yüzden eğimler birbiri ardına hesaplanır. Kapalı bir yöntemde $k_1, \dots, k_s$ için bir sistem çözmek gerekir; en basit durumları @sec:osm-implicit kısmı ele alır. Her zaman $c_i = \sum_j a_{ij}$ varsayarız: bir aşamanın $t_n + c_i h$ zamanı, $y_n$'den $Y_i$'ye giden adımla uyumludur.

Katsayılar bir **Butcher tablosu** (Butcher tableau) ile yazılır:
$$ \begin{array}{c|ccc} c_1 & a_{11} & \cdots & a_{1s} \\ \vdots & \vdots & & \vdots \\ c_s & a_{s1} & \cdots & a_{ss} \\ \hline & b_1 & \cdots & b_s \end{array} \qquad\qquad \begin{array}{c|cccc} 0 & & & & \\ \frac{1}{2} & \frac{1}{2} & & & \\ \frac{1}{2} & 0 & \frac{1}{2} & & \\ 1 & 0 & 0 & 1 & \\ \hline & \frac{1}{6} & \frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{array} $$ {#eq:osm-tableau}
Açık yöntemlerde köşegen üzerindeki ve üstündeki sıfırlar yazılmaz. Euler yöntemi, $s = 1$, $c_1 = 0$, $a_{11} = 0$, $b_1 = 1$ olan tablodur. Heun yönteminde $c = (0, 1)$, $a_{21} = 1$ ve $b = (\frac{1}{2}, \frac{1}{2})$ olur. [Orta nokta yöntemi]{.idx} için $c = (0, \frac{1}{2})$, $a_{21} = \frac{1}{2}$ ve $b = (0, 1)$ olur: yarım bir Euler adımı atar, sonra yarım adımdaki eğimle tam bir adım atar.

@eq:osm-tableau içindeki sağdaki tablo, Kutta'nın [@kutta1901] **klasik Runge-Kutta yöntemi**dir (classical Runge-Kutta method), yani RK4:
$$ \begin{aligned} k_1 &= f(t_n, y_n), & k_2 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_1), \\ k_3 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_2), & k_4 &= f(t_n + h, y_n + h k_3), \end{aligned} \qquad y_{n + 1} = y_n + \frac{h}{6} (k_1 + 2 k_2 + 2 k_3 + k_4) . $$ {#eq:osm-rk4}

```go file=examples/C1/ode/ode.go region=rk4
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

$y$'ye bağlı olmayan bir $f$ için adım $y_n + \frac{h}{6} (g(t_n) + 4 g(t_n + \frac{1}{2} h) + g(t_n + h))$ olur, yani $\int g$ için Simpson kuralıdır. Örnek: @fig:osm-stages içindeki resim, $y' = t - y^{2}$, $y(0) = 1$ için $h = 1$ ile atılan bir adımı gösterir. Eğimler $k_1 = -1$; $k_2 = f(\frac{1}{2}, 0.5) = 0.25$; $k_3 = f(\frac{1}{2}, 1.125) = -0.765625$; $k_4 = f(1, 0.234375) = 0.9450684$'tür. Ağırlıklı ortalamaları $-0.1810303$ eder, dolayısıyla $y_1 = 0.8189697$ bulunur, oysa $y(1) = 0.8333834$'tür. Bu kadar büyük bir adımla bile hata $0.014$'tür.

::: figure fig:osm-stages {fig=c1-osm-stages width=0.8}
$y(0) = 1$ başlangıcıyla $y' = t - y^{2}$ için $h = 1$ ile klasik Runge-Kutta yönteminin bir adımı, yön alanı üzerinde. Eğimleri $k_1, \dots, k_4$ olan dört aşama noktası (kısa doğru parçaları) ve $y_0 = 1$'den ağırlıklı ortalama $(k_1 + 2 k_2 + 2 k_3 + k_4)/6$ boyunca $y_1 = 0.819$'a giden adım. Çözüm (vurgulu) $0.833$'e ulaşır.
:::

Herhangi bir açık tablo için yazılan bir program, aşama değerlerini satır satır hesaplar.

```go file=examples/C1/ode/ode.go region=explicit-rk
s := len(T.B)
k := make([][]float64, s)
for i := 0; i < s; i++ {
    yi := append([]float64(nil), y...) // the stage value Y_i
    for j := 0; j < i; j++ {
        for m := range yi {
            yi[m] += h * T.A[i][j] * k[j][m]
        }
    }
    k[i] = f(t+T.C[i]*h, yi) // the slope k_i = f(t + c_i h, Y_i)
}
z := append([]float64(nil), y...)
for i := 0; i < s; i++ {
    for m := range z {
        z[m] += h * T.B[i] * k[i][m]
    }
}
return z
```

$f$, $L$ sabitiyle Lipschitz ise, açık bir yöntemin eğimleri $i$ üzerinden tümevarımla $y_n$'nin Lipschitz fonksiyonlarıdır. Dolayısıyla $\Phi = \sum_i b_i k_i$ artım fonksiyonu da Lipschitz'tir ve sabiti $h \to 0$ iken $L \sum_i \lvert b_i \rvert$'ye yakınsar; böylece @thm:osm-convergence uygulanabilir.

## Mertebe koşulları

::: theorem thm:osm-order-conditions (Mertebe koşulları) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
Açık bir Runge-Kutta yöntemi her $i$ için $c_i = \sum_j a_{ij}$ koşulunu sağlasın. Yöntemin, yeterince sürekli türevi olan bütün $f$ için mertebesi ancak ve ancak ilk bir, iki ya da dört satırdaki koşullar sağlanıyorsa sırasıyla en az 1, 2 ya da 3 olur:
$$ \begin{aligned} &\textstyle \sum_i b_i = 1 , \\ &\textstyle \sum_i b_i c_i = \frac{1}{2} , \\ &\textstyle \sum_i b_i c_i^{2} = \frac{1}{3} , \qquad \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6} , \\ &\textstyle \sum_i b_i c_i^{3} = \frac{1}{4} , \quad \sum_{i, j} b_i c_i a_{ij} c_j = \frac{1}{8} , \quad \sum_{i, j} b_i a_{ij} c_j^{2} = \frac{1}{12} , \quad \sum_{i, j, k} b_i a_{ij} a_{jk} c_k = \frac{1}{24} . \end{aligned} $$ {#eq:osm-order-conditions}
Mertebe ancak ve ancak sekiz koşulun hepsi sağlanıyorsa en az 4 olur.
:::

::: proof
İddiaları 3. mertebeye kadar ispatlayacağız; 4. mertebe durumu aynı hesabın bir adım ileri götürülmesidir [@hairer1993, Kısım II.2]. @sec:osm-ivp kısmındaki ek $t$ bileşeniyle ve $c_i = \sum_j a_{ij}$ ile yöntem, otonom sistem için asıl sistemle aynı değerleri verir. O hâlde $y' = f(y)$ olsun. $f$'yi, $f' = \partial f / \partial y$'yi ve $f''$'yi (çift doğrusal bir dönüşüm) $y = y(t_n)$ noktasında yazalım ve adıma $y_n = y(t_n)$ ile başlayalım.

*Çözüm.* $y' = f(y)$ ifadesinden $y'' = f' f$ ve $y''' = f''(f, f) + f' f' f$ bulunur, dolayısıyla
$$ y(t_n + h) = y + h f + \tfrac{1}{2} h^{2} f' f + \tfrac{1}{6} h^{3} \big( f''(f, f) + f' f' f \big) + O(h^{4}) . $$
*Yöntem.* Her eğim $k_j = f + O(h)$'dir, bu yüzden $Y_i - y = h c_i f + O(h^{2})$ olur ve sonra $k_j = f + h c_j f' f + O(h^{2})$ bulunur. Bunu $Y_i - y = h \sum_j a_{ij} k_j$ eşitliğinde yerine koyalım:
$$ Y_i - y = h c_i f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f + O(h^{3}) . $$
$f$ için $y$ noktasında Taylor teoremi $k_i = f + f'(Y_i - y) + \frac{1}{2} f''(Y_i - y, Y_i - y) + O(h^{3})$ verir, yani
$$ k_i = f + h c_i f' f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{2} c_i^{2} f''(f, f) + O(h^{3}) . $$
Böylece $y_{n + 1} = y + h \sum_i b_i k_i$ şuna eşit olur:
$$ y + h \Big( \sum_i b_i \Big) f + h^{2} \Big( \sum_i b_i c_i \Big) f' f + h^{3} \Big( \sum_{i, j} b_i a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{3} \Big( \sum_i b_i c_i^{2} \Big) f''(f, f) + O(h^{4}) . $$
İlk satırlardaki koşullar sağlanırsa, terimler $y(t_n + h)$'nin terimleriyle $h^{p}$ kuvvetine kadar uyuşur ve $\tau_{n + 1} = O(h^{p + 1})$ olur.

*Gereklilik.* $y' = k t^{k - 1}$ için, $t_n = 0$ alınırsa, $y(t_n)$'den atılan adım $h \sum_i b_i k (c_i h)^{k - 1}$ ekler, çözüm ise $h^{k}$ ekler. Dolayısıyla $\tau_{n + 1} = h^{k} (1 - k \sum_i b_i c_i^{k - 1})$ olur ve $p \ge k$ mertebesi $\sum_i b_i c_i^{k - 1} = 1/k$ koşulunu zorunlu kılar. $y' = y$ için $k_1, \dots, k_s$ eğimlerinin vektörü $(I - hA)^{-1} \mathbf{1} \, y_n$'dir; burada $\mathbf{1}$ birlerden oluşan vektördür. Böylece
$$ y_{n + 1} = \big( 1 + h b^{\mathsf T} \mathbf{1} + h^{2} b^{\mathsf T} A \mathbf{1} + h^{3} b^{\mathsf T} A^{2} \mathbf{1} + \dots \big) y_n , $$
olur ve çözüm $e^{h} y_n$ verir. $A \mathbf{1} = c$ ile, 3. mertebe $b^{\mathsf T} A c = \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6}$ koşulunu zorunlu kılar.
:::

4\. mertebenin dört koşulu, $y''''$'nin dört yeni teriminden gelir: $f'''(f, f, f)$, $f''(f' f, f)$, $f' f''(f, f)$ ve $f' f' f' f$. Böyle her terim bir [temel diferansiyel]{.idx}tir ve bir [köklü ağaç]{.idx} ile eşleşir. Genel kuralı Butcher buldu: yöntemin mertebesi ancak ve ancak en çok $p$ köşeli her köklü ağaç için bir koşul sağlanıyorsa $p$'dir [@butcher1963]. 1'den 8'e kadar mertebeler için koşul sayıları $1, 2, 4, 8, 17, 37, 85, 200$'dür. Bu kural @exr:osm-rooted-trees alıştırmasında işlenir.

Örnek: 3. mertebeden Heun yönteminde $c = (0, \frac{1}{3}, \frac{2}{3})$, $a_{21} = \frac{1}{3}$, $a_{32} = \frac{2}{3}$ ve $b = (\frac{1}{4}, 0, \frac{3}{4})$ olur. Koşullar sağlanır: $\frac{1}{4} + \frac{3}{4} = 1$, $\frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$, $\frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$ ve $b_3 a_{32} c_2 = \frac{3}{4} \cdot \frac{2}{3} \cdot \frac{1}{3} = \frac{1}{6}$.

::: theorem thm:osm-rk4-order (Klasik yöntemin mertebesi 4'tür) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
@eq:osm-rk4 ile verilen klasik Runge-Kutta yönteminin mertebesi 4'tür.
:::

::: proof
Burada $c = (0, \frac{1}{2}, \frac{1}{2}, 1)$ ve $b = (\frac{1}{6}, \frac{1}{3}, \frac{1}{3}, \frac{1}{6})$'dır. $A c$ vektörünün elemanları $(A c)_i = \sum_j a_{ij} c_j$'dir, yani $(0, 0, \frac{1}{4}, \frac{1}{2})$. Aynı biçimde $A c^{2} = (0, 0, \frac{1}{8}, \frac{1}{4})$ ve $A A c = (0, 0, 0, \frac{1}{4})$'tür. Şimdi @eq:osm-order-conditions koşullarını kontrol edelim:
$$ \begin{gathered} \textstyle \sum b_i = 1, \quad \sum b_i c_i = \frac{1}{6} + \frac{1}{6} + \frac{1}{6} = \frac{1}{2}, \quad \sum b_i c_i^{2} = \frac{1}{12} + \frac{1}{12} + \frac{1}{6} = \frac{1}{3}, \\ \textstyle b^{\mathsf T} A c = \frac{1}{12} + \frac{1}{12} = \frac{1}{6}, \quad \sum b_i c_i^{3} = \frac{1}{24} + \frac{1}{24} + \frac{1}{6} = \frac{1}{4}, \quad \sum b_i c_i (A c)_i = \frac{1}{24} + \frac{1}{12} = \frac{1}{8}, \\ \textstyle b^{\mathsf T} A c^{2} = \frac{1}{24} + \frac{1}{24} = \frac{1}{12}, \quad b^{\mathsf T} A A c = \frac{1}{24} . \end{gathered} $$
Sekiz koşulun hepsi sağlanır, dolayısıyla @thm:osm-order-conditions gereğince mertebe en az 4'tür. $y' = y$ için adım, $y_n$'yi $1 + h + \frac{1}{2} h^{2} + \frac{1}{6} h^{3} + \frac{1}{24} h^{4}$ ile çarpar; bu çarpan $e^{h}$'den $h^{5}$ teriminde ayrılır, bu yüzden mertebe tam olarak 4'tür.
:::

## Kaç aşama gerekir

::: proposition prop:osm-butcher-barrier (Butcher engelleri) {lean="none: the proof needs Butcher's theory of rooted trees for the order conditions, which Mathlib does not have"}
$s$ aşamalı açık bir Runge-Kutta yönteminin mertebesi en çok $s$'dir. $p \ge 5$ için $p$. mertebeden açık bir yöntem en az $p + 1$ aşama gerektirir [@butcher1964].
:::

İlk iddianın ispatı @exr:osm-stage-barrier alıştırmasındadır: $y' = y$ için adım, $y_n$'yi $h$'nin derecesi en çok $s$ olan bir polinomuyla çarpar. 4. mertebeye kadar mertebe aşama sayısına eşit olabilir ve bu, RK4'ü kârlı bir seçim yapar. 5. mertebe 6 aşama, 7. ve 8. mertebeler ise sırasıyla 9 ve 11 aşama gerektirir [@butcher2016].

Bir programın mertebesini kontrol etmek için, belirli bir zamandaki $e(h)$ hatalarını $h, h/2, h/4, \dots$ adım dizisi için hesaplayın. $e(h) \approx C h^{p}$ ise $\log_2 (e(h) / e(h/2)) \approx p$ olur. @fig:osm-order-check içindeki resim bunu $y' = y \cos t$ üzerinde altı yöntem için yapar.

::: figure fig:osm-order-check {fig=c1-osm-order-check width=0.8}
$y' = y \cos t$, $y(0) = 1$ için $t = 2$ anındaki hata, $n = 10, 20, \dots, 320$ adım sayısına karşı, logaritmik ölçeklerde. Yöntemler Euler yöntemi ve kapalı Euler yöntemi (1. mertebe), Heun yöntemi ve yamuk yöntemi (2. mertebe), 3. mertebeden Heun yöntemi ve klasik Runge-Kutta yöntemidir. Son iki adımdan ölçülen mertebeler $1.00$, $1.00$, $2.00$, $2.00$, $2.96$ ve $4.00$'dır.
:::

::: pitfall pit:osm-order-smooth
Mertebe, pürüzsüz $f$ ve küçük $h$ için geçerli bir önermedir. $f$ ya da ilk birkaç türevinden biri aralığın içinde sıçrıyorsa, örneğin bir modeldeki bir geçiş anında, ölçülen mertebe düşer ve çoğu kez 1 ya da 2 olur. Bu durumda program sıçramada durmalı ve yeniden başlamalıdır.
:::

::: check chk:osm-runge-kutta
1. Orta nokta yönteminin Butcher tablosunu yazın ve 2. mertebe koşullarını kontrol edin.
2. $c = (0, 1)$, $a_{21} = 1$, $b = (1, 0)$ olan tablonun mertebesi 2 midir?
3. $h$ ve $h/2$ ile $4.1 \cdot 10^{-6}$ ve $2.6 \cdot 10^{-7}$ hataları ölçülüyor. Bunlar hangi mertebeyi düşündürür?
:::
