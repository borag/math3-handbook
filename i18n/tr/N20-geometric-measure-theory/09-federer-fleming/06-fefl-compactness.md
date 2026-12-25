---
title: Kapanış ve kompaktlık
source: content/N20-geometric-measure-theory/09-federer-fleming/06-fefl-compactness.md
source_hash: "bbbd4bb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bölümün ana teoremini üç adımda ispatlıyoruz. Kapanış teoremi, limitlerin integral kaldığını söyler. İspatı yalnızca @sec:fefl-slices-bv kısmındaki dilimleri, $BV$ içindeki kompaktlığı ve @thm:fefl-rectifiable-slices sonucunu kullanır. Sınır teoremi aynı araçlara dayanır. Deformasyon teoremi yalnızca son adımda devreye girer; orada @cor:fefl-weak-flat zayıf yakınsamayı düz yakınsamaya dönüştürür.

## Noktalar çözünemez

::: lemma lem:fefl-point-sums (Nokta toplamlarının limitleri) {lean="none: Mathlib has no currents"}
$S_j$, kapalı bir $B$ yuvarının noktalarının tam sayı katlılıklı sonlu toplamları ve $\mathbf{M}(S_j) \le C$ olsun. $S$ sonlu bir işaretli ölçü olsun ve her $\varphi \in C_c(\mathbb{R}^n)$ için $S_j(\varphi) \to S(\varphi)$ sağlansın. O zaman $S$, $B$'nin noktalarının tam sayı katlılıklı sonlu bir toplamıdır ve $\mathbf{M}(S) \le C$ olur.
:::

::: proof
$q$, $q \le C$ koşulunu sağlayan en büyük tam sayı olsun. Katlılığı $z$ olan bir noktayı tam $|z|$ kez tekrarlayın ve kalan yerleri sıfırlarla doldurun. Böylece $S_j = \sum_{i=1}^q \varepsilon_{ij} [\![x_{ij}]\!]$ olur; burada $\varepsilon_{ij} \in \{-1, 0, 1\}$ ve $x_{ij} \in B$. Bir alt dizi için bütün $\varepsilon_{ij} = \varepsilon_i$ sayıları $j$'ye göre sabittir ve $x_{ij} \to x_i$ olur. O zaman $S_j(\varphi) \to \sum_i \varepsilon_i \varphi(x_i)$, dolayısıyla $S = \sum_i \varepsilon_i [\![x_i]\!]$ olur.
:::

Noktalar limitte buluşabilir. O zaman katlılıkları toplanır ya da birbirini götürür. Aynı şey daha yüksek boyutta da olur. Aralarındaki uzaklık $\frac1j$ olan iki paralel birim çember, katlılığı $2$ olan bir çembere yakınsar; zıt yönlerde dolanıyorlarsa $0$'a yakınsar. İkinci durumda $4\pi$ kütlesi kaybolur.

## Kapanış teoremi

::: theorem thm:fefl-closure (Kapanış teoremi) {lean="none: Mathlib has no currents"}
$0 \le m \le n$ olsun, $B$ kapalı bir yuvar olsun ve $T_j$, $\operatorname{supp} T_j \subset B$ ve $\sup_j ( \mathbf{M}(T_j) + \mathbf{M}(\partial T_j) ) < \infty$ koşullarını sağlayan $m$ boyutlu integral akımlar olsun. $T_j \to T$ zayıf olarak sağlanıyorsa $T$ bir integral akımdır.
:::

Bu teoreme integral akımlar için **kapanış teoremi** (closure theorem) denir. @exr:fefl-dust alıştırmasının gösterdiği gibi, kütlelerin ve sınır kütlelerinin her ikisi de sınırlı olmalıdır.

::: proof
$m = 0$ için bu, @lem:fefl-point-sums sonucudur. $m \ge 1$ olsun ve $K$ söz konusu supremum olsun. $T$'nin desteği $B$'nin içindedir ve $\partial T_j \to \partial T$ zayıf olarak sağlanır. @eq:curr-lsc gereğince $\mathbf{M}(T) \le K$ ve $\mathbf{M}(\partial T) \le K$ olur. Demek ki $T$ normaldir.

*Dilimler yakınsar.* $m$ koordinata bir $\pi$ izdüşümünü sabit tutalım. $\varphi \in C_c^\infty(\mathbb{R}^n)$ için $u^j_\varphi$ ve $u_\varphi$, @eq:fefl-slice-function ile verilen fonksiyonların $T_j$ ve $T$ için olanları olsun. @thm:fefl-slices-bv teoreminin 2. maddesi gereğince
$$ \int_{\mathbb{R}^m} |u^j_\varphi| \, dy + |Du^j_\varphi|(\mathbb{R}^m) \le 2K \, \big( \sup |\varphi| + \sup |d\varphi| \big) , $$ {#eq:fefl-closure-bv}
ve bütün $u^j_\varphi$ fonksiyonları kompakt $\pi(B)$ kümesinin dışında $0$'dır. @thm:fper-compactness gereğince her alt dizinin, $L^1(\mathbb{R}^m)$ içinde bir $u$ fonksiyonuna yakınsayan bir alt dizisi vardır. $\psi \in C_c^\infty(\mathbb{R}^m)$ için
$$ \int \psi \, u \, dy = \lim_j T_j\big( (\psi \circ \pi) \, \varphi \, dx^I \big) = T\big( (\psi \circ \pi) \, \varphi \, dx^I \big) = \int \psi \, u_\varphi \, dy . $$
Demek ki $u = u_\varphi$ ve $u^j_\varphi$ dizisinin tamamı $L^1(\mathbb{R}^m)$ içinde $u_\varphi$ fonksiyonuna yakınsar. $\mathcal{C}$, @thm:fefl-slices-bv teoreminin ispatındaki sayılabilir yoğun fonksiyon kümesi olsun. Yine $T_j$ diye adlandırdığımız bir köşegen alt dizi, hemen hemen her $y$ ve bütün $\varphi \in \mathcal{C}$ için $u^j_\varphi(y) \to u_\varphi(y)$ koşulunu sağlar.

*Limit dilimleri tam sayı katlılıklıdır.* Fatou lemması (@thm:mct-fatou) gereğince
$$ \int_{\mathbb{R}^m} \liminf_j \mathbf{M}(T_{j,y}) \, dy \le \liminf_j \int_{\mathbb{R}^m} \mathbf{M}(T_{j,y}) \, dy \le K . $$
Demek ki hemen hemen her $y$ için alt limit sonludur. Önceki önermelerin sıfır kümelerinin dışında kalan böyle bir $y$'yi sabit tutalım. Bir $C$ sayısı ve $y$'ye bağlı olan bir $j_1 < j_2 < \dots$ alt dizisi vardır ki $\mathbf{M}(T_{j_i, y}) \le C$ olur. @prop:fefl-slices-whole gereğince bu dilimler, $B$'nin noktalarının tam sayı katlılıklı sonlu toplamlarıdır. $\varphi \in \mathcal{C}$ için $T_{j_i, y}(\varphi) \to T_y(\varphi)$ olur. Kütleler sınırlı ve $\mathcal{C}$ yoğun olduğundan bu, $\varphi \in C_c(\mathbb{R}^n)$ için de geçerlidir. @lem:fefl-point-sums gereğince $T_y$, noktaların tam sayı katlılıklı sonlu bir toplamıdır. Bu her $\pi$ için doğrudur, dolayısıyla $T$, @thm:fefl-rectifiable-slices gereğince doğrultulabilirdir.

*Sınır.* $m = 1$ için $\partial T_j$ akımları, kütleleri en çok $K$ olan nokta toplamlarıdır ve @lem:fefl-point-sums, $\partial T$'nin doğrultulabilir olduğunu gösterir. $m \ge 2$ için $\partial T_j$ akımları $m - 1 \ge 1$ boyutlu integral akımlardır, çünkü $\partial \partial T_j = 0$ olur. Daha önce ispatlanan kısım gereğince bunların limiti $\partial T$ doğrultulabilirdir.
:::

Fatou lemması küçük bir tuzak gizler. Kütleleri sınırlı olan alt dizi farklı $y$'ler için farklıdır ve ortak bir alt dizi bulunmayabilir. Bunun bir zararı yoktur, çünkü $u^j_\varphi(y) \to u_\varphi(y)$ yakınsaması zaten köşegen dizinin tamamı için geçerlidir. $T_y$ limiti seçime bağlı değildir.

## Sınır teoremi

@def:curr-integral tanımında sınırın doğrultulabilir olması istenir. Gerçekte sınırın kütlesinin sonlu olması yeterlidir.

::: theorem thm:fefl-boundary-rectifiability (Sınırın doğrultulabilirliği) {lean="none: Mathlib has no currents"}
$T$, $\mathbb{R}^n$ üzerinde $m \ge 1$ boyutlu, $\mathbf{M}(\partial T) < \infty$ koşulunu sağlayan doğrultulabilir bir akım olsun. O zaman $\partial T$ doğrultulabilirdir. Demek ki integral akımlar, normal olan doğrultulabilir akımlardır.
:::

::: proof
*Boyut $1$.* Bu durumda $\mu = \partial T$ sonlu bir işaretli ölçüdür. $x \in \mathbb{R}^n$, $f(z) = |z - x|$ ve $r > 0$ olsun. Dilimin tanımı $1$ fonksiyonuna uygulanınca şunu verir:
$$ \langle T, f, r \rangle(1) = \partial( T \llcorner \{f \le r\} )(1) - \mu( \overline{B}(x, r) ) = - \mu( \overline{B}(x, r) ) . $$
@prop:curr-integral-slices gereğince bu, hemen hemen her $r$ için bir tam sayıdır. $r \mapsto \mu(\overline{B}(x, r))$ fonksiyonu $r \ge 0$ için sağdan süreklidir. Demek ki $\mu(\overline{B}(x, r))$ her $r \ge 0$ için tam sayıdır ve $r = 0$ alınca $\mu(\{x\})$ değerinin tam sayı olduğunu görürüz.

@prop:hcov-polar ve @cor:hcov-lebesgue-points gereğince, $|\mu|$'ye göre hemen hemen her $x$ için
$$ \lim_{r \to 0} \Big| \frac{\mu( \overline{B}(x, r) )}{|\mu|( \overline{B}(x, r) )} \Big| = 1 . $$ {#eq:fefl-polar-limit}
$x$ böyle bir nokta olsun ve $\mu(\{x\}) = 0$ olduğunu varsayalım. O zaman $r \to 0$ iken $\mu(\overline{B}(x, r)) \to 0$ olur. Mutlak değeri $1$'den küçük olan bir tam sayı $0$'dır, dolayısıyla küçük $r$ için $\mu(\overline{B}(x, r)) = 0$ olur. Bu, @eq:fefl-polar-limit ile çelişir. Demek ki $|\mu|$'ye göre hemen hemen her nokta $|\mu(\{x\})| \ge 1$ koşulunu sağlar. Böyle en çok $|\mu|(\mathbb{R}^n)$ nokta vardır ve $\mu$, noktaların tam sayı katlılıklı sonlu bir toplamıdır.

*Boyut $m \ge 2$.* $\partial T$ akımı normaldir ve boyutu $m - 1 \ge 1$'dir. $\pi$, $m - 1$ elemanlı bir $J$ çoklu indisinin koordinatlarına izdüşüm olsun. @lem:fefl-iterated gereğince, hemen hemen her $y_1$ için, sonra hemen hemen her $y_2$ için ve böyle devam ederek, $\partial S_y = \pm (\partial T)_y$ koşulunu sağlayan $1$ boyutlu, normal ve doğrultulabilir bir $S_y$ akımı vardır. Birinci durum gereğince $(\partial T)_y$, noktaların tam sayı katlılıklı sonlu bir toplamıdır. $B$, $\operatorname{supp} T$ kümesini içeren kapalı bir yuvar olsun. @lem:fefl-point-sums gereğince, $B$ üzerinde kütlesi en çok $N$ olan bu türden toplamlar zayıf kapalı bir küme oluşturur. Demek ki $(\partial T)_y$'nin en az bir $N$ için böyle bir toplam olduğu $y$'lerin kümesi, bir sıfır kümesi farkıyla Borel kümesidir. Fubini teoremi gereğince bu küme hemen hemen her $y$'yi içerir. Bu her $J$ için geçerlidir ve @thm:fefl-rectifiable-slices, $\partial T$'nin doğrultulabilir olduğunu gösterir.
:::

Örneğin sonlu çevreli sınırlı bir $E \subset \mathbb{R}^n$ kümesi, $\mathbf{M}(\partial [\![E]\!]) = P(E) < \infty$ koşulunu sağlayan doğrultulabilir $[\![E]\!]$ akımını verir. Demek ki sınırı doğrultulabilirdir. Bunu ilk olarak De Giorgi, sonlu çevreli kümeler için ispatladı.

## Kompaktlık teoremi

::: theorem thm:fefl-compactness (Federer ve Fleming'in kompaktlık teoremi) {lean="none: Mathlib has no currents"}
$0 \le m \le n$ olsun, $B \subset \mathbb{R}^n$ kapalı bir yuvar ve $K > 0$ olsun. Her $T_j \in \mathcal{I}_m(B, K)$ dizisi için bir alt dizi ve bir $T \in \mathcal{I}_m(B, K)$ integral akımı vardır ki
$$ \mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0 , \qquad \mathbf{M}(T) \le \liminf_j \mathbf{M}(T_j) , \qquad \mathbf{M}(\partial T) \le \liminf_j \mathbf{M}(\partial T_j) $$ {#eq:fefl-compactness}
alt dizi boyunca sağlanır.
:::

Bu teoreme **Federer-Fleming kompaktlık teoremi** (Federer-Fleming compactness theorem) denir [@federerfleming1960]. İlk ispat, sonlu ölçülü kümelerin yapısı üzerine zor bir teorem kullanıyordu. White [@white1989] bu teoremi kullanmayan kısa bir ispat buldu. Sınırlı değişimli dilimler, Ambrosio ve Kirchheim'ın [@ambrosiokirchheim2000a] ana aracıdır.

::: proof
@prop:curr-finite-mass gereğince $T_j$ akımları, $\mathbb{R}^n$ üzerinde toplam değişimleri en çok $K$ olan vektör ölçüleridir. @thm:hcov-weak-compactness gereğince bir alt dizi zayıf olarak bir $T$ akımına yakınsar ve $\operatorname{supp} T \subset B$ olur. Kütleler için iki sınır, $T_j$ ve $\partial T_j$ için @eq:curr-lsc eşitsizliğidir. Önce $\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$ toplamının yakınsadığı bir alt dizi alın; böylece $\mathbf{M}(T) + \mathbf{M}(\partial T) \le K$ olur. @thm:fefl-closure gereğince $T$ bir integral akımdır. Şimdi @cor:fefl-weak-flat düz yakınsamayı verir.
:::

Demek ki $\mathcal{I}_m(B, K)$, $\mathbf{F}_{\mathbb{Z}}(T - T')$ uzaklığıyla kompakt bir metrik uzaydır. Varsayımların her biri gereklidir. Tam sayılar olmadan @ex:fefl-segments örneğindeki doğru parçaları çözünür. Sınırlar için olan üst sınır olmadan kısa parçalar da çözünebilir (@exr:fefl-dust). Yuvar olmadan bir çember sonsuza gidebilir. O zaman zayıf olarak $0$'a yakınsar, ama düz normda yakınsamaz.

::: check chk:fefl-compactness
1. Doğru üzerinde $S_j = [\![\frac1j]\!] - [\![-\frac1j]\!] + [\![2]\!]$ olsun. Limit nedir ve ne kadar kütle kaybolur?
2. Sonlu çevreli sınırlı bir kümenin sınırının doğrultulabilir bir küme üzerinde yaşadığına, bu kısımdaki hangi teorem yeni bir ispat verir?
3. $T$, $1$ boyutlu ve doğrultulabilir olsun ve $\mu = \partial T$ sonlu kütleli olsun. $\mu$ neden $p \ne q$ olmak üzere $\frac12 [\![p]\!] - \frac12 [\![q]\!]$ olamaz?
:::
