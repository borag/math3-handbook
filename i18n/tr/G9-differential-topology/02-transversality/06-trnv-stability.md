---
title: İyi kalan dönüşümler
source: content/G9-differential-topology/02-transversality/06-trnv-stability.md
source_hash: "8fc692c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İyi bir dönüşüme yakın olan her dönüşüm yine iyi midir? Cevap, “yakın” sözcüğünün ne anlama geldiğine bağlıdır.

## Dönüşümler arasındaki uzaklıklar

$S^1 = \mathbb{R}/2\pi\mathbb{Z}$ çemberinin $f(x) = x$ diye yazılan özdeşlik dönüşümünü ve $g_n(x) = x + \tfrac2n \sin nx$ dönüşümünü alın. $f$ ile $g_n$'nin değerleri arasındaki fark en çok $2/n$'dir. Ama $g_n'(x) = 1 + 2 \cos nx$ türevinin sıfırları vardır, bu yüzden $n$ ne kadar büyük olursa olsun $g_n$ bir daldırma değildir. @fig:trnv-stability içinde bu, (b) resmidir. Bu yüzden birinci türevleri de karşılaştırırız.

::: figure fig:trnv-stability {fig=g9-trnv-stability width=1.0}
Bir aralıktan bir doğruya giden, grafik olarak çizilmiş üç dönüşüm. (a) $f(x) = x$ dönüşümü ve grafiğinin çevresinde bir şerit. (b) Grafiği şeritte kalan ama birçok kez geri dönen bir dönüşüm. (c) Eğimi de $1$'e yakın olan bir dönüşüm. Bu dönüşüm yine artandır.
:::

::: definition def:trnv-c1-topology (Türevli uzaklıklar) {lean="none: a definition of this chapter; Mathlib has no such distance for maps between manifolds"}
$M$ kompakt olsun ve $N \subseteq \mathbb{R}^K$ alt küme olarak kapalı olsun. $M$'nin sonlu sayıda $\varphi_i \colon V_i \to \mathbb{R}^m$ haritasını ve $M$'yi örten $K_i \subseteq V_i$ kompakt kümelerini seçin. Pürüzsüz $f, g \colon M \to N$ dönüşümleri ve $r \geq 0$ için $d_r(f, g)$ şu ifadenin maksimumu olsun:
$$ \bigl| \partial^\alpha \bigl( f \circ \varphi_i^{-1} - g \circ \varphi_i^{-1} \bigr)(u) \bigr| \qquad \text{bütün şu değerler için: } i , \ u \in \varphi_i(K_i) , \ |\alpha| \leq r . $$ {#eq:trnv-distance}
Pürüzsüz $M \to N$ dönüşümlerinin bir $\mathcal{O}$ kümesini alalım. Her $f \in \mathcal{O}$ için, $d_r(f, g) < \delta$ olması $g \in \mathcal{O}$ olmasını gerektirecek biçimde bir $\delta > 0$ varsa $\mathcal{O}$ kümesi $C^r$ topolojisinde açıktır. Her $f \in \mathcal{O}$ için böyle bir $r$ ve böyle bir $\delta$ varsa $C^\infty$ topolojisinde açıktır. Dönüşümlerin $C^1$ topolojisinde açık olan bir sınıfına **kararlı dönüşüm sınıfı** (stable class of maps) denir.
:::

Açık kümeler seçimlere bağlı değildir. Başka haritalar için zincir kuralı yeni türevleri, aynı ya da daha düşük mertebeden eski türevlerin sınırlı katsayılı bileşimleri olarak yazar. $e \colon N \to \mathbb{R}^{K'}$ başka bir kapalı gömme olsun. @lem:trnv-retraction ile verilen $\rho$ retraksiyonuyla, $\Psi = e \circ \rho$ dönüşümü $U \supseteq N$ açık kümesi üzerinde pürüzsüzdür. $\Psi$'nin türevleri, $f(M)$'nin $U$ içindeki kompakt bir komşuluğunda düzgün süreklidir. Bu yüzden $d_r(f, g)$ küçükse $\Psi \circ f - \Psi \circ g$ farkının $r$ mertebesine kadar olan türevleri de küçüktür.

$F \colon M \times \mathbb{R} \to N$ pürüzsüz olsun. $F$'nin bütün türevleri kompakt kümeler üzerinde düzgün süreklidir, bu yüzden $t \to 0$ için ve her $r$ için $d_r(F_t, F_0) \to 0$ olur. Dolayısıyla $F_0$ kararlı bir sınıftaysa, küçük olan bütün $|t|$ değerleri için $F_t$ de o sınıftadır.

## Kararlılık teoremi

::: theorem thm:trnv-stability (Kararlı dönüşüm sınıfları) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
$M$ sınırı olmayan kompakt bir manifold olsun ve $Z \subseteq N$ kapalı bir alt küme olan bir altmanifold olsun. Pürüzsüz $M \to N$ dönüşümlerinin kümesinde şu sınıflar $C^1$ topolojisinde açıktır: daldırmalar, batırmalar, $Z$'ye transversal dönüşümler, gömmeler ve difeomorfizmalar.
:::

::: proof
*Transversal dönüşümler.* $f \pitchfork Z$ ve $x \in M$ olsun. $x$'in öyle bir kompakt $K$ komşuluğunu ve öyle bir $\delta > 0$ buluruz ki $d_1(f, g) < \delta$ olması, $g$'nin $K$'nin noktalarında $Z$'ye transversal olmasını gerektirir. $f(x) \notin Z$ ise $K$'yi $f(K) \cap Z = \emptyset$ olacak biçimde alın. $f(K)$ kompakt kümesinin $Z$ kapalı kümesine uzaklığı pozitiftir. $f(x) \in Z$ ise $f(x)$'in bir $V$ komşuluğu üzerinde, $Z \cap V = \Phi^{-1}(\mathbf{0})$ olan bir $\Phi \colon V \to \mathbb{R}^k$ batırması alın. $d(\Phi \circ f)$'nin $x$'teki rankı $k$'dir. Bu yüzden bir haritanın içinde, $f(K) \subseteq V$ olan ve üzerinde bu rankın her yerde $k$ olduğu bir $K$ vardır. $d_1(f, g)$ küçükse $g(K) \subseteq V$ olur ve $d(\Phi \circ g)$, $K$ üzerinde düzgün olarak $d(\Phi \circ f)$'ye yakındır. Bu yüzden $K$ üzerinde rankı hâlâ $k$'dir ve $g$ orada $Z$'ye transversaldir. Sonlu sayıda $K$ kümesi $M$'yi örter ve en küçük $\delta$, $M$ için işe yarar.

*Daldırmalar ve batırmalar.* Birebir ya da örten olan bir doğrusal dönüşüm, küçük bir değişiklikten sonra da öyle kalır. Kompakt komşuluklarla yapılan aynı akıl yürütme geçerlidir.

*Gömmeler.* $f$ bir gömme olsun. İddia yanlışsa, $d_1(f, g_j) \to 0$ olan ve gömme olmayan $g_j$ dönüşümleri vardır. Büyük $j$ için bunlar daldırmadır. $M$ kompakt olduğundan birebir bir daldırma bir gömmedir, bu yüzden $g_j(x_j) = g_j(y_j)$ olan $x_j \neq y_j$ noktaları vardır. Bir alt diziye geçince $x_j \to x$ ve $y_j \to y$ olur. O zaman $f(x) = f(y)$, dolayısıyla $x = y$ olur. $x$'in çevresinde, görüntüsü bir yuvar olan bir haritada $u_j = (x_j - y_j)/|x_j - y_j|$ olsun. Yeniden bir alt diziye geçince $u_j \to u$ olur. O zaman şu geçerlidir:
$$ \mathbf{0} = \frac{g_j(x_j) - g_j(y_j)}{|x_j - y_j|} = \int_0^1 d(g_j)_{y_j + t(x_j - y_j)}(u_j) \, dt \longrightarrow df_x(u) . $$ {#eq:trnv-difference-quotient}
$|u| = 1$ ve $df_x$ birebir olduğundan bu bir çelişkidir.

*Difeomorfizmalar.* $f$ bir difeomorfizma olsun. O zaman $N$ kompakttır ve sonlu sayıdaki bileşenlerinden herhangi ikisinin uzaklığı pozitiftir. $N_0$ bir bileşen ve $M_0 = f^{-1}(N_0)$ olsun. $d_1(f, g)$ küçükse $g$ bir gömmedir ve $g(M_0) \subseteq N_0$ olur. $\dim M = \dim N$ olduğundan $g(M_0)$ kümesi $N_0$ içinde açıktır. Bu küme aynı zamanda kompakttır ve boş değildir, bu yüzden $g(M_0) = N_0$ olur. Bu her $N_0$ için geçerlidir, bu yüzden $g$ örtendir.
:::

::: corollary cor:trnv-open-dense (Transversal dönüşümler açık ve yoğundur) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
$M$ sınırı olmayan kompakt bir manifold olsun ve $Z \subseteq N$ kapalı bir alt küme olan bir altmanifold olsun. $Z$'ye transversal dönüşümler $C^1$ topolojisinde açıktır ve her pürüzsüz $f \colon M \to N$ için her $d_r(f, g) < \delta$ uzaklığında böyle dönüşümler vardır.
:::

::: proof
Birinci kısım @thm:trnv-stability ile verilir. @thm:trnv-homotopy ispatında hemen her $\mathbf{s}$ için $g = F(\cdot, \mathbf{s})$ alınır ve $\mathbf{s} \to \mathbf{0}$ için $d_r(F(\cdot, \mathbf{s}), f) \to 0$ olur.
:::

$Z$'nin ters görüntüsü noktalardan oluşuyorsa, yol boyunca bütün dönüşümler transversal olduğu sürece bu noktaların sayısı da aynı kalır.

::: corollary cor:trnv-constant-count (Sabit sayıda nokta) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$M$ sınırı olmayan kompakt bir manifold olsun, $Z \subseteq N$ kapalı bir alt küme olan bir altmanifold olsun ve $\dim M = \operatorname{codim} Z$ olsun. $H \colon M \times \mathbb{R} \to N$ pürüzsüz olsun ve $H_t = H(\cdot, t)$ dönüşümünün her $t \in [0, 1]$ için $Z$'ye transversal olduğunu varsayalım. O zaman $t \in [0, 1]$ için $H_t^{-1}(Z)$ sonlu bir kümedir ve noktalarının sayısı $t$'ye bağlı değildir.
:::

::: proof
$t_0 \in [0, 1]$ olsun. @thm:trnv-preimage-boundary gereğince $H_{t_0}^{-1}(Z)$ kümesi $0$ boyutlu kompakt bir manifolddur, bu yüzden sonlu sayıda $x_1, \dots, x_l$ noktasından oluşur.

*$x_i$ yakınında.* $H(x_i, t_0)$ yakınında, sıfırları $Z$'nin noktaları olan ve $\mathbb{R}^k$'ye giden bir $\Phi$ batırması alın; burada $k = \dim M$'dir. Transversallik gereğince $x \mapsto \Phi(H(x, t_0))$ dönüşümünün $x_i$'deki türevi örtendir, bu yüzden tersinirdir. Kapalı fonksiyon teoremi gereğince $x_i$'nin, istediğimiz kadar küçük, öyle bir açık $V_i$ komşuluğu vardır ki $t_0$'a yakın her $t$ için $H_t^{-1}(Z)$ kümesinin $V_i$ içinde tek bir noktası vardır. Bu yüzden $V_i$ kümelerini ayrık alabiliriz.

*Bütün $x_i$ noktalarından uzakta.* $L = M \setminus \bigcup V_i$ kümesi kompakttır. $H(y_j, t_j) \in Z$ olan $t_j \to t_0$ ve $y_j \in L$ bulunduğunu varsayalım. Bir alt diziye geçince $y_j \to y \in L$ olur. O zaman $Z$ kapalı olduğundan $H(y, t_0) \in Z$ olur. Ama $H_{t_0}^{-1}(Z)$ kümesinin $L$ içinde hiç noktası yoktur, bu bir çelişkidir.

Demek ki $t_0$'a yakın bütün $t \in [0, 1]$ için bu sayı $l$'dir. $[0, 1]$ üzerinde yerel olarak sabit olan bir fonksiyon sabittir.
:::

Özel olarak, $M$ ve $Z$ sonuçtaki gibi olsun, $f \colon M \to N$ dönüşümü $Z$'ye transversal olsun ve $d_1(f, g)$ küçük olsun. @lem:trnv-retraction ile verilen $\rho$ retraksiyonunu ve @lem:pou-step ile verilen $h$ basamağını alın. Bütün $\rho \circ (f + h(t)(g - f))$ dönüşümleri $f$'ye yakındır, bu yüzden $Z$'ye transversaldir. Dolayısıyla $f$ ve $g$ için $Z$'nin ters görüntüsündeki nokta sayısı aynıdır.

$Z$ kapalı değilse transversal dönüşümlerin açık olması gerekmez. $\mathbb{R}^2$ içinde $x$ eksenine $(0, 0)$ noktasında teğet olan bir çember $Z = \{ (t, 0) : t > 0 \}$ kümesiyle kesişmez. Ama sağa doğru küçük bir kaydırma onu $Z$'ye teğet yapar.

## M kompakt olmadığında

Kompakt olmayan bir $M$ için yaygın iki topoloji vardır. Zayıf topolojide, türevler bir kompakt küme üzerinde yakınsa $g$, $f$'ye yakındır. $[-n, n]$ üzerinde $\mathbb{R}$'nin özdeşlik dönüşümüne eşit olan bir dönüşüm, dışarıda geri dönebilir. Bu yüzden daldırmalar bu topolojide açık değildir. $\mathbb{R}$ üzerinde bir düzgün sınır da yeterli değildir. $f(x) = e^x$ dönüşümü bir gömmedir ve $g(x) = e^x + \delta \sin x$ için $|g - f| \leq \delta$ ve $|g' - f'| \leq \delta$ olur. Ama $g'(x) = e^x + \delta \cos x$ türevinin çok solda sıfırları vardır.

Sınırın değişmesine izin veren topolojiye **güçlü $C^1$ topolojisi** (strong $C^1$ topology) denir. $M$'nin, haritalar içindeki $K_i$ kompakt kümelerinden oluşan yerel sonlu bir örtüsünü ve $\varepsilon_i > 0$ sayılarını alın. Bütün $i$ için, $K_i$ üzerinde $f$'den farkı değerlerde ve birinci türevlerde $\varepsilon_i$'den küçük olan $g$ dönüşümleri, $f$'nin bir temel komşuluğunu oluşturur. Bu topolojide @thm:trnv-stability içindeki beş sınıfın hepsi, sınırı olmayan her $M$ için açıktır [@hirsch1976, Bölüm 2 ve 3]. Kompakt $M$ için üç kavramın hepsi aynıdır.

::: check chk:trnv-stability
1. $f \colon M \to N$ kompakt bir manifoldun bir daldırması olsun. $d_0(f, g)$ küçük olan her $g$ dönüşümü bir daldırma mıdır?
2. Difeomorfizmalar için verilen ispat, $M$'nin sınırının olmadığını nerede kullanır? Kapalı disk için bir karşı örnek verin.
3. $M$ kompakt olsun ve $f \colon M \to \mathbb{R}$, $0$ regüler değerine sahip bir fonksiyon olsun. $d_1(f, g)$ küçük olan her $g$ için $0$ bir regüler değer midir?
:::
