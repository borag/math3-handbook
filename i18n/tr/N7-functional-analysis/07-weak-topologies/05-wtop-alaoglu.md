---
title: "Banach-Alaoglu teoremi"
source: content/N7-functional-analysis/07-weak-topologies/05-wtop-alaoglu.md
source_hash: "059fe611"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G1, Kısım 9.4'te, bu cildin sıradaki teoremi, yani **Banach-Alaoglu teoremi**ni (Banach-Alaoglu theorem), Tychonoff teoremiyle ispatlayacağına söz verdi. İspat, $X^*$'ın kapalı birim yuvarını, $X$'in her vektörü için bir aralık olmak üzere, kompakt aralıkların bir çarpımının kapalı bir alt kümesi olarak yerleştirir.

::: theorem thm:wtop-alaoglu (Banach-Alaoglu teoremi)
$X$ bir normlu uzay olsun. Dualin $\overline{B}_{X^*}$ kapalı birim yuvarı zayıf-yıldız topolojisinde kompakttır.
:::

::: proof
Her $x \in X$ için $I_x = [-\lVert x \rVert, \lVert x \rVert]$ olsun ve şu uzayı alın:
$$ P = \prod_{x \in X} I_x , $$
çarpım topolojisiyle (@def:spq-product). $P$'nin bir $p$ noktası, $X$ üzerinde, her $x$ için $|p(x)| \le \lVert x \rVert$ olan bir fonksiyondur. Her $I_x$ kompakttır, dolayısıyla @thm:tych-tychonoff gereğince $P$ kompakttır.

Adım 1: yuvar $P$'nin içindedir. Her $f \in \overline{B}_{X^*}$ için $|f(x)| \le \lVert x \rVert$'tir, dolayısıyla $f$, $P$'nin bir noktasıdır. $\iota$, $\overline{B}_{X^*}$'ın $P$'ye bu içerme dönüşümü olsun. Zayıf-yıldız topolojisi $f \mapsto f(x)$ dönüşümlerinin başlangıç topolojisidir ve çarpım topolojisi $p \mapsto p(x)$ izdüşümlerinin başlangıç topolojisidir. Bu dönüşümler $\overline{B}_{X^*}$ üzerinde çakışır, dolayısıyla $\iota$, zayıf-yıldız topolojisiyle $\overline{B}_{X^*}$'dan, $P$'nin alt uzay topolojisiyle $\iota(\overline{B}_{X^*})$ görüntüsü üzerine bir homeomorfizmadır.

Adım 2: görüntü kapalıdır. Bir $p \in P$ noktası, ancak ve ancak $p$ doğrusal ise görüntüdedir, çünkü o zaman $|p(x)| \le \lVert x \rVert$, $p \in \overline{B}_{X^*}$ verir. Demek ki görüntü şu kümelerin kesişimidir:
$$ \{ p \in P : p(x + y) = p(x) + p(y) \} , \qquad \{ p \in P : p(t x) = t \, p(x) \} , $$
bütün $x, y \in X$ ve $t \in \mathbb{R}$ için. $p \mapsto p(x)$ izdüşümleri süreklidir, dolayısıyla bu kümelerin her biri $\mathbb{R}$'ye giden iki sürekli dönüşümün çakıştığı kümedir ve kapalıdır.

Adım 3: görüntü kompakttır. Kompakt bir uzayın kapalı bir alt kümesi kompakttır (@thm:tcpt-closed-subset), dolayısıyla $\iota(\overline{B}_{X^*})$ kompakttır. Onun homeomorf görüntüsü olan $\overline{B}_{X^*}$ de kompakttır.
:::

::: lean thm:wtop-alaoglu
:::

Karmaşık skalerler için aynı ispat, aralıkların yerine $\mathbb{C}$'nin $\{ |z| \le \lVert x \rVert \}$ diskleriyle işler. @fig:wtop-alaoglu içindeki resim, 1. adımı $X = \mathbb{R}^2$ ve üç vektör için gösteriyor.

::: figure fig:wtop-alaoglu {fig=n7-wtop-alaoglu width=0.6}
Öklid düzleminin dual yuvarının, $f \mapsto (f(e_1), f(e_2), f(e_1 + e_2))$ ile üç aralığın $[-1, 1] \times [-1, 1] \times [-\sqrt2, \sqrt2]$ çarpımının içine gönderilmiş hâli. Görüntü, düz bir eliptik disktir. 2. adımın doğrusal koşullarından biri olan $p_3 = p_1 + p_2$ düzleminde yatar.
:::

Teoremin kısa bir biçimi vardır: $X^*$'ın her sınırlı zayıf-yıldız kapalı alt kümesi zayıf-yıldız kompakttır. Böyle bir küme bir $r \overline{B}_{X^*}$ yuvarının içindedir ve bu yuvar, $\overline{B}_{X^*}$'ın $f \mapsto r f$ zayıf-yıldız homeomorfizması altındaki görüntüsü olarak zayıf-yıldız kompakttır. Onun kapalı bir alt kümesi kompakttır. Demek ki kompakt bir $K$ Hausdorff uzayı üzerindeki Radon olasılık ölçüleri $C(K)^*$'ın zayıf-yıldız kompakt bir alt kümesini oluşturur. Bunlar, $\nu(1) = 1$ olan ve her $u \ge 0$ için $\nu(u) \ge 0$ olan $\nu \in \overline{B}_{C(K)^*}$'lardır ve bu koşullar zayıf-yıldız kapalı bir küme tanımlar.

## Ayrılabilir uzaylar ve diziler

Kompaktlık, @thm:fil-compact-nets gereğince her ağın yakınsak bir alt ağını verir. Her zaman yakınsak bir alt dizi vermez. $\ell^\infty$ üzerinde $e_n^*(x) = x_n$ olsun; bu, normu $1$ olan bir fonksiyoneldir. Herhangi bir $(e_{n_k}^*)$ alt dizisi için, $x_{n_k} = (-1)^k$ olan ve öteki terimleri $0$ olan $x$ dizisi $e_{n_k}^*(x) = (-1)^k$ verir ve bu yakınsamaz. Demek ki kompakt $\overline{B}_{(\ell^\infty)^*}$ kümesindeki $(e_n^*)$ dizisinin zayıf-yıldız yakınsak hiçbir alt dizisi yoktur. Sayılabilir yoğun bir küme bu sorunu ortadan kaldırır.

::: proposition prop:wtop-sequential (Ayrılabilir uzaylar)
$X$ ayrılabilir bir normlu uzay ve $(x_k)$, $\overline{B}_X$ içinde yoğun bir dizi olsun.

1. $d(f, g) = \sum_k 2^{-k} |f(x_k) - g(x_k)|$ fonksiyonu $\overline{B}_{X^*}$ üzerinde bir metriktir ve topolojisi zayıf-yıldız topolojisidir.
2. $X^*$ içindeki her sınırlı dizinin zayıf-yıldız yakınsak bir alt dizisi vardır.
:::

::: lean prop:wtop-sequential
:::

@exr:wtop-sequential ispatı ister. 2\. madde doğrudan bir köşegen akıl yürütmesiyle de ispatlanabilir. $(f_n)$ sınırlı olsun. $f_n(x_1)$ sayıları sınırlıdır, dolayısıyla bir alt dizi $x_1$'de yakınsar. Onun bir alt dizisi $x_2$'de yakınsar ve bu böyle sürer. Köşegen dizi her $x_k$'de yakınsar ve normlar üzerindeki bir sınır her $x \in X$'te yakınsamayı verir.

$\ell^\infty$ uzayı ayrılabilir değildir (@prop:bsp-ellinfty-nonseparable), dolayısıyla yukarıdaki örnek önermeyle çelişmez.

## Değişmez ölçüler

$K$ kompakt bir metrik uzay ve $\tau \colon K \to K$ sürekli olsun. $K$ üzerindeki bir $\mu$ Radon olasılık ölçüsü, her $u \in C(K)$ için $\int u \circ \tau \, d\mu = \int u \, d\mu$ ise $\tau$ altında değişmezdir. Çemberin bir dönmesi için Lebesgue ölçüsü değişmezdir. Sıradaki önerme, her sürekli dönüşüm için, zayıf-yıldız limit olarak bir değişmez ölçü bulur.

::: proposition prop:wtop-invariant-measure (Değişmez ölçüler)
$K$ kompakt bir metrik uzay ve $\tau \colon K \to K$ sürekli olsun. $K$ üzerinde $\tau$ altında değişmez olan bir Radon olasılık ölçüsü vardır.
:::

::: proof
$x_0 \in K$ alın ve yörüngenin ampirik ölçüleri $\mu_n = \frac1n \sum_{j=0}^{n-1} \delta_{\tau^j x_0}$ olsun. Her $\mu_n$, $\mu_n(1) = 1$ olan pozitif bir fonksiyoneldir, dolayısıyla $\overline{B}_{C(K)^*}$ içindedir. $C(K)$ uzayı @cor:sw-separable gereğince ayrılabilirdir. @prop:wtop-sequential gereğince bir $\mu_{n_k}$ alt dizisi bir $\mu \in C(K)^*$'a zayıf-yıldız yakınsar. $u \ge 0$ ise $\mu(u) = \lim_k \mu_{n_k}(u) \ge 0$ olur ve $\mu(1) = 1$'dir. Demek ki $\mu$ pozitif bir fonksiyoneldir ve @thm:rmk-dual gereğince bir Radon olasılık ölçüsüdür. $u \in C(K)$ için toplam teleskopiktir:
$$ \Big| \int u \circ \tau \, d\mu_n - \int u \, d\mu_n \Big| = \frac1n \big| u(\tau^n x_0) - u(x_0) \big| \le \frac{2 \lVert u \rVert_\infty}{n} . $$
Alt dizi boyunca sol taraf $\big| \int u \circ \tau \, d\mu - \int u \, d\mu \big|$ sayısına, sağ taraf $0$'a yakınsar.
:::

::: lean prop:wtop-invariant-measure
:::

Uçları bir çember olacak biçimde yapıştırılmış $[0, 1)$ üzerinde $1$ modülüne göre $\tau x = x + \theta$ dönmesi için ampirik ölçüler hesaplanabilir. Sıradaki algoritma onları $\cos(2 \pi k x)$ fonksiyonlarıyla eşleştirir.

::: algorithm alg:wtop-empirical (Bir dönmenin ampirik ölçüleri)
1. girdi: $\theta$, bir $x_0$ başlangıç noktası, noktaların $n$ sayısı ve en büyük $m$ frekansı
2. $j = 0, \dots, n - 1$ için, $x_{j+1}$, $x_j + \theta$ eksi onun tam kısmı olsun
3. $k = 1, \dots, m$ için $c_k = \frac1n \sum_{j=0}^{n-1} \cos(2 \pi k x_j)$ değerini, yani $\cos(2 \pi k x)$'in $\mu_n$'ye göre integralini döndürün
:::

```go file=examples/N7/weak/weak.go region=empirical
c := make([]float64, m)
x := x0
for j := 0; j < n; j++ {
    for k := 1; k <= m; k++ {
        c[k-1] += math.Cos(2 * math.Pi * float64(k) * x)
    }
    x += theta
    x -= math.Floor(x)
}
for k := range c {
    c[k] /= float64(n)
}
```

$x_0 = 0$ için toplam, oranı $e^{2 \pi i k \theta}$ olan bir geometrik toplamın gerçek kısmıdır. Demek ki $k \theta$ bir tam sayı değilse şu geçerlidir:
$$ |c_k| \le \frac{1}{n \, |\sin(\pi k \theta)|} $$ {#eq:wtop-geometric}
İrrasyonel bir $\theta$ için her $c_k$, $0 = \int_0^1 \cos(2 \pi k x) \, dx$ değerine yakınsar. @exr:wtop-empirical-compute, zayıf-yıldız limiti belirlemek için bunu kullanır.

::: check chk:wtop-alaoglu
1. $X = \mathbb{R}$ olsun. $\overline{B}_{X^*}$'ı ve @thm:wtop-alaoglu ispatındaki $P$ kümesini yalnızca $x = 1$ ve $x = 2$ vektörleri için betimleyin.
2. $\ell^1 = c_0^*$'ın kapalı birim yuvarı zayıf-yıldız topolojisinde kompakt mıdır? Normda kompakt mıdır?
3. $K = [0, 1]$ üzerinde $\tau x = x^2$ olsun. İki farklı değişmez olasılık ölçüsü bulun.
:::
