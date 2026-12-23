---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/09-exponential-sums/exercises.md
source_hash: "253ee1ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anex-root-of-unity {level=1}
$q \ge 2$ olsun. $|\sum_{n \le N} e(\frac nq)|$'yu $N$'nin bir fonksiyonu olarak bulun. Hangi $N$ için 0'dır? $q$ çift sayıyken en büyük değeri nedir?
:::

::: exercise exr:anex-distance-period {level=1}
$\gcd(a, q) = 1$ olsun. $\sum_{n = 1}^q \lVert \frac{an}{q} \rVert$'nun, $q$ çift sayıysa $\frac q4$, $q$ tek sayıysa $\frac{q^2 - 1}{4q}$ olduğunu gösterin.
:::

::: exercise exr:anex-real {level=1}
$S(a, b; q)$'nun gerçek olduğunu ve $S(a, b; q) = S(b, a; q)$ olduğunu gösterin.
:::

::: exercise exr:anex-near-half {level=1}
$f'$ monoton olsun ve $[a, b]$ üzerinde $|f'(x) - \frac12| \le \frac14$ olsun. $|\sum_{n = a}^b e(f(n))| \le 1 + \sqrt2$ olduğunu gösterin. $f' = \frac12$ için mümkün olan büyüklükler nelerdir?
:::

::: exercise exr:anex-weyl-two {level=2}
$f(x) = \alpha x^2 + \beta x$ olsun; $\alpha$ ve $\frac aq$, @thm:anex-weyl teoremindeki gibi olsun. $|\sum_{n \le N} e(f(n))|^2 \le 12 (\frac{N^2}{q} + N + q) \log 8q$ olduğunu gösterin.
:::

::: exercise exr:anex-squares-rate {level=2}
$S_k = \sum_{n \le N} e(kn^2\alpha)$ olsun; $\alpha$ ve $\frac aq$, @thm:anex-weyl teoremindeki gibi olsun.

1. $H, N \ge 1$ tam sayıları için $\sum_{k \le H} |S_k|^2 = O_\varepsilon((HNq)^\varepsilon (\frac{HN^2}{q} + HN + q))$ olduğunu gösterin.
2. $\alpha = \sqrt2$ ve $0 \le c < d \le 1$ olsun. $n \le N$ sayılarından $(d - c) N + O_\varepsilon(N^{1/2 + \varepsilon})$ tanesinin $c \le \{n^2 \sqrt2\} < d$'yi sağladığını gösterin.
:::

::: exercise exr:anex-heilbronn {level=2}
Bütün $\alpha$ gerçek sayıları, $N \ge 1$ ve $\varepsilon > 0$ için $\lVert n^2\alpha \rVert = O_\varepsilon(N^{-1/2 + \varepsilon})$ olan bir $n \le N$ bulunduğunu gösterin. @exr:anex-squares-rate alıştırmasını ve $\max(0, 1 - K \lVert x \rVert)$'in Fourier serisini kullanın.
:::

::: exercise exr:anex-difference-theorem {level=2}
Her $h \ge 1$ tam sayısı için $x_{n + h} - x_n$ dizisi 1 modülünde eşit dağılımlı olsun. $x_n$'nin 1 modülünde eşit dağılımlı olduğunu gösterin.
:::

::: exercise exr:anex-zeta-block {level=2}
$t \ge 1$ için $|\sum_{N < n \le 2N} n^{it}| \le 2.4 \sqrt t + 30.1 \frac{N}{\sqrt t}$ olduğunu gösterin. Sabitler bir yana, bu hangi $N$ için aşikâr sınırdan daha iyidir ve hangi $N$ için @thm:anex-kusmin-landau daha iyidir?
:::

::: exercise exr:anex-mobius-sum {level=2}
$N$, $\alpha$ ve $\frac aq$, @thm:anex-vinogradov teoremindeki gibi olsun. @lem:anex-vaughan-mobius lemmasıyla ve $U = V = \lfloor N^{1/3} \rfloor$ ile şunu gösterin:
$$ \sum_{n \le N} \mu(n) e(n\alpha) = O\Big( \Big( \frac{N}{\sqrt q} + N^{5/6} + \sqrt{Nq} \Big) \log^3 N \Big) . $$
:::

::: exercise exr:anex-last-digit {level=2}
$\alpha$ irrasyonel olsun. Son basamağı 3 olan $p$ asalları için $p\alpha$ sayılarının 1 modülünde eşit dağılımlı olduğunu gösterin.
:::

::: exercise exr:anex-small-inverses {level=2}
$p$ bir asal ve $1 \le M, N < p$ olsun. $m \le M$ ve $n \le N$ olan $(m, n)$ ikililerinden $\frac{MN}{p} + O(p^{3/4} \log^2 p)$ tanesinin $mn \equiv 1 \pmod p$'yi sağladığını gösterin.
:::

::: exercise exr:anex-zeta-one {level=3}
$t \ge 3$ için $\zeta(1 + it) = O\big( \frac{\log t}{\log\log t} \big)$ olduğunu gösterin.
:::

::: exercise exr:anex-piltz {level=3}
$\tau_3(n)$, $abc = n$ olan $(a, b, c)$ üçlülerinin sayısı olsun. Derecesi 2 olan bir $P$ polinomuyla, $x \ge 2$ için $\sum_{n \le x} \tau_3(n) = x P(\log x) + O(x^{3/5} \log x)$ olduğunu gösterin. $\tau_3 = \tau * \mathbf 1$ yazın ve @thm:anex-divisor teoremini kullanın.
:::

::: exercise exr:anex-kloosterman-powers {level=3}
1. $\gcd(q, r) = 1$, $r \bar r \equiv 1 \pmod q$ ve $q \bar q \equiv 1 \pmod r$ olsun. $S(a, b; qr) = S(a \bar r, b \bar r; q) \, S(a \bar q, b \bar q; r)$ olduğunu gösterin.
2. $p$ tek sayı olan bir asal, $p \nmid ab$ ve $m \ge 1$ olmak üzere $q = p^{2m}$ olsun. $|S(a, b; q)| \le 2 \sqrt q$ olduğunu gösterin.
:::

::: exercise exr:anex-exponent-pairs {level=4 source=vandercorput1922}
$f'$'nün büyüklüğü $D \ge 1$ olduğunda ve $f$ bir kuvvete benzediğinde her zaman $\sum_{N < n \le 2N} e(f(n)) = O(D^\kappa N^\lambda)$ oluyorsa $(\kappa, \lambda)$'ya bir *üs çifti* deyin.

1. Van der Corput'un 1922 tarihli makalesini okuyun. Bölen probleminde hangi üssü ispatlar?
2. İki süreç $(\kappa, \lambda)$'yı $\big( \frac{\kappa}{2\kappa + 2}, \frac{\kappa + \lambda + 1}{2\kappa + 2} \big)$'ye ve $(\lambda - \frac12, \kappa + \frac12)$'ye götürür. Birinci formülü @eq:anex-difference-step ile açıklayın.
3. $(0, 1)$ ile başlayın. $\zeta(\frac12 + it)$ için hangi üsleri bulursunuz?
:::

::: exercise exr:anex-discrepancy {level=2 compute=true}
$\alpha = \frac{\sqrt5 - 1}{2}$, $\sqrt2$ ve $\sqrt3$ için, $d - c$ ile $p \le 10^6$ asallarından $c \le \{p\alpha\} < d$ olanların oranı arasındaki en büyük farkı bulun. Asalların sayısının $-\frac12$. kuvvetiyle karşılaştırın.
:::

::: exercise exr:anex-lean {level=2 lean=true}
@lem:anex-geometric lemmasını $0 \le n < N$ tam sayıları için Lean'de ispatlayın.
:::

## Konuşalım

- Bir arkadaşınıza, adımları $e(n\alpha)$ olan yürüyüşün neden bir diskin içinde kaldığını bir çizimle açıklayın.
- “Asallar altın oranı görmez.” Bunu hangi teorem söyler?
- Proje: $\frac13$'e yakın $\alpha$'lar için $e(n^2\alpha)$'nın kısmi toplamlarını bir film gibi oynatın. Ne görüyorsunuz?
