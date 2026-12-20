---
title: Çözümler
source: content/N1-calculus/02-sequences/solutions.md
source_hash: "76dc4202"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:seq-sequences
1. $-\tfrac12, \tfrac23, -\tfrac34, \tfrac45, -\tfrac56$.
2. $c_2 = 4 - 4 + 2 = 2$. Kural 2'yi 2'ye gönderir, bu yüzden dizi sabittir: $c_3 = c_{10} = 2$.
3. Örneğin $0, 1, 0, 1, \dots$ ve $0, 1, 1, 1, \dots$.
:::

::: answer chk:seq-limit-definition
1. $\lvert a_n - 2 \rvert = 1/(n + 1)$ ve $1/(n + 1) < 0.02$ eşitsizliği $n + 1 > 50$ demektir. Yani $N = 50$.
2. $\lvert (n - 1)/(2n) - \tfrac12 \rvert = 1/(2n)$. $\varepsilon > 0$ verildiğinde $N > 1/(2\varepsilon)$ alın; o zaman $n \ge N$ için $1/(2n) < \varepsilon$ olur.
3. Öyle bir $\varepsilon > 0$ vardır ki her $N$ için $\lvert a_n \rvert \ge \varepsilon$ olan bir $n \ge N$ bulunur. $a_n = 1 + 1/n$ için $\varepsilon = 1$ alın: her terimde $\lvert a_n \rvert > 1$ olur.
:::

::: answer chk:seq-unique-bounded
1. Limit tanımı yalnızca $\varepsilon > 0$ hakkında konuşur. $\varepsilon = \lvert L - M \rvert / 2$ seçimine izin vardır, çünkü $L \ne M$ olduğundan bu sayı pozitiftir.
2. $\lvert a_n - \tfrac12 \rvert = 21/(2(2n - 1))$ ve bu sayı $n \ge 6$ için 1'den küçüktür. $n \ge 6$ için $\lvert a_n \rvert < \tfrac32$ buluruz. İlk beş terim $11, 4, 2.6, 2, 1.67$'dir, bu yüzden $M = 11$ işe yarar.
3. Örneğin $0, 1, 2, 0, 1, 2, \dots$.
:::

::: answer chk:seq-limit-algebra
1. $\tfrac25$ ve $0$.
2. $(4 + 1)/(2 + 1) = \tfrac53$. Madde 3, $a_n^2 \to 4$ verir, madde 1 payın ve paydanın limitlerini verir, madde 4 de oranın limitini verir, çünkü payda $3 \ne 0$ değerine yakınsar.
3. $a_n = b_n = (-1)^n$. İkisi de ıraksar ve $a_n b_n = 1$ olur.
:::

::: answer chk:seq-limits-order
1. @prop:limit-preserves-le iki kez uygulanarak $0 \le a \le \tfrac12$ bulunur.
2. $(n - 1)/(n + 1) \le a_n \le (n + 1)/(n + 1) = 1$ ve iki sınır da 1'e yakınsar. Yani limit 1'dir.
3. Örneğin $a_n = 0$ ve $b_n = 1/n$.
:::

::: answer chk:seq-standard-limits
1. $(2^n + 3^n)/4^n = (1/2)^n + (3/4)^n \to 0$. $5^n$'e bölün: @prop:seq-power-over-exp ile $(1 + n/5^n)/(1 - n/5^n) \to 1$.
2. $h = 1/9$ ile $0.9 = 1/(1 + h)$ olduğundan $0.9^n < 1/(nh) = 9/n$ olur. Bu sayı $n > 900$ için $0.01$'den küçüktür, bu yüzden $N = 901$ işe yarar. En küçük $N$ ise 44'tür.
3. $n = 10$ için: $n^3 = 1000$ ve $1.5^{10} \approx 57.7$. $n = 30$ için: $n^3 = 27\,000$ ve $1.5^{30} \approx 191\,751$. $1.5^n$, $n = 24$'te öne geçer ve hep önde kalır.
:::

::: answer chk:seq-infinity
1. $n \ge 11$ için $n - 10 \ge 1$ olur, bu yüzden $n^2 - 10n = n(n - 10) \ge n$. $M$ verildiğinde $N > \max(11, M)$ alın.
2. $a_n = n + (-1)^n$ ve $b_n = n$. O zaman $a_n - b_n = (-1)^n$.
3. Terimler $1, 0, -3, 0, 5, 0, -7, \dots$ olur. Dizi sınırsızdır ama sonsuza ıraksamaz: 0'a eşit sonsuz sayıda terimi vardır.
:::

## Alıştırmalar

::: solution exr:seq-rational-limits
1. $(3 - 1/n)/(2 + 5/n^2) \to \tfrac32$.
2. $(1/n + 1/n^2)/(1 + 1/n^2) \to 0$.
3. $(2 - 1/\sqrt{n})/(1 + 3/n) \to 2$.
4. $(1/n - 2)^3/(1 + 1/n^2) \to (-2)^3 = -8$.
:::

::: solution exr:seq-epsilon-proofs
1. $\lvert a_n - 2 \rvert = 3/n$. $\varepsilon$ verildiğinde $N > 3/\varepsilon$ alın. $\varepsilon = 0.01$ için $n > 300$ gerekir, bu yüzden en küçük $N$ 301'dir.
2. $\lvert a_n - 1 \rvert = 2/(n^2 + 1) < 2/n$. $\varepsilon$ verildiğinde $N > 2/\varepsilon$ alın. $\varepsilon = 0.01$ için $n^2 + 1 > 200$ gerekir. $14^2 + 1 = 197$ ve $15^2 + 1 = 226$ olduğundan en küçük $N$ 15'tir.
3. $0 < 1/(n + \sqrt{n}) < 1/n$, bu yüzden $N > 1/\varepsilon$ işe yarar. $\varepsilon = 0.01$ için $n + \sqrt{n} > 100$ gerekir. $90 + \sqrt{90} \approx 99.5$ ve $91 + \sqrt{91} \approx 100.5$ olduğundan en küçük $N$ 91'dir.
:::

::: solution exr:seq-negation
1. Öyle bir $\varepsilon > 0$ vardır ki her $N$ için $\lvert a_n - L \rvert \ge \varepsilon$ olan bir $n \ge N$ bulunur.
2. $\varepsilon = 0.05$ alın. $n \ge 20$ için $1/n \le 0.05$ olur, bu yüzden $\lvert 1/n - 0.1 \rvert = 0.1 - 1/n \ge 0.05$. Herhangi bir $N$ verildiğinde $n = \max(N, 20)$ indisi en az $N$'dir ve $\lvert a_n - 0.1 \rvert \ge \varepsilon$ sağlar.
3. $\varepsilon = 0.01$ alın. Her terimde $\lvert 5 - 5.01 \rvert = 0.01 \ge \varepsilon$ olur.
:::

::: solution exr:seq-standard-limits
1. $r = 100/99$ ile @prop:seq-power-over-exp gereğince $0.99^n n^5 = n^5/(100/99)^n \to 0$.
2. @prop:seq-root-of-constant gereğince $\sqrt[n]{5} \to 1$; @prop:seq-nth-root-n ve @thm:limit-algebra gereğince $\sqrt[n]{n^2} = (\sqrt[n]{n})^2 \to 1$.
3. $n^3/3^n + (2/3)^n \to 0 + 0 = 0$.
4. $n/2^n \to 0$ olduğundan $(1 + n/2^n)/(1 - n/2^n) \to 1$.
:::

::: solution exr:seq-cesaro
1. $\varepsilon > 0$ olsun ve $k > K$ için $\lvert a_k - L \rvert < \varepsilon/2$ olmasını sağlayan bir $K$ alın. $C = \lvert a_1 - L \rvert + \dots + \lvert a_K - L \rvert$ olsun. $n > K$ için şu sağlanır:
$$ \lvert s_n - L \rvert \le \frac{1}{n} \sum_{k=1}^{K} \lvert a_k - L \rvert + \frac{1}{n} \sum_{k=K+1}^{n} \lvert a_k - L \rvert < \frac{C}{n} + \frac{n - K}{n} \cdot \frac{\varepsilon}{2} . $$
İkinci terim $\varepsilon/2$'den küçüktür. Birinci terim $n > 2C/\varepsilon$ için $\varepsilon/2$'den küçüktür. Yani $N > \max(K, 2C/\varepsilon)$ işe yarar.
2. $(-1)^n$ dizisinin kısmi toplamları $-1, 0, -1, 0, \dots$ olur, bu yüzden $s_n$ ya $0$ ya da $-1/n$ olur. Böylece $s_n \to 0$ olur, oysa $(-1)^n$ ıraksar.
:::

::: solution exr:seq-abs-limit
1. $\varepsilon$ verildiğinde $a_n \to L$ için işe yarayan $N$'yi alın. O zaman $n \ge N$ için $\big\lvert \lvert a_n \rvert - \lvert L \rvert \big\rvert \le \lvert a_n - L \rvert < \varepsilon$ olur.
2. $\lvert (-1)^n \rvert = 1 \to 1$, ama $(-1)^n$ ıraksar.
3. $\lvert a_n - 0 \rvert = \big\lvert \lvert a_n \rvert - 0 \big\rvert$, bu yüzden iki önerme aynı şeyi söyler.
:::

::: solution exr:seq-root-limit
$a > 0$ olsun. O zaman şu sağlanır:
$$ \lvert \sqrt{a_n} - \sqrt{a} \rvert = \frac{\lvert a_n - a \rvert}{\sqrt{a_n} + \sqrt{a}} \le \frac{\lvert a_n - a \rvert}{\sqrt{a}} . $$
$\varepsilon$ verildiğinde $n \ge N$ için $\lvert a_n - a \rvert < \varepsilon \sqrt{a}$ olmasını sağlayan bir $N$ alın. $a = 0$ olsun. $\varepsilon$ verildiğinde $n \ge N$ için $a_n < \varepsilon^2$ olmasını sağlayan bir $N$ alın. O zaman $0 \le \sqrt{a_n} < \varepsilon$ olur.
:::

::: solution exr:seq-sqrt-difference
1. $\sqrt{n + 1} - \sqrt{n} = 1/(\sqrt{n + 1} + \sqrt{n}) < 1/(2\sqrt{n})$ ve bu sayı 0'a yakınsar.
2. $n = 100$ için terim $\sqrt{10\,100} - 100 \approx 0.49876$ olur. Genel olarak şu sağlanır:
$$ \sqrt{n^2 + n} - n = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + 1/n} + 1} \to \frac{1}{2} , $$
burada @exr:seq-root-limit ve @thm:limit-algebra kullanılır.
3. İki maddede de her terim sonsuza ıraksar ve farkın limiti herhangi bir şey olabilir. $\infty - \infty$ biçimi belirsizdir (@sec:seq-infinity).
:::

::: solution exr:seq-squeeze-roots
1. $3^n \le 2^n + 3^n \le 2 \cdot 3^n$, bu yüzden $3 \le \sqrt[n]{2^n + 3^n} \le 3 \sqrt[n]{2} \to 3$.
2. $n \ge 1$ için $n^2 \le n^2 + 5 \le 6 n^2$. Yani $1 \le \sqrt[n]{n^2 + 5} \le \sqrt[n]{6} \, (\sqrt[n]{n})^2 \to 1$.
3. $5$, $3.0752$ ve $3.0000$.
:::

::: solution exr:seq-index-compute
1. $\lvert d_n - 1 \rvert = 10/n^2 < \varepsilon$ ifadesi $n^2 > 10/\varepsilon$ demektir. $\varepsilon = 1/10$ için: $n^2 > 100$, yani $N = 11$. $1/100$ için: $n^2 > 1000$ ve $31^2 = 961$, $32^2 = 1024$ olduğundan $N = 32$. $1/1000$ için: $n^2 > 10\,000$, yani $N = 101$.
2. `examples/N1/limits/index_test.go` içindeki `TestIndexExercise` testi $d_n$'yi `wobble` olarak tanımlar ve 11, 32 ile 101 değerlerini bulur.
3. 21, yani `max` artı 1 döndürür, çünkü $d_{20} = 1.025$ bandın dışındadır. Program yalnızca 20 terime bakmıştır. $n = 101$'den itibaren bütün terimler bandın içindedir, bu yüzden sonuç yakınsaklığa karşı hiçbir şey söylemez.
:::

::: solution exr:seq-even-odd
$\varepsilon > 0$ olsun. $k \ge K_1$ için $\lvert a_{2k} - L \rvert < \varepsilon$ olmasını sağlayan bir $K_1$, $k \ge K_2$ için $\lvert a_{2k+1} - L \rvert < \varepsilon$ olmasını sağlayan bir $K_2$ alın. $N = \max(2K_1, 2K_2 + 1)$ olsun. $n \ge N$ çiftse $n = 2k$ ve $k \ge K_1$ olur; $n \ge N$ tekse $n = 2k + 1$ ve $k \ge K_2$ olur. İki durumda da $\lvert a_n - L \rvert < \varepsilon$ olur. Örnek için $(-1)^n$ alın: çift indisli terimler 1'e, tek indisli terimler $-1$'e yakınsar.
:::

::: solution exr:seq-infinity-rules
1. $n \ge 6$ için $3n \le n^2/2$ olur, bu yüzden $n^2 - 3n \ge n^2/2$ ve $n + 1 \le 2n$. O zaman $(n^2 - 3n)/(n + 1) \ge (n^2/2)/(2n) = n/4$. $M$ verildiğinde $N > \max(6, 4M)$ alın.
2. $n^2/2^n \to 0$ ve $n^2/2^n > 0$ olduğundan, @prop:seq-reciprocal-infinity, madde 2 gereğince $2^n/n^2 \to \infty$ olur.
3. $b_n = n$ ile: $a_n = \sqrt{n}$ için $a_n/b_n \to 0$, $a_n = 5n$ için 5, $a_n = n^2$ için $\infty$ olur.
:::

::: hint exr:seq-nth-root-amgm
Bu $n$ sayının çarpımı $n$, toplamı $2\sqrt{n} + n - 2$'dir. Yani $\sqrt[n]{n} \le 1 + (2\sqrt{n} - 2)/n < 1 + 2/\sqrt{n}$. $n = 100$'de bu sınır $1.2$'dir, oysa $1 + \sqrt{2/99} \approx 1.142$: binom sınırı daha iyidir, çünkü $\sqrt{2} < 2$.
:::

::: hint exr:seq-golden-ratio
Terimler $1, 2, \tfrac32, \tfrac53, \tfrac85, \tfrac{13}{8}$'dir; bunlar Fibonacci sayılarının oranlarıdır. Madde 3 için $a_{n+1} - \varphi = 1/a_n - 1/\varphi = (\varphi - a_n)/(a_n \varphi)$ hesaplayın ve $a_n \varphi \ge \varphi$ olduğunu kullanın. Sonra tümevarımı ve $\lvert a_1 - \varphi \rvert < 1$ olduğunu kullanın ve @prop:geometric-sequence-limit ile bitirin.
:::

::: hint exr:seq-ratio-limit
$q < r < 1$ olan bir $r$ seçin. Bir $N$'den itibaren $a_{n+1} < r a_n$ olur, bu yüzden $n \ge N$ için $a_n \le a_N r^{n-N}$. $n^5/2^n$ dizisinin ardışık terim oranları $\tfrac12$'e yakınsar, $10^n/n!$ dizisininkiler ise $10/(n + 1) \to 0$ olur; bu yüzden iki limit de 0'dır. $1/n$ ve $n$ için oranlar 1'e yakınsar, limitler ise 0 ve $\infty$ olur.
:::

::: hint exr:seq-root-ratio
$0 < \varepsilon < q$ için, bir $N$'den itibaren $(q - \varepsilon) a_n < a_{n+1} < (q + \varepsilon) a_n$ olur. Yani $C_1, C_2 > 0$ sabitleriyle $C_1 (q - \varepsilon)^n \le a_n \le C_2 (q + \varepsilon)^n$. $n$. dereceden kökleri alın ve $\sqrt[n]{C} \to 1$ olduğunu kullanın. $\binom{2n}{n}$ dizisinin ardışık terim oranları $(2n + 2)(2n + 1)/(n + 1)^2 \to 4$ olur, bu yüzden limit 4'tür.
:::

::: hint exr:seq-sine-iteration
$a_2 = \sin a_1$'den itibaren terimler $(0, 1]$ içinde kalır ve azalır. Bölüm 3 böyle bir dizinin yakınsadığını ispatlar; limiti olan $a$, $\sin a = a$ eşitliğini sağlar, bu yüzden $a = 0$ olur. Sonra $1/a_{n+1}^2 - 1/a_n^2 \to \tfrac13$ olduğunu gösterin ve @exr:seq-cesaro sonucunu bu farklara uygulayın: $1/(n a_n^2) \to \tfrac13$.
:::
