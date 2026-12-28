---
title: Üstel fonksiyon
source: content/N1-calculus/16-elementary-functions/01-elem-exp.md
source_hash: "14c04c77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $e^x$, “$e$ sayısının kendisiyle $x$ kez çarpılması” olarak öğretilir. Bu, $x = 3$ için anlamlıdır, kökler yardımıyla $x = \tfrac23$ için de anlamlıdır, ama $x = \sqrt 2$ için anlamlı değildir. Biz işe öbür uçtan başlıyoruz. Her gerçek $x$ için yakınsayan bir seriyle bir fonksiyon tanımlıyoruz ve kurallarını seriden ispatlıyoruz. Ancak bundan sonra, $e^x$ ifadesinin zaten bir anlamı olduğu yerlerde onunla uyuştuğunu gösteriyoruz.

::: definition def:exp (Üstel fonksiyon)
$\exp : \mathbb{R} \to \mathbb{R}$ **üstel fonksiyon**u (exponential function) şöyle tanımlanır:
$$ \exp x = \sum_{n=0}^\infty \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-exp-series}
:::

::: lean def:exp
:::

Seri her $x$ için mutlak yakınsar. $x = 0$ için seri $1 + 0 + 0 + \cdots = 1$ olur. $x \ne 0$ için $a_n = |x|^n/n!$ terimlerinin oranı $a_{n+1}/a_n = |x|/(n + 1) \to 0$ olur, bu yüzden $\sum a_n$ serisi @thm:ratio-test ile yakınsar. Demek ki $\exp$, bütün $\mathbb{R}$ üzerinde tanımlıdır ve $\exp 0 = 1$'dir.

$P_n(x) = \sum_{k=0}^n x^k/k!$ kısmi toplamları birer polinomdur. @fig:elem-exp-partial-sums bunların $\exp$ fonksiyonuna nasıl yaklaştığını gösteriyor. 0 yakınında birkaç terim yeter. 0'dan uzakta çok terim gerekir, çünkü $|x|^k/k!$ terimleri önce büyür ve ancak $k > |x|$ olunca azalmaya başlar.

::: figure fig:elem-exp-partial-sums {fig=n1-exp-partial-sums width=1}
Üstel serinin $P_1, P_2, P_3$ ve $P_6$ kısmi toplamları (siyah) ve $\exp$ (renkli), $[-4, 3]$ aralığında. 0 yakınında hepsi $\exp$ ile uyuşur. $P_6$, pencerenin çoğunda $\exp$ fonksiyonuna yakındır, ama $x = -4$ noktasında $2.16$ değerini alır, oysa $\exp(-4) = 0.018$'dir.
:::

## Toplama kuralı

$\exp$ fonksiyonunun ana özelliği, bir toplamı bir çarpıma çevirmesidir. Bölüm 4, işi @ex:ser-cauchy-exp içinde Cauchy çarpımıyla yaptı.

::: theorem thm:exp-add (Toplama kuralı)
Her gerçek $x$ ve $y$ için
$$ \exp(x + y) = \exp x \cdot \exp y . $$ {#eq:elem-exp-add}
:::

::: proof
İki seri de mutlak yakınsar, bu yüzden @thm:cauchy-product gereğince çarpımları, Cauchy çarpımı $\sum c_n$ serisinin toplamıdır. Binom teoremi gereğince bu serinin terimleri şunlardır:
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \cdot \frac{y^{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} , $$
Bu $c_n$ terimlerinin toplamı $\exp(x + y)$'dir.
:::

::: lean thm:exp-add
:::

Birçok sonuç yalnızca @eq:elem-exp-add eşitliğinden çıkar.

::: proposition prop:elem-exp-positive (İşaret ve sıra)
1. $\exp x \cdot \exp(-x) = 1$, dolayısıyla $\exp x \ne 0$ ve $\exp(-x) = 1/\exp x$.
2. Her $x$ için $\exp x > 0$ ve her $x$ için $\exp x \ge 1 + x$.
3. $\exp$, $\mathbb{R}$ üzerinde kesin artandır.
4. Her tam sayı $n$ için $\exp(n x) = (\exp x)^n$.
:::

::: proof
1. @thm:exp-add gereğince $\exp x \cdot \exp(-x) = \exp 0 = 1$.
2. $x \ge 0$ için serinin bütün terimleri en az 0'dır, bu yüzden $\exp x \ge 1 + x \ge 1 > 0$. $x < 0$ için $\exp x = 1/\exp(-x) > 0$. $x < 0$ iken eşitsizlik için: $x \le -1$ ise $1 + x \le 0 < \exp x$. $-1 < x < 0$ ise $1 + x$'ten sonraki terimler $x^2/2 + x^3/6 + \cdots$ olur. Bu, terimlerinin mutlak değeri azalan bir alterne seridir. @thm:alternating-series-test gereğince toplamı $x^2/2$ ve $x^2/2 + x^3/6 = \tfrac{x^2}{6}(3 + x) > 0$ kısmi toplamlarının arasındadır, dolayısıyla pozitiftir.
3. $h > 0$ olsun. O zaman $\exp h \ge 1 + h > 1$ olur. $\exp x > 0$ olduğundan $\exp(x + h) = \exp x \cdot \exp h > \exp x$.
4. $n \ge 0$ için bu, @thm:exp-add ile $n$ üzerinde tümevarımdır. $n < 0$ için madde 1'i kullanın.
:::

::: lean prop:elem-exp-positive
:::

## 1'deki değer e'dir

Bölüm 3, Euler sayısını $e = \lim (1 + 1/n)^n$ olarak tanımladı (@def:euler-number). Seri aynı sayıyı verir, hem de çok daha hızlı.

::: proposition prop:elem-exp-one (exp 1 = e)
$$ \exp 1 = \sum_{k=0}^\infty \frac{1}{k!} = e . $$
:::

::: proof
$e_n = (1 + 1/n)^n$ olsun. Binom teoremi şunu verir:
$$ e_n = \sum_{k=0}^n \binom{n}{k} \frac{1}{n^k} = \sum_{k=0}^n \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} = \sum_{k=0}^n \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$ {#eq:elem-en-binomial}
Her $1 - j/n$ çarpanı $[0, 1]$ aralığındadır, bu yüzden $e_n \le \sum_{k=0}^n 1/k! \le \exp 1$. Limitte $e \le \exp 1$ bulunur.

Öbür yön için $m$'yi sabitleyin. $n \ge m$ için @eq:elem-en-binomial içinden $k > m$ olan terimleri atın; bunlar en az 0'dır. Böylece
$$ e_n \ge \sum_{k=0}^m \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$
Sağ taraf sonlu bir toplamdır ve $n \to \infty$ iken her çarpan 1'e yakınsar. @thm:limit-algebra gereğince ve limitler katı olmayan eşitsizlikleri koruduğu için $e \ge \sum_{k=0}^m 1/k!$ olur. Bu her $m$ için geçerlidir, dolayısıyla $e \ge \exp 1$.
:::

::: lean prop:elem-exp-one
:::

$\sum 1/k!$ serisinin kısmi toplamları $e$'ye hızla yaklaşır. $k = 5$'e kadar olan toplam $2.716667$'dir ve hatası $1.6 \times 10^{-3}$'tür. $k = 10$'a kadar toplam $2.7182818011$'dir ve hatası $2.7 \times 10^{-8}$'dir. $k = 14$'e kadar hata $8.2 \times 10^{-13}$'tür. Bunu yalnızca iki ondalık basamağı doğru olan $e_{1000} = 2.71692$ ile karşılaştırın.

Şimdi $\exp$, okulun tanımladığı $e$ kuvvetleriyle uyuşuyor. @prop:elem-exp-positive içindeki madde 4 gereğince her tam sayı $n$ için $\exp n = e^n$ olur. $q \ge 1$ olan bir rasyonel $p/q$ için madde 4, $(\exp(p/q))^q = \exp p = e^p$ verir. Demek ki $\exp(p/q)$, $q$. kuvveti $e^p$ olan pozitif bir sayıdır. @thm:reals-nth-root gereğince böyle tek bir sayı vardır ve bu $e^{p/q}$'dur. Böylece
$$ \exp r = e^r \quad\text{şu rasyonel sayıların her biri için: } r . $$ {#eq:elem-exp-rational}
İrrasyonel $x$ için $e^x$'in daha önceden bir anlamı yoktur ve biz $\exp x$'i onun tanımı olarak alırız. Bundan sonra $e^x$ ve $\exp x$ aynı fonksiyonun iki adıdır. Kısım 3 bunu bütün tabanlara genişletir.

## Türev

::: theorem thm:exp-derivative (exp fonksiyonunun türevi)
$\exp$, $\mathbb{R}$ üzerinde türevlenebilirdir ve $\exp' = \exp$'dir.
:::

::: proof
Önce 0'da. $0 < |h| \le 1$ için
$$ |\exp h - 1 - h| = \Bigl| \sum_{k=2}^\infty \frac{h^k}{k!} \Bigr| \le h^2 \sum_{k=2}^\infty \frac{|h|^{k-2}}{k!} \le h^2 \sum_{k=2}^\infty \frac{1}{k!} = h^2 (e - 2) < h^2 , $$ {#eq:elem-exp-near-zero}
son adımda @prop:elem-exp-one ile @eq:cpl-e-bounds içindeki $e < 3$ kullanıldı. $|h|$'ye bölün: $|(\exp h - 1)/h - 1| < |h|$, dolayısıyla $h \to 0$ iken $(\exp h - 1)/h \to 1$. Herhangi bir $x$ için @thm:exp-add şunu verir:
$$ \frac{\exp(x + h) - \exp x}{h} = \exp x \cdot \frac{\exp h - 1}{h} \to \exp x . $$
:::

::: lean thm:exp-derivative
:::

Aynı sonuç, Bölüm 15'teki @thm:power-series-differentiable teoreminden de çıkar. Bu teorem bir kuvvet serisinin terim terim türevini alır: $\sum x^n/n!$ serisinin türevi $\sum n x^{n-1}/n! = \sum x^{n-1}/(n-1)!$ olur ve bu aynı seridir. Yukarıdaki doğrudan ispat, fikri tek bir durumda gösterir. Türevlenebilir bir fonksiyon sürekli olduğundan $\exp$ süreklidir.

::: proposition prop:elem-exp-image (exp fonksiyonunun görüntüsü)
$x \to \infty$ iken $\exp x \to \infty$ ve $x \to -\infty$ iken $\exp x \to 0$. $\exp$ fonksiyonunun görüntüsü $(0, \infty)$ aralığıdır.
:::

::: proof
$\exp x \ge 1 + x$ eşitsizliği ilk limiti, $\exp x = 1/\exp(-x)$ eşitliği ikinci limiti verir. Görüntü, @cor:int-image-interval gereğince bir aralıktır, $(0, \infty)$ içinde yer alır ve istediğimiz kadar büyük ve 0'a istediğimiz kadar yakın sayılar içerir. Dolayısıyla $(0, \infty)$'dir.
:::

::: lean prop:elem-exp-image
:::

::: check chk:elem-exp
1. $P_4(1)$ ve $P_4(-1)$ değerlerini hesaplayın ve onları $e = 2.71828$ ile $1/e = 0.36788$ değerleriyle karşılaştırın.
2. @thm:exp-add kullanarak $\exp(x - y) = \exp x / \exp y$ eşitliğini ispatlayın.
3. $\exp(3x^2)$ fonksiyonunun türevini bulun ve hangi kuralı kullandığınızı söyleyin.
:::
