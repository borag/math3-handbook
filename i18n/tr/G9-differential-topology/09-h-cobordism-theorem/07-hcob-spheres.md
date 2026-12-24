---
title: Diskler ve küreler
source: content/G9-differential-topology/09-h-cobordism-theorem/07-hcob-spheres.md
source_hash: "ebb9cd6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir diski nasıl tanırsınız? Bir tane 0-kulbu olan ve başka kulbu olmayan her kompakt manifold bir disktir. Peki böyle bir ayrışımı bize kim verir? h-kobordizm teoremi onu homolojiden bulur.

## Diskler

::: theorem thm:hcob-disc (Bir diski tanımak) {lean="none: Mathlib has no handle decompositions"}
$M$, boyutu $n \geq 6$ olan, sınırı olan kompakt bir manifold olsun. $M$ ve $\partial M$ basit bağlantılı olsun ve $M$ bir noktanın homolojisine sahip olsun. O zaman $M$, $D^n$'ye difeomorftur.
:::

::: proof
$B$, $M$'nin içinde kapalı bir disk olsun ve $W = M \setminus \operatorname{int} B$ olsun. Bu, $V = \partial B \cong S^{n-1}$ manifoldundan $V' = \partial M$ manifolduna bir kobordizmdir. Her iki uç da basit bağlantılıdır. $W$ manifoldu, $M$'den $B$'nin merkezi çıkarılınca kalan uzayın bir deformasyon retraktıdır. Bir noktanın koboyutu $n \geq 3$'tür, bu yüzden $M$'nin içinde @prop:trnv-complement gereğince $\pi_1(W) \cong \pi_1(M) = 1$ olur. Eksizyon gereğince (@thm:exc-excision, biraz daha büyük bir diskle) $H_*(W, V) \cong H_*(M, B)$ olur ve bu $0$'dır, çünkü $M$ ve $B$ bir noktanın homolojisine sahiptir. Böylece @thm:hcob-h-cobordism, $W$'den $S^{n-1} \times [0, 1]$ uzayına, $V$ üzerinde özdeşlik olan bir difeomorfizma verir. Dolayısıyla $M$, bir dış yaka eklenmiş $B$'dir ve bu bir disktir.
:::

$\partial M$ üzerindeki koşul gereklidir ve öbür koşulların bir sonucu değildir. $n \geq 3$ için bir diskin sınırı basit bağlantılıdır. $4$ boyutunda, sınırı basit bağlantılı olmayan kompakt büzülebilir manifoldlar vardır (@exr:hcob-mazur), bu yüzden bunlar disk değildir. Sıradaki örnek, bir $[0, 1]$ çarpanının böyle bir manifolda ne yaptığını gösterir.

::: example ex:hcob-contractible-product (Büzülebilir bir manifold çarpı bir aralık)
$M$, boyutu $m \geq 5$ olan kompakt büzülebilir bir manifold olsun. $M \times [0, 1]$ çarpımının köşelerini pürüzsüzleştirin (@prop:tubn-corners). Sonuç büzülebilirdir. Sınırı $M \times 0$, $M \times 1$ ve bunların arasındaki $\partial M \times [0, 1]$ yakasından oluşur, yani $M$'nin $\partial M$ boyunca yapıştırılmış iki kopyasıdır. @exr:hcob-contractible gereğince $\partial M$ sınırı $S^{m-1}$ küresinin homolojisine sahiptir, bu yüzden bağlantılıdır. Van Kampen teoremi gereğince (@thm:svk-van-kampen) birleşimin grubu, $M$'nin iki kopyasının grupları tarafından üretilir ve bu gruplar aşikârdır. Demek ki $\partial M$'nin grubu ne olursa olsun, sınır basit bağlantılıdır. $m + 1$ boyutu en az $6$'dır ve @thm:hcob-disc gereğince şu geçerlidir:
$$ M \times [0, 1] \cong D^{m+1} . $$ {#eq:hcob-times-interval}
Böylece $M$, $S^m = \partial D^{m+1}$ içinde yer alır. $\partial M$ basit bağlantılı değilse $M$ bir disk değildir, ama $M \times [0, 1]$ bir disktir.
:::

## Küreler

::: definition def:hcob-homotopy-sphere (Homotopi küresi) {lean="none: Mathlib states the conjecture for manifolds that are homotopy equivalent to a sphere and has no name for them"}
$n \geq 2$ olsun. $S^n$'nin homoloji gruplarına sahip, kapalı ve basit bağlantılı bir $n$-manifolda $n$ boyutlu **homotopi küresi** (homotopy sphere) denir.
:::

Bu adın, ispatsız olarak ifade ettiğimiz bir nedeni vardır. Hurewicz ve Whitehead teoremleri gereğince böyle bir manifold $S^n$'ye homotopi denktir [@hatcher2002, Kısım 4.2]. Onun $S^n$'ye homeomorf bile olup olmadığı sorusuna **genelleştirilmiş Poincaré sanısı** (generalized Poincaré conjecture) denir. $n = 3$ için bu soru Poincaré'ye dayanır [@poincare1904].

Sıradaki teorem, @fig:hcob-two-discs içindeki gibi iki diski kesip çıkarmaktan elde edilir.

::: theorem thm:hcob-poincare (Smale) {lean="none: Mathlib has the statement of the conjecture as a wanted result, without a proof"}
$\Sigma$, boyutu $n \geq 6$ olan bir homotopi küresi olsun.

1. Her $f \colon D^n \to \Sigma$ pürüzsüz gömmesi için $\Sigma \setminus f(\operatorname{int} D^n)$ tümleyeni $D^n$'ye difeomorftur.
2. $S^{n-1}$ küresinin öyle bir $\varphi$ difeomorfizması vardır ki $\Sigma \cong D^n \cup_\varphi D^n$ olur.
3. $\Sigma$, $S^n$'ye homeomorftur.
:::

::: proof
*Madde 1.* $M$ tümleyeni, sınırı $S^{n-1}$ olan kompakt bir manifolddur ve bu sınır basit bağlantılıdır. @exr:hcob-minus-disc gereğince $M$ basit bağlantılıdır ve bir noktanın homolojisine sahiptir. Böylece @thm:hcob-disc uygulanır.

*Madde 2.* @cor:tubn-cut gereğince $\Sigma$, $f(D^n)$ ile $M$'nin sınırları boyunca yapıştırılmasıyla elde edilir. Her ikisi de disktir. @prop:tubn-isotopic-gluing içindeki madde 2 gereğince, $D^n$'ye giden difeomorfizmalar yapıştırma dönüşümünü $S^{n-1}$ küresinin bir $\varphi$ difeomorfizmasına çevirir.

*Madde 3.* $S^n$ küresi $D^n \cup_{\mathrm{id}} D^n$, yani iki yarım küredir. Şu dönüşümü tanımlayalım:
$$ D^n \cup_\varphi D^n \to D^n \cup_{\mathrm{id}} D^n , \qquad x \mapsto x \ \text{ birinci diskte,} \qquad \rho u \mapsto \rho \, \varphi^{-1}(u) \ \text{ ikincide,} $$ {#eq:hcob-cone}
burada $0 \leq \rho \leq 1$ ve $u \in S^{n-1}$'dir. Birinci diskin bir $u$ noktası ikincinin $\varphi(u)$ noktasına yapıştırılır ve her ikisi de $u$'ya gider. Demek ki dönüşüm iyi tanımlıdır. Sürekli ve birebir örtendir, uzaylar da kompakt Hausdorff uzaylarıdır. Dolayısıyla bir homeomorfizmadır.
:::

::: figure fig:hcob-two-discs {fig=g9-hcob-two-discs width=1.0}
Bir homotopi küresi. (a) İki küçük disk $B_1$ ve $B_2$ ile sınırları arasındaki $W$ kobordizmi. (b) $W$ bir silindirdir, bu yüzden küre altta bir disk, bir silindir ve üstte bir disktir. (c) Silindir disklerden birine eklenir. İki disk, $S^{n-1}$ küresinin bir $\varphi$ difeomorfizmasıyla yapıştırılır.
:::

@eq:hcob-cone ile verilen homeomorfizma ışınları ışınlara gönderir. İkinci diskin merkezinde ancak $\varphi^{-1}$ bir doğrusal dönüşümün kısıtlaması ise türevlenebilir. Çünkü $\mathbf{0}$ noktasındaki türev, birim küre üzerinde $\varphi^{-1}$ dönüşümüne eşit olan bir doğrusal dönüşüm olurdu. Pürüzsüz olan başka bir dönüşüm arayabilirdik. Ama $\varphi$ difeomorfizması, diskin bir difeomorfizmasına hiç genişlemeyen türden olabilir. Bölüm 10, bunun $n = 7$ için gerçekleştiğini gösterir. Demek ki madde 3'te doğru sözcük “homeomorf”tur.

*5 boyutu.* İspat $n = 5$ için işlemez, çünkü $W$'nin boyutu $5$'tir. Sonuç yine de doğrudur, hatta fazlası doğrudur: $5$ boyutlu her homotopi küresi $S^5$'e difeomorftur. Bunu tam bir ispat vermeden ifade ediyoruz. Kervaire ve Milnor, böyle bir $\Sigma$'nın kompakt büzülebilir bir 6-manifoldun sınırı olduğunu gösterir [@kervairemilnor1963]. @thm:hcob-disc gereğince bu manifold $D^6$'dır, dolayısıyla $\Sigma \cong S^5$ olur. Eksik adım sınır hakkındaki teoremdir ve bu teorem, kürelerin homotopi grupları hakkındaki olgularla birlikte cerrahi gerektirir.

## h-kobordant ve difeomorf

::: corollary cor:hcob-diffeomorphic (Manifold sınıfları) {lean="none: Mathlib has no cobordism relation"}
$V$ ve $V'$, boyutları aynı ve en az $5$ olan kapalı basit bağlantılı manifoldlar olsun.

1. $V$ ve $V'$ ancak ve ancak difeomorf iseler h-kobordanttır.
2. Her ikisi de yönlendirilmiş olsun. $\partial W = V' - V$ olan yönlendirilmiş bir $W$ h-kobordizmi, ancak ve ancak yönü koruyan bir $V \to V'$ difeomorfizması varsa vardır.
:::

::: proof
*Madde 1.* $W$ bir h-kobordizm ise $\pi_1(W) \cong \pi_1(V) = 1$ ve $H_*(W, V) = 0$ olur. $W$'nin boyutu en az $6$'dır. Böylece @thm:hcob-h-cobordism gereğince $V \cong V'$ olur. Şimdi $g \colon V \to V'$ bir difeomorfizma olsun. $[0, 1] \times V$ silindiri, uçları $0 \times V$ ve $1 \times V$ olan bir h-kobordizmdir ve $(1, x) \mapsto g(x)$ ikinci ucu $V'$ ile özdeşleştirir.

*Madde 2.* $[0, 1] \times V$ silindirine çarpım yönlendirmesini verin. $1 \times V$ ucunda dış yön ilk taban vektörüdür, bu yüzden bu uç $V$'nin yönlendirmesini taşır. Öbür uç ise ters yönlendirmeyi taşır. Demek ki yönü koruyan bir $g$ difeomorfizması için silindir, yönlendirilmiş bir h-kobordizmdir. Tersine, $W$ böyle bir h-kobordizm olsun. $\Psi \colon W \to [0, 1] \times V$ difeomorfizması $V$ üzerinde $x \mapsto (0, x)$ biçimindedir. Her iki yönlendirme de orada $-V$ verir ve $W$ bağlantılıdır, bu yüzden $\Psi$ yönü korur. O zaman öbür uçta da yönü korur ve $V'$ manifoldunu $1 \times V$ üzerine gönderir.
:::

Bir h-kobordizm işte bu işe yarar. Bir difeomorfizma kurmak zordur, ama bir h-kobordizm cerrahiyle kurulabilir ve homolojiyle kontrol edilebilir. Bölüm 10'da, aynı boyuttaki homotopi küreleri, denklik bağıntısı h-kobordizm olmak üzere bir grup oluşturur. Bu sonuç gereğince grup, $5$ boyutundan itibaren onları difeomorfizma farkıyla sınıflandırır.

## Temel grup neden gereklidir

::: example ex:hcob-homology-sphere (İki diski olmayan bir homoloji küresi)
*Bir 3-manifold.* İkosahedronun dönmeleri, $60$ elemanlı $A_5$ grubunu oluşturur. $S^3$ birim kuaterniyonları $\mathbb{R}^3$ uzayının dönmelerine ikiye bir gider ve bu grubun ters görüntüsü, $120$ elemanlı bir $\Gamma$ grubudur. $\Gamma$'nın kendi komütatör grubu $[\Gamma, \Gamma]$ ile eşit olduğunu iddia ediyoruz. $A_5$ grubu basittir ve değişmeli değildir, bu yüzden $[\Gamma, \Gamma]$, $A_5$ üzerine örten olarak gider. Ortogonal eksenler etrafındaki üç yarım dönüş $A_5$'e, bunların $\pm\mathbf{i}$, $\pm\mathbf{j}$, $\pm\mathbf{k}$ ters görüntüleri de $\Gamma$'ya aittir. $\mathbf{i}$ ile $\mathbf{j}$ elemanlarının komütatörü $-1$'dir. Demek ki $[\Gamma, \Gamma]$ her elemanın her iki ters görüntüsünü de içerir ve $\Gamma$'ya eşittir. (İkosahedronu, bu eksenler koordinat eksenleri olacak şekilde döndürürüz.)

$\Gamma$'nın $S^3$ üzerindeki soldan çarpmalarının sabit noktası yoktur ve bunlar yönü korur. Böylece $P = S^3/\Gamma$, $\pi_1(P) \cong \Gamma$ olan kapalı yönlendirilmiş bir 3-manifolddur (@thm:covr-orbit). O zaman $H_1(P) = \Gamma/[\Gamma, \Gamma] = 0$ ve $H_2(P) \cong H^1(P) = 0$ olur. Demek ki $P$, $S^3$'ün homolojisine sahiptir ve bir küre değildir. Bu, Poincaré'nin manifoldudur.

*Daha yüksek boyutlar.* $P^\circ$, $P$'den açık bir yuvar çıkarılınca kalan manifold olsun ve $k \geq 3$ olsun. $P^\circ \times D^k$ çarpımının köşelerini pürüzsüzleştirin ve şu sınırı alın:
$$ \Sigma = P^\circ \times S^{k-1} \ \cup \ S^2 \times D^k , \qquad \dim \Sigma = k + 2 . $$ {#eq:hcob-thick-poincare}
$P^\circ$ manifoldu, $(P, P^\circ)$ çiftinin tam dizisi gereğince bir noktanın homolojisine sahiptir. Öyleyse $P^\circ \times D^k$ da buna sahiptir ve @exr:hcob-contractible gereğince $\Sigma$ bir kürenin homolojisine sahiptir. Temel grubu van Kampen teoreminden elde edilir. $S^2 \times D^k$ ve $S^2 \times S^{k-1}$ parçaları basit bağlantılıdır ve $\pi_1(P^\circ \times S^{k-1}) \cong \pi_1(P^\circ) \cong \pi_1(P) = \Gamma$ olur. Böylece $\pi_1(\Sigma) \cong \Gamma$ elde edilir.

*Kobordizm.* $\Sigma$'dan iki ayrık açık disk çıkarın. Geriye kalan $W$, $S^{k+1}$ küresinden $S^{k+1}$ küresine bir kobordizmdir. $k \geq 4$ için boyut en az $6$'dır, uçlar basit bağlantılıdır ve @thm:hcob-disc için verilen ispattaki gibi $H_*(W, V) = 0$ olur. @thm:hcob-h-cobordism için gereken varsayımlardan yalnız biri yanlıştır: $\pi_1(W) \cong \Gamma$. $W$ bir silindir de değildir, çünkü bir küre üzerindeki silindir basit bağlantılıdır. Demek ki $\Sigma$, iki diskten oluşmayan bir homoloji küresidir.
:::

::: check chk:hcob-spheres
1. $M$, $\partial M = S^5$ ve $H_3(M) = \mathbb{Z}^2$ olan kompakt basit bağlantılı bir 6-manifold olsun. @thm:hcob-disc için verilen ispatın hangi adımı başarısız olur?
2. $\varphi$ bir doğrusal dönüşümün kısıtlaması olsun. @eq:hcob-cone ile verilen dönüşüm ikinci diskte neden pürüzsüzdür?
3. @cor:hcob-diffeomorphic, $5$ boyutunu nerede kullanır?
4. @ex:hcob-homology-sphere içinde, $\pi_1(\Sigma)$ hesabında neden $k \geq 3$ alırız?
:::
