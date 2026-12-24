---
title: Teklik
source: content/G9-differential-topology/05-tubular-neighbourhoods/04-tubn-uniqueness.md
source_hash: "27bfaf29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğrinin tüpünü düz normal doğru parçalarıyla ya da bükülmüş parçalarla, kalın ya da ince çizebilirsiniz. Bu kısım, kompakt bir $S$ için bütün seçimlerin, çevreleyen uzayın $S$'yi sabit tutan bir izotopisi farkıyla aynı olduğunu gösterir.

## Normal türev

$S$, $M$'nin kompakt bir altmanifoldu olsun, ikisinin de sınırı olmasın ve $e \colon \nu_S \to M$, @sec:tubn-tubes kısmındaki gibi bir tüp olsun. $(z, v) \in \nu_S$ için $A_e(z, v)$, $t \mapsto e(z, tv)$ dönüşümünün $t = 0$'daki türevinin normal kısmı, yani $\nu_S$'nin $z$ üzerindeki lifine ortogonal izdüşümü olsun. $A_e \colon \nu_S \to \nu_S$ dönüşümü lifler üzerinde doğrusaldır. Bu dönüşüm bir demet izomorfizmasıdır: $(z, \mathbf{0})$ noktasında $de$ bir izomorfizmadır ve $T_zS$ üzerinde özdeşliktir, bu yüzden $T_zM / T_zS$ üzerinde bir izomorfizma verir. $A_e$'ye $e$'nin *normal türevi* deriz. @thm:tubn-tubular ile elde edilen tüpler için normal türev özdeşliktir.

## Mikroskop altında

$S$'ye bir mikroskopla bakın. $S$'nin bir noktasının küçük bir komşuluğunu gittikçe daha çok büyütürseniz, bükülmüş lifler @fig:tubn-microscope içindeki gibi düz görünür. $1/t$ çarpanıyla büyütme bir izotopidir ve $t = 0$'da resim doğrusaldır.

::: figure fig:tubn-microscope {fig=g9-tubn-microscope width=1.0}
Liflerin ve $S$'ye paralel doğruların, $f(z, \mathbf{0}) = z$ olan bir $f$ dönüşümü altındaki görüntüleri, üç ölçekte. (a) $f_1 = f$ dönüşümü. (b) $t = 1/3$ için $f_t$ dönüşümü. Bu, $f$'nin $S$ yakınındaki kısmının normal yönde üç kat büyütülmüş hâlidir. (c) $f_0$ limiti her lif üzerinde doğrusaldır.
:::

::: lemma lem:tubn-microscope (Mikroskop) {lean="none: Mathlib has no normal bundle of a submanifold"}
$c > 0$ olsun ve $f$, $D_{2c}\nu_S = \{ |v| < 2c \}$ açık kümesinin $\nu_S$ içine, bütün $z \in S$ için $f(z, \mathbf{0}) = (z, \mathbf{0})$ olan bir pürüzsüz gömmesi olsun. $m_t(z, v) = (z, tv)$ olsun. Şu dönüşümler
$$ f_t = m_{1/t} \circ f \circ m_t \quad (0 < t \leq 1) , \qquad f_0(z, v) = (z, A_f(z, v)) $$ {#eq:tubn-microscope}
$D_{2c}\nu_S \times [0, 1]$ üzerinde pürüzsüz bir dönüşüm oluşturur. Burada $A_f$, $f$'nin normal türevidir ve tüplerdeki gibi, $S$ boyunca türevden tanımlanır. Her $f_t$, $S$ üzerinde özdeşlik olan bir pürüzsüz gömmedir.
:::

::: proof
$t > 0$ için $f_t$ dönüşümü bütün değişkenlere göre pürüzsüzdür ve gömmelerin bileşkesi olarak bir gömmedir. $f_0$ dönüşümü bir demet izomorfizmasıdır. $t = 0$'daki pürüzsüzlük yerel bir sorudur. $z_0 \in S$ olsun. $z_0$'ın $S$ içinde, koordinatları olan bir $V$ komşuluğunu ve $\nu_S$'nin $V$ üzerinde bir aşikârlaştırmasını seçelim ve $z_0$'ın koordinatları $x_0$ olsun. Orada, $x_0$ yakınındaki $x$ ve küçük $y \in \mathbb{R}^k$ için $f(x, y) = (p(x, y), q(x, y))$ olur; burada $p(x, \mathbf{0}) = x$ ve $q(x, \mathbf{0}) = \mathbf{0}$'dır. Kalkülüsün temel teoremi gereğince şu eşitlikler geçerlidir:
$$ q(x, y) = \int_0^1 \frac{d}{ds} q(x, sy) \, ds = B(x, y) \, y , \qquad B(x, y) = \int_0^1 \frac{\partial q}{\partial y}(x, sy) \, ds . $$ {#eq:tubn-hadamard}
$B$ matrisi $(x, y)$'ye göre pürüzsüzdür. $m_{1/t}$ dönüşümü her aşikârlaştırmada lif koordinatını $1/t$ ile çarpar, bu yüzden $t > 0$ için şu eşitlik geçerlidir:
$$ f_t(x, y) = \Bigl( p(x, ty) , \ \tfrac1t \, q(x, ty) \Bigr) = \bigl( p(x, ty) , \ B(x, ty) \, y \bigr) . $$ {#eq:tubn-smooth-at-zero}
Sağ taraf, $x_0$ yakınındaki $x$ ve küçük $ty$ için, $t = 0$'da da olmak üzere $(x, y, t)$'ye göre pürüzsüzdür. $t = 0$ için sağ taraf $(x, B(x, \mathbf{0}) y)$'dir. $B(x, \mathbf{0}) = \frac{\partial q}{\partial y}(x, \mathbf{0})$ olduğundan bu, $f_0$'dır.
:::

## Teorem

::: theorem thm:tubn-uniqueness (Tüplerin tekliği) {lean="none: Mathlib has no tubular neighbourhoods"}
$S \subseteq M$ kompakt bir altmanifold olsun, ikisinin de sınırı olmasın ve $e_0, e_1 \colon \nu_S \to M$, $S$'nin tüpleri olsun. $A = A_{e_1}^{-1} \circ A_{e_0}$ diyelim. Her $c > 0$ için, çevreleyen $M$ uzayının kompakt destekli öyle bir $\Phi$ izotopisi vardır ki bütün $z \in S$ ve bütün $t$ için $\Phi_t(z) = z$ olur ve şu eşitlik sağlanır:
$$ \Phi_1 \circ e_0 = e_1 \circ A \qquad \text{şu küme üzerinde: } \overline{D}_c\nu_S . $$ {#eq:tubn-uniqueness}
:::

::: proof
Aşağıdaki bütün izotopiler, sınırı olan kompakt $\overline{D}_c\nu_S$ manifoldu üzerindeki dönüşümlerdir ve $S$ üzerinde özdeşliktir.

*Adım 1: öbür tüpün içine.* $S$ kompakt olduğundan öyle bir $r \in (0, 1)$ vardır ki $e_0(D_{2rc}\nu_S) \subseteq e_1(\nu_S)$ olur. $s$, $1$'den $r$'ye giderken $e_0 \circ m_s$ dönüşümleri $e_0$'dan $e_0 \circ m_r$'ye bir izotopidir.

*Adım 2: mikroskop.* $f = e_1^{-1} \circ e_0 \circ m_r$ dönüşümü $D_{2c}\nu_S$'nin $\nu_S$ içine bir gömmesidir. @lem:tubn-microscope gereğince, $t$, $1$'den $0$'a giderken $e_1 \circ f_t$ dönüşümleri $e_0 \circ m_r$'den $e_1 \circ f_0$'a bir izotopidir. Zincir kuralı gereğince $A_f = A_{e_1}^{-1} \circ A_{e_0} \circ m_r = A \circ m_r$ olur.

*Adım 3: eski büyüklüğe dönüş.* $s$, $r$'den $1$'e giderken $e_1 \circ A \circ m_s$ dönüşümleri $e_1 \circ f_0$'dan $e_1 \circ A$'ya bir izotopidir.

Demek ki $\overline{D}_c\nu_S$'nin $e_0$ ve $e_1 \circ A$ gömmeleri, $S$ üzerinde özdeşlik olan bir $F$ izotopisiyle izotoptur. @thm:tubn-isotopy-extension, $\Phi_t \circ F_0 = F_t$ olan bir $\Phi$ verir. $t = 1$'de bu, @eq:tubn-uniqueness eşitliğidir ve $z \in S$ için $\Phi_t(z) = z$ olduğunu söyler.
:::

$A$ izomorfizması gereklidir. $\mathbb{R}^3$ içindeki bir doğrunun bütün normal vektörlerini, doğru boyunca büyüyen bir açıyla döndürün. Sonuç yine bir tüptür, ama $S$ üzerindeki normal türevi başkadır. $S$'yi sabit tutan bir izotopi bunu genel olarak ortadan kaldıramaz: $\mathbb{R}^3$ içindeki bir çember üzerinde tam dönüşlerin sayısı aynı kalır.

$S$'nin $M = \mathbb{R}^n$ içinde bir nokta olduğu ve $c = 1$ olduğu durumda bu, gömülü bir yuvarın kendi doğrusal kısmına taşınabileceğini söyler. @sec:tubn-discs kısmı buradan başlar.

## Küme olarak kapalı tüpler

$e(\overline{D}_c\nu_S)$ kümesi, çevreleyen uzayın bir izotopisi farkıyla, $e$ ve $c$ seçimine bağlı değildir.

::: corollary cor:tubn-closed-tubes (Kapalı tüpler biriciktir) {lean="none: Mathlib has no tubular neighbourhoods"}
$e_0$ ve $e_1$, $M$'nin kompakt $S$ altmanifoldunun tüpleri olsun ve $c, c' > 0$ olsun. Çevreleyen uzayın, $S$'nin noktalarını sabit tutan kompakt destekli öyle bir $\Phi$ izotopisi vardır ki $\Phi_1(e_0(\overline{D}_c\nu_S)) = e_1(\overline{D}_{c'}\nu_S)$ olur. Dolayısıyla $e(\overline{D}_c\nu_S)$ ve $M \setminus e(D_c\nu_S)$ manifoldları, difeomorfizmalar farkıyla, $e$ ve $c$'ye bağlı değildir.
:::

::: proof
Teorem gereğince $e_1 \circ A$'dan başlayabiliriz. Her lif üzerinde $B = (A^{\mathsf T}A)^{-1/2}$, pozitif tanımlı karekök olsun. $B$, $z$'ye göre pürüzsüzdür, çünkü karekök, $X \mapsto X^2$ yerel difeomorfizmasının tersi olarak, pozitif tanımlı matrisler üzerinde pürüzsüz bir dönüşümdür. $0 \leq s \leq 1$ için $(1 - s) I + s B$ dönüşümü pozitif tanımlıdır, bu yüzden $A_s = A \, ((1 - s) I + s B)$ tersinirdir. $\overline{D}_c\nu_S$ üzerindeki $e_1 \circ A_s$ dönüşümleri, $e_1 \circ A$'dan $e_1 \circ O$'ya bir izotopidir; burada $O = A (A^{\mathsf T}A)^{-1/2}$'dir. Bu $O$ uzunlukları korur, çünkü $O^{\mathsf T}O = I$'dır. Dolayısıyla $O$, $\overline{D}_c\nu_S$'yi kendi üzerine örten olarak götürür. Son bir izotopi, $s$, $1$'den $c'/c$'ye giderken $e_1 \circ O \circ m_s$, yarıçapı değiştirir. İzotopileri @thm:tubn-isotopy-extension ile genişletin.
:::

::: example ex:tubn-knot-exterior (Bir düğümün dışı)
$C \subset \mathbb{R}^3$ bir düğüm, yani $S^1$'in bir pürüzsüz gömmesinin görüntüsü olsun. Kapalı tüpü $T$, $S^1 \times D^2$'ye difeomorftur, çünkü $\nu_C$ yönlendirilebilirdir ve bu yüzden aşikârdır (@exr:vbd-tube-curve). @cor:tubn-closed-tubes gereğince $\mathbb{R}^3 \setminus \operatorname{int} T$ manifoldu yalnızca $C$'ye bağlıdır. Bu manifold düğümün *dışı*dır ve sınırı bir simit olan bir manifolddur. @cor:tubn-complements gereğince izotop düğümlerin dışları difeomorftur.

$T$ kümesi belirlidir, ama bir $T \cong S^1 \times D^2$ difeomorfizması belirli değildir. $A_j$, $\varphi$ açısındaki lifin $j\varphi$ kadar dönmesi olmak üzere, $e \circ A_j$ tüpleri farklı $j$ tam sayıları için farklıdır. Bu $j$ seçimi, düğümün bir *çatılama*sıdır. @sec:tubn-gluing kısmında bu seçim önemlidir: $\partial T$ boyunca farklı yapıştırmalar farklı manifoldlar verir.
:::

::: check chk:tubn-uniqueness
1. Düzlemde $S = \{ y = 0 \}$ yakınında $f(z, y) = (z + y^2, \, y + zy^2)$ için $f_t$ ve $f_0$'ı hesaplayın.
2. @thm:tubn-uniqueness ispatının Adım 1'e neden ihtiyacı vardır?
3. $S$ bir nokta olsun. $\nu_S$ nedir ve @cor:tubn-closed-tubes ne söyler?
4. İspat, $S$'nin kompakt olduğunu nerede kullanır? İki yer söyleyin.
:::
