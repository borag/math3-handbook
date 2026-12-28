---
title: "Küçük bölenler"
source: content/C8-classical-mechanics/11-perturbation-kam/04-kam-small-divisors.md
source_hash: "e4a04ebc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortalama alma $1/\varepsilon$ anına kadar iş görür. Daha uzun süreler için pertürbasyonu bir değişken değiştirmeyle gidermek isteriz. Bu, bir doğrusal denkleme götürür. Çözümünün, istediğimiz kadar küçük olabilen paydaları vardır ve bütün teori bu olgunun etrafında döner.

## Homolojik denklem

Birim dönüşüme yakın, $H_0 + \varepsilon H_1$'i, $\varepsilon^2$ büyüklüğünde terimler farkıyla, yalnızca etkilere bağlı yapan bir simplektik değişken değiştirme arıyoruz. @prop:hjac-generating gereğince $\langle\varphi, J\rangle + \varepsilon S(\varphi, J)$ üreteç fonksiyonunu alabiliriz. O zaman $I = J + \varepsilon\,\partial S/\partial\varphi$ ve
$$ H_0(I) + \varepsilon H_1(\varphi, I) = H_0(J) + \varepsilon\Bigl( \bigl\langle\nu(J), \tfrac{\partial S}{\partial\varphi}\bigr\rangle + H_1(\varphi, J) \Bigr) + O(\varepsilon^2) . $$ {#eq:kam-first-order}
Parantez $\varphi$'ye bağlı olmamalıdır. Ortalaması $H_1$'in ortalamasıdır. Sabit bir $J$ için, Fourier katsayıları $h_z$ olmak üzere, $h(\varphi) = H_1(\varphi, J)$ yazarız. Demek ki koşul, homolojik denklemdir:
$$ \Bigl\langle\nu, \frac{\partial S}{\partial\varphi}\Bigr\rangle = -(h - h_0) . $$ {#eq:kam-homological}
İki tarafın Fourier katsayılarını alın. İndisi $z \in \mathbb{Z}^n$ olan katsayı, $z \ne 0$ için $i\langle z, \nu\rangle S_z = -h_z$ verir.

::: proposition prop:kam-homological (Homolojik denklemin çözümü)
$\nu \in \mathbb{R}^n$ olsun ve $h$, $T^n$ üzerinde sürekli bir fonksiyon olsun.

1. $h$ bir trigonometrik polinom olsun. $C^1$ sınıfından bir $S$ çözümü ancak ve ancak $h_z \ne 0$ olan her $z \ne 0$ için $\langle z, \nu\rangle \ne 0$ ise vardır. O zaman bir çözüm şudur:
$$ S(\varphi) = -\sum_{z \ne 0,\, h_z \ne 0}\frac{h_z}{i\langle z, \nu\rangle}e^{i\langle z, \varphi\rangle} . $$ {#eq:kam-homological-series}

2. $\gamma > 0$ ve $\tau > 0$ ile bütün $z \ne 0$'lar için $\lvert\langle z, \nu\rangle\rvert \ge \gamma\lvert z\rvert^{-\tau}$ olduğunu varsayın. Ayrıca $r > \tau + n + 1$ ile $\lvert h_z\rvert \le M(1 + \lvert z\rvert)^{-r}$ olduğunu varsayın. O zaman @eq:kam-homological-series serisi $C^1$ sınıfından bir çözüme yakınsar ve bu çözüm bir sabit farkıyla biriciktir.
:::

::: proof
*1. iddia.* $S$ bir $C^1$ çözümü olsun. Kısmi integrasyon $\partial S/\partial\varphi_j$ için $iz_jS_z$ katsayısını verir. Demek ki $z \ne 0$ için $i\langle z, \nu\rangle S_z = -h_z$'dir ve $h_z \ne 0$, $\langle z, \nu\rangle \ne 0$ olmasını zorunlu kılar. Koşul sağlanıyorsa @eq:kam-homological-series sonlu bir toplamdır ve terim terim türevi alınır.

*2. iddia.* Burada $\lvert z\rvert$, $\lvert z_j\rvert$ sayılarının en büyüğüdür. Serinin ve birinci türevlerinin terimleri en çok $\lvert z\rvert\cdot\lvert h_z\rvert\cdot\lvert z\rvert^\tau/\gamma \le (M/\gamma)\lvert z\rvert^{\tau + 1 - r}$'dir. En çok $2n\,3^{n - 1}m^{n - 1}$ tane $z$ vektörü için $\lvert z\rvert = m$'dir. Demek ki bütün $z$'ler üzerinden toplam en çok $\sum_mm^{\tau + n - r}$'nin bir sabit katıdır ve $\tau + n - r < -1$ olduğundan bu yakınsar. @prop:nsp-m-test gereğince seri ve türevlerin serisi düzgün yakınsar, dolayısıyla $S$, $C^1$ sınıfındandır ve türevleri beklediklerimizdir. $h$ fonksiyonunun mutlak yakınsak bir Fourier serisi vardır, dolayısıyla bu serinin toplamıdır. Gerçekten de fark süreklidir ve bütün Fourier katsayıları $0$'dır, dolayısıyla @thm:sw-complex gereğince $0$'dır. Dolayısıyla $S$ denklemi çözer.

İki çözümün $u$ farkı $\langle\nu, \partial u/\partial\varphi\rangle = 0$'ı sağlar. Demek ki $u$ her $\varphi + t\nu$ yörüngesi üzerinde sabittir. $\nu$ rezonanssız olduğundan @prop:larn-weyl gereğince her yörünge yoğundur ve $u$ sabittir.
:::

::: lean prop:kam-homological
:::

::: example ex:kam-pendulum-first (İkinci mertebeye kadar hızlı sarkaç)
$n = 1$ ve $I > 0$ ile $H = \frac12I^2 + \varepsilon\cos\varphi$ olsun. Bu, tepeyi aşıp dönen bir sarkaçtır. Burada $\nu(J) = J$'dir, dolayısıyla $J\,\partial S/\partial\varphi = -\cos\varphi$ ve $S = -\frac1J\sin\varphi$'dir. $I = J - \frac\varepsilon J\cos\varphi$'yi $H$'de yerine koyarız:
$$ H = \frac{J^2}2 - \varepsilon\cos\varphi + \frac{\varepsilon^2\cos^2\varphi}{2J^2} + \varepsilon\cos\varphi = \frac{J^2}2 + \frac{\varepsilon^2}{2J^2}\cos^2\varphi . $$ {#eq:kam-pendulum-first}
Birinci mertebenin terimi gitti. Kalanın ortalaması, daha yüksek mertebeler farkıyla, $E = \frac12J^2 + \varepsilon^2/(4J^2)$'yi düşündürür. Gerçek etki bunu doğrular. Bu etki $\sqrt{2(E - \varepsilon\cos\varphi)}$'nin $\varphi$ üzerinden ortalamasıdır ve bu, $\sqrt{2E}\,\bigl( 1 - \varepsilon^2/(16E^2) + \cdots \bigr)$'dir. Bölen $J$'dir. Formüller, sarkacın salındığı ve tepeyi aşmadığı küçük $J$ için yararsızdır.
:::

$\langle z, \nu\rangle$ sayılarına problemin **küçük bölenler**i (small divisors) denir. Rezonanssız bir $\nu$ için hiçbir zaman $0$ değildirler. Ama $0$'a yaklaşırlar ve sonraki önerme ne kadar yaklaşmaları gerektiğini söyler.

@fig:kam-divisors, rezonanssız bir vektörü rezonanslı bir vektörle karşılaştırıyor.

::: figure fig:kam-divisors {fig=c8-kam-divisors width=0.95}
$\nu = (1, \alpha)$ için, logaritmik ölçeklerde, $0 < \lvert z\rvert \le m$ için $\lvert\langle z, \nu\rangle\rvert$'nin en küçük değeri. (a) $\alpha = (\sqrt5 - 1)/2$ altın sayısı için en küçük değer $0.38/m$ doğrusunun üstünde kalır. (b) $\alpha = 3/5$ rasyonel sayısı için $m = 5$'ten itibaren $0$'dır ve grafik orada durur.
:::

## Diofant frekanslar

::: definition def:kam-diophantine (Diofant koşulu)
Bir $\nu \in \mathbb{R}^n$ vektörü
$$ \lvert\langle z, \nu\rangle\rvert \ge \frac\gamma{\lvert z\rvert^\tau} \qquad \text{şunların hepsi için: } z \in \mathbb{Z}^n , \; z \ne 0 , $$ {#eq:kam-diophantine}
eşitsizliğini sağlıyorsa, $\nu$'nün $\gamma > 0$ ve $\tau > 0$ sabitleriyle **Diofant koşulu**nu (Diophantine condition) sağladığı söylenir; burada $\lvert z\rvert = \max_j\lvert z_j\rvert$'dir. $\nu$'nün Diofant olduğunu da söyleriz.
:::

::: lean def:kam-diophantine
:::

Bundan sonra $\tau$ bu üstür. @sec:kam-averaging kısmının yavaş zamanı değildir.

::: proposition prop:kam-dirichlet (Dirichlet: küçük bölenler her zaman vardır)
$n \ge 2$, $\nu \in \mathbb{R}^n$ ve $\lvert\nu\rvert_1 = \lvert\nu_1\rvert + \cdots + \lvert\nu_n\rvert$ olsun. Her $N \ge 1$ tam sayısı için, $0 < \lvert z\rvert \le N$ olan ve şu eşitsizliği sağlayan bir $z \in \mathbb{Z}^n$ vardır:
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-dirichlet}
Demek ki hiçbir vektör @eq:kam-diophantine koşulunu $\tau < n - 1$ ile sağlamaz.
:::

::: proof
Elemanları $\{0, 1, \dots, N\}$'de olan $(N + 1)^n$ tane $w$ vektörünü ele alın. $\langle w, \nu\rangle$ sayıları $N\lvert\nu\rvert_1$ uzunluğunda bir aralıktadır. Onu $(N + 1)^n - 1$ eşit parçaya bölün. İki farklı $w$ ve $w'$ vektörünün sayıları aynı parçadadır. O zaman $z = w - w'$, $0$ değildir, $\lvert z\rvert \le N$'dir ve
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{N\lvert\nu\rvert_1}{(N + 1)^n - 1} \le \frac{N\lvert\nu\rvert_1}{N^n} = \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-pigeonhole}
$\nu$, @eq:kam-diophantine koşulunu $\tau < n - 1$ ile sağlasaydı bütün $N$'ler için $\gamma N^{-\tau} \le \lvert\nu\rvert_1N^{-(n - 1)}$ olurdu. Bu, büyük $N$ için yanlıştır.
:::

::: lean prop:kam-dirichlet
:::

::: proposition prop:kam-diophantine-measure (Vektörlerin çoğu Diofant'tır)
$\tau > n - 1$ olsun. @eq:kam-diophantine koşulunu hiçbir $\gamma > 0$ için sağlamayan bütün $\nu \in \mathbb{R}^n$'lerin kümesi sıfır ölçülüdür.
:::

::: lean prop:kam-diophantine-measure
:::

Bunu @exr:kam-diophantine-measure alıştırmasında ispatlarsınız. Sabit bir $z$ için kötü vektörler, bir hiperdüzlemin etrafındaki $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ dilimindedir. Dilimler sonsuz sayıda ve yoğundur, ama bir yuvardaki toplam hacimleri en çok $\gamma$'nın bir sabit katıdır. @fig:kam-diophantine onları $n = 2$ için gösteriyor.

::: figure fig:kam-diophantine {fig=c8-kam-diophantine width=0.7}
$n = 2$ için $\nu$ vektörlerinin birim karesi. Her gri şerit, $\gamma = 0.1$, $\tau = 1.5$ ve $\lvert z\rvert \le 12$ ile, bir $z$ için $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ olan vektörleri tutar. Şeritler $0$'dan geçer ve $\lvert z\rvert$ büyüdükçe incelir. Geriye kalan beyazdır. Vurgulu doğrunun eğimi altın sayıdır ve $0$'dan uzakta doğru beyaz kısımda ilerler.
:::

Bütün şeritlerin birleşimi tuhaftır. Rezonanslı vektörlerin yoğun bir kümesini içerdiğinden açık ve yoğundur, yine de ölçüsü küçüktür. Burada "çoğu" sözcüğünün iki anlamı birbirinden ayrılır.

::: example ex:kam-golden (Altın sayı)
$\alpha = (\sqrt5 - 1)/2$ ile $\nu = (1, \alpha)$ olsun. Bu vektör $\tau = n - 1 = 1$ ile Diofant'tır; bu, @prop:kam-dirichlet önermesinin izin verdiği en küçük değerdir. @exr:kam-golden alıştırmasında $\gamma = (3 - \sqrt5)/2 \approx 0.382$'nin mümkün olduğunu ispatlarsınız. Rekorlar Fibonacci sayılarından gelir.

| $\lvert z\rvert$ | 1 | 2 | 3 | 5 | 8 | 13 |
| --- | --- | --- | --- | --- | --- | --- |
| $z$ | $(1, -1)$ | $(-1, 2)$ | $(-2, 3)$ | $(-3, 5)$ | $(-5, 8)$ | $(-8, 13)$ |
| $\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.2361 | 0.1459 | 0.0902 | 0.0557 | 0.0344 |
| $\lvert z\rvert\cdot\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.4721 | 0.4377 | 0.4508 | 0.4458 | 0.4477 |
:::

## Lindstedt serisi

Bir frekans için Diofant koşulunun yapacak bir işi yoktur. Ama Lindstedt'in düşüncesi orada şimdiden görünür: frekansı da çözümle birlikte $\varepsilon$'un kuvvetlerine açın.

::: definition def:kam-lindstedt-series (Lindstedt serisi)
$x'' + x = \varepsilon f(x, x')$ olsun. $x(0) = A$ ve $x'(0) = 0$ olan periyodik çözüm için, denklemi $\varepsilon$'un her mertebesinde çözen
$$ x = x_0(s) + \varepsilon x_1(s) + \varepsilon^2x_2(s) + \cdots , \qquad \nu = 1 + \varepsilon\nu_1 + \varepsilon^2\nu_2 + \cdots , \qquad s = \nu t , $$ {#eq:kam-lindstedt}
kuvvet serileri çiftine, bütün $x_k$'lerin $s$'ye göre periyodu $2\pi$ olmak üzere, bir **Lindstedt serisi** (Lindstedt series) denir.
:::

::: lean def:kam-lindstedt-series
:::

::: algorithm alg:kam-lindstedt (Lindstedt serisinin bir mertebesi)
*Girdi:* $x_0, \dots, x_{k-1}$ ve $\nu_1, \dots, \nu_{k-1}$ terimleri.

1. @eq:kam-lindstedt serilerini $\nu^2x_{ss} + x = \varepsilon f(x, \nu x_s)$'de yerine koyun ve $\varepsilon^k$'li terimleri toplayın. Bu, $x_k'' + x_k = r_k(s)$ verir; burada $r_k$, bilinmeyen $\nu_k$ sayısını içerir.
2. $\nu_k$'yi, $r_k$'nin $\cos s$'li terimi olmayacak biçimde seçin. $\sin s$'li bir terim kalırsa durun: böyle bir seri yoktur.
3. $x_k(0) = 0$ ve $x_k'(0) = 0$ ile $x_k$'yi, her seferinde bir Fourier terimi için, çözün.

*Çıktı:* $\nu_k$ ve $x_k$.
:::

2\. adım seküler terimleri giderir. Frekansı $1$ olan bir osilatör üzerindeki $\cos s$ kuvveti $\frac12s\sin s$ çözümünü verir ve bu periyodik değildir. Bu, @prop:kam-homological önermesinin $\langle z, \nu\rangle = 0$ durumunun başka bir biçimidir.

::: proposition prop:kam-lindstedt-duffing (Duffing osilatörünün frekansı)
$x(0) = A$, $x'(0) = 0$ ile $x'' + x + \varepsilon x^3 = 0$ olsun ve $\delta = \varepsilon A^2 \ge 0$ olsun. Lindstedt serisi şöyle başlar:
$$ \nu = 1 + \tfrac38\varepsilon A^2 + O(\varepsilon^2) , \qquad x = A\cos s + \varepsilon\,\frac{A^3}{32}(\cos 3s - \cos s) + O(\varepsilon^2) . $$ {#eq:kam-duffing-series}
Gerçek frekans şunu sağlar:
$$ 1 + \tfrac38\delta - \tfrac{57}{256}\delta^2 \le \nu \le 1 + \tfrac38\delta . $$ {#eq:kam-duffing-bounds}
:::

::: lean prop:kam-lindstedt-duffing
:::

Bunu @exr:kam-duffing alıştırmasında ispatlarsınız. Sınırlar önemlidir: formal bir seriyi gerçek frekans hakkında bir ifadeye dönüştürürler. Paket onları @prop:phpl-period önermesinin periyot integraliyle kontrol eder.

```go file=examples/C8/kam/kam.go region=duffing
force := func(x float64) float64 { return -x - eps*x*x*x }
step := func(x, v, h float64) (float64, float64) {
    k1, l1 := v, force(x)
    k2, l2 := v+h/2*l1, force(x+h/2*k1)
    k3, l3 := v+h/2*l2, force(x+h/2*k2)
    k4, l4 := v+h*l3, force(x+h*k3)
    return x + h/6*(k1+2*k2+2*k3+k4), v + h/6*(l1+2*l2+2*l3+l4)
}
t, x, v := math.Pi/2/(1+3*eps*a*a/8), a, 0.0
for i := 0; i < m; i++ {
    x, v = step(x, v, t/float64(m))
}
for i := 0; i < 20 && math.Abs(x) > 1e-14*a; i++ {
    s := -x / v
    x, v = step(x, v, s)
    t += s
}
return math.Pi / 2 / t
```

| $\varepsilon$ | $A$ | $\nu$ | $1 + \frac38\varepsilon A^2$ | fark |
| --- | --- | --- | --- | --- |
| 0.01 | 1 | 1.003742 | 1.003750 | 0.000008 |
| 0.1 | 1 | 1.036717 | 1.037500 | 0.000783 |
| 0.1 | 2 | 1.138908 | 1.150000 | 0.011092 |
| 0.1 | 3 | 1.289811 | 1.337500 | 0.047689 |
| 1 | 1 | 1.317776 | 1.375000 | 0.057224 |

@fig:kam-duffing şeklinin gösterdiği gibi, birinci mertebe, eğrilerin harmonik hareketten çok uzaklaştığı yerde bile frekans için iyidir.

::: figure fig:kam-duffing {fig=c8-kam-duffing width=0.95}
$x'' + x + \varepsilon x^3 = 0$ Duffing osilatörü. (a) $\varepsilon A^2$'ye karşı frekans (vurgulu), birinci mertebe $1 + \frac38\varepsilon A^2$ (kesikli) ve @eq:kam-duffing-bounds alt sınırı (açık renkli). (b) $\varepsilon = 0.1$ ve $A = 3$ için çözüm (vurgulu), yanlış $1$ frekansıyla $A\cos t$ eğrisi (açık renkli) ve $\nu_* = 1 + \frac38\varepsilon A^2$ ile $A\cos(\nu_*t)$ (kesikli).
:::

İki ya da daha çok frekansla Lindstedt serisinin her mertebede @prop:kam-homological önermesindeki paydaları vardır. Seriler etkilerin bir açık kümesi üzerinde yakınsasaydı sistemin $n$ integrali olurdu. Poincaré'nin bir teoremi gereğince bu genel olarak yanlıştır [@poincare1892] ve bunun bir durumunu @exr:kam-poincare alıştırmasında ispatlarsınız. Geriye, sabit bir Diofant frekans vektörü için yakınsayıp yakınsamadıkları sorusu kalır.

::: check chk:kam-small-divisors
1. @eq:kam-homological denklemini $h = \cos\varphi_1 + \cos(\varphi_1 - \varphi_2)$ ve $\nu = (1, \alpha)$ için çözün. Hangi $\alpha$ için çözüm yoktur?
2. $\nu = (1, \sqrt2, 1 + \sqrt2)$ Diofant mıdır?
3. Sönümlü $x'' + x = -\varepsilon x'$ denklemi için @alg:kam-lindstedt içinde ne ters gider?
:::
