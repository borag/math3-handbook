---
title: Zincir kuralı ve ortalama değer eşitsizliği
source: content/N3-real-analysis/11-banach-derivatives/04-bder-rules.md
source_hash: "3cd0d47f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kalkülüsün kuralları, normlu uzaylar arasındaki dönüşümlere N1'dekiyle aynı ispatlarla taşınır. Ortalama değer teoremi bunun dışındadır. Eşitlik biçimi düzleme giden dönüşümlerde geçersizdir ve onun yerini bir eşitsizlik alır.

## Zincir kuralı

::: theorem thm:bder-chain-rule (Zincir kuralı)
$U \subseteq X$ ve $V \subseteq Y$ açık olsun, $f \colon U \to Y$ ve $g \colon V \to Z$ olsun ve $f(U) \subseteq V$ olsun. $f$, $a$ noktasında türevlenebilir olsun ve $g$, $b = f(a)$ noktasında türevlenebilir olsun. O zaman $g \circ f$, $a$ noktasında türevlenebilirdir ve
$$ D(g \circ f)(a) = Dg(b) \, Df(a) . $$ {#eq:bder-chain-rule}
:::

::: proof
$A = Df(a)$ ve $B = Dg(b)$ olsun; $r_f$ ve $r_g$ de sırasıyla $f$'nin $a$'daki ve $g$'nin $b$'deki kalanları olsun. Küçük $h$ için $k = f(a + h) - f(a) = A h + r_f(h)$ alalım. O zaman
$$ g(f(a + h)) - g(f(a)) - B A h = B \, r_f(h) + r_g(k) . $$
İlk terimin normu en çok $\lVert B \rVert \, \lVert r_f(h) \rVert$'dir ve bu $o(\lVert h \rVert)$'dir. İkinci terim için, $\lVert h \rVert < \eta$ iken $\lVert r_f(h) \rVert \le \lVert h \rVert$ olacak biçimde bir $\eta > 0$ seçin. O zaman $\lVert k \rVert \le (\lVert A \rVert + 1) \lVert h \rVert$ olur. $\varepsilon > 0$ olsun ve $\lVert k \rVert < \delta$ iken $\lVert r_g(k) \rVert \le \varepsilon \lVert k \rVert$ olacak biçimde bir $\delta > 0$ seçin. $\lVert h \rVert < \min(\eta, \delta / (\lVert A \rVert + 1))$ için $\lVert r_g(k) \rVert \le \varepsilon (\lVert A \rVert + 1) \lVert h \rVert$ buluruz. Yani ikinci terim de $o(\lVert h \rVert)$'dir ve @thm:nsp-bounded-continuous gereğince $BA$ sınırlı bir doğrusal dönüşümdür.
:::

::: lean thm:bder-chain-rule
:::

Sözle söylersek, bir bileşkenin türevi, türevlerin bileşkesidir. $X = Y = Z = \mathbb{R}$ için bu, N1'deki zincir kuralıdır (@thm:chain-rule). $\mathbb{R}$'den tanımlı bir $f$ için $Df(a) h = h f'(a)$'dır; burada $f'(a) \in Y$, $f$ eğrisinin hız vektörüdür.

Türevlenebilir dönüşümlerin toplamları ve katları türevlenebilirdir ve kalanlar toplandığı için $D(f + g) = Df + Dg$ ve $D(c f) = c \, Df$ olur. Maksimum normlu $Y_1 \times Y_2$ içine giden $x \mapsto (f(x), g(x))$ dönüşümü, ancak ve ancak $f$ ve $g$ türevlenebilir ise $a$ noktasında türevlenebilirdir ve türevi $h \mapsto (Df(a) h, Dg(a) h)$'dir. @eq:bder-bilinear ve zincir kuralıyla bu, çarpım kuralını verir.

::: corollary cor:bder-product-rule (Çarpım kuralı)
$b \colon Y_1 \times Y_2 \to Z$ sınırlı bir çift doğrusal dönüşüm olsun; $f \colon U \to Y_1$ ve $g \colon U \to Y_2$, $a$ noktasında türevlenebilir olsun. O zaman $p(x) = b(f(x), g(x))$, $a$ noktasında türevlenebilirdir ve
$$ Dp(a) h = b(Df(a) h, g(a)) + b(f(a), Dg(a) h) . $$
:::

::: lean cor:bder-product-rule
:::

Çarpım kuralı gerçek fonksiyonların çarpımlarını, $\mathbb{R}^n$ içindeki iki eğrinin standart iç çarpımını ve değerlerini $L(X)$ içinden alan iki dönüşümün çarpımını kapsar.

## Ortalama değer eşitsizliği

Türevlenebilir bir $f \colon [a, b] \to \mathbb{R}$ için ortalama değer teoremi, bir $\xi$ noktasında $f(b) - f(a) = f'(\xi)(b - a)$ verir (@thm:mean-value). Düzlemdeki eğriler için bu geçersizdir. @fig:bder-mean-value içindeki resim, $[0, 2\pi]$ üzerinde $f(t) = (\cos t, \sin t)$ çemberini gösterir: burada $f(2\pi) - f(0) = 0$'dır ama $f'(t)$ hız vektörünün uzunluğu her $t$ için $1$'dir. Geriye kalan şey bir eşitsizliktir.

::: figure fig:bder-mean-value {fig=n3-bder-mean-value width=0.85}
(a) Hız oklarıyla birlikte $f(t) = (\cos t, \sin t)$, $0 \le t \le 2\pi$ birim çemberi. Eğri başlangıç noktasına döner ve hiçbir hız vektörü sıfır değildir. (b) $[0, \pi/2]$ üzerindeki çeyrek çember. $f(\pi/2) - f(0)$ kirişinin uzunluğu $\sqrt2$'dir ve $\frac{\pi}{2} f'(\pi/4)$ vektörü aynı yöndedir, uzunluğu $\pi/2$'dir. Kiriş $\frac{\pi}{2} f'(\xi)$ biçiminde değildir ama uzunluğu en çok $\frac{\pi}{2} \max |f'|$'dir.
:::

::: lemma lem:bder-mean-value-curve (Eğriler için ortalama değer eşitsizliği)
$\varphi \colon [0, 1] \to Y$ sürekli olsun ve $(0, 1)$'in her noktasında türevlenebilir olsun; orada $\lVert \varphi'(t) \rVert \le M$ olsun. O zaman $\lVert \varphi(1) - \varphi(0) \rVert \le M$'dir.
:::

::: proof
$\varepsilon > 0$ olsun ve $T$, şu koşulu sağlayan $t \in [0, 1]$ değerlerinin kümesi olsun:
$$ \lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon \qquad \text{şu değerlerin her biri için: } s \in [0, t] . $$
$T$ kümesi $0$'ı içeren bir aralıktır. $c = \sup T$ olsun. Süreklilikten dolayı her eşitsizlik $s = c$ için de geçerlidir, yani $c \in T$'dir. $0$ noktasındaki süreklilikten dolayı $T$, küçük bir $[0, \eta]$ aralığını içerir, dolayısıyla $c > 0$'dır. $c < 1$ olduğunu varsayalım. O zaman $\varphi$, $c$ noktasında türevlenebilirdir ve $c$'ye yakın $s > c$ için
$$ \lVert \varphi(s) - \varphi(c) \rVert \le \lVert \varphi'(c) \rVert (s - c) + \varepsilon (s - c) \le (M + \varepsilon)(s - c) . $$
$c \in T$ ile birlikte bu, bu $s$ değerleri için $\lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon$ verir. Yani $T$, $c$'den büyük noktalar içerir ve bu bir çelişkidir. Demek ki $c = 1$'dir ve $\lVert \varphi(1) - \varphi(0) \rVert \le M + 2 \varepsilon$ olur. Şimdi $\varepsilon$ sıfıra yakınsasın.
:::

::: lean lem:bder-mean-value-curve
:::

İspat bir $\xi$ noktası kullanmaz, bu yüzden her normlu uzayda çalışır. $X$ içinde $a$'dan $b$'ye giden [doğru parçası]{.idx}, $[a, b] = \{ a + t (b - a) : 0 \le t \le 1 \}$ kümesidir.

::: theorem thm:bder-mean-value (Ortalama değer eşitsizliği)
$U \subseteq X$ açık olsun, $f \colon U \to Y$ türevlenebilir olsun ve $[a, b]$ doğru parçası $U$ içinde yer alsın. O zaman
$$ \lVert f(b) - f(a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) \rVert \; \lVert b - a \rVert . $$
Daha genel olarak, her $T \in L(X, Y)$ için
$$ \lVert f(b) - f(a) - T (b - a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) - T \rVert \; \lVert b - a \rVert . $$ {#eq:bder-mean-value}
:::

::: proof
Birinci biçim, ikincisinin $T = 0$ durumudur. $g(x) = f(x) - T x$ olsun; böylece $Dg(x) = Df(x) - T$ olur. $M$ de @eq:bder-mean-value içindeki supremum olsun. $t \in [0, 1]$ için $\varphi(t) = g(a + t(b - a))$ alın. $t \mapsto a + t(b - a)$ dönüşümünün türevi $s \mapsto s (b - a)$'dır, bu yüzden zincir kuralıyla $\varphi'(t) = Dg(a + t(b - a))(b - a)$ olur ve $\lVert \varphi'(t) \rVert \le M \lVert b - a \rVert$ elde edilir. $\varphi$ dönüşümü @prop:bder-unique gereğince süreklidir. @lem:bder-mean-value-curve, $\lVert g(b) - g(a) \rVert \le M \lVert b - a \rVert$ verir ve bu, @eq:bder-mean-value eşitsizliğidir.
:::

::: lean thm:bder-mean-value
:::

En çok kullandığımız biçim ikincisidir. Bu biçim, $Df$'nin $T$'ye yakın olduğu bir kümede $f$'nin, doğrusal kısmı $T$'ye yakın olduğunu söyler. Kendi noktalarından herhangi ikisi arasındaki doğru parçasını içeren bir $C$ kümesine [dışbükey]{.idx} denir. $\lVert Df \rVert \le M$ olan dışbükey bir açık kümede $f$ dönüşümü $M$ sabitiyle Lipschitz'tir. Yuvarlar dışbükeydir, bu yüzden türevi her noktanın yakınında sınırlı olan bir dönüşüm yerel olarak Lipschitz'tir.

## Sıfır türev

Ortalama değer eşitsizliği ve bağlantılılık birlikte, Bölüm 6'nın duyurduğu şu sonucu verir.

::: proposition prop:bder-zero-derivative (Sıfır türev)
$U \subseteq X$ açık ve bağlantılı olsun, $f \colon U \to Y$ türevlenebilir olsun ve her $x \in U$ için $Df(x) = 0$ olsun. O zaman $f$, $U$ üzerinde sabittir.
:::

::: proof
$x \in U$ olsun ve $B(x, r) \subseteq U$ olsun. Yuvar dışbükeydir, bu yüzden $0$ sınırıyla uygulanan @thm:bder-mean-value teoremi, $f$'nin $B(x, r)$ üzerinde sabit olduğunu gösterir. $x_0 \in U$ seçin ve $A = \{ x \in U : f(x) = f(x_0) \}$ olsun. $A$'nın her noktasının $A$ içinde bir yuvarı vardır ve $U \setminus A$'nın her noktasının $U \setminus A$ içinde bir yuvarı vardır. Yani $A$ ve $U \setminus A$ açıktır ve $A$, $x_0$'ı içerir. $U$ bağlantılı olduğu için (@def:mcon-connected) $U \setminus A$ boştur ve $U$ üzerinde $f = f(x_0)$'dır.
:::

::: lean prop:bder-zero-derivative
:::

İspat, yerel olarak sabit fonksiyonlar için @exr:mcon-discrete-values alıştırmasının 1. maddesidir. $U$ kümesi bağlantılı olmalıdır: ayrık iki yuvarın birleşimi üzerinde, iki değer alan bir fonksiyonun türevi sıfırdır.

::: check chk:bder-rules
1. $\gamma \colon \mathbb{R} \to \mathbb{R}^n$ türevlenebilir olsun ve her $t$ için $|\gamma(t)| = 1$ olsun. Çarpım kuralını kullanarak $\gamma(t) \cdot \gamma'(t) = 0$ olduğunu gösterin.
2. $L(X)$ üzerinde $f(A) = A^3$ olsun. $Df(A) H$'yi hesaplayın.
3. $f \colon U \to Y$ için $U = B(0, 1)$ açık yuvarında $\lVert Df(x) \rVert \le 2$ olsun. $x \in U$ için $\lVert f(x) - f(0) \rVert \le 2$ olduğunu gösterin.
:::
