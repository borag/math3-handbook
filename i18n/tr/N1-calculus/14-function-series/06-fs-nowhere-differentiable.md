---
title: Hiçbir yerde türevi olmayan sürekli bir fonksiyon
source: content/N1-calculus/14-function-series/06-fs-nowhere-differentiable.md
source_hash: "6eb4a84d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$|x|$ fonksiyonu süreklidir ve 0'da türevi yoktur. $|x| + |x - 1| + |x - 2|$ gibi ötelenmiş kopyaları toplamak daha çok köşe verir, ama köşelerin sayısı sonludur. On dokuzuncu yüzyılın ortasına kadar birçok matematikçi, sürekli bir fonksiyonun çoğu noktada türevinin olduğuna inanıyordu. Weierstrass 1872'de bir karşı örnek verdi: her adımda daha hızlı ve daha küçük olan kosinüs dalgalarından oluşan bir serinin toplamı. @fig:fs-weierstrass-function onun kısmi toplamlarını gösteriyor.

::: figure fig:fs-weierstrass-function {fig=n1-weierstrass-function width=1}
Weierstrass fonksiyonunun $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$ kısmi toplamları, $[0, 2]$ üzerinde. (a) İlk 1 (noktalı), 2 (kesikli) ve 3 (düz) terimin toplamları. Her yeni terim, yarı yükseklikte üç katı kadar dalga ekler. (b) İlk 6 terimin toplamı. Kalan terimlerin toplamı en çok $2^{-6} + 2^{-7} + \cdots = 2^{-5}$ eder, bu yüzden bu grafik $W$'nin grafiğine $0.032$'den daha yakındır.
:::

$M_k = 2^{-k}$ ile M-testi, $W$'nin sürekli olduğunu hemen gösterir. Türevinin olmadığının ispatı daha zordur (@exr:fs-weierstrass-nowhere). Aynı sonucu, kosinüs yerine bir testere dişinden kurulan bir fonksiyon için ispatlıyoruz. Orada eğimleri saymak kolaydır. $s(x)$, $x$'ten en yakın tam sayıya olan uzaklık olsun. Yani $[0, \tfrac12]$ üzerinde $s(x) = x$, $[\tfrac12, 1]$ üzerinde $s(x) = 1 - x$ ve $s(x + 1) = s(x)$. $m$ bir tam sayı olmak üzere her $[\tfrac m2, \tfrac{m+1}2]$ aralığında $s$ doğrusaldır ve eğimi $1$ ya da $-1$'dir.

::: definition def:fs-takagi (Takagi fonksiyonu)
Şu fonksiyona **Takagi fonksiyonu** (Takagi's function) denir:
$$ T(x) = \sum_{k=0}^\infty \frac{s(2^k x)}{2^k} , \qquad x \in \mathbb{R} . $$ {#eq:fs-takagi}
:::

::: lean def:fs-takagi
:::

Terimler $0 \le s(2^k x)/2^k \le 2^{-k-1}$ eşitsizliğini sağlar ve $\sum_{k \ge 0} 2^{-k-1} = 1$ olduğundan seri her $x$'te yakınsar ve $0 \le T(x) \le 1$ olur. $|s(x) - s(y)| \le |x - y|$ olduğundan her terim süreklidir: her $m$ tam sayısı için $|x - m| \le |x - y| + |y - m|$, dolayısıyla $s(x) \le |x - y| + s(y)$ olur ve aynısı $x$ ile $y$ yer değiştirerek de geçerlidir. @cor:fs-termwise gereğince $T$, her $[a, b]$ üzerinde sürekli, dolayısıyla $\mathbb{R}$ üzerinde süreklidir. Grafiği @fig:fs-blancmange içindedir.

::: example ex:fs-takagi-values (Takagi fonksiyonunun değerleri)
1. $T(0) = 0$ ve $2^k$ bir tam sayı olduğundan $T(x + 1) = T(x)$.
2. $k \ge 1$ için $2^k \cdot \tfrac12$ bir tam sayı olduğundan $T(\tfrac12) = s(\tfrac12) = \tfrac12$. Aynı biçimde $T(\tfrac14) = s(\tfrac14) + \tfrac12 s(\tfrac12) = \tfrac14 + \tfrac14 = \tfrac12$.
3. $T(\tfrac13) = \tfrac23$. Her $k$ için $2^k$ sayısının 3'e bölümünden kalan 1 ya da 2'dir, bu yüzden $s(2^k/3) = \tfrac13$ olur ve $T(\tfrac13) = \tfrac13 \sum_{k \ge 0} 2^{-k} = \tfrac23$ bulunur. Bu, $T$'nin en büyük değeridir [@allaart2012].
:::

::: figure fig:fs-blancmange {fig=n1-blancmange width=1}
Takagi fonksiyonu. (a) @eq:fs-takagi serisinin ilk 1, 2 ve 3 teriminin toplamları $T_1$, $T_2$ ve $T_3$ (kesikli, noktalı, nokta-çizgili) ve $T$ (düz). Her kısmi toplam kırık bir çizgidir; köşeler hiç bitmez. (b) $T$'nin $[\tfrac14, \tfrac12]$ üzerindeki grafiği. Orada $t \in [0, 1]$ için $T(\tfrac14 + \tfrac t4) = \tfrac12 + \tfrac14 T(t)$ olur, bu yüzden pencere, $\tfrac12$ yüksekliğindeki kesikli doğru üzerinde, bütün grafiğin dörtte bir yükseklikte bir kopyasını taşır.
:::

$T$'nin türevi olmadığını göstermek için kirişlerin eğimlerini karşılaştırırız. Uçları $x$'in iki yanında bulunan bir kirişin eğimi, türevlenebilir bir fonksiyon için $f'(x)$'e yakındır.

::: lemma lem:fs-straddle (Bir noktayı kuşatan kirişler)
$f$, $x$'te türevlenebilir olsun ve $u_n \le x \le v_n$, $u_n < v_n$ ve $v_n - u_n \to 0$ olsun. O zaman
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} \to f'(x) . $$
:::

::: proof
$y \ne x$ için $r(y) = \dfrac{f(y) - f(x)}{y - x} - f'(x)$ ve $r(x) = 0$ alın. @def:derivative gereğince $y \to x$ iken $r(y) \to 0$ olur ve her $y$ için $f(y) = f(x) + f'(x)(y - x) + r(y)(y - x)$ geçerlidir. Bu eşitliğin $y = v_n$ için olanından $y = u_n$ için olanını çıkarın ve $v_n - u_n$'ye bölün:
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} - f'(x) = r(v_n)\frac{v_n - x}{v_n - u_n} + r(u_n)\frac{x - u_n}{v_n - u_n} . $$
İki kesir de $[0, 1]$ aralığındadır, bu yüzden sağ tarafın mutlak değeri en çok $|r(v_n)| + |r(u_n)|$ olur. $|v_n - x| \le v_n - u_n$ ve $|x - u_n| \le v_n - u_n$ olduğundan hem $u_n$ hem $v_n$, $x$'e yakınsar; dolayısıyla @cor:cont-sequential gereğince $r(u_n) \to 0$ ve $r(v_n) \to 0$ olur.
:::

::: lean lem:fs-straddle
:::

::: theorem thm:fs-takagi-nowhere (Takagi fonksiyonunun türevi yoktur)
Takagi fonksiyonu $T$, $\mathbb{R}$ üzerinde süreklidir ve $\mathbb{R}$'nin hiçbir noktasında türevlenebilir değildir.
:::

::: proof
Süreklilik yukarıda gösterildi. $x \in \mathbb{R}$ sabit olsun ve $n \ge 1$ için $j_n$, $u_n = j_n/2^n \le x < (j_n + 1)/2^n = v_n$ olacak şekildeki tam sayı olsun. $D_n$, $T$'nin $u_n$ ile $v_n$ arasındaki eğimi olsun. @eq:fs-takagi gereğince
$$ D_n = \frac{T(v_n) - T(u_n)}{2^{-n}} = \sum_{k=0}^\infty 2^{n-k} \big( s(2^k v_n) - s(2^k u_n) \big) . $$
$k \ge n$ için $2^k u_n$ ve $2^k v_n$ tam sayıdır, bu yüzden terim 0'dır. $k < n$ için $2^k u_n$ ve $2^k v_n$ noktaları $2^{k-n}$'nin ardışık katlarıdır. $n - k \ge 1$ olduğundan her $\tfrac m2$ yarım tam sayısı $2^{k-n}$'nin bir katıdır, bu yüzden iki noktanın kesin olarak arasında hiçbir yarım tam sayı yoktur. Dolayısıyla $s$, aralarındaki aralıkta doğrusaldır, eğimi $\pm 1$'dir ve $s(2^k v_n) - s(2^k u_n) = \pm 2^{k-n}$ olur. Böylece şunu buluruz:
$$ D_n = \sum_{k=0}^{n-1} (\pm 1) , $$
bu, her biri $1$ ya da $-1$ olan $n$ terimin toplamıdır. Böyle bir toplam, $n$ çiftse çift tam sayı, $n$ tekse tek tam sayıdır. Bu yüzden $D_{n+1} - D_n$ tek tam sayıdır ve her $n$ için $|D_{n+1} - D_n| \ge 1$ olur. $(D_n)$ dizisi bir Cauchy dizisi değildir, dolayısıyla limiti yoktur. $T$'nin $x$'te türevi olsaydı @lem:fs-straddle, $D_n \to T'(x)$ sonucunu verirdi. Demek ki $T$'nin $x$'te türevi yoktur.
:::

::: lean thm:fs-takagi-nowhere
:::

$x = \tfrac13$ için ilk eğimler $D_1, \dots, D_6 = 1, 0, 1, 0, 1, 0$'dır ve $x = 0$ için $D_n = n$'dir. Her iki durumda da $x$ yakınındaki kirişler tek bir eğime oturmaz. Grafiğin her penceresi, @fig:fs-blancmange (b) içindeki gibi, bütün grafiğin bir kopyasını içerir, bu yüzden köşeler her ölçekte yinelenir.

::: pitfall pit:fs-chord-straddle
@lem:fs-straddle, uçları $x$'in iki yanında olan kirişler ister. Tek yandaki kirişlerde eğimler $f'(x)$'e yakınsamayabilir. $x \ne 0$ için $f(x) = x^2 \sin(1/x)$ ve $f(0) = 0$ olsun; $\sin$ Bölüm 16'dan gelir. O zaman $|f(x)| \le x^2$ eşitsizliği $f'(0) = 0$ verir. İkisi de pozitif olan $u_n = 1/(2\pi n + \pi/2)$ ve $v_n = 1/(2\pi n - \pi/2)$ için $f(u_n) = u_n^2$ ve $f(v_n) = -v_n^2$ olur ve kirişlerin eğimleri 0'a değil $-2/\pi$'ye yakınsar (@exr:fs-one-sided-chords). Bu yüzden yukarıdaki ispatta $u_n \le x < v_n$ noktaları $x$'i kuşatmalıdır.
:::

::: check chk:fs-nowhere-differentiable
1. $T(\tfrac18)$ ve $T(\tfrac34)$ değerlerini hesaplayın.
2. $x = 0$ için ispattaki $D_1$, $D_2$ ve $D_3$ eğimlerini hesaplayın.
3. M-testi, @fig:fs-weierstrass-function içindeki Weierstrass fonksiyonu $W$'nin neden sürekli olduğunu gösterir?
:::
