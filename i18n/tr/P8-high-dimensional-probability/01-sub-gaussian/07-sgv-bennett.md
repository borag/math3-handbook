---
title: Nadir olaylar
source: content/P8-high-dimensional-probability/01-sub-gaussian/07-sgv-bennett.md
source_hash: "045859a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nadir olayların çok sayıda bağımsız göstergesinin toplamı yaklaşık olarak Poisson dağılımına sahiptir. Üst kuyruğu $k^{-k}$ gibi azalır, ama Bernstein eşitsizliği büyük $t$ için yalnızca $e^{-3t/(2M)}$ verir. Aynı moment üreten fonksiyonun daha kesin bir kestirimi doğru kuyruğu verir.

## Bennett eşitsizliği

Bu kısmın fonksiyonu şudur:
$$ h(u) = (1 + u)\log(1 + u) - u , \qquad u \ge 0 . $$ {#eq:sgv-h}
Bu fonksiyon için $h(0) = h'(0) = 0$ ve $h''(u) = \frac{1}{1 + u}$ olur. Yani küçük $u$ için $h(u) \approx \frac{u^2}{2}$ olur ve $h$, $u\log u$ gibi büyür.

::: theorem thm:sgv-bennett (Bennett eşitsizliği)
$X_1, \ldots, X_n$ bağımsız ve ortalamaları 0 olsun; bir $M > 0$ için hemen hemen kesin olarak $X_i \le M$ olsun. $\sigma^2 = \sum_i \mathbb{E}[X_i^2]$ değerinin sonlu ve pozitif olduğunu varsayalım. O zaman her $t \ge 0$ için şu eşitsizlik geçerlidir:
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{\sigma^2}{M^2}\,h\Big(\frac{Mt}{\sigma^2}\Big)\Big) . $$ {#eq:sgv-bennett}
:::

Buna **Bennett eşitsizliği** (Bennett's inequality) denir. Yalnızca üstten bir sınır gerektirir. İspat, $e^x$ fonksiyonunu ona 0'da teğet olan bir parabolle karşılaştırır.

::: proof
$\varphi(0) = \frac{1}{2}$ olmak üzere $\varphi(x) = (e^x - 1 - x)/x^2$ fonksiyonu $\mathbb{R}$ üzerinde artandır. Gerçekten de Taylor formülü $\varphi(x) = \int_0^1 (1 - s)e^{sx}\,ds$ verir ve integrali alınan fonksiyon $x$ ile artar. Buna göre $\lambda \ge 0$ için $\varphi(\lambda X_i) \le \varphi(\lambda M)$ olur ve şunu elde ederiz:
$$ e^{\lambda X_i} = 1 + \lambda X_i + \lambda^2X_i^2\,\varphi(\lambda X_i) \le 1 + \lambda X_i + X_i^2\,\frac{e^{\lambda M} - 1 - \lambda M}{M^2} . $$
Ortalamaları alalım ve $1 + x \le e^x$ eşitsizliğini kullanalım. $i$ üzerinden çarpım şunu verir:
$$ \mathbb{E}\Big[e^{\lambda\sum_i X_i}\Big] \le \exp\Big(\frac{\sigma^2}{M^2}\big(e^{\lambda M} - 1 - \lambda M\big)\Big) . $$ {#eq:sgv-bennett-mgf}
$u = Mt/\sigma^2$ olsun. Chernoff sınırı gereğince olasılık en çok $\exp\big(\frac{\sigma^2}{M^2}(e^{\lambda M} - 1 - \lambda M - \lambda Mu)\big)$ olur. Minimum, $\lambda M = \log(1 + u)$ iken alınır. Orada parantezin değeri $u - (1 + u)\log(1 + u) = -h(u)$ olur.
:::

Bennett eşitsizliği @thm:sgv-bernstein-bounded sonucunu içerir, çünkü şu eşitsizlik geçerlidir:
$$ h(u) \ge \frac{u^2}{2(1 + u/3)} \qquad (u \ge 0) . $$ {#eq:sgv-h-lower}
Bunu görmek için $f(u) = (6 + 2u)h(u) - 3u^2$ olsun. O zaman $f(0) = f'(0) = 0$ ve $f''(u) = 4\log(1 + u) - \frac{4u}{1 + u} \ge 0$ olur, dolayısıyla $f \ge 0$ olur.

## Poisson dağılımı

Merkezlenmiş bir Poisson değişkeni sınırlı değildir, bu yüzden teorem ona uygulanamaz. Ama @eq:sgv-bennett-mgf formülü onun için $\sigma^2 = \mu$ ve $M = 1$ ile, üstelik eşitlikle geçerlidir. Bu yüzden Poisson dağılımı bu sınır için deneme örneğidir.

::: proposition prop:sgv-poisson (Poisson dağılımının kuyruğu) {lean="none: not in Mathlib"}
$X$, ortalaması $\mu > 0$ olan Poisson dağılımına sahip olsun; $k \ge \mu$ de $k \ge 1$ koşulunu sağlayan bir tam sayı olsun. O zaman şu eşitsizlikler geçerlidir:
$$ \frac{1}{e\sqrt{k}}\exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) \le \mathbb{P}(X \ge k) \le \exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) . $$
:::

::: proof
Moment üreten fonksiyon $\mathbb{E}[e^{\lambda(X - \mu)}] = \exp(\mu(e^\lambda - 1 - \lambda))$ olur. Bu, @eq:sgv-bennett-mgf eşitsizliğinin $\sigma^2 = \mu$ ve $M = 1$ için sağ tarafıdır, bu yüzden önceki ispatın sonu $u = \frac{k - \mu}{\mu}$ ile üst sınırı verir. Alt sınır için bir terim yeterlidir. @thm:stirling gereğince $k!/(\sqrt{2\pi k}\,(k/e)^k)$ oranı $k$ büyüdükçe azalır. Buna göre bu oran en çok $k = 1$ için aldığı $e/\sqrt{2\pi}$ değeri kadardır ve $k! \le e\sqrt{k}\,(k/e)^k$ olur. Dolayısıyla şunu elde ederiz:
$$ \mathbb{P}(X = k) = \frac{e^{-\mu}\mu^k}{k!} \ge \frac{1}{e\sqrt{k}}\exp\Big(k - \mu - k\log\frac{k}{\mu}\Big) = \frac{1}{e\sqrt{k}}\exp\Big(-\mu\,h\Big(\frac{k}{\mu} - 1\Big)\Big) . $$
:::

::: example ex:sgv-poisson (Yarısı kadar daha fazla)
Bir sunucu saniyede ortalama 100 istek alıyor ve istek sayısı Poisson dağılımına sahip. 150 ya da daha fazla istek ne kadar olasıdır? Bennett $e^{-100h(1/2)} = 2.0 \cdot 10^{-5}$ verir. $\sigma^2 = 100$ ve $M = 1$ ile Bernstein sınırı $e^{-2500/(2 \cdot 116.7)} = 2.2 \cdot 10^{-5}$ verir. Kesin olasılık $1.9 \cdot 10^{-6}$ değeridir. Aynı varyanslı Gauss kuyruğu olan $2.9 \cdot 10^{-7}$ ise fazla küçüktür.

İki sınır birbirinden az farklıdır, çünkü $u = \frac{1}{2}$ küçüktür. Ortalama 1 ve eşik 10 için $u = 9$ olur. Bennett $8.1 \cdot 10^{-7}$, Bernstein $4.0 \cdot 10^{-5}$ verir ve kesin değer $1.1 \cdot 10^{-7}$ olur. @fig:sgv-bennett her iki durumu gösterir.
:::

::: figure fig:sgv-bennett {fig=p8-sgv-bennett width=1.0 panels=2}
Bir Poisson değişkeninin $\mathbb{P}(X \ge k)$ kuyruğu (noktalar), Bennett sınırı (düz çizgi) ve Bernstein sınırı (kesikli çizgi), logaritmik ölçekte. (a) Ortalama 100 ve $k$ en çok 200; aynı varyanslı bir Gauss kuyruğu ile birlikte (noktalı çizgi). (b) Ortalama 1 ve $k$ en çok 16.
:::

## Rastgele bir çizgenin dereceleri

$0 < p < 1$ olmak üzere, $n$ köşenin her ikilisini $p$ olasılıkla ve bağımsız olarak birleştirelim. Bu rastgele çizgeyi $G(n, p)$ ile gösteririz. $D_i$ derecesi, $i$ köşesindeki ayrıtların sayısıdır; $n - 1$ denemeli ve ortalaması $d = (n - 1)p$ olan bir binom değişkenidir. Bütün köşelerin derecesi yaklaşık olarak aynı mıdır?

::: proposition prop:sgv-degrees (Yoğun ve seyrek çizgeler) {lean="none: not in Mathlib"}
1. $0 < \delta \le 1$ için $\mathbb{P}(\max_{i \le n}|D_i - d| \ge \delta d) \le 2n\,e^{-\delta^2d/3}$ olur. Buna göre $d \ge 6\delta^{-2}\log n$ ise en az $1 - \frac{2}{n}$ olasılıkla bütün dereceler $(1 - \delta)d$ ile $(1 + \delta)d$ arasındadır.
2. $\mu > 0$ değerini sabit tutalım ve $p = \mu/(n - 1)$ olsun; böylece $d = \mu$ olur. Sabit tutulan her $k \ge 0$ tam sayısı için, derecesi $k$ olan bir köşenin bulunması olasılığı $n \to \infty$ iken 1'e yakınsar.
:::

::: proof
1. $D_i - d$ değişkeni, ortalaması 0 olan ve $[-1, 1]$ içinde değer alan $n - 1$ bağımsız değişkenin toplamıdır; toplam varyans $d(1 - p) \le d$ olur. $t = \delta d$ ve $M = 1$ ile @thm:sgv-bernstein-bounded gereğince iki kuyruğunun her biri en çok şu kadardır:
$$ \exp\Big(-\frac{\delta^2d^2}{2(d + \delta d/3)}\Big) \le \exp\Big(-\frac{3\delta^2d}{8}\Big) \le \exp\Big(-\frac{\delta^2d}{3}\Big) . $$
$n$ köşe ve iki kuyruk üzerinden birleşim sınırı iddiayı verir. $d \ge 6\delta^{-2}\log n$ ise sınır en çok $2n \cdot n^{-2}$ olur.

2. @exr:sgv-sparse-degrees bunu, derecesi $k$ olan köşelerin sayısı için Chebyshev eşitsizliğiyle ispatlar.
:::

Sabit bir $d$ ve büyük bir $n$ için yalıtılmış köşeler ve derecesi ortalama derecenin on katından fazla olan köşeler vardır. $n = 1000$ ve $d = 5$ için yalıtılmış köşelerin ortalama sayısı $1000\,(1 - p)^{999} = 6.65$, derecesi en az 13 olan köşelerin ortalama sayısı ise $1.96$ olur. @fig:sgv-degrees, 1000 köşeli iki çizgeyi karşılaştırır.

::: figure fig:sgv-degrees {fig=p8-sgv-degrees width=1.0 panels=2}
1000 köşeli iki rastgele çizgenin, $d$ ortalamasına bölünmüş dereceleri. Her nokta bir köşedir ve kesikli çizgi 1'dedir. (a) $p = \frac{1}{2}$, dolayısıyla $d = 499.5$: bütün derecelerin ortalamadan farkı en çok yüzde 15'tir. (b) $d = 5$: dereceler 0'dan ortalamanın iki katından fazlasına kadar uzanır.
:::

::: check chk:sgv-bennett
1. Bir sayfada ortalama bir baskı hatası vardır ve hata sayısı Poisson dağılımına sahiptir. En az 5 baskı hatası olması olasılığını @prop:sgv-poisson ile sınırlayın. Kesin değer $3.7 \cdot 10^{-3}$ olur.
2. $n = 10^6$ köşeli bir çizgede, önermeye göre, en az $1 - 2 \cdot 10^{-6}$ olasılıkla bütün derecelerin $d$ değerinden farkının en çok yüzde 10 olması için $d$ ne kadar büyük olmalıdır?
:::
