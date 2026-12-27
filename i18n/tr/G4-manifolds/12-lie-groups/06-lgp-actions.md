---
title: Etkiler ve homojen uzaylar
source: content/G4-manifolds/12-lie-groups/06-lgp-actions.md
source_hash: "98e35a65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$SO(3)$ grubu $S^2$'nin noktalarını hareket ettirir ve her noktayı her başka noktaya taşıyabilir. Kuzey kutbu $N = e_3$'ü sabit bırakan dönmeler, $z$ ekseni etrafındaki dönmelerdir ve bunlar $SO(2)$'nin bir kopyasıdır. $A$ ve $B$ dönmeleri $N$'yi ancak ve ancak $A^{-1}B$, $N$'yi sabit bırakıyorsa, yani $B \in A \, SO(2)$ ise aynı noktaya taşır. Böylece $S^2$'nin noktaları, @thm:erl-homogeneous içindeki gibi, $SO(2)$'nin $SO(3)$ içindeki yan kümeleriyle eşleşir. Bu kısım bu eşleşmeyi pürüzsüz yapar.

::: definition def:lgp-smooth-action (Pürüzsüz etki)
Her $g, h \in G$ ve $x \in M$ için $e \cdot x = x$ ve $g \cdot (h \cdot x) = (gh) \cdot x$ koşullarını sağlayan pürüzsüz bir $G \times M \to M$, $(g, x) \mapsto g \cdot x$ dönüşümüne, $G$ Lie grubunun $M$ manifoldu üzerinde bir **pürüzsüz etki** (smooth action) denir.
:::

::: lean def:lgp-smooth-action
:::

$G \cdot x$ yörüngesi ve $G_x$ sabitleyeni, altta yatan grup etkisinin yörüngesi ve sabitleyenidir (@def:act-stabilizer). Tek bir yörünge varsa etki geçişlidir. Her $g$ için $\theta_g(x) = g \cdot x$ dönüşümü, tersi $\theta_{g^{-1}}$ olan bir difeomorfizmadır. Bazı örnekler:

1. $\mathrm{GL}_n(\mathbb{R})$, $\mathbb{R}^n$ üzerinde $A \cdot x = Ax$ ile etki eder ve iki yörüngesi vardır: $\{0\}$ ve $\mathbb{R}^n \setminus \{0\}$. Alt grubu $SO(n)$, her $\lVert x \rVert = r$ küresi üzerinde etki eder.
2. Afin grup, $\mathbb{R}$ üzerinde $(a, b) \cdot x = ax + b$ ile etki eder. $0$'ın sabitleyeni, $\mathbb{R}_{>0}$'ın bir kopyası olan $b = 0$ alt grubudur.
3. Aynı grup, $\{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$ üst yarı düzlemi üzerinde $(a, b) \cdot z = az + b$ ile etki eder. Her $z = x + iy$, tek bir grup elemanı için $(y, x) \cdot i$'dir. Bu yüzden etki geçişlidir ve sabitleyenler aşikârdır. $(a, b) \mapsto (a, b) \cdot i$ yörünge dönüşümü grubu yarı düzlemle özdeşleştirir.
4. Bir Lie grubu kendi üzerinde sol ötelemelerle ve $C_g$ eşlemeleriyle etki eder.
5. $S^1$, $S^3 \subset \mathbb{C}^2$ üzerinde $\lambda \cdot (z_1, z_2) = (\lambda z_1, \lambda z_2)$ ile etki eder. Yörüngeler, @prop:sie-hopf-map içindeki Hopf dönüşümünün çemberleridir ve bütün sabitleyenler aşikârdır.

::: proposition prop:lgp-sphere-quotient (Bölüm olarak küre) {lean="none: this library has not stated it yet"}
$\pi \colon SO(3) \to S^2$, $\pi(A) = A e_3$ dönüşümü örten bir batırmadır ve $A$'dan geçen lifi $A \, SO(2)$ yan kümesidir. Burada $SO(2)$, $z$ ekseni etrafındaki dönmelerin grubudur.
:::

::: proof
$\pi$ dönüşümü doğrusal bir dönüşümün kısıtlamasıdır, bu yüzden pürüzsüzdür. Her $u$ birim vektörü bir $A \in SO(3)$ matrisinin üçüncü sütunudur: $u$'yu $(v, w, u)$ ortonormal tabanına tamamlayın ve determinant $-1$ ise $v$ ile $w$'nin yerini değiştirin. Yani $\pi$ örtendir. @prop:lgp-exp-local gereğince $d\pi_I(\hat{\mathbf{w}}) = \hat{\mathbf{w}} e_3 = \mathbf{w} \times e_3$ olur. $\mathbf{w}$, $\mathbb{R}^3$ üzerinde dolaştıkça bu vektörler $T_{e_3} S^2 = e_3^{\perp}$ düzlemini doldurur. Yani $d\pi_I$ örtendir. $B \in SO(3)$ için $\pi \circ L_B = B \circ \pi$ olur; burada $B$, $S^2$ üzerinde bir difeomorfizma olarak etki eder. $I$'da türev alın: $d\pi_B \circ d(L_B)_I = B \circ d\pi_I$ örtendir, dolayısıyla $d\pi_B$ örtendir. Son olarak $\pi(A) = \pi(B)$, $A^{-1} B e_3 = e_3$ demektir ve bu da $A^{-1}B \in SO(2)$ demektir (@lem:smf-axis).
:::

$\pi$'nin lifleri çemberlerdir ve $S^2$'nin her noktası için bir tanedir. Bir $A$ dönmesi, pozitif bir $(Ae_1, Ae_2, Ae_3)$ ortonormal çatısıdır ve $\pi$ çatıyı üçüncü vektörüne gönderir. $u$ üzerindeki lif, $u$ noktasındaki ve birbirinden $u$ etrafında bir dönmeyle ayrılan çatıların çemberidir (@fig:lgp-sphere-quotient). Aynı dönüşüm $SO(3)$'ü $S^2$'nin birim teğet demetiyle özdeşleştirir. Gerçekten de $Ae_1$, $S^2$'ye $Ae_3$ noktasında teğet bir birim vektördür ve $Ae_2 = Ae_3 \times Ae_1$ bu durumda belirlenmiştir.

::: figure fig:lgp-sphere-quotient {fig=g4-lgp-sphere-quotient width=1.0}
$SO(3)$'ten $S^2$ üzerine giden $\pi(A) = Ae_3$ batırması; bir dönme $(Ae_1, Ae_2, Ae_3)$ çatısı olarak çizilmiştir. (a) Dört nokta üzerindeki çatılar: her çatı, görüntüsü olan $Ae_3$ noktasına yerleştirilmiştir. (b) Tek bir $u$ noktası üzerindeki lif: $A \, SO(2)$ yan kümesinin, birbirinden $u$ etrafında dönmelerle ayrılan altı çatısı.
:::

Bu örüntü her geçişli etki için geçerlidir.

::: definition def:lgp-homogeneous-space (Pürüzsüz homojen uzay)
Bir $G$ Lie grubunun **pürüzsüz homojen uzay**ı (smooth homogeneous space), $G$'nin geçişli bir pürüzsüz etkisi olan bir $M$ manifoldudur. Bu, @def:erl-homogeneous-space anlamında bir homojen uzaydır ve pürüzsüzlük eklenmiştir.
:::

::: lean def:lgp-homogeneous-space
:::

::: theorem thm:lgp-homogeneous (Homojen uzaylar bölümlerdir) {lean="none: the proof needs the closed subgroup theorem, which Mathlib does not have"}
$G$, $M$ üzerinde pürüzsüz ve geçişli etki etsin, $x \in M$ olsun ve $H = G_x$ olsun.

1. $H$, $G$'nin kapalı bir alt grubudur, dolayısıyla bir Lie grubudur.
2. $\pi_x \colon G \to M$, $\pi_x(g) = g \cdot x$ yörünge dönüşümü örten bir batırmadır ve lifleri $gH$ yan kümeleridir. Yani $\dim M = \dim G - \dim H$.
3. $M$ üzerinde bir $f$ fonksiyonu ancak ve ancak $f \circ \pi_x$, $G$ üzerinde pürüzsüz ise pürüzsüzdür.
:::

Bir taslak verelim. 1. madde doğrudur, çünkü $H = \pi_x^{-1}(x)$ kapalıdır ve kapalı alt grup teoremi, herhangi bir Lie grubu için olan biçimiyle uygulanır. 2. maddede lifler, @thm:erl-homogeneous gereğince yan kümelerdir. $\pi_x \circ L_g = \theta_g \circ \pi_x$ bağıntısı, @prop:lgp-sphere-quotient ispatındaki gibi, $d\pi_x$'in her noktada aynı $r$ rankına sahip olduğunu gösterir. $r < \dim M$ ise rank teoremi (@thm:sie-rank-theorem), $\pi_x$'in her küçük açık kümeyi sıfır ölçülü bir kümeye gönderdiğini gösterir. $G$ böyle kümelerin sayılabilir bir birleşimi olduğundan görüntü sıfır ölçülü olurdu ve $\pi_x$ örten olmazdı. Ayrıntılar @lee2013 içindedir. 3. madde, 2. maddeden @cor:sie-characteristic ile çıkar. Yani $M$, @thm:erl-homogeneous içindeki $G/H$ kümesidir ve $G \to G/H$'yi bir batırma yapan pürüzsüz yapıya sahiptir.

Teorem, bu cildin birçok manifoldunu gruplardan yeniden kurar.

1. $S^n = SO(n+1)/SO(n)$; bu, @prop:lgp-sphere-quotient içindeki argümanla ve $e_3$ yerine $e_{n+1}$ alınarak elde edilir. Boyutlar uyuşur: $\frac{(n+1)n}{2} - \frac{n(n-1)}{2} = n$.
2. $\mathbb{R}P^n = SO(n+1)/H$; burada $SO(n+1)$, $0$'dan geçen doğrular üzerinde etki eder ve $H$, $e_{n+1}$ doğrusunun sabitleyenidir. $H$'nin bir matrisi $\det B = \pm 1$ olmak üzere $\operatorname{diag}(B, \pm 1)$ biçimindedir. Bu yüzden $B \mapsto \operatorname{diag}(B, \det B)$, $O(n) \cong H$ izomorfizmasıdır.
3. @def:smf-grassmannian içindeki $G(k, n)$ Grassmann manifoldu $O(n) / \big( O(k) \times O(n - k) \big)$'dir; burada $O(n)$, $\mathbb{R}^n$ içindeki $k$-düzlemler üzerinde etki eder ve $e_1, \dots, e_k$ tarafından gerilen düzlemin sabitleyeni blok köşegen gruptur. Boyut $\frac{n(n-1)}{2} - \frac{k(k-1)}{2} - \frac{(n-k)(n-k-1)}{2} = k(n - k)$'dir, tıpkı @prop:smf-grassmannian-dimension içindeki gibi.
4. @def:hyb-hyperboloid içindeki $\mathbf{H}^2$ hiperbolik düzlemi $O^+(2, 1) / O(2)$'dir. @lem:hyb-transitive gereğince $O^+(2, 1)$ üst yaprak üzerinde geçişli etki eder ve $e_3$'ün sabitleyeni, $Q \in O(2)$ olmak üzere $\operatorname{diag}(Q, 1)$ matrislerinin grubudur (@fig:lgp-hyperboloid).

::: figure fig:lgp-hyperboloid {fig=g4-lgp-hyperboloid width=1.0}
Homojen uzay olarak hiperbolik düzlem. (a) $x^2 + y^2 - z^2 = -1$ yüzeyinin üst yaprağı. $e_3$'ün sabitleyeni $O(2)$, noktaları yatay çemberler boyunca hareket ettirir ve $xz$-düzlemindeki $B_r$ boost dönüşümleri $e_3$'ü bir hiperbol boyunca hareket ettirir. Bir boost dönüşümünden sonra uygulanan bir dönme her noktaya ulaşır. (b) Üst yarı düzlemde etki eden afin grup: $b = 0$ alt grubu $i$'yi sanal eksen boyunca yukarı taşır ve $a = 1$ alt grubu noktaları yatay doğrular boyunca taşır. Izgara, $i$'nin $(a, b)$ altındaki görüntülerini gösterir.
:::

Üst yarı düzlem de $\mathbf{H}^2$'nin bir modelidir (@thm:pdh-half-plane-isometries). 3. örnek, afin grubun onun üzerinde geçişli ve aşikâr sabitleyenlerle etki ettiğini gösterir. $a > 0$ için $z \mapsto az + b$ dönüşümleri yarı düzlemin izometrileridir. Bu yüzden afin grup, $\mathbf{H}^2$ üzerinde grubun kendi üzerinde etki ettiği gibi etki eden $2$ boyutlu bir izometri grubudur.

## Bir etkinin alanları

Pürüzsüz bir etki her $v \in \mathfrak{g}$ elemanını $M$ üzerinde bir vektör alanına çevirir. $v$'den gelen bu alana **infinitezimal üreteç** (infinitesimal generator) denir:
$$ V_v(x) = \frac{d}{dt} \Big|_{t = 0} \exp(tv) \cdot x . $$ {#eq:lgp-generator}
Akışı, @thm:lgp-exponential gereğince $\theta_t(x) = \exp(tv) \cdot x$'tir. $SO(3)$'ün $\mathbb{R}^3$ üzerindeki etkisi ve $v = \hat{\mathbf{a}}$ için @prop:lgp-rodrigues, $V_v(\mathbf{x}) = \hat{\mathbf{a}} \mathbf{x} = \mathbf{a} \times \mathbf{x}$ verir. Bu, Bölüm 5'teki $V_{\mathbf{a}}$ dönme alanıdır.

Şimdi @sec:lgp-lie-algebra içindeki işaret açıklanabilir. Bir matris grubu $\mathbb{R}^n$ üzerinde $A \cdot x = Ax$ ile etki etsin, yani $V_A(x) = Ax$ olsun. @prop:vff-bracket-coordinates içindeki $[X, Y] = DY \, X - DX \, Y$ ile
$$ [V_A, V_B](x) = BAx - ABx = -[A, B] x = -V_{[A, B]}(x) . $$
Yani $A \mapsto V_A$ parantezi ters çevirir ve $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ bu kuralın $SO(3)$ için biçimidir. Nedeni şudur: $\exp(tA) \cdot x$ akışı soldan çarpar, sol değişmez bir alanın akışı olan $g \exp(tA)$ ise sağdan çarpar (@thm:lgp-exponential). Bir sol etkinin infinitezimal üreteçleri, $M$ üzerine taşınmış sağ değişmez alanlardır ve sağ değişmez alanların parantezi ters işaretlidir. Gerçekten de $\iota$ ters alma dönüşümü için $d\iota_e = -\mathrm{id}$ olur ve $\iota$ her sol değişmez $v^L$ alanını $-v^R$ sağ değişmez alanına taşır. Bu yüzden $[v^R, w^R] = -[v, w]^R$ olur (@exr:lgp-right-invariant). Bazı kitaplar, $\mathfrak{g}$'nin parantezini sağ değişmez alanlardan tanımlayarak bu işaretten kaçınır.

::: check chk:lgp-actions
1. $SO(2)$'nin $\mathbb{R}^2$ üzerindeki dönmelerle etkisinin yörüngelerini ve sabitleyenlerini bulun. Hangi yörüngeler $SO(2)/H$ biçiminde homojen uzaylardır?
2. $SL(2, \mathbb{R})$'nin üst yarı düzlemde $z \mapsto \frac{az + b}{cz + d}$ ile etki ettiğini ve $i$'nin sabitleyeninin $SO(2)$ olduğunu gösterin. $\dim SL(2, \mathbb{R}) - \dim SO(2)$ kaçtır?
3. Afin grubun $\mathbb{R}$ üzerinde $x \mapsto ax + b$ ile etkisinin infinitezimal üreteçlerini, $(1, 0)$ noktasında $v_1 = \partial/\partial a$ ve $v_2 = \partial/\partial b$ için ve bunların parantezini hesaplayın.
:::
