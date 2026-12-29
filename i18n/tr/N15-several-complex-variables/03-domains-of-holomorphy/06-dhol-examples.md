---
title: "Örnekler ve işlemler"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/06-dhol-examples.md
source_hash: "e0b49c53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir testimiz var ve onu, birkaç holomorfluk bölgesinden birçoğunu kurmak için kullanıyoruz.

::: definition def:dhol-polyhedron (Analitik çokyüzlü) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $f_1, \ldots, f_m \in \mathcal{O}(\Omega)$ olsun.
$$ N = \{ z \in \Omega : \lvert f_j(z) \rvert < 1 \text{ şunlar için: } j = 1, \ldots, m \} $$ {#eq:dhol-polyhedron}
kümesinin bileşenlerinin bir birleşimi olan ve kapanışı $\Omega$'nın kompakt bir altkümesi olan bir $P$ açık kümesine $\Omega$ içinde bir **analitik çokyüzlü** (analytic polyhedron) denir.
:::

İlk örnek, $f_j = \frac{z_j - a_j}{r_j}$ ile polidisklerdir. @fig:dhol-polyhedron içinde fonksiyonlar $\mathbb{C}$ üzerinde $\frac{z}{1.4}$ ve $\frac{z^2 - 1}{1.2}$'dir.

::: figure fig:dhol-polyhedron {fig=n15-dhol-polyhedron width=0.95 panels=2}
Solda: $\lvert z^2 - 1 \rvert < 1.2$ ve $\lvert z \rvert < 1.4$ ile verilen düzlem kümesi bir analitik çokyüzlüdür. Sınırında, her fonksiyon için bir tane olmak üzere, iki eğrinin yayları vardır. Sağda: 1.2 yerine 0.9 sınırıyla kümenin iki bileşeni vardır. Her bileşen de bir analitik çokyüzlüdür.
:::

::: proposition prop:dhol-operations (İşlemler) {lean="none: not in Mathlib"}
1. Her dışbükey açık küme bir holomorfluk bölgesidir.
2. $\Omega_\alpha$ kümeleri $\mathbb{C}^n$'de holomorfluk bölgeleri olsun. O zaman $\bigcap_\alpha \Omega_\alpha$'nın içi bir holomorfluk bölgesidir. Özel olarak, sonlu sayıda holomorfluk bölgesinin kesişimi bir holomorfluk bölgesidir.
3. Bir açık küme, ancak ve ancak bileşenlerinin her biri bir holomorfluk bölgesiyse bir holomorfluk bölgesidir.
4. $\Omega \subseteq \mathbb{C}^n$ ve $D \subseteq \mathbb{C}^m$ holomorfluk bölgeleri ve $F \colon \Omega \to \mathbb{C}^m$ holomorf olsun. O zaman $F^{-1}(D)$ bir holomorfluk bölgesidir.
5. $\Omega$ bir holomorfluk bölgesiyse ve $F \colon \Omega \to \Omega'$ biholomorfsa $\Omega'$ bir holomorfluk bölgesidir.
6. Bir $\Omega$ açık kümesi içindeki her $P$ analitik çokyüzlüsü bir holomorfluk bölgesidir. $\Omega$ kümesinin kendisinin öyle olması gerekmez.
:::

::: proof
@thm:dhol-cartan-thullen gereğince örtüleri kullanabiliriz. $K$, söz konusu kümenin boş olmayan kompakt bir altkümesi olsun.

*Madde 1.* $\Omega$ dışbükey olsun. Her $z \in K$ için $B(z, \varepsilon) \subseteq \Omega$ olan bir $\varepsilon > 0$ vardır. $C_\varepsilon$, $B(z, \varepsilon) \subseteq \Omega$ olan bütün $z$'lerin kümesi olsun. $C_\varepsilon$ dışbükeydir, çünkü $B((1-t)z + tw, \varepsilon)$'nin her noktası, $z' \in B(z, \varepsilon)$ ve $w' \in B(w, \varepsilon)$ ile $(1-t)z' + tw'$ biçimindedir. Kapalıdır: $z_k \to z$ ve $\zeta \in B(z, \varepsilon)$ ise büyük $k$ için $\zeta \in B(z_k, \varepsilon)$'dir. Demek ki $C_\varepsilon$, $K$'nin $A$ kapalı dışbükey örtüsünü içerir. $A$ kümesi kapalı ve sınırlıdır ve $C_\varepsilon \subseteq \Omega$'nın içindedir. @prop:dhol-hull gereğince $\hat K_\Omega \subseteq A$ kompakttır.

*Madde 2.* $\Omega$ kesişimin içi olsun, $\delta_\Omega$ ve $\delta_\alpha$, $r = (1, \ldots, 1)$ için $\Omega$'nın ve $\Omega_\alpha$'nın $\delta_r$ fonksiyonları olsun ve $z \in \Omega$ olsun. Bir açık polidisk, ancak ve ancak bütün $\Omega_\alpha$'ların içindeyse $\Omega$'nın içindedir, dolayısıyla $\delta_\Omega(z) = \inf_\alpha \delta_\alpha(z)$'dir. $\mathcal{O}(\Omega_\alpha)$'daki fonksiyonlar $\Omega$'ya kısıtlanır. Demek ki $\hat K_\Omega$, $K$'nin $\Omega_\alpha$ içindeki örtüsünün içindedir. @cor:dhol-radius gereğince her $\alpha$ için $\hat K_\Omega$ üzerinde $\delta_\alpha \ge \delta_\alpha(K) \ge \delta_\Omega(K)$'dir. İnfimumu alın. Bu, $\delta_\Omega(\hat K_\Omega) \ge \delta_\Omega(K)$ verir. Teoremden sonra söylediğimiz gibi, bir $r$ için bu eşitsizlik yeterlidir.

*Madde 3.* Burada tanım daha doğrudandır. $\Omega$'nın bütün bileşenleri holomorfluk bölgeleri olsun ve $\Omega$ üzerindeki bütün fonksiyonların kendilerine genişlediği $V$ ve $W$ bulunduğunu varsayın. $C$'yi @lem:dhol-boundary lemmasından alın. $C$, $\Omega$'nın bir $\Omega'$ bileşeninin içindedir. $\Omega'$ üzerindeki bir fonksiyon, başka yerde 0 koyarsak $\Omega$ üzerinde bir fonksiyon olur. Demek ki $V$ ve $C$, $\Omega'$'nın bir holomorfluk bölgesi olmadığını gösterir; bu bir çelişkidir. Tersine, $\Omega'$, $\Omega$'nın, $\Omega'$ üzerindeki bütün fonksiyonlar genişleyecek biçimde, @def:dhol-domain tanımındaki gibi bir $V$ ve bir $W$'nin karşılık geldiği bir bileşeni olsun. $V \subseteq \Omega$ olsaydı bağlantılı $V$ kümesi $\Omega'$'nın içinde olurdu, çünkü $\Omega'$ ile kesişir. Demek ki $V \not\subseteq \Omega$'dır ve $\Omega$ üzerindeki bütün fonksiyonlar genişler. O zaman $\Omega$ bir holomorfluk bölgesi değildir.

*Madde 4.* $\Omega' = F^{-1}(D)$ kümesi açıktır. $K \subset \Omega'$ kompakt olsun ve $L$, $F(K)$ kompakt kümesinin $D$ içindeki örtüsü olsun. $z$, $K$'nin $\Omega'$ içindeki örtüsünde olsun. $g \in \mathcal{O}(D)$ için $g \circ F$ fonksiyonu $\Omega'$ üzerinde holomorftur, dolayısıyla $\lvert g(F(z)) \rvert \le \max_{F(K)} \lvert g \rvert$'dir. Bu, $F(z) \in L$ demektir. $\Omega$'dan kısıtlayarak $z \in \hat K_\Omega$ da elde ederiz. Demek ki örtü $\hat K_\Omega \cap F^{-1}(L)$'nin içindedir. Burada $\hat K_\Omega$ ve $L$ kompakttır. Kesişim $\hat K_\Omega$ içinde kapalıdır, dolayısıyla kompakttır ve $\Omega'$'nın içindedir. @prop:dhol-hull önermesinin 3. maddesini kullanın.

*Madde 5.* $F$ ile birleştirme, $\mathcal{O}(\Omega')$ ile $\mathcal{O}(\Omega)$ arasında bir birebir eşlemedir. Demek ki $F$, $F^{-1}(K)$'nin örtüsünü $K$'nin örtüsü üzerine götürür. Kompakt bir kümenin sürekli görüntüsü kompakttır.

*Madde 6.* $K \subset P$ üzerinde, bir $q < 1$ sayısıyla, her $j$ için $\lvert f_j \rvert \le q$'dur. Demek ki $K$'nin $P$ içindeki örtüsü, her $j$ için $\lvert f_j(z) \rvert \le q$ olan bütün $z \in \overline P$'lerin $Q$ kümesinin içindedir. $Q$ kümesi kompakttır, çünkü $\overline P \subset \Omega$ kompakttır. $Q \subseteq P$ olduğunu gösteririz. Bir $z \in Q$ noktası @eq:dhol-polyhedron içindeki $N$ kümesine aittir. $N$'nin $z$'yi içeren bileşeni $z$'nin bir komşuluğudur ve $z \in \overline P$'dir, dolayısıyla bu bileşen $P$ ile kesişir. $P$ bileşenlerin bir birleşimi olduğundan bu bileşenin tamamını içerir. Demek ki $z \in P$'dir.
:::

4\. madde aynı anda birçok küme verir. $\Omega$ bir holomorfluk bölgesiyse ve $f, f_1, \ldots, f_m \in \mathcal{O}(\Omega)$ ise
$$ \{ z \in \Omega : \lvert f_j(z) \rvert < 1 \text{ şunların hepsi için: } j \} , \qquad \{ z \in \Omega : f(z) \ne 0 \} $$ {#eq:dhol-by-functions}
kümeleri, $D = \Delta^m$ ve $D = \mathbb{C} \setminus \{0\}$ ile, holomorfluk bölgeleridir. Bir fonksiyonun sıfırlarının tümleyeni her zaman iyidir. $\mathbb{C}^2$'de bir noktanın tümleyeni iyi değildir.

Analitik çokyüzlüler yalnızca özel örnekler değildir. Her holomorfluk bölgesi onlarla doldurulur.

::: corollary cor:dhol-polyhedra (Bir örtünün çevresindeki çokyüzlüler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun, $K \subset \Omega$, $\hat K_\Omega = K$ olan kompakt bir küme olsun ve $U \subseteq \Omega$, $K \subseteq U$ olan bir açık küme olsun. O zaman $\Omega$ içinde $K \subseteq P \subseteq U$ olan bir $P$ analitik çokyüzlüsü vardır. Özel olarak, bir $\Omega$ holomorfluk bölgesinin her kompakt altkümesi $\Omega$ içindeki bir analitik çokyüzlünün içindedir.
:::

::: proof
$K = \emptyset$ için, $f_1 = 2$ fonksiyonuyla, $P = \emptyset$ alın. $K \ne \emptyset$ olsun. $U$'yu, $\overline U$, $\Omega$'nın kompakt bir altkümesi olacak biçimde küçültürüz. Her $p \in \partial U$ için $p \in \Omega \setminus \hat K_\Omega$'dır. Demek ki $K$ üzerinde $\lvert f \rvert < 1$ ve $\lvert f(p) \rvert > 1$ olan bir $f \in \mathcal{O}(\Omega)$ vardır. Bu eşitsizlik $p$ yakınında doğru kalır. $\partial U$ kümesi kompakttır, dolayısıyla bu türden sonlu sayıda $f_1, \ldots, f_m$ fonksiyonu yeter: $\partial U$'nun her noktasında bunlardan en az birinin mutlak değeri 1'den büyüktür. $N$, bunlar için @eq:dhol-polyhedron kümesi olsun ve $P = N \cap U$ olsun. $N$ kümesi $\partial U$ ile kesişmez. Demek ki $N$'nin her bileşeni ya $U$'nun içindedir ya da $U$ ile kesişmez ve $P$, $N$'nin bileşenlerinin bir birleşimidir. $K \subseteq P$'dir ve $\overline P \subseteq \overline U$, $\Omega$'nın kompakt bir altkümesidir.

Son iddia, $K$'nin yerine $\hat K_\Omega$ konmak üzere, $U = \Omega$ durumudur.
:::

## Birleşimler ve komşuluklar

Birleşimler kötü davranır. @eq:dhol-figure Hartogs şekli $\{ \lvert z \rvert < a , \lvert w \rvert < 1 \}$ ile $\{ \lvert z \rvert < 1 , b < \lvert w \rvert < 1 \}$'in birleşimidir. İkisi de düzlem kümelerinin çarpımıdır, dolayısıyla holomorfluk bölgeleridir. Birleşimleri değildir. Holomorfluk bölgelerinin artan bir dizisi için birleşim yine bir holomorfluk bölgesidir. Bu, Behnke ile Stein'ın bir teoremidir ve Kısım 6.4'te ispatlanır.

Kapalı bir yuvarın, holomorfluk bölgesi olan küçük komşulukları vardır: daha büyük yuvarlar. Aynısını her sınırlı holomorfluk bölgesinin kapanışı için bekleyebilirdik. Sıradaki örnek bunun yanlış olduğunu gösterir.

::: example ex:dhol-triangle (Hartogs üçgeni)
Şu bölgeye **Hartogs üçgeni** (Hartogs triangle) denir:
$$ T = \{ (z, w) \in \mathbb{C}^2 : \lvert z \rvert < \lvert w \rvert < 1 \} . $$ {#eq:dhol-triangle}
$\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde bir üçgendir (@fig:dhol-triangle). $(z, w) \mapsto (\frac zw, w)$ dönüşümü $T$'den $\Delta \times (\Delta \setminus \{0\})$ üzerine biholomorftur. Tersi $(u, w) \mapsto (uw, w)$'dir. Demek ki $T$, @prop:dhol-first ve @prop:dhol-operations önermesinin 5. maddesi gereğince bir holomorfluk bölgesidir. $T$ üzerindeki $\frac1w$ fonksiyonu 0'a genişlemez.

*İddia.* $f$, bir $U \supseteq \overline T$ açık kümesi üzerinde holomorf olsun. O zaman $T$ üzerinde $F = f$ olan bir $F \in \mathcal{O}(\Delta^2)$ vardır.

0 noktası $\overline T$'dedir, dolayısıyla $U$, $\varepsilon < 1$ olan bir $\{ \lvert z \rvert < \varepsilon, \lvert w \rvert < \varepsilon \}$ bidiskini içerir. $\varepsilon < c < 1$ için $H_c$ şu küme olsun:
$$ H_c = \{ (z, w) : \lvert z \rvert < c , \ \lvert w \rvert < 1 , \ \lvert z \rvert < \varepsilon \text{ veya } \lvert w \rvert > c \} . $$
O zaman $H_c \subseteq U$'dur. $H_c$'nin $\lvert z \rvert < \lvert w \rvert$ olan bir noktası $T$'dedir. $H_c$'nin öteki noktalarında $\lvert w \rvert \le \lvert z \rvert < c$'dir. Demek ki $\lvert z \rvert < \varepsilon$ ve $\lvert w \rvert < \varepsilon$'dur ve bu noktalar küçük bidiskin içindedir. @thm:hart-figure gereğince $\lvert z \rvert < c$ ve $\lvert w \rvert < 1$ için holomorf olan, $H_c$ üzerinde $F_c = f$'yi sağlayan bir $F_c$ fonksiyonu vardır. $T_c = \{ (z, w) \in T : \lvert z \rvert < c \}$ kümesi bağlantılıdır: her $(z, w)$ noktasından $(0, w)$'ye bir doğru parçası gider ve $0 < \lvert w \rvert < 1$ olan $(0, w)$ noktaları bağlantılı bir küme oluşturur. Demek ki @thm:hsev-identity gereğince $T_c$ üzerinde $F_c = f$'dir. $c < c'$ için $F_c$ ve $F_{c'}$ fonksiyonları $T_c$ üzerinde, dolayısıyla ikisinin de tanımlı olduğu yerde uyuşur. Birlikte $\Delta^2$ üzerinde $F$'yi verirler.

Buradan, her $U \supseteq \overline T$ holomorfluk bölgesinin $\Delta^2$'yi içerdiği çıkar: aksi hâlde $V = \Delta^2$ ve $W = T$, @def:dhol-domain ile çelişir. Demek ki $\overline T$ ile $\overline T$'nin küçük bir komşuluğu arasında hiçbir holomorfluk bölgesi yoktur.
:::

::: figure fig:dhol-triangle {fig=n15-dhol-triangle width=0.95 panels=2}
Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde Hartogs üçgeni. Sağda: kapanışının bir komşuluğu, merkezi 0 olan küçük bir bidiski ve bu yüzden daha koyu olan $H_c$ Hartogs şeklini içerir; burada $\varepsilon = 0.25$ ve $c = 0.6$'dır. Fonksiyon $\lvert z \rvert < c$, $\lvert w \rvert < 1$ bidiskine genişler.
:::

::: check chk:dhol-examples
1. @eq:dhol-by-functions ile $\{ (z, w) : \lvert z \rvert < 1, \lvert zw - 1 \rvert < 1 \}$'in bir holomorfluk bölgesi olduğunu gösterin.
2. $\{ (z, w) : zw \ne 1 \}$ bir holomorfluk bölgesi midir? Peki $\{ (z, w) : (z, w) \ne (1, 1) \}$?
3. @prop:dhol-operations önermesinin 6. maddesinde $\overline P \subset \Omega$'ya ihtiyaç duyarız. $\Omega = \Delta^2 \setminus \{0\}$, $f_1 = z$ ve $f_2 = w$ olsun. $N$ nedir ve $N$, $\Omega$ içinde bir analitik çokyüzlü müdür?
:::
