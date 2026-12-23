---
title: "Yumuşatma"
source: content/C6-signal-processing/08-image-processing/02-imgp-gaussian.md
source_hash: "9a7374e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yumuşatan bir filtrenin ağırlıkları hangileri olmalıdır? İki özellik istiyoruz. Filtre, hızlı olması için bir çarpım olmalıdır. Ayrıca hiçbir yönü yeğlememelidir.

::: theorem thm:imgp-gaussian (Çarpım ve dönme) {lean="none: the characterization of the Gaussian by product form and rotation invariance needs a functional equation for continuous functions on the plane, which has no short proof from Mathlib"}
$h \colon \mathbb{R}^2 \to \mathbb{R}$ sürekli ve integrallenebilir olsun. $p, q \colon \mathbb{R} \to \mathbb{R}$ gibi iki fonksiyon için $h(x, y) = p(x) \, q(y)$ olduğunu ve $h$'nin $0$ etrafındaki dönmeler altında değişmediğini varsayalım. O zaman $h = 0$'dır ya da şunu sağlayan $c \ne 0$ ve $a > 0$ vardır:
$$ h(x, y) = c \, e^{-a(x^2 + y^2)} . $$
:::

::: proof
$h(0,0) = p(0) q(0) = 0$ olduğunu varsayalım. $p(0) = 0$ ise her $y$ için $h(0, y) = 0$'dır, $q(0) = 0$ ise her $x$ için $h(x, 0) = 0$'dır. İki durumda da $h$, $0$'dan geçen bir doğru üzerinde $0$'dır. Bu doğru $0$ merkezli her çemberle karşılaşır ve $h$ her çember üzerinde sabittir. Demek ki $h = 0$'dır.

Şimdi $c = h(0,0) \ne 0$ ve $g = h/c$ olsun. $p(x) q(y) \, p(0) q(0) = p(x) q(0) \, p(0) q(y)$ olduğundan $g(x, y) = g(x, 0) \, g(0, y)$'dir. $t \ge 0$ için $\psi(t) = g(\sqrt t, 0)$ olsun. $g$ fonksiyonu yalnızca $0$'a uzaklığa bağlıdır, dolayısıyla $g(x, y) = \psi(x^2 + y^2)$'dir. Çarpım şu olur:
$$ \psi(s + t) = \psi(s) \, \psi(t) \qquad (s, t \ge 0) , \qquad \psi(0) = 1 . $$ {#eq:imgp-functional}
$\psi$ fonksiyonu süreklidir. Hiçbir yerde $0$ değildir: $\psi(t) = 0$ ise $\psi(\frac t2)^2 = 0$'dır, dolayısıyla her $n$ için $\psi(2^{-n} t) = 0$'dır ve bu, $\psi(0) = 1$ ve süreklilik ile çelişir. Demek ki $\psi(t) = \psi(\frac t2)^2 > 0$'dır.

O hâlde $\ell = \log \psi$ süreklidir ve $\ell(s + t) = \ell(s) + \ell(t)$'dir. Bu, $n$ tam sayıları için $\ell(nt) = n \ell(t)$, sonra $r \ge 0$ rasyonel sayıları için $\ell(r) = r \ell(1)$ ve süreklilik gereğince bütün $r \ge 0$ gerçek sayıları için aynısını verir. $a = -\ell(1)$ ile $h(x, y) = c \, e^{-a(x^2 + y^2)}$ elde ederiz. $a \le 0$ ise her yerde $|h| \ge |c|$'dir ve $h$ integrallenebilir değildir. Demek ki $a > 0$'dır.
:::

Teorem düzlemdeki fonksiyonlardan söz eder. Izgarada dönmenin kesin bir anlamı yoktur ve Gauss fonksiyonunu örnekleriz. Genişliği $s$ olan **Gauss filtresi**nin (Gaussian filter) ağırlıkları, $|k| \le r$ tam sayıları için $e^{-k^2/(2s^2)}$'dir; burada $r$, $3s$'nin yukarıya doğru bir tam sayıya yuvarlanmış hâlidir. Bunları toplamlarına böler ve satırlar boyunca ve sütunlar boyunca filtreleriz. $s = 1$ için ağırlıklar şunlardır:
$$ 0.0044, \quad 0.0540, \quad 0.2420, \quad 0.3991, \quad 0.2420, \quad 0.0540, \quad 0.0044 . $$

## Bütün genişlikler bir arada

Düzlemde, $s > 0$ için $G_s(x) = \frac{1}{2\pi s^2} e^{-|x|^2/(2s^2)}$ olsun. İntegrali $1$'dir ve dönüşümü, @thm:ftr-gaussian gereğince, $e^{-2\pi^2 s^2 |\xi|^2}$'dir. Böyle iki dönüşümün çarpımı, $s^2 = s_1^2 + s_2^2$ ile, yine böyle bir dönüşümdür. Demek ki
$$ G_{s_1} * G_{s_2} = G_{\sqrt{s_1^2 + s_2^2}} $$ {#eq:imgp-semigroup}
eşitliği @thm:ftr-convolution ve @cor:ftr-injective gereğince önce hemen her yerde, sonra da, iki taraf sürekli olduğundan, her yerde geçerlidir. Sırayla $3$ ve $4$ genişlikleriyle yumuşatmak, $5$ genişliğiyle yumuşatmaktır. Genişliklerin kareleri toplanır, dolayısıyla $t = \frac12 s^2$ doğal bir saattir.

::: proposition prop:imgp-scale-space (Yumuşatma ısı denklemini çözer) {lean="none: the heat equation for the Gaussian smoothing needs differentiation under the integral sign on the plane and the limit as t tends to 0, which Mathlib does not give as a short proof"}
$f \colon \mathbb{R}^2 \to \mathbb{R}$ sınırlı ve sürekli olsun ve $t > 0$ için, $s = \sqrt{2t}$ ile, $u(x, t) = (G_s * f)(x)$ olsun. O zaman:

1. $t > 0$ için $\frac{\partial u}{\partial t} = \Delta u$'dur ve her $x$ için, $t \to 0$ iken $u(x, t) \to f(x)$'tir;
2. $u(\cdot, t)$'nin en küçük üst sınırı en çok $f$'ninki kadardır ve $t$ arttıkça artmaz.
:::

::: proof
$H_t = G_{\sqrt{2t}} = \frac{1}{4\pi t} e^{-|x|^2/(4t)}$ olsun. Türev alarak şunu elde ederiz:
$$ \frac{\partial H_t}{\partial t} = \Big( \frac{|x|^2}{4t^2} - \frac1t \Big) H_t = \Delta H_t . $$ {#eq:imgp-heat}
$(0, \infty)$'un kompakt bir aralığındaki $t$'ler ve sınırlı bir kümedeki $x$'ler için, $H_t(x - y)$'nin birinci ve ikinci mertebeden türevleri $y$'nin integrallenebilir ortak bir fonksiyonuyla sınırlıdır. $f$ sınırlı olduğundan integralin içinde türev alabiliriz. Demek ki $u$ denklemi çözer. $y = x - \sqrt t \, z$ değişken değiştirmesi
$$ u(x, t) = \int_{\mathbb{R}^2} f(x - \sqrt t \, z) \, H_1(z) \, dz , $$ {#eq:imgp-mean-value}
verir ve bu, @thm:mct-dominated gereğince $f(x)$'e yakınsar.

2\. maddede $u(x, t)$, toplamı $1$ olan pozitif ağırlıklarla $f$'nin değerlerinin bir ortalamasıdır, dolayısıyla en çok $f$'nin en küçük üst sınırıdır. $t' > t$ için $u(\cdot, t')$ fonksiyonu, $f$ sınırlı olduğundan, @eq:imgp-semigroup ve @thm:fub-fubini gereğince $u(\cdot, t)$'nin bir yumuşatmasıdır ve aynı akıl yürütme uygulanır.
:::

$u(\cdot, 0) = f$ olmak üzere $u(\cdot, t)$, $t \ge 0$, ailesine $f$ görüntüsünün **ölçek uzayı** (scale space) denir. Önce ince ayrıntılar kaybolur. 2\. madde $f$ için ve $-f$ için kullanılınca, yumuşatma hiçbir noktayı en parlak noktadan daha parlak ya da en karanlık noktadan daha karanlık yapmaz. Önerme, daha küçük yerel maksimumlar üzerine hiçbir şey söylemez.

::: check chk:imgp-gaussian
1. $e^{-|x| - |y|}$ fonksiyonu bir çarpımdır. @thm:imgp-gaussian teoreminin hangi varsayımını bozar?
2. Bir görüntü $5$ genişliğiyle yumuşatılmıştır. Hangi ek genişlik toplam $13$ genişliğini verir?
3. $f$ sabitse @prop:imgp-scale-space $u$ hakkında ne söyler?
:::
