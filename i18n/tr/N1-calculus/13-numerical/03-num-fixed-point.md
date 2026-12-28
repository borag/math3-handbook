---
title: Sabit nokta yinelemesi
source: content/N1-calculus/13-numerical/03-num-fixed-point.md
source_hash: "ee900d98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^3 + x - 1 = 0$ denkleminin tek bir gerçek kökü vardır: $p \approx 0.6823$. Denklemi $x(1 + x^2) = 1$ biçiminde yazarsak, kökün @def:int-fixed-point anlamında $g(x) = 1/(1 + x^2)$ fonksiyonunun bir sabit noktası olduğunu görürüz. $x = g(x)$ için en basit yöntem, her çıktıyı yeniden girdi olarak kullanmaktır: $x_{n+1} = g(x_n)$. $x_0 = 0$ ile başlayınca aşağıdaki tablo elde edilir.

| $n$ | $x_n$ | $x_n - p$ |
| --- | --- | --- |
| 0 | $0$ | $-6.8 \cdot 10^{-1}$ |
| 1 | $1$ | $3.2 \cdot 10^{-1}$ |
| 4 | $0.6097560976$ | $-7.3 \cdot 10^{-2}$ |
| 10 | $0.6775383809$ | $-4.8 \cdot 10^{-3}$ |
| 30 | $0.6823272534$ | $-5.5 \cdot 10^{-7}$ |

Hataların işareti değişir ve her hata, bir öncekinin yaklaşık $0.64$ katıdır. Aynı kök $h(x) = 1 - x^3$ fonksiyonunun da bir sabit noktasıdır. Ancak $h$'nin yinelemesi $x_0 = 0.5$ ile başlayınca $0.875$, $0.330$, $0.964$, $0.104$ değerlerini verir ve sekiz adım sonra $0$ ile $1$ arasında gidip gelir. Aradaki fark $p$ yakınındaki eğimdir: $g'(p) \approx -0.635$ ve $h'(p) = -3p^2 \approx -1.397$.

@fig:num-cobweb içindeki örümcek ağı diyagramı bunun nedenini gösterir. Köşegen üzerindeki $(x_n, x_n)$ noktasından dikey olarak $(x_n, g(x_n))$ noktasındaki grafiğe gidin, sonra yatay olarak köşegen üzerindeki $(x_{n+1}, x_{n+1})$ noktasına dönün. Sabit noktanın yakınında grafik köşegenden daha az dikse yol sabit noktaya yaklaşır. Daha dikse yol ondan uzaklaşır.

::: figure fig:num-cobweb {fig=n1-cobweb width=0.85}
Örümcek ağı diyagramları. (a) $x_0 = 0$ ile başlayan $g(x) = 1/(1 + x^2)$ dönüşümü: $g$'nin sabit nokta $p$ yakınındaki eğimi $-1$ ile $0$ arasındadır ve yol içe doğru sarmal çizer. (b) $g(x) = (x^2 + 2)/3$ dönüşümünün sabit noktaları 1 ve 2'dir, $g'(1) = 2/3$ ve $g'(2) = 4/3$. $1.7$'den başlayan yol 1'e inen bir merdiven olur. $2.1$'den başlayan yol 2'den uzaklaşarak yükselir.
:::

::: definition def:contraction (Büzülme dönüşümü)
$I$ bir aralık olsun. $0 \le L < 1$ olan ve şunu sağlayan bir $L$ sabiti varsa $g : I \to I$ fonksiyonuna **büzülme dönüşümü** (contraction) denir:
$$ \lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert \qquad \text{şu değerlerin her biri için: } x, y \in I . $$ {#eq:num-contraction}
$L$ sayısı $g$'nin bir büzülme sabitidir.
:::

::: lean def:contraction
:::

İki koşul da önemlidir. $[1, \infty)$ üzerindeki $x + 1/x$ dönüşümü bütün uzaklıkları küçültür, ama küçültme çarpanları 1'e yakınsar ve dönüşümün sabit noktası yoktur.

::: example ex:num-contraction (Bir büzülme dönüşümü)
$I = [\tfrac12, 1]$ üzerinde $g(x) = 1/(1 + x^2)$ alın. $g$, $g(\tfrac12) = 0.8$ değerinden $g(1) = 0.5$ değerine azalır, bu yüzden $g(I) \subseteq I$ olur. $I$ üzerinde $\lvert g'(x) \rvert = 2x/(1 + x^2)^2$ ifadesinin en büyük değeri, $x = 1/\sqrt 3$ noktasında $3\sqrt 3/8 \approx 0.6495$'tir. Aşağıdaki @prop:num-derivative-contraction ile $g$, $I$ üzerinde $L = 0.65$ sabitli bir büzülme dönüşümüdür.
:::

::: theorem thm:contraction-fixed-point (Aralıkta büzülme dönüşümü teoremi)
$I$ kapalı bir aralık ve $g : I \to I$ de $L$ sabitli bir büzülme dönüşümü olsun. O zaman:

1. $g$'nin $I$ içinde tek bir $p$ sabit noktası vardır;
2. her $x_0 \in I$ için $x_{n+1} = g(x_n)$ dizisi $p$'ye yakınsar;
3. her $n$ için $\lvert x_n - p \rvert \le \dfrac{L^n}{1 - L} \lvert x_1 - x_0 \rvert$ önsel sınırı geçerlidir;
4. her $n \ge 1$ için $\lvert x_n - p \rvert \le \dfrac{L}{1 - L} \lvert x_n - x_{n-1} \rvert$ sonsal sınırı geçerlidir.
:::

::: proof
$n \ge 1$ için @eq:num-contraction eşitsizliğinden $\lvert x_{n+1} - x_n \rvert = \lvert g(x_n) - g(x_{n-1}) \rvert \le L \lvert x_n - x_{n-1} \rvert$ bulunur ve tümevarımla $\lvert x_{n+1} - x_n \rvert \le L^n \lvert x_1 - x_0 \rvert$ elde edilir. @prop:cpl-geometric-steps önermesi $C = \lvert x_1 - x_0 \rvert$ ve $r = L$ ile uygulanınca dizinin bir $p$ limiti olduğu ve $\lvert x_n - p \rvert \le L^n \lvert x_1 - x_0 \rvert / (1 - L)$ olduğu görülür. Bu, madde 3'tür.

$I$ kapalı bir aralıktır, bu yüzden uç noktaları bütün $x_n$ terimlerini sınırlar ve @prop:limit-preserves-le ile $p \in I$ olur. Bir büzülme dönüşümü süreklidir: $\varepsilon > 0$ verildiğinde $\delta = \varepsilon$ alın. Böylece @cor:cont-sequential ile $g(x_n) \to g(p)$ olur. Ama $g(x_n) = x_{n+1} \to p$ ve limit tektir, bu yüzden $g(p) = p$ olur. Bu, madde 2'yi ve madde 1'deki varlığı verir. $q \in I$ ikinci bir sabit nokta ise $\lvert p - q \rvert = \lvert g(p) - g(q) \rvert \le L \lvert p - q \rvert$ olur ve $L < 1$ olduğundan $p = q$ çıkar.

Madde 4 için $\lvert x_n - p \rvert = \lvert g(x_{n-1}) - g(p) \rvert \le L \lvert x_{n-1} - p \rvert \le L \lvert x_{n-1} - x_n \rvert + L \lvert x_n - p \rvert$ yazın. Son terimi sol tarafa geçirin ve $1 - L$'ye bölün.
:::

::: lean thm:contraction-fixed-point
:::

Önsel sınır, hesaptan önce kaç adımın yeterli olduğunu söyler. Sonsal sınır son adımı kullanır, bu yüzden bir durdurma kuralıdır. $[\tfrac12, 1]$ üzerinde $g(x) = 1/(1 + x^2)$ için $x_0 = \tfrac12$ ile başlarsak $\lvert x_1 - x_0 \rvert = 0.3$ olur ve $L = 0.65$ ile önsel sınır $n \ge 32$ için $10^{-6}$'nın altındadır. Sonsal sınır $n = 31$'de $10^{-6}$'nın altına düşer ve gerçek hata $n = 27$'den itibaren $10^{-6}$'nın altındadır.

$L$ sabiti ortalama değer teoreminden gelebilir.

::: proposition prop:num-derivative-contraction (Türev sınırı bir büzülme dönüşümü verir)
$g$, bir $I$ aralığında sürekli ve $I$'nın iç noktalarında türevlenebilir olsun ve orada $\lvert g'(x) \rvert \le L$ sağlansın. O zaman her $x, y \in I$ için $\lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert$ olur. Ayrıca $L < 1$ ve $g(I) \subseteq I$ ise $g$, $I$ üzerinde bir büzülme dönüşümüdür.
:::

::: proof
$I$ içinde $x < y$ için @thm:mean-value, $g(y) - g(x) = g'(\xi)(y - x)$ olacak biçimde bir $\xi \in (x, y)$ verir, bu yüzden $\lvert g(y) - g(x) \rvert \le L (y - x)$ olur.
:::

::: lean prop:num-derivative-contraction
:::

Bir sabit noktanın yakınında, o noktadaki eğim yeterlidir.

::: corollary cor:num-local-fixed-point (Çeken sabit noktalar)
$g$, bir $p$ sabit noktasını içeren açık bir aralıkta türevlenebilir olsun, $g'$ fonksiyonu $p$'de sürekli olsun ve $\lvert g'(p) \rvert < 1$ sağlansın. O zaman öyle bir $r > 0$ vardır ki her $x_0 \in [p - r, p + r]$ için $x_{n+1} = g(x_n)$ yinelemesi bu aralıkta kalır ve $p$'ye yakınsar. $g'(p) \ne 0$ ise yakınsama doğrusaldır ve her $n$ için $x_n \ne p$ olduğunda $(x_{n+1} - p)/(x_n - p) \to g'(p)$ olur.
:::

::: proof
$L = (1 + \lvert g'(p) \rvert)/2 < 1$ alın. $g'$ fonksiyonu $p$'de sürekli olduğundan, $\lvert x - p \rvert \le r$ için $\lvert g'(x) \rvert \le L$ olacak biçimde bir $r > 0$ vardır. $I = [p - r, p + r]$ üzerinde @prop:num-derivative-contraction, $\lvert g(x) - p \rvert = \lvert g(x) - g(p) \rvert \le L \lvert x - p \rvert \le r$ verir, bu yüzden $g(I) \subseteq I$ olur ve $g$, $I$ üzerinde bir büzülme dönüşümüdür. Yakınsamayı @thm:contraction-fixed-point verir. Oran için ortalama değer teoremi, $x_n$ ile $p$ arasında bir $\xi_n$ ile $x_{n+1} - p = g(x_n) - g(p) = g'(\xi_n)(x_n - p)$ verir. $\xi_n \to p$ olduğundan, $g'$'nin sürekliliği $g'(\xi_n) \to g'(p)$ verir.
:::

::: lean cor:num-local-fixed-point
:::

Tabloda hata oranları $g'(p) \approx -0.635$ değerine yakınsar. $\lvert g'(p) \rvert > 1$ ise ortalama değer teoremi, $p$ yakınında $x_n \ne p$ için $\lvert x_{n+1} - p \rvert > \lvert x_n - p \rvert$ verir ve $p$ yinelemeleri iter. $h(x) = 1 - x^3$ için ve @fig:num-cobweb içindeki 2 sabit noktası için durum budur.

::: algorithm alg:fixed-point (Sabit nokta yinelemesi)
1. girdi: $g$, $g$'nin kapalı bir $I$ aralığındaki bir büzülme sabiti $L$, bir başlangıç değeri $x \in I$, bir tolerans $\tau > 0$ ve bir adım sınırı $N$
2. $n = 1, 2, \ldots, N$ için:
3. | $y = g(x)$ ve $B = L \lvert y - x \rvert / (1 - L)$ olsun
4. | $x = y$ olsun
5. | $B \le \tau$ ise $x$ ve $B$ değerlerini döndürün
6. $N$ sınırına ulaşıldığını bildirin
:::

::: lean alg:fixed-point
:::

@thm:contraction-fixed-point teoreminin 4. maddesine göre, döndürülen $x$ değerinin sabit noktaya uzaklığı, yuvarlama hatası dışında, en çok $B \le \tau$'dur. Go sürümünde $g$ ve $L$ üzerindeki varsayımları çağıran taraf güvence eder.

```go file=examples/N1/fixedpoint/fixedpoint.go region=iterate
x = x0
for n = 1; n <= maxSteps; n++ {
    next := g(x)
    bound = L / (1 - L) * math.Abs(next-x) // |next - p| <= bound
    x = next
    if bound <= tol {
        return x, bound, n, nil
    }
}
```

$g(x) = 1/(1 + x^2)$, $L = 0.65$, $x_0 = 1$ ve $10^{-6}$ toleransı için örnek test şu sonucu ve önsel adım sayısını yazdırır.

```text
x = 0.6823279450 after 32 steps, |x - p| <= 6.7e-07
a priori steps: 33
```

Gerçek hata $1.4 \cdot 10^{-7}$'dir.

::: pitfall pit:num-fixed-point-form (Denklemin biçimi önemlidir)
Bir denklemin birçok sabit nokta biçimi vardır: $x^3 + x - 1 = 0$ için $x = 1/(1 + x^2)$ biçimi işe yarar, $x = 1 - x^3$ biçimi yaramaz. Yinelemeden önce $g$'nin kendi içine gönderdiği bir aralık bulun ve o aralıkta $\lvert g' \rvert$ değerini sınırlayın. $L$ sayısı 1'e yakınsa küçük adımlar küçük bir hata anlamına gelmez: sonsal sınırdaki $L/(1 - L)$ çarpanı büyüktür.
:::

::: check chk:num-fixed-point
1. $g(x) = \cos x$ fonksiyonunun $[0, 1]$ aralığını kendi içine gönderdiğini ve orada bir büzülme dönüşümü olduğunu gösterin. Bir $L$ sabiti verin.
2. $L = 0.9$ ve $\lvert x_1 - x_0 \rvert = 1$ olan bir büzülme dönüşümü için önsel sınır, $10^{-6}$'ya ulaşmak için kaç adım ister?
3. $g(x) = x^2$ fonksiyonunun sabit noktalarını bulun. Bunlardan hangisi yinelemeyi çeker, hangisi iter?
:::
