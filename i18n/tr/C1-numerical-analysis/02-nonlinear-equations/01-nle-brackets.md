---
title: Kök aralıkları
source: content/C1-numerical-analysis/02-nonlinear-equations/01-nle-brackets.md
source_hash: "a8003bee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[2, 3]$ aralığında $f(x) = x^3 - 2x - 5$ fonksiyonunu alın. $f(2) = -1$ ve $f(3) = 16$ değerleri, kökün 3'e göre 2'ye çok daha yakın olduğunu söyler. [[bisection-method|İkiye bölme]] bunu yok sayar ve orta nokta $2.5$'i alır. Bu kısım, sonraki noktayı seçmek için değerleri kullanır ve her adımda bir kök aralığını, yani uçlarında işaret değişimi olan bir aralığı korur.

## İkiye bölmeyi hatırlayalım

İkiye bölme her adımda kök aralığını yarıya indirir. Bu yüzden @prop:bisection-rate gereğince $n$ yarılamadan sonraki orta nokta, bir köke en fazla $(b - a)/2^{n + 1}$ kadar uzaktadır. Kayan noktada köke $\eta/\mu$ kadar bir hatayla ulaşır. Burada $\eta$, hesaplanan $f$'nin hatasını sınırlar ve $\mu$, $\lvert f' \rvert$ için bir alt sınırdır (@prop:num-bisection-rounding). `Bisect` Go fonksiyonu, orta nokta bir uca eşit olunca durur. $[2, 3]$ üzerinde 52 orta nokta gerekir ve $p$'den bir son basamak birimi uzakta durur; aşağıdaki çıktının ilk satırına bakın.

## Regula falsi

::: definition def:nle-regula-falsi (Regula falsi)
$f$, $[a, b]$ üzerinde sürekli olsun ve $f(a) f(b) < 0$ sağlansın. Bu durumda **regula falsi**, $(a, f(a))$ ve $(b, f(b))$ noktalarından geçen kirişin sıfırını alır:
$$ x = b - f(b) \frac{b - a}{f(b) - f(a)} = \frac{a f(b) - b f(a)}{f(b) - f(a)} , $$ {#eq:nle-chord}
ve $f$'nin $f(x)$ ile aynı işarete sahip olduğu ucu $x$ ile değiştirir. $f(x) = 0$ olunca ya da aşağıdaki gibi bir test sağlanınca durur.
:::

::: lean def:nle-regula-falsi
:::

Yeni nokta $(a, b)$ içinde kalır, bu yüzden kök aralığı yine bir kök aralığıdır. Go'da:

```go file=examples/C1/roots/bracket.go region=regula-falsi
x := b - fb*(b-a)/(fb-fa) // the zero of the chord
fx := f(x)
```

$x^3 - 2x - 5$ için $[2, 3]$'ten alınan ilk kiriş $x_1 = 2.0588235294117645$ verir, ikinci kiriş $x_2 = 2.0812636598450229$ verir. İkisi de $p$'nin solundadır ve sağ uç $3$ hiç değiştirilmez. @fig:nle-regula-falsi içindeki resim kirişleri gösterir.

::: figure fig:nle-regula-falsi {fig=c1-nle-regula-falsi width=0.85}
$x^3 - 2x - 5$ için $[2, 3]$'ten başlayan regula falsi. Fonksiyon dışbükeydir, bu yüzden her kiriş $(3, 16)$ noktasından başlar ve her nokta kökün solunda kalır. Illinois yönteminin kesikli çizgiyle gösterilen kirişi $(3, 8)$ noktasından başlar ve ekseni kökün sağında, $2.0979$ noktasında keser.
:::

Sabit uç, regula falsi'yi doğrusal yapar. Bunu sonraki önerme gösterir.

::: proposition prop:nle-regula-falsi-linear (Regula falsi doğrusaldır) {lean="none: the proof needs the mean value theorem at each step and a limit of the error ratios, and it is long"}
$f$, $[a, b]$ üzerinde iki kez sürekli türevlenebilir olsun, $f'' > 0$ ve $f(a) < 0 < f(b)$ sağlansın. O zaman $f$'nin $(a, b)$ içinde tek bir $p$ kökü vardır. $[a, b]$'den başlayan regula falsi $b$ ucunu korur, noktaları artarak $p$'ye yakınsar ve hataları $e_n = x_n - p$ şunu sağlar:
$$ \frac{e_{n + 1}}{e_n} \to 1 - \frac{f'(p) (b - p)}{f(b)} \in (0, 1) . $$ {#eq:nle-falsi-rate}
:::

::: proof
@thm:intermediate-value gereğince $f$'nin bir $p$ kökü vardır. $x > p$ için $p = \lambda a + (1 - \lambda) x$ yazın; burada $\lambda \in (0, 1)$. Dışbükeylik $0 \le \lambda f(a) + (1 - \lambda) f(x)$ verir, dolayısıyla $f(x) > 0$ olur. Aynı biçimde $[a, p)$ üzerinde $f < 0$ olur ve $p$ tek köktür.

$f(x_n) < 0$ olsun. $(x_n, f(x_n))$ noktasından $(b, f(b))$ noktasına giden kiriş, $(x_n, b)$ üzerinde grafiğin üstündedir. Bu yüzden sıfırı olan $x_{n + 1}$ noktasında $f(x_{n + 1}) < 0$ elde ederiz. Tümevarımla her nokta $(a, p)$ içindedir, $b$ ucu korunur ve $x_{n + 1} > x_n$ olur. Artan dizinin $L \le p$ olan bir limiti vardır. @eq:nle-chord içinde $n \to \infty$ alınca $f(L)(b - L) = 0$ olur, dolayısıyla $L = p$ çıkar.

Ortalama değer teoremi gereğince $f(x_n) = f'(\xi_n) e_n$ olur; burada $\xi_n$, $x_n$ ile $p$ arasındadır. $a = x_n$ alınarak @eq:nle-chord ifadesinden $p$ çıkarılınca
$$ e_{n + 1} = e_n \Bigl( 1 - \frac{f'(\xi_n)(b - x_n)}{f(b) - f(x_n)} \Bigr) , $$
bulunur ve parantez içindeki ifade, @eq:nle-falsi-rate içindeki limite yakınsar. Kesin dışbükeylik $f(b) = f(b) - f(p) > f'(p)(b - p) > 0$ verir, bu yüzden limit $(0, 1)$ içindedir.
:::

$x^3 - 2x - 5$ için $f'(p) = 11.1614$ ve $b - p = 0.9054$ olur, dolayısıyla oran $1 - 10.106/16 = 0.3684$'tür. Bu, ikiye bölmenin $\tfrac12$ oranından iyidir ve regula falsi 52 yerine 33 nokta gerektirir. Ama $[x_n, 3]$ kök aralığı hiçbir zaman $0.905$'ten kısa olmaz.

Bir karşı örnek: regula falsi her zaman ikiye bölmeden hızlı değildir. $[0, 1.3]$ üzerinde $x^{10} - 1$ için @eq:nle-falsi-rate oranı $1 - 10 \cdot 0.3/12.79 = 0.765$'tir ve $x_{41}$ hâlâ kökten $1.8 \cdot 10^{-4}$ uzaktadır.

## Illinois yöntemi

Çare, sabit ucun her kirişi kendine çekmesini engellemektir. Illinois yöntemi, $b$ ucu art arda ikinci kez korunduğunda saklanan $f(b)$ değerini yarıya indirir ve $a$ ucuna da aynı biçimde davranır:

```go file=examples/C1/roots/bracket.go region=illinois
if (fx < 0) == (fa < 0) {
    a, fa = x, fx // b is kept
    if illinois && side == 1 {
        fb /= 2 // b was kept twice: halve its value
    }
    side = 1
} else {
    b, fb = x, fx // a is kept
    if illinois && side == -1 {
        fa /= 2
    }
    side = -1
}
```

@fig:nle-regula-falsi içinde yarıya inen $8$ değeri üçüncü noktayı kökün ötesine taşır ve böylece öbür uç da sonunda yer değiştirir. Yöntem kök aralığını korur ve M. Dowell ile P. Jarratt mertebesinin $3^{1/3} \approx 1.442$ olduğunu ispatladı [@dowell1971]. Go örneği üç yöntemi çalıştırır ve nokta sayısını, son noktayı, regula falsi'nin oranını ve Illinois yönteminin hatalarını yazdırır:

```text
bisection    52 2.094551481542327
regula falsi 33 2.0945514815423261 rate 0.3684
Illinois     8 2.0945514815423265
 -3.6e-02 -1.3e-02 3.3e-03 -2.5e-05 -4.6e-08 4.6e-08 -8.9e-16 0.0e+00
```

## Durdurma testleri

Bir yöntem üç testten biriyle durabilir ve her biri yanıltabilir.

1. Adım testi $\lvert x_{n + 1} - x_n \rvert \le \tau$. Oranı $C$ olan doğrusal bir yöntemde hata, adımın yaklaşık $C/(1 - C)$ katıdır. $C$, 1'e yakınsa bu büyüktür.
2. Artık testi $\lvert f(x_n) \rvert \le \tau$. Bu test $f$'nin ölçeğine bağlıdır: hata yaklaşık $\lvert f(x_n) \rvert / \lvert f'(p) \rvert$ kadardır ve düz bir $f$ için büyüktür.
3. Aralık testi $b - a \le \tau$. Kök, kök aralığının içinde olduğundan güvenlidir, ama regula falsi bu testi hiçbir zaman geçemez.

İyi bir program bir kök aralığı varsa onu kullanır, $\tau = 4u \lvert x \rvert + t$ gibi bir bağıl tolerans kullanır ve adım sayısına bir sınır koyar.

::: pitfall pit:nle-residual
Küçük bir artık, küçük bir hata demek değildir. $f(x) = (x - 1)^{10}$ için $\lvert x - 1 \rvert < 0.063$ olan her $x$ için $\lvert f(x) \rvert < 10^{-12}$ olur.
:::

::: check chk:nle-brackets
1. $[1, 2]$ aralığından başlayarak $x^2 - 2$ için bir regula falsi adımı yapın.
2. Regula falsi, dışbükey artan bir fonksiyon için neden bir ucu sabit tutar?
3. Üç durdurma testinden hangisini kök aralığı kullanan bir yöntem her zaman kullanabilir ve bu test neden güvenlidir?
:::
