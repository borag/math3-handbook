---
title: İntegral denklemleri
source: content/N3-real-analysis/08-contractions/03-cmap-integral-equations.md
source_hash: "65a2d353"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir integral denkleminde bilinmeyen bir fonksiyondur ve integral işaretinin altında görünür. İki biçim standarttır. Birincisinde integral sabit bir aralık üzerinde alınır. İkincisinde integralin üst ucu değişkendir.

::: definition def:cmap-integral-equation (İkinci tür integral denklemleri)
$g \in C[a, b]$ ve $\lambda \in \mathbb{R}$ olsun. $k$, $[a, b]^2$ karesi üzerinde sürekli bir fonksiyon olsun. Bilinmeyen $f \in C[a, b]$ için Fredholm **integral denklemi** (integral equation) şudur:
$$ f(x) = g(x) + \lambda \int_a^b k(x, y) f(y) \, dy \qquad (a \le x \le b) . $$ {#eq:cmap-fredholm}
$k$, $\Delta = \{ (t, s) : a \le s \le t \le b \}$ üçgeni üzerinde sürekli bir fonksiyon olsun. Volterra integral denklemi şudur:
$$ f(t) = g(t) + \lambda \int_a^t k(t, s) f(s) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-volterra}
$k$ fonksiyonuna denklemin [çekirdek]{.idx}i denir.
:::

“İkinci tür” sözleri, bilinmeyenin integralin dışında da göründüğü anlamına gelir. $\int_a^b k(x, y) f(y) \, dy = g(x)$ gibi birinci tür bir denklemde bilinmeyen dışarıda görünmez ve bu denklemler çok daha kötü davranır.

## Küçük çekirdekli Fredholm denklemleri

$K$, $C[a, b]$ üzerinde $Kf(x) = \int_a^b k(x, y) f(y) \, dy$ ile verilen integral operatörü olsun ve maksimum normu kullanalım. @sec:nsp-operators, $K$'nin sınırlı bir doğrusal dönüşüm olduğunu ve şu eşitsizliği sağladığını gösterdi:
$$ \lVert K \rVert \le \max_{x} \int_a^b |k(x, y)| \, dy \le M (b - a) , \qquad M = \max |k| . $$
@eq:cmap-fredholm denklemi $f - \lambda K f = g$ biçimindedir. Bu, $T = \lambda K$ alınan @eq:cmap-linear denklemidir. Bu yüzden @prop:cmap-neumann gereğince $|\lambda| \, \lVert K \rVert < 1$ olduğunda denklemin tek bir çözümü vardır ve çözüm şudur:
$$ f = \sum_{n = 0}^\infty \lambda^n K^n g = g + \lambda K g + \lambda^2 K^2 g + \cdots . $$
Her terim, $g$'nin yinelenmiş bir çekirdekle integralidir ve $f_{n+1} = g + \lambda K f_n$ yinelemeleri kısmi toplamları hesaplar.

::: example ex:cmap-fredholm (Rankı bir olan bir çekirdek)
$[0, 1]^2$ üzerinde $k(x, y) = xy$ ve $g = 1$ alın. Denklem $f(x) = 1 + \lambda \int_0^1 x y f(y) \, dy$ olur. Burada $\lVert K \rVert = \tfrac12$ olduğundan büzülme ilkesi $|\lambda| < 2$ için bir çözüm verir. Denklem, $c = \int_0^1 y f(y) \, dy$ sayısı için $f(x) = 1 + \lambda c x$ olduğunu söyler. Bu biçimi $c$'nin tanımına koyun:
$$ c = \int_0^1 y (1 + \lambda c y) \, dy = \tfrac12 + \tfrac{\lambda c}{3} , \qquad c = \frac{3}{2(3 - \lambda)} . $$
Böylece $\lambda \ne 3$ olan her $\lambda$ için tek bir çözüm vardır: $f(x) = 1 + 3 \lambda x / \big( 2 (3 - \lambda) \big)$. Serinin terimleri $n \ge 1$ için $K^n 1 = x/(2 \cdot 3^{n-1})$ olur. Bu yüzden Neumann serisi $|\lambda| < 3$ için yakınsar. Bu aralık, büzülme ilkesinin $|\lambda| < 2$ aralığının ötesindedir.
:::

Örnek, yöntemin sınırlarını gösterir. $|\lambda| \, \lVert K \rVert < 1$ koşulu yeterlidir, gerekli değildir. $|\lambda| > 3$ için bir çözüm vardır ama seri ıraksar. Fredholm, ayrık bir küme dışındaki bütün $\lambda$ değerleri için çözümü başka yollarla buldu. N7 onun teorisini ele alır.

## Volterra denklemleri

Volterra denklemi için yöntem her $\lambda$ değerinde işe yarar. $V$, $k$ çekirdekli Volterra operatörü olsun:
$$ Vf(t) = \int_a^t k(t, s) f(s) \, ds . $$
$\lambda V$'nin normu büyük olabilir. Ama kuvvetleri küçüktür, çünkü $V$'nin her uygulanışı bir $t - a$ çarpanı ve bir kuvvetin integralinden gelen bir çarpan ekler.

::: theorem thm:cmap-volterra (Volterra denklemleri)
$k$, $\Delta$ üçgeni üzerinde sürekli olsun ve $M = \max_\Delta |k|$ olsun. O zaman $V$, $C[a, b]$'nin sınırlı bir doğrusal dönüşümüdür ve
$$ |V^n f(t)| \le \frac{M^n (t - a)^n}{n!} \, \lVert f \rVert_\infty \qquad (a \le t \le b, \ n \ge 0) . $$ {#eq:cmap-volterra-bound}
Her $g \in C[a, b]$ ve her $\lambda \in \mathbb{R}$ için @eq:cmap-volterra denkleminin tek bir $f \in C[a, b]$ çözümü vardır. Her $f_0 \in C[a, b]$ için $f_{n+1} = g + \lambda V f_n$ yinelemeleri $[a, b]$ üzerinde bu çözüme düzgün yakınsar.
:::

::: proof
Önce $Vf$'nin sürekli olduğunu gösterelim. $\Delta$ üçgeni kompakttır, bu yüzden @thm:mcont-heine-cantor gereğince $k$ onun üzerinde düzgün süreklidir. $\varepsilon > 0$ olsun ve iki nokta da $\Delta$ içinde olmak üzere $|t' - t| < \delta$ iken $|k(t', s) - k(t, s)| < \varepsilon$ olacak biçimde bir $\delta > 0$ alalım. $a \le t < t' \le b$ ve $t' - t < \delta$ için
$$ |Vf(t') - Vf(t)| \le \int_a^t |k(t', s) - k(t, s)| \, |f(s)| \, ds + \int_t^{t'} |k(t', s)| \, |f(s)| \, ds \le \big( (b - a) \varepsilon + M \delta \big) \lVert f \rVert_\infty . $$
$\varepsilon$ ve $\delta$ küçük olduğunda sağ taraf küçüktür. $V$ doğrusal bir dönüşümdür ve $|Vf(t)| \le M (t - a) \lVert f \rVert_\infty$ olduğundan $V$ sınırlıdır.

@eq:cmap-volterra-bound sınırı $n = 0$ için geçerlidir. $n$ için geçerliyse şu olur:
$$ |V^{n+1} f(t)| \le \int_a^t M \, \frac{M^n (s - a)^n}{n!} \, \lVert f \rVert_\infty \, ds = \frac{M^{n+1} (t - a)^{n+1}}{(n + 1)!} \, \lVert f \rVert_\infty . $$
Böylece $c_n = (|\lambda| M (b - a))^n / n!$ olmak üzere $\lVert (\lambda V)^n \rVert \le c_n$ olur. $\sum c_n$ serisi $e^{|\lambda| M (b - a)}$ değerine yakınsar. @prop:cmap-neumann gereğince $I - \lambda V$, $C[a, b]$'nin bire bir örten bir dönüşümüdür. Bu da tek bir $f$ çözümü verir.

Yinelemeler için tümevarım $f_n = \sum_{k < n} (\lambda V)^k g + (\lambda V)^n f_0$ eşitliğini verir. Birinci terim $f$'ye yakınsar. İkinci terimin normu en çok $c_n \lVert f_0 \rVert_\infty \to 0$ olur.
:::

$F(h) = g + \lambda V h$ dönüşümü maksimum normda bir büzülme olmak zorunda değildir. Ama kuvvetleri büzülmedir: $F^n(h) - F^n(h') = (\lambda V)^n (h - h')$ olduğundan $c_n < 1$ olur olmaz $F^n$ bir büzülmedir. @exr:cmap-power-contraction, büzülen bir kuvveti olan bir dönüşümün tek bir sabit noktası olduğunu gösterir. @sec:cmap-picard, $F$'nin kendisinin bir büzülme olduğu bir norm bulur.

::: example ex:cmap-volterra-cosh (Bir Volterra denkleminin yinelemeleri)
$[0, b]$ üzerinde $f(t) = 1 + \int_0^t (t - s) f(s) \, ds$ denklemini alın. Burada $\lambda = 1$ ve $k(t, s) = t - s$ olur. $f_0 = 1$ ile başlarsak
$$ f_1(t) = 1 + \int_0^t (t - s) \, ds = 1 + \frac{t^2}{2} , \qquad f_2(t) = 1 + \frac{t^2}{2} + \frac{t^4}{24} , $$
ve tümevarımla $f_n(t) = \sum_{k \le n} t^{2k}/(2k)!$ bulunur. Limit $\cosh t$'dir. İntegrali $t \int_0^t f(s) \, ds - \int_0^t s f(s) \, ds$ biçiminde yazın. @thm:ftc-first gereğince denklemin bir çözümü $f'(t) = \int_0^t f(s) \, ds$ ve $f'' = f$ eşitliklerini, ayrıca $f(0) = 1$ ve $f'(0) = 0$ koşullarını sağlar. Demek ki Volterra denklemi, integral biçiminde yazılmış bir başlangıç değer problemidir.
:::

::: check chk:cmap-integral-equations
1. $f(x) = \tfrac12 \int_0^1 \sin(x + y) f(y) \, dy + x$ denkleminin $[0, 1]$ üzerinde tek bir sürekli çözümü olduğunu gösterin.
2. $f(t) = 1 + \int_0^t f(s) \, ds$ denkleminin $f_0 = 1$ ile başlayan ilk iki yinelemesini ve çözümünü bulun.
3. $[0, 1]$ üzerinde $k = 1$ olan Volterra operatörü için $V^n 1$ ve $\lVert V^n \rVert$ değerlerini bulun.
:::
