---
title: Sürekli dönüşümler pürüzsüz olur
source: content/G9-differential-topology/02-transversality/03-trnv-approximation.md
source_hash: "666c13e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerindeki sürekli bir fonksiyonun yerine ona yakın pürüzsüz bir fonksiyon konabilir: ortalamalar alın. Eğri bir $N$ manifoldunda ortalama yoktur, çünkü $N$'nin iki noktasının toplamının bir anlamı yoktur. Çıkış yolu, $N$'yi bir Öklid uzayına koymak, ortalamaları orada almak ve sonucu $N$'ye geri itmektir. Bu itme bir retraksiyondur ve bu kısım önce onu kurar.

## Küçük fonksiyonlar

@thm:pou-partition-exists ispatı, sınırı olan bir $X$ manifoldu için de geçerlidir: yarı uzaya giden bir haritada, $\mathbb{R}^m$ üzerindeki tümsek fonksiyonlarının kısıtlamalarını kullanın. Böylece $X$'in pürüzsüz birimin ayrışımları ve @prop:pou-cutoff içindeki gibi, kapalı kümeler için kesme fonksiyonları vardır. Sonraki lemma, yerel sınırları tek bir pürüzsüz sınıra dönüştürür.

::: lemma lem:trnv-small-function (Yerel sınırlardan tek bir sınır) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
$(V_i)$, $X$'in bir açık örtüsü olsun ve her $i$ için $c_i > 0$ bir sayı olsun. Öyle bir pürüzsüz $\eta \colon X \to (0, \infty)$ fonksiyonu vardır ki her $x \in X$ için $x \in V_i$ ve $\eta(x) \leq c_i$ olan bir $i$ indisi vardır.
:::

::: proof
$(\psi_i)$, $(V_i)$ örtüsüne bağlı bir pürüzsüz birimin ayrışımı olsun ve $\eta = \sum_i c_i \psi_i$ olsun. $x$ noktasında yalnızca sonlu sayıda $\psi_i(x)$ değeri $0$'dan farklıdır ve $\eta(x)$, bunların $c_i$ sayılarının bir ortalamasıdır. Bu yüzden $\eta(x)$ en çok bu $c_i$ sayılarının en büyüğü kadardır ve bu $i$ için $x \in V_i$ olur.
:::

## Retraksiyonu olan bir komşuluk

@thm:msrd-whitney gereğince $N$'yi, bir $\mathbb{R}^K$ uzayının kapalı bir alt küme olan bir altmanifoldu olarak alabiliriz. Bu bölümde $|y - y'|$, $\mathbb{R}^K$ içindeki uzaklıktır. @fig:trnv-retraction istediğimiz komşuluğu gösteriyor.

::: figure fig:trnv-retraction {fig=g9-trnv-retraction width=0.95}
Düzlemin iki bileşenli $N$ altmanifoldu, orijinin yakınında ve sağa doğru. Bileşenler $x$ ekseni ile $x > 0$ için $y = 2/x$ eğrisidir. Boyalı $U$ komşuluğu kısa normal doğru parçalarından oluşur. $\rho$ retraksiyonu her doğru parçasını onun $N$ üzerindeki noktasına, burada $u$ noktasını $\rho(u)$ noktasına gönderir. İki bileşen sonsuzda birbirine yaklaşır, bu yüzden doğru parçaları orada kısalmak zorundadır.
:::

::: lemma lem:trnv-retraction (Pürüzsüz bir retraksiyon) {lean="none: Mathlib has no tubular neighbourhoods"}
$N \subseteq \mathbb{R}^K$, sınırı olmayan bir gömülü altmanifold olsun. $N \subseteq U$ olan bir $U \subseteq \mathbb{R}^K$ açık kümesi ve her $y \in N$ için $\rho(y) = y$ olan pürüzsüz bir $\rho \colon U \to N$ dönüşümü vardır ve $\rho$ bir batırmadır.
:::

::: proof
*Plan.* $NN$ normal demeti üzerindeki $E(y, v) = y + v$ dönüşümü, sıfır kesiti boyunca bir yerel difeomorfizmadır. $y$ ile değişen ve $E$'yi birebir yapan bir yarıçap buluruz. O zaman $\rho$, $E$'nin tersi ile ardından gelen $N$'ye izdüşümün bileşkesidir. Kompakt $N$ için bu, @thm:vbd-tubular ile verilen teoremdir.

$NN = \{ (y, v) : y \in N, \ v \perp T_yN \}$ normal demeti $K$ boyutlu bir manifolddur (@prop:vbd-normal-subbundle). $(y, \mathbf{0})$ noktasında $E$'nin diferansiyeli, $T_yN$ üzerinde ve normal uzay üzerinde özdeşliktir, dolayısıyla bir izomorfizmadır. $y \in N$ ve $c > 0$ için $V_c(y)$, $|y' - y| < c$ ve $|v'| < c$ olan $(y', v') \in NN$ ikililerinin kümesi olsun. @thm:tgt-inverse-function gereğince $E$, küçük $c$ için $V_c(y)$ kümesini bir açık küme üzerine difeomorfik olarak gönderir. $R(y)$, böyle bütün $c \leq 1$ sayılarının supremumu olsun. O zaman $E$, $V_{R(y)}(y)$ üzerinde de bir difeomorfizmadır, çünkü bu küme daha küçük olanların birleşimidir.

$|y - y'| < R(y)$ ise $c = R(y) - |y - y'|$ için $V_c(y') \subseteq V_{R(y)}(y)$ olur. Bu yüzden $R(y') \geq R(y) - |y - y'|$ olur. Bu, $|y - y'| \geq R(y)$ ise de geçerlidir. Dolayısıyla $|R(y) - R(y')| \leq |y - y'|$ olur ve $R$ süreklidir.

$D = \{ (y, v) \in NN : |v| < R(y)/2 \}$ olsun; bu, sıfır kesitini içeren bir açık kümedir. $E$'nin $D$ üzerinde birebir olduğunu gösterelim. Her iki ikili de $D$ içinde olmak üzere $y + v = y' + v'$ olsun ve $R(y') \leq R(y)$ olsun. O zaman $|y - y'| = |v' - v| < R(y)$ olur, dolayısıyla her iki ikili de $E$'nin birebir olduğu $V_{R(y)}(y)$ içindedir. Bu yüzden $(y, v) = (y', v')$ olur. Dolayısıyla $E$, $D$'yi bir $U \supseteq N$ açık kümesi üzerine difeomorfik olarak gönderir. $\pi(y, v) = y$ olmak üzere $\rho = \pi \circ (E|_D)^{-1}$ koyalım. Bu dönüşüm pürüzsüzdür, $\pi$ bir batırma olduğu için o da bir batırmadır ve $\rho(y) = \pi(y, \mathbf{0}) = y$ olur.
:::

$N$ kompakt ise bütün noktalar için aynı yarıçap yeter. Genel olarak, @fig:trnv-retraction ile gösterildiği gibi, hiçbir sabit yarıçap işe yaramaz.

## Yaklaşım teoremi

::: lemma lem:trnv-euclidean (Bir Öklid uzayında yaklaşım) {lean="none: Mathlib has it as Continuous.exists_contMDiff_approx_and_eqOn"}
$A \subseteq X$ kapalı olsun, $f \colon X \to \mathbb{R}^K$ sürekli ve bir $O \supseteq A$ açık kümesi üzerinde pürüzsüz olsun. $\delta \colon X \to (0, \infty)$ sürekli olsun. Bütün $x$ için $|g(x) - f(x)| < \delta(x)$ olan ve $A$'nın bir komşuluğunda $g = f$ olan pürüzsüz bir $g \colon X \to \mathbb{R}^K$ vardır.
:::

::: proof
$A \subseteq O' \subseteq \overline{O'} \subseteq O$ olan bir $O'$ açık kümesi seçelim. Her $x_0 \in X \setminus \overline{O'}$ noktasının, üzerinde $|f(x_0) - f(x)| < \delta(x)$ olan bir $V_{x_0} \subseteq X \setminus \overline{O'}$ açık komşuluğu vardır, çünkü her iki taraf da $x$'e göre süreklidir. $O$ ve $V_{x_0}$ kümeleri $X$'i örter. $\psi_O$ ve $\psi_{x_0}$, bu örtüye bağlı bir pürüzsüz birimin ayrışımı olsun ve $g$ şu olsun:
$$ g = \psi_O \, f + \sum_{x_0} \psi_{x_0} \, f(x_0) . $$
Bu dönüşüm pürüzsüzdür, çünkü $\psi_O$'nun desteği, $f$'nin pürüzsüz olduğu $O$ içindedir. $O'$ üzerinde bütün $\psi_{x_0}$ fonksiyonları $0$'dır, bu yüzden orada $g = f$ olur. Her $x$ noktasında $|g(x) - f(x)| \leq \sum \psi_{x_0}(x) \, |f(x_0) - f(x)|$ olur. Bu, $\delta(x)$'ten küçüktür, çünkü $\psi_{x_0}(x) \neq 0$ olan her terim için $x \in V_{x_0}$ olur.
:::

Retraksiyonla birlikte bu, bir manifolda giden dönüşümler için **Whitney yaklaşım teoremi**ni (Whitney approximation theorem) verir.

::: theorem thm:trnv-whitney-approximation (Whitney yaklaşım teoremi) {lean="none: Mathlib has the theorem for maps into a vector space, which is the lemma above, and not for a manifold as the target"}
$X$ sınırı olan ya da olmayan bir manifold olsun, $N \subseteq \mathbb{R}^K$ sınırı olmayan, alt küme olarak kapalı bir altmanifold olsun ve $A \subseteq X$, boş da olabilen bir kapalı küme olsun. $f \colon X \to N$ sürekli ve $A$'nın bir komşuluğunda pürüzsüz olsun ve $\delta \colon X \to (0, \infty)$ sürekli olsun. O zaman pürüzsüz bir $g \colon X \to N$ dönüşümü ve $f$'den $g$'ye öyle bir $H \colon X \times [0, 1] \to N$ homotopisi vardır ki

1. bütün $x$ ve $t$ için $|H(x, t) - f(x)| < \delta(x)$ olur;
2. bütün $t$ için ve $A$'nın bir komşuluğundaki bütün $x$ için $H(x, t) = f(x)$ olur, dolayısıyla orada $g = f$ de olur.
:::

::: proof
$\rho \colon U \to N$, @lem:trnv-retraction ile verilen retraksiyon olsun. Şu küme
$$ O = \{ (x, u) \in X \times U : |\rho(u) - f(x)| < \delta(x) \} $$ {#eq:trnv-good-pairs}
$X \times \mathbb{R}^K$ içinde açıktır ve her $x$ için $(x, f(x))$ noktasını içerir. Bu yüzden her $x_0$ noktasının öyle bir $V$ açık komşuluğu ve öyle bir $c > 0$ vardır ki $x \in V$ ve $|u - f(x)| \leq c$ olduğunda $(x, u) \in O$ olur. @lem:trnv-small-function gereğince öyle bir pürüzsüz $\eta \colon X \to (0, \infty)$ vardır ki şu geçerlidir:
$$ (x, u) \in O \qquad \text{şu koşulda: } |u - f(x)| \leq \eta(x) . $$ {#eq:trnv-eta}
@lem:trnv-euclidean gereğince $|g_0 - f| < \eta$ olan ve $A$ yakınında $g_0 = f$ olan pürüzsüz bir $g_0 \colon X \to \mathbb{R}^K$ vardır. $(1 - t) f(x) + t g_0(x)$ noktasının $f(x)$'e uzaklığı $\eta(x)$'ten küçüktür, bu yüzden şu tanımı yapabiliriz:
$$ H(x, t) = \rho\bigl( (1 - t) f(x) + t \, g_0(x) \bigr) , \qquad g = \rho \circ g_0 . $$ {#eq:trnv-straight-homotopy}
Bu $H$ süreklidir, $H(x, 0) = \rho(f(x)) = f(x)$ olur ve $g$ pürüzsüzdür. Madde 1, $O$'nun tanımıdır. $A$ yakınında $g_0 = f$ olur, bu yüzden $H(x, t) = \rho(f(x)) = f(x)$ olur.
:::

$A$ kümesi, $X$'in bir değişiklik istemediğimiz parçasıdır. $f$'nin $A$ üzerinde bir dönüşüm olarak pürüzsüz olması yetmez: $\mathbb{R}$ üzerindeki $f(x) = |x|$ fonksiyonu $A = \{0\}$ üzerinde sabittir ve hiçbir pürüzsüz $g$, $0$ yakınında $f$ ile aynı değildir.

Sınırı olan manifoldlar için, $X \to N$ dönüşümlerinin bir pürüzsüz homotopisi, @def:pou-smooth-homotopy içindeki gibi, pürüzsüz bir $H \colon X \times \mathbb{R} \to N$ dönüşümüdür. $X \times [0, 1]$ çarpımının $\partial X \times \{0, 1\}$ üzerinde köşeleri vardır, $X \times \mathbb{R}$ çarpımının ise köşesi yoktur: bu, sınırı $\partial X \times \mathbb{R}$ olan bir manifolddur.

::: corollary cor:trnv-smooth-homotopy (Homotop pürüzsüz dönüşümler pürüzsüz homotoptur) {lean="none: Mathlib has no smooth homotopies between maps of manifolds"}
$f_0, f_1 \colon X \to N$ pürüzsüz ve homotop olsun. O zaman $t \leq 0$ için $G(x, t) = f_0(x)$ ve $t \geq 1$ için $G(x, t) = f_1(x)$ olan pürüzsüz bir $G \colon X \times \mathbb{R} \to N$ dönüşümü vardır. Homotopi, bir $A \subseteq X$ kapalı kümesinin bir komşuluğunun her noktasında $t$'ye göre sabitse, $G$ de $A$ yakınında $t$'ye göre sabit olacak şekilde seçilebilir.
:::

::: proof
$H \colon X \times [0, 1] \to N$, $f_0$'dan $f_1$'e bir homotopi olsun ve $h$, @lem:pou-step ile verilen pürüzsüz basamak fonksiyonu olsun. $X \times \mathbb{R}$ üzerindeki $H'(x, t) = H(x, h(3t - 1))$ dönüşümü süreklidir. $t \leq 1/3$ için $f_0(x)$'e, $t \geq 2/3$ için $f_1(x)$'e eşittir. Bu yüzden $X \times \bigl( (-\infty, 0] \cup [1, \infty) \bigr)$ kapalı kümesini içeren bir açık küme üzerinde pürüzsüzdür. $H$ bir $V \supseteq A$ açık kümesi üzerinde $t$'ye göre sabitse, $A$'nın $A' \subseteq V$ olan bir $A'$ kapalı komşuluğunu seçelim. O zaman $V \times \mathbb{R}$ üzerinde $H'(x, t) = f_0(x)$ olur, bu yüzden $H'$, $A' \times \mathbb{R}$ yakınında da pürüzsüzdür. @thm:trnv-whitney-approximation teoremini $X \times \mathbb{R}$ manifolduna, $H'$ dönüşümüne ve kapalı kümelerin birleşimine uygulayalım. Yeni dönüşüm $G$'dir. $A' \times \mathbb{R}$ üzerinde $H'$ dönüşümüne eşittir, bu yüzden orada $t$'ye göre sabittir.
:::

Böylece pürüzsüz $X \to N$ dönüşümlerinin pürüzsüz homotopi sınıfları, sürekli dönüşümlerin homotopi sınıflarıyla aynıdır. Bu ve aşağıdaki @thm:trnv-homotopy, G4'ün @prop:pou-approximation içinde ifade ettiğini ispatlar.

## Kompakt bir altmanifoldun çevresinde bir tüp

Bir retraksiyon, bir manifoldun içinde de komşuluklar verir. $Z$, $M \subseteq \mathbb{R}^K$ manifoldunun bir altmanifoldu olsun. $M$ içindeki normal demeti şudur:
$$ \nu_Z = \{ (z, v) : z \in Z, \ v \in T_zM, \ v \perp T_zZ \} . $$ {#eq:trnv-normal}
Bu, $Z$ üzerinde, rankı $Z$'nin $M$ içindeki koboyutu olan bir vektör demetidir ve $TM|_Z$'nin $TZ$'ye bölümüne izomorftur. $c > 0$ için $D_c\nu_Z$, $|v| < c$ olan ikililerin kümesi olsun.

::: lemma lem:trnv-injective-near (Kompakt bir küme yakınında birebir) {lean="none: a combination of compactness facts of Mathlib, not a single statement"}
$E \colon P \to M$, manifoldlar arasında, bir $C \subseteq P$ kompakt kümesi üzerinde birebir olan sürekli bir dönüşüm olsun. $C$'nin her noktasının, üzerinde $E$'nin birebir olduğu bir komşuluğu varsa, $E$, $C$'nin bir komşuluğu üzerinde birebirdir.
:::

::: proof
$C_1 \supseteq C_2 \supseteq \dots$, $C$'nin, kesişimi $C$ olan kompakt komşulukları olsun. İddia yanlışsa, her $j$ için $C_j$ içinde $E(p_j) = E(q_j)$ olan $p_j \neq q_j$ noktaları vardır. Bir alt diziye geçtikten sonra $p_j \to p$ ve $q_j \to q$ olur ve her iki limit de $C$ içindedir. Süreklilik gereğince $E(p) = E(q)$ olur, bu yüzden $p = q$ olur. Büyük $j$ için $p_j$ ve $q_j$ noktaları, $p$'nin, üzerinde $E$'nin birebir olduğu komşuluğundadır ve bu bir çelişkidir.
:::

::: lemma lem:trnv-compact-tube (Kompakt bir altmanifoldun tüpü) {lean="none: Mathlib has no tubular neighbourhoods"}
$Z$, $M$'nin kompakt bir altmanifoldu olsun ve her ikisinin de sınırı olmasın. Küçük $c > 0$ için, $D_c\nu_Z$'den $Z$'nin $M$ içindeki bir açık komşuluğu üzerine, bütün $z \in Z$ için $e(z, \mathbf{0}) = z$ olan bir $e$ difeomorfizması vardır. $z$ üzerindeki $v \in \nu_Z$ için $t \mapsto e(z, tv)$ dönüşümünün $t = 0$ noktasındaki türevi $v$'dir.
:::

::: proof
$M \subseteq \mathbb{R}^K$ alt küme olarak kapalı olsun ve $\rho \colon U \to M$, @lem:trnv-retraction ile verilen retraksiyon olsun. $Z$ kompakt olduğu için, $|v|$ küçük olmak üzere bütün $(z, v) \in \nu_Z$ için $z + v \in U$ olur ve $e(z, v) = \rho(z + v)$ koyarız. $\rho$, $M$ üzerinde özdeşlik olduğu için $d\rho_z$ dönüşümü $T_zM$ üzerinde özdeşliktir. Bu yüzden $(z, \mathbf{0})$ noktasında $de$, $T_zZ$ üzerinde ve normal vektörler üzerinde özdeşliktir. Bunlar $T_zM$'yi gerer ve boyutlar eşittir, bu yüzden $de$ orada bir izomorfizmadır. Ters fonksiyon teoremi gereğince $e$, kompakt olan sıfır kesitinin her noktasında bir yerel difeomorfizmadır ve $e$ sıfır kesiti üzerinde birebirdir. @lem:trnv-injective-near gereğince $e$, sıfır kesitinin bir komşuluğu üzerinde birebirdir ve daha küçük bir komşuluk üzerinde aynı zamanda bir yerel difeomorfizmadır. Kompaktlık gereğince bu komşuluk bir $c > 0$ için $D_c\nu_Z$'yi içerir. Birebir bir yerel difeomorfizma, bir açık küme üzerine bir difeomorfizmadır.
:::

Bölüm 5 bunu, kapalı bir alt küme olan her altmanifold için ispatlar ve tüpün bir izotopi farkıyla biricik olduğunu ispatlar.

::: check chk:trnv-approximation
1. $N = S^{n-1} \subset \mathbb{R}^n$ için normal doğru parçaları, olabilecek en büyük $U$ ve $\rho$ dönüşümü nedir?
2. @cor:trnv-smooth-homotopy ispatı $h$ basamak fonksiyonunu nerede kullanır?
3. $E \colon \mathbb{R} \to S^1$, $E(t) = (\cos t, \sin t)$ dönüşümü her noktanın yakınında birebirdir. @lem:trnv-injective-near hangi kompakt $C$ aralıklarına uygulanır?
:::
