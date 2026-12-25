---
title: "Küreler arası dönüşümün derecesi"
source: content/G5-algebraic-topology/08-cellular-homology/02-cell-degree.md
source_hash: "e07d60f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:exc-spheres gereğince $n \ge 1$ için $H_n(S^n) \cong \mathbb{Z}$'dir. Bir $\mathbb{Z} \to \mathbb{Z}$ homomorfizması bir tam sayıyla çarpmadır ve bu tam sayı üreteç seçimine bağlı değildir, çünkü bir üretecin $-1$ katı, ondan başka tek üreteçtir. Demek ki her $S^n \to S^n$ dönüşümü bir tam sayıyla birlikte gelir.

::: definition def:cell-degree (Derece) {lean="none: the definition uses the homology of spheres, which Mathlib does not have"}
1. $n \ge 1$ olsun ve $f \colon S^n \to S^n$ bir dönüşüm olsun. $f$'nin derecesi, her $\alpha \in H_n(S^n)$ için $f_*(\alpha) = (\deg f) \, \alpha$ olan $\deg f$ tam sayısıdır. Bu sayıya **küreler arası dönüşümün derecesi** (degree of a map of spheres) denir.
2. $X$ ve $Y$, $H_n(X) \cong H_n(Y) \cong \mathbb{Z}$ olan uzaylar olsun; $H_n(X)$'in bir $[X]$ üretecini ve $H_n(Y)$'nin bir $[Y]$ üretecini seçin. Bir $f \colon X \to Y$ dönüşümünün derecesi, $f_*[X] = (\deg f) [Y]$ olan $\deg f$ tam sayısıdır.
:::

Madde 2'de derece, iki üreteçten birinin işareti değiştiğinde işaret değiştirir, ikisininki birden değiştiğinde değişmez. Madde 2, $\partial D^{n+1}$ sınırı ve $D^n / \partial D^n$ bölüm uzayı gibi, aynı boyutlu olan ama küme olarak tıpatıp aynı olmayan iki küre arasındaki dönüşümlere, her birinde bir üreteç belirlendikten sonra uygulanır. Kapalı yönlendirilebilir yüzeylere de uygulanır. @thm:exc-spheres ve @sec:exc-mayer-vietoris kısmındaki Mayer-Vietoris dizisi gereğince $H_2(S^2) \cong \mathbb{Z}$ ve $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ kelimesinin $M_g$ yüzeyi için $H_2(M_g) \cong \mathbb{Z}$'dir. Bir üreteç seçimi, yüzeyin bir yönlendirmesinin yerini tutar ve $\deg f$, $f$'nin hedef yüzeyi kaç kez örttüğünü işaretlerle sayar.

$n = 1$ için derece, Bölüm 2'deki ilmek derecesidir. $f(1) = 1$ olsun ve $\omega(t) = e^{2 \pi i t}$, $\pi_1(S^1, 1)$'i üreten ilmek olsun (@thm:fgrp-circle). O zaman $\pi_1$'de $f_*[\omega] = [f \circ \omega] = d [\omega]$ olur; burada $d$, $f \circ \omega$ ilmeğinin @def:fgrp-loop-degree tanımındaki anlamda derecesidir. @thm:shom-hurewicz teoremindeki $h$ Hurewicz dönüşümü $f_*$ ile değişmelidir. $\pi_1(S^1)$ değişmeli olduğundan bir izomorfizmadır. Demek ki $f_*$, $H_1(S^1)$ üzerinde de $d$ ile çarpmadır ve $\deg f = d$'dir. $f(1) \neq 1$ ise $f$'nin, birim dönüşüme homotop olan bir dönmeyle bileşkesini alın.

## Özellikler

Bir $f \colon S^n \to S^n$ dönüşümünün *süspansiyonu*, $S(S^n) \cong S^{n+1}$'in, $(x, t)$ noktasını $(f(x), t)$'ye gönderen $S f$ dönüşümüdür. Küre üzerinde son koordinatı korur ve $f$'yi, birim küreye ölçeklenmiş her yatay dilime uygular.

::: theorem thm:cell-degree-properties (Derecenin özellikleri) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
$n \ge 1$ olsun ve $f, g \colon S^n \to S^n$ dönüşümler olsun.

1. $\deg \mathrm{id} = 1$ ve $\deg (g \circ f) = \deg g \cdot \deg f$'dir.
2. $f$ ve $g$ homotop ise $\deg f = \deg g$'dir.
3. $f$ örten değilse $\deg f = 0$'dır.
4. $f$ bir homotopi denkliği ise $\deg f = \pm 1$'dir.
5. $S f \colon S^{n+1} \to S^{n+1}$ süspansiyonu için $\deg S f = \deg f$'dir.
6. $S^n$'nin, $0$'dan geçen bir hiperdüzleme göre her yansımasının derecesi $-1$'dir.
:::

::: proof
Madde 1, $\mathrm{id}_* = \mathrm{id}$ ve $(g \circ f)_* = g_* f_*$ olduğundan geçerlidir. Madde 2 homotopi değişmezliğidir (@thm:shom-homotopy-invariance). Madde 3 için $p$, $f$'nin görüntüsünde olmayan bir nokta olsun. O zaman $f$, stereografik izdüşümle $\mathbb{R}^n$'ye homeomorf olan, dolayısıyla büzülebilir olan $S^n \setminus \{ p \}$ üzerinden çarpanlara ayrılır. $n \ge 1$ olduğundan onun $H_n$ grubu $0$'dır, dolayısıyla $f_* = 0$'dır. Madde 4 için bir $g$ homotopi tersi, madde 1 ve 2 gereğince $\deg g \cdot \deg f = \deg \mathrm{id} = 1$ verir ve bu özelliği olan tam sayılar yalnızca $\pm 1$'dir.

Madde 5 için, @prop:exc-suspension önermesindeki $\tilde{H}_{n+1}(S X) \cong \tilde{H}_n(X)$ izomorfizması doğaldır. İspatı $(C X, X)$ çiftinin sınır dönüşümünü ve $C X \to S X$ bölüm dönüşümünü kullanır ve bir $f \colon X \to X$ dönüşümü, koninin ve süspansiyonun, ikisiyle de değişmeli olan dönüşümlerini indükler. Demek ki izomorfizma altında $H_{n+1}(S^{n+1})$ üzerindeki $(S f)_*$, $H_n(S^n)$ üzerindeki $f_*$'a karşılık gelir ve ikisi de aynı tam sayıyla çarpmadır.

Madde 6 için önce $n = 1$ ve $r(x_0, x_1) = (-x_0, x_1)$ olsun. Karmaşık gösterimle $r(z) = -\bar{z}$'dir ve $r \circ \omega$ ilmeği $t \mapsto -e^{-2 \pi i t} = e^{i \pi (1 - 2 t)}$'dir. $t \mapsto \frac{1}{2} - t$'ye yükselir, dolayısıyla derecesi $-1$'dir. $n \ge 2$ için $r(x_0, \ldots, x_n) = (-x_0, x_1, \ldots, x_n)$ yansıması, $S^{n-1}$'in aynı yansımasının süspansiyonudur ve madde 5, tümevarımla, $-1$ derecesini verir. $r_u$, bir $u$ birim vektörüne dik hiperdüzleme göre yansıma olsun ve $R_\theta$, $\nu = (1, 0, \ldots, 0)$ ile $u$'yu içeren bir düzlemde, $R_\theta \nu = u$ olan $\theta$ açılı dönme olsun. O zaman $r_u = R_\theta \, r \, R_\theta^{-1}$'dir. $0 \le s \le 1$ için $R_{s \theta}$ dönmeleri birim dönüşümden $R_\theta$'ya bir homotopi oluşturur, dolayısıyla madde 1 ve 2 gereğince $\deg r_u = \deg r = -1$'dir.
:::

Bir yansıma, küçük çemberlerin dönüş yönünü tersine çevirir. @fig:cell-reflection, $S^2$ üzerinde dışarıdan bakıldığında saat yönünün tersine dönen küçük bir çemberi ve onun bir düzleme göre yansıma altındaki, saat yönünde dönen görüntüsünü gösterir. $-1$ derecesi, bu tersine dönüşün homolojideki biçimidir.

::: figure fig:cell-reflection {fig=g5-cell-reflection width=0.75}
$S^2$'nin, merkezden geçen düşey düzleme göre $r$ yansıması. Düzlemin sağındaki, dışarıdan bakıldığında saat yönünün tersine yönlendirilmiş küçük $c$ çemberi, soldaki, saat yönünde yönlendirilmiş $r(c)$ çemberine gider. $r$ dönüşümünün derecesi $-1$'dir.
:::

$a(x) = -x$ antipodal dönüşümü, koordinat hiperdüzlemlerine göre $n + 1$ yansımanın bileşkesidir. Bu onun derecesini verir ve derece de sabit noktasız her dönüşümü belirler.

::: proposition prop:cell-antipodal (Antipodal dönüşüm) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
$n \ge 1$ olsun ve $a \colon S^n \to S^n$ antipodal dönüşüm olsun.

1. $\deg a = (-1)^{n+1}$'dir.
2. $f \colon S^n \to S^n$'nin sabit noktası yoksa $f$, $a$'ya homotoptur ve $\deg f = (-1)^{n+1}$'dir.
3. Bütün $x$ için $f(x) \neq -x$ ise $f$ birim dönüşüme homotoptur ve $\deg f = 1$'dir.
:::

::: proof
Madde 1, @thm:cell-degree-properties teoreminin 6. ve 1. maddelerinden çıkar. Madde 2 için, $f(x)$'ten $-x$'e giden doğru parçası $0$'dan geçmez. Gerçekten $(1 - t) f(x) - t x = 0$ ise uzunlukları almak $1 - t = t$ verir, dolayısıyla $t = \frac{1}{2}$ ve $f(x) = x$ olur. Demek ki
$$ h_t(x) = \frac{(1 - t) f(x) - t x}{| (1 - t) f(x) - t x |} $$
$f$'den $a$'ya bir homotopidir. Madde 3, $f(x)$'ten $x$'e giden doğru parçasıyla aynı argümandır.
:::

$n$ çift iken $a$'nın derecesi $-1$'dir, dolayısıyla $a$ birim dönüşüme homotop değildir. $n$ tek iken homotoptur: $S^{2k-1} \subseteq \mathbb{C}^k$ üzerindeki karmaşık koordinatlarla, $0 \le t \le 1$ için $x \mapsto e^{i \pi t} x$ dönüşümleri birim dönüşümden $a$'ya bir homotopi oluşturur. Aynı koordinatlar, boyutu tek sayı olan her küre üzerinde bir teğet alan verir.

::: proposition prop:cell-hairy-ball (Küreler üzerinde teğet alanlar) {lean="none: the proof needs the degree of the antipodal map, which this library has not stated yet"}
$n \ge 1$ olsun. $S^n$ küresinin, sıfırı olmayan sürekli bir teğet vektör alanı, yani bütün $x$ için $v(x) \perp x$ ve $v(x) \neq 0$ olan bir $v \colon S^n \to \mathbb{R}^{n+1}$ dönüşümü, ancak ve ancak $n$ tek sayı ise vardır.
:::

::: proof
$n = 2k - 1$ için $v(x_0, x_1, \ldots, x_{2k-2}, x_{2k-1}) = (-x_1, x_0, \ldots, -x_{2k-1}, x_{2k-2})$ alın. O zaman $v(x) \cdot x = 0$ ve $|v(x)| = |x| = 1$'dir. Tersine, $v$ böyle bir alan olsun ve onu uzunluğuna bölün, böylece $|v(x)| = 1$ olsun. O zaman
$$ h_t(x) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
vektörünün uzunluğu, $x \perp v(x)$ olduğundan, $1$'dir. Bu, birim dönüşümden $a$'ya bir homotopidir. Demek ki @prop:cell-antipodal gereğince $1 = \deg a = (-1)^{n+1}$'dir ve $n$ tek sayıdır.
:::

$n = 2$ için bu, tüylü top teoremidir: tüylerle kaplı bir topun tüyleri, dik duran bir tepe kalmadan düz taranamaz. G3 bunu $\chi \neq 0$ olan yüzeyler üzerindeki pürüzsüz alanlar için ispatlar. Burada alan yalnızca süreklidir ve boyut herhangi bir çift sayıdır. Tek bir sıfır yeter. @fig:cell-hairy-ball içindeki alan, düzlem üzerindeki sabit $(1, 0)$ alanından, $N$ kuzey kutbundan stereografik izdüşümle elde edilir ve $N$ onun tek sıfırıdır.

::: figure fig:cell-hairy-ball {fig=g5-cell-hairy-ball width=0.8}
$S^2$ üzerinde, $N$ kuzey kutbunda tek bir sıfırı olan bir teğet alan. (a) $N$ yakınındaki alan, stereografik izdüşümün $w = 1 / \bar{z}$ haritasında; orada alan $-w^2$'dir. (b) $N$ çevresindeki küçük bir çember boyunca alanın yönü iki kez döner, dolayısıyla yönlerin ilmeğinin derecesi $2$'dir.
:::

$N$ yakınında düzlemin sabit alanı, küçük bir çember çevresinde iki kez dönen bir alan olur. Yönlerinin ilmeğinin derecesi $2 = 1 + (-1)^2$'dir ve @exr:cell-hopf1927, $S^n$ üzerinde tek bir sıfırı olan bir alanın, sıfırın çevresinde her zaman $1 + (-1)^n$ kez döndüğünü gösterir.

## Yerel dereceler

Bir noktayı birkaç kez örten bir dönüşümün derecesi, ters görüntülerin katkılarını toplar. $n \ge 1$ olmak üzere $f \colon S^n \to S^n$ olsun ve $y$, ters görüntüsü sonlu bir $\{ x_1, \ldots, x_m \}$ kümesi olan bir nokta olsun. $y$'yi içeren bir $V$ açık kümesi ve $x_i \in U_i$ ve $f(U_i) \subseteq V$ olan ayrık $U_i$ açık kümeleri seçin. O zaman $f$, $(U_i, U_i \setminus x_i)$ çiftini $(V, V \setminus y)$'nin içine gönderir.

$S^n$'nin bir $U$ açık kümesinin her $x$ noktası için şu dönüşümler
$$ H_n(S^n) \xrightarrow{j} H_n(S^n, S^n \setminus x) \xleftarrow{k} H_n(U, U \setminus x) $$ {#eq:cell-local-groups}
izomorfizmadır. $j$ dönüşümü, $S^n \setminus x \cong \mathbb{R}^n$ büzülebilir olduğundan, çiftin dizisi (@prop:exc-pair-sequence) gereğince izomorfizmadır. $k$ dönüşümü, $S^n \setminus U$ kapalı kümesi $S^n \setminus x$ açık kümesinden çıkarılarak, eksizyon (@thm:exc-excision) gereğince izomorfizmadır. Demek ki $H_n(S^n)$'nin seçilen üreteci, her $H_n(U, U \setminus x)$ yerel grubunun bir üretecini verir.

::: definition def:cell-local-degree (Yerel derece) {lean="none: the definition uses relative homology, which Mathlib does not have"}
Bu durumda $f$'nin $x_i$'deki $\deg f |_{x_i}$ **yerel derece**si (local degree), $\alpha_i$ ve $\beta$, $H_n(U_i, U_i \setminus x_i)$ ve $H_n(V, V \setminus y)$'nin @eq:cell-local-groups ile verilen üreteçleri olmak üzere, $f_*(\alpha_i) = d \, \beta$ olan $d$ tam sayısıdır.
:::

Daha küçük $U_i$ ve $V$ kümeleri aynı tam sayıyı verir, çünkü daha küçük çiftlerin içerme dönüşümleri @eq:cell-local-groups içindeki dönüşümlerle değişmelidir. Demek ki yerel derece yalnızca $f$'nin $x_i$ yakınındaki davranışına bağlıdır. $f$, $x_i$ yakınında $S^n$'nin bir $h$ homeomorfizmasıyla aynıysa $\deg f |_{x_i}$, $h$'nin $x_i$'deki yerel derecesidir. $h$ her noktayı bir kez örttüğünden, sıradaki lemma gereğince bu $\deg h = \pm 1$'dir.

::: lemma lem:cell-local-sum (Derece, yerel derecelerin toplamıdır) {lean="none: the statement uses the local degree, which this library has not defined yet"}
Bu durumda $\deg f = \sum_{i=1}^{m} \deg f |_{x_i}$'dir.
:::

::: proof
$U = U_1 \cup \cdots \cup U_m$ ve $F = \{ x_1, \ldots, x_m \}$ olsun. Düşey dönüşümleri çiftlerin içerme dönüşümlerinden gelen şu diyagramı ele alın:
$$ \begin{array}{ccc} H_n(S^n) & \xrightarrow{f_*} & H_n(S^n) \\ \downarrow & & \downarrow \\ H_n(S^n, S^n \setminus F) & \xrightarrow{f_*} & H_n(S^n, S^n \setminus y) \\ \uparrow & & \uparrow \\ \bigoplus_i H_n(U_i, U_i \setminus x_i) & \xrightarrow{\oplus f_*} & H_n(V, V \setminus y) \end{array} $$
Bu diyagram değişmelidir. Sol alttaki dönüşüm, $U$ ayrık birleşiminin zincirleri $U_i$'lere göre ayrıldığından, $S^n \setminus U$'nun eksizyonu gereğince bir izomorfizmadır. Sağdaki düşey dönüşümler @eq:cell-local-groups içindeki izomorfizmalardır.

$\gamma$, $H_n(S^n)$'nin seçilen üreteci olsun. $(S^n, S^n \setminus F)$'nin $(S^n, S^n \setminus x_i)$ içine içerme dönüşümü, indisi $\ne i$ olan toplam terimlerini $0$'a gönderir ve $i$-inci toplam terimini $k$ ile taşır. Demek ki $\alpha_i$'lerin tanımı gereğince $\gamma$'nın sol alttaki gruptaki görüntüsü $\alpha_1 + \cdots + \alpha_m$'dir. $H_n(V, V \setminus y)$'deki görüntüsü, alt satır boyunca $\sum_i (\deg f |_{x_i}) \, \beta$, üst satır boyunca $(\deg f) \, \beta$'dır.
:::

$k \ge 1$ olmak üzere çemberin $f(z) = z^k$ dönüşümü bunun nasıl işlediğini gösterir. $1$ noktasının $e^{2 \pi i j / k}$ olmak üzere $k$ ters görüntüsü vardır (@fig:cell-local-degree). Bunların her birinin yakınında $f$, küçük bir yayı $1$'in çevresindeki bir yay üzerine gönderir ve saat yönünün tersi olan yönü korur. Orada, çemberin yönü koruyan bir homeomorfizmasıyla aynıdır. Böyle bir homeomorfizmanın $2 \pi$ kadar artan bir yükseltmesi vardır, dolayısıyla derecesi $1$'dir. Demek ki her yerel derece $1$'dir ve Bölüm 2'deki gibi $\deg f = k$'dir.

::: figure fig:cell-local-degree {fig=g5-cell-local-degree width=0.8}
Çemberin $f(z) = z^3$ dönüşümü. $1$ noktasının üç ters görüntüsü, birimin küpkökleridir. Her birinin çevresindeki küçük bir yay, $1$'in çevresindeki küçük bir yay üzerine, saat yönünün tersine, bir kez gider. Demek ki her yerel derece $1$'dir ve $\deg f = 1 + 1 + 1 = 3$'tür.
:::

$z \mapsto \bar{z}^k$ dönüşümünün derecesi $-k$, sabit dönüşümün derecesi $0$'dır. @thm:cell-degree-properties teoreminin 5. maddesi gereğince bu dönüşümlerin süspansiyonlarının dereceleri her boyutta aynıdır. Demek ki her $n \ge 1$ ve her $k$ tam sayısı için derecesi $k$ olan bir $S^n \to S^n$ dönüşümü vardır. Hopf'un, bu ciltte ispatlanmayan bir teoremi, derecenin bu dönüşümleri sınıflandırdığını söyler: iki $S^n \to S^n$ dönüşümü, ancak ve ancak dereceleri eşitse homotoptur.

## Yüzeyler arası dönüşümler

@def:cell-degree tanımının 2. maddesi, üreteçler seçildikten sonra, $H_2 \cong \mathbb{Z}$ olan iki kapalı yüzey arasındaki bir dönüşümün derecesini verir. Bir $f \colon S^2 \to T^2$ dönüşümünün derecesi $0$'dır. Gerçekten $\mathbb{R}^2$ düzlemi $T^2$'yi örter ve $S^2$ basit bağlantılıdır, dolayısıyla $f$ bir $S^2 \to \mathbb{R}^2$ dönüşümüne yükselir (@cor:covr-simply-connected-lift). Demek ki $f$ büzülebilir bir uzay üzerinden çarpanlara ayrılır ve $H_2$ üzerinde $f_* = 0$'dır. Öteki yönde, $T^2$'nin $1$-iskeletini bir noktaya çökertmek, derecesi $\pm 1$ olan bir $T^2 \to T^2 / T^1 \cong S^2$ dönüşümü verir. @sec:cell-computations bunu, $H_2$'nin $2$-hücrenin verdiği üreteciyle, ispatlar.

::: check chk:cell-degree
1. $S^1$, $S^2$ ve $S^3$'ün antipodal dönüşümlerinin derecelerini bulun. Üçünden hangileri birim dönüşüme homotoptur?
2. $S^2$ üzerinde $f(x_0, x_1, x_2) = (x_0, x_1, |x_2|)$ olsun. $(0, 0, 1)$ kuzey kutbunun ters görüntülerini ve onların yerel derecelerini bulun ve @lem:cell-local-sum sonucunu kontrol edin.
3. Derecesi $0$ olan bir $S^2 \to S^2$ dönüşümünün bir sabit noktası ve $f(x) = -x$ olan bir $x$ noktası olduğunu gösterin.
:::
