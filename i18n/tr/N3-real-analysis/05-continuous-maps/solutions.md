---
title: Çözümler
source: content/N3-real-analysis/05-continuous-maps/solutions.md
source_hash: "f56af6f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcont-continuity
1. $(x, y) \mapsto x$ ve $(x, y) \mapsto y$ dönüşümleri @ex:mcont-coordinates gereğince süreklidir, bu yüzden $x^2 y$ ve $xy$ çarpımları @prop:mcont-composition gereğince süreklidir. Sinüs $\mathbb{R}$ üzerinde süreklidir, bu yüzden $\sin(xy)$ sürekli dönüşümlerin bir bileşkesidir ve fark süreklidir.
2. $x_n = -1/n$ alın. O zaman $x_n \to 0$ ve $f(x_n) = 0$ olur, oysa $f(0) = 1$'dir. $\mathbb{Z}$'nin her noktası $\mathbb{Z}$ içinde yalıtılmıştır, bu yüzden $\mathbb{Z}$ üzerindeki her dönüşüm süreklidir ve özellikle $f$'nin kısıtlaması da süreklidir.
3. Her $t$ için $f(t) \le g(t) + d_\infty(f, g) \le \max g + d_\infty(f, g)$ olur, bu yüzden $\max f \le \max g + d_\infty(f, g)$ bulunur. $f$ ile $g$ yer değiştirince $|\max f - \max g| \le d_\infty(f, g)$ olur ve $\delta = \varepsilon$ işe yarar.
:::

::: answer chk:mcont-open-preimage
1. Küme, $x + y + z$ dönüşümü altında $\{ 1 \}$'in ters görüntüsü ile üç koordinat altında $[0, \infty)$'un ters görüntülerinin kesişimidir. Bu dört küme @thm:mcont-open-preimage gereğince kapalıdır, kesişimleri de kapalıdır.
2. $f = \sin$ ve $F = \{ 0 \}$ alın. Ters görüntü $\pi$'nin katlarının kümesidir ve bu küme sınırlı değildir.
3. Evet, ikisi için de. $I$ integrali, @ex:mcont-integral gereğince hem $d_1$ hem de $d_\infty$ için süreklidir ve küme, $(0, \infty)$ açık kümesinin ters görüntüsüdür.
:::

::: answer chk:mcont-homeomorphisms
1. $x \mapsto 1/x$ dönüşümü $(0, 1)$'den $(1, \infty)$'un üzerine sürekli bir birebir örten dönüşümdür ve kendi tersidir. Üstel fonksiyon $\mathbb{R}$'yi $(0, \infty)$'un üzerine götürür ve tersi olan $\log$ süreklidir.
2. $f(x) = x^3$ fonksiyonu süreklidir, artandır ve $\mathbb{R}$'yi $\mathbb{R}$'nin üzerine götürür. Tersi olan küpkök, @thm:continuous-inverse gereğince süreklidir. $f$ birebir olduğundan $d(x, y) = |f(x) - f(y)|$ bir metriktir ve $f$, $(\mathbb{R}, d)$ uzayından $(\mathbb{R}, |x - y|)$ uzayı üzerine bir izometridir. Böylece $d$-açık kümeler, olağan açık kümelerin $f$ altındaki ters görüntüleridir. $f$ olağan metrik için bir homeomorfizma olduğundan bunlar olağan açık kümelerdir.
3. Homeomorfizma birebir örten bir dönüşümdür, bu yüzden sonlu bir uzaya homeomorf olan uzay sonludur, sayılabilir bir uzaya homeomorf olan uzay da sayılabilirdir. Her yuvarın sonlu olması özelliği topolojik değildir. $\mathbb{Z}$ ve $\{ 1/n : n \ge 1 \}$ uzaylarında yalnızca yalıtılmış noktalar vardır, bu yüzden bunlardaki her küme açıktır ve aralarındaki her birebir örten dönüşüm bir homeomorfizmadır. $\mathbb{Z}$'de her yuvar sonludur, ikinci uzayın $B(1, 1)$ yuvarı ise bütün noktalarını içerir.
:::

::: answer chk:mcont-compact
1. Cauchy-Schwarz eşitsizliği gereğince disk üzerinde $|x + y| \le \sqrt 2 \sqrt{x^2 + y^2} \le \sqrt 2$ olur. Yani en büyük değer $(1/\sqrt 2, 1/\sqrt 2)$ noktasında $\sqrt 2$, en küçük değer $(-1/\sqrt 2, -1/\sqrt 2)$ noktasında $-\sqrt 2$'dir.
2. @thm:mcont-extreme-value gereğince $f$'nin bir en küçük değeri $c = f(p)$ vardır ve $c > 0$'dır. $(0, 1]$ üzerinde bu geçerli değildir: $f(x) = x$ pozitiftir ama infimumu $0$'dır.
3. $(t_n)$, $[0, 2\pi)$ içinde bir dizi olsun. Bir alt dizi, olağan metrik için bir $t \in [0, 2\pi]$ değerine yakınsar. $t < 2\pi$ ise $d(s, t) \le |s - t|$ olduğundan $d$ için de $t$'ye yakınsar. $t = 2\pi$ ise bu alt dizi boyunca $d(t_n, 0) = 2\pi - t_n \to 0$ olur. Yani uzay dizisel kompakttır. $f$ dönüşümü $S$'nin üzerine birebir örtendir ve bir kiriş yaydan uzun olmadığı için $|f(s) - f(t)| \le d(s, t)$ olur. @thm:mcont-compact-bijection gereğince $f$ bir homeomorfizmadır.
:::

::: answer chk:mcont-uniform
1. $x, y \ge 1$ için $|1/x - 1/y| = |x - y|/(xy) \le |x - y|$ olur. Yani $L = 1$ bir Lipschitz sabitidir ve $f$ düzgün süreklidir.
2. $|x|$ için ters üçgen eşitsizliği $\big||x| - |y|\big| \le |x - y|$ verir ve $x, y \ge 0$ için eşitlik vardır, bu yüzden $\omega(\delta) = \delta$ olur. Sinüs için $\sin x - \sin y = 2 \cos\tfrac{x + y}{2} \sin\tfrac{x - y}{2}$ yazılır. $|x - y| \le \delta \le \pi$ için bu, mutlak değerce en çok $2 \sin(\delta/2)$'dir ve eşitlik $x = \delta/2$, $y = -\delta/2$ noktalarında sağlanır. Yani $\omega(\delta) = 2 \sin(\delta/2)$ olur.
3. $\varepsilon = 1$ için $\delta$ seçin. $(0, 1)$'in, her noktası bunlardan birine $\delta$'dan daha yakın olacak biçimde sonlu sayıda $p_1, \dots, p_N$ noktası vardır. O zaman her $x$ için $|f(x)| \le \max_k |f(p_k)| + 1$ olur.
:::

::: answer chk:mcont-urysohn
1. Burada $d(x, A) = |x|$ ve $d(x, B) = |x - 1|$'dir. Böylece $(-\infty, 0]$ üzerinde $g(x) = -x/(1 - 2x)$, $[0, 1]$ üzerinde $g(x) = x$ ve $[1, \infty)$ üzerinde $g(x) = x/(2x - 1)$ olur.
2. $|\sin(\pi x)|$ fonksiyonu süreklidir ve sıfırları tam sayılardır.
3. $f(x, y) = \min(1, |xy|)$ fonksiyonu süreklidir, $x$ ekseninde $0$, hiperbol üzerinde $1$'dir. Böyle bir $f$ düzgün sürekli değildir: $(n, 0)$ ve $(n, 1/n)$ noktaları arasındaki uzaklık $1/n$'dir ve $f$ bu noktalarda $0$ ve $1$ değerlerini alır.
:::

## Alıştırmalar

::: solution exr:mcont-epsilon-delta
1. $d_\infty((x, y), (a, b)) < \delta$ ve $\delta \le 1$ olsun. O zaman $|y| \le |b| + 1$ ve $|xy - ab| \le |x - a|\, |y| + |a|\, |y - b| < \delta (|a| + |b| + 1)$ olur. Yani $\delta = \min(1, \varepsilon / (|a| + |b| + 1))$ işe yarar.
2. $|x - a| < \delta \le a/2$ olsun. O zaman $x > a/2$ olur ve $\delta \le a^2\varepsilon/2$ iken $|1/x - 1/a| = |x - a|/(xa) < 2\delta/a^2 \le \varepsilon$ bulunur.
3. $x \le u + |x - u| \le \max(u, v) + d_\infty$ olur ve aynı şekilde $y \le \max(u, v) + d_\infty$ olur; burada $d_\infty = d_\infty((x, y), (u, v))$'dir. Yani $\max(x, y) \le \max(u, v) + d_\infty$ olur ve simetriyle $|\max(x, y) - \max(u, v)| \le d_\infty$ bulunur.
:::

::: solution exr:mcont-evaluation-lipschitz
1. $|f(0) + f(1) - g(0) - g(1)| \le |f(0) - g(0)| + |f(1) - g(1)| \le 2 d_\infty(f, g)$. $f = 1$ ve $g = 0$ için iki taraf da $2$'dir, bu yüzden daha küçük bir sabit işe yaramaz.
2. Bu, @chk:mcont-continuity içindeki 3. maddedir.
3. $\big|\int f^2 - \int g^2\big| \le \int |f - g|\, |f + g| \le d_\infty(f, g) (d_\infty(f, 0) + d_\infty(g, 0))$. Sabit bir $f$ ve $d_\infty(f, g) < 1$ için son çarpan en çok $2 d_\infty(f, 0) + 1$'dir ve bu, $f$ noktasında sürekliliği verir. $c$ ve $c + h$ sabitleri için değerlerin farkı $2ch + h^2$'dir ve $(2ch + h^2)/h = 2c + h$ oranı $c$ büyüdükçe sınırlı kalmaz.
:::

::: solution exr:mcont-half-line
1. $x \mapsto x/(1 - x)$ dönüşümü $(0, 1)$ üzerinde süreklidir ve artandır, uçlardaki limitleri $0$ ve $+\infty$'dur. $y = x/(1 - x)$ denklemini çözmek $(0, \infty)$ üzerinde sürekli olan $y \mapsto y/(1 + y)$ tersini verir.
2. $x \mapsto \log(x/(1 - x))$ dönüşümü, $(0, 1) \to (0, \infty) \to \mathbb{R}$ homeomorfizmalarının bileşkesidir.
3. $|x| = d_2(x, 0)$ olmak üzere $x \mapsto x/(1 - |x|)$ dönüşümü açık daire üzerinde süreklidir. $0$'dan çıkan her ışını kendi üzerine götürür ve @ex:mcont-line-homeomorphism örneğindeki gibi, uzunluğu $1$ olan doğru parçasını bütün ışına uzatır. Tersi olan $y \mapsto y/(1 + |y|)$, $\mathbb{R}^2$ üzerinde süreklidir.
:::

::: solution exr:mcont-distance-continuous
1. Üçgen eşitsizliğine göre $d(x, y) \le d(x, x') + d(x', y') + d(y', y)$ olur, yani $d(x, y) - d(x', y') \le d(x, x') + d(y, y')$ bulunur. Öbür işaret için üslü ve üssüz noktaların yerlerini değiştirin.
2. $x_n \to x$ ve $y_n \to y$ ise $d_1((x_n, y_n), (x, y)) \to 0$ olur ve 1. madde $|d(x_n, y_n) - d(x, y)| \to 0$ verir.
3. Köşegen, $X \times X$ üzerindeki sürekli $d$ fonksiyonunun sıfır kümesidir, bu yüzden @thm:mcont-open-preimage gereğince kapalıdır.
:::

::: solution exr:mcont-lipschitz-uniform
1. $d(g(f(x)), g(f(y))) \le L_2\, d(f(x), f(y)) \le L_2 L_1\, d(x, y)$.
2. $C > 0$ için $d(f(x), f(y)) \le C d(x, y)^\alpha$ olsun. $\varepsilon > 0$ için $\delta = (\varepsilon/C)^{1/\alpha}$ alın. O zaman $d(x, y) < \delta$ iken $d(f(x), f(y)) < C\delta^\alpha = \varepsilon$ olur.
3. $h \ne 0$ için $|f(x + h) - f(x)|/|h| \le C |h|^{\alpha - 1}$ olur ve bu $0$'a yakınsar. Yani her noktada $f'(x) = 0$ olur ve ortalama değer teoremi (@thm:mean-value) gereğince $f$ sabittir.
4. $D$, uzaklıklar için bir sınır olsun. $\beta < \alpha$ için $d(x, y)^\alpha = d(x, y)^\beta d(x, y)^{\alpha - \beta} \le D^{\alpha - \beta} d(x, y)^\beta$ olur. Yani $C D^{\alpha - \beta}$ sabiti $\beta$ üssüyle işe yarar.
:::

::: solution exr:mcont-square-not-uniform
1. $n$ ve $n + 1/n$ noktaları arasındaki uzaklık $1/n$'dir ve $(n + 1/n)^2 - n^2 = 2 + 1/n^2 > 2$ olur. Yani hiçbir $\delta$, $\varepsilon = 2$ için yeterli olmaz.
2. $[-R, R]$ içinde $|x - y| = s$ için $|x^2 - y^2| = s\, |x + y| \le s(2R - s)$ olur ve eşitlik $x = R$, $y = R - s$ noktalarında sağlanır. $s(2R - s)$ fonksiyonu $s = R$'ye kadar artar. Böylece $\delta \le R$ için $\omega(\delta) = 2R\delta - \delta^2$ ve $\delta \ge R$ için $\omega(\delta) = R^2$ olur. $\delta \to 0$ iken $0$'a yakınsar.
3. $x_n = 1/(2\pi n + \pi/2)$ ve $y_n = 1/(2\pi n)$ noktaları birbirine yaklaşır, oysa $\sin(1/x_n) - \sin(1/y_n) = 1$ olur. $x \sin(1/x)$ fonksiyonu, $|x \sin(1/x)| \le x$ olduğundan $0$'da $0$ değeriyle $[0, 1]$ üzerinde sürekli bir fonksiyona genişler. Kompakt $[0, 1]$ üzerinde @thm:mcont-heine-cantor gereğince düzgün süreklidir ve kısıtlaması da öyledir.
4. @ex:mcont-powers gereğince $[0, \infty)$ üzerinde $|\sqrt x - \sqrt y| \le |x - y|^{1/2}$ olur, yani $\sqrt x$, $\tfrac12$ üssüyle Hölder süreklidir ve düzgün süreklidir. @ex:mcont-sqrt-modulus gereğince Lipschitz fonksiyonu değildir.
:::

::: solution exr:mcont-closed-graph
1. $X \times Y$ içinde $(x_n, f(x_n)) \to (x, y)$ olsun. O zaman $x_n \to x$ olur, yani süreklilik gereğince $f(x_n) \to f(x)$ olur ve ayrıca $f(x_n) \to y$ olur. Limit tek olduğundan $y = f(x)$'tir ve $(x, y)$ grafikte yer alır. @thm:mtop-closed-sequential gereğince grafik kapalıdır.
2. Grafik, $xy = 1$ hiperbolü ile $(0, 0)$ noktasının birleşimidir. İkisi de kapalıdır, çünkü hiperbol $xy$'nin bir düzey kümesidir. Fonksiyon $0$'da sürekli değildir, çünkü $f(1/n) = n$'dir.
3. $x_n \to x$ olsun. $Y$'nin kompaktlığı gereğince $f(x_n)$'nin bir alt dizisinin, bir $y$ değerine yakınsayan bir alt dizisi daha vardır. Bu alt dizi boyunca $(x_n, f(x_n)) \to (x, y)$ olur, yani $(x, y)$ kapalı grafikte yer alır ve $y = f(x)$'tir. Her alt dizisinin limiti $f(x)$ olan bir alt dizisi bulunan dizi $f(x)$'e yakınsar. Aksi hâlde bir $\varepsilon$ ve bir alt dizi, $f(x)$'e en az $\varepsilon$ uzaklıkta kalırdı. @prop:mcont-sequential gereğince $f$ süreklidir.
:::

::: solution exr:mcont-pasting
1. $F$, $Y$ içinde kapalı olsun. O zaman $f^{-1}(F) = (A \cap f^{-1}(F)) \cup (B \cap f^{-1}(F))$ olur. İlk küme $A$ içinde kapalıdır, yani $X$'in kapalı bir $C$ kümesi için $A \cap C$'dir ve $A$ kapalı olduğundan $X$ içinde kapalıdır. İkinci küme için de aynısı geçerlidir. İki kapalı kümenin birleşimi kapalıdır.
2. $A$ ve $B$ açık iken, aynı gerekçe @thm:mcont-open-preimage içindeki (2) ve açık kümelerle çalışır.
3. $A = (-\infty, 0]$ ve $B = (0, \infty)$ olsun, $f$ de $A$ üzerinde $0$, $B$ üzerinde $1$ olsun. Kısıtlamalar sabittir, yani süreklidir, ama $f$, $0$'da sürekli değildir.
4. İki formül $1$'de aynı değeri verir ve $[0, 1]$ ile $[1, 2]$ kapalıdır. 1. madde uygulanır.
:::

::: solution exr:mcont-lean
İlk ifade, özdeşlik dönüşümünün ve bir sabitin sürekliliğini birleştirir. İkinci ve üçüncü ifade Mathlib lemmalarıdır. Sonuncusu sürekliliği `Metric.continuous_iff` ile yeniden yazar:

```lean
example {X : Type*} [MetricSpace X] (p : X) : Continuous fun x : X => dist x p :=
  continuous_id.dist continuous_const

example {X : Type*} [MetricSpace X] : Continuous fun q : X × X => dist q.1 q.2 :=
  continuous_dist

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} {K : NNReal}
    (hf : LipschitzWith K f) : Continuous f :=
  hf.continuous

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} (hf : Continuous f) :
    ∀ b, ∀ ε > 0, ∃ δ > 0, ∀ a, dist a b < δ → dist (f a) (f b) < ε :=
  Metric.continuous_iff.mp hf
```
:::

::: solution exr:mcont-closed-map
1. $F$, kompakt $K$ uzayında kapalı olsun. O zaman $F$ kompakttır (@prop:cpt-closed-subset), yani $f(F)$ kompakttır (@thm:mcont-compact-image) ve kapalıdır (@prop:cpt-closed-bounded).
2. Tersi $g$ olan birebir örten bir $f$ için $g^{-1}(F)$ ters görüntüsü $f(F)$'tir. $f$ kapalı ise $g$ altında kapalı kümelerin ters görüntüleri kapalıdır ve $g$ süreklidir. 1. maddeyle birlikte bu, @thm:mcont-compact-bijection teoremini verir.
3. $[\pi, 2\pi)$ kümesi, $[0, 2\pi)$ ile kapalı $[\pi, 2\pi]$ kümesinin kesişimi olarak $[0, 2\pi)$ içinde kapalıdır. Görüntüsü, $(1, 0)$ noktası çıkarılmış çemberin alt yarısıdır. Bu nokta $f(2\pi - 1/n)$ dizisinin limitidir, yani görüntü kapalı değildir.
4. $xy = 1$ hiperbolü kapalıdır ve izdüşümü, kapalı olmayan $\mathbb{R} \setminus \{ 0 \}$ kümesidir. $K$ kompakt, $F$ de $\mathbb{R} \times K$ içinde kapalı olsun ve $(x_n, k_n) \in F$ iken $x_n \to x$ olsun. $(k_n)$'nin bir alt dizisi bir $k \in K$ değerine yakınsar. Bu alt dizi boyunca $(x_n, k_n) \to (x, k)$ olur, yani $(x, k) \in F$'tir ve $x$, $F$'nin izdüşümünde yer alır.
:::

::: solution exr:mcont-heine-cantor-lebesgue
1. Her $U_x$, @thm:mcont-open-preimage gereğince açıktır ve $x$'i içerir.
2. $d(y, z) < \delta$ olsun. $B(y, \delta)$ yuvarı $z$'yi içerir ve bir $U_x$ içinde kalır. Yani hem $f(y)$ hem de $f(z)$, $B(f(x), \varepsilon/2)$ içinde yer alır ve $d(f(y), f(z)) < \varepsilon$ olur.
3. $(0, 1]$ uzayı kompakt değildir ve $1/x$ için 1. maddedeki örtünün bir Lebesgue sayısı yoktur. $0$ yakınında $U_x$ kümeleri, sabitlenmiş her $\delta$ değerinden daha kısa olur.
:::

::: solution exr:mcont-circle-interval
1. $h$ örten olduğundan $h(a) = 0$ ve $h(b) = 1$ olan $a, b \in S$ noktaları vardır. Bunlar $p$'den farklıdır ve çemberi iki yaya böler; bu yaylardan biri $p$'yi içermez. $\gamma$, bu yay boyunca $a$'dan $b$'ye gitsin; uygun açılar için $t \mapsto (\cos(\theta_0 + t\theta), \sin(\theta_0 + t\theta))$ biçimindedir.
2. $h \circ \gamma$ fonksiyonu $[0, 1]$ üzerinde süreklidir, $0$'da $0$ ve $1$'de $1$ değerini alır. @thm:intermediate-value gereğince bir $t$ için $\tfrac12$ değerini alır. O zaman $h(\gamma(t)) = h(p)$ olur ve $h$ birebir olduğundan $\gamma(t) = p$ bulunur. Bu, yayın seçimiyle çelişir.
3. $h \colon \mathbb{R}^2 \to \mathbb{R}$ bir homeomorfizma, $p$ bir nokta ve $c = h(p)$ olsun. $h(a) < c < h(b)$ olacak şekilde $a$ ve $b$ seçin. $a$'dan $b$'ye bir veya iki doğru parçasından oluşan ve $p$'den kaçınan bir yol vardır. $h$ için ara değer teoremi bu yol boyunca $c$ değerini alan bir nokta verir; bu nokta $p$ olmalıdır ve bu bir çelişkidir.
4. $[0, 1]$ aralığı kompakttır ve $[0, 1)$ kompakt değildir, yani @prop:mcont-topological uygulanır. $h \colon [0, 1) \to (0, 1)$ bir homeomorfizma ve $c = h(0)$ olsun. $(0, 1)$'in $c$'nin her iki yanında da noktaları vardır ve bunlar $a, b > 0$ için $h(a)$ ve $h(b)$ biçimindedir. $a$ ile $b$ arasındaki doğru parçası $0$'dan kaçınır ve $h$ için bu parça üzerindeki ara değer teoremi, 2. maddedeki gibi bir çelişki verir.
:::

::: solution exr:mcont-totally-bounded-image
1. $\varepsilon > 0$ olsun ve düzgün süreklilikle $\varepsilon$ için $\delta$ seçin. $\{ a_1, \dots, a_n \}$, $A$'nın noktalarından oluşan bir $\delta$-ağı olsun (@prop:cpt-net-inside). $x \in A$ için $d(x, a_i) < \delta$ olan bir $a_i$ vardır, bu yüzden $d(f(x), f(a_i)) < \varepsilon$ olur. Yani $f(a_i)$ noktaları $f(A)$'nın sonlu bir $\varepsilon$-ağını oluşturur.
2. $1/x$ fonksiyonu tümüyle sınırlı $(0, 1]$ kümesini sınırlı olmayan $[1, \infty)$ üzerine götürür.
3. $\mathbb{R}^m$'nin sınırlı bir kümesi @prop:cpt-rm-totally-bounded gereğince tümüyle sınırlıdır. Görüntüsü 1. madde gereğince tümüyle sınırlıdır, dolayısıyla sınırlıdır.
4. $(0, 1)$, $[0, 1]$ içinde yoğundur ve $\mathbb{R}$ tamdır. @thm:cmpl-extension gereğince $f$, $[0, 1]$ üzerinde düzgün sürekli bir fonksiyona genişler.
:::

::: solution exr:mcont-distance-compact-closed
1. $(a, b) \mapsto d(a, b)$ fonksiyonu, @exr:mcont-distance-continuous ve @prop:cpt-product-two gereğince kompakt $K \times L$ üzerinde süreklidir. @thm:mcont-extreme-value gereğince bir en küçük değeri vardır.
2. $r = d(K, F)$ olsun ve $F'$, $d(b, K) \le r + 1$ olan $b \in F$ noktalarının kümesi olsun. Bu küme, $F$ ile kapalı bir kümenin kesişimi olarak kapalıdır ve boş değildir. $K$ sınırlı olduğundan $F'$ sınırlıdır. Böylece @thm:cpt-heine-borel gereğince $F'$ kompakttır ve $d(K, F') = r$ olur. 1. madde noktaları verir.
3. $x_n = (1 + 1/n) e^{(n)}$ noktaları $m \ne n$ için $d_2(x_m, x_n) > \sqrt 2$ sağlar. Yani $F = \{ x_n \}$ kümesinin farklı noktalarından oluşan hiçbir dizi yakınsamaz ve $F$ kapalıdır. $d_2(0, x_n) = 1 + 1/n$ uzaklıklarının infimumu $1$'dir ve bu değere $F$'nin hiçbir noktasında ulaşılmaz.
:::

::: solution exr:mcont-tietze
1. $A_- = \{ x \in A : u(x) \le -c/3 \}$ ve $A_+ = \{ x \in A : u(x) \ge c/3 \}$ olsun. Bunlar $A$ içinde kapalıdır ve $A$ kapalı olduğundan $X$ içinde de kapalıdır, ayrıca ayrıktır. İkisi de boş değilse, $g$ bunlar için @prop:mcont-urysohn önermesindeki fonksiyon olsun ve $v = (c/3)(2g - 1)$ alın. $A_-$ üzerinde $v = -c/3$ ve $u \in [-c, -c/3]$ olur. $A_+$ üzerinde $v = c/3$ ve $u \in [c/3, c]$ olur. $A$'nın geri kalanında ikisi de $[-c/3, c/3]$ içinde yer alır. Her durumda $|u - v| \le 2c/3$ olur. Yalnızca $A_+$ boşsa $v = -c/3$, yalnızca $A_-$ boşsa $v = c/3$, ikisi de boşsa $v = 0$ alın.
2. $u_0 = f$ ve $c = 1$ için 1. maddeyi uygulayın ve $v_1$ bulun. $A$ üzerindeki $u_1 = f - v_1$ hatası $[-\tfrac23, \tfrac23]$ içinde değerler alır. $u_1$ için $c = \tfrac23$ ile 1. maddeyi uygulayın ve böyle devam edin. $n$. adımda $u_{n-1}$ hatası $(\tfrac23)^{n-1}$ ile, $v_n$ ise $\tfrac13 (\tfrac23)^{n-1}$ ile sınırlıdır.
3. Seri her noktada bir geometrik seriyle karşılaştırılarak yakınsar ve $|F| \le \sum_n \tfrac13 (\tfrac23)^{n-1} = 1$ olur. $A$ üzerinde $(\tfrac23)^n$ hata sınırı $0$'a yakınsar, yani $F = f$ olur. $S_N = v_1 + \dots + v_N$ olsun. O zaman $X$ üzerinde $|F - S_N| \le (\tfrac23)^N$ olur. $x$ ve $\varepsilon > 0$ verildiğinde $(\tfrac23)^N < \varepsilon/3$ olacak şekilde $N$ seçin, sonra $d(x, y) < \delta$ için $|S_N(y) - S_N(x)| < \varepsilon/3$ olacak şekilde $\delta$ seçin. O zaman $|F(y) - F(x)| < \varepsilon$ olur.
4. $\varphi(y) = y/(1 + |y|)$ olsun; bu, $\mathbb{R}$'den $(-1, 1)$'in üzerine bir homeomorfizmadır. 3. madde $\varphi \circ f$ fonksiyonunu sürekli bir $F \colon X \to [-1, 1]$ fonksiyonuna genişletir. $|F| = 1$ olan $D$ kümesi kapalıdır ve $A$ ile ayrıktır. $D$ boşsa $G = F$ alın. Aksi hâlde $g$, $A$ üzerinde $g = 0$ ve $D$ üzerinde $g = 1$ olan, @prop:mcont-urysohn önermesindeki fonksiyon olsun ve $G = (1 - g) F$ alın. O zaman $A$ üzerinde $G = F$ olur ve her yerde $|G| < 1$ olur. $\varphi^{-1} \circ G$ fonksiyonu $X$ üzerinde süreklidir ve $f$'yi genişletir.
:::

::: solution exr:mcont-hilbert-curve
1. $m \ge n$ ve $t \in [0, 1]$ olsun. $t \in I_{n,k}$ olacak şekilde $k$ seçin. $I_{n,k}$ aralığı $4^{m-n}$ tane $I_{m,j}$ aralığının birleşimidir ve $t$ bunlardan birinde yer alır. İç içelik gereğince $Q_{m,j} \subseteq Q_{n,k}$ olur. Yani $h_m(t)$ ve $h_n(t)$ ikisi de çapı $\sqrt 2 \cdot 2^{-n}$ olan $Q_{n,k}$ içinde yer alır.
2. Madde 1 gereğince $h_n$'nin koordinatları, tam olan $C[0, 1]$ içinde $d_\infty$ için Cauchy dizileri oluşturur (@cor:cmpl-continuous-functions). Yani $h_n$ dizisi $h$'ye düzgün yakınsar ve $h$ süreklidir. $t \in I_{n,k}$ için $m \ge n$ olan $h_m(t)$ noktaları kapalı $Q_{n,k}$ içinde yer alır ve limitleri de öyledir.
3. $h([0, 1])$ görüntüsü @thm:mcont-compact-image gereğince kompakttır, yani kapalıdır. 2. madde gereğince her $Q_{n,k}$ ile kesişir. $Q$'nun her noktası her $n$ için bir $Q_{n,k}$ içinde yer alır, yani görüntüye $\sqrt 2 \cdot 2^{-n}$ kadar yakındır. Böylece görüntü yoğun ve kapalıdır, yani $Q$'nun tamamıdır.
4. $|s - t| \le 4^{-n}$ ise $s$ ve $t$ aynı $I_{n,k}$ aralığında ya da ardışık iki aralıkta yer alır. Görüntüleri tek bir karede ya da ortak kenarı olan iki karede bulunur ve bu iki kare, çapı $\sqrt 5 \cdot 2^{-n}$ olan bir dikdörtgen oluşturur. $s \ne t$ verildiğinde $4^{-n-1} < |s - t| \le 4^{-n}$ olacak şekilde $n$ seçin. O zaman $2^{-n} < 2|s - t|^{1/2}$ olur, yani $d_2(h(s), h(t)) \le 2\sqrt 5\, |s - t|^{1/2}$ bulunur.
5. $h$ birebir olsaydı, @thm:mcont-compact-bijection gereğince $[0, 1]$'den $Q$'nun üzerine bir homeomorfizma olurdu. $p = h(\tfrac12)$ olsun. $Q$ içinde $h(0)$'dan $h(1)$'e giden, bir veya iki doğru parçasından oluşan bir yol $p$'den kaçınır. Bu yolun $h^{-1}$ altındaki görüntüsü, $0$'dan $1$'e giden ve $\tfrac12$ değerini hiç almayan sürekli bir gerçek fonksiyondur. Bu, ara değer teoremiyle çelişir.
:::

::: solution exr:mcont-modulus-compute
1. `examples/N3/modulus` paketi bunu yapar. Testleri, $k = 1, 2, 4, \dots, 1024$ için $k/1024$ adımlarında $\omega(\delta) = \sqrt{\delta}$ değerini $10^{-15}$ duyarlıkla bulur. $600$ noktalı bir rastgele yürüyüşte, kayan pencere ile bütün çiftlerin denetimi $0$'dan $1000$'e kadar yedi adım için aynı sayıyı verir.
2. $f$ fonksiyonu dışbükeydir, bu yüzden $f(x + \delta) - f(x)$ ifadesi $x$ ile birlikte artar. En negatif değeri $x = 0$'dadır ve $\delta \log \delta$'dır. En büyük değeri $x = 1 - \delta$'dadır ve yaklaşık $\delta$'dır. Yani bu adımlar için $\omega(\delta) = \delta \log(1/\delta)$ olur ve program bunu beş basamağa kadar bulur: $0.34657, 0.25993, 0.17329, 0.10830, \dots, 0.00677$. Uydurulan eğim $0.72$'dir. $\omega(\delta)/\delta = \log(1/\delta)$ sınırlı olmadığından fonksiyon Lipschitz değildir. $\delta^{1/2} \log(1/\delta)$, $(0, 1]$ üzerinde sınırlı olduğundan $\tfrac12$ üssüyle Hölder süreklidir. Aslında $1$'den küçük her üs için Hölder süreklidir ve adımlar küçüldükçe uydurulan eğim $1$'e doğru yavaşça yaklaşır.
3. Aynı adımlardaki değerler $3.04, 2.18, 1.62, 1.17, 0.82, 0.56, 0.38, 0.25, 0.17$'dir ve uydurulan eğim $0.52$'dir. Adım her yarıya indiğinde modül yaklaşık $\sqrt 2$ kadar küçülür. Sonsuz sayıda terimle toplam $\tfrac12$ üssüyle Hölder süreklidir, daha büyük bir üsle değildir ve hiçbir noktada türevlenebilir değildir.
:::
