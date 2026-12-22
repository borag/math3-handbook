---
title: Çözümler
source: content/N1-calculus/07-derivative/solutions.md
source_hash: "a361b92f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:der-definition
1. Fark bölümü $\big((2 + h)^2 - 3(2 + h) - (4 - 6)\big)/h = (h + h^2)/h = 1 + h$ olur ve bu 1'e yakınsar. Yani $f'(2) = 1$.
2. $1/x$ fonksiyonunun 2'deki türevi $-\tfrac14$'tür, bu yüzden teğet doğru $y = \tfrac12 - \tfrac14(x - 2) = 1 - \tfrac x4$ olur.
3. Burada $f(1) = 1$ ve $f(1 + h) = |h| + 1 + h$ olur, bu yüzden fark bölümü $(|h| + h)/h$ olur. $h > 0$ için 2, $h < 0$ için 0'dır. Yani $f'_+(1) = 2$ ve $f'_-(1) = 0$.
:::

::: answer chk:der-linear
1. $1/x$ fonksiyonunun 1'deki teğet doğrusu $1/(1 + h) \approx 1 - h$ verir, bu yüzden $1/1.02 \approx 0.98$ olur. Hata $h^2/(1 + h) = 0.0004/1.02 < 0.0004$ olur. Gerçekte $1/1.02 = 0.98039\dots$ değeridir.
2. $(1 + h)^2 = 1 + 2h + h \cdot h$ olduğundan $\varepsilon(h) = h$ olur.
3. $|h| = Lh + h\,\varepsilon(h)$ olsun. $h > 0$ için $h$'ye bölmek $1 = L + \varepsilon(h)$ verir, bu yüzden $h \to 0^+$ limitinde $L = 1$ olur. $h < 0$ için $-1 = L + \varepsilon(h)$ verir, bu yüzden $L = -1$ olur. Bu ikisi birlikte doğru olamaz.
:::

::: answer chk:der-continuity
1. 2'ye yakın $x > 2$ için $f(x) = x^2 - 4$ olur ve fark bölümü $(4h + h^2)/h \to 4$ olur. 2'ye yakın $x < 2$ için $f(x) = 4 - x^2$ olur ve fark bölümü $(-4h - h^2)/h \to -4$ olur. Yani $f'_+(2) = 4$ ve $f'_-(2) = -4$ olur ve $f$ fonksiyonu 2'de türevlenebilir değildir.
2. $f(1) = 1$. Sağdan fark bölümü $\big(2(1 + h) - 1 - 1\big)/h = 2$ olur, soldan ise $\big((1 + h)^2 - 1\big)/h = 2 + h \to 2$ olur. Yani $f'(1) = 2$.
3. Evet. Fark bölümü $h|h|/h = |h|$ olur ve bu 0'a yakınsar. Yani 0'daki türev 0'dır.
:::

::: answer chk:der-rules
1. Bölüm kuralına göre türev şudur:
$$ \frac{(3x^2 - 2)(x^2 + 1) - (x^3 - 2x) \cdot 2x}{(x^2 + 1)^2} = \frac{x^4 + 5x^2 - 2}{(x^2 + 1)^2} . $$
2. $\big((2x + 1)^5\big)' = 5(2x + 1)^4 \cdot 2 = 10(2x + 1)^4$ olur ve $x^4$'ün katsayısı $10 \cdot 2^4 = 160$'tır. $(2x + 1)^5$ açılımı $32x^5$ ile başlar, bunun türevi $160x^4$'tür ve alt dereceli terimler $x^4$ vermez.
3. Zincir kuralı $(2x - 2)/\big(2\sqrt{x^2 - 2x + 5}\big) = (x - 1)/\sqrt{x^2 - 2x + 5}$ verir. $x^2 - 2x + 5 = (x - 1)^2 + 4 \ge 4$ olduğundan karekök yalnızca pozitif sayılarda alınır ve orada türevlenebilirdir.
:::

::: answer chk:der-inverse
1. $f$, kesin artan fonksiyonların toplamı olarak kesin artandır. $f(1) = 2$ ve $f'(x) = 5x^4 + 2$ olduğundan $g'(2) = 1/f'(1) = \tfrac17$ olur.
2. $(x^{2/3})' = \tfrac23 x^{-1/3}$. Zincir kuralıyla $\big((x^2 + 1)^{1/3}\big)' = \tfrac13 (x^2 + 1)^{-2/3} \cdot 2x = \dfrac{2x}{3(x^2 + 1)^{2/3}}$ olur.
3. $x^2$ fonksiyonu $(-1, 1)$ üzerinde monoton değildir: $f(-\tfrac12) = f(\tfrac12)$. Bu yüzden bu aralıkta tersi yoktur.
:::

::: answer chk:der-higher
1. $f(x) = (1 - x)^{-1}$ olduğundan $f'(x) = (1 - x)^{-2}$, $f''(x) = 2(1 - x)^{-3}$ olur ve tümevarımla $f^{(n)}(x) = n!/(1 - x)^{n + 1}$ bulunur.
2. $x > 0$ için $f'(x) = 3x^2$, $x < 0$ için $0$ olur. 0'da fark bölümü $h^2$ ya da 0 olduğundan $f'(0) = 0$ olur. Sonra $f'(h)/h$ değeri $3h$ ya da 0 olduğundan $x > 0$ için $f''(x) = 6x$, $x \le 0$ için $0$ olur. Yani $f''$ süreklidir ve $f$ fonksiyonu $C^2$ sınıfındadır. 0'da $f''(h)/h$ fark bölümü $h > 0$ için 6, $h < 0$ için 0 olur, bu yüzden $f'''(0)$ yoktur ve $f$ fonksiyonu $C^3$ sınıfında değildir.
3. $(fg)'' = f''g + 2f'g' + fg''$ ifadesinin türevini çarpım kuralıyla alın: $f'''g + f''g' + 2f''g' + 2f'g'' + f'g'' + fg''' = f'''g + 3f''g' + 3f'g'' + fg'''$.
:::

## Alıştırmalar

::: solution exr:der-definition-practice
1. Fark bölümü $\big((a + h)^2 + 3(a + h) - a^2 - 3a\big)/h = 2a + 3 + h$ olur, bu yüzden $f'(a) = 2a + 3$.
2. Fark bölümü $\frac1h\big(\frac{1}{a + h + 1} - \frac{1}{a + 1}\big) = \frac{-1}{(a + 1)(a + h + 1)}$ olur, bu yüzden $f'(a) = -1/(a + 1)^2$.
3. Fark bölümü $\dfrac{\sqrt a - \sqrt{a + h}}{h \sqrt a \sqrt{a + h}} = \dfrac{-1}{\sqrt a \sqrt{a + h}\,\big(\sqrt a + \sqrt{a + h}\big)}$ olur, bu yüzden $f'(a) = -1/(2a\sqrt a)$.
4. Binom teoremine göre fark bölümü $4a^3 + 6a^2 h + 4a h^2 + h^3$ olur, bu yüzden $f'(a) = 4a^3$.
:::

::: solution exr:der-tangent-lines
1. $f'(x) = 3x^2 - 1$ olduğundan $f'(1) = 2$ ve teğet doğru $y = 2x - 2$ olur. Sonra $x^3 - x - (2x - 2) = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$ olur, bu yüzden doğru grafiği $(-2, -6)$ noktasında yeniden keser.
2. $(t, t^2)$ noktasındaki teğet $y = t^2 + 2t(x - t) = 2tx - t^2$ olur. $t^2 = 1$ olduğunda $(0, -1)$ noktasından geçer. Yani noktalar $(1, 1)$ ve $(-1, 1)$, doğrular $y = 2x - 1$ ve $y = -2x - 1$ olur.
:::

::: solution exr:der-rules-practice
1. Çarpım kuralına göre $2x(x^3 - x) + (x^2 + 1)(3x^2 - 1) = 5x^4 - 1$ olur. Kontrol olarak çarpım $x^5 - x$ olur.
2. Bölüm kuralına göre $x \ne -1$ için $\dfrac{-(1 + x) - (1 - x)}{(1 + x)^2} = \dfrac{-2}{(1 + x)^2}$ olur.
3. Çarpım kuralına ve zincir kuralına göre $x < 1$ için $2x\sqrt{1 - x} - \dfrac{x^2}{2\sqrt{1 - x}} = \dfrac{4x - 5x^2}{2\sqrt{1 - x}}$ olur.
4. Zincir kuralına, kuvvet kuralına ve bölüm kuralına göre $x \ne 1$ için $3\Big(\dfrac{x + 1}{x - 1}\Big)^2 \cdot \dfrac{-2}{(x - 1)^2} = \dfrac{-6(x + 1)^2}{(x - 1)^4}$ olur.
:::

::: solution exr:der-one-sided
1. $|x| \ge 1$ için $f(x) = x^2 - 1$ ve $|x| < 1$ için $f(x) = 1 - x^2$ olur. $x \ne \pm 1$ olan her noktanın yakınında fonksiyon bu polinomlardan biridir, bu yüzden orada türevlenebilirdir. 1'de sağ fark bölümü $(2h + h^2)/h \to 2$, sol fark bölümü $(-2h - h^2)/h \to -2$ olur. $-1$'de sağ fark bölümü $(2h - h^2)/h \to 2$, sol fark bölümü $(-2h + h^2)/h \to -2$ olur. Yani $f$, $\pm 1$ dışındaki her noktada türevlenebilirdir.
2. @thm:differentiable-continuous gereğince $g$ fonksiyonu 1'de sürekli olmalıdır, bu yüzden $a + b = 1$ olur. Sonra sağ fark bölümü $\big(a(1 + h) + b - 1\big)/h = a$ olur ve sol fark bölümü 2'ye yakınsar. Yani $a = 2$ ve $b = -1$.
:::

::: solution exr:der-higher-practice
1. $f'(x) = x(1 + x^2)^{-1/2}$ ve $f''(x) = (1 + x^2)^{-1/2} - x^2 (1 + x^2)^{-3/2} = (1 + x^2)^{-3/2}$.
2. $f'(x) = -2(2x + 1)^{-2}$, $f''(x) = 2 \cdot 2^2 (2x + 1)^{-3}$ olur ve tümevarımla $f^{(n)}(x) = (-1)^n \, n! \, 2^n / (2x + 1)^{n + 1}$ bulunur.
3. $p''(1) = 2a = 4$ ile $a = 2$, $p'(1) = 2a + b = 3$ ile $b = -1$, $p(1) = a + b + c = 2$ ile $c = 1$ bulunur. Yani $p(x) = 2x^2 - x + 1$.
:::

::: solution exr:der-integer-powers
1. $(1/x^m)' = -m x^{m - 1}/x^{2m} = -m x^{-m - 1}$.
2. $a \ne 0$ ve $0 < |h| < |a|$ olsun, böylece $u = a + h$ sayısı $a$ ile aynı işarete sahip olur. $v = a$ alınca şunu buluruz:
$$ \frac1h \Big( \frac{1}{u^m} - \frac{1}{v^m} \Big) = \frac{v^m - u^m}{h \, u^m v^m} = - \frac{u^{m - 1} + u^{m - 2} v + \dots + v^{m - 1}}{u^m v^m} , $$
çünkü $u - v = h$. $h \to 0$ iken $u \to a$ olur, pay $m a^{m - 1}$'e, payda $a^{2m}$'e yakınsar. Limit $-m a^{-m - 1}$ olur.

$n \ge 1$ için kural @prop:power-rule ile verilir, $n = 0$ için iki taraf da 0'dır ve $n = -m < 0$ için kural yukarıdaki sonuçtur.
:::

::: solution exr:der-x2-sin
1. $x \ne 0$ için çarpım kuralı ve $(1/x)' = -1/x^2$ ile zincir kuralı $k'(x) = 2x \sin(1/x) + x^2 \cos(1/x) \cdot (-1/x^2) = 2x \sin(1/x) - \cos(1/x)$ verir.
2. $x_n = 1/(2\pi n)$ noktasında $k'(x_n) = 0 - 1 = -1$, $y_n = 1/(2\pi n + \pi)$ noktasında $k'(y_n) = 0 + 1 = 1$ olur. İki dizi de 0'a yakınsar, bu yüzden @thm:sequential-criterion gereğince $k'$ fonksiyonunun 0'da limiti yoktur.
3. Madde 1 ve $k'(0) = 0$ gereğince $k'$ her noktada vardır. 0'da limiti olmadığı için orada sürekli değildir. Yani $k$ fonksiyonu $C^1$ sınıfında değildir.
4. $m(x) = x^3 \sin(1/x)$ ve $m(0) = 0$ olsun. 0'da fark bölümü $h^2 \sin(1/h)$ olur ve $|h^2 \sin(1/h)| \le h^2$ olduğundan $m'(0) = 0$ olur. $x \ne 0$ için $m'(x) = 3x^2 \sin(1/x) - x\cos(1/x)$ olur ve $|m'(x)| \le 3x^2 + |x| \to 0$ olur. Yani $m'$, 0'da süreklidir; diğer noktalarda süreklilik kuralları gereğince süreklidir.
:::

::: solution exr:der-quotient-compute
1. Go ya da Python ile yapılan bir çalıştırma $3.1 \cdot 10^{-1}$, $3.0 \cdot 10^{-2}$ gibi hatalar verir. Hatalar her adımda onda birine iner ve $h = 10^{-8}$ için yaklaşık $4 \cdot 10^{-9}$ olur. Sonra büyürler: $h = 10^{-9}$ ile $10^{-11}$ arasında yaklaşık $2.5 \cdot 10^{-7}$, $h = 10^{-13}$ için yaklaşık $2.4 \cdot 10^{-3}$, $h = 10^{-16}$ için $3$ olur. Bu son değerde $1 + h$ yuvarlanıp 1 olur ve fark bölümü 0 olur. Büyük $h$ için kesin fark bölümünün hatası baskındır. Küçük $h$ için $f(1 + h) - f(1)$ çıkarması neredeyse bütün basamakları kaybettirir ve $h$'ye bölme yuvarlama hatasını büyütür.
2. Kesin fark bölümü $\big((1 + h)^3 - 1\big)/h = 3 + 3h + h^2$ olur, bu yüzden hatası $3h + h^2$ olur. $1 + h$, $f(1 + h)$ ve $f(1)$ sayıları 1'e yakındır ve her biri yaklaşık $10^{-16}$ yuvarlama hatası taşır. Bu hatalar farkta birbirini götürmez ve $h$'ye bölmeden sonra $10^{-16}/h$ büyüklüğünde olurlar. $3h + 10^{-16}/h$ toplamı $3h = 10^{-16}/h$ olduğunda, yani $h \approx 6 \cdot 10^{-9}$ için en küçüktür ve toplam hata $10^{-8}$ civarındadır. Bu, madde 1 ile uyuşur.
3. $(1 + h)^3 - (1 - h)^3 = 6h + 2h^3$ olur, bu yüzden simetrik fark bölümü tam olarak $3 + h^2$ olur ve hatası $h^2$'dir. $h^2 + 10^{-16}/h$ toplamı $h \approx 4 \cdot 10^{-6}$ civarında en küçüktür ve hata yaklaşık $10^{-10}$ olur. Bir çalıştırma, $h$ için $10^{-5}$ ile $10^{-7}$ arasında $10^{-10}$ civarında hatalar verir. Bu, en iyi tek yönlü fark bölümünden yüz kat daha iyidir.
:::

::: solution exr:der-even-odd
1. $f(-x) = f(x)$ eşitliğinin iki tarafının türevini zincir kuralıyla alın: $-f'(-x) = f'(x)$, yani $f'$ tek fonksiyondur. $f$ tek fonksiyon ise $f(-x) = -f(x)$ eşitliği $-f'(-x) = -f'(x)$ verir, yani $f'$ çifttir.
2. $f(x + p) = f(x)$ eşitliğinin iki tarafının türevini zincir kuralıyla alın: $f'(x + p) \cdot 1 = f'(x)$.
3. $f(x) = x + 1$ fonksiyonunun türevi çift olan 1'dir ve $f(-x) = 1 - x \ne -f(x)$.
:::

::: solution exr:der-tangent-pair
1. $(t, t^2)$ noktasındaki teğet $y = 2tx - t^2$ olur. $-3 = 2t - t^2$ olduğunda, yani $t^2 - 2t - 3 = (t - 3)(t + 1) = 0$ olduğunda $(1, -3)$ noktasından geçer. Yani $t = 3$ ya da $t = -1$ olur ve doğrular $y = 6x - 9$ ile $y = -2x - 1$ olur.
2. $a > 0$ için $(a, 1/a)$ noktasındaki teğet $y = 1/a - (x - a)/a^2 = 2/a - x/a^2$ olur. $x$ eksenini $x = 2a$ noktasında, $y$ eksenini $y = 2/a$ noktasında keser. Üçgenin dik kenarları $2a$ ve $2/a$ olur, bu yüzden alanı $\tfrac12 \cdot 2a \cdot 2/a = 2$ olur.
:::

::: solution exr:der-inverse-practice
1. $x < y$ için $x^3 < y^3$ ve $3x < 3y$ olur, bu yüzden $f(x) < f(y)$ olur. Sonra $f(1) = 5$ ve $f(0) = 1$ olur, ayrıca $f'(x) = 3x^2 + 3$. Yani $g'(5) = 1/f'(1) = \tfrac16$ ve $g'(1) = 1/f'(0) = \tfrac13$.
2. @thm:inverse-derivative gereğince $g'(y) = 1/f'(g(y))$ olur. Zincir kuralı ve bölüm kuralı $g''(b) = -f''(g(b))\,g'(b)/f'(g(b))^2 = -f''(a)/f'(a)^3$ verir. Burada $f''(x) = 6x$ olduğundan $g''(5) = -6/6^3 = -\tfrac1{36}$ olur.
:::

::: hint exr:der-caratheodory
1. $x \ne a$ için $\varphi$ fonksiyonu fark bölümü olmalıdır; $\varphi(a) = f'(a)$ alın. Karşıt yön için fark bölümü, $x \ne a$ olduğunda $\varphi(x)$'e eşittir.
2. $f(g(x)) - f(g(a)) = \psi(g(x))\big(g(x) - g(a)\big) = \psi(g(x))\,\varphi(x)\,(x - a)$. $\psi(g(x))\varphi(x)$ çarpanı, @thm:composition-continuous ve süreklilik kuralları gereğince $a$'da süreklidir ve $a$'daki değeri $f'(b)g'(a)$ olur. $g(x) - g(a)$ ile bölme yapılmaz.
3. $f(x)g(x) - f(a)g(a) = \big(\varphi_f(x) g(x) + f(a) \varphi_g(x)\big)(x - a)$.
:::

::: hint exr:der-leibniz
1. $n$'den $n + 1$'e geçişte her $f^{(k)} g^{(n - k)}$ teriminin türevini çarpım kuralıyla alın ve $f^{(k)} g^{(n + 1 - k)}$ içeren terimleri toplayın. Bunların katsayısı $\binom nk + \binom n{k-1}$ olur.
2. $f(x) = x^2$ ve $g(x) = 1/(1 - x)$ alın, burada $g^{(j)}(x) = j!/(1 - x)^{j + 1}$. Yalnızca $k \le 2$ olan terimler kalır ve toplamları $\dfrac{n!}{(1 - x)^{n + 1}}\big(x^2 + 2x(1 - x) + (1 - x)^2\big) = \dfrac{n!}{(1 - x)^{n + 1}}$ olur.
:::

::: hint exr:der-symmetric
1. Simetrik fark bölümü, $h$ ve $-h$ adımlarıyla alınan fark bölümlerinin ortalamasıdır. 0'daki $|x|$ için her $h$ değerinde 0'dır.
2. $\lambda_n = (y_n - a)/(y_n - x_n) \in (0, 1)$ ile fark bölümü $\lambda_n Q(y_n - a) + (1 - \lambda_n) Q(x_n - a)$ olur; burada $Q$, $a$'daki fark bölümüdür. $f'(a) = \lambda_n f'(a) + (1 - \lambda_n) f'(a)$ değerini çıkarın.
3. $y_n = 1/(2\pi n + \pi/2)$ ve $x_n = 1/(2\pi n + 3\pi/2)$ alın. O zaman $f(y_n) = y_n^2$ ve $f(x_n) = -x_n^2$ olur ve fark bölümü $2/\pi$'ye yakınsarken $f'(0) = 0$ olur.
:::

::: hint exr:der-only-at-zero
1. $|f(0)| \le 0$ ifadesi $f(0) = 0$ verir ve $|f(h)/h| \le |h|$ olur.
2. 0'da madde 1'i kullanın. $a \ne 0$ için $a$'ya yakınsayan rasyonel ve irrasyonel sayılar $a^2 \ne 0$ ve 0 değerlerini verir, bu yüzden $f$ fonksiyonu $a$'da sürekli değildir. @thm:differentiable-continuous kullanın.
3. Rasyonel noktalarda $x^2(x - 1)^2$, irrasyonel noktalarda 0 alın.
:::

::: hint exr:der-double-root
1. Her $x^j = \big((x - a) + a\big)^j$ kuvvetini binom teoremiyle açın, böylece $p(x) = \sum_k c_k (x - a)^k$ olur. O zaman $p(a) = c_0$ ve $p'(a) = c_1$ olur.
2. Madde 1'i $p(x) - mx - c$ polinomuna uygulayın. Doğru $(a, p(a))$ noktasından geçtiğinde bu polinomun $a$'daki değeri 0 olur ve $m = p'(a)$ olduğunda $a$'daki türevi 0 olur.
3. $x^4 - 2x^3 + 2x - 1 = (x - 1)^2 (x^2 - 1)$ olduğundan 1'deki teğet doğru $y = -2x + 1$ olur. İkinci soru için $x^4 - 2x^2 + 1 = (x^2 - 1)^2$ olur, bu yüzden $y = -1$ doğrusu $x = 1$ ve $x = -1$ noktalarında teğettir.
:::

::: hint exr:der-baire
$x \in I$ için $g_n(x)$ değerleri $f'(x)$'e yakınsar, çünkü $1/n$ bir $h \to 0$ adımıdır. $\varepsilon > 0$ ve verilen açık aralığın içinde bir $K$ kapalı aralığı seçin. $F_N = \{x \in K : |g_m(x) - g_n(x)| \le \varepsilon \text{ şu değerlerin her biri için: } m, n \ge N\}$ kümeleri kapalıdır ve birleşimleri $K$'dır. Hiçbir $F_N$ bir aralık içermeseydi, $K_N$ kümesi $F_N$ ile ayrık olacak biçimde iç içe $K_1 \supseteq K_2 \supseteq \dots$ kapalı aralıkları seçebilirdiniz; ortak noktaları hiçbir $F_N$ içinde olmazdı. Demek ki bir $F_N$ bir $J$ aralığı içerir ve $J$ üzerinde $|f' - g_N| \le \varepsilon$ eşitsizliği geçerlidir. $g_N$ sürekli olduğundan, daha küçük bir aralıkta $f'$ değerleri en çok $3\varepsilon$ kadar farklı olur. $\varepsilon = 1/k$ ile önceki adımın aralığının içinde tekrarlayın ve iç içe aralıkların ortak noktasını alın.
:::
