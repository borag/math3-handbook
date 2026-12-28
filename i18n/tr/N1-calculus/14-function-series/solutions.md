---
title: Çözümler
source: content/N1-calculus/14-function-series/solutions.md
source_hash: "843c743c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fs-pointwise
1. $x = 0$ için her $f_n(0) = 0$ olur. $x > 0$ için $f_n(x) = 1 - \dfrac{1}{1 + nx}$ ve $1/(1 + nx) \le 1/(nx) \to 0$ olduğundan $f_n(x) \to 1$ olur. Limit 0'da 0, $x > 0$ için 1'dir. Limit 0'da sürekli değildir.
2. $x = 0$ için limit 1'dir. $x \ne 0$ için $0 < 1/(1 + nx^2) < 1/(nx^2) \to 0$ olduğundan limit 0'dır.
3. @fig:fs-moving-bump içindeki çadırları $2n^2$ yüksekliğiyle alın: $f_n$, $[0, 1/n]$ üzerinde tepe noktası $1/(2n)$'de $2n^2$ olan çadırdır ve $[1/n, 1]$ üzerinde $f_n = 0$ olur. O zaman $f_n(0) = 0$ olur ve $x > 0$ için $1/n \le x$ olur olmaz $f_n(x) = 0$ olur. Üçgenin alanı $\tfrac12 \cdot \tfrac1n \cdot 2n^2 = n$ olur.
:::

::: answer chk:fs-uniform
1. $x \in [0, 1]$ için $x - x^2 = \tfrac14 - (x - \tfrac12)^2 \in [0, \tfrac14]$ olur ve $\tfrac14$ değeri $x = \tfrac12$'de alınır. Yani $\lVert x - x^2 \rVert_{[0, 1]} = \tfrac14$ olur.
2. Evet. $x \ge 0$ için $x > 0$ olduğunda $0 \le \dfrac{x}{1 + nx} \le \dfrac{x}{nx} = \dfrac1n$ olur ve $x = 0$'da değer 0'dır. Yani $\lVert f_n \rVert_{[0, \infty)} \le 1/n \to 0$ olur.
3. $\mathbb{R}$ üzerinde hayır: $f_n(n) = 1$ olduğundan her $n$ için $\lVert f_n \rVert_{\mathbb{R}} \ge 1$ olur. $[-5, 5]$ üzerinde evet: $\lVert f_n \rVert_{[-5, 5]} = 5/n \to 0$ olur.
:::

::: answer chk:fs-continuity
1. Hayır. Fonksiyonlar $[0, 1]$ üzerinde süreklidir, bu yüzden @thm:uniform-limit-continuous gereğince düzgün limit süreklidir. Basamak fonksiyonu ise $\tfrac12$'de sürekli değildir.
2. Hayır. Noktasal limit $[0, 1)$ üzerinde 0, 1'de $\tfrac12$'dir. 1'de sürekli değildir, bu yüzden @cor:fs-jump-not-uniform gereğince yakınsaklık düzgün değildir.
3. $x/n$ fonksiyonları ve 0 limiti $[0, 1]$ üzerinde süreklidir ve $x \ge 0$ için $x/(n+1) \le x/n$ olduğundan dizi her noktada azalır. @prop:fs-dini düzgün yakınsaklığı verir. Doğrudan, $\lVert f_n \rVert_{[0, 1]} = 1/n$ olur ve bu değer $x = 1$'de alınır.
:::

::: answer chk:fs-integrals-derivatives
1. $x \in [0, \tfrac12]$ için
$$ 0 \le x - \frac{x}{1 + x^n} = \frac{x^{n+1}}{1 + x^n} \le x^{n+1} \le 2^{-n-1} , $$
olduğundan yakınsaklık düzgündür. @thm:uniform-limit-integral gereğince integraller $\int_0^{1/2} x\,dx = \tfrac18$ değerine yakınsar.
2. Evet, $\lVert x^n/n \rVert_{[0, 1]} = 1/n \to 0$. Türevler $f_n'(x) = x^{n-1}$ olur. Bunlar $[0, 1)$ üzerinde 0'a, $x = 1$'de 1'e yakınsar. Bu yüzden limit sürekli değildir ve $f_n'$ dizisinin yakınsaklığı düzgün değildir (@cor:fs-jump-not-uniform).
3. Bunu $f(c)$ değerini tanımlamak için kullanırız. Bu, $f(x) = f(c) + \int_c^x g$ ifadesinin başlangıcıdır. O olmadan türevler yükseklikler üzerinde bir denetim sağlamaz. $f_n = n$ sabitlerinin $f_n' = 0$ türevi vardır ve bu düzgün biçimde 0'a yakınsar, ama $(f_n)$ dizisinin hiçbir noktada limiti yoktur.
:::

::: answer chk:fs-m-test
1. Her $x \in \mathbb{R}$ için $0 < \dfrac{1}{k^2 + x^2} \le \dfrac{1}{k^2}$ olur ve $\sum 1/k^2$, @prop:p-series gereğince yakınsar. M-testi $\mathbb{R}$ üzerinde düzgün yakınsaklığı verir. Her terim süreklidir, bu yüzden toplam @cor:fs-termwise gereğince her $[a, b]$ üzerinde, dolayısıyla $\mathbb{R}$ üzerinde süreklidir.
2. $M_k = 1/k^2$ ile @eq:fs-m-tail, $\sum_{k > 10} 1/k^2$ sınırını verir. $\dfrac{1}{k^2} < \dfrac{1}{k - 1} - \dfrac1k$ olduğundan toplam teleskopik biçimde $\tfrac{1}{10}$'dan küçük olur. Yani her $x \in [-1, 1]$ için $|f(x) - s_{10}(x)| < 0.1$ olur.
3. $[-\tfrac12, \tfrac12]$ üzerinde evet: $|x^k/k| \le 2^{-k} = M_k$ ve $\sum 2^{-k}$ yakınsar. $[-1, 1]$ üzerinde hayır: mümkün olan en küçük $M_k$, $\sup_{[-1, 1]} |x^k/k| = 1/k$ değeridir ve $\sum 1/k$ ıraksar. Üstelik seri $x = 1$'de ıraksar.
:::

::: answer chk:fs-nowhere-differentiable
1. $T(\tfrac18) = s(\tfrac18) + \tfrac12 s(\tfrac14) + \tfrac14 s(\tfrac12) = \tfrac18 + \tfrac18 + \tfrac18 = \tfrac38$; $k \ge 3$ için $2^k/8$ bir tam sayı olduğundan diğer terimler 0'dır. Ayrıca $T(\tfrac34) = s(\tfrac34) + \tfrac12 s(\tfrac32) = \tfrac14 + \tfrac14 = \tfrac12$ olur.
2. $x = 0$ için $u_n = 0$ ve $v_n = 2^{-n}$ olur. $k < n$ için $s$ fonksiyonunun $[0, 2^{k-n}]$ üzerinde eğimi $+1$'dir, bu yüzden her işaret $+1$'dir ve $D_1 = 1$, $D_2 = 2$, $D_3 = 3$ olur. Doğrudan: $T(\tfrac12) = \tfrac12$, $T(\tfrac14) = \tfrac12$ ve $T(\tfrac18) = \tfrac38$ değerleri $D_1 = \tfrac12 / \tfrac12 = 1$, $D_2 = \tfrac12 / \tfrac14 = 2$ ve $D_3 = \tfrac38 / \tfrac18 = 3$ sonuçlarını verir.
3. Her $2^{-k}\cos(3^k \pi x)$ terimi süreklidir ve $|2^{-k}\cos(3^k \pi x)| \le 2^{-k} = M_k$ ile $\sum M_k = 2$ olur. @cor:fs-termwise gereğince toplam her $[a, b]$ üzerinde, dolayısıyla $\mathbb{R}$ üzerinde süreklidir.
:::

::: answer chk:fs-approximation
1. $n = 2$ için $f(0), f(\tfrac12), f(1)$ değerleri $\tfrac12, 0, \tfrac12$'dir ve $x = \tfrac12$'deki ağırlıklar $\tfrac14, \tfrac12, \tfrac14$'tür. Yani $B_2 f(\tfrac12) = \tfrac18 + 0 + \tfrac18 = \tfrac14$ olur. $n = 3$ için değerler $\tfrac12, \tfrac16, \tfrac16, \tfrac12$ ve ağırlıklar $\tfrac18, \tfrac38, \tfrac38, \tfrac18$'dir. Yani $B_3 f(\tfrac12) = \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} = \tfrac14$ olur.
2. 1\. tur $c = (\tfrac12 \cdot \tfrac12 + \tfrac12 \cdot 0, \tfrac12 \cdot 0 + \tfrac12 \cdot \tfrac12) = (\tfrac14, \tfrac14)$ verir. 2. tur $\tfrac12 \cdot \tfrac14 + \tfrac12 \cdot \tfrac14 = \tfrac14$ verir. Bu, madde 1'le uyuşur.
3. @eq:fs-moments içindeki ilk iki toplam gereğince $B_n f = 3 B_n 1 - 2 B_n x = 3 - 2x$ olur. Bernstein polinomları doğrusal fonksiyonları aynen verir.
:::

## Alıştırmalar

::: solution exr:fs-decide
1. Limit 0'dır ve $\lVert x^2/n \rVert_{[0, 2]} = 4/n \to 0$ olduğundan yakınsaklık düzgündür.
2. $[0, 1]$ üzerinde limit, $1/(1 + nx) \le 1/(nx)$ olduğundan $x = 0$'da 1, $x > 0$ için 0'dır. Limit sürekli değildir, bu yüzden yakınsaklık düzgün değildir (@cor:fs-jump-not-uniform); örneğin $f_n(1/n) = \tfrac12$ olur. $[1, 2]$ üzerinde limit 0'dır ve $0 < f_n(x) \le 1/(1 + n)$ olduğundan yakınsaklık düzgündür.
3. $f_n(x) = x^n(1 - x)$. $x = 1$'de değer 0'dır ve $0 \le x < 1$ için @prop:geometric-sequence-limit gereğince 0'a yakınsar. $f_n'(x) = x^{n-1}\big(n - (n+1)x\big)$ türevi $x = n/(n+1)$'den önce pozitif, sonra negatiftir, bu yüzden
$$ \lVert f_n \rVert_{[0, 1]} = f_n\Big(\frac{n}{n+1}\Big) = \Big(\frac{n}{n+1}\Big)^n \frac{1}{n+1} \le \frac{1}{n+1} , $$
olur ve yakınsaklık düzgündür.
4. Limit her noktada 0'dır, ama $f_n(n) = 1$ olduğundan $\lVert f_n \rVert_{\mathbb{R}} \ge 1$ olur ve yakınsaklık düzgün değildir.
:::

::: solution exr:fs-norms
1. $g(x) = x - x^3$ olsun. O zaman $g'(x) = 1 - 3x^2$ olur; bu, $[0, 1/\sqrt3)$ üzerinde pozitif, $(1/\sqrt3, 1]$ üzerinde negatiftir ve $[0, 1]$ üzerinde $g \ge 0$ olur. Yani maksimum $g(1/\sqrt 3) = \dfrac{1}{\sqrt3} - \dfrac{1}{3\sqrt3} = \dfrac{2}{3\sqrt3} = \dfrac{2\sqrt3}{9} \approx 0.385$ olur.
2. $0 < 1/(1 + x^2) \le 1$ ve 1 değeri $x = 0$'da alınır. Norm 1'dir.
3. $x \in [-1, 1]$ için $|x^2 - x| \le x^2 + |x| \le 2$ olur ve $x = -1$'deki değer 2'dir. Norm 2'dir.
:::

::: solution exr:fs-two-limits
1. Sabit $m$ için $n \to \infty$ iken $m/(m + n) \to 0$ olur, bu yüzden birinci ardışık limit 0'dır. Sabit $n$ için $m \to \infty$ iken $m/(m + n) = 1/(1 + n/m) \to 1$ olur, bu yüzden ikincisi 1'dir.
2. Her $f_n$, 0'da $f_n(0) = 0$ ile süreklidir, bu yüzden $\lim_{x \to 0^+} f_n(x) = 0$ olur ve birinci ardışık limit 0'dır. $x > 0$ için $n$ üzerinden limit 1'dir (@chk:fs-pointwise), bu yüzden ikinci ardışık limit 1'dir. $(0, 1]$ üzerinde yakınsaklık düzgün değildir. Bir $n$ için $\lVert f_n - 1 \rVert_{(0, 1]} < \tfrac12$ olsaydı, her $x \in (0, 1]$ için $f_n(x) > \tfrac12$ olurdu ve bu yüzden $\lim_{x \to 0^+} f_n(x) \ge \tfrac12$ olurdu; bu yanlıştır. Doğrudan, $f_n(1/n) = \tfrac12$.
:::

::: solution exr:fs-tent-heights
1. $G_n(0) = 0$. $x > 0$ için $1/n \le x$ olur olmaz $G_n(x) = 0$ olur. Yani $G_n$ her noktada 0'a yakınsar. Üçgenin alanı $\int_0^1 G_n = \tfrac12 \cdot \tfrac1n \cdot c_n = \dfrac{c_n}{2n}$ ve $\lVert G_n \rVert_{[0, 1]} = c_n$ olur.
2. İntegraller ancak ve ancak $c_n/n \to 0$ ise 0'a yakınsar. Yakınsama ancak ve ancak $c_n \to 0$ ise düzgündür. $c_n = \sqrt n$ için integraller $1/(2\sqrt n) \to 0$ olur, oysa $\lVert G_n \rVert = \sqrt n \to \infty$ olur. Yani limitin integrali, düzgün yakınsaklık olmadan da integrallerin limiti olabilir: @thm:uniform-limit-integral yeter koşul verir, gerek koşul vermez.
:::

::: solution exr:fs-m-test-apply
1. $[-1, 1]$ üzerinde $|x^k/k^3| \le 1/k^3 = M_k$ olur ve $\sum 1/k^3$ yakınsar (@prop:p-series). $k \ge 2$ için
$$ \frac12 \left( \frac{1}{(k-1)k} - \frac{1}{k(k+1)} \right) = \frac12 \cdot \frac{(k + 1) - (k - 1)}{(k-1)k(k+1)} = \frac{1}{k(k^2 - 1)} > \frac{1}{k^3} . $$
$k > n$ üzerindeki toplam teleskopiktir, bu yüzden $\sum_{k > n} 1/k^3 < \dfrac{1}{2n(n+1)} < \dfrac{1}{2n^2}$ olur ve @eq:fs-m-tail, $[-1, 1]$ üzerinde $|f(x) - s_n(x)| < 1/(2n^2)$ verir.
2. $|(x/2)^k| \le 2^{-k} = M_k$ ve $\sum_{k > n} 2^{-k} = 2^{-n}$ olur. Hata en fazla $2^{-n}$'dir.
3. $[-2, 2]$ üzerinde $\left| \dfrac{x^k}{k\,3^k} \right| \le \dfrac{2^k}{k\,3^k} \le \left(\tfrac23\right)^k = M_k$ olur ve @prop:ser-geometric gereğince $\sum_{k > n} (\tfrac23)^k = 2 (\tfrac23)^n$ olur. Hata en fazla $2(\tfrac23)^n$'dir.
:::

::: solution exr:fs-sum-product
1. $x \in D$ için $|(f_n + g_n)(x) - (f + g)(x)| \le |f_n(x) - f(x)| + |g_n(x) - g(x)|$ olur, bu yüzden @prop:fs-norm-rules, $\lVert (f_n + g_n) - (f + g) \rVert_D \le \lVert f_n - f \rVert_D + \lVert g_n - g \rVert_D \to 0$ verir.
2. $\lVert f_n - x \rVert_{\mathbb{R}} = 1/n$ olduğundan $f_n \to x$ yakınsaklığı düzgündür. Ama $f_n(x)g_n(x) - x^2 = 2x/n + 1/n^2$ olur ve bu, $x = n$'de $2 + 1/n^2$'dir. Yani her $n$ için $\lVert f_n g_n - x^2 \rVert_{\mathbb{R}} \ge 2$ olur.
3. $f_n g_n - fg = f_n(g_n - g) + (f_n - f) g$ yazın. $n \ge N$ için $\lVert f_n - f \rVert_D \le 1$ olacak bir $N$ vardır ve o zaman $|f_n(x)| \le \lVert f \rVert_D + 1$ olur. Böylece $n \ge N$ için
$$ \lVert f_n g_n - fg \rVert_D \le (\lVert f \rVert_D + 1)\,\lVert g_n - g \rVert_D + \lVert g \rVert_D\,\lVert f_n - f \rVert_D \to 0 . $$
:::

::: solution exr:fs-dini-apply
1. $f_n(x) = 1 - \dfrac{1}{1 + nx}$ ve $x \ge 0$ için $1 + nx \le 1 + (n+1)x$ olduğundan $f_n(x) \le f_{n+1}(x)$ olur. $[1, 2]$ üzerinde $f_n$ fonksiyonları ve 1 limiti süreklidir, aralık kapalı ve sınırlıdır ve dizi artandır, bu yüzden @prop:fs-dini düzgün yakınsaklığı verir.
2. $|f_n(x) - 1| = \dfrac{1}{1 + nx}$ ifadesi $x = 1$'de en büyüktür, bu yüzden $\lVert f_n - 1 \rVert_{[1, 2]} = \dfrac{1}{1 + n}$ olur.
3. $[0, 1]$ üzerindeki limit $x = 0$'da 0, $x > 0$ için 1'dir. Sürekli değildir, bu yüzden “$f$ süreklidir” varsayımı sağlanmaz. $[0, 1]$ üzerinde yakınsaklık düzgün değildir.
:::

::: solution exr:fs-sqrt-bound
1. $p_2(x) = x - x^2/8$ ifadesinden $p_2(x)^2 = x^2 - x^3/4 + x^4/64$ olur ve
$$ p_3(x) = p_2(x) + \tfrac12\big(x - p_2(x)^2\big) = \tfrac32 x - \tfrac58 x^2 + \tfrac18 x^3 - \tfrac{1}{128} x^4 . $$
Yani $p_3(1) = \tfrac{192 - 80 + 16 - 1}{128} = \tfrac{127}{128}$ olur.
2. @sec:fs-continuity gereğince $0 \le p_n(x) \le \sqrt x$ ve $\sqrt x - p_{n+1}(x) = (\sqrt x - p_n(x))\big(1 - \tfrac12(\sqrt x + p_n(x))\big)$ olur. $p_n(x) \ge 0$ olduğundan ikinci çarpan en fazla $1 - \tfrac{\sqrt x}{2}$'dir ve en az $1 - \sqrt x \ge 0$'dır. Yani $\sqrt x - p_{n+1}(x) \le (\sqrt x - p_n(x))(1 - \tfrac{\sqrt x}2)$ olur ve $\sqrt x - p_0(x) = \sqrt x$ başlangıcından tümevarım sınırı verir.
3. $g(y) = y(1 - y/2)^n$ olsun. O zaman $g'(y) = (1 - y/2)^{n-1}\big(1 - \tfrac{(n+1)y}{2}\big)$ olur; bu, $0 \le y < 2/(n+1)$ için pozitif, $2/(n+1) < y \le 1$ için negatiftir. Yani $[0, 1]$ üzerinde $g(y) \le g\big(2/(n+1)\big) = \dfrac{2}{n+1}\Big(\dfrac{n}{n+1}\Big)^n \le \dfrac{2}{n+1}$ olur. $y = \sqrt x$ ile madde 2, $0 \le \sqrt x - p_n(x) \le 2/(n+1)$ verir.
4. $t \in [-1, 1]$ için $x = t^2 \in [0, 1]$ alın. O zaman $\sqrt x = |t|$ olur, bu yüzden $\big| |t| - p_n(t^2) \big| = \sqrt x - p_n(x) \le 2/(n+1)$ olur.
:::

::: solution exr:fs-integral-limit
1. $f_n(0) = f_n(1) = 0$. $0 < x < 1$ için $r = 1 - x^2 \in (0, 1)$ alın. O zaman @prop:seq-power-over-exp gereğince $f_n(x) = x \cdot n r^n \to 0$ olur.
2. $F(x) = -\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$ fonksiyonunun türevi $-\dfrac{n(n+1)(1 - x^2)^n(-2x)}{2(n+1)} = nx(1 - x^2)^n$ olur. Yani $\int_0^1 f_n = F(1) - F(0) = \dfrac{n}{2(n+1)} \to \dfrac12$ olur, oysa limitin integrali 0'dır.
3. Teorem düzgün yakınsaklık ister ve burada bu sağlanmaz: sağlansaydı integraller 0'a yakınsardı. $h = -1/n^2$ ile Bernoulli eşitsizliği $(1 - 1/n^2)^n \ge 1 - 1/n$ verir, bu yüzden $n \ge 2$ için $f_n(1/n) = (1 - 1/n^2)^n \ge 1 - 1/n \ge \tfrac12$ olur ve $\lVert f_n \rVert_{[0, 1]} \ge \tfrac12$ olur.
:::

::: solution exr:fs-termwise
1. $x$ ile çarpın: $|x| < 1$ için $\sum_{k \ge 1} k x^k = x/(1 - x)^2$. Bir $r < 1$ sabitleyin ve $[-r, r]$ üzerinde çalışın. $u_k(x) = k x^k$ alın, böylece $u_k'(x) = k^2 x^{k-1}$ olur ve $|u_k| \le k r^k$, $|u_k'| \le k^2 r^{k-1}$ olur. Oranlar $r < 1$'e yakınsadığından hem $\sum k r^k$ hem $\sum k^2 r^{k-1}$, @thm:ratio-test gereğince yakınsar. @cor:fs-termwise gereğince
$$ \sum_{k \ge 1} k^2 x^{k-1} = \left( \frac{x}{(1 - x)^2} \right)' = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} $$
olur ve bu, $|x| \le r$ için geçerlidir. $|x| < 1$ olan her $x$ böyle bir aralıktadır.
2. $x = \tfrac12$ için: $\sum k/2^k = \tfrac12 \sum k (\tfrac12)^{k-1} = \tfrac12 \cdot 4 = 2$ ve $\sum k^2/2^k = \tfrac12 \cdot \dfrac{3/2}{1/8} = \tfrac12 \cdot 12 = 6$.
:::

::: solution exr:fs-takagi-values
1. $s(-y) = s(y)$ ve her tam sayı $m$ için $s(y + m) = s(y)$ olur. Yani terim terim $s(2^k(1 - x)) = s(2^k - 2^k x) = s(-2^k x) = s(2^k x)$ olur.
2. $T(x/2) = s(x/2) + \sum_{k \ge 1} \dfrac{s(2^{k-1}x)}{2^k} = s(x/2) + \dfrac12 \sum_{j \ge 0} \dfrac{s(2^j x)}{2^j} = s(x/2) + \tfrac12 T(x)$ ve $x/2 \in [0, \tfrac12]$ için $s(x/2) = x/2$ olur.
3. $T(\tfrac16) = \tfrac16 + \tfrac12 T(\tfrac13) = \tfrac16 + \tfrac13 = \tfrac12$. $T(\tfrac38) = \tfrac38 + \tfrac12 T(\tfrac34) = \tfrac38 + \tfrac14 = \tfrac58$. Madde 1 gereğince $T(\tfrac23) = T(\tfrac13) = \tfrac23$.
:::

::: solution exr:fs-one-sided-chords
1. $\left| \dfrac{f(h) - f(0)}{h} \right| = |h \sin(1/h)| \le |h| \to 0$ olur, bu yüzden $f'(0) = 0$.
2. $\sin(1/u_n) = \sin(2\pi n + \pi/2) = 1$ ve $\sin(1/v_n) = \sin(2\pi n - \pi/2) = -1$.
3. $a = 2\pi n$ alın. O zaman $v_n - u_n = \dfrac{\pi}{a^2 - \pi^2/4}$ ve $u_n^2 + v_n^2 = \dfrac{(a - \pi/2)^2 + (a + \pi/2)^2}{(a^2 - \pi^2/4)^2} = \dfrac{2a^2 + \pi^2/2}{(a^2 - \pi^2/4)^2}$ olur. Yani
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} = -\frac{u_n^2 + v_n^2}{v_n - u_n} = -\frac{2a^2 + \pi^2/2}{\pi(a^2 - \pi^2/4)} \to -\frac{2}{\pi} . $$
Bir çelişki yoktur: $0 < u_n < v_n$ olduğundan kirişler 0'ı kuşatmaz ve @lem:fs-straddle uygulanmaz.
:::

::: solution exr:fs-bernstein-errors
1. 1001 noktalık bir ızgarada en büyük hatalar $x = \tfrac12$'dedir:

| $n$ | hata | $1/\sqrt{2\pi n}$ |
|---:|---:|---:|
| 10 | 0.1230469 | 0.1261566 |
| 40 | 0.0626853 | 0.0630783 |
| 160 | 0.0314899 | 0.0315392 |
| 640 | 0.0157634 | 0.0157696 |

Ardışık hataların oranları 1.963, 1.991 ve 1.998'dir, yani derece dört katına çıkınca hata yarıya iner.

2. Hatalar $x(1 - x)/n$ olur ve en büyük değer $x = \tfrac12$'de $1/(4n)$'dür: $0.025$, $0.00625$, $0.0015625$ ve $0.000390625$. Burada derece dört katına çıkınca hata 4'e bölünür.
3. $\delta = 0.005$ ile $|x - y| < \delta$ olduğunda her zaman $|f(x) - f(y)| \le |x - y| < 0.005 = \varepsilon/2$ olur. Sınır $n > M/(\varepsilon\delta^2) = 0.5/(0.01 \cdot 0.000025) = 2\,000\,000$ ister. Hesap, $n \ge 1592$ değerinin yeterli olduğunu gösterir: $\tfrac12$'deki hata $n = 1590$ için $0.0100033$, $n = 1592$ için $0.0099970$'tir. Sınır her sürekli $f$ için geçerlidir, bu yüzden bu fonksiyon için keskin olmaktan çok uzaktır.
:::

::: hint exr:fs-integrable-limit
$\varepsilon > 0$ olsun ve $\lVert f_n - f \rVert < \varepsilon/(3(b - a))$ olacak şekilde $n$ seçin. Bir $P$ bölüntüsünün her parçasında $f$'nin supremumu ve infimumu, $f_n$'ninkilerden en fazla $\varepsilon/(3(b - a))$ kadar farklıdır, bu yüzden $U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + \tfrac23 \varepsilon$ olur. $P$'yi $f_n$ için seçin. İntegrallerin limiti, @thm:uniform-limit-integral ispatındaki gibi çıkar.
:::

::: hint exr:fs-derivative-mvt
@thm:mean-value, $|(f_n - f_m)(x) - (f_n - f_m)(y)| \le |x - y|\,\lVert f_n' - f_m' \rVert$ verir. $y = c$ ile bu, $(f_n)$ dizisinin düzgün Cauchy olduğunu gösterir, bu yüzden @prop:uniform-cauchy uygulanır. Madde 2 için aynı eşitsizlik, fark bölümlerinin $y$ üzerinden düzgün Cauchy olduğunu gösterir. Sonra $\left|\frac{f(y) - f(x)}{y - x} - g(x)\right|$ ifadesini, @thm:uniform-limit-continuous ispatındaki gibi üç terime ayırın.
:::

::: hint exr:fs-takagi-modulus
@eq:fs-takagi toplamını $k = m$'de ayırın. $k < m$ olan her terim en fazla $|x - y|$ kadar değişir, çünkü $|s(2^k x) - s(2^k y)| \le 2^k|x - y|$. $k \ge m$ olan her terim $[0, 2^{-k-1}]$ aralığındadır, bu yüzden en fazla $2^{-k-1}$ kadar değişir ve bunların toplamı $2^{-m}$ olur. Son madde için $T(2^{-n}) = n\,2^{-n}$ eşitliğini kullanın; bu, $D_n$'nin $x = 0$'daki hesabıdır.
:::

::: hint exr:fs-bernstein-lipschitz
@thm:weierstrass-approximation ispatındaki gibi $|f(x) - B_n f(x)| \le K \sum_k |x - k/n|\, b_{n,k}(x)$ olur. Her $h > 0$ için $|t| \le \frac12(t^2/h + h)$ olur, çünkü $(|t| - h)^2 \ge 0$. @eq:fs-moments içindeki üçüncü toplamı ve $x(1 - x) \le \tfrac14$ eşitsizliğini kullanın, sonra $h = 1/(2\sqrt n)$ seçin. $|x - \tfrac12|$ için sınır $0.5/\sqrt n$'dir ve hesaplanan hatalar $0.4/\sqrt n$'ye yakındır.
:::

::: hint exr:fs-polynomials-on-r
@prop:uniform-cauchy gereğince $n \ge N$ için $\lVert p_n - p_N \rVert_{\mathbb{R}} \le 1$ olacak bir $N$ vardır. $\mathbb{R}$ üzerinde sınırlı bir polinom sabittir, çünkü büyük $|x|$ için baş terim baskındır. Yani $p_n = p_N + c_n$ olur ve $c_n = p_n(0) - p_N(0)$ sabitleri yakınsar. $|x|$ için: her $x > 0$ için $x$'e eşit olan bir polinom, $x$ polinomudur.
:::

::: hint exr:fs-weierstrass-nowhere
Süreklilik, $M_k = a^k$ ile M-testinden çıkar. $x$'teki türev için $m$ sabitleyin, $\alpha_m$ tam sayısını $b^m x - \alpha_m \in [-\tfrac12, \tfrac12)$ olacak şekilde alın ve $x$'teki $W$ değerini $y_m = (\alpha_m \pm 1)/b^m$'deki değerle karşılaştırın. Toplamı $k = m$'de ayırın. $k < m$ olan terimler, @thm:mean-value gereğince, en fazla $\pi a^m b^m/(ab - 1)$ çarpı $|y_m - x|$ kadar değişir. $k \ge m$ için $b$ tek sayı olduğundan $\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$ olur, yani bu terimlerin hepsi aynı işaretlidir ve bunların ilki tek başına en az $\tfrac23 a^m b^m$ çarpı $|y_m - x|$ verir. $ab > 1 + \tfrac{3\pi}{2}$ koşulu ikinci parçanın ağır basmasını sağlar; iki taraftaki eğimlerin işaretleri zıttır ve sınırsız büyür [@duboisreymond1875].
:::
