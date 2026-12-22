---
title: Çözümler
source: content/N1-calculus/03-completeness/solutions.md
source_hash: "df7e8b82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpl-monotone
1. Evet, $a_1 = \tfrac12$ değerinden başlayarak kesin azalandır. Ortak paydada,
$$ a_n - a_{n+1} = \frac{n((n+1)^2 + 1) - (n+1)(n^2 + 1)}{(n^2 + 1)((n+1)^2 + 1)} = \frac{n^2 + n - 1}{(n^2 + 1)((n+1)^2 + 1)} > 0 . $$
2. $x_1 = 2$, $x_2 = \tfrac74 = 1.75$, $x_3 = \tfrac{97}{56} \approx 1.73214$. $\sqrt{3} \approx 1.73205$ ile karşılaştırın.
3. Tümevarımla $a_n < 4$: $a_n < 4$ ise $a_{n+1} < (4 + 4)/2 = 4$. Sonra $a_{n+1} - a_n = (4 - a_n)/2 > 0$, yani dizi artar. @thm:monotone-convergence gereğince dizi yakınsar ve limit $L = (L + 4)/2$ denklemini sağlar, yani $L = 4$.
:::

::: answer chk:cpl-number-e
1. $e_2 = \tfrac94 = 2.25$, $e_3 = \tfrac{64}{27} \approx 2.370$, $f_3 = \tfrac{256}{81} \approx 3.160$, $f_2 = \tfrac{27}{8} = 3.375$.
2. $n > 30\,000$ için $3/n < 10^{-4}$ olur, bu yüzden $n = 30\,001$ yeterlidir.
3. $n = 1$ için $f_{n-1} = f_0$ terimi tanımsızdır, çünkü $1/0$ içerir. Ayrıca $n^2 - 1 = 0$ olur.
:::

::: answer chk:cpl-subsequences
1. Evet, $n_k = 2k + 1$ ile. Evet, $n_k = k^2$ ile. Hayır, 2 indisi iki kez kullanılıyor.
2. $a_{4k+1} = \sin(2k\pi + \pi/2) = 1$ ve $a_{4k+3} = \sin(2k\pi + 3\pi/2) = -1$.
3. $1/n$ için her terim bir tepe terimidir, çünkü $n > m$ için $1/m > 1/n$ olur. $a_n = n$ için hiçbir terim tepe terimi değildir.
:::

::: answer chk:cpl-cauchy
1. Öyle bir $\varepsilon > 0$ vardır ki her $N$ için $\lvert a_m - a_n \rvert \ge \varepsilon$ olacak biçimde $m, n \ge N$ bulunur.
2. $N = 100$. $m, n \ge 100$ için hem $1/m$ hem $1/n$, $(0, \tfrac1{100}]$ içinde yer alır, bu yüzden farkları $\tfrac1{100}$'den küçüktür.
3. $\lvert a_{n+1} - a_n \rvert = 1/3^n$ olur, bu yüzden önerme $C = 1$ ve $r = \tfrac13$ ile uygulanır. Sonuç $\lvert a_5 - L \rvert \le 3^{-5} / (1 - \tfrac13) = \tfrac{1}{162}$ olur. Aslında $L = -\tfrac14$ ve $a_5 = -\tfrac{20}{81}$ olduğundan hata $\tfrac{1}{324}$'tür.
:::

::: answer chk:cpl-limsup
1. $\limsup a_n = 1$ ve $\liminf a_n = -1$.
2. $\sup_n a_n = a_2 = \tfrac32$ ve $\limsup a_n = 1$.
3. Hayır: @prop:limsup-characterization içindeki koşul 1 gereğince yalnızca sonlu sayıda terim $3.01$'i aşar. Evet, aşmak zorundadır: koşul 2 gereğince sonsuz sayıda terim $2.99$'u aşar.
:::

## Alıştırmalar

::: solution exr:cpl-recursions
1. Terimler $1, \tfrac73, \tfrac{25}{9}, \tfrac{79}{27}, \dots$ olur. $a_n < 3$ ise $a_{n+1} < (3 + 6)/3 = 3$, yani her $n$ için $a_n < 3$. Sonra $a_{n+1} - a_n = (6 - 2a_n)/3 > 0$. Limit $L = (L + 6)/3$ denklemini sağlar, yani $L = 3$.
2. $0 \le a_n < 3$ ise $0 < a_{n+1} < \sqrt{9} = 3$. Ayrıca $a_{n+1}^2 - a_n^2 = 6 + a_n - a_n^2 = (3 - a_n)(2 + a_n) > 0$. Limit $L^2 = 6 + L$ ve $L \ge 0$ koşullarını sağlar, yani $L = 3$.
3. $0 < a_n \le \tfrac12$ ise $0 < a_{n+1} = a_n \cdot a_n \le \tfrac12 a_n < a_n$. Dizi azalır ve alttan 0 ile sınırlıdır. Limit $L = L^2$ ve $L \le \tfrac12$ koşullarını sağlar, yani $L = 0$. Aslında $a_n = 2^{-2^{n-1}}$.
:::

::: solution exr:cpl-divergence
1. $a_{2k} = 2k/(2k + 1) \to 1$ ve $a_{2k+1} \to -1$.
2. $a_{3k} = \cos(2k\pi) = 1$ ve $a_{3k+1} = \cos(2k\pi + 2\pi/3) = -\tfrac12$.
3. $a_{8k} = 1/(8k) \to 0$ ve $a_{8k+2} = 1 + 1/(8k + 2) \to 1$.
4. $n$ tek sayı ise $\sin^2(n\pi/2) = 1$, yani $a_{2k+1} = 2k + 1$ sınırlı değildir. Yakınsak bir dizi sınırlıdır (@prop:convergent-bounded).
:::

::: solution exr:cpl-limsup-compute
1. Çift terimler $2 - 1/n$, 2'ye doğru yükselir; tek terimler $-(2 - 1/n)$, $-2$'ye doğru düşer. Bu yüzden $\sup_n a_n = \limsup a_n = 2$ ve $\inf_n a_n = \liminf a_n = -2$ olur; 2 de $-2$ de bir terim değildir.
2. $n(n+1)/2$ üssü $n = 1, 2$ için tek, $n = 3, 4$ için çifttir ve örüntü periyodu 4 olarak tekrarlanır. Terimler $-1, -1, 1, 1, -1, -1, \dots$ olur. Bu yüzden $\sup = \limsup = 1$ ve $\inf = \liminf = -1$ olur, hepsine ulaşılır.
3. Terimler $2, 3, 0, \tfrac54, \tfrac{12}{5}, 0, \tfrac87, \tfrac94, 0, \dots$ olur. Supremum $a_2 = 3$, infimum 0'dır ve ikisi de birer terimdir. $r_n = 2$ olan terimler 2'ye yakınsar ve her terim en çok $2(1 + 1/n)$ olur, bu yüzden @prop:limsup-characterization gereğince $\limsup a_n = 2$. $r_n = 0$ olan terimler 0'dır, bu yüzden $\liminf a_n = 0$.
:::

::: solution exr:cpl-cauchy-check
1. Cauchy: $m, n \ge N$ için $\lvert a_m - a_n \rvert = \lvert 1/m - 1/n \rvert < 1/N$ olur ve bu, $N > 1/\varepsilon$ iken $\varepsilon$'dan küçüktür.
2. Cauchy değil: her $n$ için $\lvert a_{n+1} - a_n \rvert = 2$ olur, bu yüzden $\varepsilon = 1$ için hiçbir $N$ yoktur.
3. Cauchy: $a_{n+1} - a_n = 1/(n+1)! \le 1/2^n$, çünkü tümevarımla $(n+1)! \ge 2^n$. $C = 1$ ve $r = \tfrac12$ ile @prop:cpl-geometric-steps uygulanır.
4. Cauchy değil: $a_{2n} - a_n$, her biri en az $1/\sqrt{2n}$ olan $n$ terimin toplamıdır, bu yüzden en az $\sqrt{n/2} \ge 1/\sqrt{2}$ olur. Bu yüzden $\varepsilon = \tfrac12$ için hiçbir $N$ yoktur.
:::

::: solution exr:cpl-e-variants
1. $(1 + 1/n)^{2n} = e_n^2 \to e^2$.
2. $(1 + 1/n)^{n+5} = e_n (1 + 1/n)^5 \to e \cdot 1 = e$.
3. $n \ge 2$ için $(1 - 1/n)^n = \bigl( n/(n-1) \bigr)^{-n} = \bigl( 1 + 1/(n-1) \bigr)^{-n} = 1/f_{n-1} \to 1/e$.
4. $g_n = (1 + 1/(2n))^n$ olsun. O zaman $g_n^2 = (1 + 1/(2n))^{2n} = e_{2n}$, yani $(e_n)$ dizisinin bir alt dizisidir. Bu yüzden @prop:cpl-subsequence-limit gereğince $g_n^2 \to e$. @exr:seq-root-limit gereğince $g_n \to \sqrt{e}$.
:::

::: solution exr:cpl-e-bounds
1. $e > e_6 \approx 2.5216 > 2.5$; $e_5 \approx 2.4883$ terimi yetmez. $e < f_5 = (6/5)^6 = 46656/15625 \approx 2.9860 < 3$; $f_4 \approx 3.0518$ terimi yetmez.
2. $f_n - e_n = e_n / n < 3/n$ olur, bu yüzden $n \ge 3000$ yeterlidir. Kesin fark $e_n / n$ ile bakıldığında böyle en küçük $n$ 2718'dir.
3. İki dizi de kesin monotondur, bu yüzden $e_n < e_{n+1} \le e$ ve $e \le f_{n+1} < f_n$. Dolayısıyla $e$, her $e_n$'den ve her $f_n$'den farklıdır.
:::

::: solution exr:cpl-heron-compute
1. $3, \tfrac{19}{6}, \tfrac{721}{228}, \tfrac{1039681}{328776}$. İlkinden sonraki her $p/q$ için $p^2 - 10 q^2 = 1$ olur, bu yüzden sapmalar $-1$, $\tfrac1{36}$, $\tfrac1{51984}$ ve $1/108093658176 \approx 9.3 \times 10^{-12}$ olur.
2. $2, \tfrac94, \tfrac{161}{72}, \tfrac{51841}{23184}$; $p^2 - 5q^2 = 1$ ve sapmalar $-1$, $\tfrac1{16}$, $\tfrac1{5184}$ ve $1/537497856$.
3. $1, \tfrac{11}{2}, \tfrac{161}{44} \approx 3.659, \tfrac{45281}{14168} \approx 3.196$. $x_1 = 1$ değeri $\sqrt{10}$'un çok altında olduğundan $c/x_1 = 10$ çok üstündedir ve ortalama olan $5.5$ hedefi aşar. Üç adım terimi $3.2$'nin altına indirir ve bundan sonra her adım hatanın karesini alır.
4. $n \ge 2$ için $x_n \ge \sqrt{c}$, bu yüzden @eq:cpl-heron-error içinde $2 x_n \ge 2 \sqrt{c}$. $c = 10$ için: $x_3 - \sqrt{10} \approx 3.04 \times 10^{-6}$, bu yüzden $x_4 - \sqrt{10} \le (3.04 \times 10^{-6})^2 / 6.32 \approx 1.5 \times 10^{-12}$. Gerçekten $x_4 = 3.16227766016984\dots$ ve $\sqrt{10} = 3.16227766016838\dots$ olur, yani $x_4$'ün 11 doğru ondalık basamağı vardır.
:::

::: solution exr:cpl-pell-recursion
1. $0, \tfrac12, \tfrac25, \tfrac5{12}, \tfrac{12}{29}, \tfrac{29}{70}$. Monoton değildir: terimler yukarı, aşağı, yukarı, aşağı gider.
2. $0 \le a_n \le \tfrac12$ ise $2 \le 2 + a_n \le \tfrac52$ ve $\tfrac25 \le a_{n+1} \le \tfrac12$ olur. Sonra $a_{n+1} - a_n = \dfrac{1}{2 + a_n} - \dfrac{1}{2 + a_{n-1}} = \dfrac{a_{n-1} - a_n}{(2 + a_n)(2 + a_{n-1})}$ ve payda en az 4'tür.
3. Tümevarımla $\lvert a_{n+1} - a_n \rvert \le 4^{-(n-1)} \lvert a_2 - a_1 \rvert = 2 \cdot 4^{-n}$. Bu yüzden $C = 2$ ve $r = \tfrac14$ ile @prop:cpl-geometric-steps uygulanabilir. $L \in [0, \tfrac12]$ limiti $L(2 + L) = 1$ denklemini sağlar, yani $L = \sqrt{2} - 1 \approx 0.41421$. $\tfrac{29}{70} \approx 0.41429$ ile karşılaştırın.
:::

::: solution exr:cpl-nested-roots
$L = \tfrac12 (1 + \sqrt{1 + 4c})$ olsun; bu, $L^2 = c + L$ denkleminin pozitif köküdür. $L^2 > c$ olduğundan $a_1 = \sqrt{c} < L$ ve $a_n < L$ ise $a_{n+1} = \sqrt{c + a_n} < \sqrt{c + L} = L$ olur. Sonra $a_2 = \sqrt{c + \sqrt{c}} > a_1$ ve $a_n > a_{n-1}$ ise $a_{n+1} = \sqrt{c + a_n} > \sqrt{c + a_{n-1}} = a_n$ olur. Yani dizi artar ve $L$ ile sınırlıdır. $M$ limiti $M^2 = c + M$ ve $M \ge \sqrt{c} > 0$ koşullarını sağlar, bu yüzden $M = L$. $c = 6$ için limit 3, $c = 12$ için 4'tür.
:::

::: solution exr:cpl-subsequence-tests
1. $(a_n)$ artan olsun ve $a_{n_k} \to L$ olsun. Alt dizi artar, bu yüzden her $k$ için $a_{n_k} \le L$. Her $n$ için $n_k \ge n$ olan bir $k$ vardır ve o zaman $a_n \le a_{n_k} \le L$. Yani $(a_n)$ üstten sınırlıdır ve @thm:monotone-convergence gereğince yakınsar. Limiti, @prop:cpl-subsequence-limit gereğince alt dizinin limiti $L$'ye eşittir.
2. $a_n \not\to L$ olsun. O zaman öyle bir $\varepsilon > 0$ vardır ki sonsuz sayıda $n$ için $\lvert a_n - L \rvert \ge \varepsilon$ olur. Bu terimler sınırlı bir alt dizi oluşturur ve bu alt dizinin @thm:bolzano-weierstrass gereğince yakınsak bir alt dizisi vardır; limitine $x$ diyelim. O zaman @prop:limit-preserves-le gereğince $\lvert x - L \rvert \ge \varepsilon$. Bu, $(a_n)$ dizisinin limiti $L$'den farklı yakınsak bir alt dizisidir; çelişki.
3. $a_n$, tek $n$ için $n$, çift $n$ için 0 olsun. Yakınsak bir alt dizi sınırlıdır, bu yüzden bir $k$'dan itibaren yalnızca çift indisleri kullanır ve 0'a yakınsar. Ama $(a_n)$ ıraksar.
:::

::: solution exr:cpl-limsup-sum
1. Her $n$ ve $k \ge n$ için $a_k + b_k \le S_n(a) + S_n(b)$ olur; burada $S_n$ kuyruğun supremumudur. Bu yüzden $S_n(a + b) \le S_n(a) + S_n(b)$. $n \to \infty$ alın.
2. $a_n = (-1)^n$ ve $b_n = -(-1)^n$. O zaman $a_n + b_n = 0$, yani sol taraf 0, sağ taraf 2'dir.
3. $b_n \to b$ olsun; o zaman $\limsup b_n = b$ ve $\limsup (-b_n) = -b$. Madde 1, $\limsup (a_n + b_n) \le \limsup a_n + b$ verir. Madde 1'i $a_n = (a_n + b_n) + (-b_n)$ yazılışına uygularsak $\limsup a_n \le \limsup (a_n + b_n) - b$ elde ederiz.
4. Her $n$ için $\inf \{ a_k : k \ge n \} = -\sup \{ -a_k : k \ge n \}$. $n \to \infty$ alın.
:::

::: solution exr:cpl-subsequential-limits
1. $E = \{-1, 1\}$; $E = \{0\}$; $E = \{0, 1, 2\}$.
2. @prop:cpl-limsup-subsequence gereğince $\limsup a_n \in E$ ve her $x \in E$ için $x \le \limsup a_n$.
3. İndisleri adım adım seçin. $x_k \in E$ olduğundan bir alt dizi $x_k$'ya yakınsar, bu yüzden sonsuz sayıda $n$ için $\lvert a_n - x_k \rvert < 1/k$ olur. $n_k > n_{k-1}$ bunlardan biri olsun. O zaman $\lvert a_{n_k} - x \rvert \le 1/k + \lvert x_k - x \rvert \to 0$, yani $x \in E$.
4. $j/q$ kesirlerini $q = 1, 2, 3, \dots$ ve $j = 0, 1, \dots, q$ için şu sırayla sıralayın: $0, 1, 0, \tfrac12, 1, 0, \tfrac13, \tfrac23, 1, \dots$. $[0, 1]$ içindeki her rasyonel sayı sonsuz kez görünür, bu yüzden $E$ içindedir. Her $x \in [0, 1]$, $[0, 1]$ içindeki rasyonel sayıların bir limitidir (@thm:reals-rationals-dense), bu yüzden madde 3 gereğince $x \in E$. Bütün terimler $[0, 1]$ içinde yer alır, bu yüzden $E \subseteq [0, 1]$.
:::

::: solution exr:cpl-mct-implies-complete
$A$ boş olmayan ve $b$ üst sınırına sahip bir küme olsun ve $a \in A$ seçin. $c_0 = a$ ve $d_0 = b$ olacak biçimde $[c_k, d_k]$ aralıklarını kurun. İki özelliği koruyun: $d_k$, $A$'nın bir üst sınırıdır ve $A$'nın bir elemanı $c_k$'dan küçük değildir. $m$ orta nokta olsun. $m$ bir üst sınırsa $[c_{k+1}, d_{k+1}] = [c_k, m]$ alın; değilse $[m, d_k]$ alın. İki özellik yine geçerlidir ve $d_k - c_k = (b - a)/2^k$.

$(c_k)$ dizisi artar ve $b$ ile üstten sınırlıdır, bu yüzden bir $s$ değerine yakınsar. $(-d_k)$ dizisi artar ve $-a$ ile üstten sınırlıdır, bu yüzden $(d_k)$ bir $t$ değerine yakınsar. Arşimet özelliği gereğince $1/2^k \le 1/k \to 0$, bu yüzden $t - s = \lim (d_k - c_k) = 0$.

Şimdi $s$ bir üst sınırdır: her $x \in A$ ve her $k$ için $x \le d_k$ olur, bu yüzden $x \le t = s$. Ve $s$'den küçük hiçbir $u$ üst sınır değildir: $c_k > u$ olan bir $k$ alın; $A$'nın bir $x$ elemanı için $x \ge c_k > u$ olur. Yani $s = \sup A$.
:::

::: hint exr:cpl-cauchy-implies-complete
$c_k$ ve $d_k$ dizilerini @exr:cpl-mct-implies-complete çözümündeki gibi kurun. $m > n$ için hem $c_m$ hem $c_n$, $[c_n, d_n]$ içindedir, bu yüzden $\lvert c_m - c_n \rvert \le (b - a)/2^n$. Arşimet özelliği gereğince $(c_k)$ bir Cauchy dizisidir, bu yüzden bir $s$ değerine yakınsar. O zaman $d_k = c_k + (b - a)/2^k \to s$ olur ve o çözümün son paragrafı $s = \sup A$ olduğunu gösterir.
:::

::: solution exr:cpl-root-test-limsup
1. $q < 1$ ise $q < r < 1$ olan bir $r$ seçin. @prop:limsup-characterization içindeki koşul 1, $\varepsilon = r - q$ ile $n \ge N$ için $\sqrt[n]{a_n} < r$, yani $a_n < r^n$ verir. Seri, geometrik seriyle karşılaştırmayla yakınsar (@thm:comparison-test). $q > 1$ ise koşul 2, $\varepsilon = q - 1$ ile sonsuz sayıda $n$ için $\sqrt[n]{a_n} > 1$, yani $a_n > 1$ verir. O zaman $a_n \not\to 0$ olur ve seri @prop:ser-terms-to-zero gereğince ıraksar.
2. Kökler çift $n$ için $\tfrac12$, tek $n$ için $\tfrac13$'tür, bu yüzden limitleri yoktur ve $q = \tfrac12 < 1$. Seri yakınsar. Oran testi de karar vermez: $a_{n+1}/a_n$, çift $n$ için $(2/3)^n / 3$, tek $n$ için $(3/2)^n / 2$'dir.
:::

::: hint exr:cpl-sin-n-dense
Güvercin yuvası adımı, bir $m$ tam sayısı için $\lvert (l - k) - 2\pi m \rvert < 2\pi / N$ olacak biçimde $k < l$ tam sayılarını verir. $h = l - k$ ve $\delta = h - 2\pi m$ olsun. O zaman $\pi$ irrasyonel olduğu için $\delta \ne 0$ olur ve her $j$ için $\sin(n + jh) = \sin(n + j\delta)$. $j = 1, 2, 3, \dots$ için $j\delta$ noktaları, uzunluğu $2\pi$ olan bir aralığı $2\pi/N$'den kısa adımlarla geçer. Bu yüzden her $t$ için $\sin(jh)$ ile $\sin t$ arasındaki uzaklığın en fazla $2\pi/N$ olduğu bir $jh$ vardır, çünkü $\lvert \sin x - \sin y \rvert \le \lvert x - y \rvert$. $N$'yi büyütün ve indisleri artan seçin.
:::
