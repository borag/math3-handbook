---
title: Çözümler
source: content/N1-calculus/05-continuity/solutions.md
source_hash: "2399e2b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cont-function-limits
1. $|(5 - 3x) - (-7)| = 3|x - 4|$, bu yüzden $\delta = \varepsilon/3$ işe yarar ve $\varepsilon = 0.03$ için $\delta = 0.01$ olur.
2. Soldan limit $-1$'dir, çünkü $x < 0$ için $|x|/x = -1$. Sağdan limit $1$'dir. İkisi farklıdır, bu yüzden limit yoktur (@prop:cont-two-sides).
3. $x > -3$ için $\left|\dfrac{x}{x + 3} - 1\right| = \dfrac{3}{x + 3}$. Bu, $x + 3 > 300$ olduğunda $0.01$'den küçüktür, bu yüzden $M = 297$ işe yarar.
:::

::: answer chk:cont-sequential
1. $x_n = 1/n$ boyunca değerler $1$, $y_n = -1/n$ boyunca $-1$'dir. @cor:cont-no-limit-test ile limit yoktur.
2. $3 + (-1)^n/n$ dizisi 3'e yakınsar ve hiçbir zaman 3'e eşit olmaz, bu yüzden $f(3 + (-1)^n/n) \to 9$.
3. Tanım yalnızca $0 < |x - a|$ olan $x$ değerlerine bakar, bu yüzden $f(a)$ değeri işe karışmamalıdır. $x_n \ne a$ koşulu olmadan ölçüt yanlış olurdu: $x \ne 0$ için $f(x) = 0$ ve $f(0) = 1$ ise 0'daki limit 0'dır, ama sabit dizi $x_n = 0$ için $f(x_n) = 1$ olur. İspat, $0 < |x_n - a|$ elde etmek için $x_n \ne a$ koşulunu kullanır.
:::

::: answer chk:cont-limit-algebra
1. $x \ne -1$ için $\dfrac{x^2 + 3x + 2}{x + 1} = x + 2$, bu yüzden limit 1'dir. İkincisinin paydasının limiti $2 \ne 0$'dır, bu yüzden bölüm kuralı $10/2 = 5$ verir.
2. $x^3$'e bölün: $\dfrac{2 - 1/x^2}{5 + 4/x} \to \dfrac25$. $x^2$'ye bölün: $\dfrac{1/x + 1/x^2}{1 + 1/x^2} \to 0$.
3. $x \ge 0$ için $f(x) = g(x) = 1$, $x < 0$ için $-1$ olsun. İkisinin de 0'da limiti yoktur, ama her $x$ için $f(x) g(x) = 1$'dir.
:::

::: answer chk:cont-continuity
1. $|x^2 - 9| = |x - 3|\,|x + 3|$ ve $|x - 3| < 1$ ise $|x + 3| < 7$. Bu yüzden $\delta = \min(1, 0.1/7) = 1/70$ işe yarar.
2. $a^2 \ne 4$ olan, yani $a \ne \pm 2$ olan her $a$ noktasında, @prop:polynomials-continuous ile. Bu önerme @thm:continuity-algebra teoreminin oranla ilgili kısmını kullanır. $\pm 2$ noktalarında fonksiyon tanımlı değildir.
3. $x_n = -1/n$ dizisi 0'a yakınsar ve her $n$ için $H(x_n) = 0$'dır, bu da $H(0) = 1$'e yakınsamaz.
:::

::: answer chk:cont-discontinuities
1. $f$ için tek yönlü limitler $-1$ ve $1$'dir: 2'lik bir sıçrama. $x \ne 0$ için $g(x) = |x|$, bu yüzden 0'daki limit 0'dır ama $g(0) = 1$'dir: kaldırılabilir bir süreksizlik.
2. $[0, 2]$ üzerinde fonksiyon $\tfrac12$, $1$ ve $\tfrac32$ noktalarında süreksizdir ve her birinde sıçrama 1'dir. Uç nokta 2'de soldan limit 3, değer 4'tür, bu yüzden orada da süreksizdir.
3. Hayır. $a$ noktasında limit varsa $f(a^-) = f(a^+)$ olur ve $f(a)$ bunların arasında kalır, bu yüzden limite eşittir ve $f$, $a$ noktasında süreklidir.
:::

::: answer chk:cont-gallery
1. $T(0.75) = T(\tfrac34) = \tfrac14$. En sade biçimde $\tfrac69 = \tfrac23$, bu yüzden $T(\tfrac69) = \tfrac13$. $\sqrt2 - 1$ irrasyoneldir, bu yüzden $T(\sqrt2 - 1) = 0$.
2. En az $\tfrac14$ olan değerler $q \le 4$ olan kesirlerde görülür. $0.7071$ yakınında bunların en yakınları $\tfrac23 \approx 0.6667$ ve $\tfrac34 = 0.75$'tir ve uzaklıkları $0.0404$ ve $0.0429$'dur. Bu yüzden $\delta = 0.04$ işe yarar.
3. 0'da evet: $0 \le x^2 D(x) \le x^2$ ve @prop:cont-squeeze limiti $0 = 0^2 D(0)$ olarak verir. 1'de hayır: $x_n \to 1$ olan rasyonel sayılar $x_n^2 \to 1$ değerlerini, irrasyonel sayılar 0 değerini verir.
:::

## Alıştırmalar

::: solution exr:cont-linear-limits
$|(3x - 1) - 5| = 3|x - 2|$, bu yüzden $0 < |x - 2| < \delta = \varepsilon/3$ için uzaklık $\varepsilon$'dan küçüktür. $\varepsilon = 0.01$ için $\delta = 0.0033$ işe yarar. Aynı biçimde $|(4 - 2x) - 6| = 2|x + 1|$ ve $\delta = \varepsilon/2$ işe yarar; bu, $\varepsilon = 0.01$ için $0.005$'tir.
:::

::: solution exr:cont-quadratic-limit
$|x^2 - 9| = |x - 3|\,|x + 3|$. $|x - 3| < 1$ ise $2 < x < 4$ ve $|x + 3| < 7$. $\varepsilon > 0$ verildiğinde $\delta = \min(1, \varepsilon/7)$ olsun. $0 < |x - 3| < \delta$ için $|x^2 - 9| < 7\delta \le \varepsilon$ elde ederiz. $\varepsilon = 0.1$ için $\delta = 1/70 \approx 0.0143$. $x = 3 + 1/70$ noktasında $x^2 - 9 = 6/70 + 1/4900 \approx 0.0859$, $x = 3 - 1/70$ noktasında $9 - x^2 = 6/70 - 1/4900 \approx 0.0855$. İkisi de $0.1$'den küçüktür.
:::

::: solution exr:cont-rational-limit
$\left|\dfrac{1}{x + 1} - \dfrac12\right| = \dfrac{|x - 1|}{2|x + 1|}$. $|x - 1| < 1$ ise $x + 1 > 1$ ve ifade $|x - 1|/2$'den küçüktür. Bu yüzden $\delta = \min(1, 2\varepsilon)$ işe yarar. İkinci limit için $x \ne 2$ iken $\dfrac{x^2 - 4}{x - 2} = x + 2$ ve $|(x + 2) - 4| = |x - 2|$, bu yüzden $\delta = \varepsilon$ işe yarar.
:::

::: solution exr:cont-one-sided-compute
1. Soldan $-1$, sağdan $1$; limit yok.
2. 2'de: soldan $1$, sağdan $2$; limit yok. $2.5$'te fonksiyon $(2, 3)$ üzerinde 2 sabitidir, bu yüzden iki tek yönlü limit de 2'dir ve limit 2'dir.
3. $x > 0$ için fonksiyon $x + 1$, $x < 0$ için $-(x + 1)$'dir. Tek yönlü limitler $1$ ve $-1$'dir; limit yok.
4. Yalnızca sağdan limit anlamlıdır ve 0'dır, çünkü $1 \le x < 1 + \varepsilon^2$ için $\sqrt{x - 1} < \varepsilon$. Tanım kümesinde 1'in solunda nokta olmadığı için @def:function-limit da $\lim_{x \to 1} \sqrt{x - 1} = 0$ verir.
:::

::: solution exr:cont-infinity-compute
$x > 1$ için $\left|\dfrac{3x + 2}{x - 1} - 3\right| = \dfrac{5}{x - 1}$ ve bu, $x > 1 + 5/\varepsilon$ olduğunda $\varepsilon$'dan küçüktür. Bu yüzden $M = 1 + 5/\varepsilon$ işe yarar ve $\varepsilon = 0.01$ için $M = 501$ olur. Sonra, $\dfrac{x^2}{x^2 + 1} = \dfrac{1}{1 + 1/x^2} \to 1$. Son olarak $x \to -\infty$ iken $\dfrac{x^3 + 1}{2x^3 - x} = \dfrac{1 + 1/x^3}{2 - 1/x^2} \to \dfrac12$.
:::

::: solution exr:cont-classify-ex
1. Her $n$ tam sayısında soldan limit 1, sağdan limit $0 = f(n)$'dir: $-1$'lik bir sıçrama. Başka yerlerde süreklidir.
2. $x \ne 3$ için fonksiyon $x + 3$'tür ve 3'teki limiti 6'dır, ama $f(3) = 0$'dır: kaldırılabilir bir süreksizlik.
3. 1'de fonksiyon iki tarafta da sınırlı değildir, bu yüzden hiçbir tek yönlü limit yoktur: esaslı bir süreksizlik.
4. İki parça da polinomdur ve 1'de iki tek yönlü limit de $f(1) = 1$'e eşit olan 1'dir. Bu yüzden $f$ her yerde süreklidir ve süreksizlik yoktur.
:::

::: solution exr:cont-one-point
0'da $|f(x) - f(0)| = |f(x)| \le |x|$, bu yüzden $\delta = \varepsilon$ işe yarar. $a \ne 0$ olsun. @thm:reals-rationals-dense ve @ex:cont-sequential-no-limit ile $x_n \to a$ olan rasyonel sayılar ve $y_n \to a$ olan irrasyonel sayılar vardır. O zaman $f(x_n) = x_n \to a$ ve $f(y_n) = 0$. $a \ne 0$ olduğu için bu limitlerden en çok biri $f(a)$'ya eşittir ve @cor:cont-sequential, $f$'nin $a$ noktasında sürekli olmadığını gösterir. $D$ Dirichlet fonksiyonu olmak üzere $(x - 1)(x - 2) D(x)$ fonksiyonu aynı akıl yürütmeyle yalnızca 1 ve 2 noktalarında süreklidir.
:::

::: solution exr:cont-sequential-infinity
$\lim_{x \to \infty} f(x) = L$ olsun ve $x_n \to \infty$ alalım. $\varepsilon$ verildiğinde tanımdaki $M$'yi alın. $x_n \to \infty$ olduğu için $n \ge N$ iken $x_n > M$ olacak bir $N$ vardır ve bu durumda $|f(x_n) - L| < \varepsilon$. Tersine, limitin $L$ olmadığını varsayalım. O zaman bir $\varepsilon > 0$ için hiçbir $M$ işe yaramaz, özellikle $M = n$ de yaramaz. Bu yüzden her $n$ için tanım kümesinde $|f(x_n) - L| \ge \varepsilon$ olan bir $x_n > n$ noktası vardır. O zaman $x_n \to \infty$ ama $f(x_n)$, $L$'ye yakınsamaz. $x_n$ noktaları bu ikinci yönde, her $n$ için bir tane seçilir.
:::

::: solution exr:cont-max-min
$u$ ve $v$ sayıları için $\tfrac12(u + v + |u - v|)$ büyük olanı, $\tfrac12(u + v - |u - v|)$ küçük olanı verir. Bu yüzden $\max(f, g) = \tfrac12\big(f + g + |f - g|\big)$. $f - g$ fonksiyonu $a$ noktasında @thm:continuity-algebra ile, $|f - g|$ fonksiyonu @thm:composition-continuous ve @ex:cont-sqrt ile, toplam ise yine @thm:continuity-algebra ile süreklidir. Aynısı $\min(f, g) = \tfrac12\big(f + g - |f - g|\big)$ için de geçerlidir.
:::

::: solution exr:cont-cancellation
1. İlk formül $k = 6$ ile $11$ arasında $\tfrac12$ ile 6 basamağa kadar uyuşur; daha küçük $k$ için kesin değerin kendisi $\tfrac12$'den farklıdır ($k = 1$ için $0.48809$). $k = 12$ için $0.500044$, $k = 15$ için $0.444$ verir ve $k \ge 16$ için 0 verir.
2. $1 + 10^{-k}$ sayısı en yakın `float64` sayısına yuvarlanır ve hata yaklaşık $10^{-16}$'ya kadar çıkar. $\sqrt{1 + x} - 1 \approx x/2$ farkı bu durumda yaklaşık $10^{-16}$'lık bir mutlak hatayla bilinir ve bu, yaklaşık $10^{-16}/x$'lik bir bağıl hatadır. $x = 10^{-12}$ için bu $10^{-4}$'tür. $x = 10^{-16}$ için $1 + x$ toplamı 1'e yuvarlanır ve fark 0 olur.
3. $x \ne 0$ için iki formül eşittir (@ex:cont-limit-algebra) ve ikincisi $1/(1 + 1) = \tfrac12$'e yakınsar, çünkü @ex:cont-sqrt ve @thm:composition-continuous ile $\sqrt{1 + x} \to 1$. İkinci formül iki pozitif sayıyı toplar ve böler, bu yüzden her adımda bağıl hata küçüktür ve her $k$ için $0.5$ değerini tam duyarlıkla verir.
:::

::: solution exr:cont-lipschitz
$\varepsilon > 0$ verildiğinde $\delta = \varepsilon/K$ olsun ($K = 0$ ise herhangi bir $\delta$). $|x - a| < \delta$ için $|f(x) - f(a)| \le K|x - a| < \varepsilon$. $\delta$, $a$'ya bağlı değildir. $|x|$ için $\big||x| - |y|\big| \le |x - y|$ olduğundan $K = 1$. $\sqrt{x^2 + 1}$ için
$$ \left|\sqrt{x^2 + 1} - \sqrt{y^2 + 1}\right| = \frac{|x - y|\,|x + y|}{\sqrt{x^2 + 1} + \sqrt{y^2 + 1}} \le |x - y| , $$
çünkü $|x + y| \le |x| + |y|$ paydadan küçüktür. Bu yüzden $K = 1$. $[1, \infty)$ üzerinde $1/x$ için $|1/x - 1/y| = |x - y|/(xy) \le |x - y|$, bu yüzden $K = 1$.
:::

::: solution exr:cont-limit-composition
$\varepsilon > 0$ olsun. $f$'nin $b$ noktasındaki sürekliliği, $|y - b| < \eta$ için $|f(y) - f(b)| < \varepsilon$ olacak bir $\eta > 0$ verir. $g$'nin limiti, $0 < |x - a| < \delta$ için $|g(x) - b| < \eta$ olacak bir $\delta > 0$ verir. Böyle $x$ değerleri için $|f(g(x)) - f(b)| < \varepsilon$. Bu, $g(x) = b$ olan noktaları da kapsar, çünkü $b$'deki süreklilik $y = b$'yi de içerir. Bu yüzden $\lim_{x \to 0} \sqrt{4 + x^2} = \sqrt4 = 2$ ve $\dfrac{9x + 1}{x + 2} \to 9$ limiti $\sqrt9 = 3$ verir. @pit:cont-limit-of-composition içinde dış fonksiyon 0'da sürekli değildir, bu yüzden sonuç uygulanmaz.
:::

::: hint exr:cont-monotone-jumps
Madde 1 için $t_0 = a < c_1 < t_1 < c_2 < \dots < c_k < t_k = b$ noktalarını seçin. @prop:cont-monotone-one-sided ile $j_i \le f(t_i) - f(t_{i-1})$ olur ve toplam teleskopik olarak sadeleşir. Madde 2 için: $1/n$'den büyük daha fazla sıçrama olsaydı, Madde 1 bunlar için yanlış olurdu. Madde 3 için: $(a, b)$ içindeki süreksizlikler, $n$ üzerinden sonlu kümelerin birleşimidir, bu yüzden listelenebilir. Açık bir aralık, sayılabilir çoklukta $[a_k, b_k]$ kapalı aralığının birleşimidir.
:::

::: hint exr:cont-additive
Madde 1 için $x = y = 0$ koyun, sonra $y = -x$ koyun, sonra $n$ üzerinden tümevarım kullanın. Madde 2 için $c = f(1) = f(q \cdot \tfrac1q) = q f(\tfrac1q)$ yazın. Madde 3 için $r_n \to x$ olan rasyonel sayılar alın. O zaman $f(r_n) = c r_n \to cx$ ve @cor:cont-sequential ile ayrıca $f(r_n) \to f(x)$.
:::

::: hint exr:cont-jumps-at-rationals
Serinin kısmi toplamları en çok $\sum 2^{-n} = 1$'dir, bu yüzden seri Bölüm 4'e göre yakınsar. $x < y$ için $f(y) - f(x)$, $x \le r_n < y$ olan $n$ değerleri üzerinden $2^{-n}$ toplamıdır. $N$'yi sabitleyin. Bir $c$ noktasının yakınında, olası tek istisna $c$ olmak üzere $r_1, \dots, r_N$ sayılarının hiçbirini içermeyen bir aralık vardır. Bu aralıkta, diğer $n$ değerleri üzerinden toplam en çok $\sum_{n > N} 2^{-n} = 2^{-N}$'dir.
:::

::: hint exr:cont-doubling
Denklemi $n$ kez uygulayıp $f(x) = f(x/2^n)$ elde edin ve @cor:cont-sequential ile $n \to \infty$ yapın. Süreklilik olmadan sonuç geçerli değildir: $x = 2^k$ ($k$ bir tam sayı) iken $f(x) = 1$, diğer durumlarda $f(x) = 0$ olsun.
:::

::: hint exr:cont-thomae-volterra
Madde 3'te her $G_n$ bütün rasyonel sayıları içerir ve Madde 2, $G_n$'nin bunların her birinin çevresinde açık bir aralık içerdiğini gösterir. $I_n$'yi $I_{n-1}$ içinde kurun: $I_{n-1}$'in içi bir rasyonel sayı içerir, bu yüzden $G_n$ içinde kalan açık bir aralık içerir ve onun içinde $r_n$'yi içermeyen kapalı bir aralık vardır. Bütün $I_n$ kümelerindeki bir nokta her $n$ için iyidir, bu yüzden $f$ orada süreklidir, ama $r_n$'lerden hiçbiri değildir, bu yüzden irrasyoneldir.
:::
