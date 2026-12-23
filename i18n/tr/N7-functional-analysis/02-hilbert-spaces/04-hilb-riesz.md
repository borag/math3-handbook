---
title: "Riesz-Fréchet teoremi"
source: content/N7-functional-analysis/02-hilbert-spaces/04-hilb-riesz.md
source_hash: "46aff9bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemle başlayalım. $f(x) = 3 x_1 + 4 x_2$ doğrusal fonksiyonu, $y = (3, 4)$ ile $\langle y, x \rangle$ iç çarpımıdır. Cauchy-Schwarz eşitsizliği gereğince $|f(x)| \le 5 \lVert x \rVert$ olur ve $x = y / 5$ için $f(x) = 5$ çıkar. Demek ki sınırlı bir doğrusal dönüşüm olarak (@sec:nsp-operators) $f$'nin normu $\lVert y \rVert = 5$'tir. @fig:hilb-riesz-vector içindeki soldaki resim, $f$'nin $y$'ye ortogonal bir doğru olan çekirdeğini ve $f = 5$ ile $f = 10$ düzey doğrularını gösteriyor. $\mathbb{K}^n$ üzerindeki her doğrusal fonksiyonelin böyle bir $y$ vektörü vardır. Bu kısım, bir Hilbert uzayı üzerindeki her sınırlı doğrusal fonksiyonelin de böyle bir vektörü olduğunu gösterir.

::: figure fig:hilb-riesz-vector {fig=n7-hilb-riesz-vector width=0.95}
Solda: $\mathbb{R}^2$ üzerindeki $f(x) = 3 x_1 + 4 x_2$ fonksiyoneli, $y = (3, 4)$ vektörü, çekirdeği ve $f = 5$ ile $f = 10$ düzey doğrularıyla birlikte; bu doğruların hepsi $y$'ye ortogonaldir. Sağda: $a = \frac14, \frac12, \frac34$ için $H_0^1$ üzerindeki $f \mapsto f(a)$ nokta değerlendirmelerinin $G_a$ vektörleri. Her $G_a$, tepesi $x = a$ noktasında $a (1 - a)$ yüksekliğinde olan bir çadırdır.
:::

## Teorem

$\mathbb{K}$ üzerindeki bir $X$ normlu uzayı üzerinde bir doğrusal fonksiyonel, doğrusal bir $f : X \to \mathbb{K}$ dönüşümüdür (@def:dual-functional). $|f(x)| \le A \lVert x \rVert$ eşitsizliğini her $x$ için sağlayan bir $A$ sayısı varsa $f$ sınırlıdır. Böyle $A$ sayılarının en küçüğü $f$'nin normu $\lVert f \rVert$'dir. Her $y \in H$ için $x \mapsto \langle y, x \rangle$ fonksiyoneli doğrusaldır, çünkü iç çarpım ikinci yuvada doğrusaldır. Cauchy-Schwarz eşitsizliği gereğince bu fonksiyonel sınırlıdır ve normu en çok $\lVert y \rVert$'dir.

::: theorem thm:hilb-riesz-frechet (Riesz-Fréchet teoremi)
$H$, $\mathbb{K}$ üzerinde bir Hilbert uzayı ve $f : H \to \mathbb{K}$ sınırlı bir doğrusal fonksiyonel olsun. O zaman şu koşulu sağlayan tek bir $y \in H$ vardır:
$$ f(x) = \langle y, x \rangle \qquad \text{şu elemanların her biri için: } x \in H , $$
ve $\lVert f \rVert = \lVert y \rVert$ olur.
:::

::: proof
$\mathbb{K} = \mathbb{R}$ için varlık ve teklik @prop:lsp-l2-functional önermesidir. Onun ispatı $\mathbb{K} = \mathbb{C}$ için tek bir değişiklik gerektirir. $f = 0$ ise $y = 0$ alın. Aksi hâlde $f$ sürekli olduğundan $f$'nin $M$ çekirdeği kapalı bir alt uzaydır ve $M \ne H$ olur. @thm:hilb-decomposition gereğince $M^\perp$ içinde bir $z \ne 0$ vektörü vardır. Her $x$ için $f(x) z - f(z) x$ vektörü $M$ içindedir, çünkü $f$ onu $0$'a gönderir. Demek ki bu vektör $z$'ye ortogonaldir:
$$ 0 = \langle z, f(x) z - f(z) x \rangle = f(x) \lVert z \rVert^2 - f(z) \langle z, x \rangle . $$
$y = \overline{f(z)} \, z / \lVert z \rVert^2$ olsun. İç çarpım birinci yuvada eşlenik doğrusaldır, dolayısıyla $\langle y, x \rangle = f(z) \langle z, x \rangle / \lVert z \rVert^2 = f(x)$ olur. $y$ ve $y'$ ikisi de $f$'yi temsil ediyorsa her $x$ için $\langle y - y', x \rangle = 0$ olur ve $x = y - y'$ almak $y = y'$ verir.

Norm için, Cauchy-Schwarz eşitsizliği $|f(x)| \le \lVert y \rVert \lVert x \rVert$, dolayısıyla $\lVert f \rVert \le \lVert y \rVert$ verir. Ayrıca $f(y) = \langle y, y \rangle = \lVert y \rVert^2$ olduğundan $y \ne 0$ iken $\lVert f \rVert \ge \lVert y \rVert$ olur.
:::

::: lean thm:hilb-riesz-frechet
:::

Bu sonuca **Riesz-Fréchet teoremi** (Riesz-Fréchet theorem) denir. $y$'ye $f$'nin vektörü diyoruz. Düzlemde $3 x_1 + 4 x_2$ fonksiyonelinin çekirdeği $(4, -3)$ vektörünün gerdiği doğrudur, $z = (3, 4)$ vektörü ona ortogonaldir ve $f(z) = 25 = \lVert z \rVert^2$ olur, dolayısıyla $y = z$'dir.

Teoremdeki $y$ vektörü, iç çarpımın eşlenik doğrusal olduğu birinci yuvada durur. $\mathbb{C}^2$ üzerinde $f(z) = i z_1 + z_2$ fonksiyonelinin vektörü $y = (-i, 1)$'dir, çünkü $\langle y, z \rangle = \overline{-i} \, z_1 + z_2 = i z_1 + z_2$ olur.

::: corollary cor:hilb-dual (Bir Hilbert uzayının fonksiyonelleri)
$H$ bir Hilbert uzayı olsun ve $J$, $y \in H$ elemanını $J y = \langle y, \cdot \rangle$ fonksiyoneline göndersin. O zaman $J$, $H$'den $H$ üzerindeki sınırlı doğrusal fonksiyonellerin tümü üzerine birebir örten bir dönüşümdür. Eşlenik doğrusaldır, yani $J(a y + b y') = \overline a \, J y + \overline b \, J y'$ olur ve her $y$ için $\lVert J y \rVert = \lVert y \rVert$ olur.
:::

::: proof
Teorem gereğince $J$ örten ve birebirdir, yine teorem gereğince normu korur. Eşlenik doğrusallık, iç çarpımın birinci yuvadaki eşlenik doğrusallığıdır.
:::

::: lean cor:hilb-dual
:::

Bölüm 3 bu fonksiyoneller uzayına $H$'nin duali der. Demek ki bir Hilbert uzayının duali, $\mathbb{K} = \mathbb{C}$ iken skalerleri eşlenik alınmış olarak, uzayın bir kopyasıdır.

## Fonksiyonellerin genişletilmesi

Kapalı bir alt uzay üzerindeki bir fonksiyonelin bütün uzaya, normu aynı olan bir genişlemesi vardır ve bu genişleme tektir.

::: proposition prop:hilb-extension (Aynı normla genişletme)
$M$, bir $H$ Hilbert uzayının kapalı bir alt uzayı ve $g$, $M$ üzerinde sınırlı bir doğrusal fonksiyonel olsun. O zaman $H$ üzerinde, $M$ üzerinde $F = g$ ve $\lVert F \rVert = \lVert g \rVert$ koşullarını sağlayan tek bir sınırlı doğrusal $F$ fonksiyoneli vardır. Bu fonksiyonel $F = g \circ P_M$'dir.
:::

::: proof
$M$ tam bir uzayda kapalıdır, dolayısıyla bir Hilbert uzayıdır. $y \in M$, $g$'nin $M$ içindeki vektörü olsun. O zaman $F(x) = \langle y, x \rangle$, $M$ üzerinde $g$ ile çakışır ve $\lVert F \rVert = \lVert y \rVert = \lVert g \rVert$ olur. $y \in M$ olduğundan $\langle y, x \rangle = \langle y, P_M x \rangle$ olur, dolayısıyla $F = g \circ P_M$'dir. $F'$ aynı normlu başka bir genişleme ve $w$ onun $H$ içindeki vektörü olsun. O zaman her $m \in M$ için $\langle w - y, m \rangle = 0$ olur, dolayısıyla $w - y \in M^\perp$'dir. @thm:hilb-decomposition gereğince $\lVert w \rVert^2 = \lVert y \rVert^2 + \lVert w - y \rVert^2$ olur. $\lVert w \rVert = \lVert y \rVert$ olduğundan $w = y$ elde ederiz.
:::

::: lean prop:hilb-extension
:::

Örneğin $M$, $\mathbb{R}^2$ içinde $(1, 1)$ vektörünün gerdiği doğru ve $g(t, t) = t$ olsun. $\langle y, (t, t) \rangle = t$ olduğundan $g$'nin $M$ içindeki vektörü $y = (\frac12, \frac12)$'dir. Demek ki $\lVert g \rVert = \frac{1}{\sqrt 2}$ olur ve genişleme $F(x) = \frac12 (x_1 + x_2)$'dir. $x \mapsto x_1$ genişlemesi de $M$ üzerinde $g$ ile çakışır, ama normu $1$'dir.

## $H_0^1$ içinde nokta değerleri

@prop:hilb-h01 gereğince $H_0^1$ üzerindeki $\delta_a(f) = f(a)$ fonksiyoneli sınırlıdır ve $\lVert \delta_a \rVert \le \sqrt{a (1 - a)}$ olur. Demek ki onun bir $G_a \in H_0^1$ vektörü vardır. Bu vektörü ve onunla birlikte $\delta_a$'nın normunu buluyoruz.

::: example ex:hilb-green (Bir nokta değerinin vektörü)
$a \in (0, 1)$ sabitleyin ve $G_a(x) = \min(x, a) - a x$ olsun. Bu çadır $[0, a]$ üzerinde $(1 - a) x$, $[a, 1]$ üzerinde $a (1 - x)$'tir. Dolayısıyla $G_a \in H_0^1$ olur; $(0, a)$ üzerinde $G_a' = 1 - a$, $(a, 1)$ üzerinde $G_a' = -a$'dır. $f \in H_0^1$ için şu olur:
$$ \langle G_a, f \rangle = (1 - a) \int_0^a f' - a \int_a^1 f' = (1 - a) f(a) + a f(a) = f(a) . $$
Demek ki $G_a$, $\delta_a$'nın vektörüdür ve $\lVert \delta_a \rVert = \lVert G_a \rVert$ olur. $\lVert G_a \rVert^2 = \langle G_a, G_a \rangle = G_a(a) = a (1 - a)$ olduğundan @prop:hilb-h01 önermesindeki sınır $f = G_a$ için bir eşitliktir. $a = \frac12$ için $\lVert \delta_{1/2} \rVert = \frac12$ olur.
:::

Aynı fikir bir integrali bir vektöre dönüştürür. $H_0^1$ üzerinde $\ell(v) = \int_0^1 v$ olsun. @prop:hilb-h01 ve $L^2$'deki Cauchy-Schwarz eşitsizliği gereğince $|\ell(v)| \le \lVert v \rVert_{L^2} \le \frac{1}{\sqrt 6} \lVert v \rVert$ olur, dolayısıyla $\ell$ sınırlıdır. $u(x) = \frac12 x (1 - x)$ olsun. O zaman $u' = \frac12 - x$ olur ve kısmi integrasyon şunu verir:
$$ \langle u, v \rangle = \int_0^1 \Big( \frac12 - x \Big) v'(x) \, dx = \Big[ \Big( \frac12 - x \Big) v(x) \Big]_0^1 + \int_0^1 v = \ell(v) . $$
Demek ki $u$, $\ell$'nin vektörüdür ve $\lVert \ell \rVert = \lVert u \rVert = \big( \int_0^1 (\frac12 - x)^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{12}} \approx 0.289$ olur. $u$ fonksiyonu, $u(0) = u(1) = 0$ koşuluyla $-u'' = 1$ denklemini çözer.

Bu bir rastlantı değildir. $f$, $L^2[0, 1]$ içinde gerçek bir fonksiyon, $\ell_f(v) = \int_0^1 f v$ ve $u$, $\ell_f$'nin vektörü olsun. $H_0^1$ gerçek bir Hilbert uzayı olduğundan iç çarpımı simetriktir ve @ex:hilb-green şunu verir:
$$ u(x) = \langle G_x, u \rangle = \langle u, G_x \rangle = \ell_f(G_x) = \int_0^1 \big( \min(x, t) - x t \big) f(t) \, dt . $$
Sağ taraf $K f$'dir; burada $K$, @sec:bsp-examples kısmındaki telin operatörüdür ve çekirdeği $\min(x, t) - x t$'dir. $f = 1$ için yine $u = \frac12 x (1 - x)$ çıkar. @sec:hilb-lax-milgram kısmı bu fikri $-u'' + u = f$ denklemi için kullanır.

## Tamlık gereklidir

Teorem, tam olmayan bir iç çarpım uzayında bozulur. $\ell^2$'nin iç çarpımıyla $c_{00}$ üzerinde $f(x) = \sum_k 2^{-k} x_k$ fonksiyoneli sınırlıdır, çünkü Cauchy-Schwarz eşitsizliği gereğince $|f(x)| \le \frac{1}{\sqrt 3} \lVert x \rVert$ olur. $f$'nin bir $y$ vektörü her $k$ için $y_k = \overline{f(e_k)} = 2^{-k}$ gerektirir ve bu $y$, $c_{00}$ içinde değildir.

::: check chk:hilb-riesz
1. $\mathbb{R}^3$ üzerindeki $f(x) = 2 x_1 - x_2 + 2 x_3$ fonksiyonelinin $y$ vektörünü ve normunu bulun.
2. $\mathbb{C}^2$ üzerindeki $f(z) = z_1 + (1 + i) z_2$ fonksiyonelinin vektörünü ve $\lVert f \rVert$ değerini bulun.
3. $H_0^1$ üzerinde $\lVert \delta_{1/3} \rVert$ değerini ve $\lVert f \rVert = 1$ olan, $f(\frac13)$ değeri en büyük $f \in H_0^1$ fonksiyonunu bulun.
:::
