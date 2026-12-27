---
title: Tanım
source: content/N20-geometric-measure-theory/06-finite-perimeter/02-fper-definition.md
source_hash: "6c3acddd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $U \subset \mathbb{R}^n$ açıktır, $n \ge 1$'dir ve $V \Subset U$, $V$'nin açık olduğu ve $U$ içinde kompakt kapanışı bulunduğu anlamına gelir. Bütün $E$ kümeleri ölçülebilirdir ve onları sıfır ölçülü kümeler farkıyla ele alırız: $|E \Delta E'| = 0$ ise $E$ ve $E'$ aynıdır. Her kompakt $K \subset U$ için $|(E_h \Delta E) \cap K| \to 0$ ise $L^1_{\mathrm{loc}}(U)$ içinde $E_h \to E$ deriz. Bu, $1_{E_h}$ fonksiyonlarının yakınsamasıdır.

## Sınırlı değişimli fonksiyonlar

::: definition def:fper-bv (Açık bir küme üzerinde BV fonksiyonları)
$u \in L^1_{\mathrm{loc}}(U)$ olsun. Açık bir $V \subset U$ kümesi için $u$'nun $V$ içindeki *değişimi* şudur:
$$ |Du|(V) = \sup \Big\{ \int_V u \operatorname{div} X \, dx : X \in C_c^\infty(V; \mathbb{R}^n), \ |X| \le 1 \Big\} \in [0, \infty] . $$ {#eq:fper-variation}
$U$ için bir **bölge üzerinde BV fonksiyonu** (BV function on a domain), $u \in L^1(U)$ ve $|Du|(U) < \infty$ koşullarını sağlayan bir fonksiyondur. Bu fonksiyonların uzayı $BV(U)$'dur. Her $V \Subset U$ için $|Du|(V) < \infty$ ise $u \in BV_{\mathrm{loc}}(U)$ yazarız.
:::

$Du$ harfleri bir ölçünün yerine geçer ve sonraki sonuç bunun hangi ölçü olduğunu söyler.

::: proposition prop:fper-derivative (Türev bir ölçüdür)
$u \in BV_{\mathrm{loc}}(U)$ olsun. $U$ üzerinde aşağıdaki eşitliği sağlayan tek bir $Du$ vektör Radon ölçüsü vardır:
$$ \int_U u \operatorname{div} X \, dx = - \int_U X \cdot dDu \qquad \text{bütün alanlar için: } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:fper-parts}
Bu ölçünün her açık $V \subset U$ üzerindeki toplam değişimi, @eq:fper-variation içindeki sayıdır. Tersine, @eq:fper-parts eşitliği $Du$ yerine bir vektör Radon ölçüsüyle ve bütün $X \in C_c^\infty(U; \mathbb{R}^n)$ için geçerliyse $u \in BV_{\mathrm{loc}}(U)$ olur.
:::

::: proof
$X \in C_c^\infty(U; \mathbb{R}^n)$ için $L(X) = -\int u \operatorname{div} X$ olsun. $X$'in desteği $V \Subset U$ içinde kalıyorsa $|L(X)| \le |Du|(V) \sup |X|$ olur. $X \in C_c(U; \mathbb{R}^n)$ için yumuşatılmış $X_\varepsilon$ alanlarının destekleri, küçük $\varepsilon$ için böyle ortak bir $V$ içinde kalır ve bu alanlar düzgün yakınsar. Böylece $L(X_\varepsilon)$'un, aynı sınırı sağlayan bir $L(X)$ limiti vardır. @thm:hcov-vector-riesz gereğince $L(X) = \int X \cdot dDu$ eşitliğini sağlayan tek bir $Du$ vektör Radon ölçüsü vardır. $X$, $C^1$ sınıfındansa $\operatorname{div} X_\varepsilon \to \operatorname{div} X$ yakınsaması düzgündür, bu yüzden @eq:fper-parts eşitliği $X$ için geçerlidir.

@eq:hcov-variation-sup gereğince $V$'nin toplam değişimi, $|X| \le 1$ olan $X \in C_c(V; \mathbb{R}^n)$ alanları üzerinden $L(X)$'in supremumudur. Yumuşatma $|X| \le 1$ koşulunu korur, bu yüzden $C_c^\infty$ sınıfından alanlar aynı supremumu verir ve $X$ yerine $-X$ koyabiliriz. Karşıtı için @eq:fper-parts eşitliği bir $\mu$ ölçüsüyle geçerli olsun. Desteği $V \Subset U$ içinde kalan ve $|X| \le 1$ olan alanlar için her iki taraf da en çok $|\mu|(V) < \infty$ olur.
:::

Kompakt destekli bir Lipschitz alanı da @eq:fper-parts içinde kullanılabilir. Yumuşatılmış alanları düzgün yakınsar, bunların diverjansları da sınırlıdır ve hemen her yerde yakınsar. $u$'nun bir $\nabla u \in L^1_{\mathrm{loc}}(U; \mathbb{R}^n)$ zayıf gradyanı varsa @eq:fper-parts eşitliği $Du = \nabla u \, dx$ ölçüsüyle geçerlidir. Buna göre şunlar geçerlidir:
$$ |Du|(V) = \int_V |\nabla u| \, dx , \qquad W^{1,1}(U) \subset BV(U) . $$ {#eq:fper-gradient}
Sonraki örnek, zayıf gradyanı olmayan bir BV fonksiyonu gösterir.

::: example ex:fper-cantor (Cantor fonksiyonunun türevi)
$c$, $U = (0, 1)$ üzerinde Cantor fonksiyonu olsun (@prop:bv-cantor-function). Bu fonksiyon sürekli ve artandır. @prop:omeas-cantor-measure gereğince bu, nokta kütlesi olmayan ve Cantor kümesi üzerinde bulunan bir $\mu_c$ olasılık ölçüsünün $c(x) = \mu_c([0, x])$ dağılım fonksiyonudur. $X \in C_c^1(0, 1)$ için Fubini teoremi şunu verir:
$$ \int_0^1 c X' \, dx = \int \int_y^1 X'(x) \, dx \, d\mu_c(y) = - \int X \, d\mu_c . $$
Böylece $Dc = \mu_c$ ve $|Dc|(0, 1) = 1$ olur. $c'$ türevi hemen her yerde $0$'dır ve $\int |c'| = 0$ olur. $Dc$ ölçüsü, uzunluğu $0$ olan bir küme üzerinde yaşar. Bu yüzden $c$, $BV(0, 1)$ içindedir ama $W^{1,1}(0, 1)$ içinde değildir.
:::

## Sonlu çevreli kümeler

::: definition def:fper-perimeter (Çevre)
$E$'nin açık $U$ kümesi içindeki *çevresi* $P(E; U) = |D1_E|(U)$'dur ve $P(E) = P(E; \mathbb{R}^n)$ yazılır. $P(E; U) < \infty$ ise $E$'ye $U$ içinde bir **sonlu çevreli küme** (set of finite perimeter) deriz. Bütün $V \Subset U$ için $P(E; V) < \infty$ ise $E$ kümesi $U$ içinde *yerel sonlu çevrelidir*. O zaman her $B \subset U$ Borel kümesi için $P(E; B) = |D1_E|(B)$ yazarız.
:::

$E$ yerel sonlu çevreliyse @prop:hcov-polar, $|\nu_E| = 1$ ve $D1_E = -\nu_E |D1_E|$ olacak şekilde bir $\nu_E \colon U \to \mathbb{R}^n$ Borel fonksiyonu verir. Bu işareti seçeriz, çünkü $1_E$'nin türevi $E$'nin içine doğru yönelir ve biz *dış normali* isteriz. Böylece @eq:fper-parts şu biçimi alır:
$$ \int_E \operatorname{div} X \, dx = \int_U X \cdot \nu_E \, d|D1_E| \qquad \text{bütün alanlar için: } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:fper-normal}
Tanım sıfır ölçülü kümeleri görmez. Boş kümenin ve $|U \setminus E| = 0$ olan bir kümenin $U$ içindeki çevresi $0$'dır. $U \setminus E$ tümleyeninin ölçüsü $-D1_E$'dir, bu yüzden $U$ içinde aynı çevreye ve ters yönlü normale sahiptir.

::: proposition prop:fper-lipschitz (Lipschitz sınırlı kümeler)
$E$ açık olsun. $U \cap \partial E$'nin her noktasının, bir dönmeden sonra, bir $\psi$ Lipschitz fonksiyonuyla $E \cap B = \{ y \in B : y_n > \psi(y') \}$ olan bir $B \subset U$ yuvarının merkezi olduğunu varsayalım. $n = 1$ için dönmenin yerini $y \mapsto -y$ yansıması alabilir. O zaman $E$, $U$ içinde yerel sonlu çevrelidir. Üstelik $P(E; U) = \mathcal{H}^{n-1}(U \cap \partial E)$ olur ve $\nu_E$, $U \cap \partial E$'nin $\mathcal{H}^{n-1}$'e göre hemen her noktasında $E$'nin dış birim normalidir.
:::

::: proof
$\nu = \frac{(\nabla \psi, -1)}{\sqrt{1 + |\nabla \psi|^2}}$, grafiğin hemen her noktasındaki dış birim normal olsun. $X \in C_c^1(U; \mathbb{R}^n)$ olsun. $X$'in desteği sonlu sayıda yuvarla örtülür: önermedeki gibi yuvarlar ve $\partial E$ ile kesişmeyen yuvarlar. Pürüzsüz bir birimin ayrışımıyla $X$, her birinin desteği bir yuvarın içinde kalan alanların toplamıdır. Sınır noktası içermeyen bir yuvar için $\int_E \operatorname{div} X = 0$ olur, çünkü $E$ bu yuvarın ya tamamını içerir ya da hiçbir noktasını içermez. Öteki yuvarlar için @lem:esb-one-chart ve @eq:arco-graph şunu verir:
$$ \int_E \operatorname{div} X \, dx = \int_{\mathbb{R}^{n-1}} X \cdot (\nabla \psi, -1) \, dy' = \int_{\partial E} X \cdot \nu \, d\mathcal{H}^{n-1} . $$
$\mu = \mathcal{H}^{n-1} \llcorner (U \cap \partial E)$ ölçüsü kompakt kümeler üzerinde sonludur. Bu yüzden @prop:fper-derivative gereğince $D1_E = -\nu \mu$ olur ve bunun toplam değişimi $\mu$'dür, çünkü $|\nu| = 1$'dir. $n = 1$ için bir harita bir yarı doğrudur ve $\mathcal{H}^0$ uç noktaları sayar.
:::

Örneğin yarıçapı $r$ olan bir yuvarın çevresi $n \omega_n r^{n-1}$'dir ve $\{ x \cdot \nu < 0 \}$ yarı uzayının $B(0, r)$ yuvarı içindeki çevresi $\omega_{n-1} r^{n-1}$'dir. Bir köşenin başka bir kenara değdiği durum dışında, bir çokgen bir Lipschitz kümesidir. Kare, bir alanın bütün uzunluğu nasıl gördüğünü gösterir.

::: example ex:fper-square (Kare için bir alan)
$Q = (-1, 1)^2$ ve $0 < \delta < 1$ olsun. @prop:fper-lipschitz gereğince karenin çevresi $8$'dir, bu yüzden $|X| \le 1$ olan hiçbir alan $8$'den fazlasını vermez. Bir köşede sürekli bir alan iki normale birden eşit olamaz. $f$, $[0, 1 - \delta]$ üzerinde $0$ olan, $1$'de $1$ olacak şekilde doğrusal olarak artan, $1 + \delta$'da $0$ olacak şekilde doğrusal olarak azalan ve ondan sonra $f = 0$ olan tek fonksiyon olsun. $g$, $[0, 1 - \delta]$ üzerinde $1$ olan, $1$'de $0$ olacak şekilde doğrusal olarak azalan ve ondan sonra $0$ olan çift fonksiyon olsun. Şu alan
$$ X(x, y) = \big( f(x) g(y), \ f(y) g(x) \big) $$
Lipschitz'dir ve kompakt desteklidir. $|x|, |y| \le 1$ iken $s = |f(x)|$ ve $t = |f(y)|$ için $g(x) = 1 - s$ ve $g(y) = 1 - t$ olur. Böylece $|X| \le s(1 - t) + t(1 - s) \le 1$ olur ve $Q$'nun dışında bu sınır daha zor değildir. $x = 1$ kenarı üzerinde $X \cdot \nu = g(y)$ ve $\int_{-1}^1 g = 2 - \delta$ olur. Buradan şunu elde ederiz:
$$ \int_Q \operatorname{div} X \, dx = 4(2 - \delta) = 8 - 4\delta . $$
Bu, $8 = P(Q)$ değerine yakınsar. @fig:fper-field, alanı $\delta = 0.3$ için gösterir.
:::

::: figure fig:fper-field {fig=n20-fper-field width=0.95}
(a) @ex:fper-square içindeki alan, $\delta = 0.3$ için. Kenarlar üzerinde neredeyse dış normaldir ve köşelerde $0$'dır. (b) Sağ kenar boyunca $X \cdot \nu$ kısmı.
:::

Doğru üzerinde, beklenenlerden başka küme yoktur.

::: proposition prop:fper-line (Doğru durumu)
$I$ açık bir aralık olsun. Bir $E \subset I$ kümesi $I$ içinde ancak ve ancak, sıfır ölçülü bir küme farkıyla, uzunluğu pozitif olan şu türden aralıkların birleşimi ise yerel sonlu çevrelidir. $I$'nın her kompakt alt kümesi, bu aralıkların uç noktalarından yalnızca sonlu sayıda içerir. Ortak uç noktası olmayan ayrık aralıklar için $P(E; I)$, $I$ içindeki uç noktaların sayısıdır.
:::

::: proof
Böyle bir birleşimin çevresi, @prop:fper-lipschitz gereğince belirtilen çevredir. Tersine, $E$ yerel sonlu çevreli ve $a \in I$ olsun. $x \ge a$ için $F(x) = D1_E((a, x])$ ve $x < a$ için $F(x) = -D1_E((x, a])$ olsun. @ex:fper-cantor içindeki gibi, $F$'nin türevi $D1_E$'dir. Bu yüzden $1_E - F$'nin zayıf türevi $0$'dır ve @prop:esb-constant gereğince bu fonksiyon hemen her yerde bir $k$ sabitidir. $F + k$ fonksiyonu sağdan süreklidir ve hemen her yerde $0$ ya da $1$'dir. Bu yüzden yalnızca $0$ ve $1$ değerlerini alır. Sürekli olmadığı bir nokta, $|D1_E(\{x\})| = 1$ olan bir $x$ noktasıdır. Her kompakt kümede böyle sonlu sayıda nokta vardır. Bunların arasında fonksiyon sabittir.
:::

## Alttan yarı süreklilik

::: proposition prop:fper-semicontinuous (Alttan yarı süreklilik)
$L^1_{\mathrm{loc}}(U)$ içinde $u_h \to u$ olsun. O zaman her açık $V \subset U$ için şu geçerlidir:
$$ |Du|(V) \le \liminf_{h \to \infty} |Du_h|(V) . $$ {#eq:fper-lsc}
Özel olarak, $L^1_{\mathrm{loc}}(U)$ içinde $E_h \to E$ ise $P(E; U) \le \liminf_h P(E_h; U)$ olur. Ayrıca her $V \Subset U$ için $\sup_h |Du_h|(V) < \infty$ ise $U$ üzerinde ölçüler olarak $Du_h \to Du$ zayıf yıldız yakınsaması geçerlidir.
:::

::: proof
$|X| \le 1$ olan bir $X \in C_c^\infty(V; \mathbb{R}^n)$ alalım. $\operatorname{div} X$ fonksiyonu sınırlı ve kompakt desteklidir. Bu yüzden şu geçerlidir:
$$ \int_V u \operatorname{div} X \, dx = \lim_{h \to \infty} \int_V u_h \operatorname{div} X \, dx \le \liminf_{h \to \infty} |Du_h|(V) . $$
$X$ üzerinden supremum alın. Son cümle için $\varphi \in C_c(U; \mathbb{R}^n)$'nin desteği $V \Subset U$ içinde kalsın ve $X \in C_c^\infty(V; \mathbb{R}^n)$ olsun. İlk adım gereğince $\int X \cdot dDu_h \to \int X \cdot dDu$ olur. Bu ölçülerin her biri için $\varphi$'nin ve $X$'in integralleri arasındaki fark en çok $\sup |\varphi - X| \cdot \sup_h |Du_h|(V)$'dir ve $X$'i, $\sup |\varphi - X|$ istediğimiz kadar küçük olacak şekilde seçebiliriz.
:::

Bu, @sec:fper-opening kısmında istediğimiz özelliktir. Piksel kümeleri için $P(E_h) \to 8r$ ve $P(D) = 2\pi r$ olur. $\nu_{E_h}$ normalleri dört yön arasında sıçrar. $D1_{E_h}$ ölçülerinin zayıf yıldız limitinde uzunluğun bir kısmı sadeleşir.

*Yumuşatma.* Aşağıdaki kestirimi sık sık kullanırız. $\rho_\varepsilon$, desteği $\overline{B}(0, \varepsilon)$ içinde kalan ve $\rho_\varepsilon(-z) = \rho_\varepsilon(z)$ olan bir yumuşatıcı olmak üzere $u_\varepsilon = u * \rho_\varepsilon$ olsun. $V$'nin $V_\varepsilon$ ile gösterilen $\varepsilon$-komşuluğu $U$ içinde kalsın. O zaman şu geçerlidir:
$$ \int_V |\nabla u_\varepsilon| \, dx \le |Du|(V_\varepsilon) . $$ {#eq:fper-mollified}
$|X| \le 1$ olan $X \in C_c^\infty(V; \mathbb{R}^n)$ için $\int u_\varepsilon \operatorname{div} X = \int u \operatorname{div} (X * \rho_\varepsilon)$ olur. $X * \rho_\varepsilon$ alanının desteği $V_\varepsilon$ içinde kalır ve uzunluğu en çok $1$'dir.

::: check chk:fper-definition
1. $\mathbb{R}$ içinde $E = (0, 1) \cup (1, 2)$ için $D1_E$ nedir ve $P(E)$ nedir?
2. $u \in C_c^1(U)$ için, $\int u \operatorname{div} X$ neredeyse $\int |\nabla u|$ olacak şekilde $X$ hangi yönü göstermelidir?
3. $P(E) < \infty$ iken $E_h \to E$ ve $P(E_h) \to \infty$ olan $E_h$ kümeleri bulun.
:::
