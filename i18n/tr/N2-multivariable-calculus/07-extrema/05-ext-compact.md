---
title: Kompakt kümelerde global ekstremumlar
source: content/N2-multivariable-calculus/07-extrema/05-ext-compact.md
source_hash: "3e90a3ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel bir test global bir ekstremumu bulamaz ve global bir ekstremum var olmayabilir: @ex:ext-four-critical örneğindeki $x^3 - 3x + y^3 - 3y$ fonksiyonunun hiç yoktur. Kompakt bir kümede uç değer teoremi (@thm:extreme-value-rn), her sürekli fonksiyon için bir en büyük ve bir en küçük değer verir. Bunları nerede arayacağınızı Fermat kuralı söyler.

## İç ve sınır

::: proposition prop:ext-candidates (Kompakt bir kümede bir fonksiyonun ekstremumları nerededir)
$K \subseteq \mathbb{R}^n$ kompakt ve boş olmayan bir küme olsun. $f \colon K \to \mathbb{R}$ sürekli olsun ve $K$'nin her iç noktasında türevlenebilir olsun. O zaman $f$, $K$ üzerinde bir en büyük ve bir en küçük değer alır. Bu değerlerden birini aldığı her nokta, $K$'nin içinde $f$'nin bir kritik noktasıdır ya da $\partial K$ sınırının bir noktasıdır.
:::

::: proof
Bu değerler @thm:extreme-value-rn gereğince vardır. $f(\mathbf{q})$ en büyük değer olsun. $\mathbf{q}$, $K$'nin bir iç noktasıysa (@def:interior), $B(\mathbf{q}, r) \subseteq K$ olan bir yuvar vardır. Bu açık yuvar üzerinde $f$'nin $\mathbf{q}$'da yerel bir maksimumu vardır, bu yüzden @thm:fermat-rn gereğince $\nabla f(\mathbf{q}) = \mathbf{0}$ olur. $\mathbf{q}$ bir iç nokta değilse, $\mathbf{q}$ çevresindeki her yuvar $K$'nin tümleyenini keser ve $K$'nin bir noktası olan $\mathbf{q}$'yu da içerir. Yani $\mathbf{q} \in \partial K$ olur (@def:boundary). Aynı akıl yürütme en küçük değer için de geçerlidir.
:::

::: lean prop:ext-candidates
:::

Bu, üç adımlı bir yöntem verir.

1. $f$'nin $K$'nin içindeki kritik noktalarını ve orada aldığı değerleri bulun.
2. $f$'nin $\partial K$ sınırı üzerindeki en büyük ve en küçük değerini bulun. Çoğu zaman sınırı bir parametreyle yazabilir ve tek değişkenli analizi kullanabilirsiniz.
3. Bütün bu değerleri karşılaştırın. En büyüğü $f$'nin $K$ üzerindeki maksimumu, en küçüğü minimumudur.

1\. adımda kritik noktaları sınıflandırmanız gerekmez: işi 3. adımdaki karşılaştırma yapar.

::: example ex:ext-disc (Kapalı daire üzerinde bir fonksiyon)
$f(x, y) = x^2 + 2y^2 - x$ fonksiyonunu $K = \{x^2 + y^2 \le 1\}$ kapalı birim dairesi üzerinde inceleyin.

*İç.* $(2x - 1, \ 4y)$ gradyanı yalnızca açık dairenin içinde kalan $(\tfrac12, 0)$ noktasında sıfırdır. Orada $f = \tfrac14 - \tfrac12 = -\tfrac14$ olur.

*Sınır.* Çember üzerinde $x = \cos\theta$ ve $y = \sin\theta$ olduğundan şu olur:
$$ f = \cos^2\theta + 2\sin^2\theta - \cos\theta = 2 - \cos^2\theta - \cos\theta . $$
$c = \cos\theta \in [-1, 1]$ alınırsa bu $p(c) = 2 - c^2 - c$ olur. Türevi $-2c - 1$, $c = -\tfrac12$ noktasında sıfırdır ve orada $p = \tfrac94$ olur. Uçlarda $p(1) = 0$ ve $p(-1) = 2$ olur. Yani çember üzerindeki en büyük değer $(-\tfrac12, \pm\tfrac{\sqrt3}{2})$ noktalarında alınan $\tfrac94$'tür, en küçük değer ise $(1, 0)$ noktasında alınan 0'dır.

*Karşılaştırma.* Değerler $-\tfrac14$, $\tfrac94$ ve $0$'dır. Demek ki $f$'nin $K$ üzerindeki minimumu iç nokta $(\tfrac12, 0)$'da alınan $-\tfrac14$, maksimumu ise sınırın iki noktasında alınan $\tfrac94$'tür. @fig:ext-compact-extrema içindeki resim grafiği ve düzey eğrilerini gösterir. Maksimumun iki noktasında $f = \tfrac94$ düzey eğrisi çembere dışarıdan değer.
:::

::: figure fig:ext-compact-extrema {fig=n2-compact-extrema width=0.95}
$x^2 + 2y^2 - x$ fonksiyonu kapalı birim daire üzerinde. (a) Yüksekliği $1/2$ ile ölçeklenmiş grafik ve sınır eğrisi. $-\tfrac14$ minimumu bir iç noktadadır, $\tfrac94$ maksimumu ise sınırın iki noktasındadır. (b) Düzey eğrileri $(\tfrac12, 0)$ çevresinde elipslerdir. Kesikli çizgiyle gösterilen $f = \tfrac94$ elipsi çembere maksimumun iki noktasında değer.
:::

Maksimum noktasında gradyan sıfır değildir: $(-\tfrac12, \tfrac{\sqrt3}{2})$ noktasında gradyan $(-2, 2\sqrt3)$'tür ve yarıçap boyunca daireden dışarı doğru bakar. Fonksiyon dışarıda daha da büyürdü ama daire onu durdurur. Bölüm 9 bu gözlemi Lagrange çarpanları yöntemine dönüştürür.

## Koersif fonksiyonlar

Sınırlı olmayan bir kümede minimum olmayabilir: $e^x$ fonksiyonunun $\mathbb{R}$ üzerinde minimumu yoktur. Sonsuzda bir büyüme koşulu minimumu geri getirir.

::: definition def:coercive (Koersif fonksiyon)
$\lVert \mathbf{x} \rVert \to \infty$ iken $f(\mathbf{x}) \to \infty$ oluyorsa $f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonuna **koersif** (coercive) denir. Yani her $M$ için, $\lVert \mathbf{x} \rVert > R$ olan bütün $\mathbf{x}$ için $f(\mathbf{x}) > M$ olacak şekilde bir $R$ vardır.
:::

::: proposition prop:ext-coercive-min (Koersif bir fonksiyonun minimumu vardır)
$f \colon \mathbb{R}^n \to \mathbb{R}$ sürekli ve koersif olsun. O zaman $f$'nin bir global minimumu vardır. $f$ türevlenebilirse, minimumun her noktası bir kritik noktadır.
:::

::: proof
Herhangi bir $\mathbf{p}$ noktası alın ve $M = f(\mathbf{p})$ olsun. $\lVert \mathbf{x} \rVert > R$ için $f(\mathbf{x}) > M$ olacak şekilde bir $R$ seçin. O zaman $\lVert \mathbf{p} \rVert \le R$ olur. $\overline{B}(\mathbf{0}, R)$ kapalı yuvarı kompakttır, bu yüzden $f$ onun üzerinde bir $\mathbf{q}$ noktasında en küçük değerini alır (@thm:extreme-value-rn). O zaman $f(\mathbf{q}) \le f(\mathbf{p}) = M$ olur ve yuvarın dışında $f > M \ge f(\mathbf{q})$ olur. Yani $f(\mathbf{q})$, $f$'nin $\mathbb{R}^n$ üzerindeki en küçük değeridir. Global bir minimum, $\mathbb{R}^n$ açık kümesinde yerel bir minimumdur, bu yüzden @thm:fermat-rn gereğince bir kritik noktadır.
:::

Demek ki koersif ve türevlenebilir bir fonksiyonda global minimum, değeri en küçük olan kritik noktadır. Bütün kritik noktaları bulur ve değerlerini karşılaştırırsınız, kontrol edilecek bir sınır yoktur.

::: example ex:ext-coercive (İki minimumu olan koersif bir fonksiyon)
$f(x, y) = x^4 + y^4 - 4xy$ olsun. $r = \lVert (x, y) \rVert$ olsun. $(a + b)^2 \le 2(a^2 + b^2)$ olduğundan $r^4 = (x^2 + y^2)^2 \le 2(x^4 + y^4)$ elde ederiz. Ayrıca $|4xy| \le 2(x^2 + y^2) = 2r^2$ olur. Böylece $f \ge \tfrac12 r^4 - 2r^2$ olur; sağ taraf sonsuza ıraksar, dolayısıyla $f$ koersiftir.

Kritik noktalar $4x^3 - 4y = 0$ ve $4y^3 - 4x = 0$ denklemlerini sağlar. Yani $y = x^3$ ve $x = y^3 = x^9$ olur, bu da $x = 0$ ya da $x^8 = 1$ verir, yani $x \in \{0, 1, -1\}$. Kritik noktalar $(0, 0)$, $(1, 1)$ ve $(-1, -1)$'dir ve değerleri $0$, $-2$ ve $-2$'dir. @prop:ext-coercive-min gereğince global minimum, $(1, 1)$ ve $(-1, -1)$ noktalarında alınan $-2$'dir. Orijinde Hesse matrisi $\begin{bmatrix} 0 & -4 \\ -4 & 0 \end{bmatrix}$'dir ve $D = -16 < 0$ olur, bu yüzden orijin iki minimumun arasında bir eyer noktasıdır.
:::

Aynı fikir, $f$ sınırının yakınında büyüyorsa açık bir kümede de işe yarar.

::: example ex:ext-box-global (Kutu, bir kez daha)
@ex:ext-box örneğindeki $S(x, y) = xy + 64/x + 64/y$ yüzeyi $x, y > 0$ açık bölgesinde tanımlıdır. $K = [1, 48]^2$ olsun. $K$'nin dışında $S > 48$ olur. Gerçekten, $x < 1$ ise $64/x > 64$ olur ve aynısı $y$ için de geçerlidir. $x, y \ge 1$ ve $x > 48$ ise $xy > 48$ olur ve aynısı $y$ için de geçerlidir. $K$'nin sınırında, yani $x$ ya da $y$ 1 veya 48 iken, aynı eşitsizlikler orada da $S > 48$ verir. $K$ karesi kompakttır, bu yüzden $S$ onun üzerinde bir en küçük değer alır ve bu değer en çok $S(4, 4) = 48$'dir. Yani en küçük değer $\partial K$ üzerinde değildir ve @prop:ext-candidates gereğince bir kritik noktadadır. Tek kritik nokta $(4, 4)$'tür. Böylece $S(4, 4) = 48$, $K$ üzerindeki en küçük değerdir ve $K$'nin dışında $S > 48$ olduğundan global minimumdur.
:::

::: check chk:ext-compact
1. $f(x, y) = x + y$ fonksiyonunun kapalı birim daire üzerindeki en büyük ve en küçük değerini bulun.
2. $f(x, y) = x^2 - y^2$ koersif midir? $x^2 + y^2 - 10x$ koersif midir?
:::
