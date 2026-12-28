---
title: Whitney hilesi
source: content/G9-differential-topology/09-h-cobordism-theorem/04-hcob-whitney.md
source_hash: "411e61b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâğıt tabakası üzerindeki iki eğri iki noktada kesişir ve bu noktaların arasında, bir merceğin iki kenarı gibi, küçük bir bölgeyi sınırlar. Eğrilerden birini bu bölgenin üzerinden çekersiniz ve her iki kesişme de yok olur. @fig:hcob-disc aynı durumu daha yüksek boyutlu iki tabaka için gösteriyor. Bölge artık büyük bir uzayın içinde $2$ boyutlu bir disktir ve tabakaların bu diskte yatmayan birçok yönü vardır. Bir tabakayı diskin üzerinden ne zaman yine çekebiliriz?

::: figure fig:hcob-disc {fig=g9-hcob-disc width=1.0}
$p$ ve $q$ noktalarında buluşan iki tabaka. Bu resimde $M$ bir yüzey, $N$ bir eğridir. (a) $M$ içindeki $C$ yayı ile $N$ içindeki $C'$ yayı $D$ diskini sınırlar. Diskin geri kalanı iki tabakanın hiçbiriyle buluşmaz. (b) Boyutu $3$ olan bir resim bir sorunu gizler. Disk, bir tabakanın içinden başka noktalarda da geçebilir. Her iki tabakanın koboyutu en az $3$ ise diski biraz itmek bu noktaları yok eder.
:::

## Disk

$P$ sınırı olmayan bir manifold olsun; $M$ ve $N$ de boyutları $r$ ve $s$ olan, $r + s = \dim P$ koşulunu sağlayan transversal altmanifoldlar olsun. Her ikisi de $P$'nin kapalı alt kümesidir. Yalıtılmış noktalarda buluşurlar.

::: definition def:hcob-whitney-disc (Whitney diski) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$p$ ve $q$, $M \cap N$ kesişiminin iki noktası olsun. $C$, $M$ içinde, $C'$ de $N$ içinde gömülü bir yay olsun; her ikisi de $p$'den $q$'ya gitsin ve $M \cap N$ kesişiminin başka hiçbir noktasını içermesin. $p$ ve $q$ için bir **Whitney diski** (Whitney disc), aşağıdaki gibi bir $g$ pürüzsüz gömmesidir. Tanım kümesi, şu merceğin bir $O$ açık komşuluğudur:
$$ L = \{ (a, b) \in \mathbb{R}^2 : a^2 - 1 \leq b \leq 0 \} $$ {#eq:hcob-lens}
Değerlerini $P$ içinde alır ve şu özellikleri taşır. $L$'nin $b = a^2 - 1$ alt kenarını $C$'ye, $b = 0$ üst kenarını $C'$'ye gönderir. $O$ içinde $\gamma$, $b = a^2 - 1$ parabolü, $\gamma'$ de $b = 0$ doğrusu olsun. O zaman $g^{-1}(M) = \gamma$ ve $g^{-1}(N) = \gamma'$ olur ve $g$, bu eğriler boyunca $M$'ye ve $N$'ye transversaldir.
:::

$L$'nin iki köşesi $(-1, 0)$ ve $(1, 0)$ noktalarıdır. Bunlar $p$ ve $q$'ya gider. *$\gamma$ boyunca transversal* burada, $g$'nin $\gamma$'yı enine kesen yönde $M$'ye teğet olmadığı anlamına gelir.

::: lemma lem:hcob-disc-exists (Whitney diski ne zaman vardır) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$r \geq 2$, $s \geq 3$ olsun; $p$, $q$, $C$ ve $C'$ de @def:hcob-whitney-disc içindeki gibi olsun. Aşağıdaki koşullardan birinin sağlandığını varsayalım.

1. $r \geq 3$ ve $C$ boyunca gidip $C'$ boyunca geri dönen ilmek $P$ içinde büzülebilirdir.
2. $P \setminus N$ basit bağlantılıdır.

O zaman $p$ ve $q$ için, kenarları $C$ ve $C'$ olan bir Whitney diski vardır.
:::

::: proof
*Plan.* İki yay boyunca dar bir bant kurarız. Bandın iç kenarı, her iki tabakanın dışında kalan bir ilmektir. Varsayım bu ilmeği bir diskle doldurur, genel konum da diski gömülü yapar.

*Köşeler.* $p$ yakınında $M$ ve $N$ manifoldları, $\mathbb{R}^s$ ve $\mathbb{R}^r$ uzaylarına giden pürüzsüz dönüşümlerin sıfır kümeleridir ve $M \pitchfork N$ olduğundan bu dönüşümler birlikte bir harita oluşturur. Demek ki $M = \{ y = 0 \}$ ve $N = \{ x = 0 \}$ olacak şekilde $(x, y) \in \mathbb{R}^r \times \mathbb{R}^s$ koordinatları vardır. $x$ koordinatlarında ve $y$ koordinatlarında bir değişiklikten sonra $C$ yayı $\mathbb{R}^r$ uzayının birinci ekseninin yarı doğrusu, $C'$ de $\mathbb{R}^s$ uzayının birinci ekseninin yarı doğrusu olur. Bu iki eksenin, koordinatları $x_1$ ve $y_1$ olan düzlemi, $p$ yakınında bandı içerir. Aynısı $q$'da da geçerlidir. Her iki köşede, diğer bütün koordinatlar $0$ olmak üzere $(a, b) \mapsto (x_1, y_1) = (-b, \, b - a^2 + 1)$ dönüşümünü sabitleriz. Determinantı $-2a$'dır, bu yüzden $(-1, 0)$ ve $(1, 0)$ noktalarında düzleme bir yerel difeomorfizmadır. $\gamma$'yı $y_1 = 0$ doğrusuna, $\gamma'$'yı $x_1 = 0$ doğrusuna, $L$'yi de $x_1, y_1 \geq 0$ bölgesinin içine gönderir. $C$'yi $\gamma$ ile, $C'$'yi $\gamma'$ ile, köşelerin yakınında bu doğru olacak şekilde parametreleriz.

*Bant.* $C$ boyunca, hiçbir yerde $M$'ye teğet olmayan pürüzsüz bir $X$ vektör alanı seçeriz. Uçların yakınında bu alan, $\partial/\partial b$'nin köşe dönüşümü altındaki görüntüsüdür ve $y_1$ bileşeni $1$'dir. Böyle bir alan vardır, çünkü $M$'nin yay üzerindeki normal demeti aşikârdır ve $\mathbb{R}^s \setminus 0$, $s \geq 2$ için bağlantılıdır. Aynı yolla $C'$ boyunca $N$'ye teğet olmayan bir alan seçeriz. Bunun için $r \geq 2$ gerekir. $\partial L$'nin bir komşuluğundan $P$'ye giden pürüzsüz bir $g_0$ dönüşümü, $\gamma$ ve $\gamma'$ üzerinde verilen değerleri, bu eğrileri enine kesen yönde verilen türevleri alır ve iki köşenin yakınında köşe dönüşümüdür. Bunu elde etmek için küçük parçalar üzerindeki dönüşümleri bir birimin ayrışımı ve @lem:trnv-retraction ile verilen retraksiyon yardımıyla bir araya getirin. $\partial L$ üzerinde $g_0$ dönüşümü birebirdir ve türevi de birebirdir, bu yüzden $\partial L$ yakınında bir gömmedir. $\gamma$'nın bir noktasında, $M$'yi tanımlayan fonksiyonlardan birinin, $g_0$ ile bileşkesi alındıktan sonra, $\gamma$'yı enine kesen yöndeki türevi $0$ değildir. Bunun sıfır kümesi bu noktanın yakınında bir eğridir. Bu eğri $\gamma$'yı ve $g_0^{-1}(M)$ kümesini içerir, bu yüzden orada $g_0^{-1}(M) = \gamma$ olur. $C'$'nin $p$ ve $q$'dan uzaktaki noktalarının $M$'ye pozitif bir uzaklığı vardır. Demek ki $\partial L$'nin küçük bir $O_1$ komşuluğunda $g_0^{-1}(M) = \gamma$ olur ve orada $g_0^{-1}(N) = \gamma'$ olur.

*Disk.* $L_1 \subset \operatorname{int} L$, $L \setminus \operatorname{int} L_1 \subset O_1$ koşulunu sağlayan biraz daha küçük pürüzsüz bir disk olsun; $L_0 \subset \operatorname{int} L_1$ de yine biraz daha küçük olsun ve o da $L \setminus \operatorname{int} L_0 \subset O_1$ koşulunu sağlasın. $g_0(\partial L_0)$ ilmeği $P$ içinde $C \cup C'$ ilmeğine homotoptur ve $M \cup N$ ile buluşmaz. Koşul 1 altında $P$ içinde, koşul 2 altında $P \setminus N$ içinde büzülebilirdir. Demek ki $O_1 \cup L_1$ üzerinde, $L_0$ dışında $g_0$'a eşit olan sürekli bir $f$ dönüşümü vardır; ikinci durumda ayrıca $f(L_1) \cap N = \emptyset$ olur. $L_2$, $O_1 \cup L_1$ içinde, içi $L$'yi içeren pürüzsüz bir disk olsun. @prop:trnv-discs önermesini $L_2$ üzerinde $f$'ye, $r + s \geq 5$ boyutunda uygularız. Önermenin ispatı dönüşümü yalnızca belli bir kesme fonksiyonunun $0$ olmadığı yerde değiştirir. Bu fonksiyon, üzerinde $f$'nin pürüzsüz birebir bir daldırma olduğu ve sınırın bir komşuluğunu içeren herhangi bir kompakt küme üzerinde $0$ olabilir. Onu $L_2 \setminus \operatorname{int} L_1$ üzerinde $0$ alırız. Böylece $L_2 \setminus L_1$ üzerinde $g_0$ olan bir $g$ gömmesi elde ederiz. Değişen kısımda bu gömme, koboyutu en az $3$ olan verilmiş altmanifoldlarla buluşmaz. Koşul 1 altında, koboyutları $s$ ve $r$ olan $M$ ve $N$'yi alırız. Koşul 2 altında yalnızca $M$'yi alırız. Orada $N$'nin koboyutu $2$ olabilir, ama $g$, $f$'ye istediğimiz kadar yakın kalır, bu yüzden $g(L_1)$, $N$ ile buluşmaz. Dolayısıyla $g^{-1}(M) = \gamma$ ve $g^{-1}(N) = \gamma'$ olur.
:::

## İşaretler

Disk tek başına yetmez. İki tabakanın diskten hangi yönlerde ayrıldığını da bilmeliyiz. Zor kısım budur ve işaretler burada devreye girer. $E = g^* TP / TO$, $g$'nin $O$ üzerindeki, rankı $r + s - 2$ olan normal demeti olsun. $\gamma$ boyunca $M$'nin teğet uzayının $E$ içindeki görüntüsü, rankı $r - 1$ olan $\xi$'dir. $\gamma'$ boyunca $N$'nin teğet uzayının $E$ içindeki görüntüsü, rankı $s - 1$ olan $\zeta$'dır. Köşelerde $E = \xi \oplus \zeta$ olur.

::: lemma lem:hcob-bundle (Yıldız biçimli bir küme üzerindeki demetler) {lean="none: Mathlib has no statement that a vector bundle over a contractible base is trivial"}
$L \subset \mathbb{R}^i$ kompakt ve $\mathbf{0}$'a göre yıldız biçimli olsun; $E$ de bir $O \supset L$ açık kümesi üzerinde $O \times \mathbb{R}^K$ demetinin pürüzsüz bir vektör alt demeti olsun. O zaman $E$'nin, $L$'nin bir komşuluğu üzerinde pürüzsüz bir çatısı vardır.
:::

::: proof
$\pi_o$, $\mathbb{R}^K$ uzayının $E_o$ lifi üzerine ortogonal izdüşümü olsun. $o$'ya pürüzsüz biçimde bağlıdır. $L$ kompakt olduğundan öyle bir $m$ vardır ki $L$ yakınındaki bütün $o$'lar ve bütün $l < m$ için $\| \pi_{o'} - \pi_{o''} \| < 1$ olur; burada $o' = \frac{l}{m} o$ ve $o'' = \frac{l+1}{m} o$'dur. $\mathbf{e} \in E_{o'}$ ve $\pi_{o''}\mathbf{e} = \mathbf{0}$ ise, $\mathbf{e} = \mathbf{0}$ olmadıkça $|\mathbf{e}| = |(\pi_{o'} - \pi_{o''}) \mathbf{e}| < |\mathbf{e}|$ olur. Demek ki $\pi_{o''} \colon E_{o'} \to E_{o''}$ bir izomorfizmadır. $\pi_o \circ \pi_{(m-1)o/m} \circ \dots \circ \pi_{o/m}$ bileşkesi, $E_{\mathbf{0}}$ lifinin bir tabanını $E_o$ lifinin bir tabanına, $o$'ya göre pürüzsüz biçimde gönderir.
:::

Aşağıdaki demetler aşikâr bir demetin alt demetleridir: $P$'yi $\mathbb{R}^K$ içine gömün ve bölümlerin yerine ortogonal tümleyenleri alın. Mercek, dışbükey olduğundan $(0, -\frac12)$ noktasına göre yıldız biçimlidir.

::: lemma lem:hcob-frame (Disk üzerindeki çatı) {lean="none: Mathlib has no normal bundle of a submanifold"}
$g$, $r \geq 2$ ve $s \geq 3$ için bir Whitney diski olsun. $M$, $N$ ve $P$ yönlendirilmiş olsun ve $p$ ile $q$'daki kesişim sayıları ters işaretli olsun. O zaman, $O$ küçültüldükten sonra, $E$'nin pürüzsüz bir $(\mathbf{v}_1, \dots, \mathbf{v}_{r-1}, \mathbf{w}_1, \dots, \mathbf{w}_{s-1})$ çatısı vardır, öyle ki

- $\mathbf{v}_1, \dots, \mathbf{v}_{r-1}$, $\gamma$ boyunca $\xi$'yi gerer ve
- $\mathbf{w}_1, \dots, \mathbf{w}_{s-1}$, $\gamma'$ boyunca $\zeta$'yı gerer.
:::

::: proof
*Plan.* $\mathbf{v}_i$ vektörlerini merceğin iki kenarında tanımlarız. İki tanımın $q$ köşesinde uyuşup uyuşmadığına işaretler karar verir. Sonra $\mathbf{v}_i$ vektörlerini merceğe genişletiriz; orada yalnızca boyut önemlidir. $\mathbf{w}_j$ vektörleri en son gelir ve hiçbir sorun çıkarmaz.

*Kenarlar boyunca.* $\gamma$ boyunca $\xi$'nin bir $\mathbf{v}$ çatısını ve $\gamma'$ boyunca $\zeta$'nın bir $\mathbf{w}$ çatısını, köşe haritalarında sabit olacak şekilde seçin. $\gamma'$ boyunca ayrıca $\zeta$'nın $E$ içinde, köşelerin yakınında $\xi$'ye eşit olan bir $\xi'$ tümleyenine ihtiyacımız vardır. Böyle bir tümleyen vardır: $E$'nin $\zeta$ üzerine izdüşümleri her noktada dışbükey bir küme oluşturur, bu yüzden köşelerin yakınındaki izdüşümler bir birimin ayrışımıyla genişler ve $\xi'$ çekirdektir. $\mathbf{v}$ çatısını $p$'den başlayarak $\gamma'$ boyunca $\xi'$'nin bir $\mathbf{v}'$ çatısı olarak sürdürün. $q$'da şimdi $\xi$'nin iki çatısı vardır: $\gamma$'dan gelen $\mathbf{v}$ ve $\gamma'$'dan gelen $\mathbf{v}'$.

*İşaretler.* $\dot{C}$ ve $\dot{C}'$, yayların $p$'den $q$'ya doğru hız vektörleri olsun. $C$ boyunca $TM$'nin $(\dot{C}, \mathbf{v})$ tabanlarının ve $C'$ boyunca $TN$'nin $(\dot{C}', \mathbf{w})$ tabanlarının yönlendirmeleri sabittir. Demek ki sabit bir $\varepsilon$ işaretiyle şu geçerlidir:
$$ I_p = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_p , \qquad I_q = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_q , $$ {#eq:hcob-corner-signs}
burada $\operatorname{or}$, $TP$'nin bir tabanının işaretidir. $\dot{C}'$'yi ikinci yere taşırız; bu, her iki köşede aynı çarpanı verir. Düzlemin yönlendirmesi ile $P$'nin yönlendirmesi $E$ üzerinde bir yönlendirme verir. Düzlemde $(\dot{C}, \dot{C}')$, $(-1, 0)$ noktasında pozitif bir tabandır; orada $\dot{C} = (1, -2)$ ve $\dot{C}' = (1, 0)$'dır. $(1, 0)$ noktasında negatiftir; orada $\dot{C} = (1, 2)$ ve $\dot{C}' = (1, 0)$'dır. Demek ki şu geçerlidir:
$$ I_p = - I_q \quad \Longleftrightarrow \quad \operatorname{or}(\mathbf{v}, \mathbf{w})_p = \operatorname{or}(\mathbf{v}, \mathbf{w})_q . $$ {#eq:hcob-sign-frame}
$E$'nin $(\mathbf{v}', \mathbf{w})$ çatısı $\gamma'$'nın tamamında tanımlıdır, bu yüzden iki uçta aynı yönlendirmeye sahiptir. $p$'de bu çatı $(\mathbf{v}, \mathbf{w})$'dir. Dolayısıyla ters işaretler için $\mathbf{v}$ ve $\mathbf{v}'$, $q$'da $\xi$ içinde aynı yönlendirmeye sahiptir. Determinantı pozitif olan $(r-1) \times (r-1)$ matrislerin grubu yol bağlantılıdır (@lem:tubn-gl). Demek ki $\mathbf{v}'$'yi $q$ yakınında, orada $\mathbf{v}$'ye eşit olana kadar değiştirebiliriz. Şimdi $\mathbf{v}$, $\partial L$ üzerinde tanımlıdır. Köşe haritalarında sabit olduğundan $\partial L$'nin bir komşuluğuna pürüzsüz biçimde genişler.

*$\mathbf{v}$'nin genişletilmesi.* @lem:hcob-bundle gereğince $E$ mercek üzerinde aşikârdır. Bir aşikârlaştırmada $\mathbf{v}$, $\mathbb{R}^m$ içinde, $m = r + s - 2$ olmak üzere, $r - 1$ doğrusal bağımsız vektörden oluşan bir ilmektir. İddiamız şudur: $\mathbb{R}^m$ içinde $i$ bağımsız vektörden oluşan bir ilmek, $m - i \geq 2$ ise $L$ diskine genişler. Burada $m - (r - 1) = s - 1 \geq 2$'dir. İspat $i$ üzerinde tümevarımladır. Birinci vektör $\mathbb{R}^m \setminus 0$ içinde bir ilmektir. $m \geq 3$ olduğundan bu uzay basit bağlantılıdır (@prop:fgrp-sphere), bu yüzden $\mathbf{v}_1$, $L$'ye sıfırı olmadan genişler. $\mathbf{v}_1$'in ortogonal tümleyeni, $L$ üzerinde rankı $m - 1$ olan aşikâr bir demettir. $\partial L$ üzerinde $\mathbf{v}_2, \dots, \mathbf{v}_i$ vektörlerinin bu demete izdüşümleri bağımsızdır ve $m - 1 - (i - 1) \geq 2$ olduğundan tümevarımla genişlerler. $\partial L$ üzerinde $\mathbf{v}_j$ ile izdüşümü arasındaki fark, bir fonksiyon çarpı $\mathbf{v}_1$'dir ve bu fonksiyonu $L$'ye herhangi bir biçimde genişletiriz. Bunlar birlikte $\mathbf{v}_1, \dots, \mathbf{v}_i$ vektörlerini genişletir. Bunu biraz daha küçük bir disk için yaparız; böylece $\partial L$ yakınında genişleme, elimizdeki pürüzsüz $\mathbf{v}$ olur. Sonra $\partial L$ yakınında hiçbir şeyi değiştirmeyen bir yaklaşım onu her yerde pürüzsüz yapar (@thm:trnv-whitney-approximation).

*$\mathbf{w}$ çatısı.* $\gamma'$ boyunca $\zeta$ uzayı, $\mathbf{v}$'nin germesinin bir tümleyenidir. Önceki gibi, $\mathbf{v}$'nin germesi üzerine izdüşümler her noktada dışbükey bir küme oluşturur. Demek ki $L$'nin tamamında ve daha küçük bir $O$ üzerinde, bu germenin, $\gamma'$ boyunca $\zeta$'ya eşit olan bir $\zeta^+$ tümleyeni vardır. Bu aşikâr bir demettir ve onun bir çatısını alırız.
:::

İşaretler eşitse $q$'daki iki çatının yönlendirmeleri terstir ve diskin hiçbir seçimi bunu düzeltmez. Böyle olmak zorundadır, çünkü işaretlerin toplamı bir izotopi altında değişmez.

## İzotopi

::: theorem thm:hcob-whitney-trick (Whitney hilesi) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$P$ sınırı olmayan yönlendirilmiş bir manifold olsun; $M$ ve $N$ de boyutları $r \geq 2$ ve $s \geq 3$ olan, alt küme olarak kapalı, $r + s = \dim P$ koşulunu sağlayan transversal yönlendirilmiş altmanifoldlar olsun. $p$ ve $q$, $M \cap N$ kesişiminin, kesişim sayıları ters işaretli olan noktaları olsun. $C \subset M$ ve $C' \subset N$, $p$'den $q$'ya giden ve $M \cap N$ kesişiminin başka hiçbir noktasını içermeyen gömülü yaylar olsun. Şunlardan birini varsayalım:

1. $r \geq 3$ ve $C \cup C'$ ilmeği $P$ içinde büzülebilirdir, ya da
2. $P \setminus N$ basit bağlantılıdır.

O zaman $P$ çevreleyen uzayının kompakt destekli öyle bir $\Phi$ izotopisi vardır ki $\Phi_1(M)$, $N$'ye transversaldir ve şu sağlanır:
$$ \Phi_1(M) \cap N = (M \cap N) \setminus \{ p, q \} . $$ {#eq:hcob-whitney}
Bu izotopi $M \cap N$ kesişiminin diğer noktalarının yakınında sabittir.
:::

$M$'yi bu izotopiyle hareket ettirmeye **Whitney hilesi** (Whitney trick) denir.

::: proof
*Plan.* Diske, her iki tabakanın da düz olduğu koordinatlar uydururuz. Orada izotopi, düzlemdeki bir eğrinin, diğer yönlerde sönümlenmiş hareketidir.

*Diskin çevresindeki koordinatlar.* @lem:hcob-disc-exists ile verilen bir $g \colon O \to P$ Whitney diskini ve @lem:hcob-frame ile verilen çatıyı alın. $O \times \{ |x| < \theta \} \times \{ |y| < \theta \}$ kümesinin $P$ içine pürüzsüz bir $\Phi^{\circ}$ gömmesini istiyoruz; burada $x \in \mathbb{R}^{r-1}$ ve $y \in \mathbb{R}^{s-1}$'dir. Bu gömme $\Phi^\circ(o, 0, 0) = g(o)$ eşitliğini ve şunları sağlamalıdır:
$$ (\Phi^\circ)^{-1}(M) = \{ (o, x, 0) : o \in \gamma \} , \qquad (\Phi^\circ)^{-1}(N) = \{ (o, 0, y) : o \in \gamma' \} . $$ {#eq:hcob-straight-sheets}
$P \subseteq \mathbb{R}^K$ olsun; $\rho$, $\rho_M$ ve $\rho_N$ de $P$, $M$ ve $N$ üzerine pürüzsüz retraksiyonlar olsun (@lem:trnv-retraction). Çatıyı $g$ boyunca $TP$ içindeki vektörlere, $\gamma$ boyunca $\mathbf{v}_i \in TM$ ve $\gamma'$ boyunca $\mathbf{w}_j \in TN$ olacak şekilde yükseltin. $o \in \gamma$ için şöyle tanımlayalım:
$$ \mathbf{c}(o, x) = \rho_M\Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) - \Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) . $$ {#eq:hcob-correction}
Bu, $x = 0$ için $\mathbf{0}$'dır ve $\mathbf{v}_i$ vektörleri $M$'ye teğet olduğundan oradaki türevi $0$'dır. $\mathbf{c}$'yi bütün $o \in O$ noktalarına, $\gamma$'yı enine kesen kısa doğru parçaları üzerinde sabit olacak şekilde, bir kesme fonksiyonuyla pürüzsüz biçimde genişletin. Aynı yolla $\rho_N$, $o \in \gamma'$ ile başlayarak bir $\mathbf{c}'(o, y)$ düzeltmesi verir. Şöyle tanımlayın:
$$ \Phi^\circ(o, x, y) = \rho\Bigl( g(o) + \sum x_i \mathbf{v}_i(o) + \sum y_j \mathbf{w}_j(o) + \mathbf{c}(o, x) + \mathbf{c}'(o, y) \Bigr) . $$ {#eq:hcob-tube-map}
$o \in \gamma$ ve $y = 0$ için, $\mathbf{c}'(o, 0) = \mathbf{0}$ olduğundan, parantez içindeki nokta $M$'de yatar. $o \in \gamma'$ ve $x = 0$ için $N$'de yatar. $(o, 0, 0)$ noktasında $\Phi^\circ$ dönüşümünün türevi bir izomorfizmadır. Demek ki $O$ küçültüldükten sonra ve küçük $\theta$ için dönüşüm bir gömmedir. $(\Phi^\circ)^{-1}(M)$ kümesinin boyutu $r$'dir ve aynı boyuttaki $\{ (o, x, 0) : o \in \gamma \}$ kümesini içerir. Demek ki $\gamma$ yakınında ikisi eşittir. $\gamma$'dan uzakta diskin $M$'ye pozitif bir uzaklığı vardır. Demek ki @eq:hcob-straight-sheets içindeki birinci eşitlik küçük bir $\theta$ ve daha küçük bir $O$ için geçerlidir; ikincisi de aynı yolla çıkar.

*Düzlemdeki hareket.* $\kappa$, desteği $O$ içinde kompakt olan, $\kappa \geq 0$ ve $L$ üzerinde $\kappa > 0$ koşullarını sağlayan pürüzsüz bir fonksiyon olsun. $G_t$, $\kappa \, \partial/\partial b$ alanının akışı olsun; @fig:hcob-model içindeki resme bakın. Bu akış $\gamma$'nın her noktasını ya yukarı doğru hareket ettirir ya da hiç hareket ettirmez. $|a| \leq 1$ olan bir nokta $L$ içinde başlar. $\kappa$'nın $L$ üzerinde pozitif bir minimumu olduğundan, nokta $b = 0$ doğrusunu, bütün bu noktalar için aynı olan bir $T$ zamanından önce geçer. $\gamma$'nın $|a| > 1$ olan bir noktasında baştan beri $b > 0$'dır. Demek ki $G_T(\gamma) \cap \gamma' = \emptyset$ olur.

*$P$ içindeki hareket.* $\chi \colon [0, \infty) \to [0, 1]$, $\chi(0) = 1$ ve $a \geq \theta^2/2$ için $\chi(a) = 0$ koşullarını sağlayan pürüzsüz bir fonksiyon olsun. Şöyle tanımlayın:
$$ \Phi_t\bigl( \Phi^\circ(o, x, y) \bigr) = \Phi^\circ\bigl( G_{t T \chi(|x|^2 + |y|^2)}(o) , x, y \bigr) , $$ {#eq:hcob-whitney-isotopy}
ve $\Phi_t$, $\Phi^\circ$ dönüşümünün görüntüsünün dışında özdeşlik olsun. Bu, çevreleyen uzayın kompakt destekli bir izotopisidir. Görüntünün dışında ne $M$ ne de $N$ değişir. İçeride $\Phi_1(M)$'nin noktaları, $o \in \gamma$ olmak üzere $\Phi^\circ(G_{T\chi(|x|^2)}(o), x, 0)$ noktalarıdır. Böyle bir nokta yalnızca $x = 0$ ve $G_T(o) \in \gamma'$ ise $N$'de yatar ve bu gerçekleşmez. Hareketten önce $\Phi^\circ$ dönüşümünün görüntüsü, $M \cap N$ kesişiminden $x = 0$, $y = 0$ ve $o \in \gamma \cap \gamma'$ olan noktaları, yani $p$ ve $q$'yu içerir. Demek ki @eq:hcob-whitney geçerlidir. Görüntü $D$'nin küçük bir komşuluğudur, bu yüzden $M \cap N$ kesişiminin diğer noktalarının hareket etmeyen komşulukları vardır.
:::

::: figure fig:hcob-model {fig=g9-hcob-model width=1.0}
Diskin düzlemindeki model. (a) Aralarında $L$ merceği bulunan $\gamma$ ve $\gamma'$ eğrileri ve kesikli eğrinin dışında $0$ olan $\kappa \, \partial/\partial b$ alanı. (b) Akış $\gamma$'yı $\gamma'$ doğrusunun üzerinden taşımıştır. $x \neq 0$ olan paralel bir düzlemde $M$'nin eğrisi $b = 0$ doğrusunu hâlâ kesebilir. Ama orada $N$'nin hiçbir noktası yoktur.
:::

## Noktaları saymak

::: corollary cor:hcob-whitney-count (Olabildiğince az nokta) {lean="none: Mathlib has no intersection numbers of submanifolds"}
@thm:hcob-whitney-trick içindeki durumda $M$ ve $N$ kompakt ve bağlantılı olsun. $P$'nin basit bağlantılı ve $r \geq 3$ olduğunu ya da $P \setminus N$'nin basit bağlantılı olduğunu varsayalım. O zaman $P$ çevreleyen uzayının kompakt destekli bir izotopisi $M$'yi, $N$'ye transversal olan ve onunla tam $|I(M, N)|$ noktada buluşan bir altmanifolda taşır.
:::

::: proof
$|I(M, N)|$ sayısından fazla nokta varsa, bunlardan ikisinin işaretleri terstir. $r, s \geq 2$ olduğundan, sonlu $M \cap N$ kümesinin diğer noktalarını çıkardığımızda $M$ ve $N$ manifoldları bağlantılı kalır. Demek ki teoremdeki gibi $C$ ve $C'$ yayları vardır; bunları pürüzsüz ve gömülü seçeriz. Teorem bu iki noktayı yok eder. $N$ olduğu yerde kaldığından koşullar değişmez. Sonlu sayıda adımdan sonra bütün noktaların işareti aynıdır.
:::

::: example ex:hcob-s2-s3 (Kürelerin bir çarpımında üç nokta)
$P = S^2 \times S^3$, boyutu $5$ olan bir manifold olsun. $S^2$'nin bir noktasını $\vartheta$ boylamı ve kuzey kutbundan ölçülen $\tau \in [0, \pi]$ açısı ile yazın. $a \geq 0$ için şöyle tanımlayalım:
$$ f_a(\vartheta, \tau) = (\vartheta, m_a(\tau)) , \qquad m_a(\tau) = \tau + a \sin 2\tau , $$ {#eq:hcob-latitude}
bu, $a \leq 1$ için pürüzsüz bir $S^2 \to S^2$ dönüşümüdür. $x_0$, $\vartheta = 0$ ve $\tau = \frac{\pi}{2}$ olan nokta olsun ve $N = \{ x_0 \} \times S^3$ olsun. Şu küreyi ele alalım:
$$ M_a = \{ (f_a(x), x) : x \in S^2 \} \subset S^2 \times S^3 , $$
burada $S^2$, ikinci çarpanda $S^3$'ün ekvatorudur. İkinci koordinat birebir olduğundan bu küre her $a$ için gömülüdür.

*Noktalar.* $M_a \cap N$ kesişiminin bir noktası $\vartheta = 0$ ve $m_a(\tau) = \frac{\pi}{2}$ değerlerine karşılık gelir. $a = 1$ için bu denklemin çözümleri $\tau = \frac{\pi}{2}$ ve $\sin 2u = u$, $u \approx 0.948$ olmak üzere $\tau = \frac{\pi}{2} \pm u$'dur. $m_1'(\tau) = 1 + 2\cos 2\tau$ türevi ortadaki noktada $-1$, diğer ikisinde pozitiftir. Demek ki uygun yönlendirmeler için işaretler $+$, $-$, $+$ olur.

*Disk.* $C$, $M_1$'in $\vartheta = 0$ ve $\frac{\pi}{2} \leq \tau \leq \frac{\pi}{2} + u$ olan parçası olsun. İşareti $-$ olan noktayı işareti $+$ olan bir noktaya birleştirir. $C' \subset N$, ikinci koordinatları aynı olan yay olsun. $\frac{\pi}{2} \leq \tau \leq \frac{\pi}{2} + u$ ve $m_1(\tau) \leq b \leq \frac{\pi}{2}$ koşullarını sağlayan $((0, b), (0, \tau))$ noktaları $C$ ile $C'$ arasında bir $D$ diski oluşturur. İkinci koordinat $D$'nin $M_1$ ile yalnızca $C$'de buluştuğunu, birinci koordinat da $N$ ile yalnızca $C'$'de buluştuğunu gösterir. Demek ki $D$ bir Whitney diskidir. $N$'nin tümleyeni difeomorfizma farkıyla $\mathbb{R}^2 \times S^3$'tür ve basit bağlantılıdır. Bu, @thm:hcob-whitney-trick içindeki koşul 2'dir; burada $r = 2$ ve $s = 3$'tür.

*İzotopi.* Burada bir izotopiyi hemen de görürüz: $a$, $1$'den $0$'a gitsin. $a < \frac12$ için $m_a$ fonksiyonu artandır ve $M_a$, $N$ ile bir noktada buluşur. $a = \frac12$ değerinde üç nokta bir araya gelir.
:::

## Hilenin durduğu yer

$r = s = 2$ olmak üzere $r + s = 4$ boyutunda üç adım başarısız olur. Boyutu $4$ olan bir manifolddaki bir diskin genel olarak çift noktaları vardır ve küçük bir hareket bunları yok etmez. Disk ayrıca $M$ ve $N$ yüzeyleriyle başka noktalarda da buluşur. $\mathbf{v}$ çatısı $\mathbb{R}^2$ içinde tek tek vektörlerden oluşan bir ilmektir ve yalnızca dolanım sayısı $0$ ise diske genişler. Boyut $5$ ya da daha büyükken üçü için de yer vardır.

::: pitfall pit:hcob-isotopy-of-one (Hangi tabaka hareket eder?)
İzotopi $M$'yi hareket ettirir ve $N$'yi yerinde tutar. $M$'nin içinden geçmemesi gereken başka altmanifoldlar varsa teorem onlar hakkında hiçbir şey söylemez. Sonraki kısımda bir kulbun yapıştırma küresi kuşak küresinin üzerinden hareket eder ve başka yapıştırma kürelerine çarpabilir. Çare, hepsini çevreleyen uzayın aynı izotopisiyle hareket ettirmektir.
:::

::: check chk:hcob-whitney
1. @lem:hcob-disc-exists ispatının hangi adımında $5$ boyutu, hangi adımında $M$'nin koboyutunun $3$ olması kullanılır?
2. $r = 2$ ve $s = 3$ olsun. $\xi$ ve $\zeta$'nın rankları nedir? Kaç vektörün diske genişletilmesi gerekir?
3. @fig:hcob-model (b) resminde paralel bir düzlemin bir eğrisi doğruyu hâlâ kesiyor. Bu neden $\Phi_1(M)$'nin $N$ ile bir kesişimi değildir?
4. Disk bu koşul olmadan da var olduğu hâlde, teorem neden ters işaretlere ihtiyaç duyar?
:::
