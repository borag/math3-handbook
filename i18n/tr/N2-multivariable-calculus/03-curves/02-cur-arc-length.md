---
title: Yay uzunluğu
source: content/N2-multivariable-calculus/03-curves/02-cur-arc-length.md
source_hash: "195be35a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğri ne kadar uzundur? Bir doğru parçası için cevap, uçları arasındaki uzaklıktır. Bir çokgen için kenarlarının uzunluklarını toplarız. Bükülen bir eğriye, köşeleri eğrinin üzerinde olan çokgenlerle yaklaşırız ve en iyi yaklaşımı alırız.

## Eğriye içten çizilen çokgenler

$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ bir eğri olsun ve $P$, $[a, b]$ aralığının N1'deki gibi (@def:mesh) bir $a = t_0 < t_1 < \dots < t_m = b$ bölüntüsü olsun. $\boldsymbol{\gamma}(t_0), \dots, \boldsymbol{\gamma}(t_m)$ noktaları, eğriye içten çizilmiş bir çokgenin köşeleridir ve bu çokgenin uzunluğu şudur:
$$ \ell(\boldsymbol{\gamma}, P) = \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert . $$ {#eq:cur-polygon-length}

$t_{i-1}$ ile $t_i$ arasına bir $u$ noktası eklersek, $\boldsymbol{\gamma}(t_{i-1})$ noktasından $\boldsymbol{\gamma}(t_i)$ noktasına giden kenar, $\boldsymbol{\gamma}(u)$ üzerinden geçen iki kenar olur. Üçgen eşitsizliğine göre iki yeni kenarın toplam uzunluğu en az eski kenarın uzunluğu kadardır. Bu yüzden $P$'nin bir inceltmesi olan, yani $P$'nin bütün noktalarını içeren bir $Q$ bölüntüsü $\ell(\boldsymbol{\gamma}, Q) \ge \ell(\boldsymbol{\gamma}, P)$ verir. @fig:cur-inscribed-polygons içindeki resimde görüldüğü gibi, daha ince çokgenler eğriye daha sıkı sarılır ve daha uzundur.

::: figure fig:cur-inscribed-polygons {fig=n2-inscribed-polygons width=0.95}
@eq:cur-cycloid sikloidinin bir kemerine içten çizilmiş, parametre adımları eşit olan 2, 4 ve 8 kenarlı çokgenler. Uzunlukları yaklaşık 7.45, 7.82 ve 7.95'tir. Her inceltme çokgeni uzatır ve uzunluklar artarak @ex:cur-cycloid-length örneğindeki 8 yay uzunluğuna yakınsar.
:::

::: definition def:arc-length (Yay uzunluğu)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisinin **yay uzunluğu** (arc length) şudur:
$$ L(\boldsymbol{\gamma}) = \sup_P \ell(\boldsymbol{\gamma}, P) , $$
burada supremum $[a, b]$ aralığının bütün $P$ bölüntüleri üzerinden alınır. $L(\boldsymbol{\gamma})$ sonluysa eğriye **doğrultulabilir** (rectifiable) denir.
:::

::: lean def:arc-length
:::

$\{a, b\}$ bölüntüsü $L(\boldsymbol{\gamma}) \ge \lVert \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a) \rVert$ verir: hiçbir eğri, uçları arasındaki doğru parçasından kısa değildir. $[0, 1]$ üzerinde $\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ doğru parçası için, içten çizilmiş bir çokgenin her kenarı, doğru parçasının $(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$ uzunluğundaki bir parçasıdır. Dolayısıyla her $\ell(\boldsymbol{\gamma}, P)$ değeri $\lVert \mathbf{q} - \mathbf{p} \rVert$'ye eşittir ve uzunluk budur.

::: proposition prop:cur-length-additive (Yay uzunluğu toplamsaldır)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ bir eğri olsun ve $a < c < b$ olsun. O zaman $\boldsymbol{\gamma}$'nın $[a, b]$ üzerindeki uzunluğu, $[a, c]$ ve $[c, b]$ üzerindeki uzunluklarının toplamıdır.
:::

::: proof
$[a, c]$ aralığının bir $P_1$ bölüntüsü ile $[c, b]$ aralığının bir $P_2$ bölüntüsü birlikte, $\ell(\boldsymbol{\gamma}, P) = \ell(\boldsymbol{\gamma}, P_1) + \ell(\boldsymbol{\gamma}, P_2)$ olan, $[a, b]$ aralığının bir $P$ bölüntüsünü oluşturur. Önce $P_1$ üzerinden, sonra $P_2$ üzerinden supremum alırız ve $[a, b]$ üzerindeki uzunluğun en az bu toplam kadar olduğunu buluruz. Öbür eşitsizlik için $[a, b]$ aralığının bir $P$ bölüntüsü alalım ve ona $c$ noktasını ekleyelim. Bu işlem çokgeni kısaltmaz ve yeni bölüntü, $[a, c]$ aralığının bir $P_1$ bölüntüsüne ve $[c, b]$ aralığının bir $P_2$ bölüntüsüne ayrılır. Böylece $\ell(\boldsymbol{\gamma}, P)$ en çok iki uzunluğun toplamı kadardır ve supremumu da öyledir.
:::

::: lean prop:cur-length-additive
:::

## Pürüzsüz bir eğrinin uzunluğu

$C^1$ sınıfından bir eğri için uzunluk bir integraldir. Önce bir eşitsizliğe ihtiyacımız var. Sürekli bir $\mathbf{f} \colon [a, b] \to \mathbb{R}^n$ fonksiyonunun integrali, koordinatlarının integrallerinden oluşan vektördür: $\int_a^b \mathbf{f} = \big( \int_a^b f_1, \dots, \int_a^b f_n \big)$. Bu integral doğrusaldır ve N1'deki temel teorem (@thm:ftc-second), $C^1$ sınıfından bir eğri için koordinat koordinat $\int_a^b \boldsymbol{\gamma}' = \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a)$ verir.

::: lemma lem:cur-integral-norm (Bir integralin normu)
Sürekli bir $\mathbf{f} \colon [a, b] \to \mathbb{R}^n$ için şu eşitsizlik geçerlidir:
$$ \Big\lVert \int_a^b \mathbf{f}(t) \, dt \Big\rVert \le \int_a^b \lVert \mathbf{f}(t) \rVert \, dt . $$
:::

::: proof
$\mathbf{v} = \int_a^b \mathbf{f}$ olsun. $\mathbf{v} = \mathbf{0}$ ise ispatlanacak bir şey yoktur. Değilse integralin doğrusallığı ve @eq:rn-cauchy-schwarz Cauchy-Schwarz eşitsizliği şunu verir:
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot \int_a^b \mathbf{f} = \int_a^b \mathbf{v} \cdot \mathbf{f}(t) \, dt \le \int_a^b \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}(t) \rVert \, dt = \lVert \mathbf{v} \rVert \int_a^b \lVert \mathbf{f}(t) \rVert \, dt , $$
burada integraller arasındaki eşitsizlik, integralin monotonluğudur (@thm:integral-properties). $\lVert \mathbf{v} \rVert > 0$ ile böleriz.
:::

::: lean lem:cur-integral-norm
:::

::: theorem thm:arc-length-integral (İntegral olarak yay uzunluğu)
$C^1$ sınıfından bir $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisi doğrultulabilirdir ve uzunluğu, hızının integralidir:
$$ L(\boldsymbol{\gamma}) = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:cur-arc-length}
:::

::: proof
$I = \int_a^b \lVert \boldsymbol{\gamma}' \rVert$ yazalım. Hız sürekli olduğu için integral vardır (@thm:continuous-integrable).

Önce $L(\boldsymbol{\gamma}) \le I$ olduğunu gösterelim. $P$ bir bölüntü olsun. Her parçada temel teorem ve @lem:cur-integral-norm şunu verir:
$$ \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert = \Big\lVert \int_{t_{i-1}}^{t_i} \boldsymbol{\gamma}'(t) \, dt \Big\rVert \le \int_{t_{i-1}}^{t_i} \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$
$i$ üzerinden toplam, $\ell(\boldsymbol{\gamma}, P) \le I$ verir. Bu her $P$ için geçerlidir, dolayısıyla $L(\boldsymbol{\gamma}) \le I$ olur ve eğri doğrultulabilirdir.

Şimdi $L(\boldsymbol{\gamma}) \ge I$ olduğunu gösterelim. $\varepsilon > 0$ olsun. $\boldsymbol{\gamma}'$ hız vektörü kompakt $[a, b]$ kümesi üzerinde süreklidir, bu yüzden @thm:uniform-continuity-rn gereğince düzgün süreklidir. $|t - u| < \delta$ olduğunda $\lVert \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(u) \rVert < \varepsilon$ olacak biçimde bir $\delta > 0$ alalım. $P$, inceliği $\delta$'dan küçük olan bir bölüntü olsun ve $\Delta t_i = t_i - t_{i-1}$ yazalım. $[t_{i-1}, t_i]$ parçasında $\boldsymbol{\gamma}'(t) = \boldsymbol{\gamma}'(t_i) + (\boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i))$ yazar ve integral alırız:
$$ \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) = \Delta t_i \, \boldsymbol{\gamma}'(t_i) + \int_{t_{i-1}}^{t_i} \big( \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i) \big) \, dt . $$
@lem:cur-integral-norm gereğince son integralin normu en çok $\varepsilon \Delta t_i$ olur. Böylece ters üçgen eşitsizliği $\lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert \ge \lVert \boldsymbol{\gamma}'(t_i) \rVert \Delta t_i - \varepsilon \Delta t_i$ verir. $i$ üzerinden toplarız:
$$ L(\boldsymbol{\gamma}) \ge \ell(\boldsymbol{\gamma}, P) \ge \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}'(t_i) \rVert \, \Delta t_i - \varepsilon (b - a) . $$
Bu toplam, hızın bir Riemann toplamıdır (@def:riemann-sum). $P$'nin inceliği 0'a yakınsarken toplam $I$'ya yakınsar (@thm:riemann-sums-converge) ve eşitsizlik böyle her $P$ için doğru kalır. Böylece her $\varepsilon > 0$ için $L(\boldsymbol{\gamma}) \ge I - \varepsilon(b - a)$ olur ve $L(\boldsymbol{\gamma}) \ge I$ bulunur.
:::

::: lean thm:arc-length-integral
:::

@eq:cur-arc-length formülü, alınan yolun hızın integrali olduğunu söyler. Hareket eden bir nokta için beklediğimiz de budur: kısa bir $dt$ süresinde nokta yaklaşık $\lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ kadar yol alır. İspat, çokgenlerin neden işe yaradığını da açıklar. Kısa bir kiriş yaklaşık olarak hız vektörü çarpı zaman adımıdır ve hız vektörü düzgün sürekli olduğu için hata, incelikle birlikte 0'a yakınsar.

::: example ex:cur-cycloid-length (Bir helisin, bir sikloidin ve bir grafiğin uzunlukları)
1. $(r\cos t, r\sin t, ct)$ helisinin $0 \le t \le 2\pi$ için bir turunun hızı sabit olarak $\sqrt{r^2 + c^2}$'dir, dolayısıyla uzunluğu $2\pi\sqrt{r^2 + c^2}$'dir. Bir silindiri bir doğru boyunca kesip düzleştirirsek, tur, dik kenarları $2\pi r$ ve $2\pi c$ olan bir dik üçgenin hipotenüsü olur.
2. @eq:cur-cycloid sikloidinin bir kemerinin hızı $0 \le t \le 2\pi$ için $2\sin(t/2)$'dir, dolayısıyla uzunluğu şudur:
$$ \int_0^{2\pi} 2\sin\tfrac{t}{2} \, dt = \Big[ -4\cos\tfrac{t}{2} \Big]_0^{2\pi} = 8 . $$
Kemerin uzunluğu tekerleğin yarıçapının 8 katıdır; bu, tekerleğin yuvarlandığı $2\pi$ uzaklığından biraz fazladır.
3. $f \in C^1([a, b])$ fonksiyonunun grafiği, hızı $\sqrt{1 + f'(t)^2}$ olan $(t, f(t))$ eğrisidir, dolayısıyla uzunluğu $\int_a^b \sqrt{1 + f'(t)^2} \, dt$ olur. $[0, 3]$ üzerinde $f(t) = \tfrac{2}{3} t^{3/2}$ için hız $\sqrt{1 + t}$'dir ve uzunluk $\big[ \tfrac{2}{3}(1 + t)^{3/2} \big]_0^3 = \tfrac{14}{3}$ bulunur.
:::

Hız integrallerinin pek azının kapalı biçimi vardır. $(2\cos t, \sin t)$ elipsinin hızı $\sqrt{4\sin^2 t + \cos^2 t}$'dir ve uzunluğu olan $9.6884482205\dots$, temel fonksiyonlarla ifade edilemeyen bir eliptik integraldir. Bu durumda uzunluğu N1'deki bir kuadratür kuralıyla ya da içten çizilmiş çokgenlerle hesaplarız.

::: algorithm alg:arc-length (Çokgenlerle ve Simpson kuralıyla yay uzunluğu)
1. girdi: $[a, b]$ üzerinde bir $\boldsymbol{\gamma}$ eğrisi, hızı $v = \lVert \boldsymbol{\gamma}' \rVert$ ve bir $m$ çift sayısı
2. $h = (b - a)/m$, $p = 0$ ve $\mathbf{x} = \boldsymbol{\gamma}(a)$ olsun
3. $i = 1, \ldots, m$ için:
4. | $\mathbf{y} = \boldsymbol{\gamma}(a + ih)$ olsun, $\lVert \mathbf{y} - \mathbf{x} \rVert$ değerini $p$'ye ekleyin ve $\mathbf{x} = \mathbf{y}$ olsun
5. $s$, $v$ için $[a, b]$ üzerinde $m$ dilimli Simpson kuralının değeri olsun (@alg:simpson)
6. $p$ çokgen uzunluğunu ve $s$ integralini döndürün
:::

$p$ çokgen uzunluğu her zaman en çok gerçek uzunluk kadardır. $C^2$ sınıfından bir eğri için hatası $h^2$ gibi azalır, çünkü $h$ uzunluğundaki bir parçanın kirişi, parçadan $h^3$ mertebesinde bir miktar kısadır. Pürüzsüz bir hız için Simpson kuralının hatası $h^4$ mertebesindedir. Elips için Go testi sırasıyla $m$'yi, çokgen uzunluğunu ve hatasını, sonra Simpson değerini ve hatasını yazdırır:

```text
m=8  9.4498195444  2.4e-01  9.7646514975  7.6e-02
m=16  9.6263503568  6.2e-02  9.6913221492  2.9e-03
m=32  9.6728923825  1.6e-02  9.6884601615  1.2e-05
m=64  9.6845578547  3.9e-03  9.6884482212  6.2e-10
```

Çokgen hatası her satırda yaklaşık 4 kat azalır. Simpson hatası çok daha hızlı azalır, çünkü elipsin hızı pürüzsüz ve periyodiktir. Çokgen uzunluğunu hesaplayan fonksiyon algoritmayı izler.

```go file=examples/N2/arclength/arclength.go region=polygon
h := (b - a) / float64(m)
p := 0.0
x := gamma(a)
for i := 1; i <= m; i++ {
    y := gamma(a + float64(i)*h)
    p += dist(x, y)
    x = y
}
return p
```

## Uzunluğu olmayan bir eğri

Sürekli bir eğrinin doğrultulabilir olması gerekmez. Eğri hızlı salındığında çokgenleri sınırsızca büyüyebilir.

::: example ex:cur-non-rectifiable (Uzunluğu sonsuz bir eğri)
$0 < t \le 1$ için $\boldsymbol{\gamma}(t) = (t, \, t\sin(1/t))$ ve $\boldsymbol{\gamma}(0) = (0, 0)$ olsun. $|t\sin(1/t)| \le t$ olduğundan eğri 0'da süreklidir; başka her yerde de sürekli fonksiyonların bileşkesi olarak süreklidir. İzi, @fig:cur-non-rectifiable içindeki resimde görüldüğü gibi $y = t$ ve $y = -t$ doğruları arasında salınır.

$t_k = 2/((2k + 1)\pi)$ anlarını alalım; bu anlarda $\sin(1/t_k) = \pm 1$ olur ve işaretler sırayla değişir. O zaman $\boldsymbol{\gamma}(t_k)$ ve $\boldsymbol{\gamma}(t_{k+1})$ noktalarının ikinci koordinatları $\pm t_k$ ve $\mp t_{k+1}$'dir, dolayısıyla aralarındaki kenar $t_k$'dan uzundur. $0 < t_m < \dots < t_1 < 1$ anlarından oluşan bölüntü, uzunluğu en az şu kadar olan bir çokgen verir:
$$ \sum_{k=1}^{m-1} t_k = \frac{2}{\pi} \sum_{k=1}^{m-1} \frac{1}{2k + 1} , $$
bu toplam da harmonik seri gibi $m$ büyüdükçe sonsuza ıraksar. Böylece $L(\boldsymbol{\gamma}) = \infty$ olur. Eğri her $t > 0$ için türevlenebilirdir, ama $\boldsymbol{\gamma}'$ 0 yakınında sınırlı değildir ve @thm:arc-length-integral uygulanamaz.
:::

::: figure fig:cur-non-rectifiable {fig=n2-non-rectifiable width=0.8}
$0 \le t \le 0.4$ için $(t, t\sin(1/t))$ eğrisi, kesikli $y = \pm t$ doğruları arasında. Noktalar, eğrinin doğrulara değdiği $t_k = 2/((2k + 1)\pi)$ anlarındaki noktalardır. Noktalardan geçen çokgen sınırlı bir kümede kalmasına rağmen uzunluğu sonsuzdur.
:::

::: check chk:cur-arc-length
1. $0 \le t \le 1$ için $(e^t\cos t, e^t\sin t)$ eğrisinin uzunluğunu bulun.
2. $\boldsymbol{\gamma}$ bir doğru parçasıysa her $P$ için $\ell(\boldsymbol{\gamma}, P) \le L(\boldsymbol{\gamma})$ eşitsizliğinin bir eşitlik olduğunu gösterin ve $P = \{a, b\}$ için eşitsizliğin kesin olduğu bir eğri örneği verin.
:::
