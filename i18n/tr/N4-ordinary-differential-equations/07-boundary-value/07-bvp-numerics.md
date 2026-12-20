---
title: Sayısal yöntemler
source: content/N4-ordinary-differential-equations/07-boundary-value/07-bvp-numerics.md
source_hash: "101a50af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınır değer problemlerinin çok azının çözümü kapalı biçimdedir. Bu kısım iki sayısal yöntem verir. Birincisi problemi başlangıç değer problemlerine ve tek değişkenli bir fonksiyonun köküne indirger. İkincisi türevleri farklarla değiştirir ve tek bir doğrusal denklem sistemi çözer.

## Atış

$[a, b]$ üzerinde $y'' = f(t, y, y')$ olsun ve $y(a) = \alpha$, $y(b) = \beta$ olsun. Bir $m$ sayısı için $y(t; m)$, $y(a) = \alpha$ ve $y'(a) = m$ ile başlangıç değer problemini çözsün ve şu fonksiyon tanımlansın:
$$ F(m) = y(b; m) - \beta . $$ {#eq:bvp-miss}
Sınır değer probleminin çözümleri, $F(m) = 0$ olan $y(\cdot\,; m)$ fonksiyonlarıdır. $F$'yi başlangıç değer problemleri için bir çözücüyle hesaplayan ve köklerini, [[bisection-method|ikiye bölme yöntemi]] ya da kiriş yöntemi gibi tek değişkenli denklemler için bir yöntemle bulan yönteme **atış yöntemi** (shooting method) denir. @fig:bvp-opening içindeki resim, $y'' = \frac32 y^2$ için $y(\cdot\,; m)$ eğrilerini gösterir. $F(m)$ ıskalamaları, eğrilerin $t = 1$ noktasındaki yüksekliklerinden hedef olan $1$'i çıkararak bulunur.

::: proposition prop:bvp-shooting (Eğimin fonksiyonu olarak ıskalama)
$f$, $C^1$ sınıfından olsun ve $y(\cdot\,; m)$, açık bir $I$ aralığındaki $m$ eğimleri için $[a, b]$ üzerinde var olsun.

1. $F$, $I$ üzerinde türevlenebilirdir ve $F'(m) = z(b)$ olur. Burada $z$, $y = y(\cdot\,; m)$ boyunca varyasyonel denklemi çözer:
$$ z'' = f_y(t, y, y') \, z + f_{y'}(t, y, y') \, z' , \qquad z(a) = 0 , \quad z'(a) = 1 , $$ {#eq:bvp-variational}
2. Denklem doğrusalsa, $y'' + p y' + q y = g$, o zaman $F(m) = F(0) + m \, z(b)$ olur. Burada $z$, $z'' + p z' + q z = 0$ denklemini $z(a) = 0$, $z'(a) = 1$ ile çözer. Sınır değer probleminin ancak ve ancak $z(b) \ne 0$ ise tek bir çözümü vardır. Birbirinden farklı herhangi iki $m_0 \ne m_1$ eğiminden başlayan kiriş yönteminin tek adımı bu çözümü verir.
:::

::: proof
Denklemi $x_1' = x_2$, $x_2' = f(t, x_1, x_2)$ sistemi olarak ve $(\alpha, m)$ başlangıç değeriyle yazın. @thm:dep-differentiable gereğince çözüm başlangıç değerine göre $C^1$ sınıfındadır ve $(0, 1)$ yönündeki türevi, $z(a) = (0, 1)$ ile $z_1' = z_2$, $z_2' = f_y z_1 + f_{y'} z_2$ varyasyonel sistemini çözer. Bu, $z = z_1$ için @eq:bvp-variational denklemidir ve $F'(m) = z_1(b)$ olur.

Doğrusal denklemde, $y(t; m) - y(t; 0)$ fonksiyonu, $0$ ve $m$ başlangıç değerleriyle homojen denklemi çözer. Bu yüzden $m z(t)$'ye eşittir ve $F(m) = F(0) + m z(b)$ olur. $z(b) \ne 0$ ise $F$'nin tek bir kökü vardır. $z(b) = 0$ ise $z$, $y(a) = y(b) = 0$ ile homojen problemin sıfırdan farklı bir çözümüdür ve @thm:bvp-alternative tek çözümü dışlar. $F(m_0) \ne F(m_1)$ olan afin bir fonksiyonun grafiğinin iki noktasından geçen kiriş grafiğin kendisidir, bu yüzden kirişin kökü $F$'nin köküdür.
:::

::: algorithm alg:bvp-shooting (Kiriş yöntemiyle atış)
1. girdi: $f$ fonksiyonu, $a < b$ uçları, $\alpha$, $\beta$ değerleri, $m_0 \ne m_1$ olan iki eğim, Runge-Kutta adımlarının sayısı $n$, bir $\varepsilon$ toleransı ve en fazla $K$ yineleme
2. $F(m_0)$ ve $F(m_1)$'i, $y' = v$, $v' = f(t, y, v)$ sistemi üzerinde $n$ adımlı @alg:foe-rk4 ile @eq:bvp-miss denkleminden hesaplayın
3. $k = 1, \dots, K$ için:
4. $\quad$ $|F(m_1)| < \varepsilon$ ise $m_1$'i döndürün
5. $\quad$ $F(m_1) = F(m_0)$ ise başarısızlıkla durun
6. $\quad$ $m_2 = m_1 - F(m_1) \frac{m_1 - m_0}{F(m_1) - F(m_0)}$ olsun, sonra $m_0 = m_1$, $m_1 = m_2$ olsun ve $F(m_1)$'i hesaplayın
7. başarısızlıkla durun
:::

Bu cildin Go paketi `bvp`, yöntemi `Shoot` fonksiyonu olarak içerir. Bu fonksiyon, Bölüm 1'deki Runge-Kutta çözücüsüyle @eq:bvp-miss için `Miss` fonksiyonunu çağırır. 2'den 6'ya kadar olan adımlar şu satırlardır.

```go file=examples/N4/bvp/bvp.go region=shooting
f0 := Miss(f, a, b, alpha, beta, m0, n)
f1 := Miss(f, a, b, alpha, beta, m1, n)
for k := 0; k < maxit; k++ {
    if math.Abs(f1) < tol {
        return m1, nil
    }
    if f1 == f0 {
        break
    }
    m0, m1 = m1, m1-f1*(m1-m0)/(f1-f0)
    f0, f1 = f1, Miss(f, a, b, alpha, beta, m1, n)
}
```

$y(0) = 4$ ve $y(1) = 1$ ile $y'' = \frac32 y^2$ için, $y = \frac{4}{(1 + t)^2}$ fonksiyonu için $y'' = \frac{24}{(1 + t)^4} = \frac32 y^2$ olur ve uç değerleri doğrudur. Bu yüzden $-8$ eğimi $F$'nin bir köküdür. $m_0 = -7$, $m_1 = -9$ ile başlayan kiriş yöntemi bu kökü $6$ adımda bulur. $m_0 = -30$, $m_1 = -40$ ile başlarsa ikinci kök olan $-35.8585$'i $5$ adımda bulur. Yöntemin hangi kökü bulacağı başlangıca bağlıdır. @fig:bvp-opening içindeki resimde olduğu gibi $F$'nin bir eğim aralığı üzerinde taranması kaç kök olduğunu gösterir.

::: pitfall pit:bvp-shooting-unstable (Büyüyen bir çözümden atış)
Atış için $y(b; m)$'nin $m$'ye makul biçimde bağlı olması gerekir. $y(0) = y(1) = 1$ ile $[0, 1]$ üzerinde $y'' = k^2 y$ için @prop:bvp-shooting önermesindeki $z$ fonksiyonu $\sinh(kt)/k$'dir, dolayısıyla $F'(m) = \sinh(k) / k$ olur. $k = 50$ için bu $5.2 \cdot 10^{19}$ eder. Kök $m = -50$'ye yakındır ve çift duyarlıktaki yuvarlama hatası yaklaşık $50 \cdot 1.1 \cdot 10^{-16}$'dır. Bu hata $y(1)$'i yaklaşık $3 \cdot 10^{5}$ kadar değiştirir. Kayan noktalı sayılarda hiçbir eğim hedefi tutturamaz. Çare, $[a, b]$ üzerindeki birkaç noktadan yeni başlangıç değer problemleri başlatıp bunları eşleştiren çoklu atıştır [@ascherbook1995, Bölüm 4] ya da bir sonraki yöntem gibi bütün noktaları aynı anda ele alan bir yöntemdir.
:::

## Sonlu farklar

$h = \frac{b - a}{n}$ olacak biçimde $n$ eşit adım ve $0 \le i \le n$ için $t_i = a + i h$ ızgarasını alın. Taylor teoremine göre $C^4$ sınıfından bir fonksiyon, bir $\xi_i \in (t_{i-1}, t_{i+1})$ için şu eşitliği sağlar:
$$ \frac{y(t_{i-1}) - 2 y(t_i) + y(t_{i+1})}{h^2} = y''(t_i) + \frac{h^2}{12} \, y''''(\xi_i) $$ {#eq:bvp-central-difference}
$y(a) = \alpha$, $y(b) = \beta$ ile $-y'' + q y = g$ problemi için $y''(t_i)$ yerine fark bölümünü koyan ve $y_0 = \alpha$, $y_n = \beta$ olan, şu denklemleri sağlayan $y_0, \dots, y_n$ sayılarını arayan yönteme **sonlu farklar yöntemi** (finite difference method) denir:
$$ -y_{i-1} + \big( 2 + h^2 q(t_i) \big) y_i - y_{i+1} = h^2 g(t_i) , \qquad 1 \le i \le n - 1 . $$ {#eq:bvp-scheme}
Bunlar $y_1, \dots, y_{n-1}$ için $n - 1$ doğrusal denklemdir ve her biri yalnızca üç komşuyu içerir, bu yüzden matris üç köşegenlidir. Üç köşegenli bir matriste [[gaussian-elimination|Gauss yok etmesi]] yalnızca üç köşegene dokunur ve işlem sayısı $n^3$ gibi değil, $n$ gibi artar. Bu biçimiyle Thomas algoritması adını alır.

::: algorithm alg:bvp-tridiagonal (Thomas algoritmasıyla sonlu farklar)
1. girdi: $q$, $g$ fonksiyonları, $a < b$ uçları, $\alpha$, $\beta$ değerleri ve $n \ge 2$ adım sayısı
2. $h = (b - a)/n$ olsun; $1 \le i \le n - 1$ için $l_i = -1$, $d_i = 2 + h^2 q(t_i)$, $u_i = -1$ ve $r_i = h^2 g(t_i)$ olsun; $r_1$'e $\alpha$'yı, $r_{n-1}$'e $\beta$'yı ekleyin
3. $m_1 = d_1$ ve $x_1 = r_1 / m_1$ olsun
4. $i = 2, \dots, n - 1$ için: $c_{i-1} = u_{i-1} / m_{i-1}$, $m_i = d_i - l_i c_{i-1}$ ve $x_i = (r_i - l_i x_{i-1}) / m_i$ olsun
5. $y_{n-1} = x_{n-1}$ olsun ve $i = n - 2, \dots, 1$ için $y_i = x_i - c_i y_{i+1}$ olsun
6. $y_0 = \alpha$, $y_1, \dots, y_{n-1}$ ve $y_n = \beta$ değerlerini döndürün
:::

Pakette `FiniteDifference` fonksiyonu 2. adımın satırlarını kurar,

```go file=examples/N4/bvp/bvp.go region=fd
for i := 0; i < k; i++ {
    t := ts[i+1]
    l[i], d[i], u[i] = -1, 2+h*h*q(t), -1
    r[i] = h * h * g(t)
}
r[0] += alpha
r[k-1] += beta
```

`Thomas` fonksiyonu ise 3'ten 5'e kadar olan adımları yapar. Burada indisler $0$'dan başlayacak biçimde kaydırılmıştır ve $y_i$ değerleri $x_i$ yerine saklanır.

```go file=examples/N4/bvp/bvp.go region=thomas
m := d[0]
x[0] = r[0] / m
for i := 1; i < n; i++ {
    c[i-1] = u[i-1] / m
    m = d[i] - l[i]*c[i-1]
    x[i] = (r[i] - l[i]*x[i-1]) / m
}
for i := n - 2; i >= 0; i-- {
    x[i] -= c[i] * x[i+1]
}
```

Algoritma, daha büyük bir pivot aramadan $m_i$ pivotlarına böler. $q \ge 0$ için bu güvenlidir. $m_1 = d_1 \ge 2$ olur ve $m_{i-1} \ge 1$ ise $c_{i-1} = -1/m_{i-1}$ ve $m_i = d_i - 1/m_{i-1} \ge 2 - 1 = 1$ olur. Yani bütün pivotlar en az $1$'dir. $q = 0$ için $m_i = \frac{i + 1}{i}$ olur.

## Sonlu farkların hatası

$y_i$ değerleri $y(t_i)$'ye $h^2$ mertebesinde bir hatayla yaklaşır. İspat, @sec:bvp-maximum kısmındaki maksimum ilkesinin ızgara üzerindeki biçimidir.

::: theorem thm:bvp-finite-difference (Sonlu farkların hatası)
$q \ge 0$ ve $g$, $[a, b]$ üzerinde sürekli olsun. $-y'' + q y = g$, $y(a) = \alpha$, $y(b) = \beta$ probleminin $y$ çözümü $C^4$ sınıfından olsun ve $|y''''| \le M_4$ olsun. O zaman $y_0 = \alpha$, $y_n = \beta$ ile @eq:bvp-scheme sisteminin tek bir çözümü vardır ve şu eşitsizlik geçerlidir:
$$ |y_i - y(t_i)| \le \frac{h^2 M_4}{24} (t_i - a)(b - t_i) \le \frac{h^2 (b - a)^2 M_4}{96} , \qquad 0 \le i \le n . $$ {#eq:bvp-fd-error}
:::

::: proof
$1 \le i \le n - 1$ için $(A w)_i = -w_{i-1} + (2 + h^2 q_i) w_i - w_{i+1}$ yazın, burada $q_i = q(t_i)$. Önce kesikli bir maksimum ilkesi ispatlayalım: $1 \le i \le n - 1$ için $(A w)_i \le 0$, $w_0 \le 0$ ve $w_n \le 0$ ise her $i$ için $w_i \le 0$ olur. $M = \max_i w_i > 0$ olduğunu varsayın ve $w_i = M$ olan en küçük indis $i$ olsun. O zaman $0 < i < n$ olur ve şu eşitsizlik geçerlidir:
$$ (A w)_i = (w_i - w_{i-1}) + (w_i - w_{i+1}) + h^2 q_i w_i \le 0 . $$
Üç terimin hepsi en az $0$'dır ve $i$'nin seçimi gereğince $w_{i-1} < M$ olduğundan birincisi pozitiftir. Bu bir çelişkidir.

$w$ homojen sistemi çözerse, yani $w_0 = w_n = 0$ ile $A w = 0$ ise, ilkenin $w$'ye ve $-w$'ye uygulanması $w = 0$ verir. Bu yüzden @eq:bvp-scheme kare sisteminin tek bir çözümü vardır.

$Y_i = y(t_i)$ ve $e_i = Y_i - y_i$ olsun. @eq:bvp-central-difference ve $-y'' + q y = g$ gereğince şu eşitlik geçerlidir:
$$ (A Y)_i = h^2 \big( -y''(t_i) + q_i Y_i \big) - \frac{h^4}{12} y''''(\xi_i) = h^2 g(t_i) - \frac{h^4}{12} y''''(\xi_i) , $$
Bundan @eq:bvp-scheme sistemi çıkarılınca $e_0 = e_n = 0$ ile $|(A e)_i| \le \frac{h^4 M_4}{12}$ elde edilir. $W_i = \frac{h^2 M_4}{24} (t_i - a)(b - t_i)$ olsun. Merkezî fark, $2$. dereceye kadar polinomlar için kesindir, dolayısıyla $-W_{i-1} + 2 W_i - W_{i+1} = -h^2 \cdot \frac{h^2 M_4}{24} \cdot (-2) = \frac{h^4 M_4}{12}$ olur ve $h^2 q_i W_i \ge 0$ ile $(A W)_i \ge \frac{h^4 M_4}{12}$ buluruz. Böylece iki uçta sıfır değerleriyle $A(e - W) \le 0$ ve $A(-e - W) \le 0$ olur. Kesikli maksimum ilkesi $\pm e_i \le W_i$ verir. $(t - a)(b - t) \le \frac14 (b - a)^2$ olduğundan bu, @eq:bvp-fd-error eşitsizliğidir.
:::

Bu sınır, @eq:bvp-max-bound eşitsizliğinin kesikli bir biçimidir ve $g$ yerine fark bölümünün hatası bulunur. @fig:bvp-fd-error içindeki resim bunu $[0, 1]$ üzerinde $-y'' + (1 + t) y = g$ ile sınar. Burada $g$, $y = \sin \pi t + t$ olacak biçimde seçilmiştir ve $M_4 = \pi^4$ olur. $h = \frac14, \frac18, \frac1{16}, \frac1{32}$ için hatalar $4.57 \cdot 10^{-2}$, $1.12 \cdot 10^{-2}$, $2.79 \cdot 10^{-3}$ ve $6.98 \cdot 10^{-4}$'tür. $h$ her yarıya indiğinde hata yaklaşık $4$'e bölünür ve her hata $\frac{h^2 \pi^4}{96}$ sınırının altındadır. Paketin Go testleri bu oranı ve sınırı kontrol eder.

::: figure fig:bvp-fd-error {fig=n4-bvp-fd-error width=1.0}
$[0, 1]$ üzerinde $-y'' + (1 + t) y = g$ için, tam çözümü $y = \sin \pi t + t$ iken sonlu farklar yönteminin en büyük hatası; $h = 2^{-2}, \dots, 2^{-10}$ için, logaritmik ölçeklerde (noktalar). Kesikli çizgi, @thm:bvp-finite-difference teoremindeki $\frac{h^2 \pi^4}{96}$ sınırıdır. İkisinin de eğimi $2$'dir.
:::

Doğrusal olmayan problemler doğrusal olmayan sistemlere götürür. @eq:bvp-bratu Bratu problemi için şema $y_{i-1} - 2 y_i + y_{i+1} + h^2 \lambda e^{y_i} = 0$'dır ve bu sistem için [[newton-method|Newton yöntemi]] her adımda bir üç köşegenli sistem çözer. Paketin `Bratu` fonksiyonu bunu yapar. $\lambda = 1$ ve $400$ adımla, $y = 0$ başlangıcı $u(\frac12) \approx 0.1405$ olan alt çözüme, $4 \sin \pi t$ başlangıcı ise $u(\frac12) \approx 4.09$ olan üst çözüme götürür. Bu, @sec:bvp-nonlinear kısmındaki tabloda da görülür.

::: check chk:bvp-numerics
1. $y(0) = 0$, $y(1) = 1$ ile $[0, 1]$ üzerinde doğrusal $y'' = y$ problemi için atış: $F(m)$'yi ve $m_0 = 0$, $m_1 = 1$'den ilk kiriş adımının verdiği eğimi bulun.
2. Sıfır uç değerleriyle $[0, 1]$ üzerinde $-y'' = 1$ için ve $h = \frac14$ ile @eq:bvp-scheme sistemini yazın ve çözün. $\frac12 t (1 - t)$ ile karşılaştırın.
3. $h$, $10$'a bölündüğünde @eq:bvp-fd-error sınırı nasıl değişir?
:::
