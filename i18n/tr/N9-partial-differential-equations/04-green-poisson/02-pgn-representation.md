---
title: "Green özdeşlikleri ve Green fonksiyonu"
source: content/N9-partial-differential-equations/04-green-poisson/02-pgn-representation.md
source_hash: "c3b4339e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki özdeşlik

Bu parçada $U$ sınırlıdır ve sınırı pürüzsüzdür, dolayısıyla @eq:plp-divergence diverjans teoremi geçerlidir. $u$ ve $v$, $\bar U$'yu içeren bir açık küme üzerinde $C^2$ sınıfından olsun. $v \nabla u$ alanının diverjansı $v \Delta u + \nabla v \cdot \nabla u$'dur. Diverjans teoremi Green'in birinci özdeşliğini verir:
$$ \int_U (v \Delta u + \nabla v \cdot \nabla u) \, dx = \int_{\partial U} v \, \partial_\nu u \, dS . $$ {#eq:pgn-green-first}
$u$ ile $v$'nin yerlerini değiştirin ve çıkarın. İki gradyanlı terimler birbirini götürür ve bu, Green'in ikinci özdeşliğidir:
$$ \int_U (v \Delta u - u \Delta v) \, dx = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$ {#eq:pgn-green-second}

Bir boyutta ikinci özdeşlik $\int_a^b (v u'' - u v'') \, dx = [v u' - u v']_a^b$'dir; N4 sınır değer problemlerini bu özdeşlik üzerine kurmuştu.

## Temsil formülü

İkinci özdeşlikte $v(y) = \Phi(y - x)$ koyuyoruz. Bu $v$, $y = x$ dışında harmoniktir. Bu yüzden, @fig:pgn-excised içindeki gibi, $x$ çevresindeki küçük bir yuvarı çıkarırız. Yuvarın sınırı $u(x)$ değerini verir.

::: theorem thm:pgn-representation (Temsil formülü) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
$U$, $\mathbb{R}^n$'de sınırı pürüzsüz olan sınırlı bir açık küme olsun ve $u$, $\bar U$'yu içeren bir açık küme üzerinde $C^2$ sınıfından olsun. O zaman her $x \in U$ için şu geçerlidir:
$$ u(x) = \int_U \Phi(y - x) \big( {-\Delta u}(y) \big) \, dy + \int_{\partial U} \Big( \Phi(y - x) \, \partial_\nu u(y) - u(y) \, \partial_\nu \Phi(y - x) \Big) \, dS(y) . $$ {#eq:pgn-representation}
Burada $\partial_\nu \Phi(y - x)$, $y$'ye göre normal türevdir.
:::

::: figure fig:pgn-excised {fig=n9-pgn-excised width=0.6}
$x$ çevresindeki küçük bir yuvarı çıkarılmış $U$ bölgesi. Kalan kümenin dışa doğru normali, küçük küre üzerinde yuvarın içine doğrudur. $\varepsilon$ yarıçapı $0$'a yakınsarken küçük küre üzerindeki integral $-u(x)$'e yakınsar.
:::

::: proof
*Adım 1: bir yuvarı çıkarmak.* $\bar B(x, \varepsilon) \subset U$ ve $V_\varepsilon = U \setminus \bar B(x, \varepsilon)$ olsun. Bu kümenin sınırı pürüzsüzdür ve $\partial U$ ile küçük küreden oluşur. $\bar V_\varepsilon$'u içeren bir açık küme üzerinde $v(y) = \Phi(y - x)$ fonksiyonu $C^2$ sınıfındandır ve $\Delta v = 0$'dır. $V_\varepsilon$ üzerindeki ikinci özdeşlik şunu verir:
$$ \int_{V_\varepsilon} v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS + \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS . $$

*Adım 2: küçük küre.* $M$, $\bar U$ üzerinde $|\nabla u|$ için bir sınır olsun. $v$ küre üzerinde sabit olduğundan oradaki birinci terimin mutlak değeri en çok $M |\Phi(\varepsilon e_1)| \, n\omega_n \varepsilon^{n-1}$'dir. Bu, @thm:pgn-newtonian teoreminin ispatındaki gibi $0$'a yakınsar. İkinci terimde $\nu$, $x$'e doğrudur, dolayısıyla @eq:pgn-gradient gereğince $\partial_\nu v = \frac{1}{n\omega_n \varepsilon^{n-1}}$'dir. Demek ki ikinci terim $-M_u(x, \varepsilon)$'dur ve $-u(x)$'e yakınsar.

*Adım 3: hacim integrali.* $\Delta u$ fonksiyonu $\bar U$ üzerinde sınırlıdır ve $v$, $U$ üzerinde integrallenebilirdir. Baskın yakınsaklık gereğince $V_\varepsilon$ üzerindeki integral, $U$ üzerindeki integrale yakınsar. Demek ki şu geçerlidir:
$$ \int_U v \Delta u \, dy = \int_{\partial U} (v \, \partial_\nu u - u \, \partial_\nu v) \, dS - u(x) , $$
iddia da budur.
:::

$u$, $\partial U$'nun yakınında sıfırsa yalnızca birinci integral kalır ve formül yine @eq:pgn-delta olur. $u$ harmonikse yalnızca ikincisi kalır.

::: pitfall pit:pgn-too-many-data (Formül bir çözüm değildir)
Harmonik $u$ için formül, sınırda $u$'yu ve $\partial_\nu u$'yu gerektirir. @cor:plp-uniqueness gereğince $u$'nun değerleri $u$'yu zaten belirler, dolayısıyla $\partial_\nu u$'yu da belirler. Şimdi sağ tarafa birbirine uymayan iki fonksiyon koyun. Sonuç $U$'da harmoniktir, ama sınırdaki değerleri ile normal türevinin ikisi birden verilenler değildir.
:::

## Green fonksiyonu

Bilinmeyen $\partial_\nu u$'yu ortadan kaldırmak için $\Phi(y - x)$'in yerine, tekilliği aynı olan ve sınırda $0$ olan bir fonksiyon koyarız.

::: definition def:pgn-green (Laplace operatörünün Green fonksiyonu)
$U$ sınırlı bir açık küme olsun. Her $x \in U$ için, $\bar U$ üzerinde sürekli, $U$ üzerinde harmonik ve $y \in \partial U$ için $\Phi(y - x)$'e eşit olan bir $h_x$ fonksiyonunun var olduğunu varsayalım. O zaman $U$ için **Laplace operatörünün Green fonksiyonu** (Green's function of the Laplacian) şudur:
$$ G(x, y) = \Phi(y - x) - h_x(y) , \qquad x \in U , \ y \in \bar U , \ y \ne x . $$ {#eq:pgn-green}
:::

::: lean def:pgn-green
:::

Kesin konuşursak bu, sınırda $0$ değeriyle $-\Delta$'nın Green fonksiyonudur. Sınır $0$'da tutulduğunda, $x$'teki bir birim kaynağın $y$'de oluşturduğu sıcaklıktır. Elektrikte $\partial U$, $0$ potansiyelinde bir iletkendir ve $-h_x$, $x$'in onun üzerine çektiği yükün potansiyelidir. Her $x$ için $h_x$ fonksiyonu, sürekli verilerle bir Dirichlet problemini çözer. Demek ki $U$ üzerinde Dirichlet problemi bütün sürekli veriler için çözülebiliyorsa $U$'nun bir Green fonksiyonu vardır. Bir yuvar için $G$'yi @sec:pgn-ball kısmında buluyoruz. @sec:pgn-perron genel kümeleri ele alır; @cor:pgn-green-exists oradaki koşulu verir.

::: example ex:pgn-interval (Bir boyut)
$n = 1$ ve $U = (0, 1)$ için $\Phi(y - x)$'in rolünü $-\frac12 |y - x|$ fonksiyonu üstlenir, çünkü türevi $x$'te $-1$ kadar sıçrar. Harmonik fonksiyonlar afin fonksiyonlardır ve $h_x(y) = -\frac12 (x + y) + xy$, $y = 0$ ve $y = 1$'de doğru değerleri alır. Demek ki şu elde edilir:
$$ G(x, y) = \tfrac12 (x + y) - \tfrac12 |y - x| - xy = \min(x, y) - xy , $$
bu da N4'ün çadırıdır (@ex:bvp-green-tent).
:::

Şimdi $\partial U$ pürüzsüz olsun ve $h_x$'in, $\bar U$'yu içeren bir açık küme üzerinde $C^2$ sınıfından olduğunu varsayalım. O zaman $u$ ve $v = h_x$ için ikinci özdeşlik şudur:
$$ 0 = -\int_U h_x \Delta u \, dy + \int_{\partial U} (h_x \, \partial_\nu u - u \, \partial_\nu h_x) \, dS . $$
Bunu @eq:pgn-representation eşitliğinden çıkarıyoruz. $\partial U$ üzerinde $h_x$ fonksiyonu $\Phi(y - x)$'e eşittir, dolayısıyla $\partial_\nu u$'lu terimler birbirini götürür. $U$ üzerinde $-\Delta u = f$ ve $\partial U$ üzerinde $u = g$ için sonuç şudur:
$$ u(x) = \int_U G(x, y) f(y) \, dy - \int_{\partial U} g(y) \, \partial_\nu G(x, y) \, dS(y) . $$ {#eq:pgn-green-solution}

Bu formül, $\bar U$ çevresindeki bir açık küme üzerinde $C^2$ sınıfından olan bir $u$ çözümü varsa $u$'nun ne olması gerektiğini söyler. Bir çözümün var olduğunu ispatlamaz. Bir yuvar ve $f = 0$ için, ikinci integralin her sürekli $g$ için bir çözüm olduğunu ispatlayacağız.

::: proposition prop:pgn-symmetry (Green fonksiyonunun özellikleri) {lean="none: needs the Green identities on a bounded domain with a C1 boundary, which Mathlib does not have"}
$U$, bir $G$ Green fonksiyonu olan sınırlı bir açık küme olsun.

1. $U$'nun yalnızca bir Green fonksiyonu vardır.
2. $G(x, y) \ge 0$'dır. $U$ bağlantılıysa $U$'daki bütün $x \ne y$ için $G(x, y) > 0$'dır.
3. $\partial U$ pürüzsüz olsun ve her $h_x$, $\bar U$'yu içeren bir açık küme üzerinde $C^2$ sınıfından olsun. O zaman $U$'daki bütün $x \ne y$ için $G(x, y) = G(y, x)$'tir.
:::

@exr:pgn-symmetry ispatı ister. $U$ bağlantılı değilse bir bileşendeki bir kaynak ötekileri ısıtmaz ve farklı bileşenlerdeki $x$ ve $y$ için $G(x, y) = 0$'dır.

Simetrinin şaşırtıcı bir anlamı vardır. $x$'teki bir kaynak $y$ noktasını, aynı kaynağın $y$'deyken $x$'i ısıtacağı kadar ısıtır. Bu, $x$ dar bir koyda, $y$ ortada olsa bile geçerlidir.

$n \ge 3$ için $\Phi$ fonksiyonu $\partial U$ üzerinde pozitiftir, dolayısıyla $h_x \ge 0$'dır ve şu geçerlidir:
$$ 0 \le G(x, y) \le \Phi(y - x) . $$ {#eq:pgn-green-bound}
Soğuk bir duvar sıcaklığı ancak düşürebilir.

::: check chk:pgn-representation
1. @eq:pgn-green-first özdeşliğinde $v = 1$ koyun. $U$ üzerinde $-\Delta u = f$ ve $\partial U$ üzerinde $\partial_\nu u = h$ için bu, $f$ ve $h$ üzerine hangi koşulu verir?
2. $u$, $\bar B(x, r)$'yi içeren bir açık küme üzerinde harmonik olsun. Ortalama değer özelliğini yeniden ispatlamak için @eq:pgn-representation formülünü $B(x, r)$ üzerinde kullanın.
3. $U_1 \subset U_2$, Green fonksiyonları $G_1$ ve $G_2$ olan sınırlı kümeler olsun. $U_1$'deki $x \ne y$ için hangisi daha büyüktür?
:::
