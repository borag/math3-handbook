---
title: "Tümlenmiş alt uzaylar"
source: content/N7-functional-analysis/05-baire-at-work/06-omap-complemented.md
source_hash: "b3c7c598"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, sınırlı bir izdüşümün görüntü kümesinin tümlenmiş bir alt uzay olduğunu gösterdi (@def:bsp-complemented) ve karşıtının da ispatlanacağı sözünü verdi. Onu kapalı grafik teoremi ispatlar.

::: theorem thm:omap-complemented (Tümlenmiş alt uzaylar ve izdüşümler)
$X$ bir Banach uzayı olsun.

1. $P \colon X \to X$, $P^2 = P$ olan doğrusal bir dönüşüm olsun. $P$'nin görüntü kümesi ve çekirdeği kapalı ise $P$ sınırlıdır.
2. $X$'in kapalı bir $M$ alt uzayı, ancak ve ancak sınırlı bir izdüşümün görüntü kümesi ise tümlenmiştir.
:::

::: proof
1. $M$, $P$'nin görüntü kümesi ve $N$, $P$'nin çekirdeği olsun. Her $x$, $P x \in M$ ve $x - P x \in N$ olmak üzere $P x + (x - P x)$'tir. $x_k \to x$ ve $P x_k \to y$ olsun. O zaman $M$ kapalı olduğundan $y \in M$ olur; $N$ kapalı olduğundan $x_k - P x_k \to x - y$ limiti $N$ içindedir. Demek ki $P x = P y + P(x - y) = y$ olur. $P$'nin grafiği kapalıdır ve @thm:omap-closed-graph, $P$'nin sınırlı olduğunu gösterir.
2. Bölüm 1, sınırlı bir izdüşümün görüntü kümesinin tümlenmiş olduğunu ispatladı. Tersine, $N$ kapalı ve $M \cap N = \{0\}$ olmak üzere $X = M + N$ olsun. Her $x$ tek bir biçimde $m + n$'dir ve $P(m + n) = m$, görüntü kümesi $M$ ve çekirdeği $N$ olan doğrusal bir izdüşümdür. 1\. madde gereğince sınırlıdır.
:::

::: lean thm:omap-complemented
:::

1\. madde, çekirdeğin kapalı olmasını gerektirir. $X$ sonsuz boyutlu bir Banach uzayı, $\varphi$, @exr:bop-unbounded-functional alıştırmasındaki gibi, $X$ üzerinde sınırsız bir doğrusal fonksiyonel olsun ve $\varphi(x_0) = 1$ olan bir $x_0$ seçin. O zaman $P x = \varphi(x) x_0$ için $P^2 x = \varphi(x) \varphi(x_0) x_0 = P x$ olur ve görüntü kümesi, $x_0$'dan geçen kapalı doğrudur. Çekirdeği $\varphi$'nin çekirdeğidir ve kapalı değildir. $\lVert P x \rVert = |\varphi(x)| \, \lVert x_0 \rVert$ olduğundan $P$ sınırlı değildir.

İzdüşümün normu, $M$ ile $N$ arasındaki açıya bağlıdır. $M$, Öklid normlu $\mathbb{R}^2$'nin birinci ekseni ve $N$, onunla $30^\circ$ açı yapan doğru olsun. $N$ boyunca $M$ üzerine izdüşüm $P(x, y) = (x - \sqrt{3} \, y, 0)$'dır. Cauchy-Schwarz eşitsizliği gereğince $|x - \sqrt3 \, y| \le 2 \lVert (x, y) \rVert$ olur ve $v = (\frac12, -\frac{\sqrt3}{2})$ noktasında eşitlik sağlanır. Demek ki @fig:omap-projection içindeki resmin gösterdiği gibi $\lVert P \rVert = 2$'dir. Daha küçük bir açı daha büyük bir norm verir ve açı $0$'a inerken norm sınırsız büyür.

::: figure fig:omap-projection {fig=n7-omap-projection width=0.55}
$\mathbb{R}^2$'nin, $30^\circ$ açı yapan $N$ doğrusu boyunca $M$ doğrusu üzerine $P$ izdüşümü. $v$ birim vektörü $P v = (2, 0)$'a gider, dolayısıyla $\lVert P \rVert = 2$'dir.
:::

Bir Banach uzayında bir örnek için, $M$ ve $N$, $C[-1, 1]$ içindeki çift ve tek fonksiyonlar olsun. İkisi de kapalıdır, $M \cap N = \{0\}$ ve $f(x) = \frac12 \big( f(x) + f(-x) \big) + \frac12 \big( f(x) - f(-x) \big)$ olur. $\frac12 |f(x) + f(-x)| \le \lVert f \rVert_\infty$ olduğundan ve $f = 1$ için eşitlik sağlandığından, $N$ boyunca $M$ üzerine izdüşümün normu $1$'dir.

Bir Hilbert uzayında her kapalı $M$ alt uzayı, @prop:hilb-projection-operator önermesindeki $P_M$ ortogonal izdüşümüyle tümlenmiştir; tümleyeni $M^\perp$'dir ve $\lVert P_M \rVert = 1$'dir. Tersine, bir Hilbert uzayı üzerinde $\lVert P \rVert \le 1$ olan bir $P$ izdüşümü ortogonaldir. $m$ görüntü kümesinde ve $n$ çekirdeğinde olsun. Her gerçek $t$ için $P(m + t n) = m$, dolayısıyla şu geçerlidir:
$$ \lVert m \rVert^2 \le \lVert m + t n \rVert^2 = \lVert m \rVert^2 + 2 t \langle m, n \rangle + t^2 \lVert n \rVert^2 . $$
$t$'ye göre ikinci dereceden olan bu ifade en küçük değerini $t = 0$'da alır, dolayısıyla $0$'daki $2 \langle m, n \rangle$ türevi $0$'dır.

Bir Banach uzayında sonlu boyutlu her alt uzay tümlenmiştir (@prop:hahn-finite-complemented), sonlu koboyutlu her kapalı alt uzay da öyledir (@prop:bsp-finite-codim). Bölüm 1, $c$'yi $c_0$ üzerine izdüşürdü. Daha büyük olan $\ell^\infty$ uzayında $c_0$ üzerine hiçbir izdüşüm sınırlı değildir. Phillips bunu 1940'ta ispatladı: $c_0$, $\ell^\infty$ içinde tümlenmiş değildir [@phillips1940]. [@albiackalton2016, Bölüm 2]'nin verdiği ispatı atlıyoruz.

## Bütün tümleyenler izomorftur

Kapalı bir alt uzayın birçok kapalı tümleyeni olabilir, ama sınırlı ters teoremi hepsinin izomorf olduğunu gösterir. $M$ ve $N$ kapalı ve $M \cap N = \{0\}$ olmak üzere $X = M + N$ olsun. $N$'den $X / M$ bölüm uzayına $J n = [n]$ dönüşümü doğrusal ve sınırlıdır ve $\lVert [n] \rVert \le \lVert n \rVert$ olur. $[n] = 0$, $n \in M \cap N$ demek olduğundan birebirdir. $[m + n] = [n]$ olduğundan örtendir. $N$ ve $X / M$'nin ikisi de Banach uzayıdır (@thm:bsp-quotient-banach), dolayısıyla $J$, @thm:omap-bounded-inverse gereğince bir izomorfizmadır. Demek ki $M$'nin her kapalı tümleyeni $X / M$'ye izomorftur. @fig:omap-projection içindeki örnekte $[n]$'nin normu, $n$'nin $M$'ye uzaklığıdır ve $\lVert J^{-1} \rVert = 2$, yani $P$'nin normudur.

::: check chk:omap-complemented
1. $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^2$ içinde, $y = 2 x$ doğrusu boyunca birinci eksen üzerine izdüşümün normunu bulun.
2. $P$ sınırlı bir izdüşüm olsun. $I - P$'nin, görüntü kümesi $P$'nin çekirdeği olan sınırlı bir izdüşüm olduğunu gösterin.
3. @thm:omap-complemented teoreminin 1. maddesinin ispatı, $X$'in tam olduğunu nerede kullanır?
:::
