---
title: Sınır varken ters görüntüler
source: content/G9-differential-topology/02-transversality/02-trnv-preimages.md
source_hash: "be69e7b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kenarı olan bir yüzeyi kesip geçen bir eğri kenarda durabilir. Kenara değerse orada tuhaf şeyler yapabilir. Bu yüzden sınırı olan bir manifold için, sınır dönüşümü üzerine ikinci bir koşula ihtiyacımız var. @fig:trnv-boundary bu koşulun sağlandığı bir durumu ve sağlanmadığı bir durumu gösteriyor.

::: figure fig:trnv-boundary {fig=g9-trnv-boundary width=0.95}
$z \geq 0$ koşulunu sağlayan $X$ yarım küresi, iki düzlemle kesilmiş. (a) $x = 1/2$ düzlemi $X$'e ve kenarına transversaldir. $X$'i, iki ucu kenar üzerinde olan bir yarım çember boyunca keser. (b) $x + z = 1$ düzlemi $X$'e transversaldir ama kenarına transversal değildir. $X$'i, kenara $(1, 0, 0)$ noktasında değen tam bir çember boyunca keser.
:::

## İki koşul

::: example ex:trnv-half-sphere (Bir yarım küre ve düzlemler)
$X$, $S^2$ üzerinde $z \geq 0$ olan noktaların kümesi olsun ve $f \colon X \to \mathbb{R}^3$ içerme dönüşümü olsun. @fig:trnv-boundary (a) içinde $x = 1/2$ düzlemi $y^2 + z^2 = 3/4$, $z \geq 0$ yarım çemberini verir. Bu, sınırı olan bir manifolddur ve sınırı, kenar üzerindeki iki noktasının kümesidir.

Şimdi $Z_m$, $m \neq 0$ olmak üzere $z = m(1 - x)$ düzlemi olsun. Bu düzlem $\partial X$ kenarıyla, yani $x^2 + y^2 = 1$, $z = 0$ çemberiyle, yalnızca $p = (1, 0, 0)$ noktasında kesişir. $Z_m$'nin $(m, 0, 1)$ normal vektörü $p$'nin bir katı değildir, bu yüzden $f$, $p$ noktasında $Z_m$'ye transversaldir. $\partial X$'in $p$ noktasındaki teğet doğrusu $(0, 1, 0)$ tarafından gerilir ve bu vektör düzlemin içindedir, bu yüzden $\partial f$, $Z_m$'ye transversal değildir. $m = 1$ için $f^{-1}(Z_1)$ ters görüntüsü tam bir çemberdir. $\partial X$ üzerinde bir noktası vardır ama sınırı yoktur. $m = -1$ için düzlem, $x < 1$ iken $z = 0$ diskinin altında kalır ve $f^{-1}(Z_{-1})$ yalnız $p$ noktasından oluşur. Bu kümenin boyutu, $Z_{-1}$'in koboyutunun vadettiği $1$ boyutu bile değildir.
:::

::: theorem thm:trnv-preimage-boundary (Transversal dönüşümler altında ters görüntüler, sınır varken) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ sınırı olan bir manifold olsun ve $Z \subseteq N$, koboyutu $k$ olan, sınırı olmayan, $N$ içinde kapalı olan ya da olmayan bir gömülü altmanifold olsun. $f \colon X \to N$ pürüzsüz olsun ve $f \pitchfork Z$ ile $\partial f \pitchfork Z$ sağlansın. O zaman $W = f^{-1}(Z)$ ya boştur ya da $X$'in, koboyutu $k$ olan, sınırı olan bir altmanifoldudur. Sınırı $W \cap \partial X$ kümesidir ve teğet uzayları şunlardır:
$$ T_xW = (df_x)^{-1}(T_{f(x)}Z) . $$ {#eq:trnv-preimage-tangent}
$Z$, $N$ içinde kapalıysa $W$, $X$ içinde kapalıdır ve $X$ kompaktsa $W$ da kompakttır.
:::

::: proof
$x \in W$ olsun. Bir dilim haritası (@thm:sie-slice-chart) sayesinde $N$ içinde bir açık $V \ni f(x)$ kümesi ve $Z \cap V = \Phi^{-1}(\mathbf{0})$ koşulunu sağlayan bir $\Phi \colon V \to \mathbb{R}^k$ batırması vardır. $q \in Z \cap V$ için $d\Phi_q$'nun çekirdeği $T_qZ$ uzayıdır. $X' = f^{-1}(V)$ kümesi $X$ içinde açıktır ve $W \cap X' = (\Phi \circ f)^{-1}(\mathbf{0})$ olur.

$\mathbf{0}$'ın, $\Phi \circ f$'nin $X'$ üzerindeki bir regüler değeri olduğunu kontrol edelim. $x' \in W \cap X'$ ve $q = f(x')$ olsun. $d\Phi_q$ dönüşümü örtendir ve $T_qZ$ üzerinde sıfırdır, bu yüzden @eq:trnv-transverse-at eşitliği $d\Phi_q(df_{x'}(T_{x'}X)) = d\Phi_q(T_qN) = \mathbb{R}^k$ verir. $W \cap \partial X'$ kümesinin bir noktasında, $\partial f$ ile yapılan aynı hesap $\mathbf{0}$'ın sınır dönüşümünün bir regüler değeri olduğunu gösterir. @thm:msrd-preimage-boundary gereğince $W \cap X'$ kümesi, sınırı $W \cap \partial X'$ ve koboyutu $k$ olan, sınırı olan bir manifolddur. $x$ noktasındaki teğet uzayı $\ker d(\Phi \circ f)_x$ içindedir ve bu çekirdek $(df_x)^{-1}(T_{f(x)}Z)$ uzayıdır. Her ikisinin de boyutu $\dim X - k$'dir, bu yüzden eşittirler.

$X'$ kümeleri $W$'yi örter. Bir örtüşme üzerinde iki pürüzsüz yapı aynıdır. Her ikisinde de bir fonksiyon, ancak ve ancak yerel olarak $X$ üzerindeki pürüzsüz bir fonksiyonun kısıtlaması ise pürüzsüzdür. O hâlde $W$, sınırı olan bir altmanifolddur. Son cümle doğrudur, çünkü $f$ süreklidir ve kompakt bir uzayın kapalı bir alt kümesi kompakttır.
:::

İki uç duruma izin verilir. $k = 0$ ise $Z$, $N$ içinde açıktır ve $W$, $X$ içinde açıktır. $k = \dim X$ ise $\partial X$'in boyutu, hem transversal olup hem de $Z$ ile kesişmesi için fazla küçüktür. O hâlde $W$, hepsi $X$'in iç noktası olan yalıtılmış noktalardan oluşan bir kümedir. $X$ kompakt ve $Z$ kapalı ise bu küme sonludur.

Bir $P \subseteq N$ altmanifoldunun içerme dönüşümü $Z$'ye transversal ise $P$, $Z$'ye transversaldir. O zaman teorem, $P \cap Z$ kümesinin ya boş ya da boyutu $\dim P + \dim Z - \dim N$ olan bir altmanifold olduğunu söyler.

::: example ex:trnv-sphere-cylinder (Bir küre ve bir silindir)
$S^2$ birim küre olsun ve $C$, $b \neq 0$ olmak üzere $(x - a)^2 + y^2 = b^2$ silindiri olsun. $a \geq 0$ alabiliriz, çünkü $x \mapsto -x$ yansıması $a$'nın işaretini değiştirir. Ortak bir noktadaki normal vektörler $(x, y, z)$ ve $(x - a, y, 0)$'dır ve her ikisi de $\mathbf{0}$'dan farklıdır. Yüzeyler orada, ancak ve ancak vektörlerden biri öbürünün bir katı ise transversal değildir. Bunun için $z = 0$ ve $xy - (x - a)y = ay = 0$ gerekir.

- $a \neq 0$ ise $y = 0$, dolayısıyla $x = \pm 1$ olur ve nokta, ancak ve ancak $b^2 = (\pm 1 - a)^2$ ise $C$ üzerindedir.
- $a = 0$ ise $z = 0$ eşitliği $x^2 + y^2 = 1$ verir, dolayısıyla $b^2 = 1$ olur.

Her iki durumda da $|b| = |1 - a|$ ya da $|b| = |1 + a|$ olur. Tersine, bu denklemlerden biri sağlanıyorsa $(1, 0, 0)$ ya da $(-1, 0, 0)$, normal vektörleri paralel olan ortak bir noktadır. O hâlde $S^2$ ile $C$, ancak ve ancak $|b| \neq |1 - a|$ ve $|b| \neq |1 + a|$ ise transversaldir.

$a = 1/2$ için iki kötü yarıçap $1/2$ ve $3/2$'dir. $|b| < 1/2$ için silindirin ekseni küreyi deler ve kesişim iki kapalı eğridir. $1/2 < |b| < 3/2$ için kesişim bir kapalı eğridir, $|b| > 3/2$ için ise boştur. $|b| = 1/2$ için kesişim, çift noktası $(1, 0, 0)$ olan bir sekiz şeklidir ve bu eğri bir altmanifold değildir. $|b| = 3/2$ için kesişim $(-1, 0, 0)$ noktasıdır.
:::

## Aileler

G4, transversal bir ailede hemen her üyenin transversal olduğunu ispatladı (@prop:pou-parametric). Buna, sınırı olan bir manifold üzerindeki dönüşümler için ve aynı parametrede sınır dönüşümü için ihtiyacımız var.

::: theorem thm:trnv-parametric (Ailelerde transversallik, sınır varken) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ sınırı olan bir manifold, $S$ ve $N$ sınırı olmayan manifoldlar olsun ve $Z_1, Z_2, \dots$, $N$'nin sınırı olmayan, sonlu ya da sayılabilir sayıda gömülü altmanifoldu olsun. $F \colon X \times S \to N$ pürüzsüz olsun. $F$'nin ve $\partial X \times S$ üzerine kısıtlaması olan $\partial F$'nin her $Z_i$'ye transversal olduğunu varsayalım. O zaman sıfır ölçülü bir kümenin dışındaki bütün $s \in S$ için hem $f_s = F(\cdot, s)$ hem de $\partial f_s$ her $Z_i$'ye transversaldir.
:::

::: proof
Önce $i$'yi sabit tutalım. $\operatorname{Int} X$ içi, sınırı olmayan bir manifolddur ve $F$, $\operatorname{Int} X \times S$ üzerinde $Z_i$'ye transversaldir. O hâlde @prop:pou-parametric gereğince sıfır ölçülü öyle bir $E_i \subseteq S$ kümesi vardır ki $s \notin E_i$ için $f_s$ bütün iç noktalarda $Z_i$'ye transversaldir. Bu önermenin ispatı, Sard teoremini (@thm:pou-sard) $F^{-1}(Z_i)$'nin $S$ üzerine izdüşümüne uygular. $\partial X$ sınırı da sınırı olmayan bir manifolddur ve aynı önerme $\partial F$ için, sıfır ölçülü öyle bir $E_i'$ kümesi verir ki $s \notin E_i'$ için $\partial f_s \pitchfork Z_i$ olur.

$s \notin E_i \cup E_i'$ olsun ve $x \in \partial X$, $f_s(x) \in Z_i$ koşulunu sağlasın. O zaman $d(\partial f_s)_x(T_x(\partial X))$ ve $T_{f_s(x)}Z_i$ birlikte $T_{f_s(x)}N$'yi gerer. $T_x(\partial X) \subseteq T_xX$ olduğundan $f_s$ dönüşümü de $x$ noktasında $Z_i$'ye transversaldir. Bütün $E_i$ ve $E_i'$ kümelerinin sayılabilir birleşimi sıfır ölçülüdür.
:::

“Hemen” sözcüğü atılamaz. $X = [0, \infty)$ yarı doğrusu üzerindeki $F(x, s) = x + s$ ailesi ve $Z = \{0\}$ için $\partial f_s$ dönüşümü $0$ noktasını $s$'ye gönderir. $s = 0$ için $Z$'ye isabet eder ve transversal değildir. $F$ üzerindeki varsayım da gereklidir: $F(x, s) = x^2$ ifadesi $s$'ye bağlı değilse hiçbir $f_s$, $\{0\}$'a transversal değildir.

::: check chk:trnv-preimages
1. $X = [0, 1]$, $f(x) = x(1 - x)$ ve $Z = \{0\} \subset \mathbb{R}$ olsun. $f \pitchfork Z$ midir? $\partial f \pitchfork Z$ midir? Bu, $f^{-1}(Z)$ hakkında ne söyler?
2. Birim kürenin $(x - 3)^2 + y^2 = b^2$ silindiriyle kesişimini her $b > 0$ için bulun. Hangi $b$ değerleri için kesişim transversaldir?
3. @thm:trnv-parametric içinde $X \times S$ neden sınırı olan bir manifolddur ve $S$'nin bir sınırı olsaydı bu neden sorun çıkarırdı?
:::
