---
title: İntegrallenebilir fonksiyonlar
source: content/N6-measure/05-lebesgue-integral/04-lint-integrable.md
source_hash: "121d7d1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki işaretli bir fonksiyonun eksenin üstünde bir alanı, altında da bir alanı vardır. İntegral, birincinin ikinciden farkı olmalıdır. @fig:lint-parts içinde $f$ fonksiyonu, eksenin üstündeki kısma ve altındaki kısma ayrılmıştır ve her kısım negatif olmayan bir fonksiyon olarak çizilmiştir. @sec:lint-nonnegative kısmına göre her kısmın bir integrali vardır ve bunları birbirinden çıkarırız.

::: figure fig:lint-parts {fig=n6-lint-parts width=0.95}
Solda: $[0, 2\pi]$ üzerinde $f(x) = \cos x + 0.4$. Ortada: pozitif kısmı $f^+ = \max(f, 0)$. Sağda: negatif kısmı $f^- = \max(-f, 0)$, eksenin üstünde çizilmiştir. O zaman $f = f^+ - f^-$ ve $|f| = f^+ + f^-$ olur.
:::

## Tanım

Ölçülebilir bir $f : X \to \overline{\mathbb{R}}$ için $f^+ = \max(f, 0)$ fonksiyonuna **pozitif kısım** (positive part), $f^- = \max(-f, 0)$ fonksiyonuna da **negatif kısım** (negative part) denir. İkisi de en az $0$'dır ve ölçülebilirdir, çünkü $t \ge 0$ için $\{f^+ > t\}$ kümesi $\{f > t\}$'dir, $t < 0$ için $X$'tir; ayrıca $f^- = (-f)^+$ ve her noktada ikisinden biri $0$'dır. Böylece
$$ f = f^+ - f^- , \qquad |f| = f^+ + f^- . $$

::: definition def:lint-integrable (İntegrallenebilir fonksiyon)
Ölçülebilir bir $f : X \to \overline{\mathbb{R}}$ için $\int |f| \, d\mu < \infty$ ise $f$'ye $(X, \mathcal{A}, \mu)$ üzerinde **integrallenebilir fonksiyon** (integrable function) denir.
:::

::: definition def:lint-integral (İntegrallenebilir bir fonksiyonun integrali)
İntegrallenebilir bir $f$'nin integrali şudur:
$$ \int f \, d\mu = \int f^+ \, d\mu - \int f^- \, d\mu . $$
:::

@thm:lint-additive gereğince iki terim de en çok $\int |f| \, d\mu < \infty$ olduğundan fark anlamlıdır. $f \ge 0$ için $f^- = 0$ olur ve integral @def:lint-nonnegative içindeki integraldir. Sayma ölçüsüyle $\mathbb{N}$ üzerinde $a$ dizisi, ancak ve ancak $\sum |a_n| < \infty$ ise integrallenebilirdir ve o zaman $\int a = \sum a_n^+ - \sum a_n^- = \sum a_n$ olur. Yani integrallenebilir diziler mutlak yakınsak serilerdir. $a_n = (-1)^n / n^2$ dizisi integrallenebilirdir. $a_n = (-1)^{n+1} / n$ dizisi, serisi $\log 2$'ye yakınsadığı hâlde integrallenebilir değildir: pozitif ve negatif kısımlarının ikisinin de toplamı $\infty$'dur ve integral $\infty - \infty$'a bir anlam vermez.

## Doğrusallık

::: theorem thm:lint-linear (Doğrusallık ve monotonluk)
$f$ ve $g$ gerçek değerli integrallenebilir fonksiyonlar olsun ve $a, b \in \mathbb{R}$ olsun. O zaman $af + bg$ integrallenebilirdir ve
$$ \int (af + bg) \, d\mu = a \int f \, d\mu + b \int g \, d\mu . $$
$f \le g$ ise $\int f \, d\mu \le \int g \, d\mu$ olur. Ayrıca $\big| \int f \, d\mu \big| \le \int |f| \, d\mu$ olur.
:::

::: proof
$|af + bg| \le |a| |f| + |b| |g|$ eşitsizliğinden, @thm:lint-additive teoreminden ve sabitler için kuraldan $af + bg$ integrallenebilirdir. $a \ge 0$ için $(af)^\pm = a f^\pm$ ve $(-f)^\pm = f^\mp$ olur. Böylece her gerçek $a$ için $\int af = a \int f$ olur. Toplam için $h = f + g$ olsun. O zaman $h^+ - h^- = f^+ - f^- + g^+ - g^-$ olur, dolayısıyla
$$ h^+ + f^- + g^- = h^- + f^+ + g^+ . $$
İki taraf da integralleri sonlu olan, negatif olmayan fonksiyonların toplamlarıdır. @thm:lint-additive iki tarafta aynı sayıyı verir ve terimleri taşımak $\int h = \int f + \int g$ sonucunu verir. $f \le g$ ise $\int g - \int f = \int (g - f) \ge 0$ olur. Son olarak $-|f| \le f \le |f|$ eşitsizliği $-\int |f| \le \int f \le \int |f|$ sonucunu verir.
:::

Teorem gerçek değerler ister, çünkü $f = \infty$ ve $g = -\infty$ olan bir noktada $f + g$ anlamsızdır. Sonraki sonuçlar, bu tür noktaların sıfır ölçülü bir küme oluşturduğunu ve bu yüzden zarar vermediğini gösterir.

## Markov eşitsizliği

İntegrali küçük olan negatif olmayan bir fonksiyon, büyük bir küme üzerinde büyük olamaz. @fig:lint-markov içindeki resim nedenini gösterir: $\{f \ge t\}$ kümesi üzerindeki $t$ yüksekliğinde dikdörtgen, $f$'nin grafiğinin altında kalır.

::: figure fig:lint-markov {fig=n6-lint-markov width=0.7}
$[0, 2]$ üzerinde $f(x) = x^2$ fonksiyonu ve $t = 1$ yüksekliği. $\{f \ge 1\}$ kümesi $[1, 2]$'dir ve taralı dikdörtgen $t \cdot m\{f \ge t\} = 1$ grafiğin altında kalır. Bu yüzden değeri en çok $\int_0^2 x^2 \, dx = \frac83$ olur.
:::

::: proposition prop:lint-markov (Markov eşitsizliği)
$f$ ölçülebilir olsun ve $t > 0$ olsun. O zaman
$$ \mu\{|f| \ge t\} \le \frac1t \int |f| \, d\mu . $$
:::

::: proof
$t \mathbf{1}_{\{|f| \ge t\}}$ basit fonksiyonu en çok $|f|$'dir, bu yüzden integrali $t \, \mu\{|f| \ge t\}$ en çok $\int |f| \, d\mu$ olur.
:::

Bu, bir ölçü için **Markov eşitsizliği**dir (Markov's inequality). Olasılık ölçüsü durumu P1'deki eşitsizliktir ve N3 aynı sınırı basamak fonksiyonları için kullanmıştı (@eq:leb-chebyshev).

::: proposition prop:lint-finite-ae (İntegrallenebilir fonksiyonlar hemen her yerde sonludur)
$f$ integrallenebilir ise $\mu\{|f| = \infty\} = 0$ olur.
:::

::: proof
Her $n$ için $\{|f| = \infty\} \subseteq \{|f| \ge n\}$ olduğundan, @prop:lint-markov gereğince bu kümenin ölçüsü en çok $\frac1n \int |f| \, d\mu$ olur. $n \to \infty$ için limit alın.
:::

## Sıfır ölçülü kümeler sayılmaz

::: proposition prop:lint-zero-ae (Sıfır integral)
1. $f \ge 0$ ölçülebilir olsun. O zaman ancak ve ancak hemen her yerde $f = 0$ ise $\int f \, d\mu = 0$ olur.
2. $f$ ve $g$ ölçülebilir olsun ve hemen her yerde $f = g$ olsun. $f, g \ge 0$ ise $\int f \, d\mu = \int g \, d\mu$ olur. $f$ integrallenebilir ise $g$ de integrallenebilirdir ve $\int g \, d\mu = \int f \, d\mu$ olur.
:::

::: proof
1. $\int f = 0$ ise her $n$ için @prop:lint-markov gereğince $\mu\{f \ge 1/n\} \le n \int f = 0$ olur ve $\{f > 0\}$ bu kümelerin birleşimidir. Tersine, $\mu\{f > 0\} = 0$ olsun ve $0 \le \varphi \le f$ basit olsun. $\varphi$'nin sıfırdan farklı her değeri, $\{f > 0\}$'ın bir alt kümesi üzerinde alınır, bu yüzden $\int \varphi = 0$ olur. Böylece $\int f = 0$ olur.

2. $N$, dışında $f = g$ olan sıfır ölçülü bir küme olsun. Önce $f, g \ge 0$ olsun. O zaman $f = f \mathbf{1}_{N^c} + f \mathbf{1}_N$ olur ve $f \mathbf{1}_N$, $N$ dışında $0$'dır, bu yüzden madde 1 gereğince integrali $0$'dır. @thm:lint-additive gereğince $\int f = \int f \mathbf{1}_{N^c} = \int g \mathbf{1}_{N^c} = \int g$ olur. Genel durumda $N$ dışında $f^\pm = g^\pm$ olur. Böylece $\int |g| = \int |f| < \infty$ olur ve ilk durumu pozitif ve negatif kısımlara uygularız.
:::

Böylece integrallenebilir bir fonksiyonu sıfır ölçülü bir küme üzerinde değiştirebiliriz ya da orada tanımsız bırakabiliriz ve integral değişmez. @prop:lint-finite-ae ile her integrallenebilir fonksiyon, gerçek değerli bir fonksiyona hemen her yerde eşittir ve @thm:lint-linear bunlara uygulanır. Özel olarak, ancak ve ancak hemen her yerde $f = 0$ ise $\int |f| \, d\mu = 0$ olur. Bölüm 8 bunu $L^1$ uzayına dönüştürür; bu uzayın elemanları, hemen her yerde birbirine eşit olan fonksiyonların sınıflarıdır.

::: check chk:lint-integrable
1. $[-2, 2]$ üzerinde $f(x) = x^3 - x$ için $f^+$ ve $f^-$ fonksiyonlarını bulun.
2. $f(x) = 1/x$ fonksiyonu, Lebesgue ölçüsüyle $[1, \infty)$ üzerinde integrallenebilir mi? $1/x^2$ integrallenebilir mi?
3. $\int |f| \, dm = 5$ olsun. $m\{|f| \ge 10\}$ için bir üst sınır verin.
:::
