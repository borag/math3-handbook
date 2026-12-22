---
title: Çözümler
source: content/N1-calculus/10-riemann-integral/solutions.md
source_hash: "f2be6317"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ri-area
1. $L_5 = \frac{4 \cdot 5 \cdot 9}{6 \cdot 125} = \frac{6}{25} = 0.24$ ve $U_5 = \frac{5 \cdot 6 \cdot 11}{6 \cdot 125} = \frac{11}{25} = 0.44$. Fark $\frac{5}{25} = \frac15$'tir.
2. $1 - x^2$ fonksiyonu $[0, 1]$ üzerinde azalır, bu yüzden her parçanın sağ ucu iç dikdörtgeni, sol ucu dış dikdörtgeni verir. İç alan $\frac1n \sum_{k=1}^{n} \big(1 - (\tfrac kn)^2\big) = 1 - U_n$, dış alan ise $1 - L_n$'dir.
3. $A \ne \tfrac13$ ise $|A - \tfrac13| > 0$ olur ve @cor:reals-one-over-n gereğince $\frac1n < |A - \tfrac13|$ olacak şekilde bir $n$ vardır. Bu, $|A - \tfrac13| \le \frac1n$ ile çelişir. Yani eşitsizliğin bütün $n$ için geçerli olması $A = \tfrac13$ olmasını zorunlu kılar.
:::

::: answer chk:ri-darboux
1. Fonksiyon azalır. $[0, \tfrac12]$ üzerinde $m_1 = 2.5$ ve $M_1 = 3$; $[\tfrac12, 2]$ üzerinde $m_2 = 1$ ve $M_2 = 2.5$. Böylece $L(f, P) = 1.25 + 1.5 = 2.75$ ve $U(f, P) = 1.5 + 3.75 = 5.25$.
2. Parçalar artık $[0, \tfrac12]$, $[\tfrac12, 1]$ ve $[1, 2]$'dir, bu yüzden $L = 1.25 + 1 + 1 = 3.25$ ve $U = 1.5 + 1.25 + 2 = 4.75$. Gerçekten de $2.75 \le 3.25 \le 4.75 \le 5.25$.
3. $P \cup Q = \{0, \tfrac13, \tfrac12, 1\}$.
:::

::: answer chk:ri-definition
1. Her bölüntünün bir parçasında fonksiyonun $\mathbb{R}$ içinde ya supremumu ya da infimumu yoktur, bu yüzden alt ya da üst toplam tanımlı değildir. Tanım, sınırlı bir fonksiyon ister.
2. İntegral $[L(f, P), U(f, P)]$ aralığındadır, bu yüzden $2.37 \le \int_a^b f < 2.38$.
3. $n$ eşit parçayla $L_n = \frac1n \sum_{k=0}^{n-1} \frac kn = \frac{n - 1}{2n}$ ve $U_n = \frac{n + 1}{2n}$ olur. Aradaki fark $\frac1n \to 0$'dır ve iki toplam da $\tfrac12$'ye yakınsar. Böylece $\int_0^1 x \, dx = \tfrac12$.
:::

::: answer chk:ri-integrable-classes
1. $\sqrt x$ fonksiyonu artar, bu yüzden fark $\frac{(f(4) - f(0))(4 - 0)}{n} = \frac8n$'dir. $n > 8000$ olduğunda fark $10^{-3}$'ün altına iner.
2. $x, y \in [-1, 1]$ için $|x^3 - y^3| = |x - y| \, |x^2 + xy + y^2| \le 3|x - y|$. İspat $|f(x) - f(y)| < \varepsilon/(b - a) = 0.1/2 = 0.05$ ister, bu yüzden $\delta = 0.05/3 = \tfrac1{60}$ işe yarar.
3. $x \in (\tfrac{1}{n + 1}, \tfrac1n]$ için $f(x) = \tfrac1n \le \tfrac{2}{n + 1} < 2x$. Yani $x > 0$ için $0 \le f(x) < 2x$ olur ve $x \to 0^+$ iken $f(x) \to 0 = f(0)$: $f$, 0'da süreklidir. @thm:monotone-integrable gereğince integrallenebilirdir.
:::

::: answer chk:ri-properties
1. $\int_0^1 (x^2 - 2x + 1) \, dx = \tfrac13 - 2 \cdot \tfrac12 + 1 = \tfrac13$.
2. $[0, 1]$ üzerinde $x(1 - x) = \tfrac14 - (x - \tfrac12)^2 \le \tfrac14$, bu yüzden $0 \le x^2(1 - x)^2 \le \tfrac1{16}$. Sıralama kuralı $\tfrac1{16}$ sabitiyle uygulanınca sınırı verir.
3. $\int_2^5 f - \int_3^5 f = \int_2^5 f + \int_5^3 f = \int_2^3 f$.
:::

::: answer chk:ri-mean-value
1. @exr:ri-integral-x gereğince $\int_a^b x \, dx = (b^2 - a^2)/2$, bu yüzden $\mu = (a + b)/2$ ve $c = (a + b)/2$, yani orta noktadır.
2. $\int_{-1}^1 x^2 \, dx = \tfrac23$, bu yüzden $\mu = \tfrac13$ ve $c^2 = \tfrac13$ denkleminden $c = \pm 1/\sqrt3$ bulunur.
3. $g(x) = x$ ağırlığı $[0, 1]$ üzerinde süreklidir ve 0'a eşit ya da 0'dan büyüktür, ayrıca $\int_0^1 x \, dx = \tfrac12$. @prop:ri-weighted-mean-value, $\int_0^1 x f(x) \, dx = f(c) \cdot \tfrac12$ eşitliğini verir.
:::

::: answer chk:ri-riemann-sums
1. Etiketler $\tfrac14$, $\tfrac34$ ve $\tfrac32$, genişlikler $\tfrac12$, $\tfrac12$ ve 1'dir. Toplam $\tfrac1{16} \cdot \tfrac12 + \tfrac9{16} \cdot \tfrac12 + \tfrac94 \cdot 1 = \tfrac{41}{16} = 2.5625$. İntegral $\tfrac83 \approx 2.667$'dir.
2. Genişlikler $0.1$, $0.4$, $0.1$ ve $0.4$'tür, bu yüzden incelik $0.4$'tür. $\{0, 0.1, 0.3, 0.5, 0.6, 0.8, 1\}$ inceltmesinin inceliği $0.2$'dir.
3. $\frac{n + k}{n^2} = \frac1n \big( 1 + \frac kn \big)$, yani $1 + x$ fonksiyonunun $[0, 1]$ üzerindeki bir Riemann toplamıdır. Limit $\int_0^1 (1 + x) \, dx = 1 + \tfrac12 = \tfrac32$'dir.
:::

::: answer chk:ri-not-integrable
1. Her parça irrasyonel noktalar içerir, bu yüzden her $P$ için $m_k = 0$ ve $L(f, P) = 0$ olur. Rasyonel noktalar yoğundur, bu yüzden $M_k = x_k$, yani sağ uçtur ve $U(f, P_n) = \frac1n \sum_{k=1}^{n} \frac kn = \frac{n + 1}{2n}$ olur. Her $P$ için $U(f, P)$, $x$'in üst toplamıdır ve en az $\tfrac12$'dir. Böylece $U(f) \ge \tfrac12 > 0 = L(f)$ olur ve $f$ integrallenebilir değildir.
2. $\tfrac1n$ noktasını uzunluğu $\varepsilon/2^{n+1}$ olan bir açık aralıkla örtün. Uzunlukların toplamı $\varepsilon/2 < \varepsilon$'dur.
3. Fonksiyon her $\tfrac1n$ noktasında ve 0'da süreksizdir, başka yerlerde süreklidir. Bu küme sayılabilirdir, dolayısıyla sıfır ölçülüdür ve fonksiyon integrallenebilirdir.
:::

## Alıştırmalar

::: solution exr:ri-sums-by-hand
1. Fonksiyon artar, bu yüzden $m_k$ ve $M_k$ uçlardaki değerlerdir. $L(f, P) = 1 \cdot \tfrac12 + 2 \cdot \tfrac12 + 3 \cdot 1 = 4.5$ ve $U(f, P) = 2 \cdot \tfrac12 + 3 \cdot \tfrac12 + 5 \cdot 1 = 7.5$.
2. $[0, \tfrac12]$ parçası, genişliği $\tfrac14$ olan iki parçaya bölünür. Alt terimi $0.5$, $1 \cdot \tfrac14 + 1.5 \cdot \tfrac14 = 0.625$ olur; üst terimi $1$, $1.5 \cdot \tfrac14 + 2 \cdot \tfrac14 = 0.875$ olur. Böylece $L = 4.625$ ve $U = 7.375$: iki toplam da değişti, her biri $0.125$ kadar. İntegral 6'dır.
3. Dört parçada $(m_k, M_k)$ çiftleri $(\tfrac14, 1)$, $(0, \tfrac14)$, $(0, \tfrac14)$ ve $(\tfrac14, 1)$'dir ve her genişlik $\tfrac12$'dir. Böylece $L = \tfrac12 \cdot \tfrac12 = \tfrac14$ ve $U = \tfrac12 \cdot \tfrac52 = \tfrac54$.
:::

::: solution exr:ri-integral-x
1. $[0, b]$ aralığını $n$ eşit parçaya bölünce, artan $x$ fonksiyonu için $L_n = \frac bn \sum_{k=0}^{n-1} \frac{kb}{n} = \frac{b^2 (n - 1)}{2n}$ ve $U_n = \frac{b^2(n + 1)}{2n}$ olur. $b^2/n$ farkı 0'a yakınsar ve iki toplam da $b^2/2$'ye yakınsar. $x^2$ için @ex:ri-squares içindeki toplamlar $b^3$ çarpanını alır: $L_n = b^3 \frac{(n - 1)(2n - 1)}{6n^2}$ ve $U_n = b^3 \frac{(n + 1)(2n + 1)}{6n^2}$; fark $b^3/n$, limit $b^3/3$'tür.
2. $[-c, 0]$ üzerinde $x^2$ fonksiyonu azalır ve $n$ eşit parça için alt toplamı $\frac cn \sum_{k=0}^{n-1} (\frac{kc}{n})^2$'dir; bu, $x^2$'nin $[0, c]$ üzerindeki alt toplamıdır. Üst toplamlar da aynı biçimde birbirine eşittir. Böylece integral $c^3/3$'tür. $x$ fonksiyonu $[-c, 0]$ üzerinde artar ve $L_n = \frac cn \sum_{k=1}^{n} (-\frac{kc}{n}) = -\frac{c^2(n + 1)}{2n}$, $U_n = -\frac{c^2(n - 1)}{2n}$ olur, bu yüzden integral $-c^2/2$'dir.
3. Her gerçek $a$ için $\int_0^a x^2 \, dx = a^3/3$: $a > 0$ için madde 1'den, $a = 0$ için kabulden, $a < 0$ için ise $\int_0^a x^2 \, dx = -\int_a^0 x^2 \, dx = -|a|^3/3 = a^3/3$ olduğundan. Aynı biçimde $\int_0^a x \, dx = a^2/2$. @eq:ri-additivity-any-order gereğince $\int_a^b = \int_a^0 + \int_0^b = \int_0^b - \int_0^a$ olur ve bu, iki formülü de verir.
:::

::: solution exr:ri-bounds
1. $[0, 1]$ üzerinde $1 \le 1 + x^3 \le 2$, bu yüzden $1 \le \sqrt{1 + x^3} \le \sqrt2$. Fonksiyon süreklidir, dolayısıyla integrallenebilirdir ve @eq:ri-integral-bounds sınırları verir. Fonksiyon artar, bu yüzden $\{0, \tfrac12, 1\}$ için alt toplam $\tfrac12 (1 + \sqrt{9/8}) \approx 1.0303$, üst toplam $\tfrac12 (\sqrt{9/8} + \sqrt2) \approx 1.2374$'tür. İntegral $[1.030, 1.238]$ aralığındadır.
2. $[0, 1]$ üzerinde $1 \le 1 + x \le 2$, bu yüzden $\tfrac12 x^2 \le \frac{x^2}{1 + x} \le x^2$. Sıralama kuralı ve @ex:ri-x-squared, $\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$ sonucunu verir.
:::

::: solution exr:ri-mean-values
1. $\int_0^3 x^2 \, dx = 9$, bu yüzden $\mu = 3$. $c^2 = 3$ denkleminin $[0, 3]$ içinde tek bir kökü vardır: $c = \sqrt3$.
2. $\int_0^2 (2x + 1) \, dx = 4 + 2 = 6$, bu yüzden $\mu = 3$ ve $2c + 1 = 3$ denkleminden $c = 1$ bulunur.
3. $\int_{-1}^2 x^2 \, dx = \frac{8 + 1}{3} = 3$, bu yüzden $\mu = 1$ ve $c^2 = 1$ denkleminden $c = -1$ ve $c = 1$ bulunur; ikisi de $[-1, 2]$ içindedir.
:::

::: solution exr:ri-change-one-point
$h = g - f$ olsun. $h$, $p_1, \dots, p_m$ noktaları dışında 0'dır ve $B$, $|h|$ için bir sınırdır. $\eta > 0$ olsun ve $P$, $\operatorname{mesh}(P) < \eta$ olan bir bölüntü olsun. Her $p_j$ en fazla iki parçada bulunur, bu yüzden bu noktalardan birini içeren parça sayısı en fazla $2m$'dir. Diğer parçalarda $h = 0$ olduğundan $m_k = M_k = 0$ olur. Sayısı en fazla $2m$ olan bu parçaların her birinde $-B \le m_k \le M_k \le B$. Dolayısıyla $U(h, P) \le 2mB\eta$ ve $L(h, P) \ge -2mB\eta$. @thm:riemann-criterion gereğince $h$ integrallenebilirdir ve integrali her $\eta > 0$ için $[-2mB\eta, 2mB\eta]$ aralığındadır, yani 0'dır. Doğrusallık gereğince $g = f + h$ integrallenebilirdir ve $\int g = \int f + 0$.
:::

::: solution exr:ri-step-functions
$[x_{k-1}, x_k]$ parçasında $s$ fonksiyonu, $c_k$ sabitinden en fazla iki uçta farklıdır. @ex:ri-constant gereğince sabit fonksiyon integrallenebilirdir ve integrali $c_k (x_k - x_{k-1})$'dir; bu yüzden @exr:ri-change-one-point gereğince $s$ de bu parçada aynı integralle integrallenebilirdir. Toplamsallık (@thm:integral-properties içindeki madde 2) $n - 1$ kez uygulanınca $s$'nin $[a, b]$ üzerinde integrallenebilir olduğunu ve integralinin parçalar üzerindeki integrallerin toplamı olduğunu verir.
:::

::: solution exr:ri-abs-integral
1. @thm:integral-properties içindeki madde 4 gereğince $|f|$ integrallenebilirdir. $-|f| \le f \le |f|$ olduğundan sıralama kuralı ve doğrusallık $-\int |f| \le \int f \le \int |f|$ sonucunu verir, yani $|\int f| \le \int |f|$.
2. $|f| \le B$ olduğundan sıralama kuralı ve @ex:ri-constant gereğince $\int |f| \le B(b - a)$. Madde 1 ile birleştirin.
3. Her noktada $|2D - 1| = 1$ olur, yani sabittir ve integrallenebilirdir. $2D - 1$ integrallenebilir olsaydı, doğrusallık gereğince $D = \frac12 \big( (2D - 1) + 1 \big)$ de integrallenebilir olurdu; bu, @prop:ri-dirichlet ile çelişir.
:::

::: solution exr:ri-odd-even
1. Toplamsallık gereğince $f$, $[0, c]$ ve $[-c, 0]$ üzerinde integrallenebilirdir. $S_n$, $f$'nin $[0, c]$ üzerindeki $n$ eşit parçalı ve etiketleri $t_k = kc/n$ sağ uçlar olan Riemann toplamı olsun. $[-c, 0]$ aralığının, $-kc/n$ noktalı ayna bölüntüsünün her parçada bir tane olan etiketleri $-t_k$'dir ve Riemann toplamı $\sum f(-t_k) \frac cn = -S_n$'dir. İki incelik de 0'a yakınsar, bu yüzden @cor:ri-riemann-sequence gereğince $\int_{-c}^0 f = \lim (-S_n) = -\int_0^c f$. Toplamsallık $\int_{-c}^c f = 0$ sonucunu verir.
2. Aynı biçimde ayna toplam $S_n$'dir, bu yüzden $\int_{-c}^0 f = \int_0^c f$ ve toplam $2 \int_0^c f$ olur.
3. $x^5 - 3x^3$ polinomu tek fonksiyondur ve süreklidir, bu yüzden integrali 0'dır. $x^2$ fonksiyonu çifttir, bu yüzden integrali $2 \cdot \tfrac83 = \tfrac{16}{3}$'tür. Cevap $\tfrac{16}{3}$'tür.
:::

::: solution exr:ri-sums-compute
1. $n = 10$ için: $L = 0.2025$ ve $U = 0.3025$. $n = 100$ için: $L = 0.245025$ ve $U = 0.255025$. $n = 1000$ için: $L = 0.24950025$ ve $U = 0.25050025$.
2. $L_n = \frac1n \sum_{k=0}^{n-1} \frac{k^3}{n^3} = \frac{1}{n^4} \Big( \frac{(n - 1)n}{2} \Big)^2 = \frac{(n - 1)^2}{4n^2}$ ve aynı biçimde $U_n = \frac{(n + 1)^2}{4n^2}$.
3. $U_n - L_n = \frac{(n + 1)^2 - (n - 1)^2}{4n^2} = \frac1n$ ve iki toplam da $\tfrac14$'e yakınsar. @cor:ri-sequence-of-partitions gereğince integral $\tfrac14$'tür. $n > 10^6$ olduğunda fark $10^{-6}$'nın altındadır, bu yüzden en küçük $n$, $1000001$'dir.
4. Orta nokta toplamları $0.24875$, $0.2499875$ ve $0.249999875$'tir. Verilen formülle orta nokta toplamı $\frac{1}{n^4} \cdot \frac{n^2(2n^2 - 1)}{8} = \frac14 - \frac{1}{8n^2}$ olur, bu yüzden hata $\frac{1}{8n^2}$'dir.
:::

::: solution exr:ri-positive
1. Bir $x_0$ için $f(x_0) > 0$ ise @prop:ri-positive-integral gereğince $\int_a^b f > 0$ olur. Yani her yerde $f = 0$.
2. $f(\tfrac12) = 1$ ve başka her yerde $f(x) = 0$ olsun. @exr:ri-change-one-point gereğince $\int_0^1 f = 0$.
3. $g = f$ alın. O zaman $f^2$ süreklidir ve 0'a eşit ya da 0'dan büyüktür, ayrıca $\int f^2 = 0$. Bu yüzden madde 1'den $f^2 = 0$ ve $f = 0$ bulunur.
:::

::: solution exr:ri-limits-of-sums
1. $\sum_{k=1}^{n} \frac{k}{n^2} = \frac1n \sum_{k=1}^{n} \frac kn$, yani $x$ fonksiyonunun $[0, 1]$ üzerindeki bir Riemann toplamıdır. Limit $\tfrac12$'dir.
2. $\frac{(n + k)^2}{n^3} = \frac1n \big( 1 + \frac kn \big)^2$, yani $x^2$ fonksiyonunun $[1, 2]$ üzerinde $n$ eşit parçalı ve etiketleri sağ uçlar olan bir Riemann toplamıdır. Limit $\int_1^2 x^2 \, dx = \frac{8 - 1}{3} = \frac73$'tür.
3. $\frac{k(n - k)}{n^3} = \frac1n \cdot \frac kn \big( 1 - \frac kn \big)$, yani $x - x^2$ fonksiyonunun $[0, 1]$ üzerindeki bir Riemann toplamıdır. Limit $\tfrac12 - \tfrac13 = \tfrac16$'dır.
:::

::: solution exr:ri-product
Bir parçadaki $x, y$ için şu olur:
$$ f(x) g(x) - f(y) g(y) = f(x) \big( g(x) - g(y) \big) + g(y) \big( f(x) - f(y) \big) , $$
bu yüzden $|f(x) g(x) - f(y) g(y)| \le B |g(x) - g(y)| + B |f(x) - f(y)|$ olur. @lem:ri-oscillation gereğince $fg$'nin her parçadaki farkı, en fazla $g$'nin farkının $B$ katı ile $f$'nin farkının $B$ katının toplamıdır. $\Delta x_k$ ile çarpıp toplayın:
$$ U(fg, P) - L(fg, P) \le B \big( U(g, P) - L(g, P) \big) + B \big( U(f, P) - L(f, P) \big) . $$
$\varepsilon > 0$ verildiğinde, $B > 0$ olmak üzere iki farkı da $\varepsilon/(2B)$'den küçük yapan bir ortak inceltme $P$ alın. O zaman $fg$'nin farkı $\varepsilon$'dan küçüktür ve @thm:riemann-criterion uygulanır.
:::

::: solution exr:ri-thomae
Bir bölüntünün her parçası, $T = 0$ olan irrasyonel noktalar içerir, bu yüzden her $P$ için $L(T, P) = 0$. $\varepsilon > 0$ olsun. $[0, 1]$ içinde $T(x) \ge \varepsilon/2$ olan noktalar, $q \le 2/\varepsilon$ olan $p/q$ kesirleridir ve bu küme sonludur; $m$ bu kümenin eleman sayısı olsun. $\operatorname{mesh}(P) < \varepsilon/(8m)$ olan bir bölüntü $P$ alın. En fazla $2m$ parça bu noktalardan birini içerir ve bunlarda $M_k \le 1$; terimlerinin toplamı en fazla $2m \cdot \varepsilon/(8m) = \varepsilon/4$'tür. Diğer parçalarda $M_k \le \varepsilon/2$ olur ve terimlerinin toplamı en fazla $\varepsilon/2$'dir. Böylece $U(T, P) < \varepsilon$. @thm:riemann-criterion gereğince $T$ integrallenebilirdir ve integrali her $\varepsilon > 0$ için $[0, \varepsilon)$ aralığındadır, yani 0'dır.
:::

::: hint exr:ri-finitely-many-discontinuities
$|f| \le B$ olsun ve $f$, $(a, b]$ üzerinde sürekli olsun. $\varepsilon > 0$ verildiğinde, $0 < \eta < b - a$ ve $2B\eta < \varepsilon/2$ olan bir $\eta$ alın. $[a + \eta, b]$ üzerinde fonksiyon süreklidir, dolayısıyla integrallenebilirdir ve $[a + \eta, b]$ aralığının, farkı $\varepsilon/2$'den küçük olan bir bölüntüsü vardır. $a$ noktasını ekleyin: $[a, a + \eta]$ parçası farka en fazla $2B\eta$ ekler. $b$'deki bir süreksizlik için akıl yürütme aynıdır. Genel durumda $[a, b]$ aralığını süreksizliklerin arasındaki noktalardan ayırın; böylece her parçanın süreksizlikleri yalnızca uçlarında olur. Sonra toplamsallığı kullanın.
:::

::: hint exr:ri-darboux-mesh
Madde 1 için $U(f, P_0) < U(f) + \varepsilon/2$ olan bir $P_0$ seçin ve @thm:riemann-sums-converge ispatındaki $U(f, P)$ ile $U(f, P \cup P_0)$ karşılaştırmasını yineleyin: $\operatorname{mesh}(P) < \delta$ için bu, $U(f, P) < U(f, P_0) + 2NB\delta$ verir. Madde 2 için: $P_n$'nin inceliği 0'a yakınsar, bu yüzden madde 1'den $U(f, P_n) \to U(f)$ ve $L(f, P_n) \to L(f)$ olur; fark da $U(f) - L(f)$'ye yakınsar.
:::

::: solution exr:ri-cauchy-schwarz
1. @exr:ri-product gereğince $f^2$, $fg$ ve $g^2$ fonksiyonları integrallenebilirdir. Her gerçek $t$ için $(f + tg)^2 \ge 0$ olur, bu yüzden şu sağlanır:
$$ 0 \le \int_a^b (f + tg)^2 = \int_a^b f^2 + 2t \int_a^b fg + t^2 \int_a^b g^2 . $$
$\int g^2 > 0$ ise $t$'ye göre bu ikinci dereceden polinomun iki farklı gerçek kökü yoktur, bu yüzden diskriminantı en fazla 0'dır: $4 (\int fg)^2 - 4 \int f^2 \int g^2 \le 0$. $\int g^2 = 0$ ise $\int f^2 + 2t \int fg$ ifadesi bütün $t$ için en az 0'dır; bu, $\int fg = 0$ olmasını zorunlu kılar ve eşitsizlik geçerlidir.
2. $[0, 1]$ üzerinde $g = 1$ alın; $\int_0^1 g^2 = 1$.
:::
