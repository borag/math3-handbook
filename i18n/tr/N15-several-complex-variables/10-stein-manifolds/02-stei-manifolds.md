---
title: "Karmaşık manifoldlar"
source: content/N15-several-complex-variables/10-stein-manifolds/02-stei-manifolds.md
source_hash: "37d39027"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{zw = 1\}$ eğrisinin $z$ koordinatı vardır, $\mathbb{P}^1$ doğrusu ise iki koordinat gerektirir: $z$ ve $1/z$. Karmaşık manifold, böyle koordinatları olan bir uzaydır. İki haritanın koordinatlarının holomorf fonksiyonları aynı olmalıdır.

::: definition def:stei-complex-manifold (Karmaşık manifold) {lean="none: Mathlib has complex manifolds as smooth manifolds over the complex numbers, without a name of their own"}
$n \ge 0$ olsun. $n$ boyutlu bir **karmaşık manifold** (complex manifold), sayılabilir tabanı olan ve *harita* denen $\varphi_i : U_i \to \varphi_i(U_i)$ homeomorfizmalarından bir ailesi olan bir $X$ Hausdorff uzayıdır. Burada açık $U_i$ kümeleri $X$'i örter, $\varphi_i(U_i)$ kümeleri $\mathbb{C}^n$'de açıktır ve şu *geçiş dönüşümleri*
$$ \varphi_i \circ \varphi_j^{-1} : \varphi_j(U_i \cap U_j) \to \varphi_i(U_i \cap U_j) $$ {#eq:stei-change}
biholomorftur.
:::

Açık bir $U \subseteq X$ kümesi üzerindeki bir $f$ fonksiyonuna, her $f \circ \varphi_i^{-1}$ holomorfsa *holomorf* denir. @eq:stei-change gereğince bunu her noktanın çevresinde bir haritada test etmek yeterlidir. Karmaşık manifoldların bir *holomorf dönüşümü* $F : X \to Y$, haritalarda holomorf olan sürekli bir dönüşümdür. Tersi holomorf olan birebir örten bir holomorf dönüşüme *biholomorf* denir. $X$'in bir açık kümesinden $\mathbb{C}^n$'nin bir açık kümesine giden her biholomorf dönüşüm haritalara eklenebilir ve ona da harita deriz. $k$ boyutlu *kapalı bir altmanifold* $Y \subseteq X$, her haritadaki parçası @def:hsev-submanifold anlamında $k$ boyutlu bir karmaşık altmanifold olan kapalı bir alt kümedir. $z_1, \dots, z_k$'nin @eq:hsev-flat içinde verdiği haritalarla bir karmaşık manifolddur.

Bölüm 7-9'daki filizler, analitik kümeler ve koherent demetler hakkındaki bütün ifadeler yereldir ya da haritalarda ispatlanmıştır, dolayısıyla $X$ üzerinde geçerlidir. @def:ochr-space anlamında $X$, $\mathcal{O}_X$ demetiyle, bir karmaşık analitik uzaydır. $X$'in bütün bileşenlerinin boyutu aynı $n$'dir ve bunlardan en çok sayılabilir çoklukta vardır. Karmaşık yapısı olmadan $X$, $2n$ boyutlu bir [[smooth-manifold|pürüzsüz manifolddur]].

::: example ex:stei-manifolds (Dört manifold)
1. *Altmanifoldlar.* $f \in \mathcal{O}(\Omega)$, açık bir $\Omega \subseteq \mathbb{C}^n$ üzerinde, her sıfırında diferansiyeli sıfırdan farklı olan bir fonksiyon olsun. @prop:hsev-equations gereğince $\{f = 0\}$ kümesi $n - 1$ boyutlu kapalı bir altmanifolddur. $\{zw = 1\}$ eğrisi böyledir. $z$ fonksiyonu onu biholomorf olarak $\mathbb{C} \setminus \{0\}$ üzerine götürür.
2. *Projektif uzay.* $\mathbb{P}^n$, $\mathbb{C}^{n + 1}$'de $0$'dan geçen doğruların kümesidir. $z = (z_0, \dots, z_n)$'den geçen doğru $[z_0 : \dots : z_n]$ noktasıdır. $U_i = \{z_i \ne 0\}$ üzerinde $j \ne i$ olan $n$ tane $z_j/z_i$ oranı, $\mathbb{C}^n$ üzerine bir haritadır. Geçiş dönüşümleri $z_j/z_i = (z_j/z_k)/(z_i/z_k)$ ile verilir. $\mathbb{C}^{n + 1}$'in birim küresi $\mathbb{P}^n$ üzerine gider, dolayısıyla $\mathbb{P}^n$ kompakttır. Farklı iki nokta, bir $\ell$ doğrusal formuyla, ortak bir $\{\ell \ne 0\}$ kümesinde bulunur. Bu küme yine $\mathbb{C}^n$'nin bir kopyasıdır, dolayısıyla $\mathbb{P}^n$ bir Hausdorff uzayıdır. $\mathbb{C}^n$'nin $n + 1$ kopyası onu örttüğünden sayılabilir bir tabanı vardır.
3. *Simitler.* $\Lambda \subseteq \mathbb{C}^n$, $\mathbb{C}^n$'nin $\mathbb{R}$ üzerinde bir tabanı olan $2n$ vektörün tam sayı katsayılı bileşimlerinin grubu olsun. $\mathbb{C}^n/\Lambda$ bölüm uzayı kompakttır, çünkü kapalı bir paralelyüz onun üzerine gider. $2n$ vektör gerçek taban olarak alınınca bu $(\mathbb{R}/\mathbb{Z})^{2n}$'dir, dolayısıyla sayılabilir tabanlı bir Hausdorff uzayıdır. İzdüşümün yerel tersleri haritalardır ve geçiş dönüşümleri ötelemelerdir.
4. *Polidisk ve yuvar.* $\mathbb{C}^n$'deki her açık küme, bir haritası olan bir karmaşık manifolddur. @thm:hsev-poincare gereğince $\mathbb{C}^2$'deki birim yuvar ile birim polidisk biholomorf değildir.
:::

::: proposition prop:stei-constant (Kompakt manifoldlar üzerinde fonksiyonlar) {lean="none: Mathlib has it as MDifferentiable.exists_eq_const_of_compactSpace"}
$X$ kompakt ve bağlantılı bir karmaşık manifold olsun. O zaman $X$ üzerindeki her holomorf fonksiyon sabittir.
:::

::: proof
Sürekli $|f|$ fonksiyonunun $X$ üzerinde bir $M$ maksimumu vardır; bu, $a$'da alınsın. $E = \{x \in X : f(x) = f(a)\}$ olsun. Bu küme kapalıdır ve boş değildir. $x \in E$ olsun ve $x$'in bir komşuluğunu bir yuvar üzerine götüren, $x$ çevresinde bir harita alın. Orada $|f|$, $M$ maksimumunu $x$'te alır. Maksimum ilkesi (@thm:hsev-maximum) gereğince $f$ bu komşulukta sabittir, dolayısıyla $E$ açıktır. $X$ bağlantılı olduğundan $E = X$'tir.
:::

Demek ki $\mathbb{C}^N$'nin kompakt ve kapalı bir altmanifoldu sonlu bir kümedir, çünkü $\mathbb{C}^N$'nin koordinatları onun her bileşeni üzerinde sabittir.

## Formlar

$X$ üzerinde G4'ün pürüzsüz diferansiyel formları vardır. Bir form her haritada $(p, q)$ türündense $(p, q)$ *türündendir*. @prop:hsev-dbar önermesinin 3. maddesi gereğince holomorf bir dönüşümle geri çekme türü korur ve $\bar\partial$ ile değişmelidir. Geçiş dönüşümleri böyle dönüşümlerdir. Demek ki tür ve $\bar\partial\omega$ formu haritaya bağlı değildir ve $X$ üzerinde $\bar\partial\bar\partial = 0$ geçerlidir. $(p, q)$ türünden pürüzsüz formların demeti için $\mathcal{E}^{p, q}$, *holomorf* olanların, yani $\bar\partial\omega = 0$ olanların demeti için $\Omega^p \subseteq \mathcal{E}^{p, 0}$ yazarız. Bir haritada bunlar, holomorf $f_I$'lerle $\sum_{|I| = p} f_I \, dz_I$ formlarıdır. Demek ki $\Omega^p$ yerel olarak $\mathcal{O}$'nun bir kuvvetine izomorftur ve koherent bir demettir.

$X$ üzerinde bir *Kähler formu*, 2. dereceden kapalı bir gerçek $\omega$ formudur ve her haritada şu biçimdedir:
$$ \omega = \frac{i}{2}\sum_{j, k} h_{jk} \, dz_j \wedge d\bar z_k $$ {#eq:stei-kahler}
Burada $(h_{jk})$, her noktada pozitif tanımlı bir Hermitsel matristir. $\mathbb{C}^n$ üzerinde $j = k$ için $h_{jk} = 1$, aksi hâlde $0$ alın. Bu form ötelemeler altında değişmez, dolayısıyla her $\mathbb{C}^n/\Lambda$ simidinin bir Kähler formu vardır. $C \subseteq X$, 1 boyutlu, boş olmayan kompakt bir altmanifold olsun ve her haritada $z = x + iy$ için $dx \wedge dy$'nin yönünü taşısın. $C$'nin bir haritasında $\omega$ formu, $h > 0$ ile $h \, dx \wedge dy$'dir, dolayısıyla şu geçerlidir:
$$ \int_C \omega > 0 . $$ {#eq:stei-area}

::: example ex:stei-hopf (Hopf yüzeyi)
$X$, $\mathbb{C}^2 \setminus \{0\}$'ın, $k \in \mathbb{Z}$ için $x$ ile $2^kx$'in aynı nokta olduğu bölüm uzayı olsun. Bu, @fig:stei-hopf içindeki uzay, yani *Hopf yüzeyi*dir. Şu dönüşüm
$$ \mathbb{C}^2 \setminus \{0\} \to S^3 \times \mathbb{R} , \qquad x \mapsto \bigl(x/|x|, \, \log_2|x|\bigr) $$ {#eq:stei-hopf}
$x \mapsto 2x$'i $(u, t) \mapsto (u, t + 1)$'e götüren bir difeomorfizmadır. Demek ki $X$, $S^3 \times \mathbb{R}/\mathbb{Z}$'ye, yani $S^3 \times S^1$'e difeomorftur. Özel olarak $X$, sayılabilir tabanlı, kompakt ve bağlantılı bir Hausdorff uzayıdır. $x \ne 0$ için $B$, $x$ merkezli ve $|x|/4$ yarıçaplı yuvar olsun. Noktalarının normları $\frac{3}{4}|x|$ ile $\frac{5}{4}|x|$ arasındadır, dolayısıyla $k \ne 0$ için $B$ ile $2^kB$ ayrıktır. Buna göre izdüşüm $B$ üzerinde birebirdir ve böyle yuvarlar üzerindeki tersleri haritalardır. Geçiş dönüşümleri yerel olarak $x \mapsto 2^kx$ dönüşümleridir.

*Fonksiyonlar.* @prop:stei-constant gereğince $\mathcal{O}(X)$'teki bütün fonksiyonlar sabittir.

*Kähler formu yoktur.* $E \subseteq X$, $\{(z, 0) : z \ne 0\}$'ın görüntüsü olsun. Bu, 1 boyutlu kompakt bir altmanifold, bir simittir. $D$ şu kapalı yarım küre olsun:
$$ D = \{(z, x) \in \mathbb{C} \times \mathbb{R} : |z|^2 + x^2 = 1, \ x \ge 0\} \subseteq \mathbb{C}^2 , $$
$F : \mathbb{R}/\mathbb{Z} \times D \to X$ de $(t, u)$'yu $2^tu$'nun sınıfına göndersin. Bu, 3 boyutlu, yönlü, sınırlı, kompakt bir manifolddan pürüzsüz bir dönüşümdür. $x = 0$ sınırı üzerinde $E$ üzerine bir difeomorfizmadır. $\omega$, $X$ üzerinde kapalı bir 2-form olsun. Stokes teoremi (@thm:stk-stokes) şunu verir:
$$ \pm\int_E \omega = \int_{\mathbb{R}/\mathbb{Z} \times \partial D} F^\ast\omega = \int_{\mathbb{R}/\mathbb{Z} \times D} F^\ast d\omega = 0 . $$
@eq:stei-area gereğince $\omega$ bir Kähler formu değildir.
:::

Simit ile Hopf yüzeyinin yerel teorileri aynıdır ve ikisi de kompakttır. Onları kapalı bir form ayırt eder. @sec:stei-opening kısmındaki problemler için ikisi de iyi değildir, çünkü çok az fonksiyonları vardır. Sıradaki kısım, yeterince fonksiyonu olan manifoldları betimler.

::: check chk:stei-manifolds
1. $\mathbb{P}^2$ için $U_0$ ile $U_1$ arasındaki geçiş dönüşümünü verin.
2. $X$, kompakt, bağlantılı ve $n \ge 2$ boyutlu olsun ve $f_1, f_2 \in \mathcal{O}(X \setminus \{a\})$ olsun. $f_1$ ve $f_2$'nin sabit olduğunu gösterin.
3. Hopf yüzeyinin Kähler formu olmadığının ispatındaki hangi adım $\mathbb{C}^2/\Lambda$ simidi için geçerli olmaz?
:::
