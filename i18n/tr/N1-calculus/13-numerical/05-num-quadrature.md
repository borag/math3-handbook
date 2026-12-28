---
title: Yamuk kuralı ve Simpson kuralı
source: content/N1-calculus/13-numerical/05-num-quadrature.md
source_hash: "92b698c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu integralin bir formülü yoktur. Bir Riemann toplamı (@def:riemann-integral), $f$'nin sonlu sayıda değerinden bir sayı verir ama yavaş yakınsar. $\int_1^2 dx/x = \ln 2$ için $n$ eşit parçalı sol Riemann toplamının hatası $n = 100$ için $2.5 \cdot 10^{-3}$, $n = 1000$ için $2.5 \cdot 10^{-4}$'tür: bir basamak daha doğruluk, on katı kadar değer ister.

Bu kısımda $[a, b]$ aralığı, $h = (b - a)/n$ eşit genişliğinde $n$ dilime bölünür. Düğümler $x_k = a + kh$, değerler $k = 0, \ldots, n$ için $f_k = f(x_k)$'dır.

::: definition def:trapezoidal-rule (Yamuk kuralı)
$n$ dilimli **yamuk kuralı** (trapezoidal rule) şudur:
$$ T_n(f) = h \Bigl( \frac{f_0}{2} + f_1 + f_2 + \cdots + f_{n-1} + \frac{f_n}{2} \Bigr) . $$ {#eq:num-trapezoid}
:::

::: lean def:trapezoidal-rule
:::

Kural her dilimde $f$'nin yerine bir kiriş koyar ve kirişin altındaki alan $h(f_{k-1} + f_k)/2$ yamuğudur. $[1, 2]$ üzerinde $f(x) = 1/x$ için
$$ T_2 = \frac12 \Bigl( \frac12 + \frac23 + \frac14 \Bigr) = \frac{17}{24} = 0.70833 , \qquad T_4 = \frac{1171}{1680} = 0.69702 , $$
ve $\ln 2 = 0.69315$. İkisi de fazla büyüktür ve @fig:num-trapezoid bunun nedenini gösterir: $1/x$ grafiği dışbükeydir, bu yüzden her kiriş grafiğin üstünde kalır.

::: figure fig:num-trapezoid {fig=n1-trapezoid width=0.9}
$\int_1^2 dx/x$ için yamuk kuralı. (a) $T_2 = 17/24$. (b) $T_4 = 1171/1680$. Kirişler dışbükey grafiğin üstünde kalır, bu yüzden iki toplam da $\ln 2$'den büyüktür. (c) @lem:num-trapezoid-panel içindeki $w(t) = (t - c)(t - d)/2$ ağırlığı, tek bir $[c, d]$ diliminde: uçlarda 0'dır, aralarında negatiftir.
:::

**Orta nokta kuralı** (midpoint rule), $f$'nin her dilimin iki ucundaki değerleri yerine orta noktasındaki değerini kullanır:
$$ M_n(f) = h \sum_{k=1}^n f\bigl(a + (k - \tfrac12) h\bigr) , $$
ve @exr:num-midpoint alıştırması, dışbükey bir $f$ için bu değerin integralin altında, $T_n$'nin ise üstünde kaldığını gösterir.

Bir dilimin hatası için kesin bir formül vardır.

::: lemma lem:num-trapezoid-panel (Tek dilimdeki hata)
$f''$, $[c, d]$ üzerinde sürekli olsun, $h = d - c$ ve $w(t) = (t - c)(t - d)/2$ alın. O zaman
$$ \int_c^d f(t)\,dt - \frac{h}{2} \bigl( f(c) + f(d) \bigr) = \int_c^d w(t) f''(t)\,dt , \qquad \int_c^d w(t)\,dt = -\frac{h^3}{12} . $$
:::

::: proof
Ağırlık için $w(c) = w(d) = 0$, $w'(t) = t - (c + d)/2$ ve $w'' = 1$ olur. Kısmi integrasyonu (@thm:integration-by-parts) iki kez uygulamak şunu verir:
$$ \int_c^d w f'' = \bigl[ w f' \bigr]_c^d - \int_c^d w' f' = -\bigl[ w' f \bigr]_c^d + \int_c^d f = -\frac{h}{2} \bigl( f(d) + f(c) \bigr) + \int_c^d f , $$
çünkü $w'(d) = h/2$ ve $w'(c) = -h/2$'dir. İkinci formül için $t = c + sh$ yerine koyun: $\int_c^d w = \tfrac{h^3}{2} \int_0^1 s(s - 1)\,ds = -\tfrac{h^3}{12}$.
:::

::: lean lem:num-trapezoid-panel
:::

::: theorem thm:trapezoidal-error (Yamuk kuralının hatası)
$f''$, $[a, b]$ üzerinde sürekli olsun ve her $x$ için $\lvert f''(x) \rvert \le M_2$ olsun. O zaman
$$ \Bigl\lvert T_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^2}{12} M_2 . $$ {#eq:num-trapezoid-error}
$[a, b]$ üzerinde $f'' \ge 0$ ise $T_n(f) \ge \int_a^b f$ olur.
:::

::: proof
@lem:num-trapezoid-panel sonucunu her dilime uygulayın ve toplayın. Her dilimde $w \le 0$ olduğundan, @thm:integral-properties ile $\lvert \int w f'' \rvert \le M_2 \int \lvert w \rvert = M_2 h^3/12$ olur. $n$ dilim $n M_2 h^3/12 = (b - a) h^2 M_2/12$ verir. $f'' \ge 0$ ise her $\int w f''$ en çok 0'dır, bu yüzden integral en çok $T_n(f)$ kadardır.
:::

::: lean thm:trapezoidal-error
:::

Hata $h^2$ mertebesindedir. $[1, 2]$ üzerinde $1/x$ için $f''(x) = 2/x^3 \le 2$ olur, bu yüzden sınır $h^2/6$'dır ve $n \ge 409$ dilim onu $10^{-6}$'dan küçük yapar.

::: algorithm alg:trapezoid (Yamuk kuralı)
1. girdi: $f$, bir $[a, b]$ aralığı ve $n \ge 1$ dilim sayısı
2. $h = (b - a)/n$ ve $s = (f(a) + f(b))/2$ olsun
3. $k = 1, \ldots, n - 1$ için:
4. | $f(a + kh)$ değerini $s$'ye ekleyin
5. $h s$ değerini döndürün
:::

::: lean alg:trapezoid
:::

Üç noktadan geçen bir parabol, bir kirişten daha iyi sonuç verir. $[c - h, c + h]$ çift diliminde $q$, $f$ ile $c - h$, $c$ ve $c + h$ noktalarında aynı değerleri alan, derecesi en çok 2 olan polinom olsun. Kısa bir hesap (@exr:num-exactness) şunu verir:
$$ \int_{c-h}^{c+h} q(t)\,dt = \frac{h}{3} \bigl( f(c - h) + 4 f(c) + f(c + h) \bigr) . $$ {#eq:num-simpson-panel}
Sağ taraf $f(t) = (t - c)^3$ için de kesindir: fonksiyon $c$'ye göre tek fonksiyon olduğundan iki taraf da 0'dır. Yani formül bütün üçüncü derece polinomlar için kesindir. Çift dilimler üzerinden toplamak bir sonraki kuralı verir.

::: definition def:simpson-rule (Simpson kuralı)
Çift sayıda $n$ dilim için **Simpson kuralı** (Simpson's rule) şudur:
$$ S_n(f) = \frac{h}{3} \bigl( f_0 + 4 f_1 + 2 f_2 + 4 f_3 + \cdots + 2 f_{n-2} + 4 f_{n-1} + f_n \bigr) , $$ {#eq:num-simpson}
burada tek numaralı düğümlerin ağırlığı 4, $(a, b)$ içindeki çift numaralı düğümlerin ağırlığı 2'dir.
:::

::: lean def:simpson-rule
:::

$[1, 2]$ üzerinde $1/x$ için $n = 2$ ve $h = \tfrac12$ alınırsa $S_2 = \tfrac16 (1 + \tfrac83 + \tfrac12) = \tfrac{25}{36} = 0.69444$ bulunur. $f$'nin yalnızca üç değeriyle hata $1.3 \cdot 10^{-3}$ olur. @fig:num-simpson parabolleri daha uzun bir aralıkta çizer.

::: figure fig:num-simpson {fig=n1-simpson-parabolas width=0.85}
$\int_{1/2}^{5/2} dx/x = \ln 5 = 1.6094$ için Simpson kuralı. (a) Grafiğin üç noktasından geçen tek bir parabol; grafikten en çok $0.24$ sapar ve $S_2 = 76/45 = 1.6889$'dur. (b) İki parabol; grafikten $0.1$'den az sapar ve $S_4 = 1.6222$'dir.
:::

::: theorem thm:simpson-error (Simpson kuralının hatası)
$f$'nin $[a, b]$ üzerinde dört türevi olsun, her $x$ için $\lvert f^{(4)}(x) \rvert \le M_4$ olsun ve $n$ çift olsun. O zaman
$$ \Bigl\lvert S_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^4}{180} M_4 . $$ {#eq:num-simpson-error}
:::

::: proof
Tek bir $[c - h, c + h]$ çift dilimi alın ve $0 \le t \le h$ için şunu tanımlayın:
$$ G(t) = \int_{c-t}^{c+t} f - \frac{t}{3} \bigl( f(c - t) + 4 f(c) + f(c + t) \bigr) . $$
O zaman $G(h)$, @eq:num-simpson-panel formülünün hatasıdır. Üç kez türev almak (integral için @thm:ftc-first ile) $G(0) = G'(0) = G''(0) = 0$ eşitliklerini ve şunu verir:
$$ G'''(t) = -\frac{t}{3} \bigl( f'''(c + t) - f'''(c - t) \bigr) . $$
@thm:mean-value ile $\lvert f'''(c + t) - f'''(c - t) \rvert \le 2t M_4$ olur, bu yüzden $\lvert G'''(t) \rvert \le \tfrac23 t^2 M_4$'tür. $f'''$ türevlenebilir olduğundan $G'''$ süreklidir ve @thm:ftc-second, $G''(t) = \int_0^t G'''$ verir, bu yüzden $\lvert G''(t) \rvert \le \tfrac29 t^3 M_4$ olur. İki integrasyon daha $\lvert G'(t) \rvert \le \tfrac1{18} t^4 M_4$ ve $\lvert G(t) \rvert \le \tfrac1{90} t^5 M_4$ verir. $n/2$ çift dilim en çok $\tfrac{n}{2} \cdot \tfrac{h^5}{90} M_4 = \tfrac{(b - a) h^4}{180} M_4$ hata verir.
:::

::: lean thm:simpson-error
:::

$[1, 2]$ üzerinde $1/x$ için $f^{(4)}(x) = 24/x^5 \le 24$ olur ve sınır $2h^4/15$'tir. $n = 20$ bile onu $10^{-6}$'dan küçük yapar. Yamuk kuralında ise 409 dilim gerekir. @exr:num-simpson-sharp, $\tfrac1{180}$ sabitinin daha küçük yapılamayacağını gösterir.

::: algorithm alg:simpson (Simpson kuralı)
1. girdi: $f$, bir $[a, b]$ aralığı ve çift bir $n \ge 2$ dilim sayısı
2. $h = (b - a)/n$ ve $s = f(a) + f(b)$ olsun
3. $k = 1, \ldots, n - 1$ için:
4. | $k$ tekse $4 f(a + kh)$, $k$ çiftse $2 f(a + kh)$ değerini $s$'ye ekleyin
5. $h s/3$ değerini döndürün
:::

::: lean alg:simpson
:::

Yamuk kuralı için yazılan Go fonksiyonu algoritmayı izler.

```go file=examples/N1/quadrature/quadrature.go region=trapezoid
h := (b - a) / float64(n)
s := (f(a) + f(b)) / 2
for k := 1; k < n; k++ {
    s += f(a + float64(k)*h)
}
return h * s
```

$\int_1^2 dx/x$ için test, önce $n$ değerini, sonra $T_n$ ile hatasını, sonra $S_n$ ile hatasını yazdırır:

```text
n=2  0.7083333333  1.5e-02  0.6944444444  1.3e-03
n=4  0.6970238095  3.9e-03  0.6932539683  1.1e-04
n=8  0.6941218504  9.7e-04  0.6931545307  7.4e-06
n=16  0.6933912022  2.4e-04  0.6931476528  4.7e-07
n=32  0.6932082083  6.1e-05  0.6931472103  3.0e-08
```

@fig:num-quadrature-errors içindeki resimde görüldüğü gibi hatalar her satırda yaklaşık 4'e ve 16'ya bölünür.

::: figure fig:num-quadrature-errors {fig=n1-quadrature-errors width=0.7}
$\int_1^2 dx/x$ için $T_n$ ve $S_n$ hataları, logaritmik ölçekte, $n$ 1'den 128'e kadar. Kesikli doğrular, @thm:trapezoidal-error teoremindeki $h^2/6$ ve @thm:simpson-error teoremindeki $2h^4/15$ sınırlarıdır. $n$ her ikiye katlandığında yamuk hatası yaklaşık 4'e, Simpson hatası yaklaşık 16'ya bölünür.
:::

::: pitfall pit:num-smoothness (Hata sınırları türev ister)
$h^2$ ve $h^4$ mertebeleri, $f''$ ve $f^{(4)}$ için konulan sınırlardan gelir. $\int_0^1 \sqrt x\,dx = \tfrac23$ için türevler 0 yakınında sınırsızdır. $n = 4, 16, 64$ için $T_n$ hataları $-2.3 \cdot 10^{-2}$, $-3.1 \cdot 10^{-3}$, $-4.0 \cdot 10^{-4}$'tür ve $S_n$ hataları da aynı biçimde azalır: iki kural için de mertebe $h^{1.5}$'tir. $x = s^2$ gibi bir değişken değiştirme çoğu zaman sorunu ortadan kaldırır.
:::

::: check chk:num-quadrature
1. $\int_0^2 x^3\,dx = 4$ için $T_2$ ve $S_2$ değerlerini hesaplayın. Hangisi kesindir ve neden?
2. $\int_0^1 e^{-x^2}\,dx$ integralini $10^{-4}$ doğrulukla hesaplamak için @eq:num-trapezoid-error kaç dilim ister? $[0, 1]$ üzerinde $\lvert f'' \rvert \le 2$ kullanın.
3. $[0, \pi]$ üzerinde $f(x) = \sin x$ için $T_n(f) \ge \int_a^b f$ midir?
:::
