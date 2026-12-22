---
title: Lebesgue ölçütü
source: content/N3-real-analysis/13-lebesgue/03-leb-criterion.md
source_hash: "bc93e8d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann ölçütü, $U(f, P) - L(f, P)$ farkı küçük olan bir bölüntü ister (@thm:riemann-criterion). Bu fark, salınımlarla uzunlukların çarpımlarının toplamıdır. $f$'nin az salındığı parçalar farka az katkı yapar. $f$'nin çok salındığı parçaların toplam uzunluğu küçük olmalıdır. Lebesgue ölçütü bunun ne zaman mümkün olduğunu söyler.

## Ölçüt

::: theorem thm:leb-criterion (Lebesgue ölçütü)
Sınırlı bir $f \colon [a, b] \to \mathbb{R}$ fonksiyonu ancak ve ancak $f$'nin sürekli olmadığı noktaların $D$ kümesi sıfır ölçülü ise Riemann integrallenebilirdir.
:::

Noktaları $a = x_0 < \dots < x_m = b$, parçaları uzunlukları $\Delta x_i$ olan $J_i = [x_{i-1}, x_i]$ aralıkları olan bir $P$ bölüntüsü için fark şöyledir:
$$ U(f, P) - L(f, P) = \sum_{i = 1}^{m} \operatorname{osc}(f, J_i) \, \Delta x_i . $$ {#eq:leb-gap}

::: proof
Önce $f$'nin integrallenebilir olduğunu varsayalım. @prop:leb-oscillation-closed ve @prop:leb-countable-union gereğince her $D_{1/n}$ kümesinin sıfır ölçülü olduğunu göstermek yeterlidir. $n$ ile $\varepsilon > 0$ sayısını sabitleyin ve $U(f, P) - L(f, P) < \varepsilon / n$ olacak şekilde bir $P$ bölüntüsü seçin. İç kısmı $(x_{i-1}, x_i)$, $D_{1/n}$'nin bir $x$ noktasını içeren $J_i$ parçasına kötü parça deyin. Bu durumda küçük $\delta$ için $J_i$, $x$ çevresindeki $J_\delta$'yı içerir. Dolayısıyla $\operatorname{osc}(f, J_i) \ge \omega_f(x) \ge 1/n$ olur. @eq:leb-gap gereğince şu eşitsizlik geçerlidir:
$$ \frac1n \sum_{\text{kötü } i} \Delta x_i \le U(f, P) - L(f, P) < \frac{\varepsilon}{n} , $$
yani kötü parçaların toplam uzunluğu $\varepsilon$'dan küçüktür. $D_{1/n}$'nin diğer noktaları, $m + 1$ tane $x_i$ noktasının arasındadır. Her kötü parçayı, onu içeren ve uzunluğu $\Delta x_i + \varepsilon / m$ olan bir açık aralıkla değiştirin. Her $x_i$ noktasını uzunluğu $\varepsilon / (m + 1)$ olan bir açık aralıkla örtün. Bu açık aralıklar $D_{1/n}$'yi örter ve toplam uzunlukları $3 \varepsilon$'dan küçüktür. Böylece $D_{1/n}$ sıfır ölçülüdür.

Tersine, $D$'nin sıfır ölçülü olduğunu ve $[a, b]$ üzerinde $|f| \le B$ olduğunu varsayalım. $\eta > 0$ olsun. $D_\eta$ kümesi $D$'nin bir alt kümesidir, bu yüzden sıfır ölçülüdür. Ayrıca kapalı ve sınırlıdır, dolayısıyla kompakttır. Onu toplam uzunluğu $\eta$'dan küçük açık aralıklarla örtün ve bunlardan onu hâlâ örten sonlu sayıda aralığı tutun. Bunların birleşimi $G$, toplam uzunluğu $\eta$'dan küçük, sonlu sayıda ayrık açık aralığın birleşimidir. $K = [a, b] \setminus G$ kümesi sonlu sayıda kapalı aralığın birleşimidir ve her $x \in K$ için $\omega_f(x) < \eta$ olur.

Her $x \in K$ için $\operatorname{osc}(f, J_{\delta_x}) < \eta$ olacak şekilde bir $\delta_x > 0$ seçin. $(x - \delta_x, x + \delta_x)$ açık aralıkları kompakt $K$ kümesini örter. $\delta$, bu örtünün bir Lebesgue sayısı olsun (@thm:cpt-lebesgue-number). $G$'nin $[a, b]$ içinde kalan aralıklarının uç noktalarını içeren ve $K$'yi uzunluğu $\delta$'dan küçük parçalara kesen bir $P$ bölüntüsü seçin. $P$'nin her parçası ya $G$'nin kapanışında ya da $K$ içinde yer alır.

$G$'nin kapanışındaki parçaların toplam uzunluğu en çok $\eta$'dır ve her birinde $\operatorname{osc}(f, J_i) \le 2 B$ olur. $K$ içindeki bir $J_i$ parçasının çapı $\delta$'dan küçüktür. Bu yüzden $J_i$ parçası bir $(x - \delta_x, x + \delta_x)$ aralığının içinde yer alır ve $\operatorname{osc}(f, J_i) \le \eta$ olur. @eq:leb-gap gereğince şu eşitsizlik geçerlidir:
$$ U(f, P) - L(f, P) \le 2 B \eta + \eta (b - a) . $$
Küçük $\eta$ için bu, verilen her $\varepsilon > 0$ sayısından küçüktür. Böylece Riemann ölçütü gereğince $f$ integrallenebilirdir.
:::

@fig:leb-criterion-proof, ispatın ikinci yarısındaki bölüntüyü gösteriyor.

::: figure fig:leb-criterion-proof {fig=n3-leb-criterion-proof width=0.85}
İki sıçraması olan bir fonksiyon için @thm:leb-criterion ispatındaki bölüntü. Sıçramaların çevresindeki iki kısa aralığın toplam uzunluğu küçüktür ve bunlarda salınım büyüktür. Başka yerlerde parçalar kısadır ve her parçada infimum ile supremum arasındaki bant incedir. $U(f, P) - L(f, P)$ farkı, bantların toplam alanıdır.
:::

## Kötü hücreler

İspat bir test önerir. $[a, b]$ aralığını $h = (b - a)/n$ uzunluğunda $n$ hücreye kesin ve salınımın en az $\varepsilon$ olduğu hücrelerin uzunluklarını toplayın.

::: algorithm alg:leb-bad-intervals (Bir bölüntünün kötü hücreleri)
1. girdi: $a < b$, $n$, $\varepsilon > 0$ ve $f$'nin $J_i$ hücreleri üzerindeki $\operatorname{osc}(f, J_i)$ salınımları
2. $h = (b - a)/n$ ve $\beta = 0$ olsun
3. $i = 1, \dots, n$ için:
4. | $\operatorname{osc}(f, J_i) \ge \varepsilon$ ise $\beta = \beta + h$ olsun
5. $\beta$ değerini döndürün
:::

`oscillation` programı algoritmayı izler ve hücreleri $0$'dan başlayarak numaralandırır. 2'den 5'e kadar olan adımlar şu satırlardır.

```go file=examples/N3/oscillation/oscillation.go region=bad
h := (b - a) / float64(n)
bad := 0.0
for i := 0; i < n; i++ {
    if osc(i) >= eps {
        bad += h
    }
}
return bad
```

::: proposition prop:leb-bad-length (Kötü hücreler ve integrallenebilirlik)
$f$, $[a, b]$ üzerinde sınırlı olsun ve $\beta_n(\varepsilon)$, @alg:leb-bad-intervals algoritmasının çıktısı olsun. Bu durumda $f$ ancak ve ancak her $\varepsilon > 0$ için $n \to \infty$ iken $\beta_n(\varepsilon) \to 0$ ise integrallenebilirdir.
:::

::: proof
$P_n$, aralığı $n$ hücreye ayıran bölüntü olsun ve $|f| \le B$ olsun. @eq:leb-gap gereğince kötü hücreler $\varepsilon \beta_n(\varepsilon) \le U(f, P_n) - L(f, P_n)$ eşitsizliğini verir. Bütün hücreler birlikte $U(f, P_n) - L(f, P_n) \le 2 B \beta_n(\varepsilon) + \varepsilon (b - a)$ eşitsizliğini verir. $f$ integrallenebilirse, incelik $0$'a yakınsarken fark $0$'a yakınsar, çünkü üst ve alt toplamlar $P_n$'nin Riemann toplamlarının supremumu ve infimumudur (@thm:riemann-sums-converge). Böylece $\beta_n(\varepsilon) \to 0$ olur. Tersine, ikinci eşitsizlik ve Riemann ölçütü integrallenebilirliği verir.
:::

Program, Thomae fonksiyonunun bir hücredeki salınımını tam olarak hesaplar: salınım, hücrenin bir $p/q$ kesri içerdiği en küçük $q$ için $1/q$'dur. $\varepsilon = 0.1$ için $n = 100$, $1000$ ve $10\,000$ değerlerinde $\beta_n = 0.44$, $0.048$ ve $0.0048$ çıkar. Kötü hücreler, $[0, 1]$ içinde $q \le 10$ olan $33$ kesirden birini içeren hücrelerdir. Bu yüzden $\beta_n$, $1/n$ gibi azalır. Bir sonraki kısım, böyle bir fonksiyonun neden integrallenebilir olduğunu açıklıyor.

::: check chk:leb-criterion
1. @thm:leb-criterion teoremini kullanarak $\{1, \frac12, \frac13, \dots\}$ kümesinin gösterge fonksiyonunun $[0, 1]$ üzerinde integrallenebilir olduğunu gösterin.
2. Aynı teoremi kullanarak Cantor kümesinin gösterge fonksiyonunun $[0, 1]$ üzerinde integrallenebilir olduğunu gösterin. İntegrali kaçtır?
3. İspatın ilk yarısında, bölüntünün $x_i$ noktaları neden ayrı bir örtü ister?
:::
