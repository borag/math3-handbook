---
title: Çözümler
source: content/N1-calculus/15-power-series/solutions.md
source_hash: "bccb2008"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ps-radius
1. Katsayıların oranı $\frac{(n + 1)^2}{3 n^2} \to \tfrac13$ olur, bu yüzden @prop:ps-ratio-radius gereğince $R = 3$'tür.
2. $R = 2$. $x = 4$ için $\sum \frac1n$ serisi ıraksar, $x = 0$ için $\sum \frac{(-1)^n}{n}$ serisi yakınsar. Bu yüzden aralık $[0, 4)$'tür.
3. Hayır, @lem:ps-domination gereğince.
:::

::: answer chk:ps-uniform
1. $\bigl|\frac{x^4}{1 - x}\bigr| \le \frac{0.2^4}{0.8} = 0.002$.
2. $[-\tfrac12, \tfrac12]$ üzerinde $|x^n/n| \le 2^{-n}$ olur ve M-testi (@thm:weierstrass-m-test) düzgün yakınsaklığı verir. $[-1, 0]$ üzerinde terimler işaret değiştirir ve büyüklükçe azalır. Bu yüzden @eq:ser-alternating-bound gereğince $n$ terimden sonraki kuyruk en çok $1/(n + 1)$ olur ve yakınsaklık düzgündür.
3. Bu, düzgün yakınsaklığı yalnızca $r < 1$ için $[-r, r]$ üzerinde verir ve böyle bir aralık $-1$'i içermez. Madde 2 ile @thm:uniform-limit-continuous süreklilik sonucunu verir.
:::

::: answer chk:ps-termwise
1. $|x| < 1$ için $\frac{2}{(1 - x)^3} = \sum_{n=0}^\infty (n + 2)(n + 1) x^n$.
2. @eq:ps-coefficient gereğince $f^{(5)}(0) = 5! \, c_5 = 120 \cdot 36 = 4320$.
3. $|t| < 1$ için $\frac{1}{1 - t^2} = \sum t^{2n}$ olur ve @prop:ps-integrate $\sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1}$ sonucunu verir.
:::

::: answer chk:ps-taylor-series
1. @cor:ps-uniqueness gereğince $\frac{1}{2 - x} = \sum_{n=0}^\infty \frac{x^n}{2^{n+1}}$ ve yarıçap 2'dir.
2. 1'deki türevler $1, 3, 6, 6$'dır, bu yüzden $x^3 = 1 + 3(x - 1) + 3(x - 1)^2 + (x - 1)^3$.
3. $M = 1$ ve $K = 2$ ile @thm:taylor-series-converges gereğince $f = 0$.
:::

::: answer chk:ps-binomial
1. $(1 + x)^{1/3} = 1 + \frac{x}{3} - \frac{x^2}{9} + \frac{5 x^3}{81} - \cdots$.
2. $(1 + u)^{-1/2} = 1 - \frac{u}{2} + \frac{3 u^2}{8} - \cdots$. $u = -x^2$ ile bu, $|x| < 1$ için $1 + \frac{x^2}{2} + \frac{3 x^4}{8} + \cdots$ verir.
3. 9 noktası 1 yarıçapının dışındadır. $\sqrt{10} = 3 \sqrt{1 + 1/9}$ yazın ve seriyi $x = \frac19$ için kullanın.
:::

::: answer chk:ps-abel
1. $\sum 1$ ıraksar ve $\frac{1}{1 - x} \to \infty$.
2. Limit $\frac12$'dir ve $\sum (-1)^n$ ıraksar.
3. Döngü $2k + 1 \le 110/\log_{10} 5 \approx 157.4$ olduğu sürece çalışır, bu yüzden $K_5 = 79$ terim gerekir.
:::

::: answer chk:ps-product
1. $x^n$ katsayısı, $k \le n$ koşulunu sağlayan çift $k$ sayısıdır. Bu sayı $n = 0, 1, 2, 3$ için $1, 1, 2, 2$ olur.
2. $e_n = e_{n-1} - e_{n-2}$ bağıntısı $1, 1, 0, -1$ verir.
3. @prop:ps-product gereğince yarıçap en az 2'dir. Daha büyük de olabilir: $\frac{1 - x/3}{1 - x/2}$ ve $\frac{1 - x/2}{1 - x/3}$ ifadelerinin yarıçapları 2 ve 3'tür ve çarpımları 1'dir.
:::

## Alıştırmalar

::: solution exr:ps-radii
1. Katsayıların oranı $\frac{n}{3(n + 1)} \to \frac13$ olur, bu yüzden $R = 3$.
2. $\frac{c_{n+1}}{c_n} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} \to \frac1e$, bu yüzden $R = e$.
3. Seri, $\sum (x^3/8)^n$ geometrik serisidir. Ancak ve ancak $|x^3| < 8$, yani $|x| < 2$ ise yakınsar. Bu yüzden $R = 2$.
4. $x \ne 0$ için iki terimin mutlak değerlerinin oranı $\frac{x^2}{(2n + 2)(2n + 3)} \to 0$ olur, bu yüzden @thm:ratio-test $R = \infty$ verir.
:::

::: solution exr:ps-interval-ends
1. $R = 1$ ve merkez $-1$'dir. $x = 0$ için $\sum 1/\sqrt n$ serisi @prop:p-series gereğince ıraksar, $x = -2$ için $\sum (-1)^n/\sqrt n$ serisi @thm:alternating-series-test gereğince yakınsar. Aralık $[-2, 0)$'dır.
2. $R = 1$ ve $x = \pm 1$ için $n (\pm 1)^n$ terimleri 0'a yakınsamaz. Aralık $(-1, 1)$'dir.
3. $R = 4$ ve $x = \pm 4$ için seri $\sum (\pm 1)^n/n^2$ olur ve mutlak yakınsar. Aralık $[-4, 4]$'tür.
:::

::: solution exr:ps-coefficients
1. $|x| < 1$ için $f(x) = \sum (-1)^n x^{2n}$. $x^3$'ün katsayısı 0'dır, bu yüzden $f'''(0) = 0$. $x^{10}$'un katsayısı $(-1)^5 = -1$'dir, bu yüzden $f^{(10)}(0) = -10! = -3\,628\,800$.
2. $|x| < 1$ için $g(x) = \sum_{n \ge 2} x^n$. $x^5$'in katsayısı 1'dir, bu yüzden $g^{(5)}(0) = 5! = 120$.
:::

::: solution exr:ps-differentiate-geometric
1. @thm:power-series-differentiable gereğince $\sum_{n \ge 1} n x^{n-1} = \frac{1}{(1 - x)^2}$. $x$ ile çarpın ve $x = \frac12$ koyun.
2. $\sum n x^n = \frac{x}{(1 - x)^2}$ serisinin türevini alın:
$$ \sum_{n \ge 1} n^2 x^{n-1} = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} . $$
$x$ ile çarpın. $x = \frac12$ için toplam $\frac{(1/2)(3/2)}{1/8} = 6$ olur.
:::

::: solution exr:ps-artanh
1. $L(-x) = -\sum \frac{x^n}{n}$, bu yüzden $L(x) - L(-x) = \sum \frac{(-1)^{n+1} + 1}{n} x^n$ olur. Bu serinin katsayısı tek $n$ için $\frac2n$, çift $n$ için 0'dır.
2. $L(\frac13) - L(-\frac13) = \ln \frac43 - \ln \frac23 = \ln 2$.
3. Her terim kendinden öncekinin en çok $\frac19$'u kadardır. Bu yüzden kuyruk, atlanan ilk terim çarpı $1 + \frac19 + \frac{1}{81} + \dots = \frac98$ değerini aşmaz. Sınır $N = 9$ için $1.02 \times 10^{-10}$, $N = 10$ için $1.02 \times 10^{-11}$ olur, yani 10 terim yeter. Toplamları $0.6931471805498\ldots$ ve hata $1.01 \times 10^{-11}$'dir. @ex:ps-ln2 içindeki 20 terim yalnızca $4.6 \times 10^{-8}$ verir, çünkü o serinin oranı $\frac12$'dir.
:::

::: solution exr:ps-ratio-not-enough
1. Çift $n$ için $\frac{c_{n+1}}{c_n} = \frac{1}{3^n} \to 0$. Tek $n$ için $\frac{c_{n+1}}{c_n} = 3^{n+1} \to \infty$. Bu yüzden oranların limiti yoktur.
2. $\sqrt[n]{c_n}$ çift $n$ için 3, tek $n$ için 1'dir. Bu yüzden $R = \frac13$.
3. $x = \pm \frac13$ için çift $n$'li terimler 1'dir, bu yüzden seri iki uç noktada da ıraksar.
:::

::: solution exr:ps-cube-root
1. $\bigl(\frac54\bigr)^3 \cdot \frac{128}{125} = \frac{125}{64} \cdot \frac{128}{125} = 2$.
2. Katsayılar $1, \frac13, -\frac19, \frac{5}{81}, -\frac{10}{243}$'tür ve sonraki ikisi $\frac{22}{729}$ ile $-\frac{154}{6561}$'dir. $\binom{1/3}{n+1} = \binom{1/3}{n} \cdot \frac{1/3 - n}{n + 1}$ olduğundan ve çarpan $n \ge 1$ için negatif olup mutlak değeri 1'den küçük olduğundan, terimler işaret değiştirir ve azalır. @thm:alternating-series-test gereğince hata, atlanan ilk terimi aşmaz.
3. $S_n$, $x^n$'e kadar olan terimlerin toplamı olsun. $\frac54 S_n$'nin hatası en çok $\frac54 \bigl|\binom{1/3}{n+1}\bigr| x^{n+1}$'dir. Bu değer $n = 4$ için $3.0 \times 10^{-10}$, $n = 5$ için $5.6 \times 10^{-12}$ olur. Bu yüzden altı terim yeter ve
$$ \frac54 S_5 = \frac{23069843443}{18310546875} = 1.2599210499003\ldots , $$
burada gerçek hata $5.5 \times 10^{-12}$'dir.
:::

::: solution exr:ps-ode
1. @thm:power-series-differentiable ve @cor:ps-uniqueness gereğince $y' = y$ denklemi $(n + 1) c_{n+1} = c_n$ demektir. $c_0 = 1$ ile bu, $c_n = \frac{1}{n!}$ verir; bu serinin yarıçapı $R = \infty$'dur ve seri bir çözümdür.
2. $y'' = -y$ denklemi $c_{n+2} = -\frac{c_n}{(n + 2)(n + 1)}$ demektir. Birinci durumda $c_{2k+1} = \frac{(-1)^k}{(2k + 1)!}$ ve $c_{2k} = 0$, ikinci durumda $c_{2k} = \frac{(-1)^k}{(2k)!}$ ve $c_{2k+1} = 0$ bulunur. İkisinde de $R = \infty$'dur.
:::

::: solution exr:ps-machin
1. Fonksiyon $(K_5, K_{239}, E)$ üçlüsünü $n = 10$ için $(14, 4, 260)$, $n = 100$ için $(79, 23, 1376)$ ve $n = 1000$ için $(722, 212, 12\,420)$ olarak döndürür. Döngü, $t = \lfloor S/m^{2k+1} \rfloor = 0$ olunca, yani $m^{2k+1} > S$ olan en küçük $k$ için durur. Bu yüzden $2K_m + 1 \approx (n + g)/\log_{10} m$. $n = 1000$ ve $g = 10$ için bu, $1010/1.398 \approx 722.5$ ve $1010/4.757 \approx 212.3$ öngörür.
2. $E = 16(K_5 + 1) + 4(K_{239} + 1)$ değeri $12(n + g)$ gibi büyür, $n = 10^6$ için yaklaşık $1.2 \times 10^7$ olur, yani $E/10^g \approx 10^{-3}$. 9. adım yalnızca $n$. basamaktan sonraki $g$ basamak, $10^g$'nin bir katına $E$ kadar yakınsa bozulur ve bu nadirdir. O zaman `Pi` `ErrUndecided` döndürür ve daha büyük bir $g$ karar verir.
3. $b_k = \frac{1}{2k + 1}$ terimleri dışbükeydir, bu yüzden $R_K = b_K - b_{K+1} + \cdots$ kuyrukları azalır ve $R_K + R_{K+1} = b_K$ eşitliği $R_K \ge \frac{b_K}{2}$ verir. $K$ terimin hatası en az $\frac{2}{2K + 1}$'dir, bu yüzden 1000 basamak için $K > 10^{1000}$ gerekir.
:::

::: solution exr:ps-fibonacci
1. $\frac{F_{n+2}}{F_{n+1}} \to \varphi$, bu yüzden @prop:ps-ratio-radius gereğince $R = \frac{1}{\varphi}$.
2. $1 - x - x^2$'nin kökleri $\frac{-1 \pm \sqrt 5}{2}$'dir, yani $0.618\ldots$ ve $-1.618\ldots$. Ayrıca $\frac{\sqrt 5 - 1}{2} = \frac{2}{1 + \sqrt 5} = \frac{1}{\varphi}$. @ex:ps-fibonacci gereğince toplam, $|x| < \frac{1}{\varphi}$ için $\frac{1}{1 - x - x^2}$'dir. Seri $\frac{1}{\varphi}$ noktasında $s$ toplamıyla yakınsasaydı, terimler pozitif olduğundan $0 < x < \frac{1}{\varphi}$ için $\frac{1}{1 - x - x^2} \le s$ olurdu. Ama $x \to \frac{1}{\varphi}$ iken $1 - x - x^2 \to 0^+$.
:::

::: hint exr:ps-binomial-end
1. $\binom{1/2}{n+1} = \binom{1/2}{n} \frac{1/2 - n}{n + 1}$ ve $\bigl|\binom{1/2}{n}\bigr| \le \frac{1}{2n}$ eşitsizliğini kullanın, sonra @thm:alternating-series-test ve @thm:abel teoremlerini uygulayın. 2. $0 < y < 1$ için $\sum_{n=1}^N \bigl|\binom{1/2}{n}\bigr| y^n \le 1 - \sqrt{1 - y} \le 1$ olur. Bu yüzden $x = -1$ noktasındaki kısmi toplamlar azalır ve en az 0 kalır. Sonra @thm:abel teoremini kullanın.
:::

::: hint exr:ps-log2-direct
$\frac{1}{1 + t} = \sum_{k=0}^{n-1} (-t)^k + \frac{(-t)^n}{1 + t}$. $[0, 1]$ üzerinde integral almak $\ln 2 = \sum_{k=0}^{n-1} \frac{(-1)^k}{k + 1} + (-1)^n \int_0^1 \frac{t^n}{1 + t} \, dt$ verir ve $0 \le \int_0^1 \frac{t^n}{1 + t} \, dt \le \int_0^1 t^n \, dt = \frac{1}{n + 1}$.
:::

::: hint exr:ps-recenter
$(a + h)^n$ ifadesini binom teoremiyle açın. Mutlak değerlerin çift serisinin toplamı $\sum |c_n| (|a| + |h|)^n < \infty$ olur, bu yüzden iki sırayla da toplanabilir [@knopp1990]. Sonra @cor:ps-smooth sonucunu $h \mapsto f(a + h)$ fonksiyonuna uygulayın.
:::

::: hint exr:ps-harmonic-product
1. $\sum x^n$ ve $\sum n x^n$ ile karşılaştırın. 2. Toplam $\frac{\ln 2}{1/2} = 2 \ln 2 \approx 1.3863$'tür. 3. $H_0 = 0$ ile $(1 - x) \sum H_n x^n$ serisinin katsayıları $H_n - H_{n-1} = \frac1n$ olur. Bu yüzden $(1 - x) \sum H_n x^n = \sum_{n \ge 1} \frac{x^n}{n}$ ve bu serinin türevi $\frac{1}{1 - x}$'tir. $-\ln(1 - x)$'in türeviyle karşılaştırın ve @prop:zero-derivative-constant önermesini kullanın.
:::

::: hint exr:ps-tauber
$s_N = \sum_{n \le N} c_n$ olsun. O zaman $s_N - f(x) = \sum_{n \le N} c_n (1 - x^n) - \sum_{n > N} c_n x^n$. Birinci toplam için $1 - x^n \le n(1 - x)$ eşitsizliğini, ikinci toplamda büyük $n$ için $|c_n| \le \varepsilon/n$ eşitsizliğini kullanın ve $x = 1 - \frac1N$ koyun. $n c_n \to 0$ olduğundan $\frac1N \sum_{n \le N} n |c_n|$ ortalaması 0'a yakınsar. Alıştırmanın ikinci yarısı için $n$ bir tam kare iken $c_n = \frac1n$, diğer durumlarda $c_n = 0$ alın.
:::
