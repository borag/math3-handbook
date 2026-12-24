---
title: Kuazi jeodezikler yakın kalır
source: content/G17-geometric-group-theory/04-hyperbolic-groups/03-hypg-morse.md
source_hash: "3d43c8d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde bir kuazi jeodezik, uçları arasındaki doğru parçasından çok uzaklaşabilir (@prop:qiso-spiral). Hiperbolik bir uzayda bunu yapamaz, çünkü büyük bir yuvarın çevresinden dolaşan bir yol üstel uzunluktadır. $\mathbb{H}^2$ içinde yarıçapı $D$ olan bir yarım çemberin uzunluğu $\pi \sinh D$ olur (@fig:hypg-morse).

::: figure fig:hypg-morse {fig=g17-hypg-morse width=1.0}
(a) Diskte bir kuazi jeodezik ve uçları arasındaki jeodezik. Bölge, jeodeziğin $1$ yarıçaplı komşuluğudur. (b) Merkezi bir jeodezik üzerinde olan $1$, $2$ ve $3$ yarıçaplı disklerin çevresinden dolaşan yollar. Uzunlukları $3.69$, $11.39$ ve $31.47$'dir, çapların uzunlukları ise $2$, $4$ ve $6$'dır.
:::

## Morse lemması

Burada bir yol süreklidir ve uzunluğu sonludur.

::: lemma lem:hypg-exponential (Kısa yollar yakına gelir)
$X$ $\delta$-hiperbolik olsun ve $c$, $p$'den $q$'ya giden, bir $N \geq 0$ tam sayısı için uzunluğu en çok $2^N$ olan bir yol olsun. O zaman her $x \in [p, q]$ noktasının $c$'nin görüntüsüne uzaklığı en çok $N\delta + \frac12$ olur.
:::

::: proof
Uzunluk en çok $1$ ise $d(p, q) \leq 1$ olur ve $x$'in $p$'ye ya da $q$'ya uzaklığı en çok $\frac12$'dir. Tümevarımla devam ederiz. $m$, $c$'yi iki yarıya bölen nokta olsun. $p, m, q$ üçgeni incedir, bu yüzden $x$'in $[p, m]$ ya da $[m, q]$ üzerindeki bir $x'$ noktasına uzaklığı en çok $\delta$'dır. Her yarının uzunluğu en çok $2^{N-1}$'dir, bu yüzden $x'$ noktasının $c$'nin görüntüsüne uzaklığı en çok $(N-1)\delta + \frac12$ olur.
:::

Bir kuazi jeodeziğin sıçramaları olabilir, bu yüzden onun yerine bir yol koyarız.

::: lemma lem:hypg-taming (Kuazi jeodezikler ve yollar)
$\gamma \colon [a, b] \to X$, jeodezik bir uzayda sabitleri $(L, C)$ olan bir kuazi jeodezik olsun. $\gamma(a)$'dan $\gamma(b)$'ye giden ve şu özellikleri taşıyan bir $c$ yolu vardır.

1. $c$'nin her noktasının $\gamma$'nın bir noktasına uzaklığı en çok $L + C$'dir ve $\gamma$'nın her noktasının $c$'nin bir noktasına uzaklığı en çok $L + C$'dir.
2. $c$'nin herhangi iki $x, y$ noktası arasındaki parçasının uzunluğu en çok $k_1 d(x, y) + k_2$'dir; burada $k_1 = L(L + C)$ ve $k_2 = (L + C)(3L(L + C) + 2)$.
:::

::: proof
Düğümler $a$, $b$ ve bunların arasındaki tam sayılardır. $c$, ardışık düğümlerin görüntüleri arasındaki jeodeziklerden oluşsun. Bunların her birinin uzunluğu en çok $L + C$'dir. Bu, özellik 1'i verir.

$m$ ve $n$, $x$ ile $y$'nin bulunduğu parçaların dıştaki düğümleri olsun; öyle ki $c$'nin $\gamma(m)$'den $\gamma(n)$'ye giden kısmı her ikisini de içersin. Bu kısımda en çok $|m - n| + 2$ parça vardır. Ayrıca $d(\gamma(m), \gamma(n)) \leq d(x, y) + 2(L + C)$ olur, bu yüzden şu elde edilir:
$$ |m - n| \leq L\bigl( d(x, y) + 2(L + C) + C \bigr) \leq L \, d(x, y) + 3L(L + C) . $$
$|m - n| + 2$ sayısını $L + C$ ile çarpın.
:::

::: theorem thm:hypg-morse (Morse lemması)
Bütün $\delta \geq 0$, $L \geq 1$ ve $C \geq 0$ için öyle bir $R$ sayısı vardır ki şu geçerlidir. $X$ $\delta$-hiperbolik olsun, $\gamma \colon [a, b] \to X$ sabitleri $(L, C)$ olan bir kuazi jeodezik olsun ve $[p, q]$, $p = \gamma(a)$'dan $q = \gamma(b)$'ye giden bir jeodezik olsun. O zaman $[p, q]$'nun her noktasının $\gamma$'nın bir noktasına uzaklığı en çok $R$'dir ve $\gamma$'nın her noktasının $[p, q]$'nun bir noktasına uzaklığı en çok $R$'dir. Buna **kuazi jeodezikler için Morse lemması** (Morse lemma for quasi-geodesics) denir.
:::

::: proof
@lem:hypg-taming ile verilen $c$ yolunu alın. $D$, $[p, q]$'nun bir noktasının $c$'nin görüntüsüne olan en büyük uzaklığı olsun ve $x$, uzaklığı bu olan bir nokta olsun.

*$D$ için bir sınır.* $y \in [p, x]$ noktasının $x$'e uzaklığı $2D$ olsun ya da $d(p, x) < 2D$ ise $y = p$ olsun. $y'$, $c$'nin $d(y, y') \leq D$ koşulunu sağlayan bir noktası olsun ve $y = p$ ise $y' = p$ olsun. $z \in [x, q]$ ve $z'$ noktalarını aynı biçimde alın. $y$'den $y'$ noktasına bir jeodezik üzerinde, sonra $c$ boyunca $z'$ noktasına, sonra bir jeodezik üzerinde $z$'ye gideriz. Bu yol, $x$ merkezli $D$ yarıçaplı açık yuvarın dışında kalır. $c$ için bu, $D$'nin seçimidir; $y \neq p$ için de $[y, y']$ üzerindeki noktaların $x$'e uzaklığı en az $2D - D$'dir. $d(y', z') \leq 6D$ olduğundan yolun uzunluğu en çok $\Lambda = 2D + 6k_1D + k_2$ olur. $N$, $N \geq 0$ ve $2^N \geq \Lambda$ koşullarını sağlayan en küçük tam sayı olsun. $\Lambda \geq k_2 \geq 1$ olduğundan $N \leq \log_2 \Lambda + 1$ olur. @lem:hypg-exponential gereğince şu geçerlidir:
$$ D \leq \delta \bigl( \log_2( (6k_1 + 2)D + k_2 ) + 1 \bigr) + \tfrac12 . $$ {#eq:hypg-morse-bound}
Sağ taraf $D$'den daha yavaş büyür. Bu yüzden $D$, yalnızca $\delta, L, C$'ye bağlı bir $D_0$ sayısıyla sınırlıdır.

*Yol $[p, q]$'ya yakın kalır.* $u$, $c$'nin bir noktası olsun. Bu nokta $c$'yi iki parçaya böler. $[p, q]$'nun her noktasının bu parçalardan birine uzaklığı en çok $D_0$'dır, her parçaya karşılık gelen noktalar kapalı bir küme oluşturur ve bu iki küme $p$ ile $q$'yu içerir. $[p, q]$ bağlantılı olduğundan, bir $w \in [p, q]$ noktasının hem birinci parçanın bir $v_1$ noktasına hem de ikinci parçanın bir $v_2$ noktasına uzaklığı en çok $D_0$'dır. O zaman $d(v_1, v_2) \leq 2D_0$ olur ve $u$, $c$ üzerinde bunların arasında bulunur. Bu yüzden $u$'nun $v_1$'e ya da $v_2$'ye uzaklığı en çok $\frac12(2k_1D_0 + k_2)$, $w$'ye uzaklığı ise en çok $D_0(1 + k_1) + \frac12 k_2$ olur. $R = D_0(1 + k_1) + \frac12 k_2 + L + C$ sayısı her iki özelliği de taşır.
:::

::: corollary cor:hypg-invariant (Hiperbolik uzaylar ve kuazi izometriler)
$f \colon X \to Y$, jeodezik uzaylar arasında sabitleri $(L, C)$ olan bir kuazi izometrik gömme olsun. $Y$ $\delta$-hiperbolik ise $X$, $L(2R + \delta + C)$ sabitiyle hiperboliktir; burada $R$, @thm:hypg-morse içindeki sayıdır. Dolayısıyla iki jeodezik uzay kuazi izometrik ise ya her ikisi de hiperboliktir ya da hiçbiri hiperbolik değildir.
:::

::: proof
$p$, $X$'teki bir $x, y, z$ üçgeninin $[x, y]$ kenarı üzerinde olsun. $f$ dönüşümü her kenarı, sabitleri $(L, C)$ olan bir kuazi jeodeziğe götürür. Bu yüzden $f(p)$'nin $[f(x), f(y)]$ üzerindeki bir noktaya uzaklığı en çok $R$'dir. Bu noktanın $[f(y), f(z)]$ ya da $[f(x), f(z)]$ üzerindeki bir noktaya uzaklığı en çok $\delta$'dır; o noktanın da $[y, z]$ ya da $[x, z]$ üzerindeki bir $q$ noktası için $f(q)$'ya uzaklığı en çok $R$'dir. Bu yüzden $d(f(p), f(q)) \leq 2R + \delta$ ve $d(p, q) \leq L(2R + \delta + C)$ olur. Son cümle @prop:qiso-inverse ile elde edilir.
:::

Dolayısıyla $\mathbb{R}^2$'nin $\mathbb{H}^2$ içine ya da bir ağaç içine kuazi izometrik gömmesi yoktur.

## Işınlar ve doğrular

Bir ışın, bir $[0, \infty) \to X$ jeodeziğidir; bir jeodezik doğru ise bir $\mathbb{R} \to X$ jeodeziğidir.

::: lemma lem:hypg-limit (Jeodeziklerin limitleri)
$X$ has bir metrik uzay olsun ve $I$, $[0, \infty)$ ya da $\mathbb{R}$ olsun. $c_n \colon I_n \to X$, $I_n \subseteq I$ aralıkları üzerinde jeodezikler olsun; öyle ki $I$'nın her kompakt parçası bütün büyük $n$'ler için $I_n$ içinde kalsın. $c_n(0)$ noktaları aynı yuvarın içindeyse, bir alt dizi bir $c \colon I \to X$ jeodeziğine, $I$'nın her kompakt parçası üzerinde düzgün olarak yakınsar.
:::

::: proof
Her rasyonel $t \in I$ için $c_n(t)$ noktaları kompakt bir yuvarın içindedir. Köşegen yöntemiyle bir alt dizi bütün rasyonel $t$'ler için yakınsar. $J \subseteq I$ kompakt ve $\epsilon > 0$ olsun. $I$'da öyle sonlu sayıda rasyonel sayı vardır ki $J$'nin her noktasının bunlardan birine uzaklığı en çok $\epsilon$'dur. $c_n$'ler uzaklıkları artırmaz, bu yüzden büyük $m, n$ için $d(c_m(t), c_n(t)) \leq 3\epsilon$ eşitsizliğini bütün $t \in J$ için elde ederiz. Has bir uzay tamdır, bu yüzden dizi $J$ üzerinde düzgün yakınsar. Limit uzaklıkları korur.
:::

::: corollary cor:hypg-rays (Işınlar ve doğrular için Morse lemması)
$X$ has ve $\delta$-hiperbolik olsun ve $\gamma \colon I \to X$, sabitleri $(L, C)$ olan bir kuazi jeodezik olsun; burada $I$, $[0, \infty)$ ya da $\mathbb{R}$'dir. O zaman öyle bir $c \colon I \to X$ jeodeziği vardır ki $c$'nin her noktasının $\gamma$'nın bir noktasına uzaklığı en çok $R + 1$'dir ve $\gamma$'nın her noktasının $c$'nin bir noktasına uzaklığı en çok $R + 1$'dir. $I = [0, \infty)$ için $c(0) = \gamma(0)$ alabiliriz.
:::

::: proof
$c_n$, $\gamma(0)$'dan $\gamma(n)$'ye giden bir jeodezik olsun. $I = \mathbb{R}$ için ise $\gamma(-n)$'den $\gamma(n)$'ye gitsin ve parametresi $d(c_n(0), \gamma(0)) \leq R$ olacak şekilde seçilsin. $d(\gamma(0), \gamma(\pm n))$ uzaklıkları $\infty$'a gider, bu yüzden @lem:hypg-limit uygulanabilir ve bir alt dizinin limiti olarak $c$'yi verir. Her $c_n(t)$'nin $\gamma$'nın bir noktasına uzaklığı en çok $R$'dir, bu yüzden $c(t)$'nin böyle bir noktaya uzaklığı en çok $R + 1$'dir. $t \in I$ olsun. $n \geq |t|$ için $\gamma(t)$ noktasının bir $c_n(s_n)$ noktasına uzaklığı en çok $R$'dir. $s_n$'ler sınırlıdır, bu yüzden düzgün yakınsaklık gereğince $\gamma(t)$'nin, büyük bir $n$ için $c(s_n)$'ye uzaklığı en çok $R + 1$'dir.
:::

## Hiperbolik gruplar

::: definition def:hypg-group (Hiperbolik grup)
Sonlu üreteçli bir $G$ grubunun $\mathrm{Cay}(G, S)$ Cayley çizgesi bir sonlu $S$ üreteç kümesi için hiperbolik ise, $G$'ye **hiperbolik grup** (hyperbolic group) denir.
:::

İki sonlu üreteç kümesine ait Cayley çizgeleri kuazi izometriktir (@prop:qiso-first). @cor:hypg-invariant gereğince biri ancak ve ancak öteki hiperbolik ise hiperboliktir, ama $\delta$ değişebilir. $G$'nin $\delta$-hiperbolik olduğunu söylediğimizde sonlu bir $S$ kümesi sabitlenmiştir. Hiperbolik bir gruba kuazi izometrik olan sonlu üreteçli bir grup hiperboliktir.

::: example ex:hypg-groups (İlk örnekler)
1. Sonlu gruplar hiperboliktir, çünkü Cayley çizgeleri sınırlıdır. Sonlu ranklı serbest grupların Cayley çizgesi olarak bir ağacı vardır, bu yüzden hiperboliktirler.
2. Has, jeodezik ve hiperbolik bir uzay üzerinde geometrik olarak etki eden bir grup, @thm:qiso-svarc-milnor gereğince hiperboliktir. Dolayısıyla $\pi_1(M_g)$, $g \geq 2$ için hiperboliktir (@thm:qiso-octagon).
3. $G$'de sonlu indeksli bir alt grup ancak ve ancak $G$ hiperbolik ise hiperboliktir (@exr:hypg-finite-index).
4. $\mathbb{Z}^2$, @ex:hypg-lattice gereğince hiperbolik değildir.
5. $G = \mathbb{Z}/2 * \mathbb{Z}/3$ olsun; $c, u$ üreteçlerinin mertebeleri $2$ ve $3$ olsun. $u$'ya ait her üçgen bir noktaya büzülürse, $G$'nin basit Cayley çizgesi bir $T$ ağacına dönüşür (@exr:wmet-triangle-tree). $x, y$, görüntüleri $T$'de $n$ uzaklığında olan köşeler olsun. Aralarındaki en kısa bir yolda $c$'ye ait $n$ ayrıt ve $n + 1$ üçgenin her birinde en çok bir ayrıt vardır. Bu yüzden $n \leq d(x, y) \leq 2n + 1$ olur, çizge bir ağaca kuazi izometriktir ve $G$ hiperboliktir.
:::

## Kısa parçalarda jeodezik olan yollar

Hiperbolik bir uzayda bir yolun kısa parçaları, yolun bütünü hakkında bir şey söyler. Düzlemde bu doğru değildir: büyük bir çember her noktasının yakınında neredeyse düzdür. $k > 0$ olsun. Bir $k$-yerel jeodezik, $|s - t| \leq k$ koşulunu sağlayan bütün $s, t$ için $d(c(s), c(t)) = |s - t|$ olan bir $c \colon [a, b] \to X$ dönüşümüdür.

::: theorem thm:hypg-local-geodesic (Yerel jeodezikler)
$X$ $\delta$-hiperbolik ve $k > 8\delta$ olsun, $c \colon [a, b] \to X$ bir $k$-yerel jeodezik olsun. $\sigma$, $c(a)$'dan $c(b)$'ye giden bir jeodezik olsun.

1. $c$'nin her noktasının $\sigma$'ya uzaklığı en çok $2\delta$'dır.
2. $\sigma$'nın her noktasının $c$'ye uzaklığı en çok $3\delta$'dır.
3. Bütün $s, t \in [a, b]$ için $\bigl( 1 - \frac{4\delta}{k} \bigr) |s - t| - 2\delta \leq d(c(s), c(t)) \leq |s - t|$ olur. Dolayısıyla $c$, sabitleri $(2, 2\delta)$ olan bir kuazi jeodeziktir.
4. $a < b$ ise $c(a) \neq c(b)$ olur.
:::

::: proof
$b - a \leq k$ ise $c$ bir jeodeziktir. O zaman 3 ve 4 geçerlidir; 1 ve 2 ise $\delta$ ile bile geçerlidir, çünkü $c$ ile $\sigma$, üçüncü kenarının uzunluğu $0$ olan bir üçgenin iki kenarıdır. Bu yüzden $b - a > k$ olsun.

1. $x = c(t)$, $\sigma$'ya uzaklığı en büyük olan nokta olsun. $t_1 \leq t \leq t_2$ ve $t_2 - t_1 \leq k$ koşullarını sağlayan iki nokta, $y = c(t_1)$ ve $z = c(t_2)$ seçeriz; öyle ki $t - t_1 > 4\delta$ ya da $t_1 = a$ olsun ve $t_2 - t > 4\delta$ ya da $t_2 = b$ olsun. Bu mümkündür, çünkü $k > 8\delta$. $y'$ ve $z'$, $\sigma$'nın $y$'ye ve $z$'ye en yakın noktaları olsun. $c$'nin $y$'den $z$'ye giden parçası bir jeodeziktir. Bu parça $y, z, z', y'$ dörtgeninin bir kenarıdır, bu yüzden $x$'in öteki üç kenardan birinin üzerindeki bir $w$ noktasına uzaklığı en çok $2\delta$'dır. $w \in [y, y']$ ve $t_1 > a$ olduğunu varsayalım. O zaman şu geçerlidir:
$$ d(x, y') - d(y, y') \leq d(x, w) - d(w, y) \leq 2d(x, w) - d(x, y) < 4\delta - 4\delta = 0 . $$
Bu yüzden $x$, $\sigma$'ya $y$'den daha yakındır; bu bir çelişkidir. $w \in [z, z']$ ve $t_2 < b$ durumu da aynıdır. $t_1 = a$ ya da $t_2 = b$ ise $y = y'$ ya da $z = z'$ noktası $\sigma$ üzerindedir. Dolayısıyla bütün durumlarda $w \in \sigma$ olur.

2. $p \in \sigma$ olsun. $[a, b]$'nin, görüntüsünün $\sigma$'nın $p$'den önceki parçasına uzaklığı en çok $2\delta$ olan noktaları, $a$'yı içeren kapalı bir küme oluşturur. $p$'den sonraki parça, $b$'yi içeren kapalı bir küme verir. Madde 1 gereğince bu kümeler $[a, b]$'yi örter. Bu yüzden bir $x = c(t)$ noktasının hem $p$'den önceki bir $u$ noktasına hem de $p$'den sonraki bir $v$ noktasına uzaklığı en çok $2\delta$'dır. $x, u, v$ üçgeninde $p \in [u, v]$ noktasının $[x, u]$'ya ya da $[x, v]$'ye uzaklığı en çok $\delta$'dır, bu yüzden $x$'e uzaklığı en çok $3\delta$'dır.

3. Üst sınır geçerlidir, çünkü her aralık, uzunluğu en çok $k$ olan aralıkların birleşimidir. $c$'nin her kısıtlaması da bir $k$-yerel jeodeziktir, bu yüzden alt sınır için $s = a$ ve $t = b$ olsun. $t \in [a, b]$ için $h(t)$, $c(a)$'nın, $\sigma$'nın $c(t)$'ye uzaklığı en çok $2\delta$ olan bir noktasına uzaklığı olsun; $h(a) = 0$ ve $h(b) = d(c(a), c(b))$ olsun. $|s - t| \leq k$ için $|h(s) - h(t)|$ ve $|s - t|$ sayılarının farkı en çok $4\delta$'dır. $g(t) = h(t + k) - h(t)$ olsun; burada $a \leq t \leq b - k$. O zaman $|g(t)| \geq k - 4\delta$ olur. $|s - t| \leq \epsilon$ ise $|g(s) - g(t)| \leq 2\epsilon + 8\delta$ olur ve küçük $\epsilon$ için bu, $2(k - 4\delta)$'dan küçüktür. Bu yüzden $g(s)$ ile $g(t)$ aynı işaretlidir. Dolayısıyla bütün $g(t)$'lerin işareti $g(a) = h(a + k) \geq 0$ sayısının işaretidir ve $g(t) \geq k - 4\delta$ olur. $b - a = mk + r$ yazın; burada $m$ bir tam sayıdır ve $0 \leq r < k$. $h(a + r) \geq r - 2\delta$ olduğundan şu elde edilir:
$$ d(c(a), c(b)) = h(b) \geq r - 2\delta + m(k - 4\delta) \geq \bigl( 1 - \tfrac{4\delta}{k} \bigr)(b - a) - 2\delta . $$

4. $c(a) = c(b)$ ise $\sigma$ bir noktadır ve madde 1 gereğince her $c(t)$'nin $c(a)$'ya uzaklığı en çok $2\delta$'dır. Ama $d(c(a), c(a + k)) = k > 2\delta$ olur.
:::

::: check chk:hypg-morse
1. $\delta = 0$ olsun. @eq:hypg-morse-bound bir ağaçtaki sürekli bir kuazi jeodezik hakkında ne söyler?
2. Bir ağaçta @thm:hypg-local-geodesic küçük bir $k$ için ne söyler?
3. Uzunluğu $1$ olan bir çemberin çevresinde $n$ kez dolanan yol bir $\frac12$-yerel jeodeziktir ve çember hiperboliktir. @thm:hypg-local-geodesic neden uygulanamaz?
:::
