---
title: "Sınır noktası"
source: content/N9-partial-differential-equations/03-laplace-equation/04-plp-hopf.md
source_hash: "2806dd1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hopf lemması

$u$, $U$ üzerinde harmonik olsun, sabit olmasın ve $\bar U$ üzerindeki maksimumunu bir $z$ sınır noktasında alsın. $z$'den $U$'nun içine doğru ilerlediğimizde fonksiyon azalır. Demek ki $\nu$ yönündeki türevi en az $0$'dır. Hopf lemması daha fazlasını söyler: bu türev pozitiftir.

::: theorem thm:plp-hopf (Hopf'un sınır noktası lemması) {lean="none: Mathlib has no Hopf boundary point lemma and no interior ball condition"}
$B = B(c, R)$, $z \in \partial B$ ve $\nu = (z - c)/R$ olsun. $u$, $B$ üzerinde $C^2$ sınıfından ve $B \cup \{z\}$ üzerinde sürekli olsun; $B$ üzerinde $\Delta u \ge 0$ olsun ve şu sağlansın:
$$ u(x) < u(z) \quad \text{şu noktaların her biri için: } x \in B . $$
O zaman şu geçerlidir:
$$ \liminf_{t \to 0^+} \frac{u(z) - u(z - t\nu)}{t} > 0 . $$ {#eq:plp-hopf}
Özel olarak, $u$'nun içeriden alınan $\partial_\nu u(z)$ türevi varsa bu türev pozitiftir.
:::

::: proof
Planın üç adımı vardır. $u$ bütün küreye kadar sürekli olsun diye yuvarı küçültün. Bir halka üzerinde, dış kürede $0$ olan, $\Delta v > 0$ olan ve dışa doğru pozitif bir hızla azalan bir $v$ fonksiyonu kurun. Sonra $u - u(z)$'yi $-v$'nin bir katıyla karşılaştırın.

*Adım 1.* Merkezi $\frac12(c + z)$ ve yarıçapı $\frac{R}{2}$ olan yuvarın sınırında $z$ vardır ve $\nu$ aynıdır. Kapanışı $B \cup \{z\}$ içindedir. Demek ki $B$'nin yerine bu yuvarı koyabiliriz. O zaman $u$, $\bar B$ üzerinde süreklidir ve $\bar B$ üzerinde, $z$ dışında, $u < u(z)$'dir. Yeni yarıçap için yine $R$ yazar ve merkezi $0$'a taşırız.

*Adım 2.* $A = \{ x : \frac{R}{2} < |x| < R \}$ olsun ve $\alpha > 0$ için şunu alın:
$$ v(x) = e^{-\alpha |x|^2} - e^{-\alpha R^2} . $$ {#eq:plp-barrier}
O zaman $|x| = R$ için $v = 0$ ve $A$'da $v > 0$'dır. $\partial v/\partial x_j = -2\alpha x_j e^{-\alpha |x|^2}$ eşitliğinden şunu elde ederiz:
$$ \Delta v = e^{-\alpha |x|^2} \big( 4\alpha^2 |x|^2 - 2n\alpha \big) . $$
$A$ üzerinde $4\alpha^2 |x|^2 \ge \alpha^2 R^2$'dir. Demek ki $\alpha = 4n/R^2$ ile parantez en az $\alpha (\alpha R^2 - 2n) = 2n\alpha > 0$'dır ve $A$ üzerinde $\Delta v > 0$'dır.

*Adım 3.* $|x| = \frac{R}{2}$ küresi kompakttır ve üzerinde $u < u(z)$'dir. Demek ki orada $u \le u(z) - m$ olan bir $m > 0$ vardır. $\eta > 0$'ı, bu küre üzerinde $\eta v \le m$ olacak kadar küçük seçin ve $\bar A$ üzerinde şunu alın:
$$ w = u - u(z) + \eta v $$
İç kürede $w \le -m + m = 0$'dır. Dış kürede $v = 0$ ve $w = u - u(z) \le 0$'dır. Ayrıca $A$ üzerinde $\Delta w \ge \eta \Delta v > 0$'dır. @lem:plp-weak-maximum gereğince $A$ üzerinde $w \le 0$'dır. Küçük $t > 0$ için bu, $z - t\nu \in A$ noktasında şunu verir:
$$ \frac{u(z) - u(z - t\nu)}{t} \ge \eta \, \frac{v(z - t\nu)}{t} \longrightarrow -\eta \, \partial_\nu v(z) = 2\eta \alpha R e^{-\alpha R^2} > 0 \qquad (t \to 0^+) . $$
Demek ki alt limit en az $2 \eta \alpha R e^{-\alpha R^2}$'dir.
:::

Bu, **Hopf'un sınır noktası lemması**dır (Hopf's boundary point lemma) ve @fig:plp-hopf ispatını gösteriyor. $v$ gibi, bir sınır noktasının yakınında başka bir fonksiyonu denetleyen bir fonksiyona engel denir. Bölüm 4 engelleri yine kullanır. Halka önemlidir: yuvarın merkezinde $\Delta v = -2n\alpha < 0$'dır.

::: figure fig:plp-hopf {fig=n9-plp-hopf width=0.95}
Hopf lemmasının ispatı. (a) $\frac{R}{2}$ ve $R$ yarıçaplı küreler arasındaki $A$ halkası ve $\nu$ normaliyle birlikte $z$ sınır noktası. (b) Düzlemde $R = 1$ ile $u = x_1$ için, $z$'ye giden yarıçap boyunca: $u - u(z)$'nin grafiği, $z$'ye pozitif bir eğimle varan $-\eta v$'nin altında kalır. Burada $\alpha = 4.5$ ve $\eta = 1.59$'dur. Her $\alpha > 4$ bu halka üzerinde $\Delta v > 0$ yapar, dolayısıyla bu daha küçük değer de işe yarar.
:::

::: example ex:plp-hopf-hypotheses (Varsayımlar ne işe yarar)
Birim yuvar üzerinde $u = x_1$ için $z = (1, 0, \dots, 0)$ maksimum noktasıdır ve $\partial_\nu u(z) = 1$'dir. Aynı yuvar üzerinde $u = -(1 - x_1)^2$ fonksiyonunun $z$'deki türevi, içeride $u < u(z)$ olmasına karşın $0$'dır. Lemma uygulanamaz, çünkü $\Delta u = -2 < 0$'dır. $U$'nun bir köşesinde, $U$ içinde olup köşeye değen bir yuvar yoktur. Orada bir harmonik fonksiyonun, türevi $0$ olan bir maksimumu olabilir (@exr:plp-corner).
:::

## Neumann problemi

::: definition def:plp-neumann (Neumann problemi)
$U$, sınırı $C^1$ sınıfından olan sınırlı bir açık küme olsun. $U$ üzerindeki $f$ ve $\partial U$ üzerindeki $h$ verileriyle **Laplace denklemi için Neumann problemi** (Neumann problem for the Laplace equation), şunları sağlayan bir $u$ bulmaktır:
$$ -\Delta u = f \ \text{ şurada: } U , \qquad \partial_\nu u = h \ \text{ şurada: } \partial U . $$ {#eq:plp-neumann}
Burada $u$, $U$ üzerinde $C^2$ sınıfından ve sınıra kadar $C^1$ sınıfındandır: $u$ ve birinci türevleri $\bar U$'ya sürekli olarak genişler. $\partial_\nu u$ türevi, genişletilmiş gradyanla $\nabla u \cdot \nu$'dür.
:::

::: lean def:plp-neumann
:::

Durağan bir sıcaklık için $h = 0$, ısı geçirmeyen bir sınır demektir. $u$ bir çözümse her $C$ sabiti için $u + C$ de bir çözümdür. Ayrıca veriler birbirine uymalıdır. $\partial U$ pürüzsüzse ve $u$ sınıra kadar pürüzsüzse diverjans teoremi $\int_{\partial U} h \, dS = -\int_U f \, dx$ verir (@ex:pcl-neumann örneğinde $f = 0$ durumu vardır). Aralarındaki fark bir sabitten fazla olan çözümler var mıdır?

$z \in \partial B$ olan bir $B \subseteq U$ yuvarı varsa $U$'nun $z \in \partial U$ noktasında bir iç yuvarı vardır deriz. $\partial U$, $C^1$ sınıfındansa $\partial B$ ve $\partial U$'nun $z$'deki teğet düzlemleri aynıdır. Demek ki $B$ ve $U$'nun $z$'deki dışa doğru normalleri de aynıdır. $C^2$ sınıfından bir sınırın her noktasında bir iç yuvar vardır [@gilbargtrudinger2001, Kısım 3.2].

::: corollary cor:plp-neumann (Bir sabit farkıyla teklik) {lean="none: needs the Green identities on a domain with a normal derivative, which Mathlib does not have"}
$U$ sınırlı, açık ve bağlantılı olsun; sınırı $C^1$ sınıfından olsun ve her sınır noktasında bir iç yuvarı olsun. $u_1$ ve $u_2$, aynı $f$ ve $h$ verileriyle @eq:plp-neumann Neumann problemini çözsün. O zaman $u_1 - u_2$ sabittir.
:::

::: proof
$w = u_1 - u_2$ fonksiyonu $U$ üzerinde harmonik, sınıra kadar $C^1$ sınıfındandır ve $\partial_\nu w = 0$'dır. $w$'nin sabit olmadığını varsayalım. $\bar U$ kompakt kümesi üzerinde bir maksimumu vardır ve @thm:plp-strong-maximum teoreminin 1. maddesi gereğince $U$'nun hiçbir noktası maksimum noktası değildir. Demek ki bir $z \in \partial U$ maksimum noktası vardır ve her $x \in U$ için $w(x) < w(z)$'dir.

$B \subseteq U$, $z$'de bir iç yuvar olsun. @thm:plp-hopf gereğince $\frac1t \big( w(z) - w(z - t\nu) \big)$'nün alt limiti pozitiftir. Ama bu fark bölümünün limiti $\partial_\nu w(z)$'dir. Gerçekten de şu geçerlidir:
$$ \frac{w(z) - w(z - t\nu)}{t} = \frac1t \int_0^t \nabla w(z - s\nu) \cdot \nu \, ds , $$
ve $\nabla w$, $\bar U$ üzerinde süreklidir. Demek ki $\partial_\nu w(z) > 0$'dır; bu bir çelişkidir.
:::

$U$ bağlantılı değilse her bileşen üzerinde bir sabit elde edilir ve sabitler farklı olabilir.

Birbirine uyan pürüzsüz veriler ve pürüzsüz bağlantılı bir $U$ için bir çözüm vardır. Bölüm 8'in yöntemleri ispata götürür.

::: check chk:plp-hopf
1. $u$, kapalı birim yuvarın yakınında harmonik olsun, sabit olmasın ve yuvar üzerindeki minimumunu $z$ sınır noktasında alsın. $\partial_\nu u(z)$'nin işareti nedir?
2. Hangi $f = \text{sabit}$ için, $\mathbb{R}^n$'nin birim yuvarı üzerinde $-\Delta u = f$, $\partial_\nu u = 1$ probleminin bir çözümü olabilir? Bir çözüm bulun.
3. @thm:plp-hopf teoreminin ispatı $v$'yi neden bütün yuvar üzerinde kullanmaz?
:::
