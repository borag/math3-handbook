---
title: "Hopf-Lax formülü"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/07-phj-hopf-lax.md
source_hash: "69787a46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0$ anındaki $y$ noktasından $t$ anındaki $x$ noktasına hız vektörü değişmeden giden bir yolun hız vektörü $q = \frac{x - y}{t}$'dir. Bu yol boyunca değer, $g(y)$'den başlayarak $L(q)$ hızıyla büyür. Yangın bütün yolların en iyisini izler, bu yüzden $y$ üzerinden minimumu alırız.

Bu kısımda $H$ dışbükey ve süperlineer, $L$ onun @eq:phj-lagrangian ile verilen Lagranjiyeni, $g$ ise $K$ sabitiyle Lipschitz'dir. **Hopf-Lax formülü** (Hopf-Lax formula) şudur:
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ tL\Big( \frac{x - y}{t} \Big) + g(y) \Big\} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-hopf-lax}

::: theorem thm:phj-hopf-lax (Hopf-Lax formülü) {lean="none: Mathlib has no Hopf-Lax formula and no Legendre transform"}
$H \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey ve süperlineer, $g$ de $K$ sabitiyle Lipschitz olsun ve $u$, @eq:phj-hopf-lax ile tanımlansın.

1. Yalnızca $H$ ve $K$'ye bağlı öyle bir $R$ sayısı vardır ki minimum vardır ve her $y$ minimum noktası $|x - y| \le Rt$'yi sağlar.
2. $0 \le s < t$ ve $x \in \mathbb{R}^n$ için şu geçerlidir:
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) \Big\} . $$ {#eq:phj-steps}
3. $x, x' \in \mathbb{R}^n$ ve $s, t \ge 0$ için, $C = \max\big( |L(0)|, \max_{|p| \le K} |H(p)| \big)$ ile, $|u(x, t) - u(x', t)| \le K|x - x'|$ ve $|u(x, t) - u(x, s)| \le C|t - s|$ olur.
4. $u$, $t > 0$ olan $(x, t)$'de türevlenebilirse, bu noktada $u_t + H(\nabla u) = 0$'dır.
:::

2\. madde zaman adımlarının özelliğidir: $s$ anında durabilir, $u(\cdot, s)$'yi yeni veriler olarak alabilir ve sürdürebiliriz. 1. madde gereğince $(x, t)$'deki değer, @fig:phj-cone içindeki resimde olduğu gibi, yalnızca bir koninin tabanındaki verilere bağlıdır.

::: figure fig:phj-cone {fig=n9-phj-cone width=0.7}
$n = 1$, $H(p) = \frac12 p^2$ ve $K = 1$, dolayısıyla $R = 2$ için Hopf-Lax formülü. Burada $g(y) = |y - 1|$, $x = 0$, $t = 1$, $s = \frac25$'tir ve en iyi nokta $y = 1$'dir. $(x, t)$'deki değer, $|x - y| \le Rt$ tabanının $y$ noktalarından gelen düz yollar üzerinden bir minimumdur. Kalın yol en iyisidir. $s$ zamanını geçtiği yerde, aynı zamanda $u(\cdot, s)$ verilerinden gelen en iyi yoldur.
:::

::: proof
Madde 1. $q = \frac{x - y}{t}$ olsun. $g(y) \ge g(x) - Kt|q|$ olduğundan $y$ için değer en az $g(x) + t(L(q) - K|q|)$'dur. $y = x$ için değer $g(x) + tL(0)$'dır. $L$ süperlineer olduğundan (@prop:phj-duality), $|q| > R$ için $L(q) - K|q| > L(0)$ olan bir $R$ vardır. Demek ki yalnızca $|x - y| \le Rt$ yuvarı önemlidir. $L$, $\mathbb{R}^n$ üzerinde bir dışbükey fonksiyon olarak süreklidir ve bu yuvar üzerindeki minimum vardır.

Madde 2. $s = 0$ için bu, tanımdır. $s > 0$ olsun. Önce $y$ herhangi bir nokta ve $w$, $u(y, s)$ için bir minimum noktası olsun. Şu eşitlik geçerli
$$ \frac{x - w}{t} = \Big( 1 - \frac st \Big) \frac{x - y}{t - s} + \frac st \cdot \frac{y - w}{s} $$
ve $L$ dışbükey olduğundan $tL\big( \frac{x - w}{t} \big) \le (t - s)L\big( \frac{x - y}{t - s} \big) + sL\big( \frac{y - w}{s} \big)$ olur. $g(w)$'yi ekler ve şunu elde ederiz:
$$ u(x, t) \le (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) . $$ {#eq:phj-below}
Şimdi $w$, $u(x, t)$ için bir minimum noktası, $q = \frac{x - w}{t}$ olsun ve yol üzerindeki $y = w + sq$ noktasını alın. O zaman $\frac{x - y}{t - s} = \frac{y - w}{s} = q$ olur. Demek ki @eq:phj-below eşitsizliğinin sağ tarafı en çok $(t - s)L(q) + sL(q) + g(w) = u(x, t)$'dir. Demek ki minimum vardır ve eşitlik sağlanır.

Madde 3. $t > 0$ ve $y$, $u(x', t)$ için bir minimum noktası olsun. Yolun tamamını $x - x'$ kadar kaydırırız, yani $u(x, t)$ için $y + x - x'$'yü kullanırız. O zaman $u(x, t) \le tL\big( \frac{x' - y}{t} \big) + g(y + x - x') \le u(x', t) + K|x - x'|$ olur. $x$ ile $x'$'nün yerlerini değiştirir ve birinci sınırı elde ederiz.

$0 \le s < t$ olsun. @eq:phj-steps içinde $y = x$ ile $u(x, t) \le u(x, s) + (t - s)L(0)$ olur. Öteki yön için @eq:phj-steps içinde $u(y, s) \ge u(x, s) - K|x - y|$'yi kullanırız. Bu, $u(x, t) \ge u(x, s) + (t - s) \min_q (L(q) - K|q|)$ verir. Burada $K|q| = \max_{|p| \le K} p \cdot q$'dur, dolayısıyla @eq:phj-young gereğince $L(q) - K|q| \ge -\max_{|p| \le K} H(p)$ olur. İki sınır birlikte $C$ sabitini verir.

Madde 4. $q \in \mathbb{R}^n$ ve $h > 0$ olsun. $t$ ve $t + h$ zamanları için @eq:phj-below gereğince $u(x + hq, t + h) \le hL(q) + u(x, t)$'dir. $h$'ye böler ve $h \to 0$ alırız. $u$, $(x, t)$'de türevlenebilir olduğundan şu elde edilir:
$$ u_t + q \cdot \nabla u \le L(q) \qquad \text{şunların hepsi için: } q . $$
@prop:phj-duality gereğince $q \cdot \nabla u - L(q)$'nun $q$ üzerinden maksimumu $H(\nabla u)$'dur. Demek ki $u_t + H(\nabla u) \le 0$'dır.

Şimdi $w$, $u(x, t)$ için bir minimum noktası ve $q = \frac{x - w}{t}$ olsun. Yol boyunca geri gideriz. $0 < h < t$ için $x - hq$ noktası $\frac{(x - hq) - w}{t - h} = q$'yu sağlar, dolayısıyla $u(x - hq, t - h) \le (t - h)L(q) + g(w) = u(x, t) - hL(q)$ olur. Yine $h$'ye böleriz ve $h \to 0$, $u_t + q \cdot \nabla u \ge L(q)$ verir. @eq:phj-young gereğince $H(\nabla u) \ge q \cdot \nabla u - L(q) \ge -u_t$'dir. Demek ki $u_t + H(\nabla u) \ge 0$'dır.
:::

::: example ex:phj-abs (İki köşe yeniden)
$n = 1$ ve $H(p) = \frac12 p^2$ olsun; böylece $L(q) = \frac12 q^2$ ve $u(x, t) = \min_y \big\{ \frac{(x - y)^2}{2t} + g(y) \big\}$ olur.

$g(y) = |y|$ için küme parantezlerinin içindeki fonksiyon $y$'ye göre dışbükeydir. $x > t$ için $\frac{y - x}{t} + 1$ türevi $y = x - t > 0$'da $0$'dır ve oradaki değer $\frac t2 + x - t = x - \frac t2$'dir. $x < -t$ durumu simetri gereğince aynıdır. $|x| \le t$ için minimum $y = 0$ köşesindedir ve değeri $\frac{x^2}{2t}$'dir. Bu, @eq:phj-ramp fonksiyonudur.

$g(y) = -|y| = \min(y, -y)$ için, $y$ ve $-y$ verilerinin minimumlarını ayrı ayrı alabiliriz. Bunlar $x - \frac t2$ ve $-x - \frac t2$'dir ve küçük olanı $-|x| - \frac t2$'dir. Bu, @eq:phj-corner fonksiyonudur. $x = 0$'da iki minimum noktası vardır, $y = t$ ve $y = -t$.
:::

## Hemen her nokta

$u$'nun türevlenebilir olduğu kaç nokta vardır? Cevap Rademacher teoremidir [@rademacher1919].

::: proposition prop:phj-rademacher (Rademacher teoremi)
$f \colon \mathbb{R}^m \to \mathbb{R}$ Lipschitz olsun. O zaman $f$, $\mathbb{R}^m$'nin hemen her noktasında türevlenebilirdir.
:::

::: proof
$K$ bir Lipschitz sabiti olsun.

Adım 1: bir yön. Bir $v$ birim vektörünü sabit tutun. $D_vf(x) = \lim_{h \to 0} \frac{f(x + hv) - f(x)}{h}$'nin var olmadığı bütün $x$'lerin kümesi bir Borel kümesidir, çünkü $f$ süreklidir ve üst ve alt limiti hesaplamak için rasyonel $h$'ler yeter. $v$ yönündeki her doğru üzerinde $f$, bir değişkenli bir Lipschitz fonksiyonudur. Demek ki mutlak süreklidir ve hemen her yerde türevlenebilirdir (@thm:ldiff-ftc). Bir dönmeden sonra (@prop:cvar-rotation) Tonelli teoremi (@thm:fub-tonelli), bu kümenin ölçüsünün $0$ olduğunu gösterir. Özel olarak $\nabla f = (f_{x_1}, \dots, f_{x_m})$ hemen her yerde vardır ve bileşenlerinin mutlak değeri en çok $K$'dir.

Adım 2: doğrusallık. Hemen her yerde $D_vf = v \cdot \nabla f$ olduğunu gösteririz. $\varphi$ kompakt destekli pürüzsüz bir fonksiyon olsun. Bir değişken değiştirme şunu verir:
$$ \int \frac{f(x + hv) - f(x)}{h} \varphi(x) \, dx = -\int f(x) \frac{\varphi(x) - \varphi(x - hv)}{h} \, dx . $$
$h \to 0$ iken integrallenen fonksiyonlar hemen her yerde yakınsar. $|h| \le 1$ için, $h$'ye bağlı olmayan sınırlı bir kümenin dışında $0$'dırlar ve orada bir sabitle sınırlıdırlar. Baskın yakınsaklık gereğince (@thm:mct-dominated) $\int D_vf \, \varphi = -\int f \, v \cdot \nabla \varphi$ olur. Sağ taraf $v$'ye göre doğrusaldır. Aynı formülü $e_i$ birim vektörleri için kullanır ve şunu elde ederiz:
$$ \int D_vf \, \varphi \, dx = -\sum_i v_i \int f \varphi_{x_i} \, dx = \int v \cdot \nabla f \, \varphi \, dx . $$
Demek ki $w = D_vf - v \cdot \nabla f$ sınırlıdır ve böyle her $\varphi$ için $\int w\varphi = 0$'dır. $\varphi$, $x$ çevresinde bir yumuşatıcı alınırsa bu, $w * \varphi_\varepsilon = 0$ der. $w$ yerel integrallenebilir olduğundan hemen her yerde $w * \varphi_\varepsilon \to w$ olur (@prop:ldiff-approximate-identity), dolayısıyla hemen her yerde $w = 0$'dır.

Adım 3: bütün yönler birlikte. $v_1, v_2, \dots$ birim küre üzerinde yoğun bir dizi olsun. Hemen her $x$ için gradyan vardır ve bütün $k$'ler için $D_{v_k}f(x) = v_k \cdot \nabla f(x)$'tir. $f$'nin böyle bir $x$'te türevlenebilir olduğunu gösteririz. $Q(v, h) = \frac1h (f(x + hv) - f(x)) - v \cdot \nabla f(x)$ olsun. O zaman $|Q(v, h) - Q(v', h)| \le (K + |\nabla f(x)|)|v - v'|$ olur. $\varepsilon > 0$ olsun. Küre kompakt olduğundan, $v_k$'ler arasında öyle sonlu sayıda vektör vardır ki her $v$ birim vektörünün bunlardan birine uzaklığı en çok $\varepsilon$'dur. Bu sonlu sayıda $k$ için, $0 < |h| < \delta$ ise $|Q(v_k, h)| < \varepsilon$'dur. Demek ki bütün $v$ birim vektörleri ve $0 < |h| < \delta$ için $|Q(v, h)| \le (1 + K + |\nabla f(x)|)\varepsilon$ olur. Bu, $x$'te türevlenebilirliktir.
:::

::: lean prop:phj-rademacher
:::

@thm:phj-hopf-lax teoreminin $u$ fonksiyonunu $u(x, -t) = u(x, t)$ ile $t < 0$'a genişletiriz. 3. madde gereğince $\mathbb{R}^{n+1}$ üzerinde Lipschitz'dir. Demek ki $u$, $\mathbb{R}^n \times (0, \infty)$'un hemen her noktasında türevlenebilirdir ve denklem orada sağlanır.

::: check chk:phj-hopf-lax
1. $H(p) = \frac12 |p|^2$ olsun. Teoremin 1. maddesinde $R = 2K$ alınabileceğini gösterin.
2. Genel bir $H$ ile $g(x) = b \cdot x$ için $u$'yu hesaplayın ve karakteristiklerle elde edilen çözümle karşılaştırın.
:::
