---
title: Çözümler
source: content/N1-calculus/11-fundamental-theorem-calculus/solutions.md
source_hash: "ae8ed12d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ftc-integral-function
1. Doğrusallıkla, $F(x) = 2 \int_0^x t \, dt + \int_0^x 1 \, dt = x^2 + x$.
2. $x \le 1$ için $F(x) = x$. $x > 1$ için $F(x) = 1 + 3(x - 1) = 3x - 2$. Sınır $|f| \le 3$'tür ve $B = 3$ en küçük sınırdır, çünkü $F$'nin $[1, 2]$ üzerindeki eğimi 3'tür.
3. Hayır. Dirichlet fonksiyonu $x > 0$ için $[0, x]$ üzerinde integrallenebilir değildir (@prop:ri-dirichlet), bu yüzden $\int_0^x D$ ifadesinin bir anlamı yoktur. Sınırlı bir fonksiyonun integral fonksiyonu olmayabilir.
:::

::: answer chk:ftc-first
1. @cor:ftc-continuous ile $F'(x) = (1 + x^2)^5$.
2. $G(x) = -\int_3^x \frac{dt}{1 + t^4}$, bu yüzden $G'(x) = -\frac{1}{1 + x^4}$.
3. $F(x) = |x| - 1$. Her $x \ne 0$ noktasında türevlenebilirdir; $x < 0$ için $F'(x) = -1$, $x > 0$ için $F'(x) = 1$ olur ve $\pm 1$ noktalarında tek yönlüdür. 0 noktasında sol türev $-1$, sağ türev $1$'dir, bu yüzden $F'(0)$ yoktur. $f$ fonksiyonu, birinci biçimin istediği gibi her $x \ne 0$ noktasında süreklidir.
:::

::: answer chk:ftc-second
1. $\big[ x^3 - 2x^2 + x \big]_0^2 = 8 - 8 + 2 = 2$ ve $\big[ 2 \sqrt x \big]_1^9 = 6 - 2 = 4$.
2. $\mathbb{R}$ üzerindeki ters türevler @prop:antiderivatives-differ-by-constant gereğince $x^2 + C$ biçimindedir. $1 + C = 5$ koşulu $x^2 + 4$ verir.
3. $x^{-1/3}$ fonksiyonu 0'da tanımlı değildir ve 0 civarında sınırsızdır, bu yüzden $[-1, 1]$ üzerinde integrallenebilir değildir. $\tfrac32 x^{2/3}$ fonksiyonu 0'da türevlenebilir değildir, çünkü fark bölümü $\tfrac32 h^{-1/3}$ sınırsızdır. Bölüm 12, integrale has olmayan integral olarak bir anlam verir.
:::

::: answer chk:ftc-parts
1. $f(x) = x$ ve $g(x) = -(1 - x)^4/4$ alın. O zaman $\int_0^1 x (1 - x)^3 \, dx = \big[ -\tfrac14 x (1 - x)^4 \big]_0^1 + \tfrac14 \int_0^1 (1 - x)^4 \, dx = \tfrac14 \cdot \tfrac15 = \tfrac{1}{20}$.
2. $I_4 = \tfrac89 \, I_3 = \tfrac89 \cdot \tfrac{16}{35} = \tfrac{128}{315}$.
3. $[fg]_a^b = f(b) g(b) - f(a) g(a)$ terimi 0'dır.
:::

::: answer chk:ftc-substitution
1. $g(x) = 1 + x^3$ ve $f(u) = u^4/3$ ile: $\int_1^2 \frac{u^4}{3} \, du = \frac{32 - 1}{15} = \frac{31}{15}$.
2. $c = 2$, $d = 1$ ile: $\frac12 \int_1^3 u^5 \, du = \frac{729 - 1}{12} = \frac{182}{3}$.
3. $[-c, c]$ üzerinde $g(x) = -x$ ile @thm:substitution şunu verir: $\int_{-c}^{c} f(-x) \cdot (-1) \, dx = \int_{c}^{-c} f(u) \, du = -\int_{-c}^{c} f$. $-f(-x) = f(x)$ olduğundan sol taraf $\int_{-c}^c f(x) \, dx$'tir. Yani integral kendi negatifine eşittir ve 0'dır.
:::

::: answer chk:ftc-logarithm
1. $\ell(12) = \ell(2^2 \cdot 3) = 2 \ell(2) + \ell(3)$ ve $\ell(\tfrac89) = 3 \ell(2) - 2 \ell(3)$.
2. Zincir kuralıyla $\frac{2x}{x^2 + 1}$.
3. $\ell(4) = 2 \ell(2)$ ve $n = 1000$ satırı $1.385794 < \ell(4) < 1.386794$ verir; bu, uzunluğu $0.001$ olan bir aralıktır.
:::

## Alıştırmalar

::: solution exr:ftc-antiderivatives
1. $\big[ \tfrac{x^3}{3} + x \big]_{-1}^{2} = \tfrac{14}{3} - \big( -\tfrac43 \big) = 6$.
2. $\big[ \tfrac{(x - 2)^3}{3} \big]_0^4 = \tfrac83 + \tfrac83 = \tfrac{16}{3}$.
3. $\big[ \tfrac34 x^{4/3} \big]_1^8 = \tfrac34 (16 - 1) = \tfrac{45}{4}$.
4. $\big[ 2 \sqrt x + \tfrac{x^2}{2} \big]_1^4 = (4 + 8) - \big( 2 + \tfrac12 \big) = \tfrac{19}{2}$.
5. $\int_1^2 (1 - x^{-2}) \, dx = \big[ x + \tfrac1x \big]_1^2 = \tfrac52 - 2 = \tfrac12$.
6. $G(x) = x^3 - 2x + C$ ve $1 - 2 + C = 4$, bu yüzden $G(x) = x^3 - 2x + 5$.
:::

::: solution exr:ftc-derivatives-of-integrals
1. $\sqrt{1 + x^4}$.
2. $-\frac{x^3}{1 + x^2}$.
3. Zincir kuralıyla $\frac{3x^2}{1 + x^6}$.
4. $F(u) = \int_0^u \sqrt{1 + t^2} \, dt$ olsun. Fonksiyon $F(x) - F(-x)$'tir ve türevi $\sqrt{1 + x^2} + \sqrt{1 + x^2} = 2 \sqrt{1 + x^2}$'dir.
:::

::: solution exr:ftc-parts-practice
1. $g(x) = -(1 - x)^3/3$ ile: sınır terimi 0 olduğundan $\int_0^1 x^2 (1 - x)^2 = \tfrac23 \int_0^1 x (1 - x)^3$. @chk:ftc-parts gereğince bu $\tfrac23 \cdot \tfrac1{20} = \tfrac1{30}$'dur. Açarak: $\int_0^1 (x^2 - 2x^3 + x^4) = \tfrac13 - \tfrac12 + \tfrac15 = \tfrac1{30}$.
2. $f(x) = x$ ve $g(x) = -\tfrac23 (1 - x)^{3/2}$ ile: $\big[ -\tfrac23 x (1 - x)^{3/2} \big]_0^1 + \tfrac23 \int_0^1 (1 - x)^{3/2} \, dx = \tfrac23 \cdot \tfrac25 = \tfrac{4}{15}$. $g$ fonksiyonunun 1'deki sol türevi $\sqrt{1 - x} = 0$'dır, bu yüzden kural $[0, 1]$ üzerinde geçerlidir.
3. $f(x) = x$ ve $g(x) = (x - 1)^6/6$ ile: $\big[ \tfrac{x (x - 1)^6}{6} \big]_1^2 - \int_1^2 \tfrac{(x - 1)^6}{6} \, dx = \tfrac13 - \tfrac1{42} = \tfrac{13}{42}$.
4. İki kez kısmi integrasyon uygulayın: $\int_a^b f g'' = [f g']_a^b - \int_a^b f' g'$ ve $\int_a^b f' g' = [f' g]_a^b - \int_a^b f'' g$.
:::

::: solution exr:ftc-substitution-practice
1. $u = x^2 + 1$: $\frac12 \int_1^5 u^{-2} \, du = \frac12 \big( 1 - \frac15 \big) = \frac25$.
2. $u = 3x + 1$: $\frac13 \int_1^4 \sqrt u \, du = \frac13 \cdot \frac23 (8 - 1) = \frac{14}{9}$.
3. $u = 1 + \sqrt x$ ve $u' = \frac{1}{2 \sqrt x}$ ile: $2 \int_2^3 u^{-2} \, du = 2 \big( \frac12 - \frac13 \big) = \frac13$.
4. İntegrand tek fonksiyondur, bu yüzden integral @chk:ftc-substitution gereğince 0'dır.
:::

::: solution exr:ftc-variable-limits
1. $F(u) = \int_0^u f$ olsun; $\mathbb{R}$ üzerinde $F' = f$'dir. O zaman $G(x) = F(x^2) - F(x)$ ve zincir kuralı $G'(x) = 2x f(x^2) - f(x)$ verir.
2. $G(x) = \frac{x^4 - x^2}{2}$, bu yüzden $G'(x) = 2x^3 - x = 2x \cdot x^2 - x$.
3. $H'(x) = \frac{2}{1 + 4x^2} - \frac{1}{1 + x^2} = \frac{1 - 2x^2}{(1 + 4x^2)(1 + x^2)}$. Bu ifade $x < 1/\sqrt2$ için pozitif, $x > 1/\sqrt2$ için negatiftir; bu yüzden $H$ önce artar sonra azalır ve en büyük değerini $1/\sqrt2$ noktasında alır (@prop:derivative-sign-monotone). $[x, 2x]$ üzerinde integrand en fazla $\frac{1}{1 + x^2}$'dir ve aralığın uzunluğu $x$'tir.
:::

::: solution exr:ftc-jumps
1. $\varepsilon > 0$ olsun ve $c < t < c + \delta$ için $|f(t) - f(c^+)| < \varepsilon$ olacak biçimde $\delta > 0$ alın. $0 < h < \delta$ için, @eq:ftc-quotient eşitliğindeki gibi,
$$ \frac{F(c + h) - F(c)}{h} - f(c^+) = \frac1h \int_c^{c + h} \big( f(t) - f(c^+) \big) \, dt . $$
İntegrandın $t = c$ noktasındaki değeri integrali değiştirmez (@exr:ri-change-one-point), bu yüzden sağ taraf mutlak değerce en fazla $\varepsilon$'dur. Sol türev için aynı akıl yürütme $h < 0$ ile yapılır.
2. Bir fonksiyon, bir iç noktada ancak ve ancak iki tek yönlü türevi de varsa ve eşitse türevlenebilirdir. @fig:ftc-chain içinde bunlar $1.5$ ve $0.5$'tir. @ex:ftc-one-point içinde $f$'nin 0'daki iki tek yönlü limiti de 0'dır, bu yüzden $f(0) = 1$ olduğu halde $F'(0) = 0$'dır.
:::

::: solution exr:ftc-needs-integrable
1. $\big| G(h)/h \big| = |h \sin(1/h^2)| \le |h|$, bu yüzden $G'(0) = 0$. $x \ne 0$ için $G'(x) = 2x \sin(1/x^2) - \frac2x \cos(1/x^2)$.
2. $x_n = 1/\sqrt{2\pi n}$ noktasında $\sin(1/x_n^2) = 0$ ve $\cos(1/x_n^2) = 1$, bu yüzden $G'(x_n) = -2 \sqrt{2\pi n}$ olur ve bu sınırsızdır.
3. Sınırsız bir fonksiyon integrallenebilir değildir, bu yüzden @thm:ftc-second teoreminin varsayımı sağlanmaz. @eq:ftc-second eşitliğinin sol tarafının bir anlamı yoktur.
4. Sürekli bir $f$ integrallenebilirdir (@thm:continuous-integrable), bu yüzden @thm:ftc-second, $G$ için geçerlidir.
:::

::: solution exr:ftc-beta
1. $f(x) = (1 - x)^n$ ve $g(x) = \frac{x^{m+1}}{m + 1}$ alın. Sınır terimi iki uçta da 0'dır ve $f'(x) = -n (1 - x)^{n-1}$.
2. Madde 1'i $n$ kez uygulayın: $B(m, n) = \frac{n (n - 1) \cdots 1}{(m + 1)(m + 2) \cdots (m + n)} B(m + n, 0) = \frac{n! \, m!}{(m + n)!} \cdot \frac{1}{m + n + 1}$.
3. $B(1, 4) = \frac{1 \cdot 24}{720} = \frac1{30}$ ve $B(1, 3) = \frac{6}{120} = \frac1{20}$.
:::

::: solution exr:ftc-wallis-integrals
1. $n = 0$ için iki taraf da 1'dir. Formülün $n$ ve $n - 1$ için oranı $\frac{4 n^2}{(2n)(2n + 1)} = \frac{2n}{2n + 1}$'dir; bu, $(2n + 1) I_n = 2n I_{n-1}$ içindeki çarpandır.
2. $(1 - x^2)^n = \sum_{k=0}^{n} \binom{n}{k} (-1)^k x^{2k}$ ve $\int_0^1 x^{2k} \, dx = \frac{1}{2k + 1}$.
3. $[0, 1]$ üzerinde $0 \le 1 - x^2 \le 1$, bu yüzden $(1 - x^2)^n \le (1 - x^2)^{n-1}$ ve sıralama özelliği $I_n \le I_{n-1}$ verir. Ayrıca $(1 - x^2)^n \ge (1 - x)^n$ ve $\int_0^1 (1 - x)^n \, dx = \frac{1}{n + 1}$.
:::

::: solution exr:ftc-functional-equation
$F(x) = \int_0^x f$ olsun. O zaman $F(0) = 0$, bu yüzden $f(0) = 0$. $x > 0$ için $(0, x]$ üzerinde $f > 0$'dır, bu yüzden $F(x) > 0$ (@prop:ri-positive-integral). O zaman $(0, \infty)$ üzerinde $f = \sqrt{2F}$ olur ve $F' = f$ (@cor:ftc-continuous) ile zincir kuralı, $f$'nin orada türevlenebilir olduğunu gösterir. $f^2 = 2F$ eşitliğinin türevini alın: $2 f f' = 2 f$, bu yüzden $(0, \infty)$ üzerinde $f' = 1$. @prop:zero-derivative-constant gereğince $f(x) - x$, $(0, \infty)$ üzerinde sabittir ve 0'daki süreklilik sabitin $f(0) = 0$ olduğunu verir. Yani $f(x) = x$ ve bu fonksiyon denklemi sağlar.
:::

::: solution exr:ftc-log-rules
1. $r = p/q$ ve $q \ge 1$ olsun. @prop:ftc-log-properties gereğince $q \, \ell(x^{p/q}) = \ell\big( (x^{p/q})^q \big) = \ell(x^p) = p \, \ell(x)$.
2. $x > 1$ için $[1, x]$ üzerinde $\frac1x \le \frac1t \le 1$, bu yüzden $\frac{x - 1}{x} \le \ell(x) \le x - 1$. $0 < x < 1$ için $[x, 1]$ üzerinde $1 \le \frac1t \le \frac1x$, bu yüzden $1 - x \le -\ell(x) \le \frac{1 - x}{x}$; bu, aynı sınır çiftidir. $1 - 1/t$ ve $1/t - 1/x$ fonksiyonları süreklidir, özdeş olarak 0 değildir ve aralıkta tek işaretlidir, bu yüzden eşitsizlikler $x \ne 1$ için kesindir (@prop:ri-positive-integral).
3. $x > 1$ için $0 < \ell(x) = 2 \ell(\sqrt x) \le 2 (\sqrt x - 1) < 2 \sqrt x$, bu yüzden $0 < \ell(x)/x < 2/\sqrt x \to 0$.
4. Madde 2'yi $x^{1/n}$ için uygulayın ve $\ell(x^{1/n}) = \ell(x)/n$ eşitliğini kullanın. $x = 2$ ve $n = 10$ için sınırlar $0.669670$ ve $0.717735$'tir.
:::

::: solution exr:ftc-log-two
1. Fark $\frac{1}{2n}$'dir, bu yüzden $n > 500000$ gerekir.
2. $H_m = 1 + \frac12 + \dots + \frac1m$ olsun. Sağ taraf $H_{2n} - 2 \big( \frac12 + \frac14 + \dots + \frac1{2n} \big) = H_{2n} - H_n$'dir ve bu sol taraftır.
3. $S_m$, serinin kısmi toplamları olsun. Madde 2 gereğince $S_{2n}$ alt toplamdır, bu yüzden @cor:ri-sequence-of-partitions ile $S_{2n} \to \ell(2)$. Ayrıca $S_{2n+1} = S_{2n} + \frac{1}{2n + 1} \to \ell(2)$. Yani $S_m \to \ell(2)$.
:::

::: solution exr:ftc-mean-value-link
1. İntegral fonksiyonu $F$, $[a, b]$ üzerinde süreklidir ve $F' = f$ ile türevlenebilirdir (@cor:ftc-continuous). Ortalama değer teoremi, $F(b) - F(a) = f(c)(b - a)$ olacak biçimde bir $c \in (a, b)$ verir ve $F(b) - F(a) = \int_a^b f$'dir.
2. @thm:ftc-second gereğince $G(b) - G(a) = \int_a^b G'$ ve @prop:mean-value-integral, $\int_a^b G' = G'(c)(b - a)$ olacak biçimde bir $c \in [a, b]$ verir. Bu, türevi sürekli olan fonksiyonlar için ortalama değer teoremini, $c$ kapalı aralıkta olacak biçimde ispatlar.
:::

::: solution exr:ftc-log-characterization
1. $h(1) = h(1 \cdot 1) = 2 h(1)$.
2. $x > 0$ ve $x + k > 0$ için $h(x + k) = h\big( x (1 + k/x) \big) = h(x) + h(1 + k/x)$. Yani $k \to 0$ iken şunu elde ederiz:
$$ \frac{h(x + k) - h(x)}{k} = \frac1x \cdot \frac{h(1 + k/x) - h(1)}{k/x} \to \frac{h'(1)}{x} $$
Burada $k$, $x + k > 0$ kalarak 0'a yakınsar.
3. $h - h'(1) \ell$ fonksiyonunun $(0, \infty)$ üzerinde türevi 0'dır ve 1'deki değeri 0'dır. @prop:zero-derivative-constant gereğince fonksiyon 0'dır.
:::

::: solution exr:ftc-riemann-lebesgue
1. $s = c_k$ olan $(x_{k-1}, x_k)$ parçasında $\big| \int_{x_{k-1}}^{x_k} c_k \sin(\lambda x) \, dx \big| = |c_k| \, \frac{|\cos(\lambda x_{k-1}) - \cos(\lambda x_k)|}{\lambda} \le \frac{2|c_k|}{\lambda}$. $x_k$ noktalarındaki değerler integrali değiştirmez. Yani $\big| \int_a^b s(x) \sin(\lambda x) \, dx \big| \le \frac{2}{\lambda} \sum_k |c_k| \to 0$.
2. $\varepsilon > 0$ olsun. @thm:riemann-criterion gereğince $\int_a^b f - L(f, P) < \varepsilon/2$ olan bir $P$ bölüntüsü vardır. Açık parçalarda $s = m_k$ olsun ve $s(x_k)$, komşu iki parçadaki değerlerin küçüğü olsun. O zaman $s \le f$ ve $\int_a^b s = L(f, P)$ (@exr:ri-step-functions). $f(x) \sin(\lambda x)$ çarpımı @exr:ri-product gereğince integrallenebilirdir. @exr:ri-abs-integral gereğince, yeterince büyük her $\lambda$ için şu eşitsizlik geçerlidir:
$$ \Big| \int_a^b f(x) \sin(\lambda x) \, dx \Big| \le \int_a^b (f - s) + \Big| \int_a^b s(x) \sin(\lambda x) \, dx \Big| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} $$
Buradaki son adım madde 1'den gelir.
:::

::: solution exr:ftc-young
1. $f$'nin grafiğinin altında, $[0, a]$ üzerinde kalan bölgenin alanı $\int_0^a f$'dir. Grafiğin solunda, düşey eksendeki $[0, b]$ üzerinde kalan bölgenin alanı $\int_0^b f^{-1}$'dir, çünkü $f^{-1}$'in grafiği, $f$'nin grafiğinin $y = x$ doğrusuna göre yansımasıdır. İki bölge birlikte $[0, a] \times [0, b]$ dikdörtgenini örter. $b = f(a)$ ise dikdörtgeni tam doldururlar, değilse biri dikdörtgenin dışına taşar.
2. Ters fonksiyon $f^{-1}$ süreklidir (Bölüm 6). $[0, a]$ üzerinde $g = f$ ile @thm:substitution ve sonra kısmi integrasyonla şunu elde ederiz:
$$ \int_0^{f(a)} f^{-1}(y) \, dy = \int_0^a f^{-1}\big( f(x) \big) f'(x) \, dx = \int_0^a x f'(x) \, dx = a f(a) - \int_0^a f . $$
3. $b > f(a)$ olsun. $y > f(a)$ için $f^{-1}(y) > a$, bu yüzden @prop:ri-positive-integral gereğince $\int_{f(a)}^{b} f^{-1} > a (b - f(a))$. Madde 2 ile $\int_0^a f + \int_0^b f^{-1} > a f(a) + a (b - f(a)) = ab$. $b < f(a)$ için $(b, f(a))$ üzerinde $f^{-1}(y) < a$, bu yüzden $\int_b^{f(a)} f^{-1} < a (f(a) - b)$ ve $\int_0^a f + \int_0^b f^{-1} = a f(a) - \int_b^{f(a)} f^{-1} > ab$.
4. $p \ge 2$ ise $[0, \infty)$ üzerinde sürekli türevi olan $f(x) = x^{p-1}$ alın. Tersi $y^{1/(p-1)} = y^{q-1}$'dir, çünkü $(p - 1)(q - 1) = 1$. O zaman $\int_0^a f = a^p/p$ ve $\int_0^b f^{-1} = b^q/q$. $1 < p < 2$ ise $q > 2$ olur ve aynı yöntem, $f(y) = y^{q-1}$ ile ve $a$ ile $b$'nin rolleri değiştirilerek sonucu verir.
:::

::: solution exr:ftc-taylor-integral
1. $n = 0$ için formül $f(x) = f(a) + \int_a^x f'$'tür; bu, @thm:ftc-second teoremidir. $n - 1$'den $n$'ye geçmek için $\frac{1}{(n-1)!} \int_a^x (x - t)^{n-1} f^{(n)}(t) \, dt$ kalanının integralini kısmi integrasyonla alın; $t$'ye göre $\frac{(x - t)^{n-1}}{(n-1)!}$'in ters türevi olarak $-\frac{(x - t)^n}{n!}$'i kullanın. Sınır terimi $\frac{f^{(n)}(a)}{n!} (x - a)^n$'dir ve yeni integral, $n$ için kalandır.
2. $x > a$ için $\big| \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt \big| \le \frac{M}{n!} \int_a^x (x - t)^n \, dt = \frac{M (x - a)^{n+1}}{(n + 1)!}$. $x < a$ durumu, yön kuralıyla aynıdır. Bu, Bölüm 9'daki kalanın Lagrange biçiminin verdiği sınırdır.
:::

::: solution exr:ftc-integral-inequality
1. $f(x) = \int_0^x f'$ ve $[0, x]$ üzerinde $g = 1$ ile Cauchy-Schwarz, $f(x)^2 \le x \int_0^x f'^2 \le x \int_0^1 f'^2$ verir.
2. Madde 1'deki eşitsizliğin $[0, 1]$ üzerinde integralini alın: $\int_0^1 f^2 \le \int_0^1 x \, dx \cdot \int_0^1 f'^2 = \frac12 \int_0^1 f'^2$.
3. $f(x) = x$ için: $\frac13 \le \frac12 \cdot 1$. $f(x) = 2x - x^2$ için: $\int_0^1 f^2 = \frac{8}{15}$ ve $\int_0^1 f'^2 = \int_0^1 4(1 - x)^2 = \frac43$, bu yüzden $\frac{8}{15} \le \frac23$.
:::

::: hint exr:ftc-volterra
1. Toplam uzunluk $\sum_{k \ge 1} 2^{k-1} 4^{-k} = \frac14 \sum_{k \ge 0} 2^{-k} = \frac12$'dir. $k$'inci adımdan sonra kalan her aralığın uzunluğu $2^{-k}$'nın altındadır, bu yüzden hiçbir aralık bütün adımlardan sağ çıkmaz.
2. Uzunluğu en fazla $\frac14$ olan çıkarılmış bir aralıkta $|k'(x)| = |2x \sin(1/x) - \cos(1/x)| \le 2 \cdot \frac18 + 1 < 3$. $\gamma$ noktasında $k(x - \alpha)$'nın türevi 0'dır ve bu, sabit kısımla uyuşur.
3. $|V(x) - V(c)|/|x - c| \le |x - c|$.
4. İçinde $C$'nin bir noktası bulunan bir parça, içinde çıkarılmış bir aralığın bir ucunu, örneğin $\alpha$'yı, içerir ve $k'(x - \alpha) = 2(x - \alpha) \sin \frac{1}{x - \alpha} - \cos \frac{1}{x - \alpha}$, $\alpha$'ya yakın noktalarda $-1$'e ve $1$'e yakın değerler alır.
5. $U - L \ge 1 \cdot \big( 1 - \frac12 \big)$.
:::
