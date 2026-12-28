---
title: İntegral ve Riemann ölçütü
source: content/N1-calculus/10-riemann-integral/03-ri-definition.md
source_hash: "a39d0f23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@lem:ri-lower-upper gereğince her üst toplam, bütün alt toplamlar kümesinin bir üst sınırıdır. Bu küme boş değildir, bu yüzden tamlık gereğince bir supremumu vardır ve bu supremum her üst toplamdan küçük ya da ona eşittir. Aynı biçimde bütün üst toplamlar kümesinin bir infimumu vardır.

::: definition def:ri-lower-upper-integral (Alt ve üst integral)
$f$, $[a, b]$ üzerinde sınırlı olsun. $f$'nin $[a, b]$ üzerindeki **alt integral**i (lower integral) ve **üst integral**i (upper integral) şunlardır:
$$ \begin{gathered} L(f) = \sup \{ L(f, P) : P \text{ şunun bir bölüntüsü: } [a, b] \} , \\ U(f) = \inf \{ U(f, P) : P \text{ şunun bir bölüntüsü: } [a, b] \} . \end{gathered} $$
:::

::: lean def:ri-lower-upper-integral
:::

::: proposition prop:ri-lower-le-upper (Alt integral üst integralden büyük değildir)
$[a, b]$ üzerinde sınırlı her $f$ fonksiyonu ve her $P$ bölüntüsü için
$$ L(f, P) \le L(f) \le U(f) \le U(f, P) . $$
:::

::: proof
Dıştaki eşitsizlikler, supremumun ve infimumun tanımlarından gelir. Bir $Q$ bölüntüsü seçin. @lem:ri-lower-upper gereğince $U(f, Q)$, bütün alt toplamların bir üst sınırıdır. $L(f)$ en küçük üst sınır olduğundan $L(f) \le U(f, Q)$ olur. Bu her $Q$ için geçerlidir, bu yüzden $L(f)$ bütün üst toplamların bir alt sınırıdır. $U(f)$ en büyük alt sınır olduğundan $L(f) \le U(f)$ olur.
:::

::: lean prop:ri-lower-le-upper
:::

İstediğimiz alan bütün alt toplamlar ile bütün üst toplamların arasında yer alır, yani $[L(f), U(f)]$ aralığındadır. Bu aralık tek bir nokta ise, o nokta tek adaydır.

::: definition def:riemann-integrable (Riemann integrallenebilir)
$[a, b]$ üzerinde sınırlı bir $f$ fonksiyonu için $L(f) = U(f)$ ise $f$'ye $[a, b]$ üzerinde **Riemann integrallenebilir** (Riemann integrable) denir. Kısaca $f$ integrallenebilirdir de deriz.
:::

::: lean def:riemann-integrable
:::

::: definition def:riemann-integral (Riemann integrali)
$f$, $[a, b]$ üzerinde integrallenebilir ise ortak değer $L(f) = U(f)$ sayısına $f$'nin $[a, b]$ üzerindeki **Riemann integrali** (Riemann integral) ya da $f$'nin $a$'dan $b$'ye integrali denir. Bunu şöyle yazarız:
$$ \int_a^b f \qquad\text{ya da}\qquad \int_a^b f(x) \, dx . $$
:::

::: lean def:riemann-integral
:::

İkinci yazımda $x$, bir toplamın indisi gibi sahte bir değişkendir: $\int_a^b f(x)\,dx$, $\int_a^b f(t)\,dt$ ve $\int_a^b f(u)\,du$ aynı sayıdır. $dx$ sembolü değişkenin adını verir. $\int$ işareti “toplam” için uzun bir S harfidir. Leibniz ikisini de 1675'te, $f(x) \cdot \Delta x$ terimlerinin toplamını hatırlatmak için seçti.

Yalnızca sınırlı fonksiyonların alt ve üst toplamları vardır, bu yüzden yalnızca sınırlı fonksiyonlar Riemann integrallenebilir. @sec:ri-not-integrable bu noktaya geri döner.

::: example ex:ri-constant (Sabit fonksiyon)
$[a, b]$ üzerinde $f(x) = c$ olsun. Her bölüntü için $m_k = M_k = c$ olur, dolayısıyla $L(f, P) = U(f, P) = c \sum \Delta x_k = c(b - a)$ bulunur. Buradan $L(f) = U(f) = c(b - a)$ olur ve şu bulunur:
$$ \int_a^b c \, dx = c(b - a) . $$
Bu, @sec:ri-area içindeki olgu 1'in istediği gibi bir dikdörtgenin alanıdır.
:::

::: example ex:ri-x-squared ($[0, 1]$ üzerinde $x^2$ integrali)
$P_n$, $[0, 1]$ aralığının $n$ eşit parçaya bölüntüsü olsun. @ex:ri-squares gereğince $L(f, P_n) = L_n$ ve $U(f, P_n) = U_n$ olur, ayrıca $U_n - L_n = \tfrac1n$ olur. @prop:ri-lower-le-upper gereğince şu olur:
$$ L_n \le L(f) \le U(f) \le U_n , $$
dolayısıyla her $n$ için $0 \le U(f) - L(f) \le \tfrac1n$ olur. @cor:reals-one-over-n gereğince $U(f) = L(f)$ olur ve $x^2$, $[0, 1]$ üzerinde integrallenebilirdir. İntegral her $n$ için $[L_n, U_n]$ aralığındadır, $\tfrac13$ de öyledir. Bu yüzden @sec:ri-area içindeki akıl yürütmeyle integral $\tfrac13$'tür:
$$ \int_0^1 x^2 \, dx = \frac13 . $$
:::

Örnekte $L(f)$ ya da $U(f)$ hiçbir zaman bütün bölüntüler üzerinde bir supremum veya infimum olarak hesaplanmadı. $U - L$ farkının 0'a yakınsadığı bir bölüntü dizisi kullanıldı. Bir sonraki teorem bunun her zaman yeterli olduğunu gösterir.

::: theorem thm:riemann-criterion (Riemann ölçütü)
$[a, b]$ üzerinde sınırlı bir $f$ fonksiyonu, ancak ve ancak her $\varepsilon > 0$ için $[a, b]$ aralığının şu koşulu sağlayan bir $P$ bölüntüsü varsa integrallenebilirdir:
$$ U(f, P) - L(f, P) < \varepsilon . $$
:::

::: proof
$f$ integrallenebilir olsun, integrali $I = L(f) = U(f)$ ve $\varepsilon > 0$ olsun. $I - \varepsilon/2$ sayısı supremum $L(f)$'den küçük olduğu için alt toplamların bir üst sınırı değildir (@prop:reals-sup-approx). Bu yüzden $L(f, P_1) > I - \varepsilon/2$ olan bir $P_1$ bölüntüsü vardır. Aynı biçimde $U(f, P_2) < I + \varepsilon/2$ olan bir $P_2$ bölüntüsü vardır. $P = P_1 \cup P_2$ olsun. @lem:ri-refinement gereğince şu olur:
$$ I - \frac{\varepsilon}{2} < L(f, P_1) \le L(f, P) \le U(f, P) \le U(f, P_2) < I + \frac{\varepsilon}{2} , $$
dolayısıyla $U(f, P) - L(f, P) < \varepsilon$ olur.

Tersine, her $\varepsilon > 0$ için böyle bir $P$ bölüntüsü olsun. @prop:ri-lower-le-upper gereğince şu olur:
$$ 0 \le U(f) - L(f) \le U(f, P) - L(f, P) < \varepsilon . $$
Yani $U(f) - L(f) \ge 0$ sayısı her pozitif sayıdan küçüktür ve 0'dır. Bu yüzden $f$ integrallenebilirdir.
:::

::: lean thm:riemann-criterion
:::

Ölçüt, hesaplaması zor olan iki sayının, $L(f)$ ile $U(f)$'in yerine tek bir bölüntü koyar. $f$'nin integrallenebilir olduğunu ispatlamak için farkı küçük olan bir bölüntü ararız. @fig:ri-riemann-criterion, $x^2$ için farkları gösteriyor: açık renkli şeritlerin toplam alanı $U - L$'dir ve $n$ büyüdükçe şeritler incelir.

::: figure fig:ri-riemann-criterion {fig=n1-riemann-criterion width=1}
$[0, 1]$ üzerinde $x^2$ fonksiyonu; $n = 4$, 8 ve 16 eşit parça için. Koyu dikdörtgenler alt toplamı oluşturur, alt ve üst dikdörtgenler arasındaki açık renkli şeritler $U - L$ farkını oluşturur. Şeritler üst üste dizilince genişliği $\tfrac1n$ ve yüksekliği 1 olan bir sütun olur, bu yüzden fark $\tfrac1n$'dir.
:::

Ölçütün ispatı daha fazlasını verir: $U(f, P) - L(f, P) < \varepsilon$ ise $L(f, P)$ ve $U(f, P)$ sayılarının ikisi de integrale $\varepsilon$'dan daha yakındır, çünkü üç sayı da $[L(f, P), U(f, P)]$ aralığındadır. Bir bölüntü dizisiyle bu bir hesaplama yöntemi olur.

::: corollary cor:ri-sequence-of-partitions (Toplamların limiti olarak integraller)
$f$, $[a, b]$ üzerinde sınırlı olsun ve $(P_n)$, $U(f, P_n) - L(f, P_n) \to 0$ olan bir bölüntü dizisi olsun. O zaman $f$ integrallenebilirdir ve şu olur:
$$ \int_a^b f = \lim_{n \to \infty} L(f, P_n) = \lim_{n \to \infty} U(f, P_n) . $$
:::

::: proof
$\varepsilon > 0$ için bir $P_n$ bölüntüsünün farkı $\varepsilon$'dan küçüktür, bu yüzden @thm:riemann-criterion gereğince $f$ integrallenebilirdir. İntegrale $I$ diyelim. O zaman $L(f, P_n) \le I \le U(f, P_n)$ olur, dolayısıyla $0 \le I - L(f, P_n) \le U(f, P_n) - L(f, P_n) \to 0$ ve @thm:squeeze gereğince $L(f, P_n) \to I$ olur. Üst toplamlar için de sonuç aynı biçimde çıkar.
:::

::: lean cor:ri-sequence-of-partitions
:::

Aşağıdaki Go programı, artan bir fonksiyonun iki toplamını $n$ eşit parça için `math/big` ile kesin rasyonel aritmetikle hesaplar. Artan bir fonksiyonda bir parçadaki infimum sol uçtaki değerdir, supremum ise sağ uçtaki değerdir. Bu yüzden hiçbir supremum aramak gerekmez.

```go file=examples/N1/riemann/riemann.go region=sums
h := new(big.Rat).Sub(b, a)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
for k := 1; k <= n; k++ {
    lower.Add(lower, f(point(a, b, n, k-1))) // m_k = f(x_{k-1})
    upper.Add(upper, f(point(a, b, n, k)))   // M_k = f(x_k)
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

$[0, 1]$ üzerinde $x^2$ için program @ex:ri-squares içindeki kesin kesirleri verir. $n = 10$ için $L = \tfrac{57}{200} = 0.285$ ve $U = \tfrac{77}{200} = 0.385$ olur. $n = 1000$ için $L = 0.3328335$ ve $U = 0.3338335$ olur. Fark her $n$ için $\tfrac1n$'dir ve testler bunu $n \le 60$ için kontrol eder. Fark yavaş küçülür: doğru üç basamak daha için parça sayısının bin katına çıkması gerekir. Bölüm 13 daha hızlı yöntemler bulur.

::: check chk:ri-definition
1. $[a, b]$ üzerinde sınırlı olmayan bir fonksiyon, @def:riemann-integrable tanımına göre neden Riemann integrallenebilir değildir?
2. $U(f, P) - L(f, P) < 0.01$ ve $L(f, P) = 2.37$ olsun. $\int_a^b f$ hakkında ne söyleyebilirsiniz?
3. Eşit parçalarla @cor:ri-sequence-of-partitions sonucunu kullanarak $\int_0^1 x \, dx$ değerini bulun. $1 + 2 + \dots + m = m(m + 1)/2$ eşitliğini kullanın.
:::
