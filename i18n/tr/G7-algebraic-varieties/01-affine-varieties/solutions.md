---
title: "Çözümler"
source: content/G7-algebraic-varieties/01-affine-varieties/solutions.md
source_hash: "189f17fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:avar-opening
1. $(8, -24)$ için değer $t = b/a = -3$'tür ve gerçekten $t^2 - 1 = 8$ ve $t^3 - t = -24$'tür. $(-1, 0)$ için $t = 0$'dır.
2. @prop:avar-node-ring önermesinin 3. maddesi gereğince yalnızca üsleri tek sayı olan $t\,w(t^2)$ kısmı önemlidir. Dört polinom için $w$ sırasıyla $z$, $z - 1$, $0$ ve $z^2 - z$'dir ve $w(1) = 1, 0, 0, 0$'dır. Demek ki $t^3 \notin R$'dir ve öteki üçü $R$'dedir.
3. $y = tx$ doğrusu $C$'yi orijinde ve $\varphi(t)$'de keser. $\varphi(t)$ noktası ancak ve ancak $t = \pm 1$ için orijindir. Demek ki $y = x$ ve $y = -x$ doğruları $C$'yi yalnızca orijinde keser. Düşey $x = 0$ doğrusu da öyledir, çünkü orada $y^2 = 0$'dır.
:::

::: answer chk:avar-topology
1. Bütün $(0, 1/n)$ noktalarında sıfır olan bir $f(x, y)$ polinomu, sonsuz sayıda kökü olan bir $f(0, y)$ verir. Demek ki $f(0, y) = 0$'dır ve $f$, $x = 0$ doğrusu üzerinde sıfır olur. Kapanış bu doğrudur.
2. $f \in k[x, y]$ olsun. $X$ üzerindeki değerleri $f(a, a^2)$'dir. Bu, $a$'nın bir polinomudur, dolayısıyla ya $0$'dır ya da sonlu sayıda kökü vardır. Demek ki kapalı alt kümeler $X$ ve sonlu alt kümelerdir. Noktalar kapalı olduğundan her sonlu alt küme kapalıdır.
3. Kapalı $V(xy)$ kümesinin tümleyenidir, dolayısıyla açıktır. Boş değildir ve $\mathbb{A}^2$ indirgenemezdir, dolayısıyla @prop:avar-dense gereğince yoğundur.
:::

::: answer chk:avar-dictionary
1. $\mathfrak{m}_p$ ideali $x - 1$ ve $y - 1$'in sınıfları tarafından üretilir. $k[X]$'te $y = x^2$'dir, dolayısıyla $y - 1 = (x - 1)(x + 1)$'dir. O hâlde $\mathfrak{m}_p = (x - 1)$'dir.
2. Hayır. $x^2 + y^2 = (x + iy)(x - iy)$'dir ve çarpanların hiçbiri idealde değildir, çünkü idealin sıfırdan farklı bir elemanının derecesi en az $2$'dir. Varyete, $x = iy$ ve $x = -iy$ doğrularının birleşimidir, dolayısıyla indirgenebilirdir.
3. Kümeler $\{0, 1\}$, bütün doğru ve boş kümedir. $(x^3 - x^2)$ ideali radikal değildir, çünkü radikali $(x^2 - x)$'tir. $(0)$ ve $(1)$ idealleri radikaldir.
:::

::: answer chk:avar-components
1. Polinom $x^2y^2(y - 1)$'dir. Bileşenler $x = 0$, $y = 0$ ve $y = 1$ doğruları, ideal ise $(xy(y - 1))$'dir.
2. Denklemler $x(y - 1) = 0$ ve $y(y - 1) = 0$'dır. $y = 1$ için ikisi de geçerlidir. $y \neq 1$ için $x = 0$ ve $y = 0$ verirler. Demek ki bileşenler $y = 1$ doğrusu ve $(0, 0)$ noktasıdır.
3. $f$ ve $g$ polinomlarının sabitler dışında ortak çarpanı yoktur, dolayısıyla @prop:avar-plane-closed gereğince kesişim sonludur. Nokta sayısı herhangi bir sonlu sayı olabilir; örneğin $f = y$ ve farklı $a_i$'lerle $g = y - (x - a_1) \cdots (x - a_r)$ için. Boş da olabilir.
:::

::: answer chk:avar-maps
1. $\varphi$'nin koordinatları $x$ ve $y$'nin geri çekmeleridir, dolayısıyla $\varphi(t) = (t + 1, t^2)$'dir. $t = x - 1$ ile denklem $y = (x - 1)^2$ olur. Bu denklemi sağlayan her nokta, $t = x - 1$ için, görüntüdedir.
2. Ters dönüşüm $(x, y) \mapsto (x, y - x^2)$'dir ve koordinatları polinomdur.
3. $\varphi^*(y - x^2) = (a + b)^2 - (a + b)^2 = 0$'dır. $g \in k[x, y]$'yi $y - x^2$'ye bölerek $g = h \cdot (y - x^2) + r(x)$ elde edin. O zaman $\varphi^*g = r(a + b)$'dir ve bu yalnızca $r = 0$ için $0$'dır. Demek ki çekirdek $(y - x^2)$, görüntünün kapanışı $V(y - x^2)$ parabolüdür. $a + b$ her değeri aldığından görüntü parabolün tamamıdır.
:::

::: answer chk:avar-products
1. Halka $k[x, y, z]/(xy)$'dir. $V(xy)$'nin bileşenleri iki eksendir, dolayısıyla çarpımın bileşenleri $\mathbb{A}^3$'teki $x = 0$ ve $y = 0$ düzlemleridir.
2. Evet. Tümleyen, $(X \setminus Z) \times Y$ ile $X \times (Y \setminus W)$'nin birleşimidir ve ikisi de çarpım topolojisinde açıktır.
3. $(x^2 - y^3)$ ve $(z^2 - w^3)$ idealleri asaldır, dolayısıyla iki halka, $k$ üzerinde tamlık bölgesi olan sonlu üreteçli cebirlerdir. @cor:avar-tensor-domain gereğince tensör çarpımları bir tamlık bölgesidir.
:::

::: answer chk:avar-principal
1. $D(x)$, $a \neq 0$ olan $(a, 0)$ noktalarının kümesidir. Kapanışı $y = 0$ doğrusudur. $k[X]_x$ içinde $xy = 0$ bağıntısı $y = 0$ verir, dolayısıyla $k[X]_x \cong k[x, x^{-1}]$'dir.
2. $f$ tersinir bir elemansa $f(p)f^{-1}(p) = 1$, dolayısıyla her $p$ için $f(p) \neq 0$'dır. Tersine, $D(f) = X$ olsun. O zaman $V(f) = \emptyset$, dolayısıyla @thm:avar-dictionary gereğince $\operatorname{rad}((f)) = k[X]$'tir. Demek ki $1 \in (f)$'dir ve $f$ tersinir bir elemandır.
3. $ad - bc = 1$ için $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$'nin tersi $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$'dır. Demek ki dönüşüm $(a, b, c, d) \mapsto (d, -b, -c, a)$'dır.
:::

::: answer chk:avar-computing
1. $s$, $s^2 = x$ olan bir eleman olsun. $t^2 - x$'in kökleri $s$ ve $-s$'dir. Çarpım formülü $(s^3 - y)(-s^3 - y) = y^2 - s^6 = y^2 - x^3$ verir.
2. $0$, $1$ ve $2$'de sıfır olan bir polinom $x(x - 1)(x - 2) = x^3 - x$'e bölünür. Demek ki ideal $(x^3 - x)$'tir.
3. $\mathbb{R}$ üzerinde sıfır kümesi orijindir ve bu indirgenemezdir. $\mathbb{C}$ üzerinde $y = ix$ ve $y = -ix$ doğrularının birleşimidir ve bileşenler bunlardır.
:::

## Alıştırmalar

::: solution exr:avar-plane-line
Bir $(a, b, c)$ noktası ancak ve ancak $a = 0$ ya da $b = c = 0$ ise kümededir. Demek ki küme, $V(x)$ düzlemi ile $V(y, z)$ doğrusunun birleşimidir. İkisi de afin uzaylara izomorftur, dolayısıyla indirgenemezdir ve hiçbiri ötekini içermez. Bileşenler bunlardır. İdealler $(x)$ ve $(y, z)$'dir: ikisi de asaldır ve Nullstellensatz gereğince sıfır kümelerinin idealleridir. Tek ortak nokta orijindir.

$(xy, xz)$ ideali her iki idealin de içindedir. $f \in (x) \cap (y, z)$ olsun ve $f = xg$ yazın. $(y, z)$ ideali asaldır ve $x$'i içermez, dolayısıyla $g \in (y, z)$'dir. O hâlde $f \in x(y, z) = (xy, xz)$'dir.
:::

::: solution exr:avar-two-points
İki polinom da iki noktada sıfır olur. Tersine, $f(0, 0) = f(1, 1) = 0$ olsun. $x - y$ modülünde $y$'nin yerine $x$ koyabiliriz, dolayısıyla $h(x) = f(x, x)$ olmak üzere $f = (x - y)g + h(x)$'tir. O zaman $h(0) = h(1) = 0$'dır. $k$'de $0 \neq 1$ olduğundan $x(x - 1)$ polinomu $h$'yi böler. Demek ki $f \in (x - y, x^2 - x)$'tir.

$k[X] \to k \times k$, $f \mapsto (f(0, 0), f(1, 1))$ dönüşümü $k$-cebirlerinin birebir bir homomorfizmasıdır. $x \mapsto (0, 1)$ ve $1 - x \mapsto (1, 0)$ olduğundan örtendir. Demek ki $k[X] \cong k \times k$'dir.
:::

::: solution exr:avar-integers-closure
$\mathbb{Z}$ kümesi sonsuzdur, $\mathbb{A}^1$'in kapalı alt kümeleri ise sonlu kümeler ve doğrudur. Demek ki kapanış $\mathbb{A}^1$'dir.

Her $n \in \mathbb{Z}$ için $f(n, n^2) = 0$ olsun. O zaman $f(t, t^2)$, $t$'nin sonsuz sayıda kökü olan bir polinomudur, dolayısıyla $0$'dır ve $f$, $V(y - x^2)$ parabolü üzerinde sıfır olur. Parabol kapalıdır ve kümeyi içerir. Demek ki kapanış odur.

Üçüncü kümenin kapanışı düzlemdir. Her $n \in \mathbb{N}$ için $f(n, 2^n) = 0$ olsun ve $f \neq 0$ olduğunu varsayalım. $f_d \neq 0$ olmak üzere $f = \sum_{i=0}^{d} f_i(x)y^i$ yazın. $d = 0$ için $f_0$ polinomunun sonsuz sayıda kökü vardır; bu yanlıştır. $d \geq 1$ için $2^{dn}$'ye bölün:
$$ f_d(n) = -\sum_{i=0}^{d-1} f_i(n)\,2^{-(d - i)n} . $$
$n \to \infty$ için sağ taraf $0$'a yakınsar, çünkü $2^{-n}$, $n$'nin her kuvvetinin büyümesinden daha hızlı $0$'a yakınsar. Sol taraf, sıfırdan farklı bir polinomun $n$'deki değeridir, dolayısıyla bütün büyük $n$'ler için mutlak değeri bir $c > 0$ sabitinden küçük değildir. Bu bir çelişkidir. Demek ki küme üzerinde yalnızca $f = 0$ sıfır olur.
:::

::: solution exr:avar-pullback-sum
1. $\varphi^*(x + y) = t^2 + t^3$ ve $\varphi^*(xy - x) = t^5 - t^2$.
2. Sivri noktalı kübiğin noktaları $\varphi(t)$ noktalarıdır. Böyle bir nokta ancak ve ancak $t^2 + t^3 = t^2(1 + t) = 0$ ise, yani $t = 0$ ya da $t = -1$ ise doğrunun üzerindedir. Noktalar $(0, 0)$ ve $(1, -1)$'dir.
3. $g = x^2y$ alın. O zaman $\varphi^*g = t^4 \cdot t^3 = t^7$'dir.
:::

::: solution exr:avar-square-irreducible
1. $g = h^2$ ise $y^2 - g = (y - h)(y + h)$ indirgenebilirdir. Tersine, sabit olmayan $u, v$ polinomlarıyla $y^2 - g = uv$ olsun. Bunlara $K[x]$ üzerinde $y$'nin polinomları olarak bakın. Baş katsayılarının çarpımı $1$'dir, dolayısıyla bunlar sabittir ve ikisini de $1$ alabiliriz. $y$'ye göre derecelerin toplamı $2$'dir. Bunlardan biri $0$ ise o çarpan kendi baş katsayısı olan $1$'e eşittir; bu dışlanmıştır. Demek ki $b, d \in K[x]$ olmak üzere $u = y + b$ ve $v = y + d$'dir. O zaman $b + d = 0$ ve $bd = -g$, dolayısıyla $g = b^2$'dir.
2. Burada $g$ sırasıyla $x^3 + x^2$, $x^3$ ve $x^3 - x^2$'dir. Bunların derecesi $3$'tür, bir karenin derecesi ise çift sayıdır. Demek ki bunların hiçbiri bir kare değildir.
3. $y^2 - (x^2 - 1)^2 = (y - x^2 + 1)(y + x^2 - 1)$'dir. İki çarpanın da $y$'ye göre derecesi $1$, baş katsayısı $1$'dir, dolayısıyla indirgenemezdirler. Karakteristik $2$ değilse çarpanlar ilişkili değildir ve bileşenler $y = x^2 - 1$ ve $y = 1 - x^2$ parabolleridir. Karakteristik $2$'de çarpanlar eşittir ve varyete, indirgenemez olan tek bir paraboldür: $y = x^2 + 1$.
:::

::: solution exr:avar-graph
1. $X \times Y$'den $Y$'ye giden $(p, q) \mapsto \varphi(p)$ ve $(p, q) \mapsto q$ dönüşümleri polinom dönüşümleridir ve $\Gamma$, bunların aynı olduğu kümedir. @prop:avar-agree gereğince kapalıdır. $X \to \Gamma$, $p \mapsto (p, \varphi(p))$ dönüşümü bir polinom dönüşümüdür. Tersi, yine bir polinom dönüşümü olan $(p, q) \mapsto p$ izdüşümüdür. Demek ki $X \cong \Gamma$'dır.
2. $h$ dönüşümü vardır ve biriciktir, çünkü her $a \in k$'nin $k$'de yalnız bir $p$-inci kökü vardır (@ex:avar-frobenius). Grafik, $b^p = a$ olan $(a, b)$ noktalarının kümesidir, dolayısıyla kapalı $V(y^p - x)$ kümesidir. $h$ bir $u \in k[x]$ polinomuyla verilseydi her $a \in k$ için $u(a)^p = a$ olurdu. $k$ sonsuz olduğundan $u^p = x$ olurdu. Ama $u^p$'nin derecesi $p$'nin bir katıdır, $1$ ise değildir.
:::

::: solution exr:avar-pullback-onto
$\varphi$, $X$'ten $Y$'nin kapalı bir $Z$ alt varyetesi üzerine bir izomorfizma olsun. O zaman $\varphi^*$, $k[Y] \to k[Z]$ kısıtlaması ile onu izleyen $k[Z] \to k[X]$ izomorfizmasının bileşkesidir. Kısıtlama, @thm:avar-dictionary teoreminin 4. maddesi gereğince örtendir, dolayısıyla $\varphi^*$ örtendir.

Tersine, $\varphi^*$ örten olsun. $J = \ker\varphi^*$ ve $Z = V(J) \subseteq Y$ koyun. Önermenin 1. maddesi gereğince $\varphi(X) \subseteq Z$'dir, dolayısıyla $\varphi$ bir $\varphi_1 : X \to Z$ polinom dönüşümüdür. $k[X]$ indirgenmiş olduğundan $J$ ideali radikaldir. Demek ki @thm:avar-dictionary gereğince $I_Y(Z) = J$ ve $k[Z] = k[Y]/J$'dir. $\varphi_1^* : k[Y]/J \to k[X]$ dönüşümünü $\varphi^*$ indükler, dolayısıyla bu dönüşüm birebir ve örtendir. @thm:avar-pullback gereğince $\varphi_1$, $X$'ten $Z$ üzerine bir izomorfizmadır.

$t \mapsto (t^2, t^3, t^4)$ için geri çekmenin görüntüsü $k[t^2, t^3, t^4] = k[t^2, t^3]$'tür. Bu halka $t$'yi içermez, dolayısıyla dönüşüm kapalı bir alt varyete üzerine bir izomorfizma değildir. $t \mapsto (t^2, t^3, t^4 + t)$ için geri çekme $z - x^2$'yi $t^4 + t - t^4 = t$'ye gönderir. Demek ki örtendir ve dönüşüm kapalı bir alt varyete üzerine bir izomorfizmadır.
:::

::: solution exr:avar-hyperbola-line
1. $k[H] = k[x, x^{-1}]$'dir. $c \in k$, $c \neq 0$ ve $n \in \mathbb{Z}$ olmak üzere $cx^n$ elemanları tersinirdir. Tersine, $k[x, x^{-1}]$'de $fg = 1$ olsun. $F = x^if$ ve $G = x^jg$ polinom olacak biçimde $i, j \geq 0$ seçin. O zaman $FG = x^{i+j}$'dir ve $k[x]$'teki tek türlü çarpanlara ayırma gereğince $F = cx^m$ elde ederiz. Demek ki $f = cx^{m-i}$'dir.
2. $\varphi : \mathbb{A}^1 \to H$ bir polinom dönüşümü olsun. O zaman $\varphi^*x$, $k[t]$'nin, tersi $\varphi^*y$ olan bir tersinir elemanıdır, dolayısıyla ikisi de sabittir. Demek ki $\varphi$ sabittir. Bir izomorfizma birebir ve örtendir, $H$'nin ise birden çok noktası vardır, dolayısıyla izomorfizma yoktur.
3. @thm:avar-pullback gereğince $k[x, x^{-1}]$ $k$-cebirinin $\alpha$ otomorfizmalarını arıyoruz. $\alpha(x)$ elemanı tersinirdir, dolayısıyla $\alpha(x) = cx^n$'dir. $\alpha$'nın görüntüsü $k[x^n, x^{-n}]$'dir ve bu, ancak ve ancak $n = 1$ ya da $n = -1$ için halkanın tamamıdır. İki durum da otomorfizma verir. Demek ki izomorfizmalar, $c \neq 0$ olmak üzere $(a, a^{-1}) \mapsto (ca, c^{-1}a^{-1})$ ve $(a, a^{-1}) \mapsto (ca^{-1}, c^{-1}a)$ dönüşümleridir.
:::

::: solution exr:avar-sl2
1. $f = xw - (yz + 1)$ polinomunun $w$'ya göre derecesi $1$'dir. Bir $f = uv$ çarpanlara ayrılışında çarpanlardan biri, diyelim ki $u$, $w$'yu içermez. O zaman $u$, $x$ ve $yz + 1$ katsayılarının ikisini de böler. $x$'in bir böleni ya bir sabittir ya da $x$'in sabit bir katıdır ve $x$, $yz + 1$'i bölmez. Demek ki $u$ sabittir ve $f$ indirgenemezdir. @prop:avar-hypersurface gereğince $\mathrm{SL}_2(k) = V(f)$, ideali $(f)$ olan indirgenemez bir hiperyüzeydir.
2. $A \in \mathrm{GL}_n(k)$ için $\varphi(A)$, birinci satırı $\det A$'ya bölünmüş $A$ matrisi olsun. Determinantı $1$'dir. $\varphi(A)$'nın elemanları $x_{ij}$'lerin ve $1/\det$'in polinomlarıdır, dolayısıyla $\varphi : \mathrm{GL}_n(k) \to \mathrm{SL}_n(k)$, afin varyetelerin bir polinom dönüşümüdür. $A \in \mathrm{SL}_n(k)$ için $\varphi(A) = A$ olduğundan örtendir. $\mathrm{GL}_n(k)$ varyetesi indirgenemezdir. @sec:avar-maps kısmı gereğince görüntünün kapanışı, yani $\mathrm{SL}_n(k)$, indirgenemezdir.
:::

::: solution exr:avar-diagonal
1. $a \neq b$ olmak üzere $p = (a, b)$ olsun. Köşegenin kapalı olduğunu varsayalım. O zaman $\mathbb{A}^1$'in, $p \in U \times W$ olan ve $U \times W$'de köşegenin hiçbir noktası bulunmayan $U$ ve $W$ açık kümeleri vardır. Demek ki $U \cap W = \emptyset$'dir. Ama $U$ ve $W$, indirgenemez $\mathbb{A}^1$ uzayının boş olmayan açık alt kümeleridir, dolayısıyla @prop:avar-dense gereğince kesişirler. Bu bir çelişkidir.
2. $\mathbb{A}^1$'in boş olmayan bir açık kümesi sonlu bir kümenin tümleyenidir. Demek ki bir $U \times W$ kümesinin tümleyeni, yani $((\mathbb{A}^1 \setminus U) \times \mathbb{A}^1) \cup (\mathbb{A}^1 \times (\mathbb{A}^1 \setminus W))$, ya düzlemdir ya da düşey ve yatay doğruların sonlu bir birleşimidir. Çarpım topolojisinin kapalı bir kümesi böyle kümelerin bir kesişimidir. Bunlar, kapalı kümelerin her azalan zincirinin durduğu Zariski topolojisinde kapalıdır. Demek ki bunların sonlu sayıda olanının kesişimi aynıdır. Bu türlerden iki farklı doğru ya tek bir noktada kesişir ya da hiç kesişmez. Demek ki böyle doğruların sonlu birleşimlerinin sonlu bir kesişimi, doğruların ve noktaların sonlu bir birleşimidir. Tersine, her düşey ya da yatay doğru çarpım topolojisinde kapalıdır; böyle iki doğrunun kesişimi olarak her nokta da kapalıdır.
3. $f = 0$ ise $V(f)$ düzlemdir. $f$ sıfırdan farklı bir sabitse $V(f) = \emptyset$'dir. Aksi hâlde $V(f)$'nin bileşenleri, $f$'nin $f_i$ indirgenemez çarpanları için $V(f_i)$ kümeleridir ve bunların hiçbiri bir nokta değildir, çünkü bir noktanın $(x - a, y - b)$ idealinin tek bir üreteci yoktur. 2\. madde gereğince $V(f)$ ancak ve ancak her $V(f_i)$ bir düşey ya da yatay doğruysa, yani ancak ve ancak her $f_i$ bir $x - a$'nın ya da $y - b$'nin sabit bir katıysa kapalıdır. Cevap, $f = 0$ ve $f = c\prod_i(x - a_i)\prod_j(y - b_j)$ çarpımlarıdır (çarpanlar yinelenebilir ya da hiç çarpan olmayabilir).
:::

::: solution exr:avar-product-ring
1. $u \neq 0$ çekirdekte olsun ve $r$ olabildiğince küçük olmak üzere $u = \sum_{i=1}^r f_i \otimes g_i$ yazın. O zaman $g_1, \dots, g_r$, $k$ üzerinde doğrusal bağımsızdır: bunlardan biri ötekilerin bir doğrusal bileşimiyse onu yerine koyun ve daha kısa bir toplam elde edin. Her $p \in X$ için $Y$ üzerindeki
$$ q \mapsto \tau(u)(p, q) = \sum_{i=1}^r f_i(p)\,g_i(q) $$
fonksiyonu $0$'dır. Demek ki $k[Y]$'de $\sum_i f_i(p)g_i = 0$ ve her $i$ için $f_i(p) = 0$'dır. $p$ keyfî olduğundan bütün $f_i$'ler $0$'dır, dolayısıyla $u = 0$'dır; bu bir çelişkidir.
2. $J$, $k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$'nin $I(X)$ ve $I(Y)$ tarafından üretilen ideali olsun. O zaman $J \subseteq I(X \times Y)$'dir. $k[X] \to k[x, y]/J$ ve $k[Y] \to k[x, y]/J$ dönüşümleri bir $\sigma : k[X] \otimes_k k[Y] \to k[x, y]/J$ homomorfizması verir. Görüntüsü bütün değişkenlerin sınıflarını içerdiğinden örtendir. $\rho : k[x, y]/J \to k[X \times Y]$ bölüm dönüşümü olsun. O zaman $\rho \circ \sigma = \tau$'dur, çünkü ikisi koordinat fonksiyonları üzerinde aynıdır. $\rho(v) = 0$ olsun ve $v = \sigma(u)$ yazın. O zaman $\tau(u) = 0$, dolayısıyla $u = 0$ ve $v = 0$'dır. O hâlde $\rho$ birebirdir; bu, $J = I(X \times Y)$ demektir.
3. $z^p - s$ polinomu, $\mathbb{F}_p[s]$'nin $s$ asal elemanı için Eisenstein ölçütü gereğince $\mathbb{F}_p(s)$ üzerinde indirgenemezdir (A4, @exr:irrt-eisenstein-domain). Demek ki $L$ bir cisimdir ve $1, z, \dots, z^{p-1}$ onun bir $K$-tabanıdır. A6, @thm:tnsm-free gereğince $0 \leq i, j < p$ olmak üzere $z^i \otimes z^j$ elemanları $L \otimes_K L$'nin bir tabanını oluşturur. Demek ki $w = z \otimes 1 - 1 \otimes z$, $0$ değildir. Ama $s \in K$ olduğundan $w^p = z^p \otimes 1 - 1 \otimes z^p = s \otimes 1 - 1 \otimes s = 0$'dır. $K$ cismi cebirsel kapalı değildir ve $L$, $K$ üzerindeki noktalarda bir fonksiyonlar halkası değildir: $z^p = s$ denkleminin $K$'de çözümü yoktur. Demek ki 1. madde uygulanamaz.
:::

::: solution exr:avar-connected
1. $X$'in bağlantılı olmadığını varsayalım. O zaman boş olmayan, ayrık $Y$ ve $Z$ kapalı alt kümeleriyle $X = Y \cup Z$'dir. $I_X(Y) + I_X(Z)$ idealinin sıfırı yoktur, dolayısıyla @thm:avar-dictionary gereğince $1$'i içerir. $a \in I_X(Y)$ ve $b \in I_X(Z)$ olmak üzere $1 = a + b$ yazın. $ab$ çarpımı $Y$ üzerinde ve $Z$ üzerinde sıfır olur, dolayısıyla $ab = 0$'dır. O hâlde $a = a(a + b) = a^2$'dir. $a$ idempotenti $Y$ üzerinde $0$, $Z$ üzerinde $1$'dir, dolayısıyla ne $0$'dır ne $1$'dir. Tersine, $e$, $0$ ve $1$'den farklı bir idempotent olsun. Her noktada $e(p)^2 = e(p)$, dolayısıyla $e(p)$ ya $0$'dır ya $1$'dir. Demek ki $X$, $V(e)$ ve $V(1 - e)$ kapalı kümelerinin ayrık birleşimidir. Bunlardan biri boşsa $e$, sabit $1$ ya da $0$ fonksiyonudur; bu dışlanmıştır. Demek ki $X$ bağlantılı değildir.
2. Kısıtlama bir $k[X] \to k[Y] \times k[Z]$ homomorfizması verir. Birebirdir, çünkü $Y$ üzerinde ve $Z$ üzerinde $0$ olan bir fonksiyon $0$'dır. $a$ ve $b$, 1. maddedeki gibi olsun ve $(g, h) \in k[Y] \times k[Z]$, $G, H \in k[X]$'in kısıtlamaları olsun. O zaman $bG + aH$, $Y$ üzerinde $G$, $Z$ üzerinde $H$'dir. Demek ki dönüşüm örtendir. $Y$ ya da $Z$ boşsa halkası $0$'dır ve iddia yine geçerlidir.
3. İkinci denklem $x = 0$ ya da $x = 1$ verir. $x = 0$ için birinci denklem her $y$ için geçerlidir, $x = 1$ için ise $y = 0$ verir. Demek ki $X$, $x = 0$ doğrusu ile $(1, 0)$ noktasının birleşimidir. $x$ fonksiyonu $X$ üzerinde $x^2 = x$ eşitliğini sağlar ve doğru üzerinde $0$, noktada $1$'dir.
:::

::: solution exr:avar-real-one-equation
1. Hilbert taban teoremi gereğince (A4, @cor:noeth-polynomials) $S$ tarafından üretilen ideal, sonlu sayıda $f_1, \dots, f_r$ polinomu tarafından üretilir ve sıfırları $S$'ninkilerle aynıdır. $f = f_1^2 + \dots + f_r^2$ alın. Gerçek sayıların karelerinin bir toplamı ancak ve ancak bu sayıların her biri $0$ ise $0$'dır.
2. $K$'de kökü olmayan, derecesi $d \geq 1$ olan bir $g = \sum_{i=0}^{d} c_iu^i \in K[u]$ polinomu vardır. $h(u, v) = \sum_{i=0}^{d} c_iu^iv^{d-i}$ koyun. $a, b \in K$ olmak üzere $h(a, b) = 0$ olsun. $b \neq 0$ ise $h(a, b) = b^dg(a/b) \neq 0$'dır. Demek ki $b = 0$'dır ve $h(a, 0) = c_da^d = 0$, $a = 0$ verir. Tersine $h(0, 0) = 0$'dır. Demek ki iki $f_1, f_2$ polinomu için $V_K(f_1, f_2) = V_K(h(f_1, f_2))$'dir. Tümevarımla $V_K(f_1, \dots, f_r)$ tek bir polinomun sıfır kümesidir ve taban teoremi her $S$'yi bu duruma indirger.
3. $K$ cebirsel kapalı, $n \geq 2$ ve $S = \{x_1, \dots, x_n\}$ olsun; sıfır kümesi $\{0\}$'dır. $V(f) = \{0\}$ eşitliğinin hiçbir $f$ polinomu için sağlanmadığını gösteririz. Sabit bir $f$ için bu küme ya boştur ya da $K^n$'nin tamamıdır. Aksi hâlde $f$'de bir değişken, diyelim ki $x_n$, bulunur. $f_i \in K[x_1, \dots, x_{n-1}]$, $d \geq 1$ ve $f_d \neq 0$ olmak üzere $f = \sum_{i=0}^{d} f_ix_n^i$ yazın. @prop:avar-dense gereğince ve $K^{n-1}$ sonsuz olduğundan, $f_d(a) \neq 0$ olan sonsuz sayıda $a \in K^{n-1}$ noktası vardır. Bunların her biri için $f(a, x_n)$'nin bir kökü vardır. Demek ki $V(f)$ sonsuzdur.
:::

::: solution exr:avar-space-curve
1. Bir $(a, b, c)$ noktası ancak ve ancak $b = a^2$ ve $c = a^3$ ise görüntüdedir. Demek ki $X = V(y - x^2, z - x^3)$ kapalıdır. $f \in I(X)$ olsun. $y - x^2$ ve $z - x^3$ modülünde $y$'nin yerine $x^2$ ve $z$'nin yerine $x^3$ koyabiliriz. Demek ki $f$, $h(x) = f(x, x^2, x^3)$'e denktir. $f$, $X$ üzerinde sıfır olduğundan her $t \in k$ için $h(t) = 0$, dolayısıyla $h = 0$'dır. O hâlde $f \in (y - x^2, z - x^3)$'tür.
2. Üç polinom $(t^3, t^4, t^5)$'te sıfır olur: üsler iki tarafta da $8$, $9$ ve $10$'dur. Tersine, $(a, b, c)$ bir ortak sıfır olsun. $a = 0$ ise $b^2 = 0$ ve $c^2 = 0$'dır ve nokta $t = 0$'ın görüntüsüdür. $a \neq 0$ ise $t = b/a$ koyun. İkinci denklem gereğince $bc = a^3$, birinci gereğince $b^2 = ac$'dir. Demek ki $t^3 = b \cdot b^2/a^3 = abc/a^3 = a$'dır. O zaman $t^4 = ta = b$ ve $t^5 = tb = b^2/a = c$'dir.
3. $x^iy^jz^l$ tek terimlisine $3i + 4j + 5l$ ağırlığını verin. $x \mapsto t^3$, $y \mapsto t^4$, $z \mapsto t^5$ olan $\alpha : k[x, y, z] \to k[t]$ dönüşümü, ağırlığı $w$ olan bir tek terimliyi $t^w$'ye gönderir. Çekirdeği $I(Y)$'dir. Demek ki bir polinom, ancak ve ancak her $w$ için ağırlığı $w$ olan tek terimlilerinin katsayılarının toplamı $0$ ise $I(Y)$'dedir. Özel olarak, ağırlığı $w$ olan parçası yine $I(Y)$'dedir. Ağırlığı $1$ ya da $2$ olan tek terimli yoktur ve $0, 3, 4, 5, 6, 7$ ağırlıklarının her birinde yalnız bir tane vardır: $1, x, y, z, x^2, xy$. $8, 9, 10$ ağırlıklarında tam iki tane vardır: $xz, y^2$, sonra $x^3, yz$, sonra $x^2y, z^2$. Demek ki $I(Y)$'nin, ağırlığı $8$'den küçük olan sıfırdan farklı elemanı yoktur ve $8, 9, 10$ ağırlıklarında elemanları $g_1 = xz - y^2$, $g_2 = x^3 - yz$ ve $g_3 = z^2 - x^2y$'nin katlarıdır.

$I(Y)$'nin her elemanı, $I(Y)$'de bulunan, ağırlığı en az $8$ olan parçaların bir toplamıdır ve her değişkenin ağırlığı en az $3$'tür. Demek ki $\mathfrak{m}I(Y)$'nin bir elemanının bütün parçalarının ağırlığı en az $11$'dir. $c_i \in k$ olmak üzere $c_1g_1 + c_2g_2 + c_3g_3 \in \mathfrak{m}I(Y)$ ise $c_1 = c_2 = c_3 = 0$'dır. Demek ki $k$ üzerindeki $I(Y)/\mathfrak{m}I(Y)$ vektör uzayının boyutu en az $3$'tür. $I(Y)$'yi iki eleman üretseydi, bunların sınıfları bu uzayı $k[x, y, z]/\mathfrak{m} = k$ üzerinde gererdi ve boyut en çok $2$ olurdu. Demek ki iki eleman $I(Y)$'yi üretmez.
:::

::: solution exr:avar-commuting
$AB - BA$'nın elemanları polinomdur, dolayısıyla $C_n$ bir afin varyetedir ve $(0, 0)$'ı içerir.

1. $v$, $v, Bv, \dots, B^{n-1}v$'nin bir taban olduğu bir vektör olsun. O zaman $c_i \in k$ olmak üzere $Av = c_0v + c_1Bv + \dots + c_{n-1}B^{n-1}v$'dir. $q(B) = \sum_i c_iB^i$ koyun; böylece $Av = q(B)v$ olur. $A$ da $q(B)$ de $B$ ile değişmelidir, dolayısıyla her $i$ için $A(B^iv) = B^iAv = B^iq(B)v = q(B)(B^iv)$'dir. $A$ ve $q(B)$ matrisleri bir taban üzerinde aynıdır, dolayısıyla $A = q(B)$'dir.
2. Şu polinom dönüşümünü düşünün:
$$ \psi : \mathbb{A}^n \times \mathbb{A}^{n^2} \to C_n , \qquad (c_0, \dots, c_{n-1}, B) \mapsto \Bigl(\sum_i c_iB^i, \; B\Bigr) . $$
Kaynağı indirgenemez $\mathbb{A}^{n + n^2}$ varyetesidir. Demek ki görüntüsünün $D$ kapanışı indirgenemezdir (@sec:avar-maps). $W$, $B$'si devirli olan $(A, B) \in C_n$ çiftlerinin kümesi olsun. 1\. adım gereğince $W$, $\psi$'nin görüntüsündedir, dolayısıyla $\overline{W} \subseteq D$'dir. Öteki kapsama için $E \subseteq \mathbb{A}^{n + n^2}$, $B$'si devirli olan $(c, B)$'lerin kümesi olsun. Bu küme, sütunları $v, Bv, \dots, B^{n-1}v$ olan matrisin determinantının $0$ olmadığı açık kümelerin bütün $v$'ler üzerinden birleşimidir. Demek ki $E$ açıktır. Boş değildir, çünkü her $e_i$ taban vektörünü $e_{i+1}$'e ve $e_n$'yi $0$'a gönderen matris, $v = e_1$ ile devirlidir. Demek ki $E$, $\mathbb{A}^{n + n^2}$'de yoğundur. Kapalı $\psi^{-1}(\overline{W})$ kümesi $E$'yi içerir, dolayısıyla uzayın tamamıdır ve $D \subseteq \overline{W}$'dir. O hâlde $\overline{W} = D$ indirgenemezdir.
3. Jordan normal biçimi gereğince (A4, @thm:canf-jordan) $P^{-1}AP$'nin köşegen blokları $\lambda_iI + N_i$, $i = 1, \dots, r$ olacak biçimde tersinir bir $P$ vardır. Burada $N_i$, boyutu $n_i$ olan nilpotent Jordan bloğudur. $k$ sonsuz olduğundan farklı $\mu_1, \dots, \mu_r \in k$ seçebiliriz. $R'$, köşegen blokları $\mu_iI + N_i$ olan matris olsun. Blok blok, $P^{-1}AP$ ile değişmelidir. Demek ki $R = PR'P^{-1}$, $A$ ile değişmelidir. Geriye $R'$'nün devirli olduğunu göstermek kalır, çünkü o zaman $v$'nin yerinde $Pv$ ile $R$ de devirlidir.

$z$'nin $\mu_iI + N_i$ olarak etki ettiği, $k[z]$ üzerinde bir modül olarak, boyutu $n_i$ olan blok $k[z]/((z - \mu_i)^{n_i})$'ye izomorftur. $(z - \mu_i)^{n_i}$ polinomları ikişer ikişer aralarında asaldır. Çin kalan teoremi gereğince (A4, @thm:rcrt-crt), $z$'nin $R'$ olarak etki ettiği $k^n$ modülü $k[z]/(\prod_i(z - \mu_i)^{n_i})$'ye izomorftur. $1$'in sınıfına karşılık gelen $v$ vektörü için $v, R'v, \dots, R'^{n-1}v$ vektörleri $1, z, \dots, z^{n-1}$'in sınıflarına karşılık gelir ve bunlar bir taban oluşturur.

4. $(A, B) \in C_n$ olsun ve $R$'yi, $v, Rv, \dots, R^{n-1}v$ bir taban olmak üzere, 3. adımdan alın. $s \in k$ için $B_s = (1 - s)B + sR$ koyun. $B$ de $R$ de $A$ ile değişmelidir, dolayısıyla $AB_s = B_sA$'dır ve $\ell(s) = (A, B_s)$ bir $\ell : \mathbb{A}^1 \to C_n$ polinom dönüşümüdür. Sütunları $v, B_sv, \dots, B_s^{n-1}v$ olan matrisin determinantı $s$'nin bir polinomudur. $s = 1$'de $0$ değildir. Demek ki sonlu bir kümenin dışındaki bütün $s$'ler için $B_s$ devirlidir ve $\ell^{-1}(\overline{W})$ sonsuz bir kümedir. $\mathbb{A}^1$'de kapalıdır, dolayısıyla $\mathbb{A}^1$'dir. $s = 0$ için $(A, B) \in \overline{W}$ elde ederiz. Demek ki $C_n = \overline{W}$'dir ve bu, 2. adım gereğince indirgenemezdir.
:::

::: solution exr:avar-ax
$x = (x_1, \dots, x_n)$ ve $I(X) = (g_1, \dots, g_m)$ olsun ve $\varphi$, $f_1, \dots, f_n \in k[x]$ polinomlarıyla verilsin. $\varphi$'nin birebir olduğunu ve $c = (c_1, \dots, c_n) \in X$'in görüntüde olmadığını varsayalım. Dört olguyu özdeşlikler olarak yazarız.

1. $\varphi$ dönüşümü $X$'i $X$'e gönderir, dolayısıyla her $j$ için $g_j(f_1, \dots, f_n)$, $I(X)$'tedir. Şu eşitliği sağlayan $a_{jl} \in k[x]$ vardır:
$$ g_j(f_1(x), \dots, f_n(x)) = \sum_l a_{jl}(x)\,g_l(x) . $$
2. $c$ noktası $X$'tedir, dolayısıyla her $j$ için $g_j(c) = 0$'dır.
3. $y = (y_1, \dots, y_n)$ yeni değişkenler olsun. Bütün $g_l(x)$, $g_l(y)$ ve $f_i(x) - f_i(y)$ polinomlarının $\mathbb{A}^{2n}$'deki $(p, q)$ ortak sıfırları, $X$'in $\varphi(p) = \varphi(q)$ olan nokta çiftleridir. $\varphi$ birebir olduğundan her $x_i - y_i$ bunların hepsinde sıfır olur. Güçlü Nullstellensatz gereğince bir $N \geq 1$ ve şu eşitliği sağlayan $b_{il}, b'_{il}, d_{ij} \in k[x, y]$ polinomları vardır:
$$ (x_i - y_i)^N = \sum_l b_{il}\,g_l(x) + \sum_l b'_{il}\,g_l(y) + \sum_j d_{ij}\,(f_j(x) - f_j(y)) \qquad (i = 1, \dots, n) . $$
4. $c$ görüntüde olmadığından $g_l(x)$ ve $f_j(x) - c_j$ polinomlarının ortak sıfırı yoktur. Nullstellensatz gereğince şu eşitliği sağlayan $u_l, w_j \in k[x]$ vardır:
$$ 1 = \sum_l u_l(x)\,g_l(x) + \sum_j w_j(x)\,(f_j(x) - c_j) . $$

$R \subseteq k$, $c_j$'ler ve bu özdeşliklerdeki bütün polinomların, ayrıca $f_i$ ve $g_l$'lerin katsayıları tarafından üretilen alt halka olsun. Bunlardan sonlu sayıda vardır, dolayısıyla $R$ bir halka olarak sonlu üreteçlidir. Dört özdeşlik $R$ üzerindeki polinom halkalarında geçerlidir. $\mathfrak{m}$, $R$'nin bir maksimal ideali olsun (A4, @prop:rquo-maximal-exists). $F = R/\mathfrak{m}$ cismi bir halka olarak sonlu üreteçlidir, dolayısıyla sonludur (A7, @prop:nlst-z-residue).

Şimdi her katsayının yerine $F$'deki sınıfını koyun. Özdeşlikler doğru kalır ve yeni polinomları üstlerine bir çizgi koyarak gösteririz. Şunu koyun:
$$ X_F = \{ a \in F^n : \bar{g}_1(a) = \dots = \bar{g}_m(a) = 0 \} , $$
bu sonlu bir kümedir; $\bar\varphi(a) = (\bar{f}_1(a), \dots, \bar{f}_n(a))$ olsun. 1\. özdeşlik gereğince $\bar\varphi$, $X_F$'yi $X_F$'ye gönderir. 3\. özdeşlik gereğince $a, b \in X_F$ için $\bar\varphi(a) = \bar\varphi(b)$ olması her $i$ için $(a_i - b_i)^N = 0$ olmasını, dolayısıyla $a = b$ olmasını gerektirir. O hâlde $\bar\varphi : X_F \to X_F$ birebirdir. 2\. özdeşlik gereğince $c$'nin $\bar{c}$ sınıfı $X_F$'dedir. 4\. özdeşlik gereğince hiçbir $a \in X_F$ için $\bar\varphi(a) = \bar{c}$ değildir, çünkü sağ taraf $a$'da $0$ olurdu. Demek ki $\bar\varphi$ birebirdir ve örten değildir. Bu, sonlu bir küme için olanaksızdır. Demek ki $\varphi$ örtendir.

Karşıtı doğru değildir. $\mathbb{A}^1$'den $\mathbb{A}^1$'e giden $t \mapsto t^2 - t$ dönüşümü, $k$ cebirsel kapalı olduğundan örtendir. $0$ ve $1$'i $0$'a gönderir.
:::

::: solution exr:avar-node-points
1. Program $p = 2$ için $2$ nokta, $p = 3, 5, 7, 11, 13, 17, 19, 23, 29, 31$ için $p - 1$ nokta verir. @prop:avar-node-points gereğince $\mathbb{F}_p$ üzerindeki noktalar, $t \in \mathbb{F}_p$'lerin görüntüleridir: koordinatları $\mathbb{F}_p$'de olan ve $a \neq 0$ olan bir nokta için $t = b/a$ değeri $\mathbb{F}_p$'dedir, orijin ise $t = 1$'den gelir. Yalnızca orijin birden çok $t$'den, yani $1$ ve $-1$'den gelir. $2$'den farklı $p$ için bunlar iki değerdir, dolayısıyla $p - 1$ nokta vardır. $p = 2$ için bunlar eşittir ve $2$ nokta vardır.
2. $p = 7$ için, $c = 1, 2, 4$ olduğunda $6$ nokta, $c = 3, 5, 6$ olduğunda $8$ nokta vardır. $p = 11$ için, $c = 1, 3, 4, 5, 9$ olduğunda $10$ nokta, $c = 2, 6, 7, 8, 10$ olduğunda $12$ nokta vardır. $2$'den farklı $p$ için kural şudur: $c$, $\mathbb{F}_p$'de bir kareyse $p - 1$ nokta, değilse $p + 1$ nokta.

İspat için $(a, b)$, $a \neq 0$ olan bir nokta ve $t = b/a$ olsun. Denklemi $a^2$'ye bölmek $t^2 = a + c$ verir. Demek ki $a = t^2 - c$ ve $b = ta$'dır. Tersine, $t^2 \neq c$ olan her $t \in \mathbb{F}_p$ böyle tek bir nokta verir. $a = 0$ olan tek nokta orijindir. $c$ sıfırdan farklı bir kareyse $t$'nin iki değeri için $t^2 = c$'dir ve $(p - 2) + 1 = p - 1$ nokta vardır. $c$ bir kare değilse $p + 1$ nokta vardır.
:::

::: solution exr:avar-lean
```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  ext p
  simp [zeroLocus_span, mul_eq_zero]
```

`ext p`'den sonra hedef, tek bir nokta hakkında bir önermedir. `zeroLocus_span` lemması, kümeye ait olmayı $p_0p_1 = 0$ koşuluna ve $p_0 = 0$ ya da $p_1 = 0$ koşuluna dönüştürür; `mul_eq_zero` ise bunların denk olduğunu söyler. İspat her cisim üzerinde işler.
:::
