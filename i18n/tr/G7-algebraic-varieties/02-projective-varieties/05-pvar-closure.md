---
title: "Projektif kapanış"
source: content/G7-algebraic-varieties/02-projective-varieties/05-pvar-closure.md
source_hash: "7520f633"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Homojenleştirme

$\mathbb{A}^n \cong U_0$'daki bir afin varyetenin $\mathbb{P}^n$'de bir kapanışı vardır. Denklemlerini bulmak için @prop:pvar-pieces önermesinin ispatındaki formlara ihtiyacımız var.

::: definition def:pvar-homogenization (Homojenleştirme)
$f \in k[x_1, \dots, x_n]$ sıfırdan farklı ve derecesi $d$ olsun. Şu forma $f$'nin **homojenleştirme**si (homogenization) denir:
$$ f^{\mathrm{h}} = x_0^d \, f\!\left( \frac{x_1}{x_0}, \dots, \frac{x_n}{x_0} \right) \in S_d . $$
$F(1, x_1, \dots, x_n)$ polinomuna bir $F \in S$ formunun **homojenlikten çıkarma**sı (dehomogenization) denir.
:::

::: lean def:pvar-homogenization
:::

Uygulamada $f$'nin her tek terimlisi, $x_0$'ın, derecesini $d$'ye çıkaran kuvvetini alır. $f = x_2 - x_1^2$ için $f^{\mathrm{h}} = x_0x_2 - x_1^2$ elde ederiz. $x, y, z$ harfleriyle yazılan düzlemde fazladan değişken $z$'dir ve $y^2 - x^3 + x$'in homojenleştirmesi $y^2z - x^3 + xz^2$'dir.

::: lemma lem:pvar-homogenization (Homojenleştirme kuralları) {lean="none: the rules for homogenization and dehomogenization need the degrees of the terms of products of multivariate polynomials, which Mathlib does not give as a short proof"}
$f$ ve $g$, $k[x_1, \dots, x_n]$'de sıfırdan farklı polinomlar ve $F \ne 0$, $S$'de bir form olsun.

1. $f^{\mathrm{h}}$'nin homojenlikten çıkarması $f$'dir ve $x_0$, $f^{\mathrm{h}}$'yi bölmez.
2. $f$, $F$'nin homojenlikten çıkarmasıysa $F = x_0^e f^{\mathrm{h}}$'dir; burada $x_0^e$, $x_0$'ın $F$'yi bölen en yüksek kuvvetidir.
3. $(fg)^{\mathrm{h}} = f^{\mathrm{h}} g^{\mathrm{h}}$.
:::

::: proof
@exr:pvar-homogenize-product 3. maddeyi ispatlar.

1. Tanımda $x_0 = 1$ koyun. $f$'nin derecesi $d$ olan bir tek terimlisi $x_0$ çarpanı almaz, dolayısıyla $x_0 \nmid f^{\mathrm{h}}$'dir.
2. $F_j$, $x_1, \dots, x_n$'nin derecesi $\deg F - j$ olan bir formu olmak üzere $F = \sum_j x_0^j F_j$ yazın. $F_j$'lerin dereceleri farklıdır, dolayısıyla $f = \sum_j F_j$, $0$ değildir ve $F_e \ne 0$ olan en küçük $e$ indisi için $\deg f = \deg F - e$'dir. Bu $x_0^e$, $x_0$'ın $F$'deki en yüksek kuvvetidir. Şimdi $f^{\mathrm{h}} = \sum_j x_0^{\deg f - (\deg F - j)} F_j = \sum_j x_0^{j - e} F_j$'dir ve $x_0^e f^{\mathrm{h}} = F$'dir.
:::

## Bir afin varyetenin kapanışı

::: definition def:pvar-closure (Projektif kapanış)
$X \subseteq \mathbb{A}^n$ bir afin varyete olsun. $\mathbb{A}^n = U_0 \subseteq \mathbb{P}^n$ olmak üzere, $X$'in $\mathbb{P}^n$'deki kapanışına $X$'in $\overline{X}$ **projektif kapanış**ı (projective closure) denir. $\overline{X}$'in $x_0 = 0$ olan noktaları $X$'in *sonsuzdaki noktalarıdır*.
:::

::: lean def:pvar-closure
:::

::: theorem thm:pvar-closure (Kapanışın denklemleri) {lean="none: Mathlib has no projective closure of an affine variety and no homogenization of an ideal, so the equations of the closure have no statement there"}
$X \subseteq \mathbb{A}^n$ bir afin varyete ve $J \subseteq S$, $f \in I(X)$, $f \ne 0$ olan bütün $f^{\mathrm{h}}$'lerin ürettiği ideal olsun. O zaman $I(\overline{X}) = J$ ve $\overline{X} = V(J)$'dir. Ayrıca $\overline{X} \cap \mathbb{A}^n = X$'tir.
:::

::: proof
$F \ne 0$, homojenlikten çıkarması $f$ olan bir form olsun. @lem:pvar-homogenization gereğince $F = x_0^ef^{\mathrm{h}}$'dir. $\mathbb{A}^n$'nin bir $(a_1, \dots, a_n)$ noktasında $F$ formu ancak ve ancak $f(a_1, \dots, a_n) = 0$ ise sıfırdır. Demek ki $F$ ancak ve ancak $f \in I(X)$ ise $X$ üzerinde sıfır olur. Bu durumda $F \in J$'dir. Tersine $J$'nin her $f^{\mathrm{h}}$ üreteci $X$ üzerinde sıfır olur. Demek ki $J$'deki formlar tam olarak $X$ üzerinde sıfır olan formlardır.

$X$'in kapanışı, $X$'i içeren bütün $V(T)$ kapalı kümelerinin kesişimidir. Bunlar, $T$'deki bütün formların $X$ üzerinde sıfır olduğu, yani $T \subseteq J$ olan kümelerdir. Bunların en küçüğü $V(J)$'dir, dolayısıyla $\overline{X} = V(J)$'dir. $X$ üzerinde sıfır olan bir form, sıfır kümesi kapalı olduğundan, $\overline{X}$ üzerinde de sıfır olur. Demek ki $\overline{X}$ ile $X$'in formları aynıdır: $J$'nin formları. $I(\overline{X})$ de $J$ de formlar tarafından üretilir, dolayısıyla $I(\overline{X}) = J$'dir.

Son olarak $a \in \mathbb{A}^n$, $V(J)$'de olsun. O zaman her $f \in I(X)$ için $f(a) = f^{\mathrm{h}}(1, a_1, \dots, a_n) = 0$'dır ve $X$, $I(X)$'in sıfır kümesi olduğundan $a \in X$'tir.
:::

Tek bir denklem için hiçbir şey ters gitmez ve sonsuzdaki noktalar en yüksek dereceli terimlerden gelir.

::: corollary cor:pvar-hypersurface-closure (Bir hiperyüzeyin kapanışı) {lean="none: Mathlib has no projective closure of an affine variety, so the closure of a hypersurface and its points at infinity have no statement there"}
$f \in k[x_1, \dots, x_n]$'nin derecesi $d \ge 1$ ve $f_d$, onun derecesi $d$ olan homojen parçası olsun. $V(f)$'nin projektif kapanışı $V(f^{\mathrm{h}})$'dir. Sonsuzdaki noktaları, $f_d(a_1, \dots, a_n) = 0$ olan $[0 : a_1 : \dots : a_n]$ noktalarıdır.
:::

::: proof
Farklı indirgenemez $p_i$'lerle $f = c\,p_1^{m_1} \cdots p_r^{m_r}$ ve $g = p_1 \cdots p_r$ olsun. O zaman @prop:avar-hypersurface gereğince $I(V(f)) = (g)$'dir. $(g)$'nin sıfırdan farklı her elemanı $hg$'dir ve homojenleştirmesi $h^{\mathrm{h}}g^{\mathrm{h}}$'dir. Demek ki teoremin $J$ ideali $(g^{\mathrm{h}})$'dir. Çarpım kuralı gereğince $f^{\mathrm{h}} = c\,(p_1^{\mathrm{h}})^{m_1} \cdots (p_r^{\mathrm{h}})^{m_r}$'nin sıfırları $g^{\mathrm{h}} = p_1^{\mathrm{h}} \cdots p_r^{\mathrm{h}}$'ninkilerle aynıdır. $f^{\mathrm{h}}$'de $x_0 = 0$ koyarsak yalnızca $x_0$ içermeyen terimler kalır ve bunların toplamı $f_d$'dir.
:::

::: example ex:pvar-closures (Düzlemde üç kapanış)
Burada sonsuzdaki doğru $z = 0$'dır.

- $y = x^2$ parabolünün kapanışı $x^2 = yz$'dir. $z = 0$ için $x^2 = 0$ elde ederiz, dolayısıyla sonsuzdaki tek nokta $[0 : 1 : 0]$'dır; bu, eksenin yönüdür.
- $xy = 1$ hiperbolünün kapanışı $xy = z^2$'dir. $z = 0$ için $xy = 0$ elde ederiz. Sonsuzdaki noktalar $[1 : 0 : 0]$ ve $[0 : 1 : 0]$'dır; bunlar iki asimptotun yönleridir.
- $y = x^3$ kübiğinin kapanışı $yz^2 = x^3$'tür. $z = 0$ için $x^3 = 0$ elde ederiz ve sonsuzdaki tek nokta yine $[0 : 1 : 0]$'dır.
:::

Parabolün ve kübiğin sonsuzdaki noktası aynıdır, ama onun yakınında farklı görünürler. $y \ne 0$ parçasında bu nokta orijindir. $y = 1$ ile parabol $z = x^2$ olur; bu, pürüzsüz görünen bir yaydır. Kübik $z^2 = x^3$ olur; bu, keskin bir noktası, bir *sivri noktası* olan bir eğridir (@fig:pvar-cubic-infinity). Bölüm 5, bir noktanın pürüzsüz olmasının ne demek olduğunu söyler ve bir sivri noktanın pürüzsüz olmadığını gösterir.

::: figure fig:pvar-cubic-infinity {fig=g7-pvar-cubic-infinity width=0.92}
İki parçada $yz^2 = x^3$ eğrisi. (a) $z = 1$ parçası: $y = x^3$'ün grafiği. (b) $y = 1$ parçası: sivri bir noktasının bulunduğu, sonsuzdaki $[0 : 1 : 0]$ noktasının yakınında $z^2 = x^3$ eğrisi. Sayılar, $[t : t^3 : 1]$ noktalarının $t$ değerleridir; bu noktalar (b)'de $(t^{-2}, t^{-3})$'tür.
:::

::: example ex:pvar-two-ellipses (İki elips)
$\mathbb{C}$ üzerinde $x^2 + 4y^2 = 4$ ve $4x^2 + y^2 = 4$ alın. Birincinin dört katından ikinciyi çıkarmak $15y^2 = 12$ verir, dolayısıyla $y^2 = \tfrac45$ ve sonra $x^2 = 4 - \tfrac{16}{5} = \tfrac45$'tir. Elipsler, $x^2 = y^2 = \tfrac45$ olan dört noktada kesişir. Sonsuzda $x^2 + 4y^2 = 0$ ve $4x^2 + y^2 = 0$ gerekir. Bu $x = y = 0$ verir ve bu bir nokta değildir. Demek ki kapanışlar dört noktada kesişir ve bunların hepsi afin düzlemin gerçek noktalarıdır.
:::

## Üreteçler yetmez

@thm:pvar-closure, $I(X)$'in *bütün* elemanlarının homojenleştirmelerini ister. $I(X)$'in birkaç üreteci olduğunda bunların homojenleştirmeleri daha büyük bir küme tanımlayabilir.

::: example ex:pvar-extra-line (Kümeye ait olmayan bir doğru)
$\mathbb{A}^3$'te $X = \{ (t, t^2, t^3) : t \in k \}$ olsun. $I(X)$ ideali $x_2 - x_1^2$ ve $x_3 - x_1^3$ tarafından üretilir: bu ikisi modülünde her polinom $x_1$'in bir polinomudur ve bütün $x_1 = t$'ler için sıfır olan bir polinom $0$'dır. Üreteçleri homojenleştirin:
$$ x_0x_2 - x_1^2 , \qquad x_0^2x_3 - x_1^3 . $$ {#eq:pvar-two-generators}
$x_0 = 0$ ise iki denklem de $x_1 = 0$ der. Demek ki sıfır kümesi, $X$'in kapanışında olmayan $x_0 = x_1 = 0$ doğrusunun tamamını içerir. $t \cdot t^3 = (t^2)^2$ olduğundan $x_1x_3 - x_2^2$ polinomu da $I(X)$'tedir ve zaten bir formdur. $x_0 = x_1 = 0$ doğrusu üzerinde $x_2 = 0$ der. Demek ki kapanışın sonsuzda en çok bir noktası vardır: $[0 : 0 : 0 : 1]$. @prop:pvar-twisted-cubic, bu noktanın kapanışta olduğunu ve kapanışın, derecesi $2$ olan üç formun sıfır kümesi olduğunu gösterir.
:::

$I(X)$'in yeterli sayıda üretecini bulan algoritma, önce dereceleri karşılaştıran bir sıralama için bir Gröbner tabanı kullanır [@coxlittleoshea2015, Bölüm 8].

::: check chk:pvar-closure
1. $y^2 = x^3 + x^2$'yi homojenleştirin ve sonsuzdaki noktaları bulun.
2. $y = x^4$'ün kapanışı $y \ne 0$ parçasında hangi afin eğriyi verir?
3. $V(F)$'nin, $V(F) \cap \mathbb{A}^2$'nin kapanışı olmadığı bir $F$ formu verin.
:::
