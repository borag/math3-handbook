---
title: Homeomorfizmalar
source: content/G1-topology/02-maps-and-homeomorphisms/03-tmap-homeomorphisms.md
source_hash: "150f45c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Topoloji açısından iki uzay, açık kümelerini eşleyen bir birebir örten dönüşüm olduğunda aynıdır. N3 bunu metrik uzaylar için tanımlar (@def:mcont-homeomorphism) ve tanım yalnızca sürekliliği kullanır.

::: definition def:tmap-homeomorphism (Homeomorfizma)
$f$ ve tersi $f^{-1}$ sürekli olan birebir örten bir $f \colon X \to Y$ dönüşümüne **homeomorfizma** (homeomorphism) denir. Bu durumda $X$ ve $Y$ uzaylarına **homeomorf** (homeomorphic) denir ve $X \cong Y$ yazarız.
:::

::: lean def:tmap-homeomorphism
:::

Birebir örten bir $f$ dönüşümü, ancak ve ancak şu koşulu sağlıyorsa bir homeomorfizmadır: her $U \subseteq X$ için, $f(U)$ kümesi ancak ve ancak $U$ kümesi $X$ içinde açıksa $Y$ içinde açıktır. Çünkü $U$'nun $f^{-1}$ altındaki ters görüntüsü $f(U)$'dur. Yani $f$, $X$'in topolojisini $Y$'nin topolojisine taşır. Bir homeomorfizmanın tersi ve iki homeomorfizmanın bileşkesi, @prop:tmap-composition gereğince birer homeomorfizmadır; bu yüzden $\cong$ yansıyan, simetrik ve geçişkendir. Artık bir [[topological-property|topolojik özellik]], uzayların her homeomorfizmanın koruduğu bir özelliğidir: ayrık olmak, sayılabilir bir tabanı olmak ya da metriklenebilir olmak gibi.

::: example ex:tmap-interval-line (Bir aralık ve doğru)
$t \mapsto \tan(\pi (t - \tfrac12))$ dönüşümü, $(0, 1)$'den $\mathbb{R}$ üzerine sürekli bir birebir örten dönüşümdür ve tersi olan $x \mapsto \tfrac12 + \tfrac1\pi \arctan x$ süreklidir. Yani $(0, 1) \cong \mathbb{R}$ olur. $t \mapsto a + (b - a) t$ afin dönüşümleriyle her $(a, b)$ açık aralığı $\mathbb{R}$'ye homeomorftur. Sınırlı olmak bir topolojik özellik değildir.
:::

$S^1 = \{ (u, v) \in \mathbb{R}^2 : u^2 + v^2 = 1 \}$ çemberinden bir nokta çıkarılınca kalan küme doğruya homeomorftur. Dönüşüm, @fig:tmap-stereographic içindeki resimde olduğu gibi, $N = (0, 1)$ kuzey kutbundan ve $p$'den geçen doğruyu çizer ve bu doğrunun $v = 0$ eksenini kestiği noktayı alır.

::: proposition prop:tmap-stereographic (Stereografik izdüşüm)
$\sigma(u, v) = u / (1 - v)$ dönüşümü, $S^1 \setminus \{ N \}$'den $\mathbb{R}$ üzerine bir homeomorfizmadır ve tersi şudur:
$$ \tau(t) = \Big( \frac{2t}{t^2 + 1}, \frac{t^2 - 1}{t^2 + 1} \Big) . $$
:::

::: proof
İki dönüşüm de paydaları sıfır olmayan polinomların oranları olarak süreklidir, çünkü $S^1 \setminus \{ N \}$ üzerinde $v \ne 1$ olur. $(2t)^2 + (t^2 - 1)^2 = (t^2 + 1)^2$ olduğundan $\tau(t)$ noktası $S^1$ üzerindedir ve $\tau(t) \ne N$ olur. Sonra $1 - (t^2 - 1)/(t^2 + 1) = 2/(t^2 + 1)$ olduğundan $\sigma(\tau(t)) = t$ olur. $S^1$ üzerinde $v \ne 1$ olan bir $(u, v)$ ve $t = u/(1 - v)$ için $t^2 = (1 - v^2)/(1 - v)^2 = (1 + v)/(1 - v)$ buluruz. Böylece $t^2 + 1 = 2/(1 - v)$ ve $t^2 - 1 = 2v/(1 - v)$ olur ve $\tau(t) = (u, v)$ elde ederiz. Demek ki $\sigma$ ve $\tau$ birbirinin tersi olan birebir örten dönüşümlerdir.
:::

::: figure fig:tmap-stereographic {fig=g1-tmap-stereographic width=0.95}
Stereografik izdüşüm. $N$'den ve çemberin bir $p$ noktasından geçen doğru, ekseni $\sigma(p)$ noktasında keser. $N$'nin yakınındaki noktalar eksen üzerinde çok uzağa gider, çemberin alt yarısı da $(-1, 1)$ üzerine gider.
:::

Aynı formül $\mathbb{R}^{n+1}$ içindeki küre üzerinde de işe yarar (@exr:mcon-sphere). Sürekli bir birebir örten dönüşümün homeomorfizma olması gerekmez ve N3 bir örnek verir (@ex:mcont-circle-bijection). Açık kümeler diliyle nedeni kısadır.

::: example ex:tmap-wrap (Bir aralığı çemberin çevresine sarma)
$w(t) = (\cos 2\pi t, \sin 2\pi t)$ dönüşümü, $[0, 1)$'den $S^1$ üzerine sürekli bir birebir örten dönüşümdür. $U = [0, \tfrac14)$ kümesi, $(-1, \tfrac14) \cap [0, 1)$ olarak $[0, 1)$ içinde açıktır. Görüntüsü $w(U)$, $w(0) = (1, 0)$ noktasından başlayıp yalnızca tek bir yöne giden bir yaydır. $S^1$'in $(1, 0)$'ı içeren her açık kümesi, $t$'nin $1$'e yakın olduğu $w(t)$ noktalarını da içerir ve bu noktalar $w(U)$ içinde değildir. Yani $w(U)$ açık değildir ve $w^{-1}$ sürekli değildir (@fig:tmap-wrap).
:::

::: figure fig:tmap-wrap {fig=g1-tmap-wrap width=0.95}
$w$ dönüşümü $[0, 1)$'i çemberin çevresine bir kez sarar. $U = [0, \tfrac14)$ açık kümesi, $w(0)$'da biten kalın bir yaya gider. $t$'nin $1$'e yakın olduğu gri $w(t)$ noktaları, $w(U)$'nun dışında kalarak $w(0)$'a aşağıdan yaklaşır.
:::

İki uzayın homeomorf olmadığını ispatlamak için birinde olan, ötekinde olmayan bir topolojik özellik buluruz. N3, bir nokta çıkarılınca geriye kalan parçaları sayar (@def:mcon-cut-point); @fig:tmap-letters içindeki resim büyük harfleri bu yolla sınıflandırır. Her kutunun içindeki harfler homeomorftur; Bölüm 4 bu değişmezleri topolojik uzaylar için ispatlar.

::: figure fig:tmap-letters {fig=g1-tmap-letters width=1}
İnce çizgilerle çizilmiş büyük harfler, sekiz sınıfta. Bir nokta, üç ya da daha fazla çizginin buluştuğu bir yeri gösterir. Aynı kutudaki harfler homeomorftur, farklı kutulardaki harfler homeomorf değildir.
:::

Çoğu zaman bir uzay, başka bir uzayın içinde bir kopya olarak bulunur.

::: definition def:tmap-embedding (Gömme)
Birebir ve sürekli olan ve $f(X)$ üzerindeki alt uzay topolojisiyle $f \colon X \to f(X)$ birebir örten dönüşümü bir homeomorfizma olan bir $f \colon X \to Y$ dönüşümüne **gömme** (embedding) denir.
:::

::: lean def:tmap-embedding
:::

Bir $A \subseteq X$ alt kümesinin içerme dönüşümü bir gömmedir. Sürekli bir $g \colon \mathbb{R} \to \mathbb{R}$ için $x \mapsto (x, g(x))$ dönüşümü, $\mathbb{R}$'nin $g$'nin grafiği üzerine bir gömmesidir, çünkü tersi $(x, y) \mapsto x$ izdüşümünün kısıtlamasıdır. @ex:tmap-wrap örneğindeki $w$ dönüşümü birebir ve süreklidir, ama bir gömme değildir.

::: check chk:tmap-homeomorphisms
1. $(0, 1)$'den $(0, \infty)$ üzerine bir homeomorfizma bulun.
2. Ayrık topolojisiyle $\mathbb{R}$'den olağan topolojisiyle $\mathbb{R}$'ye giden birim dönüşüm bir homeomorfizma mıdır?
3. Bir homeomorfizmanın her $A$ kümesinin kapanışını $f(A)$'nın kapanışı üzerine gönderdiğini gösterin.
:::
