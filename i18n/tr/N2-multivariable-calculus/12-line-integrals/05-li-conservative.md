---
title: Korunumlu alanlar
source: content/N2-multivariable-calculus/12-line-integrals/05-li-conservative.md
source_hash: "c9fc3e1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım hangi alanların bir gradyan olduğunu soruyor. Her gradyan, kısmi türevlerle yapılan bir testi geçer. Deliği olmayan bir kümede, testi geçen her alan bir gradyandır. Sonraki kısım, delikli bir kümede testi geçen ama gradyan olmayan bir alan gösterir.

## Potansiyeller ve yoldan bağımsızlık

::: definition def:conservative-field (Korunumlu alan)
$U \subseteq \mathbb{R}^n$ açık olsun ve $\mathbf{F} \colon U \to \mathbb{R}^n$ sürekli olsun. $U$ üzerinde $\nabla f = \mathbf{F}$ olacak biçimde $C^1$ sınıfından bir $f \colon U \to \mathbb{R}$ fonksiyonu varsa $\mathbf{F}$ alanına **korunumlu alan** (conservative field) denir. Böyle bir $f$ fonksiyonuna $\mathbf{F}$'nin bir **potansiyel fonksiyonu** (potential function) ya da kısaca bir potansiyeli denir. $\mathbf{F}$'ye gradyan alanı da deriz.
:::

::: lean def:conservative-field
:::

$f$ bir potansiyelse, her $c$ sabiti için $f + c$ de bir potansiyeldir. Yol bağlantılı bir açık kümede başka potansiyel yoktur. $f$ ve $g$ potansiyel ise $\nabla(f - g) = \mathbf{0}$ olur ve @thm:gradient-theorem gereğince $f - g$, $U$ içindeki her parçalı pürüzsüz eğrinin iki ucunda aynı değeri alır. Sonraki lemma, herhangi iki nokta arasında böyle bir eğri verir.

::: lemma lem:li-polygonal (Çokgen yollar)
$U \subseteq \mathbb{R}^n$ açık ve yol bağlantılı olsun. O zaman $U$'nun herhangi iki noktası, $U$ içinde, sonlu sayıda doğru parçasından oluşan bir çokgen yolla birleştirilebilir.
:::

::: proof
$\mathbf{p}, \mathbf{q} \in U$ olsun ve $\boldsymbol{\gamma} \colon [0, 1] \to U$, $\mathbf{p}$'den $\mathbf{q}$'ya giden bir yol olsun (@def:path-connected). $S$, $\boldsymbol{\gamma}(s)$ noktası $\mathbf{p}$'ye $U$ içinde bir çokgen yolla bağlanabilen $s \in [0, 1]$ sayılarının kümesi olsun. O zaman $0 \in S$. $s^* = \sup S$ olsun.

$\boldsymbol{\gamma}(s^*)$ noktası açık $U$ kümesindedir, bu yüzden $B = B(\boldsymbol{\gamma}(s^*), r)$ yuvarı $U$ içinde kalır. $\boldsymbol{\gamma}$ sürekli olduğundan, $|s - s^*| < \delta$ olan her $s \in [0, 1]$ için $\boldsymbol{\gamma}(s) \in B$ olacak biçimde bir $\delta > 0$ vardır. Supremumun tanımı gereğince $s_1 > s^* - \delta$ olan bir $s_1 \in S$ vardır, dolayısıyla $\boldsymbol{\gamma}(s_1) \in B$. Şimdi $|s - s^*| < \delta$ olan bir $s \in [0, 1]$ alın. $\mathbf{p}$'den $\boldsymbol{\gamma}(s_1)$'e bir çokgen yolla gidin, sonra $\boldsymbol{\gamma}(s_1)$'den $\boldsymbol{\gamma}(s)$'ye doğru parçasıyla gidin. Yuvar dışbükey olduğundan doğru parçası $B$ içinde, dolayısıyla $U$ içinde kalır. Demek ki $s \in S$.

$s^* < 1$ olsaydı, bu $S$'de $s^*$'dan büyük noktalar verirdi, ki bu mümkün değildir. Demek ki $s^* = 1$ ve $s = 1$ ile yapılan akıl yürütme $1 \in S$ olduğunu gösterir. Böylece $\mathbf{q} = \boldsymbol{\gamma}(1)$, $\mathbf{p}$'ye $U$ içinde bir çokgen yolla bağlanır.
:::

::: lean lem:li-polygonal
:::

$U$ üzerinde bir $\mathbf{F}$ alanının eğrisel integralleri, başlangıcı ve bitişi aynı olan $U$ içindeki herhangi iki parçalı pürüzsüz $\boldsymbol{\gamma}_1$ ve $\boldsymbol{\gamma}_2$ eğrisi için $\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$ ise yoldan bağımsızdır.

::: theorem thm:conservative-iff-path-independent (Korunumlu alanlar ve yoldan bağımsızlık) {lean="none: this library has only that statement 1 gives the statements 2 and 3, for curves of class C^1, not the converse"}
$U \subseteq \mathbb{R}^n$ açık ve yol bağlantılı olsun ve $\mathbf{F} \colon U \to \mathbb{R}^n$ sürekli olsun. Aşağıdaki üç önerme denktir.

1. $\mathbf{F}$ korunumludur.
2. $\mathbf{F}$'nin $U$ içindeki eğrisel integralleri yoldan bağımsızdır.
3. $U$ içindeki her kapalı parçalı pürüzsüz $\boldsymbol{\gamma}$ eğrisi için $\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = 0$.
:::

::: proof
1'den 2 çıkar. Bu, @thm:gradient-theorem sonucudur: iki integral de $f(\text{son}) - f(\text{baş})$ değerine eşittir.

2'den 3 çıkar. $\mathbf{p}$'den $\mathbf{p}$'ye giden kapalı bir $\boldsymbol{\gamma}$ eğrisinin uçları, hızı $\mathbf{0}$ olan ve $\mathbf{p}$'de duran sabit eğrininkilerle aynıdır. Dolayısıyla eğrisel integrali 0'dır.

3'ten 2 çıkar. $\boldsymbol{\gamma}_1$ ve $\boldsymbol{\gamma}_2$, $\mathbf{p}$'den $\mathbf{q}$'ya gitsin. Birleştirilmiş $\boldsymbol{\gamma}_1 + (-\boldsymbol{\gamma}_2)$ eğrisi kapalıdır. @prop:li-rules ve @thm:line-integral-reparametrization gereğince eğrisel integrali $\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} - \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$ olur ve 3 gereğince bu 0'dır.

2'den 1 çıkar. Bir $\mathbf{x}_0 \in U$ noktası sabitleyin. $\mathbf{x} \in U$ için $f$ şöyle tanımlansın:
$$ f(\mathbf{x}) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:li-potential-path}
burada $\boldsymbol{\gamma}$, $U$ içinde $\mathbf{x}_0$'dan $\mathbf{x}$'e giden herhangi bir parçalı pürüzsüz eğridir. @lem:li-polygonal gereğince böyle bir eğri vardır ve 2 gereğince değer seçime bağlı değildir. $\partial f / \partial x_i = F_i$ olduğunu gösteriyoruz.

$\mathbf{x} \in U$ alın ve $B(\mathbf{x}, r) \subseteq U$ olacak biçimde $r > 0$ seçin. $0 < |h| < r$ için $\boldsymbol{\sigma}(t) = \mathbf{x} + t h \mathbf{e}_i$, $0 \le t \le 1$, doğru parçası yuvarın içinde kalır. $\mathbf{x}_0$'dan $\mathbf{x}$'e giden bir eğri ve onu izleyen $\boldsymbol{\sigma}$, $\mathbf{x}_0$'dan $\mathbf{x} + h\mathbf{e}_i$'ye gider. Böylece
$$ f(\mathbf{x} + h \mathbf{e}_i) - f(\mathbf{x}) = \int_{\boldsymbol{\sigma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^1 \mathbf{F}(\mathbf{x} + t h \mathbf{e}_i) \cdot h \mathbf{e}_i \, dt = h \int_0^1 F_i(\mathbf{x} + t h \mathbf{e}_i) \, dt . $$
$\varepsilon > 0$ olsun. $F_i$, $\mathbf{x}$'te sürekli olduğundan, $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$ için $|F_i(\mathbf{y}) - F_i(\mathbf{x})| < \varepsilon$ olacak biçimde bir $\delta \in (0, r)$ vardır. $0 < |h| < \delta$ için şunu buluruz:
$$ \Big| \frac{f(\mathbf{x} + h\mathbf{e}_i) - f(\mathbf{x})}{h} - F_i(\mathbf{x}) \Big| = \Big| \int_0^1 \big( F_i(\mathbf{x} + t h \mathbf{e}_i) - F_i(\mathbf{x}) \big) \, dt \Big| \le \varepsilon . $$
Demek ki $\partial f / \partial x_i (\mathbf{x}) = F_i(\mathbf{x})$. $f$'nin kısmi türevleri süreklidir, dolayısıyla $f$, $C^1$ sınıfındandır (@def:class-c1-rn) ve $\nabla f = \mathbf{F}$.
:::

“2'den 1 çıkar” ispatı, birinci temel teoremin (@thm:ftc-first) çok değişkenli hâlinin ispatıdır. @fig:li-path-independence, eğrisel integralleri yoldan bağımsız olan bir alanla olmayan bir alanı karşılaştırır.

::: figure fig:li-path-independence {fig=n2-path-independence width=0.9}
$O = (0, 0)$ noktasından $P = (1, 2)$ noktasına giden iki eğri: doğru parçası $\boldsymbol{\gamma}_1$ ve $x$ ekseni boyunca $(1, 0)$'a, sonra yukarı giden $\boldsymbol{\gamma}_2$ yolu. Solda $\mathbf{F} = (y, x)$, yani $xy$'nin gradyanı; iki eğrisel integral de $2$'dir. Sağda $\mathbf{F} = (-y, x)$; $\boldsymbol{\gamma}_1$ boyunca eğrisel integral $0$, $\boldsymbol{\gamma}_2$ boyunca $2$'dir.
:::

## Kısmi türevlerle test

$\mathbf{F} = \nabla f$, $C^1$ sınıfındansa $f$, $C^2$ sınıfındandır ve Schwarz teoremi (@thm:schwarz) şunu verir:
$$ \frac{\partial F_j}{\partial x_i} = \frac{\partial^2 f}{\partial x_i \, \partial x_j} = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial F_i}{\partial x_j} . $$
Bu, $f$'yi bilmeden uygulayabileceğimiz bir testtir.

::: definition def:closed-field (Kapalı alan)
$U \subseteq \mathbb{R}^n$ açık olsun. $C^1$ sınıfından bir $\mathbf{F} \colon U \to \mathbb{R}^n$ vektör alanı şu koşulu sağlıyorsa ona **kapalı alan** (closed field) denir:
$$ \frac{\partial F_i}{\partial x_j} = \frac{\partial F_j}{\partial x_i} \quad \text{küme: } U \text{; şu değerlerin her biri için: } i, j . $$ {#eq:li-closed}
Düzlemde, $\mathbf{F} = (P, Q)$ ile koşul $\partial P / \partial y = \partial Q / \partial x$ olur.
:::

::: lean def:closed-field
:::

::: proposition prop:li-conservative-closed (Korunumlu alanlar kapalıdır)
$C^1$ sınıfından bir korunumlu alan kapalıdır.
:::

::: proof
Bu, @def:closed-field tanımından önceki hesaptır.
:::

::: lean prop:li-conservative-closed
:::

“Kapalı” adı, N3'ün tanıttığı diferansiyel formlar dilinden gelir ve kapalı kümelerle ilgisi yoktur. $\mathbb{R}^3$'te, $\mathbf{F} = (P, Q, R)$ ile üç koşul vardır: $\partial P / \partial y = \partial Q / \partial x$, $\partial P / \partial z = \partial R / \partial x$ ve $\partial Q / \partial z = \partial R / \partial y$.

::: example ex:li-test (Testi kullanmak)
$(-y, x)$ dönme alanında $\partial P / \partial y = -1$ ve $\partial Q / \partial x = 1$ olur. Alan kapalı değildir, dolayısıyla korunumlu değildir. Bu, @fig:li-path-independence ile ve @ex:li-circle içindeki çember boyunca $2\pi$ değeriyle uyuşur.

$\mathbb{R}^3$ üzerindeki $\mathbf{F}(x, y, z) = (yz, \, xz + 2y, \, xy)$ alanı kapalıdır: $\partial P / \partial y = z = \partial Q / \partial x$, $\partial P / \partial z = y = \partial R / \partial x$ ve $\partial Q / \partial z = x = \partial R / \partial y$. Bir potansiyel bulmak için $P$'nin $x$'e göre integralini alın: $f = xyz + g(y, z)$. O zaman $\partial f / \partial y = xz + \partial g / \partial y$ ifadesi $xz + 2y$ olmalıdır, dolayısıyla $g = y^2 + k(z)$. Sonra $\partial f / \partial z = xy + k'(z)$ ifadesi $xy$ olmalıdır, dolayısıyla $k$ sabittir. Demek ki $f(x, y, z) = xyz + y^2$ bir potansiyeldir.
:::

## Yıldız biçimli kümeler

@prop:li-conservative-closed önermesinin karşıtı, deliği olmayan kümelerde geçerlidir. Bu tür kümelerin en basit sınıfı, sıradaki tanımdaki sınıftır.

::: definition def:star-shaped (Yıldız biçimli küme)
$\mathbf{c} \in U$ olmak üzere, her $\mathbf{x} \in U$ için $\mathbf{c}$'den $\mathbf{x}$'e giden doğru parçası $U$ içinde kalıyorsa, $U \subseteq \mathbb{R}^n$ kümesi $\mathbf{c}$ noktasına göre **yıldız biçimli**dir (star-shaped).
:::

::: lean def:star-shaped
:::

Bir [[convex-set|dışbükey küme]], kendi her noktasına göre yıldız biçimlidir. Dolayısıyla yuvarlar, kutular ve $\mathbb{R}^n$ yıldız biçimlidir. $\mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$ gibi, bir yarı doğrusu çıkarılmış düzlem $(1, 0)$ noktasına göre yıldız biçimlidir ama dışbükey değildir. Bir halka yıldız biçimli değildir (@fig:li-star-shaped).

::: figure fig:li-star-shaped {fig=n2-star-shaped width=0.85}
(a) Beş köşeli bir yıldızın içi, merkezi $\mathbf{c}$'ye göre yıldız biçimlidir: $\mathbf{c}$'den yıldızın her noktasına giden doğru parçası yıldızın içinde kalır. Dışbükey değildir. (b) Bir halka yıldız biçimli değildir. Halkanın her $\mathbf{c}$ noktası için deliğin öbür tarafında bir $\mathbf{x}$ noktası vardır ve $\mathbf{c}$'den $\mathbf{x}$'e giden doğru parçası deliği keser.
:::

Karşıtının ispatı, $\mathbf{c}$'den çıkan doğru parçaları boyunca bir integralin uç noktaya göre, yani integral değişkeni olmayan bir değişkene göre türevini alır.

::: lemma lem:li-differentiate-under (İntegralin altında türev alma) {lean="none: the proof needs a bound of the partial derivative near each point from its continuity, and it is long"}
$V \subseteq \mathbb{R}^n$ açık olsun ve $\varphi \colon [0, 1] \times V \to \mathbb{R}$ sürekli olsun. $\mathbf{x} \in V$ noktasının $i$'inci koordinatına göre $\partial \varphi / \partial x_i$ kısmi türevi var olsun ve $[0, 1] \times V$ üzerinde sürekli olsun. O zaman $h(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt$ fonksiyonunun kısmi türevi vardır ve şudur:
$$ \frac{\partial h}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) \, dt , $$ {#eq:li-differentiate-under}
ayrıca bu, $V$ üzerinde $\mathbf{x}$'in sürekli bir fonksiyonudur.
:::

::: proof
$\mathbf{x} \in V$ sabitleyin ve $\mathbf{x}$ merkezli $r$ yarıçaplı kapalı $\bar B$ yuvarı $V$ içinde kalacak biçimde $r > 0$ seçin. $K = [0, 1] \times \bar B$ kümesi $\mathbb{R}^{n+1}$ içinde kapalı ve sınırlıdır, dolayısıyla $\psi = \partial \varphi / \partial x_i$ fonksiyonu, @thm:uniform-continuity-rn gereğince $K$ üzerinde düzgün süreklidir. $\varepsilon > 0$ olsun. Öyle bir $\delta \in (0, r)$ vardır ki her $t \in [0, 1]$ ve $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$ olan her $\mathbf{y}$ için $|\psi(t, \mathbf{y}) - \psi(t, \mathbf{x})| < \varepsilon$ olur. Bu $\delta$, $t$'ye bağlı değildir.

$0 < |s| < \delta$ olsun ve $t$'yi sabitleyin. $u \mapsto \varphi(t, \mathbf{x} + u \mathbf{e}_i)$ fonksiyonu, $0$ ve $s$'yi içeren bir aralıkta türevlenebilirdir ve türevi $\psi(t, \mathbf{x} + u \mathbf{e}_i)$'dir. Ortalama değer teoremi (@thm:mean-value) gereğince, 0 ile $s$ arasında şu eşitliği sağlayan bir $u$ sayısı vardır:
$$ \frac{\varphi(t, \mathbf{x} + s\mathbf{e}_i) - \varphi(t, \mathbf{x})}{s} = \psi(t, \mathbf{x} + u \mathbf{e}_i) . $$
$|u| < \delta$ olduğundan sağ tarafın $\psi(t, \mathbf{x})$ değerinden farkı $\varepsilon$'dan küçüktür. Bu her $t$ için geçerlidir. Sol taraf ve $\psi(t, \mathbf{x})$, $t$'nin sürekli fonksiyonlarıdır, dolayısıyla $[0, 1]$ üzerinde integrallerini alıp şunu buluruz:
$$ \Big| \frac{h(\mathbf{x} + s\mathbf{e}_i) - h(\mathbf{x})}{s} - \int_0^1 \psi(t, \mathbf{x}) \, dt \Big| \le \varepsilon . $$
Bu, @eq:li-differentiate-under eşitliğini ispatlar. Süreklilik için, $\delta$'nın aynı seçimiyle, $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$ olduğunda $\big| \int_0^1 \psi(t, \mathbf{y}) \, dt - \int_0^1 \psi(t, \mathbf{x}) \, dt \big| \le \varepsilon$ olur.
:::

::: theorem thm:poincare-lemma (Yıldız biçimli kümelerde kapalı alanlar) {lean="none: the proof needs differentiation under the integral, which this library has not stated yet"}
$U \subseteq \mathbb{R}^n$ açık ve $\mathbf{c}$'ye göre yıldız biçimli olsun ve $\mathbf{F} \colon U \to \mathbb{R}^n$ kapalı bir alan olsun. O zaman $\mathbf{F}$ korunumludur ve şu fonksiyon bir potansiyeldir:
$$ f(\mathbf{x}) = \int_0^1 \mathbf{F}\big( \mathbf{c} + t(\mathbf{x} - \mathbf{c}) \big) \cdot (\mathbf{x} - \mathbf{c}) \, dt $$ {#eq:li-poincare}
Bu, $\mathbf{F}$'nin $\mathbf{c}$'den $\mathbf{x}$'e giden doğru parçası boyunca eğrisel integralidir.
:::

::: proof
Bir ötelemeden sonra $\mathbf{c} = \mathbf{0}$ alabiliriz. O zaman $\mathbf{x} \in U$ ve $0 \le t \le 1$ için $t\mathbf{x} \in U$ olur ve
$$ f(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt , \qquad \varphi(t, \mathbf{x}) = \sum_{j=1}^n F_j(t\mathbf{x}) \, x_j . $$
$\varphi$ fonksiyonu $[0, 1] \times U$ üzerinde süreklidir. Zincir kuralı ve çarpım kuralı gereğince $x_i$'ye göre kısmi türevi şudur:
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = \sum_{j=1}^n t \, \frac{\partial F_j}{\partial x_i}(t\mathbf{x}) \, x_j + F_i(t\mathbf{x}) , $$
bu da $[0, 1] \times U$ üzerinde süreklidir. Şimdi $\mathbf{F}$'nin kapalı olduğunu kullanırız: $\partial F_j / \partial x_i = \partial F_i / \partial x_j$. Böylece şu bulunur:
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = F_i(t\mathbf{x}) + t \sum_{j=1}^n \frac{\partial F_i}{\partial x_j}(t\mathbf{x}) \, x_j = \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) , $$
burada son adım, $t$'ye göre çarpım kuralı ve zincir kuralıdır. @lem:li-differentiate-under ve analizin ikinci temel teoremi (@thm:ftc-second) gereğince şu bulunur:
$$ \frac{\partial f}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) \, dt = 1 \cdot F_i(\mathbf{x}) - 0 \cdot F_i(\mathbf{0}) = F_i(\mathbf{x}) . $$
Lemma ayrıca bu kısmi türevlerin sürekli olduğunu söyler. Demek ki $f$, $C^1$ sınıfındandır ve $\nabla f = \mathbf{F}$.
:::

Bu teorem, Poincaré lemmasının bir özel hâlidir. @ex:li-test içindeki alan için, $\mathbf{c} = \mathbf{0}$ ile @eq:li-poincare şunu verir:
$$ f(x, y, z) = \int_0^1 \big( t^2 yz \cdot x + (t^2 xz + 2ty) \cdot y + t^2 xy \cdot z \big) \, dt = xyz + y^2 , $$
yani aynı potansiyel.

::: pitfall pit:li-closed-not-enough
Küme yıldız biçimli değilse kapalı bir alan korunumlu olmayabilir. Sonraki kısmın açı alanı $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde kapalıdır, ama birim çember boyunca eğrisel integrali 0 değil, $2\pi$'dir. Bu yüzden “kapalı, öyleyse korunumlu” sonucuna varmadan önce kümeyi kontrol edin.
:::

::: check chk:li-conservative
1. $(e^y, \, x e^y + 1)$ alanı $\mathbb{R}^2$ üzerinde korunumlu mu? Öyleyse bir potansiyel bulun.
2. $(x^2 y, \, x y^2)$ alanı $\mathbb{R}^2$ üzerinde korunumlu mu?
3. $\{(x, y) : y > x^2\}$ kümesi yıldız biçimli mi? Dışbükey mi?
:::
