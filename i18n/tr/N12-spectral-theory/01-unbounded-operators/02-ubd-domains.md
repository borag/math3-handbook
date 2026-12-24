---
title: "Tanım kümesi olan operatörler"
source: content/N12-spectral-theory/01-unbounded-operators/02-ubd-domains.md
source_hash: "c3b2c864"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u \mapsto u'$ türevi $L^2(0, 1)$'in tamamında tanımlı değildir ve onu üzerinde tanımlayabileceğimiz birçok makul alt uzay vardır. $(0, 1)$ içinde kompakt destekli pürüzsüz fonksiyonlar üzerinde bir operatördür; $u(0) = 0$ olan fonksiyonlar üzerinde bir başka operatör, $u(0) = u(1)$ olan fonksiyonlar üzerinde bir üçüncü operatördür. Kısım 1.5, bunların spektrumlarının bütün düzlem, boş küme ve $2\pi i \mathbb{Z}$ olduğunu gösterir. Demek ki alt uzay tanımın bir parçası olmalıdır.

::: definition def:ubd-operator (Tanım kümesi olan operatör)
$\mathcal{H}$'de bir $A$ **sınırsız operatör**ü (unbounded operator), $\mathcal{H}$'nin, tanım kümesi denen bir $D(A)$ alt uzayı ile doğrusal bir $A \colon D(A) \to \mathcal{H}$ dönüşümünden oluşur. İki operatör, tanım kümeleri aynıysa ve bu küme üzerinde aynıysalar eşittir. $D(A)$, $\mathcal{H}$'de yoğunsa operatöre **yoğun tanımlı operatör** (densely defined operator) denir.

Görüntü $\operatorname{ran} A = \{ A x : x \in D(A) \}$, çekirdek $\ker A = \{ x \in D(A) : A x = 0 \}$, grafik ise şudur:
$$ \Gamma(A) = \{ (x, A x) : x \in D(A) \} \subseteq \mathcal{H} \oplus \mathcal{H} . $$
$D(A) \subseteq D(B)$ ise ve $x \in D(A)$ için $B x = A x$ ise $B$ operatörü $A$'yı genişletir; bu, $A \subset B$ diye yazılır.
:::

“Sınırsız” sözcüğü “sınırlı olması gerekmeyen” demektir: $\mathcal{H}$'nin tamamında sınırlı bir operatör, $D(A) = \mathcal{H}$ ile, bu anlamda sınırsız bir operatördür. Bundan sonra “operatör”, tanım kümesi olan bir operatör demektir; $\mathcal{H}$'nin tamamında sınırlı bir operatör ise N7'deki gibi $T$ ile yazılır. Grafik, @def:omap-closed-operator tanımındaki grafiktir ve $\Gamma_A$ yerine $\Gamma(A)$ yazılır. $\mathcal{H} \oplus \mathcal{H}$ uzayı, $\langle (x, y), (x', y') \rangle = \langle x, x' \rangle + \langle y, y' \rangle$ ile bir Hilbert uzayıdır ve bunun normu N7'deki normla aynı kapalı kümeleri verir.

## Toplamlar, çarpımlar ve tersler

Operatörler, formülün anlamlı olduğu en büyük alt uzay üzerinde birleştirilir:
$$ D(A + B) = D(A) \cap D(B) , \qquad D(AB) = \{ x \in D(B) : B x \in D(A) \} , $$ {#eq:ubd-sum-product}
burada $(A + B) x = A x + B x$ ve $(AB) x = A(B x)$'tir. $z \in \mathbb{C}$ için $z - A$'nın tanım kümesi $D(A)$'dır. $A$ birebirse tersi $A^{-1}$'in tanım kümesi $\operatorname{ran} A$'dır ve $\Gamma(A^{-1})$, $\Gamma(A)$'nın iki koordinatı yer değiştirmiş hâlidir.

Kısım 1.7'nin gösterdiği gibi, alışılmış cebir kuralları yalnızca tanım kümeleri farkıyla geçerlidir.

## Çarpma operatörleri

$(X, \mu)$ bir ölçü uzayı ve $g \colon X \to \mathbb{C}$ ölçülebilir olsun. $L^2(X, \mu)$'de $M_g$ çarpma operatörü şudur:
$$ D(M_g) = \{ f \in L^2(X, \mu) : g f \in L^2(X, \mu) \} , \qquad M_g f = g f . $$ {#eq:ubd-multiplication}
$\mathbb{R}$ üzerinde $g(x) = x$ için bu, konum operatörüdür; şimdi tanım kümesi $\mathcal{S}(\mathbb{R})$'den daha büyüktür. N7, $M_g$'yi sınırlı $g$ için, $L^2$'nin tamamında tanımlı olarak ele aldı.

::: proposition prop:ubd-multiplication-dense (Çarpma operatörleri yoğun tanımlıdır)
$g \colon X \to \mathbb{C}$ ölçülebilir olsun. O zaman $D(M_g)$, $L^2(X, \mu)$'de yoğundur.
:::

::: proof
$X_n = \{ x : |g(x)| \le n \}$ olsun. $f \in L^2$ için $f_n = f \mathbf{1}_{X_n}$ olsun. O zaman $|g f_n| \le n |f|$, dolayısıyla $f_n \in D(M_g)$ olur. $g$ sonlu değerler aldığından $X_n$ kümeleri artarak $X$'i doldurur. Demek ki $|f - f_n|^2 = |f|^2 \mathbf{1}_{X \setminus X_n}$ her noktada $0$'a yakınsar ve en çok $|f|^2$'dir. Baskın yakınsaklık (@thm:mct-dominated) gereğince $\lVert f - f_n \rVert_2 \to 0$ olur.
:::

$\mathbb{R}$ üzerinde $g(x) = x$ için $D(M_x)$, $\mathcal{S}(\mathbb{R})$'yi ve ayrıca $(1 + x^2)^{-1}$ gibi fonksiyonları içerir, ama $(1 + x^2)^{-1/2}$'yi içermez.

## Dört tanım kümesi üzerinde türev

$[0, 1]$ üzerinde, türevi $L^2$'de olan fonksiyonların bir uzayına ihtiyacımız var. Mutlak sürekli fonksiyonlar (@def:ldiff-absolutely-continuous) doğru sınıftır. Karmaşık bir fonksiyon, gerçek ve sanal kısımları mutlak sürekli olduğunda mutlak süreklidir.

::: example ex:ubd-sobolev-interval
$H^1(0, 1)$ Sobolev uzayı, $u'$ türevi $L^2(0, 1)$'de olan ve yine $u$ denen mutlak sürekli bir fonksiyonla hemen her yerde aynı olan $u \in L^2(0, 1)$ fonksiyonlarının kümesidir. Sürekli temsilci biriciktir, dolayısıyla $u(0)$ ve $u(1)$'in bir anlamı vardır. @thm:ldiff-ftc gereğince şu geçerlidir:
$$ u(x) = u(0) + \int_0^x u'(t) \, dt \qquad (0 \le x \le 1) . $$ {#eq:ubd-ftc}
Tersine, her $v \in L^2(0, 1)$ ve $c \in \mathbb{C}$ için $c + \int_0^x v$ fonksiyonu $H^1(0, 1)$'dedir ve türevi $v$'dir.
:::

$L^2(0, 1)$ üzerinde, hepsi $A u = u'$ olan dört operatör tanımlayın:
$$ \begin{aligned} D(A_c) &= C_c^\infty(0, 1) , & D(A_0) &= \{ u \in H^1(0, 1) : u(0) = 0 \} , \\ D(A_{per}) &= \{ u \in H^1(0, 1) : u(0) = u(1) \} , & D(A_{max}) &= H^1(0, 1) . \end{aligned} $$ {#eq:ubd-four-domains}
Burada $C_c^\infty(0, 1)$, desteği $(0, 1)$'in kompakt bir alt kümesi olan pürüzsüz fonksiyonların uzayıdır. O zaman $A_c \subset A_0 \subset A_{max}$ ve $A_c \subset A_{per} \subset A_{max}$ olur ve başka hiçbir kapsama geçerli değildir (@fig:ubd-domains).

::: figure fig:ubd-domains {fig=n12-ubd-domains width=0.85}
$L^2(0, 1)$'de türevin dört tanım kümesi. $H^1(0, 1)$, $u(0) = 0$ ile ve $u(0) = u(1)$ ile verilen iki alt uzayı içerir ve bunların ikisi de, $u$'nun iki ucun yakınında sıfır olduğu $C_c^\infty(0, 1)$'i içerir. Her bölge, tanım kümesinin tipik bir fonksiyonunu gösteriyor.
:::

::: example ex:ubd-dense-domains
Dört operatör de yoğun tanımlıdır, çünkü hepsi $A_c$'yi içerir ve $C_c^\infty(0, 1)$, $L^2(0, 1)$'de yoğundur. Gerçekten de @thm:lsp-dense gereğince $[a, b] \subset (0, 1)$ aralıklarının gösterge fonksiyonlarının bileşimleri yoğundur. Böyle her gösterge fonksiyonu, $[a - \frac1n, a]$ üzerinde $0$'dan $1$'e yükselen ve $[b, b + \frac1n]$ üzerinde geri inen $C_c^\infty(0, 1)$ fonksiyonlarının $L^2$ limitidir.
:::

Dört operatörün formülü aynı, özellikleri farklıdır. $A_{max}$'ın çekirdeği büyüktür: sabitler; $A_{per}$'inki de öyledir; $A_0$ ve $A_c$ ise birebirdir, çünkü $u' = 0$ ve $u(0) = 0$ olan bir fonksiyon sıfırdır. $A_0$'ın görüntüsü $L^2(0, 1)$'in tamamıdır: $f$ verildiğinde $u(x) = \int_0^x f$ fonksiyonu $D(A_0)$'dadır ve $u' = f$ olur. $A_c$'nin görüntüsü öyle değildir: @eq:ubd-ftc gereğince her $u' \in \operatorname{ran} A_c$ için $\int_0^1 u' = u(1) - u(0) = 0$'dır.

::: pitfall
“$d/dx$ operatörü”, tanım kümesi verilinceye kadar bir operatör değildir. “$d/dx$ birebirdir” gibi bir ifade $A_0$ için doğru, $A_{max}$ için yanlıştır.
:::

::: check chk:ubd-domains
1. $A$ ve $B$ operatörler olsun. $\Gamma(A) \subseteq \Gamma(B)$ olmasının, ancak ve ancak $A \subset B$ ise geçerli olduğunu gösterin.
2. Hangi gerçek $s$ için $(1 + x^2)^{-s}$, $L^2(\mathbb{R})$ üzerindeki $M_x$ için $D(M_x)$'tedir?
3. $u(x) = \sqrt{x}$, $H^1(0, 1)$'de midir? $x^{3/4}$ orada mıdır?
:::
