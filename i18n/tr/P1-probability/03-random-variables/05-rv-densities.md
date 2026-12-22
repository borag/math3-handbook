---
title: Yoğunluklar
source: content/P1-probability/03-random-variables/05-rv-densities.md
source_hash: "9a3ca5ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yarıçapı 1 olan yuvarlak bir tahtaya bir ok atın. Noktanın disk içinde düzgün dağıldığını varsayın ve $R$, noktanın merkeze uzaklığı olsun. $R$'nin her bir değerinin olasılığı 0'dır, bu yüzden bir olasılık kütle fonksiyonu işe yaramaz. Ama kısa bir aralığın olasılığı vardır. Ok, yarıçapı $r$ olan diske düştüğünde merkeze en çok $r$ uzaklıkta düşmüş olur, bu yüzden $0 \le r \le 1$ için $F_R(r) = \frac{\pi r^2}{\pi} = r^2$ olur. $r$ ile $r + h$ yarıçapları arasındaki ince halkanın olasılığı şudur:
$$ F_R(r + h) - F_R(r) = 2rh + h^2 \approx 2r \cdot h . $$
Yani $r$ yakınında olasılık, uzunluk birimi başına yaklaşık $2r$'dir. $f(r) = 2r$ fonksiyonu bir olasılık yoğunluğudur, tıpkı uzunluk başına kütlenin bir telin yoğunluğu olması gibi. O zaman bir olasılık, tıpkı bir kütle gibi, yoğunluğun integralidir.

## Yoğunluğu olan rastgele değişkenler

::: definition def:density (Yoğunluk)
Bir $X$ rastgele değişkeni için, her sınırlı aralıkta Riemann integrallenebilir olan ve şu eşitliği sağlayan bir $f : \mathbb{R} \to [0, \infty)$ fonksiyonuna **yoğunluk** (density) denir:
$$ F_X(x) = \int_{-\infty}^{x} f(t) \, dt \qquad \text{şu değerlerin her biri için: } x \in \mathbb{R} . $$
$X$'in bir yoğunluğunu $f_X$ ile gösteririz ve $X$'in yoğunluğu vardır ya da $X$ süreklidir deriz. Yoğunluğa olasılık yoğunluğu da denir.
:::

::: lean def:density
:::

İntegral, bir yarı doğru üzerinde has olmayan bir [[riemann-integral|Riemann integralidir]] (N1, Bölüm 12). $f$ fonksiyonu, has olmayan integraller yakınsadığı sürece, sonlu sayıda noktanın yakınında sınırsız da olabilir. $x \to \infty$ alıp @thm:cdf-properties teoreminin 3. maddesini kullanınca $\int_{-\infty}^{\infty} f(t) \, dt = 1$ bulunur.

::: proposition prop:rv-density-facts (Yoğunluktan olasılıklar)
$X$'in yoğunluğu $f$ olsun. O zaman:

1. her $a < b$ için $\mathbb{P}(a < X \le b) = \int_a^b f(t) \, dt$;
2. $F_X$ süreklidir, bu yüzden her $x$ için $\mathbb{P}(X = x) = 0$ olur ve uçları $a$ ile $b$ olan dört aralığın hepsinin olasılığı $\int_a^b f(t) \, dt$'dir;
3. $f$'nin sürekli olduğu her $x$ noktasında $F_X$ türevlenebilirdir ve $F_X'(x) = f(x)$ olur.

Tersine, $F$, $X$'in dağılım fonksiyonu olsun. $F$ sürekliyse ve sonlu sayıda nokta dışında türevlenebilir olup türevi sürekliyse, bu noktalardaki değerler keyfî alınmak üzere $f = F'$, $X$'in bir yoğunluğudur.
:::

::: proof
1. Tanıma göre $F_X(b) - F_X(a) = \int_{-\infty}^{b} f - \int_{-\infty}^{a} f = \int_a^b f$ olur.

2. $h > 0$ için 1. madde $F_X(x + h) - F_X(x) = \int_x^{x + h} f$ verir ve bu, $h \to 0$ iken 0'a yakınsar, çünkü integrallenebilir bir fonksiyonun daralan bir aralık üzerindeki integrali 0'a yakınsar (N1, Bölüm 11). Aynısı soldan da geçerlidir. Yani $F_X$ süreklidir ve @thm:cdf-properties teoreminin 4. maddesi $\mathbb{P}(X = x) = 0$ verir. Bir uç noktayı eklemek ya da çıkarmak bu durumda hiçbir olasılığı değiştirmez.

3. Bu, her $a < x$ için $x \mapsto \int_{a}^{x} f(t) \, dt$ fonksiyonuna uygulanan analizin temel teoremidir (N1, Bölüm 11).

Karşıtı için istisna noktaları $c_1 < \cdots < c_m$ olsun. Aralarındaki her aralıkta $F$'nin sürekli türevi $f$'dir, bu yüzden temel teorem, o aralıktaki $x < y$ için $F(y) - F(x) = \int_x^y f$ verir. İki taraf da $x$ ve $y$'de süreklidir, bu yüzden formül kapalı aralıkta da geçerlidir ve parçaları toplayınca bütün $x < y$ için geçerli olur. $x \to -\infty$ alın: o zaman $F(x) \to 0$ olur ve böylece $F(y) = \int_{-\infty}^{y} f$ bulunur.
:::

::: lean prop:rv-density-facts
:::

Madde 1, bir olasılığın yoğunluğun grafiği altındaki alan olduğunu söyler. @fig:rv-density-area bunu @sec:rv-distribution-functions kısmındaki bekleme süresi için gösteriyor. Bu sürenin dağılım fonksiyonu $1 - e^{-t}$'nin türevi $t > 0$ için $e^{-t}$'dir.

::: figure fig:rv-density-area {fig=p1-density-area width=1.0}
$t \ge 0$ için yoğunluğu $f(t) = e^{-t}$ olan $T$ bekleme süresi. (a) $\mathbb{P}(0.5 < T \le 1.5)$ olasılığı, boyalı alan olan $e^{-0.5} - e^{-1.5} \approx 0.383$'tür. (b) Aynı sayı, dağılım fonksiyonunun artışı $F(1.5) - F(0.5)$'tir.
:::

::: example ex:rv-density-examples (Yoğunluklar)
1. $a < b$ olmak üzere $[a, b]$ içinde düzgün dağılan bir noktanın yoğunluğu $[a, b]$ üzerinde $f(x) = \frac{1}{b - a}$, başka yerde $f(x) = 0$'dır. Bu, $[a, b]$ üzerindeki düzgün dağılımdır.
2. $\lambda > 0$ için $t \ge 0$ iken $f(t) = \lambda e^{-\lambda t}$ ve $t < 0$ iken $f(t) = 0$ olan fonksiyon bir yoğunluktur ve dağılım fonksiyonu $t \ge 0$ için $1 - e^{-\lambda t}$'dir. Bu, hızı $\lambda$ olan üstel dağılımdır. Yukarıdaki $T$ bekleme süresinde $\lambda = 1$'dir.
3. Okun merkeze uzaklığı $R$ için $[0, 1]$ üzerinde $F_R(r) = r^2$'dir. Bu $F_R$ süreklidir ve 0 ile 1 dışında sürekli bir türevi vardır, bu yüzden $[0, 1]$ üzerinde $f_R(r) = 2r$, başka yerde 0 olan fonksiyon bir yoğunluktur.
:::

## Yoğunluk ne değildir

Yoğunluk bir olasılık değildir. $[0, \frac12]$ üzerindeki düzgün dağılımın yoğunluğu bu aralıkta 2'dir. Bir yoğunluk sınırsız bile olabilir: $(0, 1]$ üzerinde $f(x) = \frac{1}{2\sqrt{x}}$ bir yoğunluktur, çünkü $\int_0^1 \frac{dx}{2\sqrt x} = 1$ olur ve onunla @sec:rv-transformations kısmında karşılaşırız. Doğru olan şudur: $f$, $x$ noktasında sürekliyse $f(x) \cdot h$ değeri, $x$ noktasındaki $h$ uzunluğunda kısa bir aralığın olasılığına yaklaşık eşittir.

Yoğunluk tek de değildir. $f$'yi sonlu sayıda noktada değiştirirsek hiçbir integral değişmez, bu yüzden yeni fonksiyon da $X$'in bir yoğunluğudur. Bu nedenle “$X$'in yoğunluğu” değil “$X$'in bir yoğunluğu” deriz, ama çoğu zaman en basitini seçeriz.

Her rastgele değişkenin bir yoğunluğu olduğu doğru değildir. Kesikli bir rastgele değişkenin yoğunluğu yoktur: @prop:rv-density-facts önermesinin 2. maddesine göre, yoğunluğu olan bir rastgele değişkende her $x$ için $\mathbb{P}(X = x) = 0$ olur. Trafik ışığındaki $W$ bekleme süresinin de yoğunluğu yoktur, çünkü $\mathbb{P}(W = 0) = \frac13$'tür. Daha şaşırtıcı olan, sürekli bir dağılım fonksiyonunun bir yoğunluktan gelmesinin şart olmamasıdır. @fig:rv-cantor, Georg Cantor'un 1884'te tanımladığı bir dağılım fonksiyonunu gösteriyor [@cantor1884]. Bu fonksiyon süreklidir ve 0'dan 1'e yükselir. Ama toplam uzunluğu 1 olan aralıklarda sabittir, bu yüzden türevi, uzunluğu 0 olan bir küme dışında 0'dır. Bir yoğunluğun bu türevle uyuşması gerekirdi ve o zaman integrali 1 değil 0 olurdu. @exr:rv-cantor, bu dağılım fonksiyonuna sahip bir rastgele değişken kurar ve onun yoğunluğunun olmadığını ispatlar.

::: figure fig:rv-cantor {fig=p1-cantor-function width=0.8}
Cantor dağılım fonksiyonu. $[\frac13, \frac23]$ üzerinde $\frac12$'de, $[0, \frac13]$ ile $[\frac23, 1]$ aralıklarının orta üçte birlerinde $\frac14$ ve $\frac34$'te sabittir, böyle devam eder. Sıçraması yoktur ama yalnızca toplam uzunluğu 0 olan bir küme üzerinde yükselir.
:::

::: example ex:rv-density-constant (Çözümlü bir örnek: bir sabiti bulmak)
$0 \le x \le 1$ için $f(x) = c x (1 - x)$ ve başka yerde $f(x) = 0$ olsun. $f$'nin bir yoğunluk olması için $c$'yi, sonra $F$'yi ve $\mathbb{P}(X > \frac12)$ ile $\mathbb{P}(X \le \frac14)$ olasılıklarını bulun.

Fonksiyonun integrali 1 olmalıdır. $\int_0^1 x(1 - x) \, dx = \frac12 - \frac13 = \frac16$ olduğu için $c = 6$ gerekir. $0 \le x \le 1$ için şu bulunur:
$$ F(x) = \int_0^x 6t(1 - t) \, dt = 3x^2 - 2x^3 , $$
solda $F = 0$, sağda $F = 1$'dir. O zaman $\mathbb{P}(X > \frac12) = 1 - F(\frac12) = 1 - \frac34 + \frac14 = \frac12$ bulunur, $f$'nin $\frac12$ etrafındaki simetrisinin söylediği gibi. Ayrıca $\mathbb{P}(X \le \frac14) = 3 \cdot \frac{1}{16} - 2 \cdot \frac{1}{64} = \frac{5}{32}$ olur.
:::

::: pitfall pit:rv-density-value (Yoğunluğu olasılık gibi okumak)
“0.3 noktasındaki yoğunluk 1.26'dır” cümlesi “$\mathbb{P}(X = 0.3) = 1.26$” demek değildir. Bu olasılık 0'dır. Bir yoğunluk değerinin birimi “$x$'in birimi başına olasılık”tır ve yalnızca bir aralık üzerindeki integrali bir olasılıktır. $x$'in birimini metreden santimetreye değiştirirseniz her yoğunluk değeri 100'e bölünür, her olasılık ise aynı kalır.
:::

::: check chk:rv-densities
1. $f(x) = c e^{-2\lvert x \rvert}$ fonksiyonunun $\mathbb{R}$ üzerinde bir yoğunluk olması için $c$'yi bulun ve $\mathbb{P}(X > 1)$ olasılığını hesaplayın.
2. $[0, 1]$ üzerinde $F(x) = x^3$ olsun; solda $F = 0$, sağda $F = 1$ olsun. Bir yoğunluk ve $\mathbb{P}(\frac12 < X < 1)$ olasılığını bulun.
3. $T$ hızı 1 olan bekleme süresi iken $\min(T, 1)$ rastgele değişkeninin yoğunluğu var mıdır?
:::
