---
title: Toplam değişim
source: content/N3-real-analysis/12-bounded-variation/01-bv-variation.md
source_hash: "c9cfd675"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[a, b]$ aralığının bir bölüntüsü, bir fonksiyonun grafiğini parçalara ayırır. Her parçada fonksiyonun bir uçtan ötekine ne kadar hareket ettiğini kaydeder ve bu uzaklıkları toplarız. Daha ince bölüntüler hareketin daha fazlasını görür ve bütün bölüntüler üzerinden alınan supremum, grafiğin toplam yukarı aşağı yolunu ölçer.

## Bir fonksiyonun değişimi

N1'deki gibi (@def:ri-partition), $[a, b]$ aralığının bir bölüntüsü $P$, $a = x_0 < x_1 < \dots < x_m = b$ noktalarından oluşan sonlu bir kümedir. $f \colon [a, b] \to \mathbb{R}$ fonksiyonu için şunu yazarız:
$$ V(f, P) = \sum_{i = 1}^{m} |f(x_i) - f(x_{i-1})| . $$ {#eq:bv-variation-sum}

::: definition def:bv-variation (Toplam değişim)
$f \colon [a, b] \to \mathbb{R}$ fonksiyonunun **toplam değişim**i (total variation) şu sayıdır:
$$ V_a^b(f) = \sup_P V(f, P) , $$
burada supremum, $[a, b]$ aralığının bütün $P$ bölüntüleri üzerinden alınır. Bu, $[0, \infty]$ içinde bir sayıdır.
:::

::: lean def:bv-variation
:::

$x_{i-1}$ ile $x_i$ arasına bir $y$ noktası eklersek $|f(x_i) - f(x_{i-1})|$ terimi $|f(y) - f(x_{i-1})| + |f(x_i) - f(y)|$ olur. Üçgen eşitsizliği gereğince bu en az onun kadar büyüktür. Bu yüzden $P$'nin bir inceltmesi olan $Q$ için şu eşitsizlik geçerlidir:
$$ V(f, Q) \ge V(f, P) . $$ {#eq:bv-refinement}
$\{a, b\}$ bölüntüsü $V_a^b(f) \ge |f(b) - f(a)|$ verir. @fig:bv-opening içindeki fonksiyon için dört dönüş noktasındaki bölüntü $6.08$ toplamını verir. $f$ dönüş noktaları arasında monoton olduğundan her inceltme bu değeri korur. Böylece $V_0^3(f) = 6.08$ olur.

::: definition def:bv-bounded-variation (Sınırlı değişim)
$V_a^b(f) < \infty$ olduğunda $f \colon [a, b] \to \mathbb{R}$ fonksiyonunun **sınırlı değişim**i (bounded variation) vardır. Bu fonksiyonların kümesini $BV[a, b]$ ile gösteririz.
:::

::: lean def:bv-bounded-variation
:::

Sınırlı değişimli bir fonksiyon sınırlıdır. $x \in [a, b]$ için $\{a, x, b\}$ bölüntüsü $|f(x) - f(a)| \le V_a^b(f)$ verir, yani $|f(x)| \le |f(a)| + V_a^b(f)$ olur. Üçgen eşitsizliği $V(f + g, P) \le V(f, P) + V(g, P)$ ve $V(cf, P) = |c| \, V(f, P)$ verir. Dolayısıyla sınırlı değişimli fonksiyonların toplamları ve katları da sınırlı değişimlidir ve $BV[a, b]$ bir vektör uzayıdır. Çarpımlar @exr:bv-algebra alıştırmasında ele alınır.

## Monoton ve Lipschitz fonksiyonlar

Artan bir fonksiyon için @eq:bv-variation-sum içindeki terimler $f(x_i) - f(x_{i-1})$'dir ve teleskopik toplam her bölüntü için $f(b) - f(a)$ olur. Yani artan bir fonksiyon için $V_a^b(f) = f(b) - f(a)$, azalan bir fonksiyon için $V_a^b(f) = f(a) - f(b)$ olur. Pürüzsüz fonksiyonların da sınırlı değişimi vardır.

::: proposition prop:bv-lipschitz (Lipschitz ve pürüzsüz fonksiyonlar)
1. Bütün $x, y \in [a, b]$ için $|f(x) - f(y)| \le L |x - y|$ ise $V_a^b(f) \le L (b - a)$ olur.
2. $f$'nin $[a, b]$ üzerinde sürekli bir türevi varsa
$$ V_a^b(f) = \int_a^b |f'(x)| \, dx . $$ {#eq:bv-variation-integral}
:::

::: proof
1. Her bölüntü için $V(f, P) \le \sum L (x_i - x_{i-1}) = L (b - a)$ olur.
2. Analizin temel teoremi (@thm:ftc-second) gereğince $|f(x_i) - f(x_{i-1})| = \big| \int_{x_{i-1}}^{x_i} f' \big| \le \int_{x_{i-1}}^{x_i} |f'|$ olur. $i$ üzerinden toplarız ve $V(f, P) \le \int_a^b |f'|$ buluruz. Ters eşitsizlik için ortalama değer teoremi (@thm:mean-value), $f(x_i) - f(x_{i-1}) = f'(s_i)(x_i - x_{i-1})$ olacak biçimde bir $s_i \in (x_{i-1}, x_i)$ noktası verir. Böylece $V(f, P) = \sum |f'(s_i)| (x_i - x_{i-1})$, en az $|f'|$ fonksiyonunun $P$ için alt toplamı kadardır. Alt toplamların $P$ üzerinden supremumu $\int_a^b |f'|$ integralidir, dolayısıyla $V_a^b(f) \ge \int_a^b |f'|$ olur.
:::

::: lean prop:bv-lipschitz
:::

Örneğin $V_0^{2\pi}(\sin) = \int_0^{2\pi} |\cos x| \, dx = 4$ olur. Sinüs $1$ artar, $2$ azalır ve $1$ artar. $0$'da değeri $0$ olan $x^2 \sin(1/x)$ fonksiyonunun türevi, $x \ne 0$ için $2x \sin(1/x) - \cos(1/x)$ ve $0$'da $0$'dır. Türev $[0, 1]$ üzerinde $3$ ile sınırlıdır. Bu yüzden ortalama değer teoremi fonksiyonu $3$ sabitiyle Lipschitz yapar ve fonksiyonun $[0, 1]$ üzerinde sınırlı değişimi vardır. $x^2$ çarpanı önemlidir.

::: example ex:bv-xsin (Sınırsız değişimli sürekli bir fonksiyon)
$0 < x \le 1$ için $f(x) = x \sin(1/x)$ ve $f(0) = 0$ olsun. $|f(x)| \le x$ sınırı $f$'yi $0$'da sürekli yapar, yani $f$, $[0, 1]$ üzerinde süreklidir. $x_k = 1/((k + \frac12)\pi)$ noktalarında sinüs $\pm 1$'dir ve $f(x_k) = (-1)^k x_k$ olur. $0 < x_n < x_{n-1} < \dots < x_1 < 1$ bölüntüsü şunu verir:
$$ V(f, P) \ge \sum_{k = 1}^{n - 1} |f(x_k) - f(x_{k+1})| = \sum_{k = 1}^{n - 1} (x_k + x_{k+1}) \ge \frac{1}{\pi} \sum_{k = 1}^{n - 1} \frac{1}{k + 1} . $$
Harmonik seri ıraksar, dolayısıyla $V_0^1(f) = \infty$ olur. @fig:bv-xsin iki kez toplanan $x_k$ yüksekliklerini gösteriyor.
:::

::: figure fig:bv-xsin {fig=n3-bv-xsin width=0.85}
$x \sin(1/x)$ fonksiyonu, $y = \pm x$ doğruları arasında, $[0, 0.4]$ üzerinde. $x_k = 1/((k + \frac12)\pi)$ noktalarında doğrulara değer. $x_{k+1}$'den $x_k$'ya her adım değeri $x_k + x_{k+1}$ kadar oynatır. Bu yükseklikler $2/(\pi k)$ gibi azalır, bu yüzden toplamları ıraksar.
:::

## Değişim aralıklar üzerinde toplanır

::: proposition prop:bv-additive (Değişimin toplamsallığı)
$a < c < b$ olsun. O zaman $V_a^b(f) = V_a^c(f) + V_c^b(f)$ olur; $\infty$ için olağan kurallar geçerlidir. Özellikle $f$'nin, ancak ve ancak $[a, c]$ ve $[c, b]$ üzerinde sınırlı değişimi varsa $[a, b]$ üzerinde sınırlı değişimi vardır.
:::

::: proof
$[a, c]$ aralığının bir $P_1$ bölüntüsü ile $[c, b]$ aralığının bir $P_2$ bölüntüsü birlikte, $[a, b]$ aralığının $V(f, P) = V(f, P_1) + V(f, P_2)$ olan bir $P$ bölüntüsünü oluşturur. Önce $P_1$ üzerinden, sonra $P_2$ üzerinden supremum alırız ve $V_a^b(f) \ge V_a^c(f) + V_c^b(f)$ buluruz. Tersine, $P$, $[a, b]$ aralığının bir bölüntüsü ve $Q = P \cup \{c\}$ olsun. @eq:bv-refinement gereğince $V(f, P) \le V(f, Q)$ olur ve $Q$, $[a, c]$ ile $[c, b]$ aralıklarının bölüntülerine ayrılır. Böylece $V(f, P) \le V_a^c(f) + V_c^b(f)$ olur ve supremum için de aynısı geçerlidir.
:::

::: lean prop:bv-additive
:::

## Değişimi hesaplamak

Tanım bütün bölüntüler üzerinden bir supremum alır ve bir program yalnızca sonlu sayıda bölüntü deneyebilir. Sürekli fonksiyonlar için düzgün bölüntüler yeterlidir.

::: proposition prop:bv-mesh-limit (Limit olarak değişim)
$f$, $[a, b]$ üzerinde sürekli olsun. O zaman $P$'nin inceliği $0$'a yakınsarken $V(f, P) \to V_a^b(f)$ olur. Özellikle $n$ parçalı düzgün bölüntülerin toplamları, $V_a^b(f)$ sonlu olsun ya da olmasın, $V_a^b(f)$ değerine yakınsar.
:::

::: proof
@thm:mcont-heine-cantor gereğince $f$ düzgün süreklidir. $\omega(\delta)$, $|u - v| \le \delta$ üzerinden $|f(u) - f(v)|$ değerlerinin supremumu olsun. Böylece $\delta \to 0$ iken $\omega(\delta) \to 0$ olur. $s < V_a^b(f)$ bir sayı olsun ve $V(f, P_0) > s$ olan, $(a, b)$ içinde $k$ noktası bulunan bir $P_0$ bölüntüsü alalım. $P$'nin inceliği $\delta$ olsun. $x_{i-1}$ ile $x_i$ arasına bir $y$ noktası eklediğimizde toplam en çok $|f(y) - f(x_{i-1})| + |f(x_i) - f(y)| \le 2 \omega(\delta)$ kadar artar. Böylece $V(f, P) \ge V(f, P \cup P_0) - 2 k \, \omega(\delta) \ge V(f, P_0) - 2 k \, \omega(\delta)$ olur ve bu, küçük $\delta$ için $s$'yi aşar. Her $P$ için $V(f, P) \le V_a^b(f)$ olduğundan iddia ispatlanır.
:::

::: algorithm alg:bv-variation (Örneklenmiş bir fonksiyonun değişimi)
1. girdi: $f$, $a < b$ ve parça sayısı $n$
2. $i = 0, \dots, n$ için $x_i = a + i (b - a)/n$ olsun
3. $V = 0$ olsun
4. $i = 1, \dots, n$ için:
5. | $V = V + |f(x_i) - f(x_{i-1})|$ olsun
6. $V$ değerini döndürün
:::

`stieltjes` adlı Go programı algoritmayı izler. 3'ten 5'e kadar olan adımlar şu satırlardır.

```go file=examples/N3/stieltjes/stieltjes.go region=variation
v := 0.0
prev := f(x[0])
for _, xi := range x[1:] {
    cur := f(xi)
    if cur > prev {
        v += cur - prev
    } else {
        v += prev - cur
    }
    prev = cur
}
```

@fig:bv-opening içindeki fonksiyon için $n = 16$, $256$ ve $4096$ parçalı toplamlar $5.9968$, $6.0759$ ve $6.0762$'dir. $[0, 1]$ üzerinde $x \sin(1/x)$ için $n = 2^8$, $2^{12}$, $2^{16}$ ve $2^{20}$ parçalı toplamlar $2.32$, $3.21$, $4.06$ ve $4.97$'dir. $n$ her $16$ ile çarpıldığında yaklaşık $0.88 = (\log 16)/\pi$ kadar artarlar, yani $(\log n)/\pi$ gibi büyürler ve @prop:bv-mesh-limit bunların sonlu bir limitinin olmadığını doğrular.

::: check chk:bv-variation
1. $f(x) = x^2$ için $V_{-1}^{2}(f)$ değerini bulun.
2. $f$, $[0, 1)$ üzerinde $0$ ve $[1, 2]$ üzerinde $1$ olsun. $g$ ise $g(1) = 3$ dışında $f$'ye eşit olsun. $V_0^2(f)$ ve $V_0^2(g)$ değerlerini bulun.
3. $f$ ancak ve ancak sabitse $V_a^b(f) = 0$ olduğunu gösterin.
:::
