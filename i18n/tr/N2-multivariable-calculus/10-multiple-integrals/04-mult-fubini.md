---
title: Bir kutu üzerinde Fubini teoremi
source: content/N2-multivariable-calculus/10-multiple-integrals/04-mult-fubini.md
source_hash: "375de7e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir somun ekmeğin hacmini bulmak için onu ince dilimlere kesin ve dilimlerin alanlarını, her birini kalınlığıyla çarparak toplayın. @fig:mult-fubini-slices bunu, bir dikdörtgen üzerindeki grafiğin altında kalan cisim için gösteriyor. Sabit bir $x$ için dilim, $y \mapsto f(x, y)$ eğrisinin altındaki bölgedir, bu yüzden alanı tek değişkenli $A(x) = \int_c^d f(x, y) \, dy$ integralidir. Hacim yine tek değişkenli bir integral olan $\int_a^b A(x) \, dx$ olmalıdır. Fubini teoremi bunun doğru olduğunu söyler.

::: figure fig:mult-fubini-slices {fig=n2-fubini-slices width=0.95}
(a) $[0, 2] \times [0, 1]$ üzerinde $f(x, y) = 1.2 + 0.4x - 0.6y^2$ grafiğinin altındaki cisim ve $x = 1.2$ noktasındaki dilimi. (b) $x$ noktasındaki dilimin alanı $A(x) = \int_0^1 f(x, y) \, dy = 1 + 0.4x$ olur. Cismin hacmi $\int_0^2 A(x) \, dx = 2.8$ olup (b) içindeki doğrunun altında kalan alandır.
:::

$\mathbb{R}^{m+k}$ içindeki bir noktayı $(\mathbf{x}, \mathbf{y})$ diye yazarız. Burada $\mathbf{x}$, $\mathbb{R}^m$ içindedir ve $\mathbf{y}$, $\mathbb{R}^k$ içindedir. $A$, $\mathbb{R}^m$ içinde bir kutu ve $B$, $\mathbb{R}^k$ içinde bir kutu ise $A \times B$, $\mathbb{R}^{m+k}$ içinde bir kutudur ve $v(A \times B) = v(A) \, v(B)$ olur. $A$'nın bir $P_A$ bölüntüsü ile $B$'nin bir $P_B$ bölüntüsü birlikte $A \times B$'nin bir $P$ bölüntüsünü oluşturur. Bu bölüntünün alt kutuları, $P_A$'nın bir $S$ alt kutusu ile $P_B$'nin bir $T$ alt kutusunun $S \times T$ çarpımlarıdır. $A \times B$'nin her bölüntüsü bu biçimdedir.

::: theorem thm:fubini-box (Bir kutu üzerinde Fubini teoremi)
$A \subseteq \mathbb{R}^m$ ve $B \subseteq \mathbb{R}^k$ kutular olsun ve $f \colon A \times B \to \mathbb{R}$ integrallenebilir olsun. $A$ içindeki her $\mathbf{x}$ için $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ fonksiyonunun $B$ üzerinde integrallenebilir olduğunu varsayın ve şu fonksiyonu tanımlayın:
$$ F(\mathbf{x}) = \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} . $$
O zaman $F$, $A$ üzerinde integrallenebilirdir ve
$$ \int_{A \times B} f = \int_A F = \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} . $$ {#eq:mult-fubini}
$f$ sürekli ise varsayımlar sağlanır, $F$ süreklidir ve $\mathbf{x}$ ile $\mathbf{y}$'nin rolleri değiştirilince de aynısı geçerlidir:
$$ \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} = \int_B \Big( \int_A f(\mathbf{x}, \mathbf{y}) \, d\mathbf{x} \Big) d\mathbf{y} . $$
:::

::: proof
$P$, $P_A$ ve $P_B$ ile oluşan, $A \times B$'nin bir bölüntüsü olsun. $P_A$'nın bir $S$ alt kutusunu ve $S$ içinde bir $\mathbf{x}$ noktasını sabitleyin. $P_B$'nin her $T$ alt kutusu ve $T$ içindeki her $\mathbf{y}$ için $(\mathbf{x}, \mathbf{y})$ noktası $S \times T$ içindedir, bu yüzden $f(\mathbf{x}, \mathbf{y}) \ge m_{S \times T}(f)$ olur. Dolayısıyla $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ fonksiyonunun $T$ üzerindeki infimumu en az $m_{S \times T}(f)$ kadardır ve
$$ F(\mathbf{x}) \ge L\big(f(\mathbf{x}, \cdot), P_B\big) \ge \sum_T m_{S \times T}(f) \, v(T) . $$
Sağ taraf $\mathbf{x}$'e bağlı değildir, bu yüzden $m_S(F)$ için de bir alt sınırdır. $v(S)$ ile çarpın ve $S$ üzerinden toplayın:
$$ L(F, P_A) = \sum_S m_S(F) \, v(S) \ge \sum_S \sum_T m_{S \times T}(f) \, v(S) \, v(T) = L(f, P) . $$
Aynı biçimde $U(F, P_A) \le U(f, P)$ olur. Birlikte,
$$ L(f, P) \le L(F, P_A) \le U(F, P_A) \le U(f, P) . $$ {#eq:mult-fubini-chain}
$f$ integrallenebilir olduğundan her $\varepsilon > 0$ için $U(f, P) - L(f, P) < \varepsilon$ olan bir $P$ bölüntüsü vardır ve o zaman $U(F, P_A) - L(F, P_A) < \varepsilon$ olur. Böylece $F$, @prop:mult-riemann-criterion gereğince integrallenebilirdir. $\int_A F$ ve $\int_{A \times B} f$ ikisi de $L(f, P)$ ile $U(f, P)$ arasında yer alır, bu yüzden aralarındaki fark $\varepsilon$'dan küçüktür ve eşittirler.

Şimdi $f$ sürekli olsun. O zaman $f$, $A \times B$ üzerinde integrallenebilirdir ve her $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ fonksiyonu $B$ üzerinde süreklidir, bu yüzden @thm:continuous-integrable-box gereğince integrallenebilirdir. @thm:uniform-continuity-rn gereğince her $\varepsilon > 0$ için, $\lVert \mathbf{x} - \mathbf{x}' \rVert < \delta$ olduğunda $|f(\mathbf{x}, \mathbf{y}) - f(\mathbf{x}', \mathbf{y})| < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır; çünkü iki nokta arasındaki uzaklık $\lVert \mathbf{x} - \mathbf{x}' \rVert$ kadardır. O zaman @thm:mult-integral-properties gereğince $|F(\mathbf{x}) - F(\mathbf{x}')| \le \varepsilon \, v(B)$ olur, yani $F$ süreklidir. Diğer sıra için ispat, $\mathbf{x}$ ile $\mathbf{y}$'nin rolleri değiştirilerek aynen yapılır.
:::

::: lean thm:fubini-box
:::

@eq:mult-fubini eşitliğinin sağındaki integrallere **ardışık integral** (iterated integral) denir. Parantezleri çoğu zaman atar ve $\int_a^b \int_c^d f(x, y) \, dy \, dx$ yazarız. İç integral, iç çift olan $\int_c^d \dots dy$'ye aittir. Tekrar tekrar uygulanan teorem, bir kutu üzerinde sürekli bir fonksiyonun her integralini tek değişkenli $n$ integrale indirger.

::: corollary cor:mult-iterated (Ardışık integraller) {lean="none: the statement has n nested integrals, and this library states Fubini's theorem only for a box split into two factors"}
$f$, $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ üzerinde sürekli olsun. O zaman şu eşitlik geçerlidir:
$$ \int_Q f = \int_{a_1}^{b_1} \Big( \int_{a_2}^{b_2} \cdots \Big( \int_{a_n}^{b_n} f(x_1, \dots, x_n) \, dx_n \Big) \cdots dx_2 \Big) dx_1 , $$
ve $n$ integral herhangi bir sırayla alınabilir.
:::

::: proof
$n$ üzerinden tümevarımla. $n = 1$ için ispatlanacak bir şey yoktur. $n \ge 2$ için @thm:fubini-box teoremini $\mathbf{x} = (x_1, \dots, x_{n-1})$ ve $y = x_n$ ile uygulayın. $F(\mathbf{x}) = \int_{a_n}^{b_n} f(\mathbf{x}, x_n) \, dx_n$ fonksiyonu $\mathbb{R}^{n-1}$ içindeki bir kutu üzerinde süreklidir, bu yüzden ona tümevarım hipotezi uygulanır. Koordinatları başka bir sırayla yazdığımızda bir kutu, bölüntüleri ve hacmi değişmez, bu yüzden aynı argüman her sıra için geçerlidir.
:::

::: example ex:mult-fubini-exp (Sıra, işin miktarını değiştirir)
$Q = [0, 2] \times [0, 1]$ üzerinde $\iint_Q x e^{xy} \, dA$ integralini hesaplayalım. $y$ içeride olduğunda iç integral kolaydır, çünkü $x$ sabit bir çarpandır:
$$ \int_0^1 x e^{xy} \, dy = \big[ e^{xy} \big]_{y=0}^{y=1} = e^x - 1 , \qquad \int_0^2 (e^x - 1) \, dx = e^2 - 3 \approx 4.389 . $$
$x$ içeride olduğunda iç integral için kısmi integrasyon gerekir ve $y > 0$ için $\frac{2e^{2y}}{y} - \frac{e^{2y} - 1}{y^2}$ sonucunu verir. Bu, $(e^{2y} - 1)/y$ fonksiyonunun türevidir, bu yüzden dış integral $(e^2 - 1) - 2 = e^2 - 3$ olur; $y = 0$ noktasındaki limit 2'dir. Teoremin söylediği gibi iki sıra da aynı sayıyı verir ama bir sıra çok daha kısadır.
:::

::: example ex:mult-product (Çarpımlar)
$f(x, y) = g(x) h(y)$ olsun. Burada $g$, $[a, b]$ üzerinde sürekli ve $h$, $[c, d]$ üzerinde süreklidir. O zaman $g(x)$ iç integralde sabit bir çarpandır ve şu eşitlik elde edilir:
$$ \iint_{[a,b] \times [c,d]} g(x) h(y) \, dA = \int_a^b g(x) \Big( \int_c^d h(y) \, dy \Big) dx = \Big( \int_a^b g \Big) \Big( \int_c^d h \Big) . $$
Böylece $\iint_{[0,1]^2} e^{x+y} \, dA = \big( \int_0^1 e^x \, dx \big)^2 = (e - 1)^2$ bulunur. Bu değer @ex:mult-midpoint-sum içinde kullanılmıştı.
:::

::: pitfall pit:mult-fubini-unbounded
Teorem sınırlı, integrallenebilir bir fonksiyon ister. Bu olmadan iki ardışık integral birbirinden farklı olabilir. Orijini çıkarılmış birim kare üzerinde
$$ f(x, y) = \frac{x^2 - y^2}{(x^2 + y^2)^2} $$
olsun. $y/(x^2 + y^2)$ ifadesinin $y$'ye göre türevi $f(x, y)$ olduğundan $x > 0$ için şunlar elde edilir:
$$ \int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2} , \qquad \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac{\pi}{4} . $$
Ama $f(y, x) = -f(x, y)$ olduğundan diğer sırada aynı hesap $-\pi/4$ verir. @fig:mult-fubini-failure nedenini gösteriyor. Fonksiyon köşegenin altında pozitif, üstünde negatiftir ve orijin yakınında her iki işaretten de çok büyük değerler alır: $f(x, 0) = 1/x^2$. Fonksiyon sınırlı değildir, bu yüzden kare üzerinde integrallenebilir değildir ve teorem hiçbir şey söylemez.
:::

::: figure fig:mult-fubini-failure {fig=n2-fubini-failure width=0.95}
(a) Birim karede $f(x, y) = (x^2 - y^2)/(x^2 + y^2)^2$ fonksiyonunun $f = \pm 1, \pm 2, \pm 4, \pm 8$ düzey eğrileri. Bunlar orijinden geçen ilmeklerdir ve $f$ orijin yakınında sınırsızdır. (b) İç integraller: $\int_0^1 f(t, y) \, dy = 1/(1 + t^2)$ ve $\int_0^1 f(x, t) \, dx = -1/(1 + t^2)$. Bunların $[0, 1]$ üzerindeki integralleri $\pi/4$ ve $-\pi/4$'tür.
:::

::: check chk:mult-fubini
1. $\iint_{[0,1] \times [1,2]} (x^2 + y) \, dA$ integralini iki sırayla da hesaplayın.
2. $\iiint_{[0,1]^3} xyz \, dV$ ve $\iiint_{[0,1]^3} (x + yz) \, dV$ integrallerini hesaplayın.
:::
