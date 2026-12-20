---
title: Görüntü kümesini dilimlemek
source: content/N6-measure/01-riemann-not-enough/03-riem-slicing.md
source_hash: "93d88ef4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue'in fikri, bir fonksiyonun tanım kümesini değil görüntü kümesini kesmekti. @fig:riem-opening içindeki sağ panel bunu gösterir. Önce küçük bir durumu çözelim.

## Çözümlü bir örnek

$[0, 4]$ üzerinde $f$, $[0, 1)$, $[1, 2)$, $[2, 3)$, $[3, 4]$ parçalarında sırasıyla $2$, $1$, $3$, $1$ değerlerini alan basamak fonksiyonu olsun. Bu parçalar üzerindeki Riemann toplamı soldan sağa gider ve değer çarpı uzunluk ekler:
$$ 2 \cdot 1 + 1 \cdot 1 + 3 \cdot 1 + 1 \cdot 1 = 7 . $$
Lebesgue ise değerler üzerinden gider. $1$ değeri, uzunluğu $2$ olan $\{f = 1\} = [1, 2) \cup [3, 4]$ üzerinde alınır. $2$ değeri $[0, 1)$ üzerinde, $3$ değeri $[2, 3)$ üzerinde alınır ve her birinin uzunluğu $1$'dir. Böylece
$$ 1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 = 7 . $$
İki toplam da aynı çarpımları içerir. Riemann bunları yere göre, Lebesgue ise değere göre gruplar. Değere göre gruplamak için $\{f = 1\}$ gibi bir kümenin uzunluğu gerekir ve bu küme bir aralık olmak zorunda değildir.

## Lebesgue toplamları

Başka fonksiyonlar için değer aralıklarına göre grupları oluştururuz. Görüntü kümesini $y_0 \le f < y_m$ olacak biçimde $y_0 < y_1 < \dots < y_m$ düzeyleriyle keselim ve şu kümeleri tanımlayalım:
$$ E_k = \{ x : y_{k-1} \le f(x) < y_k \} , \qquad k = 1, \dots, m . $$ {#eq:riem-level-sets}
$E_k$ kümeleri ayrıktır ve tanım kümesini örter. Bu bölümde bir nokta, uzunluğu $0$ olan bir aralık sayılır. Aralıkların sonlu bir $E$ birleşiminin $|E|$ uzunluğu, birleşimi $E$ olan ayrık aralıkların uzunlukları toplamıdır.

::: definition def:riem-lebesgue-sum (Lebesgue toplamı)
$f$, $[a, b]$ üzerinde bir fonksiyon olsun ve $y_0 < y_1 < \dots < y_m$, $y_0 \le f < y_m$ olacak biçimde düzeyler olsun. @eq:riem-level-sets içindeki her $E_k$ kümesi aralıkların sonlu bir birleşimi olsun. Bu düzeyler için $f$'nin alt ve üst **Lebesgue toplamı** (Lebesgue sum) sırasıyla şunlardır:
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \qquad \text{ve} \qquad \sum_{k=1}^{m} y_k \, |E_k| . $$
:::

$f$ ne kadar salınırsa salınsın, iki toplam en fazla $\max_k (y_k - y_{k-1}) \cdot (b - a)$ kadar farklıdır. Bedeli, $E_k$ kümelerinin bir uzunluğunun olması gerektiğidir.

::: proposition prop:riem-slicing-step (Bir basamak fonksiyonunu dilimlemek)
$\varphi$, $[a, b]$ üzerinde bir basamak fonksiyonu olsun ve $y_0 < \dots < y_m$, $y_0 \le \varphi < y_m$ olacak biçimde düzeyler olsun. O zaman her $E_k$ aralıkların sonlu bir birleşimidir ve
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \;\le\; \int_a^b \varphi \;\le\; \sum_{k=1}^{m} y_k \, |E_k| . $$
$\varphi$'nin her değeri düzeylerden biriyse, alt Lebesgue toplamı $\int_a^b \varphi$'ye eşittir.
:::

::: proof
$\varphi$, bir bölüntünün $(x_{i-1}, x_i)$ parçalarında $c_i$ olsun ve $I_k$, $y_{k-1} \le c_i < y_k$ koşulunu sağlayan $i$ değerlerinin kümesi olsun. O zaman $E_k$, $i \in I_k$ olan parçaların ve bazı $x_i$ noktalarının birleşimidir, dolayısıyla $|E_k| = \sum_{i \in I_k} (x_i - x_{i-1})$ olur. Her $i$ tek bir $I_k$ içindedir ve $i \in I_k$ için $y_{k-1} \le c_i < y_k$ geçerlidir. $i$ üzerinden toplamak iki sınırı verir. Her $c_i$ bir düzey ise soldaki sınırda eşitlik olur.
:::

## Çubuklar ve levhalar

@fig:riem-lebesgue-sum bir alt Lebesgue toplamını iki biçimde gösterir: $E_k$ kümeleri üzerinde $y_{k-1}$ yüksekliğinde çubuklar olarak ve yatay levhalar olarak. $y_{j-1}$ ile $y_j$ arasındaki levha $\{f \ge y_j\}$ kümesinin üzerinde durur.

::: figure fig:riem-lebesgue-sum {fig=n6-riem-lebesgue-sum width=0.95}
@fig:riem-opening içindeki fonksiyon ve $y_k = k/10$ düzeyleri. Solda: $E_k$ üzerinde $y_{k-1}$ yüksekliğinde çubuklar. Dört aralıktan oluşan $E_7$ üzerindeki çubuklar vurgu renginde. Sağda: $\{f \ge y_j\}$ üzerinde $y_j - y_{j-1}$ yüksekliğinde levhalar. $\{f \ge 0.7\}$ üzerindeki levha vurgu renginde. İkisi de $0.45$ verir. Bu değer, $0.1$ aralığından daha az bir farkla $\frac12$ integralinin altındadır.
:::

İki resim aynı sayıyı verir. $y_0 = 0 \le f$ olsun. O zaman $y_{k-1} = \sum_{j=1}^{k-1} (y_j - y_{j-1})$ olur ve iki sonlu toplamın sırasını değiştirmek şunu verir:
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| = \sum_{k=1}^{m} \sum_{j=1}^{k-1} (y_j - y_{j-1}) \, |E_k| = \sum_{j=1}^{m-1} (y_j - y_{j-1}) \, |\{ f \ge y_j \}| , $$ {#eq:riem-layer-cake}
Burada $k > j$ olan $E_k$ kümeleri birlikte $\{f \ge y_j\}$ kümesini oluşturur. Düzeyler inceldikçe sağ taraf, Bölüm 7'nin her ölçü için ispatladığı katmanlı pasta formülüne, yani $\int f = \int_0^\infty |\{f > t\}| \, dt$ formülüne yakınsar.

`slices` programı $E_k$ kümelerini $n$ hücrelik bir ızgara üzerinde ölçer. Bir hücrenin orta noktasında $f$ değeri $[y_{k-1}, y_k)$ içindeyse hücreyi $E_k$ içine koyar.

::: algorithm alg:riem-lebesgue-sum (Izgara üzerinde bir Lebesgue toplamı)
1. girdi: $[a, b]$ üzerinde $f$, $y_0 \le f < y_m$ olacak biçimde $y_0 < \dots < y_m$ düzeyleri ve $n$ hücre sayısı
2. $h = (b - a)/n$ ve $k = 1, \dots, m$ için $s_k = 0$ olsun
3. $i = 0, \dots, n - 1$ için
4. | $y_{k-1} \le f(a + (i + \frac12) h) < y_k$ olan $k$'yi bulun ve $s_k = s_k + h$ yapın
5. $\sum_{k=1}^{m} y_{k-1} s_k$ değerini döndürün
:::

2'den 5'e kadar olan adımlar şu satırlardır. Burada `level`, $k$'yi ikiye bölme ile bulur.

```go file=examples/N6/slices/slices.go region=lebesgue
size := make([]float64, m+1) // size[k] is the length of E_k
h := (b - a) / float64(n)
for i := 0; i < n; i++ {
    v := f(a + (float64(i)+0.5)*h)
    size[level(ys, v)] += h
}
sum := 0.0
for k := 1; k <= m; k++ {
    sum += ys[k-1] * size[k]
}
return sum
```

@fig:riem-lebesgue-sum içindeki fonksiyon için $n = 20\,000$ ile program $m = 10$ için $0.45$ döndürür. Testler, $m = 10$, $100$ ve $1000$ için sonucun Riemann toplamından en fazla $1/m$ uzakta kaldığını kontrol eder.

## Dilimlemenin gerek duyduğu kümeler

Sürekli bir fonksiyon için $\{f > t\}$ kümeleri basittir. @fig:riem-slices bunları dört tümsekli bir fonksiyon için gösterir.

::: figure fig:riem-slices {fig=n6-riem-slices width=1.0}
$[0, 2]$ üzerinde dört tümsekli sürekli bir $g$ fonksiyonu ve $t = 0.3$, $0.5$, $0.7$ için $\{g > t\}$ kümeleri. Bu kümeler eksen üzerinde kalın çizilmiştir. Sırasıyla $3$, $4$ ve $2$ açık aralığın birleşimidir, uç noktaları içi boş çizilmiştir ve her uçta grafik $y = t$ kesikli doğrusunu keser.
:::

::: proposition prop:riem-level-sets-open (Sürekli bir fonksiyonun düzey kümeleri)
$f \colon \mathbb{R} \to \mathbb{R}$ sürekli ve $t \in \mathbb{R}$ olsun. O zaman $\{f > t\}$ bir [[open-set|açık küme]]dir ve sayılabilir çoklukta ayrık açık aralığın birleşimidir.
:::

::: proof
$f(x) > t$ ise süreklilikten dolayı $x$ yakınında $f > t$ olur, dolayısıyla $\{f > t\}$ açıktır. $\mathbb{R}$'nin her açık alt kümesi, bağlantılı bileşenleri olan ayrık açık aralıkların birleşimidir (@exr:mtop-open-sets-of-r). Her bileşen bir rasyonel sayı içerir ve farklı bileşenler farklı rasyonel sayılar içerir, bu yüzden bileşenler sayılabilir çoklukta olur.
:::

Böylece sürekli bir $f$ için $\{f > t\}$ kümesinin apaçık bir uzunluğu vardır: aralıklarının uzunlukları toplamı (bkz. ayrıca @exr:riem-lebesgue-sums-converge).

Limitler bunu bozar. $f_n$ dizisi artarak $f$'ye yakınsıyorsa, ancak ve ancak bir $n$ için $f_n(x) > t$ ise $f(x) > t$ olur. Dolayısıyla şu eşitlik geçerlidir:
$$ \{ f > t \} = \bigcup_{n \ge 1} \{ f_n > t \} . $$ {#eq:riem-union-of-slices}
@sec:riem-limits içindeki sivri uçlu fonksiyonlar için $\{f_n > \frac12\} = \{r_1, \dots, r_n\}$ sonludur. Ama $\{D > \frac12\} = \mathbb{Q} \cap [0, 1]$ yoğundur ve hiçbir aralık içermez, bu yüzden aralıkların sonlu bir birleşimi değildir. Limiti dilimlemek için böyle kümeler için bir uzunluğa ihtiyacımız var. @eq:riem-union-of-slices ise $\{f_n > t\}$ kümelerinin uzunluklarının limitini akla getirir. Bir sonraki kısım bunu bir istekler listesine dönüştürür.

::: check chk:riem-slicing
1. Çözümlü örnekteki basamak fonksiyonunun alt ve üst Lebesgue toplamını $0, 2, 4$ düzeyleri için hesaplayın.
2. $[0, 1]$ üzerinde $f(x) = x$ ve $0, \frac12, 1, \frac32$ düzeyleri için $E_k$ kümelerini, alt Lebesgue toplamını ve @eq:riem-layer-cake eşitliğinin iki tarafını bulun.
3. Sürekli bir $f$ için $\{f \ge t\}$ açık mıdır? $\{f \ge t\}$ kümesi, $\{f < t\}$ cinsinden nedir?
:::
