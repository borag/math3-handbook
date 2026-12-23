---
title: "Öz dönüşük ve teğet koni"
source: content/G7-algebraic-varieties/09-blowing-up/03-blw-strict.md
source_hash: "e22769c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Patlatma üzerindeki eğriler

$p$, bir $S$ yüzeyinin pürüzsüz bir noktası olsun ve $\sigma : \widetilde{S} \to S$, $p$'deki patlatma olsun. $p$'den geçen bir $C$ eğrisi $\widetilde{S}$ üzerinde iki küme verir.

::: definition def:blw-transforms (Toplam ve öz dönüşük)
$C \subseteq S$, saf boyutu $1$ olan kapalı bir küme olsun. $\sigma^{-1}(C)$ kümesine $C$ için **toplam dönüşük** (total transform) denir. $\sigma^{-1}(C \setminus \{ p \})$'nin $\widetilde{S}$ içindeki $\widetilde{C}$ kapanışına $C$ için **öz dönüşük** (strict transform) denir.
:::

::: lean def:blw-transforms
:::

$p \in C$ ise toplam dönüşük $\widetilde{C} \cup E$'dir. Öz dönüşük aynı zamanda $C$ varyetesinin $p$'deki patlatmasıdır, çünkü ikisi de aynı grafiğin kapanışıdır.

Düzlemdeki bir eğri için öz dönüşüğü bir bölmeyle buluruz. $f \in k[x, y]$'nin orijindeki katlılığı $m$ olsun ve $f_j$'ler derecesi $j$ olan formlar olmak üzere $f = f_m + f_{m + 1} + \cdots$ olsun. Bir form $f_j(x, xy_1) = x^jf_j(1, y_1)$'i sağlar, dolayısıyla
$$ f(x, xy_1) = x^mf_1(x, y_1) , \qquad f_1 = f_m(1, y_1) + xf_{m + 1}(1, y_1) + x^2f_{m + 2}(1, y_1) + \cdots . $$ {#eq:blw-strict}
$f_1$ polinomuna $f$'nin birinci haritadaki öz dönüşüğü deriz. İkinci haritada aynı yolla $f(x_1y, y)$'yi $y^m$'ye böleriz.

::: proposition prop:blw-strict (Öz dönüşüğün denklemi) {lean="none: the strict transform in the first chart needs the factor x^m of f(x, xy) and the irreducibility of f_1, which Mathlib does not give as a short proof"}
$f \in k[x, y]$ sıfırdan farklı olsun, orijindeki katlılığı $m$ ve en düşük dereceli kısmı $f_m$ olsun.

1. $f$ indirgenemezse ve $x$'e bölünmüyorsa $f_1$ indirgenemezdir. Sıfırdan farklı her $g$ için $(fg)_1 = f_1g_1$'dir. $f$'nin katlı çarpanı yoksa $f_1$'in de yoktur.
2. Birinci haritada $V(f_1)$, $V(f)$ eğrisinin öz dönüşüğüdür.
3. Öz dönüşük $E$ ile, $f$'nin orijindeki teğet doğrularının yönlerinde kesişir. $q$, $E$'nin $y_1 = c$ olan noktası olsun. O zaman $m_q(f_1)$ en çok, $y = cx$ teğet doğrusunun $r$ katlılığıdır. $m_q(f_1) = r$ ise $E$, $f_1$'e $q$'da teğet değildir. $r = 1$ ise $q$, $f_1$'in pürüzsüz bir noktasıdır.
:::

::: proof
*Madde 1.* $f_m(1, y_1)$ polinomu $0$ değildir, dolayısıyla $x$, $f_1$'i bölmez. Katlılıklar toplanır ve bu, çarpım kuralını verir. $f$ indirgenemez olsun ve $x$'e bölünmesin. O zaman $f$, $k[x, 1/x, y] = k[x, 1/x, y_1]$ içinde indirgenemezdir. Orada $f_1 = x^{-m}f$, $f$'den bir tersinir eleman çarpanıyla ayrılır. $f_1$'in $k[x, y_1]$ içindeki bir çarpanlara ayrılışında, $x$'i tersinir yaptığımızda tersinir eleman olan bir çarpan vardır. Bu çarpan, bir sabit ile $x$'in bir kuvvetinin çarpımıdır, dolayısıyla bir sabittir. O hâlde $f_1$ indirgenemezdir. $f$'yi $f_1$ ve $m$'den, $x$'in bir kuvveti farkıyla, geri elde ederiz. Demek ki $f$'nin farklı indirgenemez çarpanlarının dönüşükleri farklıdır. $x$ çarpanının dönüşüğü $1$'dir.

*Madde 2.* $x \ne 0$ için $f_1 = 0$ ve $f(x, xy_1) = 0$ denklemleri denktir. $f_1$ bir sabit değilse $V(f_1)$'in saf boyutu $1$'dir. $x = 0$ doğrusuyla yalnızca $f_m(1, y_1)$'in, sonlu sayıda olan sıfırlarında kesişir. Demek ki $V(f_1)$'in hiçbir bileşeni $E$'nin içinde değildir ve $V(f_1)$, $E$'nin dışındaki parçasının kapanışıdır.

*Madde 3.* $f_1(0, y_1) = f_m(1, y_1)$ denklemi birinci iddiayı verir. $f_m(1, y_1)$'in $c$'deki sıfırının mertebesi $r$'dir. Şimdi $f_1(x, c + v)$'yi $x$ ve $v$'deki derecelerine göre sıralayın ve $x = 0$ koyun. Sonuç olan $f_1(0, c + v)$'nin bütün terimlerinin derecesi en az $m_q(f_1)$'dir, dolayısıyla $r \ge m_q(f_1)$'dir. Eşitlik geçerliyse $f_1$'in $q$'daki en düşük dereceli kısmı $x$'e bölünmez.
:::

::: example ex:blw-node-cusp (Düğüm ve sivri nokta)
$\operatorname{char} k \ne 2$ olsun. $f = y^2 - x^2 - x^3$ düğümlü eğrisi için $f_1 = y_1^2 - 1 - x$ elde ederiz. $E$'yi, her teğet doğru için bir tane olmak üzere, $y_1 = \pm 1$ iki noktasında keser.

$f = y^2 - x^3$ sivri noktalı eğrisi için $f_1 = y_1^2 - x$ elde ederiz. Bu eğri pürüzsüzdür. $E$'yi tek bir noktada, sivri noktanın $y = 0$ teğet doğrusunun katlılığı olan $2$ ile keser ve orada $E$'ye teğettir (@fig:blw-cusp).
:::

::: figure fig:blw-cusp {fig=g7-blw-cusp width=0.95}
$y^2 = x^3$ sivri noktalı eğrisi ve $x = y_1^2$ öz dönüşüğü. Sivri noktanın kendisi pürüzsüz bir nokta olur ve öz dönüşük orada $E$'ye değer.
:::

## Teğet koni

$\mathbb{A}^n$'deki bir varyetenin birçok denklemi vardır ve bunların hepsinin en düşük dereceli kısımlarını kullanırız. Bir $f \ne 0$ polinomu için $f_*$, $f$'nin orijindeki en düşük dereceli kısmı olsun.

::: definition def:blw-tangent-cone (Teğet koni)
$X \subseteq \mathbb{A}^n$ kapalı ve $0 \in X$ olsun. $X$ için $0$'daki **varyetenin teğet konisi** (tangent cone to a variety) şu kümedir:
$$ C_0X = \{ v \in \mathbb{A}^n : f_*(v) = 0 \text{, şunların hepsi için: } f \in I(X), \ f \ne 0 \} . $$
Başka bir $p \in X$ noktası için $p$'yi orijine öteleriz.
:::

::: lean def:blw-tangent-cone
:::

$C_0X$ kümesi $0$'ı ve $v$ ile birlikte $v$'nin bütün katlarını içerir. $T_0X$ teğet uzayının içindedir, çünkü $d_0f \ne 0$ ise $f_* = d_0f$'dir. Katlı çarpanı olmayan bir $f$ düzlem eğrisi için $I(X)$'in bütün elemanları $gf$ çarpımlarıdır ve $(gf)_* = g_*f_*$'dir. Demek ki $C_0X$, $f$'nin orijindeki teğet doğrularının birleşimidir.

::: theorem thm:blw-tangent-cone (İstisnai küme teğet konidir) {lean="none: Mathlib has no blow-up of a variety with its exceptional set, so its comparison with the tangent cone has no statement there"}
$X \subseteq \mathbb{A}^n$ kapalı ve $0 \in X$ olsun ve $E \subseteq \{ 0 \} \times \mathbb{P}^{n - 1}$, $X$'in $0$'daki patlatmasının istisnai kümesi olsun.

1. $E = \{ (0, [v]) : v \in C_0X, \ v \ne 0 \}$.
2. $X$ indirgenemezse ve boyutu $r \ge 1$ ise $E$'nin her bileşeninin boyutu $r - 1$, $C_0X$'in her bileşeninin boyutu $r$'dir.
3. $X$ indirgenemezse ancak ve ancak $C_0X = T_0X$ ise $0$, $X$'in pürüzsüz bir noktasıdır.
:::

::: proof
$\mathbb{P}^{n - 1}$'in $v_1 = 1$ haritasını kullanırız. Öteki haritalar benzerdir. Grafik üzerinde ve kapanışı üzerinde $x_j = x_1v_j$'dir. Demek ki bu harita üzerinde $\widetilde{X}$, koordinatları $x_1, v_2, \dots, v_n$ olan afin uzayın kapalı bir $\widetilde{X}_1$ alt kümesidir ve $E$, $x_1 = 0$ alt kümesidir. Grafiğin haritadaki noktaları $x_1 \ne 0$ olan noktalardır. $v = (1, v_2, \dots, v_n)$ yazarız.

*Madde 1, $\subseteq$.* $f_m = f_*$ ile $f = f_m + f_{m + 1} + \cdots \in I(X)$ olsun. Grafik üzerinde
$$ 0 = f(x_1v) = x_1^m \bigl( f_m(v) + x_1f_{m + 1}(v) + \cdots \bigr) . $$
Demek ki parantez grafik üzerinde, sonra da onun $\widetilde{X}_1$ kapanışı üzerinde sıfır olur. $x_1 = 0$ olan bir noktada bu $f_*(v) = 0$ der.

*Madde 1, $\supseteq$.* $b = (1, b_2, \dots, b_n)$ olsun ve $(0, [b]) \notin \widetilde{X}$ olduğunu varsayın. O zaman $\widetilde{X}_1$ üzerinde sıfır olan ve $g(0, b_2, \dots, b_n) \ne 0$ olan bir $g(x_1, v_2, \dots, v_n)$ polinomu vardır. $N$, $g$'nin $v_2, \dots, v_n$'ye göre derecesinden küçük olmasın. O zaman
$$ h = x_1^Ng \Bigl( x_1, \frac{x_2}{x_1}, \dots, \frac{x_n}{x_1} \Bigr) $$
bir polinomdur. $X$'in $x_1 \ne 0$ olan bütün noktalarında sıfır olur, dolayısıyla $x_1h \in I(X)$'tir. $g$'nin bir $x_1^iv^\alpha$ terimi $h$'de derecesi $N + i$ olan bir terim verir. Demek ki $x_1h$'nin en düşük dereceli kısmı $x_1^{N + 1}g(0, x_2/x_1, \dots, x_n/x_1)$'dir. $b$'deki değeri $g(0, b_2, \dots, b_n) \ne 0$'dır ve o hâlde $b \notin C_0X$'tir.

*Madde 2.* Burada $\widetilde{X}$ indirgenemezdir ve boyutu $r$'dir. $\widetilde{X}_1$ boş değilse indirgenemezdir ve boyutu $r$'dir ve grafik üzerinde $x_1 \ne 0$'dır. Demek ki $x_1 = 0$ alt kümesinin bileşenlerinin boyutu $r - 1$'dir (@thm:vdim-hypersurface). $E$ kümesi boş değildir: $\mathbb{P}^{n - 1}$ tam olduğundan (@thm:mrat-complete) $\sigma(\widetilde{X})$, $X$ içinde kapalıdır ve yoğun $X \setminus \{ 0 \}$ kümesini içerir. $C_0X$'in bileşenleri $E$'nin bileşenleri üzerindeki afin konilerdir ve bunların boyutu $r$'dir (@lem:vdim-cone).

*Madde 3.* $X = \{ 0 \}$ ise iki ifade de doğrudur. $r \ge 1$ olsun. $0$ noktası ancak ve ancak $\dim T_0X = r$ ise pürüzsüzdür. Bu durumda $C_0X$, boyutu $r$ olan bir doğrusal uzayın içinde boyutu $r$ olan kapalı bir alt kümedir, dolayısıyla $C_0X = T_0X$'tir. Tersine, bunlar eşitse madde 2 gereğince $\dim T_0X = r$'dir.
:::

::: example ex:blw-cone (Bir kuadrik koni)
$X = V(xz - y^2) \subseteq \mathbb{A}^3$ olsun. Denklem bir formdur, dolayısıyla $C_0X = X$'tir. $X$'i $0$'da patlatırız. $y = xy_1$ ve $z = xz_1$ olan haritada denklem $x^2z_1 = x^2y_1^2$ olur. Demek ki $\widetilde{X}$ orada $z_1 = y_1^2$ yüzeyidir ve bu yüzey, koordinatları $x, y_1$ olan $\mathbb{A}^2$'ye izomorftur. $z$'ye ait olan harita benzerdir. Üçüncü haritada $x_1z_1 = 1$'dir, dolayısıyla noktaları öteki iki haritada da bulunur. O hâlde $\widetilde{X}$ pürüzsüzdür. $E$ eğrisi $\mathbb{P}^2$ içindeki $xz = y^2$ koniğidir; koninin her doğrusu için tek bir noktası vardır (@fig:blw-cone). @exr:blw-cone-resolved alıştırmasında aynısı pürüzsüz bir düzlem eğrisi üzerindeki koni için gösterilir.
:::

::: figure fig:blw-cone {fig=g7-blw-cone width=0.95}
$\mathbb{R}$ üzerinde $xz = y^2$ konisi ve tepe noktasındaki patlatması. Koninin bütün doğruları tepe noktasından geçer. Patlatma üzerinde bunlar ayrıktır ve her biri $E$ eğrisini tek bir noktada keser.
:::

::: pitfall pit:blw-generators (Üreteçlerin en düşük dereceli kısımları yetmez)
$\operatorname{char} k \ne 2$ ve $X = V(x + y^2, \ x + z^2) \subseteq \mathbb{A}^3$ olsun. İki üretecin de en düşük dereceli kısmı $x$'tir ve bu bir düzlem tanımlar. Ama $X$ bir eğridir ve teğet konisinin boyutu $1$'dir. $y^2 - z^2$ farkı da $I(X)$'tedir. Demek ki $C_0X$, $x = 0$, $y = \pm z$ iki doğrusunun birleşiminin içindedir ve bu birleşime eşittir, çünkü $X$, teğet doğruları bunlar olan iki pürüzsüz eğriden oluşur.
:::

::: check chk:blw-strict
1. $f$'nin katlılığı $m$ olsun ve $x = 0$, $f$'nin orijindeki bir teğet doğrusu olmasın. Birinci harita neden öz dönüşüğün orijinin üzerindeki bütün noktalarını içerir?
2. Bir eğrinin orijindeki en düşük dereceli kısmı $x^2y$'dir. Öz dönüşüğü $E$ ile kaç noktada kesişir ve bunlardan hangileri kesinlikle pürüzsüzdür?
3. $V(z^2 - x^2y)$'nin orijindeki ve $(0, 1, 0)$ noktasındaki teğet konisini hesaplayın.
:::
