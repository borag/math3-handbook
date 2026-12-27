---
title: "Sol Haar ölçüsü"
source: content/G12-lie-groups/05-haar-measure/02-lhaa-existence.md
source_hash: "0dac4e95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $G$, boyutu $n$ ve Lie cebiri $\mathfrak{g}$ olan bir Lie grubudur. G4'teki her manifold gibi sayılabilir bir tabanı vardır, ama sonsuz çoklukta bileşeni olabilir. $G$'nin her açık kümesi, kompakt kümelerin sayılabilir bir birleşimidir. Demek ki $G$ üzerinde kompakt kümelerde sonlu olan bir Borel ölçüsü @thm:rmk-regular gereğince bir [[radon-measure|Radon ölçüsüdür]] ve Fubini teoreminin gerektirdiği gibi σ-sonludur.

$g \in G$ ve $A \subseteq G$ için $gA = \{ ga : a \in A \}$ ve $Ag = \{ ag : a \in A \}$ olsun.

::: definition def:lhaa-left-haar (Sol ve sağ Haar ölçüsü)
$G$ üzerinde bir **sol Haar ölçüsü** (left Haar measure), $G$ üzerinde, bütün $g \in G$ ve bütün $A$ Borel kümeleri için $\mu(gA) = \mu(A)$ olan bir $\mu \ne 0$ Radon ölçüsüdür. Bir sağ Haar ölçüsünde bunun yerine $\mu(Ag) = \mu(A)$ sağlanır.
:::

::: lean def:lhaa-left-haar
:::

Bu, N6'daki [[haar-measure|Haar ölçüsünün]] bir Lie grubu için olanıdır. Bir fonksiyon için bu, her $f \ge 0$ Borel fonksiyonu ve her $g \in G$ için $\int_G f(gx) \, d\mu(x) = \int_G f(x) \, d\mu(x)$ demektir. $\mathbb{R}^n$'de grup değişmelidir ve Lebesgue ölçüsü bir örnektir.

::: example ex:lhaa-axb ($ax + b$ dönüşümleri)
$G$, $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu olsun; bunları $(a, b)$ ile yazarız ve $(c, d)(a, b) = (ca, cb + d)$'dir. $(c, d)$ ile soldan çarpma, yarı düzlemin determinantı $c^2$ olan bir afin dönüşümüdür ve $a^2$'yi $c^2$ ile çarpar. Demek ki @thm:cvar-change-of-variables gereğince $\frac{da \, db}{a^2}$ ölçüsü bir sol Haar ölçüsüdür. $(c, d)$ ile sağdan çarpma, determinantı $c$ olan $(a, b) \mapsto (ac, ad + b)$ dönüşümüdür ve $a$'yı $c$ ile çarpar. Demek ki $\frac{da \, db}{a}$ bir sağ Haar ölçüsüdür. Birinin hiçbir katı öbürü değildir.

$Q$, $1 \le a \le 2$, $0 \le b \le 1$ kutusu olsun. Sol ölçüsü $\int_1^2 a^{-2} \, da = \frac12$'dir. $k, m \in \mathbb{Z}$ olmak üzere $(2^k, 2^k m) \, Q$ sol ötelemeleri $2^k \le a \le 2^{k+1}$, $2^km \le b \le 2^k(m + 1)$ kutularıdır. Bunlar yarı düzlemi örter ve hepsinin sol ölçüsü $\frac12$'dir (@fig:lhaa-axb).
:::

::: figure fig:lhaa-axb {fig=g12-lhaa-axb width=0.9}
$ax + b$ dönüşümlerinin yarı düzleminde $Q$ kutusunun sol ötelemeleri. Her kutunun sol Haar ölçüsü $\frac12$'dir. $a = 0$ doğrusunun yakınında kutular resimde küçüktür, çünkü $a^{-2}$ yoğunluğu orada büyüktür.
:::

## Bir formun ölçüsü

$n$ dereceli, sıfırı olmayan bir form, yönlendirilmiş bir manifold üzerinde de yönlendirmesi olmayan bir manifold üzerinde de pozitif bir ölçü verir.

::: lemma lem:lhaa-density (Bir formun ölçüsü) {lean="none: Mathlib has no measure of a differential form on a manifold"}
$M$, boyutu $n$ olan bir manifold ve $\omega$, $M$ üzerinde hiçbir yerde $0$ olmayan bir $n$-form olsun.

1. $M$ üzerinde öyle yalnız bir $|\omega|$ Borel ölçüsü vardır ki $\omega = h \, dx^1 \wedge \dots \wedge dx^n$ olan her $x \colon U \to \mathbb{R}^n$ haritası ve her $A \subseteq U$ Borel kümesi için şu geçerlidir:
$$ |\omega|(A) = \int_{x(A)} |h \circ x^{-1}| \, dm . $$ {#eq:lhaa-density}
Bu bir Radon ölçüsüdür ve boş olmayan her açık kümenin ölçüsü pozitiftir.
2. $F \colon M \to M$, bir $u$ fonksiyonu için $F^*\omega = u\,\omega$ olan bir difeomorfizma olsun. O zaman bütün $A$ Borel kümeleri için $|\omega|(F(A)) = \int_A |u| \, d|\omega|$'dır.
:::

::: proof
1\. $y$, $U$ üzerinde başka bir haritaysa $h$, $\det D(x \circ y^{-1})$ çarpanıyla değişir. Bu determinantın mutlak değeriyle @thm:cvar-change-of-variables gereğince integral aynıdır. Demek ki @eq:lhaa-density her harita bölgesi üzerinde bir ölçü tanımlar ve bunların herhangi ikisi kesişim üzerinde uyuşur. $M$'yi, kapanışları daha büyük haritalarda kompakt olan $U_1, U_2, \dots$ harita bölgeleriyle örtün. $V_i = U_i \setminus (U_1 \cup \dots \cup U_{i-1})$ kümeleri ayrıktır ve $M$'yi örter. Demek ki $|\omega|(A) = \sum_i |\omega|(A \cap V_i)$ olanaklı biricik tanımdır ve @eq:lhaa-density eşitliğini sağlayan bir ölçüdür. Her $U_i$'nin ölçüsü sonludur ve kompakt bir küme sonlu sayıda $U_i$ ile örtülür. Boş olmayan bir açık küme, bir harita içinde açık bir küme içerir ve orada $|h \circ x^{-1}| > 0$'ın integrali pozitiftir.

2\. İki taraf da $A$'ya göre ölçüdür. Demek ki $A$'yı, $F(U)$ bir $(V, y)$ haritasında kalacak biçimde bir $(U, x)$ haritasında almak yeter; burada $\omega = h \, dx^1 \wedge \cdots$ ve $\omega = k \, dy^1 \wedge \cdots$'dir. $\varphi = y \circ F \circ x^{-1}$ olsun. O zaman $F^*\omega = u\omega$, $(k \circ F \circ x^{-1})\det D\varphi = (uh) \circ x^{-1}$ demektir. $\varphi$ değişken değiştirmesi iddiayı verir.
:::

## Varlık ve teklik

::: theorem thm:lhaa-haar (Bir Lie grubunun Haar ölçüsü)
$G$, boyutu $n$ olan bir Lie grubu olsun.

1. $\omega$, $G$ üzerinde $\omega \ne 0$ olan bir sol değişmez $n$-form olsun. O zaman $|\omega|$ bir sol Haar ölçüsüdür.
2. $\mu$ ve $\nu$, $G$ üzerinde sol Haar ölçüleri ise bir $c > 0$ sayısıyla $\nu = c\mu$'dür.
3. Bir sol Haar ölçüsü, boş olmayan açık kümelerde pozitiftir. Toplam kütlesi ancak ve ancak $G$ kompaktsa sonludur.
:::

::: proof
1\. Böyle bir form vardır. $e$'de herhangi bir $\omega_e \ne 0$ değerini alır ve $\omega_g = (L_{g^{-1}})^*\omega_e$'dir. Pürüzsüzdür ve hiçbir yerde $0$ değildir. $F = L_g$ ve $u = 1$ ile @lem:lhaa-density gereğince ölçü sol değişmezdir.

3\. $\mu$ bir sol Haar ölçüsü ve $U$, $\mu(U) = 0$ olan, boş olmayan bir açık küme olsun. Verilen bir kompakt kümeyi sonlu sayıda $gU$ ötelemesi örter, dolayısıyla her kompakt kümenin ölçüsü $0$'dır. $G$ kompakt kümelerin sayılabilir bir birleşimi olduğundan $\mu = 0$ olur, bu bir çelişkidir. $G$ kompaktsa $\mu(G) < \infty$'dur. Değilse $e$'nin kompakt bir $U$ komşuluğunu alın ve $g_1, g_2, \dots$ elemanlarını, $g_{k+1}$ kompakt $\bigcup_{i \le k} g_iUU^{-1}$ kümesinde olmayacak biçimde seçin. O zaman $g_iU$ kümeleri ayrıktır ve ölçüleri aynı pozitif sayıdır. Demek ki $\mu(G) = \infty$'dur.

2\. *Plan.* $f$'nin $\mu$'ye göre integralini, sabit tutulan bir fonksiyonun $\mu$'ye göre integrali ile yalnızca $\nu$'yü içeren bir sayının çarpımı olarak yazarız. $f$ ve $\varphi$, $G$ üzerinde kompakt destekli ve değerleri $[0, \infty)$'da olan sürekli fonksiyonlar, $\varphi \ne 0$ olsun. $D(x) = \int_G \varphi(yx) \, d\nu(y)$ olsun. $y \mapsto \varphi(yx)$ fonksiyonu süreklidir, kompakt desteklidir ve boş olmayan bir açık kümede pozitiftir. Demek ki 3. madde gereğince $0 < D(x) < \infty$'dur. $G$'nin sayılabilir bir tabanı olduğundan $G \times G$'nin Borel kümeleri çarpım σ-cebirini oluşturur. @thm:fub-tonelli gereğince $D$ bir Borel fonksiyonudur. $h(x, y) = f(x)\varphi(yx)/D(x)$ fonksiyonu, $G \times G$ üzerinde değerleri $[0, \infty)$'da olan bir Borel fonksiyonudur ve $\int_G\int_G h(x, y) \, d\nu(y) \, d\mu(x) = \int_G f(x) \, d\mu(x)$'tir. Şimdi sol tarafı dört adımda değiştiririz. @thm:fub-tonelli ile integrallerin yerlerini değiştirin. $\mu$'ye göre integralde $x$ yerine $y^{-1}x$ koyun. Yerleri yeniden değiştirin. $\nu$'ye göre integralde $y$ yerine $xy$ koyun. Sol taraf şuna dönüşür:
$$ \int_G\!\int_G h\big( (xy)^{-1}x, \, xy \big) \, d\nu(y) \, d\mu(x) = \int_G\!\int_G h(y^{-1}, xy) \, d\nu(y) \, d\mu(x) . $$
Burada $h(y^{-1}, xy) = f(y^{-1})\varphi(x)/D(y^{-1})$'dir. Şunu elde ederiz:
$$ \int_G f \, d\mu = \int_G \varphi \, d\mu \cdot \int_G \frac{f(y^{-1})}{D(y^{-1})} \, d\nu(y) . $$ {#eq:lhaa-ratio}
Son çarpan $\mu$'yü içermez. Aynı formül $\mu$ yerine $\nu$ ile de geçerlidir. $\int\varphi \, d\mu > 0$ ve $\int\varphi \, d\nu > 0$ olduğundan, $c = \int\varphi \, d\nu/\int\varphi \, d\mu$ ile bütün $f$'ler için $\int f \, d\nu = c\int f \, d\mu$ olur. Demek ki @thm:rmk-riesz içindeki teklik gereğince $\nu = c\mu$'dür.
:::

::: lean thm:lhaa-haar
:::

N6 aynı teoremi bütün yerel kompakt gruplar için ifade eder (@thm:rmk-haar). Onlar için varlık başka bir kuruluş gerektirir, çünkü formlar yoktur.

Neden hiçbir işaret ortaya çıkmadı? $L_g$ dönüşümleri $\omega$'yı ve onun tanımladığı yönlendirmeyi korur. Bir sağ öteleme bu yönlendirmeyi tersine çevirebilir; örneğin $O(2)$'de bir yansımayla olan sağ öteleme böyledir. Ama $|\omega|$ yalnızca mutlak değerler içerir, dolayısıyla böyle bir dönüşüm ölçüyü pozitif bir çarpanla değiştirir. Kısım 5.3 bu çarpanı bulur.

Bundan sonra $\mu_G$, $G$ üzerinde bir sol Haar ölçüsüdür. $G$ kompaktsa $\mu_G(G) = 1$ olanı seçeriz. $G$ ayrık ve sonsuzsa sayma ölçüsünü alırız. $G$ üzerindeki bir integralde $d\mu_G(g)$ yerine $dg$ de yazarız.

::: check chk:lhaa-existence
1. 2\. maddenin ispatı ölçülerin σ-sonlu olduğunu nerede kullanır?
2. @ex:lhaa-axb örneğindeki $da \, db/a^2$ ölçüsünü hangi sol değişmez form verir? Bunu $a^{-1}da$ ve $a^{-1}db$ formlarıyla ifade edin.
3. $H$, $G$'nin açık bir alt grubu olsun. $\mu_G$'nin $H$'ye kısıtlamasının $H$ üzerinde bir sol Haar ölçüsü olduğunu gösterin.
:::
