---
title: Kökler ve sabit noktalar
source: content/N1-calculus/06-intervals/02-int-roots-fixed-points.md
source_hash: "6ed84446"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ara değer teoremi, var olma sorusunu zıt işaretli iki değere indirger. Bu kısım teoremi üç kez kullanır: polinomların kökleri için, dönüşümlerin sabit noktaları için ve bir grafiğin yatay kirişleri için.

$x^2 + 1$ örneğinin gösterdiği gibi, derecesi çift sayı olan bir polinomun gerçek kökü olmayabilir. Derecesi tek sayı olan bir polinomun ise bir gerçek kökü vardır. $p(x) = x^3 - 10x^2 - 5$ için $0$, $1$ ve $5$ noktalarındaki değerlerin hepsi negatiftir. Ama büyük $x$ için $x^3$ terimi diğerlerinin toplamından büyüktür, bu yüzden orada $p(x) > 0$ olur. Büyük negatif $x$ için $x^3$ negatiftir ve mutlak değerce yine geri kalanlardan büyüktür, bu yüzden $p(x) < 0$ olur.

::: proposition prop:odd-degree-root (Derecesi tek sayı olan polinomların gerçek kökü vardır)
$n$ tek sayı ve $c_n \ne 0$ olmak üzere $p(x) = c_n x^n + c_{n-1} x^{n-1} + \dots + c_0$ olsun. O zaman bir gerçek $c$ için $p(c) = 0$ olur.
:::

::: proof
$c_n$'ye bölün, böylece $c_n = 1$ olur. $S = |c_0| + |c_1| + \dots + |c_{n-1}|$ ve $M = \max(1, 2S)$ olsun. $|x| \ge M$ için şu eşitsizlik geçerlidir:
$$ \left| \frac{c_{n-1}}{x} + \frac{c_{n-2}}{x^2} + \dots + \frac{c_0}{x^n} \right| \le \frac{|c_{n-1}| + \dots + |c_0|}{|x|} = \frac{S}{|x|} \le \frac12 , $$
çünkü $j \ge 1$ için $|x|^j \ge |x|$ olur. O zaman $p(x) = x^n (1 + r(x))$ olur. Burada $r(x)$ soldaki toplamdır ve $1 + r(x) \ge \tfrac12 > 0$ olur. Yani $p(M)$, $M^n > 0$ sayısının işaretini taşır. $n$ tek sayı olduğu için $p(-M)$, $(-M)^n < 0$ sayısının işaretini taşır. $p$ polinomu @prop:polynomials-continuous gereğince süreklidir ve $[-M, M]$ üzerinde @thm:intermediate-value bir kök verir.
:::

::: lean prop:odd-degree-root
:::

$x^3 - 10x^2 - 5$ için ispat $S = 15$ ve $M = 30$ verir. O zaman $p(30) = 17\,995 > 0$ ve $p(-30) = -36\,005 < 0$ olur. Sınır cömerttir: $p(10) = -5$ ve $p(11) = 116$ olduğundan kök 10 ile 11 arasındadır.

İkinci kullanım sabit noktadır. Bir aralığı kendi içine gönderen bir dönüşüm çoğu noktayı yerinden oynatır. Soru, bir noktanın yerinde kalıp kalmadığıdır.

::: definition def:int-fixed-point (Sabit nokta)
$f : D \to \mathbb{R}$ olsun. $f(p) = p$ olan bir $p \in D$ noktasına $f$'nin **sabit nokta**sı (fixed point) denir.
:::

::: lean def:int-fixed-point
:::

Grafikte sabit nokta, grafiğin $y = x$ köşegenini kestiği noktadır. @fig:int-fixed-point, $[0, 1]$ aralığını $[0, 1]$ aralığına gönderen iki dönüşümü gösteriyor. Birim kare içindeki bir grafik sol kenardan, köşegenin üstünde ya da üzerinde başlar ve sağ kenarda, köşegenin altında ya da üzerinde biter. Kalem kaldırılmadan çizilirse köşegeni kesmek zorundadır.

::: figure fig:int-fixed-point {fig=n1-fixed-point-diagonal width=0.9}
$[0, 1]$ aralığını $[0, 1]$ aralığına gönderen sürekli dönüşümler ve $y = x$ köşegeni. (a) $f(x) = 0.9 - 0.8x + 0.3x^2$ köşegenin üstünde başlar, altında biter ve tek bir sabit noktası vardır: $p \approx 0.5505$. (b) $f(x) = x - 3(x - 0.2)(x - 0.5)(x - 0.85)$ dönüşümünün $0.2$, $0.5$ ve $0.85$ olmak üzere üç sabit noktası vardır.
:::

::: proposition prop:fixed-point-interval (Bir aralıkta sabit noktalar)
$f : [a, b] \to [a, b]$ sürekli olsun. O zaman $f$'nin bir sabit noktası vardır.
:::

::: proof
$g(x) = f(x) - x$ olsun. $g$, $[a, b]$ üzerinde süreklidir. $f(a) \ge a$ ve $f(b) \le b$ olduğundan $g(a) \ge 0 \ge g(b)$ olur. @thm:intermediate-value gereğince $g(p) = 0$ olan, yani $f(p) = p$ olan bir $p \in [a, b]$ vardır.
:::

::: lean prop:fixed-point-interval
:::

::: example ex:int-fixed-points (Sabit noktalar)
1. $[0, 1]$ üzerinde $f(x) = (x^2 + 1)/3$ olsun. $0 \le x \le 1$ için $\tfrac13 \le f(x) \le \tfrac23$ olur, yani $f$, $[0, 1]$ aralığını kendi içine gönderir ve bir sabit noktası vardır. $x^2 + 1 = 3x$ denklemi $p = (3 - \sqrt5)/2 \approx 0.382$ verir. Öbür çözüm $(3 + \sqrt5)/2$, $[0, 1]$ içinde değildir.
2. $[0, 1]$ üzerinde $f(x) = x^2$ dönüşümünün $0$ ve $1$ olmak üzere iki sabit noktası vardır. Önerme en az bir sabit nokta garanti eder, tek bir tane değil.
3. Örnek olmayanlar. $\mathbb{R}$ üzerinde $x \mapsto x + 1$ dönüşümünün sabit noktası yoktur. $\mathbb{R}$ kapalı ve sınırlı bir aralık değildir. $(0, 1]$ üzerinde $x \mapsto x/2$ dönüşümünün sabit noktası yoktur. Aralık kapalı değildir. $x < \tfrac12$ için $f(x) = 1$ ve $x \ge \tfrac12$ için $f(x) = 0$ olan, $[0, 1]$ üzerindeki dönüşümün sabit noktası yoktur. Bu dönüşüm sürekli değildir.
:::

Üçüncü kullanım bir kiriştir. Tepelerdeki bir patika aynı yükseklikte başlayıp biter. Profilin, uzunluğu patikanın uzunluğunun yarısı olan yatay bir kirişi var mıdır? @fig:int-chord bir profil için böyle kirişleri gösteriyor.

::: figure fig:int-chord {fig=n1-universal-chord width=0.8}
$[0, 1]$ üzerinde $f(x) = 4x(1 - x)(0.4 + x)$ fonksiyonunun grafiği. $f(0) = f(1) = 0$ olur. Uçları grafik üzerinde aynı yükseklikte olan $\tfrac12$ uzunluğunda yatay bir kirişi ve $\tfrac13$ uzunluğunda bir kirişi vardır.
:::

::: proposition prop:int-half-chord (Yarı uzunlukta yatay kiriş)
$f$, $[0, 1]$ üzerinde sürekli ve $f(0) = f(1)$ olsun. O zaman $f(x + \tfrac12) = f(x)$ olan bir $x \in [0, \tfrac12]$ vardır.
:::

::: proof
$x \in [0, \tfrac12]$ için $g(x) = f(x + \tfrac12) - f(x)$ olsun. $g$ süreklidir ve şu eşitlik geçerlidir:
$$ g(0) + g(\tfrac12) = \big(f(\tfrac12) - f(0)\big) + \big(f(1) - f(\tfrac12)\big) = f(1) - f(0) = 0 . $$
Yani $g(0)$ ve $g(\tfrac12)$ ya $0$'dır ya da zıt işaretlidir. İki durumda da @thm:intermediate-value, $g(x) = 0$ olan bir $x \in [0, \tfrac12]$ verir.
:::

::: lean prop:int-half-chord
:::

$g(x) = f(x + \tfrac1n) - f(x)$ ile aynı fikir, her $n \ge 1$ için $1/n$ uzunluğunda bir kiriş verir. $1/n$ biçiminde olmayan uzunluklar için önerme doğru olmayabilir. @exr:int-universal-chord her iki kısmı da verir.

::: pitfall pit:int-into-itself
@prop:fixed-point-interval, $[a, b]$ aralığını aynı $[a, b]$ aralığına gönderen bir dönüşüm ister. $f(x) = x + 1$ dönüşümü $[0, 1]$ üzerinde süreklidir ve değerleri $[1, 2]$ kapalı aralığındadır, ama sabit noktası yoktur. İspat en başta bozulur: $f(b) \le b$ yanlıştır.
:::

::: check chk:int-roots-fixed-points
1. $p(x) = x^3 + 4x - 2$ için @prop:odd-degree-root ispatındaki $M$ değerini verin ve $p(M)$ ile $p(-M)$ işaretlerini kontrol edin.
2. $f(x) = 1 - x^3$ fonksiyonunun $[0, 1]$ içinde bir sabit noktası olduğunu gösterin ve onu uzunluğu $\tfrac14$ olan bir aralıkta bulun.
3. $f$'nin sabit noktası $0$ olmasına rağmen, @prop:fixed-point-interval neden $[0, 1]$ üzerinde $f(x) = 2x$ için uygulanamaz?
:::
