---
title: Yönlendirme
source: content/G3-curves-and-surfaces/03-regular-surfaces/05-rsf-orientation.md
source_hash: "3dee7e30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:rsf-unit-normal gereğince bir regüler yüzeyin her noktasında iki birim normal vardır. Yönlendirme, bunlardan birinin yüzey boyunca sürekli değişecek biçimde seçilmesidir. N2'de bir yüzeyin [[surface-orientation|yönlendirmesi]], yüzeyin pürüzsüz noktalarında sürekli bir birim normaldi (@def:orientation-surface). Burada onu bir regüler yüzey için tanımlıyoruz ve bir atlasın haritalarıyla ilişkilendiriyoruz.

## Birim normal alanlar

::: definition def:rsf-unit-normal-field (Birim normal alan)
$S$ bir regüler yüzey ve $A$, $S$'nin bir açık kümesi olsun. Her $\mathbf{p} \in A$ için $\mathbf{N}(\mathbf{p})$ vektörü $T_{\mathbf{p}}S$'ye ortogonal bir birim vektör olacak biçimdeki sürekli bir $\mathbf{N} \colon A \to \mathbb{R}^3$ dönüşümüne $A$ üzerinde bir **birim normal alan** (unit normal field) denir.
:::

::: lean def:rsf-unit-normal-field
:::

::: definition def:rsf-orientable (Yönlendirilebilir yüzey)
$S$ regüler yüzeyinin tamamında bir birim normal alan varsa $S$'ye **yönlendirilebilir** (orientable) denir. Böyle bir alanın seçimi $S$'nin bir [yönlendirme]{.idx}sidir ve yönlendirmesi olan bir yüzey [yönlendirilmiş yüzey]{.idx}dir.
:::

::: lean def:rsf-orientable
:::

Her $\mathbf{x} \colon U \to S$ haritası, $\mathbf{x}(U)$ üzerinde bir birim normal alan verir:
$$ \mathbf{N}_{\mathbf{x}} = \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} \circ \mathbf{x}^{-1} , $$ {#eq:rsf-chart-normal}
bu alan pürüzsüzdür, çünkü $\mathbf{x}^{-1}$, @lem:rsf-smooth-inverse içindeki pürüzsüz $\mathbf{G}$ dönüşümünün kısıtlamasıdır. Yani her yüzey, her noktasının yakınında yönlendirilebilirdir ve soru, yerel normallerin birbirine uyup uymadığıdır. $\mathbf{N}$, $\mathbf{x}(U)$ üzerinde bir birim normal alan ve $U$ [[path-connected|yol bağlantılı]] ise, $\mathbf{N} \cdot \mathbf{N}_{\mathbf{x}}$ fonksiyonu yalnızca $\pm 1$ değerlerini alan sürekli bir fonksiyondur. @prop:path-connected-ivt gereğince bu fonksiyon sabittir, dolayısıyla $\mathbf{x}(U)$'nun tamamında $\mathbf{N} = \mathbf{N}_{\mathbf{x}}$ ya da $\mathbf{N} = -\mathbf{N}_{\mathbf{x}}$ olur. Özel olarak her birim normal alan pürüzsüzdür.

::: theorem thm:rsf-orientable-atlas (Yönlendirme ve atlaslar)
Bir $S$ regüler yüzeyi ancak ve ancak, iki harita arasındaki her parametre değişiminin Jacobi determinantının, tanımlı olduğu her yerde pozitif olduğu bir atlası varsa yönlendirilebilirdir.
:::

::: proof
Atlasın bu özelliğe sahip olduğunu varsayalım. $\mathbf{x}(U)$ üzerinde $\mathbf{N} = \mathbf{N}_{\mathbf{x}}$ olsun. $\mathbf{p}$ aynı zamanda $\mathbf{y}(V)$ içindeyse, @eq:rsf-change-normal, $\det(D\mathbf{h}) > 0$ olmak üzere $\mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v$ verir, dolayısıyla $\mathbf{N}_{\mathbf{y}}(\mathbf{p}) = \mathbf{N}_{\mathbf{x}}(\mathbf{p})$ olur. Böylece $\mathbf{N}$, $S$ üzerinde iyi tanımlıdır ve süreklidir, çünkü her noktanın yakınında bir harita normalidir.

Tersine, $\mathbf{N}$, $S$ üzerinde bir birim normal alan olsun. Tanım kümesi $U$ açık bir daire olan bütün $\mathbf{x} \colon U \to S$ haritalarını alın. Bunlar $S$'yi örter, çünkü bir haritanın küçük bir daireye kısıtlaması da bir haritadır. Açık daire yol bağlantılı olduğundan $\mathbf{x}(U)$ üzerinde $\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$ olur. İşaret $-$ ise, yansıtılmış daire üzerinde $\mathbf{x}(u, v)$'yi $\mathbf{x}(v, u)$ ile değiştirin. Bu, $\mathbf{x}_u \times \mathbf{x}_v$'nin işaretini değiştirir. Artık atlasın her haritası için $\mathbf{N}_{\mathbf{x}} = \mathbf{N}$ olur ve @eq:rsf-change-normal, her parametre değişimi için $\det(D\mathbf{h}) > 0$ olduğunu gösterir.
:::

Tek haritalı bir yüzey yönlendirilebilirdir, örneğin bir grafik. Ortak kısmı yol bağlantılı olan iki haritalı bir yüzey de öyledir. Parametre değişiminin Jacobi determinantı süreklidir ve $0$ değildir, dolayısıyla tek bir işareti vardır ve haritalardan birinde $u$ ile $v$'nin yer değiştirmesi onu pozitif yapar. @ex:rsf-sphere-orientation örneği bunu küre için gösterir. Her seviye kümesi de yönlendirilebilirdir.

::: proposition prop:rsf-level-orientable (Seviye kümeleri yönlendirilebilirdir)
$\mathbb{R}^3$'ün bir açık kümesi üzerinde pürüzsüz bir $F$ fonksiyonunun regüler değeri $c$ olmak üzere $S = F^{-1}(c)$ olsun. O zaman $\mathbf{N} = \nabla F / \lVert \nabla F \rVert$, $S$ üzerinde bir birim normal alandır, dolayısıyla $S$ yönlendirilebilirdir.
:::

::: proof
$\mathbf{N}$ süreklidir, çünkü $\nabla F$ süreklidir ve $S$ üzerinde sıfır olmaz. @cor:rsf-level-tangent gereğince $\mathbf{N}(\mathbf{p})$, $T_{\mathbf{p}}S$'ye ortogonaldir.
:::

::: lean prop:rsf-level-orientable
:::

::: example ex:rsf-sphere-orientation (Kürenin iki yönlendirmesi)
$F = x^2 + y^2 + z^2$ için @prop:rsf-level-orientable içindeki alan $\mathbf{N}(\mathbf{p}) = \mathbf{p}$'dir, yani [dışa doğru normal]{.idx}dir. Kuzey kutbundan alınan stereografik haritanın, @eq:rsf-stereo-inverse, harita normali $-\mathbf{p}$'dir ve güney kutbundan alınan haritanınki $+\mathbf{p}$'dir. Bu iki haritanın atlası @thm:rsf-orientable-atlas içindeki özelliğe sahip değildir. Parametre değişimi $\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$, birim çembere göre bir evirtimdir ve Jacobi determinantı $-1/(\bar u^2 + \bar v^2)^2 < 0$'dır. İkinci haritada $\bar v$ yerine $-\bar v$ alırsak determinant pozitif olur.
:::

## Möbius şeridi

$\mathbf{r}$, @eq:surf-mobius dönüşümü olsun. Bu dönüşüm bütün gerçek $u$ için ve $|v| < \tfrac{1}{2}$ için tanımlıdır. $M$ de onun görüntüsü, yani kenarı olmayan açık [[mobius-band|Möbius şeridi]] olsun. @fig:rsf-orientation içindeki resim onu küreyle karşılaştırır. Dönüşüm $\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$ koşulunu sağlar. Kısıtlamaları
$$ \mathbf{x} = \mathbf{r}\big|_{(0, 2\pi) \times (-\frac12, \frac12)} , \qquad \mathbf{y} = \mathbf{r}\big|_{(-\pi, \pi) \times (-\frac12, \frac12)} $$
birebir ve regülerdir, ayrıca $M$'nin haritalarıdır. Birlikte $M$'yi örterler.

$\mathbf{x}(U) \cap \mathbf{y}(V)$ ortak kısmı iki parçadan oluşur. $0 < u < \pi$ olan parçada parametre değişimi birim dönüşümdür ve determinantı $+1$'dir. $\mathbf{x}$ haritasında $\pi < u < 2\pi$ olan parçada, bir $\mathbf{r}(u, v)$ noktası $\mathbf{y}$ haritasında $\mathbf{r}(u - 2\pi, -v)$'dir. Yani değişim $(u, v) \mapsto (u - 2\pi, -v)$ olur ve determinantı $-1$'dir. Haritalardan birinde $v$'nin işaretini değiştirirsek iki determinant yer değiştirir ve sorun kalır. Bu, @prop:mobius-not-orientable önermesinin merkez çember boyunca bulduğu @eq:rsf-change-normal işaretidir. O önerme $M$ üzerinde hiçbir birim normal alan olmadığını gösterir, dolayısıyla @thm:rsf-orientable-atlas gereğince $M$'nin hiçbir atlası bundan daha iyisini yapamaz.

::: figure fig:rsf-orientation {fig=g3-rsf-orientation width=1.0}
Solda: küre üzerinde dışa doğru birim normal alan. Sağda: Möbius şeridi ve merkez çemberi boyunca harita normali. Bir tur sonra normal, başlangıç noktasına ters yönle döner.
:::

Açık Möbius şeridi $\mathbb{R}^3$'te kapalı bir küme değildir ve kompakt değildir. Bu gereklidir. $\mathbb{R}^3$'teki her kompakt regüler yüzey yönlendirilebilirdir [@samelson1969]. Yani projektif düzlem ya da Klein şişesi gibi yönlendirilemeyen kompakt bir yüzey, $\mathbb{R}^3$'te bir regüler yüzey değildir. Yüzey $\mathbb{R}^3$'e daldırılabilir, ama o zaman kendisiyle kesişir.

::: check chk:rsf-orientation
1. $x^2 + y^2 = 1$ silindiri üzerinde bir birim normal alan verin.
2. $\mathbf{x}(u, v) = (u, v, f(u, v))$ haritasının yukarı doğru normali verdiğini gösterin.
3. @thm:rsf-orientable-atlas ispatı neden bütün açık kümeler üzerindeki haritaları değil de daireler üzerindeki haritaları kullanır?
:::
