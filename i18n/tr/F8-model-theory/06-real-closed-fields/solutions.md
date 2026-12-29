---
title: "Çözümler"
source: content/F8-model-theory/06-real-closed-fields/solutions.md
source_hash: "638f3827"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcfm-opening
1. Bölme $x^2 - 2 = \tfrac{1}{2} x \cdot 2x - 2$ verir, dolayısıyla zincir $x^2 - 2$, $2x$, $2$'dir. $0$'da değerler $-2, 0, 2$'dir ve sıfır çıkarıldıktan sonra $1$ değişim vardır. $2$'de $2, 4, 2$'dir ve değişim yoktur. Demek ki $(0, 2)$ içinde $V(0) - V(2) = 1$ kök vardır; bu $\sqrt{2}$'dir.
2. Hayır. Burada $a = -3$ ve $b = 1$'dir ve $256 b^3 = 256 < 2187 = 27 a^4$'tür. Gerçekten de $x = 1$'de $1 - 3 + 1 = -1 < 0$'dır.
3. $1/2$'deki değerler $-3/8$, $-9/4$, $0$, $9/4$'tür. Sıfır olmadan işaretler $-, -, +$'dır, dolayısıyla $V(1/2) = 1$ olur. $V(0) = 2$ ve $V(1) = 1$ olduğundan ortadaki kök $(0, 1/2)$ içindedir.
:::

::: answer chk:rcfm-formally-real
1. Sıralı bir cisimde $n \geq 1$ için $n \cdot 1 = 1 + \dots + 1 > 0$'dır, dolayısıyla $n \cdot 1 \neq 0$ olur. $\mathbb{Q}(i)$ içinde $-1 = i^2$'dir, dolayısıyla cisim biçimsel olarak gerçek değildir ve sıralaması yoktur.
2. $\mathbb{F}_7$ içinde $3^2 + 2^2 = 13 = -1$'dir. $\mathbb{Q}$ içinde $3 = 1^2 + 1^2 + 1^2$'dir.
3. $t^2 - 1000 t$'nin baş katsayısı $1$'dir, dolayısıyla $t^2 > 1000 t$ olur. Sonra $t - (t - 1/t) = 1/t > 0$'dır, dolayısıyla $t - 1/t < t$ olur. $t - 1$ elemanı her gerçek $r$'nin üstündedir, çünkü $t - 1 - r$'nin baş katsayısı $1$'dir; $t$'nin altındadır, çünkü $t - (t - 1) = 1 > 0$'dır.
:::

::: answer chk:rcfm-closed
1. 2\. koşul için: $2 > 0$'dır, ama ne $2$ ne de $-2$, $\mathbb{Q}$ içinde bir karedir. 4. koşul için: $x^2 - 2$, $1$'de $-1$, $2$'de $2$'dir ve rasyonel kökü yoktur.
2. Burada $a = 3$, $b = 4$ ve $r = \sqrt{25} = 5$'tir. O zaman $x = \sqrt{4} = 2$ ve $y = \pm 1$'dir ve $2xy = 4$, $y = 1$ verir. Gerçekten de $(2 + i)^2 = 4 + 4i - 1 = 3 + 4i$'dir.
3. $q \in R[x]$ indirgenemez olsun ve $z$, $q$'nun, 3. koşul gereğince cebirsel kapalı olan $R(i)$ içindeki bir kökü olsun. O zaman $R(z) \subseteq R(i)$'dir, dolayısıyla $q$'nun derecesi $1$ ya da $2$'dir. İkinci dereceden monik $x^2 + bx + c = (x + b/2)^2 - (b^2 - 4c)/4$ polinomunun $R$ içinde ancak ve ancak $(b^2 - 4c)/4$ bir kare ise bir kökü vardır ve $R$ içinde kareler $\geq 0$ olan elemanlardır. Demek ki polinom ancak ve ancak $b^2 < 4c$ ise indirgenemezdir.
:::

::: answer chk:rcfm-sturm
1. Bölme $x^2 + bx + c = \left(\tfrac{1}{2} x + \tfrac{1}{4} b\right)(2x + b) + c - \tfrac{1}{4} b^2$ verir. $D = b^2 - 4c$ olsun. $D \neq 0$ ise zincir $p$, $2x + b$, $D/4$'tür. Baş katsayılar $V(+\infty)$ için $+, +, \operatorname{sgn} D$, $V(-\infty)$ için $+, -, \operatorname{sgn} D$ işaretlerini verir. $D > 0$ için bu $V(-\infty) - V(+\infty) = 2 - 0 = 2$, $D < 0$ için ise $1 - 1 = 0$'dır. $D = 0$ ise zincir $p$, $2x + b$'dir ve sayım $1 - 0 = 1$'dir.
2. Burada $p = x^3 + x^2 - x - 1$ ve $p' = 3x^2 + 2x - 1 = (3x - 1)(x + 1)$'dir. Bölme $-\tfrac{8}{9}(x + 1)$ kalanını verir, dolayısıyla $p_2 = \tfrac{8}{9}(x + 1)$'dir ve $p_2$, $p'$'yü böler. Üç üye de $-1$'de sıfırdır, dolayısıyla $V(-1) = 0$ olur. $-2$'de değerler $-3, 7, -8/9$'dur, dolayısıyla $V(-2) = 2$ olur. Ama $(-2, -1]$ yalnızca $-1$ kökünü içerir. Teorem $p(b) \neq 0$ koşulunu gerektirir.
3. Zincir $x^4 - 2$, $4x^3$, $2$'dir. $0$'da değerler $-2, 0, 2$'dir, dolayısıyla $V(0) = 1$ olur. $2$'de $14, 32, 2$'dir, dolayısıyla $V(2) = 0$ olur. $1$ kök vardır: $\sqrt[4]{2}$.
:::

::: answer chk:rcfm-real-closure
1. $A$, gerçek cebirsel sayıların cismi olsun. $x^4 - 10x^2 + 1$'in $A$ içindeki dört kökü $\pm \sqrt{2} \pm \sqrt{3}$'tür ve en büyüğü $\sqrt{2} + \sqrt{3}$'tür. @cor:rcfm-sturm-line gereğince polinomun $R$ içinde de $4$ kökü vardır. $\varphi$ dönüşümü $\mathbb{Q}$ üzerinde bir cisim izomorfizmasıdır, dolayısıyla $A$ içindeki kökleri $R$ içindeki köklere gönderir ve sıralamayı korur. Demek ki $\varphi(\sqrt{2} + \sqrt{3}) = \varphi(\sqrt{2}) + \varphi(\sqrt{3})$, $R$ içindeki en büyük köktür.
2. Onlar olmadan Zorn lemması gerçek kapalı bir $R \supseteq K$ cismi verir, ama onun sıralaması $K$'nin sıralamasını genişletmeyebilir. $(\mathbb{Q}(\sqrt{2}), <_2)$ içinde $-\sqrt{2}$ elemanı pozitiftir. Gerçek cebirsel sayıların cismi, $\mathbb{Q}(\sqrt{2})$'nin biçimsel olarak gerçek cebirsel genişlemeleri arasında maksimaldir ve onda $-\sqrt{2} < 0$'dır. $L$ içinde $-\sqrt{2}$'nin karekökü, $-\sqrt{2}$'yi $R$ içinde bir kare, dolayısıyla pozitif yapar.
3. $\sigma$, $\mathbb{R}$ cisminin bir otomorfizması olsun. @cor:rcfm-intermediate gereğince sıralamayı korur ve $\mathbb{Q}$ üzerinde birim dönüşümdür. $x \in \mathbb{R}$ olsun. Rasyonel $r < x < s$ için $r < \sigma(x) < s$ elde ederiz. $\mathbb{Q}$, $\mathbb{R}$ içinde yoğun olduğundan $\sigma(x) = x$ olur.
:::

::: answer chk:rcfm-tarski
1. $x^2 + bx + c = (x + b/2)^2 - (b^2 - 4c)/4$ olduğundan en küçük değer $-(b^2 - 4c)/4$'tür. Demek ki sonuç $b^2 - 4c > 0$'dır. Formül $-(x^2 + bx + c) > 0$'dır; bu, denklemsiz bir eşitsizliktir, dolayısıyla onu 4. adım ele alır.
2. $A = \mathbb{Z}$ ile $k$ cismi $\mathbb{Q}$'dur. $\mathfrak{M}$ içindeki $\sqrt{2}$ çözümü $k$ içinde değildir, dolayısıyla 3. adım onu $k$ üzerinden $\mathfrak{N}$'ye taşıyamaz. Çözüm, 1. adımın iki cismin de içine koyduğu $R_0$ gerçek kapanışındadır.
3. Görüntü, $\exists x \, (x \in S \wedge z_1 = F_1(x) \wedge \dots \wedge z_m = F_m(x))$ olan $z \in R^m$'lerin kümesidir. Bu, parametreli bir formüldür, dolayısıyla @cor:rcfm-tarski-seidenberg sonucunun 1. maddesi gereğince küme yarı cebirseldir.
:::

::: answer chk:rcfm-definable
1. Küme $x^3 - x = (x + 1) x (x - 1) \geq 0$'dır. Polinom $(-\infty, -1)$ ve $(0, 1)$ üzerinde negatif, $(-1, 0)$ ve $(1, \infty)$ üzerinde pozitiftir. Demek ki küme $\{-1\} \cup (-1, 0) \cup \{0\} \cup \{1\} \cup (1, \infty)$'dur.
2. $N = 2$ ve $c = 2$. $x \geq 2$ için $x^3 + 1 \leq 2x^3 \leq x^4$, dolayısıyla $f(x) \leq x^2$ olur.
3. Hayır. $x \geq N + 1$ için $x^x \geq x^{N+1} > x^N$'dir ve bu @prop:rcfm-growth ile çelişir.
:::

::: answer chk:rcfm-hilbert
1. $x^2 - 2xy + 2y^2 = (x - y)^2 + y^2$ ve $x^4 + 1 = (x^2 - 1)^2 + (\sqrt{2} \, x)^2$.
2. $M(1, 1) = 1 + 1 - 3 + 1 = 0$. @prop:rcfm-motzkin gereğince her yerde $M \geq 0$ olduğundan hiçbir noktada daha küçük bir değer yoktur.
3. İki yerde. $K$'nin sıralamasının $R$'ye kısıtlaması $R$'nin sıralamasıdır, çünkü gerçek kapalı bir cismin tek bir sıralaması vardır. $R \preccurlyeq S$ ise @cor:rcfm-decidable sonucunun 2. maddesidir ve bu, $R$'nin $\operatorname{RCF}$'nin bir modeli olmasını gerektirir.
:::

::: answer chk:rcfm-computing
1. Kökler $-\sqrt{2} < 1 < \sqrt{2}$'dir. Soldan sağa yedi hücrede $x^2 - 2$'nin işaretleri $+, 0, -, -, -, 0, +$, $x - 1$'in işaretleri ise $-, -, -, 0, +, +, +$'dır.
2. 4\. adım, $p$'nin her bilinen noktadaki işaretini gerektirir. $q$'nun bir kökünde bu, $p$'nin $q$'ya bölümünden kalanın işaretidir. Kalanlar olmadan $L'$'nin tablosu bu işaretleri içermez ve 5. adım $p$'nin köklerini bulamaz.
3. Sabitlerin işaretlerini taşıyan tek bir hücresi, yani doğru vardır. $\varphi$'nin hiçbir polinomunun $x$ içermediği her $\exists x \, \varphi$ formülüne karar verir: o zaman $\exists x \, \varphi$, $\varphi$'ye denktir.
:::

## Alıştırmalar

::: solution exr:rcfm-cubic-chain
Bölme $x^3 + x + 1 = \tfrac{1}{3} x (3x^2 + 1) + \tfrac{2}{3} x + 1$ verir, dolayısıyla $p_2 = -\tfrac{2}{3} x - 1$ olur. $3x^2 + 1$'in $p_2$'ye bölümünden kalan, onun $p_2$'nin $-3/2$ kökündeki $31/4$ değeridir. Demek ki zincir şudur:
$$ x^3 + x + 1 , \quad 3x^2 + 1 , \quad -\tfrac{2}{3} x - 1 , \quad -\tfrac{31}{4} . $$
Baş katsayıların işaretleri $+, +, -, -$'dir, dolayısıyla $V(+\infty) = 1$ olur. $3, 2, 1, 0$ dereceleriyle $-\infty$ için işaretler $-, +, +, -$'dir, dolayısıyla $V(-\infty) = 2$ olur. Tam olarak bir gerçek kök vardır. $p(-1) = -1$ ve $p(0) = 1$ olduğundan bu kök $(-1, 0)$ içindedir.
:::

::: solution exr:rcfm-finite-fields
1. $q$ tek sayı olsun. O zaman $a \neq 0$ için $a \neq -a$'dır. $x^2 - s$'nin en çok iki kökü olduğundan her $s \neq 0$ karesinin tam olarak iki $\pm a$ kökü vardır. Demek ki $\neq 0$ olan $(q - 1)/2$ kare, $0$ ile birlikte $(q + 1)/2$ kare vardır.
2. $q$ çift sayı ise $-1 = 1 = 1^2 + 0^2$'dir. $q$ tek sayı olsun. $X = \{a^2\}$ kümesinin $(q + 1)/2$ elemanı vardır; $X$'in $u \mapsto -1 - u$ birebir ve örten dönüşümü altındaki görüntüsü olan $Y = \{-1 - b^2\}$'nin de öyle. İkisinin birlikte $q$'dan çok elemanı vardır, dolayısıyla kesişirler: $a^2 = -1 - b^2$, yani $-1 = a^2 + b^2$ olur.
:::

::: solution exr:rcfm-orders-q
Olağan sıralama bir sıralamadır. $<$, $\mathbb{Q}$'nun herhangi bir sıralaması olsun. $1 = 1^2 > 0$ olduğundan tümevarım her $n \geq 1$ tam sayısı için $n \cdot 1 > 0$ verir. Demek ki bir $m$ tam sayısı $<$ için ancak ve ancak $m \geq 1$ ise pozitiftir. $n \geq 1$ olsun. $(m/n) \cdot n^2 = mn$ ve $n^2 > 0$ olduğundan $m/n$ sayısı $<$ için ancak ve ancak $mn \geq 1$ ise, yani ancak ve ancak $m \geq 1$ ise pozitiftir. Demek ki $<$'nin pozitif elemanları olağan sıralamanınkilerle aynıdır ve $<$ olağan sıralamadır.
:::

::: solution exr:rcfm-disc-square
Formül şudur:
$$ \forall x \, \forall y \, \bigl( x^2 + y^2 \leq r^2 \rightarrow (-s \leq x \wedge x \leq s \wedge -s \leq y \wedge y \leq s) \bigr) . $$
$0 \leq s \wedge r^2 \leq s^2$'ye denktir.

Formülün geçerli olduğunu varsayalım. $(0, 0)$ noktası diskin içindedir, dolayısıyla $0 \leq s$ olur. $(\lvert r \rvert, 0)$ noktası diskin içindedir, dolayısıyla $\lvert r \rvert \leq s$ olur ve iki taraf da $\geq 0$ olduğundan $r^2 \leq s^2$ olur. Tersine, $0 \leq s$ ve $r^2 \leq s^2$ olsun ve $x^2 + y^2 \leq r^2$ olsun. O zaman $x^2 \leq s^2$'dir. $\lvert x \rvert > s \geq 0$ ise $x^2 > s^2$ olur. Demek ki $\lvert x \rvert \leq s$ ve aynı biçimde $\lvert y \rvert \leq s$ olur. İspat yalnızca sıralı cisimlerin aksiyomlarını kullanır.
:::

::: solution exr:rcfm-fourth-root
1. $S$, $(K, <)$'nin bir gerçek kapanışı olsun (@thm:rcfm-real-closure). $S$'nin $\mathbb{Q}$ üzerinde cebirsel olan elemanları $\mathbb{Q}$'nun bir $\mathbb{Q}^{\mathrm{a}}$ gerçek kapanışını oluşturur (@cor:rcfm-algebraic-part) ve $K$, $\mathbb{Q}$ üzerinde cebirsel olduğundan $K \subseteq \mathbb{Q}^{\mathrm{a}}$ olur. Gerçek cebirsel sayıların $A$ cismi de $\mathbb{Q}$'nun bir gerçek kapanışıdır. @thm:rcfm-real-closure teoreminin 2. maddesi, sıralamayı koruyan bir $\mathbb{Q}^{\mathrm{a}} \to A$ izomorfizması verir. Onun $K$'ye kısıtlaması aranan gömmedir.
2. Bir $\sigma : K \to \mathbb{R}$ gömmesini $\sigma(\alpha)$ belirler ve bu, $x^4 - 2 = (x^2 - \sqrt{2})(x^2 + \sqrt{2})$'nin gerçek bir köküdür. Demek ki $\sigma(\alpha) = \sqrt[4]{2}$ ya da $\sigma(\alpha) = -\sqrt[4]{2}$'dir. $K \cong \mathbb{Q}[x] / (x^4 - 2)$ olduğundan iki seçim de gömme verir. Her $\sigma$ gömmesi, $\sigma(x) < \sigma(y)$ iken $x <_\sigma y$ sıralamasını verir. 1. madde gereğince her sıralama bu ikisinden biridir. Birincide $\alpha > 0$, ikincide $\alpha < 0$ olduğundan bunlar farklıdır.
:::

::: solution exr:rcfm-infinite-element
$\mathbb{R}(t)$'nin @ex:rcfm-infinite örneğindeki sıralamasını ve onun bir $R$ gerçek kapanışını alın. O zaman her $n$ tam sayısı için $\mathbb{R}(t)$ içinde $t - n > 0$'dır ve $R$'nin sıralaması bu sıralamayı genişletir.

Kompaktlıkla: $\mathcal{L}_{\mathrm{or}}$'ye bir $c$ sabiti ekleyin ve $n \cdot 1$, $1 + \dots + 1$ terimi olmak üzere $\operatorname{RCF} \cup \{ c > n \cdot 1 : n \geq 1 \}$ kümesini alın. Sonlu bir parça, bir $N$ için yalnızca $n \leq N$ olanları anar. $c = N + 1$ ile $\mathbb{R}$ cismi onu sağlar. Demek ki kümenin bir modeli vardır; bu, her tam sayının üstünde bir $c$ elemanı olan gerçek kapalı bir cisimdir.
:::

::: solution exr:rcfm-rolle
1. $p$ sabitse $p' = 0$'dır. Aksi hâlde $u = p - p(a)$ sabit değildir ve $a$, $b$, $u$'nun kökleridir. Sonlu sayıda kökü vardır, dolayısıyla en küçük bir $b' \in (a, b]$ kökü vardır. $a' = a$ diyelim. O zaman $u$'nun $(a', b')$ içinde kökü yoktur. $m, n \geq 1$ ve $w(a') \neq 0 \neq w(b')$ olmak üzere $u = (x - a')^m (x - b')^n w$ yazın. O zaman $w$'nin $[a', b']$ içinde kökü yoktur, dolayısıyla orada tek bir işareti vardır (@cor:rcfm-intermediate, 3. madde). Çarpım kuralı $p' = u' = (x - a')^{m-1} (x - b')^{n-1} h$ verir; burada
$$ h = m (x - b') w + n (x - a') w + (x - a')(x - b') w' . $$
Demek ki $h(a') = m (a' - b') w(a')$ ve $h(b') = n (b' - a') w(b')$ olur. İşaretleri zıttır, dolayısıyla aynı sonucun 2. maddesi gereğince $h$'nin bir $t \in (a', b')$ kökü vardır ve $p'(t) = 0$ olur.

2. $g = (b - a) p - (p(b) - p(a))(x - a)$ olsun. O zaman $g(a) = (b - a) p(a) = g(b)$ olur. 1. madde gereğince $0 = g'(t) = (b - a) p'(t) - (p(b) - p(a))$ olan bir $t \in (a, b)$ vardır.
3. $[a, b]$ içinde $u < v$ olsun. 2. madde gereğince $p(v) - p(u) = p'(t)(v - u) > 0$ olan bir $t \in (u, v) \subseteq (a, b)$ vardır.

İki komşu kökün seçilmesi gereklidir. O olmadan $w$, $a'$ ile $b'$ arasında işaret değiştirebilirdi.
:::

::: solution exr:rcfm-two-roots
Formül şudur:
$$ \exists x \, \exists y \, (0 < x < 1 \wedge 0 < y < 1 \wedge x \neq y \wedge x^2 + px + q = 0 \wedge y^2 + py + q = 0) . $$
Şuna denktir:
$$ p^2 - 4q > 0 \wedge q > 0 \wedge 1 + p + q > 0 \wedge -2 < p \wedge p < 0 . $$
$f = x^2 + px + q$ olsun. $f$'nin $(0, 1)$ içinde iki farklı $r_1, r_2$ kökü varsa $f = (x - r_1)(x - r_2)$'dir. Demek ki $p^2 - 4q = (r_1 - r_2)^2 > 0$, $q = r_1 r_2 > 0$, $f(1) = (1 - r_1)(1 - r_2) > 0$ ve $-p = r_1 + r_2 \in (0, 2)$ olur.

Tersine, koşullar geçerli olsun. $p^2 - 4q > 0$ olduğundan cisimde iki $r_{1,2} = (-p \pm \sqrt{p^2 - 4q})/2$ kökü vardır. Çarpımları olan $q$ pozitiftir, dolayısıyla işaretleri aynıdır ve toplamları olan $-p$ pozitiftir, dolayısıyla ikisi de pozitiftir. Aynı biçimde $(1 - r_1)(1 - r_2) = f(1) > 0$ ve $(1 - r_1) + (1 - r_2) = 2 + p > 0$'dır, dolayısıyla ikisi de $1$'in altındadır. `rcf` paketinin `TestTwoRootsInUnitInterval` testi sonucu bir ızgara üzerinde kontrol eder.
:::

::: solution exr:rcfm-integers
@cor:rcfm-line gereğince $\mathbb{R}$'nin tanımlanabilir bir alt kümesi, noktaların ve açık aralıkların sonlu bir birleşimidir. $c < d$ olan bir $(c, d)$ açık aralığı rasyonel olmayan sayılar içerir, çünkü sayılamazdır ve $\mathbb{Q}$ sayılabilirdir. Demek ki böyle bir aralık içermeyen ve noktaların ve aralıkların sonlu bir birleşimi olan bir küme sonludur. $\mathbb{Z}$, $\mathbb{N}$ ve $\mathbb{Q}$ kümeleri $c < d$ olan hiçbir $(c, d)$ aralığı içermez ve sonsuzdur.
:::

::: solution exr:rcfm-components
@cor:rcfm-line ispatındaki gibi, $S$'nin $(-\infty, c_1)$, $\{c_1\}$, $(c_1, c_2)$, $\dots$, $(c_s, \infty)$ biçimindeki $2s + 1$ parçadan bazılarının birleşimi olduğu $c_1 < \dots < c_s$ noktaları vardır. $S$ içindeki komşu parçaların maksimal öbeklerini alın. Bir öbeğin birleşimi bir nokta ya da bir aralıktır, dolayısıyla bağlantılıdır. İki öbek arasında $S$'nin dışında bir parça vardır ve bu parça bir $c \notin S$ noktası içerir. O zaman $S \subseteq (-\infty, c) \cup (c, \infty)$'dur, dolayısıyla $S$'nin hiçbir bağlantılı alt kümesi iki öbekle birden kesişmez. Demek ki bileşenler öbeklerin birleşimleridir ve sayıları en çok $2s + 1$'dir.
:::

::: solution exr:rcfm-distance
1. Küme $X$ olsun. @cor:rcfm-line gereğince noktaların ve açık aralıkların sonlu bir birleşimidir. $X$'in bir alt sınırı olduğundan hiçbir aralık $(-\infty, d)$ değildir. $m$, noktaların ve aralıkların sol uçlarının en küçüğü olsun. O zaman $m$ bir alt sınırdır. $m \in X$ ise en büyük alt sınırdır. Aksi hâlde $m$, bir $(m, d) \subseteq X$ aralığının sol ucudur. $v > m$ olsun. O zaman $(m + \min(v, d))/2$, $X$'in $v$'nin altındaki bir noktasıdır, dolayısıyla $v$ bir alt sınır değildir.
2. $x$'i sabitleyin. $\exists y \, (y \in S \wedge t \geq 0 \wedge t^2 = \sum_i (x_i - y_i)^2)$ olan $t$'lerin $D_x$ kümesi tanımlanabilirdir, boş değildir ve $0$ onun bir alt sınırıdır. $R$ gerçek kapalı olduğundan karekökler vardır. 1. madde gereğince $d(x)$ vardır. $d$'nin grafiği, şunu sağlayan $(x, u)$'ların kümesidir:
$$ \forall t \, (t \in D_x \rightarrow u \leq t) \wedge \forall v \, \bigl( \forall t \, (t \in D_x \rightarrow v \leq t) \rightarrow v \leq u \bigr) . $$
Bu, parametreli bir formüldür, dolayısıyla @cor:rcfm-tarski-seidenberg gereğince grafik yarı cebirseldir.
:::

::: solution exr:rcfm-one-variable
$p = 0$ ise $g = h = 0$ alın. Aksi hâlde @chk:rcfm-closed, 3. madde gereğince, farklı $c_j \in R$'ler ve ikinci dereceden monik indirgenemez $q_k$'ler ile $p = \kappa \prod_j (x - c_j)^{m_j} \prod_k q_k$ yazın.

Her $m_j$ çift sayıdır. $c_j$ çevresinde, $p$'nin başka kökünü içermeyen bir $I$ açık aralığı alın. O zaman $u = p / (x - c_j)^{m_j}$'nin $I$ içinde kökü yoktur, dolayısıyla orada $\neq 0$ olan tek bir işareti vardır (@cor:rcfm-intermediate). $m_j$ tek sayı olsaydı $(x - c_j)^{m_j}$'nin $I$ üzerinde iki işareti de olurdu, dolayısıyla $p$'nin de olurdu. Ayrıca $\kappa > 0$'dır, çünkü büyük $x$ için $p(x)$'in işareti $\kappa$'nın işaretidir (@lem:rcfm-root-bound).

Şimdi her çarpan iki karenin toplamıdır: $\kappa = (\sqrt{\kappa})^2 + 0^2$, $(x - c_j)^{m_j} = ((x - c_j)^{m_j/2})^2 + 0^2$ ve $c - b^2/4 > 0$ olmak üzere $x^2 + bx + c = (x + b/2)^2 + \left(\sqrt{c - b^2/4}\right)^2$. İpucundaki özdeşlik gereğince, iki karenin toplamı olan iki ifadenin çarpımı da iki karenin toplamıdır.
:::

::: solution exr:rcfm-real-algebraic
1. $A$, $\mathbb{R}$'nin bir alt cismidir (@thm:fext-algebraic-subfield), dolayısıyla biçimsel olarak gerçektir. $a \in A$ olsun. $a$ ile $-a$'dan biri $\geq 0$'dır ve bir $b$ gerçek karekökü vardır. O zaman $b$, $\mathbb{Q}(a)$ üzerinde, dolayısıyla $\mathbb{Q}$ üzerinde cebirseldir (@thm:fext-algebraic-tower) ve $b \in A$ olur. $A$ üzerinde derecesi tek sayı olan bir polinomun, ara değer teoremi gereğince gerçek bir kökü vardır. Bu kök $A$ üzerinde, dolayısıyla $\mathbb{Q}$ üzerinde cebirseldir ve $A$ içindedir.
2. $A$'nın her elemanı $\mathbb{Q}[x]$ içindeki sıfırdan farklı bir polinomun köküdür; böyle polinomlar sayılabilir çokluktadır ve her birinin sonlu sayıda kökü vardır. Demek ki $A$ sayılabilirdir. @cor:rcfm-decidable sonucunun 2. maddesi gereğince $A \preccurlyeq \mathbb{R}$ olur.
3. Evet. $A \preccurlyeq \mathbb{R}$'nin anlamı budur.
:::

::: solution exr:rcfm-nullstellensatz
1. $T$'nin iki elemanının çarpımı $(\sigma_1 + h_1 f)(\sigma_2 + h_2 f) = \sigma_1 \sigma_2 + (h_1 \sigma_2 + h_2 \sigma_1 + h_1 h_2 f) f$'dir ve $T$ toplama altında kapalıdır. $-g^{2m} = \sigma + hf$ ise $g^{2m} + \sigma = (-h) f$ olur ve bunu dışarıda bıraktık.
2. Aile $T$'yi içerir ve içindeki bir zincirin birleşimi yine ailededir, dolayısıyla Zorn lemması $P$'yi verir. $T$ kareleri içerdiğinden böyle her küme kareleri içerir. $a \notin P$ ve $-a \notin P$ olduğunu varsayalım. $P + aP$ ve $P - aP$ kümeleri, @lem:rcfm-cone-step lemmasındaki gibi toplama ve çarpma altında kapalıdır ve $P$'den büyüktür. Maksimallik gereğince, $p_i, q_i \in P$ olmak üzere $-g^{2k} = p_1 + a q_1$ ve $-g^{2l} = p_2 - a q_2$ elemanlarını içerirler. O zaman $a q_1 = -(g^{2k} + p_1)$ ve $a q_2 = g^{2l} + p_2$, dolayısıyla şu olur:
$$ -g^{2(k+l)} = g^{2k} p_2 + g^{2l} p_1 + p_1 p_2 + a^2 q_1 q_2 \in P , $$
ve bu yanlıştır.

3. $P + P \subseteq P$ olduğundan $\mathfrak{p} + \mathfrak{p} \subseteq \mathfrak{p}$ olur. $a \in \mathfrak{p}$ ve $b \in R[x]$ olsun. 2. adım gereğince $b \in P$ ya da $-b \in P$'dir ve iki durumda da $ab$ ile $-ab$, $P$'nin iki elemanının çarpımıdır. Demek ki $\mathfrak{p}$ bir idealdir. $-1 = -g^0 \notin P$ olduğundan $1$'i içermez. $a, b \notin \mathfrak{p}$ ile $ab \in \mathfrak{p}$ olsun. $a$'nın ve $b$'nin işaretini değiştirdikten sonra, 2. adım gereğince $-a \notin P$ ve $-b \notin P$ olduğunu varsayabiliriz. Maksimallik gereğince $P - aP$ bir $-g^{2k} = p_1 - a q_1$ içerir. O zaman $-g^{2k} b = p_1 b + (-ab) q_1 \in P$ olur. Aynı biçimde $-g^{2l} = p_2 - b q_2$ ve şu olur:
$$ -g^{2(k+l)} = g^{2k} p_2 + (-g^{2k} b) \, q_2 \in P , $$
ve bu yanlıştır. Demek ki $\mathfrak{p}$ asaldır. $f$ ve $-f$, $T$ içinde olduğundan $f \in \mathfrak{p}$ olur. $g \in \mathfrak{p}$ ise $-g^2 = (-g) g \in P$ olur ve bu yanlıştır.

4. $B = R[x] / \mathfrak{p}$ olsun ve $a \in P$ ise $\bar{a} \neq 0$'a pozitif diyelim. $P + \mathfrak{p} \subseteq P$ olduğundan bu, $a$'ya bağlı değildir. 2. ve 3. adımlar gereğince $\bar{a}$ ile $-\bar{a}$'dan tam olarak biri pozitiftir. Pozitif elemanların toplamları pozitiftir: $a, b \in P$ ve $a + b \in \mathfrak{p}$ ise $-a = -(a + b) + b \in P$ ve $a \in \mathfrak{p}$ olur. Çarpımlar pozitiftir ve $\mathfrak{p}$ asal olduğundan $0$ değildir. Demek ki $B$ bir sıralı tamlık bölgesidir. $R$'deki sabitler $B$'ye birebir gider, çünkü $c \neq 0$ sabitini içeren bir ideal $1$'i içerir. Sıfırdan farklı kareler pozitiftir, dolayısıyla $R$ üzerindeki sıralama $R$'nin sıralamasıdır. @thm:rcfm-tarski ispatının 1. adımındaki gibi sıralama $B$'nin $k$ kesirler cismine genişler. $S$, $k$'nin bir gerçek kapanışı olsun. $\xi = (\bar{x}_1, \dots, \bar{x}_n) \in S^n$ noktasında $f(\xi) = \bar{f} = 0$ ve $g(\xi) = \bar{g} \neq 0$'dır. Demek ki $\exists y \, (f(y) = 0 \wedge g(y) \neq 0)$, $S$ içinde geçerlidir. @cor:rcfm-decidable sonucunun 2. maddesi gereğince $R$ içinde geçerlidir ve bu varsayımla çelişir.

3\. adımda işaret değişikliği önce gelir, çünkü $P - aP$ kümesi yalnızca $-a \notin P$ ise $P$'den büyüktür.
:::

::: solution exr:rcfm-field-language
1. @thm:rcfm-tarski gereğince $\mathcal{L}_{\mathrm{or}}$'nin bir formülü $\mathbb{R}$ içinde niceleyicisiz bir formüle denktir. Değillemeleri atomik formüllere itin. $\mathbb{R}$ içinde ancak ve ancak $\exists z \, (f z^2 = 1)$ ise $f > 0$, ancak ve ancak $\exists z \, (fz = 1)$ ise $f \neq 0$ olur. $f > 0$'ın değillemesi $f = 0 \vee \exists z \, (-f z^2 = 1)$'dir. Değişkenlerin adları değiştirildikten sonra, varlıksal formüllerin tümel ve tikel evetlemeleri varlıksaldır. Demek ki $\mathcal{L}_{\mathrm{or}}$'nin, özel olarak cisimler dilinin her formülü, $\mathbb{R}$ içinde cisimler dilinin varlıksal bir formülüne denktir. Bu denklik $\mathbb{R}$ içinde doğru olan bir cümledir, dolayısıyla $T$'ye aittir. @thm:qelm-robinson-test gereğince $T$ model tamdır.
2. $T$'nin modelleri gerçek kapalı cisimlerdir. Şu cümleler $\mathbb{R}$ içinde doğrudur: “$-1$, $n$ karenin toplamı değildir”, “$x$ ya da $-x$ bir karedir” ve $n$ tek sayısı için “derecesi $n$ olan her monik polinomun bir kökü vardır”. Demek ki $T$'nin bir modeli bunları sağlar. @thm:rcfm-equivalents teoreminin 2. koşulu gereğince gerçek kapalıdır. Tersine, gerçek kapalı bir cisim, sıralamasıyla birlikte, tam olan (@cor:rcfm-decidable) $\operatorname{RCF}$'nin bir modelidir, dolayısıyla $\mathbb{R}$ içinde doğru olan bütün cümleleri sağlar. Şimdi her biçimsel olarak gerçek cismin bir sıralaması (@thm:rcfm-orderable) ve bir gerçek kapanışı (@thm:rcfm-real-closure) vardır ve her gerçek kapalı cisim biçimsel olarak gerçektir. 1. maddeyle birlikte $T$ bir model eşlikçisidir (@def:qelm-model-companion).
3. $\forall z \, (x + z^2 = 0 \rightarrow z = 0)$ formülü. $x \geq 0$ ve $x + z^2 = 0$ ise $z^2 = -x \leq 0$, dolayısıyla $z = 0$ olur. $x < 0$ ise $z = \sqrt{-x} \neq 0$, $x + z^2 = 0$ koşulunu sağlar.
4. $x$ değişkenli, parametreli, niceleyicisiz bir formül, $f \in \mathbb{R}[x]$ olan $f(x) = 0$ denklemlerinin bir Boole bileşimidir. Bunların her biri sonlu bir küme ya da $\mathbb{R}$'nin tamamını tanımlar. Sonlu ve sonlu tümleyenli kümelerin Boole bileşimleri sonlu ya da sonlu tümleyenlidir; $[0, \infty)$ ise ikisi de değildir.
:::

::: solution exr:rcfm-root-size
1. $x$, $\lvert x \rvert \geq 1 + A$ olan bir kök olsun. $A = 0$ ise $x^n = 0$, dolayısıyla $x = 0$ olur ve bu yanlıştır. $A > 0$ ise $\lvert x \rvert > 1$ ve
$$ \lvert x \rvert^n = \Bigl\lvert \sum_{j < n} c_j x^j \Bigr\rvert \leq A \sum_{j < n} \lvert x \rvert^j = A \, \frac{\lvert x \rvert^n - 1}{\lvert x \rvert - 1} < A \, \frac{\lvert x \rvert^n}{\lvert x \rvert - 1} . $$
Demek ki $\lvert x \rvert - 1 < A$ olur ve bu yanlıştır.

2. Bir $x$ kökü $0$ değildir ve $y = 1/x$, $y^n + (c_1 / c_0) y^{n-1} + \dots + (c_{n-1} / c_0) y + 1 / c_0$'ın bir köküdür. Bu katsayıların en büyük mutlak değeri $B / \lvert c_0 \rvert$'dır. 1. madde gereğince $\lvert y \rvert < 1 + B / \lvert c_0 \rvert$ olur ve bu, sınırı verir.
3. $a_n \neq 0$ olmak üzere $q = a_n x^n + \dots + a_0$ olsun. O zaman $\lvert a_n \rvert \geq 1$'dir, dolayısıyla monik polinomun $a_j / a_n$ katsayılarının mutlak değerleri en çok $H$'dir ve her kök için $\lvert x \rvert < 1 + H$ olur. Bir $x \neq 0$ kökü için $q_1(0) \neq 0$ olmak üzere $q = x^k q_1$ yazın. O zaman $1/x$, katsayıları $q_1$'in katsayılarının ters sırada yazılmış hâli olan polinomun bir köküdür. Bu polinomun katsayıları, mutlak değeri en çok $H$ olan tam sayılardır, dolayısıyla $\lvert 1/x \rvert < 1 + H$ ve $\lvert x \rvert > 1/(1 + H)$ olur.
4. Sabit $n$ için cümle şudur:
$$ \forall c_0 \dots \forall c_{n-1} \, \forall a \, \forall x \, \Bigl( \bigwedge_{j < n} (c_j \leq a \wedge -c_j \leq a) \wedge x^n + c_{n-1} x^{n-1} + \dots + c_0 = 0 \rightarrow (x < 1 + a \wedge -x < 1 + a) \Bigr) . $$
$\lvert c_j \rvert$'lerin her $a$ üst sınırından söz eder ve en küçüğü için 1. maddeyi verir. @cor:rcfm-decidable sonucunun 1. maddesi gereğince $\mathbb{R}$ içinde doğru olan bir cümle her gerçek kapalı cisimde doğrudur. Demek ki orada, analizin herhangi bir aracıyla $\mathbb{R}$ üzerinde yapılan bir ispat yeter. 1. maddedeki ispat zaten her sıralı cisimde işler.
:::

::: solution exr:rcfm-artin-schreier
1. $C$, $K$ üzerinde sonludur, dolayısıyla cebirseldir. $C$ cebirsel kapalı olduğundan $C$'nin her elemanının $K$ üzerindeki minimal polinomu $C$ içinde doğrusal çarpanlara ayrılır. Demek ki $C / K$ normaldir. $0$ karakteristiğinde ayrılabilirdir, dolayısıyla Galois genişlemesidir. $p > 0$ karakteristiğinde $x \mapsto x^p$ dönüşümü, $C$'den $C^p = C$ üzerine, $K$'yi $K^p$'ye götüren bir izomorfizmadır. Demek ki $[C : K] = [C : K^p] = [C : K] \, [K : K^p]$ ve $K = K^p$ olur. @thm:sepn-perfect-fields gereğince $K$ mükemmeldir, dolayısıyla $C / K$ yine ayrılabilirdir.
2. $\operatorname{Gal}(C / K')$ grubunun mertebesi $[C : K'] > 1$'dir. Cauchy teoremi (@thm:act-cauchy) gereğince mertebesi $q$ olan bir $H$ alt grubu vardır ve bu devirlidir. $F$ onun sabit cismi olsun. @thm:ftgt-fundamental gereğince $[C : F] = q$, $\operatorname{Gal}(C / F) = H$ ve $F \supseteq K'$ olur.

   $q$'nun karakteristik olduğunu varsayalım. @prop:kumm-artin-schreier gereğince $a = \beta^q - \beta \in F$ ile $C = F(\beta)$'dır. $\gamma \in C$, $x^q - x - a \beta^{q-1}$'in bir kökü olsun ve $c_j \in F$ ile $\gamma = \sum_{j < q} c_j \beta^j$ yazın. O zaman $\gamma^q = \sum_j c_j^q (\beta + a)^j$ olur. $\gamma^q - \gamma = a \beta^{q-1}$ eşitliğinde $\beta^{q-1}$'in katsayılarını karşılaştırır ve $c = c_{q-1} \in F$ için $c^q - c = a$ elde ederiz. Demek ki $x^q - x - a$'nın $F$ içinde bir kökü vardır ve @prop:kumm-artin-schreier gereğince bütün kökleri $F$ içindedir. Bunlardan biri $\beta$'dır ve bu $[C : F] = q$ ile çelişir.

   Demek ki $q$ karakteristik değildir. $q = 2$ ise $-1 \in F$, ikinci dereceden ilkel bir birim köktür. $q$ tek sayı ise $\zeta \in C$, $q$. dereceden ilkel bir birim kök olsun. $x^{q-1} + \dots + 1$'in bir köküdür, dolayısıyla $[F(\zeta) : F] \leq q - 1$ olur. Bu derece $[C : F] = q$'yu böler, dolayısıyla $1$'dir ve $\zeta \in F$ olur.
3. $\sigma$, $\operatorname{Gal}(C / F)$'yi üretsin ve $\zeta \in F$, $q$. dereceden ilkel bir birim kök olsun. Normu $\zeta^q = 1$'dir, dolayısıyla @thm:kumm-hilbert90 gereğince bir $\beta \in C$ için $\zeta = \beta / \sigma(\beta)$ olur. O zaman $\sigma(\beta) = \zeta^{-1} \beta \neq \beta$ ve $\sigma(\beta^q) = \beta^q$'dur. Demek ki $\beta \notin F$ ve $a = \beta^q \in F$'dir ve $q$ asal olduğundan $C = F(\beta)$ olur. $[F(\beta) : F] = q$ olduğundan $\beta$'nın $F$ üzerindeki minimal polinomu $x^q - a$'dır. $1, \beta, \dots, \beta^{q-1}$ tabanında $\beta$ ile çarpmanın matrisi, $x^q - a$'nın eşlik matrisidir, dolayısıyla $N(\beta) = (-1)^{q+1} a$ olur. Bu, $q$ tek sayı iken $a$, $q = 2$ için $-a$'dır. Norm çarpımsaldır (@prop:fext-norm-multiplicative), dolayısıyla $N(\gamma) \in F$ ile $N(\gamma)^q = N(\gamma^q) = N(\beta)$ olur. $q$ tek sayı iken $a = N(\gamma)^q$ elde ederiz. $q = 2$ için, $i \in K' \subseteq F$ olduğundan $a = -N(\gamma)^2 = (i N(\gamma))^2$ elde ederiz. Demek ki $\delta \in F$ ile $a = \delta^q$ olur. O zaman $x^q - a = \prod_j (x - \zeta^j \delta)$, $F$ üzerinde doğrusal çarpanlara ayrılır ve $\beta \in F$ olur; bu $[C : F] = q$ ile çelişir. Buradan $C = K(i)$ olur. $[C : K] \geq 2$ olduğundan $i \notin K$ ve $[C : K] = 2$'dir.
4. $a, b \in K$ olsun. $C$ cebirsel kapalı olduğundan $c, d \in K$ ile $a + bi = (c + di)^2$ olur. $u + vi \mapsto u - vi$ dönüşümü $C$'nin $K$ üzerinde bir otomorfizmasıdır ve $N(u + vi) = (u + vi)(u - vi) = u^2 + v^2$ çarpımsaldır. Demek ki $a^2 + b^2 = N(a + bi) = N(c + di)^2 = (c^2 + d^2)^2$ olur. Tümevarımla $K$ içindeki her kareler toplamı bir karedir. $i \notin K$ olduğundan $-1$ bir kare değildir, dolayısıyla bir kareler toplamı değildir ve $K$ biçimsel olarak gerçektir. $p > 0$ karakteristiğinde $-1$, $p - 1$ tane birin toplamıdır, dolayısıyla karakteristik $0$'dır.
5. $-1$, $K$ içinde bir kare değildir ve $K(i) = C$ cebirsel kapalıdır. Bu, @thm:rcfm-equivalents teoreminin 3. koşuludur.
:::

::: solution exr:rcfm-quintic
`rcf` paketinin `CountAllRoots` fonksiyonu gerçek kökleri Sturm teoremiyle, $V(-\infty) - V(+\infty)$ olarak sayar. `TestQuintic` testi onu her $a$ için çalıştırır:
```go file=examples/F8/rcf/rcfm_test.go region=quintic
for a := int64(-10); a <= 10; a++ {
    want := 1
    if a >= 2 {
        want = 3
    }
    if n := CountAllRoots(P(1, -a, 0, 0, 0, 1)); n != want {
        t.Errorf("a = %d: %d roots, want %d", a, n, want)
    }
}
```
Test başarılıdır. Demek ki polinomun $a = 2, 3, \dots, 10$ için $3$, öteki değerler için $1$ gerçek kökü vardır.

Elle, @exr:rcfm-rolle ile: $f = x^5 - ax + 1$ olsun; o zaman $f' = 5x^4 - a$'dır. $a \leq 0$ ise belki $x = 0$ dışında $f' > 0$'dır, dolayısıyla $f$ kesin artandır ve tam olarak bir kökü vardır. $a > 0$ ve $t = \sqrt[4]{a/5}$ olsun. O zaman $f$, $(-\infty, -t]$ üzerinde artar, $[-t, t]$ üzerinde azalır ve $[t, \infty)$ üzerinde artar. $t^4 = a/5$ ile
$$ f(-t) = 1 + \tfrac{4}{5} a t > 0 , \qquad f(t) = 1 - \tfrac{4}{5} a t . $$
Demek ki $-t$'nin altında her zaman bir kök vardır ve ancak ve ancak $f(t) < 0$ ise iki kök daha vardır. Bu, $\tfrac{4}{5} a t > 1$, dördüncü kuvvet alındıktan sonra da $256 a^5 > 3125$ demektir. $a = 1$ için bu yanlıştır, $a \geq 2$ için ise $256 \cdot 32 = 8192$ olduğundan doğrudur. $f(t) = 0$ durumu bir $a$ tam sayısı için ortaya çıkmaz.
:::

::: solution exr:rcfm-lean
Her sıralamada $a \geq 0$ ya da $a \leq 0$'dır ve iki durumda da $a \cdot a \geq 0$ olur. O zaman $a \cdot a = -1$, $0 \leq -1$ verirdi.

```lean
import Mathlib

theorem mul_self_nonneg' {K : Type*} [Field K] [LinearOrder K] [IsStrictOrderedRing K]
    (a : K) : 0 ≤ a * a := by
  rcases le_total 0 a with h | h
  · exact mul_nonneg h h
  · exact mul_nonneg_of_nonpos_of_nonpos h h

theorem mul_self_ne_neg_one {K : Type*} [Field K] [LinearOrder K] [IsStrictOrderedRing K]
    (a : K) : a * a ≠ -1 := by
  intro h
  have h0 := mul_self_nonneg' a
  rw [h] at h0
  linarith
```
:::
