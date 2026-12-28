---
title: "Üç uygulama"
source: content/T3-analytic-number-theory/09-exponential-sums/05-anex-uses.md
source_hash: "ae0631db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Türev testleri üç problem için sonuç verir.

## Orta doğru üzerinde zeta

::: theorem thm:anex-zeta-half (Altıda bir üssü)
$t \ge 2$ için
$$ \zeta(\tfrac12 + it) = O(t^{1/6} \log t) . $$ {#eq:anex-zeta-half}
:::

::: proof
*Adım 1: sonlu bir toplam.* @lem:anzf-approximation lemmasında $x = t$ alın. $\frac{x^{1 - s}}{s - 1}$ terimi en çok $t^{1/2} \cdot t^{-1} \le 1$'dir ve hata $O(t^{-1/2})$'dir. Demek ki $\zeta(\frac12 + it) = \sum_{n \le t} n^{-1/2 - it} + O(1)$ olur. Toplamı $n = 1$ terimine ve $N = 1, 2, 4, \dots$ olmak üzere $N < n \le \min(2N, t)$ bloklarına ayırın. $O(\log t)$ blok vardır.

*Adım 2: bir blok.* $n^{-1/2}$ çarpanı azalır ve en çok $N^{-1/2}$'dir. Kısmi toplamayla blok, $M \le 2N$ olmak üzere en çok $N^{-1/2} \max_M |\sum_{N < n \le M} n^{-it} |$'dir. Fazın türevleri @ex:anex-zeta-block örneğindedir. $N \le t^{2/3}$ için @thm:anex-third-derivative teoremini $\lambda = \frac{t}{8\pi N^3}$ ve $R = 8$ ile kullanırız. Blok $O( N^{1/2} \lambda^{1/6} + \lambda^{-1/6} ) = O( t^{1/6} + N^{1/2} t^{-1/6} ) = O(t^{1/6})$'dır. $t^{2/3} < N \le t$ için @thm:anex-second-derivative teoremini $\lambda = \frac{t}{8\pi N^2}$ ve $R = 4$ ile kullanırız. Blok $O( N^{1/2} \lambda^{1/2} + N^{-1/2} \lambda^{-1/2} ) = O( t^{1/2} N^{-1/2} + N^{1/2} t^{-1/2} ) = O(t^{1/6})$'dır. $O(\log t)$ bloğu toplayın.
:::

$t = 10^5$'te $|\zeta(\frac12 + it)| = 5.880$ ve $t^{1/6} = 6.813$'tür. Bourgain, her $\varepsilon > 0$ için $O_\varepsilon(t^{13/84 + \varepsilon})$'u ispatladı [@bourgain2017]. Lindelöf hipotezi her $\varepsilon > 0$ üssünün mümkün olduğunu söyler (@fig:anex-exponents).

::: figure fig:anex-exponents {fig=t3-anex-exponents width=0.9}
$\zeta(\frac12 + it) = O_\varepsilon(t^{\mu + \varepsilon})$ olan $\mu$ üsleri: dışbükeylikten $\frac14$, @thm:anex-zeta-half teoreminden $\frac16$ ve Bourgain'in $\frac{13}{84} = 0.1548$ üssü. Lindelöf hipotezi 0 noktasıdır.
:::

## Daha geniş bir sıfırsız bölge

$\sigma = 1$ doğrusunun yakınında kısa bloklar uzunlar kadar önemlidir. Büyük bir $u$ ile $N = t^{1/u}$ için, büyük bir $k$ mertebesinden bir türev testine ihtiyacımız vardır.

::: lemma lem:anex-dyadic-power (Kısa bloklar)
$N$ ve $N'$ tam sayı olmak üzere $2 \le N \le t$ ve $N < N' \le 2N$ olsun. $u = \frac{\log t}{\log N}$ koyun; demek ki $u \ge 1$'dir. O zaman
$$ \Big|\sum_{N < n \le N'} n^{-it} \Big| \le 52 \, N^{1 - 2^{-u - 2}} . $$ {#eq:anex-dyadic-power}
:::

::: proof
$k = \lfloor u \rfloor + 2$ ve $K = 2^{k - 1}$ olsun; demek ki $k \ge 3$ ve $1 < k - u \le 2$'dir. $[N, 2N]$ üzerinde $f(x) = -\frac{t}{2\pi} \log x$ için @thm:anex-kth-derivative teoremini $\lambda = \frac{(k - 1)! \, t}{2\pi (2N)^k}$ ve $R = 2^k$ ile kullanırız. $t = N^u$ olduğundan $\lambda \le (k - 1)! \, N^{-1}$ ve $\frac1\lambda \le 2\pi \, 2^k \, N^2$ olur. Hem $(k - 1)!$ hem $2\pi \, 2^k$ en çok $4^{K - 1}$'dir ($k = 3$ için bu sayılar 2, 50.3 ve 64'tür). Demek ki bunların $2K - 2$. mertebeden kökleri en çok 2'dir. Ayrıca $R^{2/K} = 2^{2k/K} \le 2^{3/2} \le 3$'tür. Teorem $36 N^{1 - \frac{1}{2K - 2}} + 16 N^{1 - \frac 2K + \frac{1}{K - 1}}$ sınırını verir. Burada $K \ge 4$ olduğundan $\frac2K - \frac{1}{K - 1} = \frac{K - 2}{K (K - 1)} \ge \frac{1}{2K - 2}$'dir. Demek ki toplam mutlak değerce en çok $52 N^{1 - \frac{1}{2K - 2}}$'dir. Son olarak $\frac{1}{2K - 2} \ge \frac{1}{2K} = 2^{-k} \ge 2^{-u - 2}$'dir.
:::

::: theorem thm:anex-littlewood (Littlewood)
Öyle bir $c > 0$ sabiti vardır ki, $t \ge 3$ olduğunda ve şu eşitsizlik sağlandığında, $\zeta(\sigma + it) \neq 0$ olur:
$$ \sigma \ge 1 - c \, \frac{\log\log t}{\log t} . $$ {#eq:anex-littlewood}
:::

::: proof
$L = \log t$, $v = \log\log t$ ve $\theta(t) = \frac{v^2}{L}$ yazın.

*Adım 1: $\sigma \ge 1 - \theta(t)$ ve büyük $t$ için $\zeta(s) = O(\log^2 t)$.* $\sigma \ge 2$ için $|\zeta(s)| \le \zeta(2)$ olur. $1 - \theta(t) \le \sigma \le 2$ olsun. Son ispattaki gibi, $x = t$ ile @lem:anzf-approximation lemması $\zeta(s) = \sum_{n \le t} n^{-s} + O(1)$ verir ve $O(L)$ blok vardır. $N = 1$ bloğu $O(1)$'dir. $2 \le N \le t$ için kısmi toplama ve @lem:anex-dyadic-power bir bloğu $52 \, N^{1 - \sigma - 2^{-u - 2}} \le 52 \exp(\frac Lu (\theta(t) - 2^{-u - 2}))$ ile sınırlar. $2^{-u - 2} \ge \theta(t)$ ise bu en çok 52'dir. Değilse $2^{u + 2} > \frac{L}{v^2}$, dolayısıyla $\frac{1}{\log 2} > 1.44$ olduğundan, $v \ge 30$ için $u > \frac{v - 2 \log v}{\log 2} - 2 \ge v$ olur. O zaman blok en çok $52 \exp(\frac{L\theta}{u}) \le 52 \, e^v = 52 \log t$'dir. $O(\log t)$ bloğun toplamı $O(\log^2 t)$'dir.

*Adım 2: @thm:anzr-general-region teoreminin varsayımları.* Adım 1'e göre öyle bir $C \ge 1$ sabiti vardır ki $\varphi(t) = 2v + C$ olmak üzere, $t \ge t_0$ ve $\sigma \ge 1 - \theta(t)$ için $|\zeta(\sigma + it)| \le e^{\varphi(t)}$ olur. $t_0 \ge t_1$'i, $t \ge t_0$ için $v \ge 30$ olacak kadar büyük alırız. O zaman $\varphi$ artar ve $\varphi \ge 1$'dir. $\theta = v^2 e^{-v}$ fonksiyonu $v \ge 2$ için azalır ve $\theta \le \frac12$'dir. Ayrıca $\log\frac1\theta = v - 2 \log v \le \varphi$'dir.

*Adım 3: bölge.* $t \ge t_0 + 1$ için $\sigma \ge 1 - \frac{1}{5600} \cdot \frac{\theta(2t + 1)}{\varphi(2t + 1)}$ olan hiçbir sıfır yoktur. $v_1 = \log\log(2t + 1) \ge v \ge 1$ olsun. O zaman $\varphi(2t + 1) \le (2 + C) v_1$ ve $\log(2t + 1) \le 2L$, dolayısıyla $\frac{\theta(2t + 1)}{\varphi(2t + 1)} \ge \frac{v_1}{(2 + C) \log(2t + 1)} \ge \frac{v}{2 (2 + C) L}$ olur. Bu, $t \ge t_0 + 1$ için @eq:anex-littlewood bölgesini bir $c$ sabitiyle ispatlar. $3 \le t \le t_0 + 1$ için yalnız sonlu sayıda $\beta + i\gamma$ sıfırı vardır ve @thm:anzr-zeta gereğince $\beta < 1$'dir. Daha küçük bir $c$ bunları bölgenin dışında tutar.
:::

$c$ sabiti etkindir, ama çok küçüktür. Bölge, @thm:anzr-zeta teoremindekinin $\log\log t$ katı genişliktedir. Vinogradov ve Korobov daha da geniş bir bölge buldu (@sec:anzr-general).

## Testere dişi fonksiyonu

$\{x\} = x - \lfloor x \rfloor$ ve $b(x) = \{x\} - \frac12$ olsun. $\lfloor x \rfloor$ yerine $x - \frac12$ koyduğumuzda hata $b(x)$'tir. Fourier serisi düzgün yakınsamaz, bu yüzden @fig:anex-sawtooth içindeki gibi $b(x)$'in altında ve üstünde kalan trigonometrik polinomlar kullanırız.

::: figure fig:anex-sawtooth {fig=t3-anex-sawtooth width=0.95}
$b(x)$ fonksiyonu ile @lem:anex-sawtooth lemmasındaki $A^-$ (kesikli) ve $A^+$ polinomları; solda derece 5 ve $K = 5$, sağda derece 20 ve $K = 10$.
:::

::: lemma lem:anex-sawtooth (Testere dişi fonksiyonu)
$K, D \ge 1$ tam sayılar olsun. Bütün $x$'ler için $A^-(x) \le b(x) \le A^+(x)$ olan ve şu koşulları sağlayan $A^{\pm}(x) = \sum_{|k| \le D} c_k^{\pm} e(kx)$ gerçek trigonometrik polinomları vardır:
$$ c_0^{\pm} = \pm \Big( \frac{1}{2K} + \frac{K}{\pi^2 D} \Big) , \qquad |c_k^{\pm}| \le \min\Big( \frac{1}{2\pi |k|} , \frac{K}{2\pi^2 k^2} \Big) \quad (k \neq 0) . $$ {#eq:anex-sawtooth}
Buradan, $x_1, \dots, x_M$ gerçek sayıları için
$$ \Big|\sum_{n = 1}^M b(x_n) \Big| \le \frac MK + \sum_{k = 1}^\infty \min\Big( \frac1k , \frac{K}{k^2} \Big) \Big|\sum_{n = 1}^M e(k x_n) \Big| . $$ {#eq:anex-sawtooth-sum}
:::

::: proof
$u \ge 0$ için $b(x) - b(x - u) = u - (\lfloor x \rfloor - \lfloor x - u \rfloor) \le u$ olur. $0 \le u \le \frac1K$ üzerinden ortalamayı alın:
$$ b(x) \le \frac{1}{2K} + K \int_0^{1/K} b(x - u) \, du = \frac{1}{2K} + K \Big( \beta(x) - \beta(x - \tfrac1K) \Big) , \qquad \beta(x) = \frac{\{x\}^2 - \{x\}}{2} + \frac{1}{12} . $$
$\beta$ fonksiyonu süreklidir, tam sayılar arasında $\beta' = b$'dir ve @lem:anzf-bernoulli-fourier gereğince $\beta(x) = \sum_{k \neq 0} \frac{e(kx)}{4\pi^2 k^2}$'dir. Demek ki son terim, $c_k = \frac{K}{4\pi^2 k^2} (1 - e(-\frac kK))$ olmak üzere $\sum_{k \neq 0} c_k e(kx)$'tir. Parantez en çok 2 ve en çok $\frac{2\pi |k|}{K}$'dır. $|k| > D$ olan terimlerin toplamı en çok $\frac{K}{\pi^2} \sum_{k > D} \frac{1}{k^2} \le \frac{K}{\pi^2 D}$'dir. Bu sayıyı sabit terime katın. Bu, $A^+$'dır. $b(x + u) \le b(x) + u$'dan aynı yolla $A^-$'yi elde ederiz.

@eq:anex-sawtooth-sum için $x = x_n$'deki eşitsizlikleri toplayın ve $D \to \infty$ alın. $k$ ile $-k$ sayıları eşlenik toplamlar verir.
:::

::: lemma lem:anex-fractional-sum (Pürüzsüz bir fonksiyonun testere dişi)
$l \le m$ ve $N \ge m - l + 1$ tam sayılar, $\lambda > 0$ ve $R \ge 1$ olsun. $g$, $[l, m]$ üzerinde iki kez türevlenebilir olsun ve $\lambda \le g'' \le R\lambda$ ya da $\lambda \le -g'' \le R\lambda$ olsun. O zaman
$$ \sum_{n = l}^m b(g(n)) = O_R(N \lambda^{1/3} + \lambda^{-1/2}) . $$ {#eq:anex-fractional-sum}
:::

::: proof
$\lambda \ge 1$ için sınır aşikârdır. $\lambda < 1$ ve $K = \lceil \lambda^{-1/3} \rceil$ olsun. @thm:anex-second-derivative gereğince $\sum_n e(k g(n)) = O_R(N (k\lambda)^{1/2} + (k\lambda)^{-1/2})$ olur. Bunu @eq:anex-sawtooth-sum içine koyun. $\sum_{k \le K} k^{-1/2} + K \sum_{k > K} k^{-3/2} = O(K^{1/2})$ olduğundan ve $\sum k^{-3/2}$ yakınsadığından $O_R(\frac NK + N (K\lambda)^{1/2} + \lambda^{-1/2})$ elde ederiz. Burada $\frac1K \le \lambda^{1/3}$ ve $K\lambda \le 2\lambda^{2/3}$'tür.
:::

## Bölen problemi ve çember problemi

::: theorem thm:anex-divisor (Voronoi, Sierpiński)
$r_2(n)$, $u^2 + v^2 = n$ olan $(u, v)$ tam sayı ikililerinin sayısı olsun. $x \ge 2$ için
$$ \sum_{n \le x} \tau(n) = x \log x + (2\gamma - 1) x + O(x^{1/3} \log x) , \qquad \sum_{0 \le n \le x} r_2(n) = \pi x + O(x^{1/3}) . $$ {#eq:anex-divisor}
:::

::: proof
*Adım 1: bölenler.* $w = \sqrt x$ olsun. Hiperbol yöntemi (@lem:ands-hyperbola) ve $\lfloor y \rfloor = y - \frac12 - b(y)$ şunu verir:
$$ \sum_{n \le x} \tau(n) = 2 \sum_{n \le w} \Big\lfloor \frac xn \Big\rfloor - \lfloor w \rfloor^2 = 2x \sum_{n \le w} \frac1n - 2 \sum_{n \le w} b\Big( \frac xn \Big) - \lfloor w \rfloor - \lfloor w \rfloor^2 . $$
@thm:anzf-euler-maclaurin gereğince $\sum_{n \le w} \frac1n = \log w + \gamma - \frac{b(w)}{w} + O(w^{-2})$ olur. Ayrıca $\lfloor w \rfloor + \lfloor w \rfloor^2 = (\lfloor w \rfloor + \frac12)^2 - \frac14 = (w - b(w))^2 - \frac14$'tür. $2w \, b(w)$ terimleri birbirini götürür ve bölen problemindeki hata $-2 \sum_{n \le w} b(\frac xn) + O(1)$'dir. $n \le x^{1/3}$ olanlar son toplamda en çok $x^{1/3}$ verir. Öbür $n$'ler, $N$'den $\min(2N, w)$'ye uzanan $O(\log x)$ blokta bulunur. Orada $g(u) = \frac xu$ için $\frac{x}{4N^3} \le g''(u) \le \frac{2x}{N^3}$'tür. @lem:anex-fractional-sum gereğince, $\lambda = \frac{x}{4N^3}$ ve $R = 8$ ile, bir blok $O(x^{1/3} + (N^3 / x)^{1/2})$'dir. $N \le \sqrt x$ olduğundan ikinci terim en çok $x^{1/4}$'tür.

*Adım 2: çember.* Toplam, $\mathbb{Z}^2$'nin $w$ yarıçaplı diskteki noktalarını sayar. Eksenler üzerinde $1 + 4 \lfloor w \rfloor$ nokta, bunların dışında $4Q$ nokta vardır; burada $Q$, $m, n \ge 1$ olan noktaların sayısıdır. $v = \frac{w}{\sqrt2}$ ve $g(u) = \sqrt{x - u^2}$ olsun. İki koordinattan biri en çok $v$'dir, dolayısıyla
$$ Q = 2 \sum_{1 \le n \le v} \lfloor g(n) \rfloor - \lfloor v \rfloor^2 = 2 \sum_{1 \le n \le v} g(n) - 2 \sum_{1 \le n \le v} b(g(n)) - \lfloor v \rfloor - \lfloor v \rfloor^2 . $$
$[0, v]$ üzerinde $g'$ türevi monotondur ve 1 ile sınırlıdır. Kısmi toplama şunu verir:
$$ \sum_{1 \le n \le v} g(n) = \int_0^v g(u) \, du - b(v) g(v) + b(0) g(0) + \int_0^v b(u) g'(u) \, du = \frac{\pi x}{8} + \frac{v^2}{2} - v \, b(v) - \frac w2 + O(1) . $$
Burada ilk integral bir sektör ile bir üçgenin alanıdır, ikincisi ise bir kısmi integrasyonla $O(1)$'dir. Adım 1'deki gibi $\lfloor v \rfloor + \lfloor v \rfloor^2 = v^2 - 2v \, b(v) + O(1)$'dir. Demek ki $Q = \frac{\pi x}{4} - w - 2 \sum b(g(n)) + O(1)$ olur ve noktaların sayısı $1 + 4 \lfloor w \rfloor + 4Q = \pi x - 8 \sum b(g(n)) + O(1)$'dir. $-g''(u) = x (x - u^2)^{-3/2}$, $\frac1w$ ile $\frac{3}{w}$ arasında olduğundan, $\lambda = \frac1w$ ve $N \le w$ ile @lem:anex-fractional-sum lemması $O(w^{2/3} + w^{1/2}) = O(x^{1/3})$ verir.
:::

$x = 10^{10}$ için bölen hatası 622.6, çember hatası $-1078.9$'dur; $x^{1/3} = 2154.4$ ve $x^{1/4} = 316.2$'dir. @fig:anex-divisor-error daha küçük $x$'leri gösterir.

::: figure fig:anex-divisor-error {fig=t3-anex-divisor-error width=0.95}
$x \le 10^5$ için $\Delta(x) = \sum_{n \le x} \tau(n) - x \log x - (2\gamma - 1) x$ hatası ve $\pm x^{1/3}$ (kesikli) ile $\pm x^{1/4}$ eğrileri. En yüksek tepeler, çok sayıda böleni olan sayılardadır.
:::

Her iki problemde de $O_\varepsilon(x^{1/4 + \varepsilon})$ sınırı beklenir ve $\frac14$'ün altında hiçbir üs mümkün değildir. Huxley, $\log x$'in bir kuvvetiyle birlikte $\frac{131}{416} = 0.3149$ üssünü ispatladı [@huxley2003].

::: check chk:anex-uses
1. @thm:anex-zeta-half ispatında, hangi $N$ için bir bloğun sınırı iki testte de yaklaşık $t^{1/6}$'dır?
2. $t = N^{5.5}$ olsun. @lem:anex-dyadic-power ispatı hangi $k$ mertebesini kullanır ve lemma $N$'nin hangi kuvvetini kazandırır?
:::
