---
title: Kümülant üreten fonksiyon ve Legendre dönüşümü
source: content/P3-probability-theory/08-large-deviations/02-ldev-legendre.md
source_hash: "2674ba27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:lln-chernoff-coin içinde Chernoff sınırının üssü $\sup_t \big(ta - \log M(t)\big)$ idi. Bu kısım, bu formülün iki parçasına adlarını ve özelliklerini verir ve bunları dört yaygın dağılım için hesaplar.

## Çözümlü bir örnek

$X$, ortalaması $1$ olan Poisson dağılımına sahip olsun. Moment üreten fonksiyonu $M(\theta) = \sum_k e^{\theta k} e^{-1}/k! = e^{e^\theta - 1}$ olur, yani $\log M(\theta) = e^\theta - 1$. $x = 2$ için
$$ g(\theta) = 2\theta - (e^\theta - 1) $$
fonksiyonunun türevi $2 - e^\theta$ olur ve bu türev $\theta = \log 2$ noktasında $0$ olur. Orada $g$ en büyük değeri olan $2 \log 2 - 1 = 0.386294$ değerini alır. Go fonksiyonu `Rate`, sayısal bir aramayla aynı en büyük değeri $0.386294$ olarak $\theta = 0.693147$ noktasında bulur. $x = 0.5$ için en büyük değer $\theta = -\log 2$ noktasındadır ve değeri $\frac12 - \frac12 \log 2 = 0.153426$ olur.

@fig:ldev-legendre içindeki resim, en büyük değerin ne anlama geldiğini gösterir. $g(\theta) = \theta x - \log M(\theta)$ sayısı, $\theta \mapsto \theta x$ doğrusunun $\log M$ grafiğinin üstündeki yüksekliğidir. En büyük yükseklik, grafiğin eğiminin doğrunun eğimi olan $x$'e eşit olduğu noktadadır.

::: figure fig:ldev-legendre {fig=p3-ldev-legendre width=1.0 panels=2}
Ortalaması $1$ olan Poisson dağılımı için Legendre dönüşümü. (a) $\Lambda(\theta) = e^\theta - 1$ dışbükey fonksiyonu ve $\theta \mapsto 2\theta$ doğrusu. İkisi arasındaki en büyük fark $\theta = \log 2$ noktasındadır. Orada $\Lambda$'nın eğimi $2$'dir ve farkın büyüklüğü $I(2) = 0.386$ olur. (b) Ortalama $1$'de $0$ olan $I(x) = x \log x - x + 1$ fonksiyonu ve $(2, I(2))$ noktası.
:::

## Kümülant üreten fonksiyon

::: definition def:ldev-cumulant (Kümülant üreten fonksiyon)
$X$ gerçek değerli bir rastgele değişken olsun. Onun **kümülant üreten fonksiyon**u (cumulant generating function)
$$ \Lambda(\theta) = \log \mathbb{E}\big[e^{\theta X}\big] , \qquad \theta \in \mathbb{R} , $$
ile verilir ve değerlerini $(-\infty, \infty]$ içinden alır. Tanım kümesi $D_\Lambda = \{\theta : \Lambda(\theta) < \infty\}$ kümesidir.
:::

Yani $\Lambda = \log M$ olur. Burada $M$, @def:mgf içindeki moment üreten fonksiyondur ve $M$'nin sonsuz olduğu yerde $\Lambda(\theta) = \infty$ olur. Bağımsız $X$ ve $Y$ için @thm:mgf-sum-independent gereğince $\Lambda_{X + Y} = \Lambda_X + \Lambda_Y$ olur. Bu yüzden $X$'in $n$ bağımsız kopyasının toplamı $S_n$, $n \Lambda$ kümülant üreten fonksiyonuna sahiptir. Ad, $0$ noktasındaki Taylor serisinden gelir: serinin katsayıları kümülantlardır ve ilk ikisi ortalama ile varyanstır.

::: proposition prop:ldev-convex (Kümülant üreten fonksiyonun dışbükeyliği)
$\Lambda$, $X$'in kümülant üreten fonksiyonu olsun.

1. $\Lambda(0) = 0$ olur ve her $\theta$ için $\Lambda(\theta) > -\infty$ olur.
2. $\Lambda$ dışbükeydir: $0 < a < 1$ için $\Lambda(a\theta_1 + (1 - a)\theta_2) \le a\Lambda(\theta_1) + (1 - a)\Lambda(\theta_2)$ olur. Bu yüzden $D_\Lambda$, $0$'ı içeren bir aralıktır.
3. $0$, $D_\Lambda$'nın bir iç noktasıysa $X$'in her mertebeden momenti vardır, $\Lambda$'nın $D_\Lambda$'nın içinde her mertebeden türevi vardır, $\Lambda'(0) = \mathbb{E} X$ ve $\Lambda''(0) = \operatorname{Var} X$ olur.
4. $X$ integrallenebilirse her $\theta$ için $\Lambda(\theta) \ge \theta \, \mathbb{E} X$ olur.
:::

::: proof
1. $\mathbb{E}[e^{0 \cdot X}] = 1$ olur ve $e^{\theta X} > 0$ olduğundan $\mathbb{E}[e^{\theta X}] > 0$ olur.
2. $p = 1/a$ ve $q = 1/(1 - a)$ olsun. Bunlar eşlenik üslerdir. $f = e^{a\theta_1 X}$ ve $g = e^{(1 - a)\theta_2 X}$ için Hölder eşitsizliği (@thm:lsp-holder) şunu verir:
$$ \mathbb{E}\big[e^{(a\theta_1 + (1 - a)\theta_2) X}\big] \le \big(\mathbb{E}[e^{\theta_1 X}]\big)^{a} \big(\mathbb{E}[e^{\theta_2 X}]\big)^{1 - a} . $$
Logaritma alın. $\theta_1$ ve $\theta_2$, $D_\Lambda$ içindeyse sağ taraf sonludur. Bu yüzden ikisinin arasındaki her nokta $D_\Lambda$ içindedir.
3. Momentler ve $0$ noktasındaki türevler @thm:mgf-moments teoreminden gelir: $M'(0) = \mathbb{E} X$ ve $M''(0) = \mathbb{E} X^2$ olur. Böylece $\Lambda'(0) = M'(0)/M(0) = \mathbb{E} X$ ve $\Lambda''(0) = M''(0) - M'(0)^2 = \operatorname{Var} X$ olur. $\theta_0$, $D_\Lambda$'nın başka bir iç noktası olsun. $\nu(dx) = e^{\theta_0 x} \mu_X(dx) / M(\theta_0)$ dağılımının moment üreten fonksiyonu $t \mapsto M(\theta_0 + t)/M(\theta_0)$ olur ve bu fonksiyon $t = 0$ yakınında sonludur. Aynı teorem $\nu$ için uygulandığında $M$'nin $\theta_0$ noktasında her mertebeden türevi olduğu görülür. $\Lambda = \log M$ için de aynısı geçerlidir.
4. $e^{\theta x}$ fonksiyonu $x$'e göre dışbükeydir, bu yüzden Jensen eşitsizliği (@thm:jensen) $\mathbb{E}[e^{\theta X}] \ge e^{\theta \mathbb{E} X}$ verir.
:::

Cauchy dağılımı gibi $D_\Lambda = \{0\}$ olan bir dağılım için bu türden üstel sınırlar yoktur. Bölümün geri kalanında çoğunlukla $0$'ın $D_\Lambda$'nın bir iç noktası olduğunu varsayarız. Yani bir $(-h, h)$ aralığındaki her $\theta$ için $\mathbb{E}[e^{\theta X}] < \infty$ olur. Bu, $X$ sınırlı olduğunda ve Poisson, normal, üstel ve gama dağılımları için geçerlidir.

## Legendre dönüşümü

::: definition def:ldev-rate (Legendre dönüşümü ve oran fonksiyonu)
$\Lambda$, $X$'in kümülant üreten fonksiyonu olsun. Onun **Legendre dönüşümü** (Legendre transform)
$$ I(x) = \sup_{\theta \in \mathbb{R}} \big( \theta x - \Lambda(\theta) \big) , \qquad x \in \mathbb{R} , $$ {#eq:ldev-rate}
ile verilir ve değerlerini $[0, \infty]$ içinden alır. $I$'ya $X$'in ya da dağılımının **oran fonksiyonu** (rate function) deriz.
:::

$D_\Lambda$ dışında $\Lambda(\theta) = \infty$ olduğundan supremum aslında $D_\Lambda$ üzerinden alınır. P1'deki $-\log \inf_{t \ge 0} e^{-ta} M(t)$ üssü, $\sup_{t \ge 0} (ta - \Lambda(t))$ ifadesine eşittir. Bu, aynı supremumun yalnızca $t \ge 0$ üzerinden alınmış hâlidir. Sonraki önermenin 3. maddesi, $a$ ortalamanın üstündeyken ikisinin aynı olduğunu gösterir.

::: proposition prop:ldev-rate-properties (Oran fonksiyonunun özellikleri)
$X$'in kümülant üreten fonksiyonu $\Lambda$ olsun ve $0$, $D_\Lambda$'nın içinde olsun. $m = \mathbb{E} X$ olsun.

1. $I$ dışbükeydir ve alttan yarı süreklidir: $x_k \to x$ iken $I(x) \le \liminf_k I(x_k)$ olur. Ayrıca $I \ge 0$ olur.
2. $I(m) = 0$ olur ve $x \ne m$ için $I(x) > 0$ olur.
3. $x \ge m$ için $I(x) = \sup_{\theta \ge 0} (\theta x - \Lambda(\theta))$ olur ve $I$, $[m, \infty)$ üzerinde azalmayandır. $x \le m$ için $I(x) = \sup_{\theta \le 0} (\theta x - \Lambda(\theta))$ olur ve $I$, $(-\infty, m]$ üzerinde artmayandır.
4. $\theta$, $D_\Lambda$'nın bir iç noktasıysa ve $\Lambda'(\theta) = x$ ise $I(x) = \theta x - \Lambda(\theta)$ olur.
:::

::: proof
1. Her $\theta \in D_\Lambda$ için $x \mapsto \theta x - \Lambda(\theta)$ fonksiyonu afindir. Afin fonksiyonların supremumu dışbükeydir ve alttan yarı süreklidir: $x_k \to x$ ise her $\theta$ için $\liminf_k I(x_k) \ge \lim_k (\theta x_k - \Lambda(\theta)) = \theta x - \Lambda(\theta)$ olur ve $\theta$ üzerinden supremum alırız. $\theta = 0$ seçimi $I \ge 0$ verir.
2. @prop:ldev-convex önermesinin 4. maddesi gereğince her $\theta$ için $\theta m - \Lambda(\theta) \le 0$ olur. Bu yüzden $I(m) \le 0$ olur ve $I(m) = 0$ bulunur. $x > m$ olsun. $\Lambda(0) = 0$ ve $\Lambda'(0) = m$ olduğundan $\Lambda(\theta) = \theta m + o(\theta)$ olur. Böylece küçük $\theta > 0$ için $\theta x - \Lambda(\theta) = \theta (x - m) + o(\theta) > 0$ olur. $x < m$ durumunda küçük $\theta < 0$ kullanılır.
3. $x \ge m$ ve $\theta < 0$ olsun. O zaman $\theta x - \Lambda(\theta) \le \theta m - \Lambda(\theta) \le 0$ olur. Bu yüzden negatif $\theta$ değerleri, supremumu $\theta = 0$ noktasındaki $0$ değerinin üstüne çıkaramaz. $m \le x \le y$ ve $\theta \ge 0$ için $\theta x - \Lambda(\theta) \le \theta y - \Lambda(\theta)$ olur, dolayısıyla $I(x) \le I(y)$ olur. $x \le m$ durumu, işaretler çevrilerek aynı şekilde gösterilir.
4. @prop:ldev-convex gereğince $\theta \mapsto \theta x - \Lambda(\theta)$ fonksiyonu içbükeydir ve türevi $\theta$ iç noktasında $0$'dır. Bir aralıkta içbükey bir fonksiyon, türevinin $0$ olduğu yerde en büyük değerini alır. Bu yüzden supremum $\theta$ noktasında alınır.
:::

4\. madde, $I$'yı hesaplama yöntemidir: $\Lambda'(\theta) = x$ denklemini $\theta$ için çözün. 3. madde, Chernoff sınırının üssünün $a \ge m$ için $I(a)$ olduğunu gösterir.

## Dört oran fonksiyonu

::: proposition prop:ldev-rate-table (Yaygın dağılımların oran fonksiyonları)
Aşağıdaki dağılımların kümülant üreten fonksiyonu $\Lambda$ ve oran fonksiyonu $I$ gösterildiği gibidir. Verilen aralıkların dışında $I = \infty$ olur.

| dağılım | $\Lambda(\theta)$ | $I(x)$ | $x$ aralığı |
| --- | --- | --- | --- |
| $\mathbb{P}(X = 1) = p$ olan Bernoulli | $\log(1 - p + p e^\theta)$ | $x \log \frac{x}{p} + (1 - x) \log \frac{1 - x}{1 - p}$ | $0 \le x \le 1$ |
| Poisson, ortalama $\lambda$ | $\lambda (e^\theta - 1)$ | $x \log \frac{x}{\lambda} - x + \lambda$ | $x \ge 0$ |
| normal, ortalama $m$, varyans $\sigma^2$ | $m\theta + \sigma^2 \theta^2 / 2$ | $(x - m)^2 / (2\sigma^2)$ | $x \in \mathbb{R}$ |
| üstel, hız $\lambda$ | $\theta < \lambda$ için $-\log(1 - \theta/\lambda)$ | $\lambda x - 1 - \log(\lambda x)$ | $x > 0$ |

Burada $0 \log 0 = 0$ olur ve üstel dağılımda $\theta \ge \lambda$ için $\Lambda(\theta) = \infty$ olur.
:::

::: proof
Moment üreten fonksiyonlar $1 - p + pe^\theta$, $e^{\lambda(e^\theta - 1)}$, $e^{m\theta + \sigma^2\theta^2/2}$ ve $\theta < \lambda$ için $\lambda/(\lambda - \theta)$ olur (@def:mgf). Her aralığın içindeki $x$ için $\Lambda'(\theta) = x$ denklemini çözün ve @prop:ldev-rate-properties önermesinin 4. maddesini kullanın.

- Bernoulli, $0 < x < 1$: $pe^\theta/(1 - p + pe^\theta) = x$ denkleminden $e^\theta = \frac{x(1 - p)}{p(1 - x)}$ ve $1 - p + pe^\theta = \frac{1 - p}{1 - x}$ bulunur. Bu, @ex:lln-chernoff-coin içindeki hesapla aynıdır.
- Poisson, $x > 0$: $\lambda e^\theta = x$ denkleminden $\theta = \log(x/\lambda)$ bulunur ve $\theta x - \lambda(e^\theta - 1) = x \log(x/\lambda) - x + \lambda$ olur.
- Normal: $m + \sigma^2\theta = x$ denkleminden $\theta = (x - m)/\sigma^2$ bulunur ve $\theta x - \Lambda(\theta) = (x - m)^2/(2\sigma^2)$ olur.
- Üstel, $x > 0$: $1/(\lambda - \theta) = x$ denkleminden $\theta = \lambda - 1/x$ bulunur ve $\theta x + \log(1 - \theta/\lambda) = \lambda x - 1 - \log(\lambda x)$ olur.

Aralıkların uçlarında supremumu bir limit olarak hesaplayın. Bernoulli dağılımı ve $x = 1$ için $\theta - \log(1 - p + pe^\theta)$ ifadesi $\theta \to \infty$ iken $-\log p$ değerine artarak yaklaşır. Bu, formülün $x = 1$ noktasındaki değeridir. $x = 0$ durumu $\theta \to -\infty$ ile aynıdır ve Poisson dağılımı $x = 0$ noktasında limitte $\lambda$ verir. Aralıkların dışında değişken, $x$'in bir yanında kalır. $X \le c < x$ hemen hemen kesin olarak sağlanıyorsa $\theta \to \infty$ iken $\theta x - \Lambda(\theta) \ge \theta (x - c) \to \infty$ olur. $X \ge c > x$ durumu da aynıdır. Üstel dağılım ve $x = 0$ için böyle bir $c$ yoktur, ama $\theta \to -\infty$ iken $-\Lambda(\theta) = \log(1 - \theta/\lambda) \to \infty$ olur. Bu yüzden yine $I(0) = \infty$ olur.
:::

@fig:ldev-rates, ortalaması $1$ ve varyansı $1$ olan dağılımların dört oran fonksiyonunu çizer. Bernoulli dağılımı $0$ ve $2$ değerlerine kaydırılmıştır. Böylece oran fonksiyonu $p = \frac12$ ile $I(x/2)$ olur. Dört eğrinin hepsi $x = 1$ yakınında $(x - 1)^2/2$ biçimindedir. @prop:ldev-rate-properties önermesinin 4. maddesi gereğince $I(\Lambda'(\theta)) = \theta \Lambda'(\theta) - \Lambda(\theta)$ olur. $\theta$'ya göre türev alın: $I'(\Lambda'(\theta)) = \theta$ olur, dolayısıyla $I''(\Lambda'(\theta)) = 1/\Lambda''(\theta)$ olur ve hepsi için $I''(m) = 1/\sigma^2 = 1$ bulunur. Ortalamadan uzakta farklılaşırlar: sınırlı dağılımda aralığın ötesinde $I = \infty$ olur ve üstel dağılımın sağ kuyruğu $x^2$ mertebesinde değil, $x$ mertebesinde yavaş büyür.

::: figure fig:ldev-rates {fig=p3-ldev-rates width=1.0}
Ortalaması $1$ ve varyansı $1$ olan dört dağılımın oran fonksiyonları. Bunlar normal dağılım, ortalaması $1$ olan Poisson dağılımı, hızı $1$ olan üstel dağılım ve $0$ ile $2$ değerlerini her biri $\frac12$ olasılıkla alan dağılımdır. Hepsi $x = 1$ noktasında ikinci mertebeye kadar çakışır.
:::

Go fonksiyonu `Rate`, bir programın hesaplayabildiği her $\Lambda$ için $I(x)$ değerini hesaplar. $\theta \mapsto \theta x - \Lambda(\theta)$ fonksiyonu içbükeydir. Bu yüzden $[\theta_{\min}, \theta_{\max}]$ aralığında yapılan bir altın oran araması onun en büyük değerini bulur. Arama $a < c < d < b$ olan dört nokta tutar ve iki iç değerden küçük olanın yanındaki ucu atar.

::: algorithm alg:ldev-rate (Altın oran aramasıyla oran fonksiyonu)
```go file=examples/P3/largedev/largedev.go region=rate
// Rate returns I(x) = sup over theta in [lo, hi] of theta x - cgf(theta), and
// the theta that attains it. The map theta -> theta x - cgf(theta) is concave,
// so a golden section search finds its maximum. cgf may return +Inf.
func Rate(cgf func(float64) float64, x, lo, hi float64) (float64, float64) {
    g := func(t float64) float64 { return t*x - cgf(t) }
    r := (math.Sqrt(5) - 1) / 2
    a, b := lo, hi
    c, d := b-r*(b-a), a+r*(b-a)
    gc, gd := g(c), g(d)
    for i := 0; i < 200 && b-a > 1e-13; i++ {
        if gc >= gd {
            b, d, gd = d, c, gc
            c = b - r*(b-a)
            gc = g(c)
        } else {
            a, c, gc = c, d, gd
            d = a + r*(b-a)
            gd = g(d)
        }
    }
    t := (a + b) / 2
    return g(t), t
}

```
:::

Testler `Rate` fonksiyonunu dört dağılım için tabloyla birkaç noktada karşılaştırır ve ikisi $10^{-9}$ doğrulukla uyuşur. Arama, en büyük değeri veren $\theta$'yı içeren bir aralık ister. Üstel dağılım için aralık $\lambda$'da bitmelidir, çünkü `CGFExponential` orada $+\infty$ döndürür.

::: check chk:ldev-legendre
1. $X$, $\{-1, 1\}$ üzerinde düzgün dağılsın. $\Lambda$'yı bulun ve $\lvert x \rvert \le 1$ için $I(x) = \frac{1 + x}{2} \log(1 + x) + \frac{1 - x}{2} \log(1 - x)$ olduğunu gösterin.
2. $a > 0$ için $Y = aX + b$ olsun. $\Lambda_Y$ ve $I_Y$ fonksiyonlarını $\Lambda_X$ ve $I_X$ cinsinden yazın.
3. $I$ her zaman sürekli midir? Bernoulli dağılımına $x = 1$ noktasında bakın.
:::
