---
title: İzojeniler
source: content/T4-elliptic-curves/09-isogenies/01-isog-isogenies.md
source_hash: "a8469ea8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölüm boyunca $K$, karakteristiği $p \neq 2$ olan bir cisimdir ($p = 0$ olabilir) ve $\overline{K}$, $K$'nin bir cebirsel kapanışıdır. $K$ üzerinde bir eliptik eğri şu denklemle verilecektir:
$$ E : \ y^2 = f(x) , \qquad f(x) = x^3 + a_2x^2 + a_4x + a_6 \in K[x] , $$ {#eq:isog-curve}
burada $f$'nin $\overline{K}$ içinde üç farklı kökü vardır. $p \neq 2$ iken $y$ için tam kareye tamamlama izin verilebilir bir değişimdir (@def:glaw-change), bu yüzden @def:glaw-elliptic-curve içindeki her eğrinin böyle bir denklemi vardır. Karakteristik 2 için uzun Weierstrass biçimi gerekir ve bu durumu [@silverman2009, Bölüm III] kaynağına bırakıyoruz.

## Rasyonel dönüşümler

$\overline{K}(E)$ fonksiyon cismi, @cor:cubc-function-field içindeki gibi, $\overline{K}[x, y]/(y^2 - f(x))$'in kesirler cismidir. $f$, $\overline{K}(x)$ içinde bir kare olmadığından $\overline{K}(E) = \overline{K}(x)(y)$ cismi $\overline{K}(x)$ üzerinde 2. derecedendir ve her $h \in \overline{K}(E)$ için $h = a + by$ olacak biçimde tek bir $a, b \in \overline{K}(x)$ ikilisi vardır. $a$ ve $b$'nin tanımlı olduğu bir $P = (x_0, y_0)$ noktasında $h(P) = a(x_0) + b(x_0)y_0$ alırız.

Sıfırdan farklı bir $h$ yalnızca sonlu sayıda noktada sıfır olur. Gerçekten, $f$ bir kare olmadığından $N = a^2 - b^2f \neq 0$ olur ve $h(P) = 0$ ise $N(x_0) = h(P)\,(a(x_0) - b(x_0)y_0) = 0$ olur.

$E' : y^2 = g(x)$, @eq:isog-curve biçiminde ikinci bir eğri olsun. Bir *rasyonel dönüşüm* $\phi : E \to E'$, $\overline{K}(E)$'nin $R_2^2 = g(R_1)$ olan $(R_1, R_2)$ eleman ikilisidir. $P$ noktasını, ikisi de tanımlı olduğu her yerde $(R_1(P), R_2(P))$ noktasına gönderir. Bu dönüşümün $E(\overline{K})$'nin tamamına genişlediğini kabul ediyoruz [@silverman2009, Önerme II.2.1]. Bir önceki paragrafa göre, sonsuz sayıda noktada aynı değeri alan iki rasyonel dönüşüm eşittir. Her yerde $O'$ değerini alan dönüşüm sabit sayılır. $R_1, R_2 \in K(E)$ ise dönüşüm $K$ *üzerinde tanımlıdır*.

::: definition def:isog-isogeny (İzojeni)
$E$ ve $E'$, $K$ üzerinde eliptik eğriler olsun. Sabit olmayan ve $O$'yu $O'$'ne gönderen bir rasyonel dönüşüm $\phi : E \to E'$'ye **izojeni** (isogeny) denir. $E$'den $E'$'ne bir izojeni varsa eğrilere *izojen* denir. $E$'den kendisine bir izojeniye $E$'nin *endomorfizması* denir.
:::

1. Bir $n \neq 0$ tam sayısı için **n ile çarpma dönüşümü** (multiplication-by-n map) $[n] : E \to E$, $P$'yi $nP$'ye gönderir. @prop:glaw-formulas gereğince bu bir rasyonel dönüşümdür. Tek sayı olan $n$ için mertebesi 2 olan noktaları sabit bırakır; @sec:isog-degree ise $n = 2$ ve bileşik sayıları ele alır, bu yüzden dönüşüm sabit değildir. Çekirdeği, $nP = O$ olan noktaların $E[n]$ grubudur (@def:tors-torsion-point).
2. $\mathbb{F}_q$ üzerindeki $E$ için, @def:ecff-frobenius içindeki $\varphi(x, y) = (x^q, y^q)$ Frobenius endomorfizması bir endomorfizmadır.
3. @prop:mord-two-isogeny içindeki $\phi$, $y^2 = x^3 + ax^2 + bx$ eğrisinden $\bar{E}$'ye bir izojenidir. $y^2 = x^3 - x$ için bu, $y^2 = x^3 + 4x$ üzerine $\phi(x, y) = (x - 1/x, \ y(1 + 1/x^2))$ dönüşümüdür (@fig:isog-opening).
4. $K$, $-1$'in bir $i$ karekökünü içeriyorsa $[i](x, y) = (-x, iy)$, $y^2 = x^3 - x$ eğrisinin bir endomorfizmasıdır, çünkü $(iy)^2 = -(x^3 - x) = (-x)^3 - (-x)$.

$T \neq O$ için bir $P \mapsto P + T$ ötelemesi bir izojeni değildir, çünkü $O$'yu oynatır. Tanım, $\phi$'nin toplamaya uymasını istemez ve sıradaki teorem bunun kendiliğinden geldiğini söyler.

::: theorem thm:isog-homomorphism (İzojeniler homomorfizmadır)
$\phi : E \to E'$ bir izojeni olsun. O zaman her $P, Q \in E(\overline{K})$ için $\phi(P + Q) = \phi(P) + \phi(Q)$ olur.
:::

Teoremi genel olarak ispatlamıyoruz; bölen sınıf grubunu kullanan ispat için [@silverman2009, Teorem III.4.8] kaynağına bakın. $\mathbb{C}$'nin bir alt cismi üzerinde Bölüm 8'deki simit bir ispat verir (@exr:isog-homomorphism-tori). $[n]$ ve $\varphi$ için teorem @prop:ecff-frobenius-hom gereğince, 2-izojeni için @prop:mord-two-isogeny gereğince geçerlidir.

$\phi$'nin *çekirdeği* $\ker \phi$, $\phi(P) = O'$ olan $P$ noktalarının kümesidir ve teoreme göre bir alt gruptur. Bölüm 6'daki endomorfizmalar, buradaki endomorfizmalar ile $0$'dan oluşur. $P \mapsto \phi(P) + \psi(P)$ ile verilen $\phi + \psi$ toplamı, sıfır dönüşümü olmadıkça bir izojenidir. $E \to E'$ izojenilerinin $0$ ile birlikte oluşturduğu gruba $\operatorname{Hom}(E, E')$ deriz. İzojenilerin bileşkesi yine bir izojenidir; bu, @sec:isog-degree kısmında gösterilir. Bölüm 6'daki gibi $[n]$ yerine $n$, $\psi \circ \phi$ yerine $\psi\phi$ yazarız.

## Bir izojeninin biçimi

Sıradaki lemma Bölüm 6'nın vaat ettiğini ispatlar: $\phi(P)$'nin birinci koordinatı $x(P)$'nin rasyonel bir fonksiyonudur.

::: lemma lem:isog-form (Bir izojeninin biçimi)
$\phi : E \to E'$, $y^2 = f(x)$ ve $y^2 = g(x)$ eğrileri arasında bir izojeni olsun. O zaman $r$ sabit değil ve $s \neq 0$ olmak üzere öyle $r, s \in \overline{K}(x)$ vardır ki
$$ \phi(x, y) = \bigl(r(x), \ y\,s(x)\bigr) , \qquad f(x)\,s(x)^2 = g(r(x)) . $$ {#eq:isog-form}
:::

::: proof
$\sigma$, $\overline{K}(E)$'nin $\overline{K}(x)$ üzerindeki $a + by \mapsto a - by$ otomorfizması olsun. Koordinatlarda $h \circ [-1] = \sigma(h)$ olur, çünkü $-(x, y) = (x, -y)$. $\phi = (R_1, R_2)$ yazalım. @thm:isog-homomorphism gereğince her $P$ için $\phi(-P) = -\phi(P)$ olur ve bu $\sigma(R_1) = R_1$ ile $\sigma(R_2) = -R_2$ verir. $R_1 = a + by$ yazılırsa birinci eşitlik $b = 0$ der, yani $R_1 = r(x)$. İkincisi, $R_2$'nin $\overline{K}(x)$ içinde bir kısmı olmadığını söyler, yani $R_2 = y\,s(x)$. $R_2^2 = g(R_1)$ bağıntısı $f s^2 = g(r)$ olur.

$s = 0$ ise $g(r) = 0$ olur, yani $r$, $g$'nin bir köküdür ve $\phi$ sabittir. $r$ bir $c$ sabiti ise $f s^2 = g(c)$ olur ve $f$, bir sabit çarpı bir kare olurdu. Demek ki $r$ sabit değildir ve $s \neq 0$'dır.
:::

Yukarıdaki $y^2 = x^3 - x$ izojenisi $\phi$ için $r = (x^2 - 1)/x$ ve $s = (x^2 + 1)/x^2$ olur. Çekirdeği, $T = (0, 0)$ olmak üzere $\{O, T\}$'dir; $T$, $r$'nin kutbu olduğu noktadır. Dal üzerindeki $P = (2, \sqrt6)$ noktası ile oval üzerindeki $P + T = (-\tfrac12, \tfrac{\sqrt6}{4})$ noktasının ikisi de $(\tfrac32, \tfrac54\sqrt6)$ noktasına gider.

$y^2 = x^3 - x$ eğrisinin mertebesi 2 olan üç noktasının her biri bu türden bir izojeni verir ve bunların görüntüleri üç farklı eğridir (@fig:isog-kernel). Formülleri Kısım 9.3 verir.

::: figure fig:isog-kernel {fig=t4-isog-kernel width=0.85}
$y^2 = x^3 - x$ eğrisinin gerçek noktaları ve mertebesi 2 olan üç noktası $T_1 = (-1, 0)$, $T_2 = (0, 0)$ ve $T_3 = (1, 0)$. $\{O, T_k\}$ alt grubu, $T_k$'nin yanında adı yazılı eğri üzerine bir 2-izojeninin çekirdeğidir: $y^2 = x^3 - 11x + 14$, $y^2 = x^3 + 4x$ ve $y^2 = x^3 - 11x - 14$. Birincisi ile sonuncusu için $j = 287496$, ortadaki için $j = 1728$ olur.
:::

::: check chk:isog-isogenies
1. $(x, y) \mapsto (x + 1, y)$, $y^2 = x^3 - x$ eğrisinden $y^2 = (x - 1)^3 - (x - 1)$ eğrisine bir izojeni midir? Eğrilerin bir izomorfizması mıdır?
2. $y^2 = x^3 - x$ üzerinde $[-1]$ ve $[i]$ için @lem:isog-form içindeki $r$ ve $s$'yi bulun.
3. Değeri $O'$ olan sabit bir $E \to E'$ dönüşümü bir homomorfizma olduğu hâlde neden bir izojeni değildir?
:::
