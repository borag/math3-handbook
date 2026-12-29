---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/exercises.md
source_hash: "bc558907"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hygf-arctan {level=1}
1. $|z| < 1$ olsun. Terimlerin oranından $\frac12 \operatorname{Log} \frac{1 + z}{1 - z} = z \, F(\frac12, 1; \frac32; z^2)$ olduğunu gösterin. @ex:hygf-arctan içindeki $\arctan z$ formülünü çıkarın.
2. $\ln 2$'yi birinci formülden $z = \frac13$ ve dört terimle hesaplayın.
3. Pfaff dönüşümünü kullanarak gerçek $x$ için şunu gösterin:
$$ \arctan x = \frac{x}{1 + x^2} \sum_{n=0}^{\infty} \frac{2^{2n} (n!)^2}{(2n + 1)!} \Big( \frac{x^2}{1 + x^2} \Big)^n , $$
ve $\arctan \frac12$'yi dört terimle hesaplayın.
:::

::: exercise exr:hygf-derivative {level=1}
1. $\mathbb{C} \setminus [1, \infty)$ üzerinde $\frac{d}{dz} F(a, b; c; z) = \frac{ab}{c} F(a + 1, b + 1; c + 1; z)$ olduğunu gösterin ve $n$. mertebeden türevi bulun.
2. $K(k)$ eliptik integrali için $\frac{dK}{dk}$'yi $F$'nin bir değeri olarak yazın.
:::

::: exercise exr:hygf-erf {level=1}
1. Bütün $x \in \mathbb{R}$ için $\operatorname{erf} x = \frac{2x}{\sqrt\pi} \, M(\frac12, \frac32, -x^2)$ olduğunu gösterin.
2. $\int_0^x e^{t^2} \, dt$'yi $M$ ile yazın. $x \to \infty$ iken bu integral nasıl davranır?
:::

::: exercise exr:hygf-incomplete {level=1}
$\operatorname{Re} a > 0$ ve $x > 0$ olsun; $\gamma(a, x)$ ve $\Gamma(a, x)$, @def:gmfn-incomplete içindeki tam olmayan gama fonksiyonları olsun.

1. $\gamma(a, x) = \frac{x^a}{a} M(a, a + 1, -x) = \frac{x^a}{a} \, e^{-x} M(1, a + 1, x)$ olduğunu gösterin.
2. $\Gamma(a, x) = x^a e^{-x} \, U(1, a + 1, x)$ olduğunu gösterin ve $x \to \infty$ iken $\Gamma(a, x)$'in açılımını bulun.
:::

::: exercise exr:hygf-legendre-poly {level=2}
$P_n$, @def:frob-legendre-poly içindeki Legendre polinomu olsun.

1. Diferansiyel denklemle $P_n(x) = F(-n, n + 1; 1; \frac{1 - x}{2})$ olduğunu gösterin.
2. $P_n(-1)$'i Vandermonde toplamıyla bulun.
3. $P_n(x) = 2^{-n} \sum_{k=0}^{n} \binom nk^2 (x - 1)^k (x + 1)^{n-k}$ olduğunu gösterin.
:::

::: exercise exr:hygf-hermite {level=2}
$H_n(x) = (-1)^n e^{x^2} \frac{d^n}{dx^n} e^{-x^2}$, @exr:frob-hermite-recurrence içindeki Hermite polinomları olsun. $n \ge 0$ için şunu gösterin:
$$ H_{2n}(x) = (-1)^n \, \frac{(2n)!}{n!} \, M \big( -n, \tfrac12, x^2 \big) , \qquad H_{2n+1}(x) = (-1)^n \, \frac{(2n + 1)!}{n!} \, 2x \, M \big( -n, \tfrac32, x^2 \big) . $$
:::

::: exercise exr:hygf-powers {level=2}
$a \in \mathbb{C}$ olsun.

1. Bütün gerçek $z$'ler için şunu gösterin:
$$ F \big( a, -a; \tfrac12; -z^2 \big) = \frac12 \Big( \big( \sqrt{1 + z^2} + z \big)^{2a} + \big( \sqrt{1 + z^2} - z \big)^{2a} \Big) . $$
2. $|\varphi| < \frac\pi2$ için $F(a, -a; \frac12; \sin^2 \varphi) = \cos 2a \varphi$ olduğunu gösterin.
3. Her $n \ge 0$ tam sayısı ve her gerçek $\varphi$ için $\cos n\varphi = F(-n, n; \frac12; \frac{1 - \cos \varphi}{2})$ olduğunu çıkarın. $n = 3$ için bu hangi polinomdur?
:::

::: exercise exr:hygf-ellipse {level=2}
Bir elipsin yarı eksenleri $\alpha \ge \beta > 0$ ve uzunluğu $4 \alpha E(e)$'dir; burada $E(k) = \int_0^{\pi/2} \sqrt{1 - k^2 \sin^2 \varphi} \, d\varphi$ ve $e^2 = 1 - \frac{\beta^2}{\alpha^2}$'dir (@eq:ell-legendre-k). $h = \frac{\alpha - \beta}{\alpha + \beta}$ olsun.

1. Uzunluğun $2 \pi \alpha \, F(-\frac12, \frac12; 1; e^2)$ olduğunu gösterin.
2. Onun $\pi (\alpha + \beta) \, F(-\frac12, -\frac12; 1; h^2)$ de olduğunu gösterin.
3. $\alpha = 2$, $\beta = 1$ için uzunluğu ikinci serinin dört terimiyle hesaplayın. $\beta \to 0$ için ikinci formül ne söyler?
:::

::: exercise exr:hygf-kummer-sum {level=2}
$a - b + 1 \notin \{0, -1, -2, \dots\}$ olsun. $F(a, b; a - b + 1; -1)$ değeri, devamın $-1$'deki değeridir.

1. $\operatorname{Re} a > 0$ ve $\operatorname{Re} b < 1$ için Euler integraliyle şunu gösterin:
$$ F(a, b; a - b + 1; -1) = \frac{\Gamma(a - b + 1) \, \Gamma(\frac a2 + 1)}{\Gamma(a + 1) \, \Gamma(\frac a2 - b + 1)} . $$
2. $a - b + 1 \notin \{0, -1, -2, \dots\}$ olan bütün $a$ ve $b$'ler için değerin şu olduğunu gösterin:
$$ \frac{\sqrt\pi \; \Gamma(a - b + 1)}{2^a \, \Gamma(\frac{a + 1}{2}) \, \Gamma(\frac a2 - b + 1)} . $$ {#eq:hygf-kummer-sum}
3. $\sum_{k=0}^{n} (-1)^k \binom nk^2$'yi bulun.
:::

::: exercise exr:hygf-gauss-second {level=2}
$\frac{a + b + 1}{2} \notin \{0, -1, -2, \dots\}$ olsun.

1. Pfaff dönüşümünü ve @eq:hygf-kummer-sum eşitliğini kullanarak şunu gösterin:
$$ F \Big( a, b; \frac{a + b + 1}{2}; \frac12 \Big) = \frac{\sqrt\pi \; \Gamma(\frac{a + b + 1}{2})}{\Gamma(\frac{a + 1}{2}) \, \Gamma(\frac{b + 1}{2})} . $$
2. $K(\frac{1}{\sqrt2})$'yi bu yolla bulun.
:::

::: exercise exr:hygf-binomial {level=2}
$m, n, r \ge 0$ tam sayılar olsun. Şunu gösterin:
$$ \sum_{k=0}^{n} (-1)^k \binom nk \binom{m + k}{r} = (-1)^n \binom{m}{r - n} , $$
Burada $j < 0$ için $\binom{m}{j} = 0$'dır. İlk terimin 0 olduğu $m < r$ durumuna özen gösterin.
:::

::: exercise exr:hygf-wronskian {level=2}
$\operatorname{Re} a > 0$ ve $c \notin \{0, -1, -2, \dots\}$ olsun. $\operatorname{Re} z > 0$ için $M = M(a, c, z)$ ve $U = U(a, c, z)$ yazarız.

1. $U'(a, c, z) = -a \, U(a + 1, c + 1, z)$ olduğunu gösterin ve $M'$'yü bulun.
2. $M U' - M' U = -\frac{\Gamma(c)}{\Gamma(a)} \, z^{-c} e^z$ olduğunu gösterin.
3. $w$, @eq:hygf-kummer-equation denkleminin $(0, \infty)$ üzerinde, $x \to \infty$ iken $e^{-x} x^{c-a} w(x) \to 0$ olan bir çözümü olsun. $w$'nin $U$'nun bir katı olduğunu gösterin.
:::

::: exercise exr:hygf-legendre-relation {level=3}
$0 < k < 1$ için $k' = \sqrt{1 - k^2}$ olsun ve $E(k)$, @exr:hygf-ellipse içindeki integral olsun. Legendre bağıntısını ispatlayın:
$$ E(k) \, K(k') + E(k') \, K(k) - K(k) \, K(k') = \frac\pi2 . $$

1. $\frac{dE}{dk} = \frac{E - K}{k}$ ve $\frac{dK}{dk} = \frac{E - k'^2 K}{k k'^2}$ olduğunu gösterin.
2. Sol tarafın türevinin 0 olduğunu gösterin.
3. Sabiti $k \to 0$ limitinden bulun.
4. $K(\frac{1}{\sqrt2}) = 1.8540746773$'ten $E(\frac{1}{\sqrt2})$'yi hesaplayın.

@exr:ell-legendre bu bağıntının başka bir biçimini, bir kontur integraliyle ispatıyla birlikte içerir.
:::

::: exercise exr:hygf-cubes {level=3}
$a, b, c \ge 0$ ve $k \in \mathbb{Z}$ tam sayıları için şöyle olsun:
$$ T_c(k) = \frac{(-1)^k}{(a + k)! \, (a - k)! \, (b + k)! \, (b - k)! \, (c + k)! \, (c - k)!} , $$
Burada her $m < 0$ tam sayısı için $\frac{1}{m!} = 0$'dır. Yalnızca sonlu sayıda $T_c(k)$, 0'dan farklıdır.

1. $C = c + 1$ ve $G(k) = -\frac12 (a + k)(b + k)(C + k) \, T_C(k)$ olsun. Şunu gösterin:
$$ C (a + C)(b + C) \, T_C(k) - (a + b + C) \, T_c(k) = G(k + 1) - G(k) . $$
2. $\sum_k T_c(k) = \frac{(a + b + c)!}{a! \, b! \, c! \, (a + b)! \, (b + c)! \, (c + a)!}$ olduğunu çıkarın.
3. $n \ge 0$ için $\sum_{k=0}^{2n} (-1)^k \binom{2n}{k}^3 = (-1)^n \, \frac{(3n)!}{(n!)^3}$ olduğunu çıkarın.
:::

::: exercise exr:hygf-triangle {level=3}
$\lambda + \mu + \nu < 1$ olmak üzere $\lambda, \mu, \nu > 0$ olsun. $b = \frac12 (1 - \lambda - \mu - \nu)$, $a = b + \nu$ ve $c = 1 - \lambda$ koyun. $\mathbb{H}$ açık üst yarı düzlem olsun ve şöyle olsun:
$$ f(z) = F(a, b; c; z) , \qquad g(z) = z^{1-c} F(a - c + 1, b - c + 1; 2 - c; z) , \qquad s(z) = \frac{g(z)}{f(z)} . $$
$s$'nin $\mathbb{H}$'yi birebir olarak bir üçgenin içinin üzerine götürdüğünü gösterin. Üçgenin kenarları iki doğru parçası ve bir çember yayıdır; açıları $s(0)$, $s(1)$ ve $s(\infty)$ noktalarında $\pi \lambda$, $\pi \mu$ ve $\pi \nu$'dür.

1. $c - a - b = \mu$ olduğunu, $f$'nin $\mathbb{H}$'de sıfırının olmadığını ve $f$ ile $g$'nin her gerçek noktada sürekli limitlerinin olduğunu gösterin. $f$'nin limitleri 0 değildir. $s$'nin sonsuzda bir limiti olduğunu gösterin.
2. $f g' - f' g = (1 - c) \, z^{-c} (1 - z)^{c - a - b - 1}$ olduğunu gösterin. $(-\infty, 0)$ ve $(0, 1)$'in görüntüleri nedir?
3. $(1, \infty)$'un görüntüsünün bir çember yayı olduğunu gösterin. Teğeti hangi açı kadar döner?
4. İspatı argüman ilkesiyle tamamlayın.
:::

::: exercise exr:hygf-apery {level=4 source=apery1979}
Apéry'nin $\zeta(3)$'ün irrasyonel olduğuna ilişkin ispatı, $u_n = \sum_{k=0}^{n} \binom nk^2 \binom{n + k}{k}^2$ tam sayılarını kullanır.

1. $u_n$'yi bir ${}_4F_3$'ün 1'deki değeri olarak yazın.
2. $\lambda(n, k) = \binom nk^2 \binom{n + k}{k}^2$ olsun; $k < 0$ için ve $k > n$ için $\lambda(n, k) = 0$ olsun. $B(n, k) = 4 (2n + 1) \big( k (2k + 1) - (2n + 1)^2 \big) \lambda(n, k)$ olsun. $n \ge 1$ ve $0 \le k \le n + 1$ için şunu ispatlayın:
$$ (n + 1)^3 \lambda(n + 1, k) - (34 n^3 + 51 n^2 + 27 n + 5) \, \lambda(n, k) + n^3 \lambda(n - 1, k) = B(n, k) - B(n, k - 1) . $$
3. $n \ge 1$ için $(n + 1)^3 u_{n+1} - (34 n^3 + 51 n^2 + 27 n + 5) \, u_n + n^3 u_{n-1} = 0$ indirgeme bağıntısını çıkarın ve $u_0 = 1$ ile $u_1 = 5$'ten $u_4$'ü hesaplayın.
4. $n \to \infty$ iken $\frac{u_{n+1}}{u_n} \to (1 + \sqrt2)^4$ olduğunu gösterin.
:::

::: exercise exr:hygf-circle {level=2 compute=true}
$0 < \varphi \le \pi$ ile $a = \frac12$, $b = \frac13$, $c = \frac54$ ve $z = e^{i \varphi}$ olsun.

1. @sec:hygf-saalschutz kısmındaki altı argümanın mutlak değerleri nedir? Hangi $\varphi$'ler için bunlardan en az biri 1'den küçüktür?
2. $F(a, b; c; e^{i \varphi})$'yi $\varphi = 15^\circ, 60^\circ, 90^\circ, 120^\circ, 180^\circ$ için hesaplayan bir program yazın ve sonucu Euler integraliyle karşılaştırın.
3. Seri $|z| = 1$ çemberi üzerinde de yakınsar. $10^{-10}$'luk bir hata için kabaca kaç terim gerektirir?
:::

::: exercise exr:hygf-lean {level=2 lean=true}
$n \ge 0$ bir tam sayı olmak üzere $a = -n$ ise $F$ bir polinomdur ve karakteristiği 0 olan her cisimde terim terim türevi alınabilir. $u_k(a, b, c) = \frac{(a)_k (b)_k}{(c)_k \, k!}$ katsayısını Lean'de `ascPochhammer` ile tanımlayın ve şunu ispatlayın:
$$ \frac{d}{dX} \sum_{k=0}^{n} u_k(a, b, c) \, X^k = \frac{ab}{c} \sum_{k=0}^{n-1} u_k(a + 1, b + 1, c + 1) \, X^k . $$
Sonra $k > n$ için $u_k(-n, b, c) = 0$ olduğunu gösterin.
:::

## Konuşalım

- İki program “K(0.5)” için farklı değerler yazdırıyor. Hiçbirinde hata yok. Nedeni nedir ve bir programın hangi uzlaşımı kullandığını nasıl anlarsınız?
- Bir arkadaşınız, bir bilgisayar her şeyin integralini alabiliyorsa üç parametreli bir fonksiyona neden gereksinim duyulduğunu soruyor. Bu bölümün hangi üç olgusunu gösterirdiniz?
- Pfaff-Saalschütz teoremi, katsayıların bir satırda karşılaştırılmasından çıktı. Bu bölümün başka hangi özdeşliği bu yolla yeni bir toplam verir?
