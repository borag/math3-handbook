---
title: Ara değer teoremi
source: content/N1-calculus/06-intervals/01-int-ivt.md
source_hash: "20bc27bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = x^3 - x - 1$ fonksiyonunu $[1, 2]$ üzerinde alın. O zaman $f(1) = -1$ ve $f(2) = 5$ olur. Orta noktada $f(1.5) = 0.875 > 0$ olur, bu yüzden işaret $[1, 1.5]$ üzerinde değişir. Sonraki orta noktada $f(1.25) = -0.296875 < 0$ olur, bu yüzden işaret $[1.25, 1.5]$ üzerinde değişir. Her adım aralığı yarıya böler ve işaret değişimini aralığın içinde tutar. Aralıklar tek bir $c$ noktasına daralır; soru, $f(c) = 0$ olup olmadığıdır.

Rasyonel sayılar üzerinde cevap hayır olabilir. $g(x) = x^2 - 2$ polinomu $\mathbb{Q}$ üzerinde süreklidir ve $g(1) = -1 < 0 < 2 = g(2)$ olur. $g$ için ikiye bölme aralıkları, Bölüm 1'deki tablonun aralıklarıdır. Bu aralıklar $\mathbb{Q}$ içinde olmayan $\sqrt 2$ sayısına daralır ve hiçbir rasyonel $x$ için $g(x) = 0$ olmaz. Bu yüzden aşağıdaki teorem, iç içe aralıklar özelliği aracılığıyla $\mathbb{R}$'nin tamlığını gerektirir.

::: theorem thm:intermediate-value (Ara değer teoremi)
$f$, $[a, b]$ üzerinde sürekli olsun ve $y$, $f(a)$ ile $f(b)$ arasında bir sayı olsun. O zaman $f(c) = y$ olacak şekilde bir $c \in [a, b]$ vardır.
:::

::: proof
$y = f(a)$ ya da $y = f(b)$ ise $c = a$ ya da $c = b$ alın. Aksi hâlde $y$, $f(a)$ ile $f(b)$ arasında kesin olarak yer alır. $g(x) = f(x) - y$ fonksiyonu @thm:continuity-algebra gereğince süreklidir ve $g$'nin bir sıfırı, $f(c) = y$ olan bir noktadır. $g(a) > 0$ ise $g$ yerine $-g$ alın. Böylece $g(a) < 0 < g(b)$ olduğunu varsayabiliriz.

$a_0 = a$ ve $b_0 = b$ olsun. $g(a_k) < 0 \le g(b_k)$ olan $[a_k, b_k]$ verildiğinde $m = (a_k + b_k)/2$ alın. $g(m) < 0$ ise $[a_{k+1}, b_{k+1}] = [m, b_k]$ yazın, değilse $[a_{k+1}, b_{k+1}] = [a_k, m]$ yazın. Her iki durumda da $g(a_{k+1}) < 0 \le g(b_{k+1})$ olur, yeni aralık eskisinin içinde kalır ve $b_k - a_k = (b - a)/2^k$ olur.

Aralıklar iç içedir ve $2^k > k$ olduğundan, @cor:reals-one-over-n gereğince uzunlukları her $\varepsilon > 0$ sayısından küçük hâle gelir. @prop:reals-nested-intervals gereğince bu aralıkların tek bir ortak noktası vardır; bu nokta $c$ olsun. $c \in [a, b]$ olur.

$g(c) < 0$ olduğunu varsayın. @prop:cont-sign gereğince $|x - c| < \delta$ olan her $x \in [a, b]$ için $g(x) < 0$ olacak şekilde bir $\delta > 0$ vardır. $(b - a)/2^k < \delta$ olacak şekilde bir $k$ alın. $c \in [a_k, b_k]$ olduğundan $|b_k - c| < \delta$ elde ederiz, bu yüzden $g(b_k) < 0$ olur ve bu yanlıştır. $g(c) > 0$ olduğunu varsayın. Aynı akıl yürütme $a_k$ ile $g(a_k) > 0$ verir ve bu da yanlıştır. Demek ki $g(c) = 0$.
:::

::: lean thm:intermediate-value
:::

İspat bir inşadır: her adım $g$'nin bir değerini hesaplar ve işaret değişimini içeren yarıyı tutar. @fig:int-bisection, $x^3 - x - 1$ için adımları çiziyor; tablo da adımları sıralıyor. Tabloda $m_k$, $[a_k, b_k]$ aralığının orta noktasıdır.

::: figure fig:int-bisection {fig=n1-ivt-bisection width=1}
$[1, 2]$ üzerinde $f(x) = x^3 - x - 1$ için ikiye bölme. (a) Kökün yakınında grafik; ilk üç orta nokta $1.5$, $1.25$ ve $1.375$ ve her birinde $f$'nin işareti. (b) $k = 0$'dan 6'ya kadar $[a_k, b_k]$ aralıkları. Her biri üstündeki aralığın bir yarısıdır ve $1.3247\dots$ kökündeki kesikli çizgi hepsini keser.
:::

| $k$ | $a_k$ | $b_k$ | $m_k$ | $f(m_k)$ |
| --- | --- | --- | --- | --- |
| 0 | $1$ | $2$ | $1.5$ | $0.875$ |
| 1 | $1$ | $1.5$ | $1.25$ | $-0.296875$ |
| 2 | $1.25$ | $1.5$ | $1.375$ | $0.224609\dots$ |
| 3 | $1.25$ | $1.375$ | $1.3125$ | $-0.051513\dots$ |
| 4 | $1.3125$ | $1.375$ | $1.34375$ | $0.082611\dots$ |
| 5 | $1.3125$ | $1.34375$ | $1.328125$ | $0.014575\dots$ |

6 adımdan sonra kök, uzunluğu $1/64$ olan $[1.3125, 1.328125]$ aralığındadır. Bu aralığın $1.3203125$ orta noktası ile kök arasındaki uzaklık en çok $1/128 < 0.008$'dir. Kural geneldir. Bu kurala **ikiye bölme yöntemi** (bisection method) denir; onu bir bilgisayar için algoritma olarak yazalım.

::: algorithm alg:bisection (İkiye bölme)
1. girdi: $[a, b]$ üzerinde sürekli ve $f(a) < 0 < f(b)$ koşulunu sağlayan $f$, bir $\tau > 0$ toleransı
2. $b - a > \tau$ olduğu sürece:
3. | $m = (a + b)/2$ olsun
4. | $f(m) < 0$ ise $a = m$, değilse $b = m$ olsun
5. $[a, b]$ aralığını ve orta noktasını döndürün
:::

Döngü $f(a) < 0 \le f(b)$ kuralını korur, bu yüzden @thm:intermediate-value ispatına göre son aralık $f$'nin bir $c$ sıfırını içerir. Öyleyse son aralığın $\tilde c$ orta noktası $|\tilde c - c| \le \tau/2$ koşulunu sağlar. $n$ adımdan sonra uzunluk $(b - a)/2^n$ olur, bu yüzden döngü şu koşulu sağlayan en küçük $n$ için durur:
$$ \frac{b - a}{2^n} \le \tau , \qquad\text{yani}\qquad n \ge \log_2 \frac{b - a}{\tau} . $$ {#eq:int-bisection-steps}
$[1, 2]$ ve $\tau = 10^{-6}$ için $2^{20} = 1\,048\,576$ olduğundan $n = 20$ çıkar. Her adım $f$'nin bir değerini hesaplamayı gerektirir ve kökün bir ikili basamağını kazandırır, yani bir ondalık basamak yaklaşık 3.3 adımda kazanılır. $f(a) > 0 > f(b)$ için algoritmayı $-f$ üzerinde çalıştırın.

Aşağıdaki Go programı, @alg:bisection içindeki döngünün `float64` ile yazılmış hâlidir. Programın bir durma kuralı daha vardır: orta nokta artık $a$ ile $b$ arasında kesin olarak yer almıyorsa iki uç `float64` sayıları arasında komşudur ve aralık daha fazla ikiye bölünemez.

```go file=examples/N1/bisection/bisect_float.go region=findroot
lo, hi = a, b
for hi-lo > tol {
    m := lo + (hi-lo)/2
    if m <= lo || m >= hi {
        break // lo and hi are neighbours in float64
    }
    fm := f(m)
    steps++
    if fm == 0 {
        return m, m, steps, nil
    }
    if (fm < 0) == (fa < 0) {
        lo = m // f(m) has the sign of f(a): keep the right half
    } else {
        hi = m // f(m) has the sign of f(b): keep the left half
    }
}
return lo, hi, steps, nil
```

$[1, 2]$ üzerinde $f(x) = x^3 - x - 1$ ve `tol` $= 10^{-6}$ ile program, @eq:int-bisection-steps eşitsizliğinin öngördüğü gibi 20 adımdan sonra $1.3247180$ civarında bir aralıkla durur. $x^2 - 2$ ile ve ardışık `float64` sayıları arasındaki uzaklıktan küçük bir toleransla program 52 adımdan sonra iki komşu sayıda durur; bunlardan biri $\sqrt 2$'nin `float64` değeridir. Bir uyarı: kökün yakınında $f(m)$'nin hesaplanan değeri yuvarlama hataları taşır ve $|f(m)|$ bu hatalardan küçük olduğunda işareti yanlış olabilir. O zaman hata sınırı hesaplanan fonksiyonun bir kökü için geçerlidir; bu kök $f$'nin köküne yakındır. Bölüm 13 bunu kesinleştirir.

Teoremin uç noktaları anmayan bir biçimi de vardır. $x, y \in S$ ve $x < z < y$ olduğunda her zaman $z \in S$ oluyorsa $S \subseteq \mathbb{R}$ kümesine dışbükey diyelim. @def:reals-interval içindeki her aralık dışbükeydir; ışınlar, $\mathbb{R}$ ve $[a, a]$ tek nokta kümeleri de buna dâhildir. Tersine, boş olmayan dışbükey bir $S$ kümesi bir aralıktır. $s$, $S$'nin infimumu olsun ($S$ alttan sınırlı değilse $s = -\infty$), $t$ de supremumu olsun (ya da $t = \infty$). $s < z < t$ olan her $z$, @prop:reals-sup-approx gereğince $S$'nin iki noktası arasında yer alır, bu yüzden $z \in S$ olur ve $S$, uçları $s$ ve $t$ olan aralıktır.

::: corollary cor:int-image-interval (Aralıkların sürekli görüntüleri)
$f$, bir $I$ aralığı üzerinde sürekli olsun. O zaman $f(I) = \{f(x) : x \in I\}$ görüntüsü bir aralıktır.
:::

::: proof
Bazı $x, y \in I$ için $u = f(x)$ ve $v = f(y)$ olmak üzere $u < w < v$ olsun. $x$ ile $y$ arasındaki kapalı aralık $I$ içindedir ve bu aralığa uygulanan @thm:intermediate-value, $f(z) = w$ olan bir $z$ noktası verir. Demek ki $f(I)$ dışbükeydir ve boş olmayan dışbükey bir küme bir aralıktır.
:::

::: lean cor:int-image-interval
:::

Görüntü, $I$'dan farklı türde bir aralık olabilir. $(-1, 1)$ üzerinde $x^2$ için görüntü $[0, 1)$ olur; @exr:int-images başka durumlar bulur. Teoremin iki varsayımı da gereklidir. Süreklilik: $x < 0$ için $H(x) = -1$ ve $x \ge 0$ için $H(x) = 1$ olan $H$ fonksiyonunda $H(-1) < 0 < H(1)$ olur, ama $H$'nin hiç sıfırı yoktur. Aralık: $[-1, 0) \cup (0, 1]$ üzerinde $1/x$ fonksiyonu tanım kümesinin her noktasında süreklidir, $-1$'de değeri $-1$, $1$'de değeri $1$'dir ve hiçbir zaman 0 olmaz. $\mathbb{Q}$ üzerinde $x^2 - 2$ örneği, tanım kümesinin gerçek sayıların bir aralığı olması gerektiğini gösterir.

::: example ex:int-roots (Köklerin yerini bulmak)
1. $x^5 - 3x + 1 = 0$ denklemi. $p(x) = x^5 - 3x + 1$ fonksiyonunun $-2, -1, 0, 1, 2$ noktalarındaki değerleri $-25, 3, 1, -1, 27$'dir. İşaret $[-2, -1]$, $[0, 1]$ ve $[1, 2]$ üzerinde değişir, bu yüzden $p$'nin en az üç gerçek kökü vardır.
2. $[0, 1]$ üzerinde $x = 1/(1 + x^2)$ denklemi. $g(x) = x - 1/(1 + x^2)$ alın. O zaman $g(0) = -1$ ve $g(1) = 1/2$ olur, bu yüzden bir kök $(0, 1)$ içinde yer alır. $g(0.5) = -0.3$ ve $g(0.75) = 0.11$ olduğundan kök $(0.5, 0.75)$ içindedir.
3. Bölüm 16'daki $\cos$ ile: $\cos x - x$ fonksiyonunun değeri $0$'da $1$, $1$'de $\cos 1 - 1 < 0$'dır, bu yüzden $\cos x = x$ denkleminin $(0, 1)$ içinde bir kökü vardır.
:::

::: pitfall pit:int-same-sign
$f(a)$ ile $f(b)$ aynı işaretteyse teorem hiçbir şey söylemez. $x^2 - \tfrac14$ fonksiyonu $-1$'de ve $1$'de pozitiftir ama arada $\pm\tfrac12$ kökleri vardır. $[-1, 1]$ üzerinde başlatılan ikiye bölmenin tutacağı bir işaret değişimi yoktur, bu yüzden yöntem başlayamaz. Önce $f$'yi daha fazla noktada hesaplayın.
:::

::: check chk:int-ivt
1. $x^3 + 2x = 5$ denkleminin $[1, 2]$ içinde bir kökü olduğunu gösterin ve ilk iki ikiye bölme aralığını verin.
2. $[0, 4]$ üzerinde uzunluğu en çok $10^{-3}$ olan bir aralık için kaç ikiye bölme adımı gerekir?
3. $[-1, 1] \setminus \{0\}$ üzerinde $f(x) = 1/x$ fonksiyonu teoremle çelişir mi? Açıklayın.
:::
