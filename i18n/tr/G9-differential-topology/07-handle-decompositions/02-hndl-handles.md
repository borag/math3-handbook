---
title: Kulplar
source: content/G9-differential-topology/07-handle-decompositions/02-hndl-handles.md
source_hash: "46d1d005"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $W$, sınırı kompakt olan bir $n$-manifolddur ve $0 \leq \lambda \leq n$'dir. $D^\lambda$'nın bir noktası için $x$, $D^{n-\lambda}$'nın bir noktası için $y$ yazarız. Tuğla şu pürüzsüz gömme boyunca yapıştırılır:
$$ \varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W , \qquad A = \varphi(S^{\lambda-1} \times D^{n-\lambda}) , \qquad C = \varphi(S^{\lambda-1} \times S^{n-\lambda-1}) . $$ {#eq:hndl-attaching-map}
Uzay olarak $W \cup_\varphi (D^\lambda \times D^{n-\lambda})$, $W$ ile tuğlanın ayrık birleşimidir; burada $|x| = 1$ olan her $(x, y)$ noktası $\varphi(x, y)$ ile özdeşleştirilir.

## Bir yan yüz boyunca yapıştırma

@prop:tubn-gluing sınırın bütün hâlindeki bileşenleri boyunca yapıştırır. Burada $A$, $\partial W$'nin yalnızca bir parçasıdır ve ayrıtı $C$'dir. $C$'nin bir noktasında $W$'nin pürüzsüz sınırı ile tuğlanın köşesi, @fig:hndl-corner içindeki gibi bir araya gelir. Bir düzlem kesitinde $W$'nin oradaki açısı $\pi$, tuğlanın açısı $\pi/2$'dir. Böylece toplamın açısı $3\pi/2$ olur. @prop:tubn-corners $\pi/2$ açısını $\pi$'ye nasıl açıyorsa, biz de bu açıyı aynı yolla $\pi$'ye bastırırız.

::: figure fig:hndl-corner {fig=g9-hndl-corner width=0.95}
$C$'nin bir noktası yakınında bir düzlem kesiti. (a) $W$ manifoldu $s \leq 0$ kümesidir, tuğla ise $s \geq 0$, $t \leq 0$ kümesidir. Bunlar, $s = 0$ ve $t \leq 0$ olan $A$ yan yüzü boyunca buluşur. Birleşimin sınırının, açısı $3\pi/2$ olan bir köşesi vardır. (b) $\psi$ açısını $2/3$ ile çarpan $e$ dönüşümü altındaki görüntü. İnce eğriler, @eq:hndl-height ile verilen $h_0$ yüksekliğinin seviyeleridir.
:::

*Koordinatlar.* Tuğla üzerinde $s = 1 - |x|^2$ ve $t = |y|^2 - 1$ kullanırız. $u \in S^{\lambda-1}$ ve $w \in S^{n-\lambda-1}$ için şu noktayı alalım:
$$ \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 + t} \, w \bigr) , \qquad 0 \leq s < 1 , \quad -1 < t \leq 0 , $$ {#eq:hndl-brick-coordinates}
Bu noktanın *köşe koordinatları* $(u, w, s, t)$'dir. $S^{\lambda-1} \times D^{n-\lambda}$ yan yüzü $s = 0$ ile verilir ve $s \mapsto (\sqrt{1-s}\, u, y)$, bu yan yüzün tuğla içindeki bir yakasıdır; bu, yan yüzün ayrıtı yakınında da geçerlidir.

$W$ üzerinde bir $\kappa \colon \partial W \times [0, 1) \to W$ yakası (@thm:tubn-collar) ve ayrıtın, $A$'nın $t$ koordinatını devam ettiren bir $\tau \colon C \times (-\beta, \beta) \to \partial W$ tüpünü seçin:
$$ \tau\bigl( \varphi(u, w), t \bigr) = \varphi\bigl( u, \sqrt{1 + t} \, w \bigr) \qquad \text{şu durumda: } t \leq 0 . $$ {#eq:hndl-edge-tube}
Böyle bir $\tau$ vardır. Kompakt $\partial W$ manifoldunu bir $\mathbb{R}^N$ uzayına gömün (@prop:pou-compact-embedding). $\varphi$ gömmesi ayrıta kadar, ayrıt dâhil pürüzsüzdür, bu yüzden $S^{\lambda-1} \times \{ |y| < 1 + \beta' \}$ kümesinden $\mathbb{R}^N$'ye giden pürüzsüz bir dönüşüme genişler. Küçük $\beta'$ için @lem:trnv-retraction ile verilen pürüzsüz retraksiyon, bu dönüşümün değerlerini $\partial W$'ye geri getirir. Yeni dönüşüm küçük $\beta'$ için bir gömmedir, çünkü kompakt bir küme üzerinde gömmedir ve orada tersinir bir türevi vardır.

*Haritalar.* $Z = W \cup_\varphi (D^\lambda \times D^{n-\lambda})$ birleşimine üç tür harita verilir.

1. $W \setminus A$'nın haritaları ve tuğlanın, $s = 0$'dan ve köşelerden uzaktaki haritaları.
2. Açık $A \setminus C$ yan yüzü boyunca, @eq:tubn-bicollar içindeki gibi iki yanlı yaka: $s \leq 0$ için $(\varphi(u, y), s) \mapsto \kappa(\varphi(u, y), -s)$ ve $s \geq 0$ için tuğlanın $(\sqrt{1 - s}\, u, y)$ noktası.
3. $C$ ayrıtı boyunca $L = \{ (s, t) : s \leq 0 \text{ veya } t \leq 0 \}$ olsun. Şu dönüşümü alalım:
$$ G(c, s, t) = \kappa(\tau(c, t), -s) \ \text{ şu durumda: } s \leq 0 , \qquad G(c, s, t) = \bigl( \sqrt{1-s} \, u, \sqrt{1+t} \, w \bigr) \ \text{ şu durumda: } s \geq 0 , t \leq 0 , $$ {#eq:hndl-edge-chart}
Burada $c = \varphi(u, w)$'dir ve bu dönüşüm, $C \times \{(0, 0)\}$ kümesinin $C \times L$ içindeki bir komşuluğundan $C$'nin $Z$ içindeki bir komşuluğu üzerine bir homeomorfizmadır. @eq:hndl-edge-tube gereğince iki formül $s = 0$ için uyuşur. $0 \leq \psi \leq 3\pi/2$ olmak üzere $(s, t) = (-\rho \sin \psi, \rho \cos \psi)$ yazın. Harita, tersine izlenen $G$ ve ardından şu dönüşümdür:
$$ e(s, t) = \bigl( \rho \cos \tfrac{2\psi}{3} , \ \rho \sin \tfrac{2\psi}{3} \bigr) , $$ {#eq:hndl-press}
Bu, $L$'den kapalı üst yarı düzlem üzerine bir homeomorfizmadır.

::: lemma lem:hndl-side (Bir yan yüz boyunca yapıştırma) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
1. Bu haritalar $Z$ üzerinde bir pürüzsüz yapı oluşturur ve $Z$, sınırı şu olan bir $n$-manifolddur:
$$ \partial Z = \bigl( \partial W \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{n-\lambda}) \bigr) \cup \bigl( D^\lambda \times S^{n-\lambda-1} \bigr) . $$ {#eq:hndl-new-boundary}
İki parça, @prop:tubn-gluing içindeki gibi $C$ boyunca yapıştırılmıştır. $C$'nin dışında hem $W$ hem de tuğla, $Z$'nin sınırı olan pürüzsüz altmanifoldlarıdır.
2. $(\kappa, \tau)$'nun iki seçimi ve $A$'nın bir $U$ komşuluğu için, birinci yapıdan ikinciye bir difeomorfizma olan bir $\Theta \colon Z \to Z$ homeomorfizması vardır. $\Theta$, tuğla üzerinde ve $U$'nun dışında özdeşliktir ve $W$'yi $W$'ye götürür.
3. $\alpha \colon W \to W'$ bir difeomorfizma ise, $W'$ üzerinde uygun bir $(\kappa, \tau)$ seçimi için $W \cup_\varphi (D^\lambda \times D^{n-\lambda}) \cong W' \cup_{\alpha\varphi} (D^\lambda \times D^{n-\lambda})$ olur; bu difeomorfizma $W$ üzerinde $\alpha$, tuğla üzerinde özdeşliktir.
4. $\varphi_0$ ve $\varphi_1$ izotop gömmelerse iki sonuç difeomorftur; bunu veren dönüşüm tuğla üzerinde ve $\partial W$'nin verilen bir komşuluğunun dışında özdeşliktir ve $W$'yi $W$'ye götürür.
5. $W$ ve tuğla yönlendirilmiş olsun. $S^{\lambda-1} \times D^{n-\lambda}$, tuğlanın sınırının bir parçası olarak yönlendirilsin. O zaman $Z$'nin, her ikisine de kısıtlanan bir yönlendirmesi ancak ve ancak $\varphi$ yönü değiştiriyorsa vardır.
:::

::: proof
*Madde 1.* $C$'yi çıkarın. O zaman $A \setminus C$, $W \setminus C$'nin sınırının bileşenlerinin bir birleşimidir ve aynısı tuğlanın açık yan yüzü için de geçerlidir. Bu yüzden @prop:tubn-gluing, $W \setminus C$'ye ve köşeleri çıkarılmış tuğlaya uygulanır: $Z \setminus C$ Hausdorff ve ikinci sayılabilirdir, 1 ve 2 numaralı haritalar da bir pürüzsüz yapı oluşturur. $G$ ile ikinci türden bir haritanın buluştuğu bir noktada $s$, $0$'a yakındır ve $t < 0$'dır. Orada $G$, $A$'nın $(u, w, t)$ koordinatlarıyla yazılmış iki yanlı yakadır. $G$, $W \setminus A$ ile ya da tuğlayla buluştuğu yerde görüntüsü üzerine bir difeomorfizmadır, $e$ de $\rho = 0$ dışında difeomorfizmadır. Bu yüzden üçüncü türden haritalar ötekilere uyar. Şimdi $p \in C$ ve $q \neq p$ olsun. $q \in C$ ise $G$ haritası ayrık komşuluklar verir. $q \notin C$ ise $(0, 0)$'ın $L$ içinde, $q \notin G(C \times L_0)$ olacak şekilde küçük bir kompakt $L_0$ komşuluğunu alın. Bu küme $p$'nin bir komşuluğudur. Kompakttır, $W$'deki ve tuğladaki parçaları da oralarda kapalıdır. Bu yüzden $Z$'de kapalıdır ve tümleyeni $q$'nun bir komşuluğudur.

Sınır noktaları, $\psi = 0$ ve $\psi = 3\pi/2$ olan noktalar ile iki sınırın $A$'dan uzaktaki noktalarıdır. $C$'deki haritada sınır, koordinatı $\partial W$ tarafında $\rho = t$, $D^\lambda \times S^{n-\lambda-1}$ tarafında $-\rho = -s$ olan doğrudur. Bu, $C$'nin $\tau$ yakası ve $s \mapsto (\sqrt{1-s}\, u, w)$ yakası için @eq:tubn-bicollar ile verilen iki yanlı yakadır.

*Madde 2, farklı yakalar.* $\tau$ aynı kalsın ve $\kappa$, $\kappa'$ iki yaka olsun. @thm:tubn-collar teoreminin 2 numaralı maddesi, $W$'nin şu özellikleri taşıyan $\Phi_r$ difeomorfizmalarını verir: $\partial W$'nin noktalarını sabit tutarlar, özdeşlikten başlarlar ve $\partial W$ yakınında $\Phi_1 \circ \kappa = \kappa'$ eşitliğini sağlarlar. Bunlar zamana bağlı bir alanın akışıdır. Alanı, $U$ içinde kompakt desteği olan ve $A$ yakınında $1$ olan bir fonksiyonla çarpın. $A$'nın noktaları sabit kalır, bu yüzden yeni akış $A$ yakınında yine $\Phi_1 \circ \kappa = \kappa'$ eşitliğini sağlar. $\Theta$, $W$ üzerinde $\Theta = \Phi_1$, tuğla üzerinde özdeşlik olsun. İki yapının 2 ve 3 numaralı haritalarında $\Theta$, $A$ yakınında özdeşliktir, bu yüzden bir difeomorfizmadır.

*Madde 2, farklı tüpler.* $\kappa$ aynı kalsın ve $\tau$, $\tau'$ iki tüp olsun. $C \times \{0\}$ yakınında $\tau'^{-1} \circ \tau = (p, q)$ yazabiliriz. $t \leq 0$ için bu özdeşliktir. Bu yüzden $p(c, 0) = c$ ve $\frac{\partial q}{\partial t}(c, 0) = 1$ olur, çünkü bu türev $t \leq 0$ tarafından hesaplanabilir. @lem:tubn-microscope gereğince şu dönüşümleri alalım:
$$ f_r(c, t) = \bigl( p(c, rt), \tfrac1r q(c, rt) \bigr) \quad (0 < r \leq 1) , \qquad f_0 = \mathrm{id} $$ {#eq:hndl-edge-microscope}
Bunlar $(c, t, r)$'ye göre pürüzsüzdür ve küçük $t$ için gömmedir; her biri $t \leq 0$ için özdeşliktir. $\tau' \circ f_r$'nin hızı, $\partial W$ içinde $C$ yakınında tanımlı ve $A$ üzerinde sıfır olan bir alandır. Onu $A$ üzerinde $0$ ile devam ettirin ve $C$ yakınında $1$ olan, desteği $C$ yakınında bulunan bir fonksiyonla çarpın. Bu alanın $\Psi_r$ akışı $A$ üzerinde özdeşliktir ve $C$ yakınında $\Psi_1 \circ \tau' = \tau$ olur. Onu $W$'nin içine genişletin: $s = 0$ yakınında $1$, $s \geq \delta$ için $0$ olan pürüzsüz bir $\chi$ ile $\Theta(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s)$ olsun ve $\Theta$ başka yerlerde özdeşlik olsun. $\partial W$ yakınında bu $\Theta$, $\kappa$ ile değişmelidir ve tuğla üzerinde özdeşliktir. Bu yüzden $(\kappa, \tau')$ yapısından $(\kappa, \tau)$ yapısına bir difeomorfizmadır.

*Madde 3.* $\kappa' = \alpha \circ \kappa \circ (\alpha^{-1} \times \mathrm{id})$ ve $\tau' = \alpha \circ \tau \circ (\alpha^{-1} \times \mathrm{id})$ alın. O zaman dönüşüm bütün haritalarda özdeşliktir.

*Madde 4.* $\partial W$ manifoldunda @thm:tubn-isotopy-extension gereğince, $\partial W$'nin $\Phi_1 \circ \varphi_0 = \varphi_1$ olan bir $\Phi$ çevreleyen uzay izotopisi vardır. Özdeşlikle devam ettirilen $\alpha(\kappa(p, s)) = \kappa(\Phi_{\chi(s)}(p), s)$ dönüşümü, $W$'nin $\alpha \circ \varphi_0 = \varphi_1$ olan bir difeomorfizmasıdır. Madde 3'ü $W' = W$ ile, ardından madde 2'yi kullanın.

*Madde 5.* $Z \setminus C$ için iddia, @prop:tubn-gluing önermesinin 4 numaralı maddesidir. $Z \setminus C$'nin bir yönlendirmesi $C$ üzerine genişler: $C$'nin bir noktasındaki haritada ayrıtın koboyutu $2$'dir, bu yüzden ayrıtı çıkarılmış küçük bir yarım yuvar bağlantılıdır. Onun yönlendirmesi ya haritanınkidir ya da bunun tersidir ve her ikisi de genişler.
:::

Lemma, $A_1, \dots, A_k$ yan yüzleri ayrık olan sonlu sayıda tuğla için de, farklı $\lambda$ değerleriyle, aynı biçimde geçerlidir. Madde 2 yalnızca $A_i$ yakınındaki noktalara ihtiyaç duyduğundan, tuğlaları birbiri ardına mı yoksa hepsini aynı anda mı yapıştırdığımız fark etmez. $C$ boşsa, yani $\lambda = n$ için, yalnızca 1 ve 2 numaralı haritalar gerekir.

Yansımalar ve dönmeler hakkında iki olgu hemen çıkar. $P \in \mathrm{O}(\lambda)$ ve $Q \in \mathrm{O}(n - \lambda)$ için $\varphi$ ve $\varphi \circ (P \times Q)$ dönüşümleri difeomorf sonuçlar verir: $W$ üzerinde özdeşliği, tuğla üzerinde $P \times Q$'yu kullanın. $s$ ve $t$ fonksiyonları $P \times Q$ altında değişmez.

## Tanım

::: definition def:hndl-handle (Kulp, öz, eş öz) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$W$ sınırı kompakt olan bir $n$-manifold ve $\varphi$, @eq:hndl-attaching-map içindeki gibi bir *yapıştırma dönüşümü* olsun. @lem:hndl-side ile verilen pürüzsüz yapısıyla $W \cup_\varphi (D^\lambda \times D^{n-\lambda})$ manifoldunun, $W$'den bir **$\lambda$ indeksli kulp** (handle of index λ), yani bir $\lambda$-kulp yapıştırılarak elde edildiğini söyleriz. $h = D^\lambda \times D^{n-\lambda}$ kulbunda

- *öz* $D^\lambda \times 0$'dır ve *eş öz* $0 \times D^{n-\lambda}$'dır;
- $\varphi(S^{\lambda-1} \times 0)$, yani özün $\partial W$ içindeki sınırı, **yapıştırma küresi** (attaching sphere) adını alır;
- $0 \times S^{n-\lambda-1}$, yani eş özün yeni sınır içindeki sınırı, **kuşak küresi** (belt sphere) adını alır.
:::

@fig:hndl-parts parçaları gösteriyor. İki duruma ayrıca bakmak gerekir. $\lambda = 0$ için yapıştırma küresi boştur ve $W \cup h$, $W$ ile bir yuvarın ayrık birleşimidir. Kuşak küresi $S^{n-1}$ küresinin tamamıdır. $\lambda = n$ için öz kulbun tamamıdır, kuşak küresi boştur ve $\partial W$'nin bileşenlerinin bir $S^{n-1}$ küresi olan bir birleşimi bir yuvarla kapatılır.

::: figure fig:hndl-parts {fig=g9-hndl-parts width=0.9}
Boyut $3$'te bir 1-kulp ve boyut $3$'te bir 2-kulp; öz, eş öz, yapıştırma küresi ve kuşak küresiyle birlikte. (a)'da yapıştırma küresi iki noktadan oluşur ve kuşak küresi bir çemberdir. (b)'de durum bunun tersidir.
:::

Homotopi tipi yalnızca özü görür.

::: lemma lem:hndl-core (Bir kulp özüne büzülür) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$D = D^\lambda \times 0$ öz olsun. O zaman $W \cup D$, $W \cup_\varphi h$'nin bir deformasyon retraktıdır. Böylece homotopi farkıyla bir $\lambda$-kulp, $\varphi|_{S^{\lambda-1} \times 0}$ dönüşümü boyunca, $\lambda$ boyutlu bir hücre yapıştırır.
:::

::: proof
$D^\lambda \times \{0\} \cup S^{\lambda-1} \times [0, 1]$ kümesi, $D^\lambda \times [0, 1]$'in bir deformasyon retraktıdır: her noktayı, $(0, 2)$'den çıkıp o noktadan geçen ışın üzerinde hareket ettirin. $r_a(x, b) = (\xi_a(x, b), \eta_a(x, b))$ bu deformasyon olsun. $w \in S^{n-\lambda-1}$ ve $b \in [0, 1]$ için $R_a(x, bw) = (\xi_a(x, b), \eta_a(x, b) w)$ olsun. $(x, 0)$ noktaları hareket etmez, bu yüzden $R_a$ iyi tanımlıdır ve $b = 0$'da süreklidir. Kulbu, öz ile $S^{\lambda-1} \times D^{n-\lambda}$ yan yüzünün birleşimine deforme eder ve bu birleşimi sabit tutar. Onu $W$'nin özdeşliğiyle devam ettirin.
:::

## Bir manifoldun içindeki kulplar

Çoğu zaman bir kulp zaten bir manifoldun içinde durur ve biz bu manifoldun, bu kulp yapıştırılmış daha küçük bir manifold olduğunu görmek isteriz. Aşağıdaki lemma bunu yapar. Köşenin yerine, her şeyden dışarıyı gösteren bir vektör alanı koyar.

::: lemma lem:hndl-recognition (Bir kulbu tanıma) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$X$ sınırı olmayan bir $n$-manifold olsun. $W \subseteq Y$, $X$'in kapalı alt kümeleri ve sınırı kompakt olan $n$ boyutlu altmanifoldları olsun. $h$, $D^\lambda \times D^{n-\lambda}$'nın $\mathbb{R}^n$ içindeki bir açık $O$ komşuluğunun $X$ içine, şunu sağlayan bir gömmesi olsun:
$$ h^{-1}(W) = \{ (x, y) \in O : |x| \geq 1 \} , \qquad Z = W \cup h(D^\lambda \times D^{n-\lambda}) \subseteq Y \setminus \partial Y . $$ {#eq:hndl-inside}
$K = \overline{Y \setminus Z}$ kompakt olsun. $K$'nin bir komşuluğu üzerinde pürüzsüz bir $\eta$ alanının ve pürüzsüz bir $g$ fonksiyonunun $\eta g > 0$ koşulunu sağladığını varsayalım. Ayrıca $\eta$'nın $\partial W \cap K$ boyunca $W$'den dışarıyı, $\partial Y$ boyunca $Y$'den dışarıyı gösterdiğini varsayalım. $h(D^\lambda \times S^{n-\lambda-1})$ boyunca $\eta$ kulptan dışarıyı göstersin, yani $|y|$, $\eta$ boyunca büyüsün. O zaman şu geçerlidir:
$$ Y \cong W \cup_\varphi (D^\lambda \times D^{n-\lambda}) , \qquad \varphi = h|_{S^{\lambda-1} \times D^{n-\lambda}} , $$
Bunu veren difeomorfizma, $K$'nin verilen bir komşuluğunun dışında özdeşliktir. Aynısı, görüntüleri ayrık olan sonlu sayıda kulp için de geçerlidir; bunların indeksleri farklı da olabilir. $W$ ile $Y$'nin, $K$ ile ya da kulplarla kesişmeyen ortak sınır bileşenleri varsa da geçerlidir.
:::

::: proof
İspatın üç adımı vardır. Ayrıttan uzakta $Z$ üzerindeki soyut yapı, $X$'inkidir. Bir yükseklik fonksiyonunun $\partial Z$ yakınındaki bir seviyesi, $X$'in içinde $Z$'nin pürüzsüz bir kopyasını sınırlar. $\eta$'nın akışı $\partial Y$'ye kadar olan boşluğu doldurur. $h(O)$'nun noktalarını $O$'nun noktaları olarak yazarız.

*Adım 1.* $A$ yan yüzünün bir komşuluğu üzerinde $s = 1 - |x|^2$ ve $t = |y|^2 - 1$ fonksiyonları $X$ içinde tanımlıdır ve $W$ orada $s \leq 0$ kümesidir. $\partial W$'nin $\kappa$ yakasını, $u \in S^{\lambda-1}$, $|y| < 1 + \beta$ ve küçük $s$ için $\kappa(h(u, y), s) = h(\sqrt{1 + s}\, u, y)$ olacak şekilde seçin. Bu yaka, $W$ üzerinde $\partial W$ boyunca içeriyi gösteren ve $A$ yakınında önceden belirlenmiş olan bir alanın akışından gelir. $\tau(h(u, w), t) = h(u, \sqrt{1 + t}\, w)$ seçin. O zaman iki yanlı yaka ve @eq:hndl-edge-chart ile verilen $G$ dönüşümü, kutupsal koordinatlarda $h$'dir. Bu yüzden $Z \setminus C$ üzerinde @lem:hndl-side ile verilen yapı, $X$'inkidir. Lemmanın yapısıyla birlikte $Z$ için $Z_e$ yazarız.

*Adım 2.* @eq:hndl-press ile verilen yarı düzlemde ikinci koordinat bir yüksekliktir. $L$ üzerinde bir fonksiyon olarak şudur:
$$ h_0(s, t) = \rho \sin \tfrac{2\psi}{3} , \qquad (s, t) = (-\rho \sin\psi, \rho\cos\psi) . $$ {#eq:hndl-height}
Bu fonksiyon $Z_e$ üzerinde $C$ yakınında pürüzsüzdür, $\partial Z$ üzerinde $0$ ve içeride pozitiftir, diferansiyeli de $Z_e$ üzerinde $0$ değildir. $\rho > 0$ için $X$'in yapısına göre de pürüzsüzdür ve $\theta = \psi/3$ ile kutupsal koordinatlarda bir hesap şunu verir:
$$ \frac{\partial h_0}{\partial s} = -\sin 2\theta \sin 3\theta - \tfrac23 \cos 2\theta \cos 3\theta = - \tfrac16 \bigl( 5 \cos \theta - \cos 5\theta \bigr) . $$ {#eq:hndl-height-derivative}
Burada $0 \leq \theta \leq \pi/2$'dir. $\theta' = \pi/2 - \theta$ olsun. O zaman $\cos\theta = \sin\theta'$ ve $\cos 5\theta = \sin 5\theta'$ olur. $|\sin 5\theta'| \leq 5 \sin\theta'$ olduğundan ve eşitlik yalnızca $\theta' = 0$ için sağlandığından, türev $\psi < 3\pi/2$ için negatif, $\psi = 3\pi/2$ için $0$'dır. $\psi \mapsto 3\pi/2 - \psi$ yansıması $s$ ile $t$'nin yerlerini değiştirir ve $h_0$'ı korur. Bu yüzden $\partial h_0/\partial t$, $\psi > 0$ için negatif, $\psi = 0$ için $0$'dır. $\eta$ alanı $W$'den dışarıyı ve kulptan dışarıyı gösterir, bu yüzden $C$ yakınında $\eta s > 0$ ve $\eta t > 0$ olur. Dolayısıyla $C$ yakınında, $C$'nin dışında, $\eta h_0 < 0$'dır.

$\partial Z$'nin öteki noktalarında, $\partial Z$ üzerinde $0$, $Z$'nin içinde pozitif olan ve kritik noktası olmayan bir fonksiyonun $\eta$ boyunca türevi negatiftir. Bir birimin ayrışımıyla, bu fonksiyonlardan ve $h_0$'dan, $Z_e$ üzerinde $\partial Z$ yakınında tanımlı ve $C$ yakınında $h_0$'a eşit olan pürüzsüz bir $H$ fonksiyonu elde ederiz. Bu fonksiyon $\partial Z$ üzerinde $0$ ve içeride pozitiftir; $\partial Z$ boyunca $dH \neq 0$ ve $\partial Z \setminus C$ boyunca $\eta H < 0$'dır. $\partial Z$ kompakt olduğundan öyle bir $\delta > 0$ vardır ki $\{ 0 \leq H \leq \delta \}$ üzerinde, $Z_e$'nin yapısına göre $dH \neq 0$ ve $C$'nin dışında $\eta H < 0$ olur. $Z_\delta$, $Z$'den $\{ H < \delta \}$ çıkarılınca kalan küme olsun. $C$ ile kesişmez, bu yüzden $X$'in sınırı olan bir altmanifoldudur ve $\eta$ ondan dışarıyı gösterir. $Z_e$ içindeki $\{ H \leq \delta \}$ kümesi, $-H$ fonksiyonu için @thm:mrse-regular-interval gereğince bir $\partial Z \times [0, \delta]$ çarpımıdır. Biraz daha büyük bir $\partial Z \times [0, 2\delta']$ yakasını, onun $\partial Z \times [\delta, 2\delta']$ parçası üzerine bastırın. Bu, $\partial Z$'den uzakta özdeşlik olan bir $Z_e \cong Z_\delta$ difeomorfizmasıdır.

*Adım 3.* $K_\delta = \overline{Y \setminus Z_\delta}$ olsun; $\delta$ öyle küçük olsun ki $\eta$ ve $g$ bu kümenin yakınında tanımlı olsun ve $\eta g > 0$ sağlansın. Bu küme kompakttır. $\eta$'nın bir akış çizgisini $K_\delta$'nın bir noktasından geriye doğru izleyin. Bu çizgi boyunca $g$, $K_\delta$ üzerinde pozitif bir alt sınırı olan bir hızla azalır, bu yüzden çizgi sonlu bir süre sonra $K_\delta$'dan çıkar. $\eta$'nın dışarıyı gösterdiği $\partial Y$'den çıkamaz. Bu yüzden $\partial Z_\delta$'dan geçerek $Z_\delta$'nın içine girer. Aynı biçimde $\partial Z_\delta$'dan çıkan her çizgi, ileriye doğru, bir $T > 0$ süresi sonra $\partial Y$'ye ulaşır; bu süre pürüzsüzdür, çünkü çizgi $\partial Y$'ye transversaldir. $K_\delta$'ya girmiş bir çizgi $Z_\delta$'ya geri dönmez, çünkü $\eta$, $Z_\delta$'dan dışarıyı gösterir. Bu yüzden $(q, r) \mapsto \theta_{rT(q)}(q)$, burada $\theta$ $\eta$'nın akışı olmak üzere, $\partial Z_\delta \times [0, 1]$'den $K_\delta$ üzerine bir difeomorfizmadır ve küçük negatif $r$ değerlerine genişler. $(-\varepsilon, 1]$'i $(-\varepsilon, 0]$ üzerine bastırmak $Y \cong Z_\delta$ verir.
:::

Bu ispatın Adım 2'sinde, $C$'nin küçük bir komşuluğundan uzakta $\eta$'nın akış çizgileri boyunca bastırabiliriz. O zaman difeomorfizma, $C$ yakını dışında, noktaları $\eta$'nın akış çizgileri boyunca hareket ettirir. Özel olarak $\partial Z$ içindeki kuşak küresi, akış çizgileri boyunca $\partial Y$ içindeki bir küreye gider.

::: example ex:hndl-ball-pair (Bir yuvar ve bir tüp hiçbir şeyi değiştirmez)
$W$ sınırı kompakt olan bir $n$-manifold ve $n \geq 1$ olsun. $W$'ye bir $B$ 0-kulbu, sonra da $\partial W$'yi $\partial B$ ile birleştiren bir 1-kulp yapıştırın. Sonuç $W$'ye difeomorftur.

*Normal biçim.* 1-kulp $\varphi$ boyunca yapıştırılsın; burada $\varphi(-1, \cdot) \colon D^{n-1} \to \partial W$ ve $\varphi(1, \cdot) \colon D^{n-1} \to \partial B = S^{n-1}$ olur. Birinci dönüşüm daha büyük bir diskin gömmesine genişler, bu yüzden $\partial W$'nin açık bir parçası üzerinde, $\varphi(-1, y) = \tfrac12 y$ olacak şekilde $v \in \mathbb{R}^{n-1}$, $|v| < 5$ koordinatlarını seçebiliriz. İkinci dönüşüm, @thm:tubn-disc gereğince, $S^{n-1}$'in bir izotopisi ve $B$'nin bir yansıması farkıyla, birim kürenin güneyine giden $y \mapsto (\tfrac12 y, -\sqrt{1 - |y|^2/4})$ dönüşümüdür. $n = 1$ için $S^0$ küresinin iki noktası vardır ve bir yansıma yeter. @lem:hndl-side gereğince bu değişikliklerin önemi yoktur.

*Resim.* $W$'ye bir $\partial W \times [0, 5]$ dış yakası yapıştırın ve sonuca $Y$ deyin. O zaman $Y \cong W$ olur. $|v| < 5$ ve $0 \leq a \leq 5$ olan $(v, a)$ koordinatlarında $B$, $(0, 3)$ çevresindeki $1$ yarıçaplı yuvar olsun; $h$ 1-kulbu da $a = 0$'dan yuvara kadar çıkan $|v| \leq \tfrac12$ düşey tüpü olsun. Bu kulp, $W$'nin yerinde $W \sqcup B$ olmak üzere, @eq:hndl-inside içindeki gibi durur. $Y$'nin geri kalanında $\eta$ alanına ihtiyacımız var. $m(a) \geq 0$ pürüzsüz olsun; $[1, 3]$ üzerinde $m = 0$, başka yerlerde $m > 0$ olsun. $0 \leq \chi(|v|) \leq 1$ de pürüzsüz olsun; $|v| \leq 2$ için $1$, $|v| \geq 4$ için $0$ olsun. Şunu koyun:
$$ \eta = \chi \cdot v \, \frac{\partial}{\partial v} + (\chi m + 1 - \chi) \frac{\partial}{\partial a} , $$
Bu haritanın dışında da $\eta = \partial/\partial a$ olsun. Alan $a = 0$'da ve $a = 5$'te yukarıyı, tüpte ise tüpten dışarıyı gösterir. $(0, 3)$ çevresindeki birim küre üzerinde dış normalle çarpımı $|v|^2 + m(a)(a - 3)$'tür. $a > 3$ için bu pozitiftir. $a \leq 3$ için kürenin noktalarında $a \geq 2$'dir, bu yüzden $m = 0$ olur ve tüpün dışında $|v| > 0$'dır. $g = \gamma(|v|) + a$ olsun; burada $0 < |v| < 4$ için $\gamma' > 0$ ve $|v| \geq 4$ için $\gamma$ sabittir. Haritanın dışında $g = \gamma(4) + a$ olsun. O zaman tüpün ve yuvarın dışında $\eta g > 0$ olur. Böylece @lem:hndl-recognition, $Y \cong (W \sqcup B) \cup h$ verir.
:::

## Hangi veriler önemlidir

$\varphi$ gömmesinin iki parçası vardır: yapıştırma küresi ve $D^{n-\lambda}$ diskinin onun üzerinde durma biçimi.

::: definition def:hndl-framing (Çatılama) {lean="none: Mathlib has no normal bundle of a submanifold"}
$S$, bir $N$ manifoldunun, normal demeti $\nu_S$ aşikâr ve rankı $k$ olan bir altmanifoldu olsun. Bir $S \times \mathbb{R}^k \cong \nu_S$ aşikârlaştırması $\nu_S$'nin bir *çatısı*dır; $S$'nin bir *çatılaması* ise aşikârlaştırmaların bir homotopi sınıfıdır. $\varphi(S^{\lambda-1} \times 0)$ küresinin $\partial W$ içindeki bir çatılamasına **yapıştırma küresinin çatılaması** (framing of an attaching sphere) denir. $\varphi$ yapıştırma dönüşümü bir çatılama tanımlar: $\varphi(u, 0)$ noktasındaki çatı, $y \mapsto \varphi(u, y)$ dönüşümünün $0$'daki türevidir.
:::

::: proposition prop:hndl-isotopy (Küre ve çatılama belirler) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$\varphi_0, \varphi_1 \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W$ iki yapıştırma dönüşümü olsun.

1. Bunlar izotopsa $W \cup_{\varphi_0} h \cong W \cup_{\varphi_1} h$ olur.
2. Bütün $u$ için $\varphi_0(u, 0) = \varphi_1(u, 0)$ ise ve her ikisi aynı çatılamayı tanımlıyorsa, bunlar izotoptur.
3. $S = \varphi_0(S^{\lambda-1} \times 0)$'ın bir çatılamasını ve onun içinde bir aşikârlaştırmayı sabit tutalım. O zaman $S$'nin çatılamaları, $S^{\lambda-1} \to \mathrm{O}(n - \lambda)$ dönüşümlerinin homotopi sınıflarına karşılık gelir.
:::

::: proof
*Madde 1*, @lem:hndl-side lemmasının 4 numaralı maddesidir.

*Madde 2.* $k = n - \lambda$ koyun. $k = 0$ için ispatlanacak bir şey yoktur. $\varphi_i$ dönüşümleri biraz daha büyük bir açık diske genişler ve lifin radyal bir değişimiyle $S$'nin, küçük $|y|$ için $e_i(u, y) = \varphi_i(u, y)$ olan $e_0, e_1 \colon S^{\lambda-1} \times \mathbb{R}^k \to \partial W$ tüplerini verir. $e_i$'lerin $S$ üzerindeki normal türevleri iki çatıdır. Bu yüzden $A_{e_1}^{-1} \circ A_{e_0}$, pürüzsüz bir $M \colon S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$ dönüşümüyle $(u, y) \mapsto (u, M(u)y)$ biçimindedir ve varsayım, $\mathrm{GL}_k(\mathbb{R})$ içinde $M_0 = M$'den $M_1 = I$'ye pürüzsüz bir $M_r$ homotopisi verir.

Boyu değiştirerek $\varphi_i$, $i = 0, 1$ için, küçük bir $\varepsilon > 0$ ile $(u, y) \mapsto e_i(u, \varepsilon y)$ dönüşümüne izotoptur. @thm:tubn-uniqueness gereğince $e_0(u, \varepsilon y)$, $e_1(u, \varepsilon M(u) y)$'ye izotoptur. $e_1(u, \varepsilon M_r(u) y)$ dönüşümleri oradan $e_1(u, \varepsilon y)$'ye götürür.

*Madde 3.* İki aşikârlaştırma bir $S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$ dönüşümü kadar, homotop aşikârlaştırmalar da homotop dönüşümler kadar farklıdır. $M = OP$ kutupsal ayrışımı ve $P$'den $I$'ye pozitif matrisler içinden giden yol, $\mathrm{GL}_k(\mathbb{R})$'yi $\mathrm{O}(k)$'ye deforme eder.
:::

Demek ki bir kulp, izotopi farkıyla, sınırda çatılı bir küredir. $\lambda = 1$ ve $n \geq 2$ için küre bir nokta çiftidir ve her noktada homotopi farkıyla iki çatı vardır. Her ikisini $D^{n-1}$'in bir yansımasıyla değiştirmek sonucu değiştirmez. Bu yüzden verilen iki yeri bir 1-kulpla birleştirmenin iki yolu vardır. $W$ yönlendirilmişse, bunlardan yalnız biri, $W$'ninkini genişleten bir yönlendirmesi olan bir $W \cup h$ verir (@lem:hndl-side, madde 5).

::: pitfall pit:hndl-framing (Çatılama verinin bir parçasıdır)
Yapıştırma küresinin bir çizimi manifoldu belirlemez. $S^3 = \partial D^4$ içindeki düğümlenmemiş çember, sonsuz sayıda 2-kulbun yapıştırma küresidir ve @ex:hndl-framed-unknot gereğince sonuçların sınırları farklıdır. Bir kenet resminde her bileşenin yanında bir sayı gerekir.
:::

## Bir düğümün çatılamaları tam sayılardır

$\lambda = 2$ ve $n = 4$ için yapıştırma küresi, $\partial W$ 3-manifoldu içindeki bir $K$ düğümüdür. $\partial W$ yönlendirilmiş olsun ve $K$'yi yönlendirin. $\nu_K$'nin yalnızca $(e_1, e_2, \dot K)$ pozitif olan $(e_1, e_2)$ çatılarını kullanırız, çünkü bir yansıma ötekileri böyle çatılara dönüştürür. O zaman madde 3 gereğince çatılamalar $\pi_1(\mathrm{SO}(2)) = \mathbb{Z}$'nin elemanlarına karşılık gelir: çatının $K$ çevresinde kaç kez döndüğü sayılır. Peki hangi çatılama $0$ sınıfıdır? Genel olarak bunun bir cevabı yoktur. $S^3$'te ise vardır.

*Kürede kenetlenme.* $K$ ve $K'$, $S^3$ içinde ayrık yönlendirilmiş düğümler olsun. İkisinin de üzerinde olmayan bir $q$ noktasını çıkarın. Geri kalandan $\mathbb{R}^3$'e yön koruyan bir difeomorfizma, @def:oint-linking-number aracılığıyla $\operatorname{lk}(K, K')$'yi tanımlar.

Bu sayı seçimlere bağlı değildir. @prop:oint-linking-bound gereğince bu sayı, $\mathbb{R}^3$'e sınırı $K$ olacak şekilde gönderilen bir diski $K'$'nün kestiği noktaları işaretleriyle sayar. Bu yüzden $\mathbb{R}^3$'ün yön koruyan bir difeomorfizması onu değiştirmez. $K \cup K'$'nün $S^3$ içindeki tümleyeni bağlantılıdır (@prop:trnv-complement). Bu yüzden @lem:oint-move-points gereğince $S^3$'ün, $K \cup K'$ yakınında özdeşlik olan bir difeomorfizması, $q$'yu tümleyenin başka herhangi bir noktasına taşır.

*Bir çatılamanın tam sayısı.* Bir çatının ilk vektörü $e_1$, $w_0 \in S^1$ olmak üzere bir $K' = \varphi(S^1 \times w_0)$ *paralel düğümü* verir. Çatılamaya şu sayı verilir:
$$ m = \operatorname{lk}(K, K') . $$ {#eq:hndl-framing-number}
$K$'nin yönlendirmesi değiştirilirse $K'$'nünki de değişir ve $m$ aynı kalır.

::: example ex:hndl-unknot-framings (Aşikâr düğümün çatılamaları)
$S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$, yuvarın sınırı olarak yönlendirmesiyle, ve $K = \{ (z, 0) \}$ olsun. $m \in \mathbb{Z}$ ve küçük $r > 0$ için şu dönüşümü alalım:
$$ \varphi_m(z, y) = \bigl( \sqrt{1 - r^2|y|^2} \, z , \ r y z^m \bigr) , \qquad |z| = 1 , \ y \in \mathbb{C} , |y| \leq 1 . $$ {#eq:hndl-unknot-framing}
$\varphi_m$'nin çatısı $\varphi_0$'ınkinden $m$ tam dönüş kadar farklıdır. Bunun @eq:hndl-framing-number ile verilen sayısının $m$ olduğunu gösterelim.

*Bir çember çevresinde.* $K' = \varphi_m(S^1 \times 1)$ paralel düğümü $z \mapsto (\sqrt{1 - r^2} \, z, r z^m)$ ile verilir. $r$, $1$'e kadar büyüsün. İkinci koordinat hiçbir zaman $0$ olmaz, bu yüzden eğri yol boyunca $K$ ile kesişmez. Sonunda $z \mapsto (0, z^m)$ olur; bu eğri $C$ çemberi, yani $z \mapsto (0, z)$ üzerinde $m$ kez dolanır. Kenetlenme sayısı bir derecedir, bu yüzden $\operatorname{lk}(K, K') = m \operatorname{lk}(K, C)$ olur.

*İşaret.* $K$ düğümü, $b = \sqrt{1 - |z_1|^2}$ olmak üzere $F = \{ (z_1, b) : b \geq 0 \}$ diskinin sınırıdır; bu diskin koordinatı $z_1$'dir ve yönlendirmesi $z_1$'in alışılmış yönlendirmesidir. $C$ çemberi $F$ ile yalnızca $(0, 1)$'de, $\partial/\partial y_2$ hızıyla kesişir. Orada $(\partial/\partial x_1, \partial/\partial y_1)$, $F$'nin pozitif bir tabanıdır ve $\partial/\partial x_2$ yuvarın dış normalidir. $\mathbb{C}^2$'nin $(\partial/\partial x_2, \partial/\partial x_1, \partial/\partial y_1, \partial/\partial y_2)$ tabanı pozitiftir. Bu yüzden kesişmenin işareti $+1$'dir ve @prop:oint-linking-bound gereğince $\operatorname{lk}(K, C) = 1$ olur. Bu, $1$ sayısını veren yönlerle, @ex:oint-hopf-link içindeki Hopf kenedidir.
:::

Dolayısıyla aşikâr düğüm için çatılamalar tam sayılardır ve $0$ çatılaması, sınırı $K$ olan bir diskin tanımladığı çatılamadır. Aynısı $S^3$ içindeki her düğüm için geçerlidir: çatı bir tam dönüş daha yapınca $K'$ paralel düğümü $K$ çevresinde bir kez daha dolanır ve bu, $\operatorname{lk}(K, K')$'yi $1$ kadar değiştirir. @fig:hndl-framing üç çatılamayı gösteriyor.

::: figure fig:hndl-framing {fig=g9-hndl-framing width=1.0}
Bir aşikâr $K$ düğümü, bir $K'$ paralel düğümü ve aralarındaki şerit; $0$, $1$ ve $2$ çatılamaları için. Şerit $0$, $1$ ve $2$ tam dönüş yapar.
:::

::: check chk:hndl-handles
1. Boyut $4$'te bir 1-kulbun, bir 2-kulbun ve bir 3-kulbun yapıştırma küresi ve kuşak küresi nedir?
2. Boyut $2$'de $1$ indeksli bir kulp için @prop:tubn-gluing neden yetmez?
3. Yuvarlamadan önce $W \cup h$'nin sınırının, $C$ ayrıtının bir noktasında, içeriden bakıldığında açısı kaçtır?
4. @lem:hndl-recognition lemmasının ispatında, $\eta$'nın kulptan dışarıyı gösterdiğini hangi adımda kullanırız?
5. Boyut $3$'te $2$ indeksli bir kulp, bir yüzey üzerindeki bir çember boyunca yapıştırılıyor. Çemberin kaç çatılaması vardır ve bunlar farklı sonuçlar verir mi?
:::
