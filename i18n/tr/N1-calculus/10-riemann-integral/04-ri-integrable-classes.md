---
title: Monoton ve sürekli fonksiyonlar integrallenebilirdir
source: content/N1-calculus/10-riemann-integral/04-ri-integrable-classes.md
source_hash: "017f6b14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann ölçütü, farkı küçük olan bir bölüntü ister. İki büyük fonksiyon sınıfı için böyle bir bölüntüyü bulmak kolaydır: monoton fonksiyonlar ve sürekli fonksiyonlar. İki ispat da eşit parçalar kullanır. Bir $n$ pozitif tam sayısı için $P_n$, $[a, b]$ aralığının $h = (b - a)/n$ genişliğinde $n$ parçaya bölüntüsü olsun; noktaları $x_k = a + kh$'dir.

## Monoton fonksiyonlar

::: theorem thm:monotone-integrable (Monoton fonksiyonlar integrallenebilirdir)
$[a, b]$ üzerindeki her monoton fonksiyon $[a, b]$ üzerinde integrallenebilirdir.
:::

::: proof
$f$, $[a, b]$ üzerinde artan olsun; azalan bir $f$ için ispat, uçlar değiştirilerek aynen yapılır. O zaman her $x$ için $f(a) \le f(x) \le f(b)$ olur, bu yüzden $f$ sınırlıdır. $[x_{k-1}, x_k]$ parçasında sol uçtaki değer en küçük, sağ uçtaki değer en büyüktür, yani $m_k = f(x_{k-1})$ ve $M_k = f(x_k)$ olur. Buradan şu çıkar:
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} \big( f(x_k) - f(x_{k-1}) \big) h = h \big( f(b) - f(a) \big) = \frac{(b - a)(f(b) - f(a))}{n} , $$
çünkü toplam teleskopiktir. $\varepsilon > 0$ verildiğinde Arşimet özelliğiyle (@thm:reals-archimedean) $n > (b - a)(f(b) - f(a))/\varepsilon$ olacak şekilde $n$ seçin. O zaman fark $\varepsilon$'dan küçüktür ve @thm:riemann-criterion sonucu verir.
:::

::: lean thm:monotone-integrable
:::

@fig:ri-monotone-telescoping teleskopik toplamı bir resim olarak gösteriyor. Farkın şeritleri grafik boyunca, her parçanın üstünde bir tane olacak şekilde durur. Onları sağa kaydırırsanız, genişliği $h$ ve yüksekliği toplam artış $f(b) - f(a)$ olan tek bir sütun oluşturacak biçimde üst üste dizilirler.

::: figure fig:ri-monotone-telescoping {fig=n1-monotone-telescoping width=1}
$[0, 3]$ üzerinde, genişliği $h = 0.5$ olan altı parçalı $f(x) = 0.3 + 0.3x + 0.15x^2$ artan fonksiyonu. Her parçanın üstünde alt ve üst dikdörtgen arasındaki şeridin yüksekliği $f(x_k) - f(x_{k-1})$'dir. Sağa taşınınca şeritler, genişliği $h$ ve yüksekliği $f(b) - f(a) = 2.25$ olan tek bir sütun oluşturur, dolayısıyla $U - L = 2.25 \cdot 0.5 = 1.125$ olur.
:::

İspat, kullanabileceğimiz bir sınır verir: $n$ eşit parça ile bir monoton fonksiyonun alt toplamı ile üst toplamı birbirinden en çok $(b - a)|f(b) - f(a)|/n$ kadar farklıdır, dolayısıyla integralden de o kadar farklıdır. $[0, 1]$ üzerinde $x^2$ için sınır, @ex:ri-x-squared içindeki gibi $\tfrac1n$'dir.

İspat süreklilik kullanmadı. Bir monoton fonksiyon sıçrayabilir ve sonsuz kez sıçrayabilir.

::: example ex:ri-infinitely-many-jumps (Sonsuz basamaklı bir merdiven)
$[0, 1]$ üzerinde $f$ fonksiyonunu $f(0) = 0$ ve $n = 1, 2, 3, \dots$ için $\frac{1}{n + 1} < x \le \frac1n$ olduğunda $f(x) = \frac1n$ olarak tanımlayın. $(0, 1]$ içindeki her $x$ böyle tek bir aralıkta yer alır, bu yüzden $f$ her yerde tanımlıdır. Fonksiyon artandır ve $n \ge 2$ için her $\tfrac1n$ noktasında sıçrar. @thm:monotone-integrable gereğince integrallenebilirdir. Bölüm 5, bir monoton fonksiyonun en çok sayılabilir sayıda süreksizlik noktası olduğunu gösterdi (@prop:monotone-discontinuities-countable). Bu örnekte ise sonsuz sayıda vardır.
:::

## Sürekli fonksiyonlar

Sürekli bir fonksiyonun monoton olması gerekmez; $[a, b]$ üzerinde sonsuz kez inip çıkabilir. Sürekli fonksiyonlar için ispat bunun yerine, $f$ değerlerinin kısa bir parça üzerinde az değiştiğini ve bunun bütün parçalarda aynı miktarda olduğunu kullanır. Bu düzgün süreklilik özelliğidir ve Bölüm 6'daki Heine-Cantor teoremi bunu kapalı bir aralıkta verir.

::: theorem thm:continuous-integrable (Sürekli fonksiyonlar integrallenebilirdir)
$[a, b]$ üzerindeki her sürekli fonksiyon $[a, b]$ üzerinde integrallenebilirdir.
:::

::: proof
Uç değer teoremiyle (@thm:extreme-value) $f$ sınırlıdır. $\varepsilon > 0$ olsun. Heine-Cantor teoremiyle (@thm:heine-cantor) $f$, $[a, b]$ üzerinde düzgün süreklidir, bu yüzden şunu sağlayan bir $\delta > 0$ vardır:
$$ |f(x) - f(y)| < \frac{\varepsilon}{b - a} \qquad\text{şu koşulu sağlayan her } x, y \in [a, b] \text{ için: } |x - y| < \delta . $$
$h = (b - a)/n < \delta$ olacak şekilde $n$ seçin. $[x_{k-1}, x_k]$ parçasında fonksiyon süreklidir, bu yüzden @thm:extreme-value gereğince supremumunu ve infimumunu değer olarak alır: parçanın bazı $s_k, t_k$ noktaları için $M_k = f(s_k)$ ve $m_k = f(t_k)$ olur. O zaman $|s_k - t_k| \le h < \delta$ olduğundan $M_k - m_k < \varepsilon/(b - a)$ bulunur. Buradan şu elde edilir:
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} (M_k - m_k) \, h < \frac{\varepsilon}{b - a} \sum_{k=1}^{n} h = \varepsilon , $$
ve @thm:riemann-criterion sonucu verir.
:::

::: lean thm:continuous-integrable
:::

@fig:ri-continuous-integrable ispatı gösteriyor. Bir parçanın üstündeki her kutu, grafiğin o parça üzerindeki kısmını içine alır ve yüksekliği $M_k - m_k$, verilen sınırdan küçüktür. Kutuların toplam genişliği $b - a$ olduğu için toplam alanları, sınır çarpı $b - a$ değerinden küçüktür.

::: figure fig:ri-continuous-integrable {fig=n1-continuous-integrable width=0.8}
$[0, 4]$ üzerinde, genişliği $\delta = 0.5$ olan sekiz parçalı $f(x) = 1 + 0.8x - 0.35x^2 + 0.04x^3$ fonksiyonu. Her parçanın üstünde $[x_{k-1}, x_k] \times [m_k, M_k]$ kutusu grafiği içine alır. $[0, 4]$ üzerinde $|f(x) - f(y)| \le 0.8|x - y|$ olduğundan her kutunun yüksekliği $0.4$'ten küçüktür, yani sağdaki $\varepsilon = 0.5$ çubuğunun altındadır.
:::

::: example ex:ri-how-many-pieces (Kaç parça yeterlidir)
$[0, 3]$ üzerinde $f(x) = x^2$ olsun ve $U - L < 0.01$ istediğimizi varsayalım. $x, y \in [0, 3]$ için şu olur:
$$ |x^2 - y^2| = |x + y| \, |x - y| \le 6 |x - y| . $$
İspat, $|x - y| < \delta$ olduğunda $|f(x) - f(y)| < 0.01/3$ ister, bu yüzden $\delta = 0.01/18$ işe yarar. O zaman $n > 3/\delta = 5400$ parça yeterlidir. Fonksiyon artan olduğundan @thm:monotone-integrable ispatı da uygulanır ve $3 \cdot 9/n$ farkını verir; bu fark $n > 2700$ için $0.01$'den küçüktür. Sürekli fonksiyonlar için sınır daha kabadır, çünkü değerlerin sırasını kullanmaz.
:::

Bu iki teorem, ilk bir analiz dersindeki fonksiyonların çoğunu kapsar: polinomlar, $\sqrt x$ ve Bölüm 16'daki $\exp$, $\ln$, $\sin$, $\cos$ fonksiyonları tanım kümelerinin kapalı aralıklarında. Ayrıca bir sonraki kısmın kurallarıyla birleşirler. Sonlu sayıda sıçrama dışında sürekli olan bir fonksiyon integrallenebilirdir (@exr:ri-finitely-many-discontinuities), bir basamak fonksiyonu da öyledir (@exr:ri-step-functions).

::: pitfall pit:ri-continuity-needs-closed
@thm:continuous-integrable ispatı, $f$ fonksiyonunun uçlar dâhil $[a, b]$ kapalı aralığında sürekli olmasını gerektirir. $1/x$ fonksiyonu $(0, 1]$ üzerinde süreklidir; $[0, 1]$ üzerinde ise 0'daki değeri ne olursa olsun sınırsızdır, dolayısıyla integrallenebilir değildir. $(a, b)$ üzerinde sürekli ve sınırlı olan bir fonksiyon $[a, b]$ üzerinde integrallenebilirdir, ama bunun için ek bir akıl yürütme gerekir (@exr:ri-finitely-many-discontinuities).
:::

::: check chk:ri-integrable-classes
1. $[0, 4]$ üzerinde $f(x) = \sqrt x$ ve $n$ eşit parça için $U(f, P_n) - L(f, P_n)$ farkını @thm:monotone-integrable ispatıyla sınırlayın. Farkın $10^{-3}$'ün altında olması için $n$ ne kadar büyük olmalıdır?
2. $[-1, 1]$ üzerinde $f(x) = x^3$ için $\varepsilon = 0.1$ iken @thm:continuous-integrable ispatında işe yarayan bir $\delta$ bulun.
3. @ex:ri-infinitely-many-jumps içindeki fonksiyon 0'da sürekli midir? $[0, 1]$ üzerinde integrallenebilir midir?
:::
