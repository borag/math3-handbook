---
title: Kritik değerler arasında
source: content/G9-differential-topology/06-morse-theory/04-mrse-regular.md
source_hash: "445e9671"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiçbir kritik noktayı geçmeden yükselen su hiçbir şeyi değiştirmez. İspat, alt kısmı, $f$'nin boyunca arttığı bir vektör alanı boyunca yukarı iter. Aynı alan her kritik noktada iki disk verir ve sonraki bölümler bunları sürekli kullanır.

## Yukarıyı gösteren alanlar

::: definition def:mrse-gradient-like (Gradyan benzeri vektör alanı) {lean="none: Mathlib has no Morse functions"}
$f$, bir $X$ manifoldu üzerinde bir Morse fonksiyonu olsun. $X$ üzerinde şu iki özelliği taşıyan pürüzsüz bir $\xi$ vektör alanına $f$ için bir **gradyan benzeri vektör alanı** (gradient-like vector field) denir.

1. Kritik olmayan her noktada $\xi f > 0$ olur.
2. Her kritik noktada öyle bir @eq:mrse-normal-form Morse haritası vardır ki bu haritada orijinin yakınında $\xi = (-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$ olur.
:::

Özellik 2'deki haritada $f$'nin Öklid metriğine göre gradyanı $2\xi$'dir. Herhangi bir Riemann metriğine göre gradyan da özellik 1'i taşır. Özellik 2 bir kolaylıktır: onun sayesinde bir kritik noktanın yakınındaki akışı kesin olarak biliriz. $\xi$'nin akışı için $\theta_t$ yazarız. Bir kritik noktanın yakınında, ilk $\lambda$ koordinat için $\mathbf{x} \in \mathbb{R}^\lambda$ ve ötekiler için $\mathbf{y} \in \mathbb{R}^{n-\lambda}$ yazarsak şunlar geçerlidir:
$$ \theta_t(\mathbf{x}, \mathbf{y}) = (e^{-t}\mathbf{x}, e^t \mathbf{y}) , \qquad f = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 , \qquad \xi f = 2|\mathbf{x}|^2 + 2|\mathbf{y}|^2 . $$ {#eq:mrse-local-flow}

::: lemma lem:mrse-gradient-like (Gradyan benzeri alanlar vardır) {lean="none: Mathlib has no Morse functions"}
$X$ üzerinde sonlu sayıda kritik noktası olan her $f$ Morse fonksiyonunun gradyan benzeri bir vektör alanı vardır.
:::

::: proof
Her $p_i$ kritik noktasında, tanım kümesi $U_i$ olan bir Morse haritası ve onun içinde $p_i$ çevresinde kapalı bir $B_i$ yuvarı alın. $U_i$'leri ayrık olacak kadar küçük seçin. $U_i$ üzerinde $\xi_i$, özellik 2'deki alan olsun. Kritik olmayan her $q$ noktasının, bütün $B_i$'lerden ayrık olan açık bir $O_q$ komşuluğu ve $O_q$ üzerinde $\xi_q f > 0$ olan bir $\xi_q$ alanı vardır. Bunun için, $f$'nin $q$'daki kısmi türevlerinden birinin $0$ olmadığı bir harita ve doğru işaretle koordinat alanını alın. Bu, sınır noktalarında da işe yarar. $\xi$, bütün $U_i$ ve $O_q$ kümelerine bağlı bir birimin ayrışımını ağırlık olarak alıp bu alanlardan oluşturulan toplam olsun. $B_i$ üzerinde yalnız bir ağırlık $0$'dan farklıdır, dolayısıyla orada $\xi = \xi_i$ olur. Kritik olmayan bir noktada $\xi f$, en az $0$ olan terimlerin toplamıdır ve bu terimlerden biri pozitiftir.
:::

$f$, $\partial X$'in her bileşeni üzerinde sabitse $\xi$ sınıra hiçbir yerde teğet değildir, çünkü orada $\xi f > 0$ olur. Dolayısıyla @cor:mrse-cobordism içindeki fonksiyonlar için alan, $V$ boyunca içeriyi, $V'$ boyunca dışarıyı gösterir.

## Çarpım yapısı

$X$ üzerindeki bir $f$ fonksiyonu için $\{ f \leq a \}$ kümesini $X_a$ ile gösteririz. $a$ bir regüler değerse bu kümeye **alt düzey manifoldu** (sublevel manifold) deriz: $\partial X = \emptyset$ için bu küme, @prop:msrd-sublevel gereğince, sınırı $f^{-1}(a)$ olan bir manifolddur.

::: theorem thm:mrse-regular-interval (Kritik değer yoksa değişim yok) {lean="none: Mathlib has no deformation of sublevel sets by a flow"}
$f \colon X \to \mathbb{R}$ pürüzsüz ve $a < b$ olsun. $W = f^{-1}([a, b])$ kümesinin kompakt olduğunu ve $f$'nin hiçbir kritik noktasını içermediğini varsayalım.

1. $\partial X = \emptyset$ olsun ya da $\partial X \cap W$, $\partial X$'in bileşenlerinin bir birleşimi olsun. İkinci durumda bu bileşenlerin her biri şu iki özellikten birini taşısın: üzerinde $f = a$ ve yakınında $f \geq a$, ya da üzerinde $f = b$ ve yakınında $f \leq b$. O zaman $\Phi(q, a) = q$ ve $f(\Phi(q, t)) = t$ koşullarını sağlayan bir $\Phi \colon f^{-1}(a) \times [a, b] \to W$ difeomorfizması vardır ve $X_a$, $X_b$'nin bir [[deformation-retraction|deformasyon retraktı]]dır.
2. $U$, $W$'nin $U \cap \partial X = \emptyset$ koşulunu sağlayan bir komşuluğu olsun. O zaman $X$'in, $X_a$'yı $X_b$ üzerine örten olarak götüren ve $U$ dışında özdeşlik olan bir difeomorfizması vardır.

$\xi$, $f$ için gradyan benzeri bir alansa $\Phi$'yi, $t \mapsto \Phi(q, t)$ eğrileri $\xi$'nin akış çizgileri boyunca ilerleyecek şekilde seçebiliriz.
:::

::: proof
$\xi$ gradyan benzeri bir alan ya da $W$ üzerinde $\xi f > 0$ olan herhangi bir alan, örneğin bir gradyan olsun. $W$'nin bir komşuluğunda $\xi f > 0$ olur ve orada $\eta = \xi/(\xi f)$ koyarız. O zaman $\eta f = 1$ olur: $\eta$ boyunca $f$'nin değeri $1$ hızıyla artar.

*$\partial X \cap W = \emptyset$ için madde 1.* $W$'nin bir komşuluğunda $\beta = 1$ olan pürüzsüz bir $\beta \colon X \to [0, 1]$ fonksiyonu alın. Desteği kompakt olsun ve $\xi f > 0$ olan komşuluğun içinde ve $X \setminus \partial X$ içinde kalsın. $0$ ile devam ettirilen $\beta\eta$ alanının $X \setminus \partial X$ içinde kompakt desteği vardır. Dolayısıyla bu alan tamdır (@thm:vff-compact-complete). Akışı $\sigma_t$ olsun. Bir eğri $W$ içinde kaldığı sürece $f$'nin değeri $1$ hızıyla artar. Dolayısıyla $q \in f^{-1}(a)$ noktasından çıkan eğri $0 \leq t \leq b - a$ için $W$ içinde kalır ve $p \in W$ noktasından geriye doğru giden eğri $f(p) - a$ süresi sonunda $a$ düzeyine ulaşır. Buna göre
$$ \Phi(q, t) = \sigma_{t-a}(q) , \qquad \Phi^{-1}(p) = \bigl( \sigma_{a - f(p)}(p), f(p) \bigr) $$ {#eq:mrse-phi}
dönüşümleri pürüzsüzdür ve birbirinin tersidir.

*Sınır varken madde 1.* $W$ kümesi, sınırı $f^{-1}(a) \sqcup f^{-1}(b)$ olan kompakt bir manifolddur. $X$'in sınırı üzerindeki bir noktanın yakınında bu, varsayımın kendisidir. Öteki noktaların yakınında ise @prop:msrd-sublevel için verilen akıl yürütmedir. $D$, $W$'nin çiftlenmişi (@def:tubn-double) olsun; bu, $W$'yi sınırı olan bir altmanifold olarak içeren kapalı bir manifolddur. Haritalar ve bir birimin ayrışımı yardımıyla $f|_W$ ve $\eta|_W$'yi $D$ üzerinde pürüzsüz bir fonksiyona ve pürüzsüz bir alana genişletin. Bu alan tamdır. $f^{-1}(a)$'nın bir noktasında $df \neq 0$ ve $W$ üzerinde $f \geq a$ olur. Dolayısıyla bu noktanın yakınında $W$, $D$ içindeki $f \geq a$ kümesidir. $\eta$'nın orada başlayan bir eğrisi için başlangıçta $f' = 1$ olur, dolayısıyla eğri $W$'ye girer. $W$ içinde $f$'nin değeri $1$ hızıyla artar, dolayısıyla eğri $b$ düzeyine ulaşana kadar $W$ içinde kalır. Geriye doğru, $b$ ile $a$ yer değiştirerek aynısı geçerlidir. Böylece @eq:mrse-phi yine difeomorfizmayı verir.

*Retraksiyon.* $p \in X_a$ için $r_s(p) = p$ ve $r_s(\Phi(q, t)) = \Phi(q, (1 - s)t + sa)$ olsun. İki formül $f^{-1}(a)$ üzerinde uyuşur ve $X_a$ ile $W$ kapalıdır. Dolayısıyla $r_s$ süreklidir. $s = 0$ için özdeşliktir, $X_a$'yı sabit bırakır ve $r_1$, $X_b$'yi $X_a$'ya götürür.

*Madde 2.* $\beta$'yı önceki gibi, ama desteği $U$ içinde de kalacak şekilde seçin. $\beta\eta$'nın $\sigma_t$ akışı boyunca $f$'nin değeri $[0, 1]$ içindeki bir hızla artar. Dolayısıyla $\sigma_{b-a}$, $X_a$'yı $X_b$'nin içine götürür. Geriye doğru, $W$'nin bir noktası $a$ düzeyine gelene kadar değerini $1$ hızıyla kaybeder ve ondan sonra $f$ artmaz. Dolayısıyla $\sigma_{a-b}$, $X_b$'yi $X_a$'nın içine götürür. Buna göre $\sigma_{b-a}(X_a) = X_b$ olur.
:::

$W$'nin kompaktlığı gereklidir. $a$ ile $b$ arasındaki bir düzeyden bir $q$ noktasını çıkarın. Hâlâ kritik nokta yoktur, ama $q$'da biten akış çizgisi $b$ düzeyine ulaşmaz. @fig:mrse-flow (a), $W$'yi akış çizgileriyle gösterir.

::: figure fig:mrse-flow {fig=g9-mrse-flow width=0.95}
Simit üzerinde gradyan benzeri bir alanın akış çizgileri. (a) İki eyer noktası arasında, $[a, b]$ içinde hiçbir kritik değer yoktur ve akış çizgileri çarpım yapısını verir. (b) Bir $p$ eyer noktasında bir Morse haritası; burada $a$ düzeyinde biten bir doğru parçası olan inen disk ve $b$ düzeyinde biten çıkan disk ile birlikte.
:::

::: example ex:mrse-cobordism-product (Kritik noktası olmayan bir kobordizm)
$X$ kompakt ve $\partial X = V \sqcup V'$ olsun; @cor:mrse-cobordism içindeki $f$ fonksiyonunun hiç kritik noktası olmadığını varsayalım. O zaman $a = 0$ ve $b = 1$ için $W = X$ olur ve $X$, $V \times [0, 1]$'e difeomorftur. Özel olarak $V \cong V'$ olur. Dolayısıyla bir manifoldun bir çarpım olduğunu göstermek için bir fonksiyonun kritik noktalarını yok etmek yeter. Bölüm 9 bunu yapar.
:::

## Bir kritik noktanın iki diski

::: definition def:mrse-discs (İnen ve çıkan disk) {lean="none: Mathlib has no Morse functions"}
$f$, $X$ üzerinde gradyan benzeri bir $\xi$ alanı olan bir Morse fonksiyonu ve $p$, değeri $c$ olan bir kritik nokta olsun. $a < c < b$ sayıları şöyle olsun: $f^{-1}([a, b])$ kompakttır, $\partial X$ ile kesişmez ya da onunla yalnızca @thm:mrse-regular-interval teoreminin 1. maddesindeki gibi kesişir ve yalnızca $c$ düzeyinde kritik noktalar içerir.

- $D_-(p)$ ile gösterilen, $a$ düzeyine kadar **inen disk** (descending disc), $p$'den ve $t \to \infty$ iken $\theta_t(q) \to p$ olan bütün $q \in f^{-1}([a, c])$ noktalarından oluşan kümedir.
- $D_+(p)$ ile gösterilen, $b$ düzeyine kadar **çıkan disk** (ascending disc), $p$'den ve $t \to -\infty$ iken $\theta_t(q) \to p$ olan bütün $q \in f^{-1}([c, b])$ noktalarından oluşan kümedir.
:::

::: proposition prop:mrse-discs (Diskler gerçekten disktir) {lean="none: Mathlib has no Morse functions"}
$p$'nin indeksi $\lambda$ ve $n = \dim X$ olsun.

1. $D_-(p)$, merkezi $p$'ye ve $S^{\lambda-1}$'i $f^{-1}(a)$ içinde gömülü bir $S_-(p)$ küresine götüren pürüzsüz bir $D^\lambda \to X$ gömmesinin görüntüsüdür. Yalnızca $S_-(p)$'nin noktaları $a$ düzeyindedir. Aynı şekilde $D_+(p)$, $n - \lambda$ boyutlu gömülü bir disktir ve sınır küresi $S_+(p)$, $f^{-1}(b)$ içindedir.
2. İki disk yalnızca $p$'de kesişir ve orada transversaldir. Hessiyen, $T_pD_-(p)$ üzerinde negatif tanımlı, $T_pD_+(p)$ üzerinde pozitif tanımlıdır.
3. $c$ düzeyindeki farklı kritik noktalara ait aynı türden diskler ayrıktır.
:::

::: proof
$p$'de @eq:mrse-local-flow içindeki gibi bir Morse haritası ve bu harita $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$ yuvarını içerecek ve $c - \varepsilon > a$ olacak şekilde bir $\varepsilon > 0$ alın. $t \to \infty$ iken $p$'ye yaklaşan bir akış çizgisi, belli bir andan sonra bu yuvarın içindedir. @eq:mrse-local-flow gereğince orada $\mathbf{y} = \mathbf{0}$ olur. Dolayısıyla $f \geq c - \varepsilon$ için inen disk $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$ kümesidir ve diskin bütün öteki noktaları $|\mathbf{x}|^2 = \varepsilon$ küresinden geçen akış çizgileri üzerindedir.

Şimdi bu çizgileri aşağı doğru izleyin. Bir $u \in \mathbb{R}^\lambda$ birim vektörü ve $0 < s \leq \sqrt{c - a}$ için $\Psi(su)$, $(\sqrt{\varepsilon}\, u, \mathbf{0})$ noktasından geçen akış çizgisi üzerindeki, değeri $c - s^2$ olan nokta olsun; ayrıca $\Psi(\mathbf{0}) = p$ olsun. $s^2 \leq \varepsilon$ için bu, haritanın $(su, \mathbf{0})$ noktasıdır, dolayısıyla $\Psi$ merkezin yakınında pürüzsüz bir gömmedir. $s^2 > \varepsilon/2$ için $\Psi(su) = \Phi\bigl(\Sigma(u), c - s^2\bigr)$ olur; burada $\Phi$, $a$'dan $c - \varepsilon/2$'ye kadar olan düzeyler için, $\xi$'nin akış çizgileri boyunca, @thm:mrse-regular-interval ile verilen difeomorfizmadır. Burada $\Sigma(u) \in f^{-1}(a)$, $(\sqrt{\varepsilon}\, u, \mathbf{0})$ noktasının altındaki noktadır. $\Sigma$ dönüşümü kürenin bir gömmesidir, çünkü akış çizgileri boyunca bir düzeyden daha alttaki bir düzeye gitmek bir difeomorfizmadır. Dolayısıyla $\Psi$, kompakt bir diskin birebir bir daldırmasıdır, buna göre bir gömmedir. Görüntüsü $D_-(p)$'dir. $D_+(p)$ için $f$ yerine $-f$ ve $\xi$ yerine $-\xi$ koyun.

$D_-(p)$ üzerinde $f \leq c$ ve $D_+(p)$ üzerinde $f \geq c$ olur; her birinde eşitlik yalnızca $p$'dedir. Dolayısıyla madde 2 haritadan okunabilir: $p$'deki teğet uzaylar $\mathbf{y} = \mathbf{0}$ ve $\mathbf{x} = \mathbf{0}$ uzaylarıdır. Bir akış çizgisinin $t \to \infty$ için en çok bir limiti vardır ve bu, madde 3'ü verir.
:::

İndeksi $0$ olan bir kritik nokta için inen disk $p$ noktasıdır ve $S_-(p)$ boştur. İndeks $n$ ise inen disk $p$'nin bir komşuluğudur. @fig:mrse-flow (b), $n = 2$, $\lambda = 1$ durumunu gösterir. Bölüm 7 inen diski kalınlaştırır, Bölüm 9 ise $S_-(p)$'yi, başka bir kritik noktanın çıkan küresiyle bir noktada kesişene kadar düzeyin içinde hareket ettirir.

## İki kritik nokta

::: theorem thm:mrse-reeb (Reeb küre teoremi) {lean="none: Mathlib has no Morse functions"}
$M$, tam olarak iki kritik noktası olan bir Morse fonksiyonu bulunan, $n$ boyutlu kapalı bir manifold olsun. O zaman $M$, $S^n$'ye homeomorftur.
:::

Bu teoreme **Reeb küre teoremi** (Reeb's sphere theorem) denir.

::: proof
$n = 0$ için $M$ manifoldu iki noktadan oluşur, $S^0$ da öyledir. $n \geq 1$ olsun. O zaman $f$ sabit değildir, dolayısıyla kritik noktalar bir $p$ minimumu ve bir $q$ maksimumudur; $f(p) = a$ ve $f(q) = b$ olsun. İndeksleri $0$ ve $n$'dir.

$p$'deki bir Morse haritasında $f = a + |\mathbf{y}|^2$ olur. Haritanın tanım kümesinin tümleyeni kompakttır ve üzerinde $f > a$ olur. Dolayısıyla küçük $\varepsilon > 0$ için $M_{a+\varepsilon}$ kümesi haritanın içindedir ve $|\mathbf{y}|^2 \leq \varepsilon$ diskidir. Aynı şekilde $\{ f \geq b - \varepsilon \}$ bir $D_2$ diskidir. @thm:mrse-regular-interval gereğince $D_1 = M_{b-\varepsilon}$ kümesi $M_{a+\varepsilon}$'a difeomorftur, dolayısıyla o da bir disktir. Buna göre $M = D_1 \cup D_2$ olur ve iki diskin (@fig:mrse-reeb) kesişimi tam olarak ortak sınırları $f^{-1}(b - \varepsilon)$'dur.

$g_1 \colon D_1 \to D^n$ ve $g_2 \colon D_2 \to D^n$ difeomorfizmalar olsun. $S^{n-1}$ üzerindeki $h = g_1 \circ g_2^{-1}$ dönüşümü, $S^{n-1}$'in bir difeomorfizmasıdır. Onu koniye genişletin: $u \in S^{n-1}$ ve $0 \leq t \leq 1$ için $H(tu) = t\,h(u)$ olsun. Bu, $D^n$'nin bir homeomorfizmasıdır. O zaman $D_1$ üzerinde $g_1$ ile $D_2$ üzerinde $H \circ g_2$, $D_1 \cap D_2$ üzerinde uyuşur. Birinci diski $S^n$'nin alt yarısı, ikincisini üst yarısı olarak görürüz. Dolayısıyla iki dönüşüm birlikte, kompakt $M$ uzayından $S^n$ üzerine sürekli, birebir örten bir dönüşümdür ve buna göre bir homeomorfizmadır.
:::

::: figure fig:mrse-reeb {fig=g9-mrse-reeb width=0.9}
@thm:mrse-reeb teoreminin ispatı. (a) Sınırları arasında bir $h$ difeomorfizması bulunan iki disk. (b) $h$'nin diske $H(tu) = t\,h(u)$ genişlemesi. Yarıçapların görüntüleri düzdür ve ızgaranın görüntüsünün genel olarak merkezde bir köşesi vardır.
:::

$H$ dönüşümü merkezin dışında pürüzsüzdür. Merkezde yalnızca $h$ bir doğrusal dönüşümün kısıtlaması ise türevi vardır. Dolayısıyla teorem “difeomorf” değil “homeomorf” der ve bu, ispatın bir eksiği değildir. Kısım 10.3'te, $S^7$'ye difeomorf olmayan $7$ boyutlu manifoldlar üzerinde iki kritik noktalı fonksiyonlar vardır. İki kritik noktanın yozlaşmış olmasına izin verilirse teorem doğru kalır, ama o zaman Morse lemması $M_{a+\varepsilon}$'un bir disk olduğunu göstermez ve ispat daha zordur [@milnor1963, Kısım 4].

::: check chk:mrse-regular
1. $f(x, y) = x^2 - y^2$ fonksiyonuna hangi gradyan benzeri alan karşılık gelir? $f$'nin gradyanı @def:mrse-gradient-like anlamında gradyan benzeri midir?
2. $M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ ve $f(x, y) = x$ olsun. $M_{-1}$ ile $M_1$ difeomorf mudur? @thm:mrse-regular-interval teoreminin gerektirdiği hangi koşul burada sağlanmaz?
3. Dik duran simidin dört kritik noktasının, bir sonraki daha alçak kritik düzeye kadar inen diskleri nelerdir?
:::
