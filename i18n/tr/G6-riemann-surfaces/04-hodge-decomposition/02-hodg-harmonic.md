---
title: "Harmonik diferansiyeller"
source: content/G6-riemann-surfaces/04-hodge-decomposition/02-hodg-harmonic.md
source_hash: "92cc1797"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın gösterdiği gibi, kompakt bir yüzey üzerinde harmonik bir fonksiyon sabittir. Demek ki kompakt bir yüzey üzerinde doğru nesneler harmonik fonksiyonlar değil, $u$ harmonik olmak üzere yerel olarak $du$ olan formlardır. Aksini söylemedikçe bu bölümdeki bütün formlar pürüzsüzdür ve karmaşık katsayılıdır.

## Tanım

::: definition def:hodg-harmonic-differential (Harmonik diferansiyel) {lean="none: Mathlib has no differential forms on a manifold, and no exterior derivative or star operator on them"}
$X$ bir Riemann yüzeyi olsun. $X$ üzerinde şunları sağlayan pürüzsüz bir $\omega$ $1$-formuna $X$ üzerinde **harmonik diferansiyel** (harmonic differential) denir:

$$ d\omega = 0 \qquad \text{ve} \qquad d \star \omega = 0 . $$ {#eq:hodg-harmonic}
:::

Bir haritada $\omega = P \, dx + Q \, dy$ olsun; o zaman $\star \omega = - Q \, dx + P \, dy$'dir. Buradan $d\omega = (Q_x - P_y) \, dx \wedge dy$ ve $d \star \omega = (P_x + Q_y) \, dx \wedge dy$ olur. Demek ki $\omega$ ancak ve ancak şu durumda harmoniktir:

$$ P_y = Q_x \qquad \text{ve} \qquad P_x = - Q_y . $$ {#eq:hodg-harmonic-chart}

$P$ ve $Q$ gerçek olduğunda bunlar $P - iQ$ için Cauchy-Riemann denklemleridir. Harmonik bir diferansiyel $P_{xx} + P_{yy} = - Q_{yx} + Q_{xy} = 0$'ı da sağlar ve aynı biçimde $Q$ harmoniktir.

::: proposition prop:hodg-harmonic-local (Yerel biçim) {lean="none: the statement uses harmonic differentials on a surface, which Mathlib does not have"}
$X$ üzerindeki pürüzsüz bir $\omega$ $1$-formu ancak ve ancak $X$'in her noktasının bir $U$ komşuluğu ve $U$'da tanımlı, $U$ üzerinde $\omega = du$ olan karmaşık harmonik bir $u$ fonksiyonu varsa harmoniktir.
:::

::: proof
Bir haritadaki pürüzsüz bir $u$ fonksiyonu için $d \star du = (u_{xx} + u_{yy}) \, dx \wedge dy$'dir. $u$ harmonik olmak üzere $\omega = du$ ise $d\omega = 0$ ve $d \star \omega = 0$'dır. Tersine, $\omega$ harmonik olsun. Gerçek ve sanal kısımları için Poincaré lemması (@thm:drc-poincare-lemma) gereğince kapalı $\omega$ formu bir harita diski üzerinde pürüzsüz bir $u$ için $du$'dur. O zaman $0 = d \star du$, $u$'nun harmonik olduğunu söyler.
:::

Her noktanın yakınında gerçek harmonik bir $u$, holomorf bir fonksiyonun gerçek kısmıdır (@thm:harm-conjugate-exists). Bu yalnızca yerel olarak geçerlidir. $\mathbb{C} \setminus \{ 0 \}$ üzerinde $\log |z|$ fonksiyonu harmoniktir ve orada holomorf bir fonksiyonun gerçek kısmı değildir.

::: lemma lem:hodg-harmonic-constant (Kompakt bir yüzey üzerinde harmonik fonksiyonlar)
Kompakt bir Riemann yüzeyi üzerindeki harmonik bir fonksiyon sabittir.
:::

::: proof
Gerçek ve sanal kısımlar harmoniktir, bu yüzden $u$ gerçek olsun. $X$ kompakt olduğundan $u$ maksimumu olan $M$'ye ulaşır. $\{ u = M \}$ kümesi kapalıdır ve boş değildir. Açıktır da: $u(p) = M$ ise $p$'deki bir harita diskinde maksimum ilkesi (@thm:harm-maximum) bu disk üzerinde $u = M$ olduğunu gösterir. $X$ bağlantılı olduğundan $X$ üzerinde $u = M$'dir.
:::

::: lean lem:hodg-harmonic-constant
:::

Demek ki kompakt bir yüzey üzerinde, global bir $f$ fonksiyonu için $df$ olan harmonik bir diferansiyel $0$'dır. Kompakt bir yüzeyin harmonik diferansiyelleri fonksiyonlar yoluyla değil, periyotları yoluyla bulunur.

## Holomorf ve antiholomorf parçalar

@prop:sdf-star-conformal gereğince $\star$, $(1, 0)$ tipindeki formları $-i$ ile, $(0, 1)$ tipindeki formları $i$ ile çarpar. Demek ki bir $\omega$ $1$-formunun iki parçası şunlardır:

$$ \omega^{1, 0} = \tfrac{1}{2} (\omega + i \star \omega) , \qquad \omega^{0, 1} = \tfrac{1}{2} (\omega - i \star \omega) . $$ {#eq:hodg-parts-star}

::: proposition prop:hodg-harmonic-split (Harmonik, holomorf artı antiholomorftur) {lean="none: the statement uses harmonic differentials and the star operator on a surface, which Mathlib does not have"}
$X$ üzerindeki pürüzsüz bir $\omega$ $1$-formu ancak ve ancak $\alpha, \beta \in \Omega(X)$ olmak üzere $\omega = \alpha + \bar\beta$ ise harmoniktir. $\alpha$ ve $\beta$ formları biriciktir. $\omega$ harmonik ise $\star \omega$ ve $\bar\omega$ da harmoniktir.
:::

::: proof
$\omega$ harmonik olsun. @eq:hodg-parts-star gereğince $\omega^{1, 0}$ formu kapalıdır, dolayısıyla @thm:sdf-closed gereğince $\alpha = \omega^{1, 0}$, $\Omega(X)$ içindedir. Aynı biçimde $\omega^{0, 1}$ kapalıdır ve onun $\beta$ eşleniği $(1, 0)$ tipinde kapalı bir formdur, dolayısıyla $\beta \in \Omega(X)$'tir.

Tersine, $\alpha \in \Omega(X)$ olsun. O zaman aynı teorem gereğince $d\alpha = 0$ ve $d \star \alpha = - i \, d\alpha = 0$'dır, dolayısıyla $\alpha$ harmoniktir. @eq:hodg-harmonic denklemleri doğrusaldır ve $\star \bar\omega = \overline{\star \omega}$'dır; dolayısıyla $\omega$ harmonik olduğunda $\bar\omega$ da harmoniktir ve $\alpha + \bar\beta$ harmoniktir. $\alpha$'nın tipi $(1, 0)$ ve $\bar\beta$'nın tipi $(0, 1)$ olduğundan bunlar $\omega$'nın biricik olan iki parçasıdır. Son olarak, $\omega$ kapalı olduğunda $\star \star \omega = - \omega$ da kapalıdır, dolayısıyla $\star \omega$ harmoniktir.
:::

Örneğin $\mathbb{P}^1$'in $0$'dan başka holomorf diferansiyeli yoktur (@prop:sdf-sphere-dz). Demek ki $0$'dan başka harmonik diferansiyeli de yoktur. @ex:hodg-l-shape örneğindeki $X_{a, b}$ yüzeyinin $dz$ ve $d\bar z$, dolayısıyla da $dx$ ve $dy$ harmonik diferansiyelleri vardır. Bunların iki boyutu daha olduğunu göreceğiz.

::: proposition prop:hodg-torus (Bir simit üzerinde harmonik diferansiyeller) {lean="none: Mathlib has no de Rham cohomology and no differential forms on a manifold"}
$X = \mathbb{C}/\Lambda$ üzerindeki harmonik diferansiyeller, $a, b \in \mathbb{C}$ olmak üzere $a \, dx + b \, dy$ formlarıdır. $H^1(X; \mathbb{C})$'deki her sınıf bunlardan tek birini içerir.
:::

::: proof
$dx$ ve $dy$ formları ötelemeler altında değişmezdir, dolayısıyla $X$ üzerinde formlardır ve harmoniktirler. @prop:sdf-torus-dz gereğince her $\alpha \in \Omega(X)$, $c \in \mathbb{C}$ olmak üzere $c \, dz$'dir. @prop:hodg-harmonic-split gereğince harmonik diferansiyeller $c \, dz + c' \, d\bar z$'lerdir ve bunlar $dx$ ile $dy$'nin bileşimleridir (@fig:hodg-harmonic-torus).

$H^1(X; \mathbb{C})$ uzayının boyutu $2$'dir (@prop:drc-torus). $a \, dx + b \, dy$ formunun, $0$'dan $\lambda \in \Lambda$'ya giden doğru parçası boyunca periyodu $a \operatorname{Re} \lambda + b \operatorname{Im} \lambda$'dır. Bu, $\mathbb{R}$ üzerinde bağımsız iki $\lambda$ için $0$ ise $a = b = 0$'dır. Demek ki harmonik diferansiyellerden $H^1(X; \mathbb{C})$'ye giden dönüşüm, boyutu $2$ olan uzaylar arasında birebirdir ve bu yüzden birebir örtendir.
:::

Burada $H^1(X; \mathbb{C})$, $f$ karmaşık olmak üzere $df$ formları modülünde kapalı karmaşık $1$-formların uzayıdır. Karmaşık bir form ancak ve ancak gerçek ve sanal kısımları kapalı ise kapalıdır ve ancak ve ancak bunlar tam ise tamdır; dolayısıyla $\dim_{\mathbb{C}} H^1(X; \mathbb{C}) = \dim_{\mathbb{R}} H^1(X)$'tir.

::: figure fig:hodg-harmonic-torus {fig=g6-hodg-harmonic-torus width=0.92}
Kare simit üzerinde, birim kare üzerine çizilmiş üç kapalı form. Bir noktadaki okun bileşenleri $P \, dx + Q \, dy$'nin $P$ ve $Q$'sudur. (a) Harmonik $dx$ formu. (b) Harmonik $dy = \star dx$ formu. (c) $f = \frac{1}{8} \sin(2 \pi x) \cos(2 \pi y)$ olmak üzere $dx + df$ formu. Periyotları $dx$'inkilerle aynıdır, normu daha büyüktür.
:::

## Bir sınıftaki en kısa form

::: example ex:hodg-shortest (Kare simit üzerinde en küçük norm)
$X = \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ olsun ve $f$, $X$ üzerinde pürüzsüz bir fonksiyon olsun. Fubini teoremi ve $f$'nin periyodikliği gereğince $\langle df, dx \rangle = \int_0^1 \int_0^1 f_x \, dx \, dy = 0$'dır. Demek ki

$$ \| dx + df \|^2 = \| dx \|^2 + \| df \|^2 \ge \| dx \|^2 = 1 . $$

Periyotları $dx$'inkiler olan bütün kapalı formlar $dx + df$ biçimindedir. Demek ki $dx$, sınıfındaki en kısa formdur. @fig:hodg-harmonic-torus içindeki $f$ için $f_x = \frac{\pi}{4} \cos(2 \pi x) \cos(2 \pi y)$ ve $f_y = - \frac{\pi}{4} \sin(2 \pi x) \sin(2 \pi y)$'dir. Her karenin ortalaması $\frac{\pi^2}{16} \cdot \frac{1}{4}$'tür, dolayısıyla $\| df \|^2 = \pi^2/32 \approx 0.31$'dir.
:::

Her kompakt yüzey için örüntü budur. Bir sınıfın harmonik formu, o sınıfta normu en küçük olan kapalı formdur, yani $0$'dan bütün $\omega + df$'lerin kümesine inen dikmenin ayağıdır. Dikme ayaklarını bulmak için bir tam uzaya ihtiyacımız var.

::: check chk:hodg-harmonic
1. $x \, dx - y \, dy$, $\mathbb{C}$ üzerinde harmonik midir? $x \, dy$ harmonik midir? $y \, dx + x \, dy$ harmonik midir?
2. $\mathbb{C}$ üzerindeki $dx$'i, $\alpha$ ve $\beta$ holomorf diferansiyeller olmak üzere $\alpha + \bar\beta$ olarak yazın.
3. $\mathbb{C} \setminus \{ 0 \}$ üzerinde $\omega = d \log |z|$ olsun. $\star \omega$'yı ve $\omega^{1, 0}$ holomorf parçasını bulun.
:::
