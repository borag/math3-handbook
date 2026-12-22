---
title: "Çözümler"
source: content/A7-commutative-algebra/06-nullstellensatz/solutions.md
source_hash: "9dd5e84f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nlst-opening
1. İki polinomun farkı $3$'tür. Demek ki $1 = \tfrac13 (x^2 + y^2 - 1) - \tfrac13 (x^2 + y^2 - 4)$ olur.
2. Bir ortak sıfırda $x = 2$ ve $y^2 = -3$ olur; bu, gerçek $y$ için olanaksızdır. Gerçek katsayılı bir sertifika yoktur, çünkü $(2, i\sqrt 3)$, $\mathbb{C}^2$ içinde bir ortak sıfırdır ve @eq:nlst-certificate orada bozulurdu.
3. Örneğin $\mathbb{Q}[x]$ içinde $(x^2 - 2)$ ve $\mathbb{F}_2[x]$ içinde $(x^2 + x + 1)$. İkinci polinomun $0$'da ve $1$'de değeri $1$'dir.
:::

::: answer chk:nlst-zariski
1. $y = x$ koymak, $\mathbb{Q}$ üzerindeki derecesi $2$ olan $\mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}(i)$'yi verir.
2. $k[x]_{(x)}$ içinde $x$'i tersinir yapmak $k(x)$ cismini verir. $k[x]_{(x)}$ bir afin cebir olsaydı $k(x) = k[x]_{(x)}[1/x]$ de öyle olurdu. Zariski lemması gereğince $k$'nin sonlu bir genişlemesi olurdu, ama $x$, $k$ üzerinde cebirsel değildir.
3. $P[1/f]$'nin bir cisim olduğunu göstermek için kullanılır. Tamlık bölgelerinin bir tam genişlemesinde @prop:intx-field, üstteki $K$ cisminden alttaki bir cisme götürür.
:::

::: answer chk:nlst-weak
1. İki denklemin çözümü $x = 2$, $y = 1$'dir. Demek ki bu, $(2, 1)$ noktasıdır.
2. İşaretler birbirinden bağımsız olmak üzere dört $(\pm\sqrt 2, \pm\sqrt 3)$ noktası.
3. $(y^2 + 1, x - y - 1)$. İki üreteç de iki noktada da sıfır olur. Bölüm halkası $\mathbb{R}[y]/(y^2 + 1) \cong \mathbb{C}$'dir, dolayısıyla ideal maksimaldir.
:::

::: answer chk:nlst-strong
1. $\mathbb{C}[x, y]$ bir tek türlü çarpanlama bölgesi olduğundan $\operatorname{rad}(x^2y^3) = (xy)$'dir. Güçlü Nullstellensatz gereğince bu, $I(V(J))$'dir.
2. $x^2 \in J$'dir. Demek ki özdeşlik $1 \in (J, 1 - tx)$ olduğunu gösterir ve @lem:nlst-rabinowitsch, $x \in \operatorname{rad}(J)$ verir. $t = 1/x$ koymak ve $x^2$ ile çarpmak $x^2 \in J$ verir. Üs, $x^2$'nin $t^2$ katsayısının $t$'ye göre derecesidir.
3. İndirgenemez bir $f$ bir asal ideal üretir ve bu ideal radikaldir. Demek ki $(f) = I(V(f)) = I(V(g)) = (g)$ olur. Bir tamlık bölgesinin aynı esas idealinin üreteçleri bir tersinir eleman çarpanı farkıyla aynıdır ve $k[x, y]$'nin tersinir elemanları sıfırdan farklı sabitlerdir.
:::

::: answer chk:nlst-normalization
1. Evet. $x^3 - y^2 = 0$ denklemi $x$'e göre moniktir, dolayısıyla $1, x, x^2$, $k[y]$ üzerinde bir tabandır.
2. Derecesi $3$ olan kısım $x^2y + xy^2$'dir ve $(c, 1)$'deki değeri $c^2 + c$'dir. Demek ki $c = 1$ işe yarar. $x \mapsto x + y$ yerine koyması $2y^3 + 3xy^2 + x^2y + 1$ verir ve $2$'ye böleriz.
3. Halka, $1, x$ tabanıyla $k[y]$ üzerinde sonludur ve $y$, $k$ üzerinde aşkındır. Demek ki $d = 1$'dir. Varyete $x = 0$ ve $x = 1$ doğrularından oluşur ve her $b$ üzerinde iki nokta, $(0, b)$ ve $(1, b)$, bulunur.
:::

::: answer chk:nlst-dimension
1. $xz - y^2$ polinomu indirgenemezdir, dolayısıyla @cor:nlst-polynomial-dimension gereğince boyut $2$'dir. $(xz - y^2) \subsetneq (x, y) \subsetneq (x, y, z)$ ideallerinin sınıfları, uzunluğu $2$ olan ve maksimal olan bir zincir oluşturur.
2. Tek bir noktadır. Boyutu $0$ olan bir tamlık bölgesi bir cisimdir ve $\mathbb{C}$ üzerinde cisim olan bir afin cebir $\mathbb{C}$'dir. Demek ki $I(X)$ bir maksimal idealdir.
3. @eq:nlst-height-dim gereğince $\dim A/\mathfrak{p} = 5 - 2 = 3$'tür ve $A/\mathfrak{p}$'nin her maksimal zincirinin uzunluğu $3$'tür.
:::

::: answer chk:nlst-jacobson
1. Evet, çünkü $\mathbb{Z}[1/6]$, $\mathbb{Z}$ üzerinde bir elemanla üretilir. $\mathbb{Z}_{(2)}[x]/(2x - 1) \cong \mathbb{Z}_{(2)}[1/2] = \mathbb{Q}$ halkası bir cisimdir. Onun $(0)$ maksimal idealinin $\mathbb{Z}_{(2)}$ içindeki ters görüntüsü $(0)$'dır ve bu maksimal değildir. Demek ki @prop:nlst-jacobson önermesinin 2. maddesi gereğince $\mathbb{Z}_{(2)}$ bir Jacobson halkası değildir.
2. Örneğin $(3, x^2 + 1)$ ve $(2, x^3 + x + 1)$. Polinomların dereceleri $2$ ve $3$'tür ve sırasıyla $3$ ve $2$ modülünde kökleri yoktur, dolayısıyla orada indirgenemezdirler.
3. $\mathfrak{p}$ bir asal olsun. $r \geq 1$ olmak üzere sonlu sayıda $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ maksimal idealinin kesişimidir. O zaman $\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{p}$, dolayısıyla bir $\mathfrak{m}_i \subseteq \mathfrak{p}$ ve $\mathfrak{p} = \mathfrak{m}_i$ olur.
:::

::: answer chk:nlst-effective
1. Derecesi en çok $6$ olan $\binom{8}{2} = 28$ tek terimli vardır. Demek ki $2 \cdot 28 = 56$ bilinmeyen vardır.
2. $1 = y^2 \cdot x^2 + (1 + xy)(1 - xy)$. Son çarpım $1 - x^2y^2$'dir.
3. Bir $1 = h_1f_1 + h_2f_2$ sertifikası alın ve $\deg g_1 < \deg f_2$ olmak üzere $h_1 = qf_2 + g_1$ bölmesini yapın. $g_2 = h_2 + qf_1$ ile $1 = g_1f_1 + g_2f_2$ elde ederiz. Şimdi $g_2f_2 = 1 - g_1f_1$'in derecesi $\deg f_1 + \deg f_2$'den küçüktür. Demek ki $\deg g_2 < \deg f_1$ olur.
:::

## Alıştırmalar

::: solution exr:nlst-real-curve
Gerçek $a$ ve $b$ için $a^2 + b^2 + 1 \geq 1$'dir, dolayısıyla gerçek sıfır yoktur. A4'ün @prop:pring-degree önermesi gereğince, derecesi $2$ olan bir polinomun sıfırdan farklı bir katının derecesi en az $2$'dir. Demek ki $1$ idealde değildir.

$\mathbb{R}[x]$ tek türlü çarpanlama bölgesi üzerinde $y$'nin bir polinomu olarak $y^2 + (x^2 + 1)$ moniktir. İndirgenebilir olsaydı, $y$'ye göre derecesi $1$ olan iki monik çarpanın çarpımı olurdu. O zaman bir $p \in \mathbb{R}[x]$ için $-(x^2 + 1) = p^2$ olurdu. Ama $p(0)^2 = -1$ olanaksızdır. Demek ki polinom indirgenemezdir ve bir tek türlü çarpanlama bölgesinde bir asal ideal üretir.
:::

::: solution exr:nlst-real-line
$\mathbb{R}[x]$ halkası, cisim olmayan bir esas ideal bölgesidir, dolayısıyla maksimal idealleri, $f$ monik ve indirgenemez olmak üzere $(f)$ idealleridir. Derecesi en az $1$ olan bir gerçek polinomun bir $\alpha$ karmaşık kökü vardır. $\alpha$ gerçek ise $f = x - \alpha$'dır. Değilse $f$, gerçek katsayılı olan $(x - \alpha)(x - \bar\alpha)$'ya bölünür, dolayısıyla $f$ ona eşittir. O hâlde öteki maksimal idealler, $b^2 < 4c$ olmak üzere $(x^2 + bx + c)$'dir. Böyle bir ideal, köklerinin $\bigl(-b \pm i\sqrt{4c - b^2}\bigr)/2$ çiftine karşılık gelir.
:::

::: solution exr:nlst-parabola
$f \in I(X)$ olsun. $y$'ye göre monik olan $y - x^2$ ile bölme, $f = q \cdot (y - x^2) + r(x)$ verir. Her $a \in k$ için $0 = f(a, a^2) = r(a)$ elde ederiz. Sıfırdan farklı bir polinomun sonlu sayıda kökü vardır ve $k$ sonsuzdur, dolayısıyla $r = 0$ olur. O hâlde $I(X) = (y - x^2)$'dir. $x \mapsto x$ ve $y \mapsto x^2$ olan $k[x, y] \to k[x]$ homomorfizması örtendir ve aynı bölme gereğince çekirdeği aynıdır. Demek ki $k[X] \cong k[x]$ olur.

$k = \mathbb{F}_2$ için, her $a$ için $r(a) = 0$ olmasından $r = 0$'a geçen adım bozulur. $x^2 + x$ polinomu $0$'da ve $1$'de sıfır olur. $I(X)$ içindedir ama $(y - x^2)$ içinde değildir.
:::

::: solution exr:nlst-residue-fields
1. $B = k[b_1, \dots, b_m]$ ise $b_i$'lerin sınıfları $B/\mathfrak{n}$'yi $k$ üzerinde üretir. Demek ki $B/\mathfrak{n}$ hem bir afin cebir hem bir cisimdir ve Zariski lemması onun $k$'nin sonlu bir genişlemesi olduğunu söyler. $k$ cebirsel kapalı ise genişlemenin derecesi $1$'dir.
2. $A/\varphi^{-1}(\mathfrak{n}) \to B/\mathfrak{n}$ dönüşümü birebirdir ve $k$ üzerinde doğrusaldır. Demek ki $D = A/\varphi^{-1}(\mathfrak{n})$, $k$ üzerindeki boyutu sonlu olan bir tamlık bölgesidir. $c \in D$ sıfırdan farklı olsun. $c$ ile çarpma, bir $D \to D$ doğrusal dönüşümüdür ve $D$ bir tamlık bölgesi olduğundan birebirdir. Demek ki örtendir ve bir $b \in D$ için $cb = 1$ olur. O hâlde $D$ bir cisimdir ve $\varphi^{-1}(\mathfrak{n})$ maksimaldir.
3. Ters görüntü, $\mathbb{R}[x]$'in bir maksimal idealini üreten $x^2 + 1$'i içerir. Demek ki ters görüntü $(x^2 + 1)$'dir. İki kalan sınıfı cismi de $\mathbb{C}$'ye izomorftur.
:::

::: solution exr:nlst-varieties
1. $J \subseteq \operatorname{rad}(J)$ olmasından $V(\operatorname{rad}(J)) \subseteq V(J)$ elde ederiz. $a \in V(J)$ olsun ve $f \in \operatorname{rad}(J)$, $f^N \in J$ olsun. O zaman $f(a)^N = 0$, dolayısıyla $f(a) = 0$ olur. Bu, eşitliği ispatlar. Aynı adım, $f^N \in I(X)$ olmasının $f \in I(X)$ olmasını gerektirdiğini gösterir, dolayısıyla $I(X)$ radikaldir.
2. $X = V(J)$ olsun. $J$'nin her elemanı $X$ üzerinde sıfır olur, dolayısıyla $J \subseteq I(X)$ ve $V(I(X)) \subseteq V(J) = X$ olur. $X \subseteq V(I(X))$ kapsaması tanım gereği geçerlidir. Demek ki $V(I(X)) = X$ olur. Bir $J$ radikal ideali için @thm:nlst-strong, $I(V(J)) = J$ verir.
3. Bir polinom ancak ve ancak $X$ üzerinde ve $Y$ üzerinde sıfır olursa $X \cup Y$ üzerinde sıfır olur. Bir nokta ancak ve ancak iki idealin de bir sıfırı ise $I(X) + I(Y)$'nin bir sıfırıdır. Demek ki $V(I(X) + I(Y)) = X \cap Y$ olur ve @thm:nlst-strong, $I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$ verir. Parabol ve doğru için $I(X) + I(Y) = (y - x^2, y) = (x^2, y)$'dir. Bu ideal $x$'i içermez. Kesişim, ideali $(x, y)$ olan orijindir.
4. $X \subseteq Y$ olsun. $Y$ üzerinde sıfır olan bir polinom $X$ üzerinde de sıfır olur, dolayısıyla $I(Y) \subseteq I(X)$ olur. $J \subseteq J'$ olsun. $J'$'nün bir sıfırı $J$'nin de bir sıfırıdır, dolayısıyla $V(J') \subseteq V(J)$ olur. Şimdi $X$ indirgenemez olsun. $X$ boş değildir, dolayısıyla $1 \notin I(X)$ olur. $fg \in I(X)$ ise $X$, $X \cap V(f)$ ile $X \cap V(g)$'nin birleşimidir. Bunlardan biri $X$'tir, dolayısıyla $f \in I(X)$ ya da $g \in I(X)$ olur. Tersine, $I(X)$ asal olsun. O zaman $X \neq \emptyset$ olur. $W_1$ ve $W_2$ varyeteleriyle $X = W_1 \cup W_2$ olduğunu varsayalım. 3. madde gereğince $I(W_1)\,I(W_2) \subseteq I(W_1) \cap I(W_2) = I(X)$ olur. Demek ki bir $i$ için $I(W_i) \subseteq I(X)$ olur. $W_i \subseteq X$ olduğundan iki ideal eşittir ve 2. madde gereğince $W_i = X$ olur. Son olarak @thm:nlst-weak, maksimal ideallerin $\mathfrak{m}_a$'lar olduğunu söyler ve $\mathfrak{m}_a = I(\{a\})$'dır.
:::

::: solution exr:nlst-radical
$x^2 \in J$ ve $y \in J$ olduğundan $(x, y) \subseteq \operatorname{rad}(J)$ olur. $(x, y)$ ideali maksimal, $\operatorname{rad}(J)$ ise hastır, dolayısıyla eşittirler. $J$'nin bir $(a, b)$ sıfırı için $a^2 = 0$ ve $b = 0$ olur, dolayısıyla bu sıfır orijindir. Son olarak $k[x, y]/J \cong k[x]/(x^2)$'nin tabanı $1, x$'tir.
:::

::: solution exr:nlst-hyperbola
1. $A$ içinde $y = u - x$'tir, dolayısıyla $x(u - x) = 1$ ve $x^2 - ux + 1 = 0$ olur. O hâlde $A = k[u][x]$, $k[u]$ üzerinde bir modül olarak $1$ ve $x$ tarafından üretilir. $A$'yı, $x$'in $k$ üzerinde aşkın olduğu $k[x, 1/x]$ ile özdeşleştiriyoruz. $u$, $k$ üzerinde cebirsel olsaydı $x$, $k(u)$ üzerinde, dolayısıyla $k$ üzerinde cebirsel olurdu; bu bir çelişkidir.
2. $A$, $k[x]$ üzerinde sonlu olsaydı $y = 1/x$, $k[x]$ üzerinde tam olurdu. $k[x]$ halkası @prop:intx-ufd-normal gereğince tam kapalıdır ve $1/x \notin k[x]$'tir.
3. $x^2 - ux + 1 = 0$ denkleminin diskriminantı $u^2 - 4$'tür. $u$ üzerinde ancak ve ancak $-2 < u < 2$ ise gerçek nokta yoktur. @prop:nlst-projection önermesinde cisim cebirsel kapalıdır. $\mathbb{C}$ üzerinde denklemin her $u$ için bir kökü vardır.
:::

::: solution exr:nlst-rationals
$\mathbb{Q} = \mathbb{Z}[a_1, \dots, a_n]$ olduğunu varsayalım ve $c$, $a_i$'lerin bir ortak paydası olsun. $\mathbb{Z}[a_1, \dots, a_n]$'nin her elemanı $m/c^N$ biçimindedir. $p$, $c$'yi bölmeyen bir asal olsun. $1/p = m/c^N$ ise $pm = c^N$, dolayısıyla $p$, $c$'yi böler; bu bir çelişkidir.

İkinci ispat daha kısadır. @prop:nlst-z-residue gereğince halka olarak sonlu üreteçli olan bir cisim sonludur, $\mathbb{Q}$ ise sonsuzdur.
:::

::: solution exr:nlst-plane-line
1. $k[x, y, z]$'nin $xy, xz \in \mathfrak{p}$ olan bir $\mathfrak{p}$ asalı ya $x$'i içerir ya da $y$ ile $z$'yi içerir. Demek ki $A$'nın her asalı, $(x)$'in ya da $(y, z)$'nin sınıfını içerir. Bu ikisi $A$'nın asallarıdır ve hiçbiri ötekini içermez. Maksimal bir zincir alt ucundan uzatılamaz, dolayısıyla bunlardan biriyle başlar.
2. $(x)$ ile başlayan maksimal zincirler, $A/(x) \cong k[y, z]$'nin maksimal zincirleridir. @thm:nlst-dimension gereğince uzunlukları $2$'dir. $(y, z)$ ile başlayanlar, $k[x]$'in, uzunluğu $1$ olan maksimal zincirleridir.
3. $(x, y - 1, z)$ ideali $(x)$'i içerir ama $y$'yi içermediğinden $(y, z)$'yi içermez. Onda biten bütün zincirler ya $(x)$ ile başlar ya da öyle başlayacak biçimde uzatılabilir. Yüksekliği, $k[y, z]$ içindeki yüksekliğidir ve bu $2$'dir. $(x - 1, y, z)$ ideali yalnızca $(y, z)$'yi içerir ve yüksekliği $1$'dir. $(x, y, z)$ ideali ikisini de içerir. Ona giden en uzun zincirlerin uzunluğu $2$'dir, dolayısıyla yüksekliği $2$'dir.
:::

::: solution exr:nlst-zariski
1. $K = k[a_1]$ bir cisim olsun. $a_1$, $k$ üzerinde aşkın olsaydı $k[a_1]$ bir polinom halkası olurdu ve bu bir cisim değildir. Demek ki $a_1$ cebirseldir ve $K$, $k$'nin sonlu bir genişlemesidir.
2. $K$ cismi $k(a_1)$'i içerir ve $K = k(a_1)[a_2, \dots, a_n]$'nin $k(a_1)$ üzerinde $n - 1$ üreteci vardır. Tümevarım gereğince $k(a_1)$'in sonlu bir genişlemesidir. $a_1$, $k$ üzerinde cebirsel ise $k(a_1)$, $k$ üzerinde sonludur ve kule yasası gereğince $K$ de öyledir.
3. 2\. madde gereğince $j \geq 2$ olan her $a_j$, $k[a_1]$'in kesirler cismi olan $k(a_1)$ üzerinde cebirseldir. @lem:intx-denominators gereğince, $f_j a_j$'nin $k[a_1]$ üzerinde tam olmasını sağlayan, sıfırdan farklı bir $f_j \in k[a_1]$ vardır. $f = f_2 \cdots f_n$ olsun. Bir $z \in K$ elemanı, $a_2, \dots, a_n$'nin $k[a_1]$ katsayılı bir polinomudur. $N$, onun $a_2, \dots, a_n$'ye göre toplam derecesi olsun. O zaman $f^N z$, $fa_2, \dots, fa_n$'nin $k[a_1]$ katsayılı bir polinomudur. Demek ki $k[a_1]$ üzerinde tamdır.
4. $1 + a_1f$'nin indirgenemez bir $g$ çarpanı $f$'yi bölmez. 3. madde gereğince bir $f^N/g$, $k[a_1]$ üzerinde tamdır. $k(a_1)$ içindedir ve $k[a_1]$ tam kapalıdır, dolayısıyla $f^N/g \in k[a_1]$ olur. O hâlde $g$, $f^N$'yi böler ve $g$ asal olduğundan $f$'yi böler; bu bir çelişkidir. Demek ki $a_1$, $k$ üzerinde cebirseldir ve 2. madde ispatı bitirir.
:::

::: solution exr:nlst-strong
1. Bir $(a, c)$ ortak sıfırı için $a \in V(J)$, dolayısıyla $f(a) = 0$ olurdu. O zaman $1 - tf$'nin $(a, c)$'deki değeri $1 - cf(a) = 1$'dir; bu bir çelişkidir.
2. Zayıf biçim gereğince $g_i, h \in P[t]$ olmak üzere $1 = \sum_i g_if_i + h\,(1 - tf)$ olur. $k(x_1, \dots, x_n)$ cisminin her $u$ elemanı için, $P$'yi sabit bırakan ve $t$'yi $u$'ya gönderen bir $P[t] \to k(x_1, \dots, x_n)$ homomorfizması vardır. $f \neq 0$ olduğundan var olan $u = 1/f$'yi alırız. Bu, $1 = \sum_i g_i(x_1, \dots, x_n, 1/f)f_i$ verir. $N$, her $g_i$'nin $t$'ye göre derecesinden küçük olmamak üzere $f^N$ ile çarpın. Sonuç, $P$ içinde $f^N \in J$ olduğunu gösteren bir özdeşliktir.
3. $J$'nin bir sıfırında, $xy = 0$ gereğince koordinatlardan biri $0$'dır, sonra $x^2 + y^2 = 0$ gereğince öteki de $0$'dır. Demek ki $V(J)$ orijindir ve $x + y$ orada sıfır olur. $f^2 = (x^2 + y^2) + 2xy$ olduğundan bir sertifika şudur:
$$ 1 = t^2 \cdot (x^2 + y^2) + 2t^2 \cdot xy + (1 + tf)(1 - tf) . $$
$t = 1/f$ yerine koyması ve $f^2$ ile çarpma, $f^2 = (x^2 + y^2) + 2xy \in J$ verir. $1$ üssü yetmez, çünkü $J$'nin sıfırdan farklı bir elemanının derecesi en az $2$'dir.
:::

::: solution exr:nlst-normalization
1. $n = 1$ için sıfırdan farklı bir polinomun sonlu sayıda kökü vardır ve $k$ sonsuzdur. $n \geq 2$ için $g_i \in k[x_1, \dots, x_{n-1}]$ olmak üzere $g = \sum_i g_i x_n^i$ yazın. Bir $g_i$ sıfır değildir, dolayısıyla tümevarım gereğince bir $c' \in k^{n-1}$ için $g_i(c') \neq 0$ olur. O zaman $g(c', x_n)$, tek değişkenli, sıfırdan farklı bir polinomdur ve bir $c_n$'de sıfırdan farklı bir değeri vardır. $\mathbb{F}_q$ üzerinde $x^q - x$ polinomu her noktada sıfır olur.
2. $e$, $f$'nin toplam derecesi ve $f_e$, $f$'nin derecesi $e$ olan kısmı olsun. $A \neq 0$ olduğundan $e \geq 1$'dir. 1. madde gereğince $f_e(c, 1) \neq 0$ olan bir $c \in k$ vardır. $b = a_1 - ca_2$ koyun. O zaman $0 = f(b + ca_2, a_2)$, $a_2$'nin $k[b]$ üzerinde derecesi $e$ olan bir polinomudur ve baş katsayısı $f_e(c, 1)$ sabitidir. Demek ki $A = k[b][a_2]$, $k[b]$ üzerinde sonludur. $b$, $k$ üzerinde aşkın ise $d = 1$ ve $y_1 = b$'dir. $b$, $k$ üzerinde cebirsel ise $k[b]$, $k$ üzerinde sonludur ve $A$ da öyledir. O zaman $d = 0$'dır.
3. $u = x - z$ ve $v = y - z$ koyun. Bağıntı $(u + z)(v + z)z = 1$ olur, yani
$$ z^3 + (u + v)z^2 + uvz - 1 = 0 . $$
Demek ki $A \cong \mathbb{Q}[u, v][z]/(z^3 + (u + v)z^2 + uvz - 1)$'dir. Polinom $z$'ye göre moniktir, dolayısıyla $A$'nın $\mathbb{Q}[u, v]$ üzerindeki tabanı $1, z, z^2$'dir. Özel olarak $u$ ve $v$ cebirsel bağımsızdır ve $\mathbb{Q}[u, v]$ bir normalleştirmedir.
:::

::: solution exr:nlst-z-residue
1. Karakteristik $p$'de $L$ cismi $\mathbb{F}_p$'yi içerir ve $L = \mathbb{F}_p[a_1, \dots, a_n]$'dir. Zariski lemması gereğince $\mathbb{F}_p$'nin sonlu bir genişlemesidir, dolayısıyla sonlu sayıda elemanı vardır.
2. Karakteristik $0$'da $L$ cismi $\mathbb{Q}$'yu içerir ve $L = \mathbb{Q}[a_1, \dots, a_n]$, Zariski lemması gereğince $\mathbb{Q}$'nun sonlu bir genişlemesidir. @lem:intx-denominators gereğince, $c_ia_i$'nin $\mathbb{Z}$ üzerinde tam olmasını sağlayan sıfırdan farklı $c_i$ tam sayıları vardır. $c = c_1 \cdots c_n$ olsun. O zaman her $a_i$, $\mathbb{Z}[1/c]$ üzerinde tamdır ve @prop:intx-tower gereğince $L$ de öyledir.
3. @prop:intx-field gereğince $\mathbb{Z}[1/c]$ halkası bir cisimdir. Ama @exr:nlst-rationals alıştırmasındaki birinci ispat gereğince, $c$'yi bölmeyen bir $p$ asalının onda tersi yoktur. Demek ki $L$'nin karakteristiği pozitif bir $p$'dir ve $L$ sonludur. $\mathbb{Z}[x_1, \dots, x_n]$'nin bir $\mathfrak{n}$ maksimal ideali için bu, $L = \mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$'ye uygulanır. $\mathbb{Z} \to L$'nin çekirdeği $\mathfrak{n} \cap \mathbb{Z} = (p)$'dir.
:::

::: solution exr:nlst-degree-three
1. Bir ortak sıfırda $x^d = 0$, $x = 0$ verir. O zaman $f_2 = 0$, $y^d = 0$ verir, dolayısıyla $y = 0$'dır. Ama o zaman $f_3 = 1$ olur.
2. $z = 1/t$ koyun. $f_3 = 0$'dan $y = t^{d-1}$ elde ederiz. $f_2 = 0$'dan $x = y^d t^{d-1} = t^{d(d-1) + (d-1)} = t^{d^2-1}$ elde ederiz. Demek ki $a = d^2 - 1$ ve $b = d - 1$'dir.
3. Yerine koyma, sertifikayı şuna dönüştürür:
$$ 1 = g_1(t^{d^2-1}, t^{d-1}, 1/t) \cdot t^{d(d^2-1)} . $$
Demek ki $t^{-(d^3-d)}$ birinci çarpanda geçer. Bir $x^\alpha y^\beta z^\gamma$ tek terimlisi $t^{(d^2-1)\alpha + (d-1)\beta - \gamma}$ olur. O hâlde $g_1$'in bir tek terimlisi için $\gamma \geq d^3 - d$'dir ve $\deg g_1 \geq d^3 - d$ olur. Demek ki $\deg(g_1f_1) \geq d^3$ olur. $d \geq 3$ için bu, @eq:nlst-kollar içindeki $\max(3, d)^3$ sınırıdır, dolayısıyla o sınır $n = 3$ için iyileştirilemez. $d = 2$ için örnek $8$ derecesini gerektirir, sınır ise $27$'dir.
:::

::: solution exr:nlst-hilbert
1. $J$ has olduğundan sıfırdan farklı bir $f \in J$ sabit değildir. $k$ cismi sonsuzdur, dolayısıyla @lem:nlst-monic lemmasının 1. maddesi doğrusal bir değişken değiştirme verir; bundan sonra $f$, $c \neq 0$ ve $f$'nin toplam derecesi $e \geq 1$ olmak üzere, $c\,x_n^e + \dots$ biçimindedir. Bu değiştirme $P$'nin bir otomorfizmasıdır. İdeallerin sıfırlarını $k^n$'nin tersinir bir doğrusal dönüşümüyle taşır, dolayısıyla önermeyi değiştirilmiş ideal için ispatlayabiliriz. $g = f/c$ koyun. $J'$ ideali $1$'i içermez, dolayısıyla hastır. Varsayım gereğince bir $a'$ sıfırı vardır. $n = 1$ için $P' = k$ ve $J' = (0)$'dır ve $k^0$ tek bir noktadır.
2. Sylvester matrisinin ilk $e$ satırı $x_n^{e-1}f, \dots, x_nf, f$'nin, son $s$ satırı ise $x_n^{s-1}g, \dots, g$'nin katsayılarını tutar. Sütunlar $x_n^{s+e-1}, \dots, x_n, 1$ kuvvetlerine aittir. Her sütunu kendi $x_n$ kuvvetiyle çarpın ve hepsini son sütuna ekleyin. Bu, determinantı değiştirmez ve son sütunun elemanları $x_n^{e-1}f, \dots, f, x_n^{s-1}g, \dots, g$ olur. Bu sütuna göre açın. Demek ki $R$, $f$ ile $g$'nin $P$ katsayılı bir bileşimidir ve $R \in J$ olur. Matrisin elemanları başlangıçta $P'$ içindeydi, dolayısıyla $R \in J \cap P' = J'$ olur.
3. O zaman $f_0(a') = 1$'dir ve $i \geq 1$ için $f_i(a') = 0$'dır. $I_e$, $e$ boyutlu birim matris olsun. $a'$'de matris şudur:
$$ \begin{pmatrix} 0 & I_e \\ T & U \end{pmatrix} , $$
burada $T$'nin boyutu $s$'dir. $g$ monik olduğundan $T$ matrisi, köşegeninde birler bulunan bir üst üçgensel matristir. Demek ki $R(a') = \pm 1$ olur. Ama $R \in J'$'dür ve $a'$, $J'$'nün bir sıfırıdır, dolayısıyla $R(a') = 0$ olur; bu bir çelişkidir.
4. $i < n$ için $x_i \mapsto a'_i$ yerine koyması, $P$'den $k[x_n]$ üzerine bir homomorfizmadır. Demek ki $f \in J$ olmak üzere $f(a', x_n)$ polinomları $k[x_n]$'nin bir idealini oluşturur. Her $f \in J$ bir $s \geq 1$ ile yazılabilir, dolayısıyla 3. madde gereğince bu ideal $1$'i içermez. Bu, bir $(h)$ esas idealidir ve $g(a', x_n)$ monik olduğundan $h \neq 0$'dır. Demek ki $h$ sabit değildir ve bir $b \in k$ kökü vardır. O zaman bütün $f \in J$ için $f(a', b) = 0$ olur ve $(a', b)$, $J$'nin bir sıfırıdır. $J = (0)$ için her nokta bir sıfırdır, dolayısıyla bu, tümevarımı tamamlar.
:::

::: solution exr:nlst-uncountable
1. $x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ tek terimlilerinin sınıfları $K$'yi gerer ve tek terimliler sayılabilir çokluktadır.
2. $t \notin k$ olduğundan her $t - c$, $K$ cisminde sıfırdan farklıdır. $c_j$'ler birbirinden farklı ve $\lambda_1 \neq 0$ olmak üzere $\sum_{j=1}^r \lambda_j/(t - c_j) = 0$ olduğunu varsayalım. $\prod_j (t - c_j)$ ile çarpın. O zaman şu polinom için $p(t) = 0$ olur:
$$ p(z) = \sum_{j=1}^r \lambda_j \prod_{i \neq j} (z - c_i) \in k[z] . $$
$p(c_1) = \lambda_1 \prod_{i \neq 1}(c_1 - c_i) \neq 0$'dır, dolayısıyla $p \neq 0$ olur. O hâlde $t$, $k$ üzerinde cebirseldir. $k$ cebirsel kapalı olduğundan $t \in k$ olur; bu bir çelişkidir.
3. $v_1, v_2, \dots$, $K$'yi gersin. Her $1/(t - c)$ elemanı, bir $N$ için $v_1, \dots, v_N$'nin germesindedir. Sabit tutulan bir $N$ için bu germe, doğrusal bağımsız olduklarından, bu elemanların en çok $N$ tanesini içerir. Demek ki bunlar yalnızca sayılabilir çokluktadır, $k$ ise sayılamazdır. O hâlde böyle bir $t$ yoktur ve $K = k$'dir. Demek ki $P$'nin her $\mathfrak{m}$ maksimal ideali için $x_i - a_i \in \mathfrak{m}$ olan $a_i \in k$ vardır ve metindeki gibi $\mathfrak{m} = \mathfrak{m}_a$ olur.
4. $\mathbb{Q}$'nun cebirsel kapanışı sayılabilirdir. Demek ki 2. maddedeki aile sayılabilirdir ve 3. madde bir çelişki vermez.
:::

::: solution exr:nlst-compute
$h = y^2$ için $N = 0$ ile hiçbir şey yoktur. $N = 1$ ile program $u = 1$ ve $v = -x - 1$ yazar. Gerçekten de
$$ (x^2 + y^2 - 1) - (x + 1)(x - 1) = y^2 . $$
$h = y$ için $N \leq 4$ ile hiçbir şey bulmaz. Bu, daha büyük $N$ hakkında hiçbir şey ispatlamaz. Bir ispat için $x = 1$ koyun. Bu, $f$'yi $y^2$'ye, $g$'yi $0$'a gönderir, dolayısıyla $(f, g)$'nin her elemanı $y^2$'nin bir katına dönüşür. $y$ polinomu $y$ olarak kalır ve bu, böyle bir kat değildir.

Demek ki $(f, g) = (x - 1, y^2)$'dir. Biricik ortak sıfır $(1, 0)$'dır. Radikal, bir maksimal ideal üreten $x - 1$ ile $y$'yi içerir, dolayısıyla $\operatorname{rad}(f, g) = (x - 1, y)$'dir.
:::

::: solution exr:nlst-lean
Varsayım, $f$'nin, $J$'nin sıfır kümesi üzerinde sıfır olan polinomların idealinde olduğunu söyler. Kütüphanedeki teorem bu ideali $J$'nin radikali olarak yeniden yazar ve radikalde üyelik, $f$'nin bir kuvvetinin $J$ içinde olması demektir.

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  have h : f ∈ vanishingIdeal k (zeroLocus k J) := fun a ha => hf a ha
  rw [vanishingIdeal_zeroLocus_eq_radical (K := k) J] at h
  exact h
```
:::
