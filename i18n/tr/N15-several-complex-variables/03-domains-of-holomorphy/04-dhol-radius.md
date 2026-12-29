---
title: "Örtüden genişletme"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/04-dhol-radius.md
source_hash: "3411d153"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Örtünün bir $a$ noktasında her fonksiyonun her türevi, bu türevin $K$ üzerindeki değerleriyle sınırlanır. Cauchy kestirimleri bu değerleri sınırlar. Sonuç, $a$'da, büyüklüğü $K$'ye bağlı olan ama $a$'ya bağlı olmayan bir polidisk üzerinde yakınsayan bir Taylor serisidir.

## Bölgedeki bir polidiskin büyüklüğü

Bütün $r_j > 0$ olmak üzere $r = (r_1, \ldots, r_n)$ yarıçaplarını sabitleyin. $t > 0$ için $tr = (t r_1, \ldots, t r_n)$ ve $P(z, \infty r) = \mathbb{C}^n$ olsun. Bir $\Omega$ açık kümesi ve $z \in \Omega$ için şunları tanımlayın:
$$ \delta_r(z) = \sup \{ t > 0 : P(z, tr) \subseteq \Omega \} , \qquad \delta_r(M) = \inf_{z \in M} \delta_r(z) \quad (M \subseteq \Omega) . $$ {#eq:dhol-delta}
$\Omega = \mathbb{C}^n$ için $\delta_r = \infty$'dur ve $\delta_r(\emptyset) = \infty$ koyarız. $\lVert z \rVert_r = \max_j \frac{\lvert z_j \rvert}{r_j}$ normuyla $P(z, tr)$ polidiski $\lVert \zeta - z \rVert_r < t$ yuvarıdır. Demek ki $\Omega \ne \mathbb{C}^n$ için $\delta_r(z)$ sayısı, $z$'nin $\Omega$'nın tümleyenine bu normdaki uzaklığıdır. Buradan $P(z, \delta_r(z) r) \subseteq \Omega$ çıkar ve şu da çıkar:
$$ \lvert \delta_r(z) - \delta_r(w) \rvert \le \lVert z - w \rVert_r . $$
Demek ki $\delta_r$, $\Omega$ üzerinde sürekli ve pozitiftir ve her $K \subset \Omega$ kompakt kümesi için $\delta_r(K) > 0$'dır.

## Bütün fonksiyonlar birlikte genişler

::: lemma lem:dhol-radius (Örtünün bir noktasında Taylor serisi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $K \subset \Omega$ kompakt olsun. $h \in \mathcal{O}(\Omega)$, $K$ üzerinde $\lvert h \rvert \le \delta_r$'yi sağlasın ve $a \in \hat K_\Omega$, $h(a) \ne 0$ olan bir nokta olsun. O zaman her $f \in \mathcal{O}(\Omega)$ için $f$'nin $a$'daki Taylor serisi, $P(a, \lvert h(a) \rvert r)$ polidiskinin her kompakt altkümesi üzerinde normal yakınsar.
:::

Sabit bir $h$ fonksiyonu için bu şunu söyler: $0 < t < \infty$ ve $t \le \delta_r(K)$ ise örtünün her $a$ noktasındaki Taylor serisi $P(a, tr)$ üzerinde yakınsar. @fig:dhol-radius bu durumu gösterir. Bir $h$ fonksiyonuyla lemma daha güçlüdür ve ispat aynıdır. O zaman örtü üzerinde $\delta_r$'yi yalnızca sabitlerle değil, herhangi bir holomorf fonksiyonun modülüyle karşılaştırır.

::: figure fig:dhol-radius {fig=n15-dhol-radius width=0.95 panels=2}
$a = 0.4$ ve $b = 0.6$ olan Hartogs şekli, $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde. $K$ kompakt kümesi $z = 0.7$, $\lvert w \rvert = 0.8$ çemberidir. Solda: $K$'nin her noktasının çevresinde $H$ içinde, yarıçapı 0.2 olan bir bidisk vardır. Sağda: örtünün $\lvert w \rvert = 0.65$ olan, sınıra yakın bir noktası. Bu noktadaki bütün Taylor serileri, yarıçapı yine 0.2 olan ve $H$'nin dışına çıkan bidisk üzerinde yakınsar.
:::

::: proof
$f \in \mathcal{O}(\Omega)$'yı ve $0 < q < 1$ olan bir $q$ sayısını sabitleyin.
$$ S = \{ \zeta : \text{öyle bir } z \in K \text{ vardır ki } \lvert \zeta_j - z_j \rvert \le q \lvert h(z) \rvert r_j \text{ şunların hepsi için: } j \} $$ {#eq:dhol-enlarged}
kümesi, $K \times \overline{\Delta}^n$'nin $(z, \omega) \mapsto (z_j + q \lvert h(z) \rvert r_j \omega_j)_j$ sürekli dönüşümü altındaki görüntüsüdür. Demek ki kompakttır. $\Omega$'nın içindedir, çünkü $z \in K$ için $q \lvert h(z) \rvert < \delta_r(z)$'dir. $M = \max_S \lvert f \rvert$ olsun.

$\nu$ bir çoklu indis ve $z \in K$ olsun. $h(z) \ne 0$ ise $P(z, q \lvert h(z) \rvert r)$ üzerinde $\lvert f \rvert \le M$'dir ve @prop:hsev-estimates şunu verir:
$$ \bigl\lvert h(z)^{\lvert \nu \rvert} \, \partial^\nu f(z) \bigr\rvert \le \frac{\nu! \, M}{q^{\lvert \nu \rvert} r^\nu} . $$ {#eq:dhol-transfer}
$h(z) = 0$ ise sol taraf $\nu \ne 0$ için 0'dır, $\nu = 0$ için $\lvert f(z) \rvert \le M$'dir. Demek ki @eq:dhol-transfer her $z \in K$ için doğrudur.

$h^{\lvert \nu \rvert} \partial^\nu f$ fonksiyonu $\Omega$ üzerinde holomorftur. Örtünün tanımı gereğince @eq:dhol-transfer sınırı $z = a$'da da geçerlidir. Örtünün kullanıldığı adım budur.

Şimdi $\zeta \in P(a, q^2 \lvert h(a) \rvert r)$ olsun. Taylor serisinin indisi $\nu$ olan terimi şunu sağlar:
$$ \Bigl\lvert \frac{\partial^\nu f(a)}{\nu!} (\zeta - a)^\nu \Bigr\rvert \le \frac{M}{q^{\lvert \nu \rvert} \lvert h(a) \rvert^{\lvert \nu \rvert} r^\nu} \cdot q^{2 \lvert \nu \rvert} \lvert h(a) \rvert^{\lvert \nu \rvert} r^\nu = M q^{\lvert \nu \rvert} . $$
Sağ tarafların toplamı @eq:hsev-geometric gereğince $\frac{M}{(1 - q)^n}$'dir. Demek ki seri $P(a, q^2 \lvert h(a) \rvert r)$ üzerinde normal yakınsar. $P(a, \lvert h(a) \rvert r)$'nin her kompakt altkümesi, $q$ 1'e yakınsa, böyle bir polidiskin içindedir.
:::

$S$ kümesi $q$'ya, $M$ sınırı $q$ ve $f$'ye bağlıdır. Polidisk $f$'ye bağlı değildir. Bütün fonksiyonların birlikte genişlemesinin nedeni budur.

::: corollary cor:dhol-radius (Örtünün sınıra uzaklığı) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ bir holomorfluk bölgesi ve $K \subset \Omega$ kompakt olsun.

1. $h \in \mathcal{O}(\Omega)$ ise ve $K$ üzerinde $\lvert h \rvert \le \delta_r$ ise $\hat K_\Omega$ üzerinde $\lvert h \rvert \le \delta_r$'dir.
2. $\delta_r(\hat K_\Omega) = \delta_r(K)$'dir.
:::

::: proof
*Madde 1.* $a \in \hat K_\Omega$ olsun ve $\lvert h(a) \rvert > \delta_r(a)$ olduğunu varsayın. O zaman $\delta_r(a)$ sonludur. $V = P(a, \lvert h(a) \rvert r)$ ve $W = P(a, \delta_r(a) r) \subseteq \Omega$ olsun. $\delta_r(a)$'nın tanımı gereğince $V$ polidiski $\Omega$'nın bir altkümesi değildir. $f \in \mathcal{O}(\Omega)$ olsun. @lem:dhol-radius ve @thm:hsev-weierstrass gereğince $a$'daki Taylor serisinin $g$ toplamı $V$ üzerinde holomorftur. @thm:hsev-taylor gereğince $W$ üzerinde $g = f$'dir. Demek ki $\Omega$ bir holomorfluk bölgesi değildir; bu bir çelişkidir.

*Madde 2.* $K = \emptyset$ için ve $\Omega = \mathbb{C}^n$ için iki taraf da $\infty$'dur. Öteki durumlarda $t = \delta_r(K)$ sonludur. $h = t$ sabiti için 1. madde $\delta_r(\hat K_\Omega) \ge t$ verir. Öteki eşitsizlik $K \subseteq \hat K_\Omega$ olduğundan doğrudur.
:::

::: remark rem:dhol-coordinates (Başka koordinatlar)
$A \colon \mathbb{C}^n \to \mathbb{C}^n$ doğrusal ve birebir örten olsun. O zaman $\Omega$, ancak ve ancak $A(\Omega)$ bir holomorfluk bölgesiyse bir holomorfluk bölgesidir ve $A(K)$'nin $A(\Omega)$ içindeki örtüsü $A(\hat K_\Omega)$'dır. Bunu görmek için bütün fonksiyonları $A$ ya da $A^{-1}$ ile birleştirin. Demek ki sonuç, başka koordinatlardaki, örneğin üniter bir dönüşümden sonraki polidiskler için de geçerlidir.
:::

$a = 0.4$ ve $b = 0.6$ olan Hartogs şekli bu sonucu sağlamaz. $r = (1, 1)$ için @fig:dhol-radius içindeki $K$ çemberinde $\delta_r(K) = 0.2$'dir. Örtü, $\lvert w \rvert$'nin 0.6'ya keyfî kadar yakın olduğu noktalar içerir, dolayısıyla $\delta_r(\hat K_H) = 0$'dır. Böylece bir örtü, $H$'nin bir holomorfluk bölgesi olmadığını ispatlar.

::: check chk:dhol-radius
1. $\Omega = \Delta^2$ ve $r = (1, 2)$ olsun. $\delta_r(0, 0)$ nedir ve $\delta_r(0, \frac12)$ nedir?
2. @lem:dhol-radius lemmasının ispatı $h$'nin holomorf olduğunu nerede kullanır? İspat her sürekli $h$ için geçerli midir?
3. $\Omega$ bir holomorfluk bölgesi ve $K \subset \Omega$, $r = (1, \ldots, 1)$ için $\delta_r(K) = 1$ olan kompakt bir küme olsun. $\hat K_\Omega$'nın, sınıra $\max_j \lvert z_j \rvert$ normundaki uzaklığı $\frac12$ olan bir noktası olabilir mi?
:::
