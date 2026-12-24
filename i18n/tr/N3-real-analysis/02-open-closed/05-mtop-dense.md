---
title: Yoğun kümeler ve ayrılabilir uzaylar
source: content/N3-real-analysis/02-open-closed/05-mtop-dense.md
source_hash: "90a856a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, her $(x, y)$ aralığı $D$'nin bir noktasını içerdiğinde gerçek sayıların bir $D$ kümesine yoğun demişti (@def:reals-dense) ve $\mathbb{Q}$'nun yoğun olduğunu ispatlamıştı (@thm:reals-rationals-dense). Metrik uzayda aralıkların yerini yuvarlar alır.

::: definition def:mtop-dense (Yoğun alt küme)
$\overline{D} = X$ ise $D \subseteq X$ kümesine $X$'in bir **yoğun alt küme**si (dense subset) denir; $D$'nin $X$'te **yoğun** olduğu da söylenir. Başka bir deyişle, $X$'in her $B(x, r)$ yuvarı $D$'den bir nokta içerir ve $X$'in her noktası $D$'nin noktalarından oluşan bir dizinin limitidir.
:::

::: lean def:mtop-dense
:::

Üç biçim @def:mtop-closure ve @thm:mtop-closure-limits gereğince uyuşur. Yoğun bir küme, $X$'in her noktasına daha küçük ve daha basit bir kümenin noktalarının limiti olarak ulaşmamızı sağlar. Bir bilgisayar böyle bir kümeyle çalışır: sonlu ikili açılımı olan rasyonel sayıları saklar ve bu sayılar $\mathbb{R}$'de yoğundur.

::: definition def:mtop-separable (Ayrılabilir uzay)
Sayılabilir bir yoğun alt kümesi olan metrik uzaya **ayrılabilir** (separable) denir.
:::

::: lean def:mtop-separable
:::

::: example ex:mtop-separable-spaces (Ayrılabilir uzaylar)
1. Koordinatları rasyonel olan noktaların $\mathbb{Q}^n$ kümesi, $d_2$ ile $\mathbb{R}^n$'de yoğundur ve @prop:card-product-countable gereğince sayılabilirdir. Her $(x_1 - \tfrac{r}{n}, x_1 + \tfrac{r}{n}) \times \dots \times (x_n - \tfrac{r}{n}, x_n + \tfrac{r}{n})$ kutusu $\mathbb{Q}^n$'den bir nokta içerir ve bu kutu $B(x, r)$ içinde yer alır. Yani $\mathbb{R}^n$ ayrılabilirdir (@fig:mtop-dense-rationals).
2. Bir ayrık uzay ancak ve ancak sayılabilirse ayrılabilirdir. Her $B(x, \tfrac12) = \{x\}$ yuvarı yoğun bir kümenin bir noktasını içermelidir, bu yüzden tek yoğun alt küme uzayın kendisidir.
3. $\ell^1$ uzayı ayrılabilirdir. $D$, yalnızca sonlu sayıda terimi sıfırdan farklı olan rasyonel sayı dizilerinin kümesi olsun. O zaman $D$, $\mathbb{Q}^N$ kopyalarının $N$ üzerinden birleşimi olarak @prop:card-countable-union gereğince sayılabilirdir. $x \in \ell^1$ ve $\varepsilon > 0$ verilsin. $\sum_{k > N} |x_k| < \varepsilon/2$ olacak şekilde $N$'yi ve $k \le N$ için $|x_k - q_k| < \varepsilon/(2N)$ olacak şekilde $q_k$ rasyonel sayılarını seçin. $q = (q_1, \dots, q_N, 0, 0, \dots)$ dizisi $D$'dedir ve $d_1(x, q) < \varepsilon$ olur.
4. $d_\infty$ ile $C[a, b]$ uzayı ayrılabilirdir. Weierstrass yaklaşım teoremine (@thm:weierstrass-approximation) göre polinomlar yoğundur. $M = \max(|a|, |b|, 1)$ olmak üzere $\sum_k |c_k - q_k| M^k < \varepsilon$ ise $c_0 + c_1 x + \dots + c_m x^m$ polinomunun, $q_k$ rasyonel katsayılı polinoma uzaklığı $\varepsilon$'dan azdır. Rasyonel katsayılı polinomlar sayılabilir bir küme oluşturur.
:::

::: figure fig:mtop-dense-rationals {fig=n3-mtop-dense-rationals width=0.75}
Solda: $[0, 1]$ aralığında paydası en çok 8 olan rasyonel sayılar, çizgi işaretleri olarak çizilmiştir. Ne kadar kısa olursa olsun her aralık rasyonel sayılar içerir. Sağda: birim karede koordinatları rasyonel ve paydaları en çok 6 olan noktalar ve bunlardan birkaçını içeren küçük bir daire.
:::

Her metrik uzay ayrılabilir olmak zorunda değildir ve sınırlı dizilerin $\ell^\infty$ uzayı bu türden ilk örnektir.

::: theorem thm:mtop-linf-not-separable (Sınırlı diziler ayrılabilir değildir)
$\ell^\infty$ uzayı ayrılabilir değildir.
:::

::: proof
$S$, bütün terimleri 0 ya da 1 olan dizilerin kümesi olsun. Her biri $\ell^\infty$'dadır ve Cantor'un köşegen yöntemiyle $S$ sayılamazdır (@thm:cantor-diagonal). $S$'nin farklı iki $s$ ve $t$ dizisi bir yerde farklıdır, bu yüzden $d_\infty(s, t) = 1$ olur. Dolayısıyla $s \in S$ için $B(s, \tfrac12)$ yuvarları ikişer ikişer ayrıktır: $B(s, \tfrac12) \cap B(t, \tfrac12)$ içinde bir $x$ noktası olsaydı $d_\infty(s, t) < 1$ olurdu. $\ell^\infty$'nin yoğun bir $D$ alt kümesinin bu yuvarların her birinde bir noktası vardır. Farklı yuvarlar farklı noktalar verir, bu yüzden $D$ sayılamazdır.
:::

İspat daha fazlasını gösterir: ikişer ikişer en az $\delta > 0$ uzaklıkta olan sayılamaz çoklukta noktası bulunan bir uzay ayrılabilir değildir (@fig:mtop-linf-binary). Bu anlamda $\ell^\infty$, $\ell^1$ ve $C[a, b]$'den çok daha büyüktür. Bölüm 4, her kompakt metrik uzayın ayrılabilir olduğunu ispatlar. Tam bir metriği olan ayrılabilir uzaylar, Polonya uzayları adıyla modern analizin ve olasılık teorisinin büyük bölümünün zeminidir [@kechris1995].

::: figure fig:mtop-linf-binary {fig=n3-mtop-linf-binary width=0.8}
0 ve 1'lerden oluşan iki $s$ ve $t$ dizisi; ilk on iki terimleri nokta olarak çizilmiştir. $\ell^\infty$'nin $B(s, \tfrac12)$ yuvarı, terimleri $s$'nin terimleri etrafındaki gölgeli çubukların içinde kalan dizileri içerir; $t$ için de aynıdır. $s$ ile $t$'nin farklı olduğu yerlerde, burada 3, 6 ve 10'da, çubuklar çakışmaz, bu yüzden iki yuvar ayrıktır.
:::

::: check chk:mtop-dense
1. İrrasyonel sayıların kümesi $\mathbb{R}$'de yoğun mudur? $\{ m/2^k : m \in \mathbb{Z}, k \ge 0 \}$ kümesi yoğun mudur?
2. Sonlu sayıda terimi sıfırdan farklı olan dizilerin $c_{00}$ kümesinin $\ell^1$'de yoğun, $\ell^\infty$'de yoğun olmadığını gösterin.
3. 2-adik uzaklıkla $\mathbb{Q}$'da $\mathbb{Z}$ yoğun mudur? Bir $n$ tam sayısı için $|\tfrac12 - n|_2$ değerini hesaplayın.
:::
