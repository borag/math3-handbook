---
title: Alıştırmalar
source: content/N1-calculus/05-continuity/exercises.md
source_hash: "4121214c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cont-linear-limits {level=1}
@def:function-limit ile $\lim_{x \to 2} (3x - 1) = 5$ ve $\lim_{x \to -1} (4 - 2x) = 6$ olduğunu ispatlayın. Her biri için, $\varepsilon = 0.01$ ile işe yarayan bir $\delta$ verin.
:::

::: exercise exr:cont-quadratic-limit {level=1}
@def:function-limit ile $\lim_{x \to 3} x^2 = 9$ olduğunu ispatlayın. Önce $x$'i $|x - 3| < 1$ ile kısıtlayın ve $|x + 3|$ için bir sınır bulun. $\varepsilon = 0.1$ için işe yarayan bir $\delta$ verin ve bunu $x = 3 \pm \delta$ noktalarının ikisinde de kontrol edin.
:::

::: exercise exr:cont-rational-limit {level=1}
@def:function-limit ile $\lim_{x \to 1} \dfrac{1}{x + 1} = \dfrac12$ ve $\lim_{x \to 2} \dfrac{x^2 - 4}{x - 2} = 4$ olduğunu ispatlayın.
:::

::: exercise exr:cont-one-sided-compute {level=1}
Verilen noktada iki tek yönlü limiti de bulun ve limitin var olup olmadığına karar verin.

1. $f(x) = \dfrac{|x|}{x}$ fonksiyonu, $0$ noktasında.
2. $f(x) = \lfloor x \rfloor$ fonksiyonu, $2$ noktasında ve $2.5$ noktasında.
3. $f(x) = \dfrac{x^2 + x}{|x|}$ fonksiyonu, $0$ noktasında.
4. $f(x) = \sqrt{x - 1}$ fonksiyonu, $1$ noktasında; burada tanım kümesi $[1, \infty)$ aralığıdır.
:::

::: exercise exr:cont-infinity-compute {level=1}
@def:limit-at-infinity ile $\lim_{x \to \infty} \dfrac{3x + 2}{x - 1} = 3$ olduğunu ispatlayın ve $\varepsilon = 0.01$ için işe yarayan bir $M$ verin. Sonra @sec:cont-limit-algebra kısmındaki kurallarla $\lim_{x \to \infty} \dfrac{x^2}{x^2 + 1}$ ve $\lim_{x \to -\infty} \dfrac{x^3 + 1}{2x^3 - x}$ limitlerini bulun.
:::

::: exercise exr:cont-classify-ex {level=1}
Her fonksiyon için süreksiz olduğu noktaları bulun ve her süreksizliği sıçrama, kaldırılabilir ya da esaslı olarak sınıflandırın.

1. $f(x) = x - \lfloor x \rfloor$.
2. $x \ne 3$ için $f(x) = \dfrac{x^2 - 9}{x - 3}$ ve $f(3) = 0$.
3. $x \ne 1$ için $f(x) = \dfrac{1}{x - 1}$ ve $f(1) = 0$.
4. $x \le 1$ için $f(x) = x^2$ ve $x > 1$ için $f(x) = 2x - 1$.
:::

::: exercise exr:cont-one-point {level=2}
Rasyonel $x$ için $f(x) = x$ ve irrasyonel $x$ için $f(x) = 0$ olsun. $f$ fonksiyonunun $0$ noktasında sürekli, her $a \ne 0$ noktasında süreksiz olduğunu ispatlayın. Sonra yalnızca $1$ ve $2$ noktalarında sürekli olan bir fonksiyon verin.
:::

::: exercise exr:cont-sequential-infinity {level=2}
Sonsuzda limit için bir dizisel ölçüt ifade edin: $\lim_{x \to \infty} f(x) = L$ eşitliği ancak ve ancak tanım kümesinde $x_n \to \infty$ olan her $(x_n)$ dizisi için $f(x_n) \to L$ ise sağlanır. @thm:sequential-criterion ispatını izleyerek iki yönü de ispatlayın. İkinci yön $x_n$ noktalarını nerede seçer?
:::

::: exercise exr:cont-max-min {level=2}
$f$ ve $g$ fonksiyonları $a$ noktasında sürekli olsun. $\max(f, g)$ ve $\min(f, g)$ fonksiyonlarının $a$ noktasında sürekli olduğunu ispatlayın. $\max(u, v) = \tfrac12\big(u + v + |u - v|\big)$ özdeşliğini kullanın ve $\min$ için benzer özdeşliği bulun.
:::

::: exercise exr:cont-cancellation {level=2 compute=true}
$x = 10^{-k}$, $k = 1, \dots, 17$ için `float64` ile $(\sqrt{1 + x} - 1)/x$ ve $1/(\sqrt{1 + x} + 1)$ değerlerini yazdıran kısa bir program yazın.

1. Hangi $k$ değerleri için ilk formül $\tfrac12$ ile 6 basamağa kadar uyuşur? Hangi $k$ için 0 verir?
2. İlk formülün başarısızlığını, 1 civarındaki ardışık `float64` sayıları arasındaki aralığın büyüklüğüyle açıklayın; bu aralık yaklaşık $2.2 \times 10^{-16}$'dır.
3. İki formülün de $x \to 0$ iken limitinin $\tfrac12$ olduğunu ispatlayın ve ikincisinin neden daha iyi bir program olduğunu açıklayın.
:::

::: exercise exr:cont-lipschitz {level=2}
$D$ üzerinde bir $f$ fonksiyonu, her $x, y \in D$ için $|f(x) - f(y)| \le K|x - y|$ ise $K$ sabitiyle Lipschitz'tir. Böyle bir fonksiyonun $D$'nin her noktasında, yalnızca $\varepsilon$'a bağlı bir $\delta$ ile sürekli olduğunu ispatlayın. $|x|$, $\sqrt{x^2 + 1}$ ve $[1, \infty)$ üzerinde $1/x$ fonksiyonlarının Lipschitz olduğunu gösterin ve her biri için bir sabit bulun.
:::

::: exercise exr:cont-limit-composition {level=2}
$\lim_{x \to a} g(x) = b$ olsun ve $f$ fonksiyonu $b$ noktasında sürekli olsun. $\lim_{x \to a} f(g(x)) = f(b)$ olduğunu ispatlayın. Bunu kullanarak $\lim_{x \to 0} \sqrt{4 + x^2}$ ve $\lim_{x \to \infty} \sqrt{\dfrac{9x + 1}{x + 2}}$ limitlerini bulun. @pit:cont-limit-of-composition uyarısının bu sonuçla neden çelişmediğini açıklayın.
:::

::: exercise exr:cont-monotone-jumps {level=3}
$f$ fonksiyonu $[a, b]$ üzerinde artan olsun.

1. $a < c_1 < c_2 < \dots < c_k < b$ noktaları, $f$ fonksiyonunun $j_1, \dots, j_k$ sıçramalarına sahip olduğu noktalar olsun. $j_1 + \dots + j_k \le f(b) - f(a)$ olduğunu ispatlayın.
2. Her $n \ge 1$ için $(a, b)$ içinde $1/n$'den büyük en çok $n\big(f(b) - f(a)\big)$ sıçrama olduğunu çıkarın.
3. Madde 2'yi kullanarak @prop:monotone-discontinuities-countable için ikinci bir ispat verin; bu ispat süreksizlikleri $\mathbb{Q}$'ya eşlemek yerine listelesin.
:::

::: exercise exr:cont-additive {level=3}
$f : \mathbb{R} \to \mathbb{R}$ sürekli olsun, her $x$ ve $y$ için $f(x + y) = f(x) + f(y)$ olsun ve $c = f(1)$ olsun.

1. $f(0) = 0$, $f(-x) = -f(x)$ ve her $n$ tam sayısı için $f(nx) = n f(x)$ olduğunu ispatlayın.
2. Her $p/q$ rasyonel sayısı için $f(p/q) = c\,p/q$ olduğunu ispatlayın.
3. Sürekliliği ve @thm:reals-rationals-dense teoremini kullanarak her $x$ için $f(x) = cx$ olduğunu ispatlayın.
:::

::: exercise exr:cont-jumps-at-rationals {level=3}
Rasyonel sayıları $r_1, r_2, r_3, \dots$ olarak sıralayın (F1, Bölüm 10 gereğince sayılabilirler) ve şu fonksiyonu tanımlayın:
$$ f(x) = \sum_{n \,:\, r_n < x} \frac{1}{2^n} , $$
yani $r_n < x$ olan $n$ değerleri üzerinden $2^{-n}$ terimlerinin toplamı. Bölüm 4'ü kullanarak serinin her $x$ için yakınsadığını gösterin. $f$ fonksiyonunun artan olduğunu, $r_n$ noktasında $2^{-n}$ büyüklüğünde bir sıçrama yaptığını ve her irrasyonel sayıda sürekli olduğunu ispatlayın.
:::

::: exercise exr:cont-doubling {level=3}
$f : \mathbb{R} \to \mathbb{R}$ sürekli olsun ve her $x$ için $f(2x) = f(x)$ olsun. $f$ fonksiyonunun sabit olduğunu ispatlayın. Sonuç süreklilik olmadan doğru mudur?
:::

::: exercise exr:cont-thomae-volterra {level=4 source=abbott2015}
Her rasyonel sayıda sürekli ve her irrasyonel sayıda süreksiz olan hiçbir $f : \mathbb{R} \to \mathbb{R}$ fonksiyonunun bulunmadığını ispatlayın. Thomae fonksiyonu (@prop:cont-thomae) karşıt durumun mümkün olduğunu gösterir. Şu adımları izleyin.

1. $n \ge 1$ için, $x$ noktasının çevresinde $f$ fonksiyonunun herhangi iki değerinin farkının $1/n$'den küçük olduğu bir açık aralık varsa $x$ noktasına $n$ için iyi deyin. $f$ fonksiyonunun ancak ve ancak $x$ her $n$ için iyiyse $x$ noktasında sürekli olduğunu ispatlayın.
2. $n$ için iyi olan noktaların, şu özelliğe sahip bir $G_n$ kümesi oluşturduğunu ispatlayın: $G_n$'nin her noktası, $G_n$ içinde kalan bir açık aralıkta bulunur.
3. $f$'nin sürekli olduğu noktaların tam olarak rasyonel sayılar olduğunu varsayın. Rasyonelleri $r_1, r_2, \dots$ olarak sıralayın ve $I_n \subseteq G_n$, $r_n \notin I_n$ olacak şekilde $I_1 \supseteq I_2 \supseteq \dots$ kapalı aralıklarını kurun. @prop:reals-nested-intervals önermesini kullanarak hepsinde bulunan bir nokta bulun ve bir çelişkiye ulaşın.
:::

## Konuşalım

- Okulda bir limit, $x = a$ konarak bulunuyordu. Bunun ne zaman doğru cevabı verdiğini bir arkadaşınızla tartışın ve yanlış cevap veren bir örnek ile hiç cevap vermeyen bir örnek verin.
- Limitin tanımı “her $\varepsilon$ için bir $\delta$ vardır” biçimindedir. Sıra tersine çevrilip “öyle bir $\delta$ vardır ki her $\varepsilon$ için” dendiğinde neyin değiştiğini tartışın. Ters ifadeyi hangi fonksiyonlar sağlar?
- Sürekli bir fonksiyonun grafiği her zaman kalem kaldırılmadan çizilir mi? @fig:cont-thomae ve $1/x$ ile tartışın.
- @fig:cont-epsilon-delta ile $\varepsilon$ ve $\delta$ sayılarının ne anlama geldiğini ve daha küçük bir $\varepsilon$ için neden daha küçük bir $\delta$ gerektiğini bir arkadaşınıza açıklayın.
- Küçük proje: $a = 1$ noktasında $f(x) = x^2$ için, $\varepsilon < 1$ olduğunda işe yarayan en büyük $\delta$, 1 noktasından $x^2 = 1 \pm \varepsilon$ denkleminin iki çözümünden yakın olanına olan uzaklıktır. $\varepsilon = 0.5, 0.1, 0.01, 0.001$ için bu $\delta$ değerini ve @ex:cont-limit-proofs içindeki $\delta = \min(1, \varepsilon/3)$ değerini yazdıran bir program yazın. Bunların oranının $\varepsilon \to 0$ iken limitini bulun ve grafiğin 1 noktasındaki eğimiyle açıklayın.
