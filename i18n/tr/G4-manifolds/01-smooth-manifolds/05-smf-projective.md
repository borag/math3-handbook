---
title: Projektif uzaylar ve Grassmann manifoldları
source: content/G4-manifolds/01-smooth-manifolds/05-smf-projective.md
source_hash: "1c177779"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:smf-four-examples içindeki projektif düzlemin bir noktası bir doğrudur. Bu kısım ona ve $k$ boyutlu alt uzayların uzaylarına, kendi koordinatlarından pürüzsüz yapılar verir.

## Gerçek projektif uzay

::: definition def:smf-real-projective-space (Gerçek projektif uzay)
**Gerçek projektif uzay** (real projective space) $\mathbb{R}P^n$, $\mathbb{R}^{n+1}$ içinde $0$'dan geçen doğruların kümesidir. $\mathbf{x} \ne \mathbf{0}$ için $\mathbf{x}$'ten geçen doğruyu $[\mathbf{x}] = [x^1 : \dots : x^{n+1}]$ ile yazarız. Böylece her $\lambda \ne 0$ için $[\mathbf{x}] = [\lambda\mathbf{x}]$ olur. Topolojisi, $\mathbf{x} \in S^n$ için birebir örten $\{ \pm \mathbf{x} \} \mapsto [\mathbf{x}]$ dönüşümü aracılığıyla, G1'deki $S^n/\{ \pm 1 \}$ yörünge uzayının topolojisidir.
:::

::: lean def:smf-real-projective-space
:::

$x^1, \dots, x^{n+1}$ sayıları $[\mathbf{x}]$ noktasının homojen koordinatlarıdır. Bunlar harita anlamında koordinat değildir, çünkü sıfırdan farklı bütün katları aynı noktayı adlandırır. Haritalar, bunlardan birine bölmekle elde edilir. $i = 1, \dots, n + 1$ için şunlar olsun:
$$ U_i = \{ [\mathbf{x}] : x^i \ne 0 \} , \qquad \varphi_i[\mathbf{x}] = \Big( \frac{x^1}{x^i}, \dots, \frac{x^{i-1}}{x^i}, \frac{x^{i+1}}{x^i}, \dots, \frac{x^{n+1}}{x^i} \Big) . $$ {#eq:smf-affine-chart}
$\lambda$ çarpanı sadeleştiği için değer, $\mathbf{x}$'in doğru üzerindeki seçimine bağlı değildir. $\varphi_i[\mathbf{x}]$ noktası, @fig:smf-projective içinde $n = 2$ için gösterildiği gibi, doğrunun $x^i = 1$ afin düzlemiyle kesiştiği yeri kaydeder. Bunlar $\mathbb{R}P^n$'nin afin haritalarıdır.

::: figure fig:smf-projective {fig=g4-smf-projective width=0.6}
$\mathbb{R}P^2$'nin afin haritaları. $0$'dan geçen bir $\ell$ doğrusu $x = 1$, $y = 1$ ve $z = 1$ düzlemleriyle birer noktada kesişir. Bu noktalar, doğrunun üç haritadaki koordinatlarını verir. Kesikli $\ell'$ doğrusu $x = 0$ düzleminde yer alır. $x = 1$ düzlemiyle kesişmez, bu yüzden $U_1$ tanım kümesinde değildir.
:::

::: theorem thm:smf-projective (Projektif uzay bir manifolddur) {lean="none: Mathlib has the projective space of a vector space, but not its structure as a manifold"}
$\mathbb{R}P^n$ kompakt bir topolojik $n$-manifolddur ve $n + 1$ afin harita onun bir pürüzsüz atlasını oluşturur. Geçiş dönüşümleri
$$ \varphi_j \circ \varphi_i^{-1}(\mathbf{u}) = \varphi_j[\mathbf{v}] , \qquad \mathbf{v} = (u^1, \dots, u^{i-1}, 1, u^i, \dots, u^n) , $$
ile verilir ve $v^j \ne 0$ olan $\mathbf{u}$'ların açık kümesi üzerinde tanımlıdır.
:::

::: proof
$\pi \colon S^n \to \mathbb{R}P^n$, $\pi(\mathbf{x}) = [\mathbf{x}]$ bölüm dönüşümü olsun. $\mathbb{R}P^n$, $\{ \pm 1 \}$ grubunun yörünge uzayı olduğu için $\pi$, @prop:spq-orbit-open gereğince açıktır.

*Kompakt, ikinci sayılabilir, Hausdorff.* $\mathbb{R}P^n = \pi(S^n)$, kompakt bir uzayın sürekli görüntüsü olduğu için kompakttır. $\pi$ açık ve sürekli olduğundan, $S^n$'nin sayılabilir bir tabanındaki kümelerin görüntüleri $\mathbb{R}P^n$'nin sayılabilir bir tabanını oluşturur. $\mathbf{x}, \mathbf{y} \in S^n$ için $[\mathbf{x}] \ne [\mathbf{y}]$ olsun; yani $\mathbf{y} \ne \pm\mathbf{x}$. $2\varepsilon$, $\lVert \mathbf{x} - \mathbf{y} \rVert$ ve $\lVert \mathbf{x} + \mathbf{y} \rVert$ sayılarının küçüğü olsun. $B_{\mathbf{x}}$ ve $B_{\mathbf{y}}$, $S^n$ üzerinde $\mathbf{x}$'e ve $\mathbf{y}$'ye uzaklığı $\varepsilon$'dan küçük olan noktaların kümeleri olsun. O zaman $\pi(B_{\mathbf{x}})$ ve $\pi(B_{\mathbf{y}})$ açıktır. Bunlar ayrıktır: ortak bir nokta, $\mathbf{z} \in B_{\mathbf{x}}$ için $\mathbf{z}$ ya da $-\mathbf{z}$'nin $B_{\mathbf{y}}$ içinde olması demektir ve bu durumda $\lVert \mathbf{x} \mp \mathbf{y} \rVert < 2\varepsilon$ olur.

*Haritalar.* $U_i$ kümesi, $S^n$'nin açık $\{ x^i \ne 0 \}$ kümesinin görüntüsü olduğu için açıktır. $\varphi_i \circ \pi$ dönüşümü bu küme üzerinde süreklidir. $\pi$ açık, sürekli ve örten olduğundan bir bölüm dönüşümüdür, bu yüzden $\varphi_i$ süreklidir. Teoremdeki gibi bir $\mathbf{v}$ ile $\mathbf{u} \mapsto \pi(\mathbf{v}/\lVert \mathbf{v} \rVert)$ dönüşümü, $\mathbb{R}^n$'den $U_i$'ye sürekli bir dönüşümdür. Bu, $\varphi_i$'nin tersidir: $\mathbf{v}$'den geçen doğrunun $i$'inci sıradaki koordinatı $1$'dir ve $\mathbf{v}$'nin öbür koordinatları $\mathbf{u}$'dur. Dolayısıyla $\varphi_i$, $U_i$'yi $\mathbb{R}^n$ üzerine götüren bir homeomorfizmadır. Her doğrunun sıfırdan farklı bir $x^i$ koordinatı vardır, bu yüzden $U_i$'ler $\mathbb{R}P^n$'yi örter.

*Geçiş dönüşümleri.* Formül, $\varphi_i^{-1}(\mathbf{u}) = [\mathbf{v}]$ eşitliğinden çıkar. $[\mathbf{v}]$ noktası, ancak ve ancak $v^j \ne 0$ iken $U_j$ içindedir ve bu açık bir koşuldur. Bu küme üzerinde $\varphi_j[\mathbf{v}]$'nin koordinatları $v^k/v^j$'dir. Bunlar, paydası $0$ olmayan ve $\mathbf{u}$'nun afin fonksiyonlarından oluşan oranlardır. Dolayısıyla geçiş dönüşümü pürüzsüzdür.
:::

::: example ex:smf-rp2-transition ($\mathbb{R}P^2$'nin bir geçiş dönüşümü)
$\mathbb{R}P^2$'nin noktalarını $[x : y : z]$ ile yazın. $\varphi_3[x : y : z] = (x/z, y/z) = (s, t)$ haritasının ve $\varphi_1[x : y : z] = (y/x, z/x)$ haritasının geçiş dönüşümü
$$ \varphi_1 \circ \varphi_3^{-1}(s, t) = \varphi_1[s : t : 1] = \Big( \frac{t}{s}, \frac{1}{s} \Big) , \qquad s \ne 0 , $$
olur, @sec:smf-four-examples içindeki gibi. Jacobi determinantı $1/s^3$'tür. $S^2$'nin stereografik geçişinden farklı olarak bu determinant $s > 0$ için pozitif, $s < 0$ için negatiftir. Bölüm 9, $\mathbb{R}P^2$ yönlendirilebilir olmadığı için bu işaret değişiminden kaçınılamayacağını gösterir.
:::

$n = 1$ için $\mathbb{R}P^1$ uzayının iki afin haritası vardır: $[x : y] \mapsto y/x$ ve $[x : y] \mapsto x/y$. Geçiş dönüşümü $s \ne 0$ üzerinde $s \mapsto 1/s$'dir. Bunlar bir çemberin haritalarıdır: $S^1$'in stereografik haritalarının geçiş dönüşümü de $u \mapsto 1/u$'dur. G1, $\mathbb{R}P^1 \cong S^1$ homeomorfizmasını bulmuştu. @exr:smf-rp1 bunu Bölüm 2'nin anlamında bir difeomorfizma yapar.

## Grassmann manifoldları

$0$'dan geçen bir doğru, $1$ boyutlu bir alt uzaydır. Aynı fikirler her boyuttaki alt uzaylar için de işler.

::: definition def:smf-grassmannian (Grassmann manifoldu)
$0 < k < n$ olsun. **Grassmann manifoldu** (Grassmannian) $\mathrm{Gr}(k, \mathbb{R}^n)$, $\mathbb{R}^n$'nin $k$ boyutlu doğrusal alt uzaylarının kümesidir.
:::

::: lean def:smf-grassmannian
:::

Yani $\mathrm{Gr}(1, \mathbb{R}^{n+1})$ kümesi $\mathbb{R}P^n$'dir. Harita bulmak için $\dim P = k$ ve $\dim Q = n - k$ olacak şekilde bir $\mathbb{R}^n = P \oplus Q$ ayrışımı seçin. $U_Q$, $S \cap Q = \{ \mathbf{0} \}$ olan $k$ boyutlu $S$ alt uzaylarının kümesi olsun. Böyle her $S$, tek bir $A \colon P \to Q$ doğrusal dönüşümünün grafiğidir:
$$ S = \{ \mathbf{p} + A\mathbf{p} : \mathbf{p} \in P \} . $$ {#eq:smf-grassmann-graph}
Gerçekten, $S$'nin $Q$ boyunca $P$ üzerine izdüşümü birebirdir, çünkü çekirdeği $S \cap Q = \{ \mathbf{0} \}$'dır. Boyutlar gereğince bu izdüşüm $P$ üzerine örtendir. $A$ dönüşümü, $\mathbf{p}$'yi $S$'nin $\mathbf{p}$ üzerindeki noktasının $Q$ kısmına götürür. Tersine, her $A \colon P \to Q$ doğrusal dönüşümünün grafiği $U_Q$ içindedir. $\varphi_{P,Q}(S) = A$ olsun ve $P$'den $Q$'ya doğrusal dönüşümlerin uzayını, $P$ ve $Q$'nun tabanlarıyla $\mathbb{R}^{k(n-k)}$ ile özdeşleyin.

Koordinatlarla: $n$ indisten $k$ tanesini, yani bir $I$ kümesini seçin. $P$, $i \in I$ için $\mathbf{e}_i$ koordinat vektörlerinin germesi, $Q$ ise öbürlerinin germesi olsun. Bir $S$ alt uzayı, rankı $k$ olan $n \times k$ boyutlu bir $X$ matrisinin sütun uzayıdır. $S \in U_Q$ olması, indisleri $I$ içinde olan satırların $k \times k$ boyutlu $X_I$ matrisinin tersinir olmasıyla eşdeğerdir. $X X_I^{-1}$ matrisi de $S$'yi gerer ve indisleri $I$ içinde olan satırları birim matrisi oluşturur. Öbür $n - k$ satırı, $A$'nın $(n - k) \times k$ boyutlu matrisini oluşturur.

::: proposition prop:smf-grassmannian-dimension (Grassmann manifoldu $k(n - k)$ boyutlu bir manifolddur) {lean="none: Mathlib has no smooth structure on the Grassmannian"}
$\dim P = k$ olan bütün $\mathbb{R}^n = P \oplus Q$ ayrışımları için $(U_Q, \varphi_{P,Q})$ haritaları @thm:smf-chart-lemma koşullarını sağlar. Dolayısıyla $\mathrm{Gr}(k, \mathbb{R}^n)$, $k(n - k)$ boyutlu bir pürüzsüz manifolddur. $k = 1$ için bu, aynı topolojiye ve aynı pürüzsüz yapıya sahip $\mathbb{R}P^{n-1}$'dir.
:::

::: proof
Koşul 1 sağlanır: $\varphi_{P,Q}$, $U_Q$'yu $P \to Q$ doğrusal dönüşümlerinin bütün uzayı üzerine götüren bir birebir örten dönüşümdür.

Koşul 2 ve 3. $S \in U_Q$, $A$'nın grafiği olsun ve $\mathbb{R}^n = P' \oplus Q'$, $\pi_{P'}$ ve $\pi_{Q'}$ izdüşümleriyle ikinci bir ayrışım olsun. $L_A = \pi_{P'} \circ (\mathrm{id} + A) \colon P \to P'$ dönüşümü, $\mathbf{p}$'yi $S$'nin $\mathbf{p} + A\mathbf{p}$ noktasının $P'$ kısmına götürür. Çekirdeği, $\mathbf{p} + A\mathbf{p} \in Q'$ olan $\mathbf{p}$'lerin kümesidir. Dolayısıyla $S \in U_{Q'}$ olması, $L_A$'nın tersinir olmasıyla, yani tabanlarda $\det L_A \ne 0$ olmasıyla eşdeğerdir. $\det L_A$, $A$'nın elemanlarının bir polinomu olduğu için bu, $A$ üzerinde açık bir koşuldur. Bu küme üzerinde şu eşitlik vardır:
$$ \varphi_{P',Q'} \circ \varphi_{P,Q}^{-1}(A) = \pi_{Q'} \circ (\mathrm{id} + A) \circ L_A^{-1} , $$
çünkü $S$'nin $P'$ kısmı $\mathbf{p}'$ olan noktası $(\mathrm{id} + A) L_A^{-1} \mathbf{p}'$'dür. Cramer kuralı gereğince $L_A^{-1}$'in elemanları, $A$'nın elemanlarının polinomlarının $\det L_A$'ya bölünmesiyle elde edilir. Dolayısıyla geçiş dönüşümü pürüzsüzdür.

Koşul 4 sağlanır: $\binom{n}{k}$ koordinat haritası zaten örter, çünkü rankı $k$ olan her $n \times k$ matrisin tersinir bir $k \times k$ satır alt matrisi vardır.

Koşul 5. $S, S'$, $k$ boyutlu alt uzaylar olsun. Bir $Q$ alt uzayının $\mathbf{q}_1, \dots, \mathbf{q}_{n-k}$ tabanını adım adım seçeriz. $m$. adımdan önce $S + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$ ve $S' + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$ toplamlarının boyutu $k + m - 1 < n$'dir. Gerçek bir vektör uzayı, iki has alt uzayın birleşimi değildir (@exr:smf-two-subspaces), bu yüzden bir $\mathbf{q}_m$ ikisinin de dışında kalır. Sonunda $Q$, $S$ ve $S'$ ile yalnızca $\mathbf{0}$'da kesişir. $Q$'nun herhangi bir tümleyeni $P$ ile, tek bir $U_Q$ harita tanım kümesi hem $S$'yi hem $S'$'yü içerir.

$k = 1$ için ve $n$ yerine $n + 1$ alındığında, $I = \{ i \}$ olan koordinat haritaları @eq:smf-affine-chart afin haritalarıdır: $x^i \ne 0$ olan $\mathbf{x}$'ten geçen doğru $\mathbf{x}/x^i$ tarafından gerilir. Bunlar @thm:smf-projective teoremindeki topolojide homeomorfizmadır. @thm:smf-chart-lemma ispatı, kümeyi örten bir harita ailesinin tanım kümelerinin açık olduğu ve haritaların homeomorfizma olduğu bir topolojinin, lemmanın topolojisi olduğunu gösterir. Dolayısıyla iki topoloji aynıdır ve pürüzsüz yapılar da aynıdır.
:::

Yeni olan en küçük örnek $\mathrm{Gr}(2, \mathbb{R}^4)$'tür: $\mathbb{R}^4$ içinde $0$'dan geçen düzlemler, $2 \cdot 2 = 4$ boyutlu bir manifold. $\mathbb{R}^3$ içinde $0$'dan geçen düzlemler yeni bir şey vermez: bir düzlem normal doğrusuyla belirlenir ve $\mathrm{Gr}(2, \mathbb{R}^3)$ yine $\mathbb{R}P^2$'dir (@exr:smf-gr-dual). Her Grassmann manifoldu kompakttır (@exr:smf-gr-compact).

::: check chk:smf-projective
1. $(2, -4, 2)$ noktasından geçen doğrunun, $\mathbb{R}P^2$'nin üç afin haritasının her birindeki koordinatlarını bulun.
2. $\mathbb{R}P^2$'nin hangi noktaları $U_1$ ve $U_2$ haritalarının hiçbirinde yer almaz?
3. $\mathrm{Gr}(2, \mathbb{R}^4)$'ün $I = \{ 1, 2 \}$ haritasının, $(1, 1, 0, 1)$ ve $(0, 1, 1, 0)$ tarafından gerilen düzlemdeki matrisini bulun.
:::
