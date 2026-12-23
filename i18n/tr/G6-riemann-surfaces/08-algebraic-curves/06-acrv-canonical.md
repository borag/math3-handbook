---
title: "Kanonik eğriler ve düzlem eğrileri"
source: content/G6-riemann-surfaces/08-algebraic-curves/06-acrv-canonical.md
source_hash: "ea5f490f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buraya kadarki gömmeler bir bölene bağlıdır. Cinsi $g \geq 2$ olan bir yüzeyin holomorf diferansiyelleri, hiçbir seçim yapmadan, projektif uzaya giden bir dönüşüm verir.

## Kanonik dönüşüm

::: definition def:acrv-canonical-map (Kanonik dönüşüm) {lean="none: the definition needs that the canonical system has no base points, which rests on the Riemann-Roch theorem, and maps to projective space, and Mathlib has neither"}
$X$, cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyi ve $\omega_1, \dots, \omega_g$, $\Omega(X)$'in bir tabanı olsun. $X$ için **Riemann yüzeyinin kanonik dönüşümü** (canonical map of a Riemann surface)
$$ \varphi_K \colon X \to \mathbb{P}^{g - 1} , \qquad \varphi_K(p) = (\omega_1(p) : \dots : \omega_g(p)) , $$ {#eq:acrv-canonical-map}
holomorf dönüşümüdür; burada $p$ yakınındaki bir $z$ haritasında $\omega_j = F_j \, dz$ diferansiyelinin yerine $F_j$ konur. $\varphi_K$ bir gömmeyse görüntüsüne *kanonik eğri* denir.
:::

Başka bir harita bütün $F_j$'leri aynı çarpanla çarpar ve @prop:rroc-canonical gereğince $F_j$'lerin ortak sıfırı yoktur. Sıfırdan farklı bir $\omega \in \Omega(X)$ için $K = \operatorname{div} \omega$ olsun. O zaman $f \mapsto f \omega$, $L(K)$'den $\Omega(X)$'e bir izomorfizmadır, dolayısıyla $\varphi_K$, Kısım 5.6'daki anlamda $|K|$ sisteminin dönüşümüdür. Sistem taban noktasızdır. Başka bir taban $\varphi_K$'yi bir doğrusal dönüşümle değiştirir.

::: theorem thm:acrv-canonical (Kanonik dönüşüm) {lean="none: the proof uses the canonical map and the Riemann-Roch theorem, which Mathlib does not have"}
$X$, cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyi olsun. Kanonik dönüşüm ancak ve ancak $X$ hipereliptik değilse bir gömmedir.
:::

::: proof
$|K|$ taban noktasız olduğundan $\varphi_K$, ancak ve ancak bütün $p, q \in X$ için $l(K - p - q) = g - 2$ ise bir gömmedir (@prop:acrv-separate). @thm:rroc-riemann-roch gereğince $l(p + q) - l(K - p - q) = 3 - g$'dir. Demek ki koşul, bütün $p, q$ için $l(p + q) = 1$ olduğunu söyler. Koşul bozulursa $L(p + q)$'da sabit olmayan bir $f$ fonksiyonu vardır. Derecesi $1$ ya da $2$'dir ve $g \neq 0$ olduğundan @cor:brc-simple-pole gereğince $1$ değildir. Demek ki $X$ hipereliptiktir. Tersine, $f$'nin derecesi $2$ ve kutupları $p, q$ ise $1, f \in L(p + q)$ ve $l(p + q) \geq 2$'dir.
:::

::: proposition prop:acrv-hyperelliptic-canonical (Hipereliptik durum) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
$X$, cinsi $g \geq 2$ olan hipereliptik bir yüzey ve $f$, $X$ üzerinde derecesi $2$ olan bir fonksiyon olsun. $\Omega(X)$'in uygun bir tabanında
$$ \varphi_K = (1 : f : f^2 : \dots : f^{g - 1}) . $$ {#eq:acrv-hyperelliptic-canonical}
olur. Demek ki $\varphi_K$, $f$ ve ardından $\mathbb{P}^1$'in, derecesi $g - 1$ olan rasyonel normal eğri olarak gömülmesidir. $X$ üzerinde derecesi $2$ olan öteki her fonksiyon, $ae - bc \neq 0$ ile, $(af + b)/(cf + e)$'dir.
:::

::: proof
$E$, $f$'nin kutuplarının, derecesi $2$ olan böleni olsun. $1, f, \dots, f^{g - 1}$ fonksiyonları $L((g - 1) E)$'dedir ve bağımsızdır, dolayısıyla $l((g - 1) E) \geq g$'dir. @thm:rroc-riemann-roch gereğince $l(K - (g - 1) E) = l((g - 1) E) - 2(g - 1) - 1 + g \geq 1$'dir. $K - (g - 1) E$ böleninin derecesi $0$'dır ve onun $L$ uzayındaki sıfırdan farklı bir fonksiyon, onun derecesi $0$ olan efektif bir bölene denk olduğunu gösterir. Demek ki $K \sim (g - 1) E$ ve $l((g - 1) E) = l(K) = g$'dir. $g$ fonksiyon $L((g - 1) E)$'nin bir tabanıdır. Bir $u$ fonksiyonu için $L(D') = u L(D)$ olduğundan, denk bölenlerin dönüşümleri, bir doğrusal dönüşüm farkıyla, aynıdır. Bu, @eq:acrv-hyperelliptic-canonical eşitliğini verir ve ikinci iddia @ex:divl-rational-normal-curve örneğidir.

$f'$, derecesi $2$ olan başka bir fonksiyon olsun. $f$'nin ve $f'$'nin liflerinin ikisi de $\varphi_K$'nin lifleridir, dolayısıyla $\mathbb{P}^1$'in birebir ve örten bir $m$ dönüşümüyle $f' = m \circ f$'dir. $\mathbb{P}^1$'in, $f$'nin dal noktası olmayan bir noktasının yakınında $m$, $f'$ ile $f$'nin bir yerel tersinin bileşkesidir, dolayısıyla holomorftur. $f$ ve $f'$ açık ve sürekli olduğundan $m$ bir homeomorfizmadır. Demek ki geriye kalan tekillikleri kaldırılabilirdir ve $m$, $\mathbb{P}^1$'in bir otomorfizmasıdır (@thm:rsurf-automorphisms).
:::

$g = 2$ için hedef $\mathbb{P}^1$'dir ve $\varphi_K$, derecesi $2$ olan bir fonksiyondur. Demek ki, @prop:rroc-genus-two içindeki gibi, cinsi $2$ olan her yüzey hipereliptiktir. $y^2 = h(x)$ için taban, $0 \leq j \leq g - 1$ olan $x^j \, dx/y$'dir (@prop:sdf-hyperelliptic-differentials). $g = 3$ için görüntü, iki kez örtülen bir koniktir (@fig:acrv-canonical-hyperelliptic).

::: figure fig:acrv-canonical-hyperelliptic {fig=g6-acrv-canonical-hyperelliptic width=0.8}
Cinsi $3$ olan $y^2 = - (x^2 - 1)(x^2 - 4)(x^2 - 9)(x^2 - 16)$'nın kanonik dönüşümü, gerçek noktalar için çizilmiştir. Yukarıda, dört ovaliyle gerçek eğri; $y$ ekseni sıkıştırılmıştır. Aşağıda, bir konik olan $(1 : x : x^2)$ görüntüsü. $x$ değeri aynı olan iki nokta koniğin tek bir noktasına gider. Kalın yaylar ovallerin görüntüleridir.
:::

::: proposition prop:acrv-genus-three (Cins 3) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
$X$, cinsi $3$ olan ve hipereliptik olmayan kompakt bir Riemann yüzeyi olsun. Kanonik dönüşümü, derecesi $4$ olan pürüzsüz bir projektif düzlem eğrisi üzerine biholomorf bir dönüşümdür.
:::

::: proof
@thm:acrv-canonical gereğince $\varphi_K \colon X \to \mathbb{P}^2$ bir gömmedir. $L_0, L_1$, $\varphi_K(X)$ üzerinde ortak sıfırı olmayan doğrusal formlar olsun. @thm:divl-linear-system-map teoreminin 3. maddesi gereğince bunlar, $D_j = \operatorname{div} f_j + K$ efektif bölenlerinin ortak noktası olmayacak biçimdeki $f_0, f_1 \in L(K)$'den gelir. Demek ki $D_0$, $L_1/L_0 = f_1/f_0$'ın kutuplarının bölenidir ve bu fonksiyonun derecesi $\deg K = 4$'tür. İddia @lem:acrv-plane-image lemmasıdır.
:::

## Pürüzsüz düzlem eğrileri

Bölüm 2, pürüzsüz bir düzlem eğrisinin cinsini dal noktalarını sayarak buldu. Kanonik bölen ikinci bir bakış verir. $C$, homojen koordinatları $(x : y : z)$ olan, derecesi $d$ olan pürüzsüz bir $F = 0$ projektif düzlem eğrisi olsun. $L = 0$, $L$, $C$'nin tamamı üzerinde $0$ olmamak üzere, bir doğru olsun. Bunun $C$ üzerindeki $H$ böleninin her noktadaki değeri $L/L'$'nin sıfırının mertebesidir; burada $L'$, orada $0$ olmayan bir doğrusal formdur.

::: proposition prop:acrv-plane-genus (Bir düzlem eğrisinin kanonik böleni) {lean="none: the proof uses the differentials on a plane curve and the normalization of a plane curve, which Mathlib does not have"}
$C$, derecesi $d$ olan pürüzsüz bir projektif düzlem eğrisi ve $H$ bir doğrunun böleni olsun. O zaman $\deg H = d$'dir ve $(d - 3) H$ bir kanonik bölendir. Demek ki $C$'nin $g$ cinsi $2g - 2 = d(d - 3)$'ü sağlar, yani
$$ g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:acrv-plane-genus}
:::

::: proof
İki doğrunun bölenlerinin farkı $L_1/L_2$'nin bölenidir, dolayısıyla herhangi bir doğru alabiliriz. Koordinatları $(0 : 1 : 0) \notin C$ olacak biçimde seçin ve $H$, $z = 0$'ın böleni olsun. O zaman $f(x, y) = F(x, y, 1)$'in $y$'ye göre derecesi $d$'dir ve başkatsayısı sabittir. $C$ üzerinde $x$ fonksiyonunun derecesi $d$'dir. $z = 0$ olan yerde $x \neq 0$'dır, dolayısıyla $H$, $x$'in kutuplarının bölenidir ve $\deg H = d$'dir. $\omega = dx/f_y$ olsun. Genel bir $x$'in üzerindeki $d$ tane $y$ değeri birbirinden farklı olduğundan $f_y$ fonksiyonu $C$'nin tamamı üzerinde $0$ değildir. Demek ki $\omega$ tanımlıdır ve $0$ değildir.

*$z \neq 0$ olan noktalar.* $f_x \, dx + f_y \, dy = 0$'dan $\omega = - dy/f_x$'i de elde ederiz. $f_y \neq 0$ olan yerde $x$ bir haritadır. $f_x \neq 0$ olan yerde $y$ bir haritadır. Demek ki $\omega$'nın burada sıfırı ve kutbu yoktur.

*$z = 0$ olan noktalar.* Burada $x \neq 0$'dır ve $u = 1/x$, $v = y/x$ ile $\hat{f}(u, v) = F(1, v, u)$'yu kullanırız. $f(x, y) = x^d \hat{f}(u, v)$'den $f_y = x^{d - 1} \hat{f}_v$ elde ederiz ve $dx = - du/u^2$'dir. Demek ki $\omega = - u^{d - 3} \, du/\hat{f}_v$'dir. Önceki gibi $du/\hat{f}_v$'nin sıfırı ve kutbu yoktur. $u = z/x$ fonksiyonunun böyle her $p$ noktasındaki mertebesi $H(p)$'dir. Demek ki $\operatorname{div} \omega = (d - 3) H$'dir. @thm:sdf-degree gereğince derecesi $2g - 2$'dir.
:::

Bu, **düzlem eğrileri için cins formülü**dür (genus formula for plane curves). $d = 1, 2, 3, 4, 5, 6$ için değerler $0, 0, 1, 3, 6, 10$'dur.

::: proposition prop:acrv-not-plane (Cins 2 düzlemsel değildir) {lean="none: the proof uses the genus of a smooth plane curve, which Mathlib does not have"}
Cinsi $2$ olan hiçbir kompakt Riemann yüzeyi pürüzsüz bir projektif düzlem eğrisine biholomorf değildir.
:::

::: proof
$d = 1$ için cins $0$'dır. $d \geq 2$ için $(d - 1)(d - 2)/2$ sayısı $d$ ile artar ve $d = 3$'teki $1$'den $d = 4$'teki $3$'e atlar.
:::

$d = 4$ için $H$ böleni kanoniktir. $C$ hiçbir doğruda bulunmadığından $L(H)$'deki $x, y, 1$ fonksiyonları bağımsızdır ve $l(H) = 3$'tür. Demek ki $C \to \mathbb{P}^2$ içermesi, uygun bir tabanda, kanonik dönüşümdür: her pürüzsüz düzlem kuartiği kendisinin kanonik eğrisidir. @thm:acrv-canonical gereğince hipereliptik değildir. Demek ki cinsi $3$ olan ve hipereliptik olmayan yüzeyler pürüzsüz düzlem kuartikleridir.

::: example ex:acrv-klein-canonical (Klein kuartiğinin diferansiyelleri)
$f = x^3 y + y^3 + x$ için holomorf diferansiyeller $\deg P \leq 1$ olan $P \, dx/f_y$'lerdir (@prop:rroc-plane-differentials). $f_y = x^3 + 3 y^2$ ile $\omega_1 = x \, dx/f_y$, $\omega_2 = y \, dx/f_y$, $\omega_3 = dx/f_y$ tabanı $\varphi_K = (x : y : 1)$ verir. Demek ki homojen koordinatlar, ortak bir çarpan farkıyla, üç diferansiyeldir. $x = 0$ doğrusu eğriyle $y^3 z = 0$ olan yerde karşılaşır. $(0 : 0 : 1)$ yakınında $x = - y^3 + \cdots$'tür ve $(0 : 1 : 0)$ yakınında $x$ koordinatı bir haritadır. Demek ki $\operatorname{div} \omega_1 = 3 (0 : 0 : 1) + (0 : 1 : 0)$'dır ve derecesi $4 = 2g - 2$'dir. Yüzeyin bir otomorfizması $\Omega(X)$ üzerinde tersinir bir doğrusal dönüşümle etki eder. Demek ki Klein kuartiğinin her otomorfizması $\mathbb{P}^2$'nin bir doğrusal dönüşümünün kısıtlamasıdır.
:::

## Tekil noktaları olan düzlem eğrileri

$F$, $x, y, z$ değişkenli, derecesi $d$ olan indirgenemez homojen bir polinom ve $C$, onun $\mathbb{P}^2$'deki sıfır kümesi olsun. $C$'nin bir noktası, orada $\nabla F = 0$ ise tekildir. $f(x, y) = F(x, y, 1)$'in $y$'ye göre derecesinin pozitif olduğunu varsayıyoruz; bu, doğrusal bir koordinat değişikliğinden sonra geçerlidir. $X$, $f$'nin @thm:brc-algebraic-function teoreminin verdiği kompakt yüzeyi olsun ve $\nu = (x : y : 1) \colon X \to \mathbb{P}^2$ olsun. $X$ ve $\nu$ ikilisine $C$'nin *normalleştirmesi* denir.

::: lemma lem:acrv-normalization (Normalleştirme) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
$\nu$'nün görüntüsü $C$'dir ve $\nu$, sonlu bir küme dışında birebirdir. Tekil olmayan bir $q \in C$ noktasının üzerinde $X$'in tek bir noktası vardır ve $\nu$, onun bir komşuluğunu $q$'nun $C$'deki bir komşuluğu üzerine biholomorf olarak gönderir.
:::

::: proof
$X$ üzerinde $F(x, y, 1) = 0$'dır, dolayısıyla $\nu(X) \subseteq C$'dir. $G$, $\nu(X)$ üzerinde sıfır olan homojen bir polinom olsun. @thm:acrv-primitive gereğince $f$, $G(x, y, 1)$'i böler. $z$, $F$'yi bölmediğinden $F$, $G$'yi böler. Demek ki $G$, $C$ üzerinde sıfırdır. @thm:acrv-algebraic teoreminin 1. maddesi gereğince $C \subseteq \nu(X)$'tir. $X$'in sonlu sayıda noktası dışında bir nokta, $(x, y)$ değerleriyle belirlenir.

Tekil olmayan bir $q$ noktasının yakınında $C$, afin bir haritada uygulanan @thm:rsurf-affine-curve gereğince, bir Riemann yüzeyidir. $q$'nun üzerindeki bir $p$ noktasının yakınında $\nu$ dönüşümü onun içine holomorftur ve sabit değildir, dolayısıyla görüntüsü $q$'nun bir komşuluğunu içerir. $q$'nun üzerinde iki nokta olsaydı ya da $\nu$'nün $p$'deki katlılığı en az $2$ olsaydı, $C$'nin sonsuz çoklukta noktasının iki ters görüntüsü olurdu.
:::

$\mathcal{M}(X)$ cismini koordinatların oranları üretir, dolayısıyla başka koordinatlar @thm:acrv-equivalence gereğince biholomorf bir yüzey verir. Bir $y^2 = h(x)$ eğrisinin kapanışı, tekil noktaların cinsi $(d - 1)(d - 2)/2$'nin altına düşürebileceğini gösterir. Kaybı ölçmek için, tekil bir noktanın yakınındaki iki fonksiyon halkasını karşılaştırırız.

::: definition def:acrv-delta (Bir noktanın δ sayısı) {lean="none: the definition counts the points of the normalization over a singular point, and Mathlib has no normalization of a plane curve as a Riemann surface"}
$q \in C$ olsun, $p_1, \dots, p_r$, $X$'in $q$'nun üzerindeki noktaları olsun ve $a, b$, $\mathbb{P}^2$'nin $q$ merkezli afin koordinatları olsun. $\tilde{\mathcal{O}}$, $h_i$'nin $X$ üzerindeki holomorf bir fonksiyonun $p_i$'deki bir filizi olduğu $(h_1, \dots, h_r)$ $r$-lilerinin halkası olsun. $\mathcal{O} \subseteq \tilde{\mathcal{O}}$, iki değişkenli bütün yakınsak $H$ kuvvet serileri için, $H(a, b) \circ \nu$'nün $p_i$'lerdeki filizlerinin oluşturduğu $r$-lilerin alt halkası olsun. O zaman
$$ \delta_q = \dim_{\mathbb{C}} \tilde{\mathcal{O}}/\mathcal{O} . $$ {#eq:acrv-delta}
:::

Tekil olmayan bir noktada $a$ ya da $b$, biricik $p_1$ noktasında bir haritadır, dolayısıyla $\delta_q = 0$'dır. *Düğüm*, üzerinde $X$'in iki noktası $p_1, p_2$ bulunan, $\nu$'nün ikisinde de bir daldırma olduğu ve iki teğet doğrunun farklı olduğu bir $q$ noktasıdır.

::: proposition prop:acrv-nodes (Düğümler) {lean="none: the proof uses the number delta of a point and the genus of a plane curve, which Mathlib does not have"}
Bir düğüm için $\delta_q = 1$'dir. $C$'nin bütün tekil noktaları düğümse ve bunlar $k$ taneyse $X$'in cinsi $(d - 1)(d - 2)/2 - k$'dir.
:::

::: proof
*$\delta$ sayısı.* $a, b$'yi, $p_1$'deki teğet doğru $b = 0$, $p_2$'deki teğet doğru $a = 0$ olacak biçimde seçin. $p_1$ yakınındaki görüntü, $\beta'(0) = 0$ olan bir $b = \beta(a)$ grafiğidir, $p_2$ yakınında ise $\alpha'(0) = 0$ olan $a = \alpha(b)$'dir. Ters fonksiyon teoremi gereğince $a_1 = a - \alpha(b)$ ve $b_1 = b - \beta(a)$, $\mathbb{C}^2$'nin $0$ yakınındaki holomorf koordinatlarıdır. $a, b$ değişkenli kuvvet serileri, $a_1, b_1$ değişkenli kuvvet serileridir. $p_1$ yakınında $b_1 = 0$'dır ve $a_1$ bir haritadır. $p_2$ yakınında $a_1 = 0$'dır ve $b_1$ bir haritadır. Demek ki $h_1(p_1) = h_2(p_2) = c$ olan bir $(h_1, h_2)$ ikilisi, $H = h_1(a_1) + h_2(b_1) - c$'nin ikilisidir. $\mathcal{O}$'daki her ikilinin $p_1$ ve $p_2$'deki değerleri eşittir. Demek ki $\mathcal{O}$ tek bir doğrusal koşulla verilir ve $\delta_q = 1$'dir.

*Cins.* Koordinatları, $(0 : 1 : 0) \notin C$ olacak, $z = 0$ üzerinde düğüm bulunmayacak ve bir düğümdeki hiçbir dalın teğet doğrusu $(0 : 1 : 0)$'dan geçmeyecek biçimde seçin. $X$ üzerinde $\omega = dx/f_y$ olsun. @lem:acrv-normalization gereğince @prop:acrv-plane-genus önermesinin ispatı, $X$'in düğümlerin üzerinde bulunmayan noktalarında geçerlidir. $X$ üzerinde $x$ fonksiyonunun derecesi $d$'dir, dolayısıyla bu noktalar $\operatorname{div} \omega$'nın derecesine $d(d - 3)$ katkı yapar. $p_1, p_2$, $(x_0, y_0)$ düğümünün üzerinde olsun. Orada $x$ ikisinde de bir haritadır ve onların yakınında, $y_1'(x_0) \neq y_2'(x_0)$ ile, $y = y_1(x)$ ve $y = y_2(x)$'tir. $x_0$ yakınındaki $t$ için $p_1(t), \dots, p_d(t)$, $t$'nin üzerindeki noktalar olsun. O zaman bir $A \neq 0$ sabitiyle
$$ f(t, T) = A \prod_{i = 1}^d (T - y(p_i(t))) $$ {#eq:acrv-node-product}
olur; bu, genel $t$ için $X$'in tanımı gereğince, bütün $t$'ler için süreklilik gereğidir. Demek ki $T = y_1(t)$'de $f_y = A (y_1(t) - y_2(t)) \prod_{i \geq 3} (y_1(t) - y(p_i(t)))$'dir. Birinci çarpanın $x_0$'da basit bir sıfırı vardır. Düğümün üzerinde yalnızca $p_1$ ve $p_2$ bulunduğundan ötekiler orada $0$ değildir. Demek ki $\omega$'nın $p_1$'de ve aynı biçimde $p_2$'de basit bir kutbu vardır. Buradan $2g - 2 = d(d - 3) - 2k$ çıkar.
:::

Örneğin @fig:acrv-projection içindeki $y^2 = x^3 + x^2$ kübiğinin tek bir düğümü vardır ve normalleştirmesi, cinsi $1 - 1 = 0$ olan $\mathbb{P}^1$'dir.

Derecesi $d$ olan her indirgenemez $C$ düzlem eğrisi için $\delta_q$ sayıları sonludur ve
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_{q} \delta_q , $$ {#eq:acrv-delta-genus}
olur; burada toplam tekil noktalar üzerindendir. Bu genel formülü ispatsız ifade ediyoruz; ona çoğu kez Noether formülü denir [@kirwan1992]. @alg:acrv-genus onu kullanır. Bir sonraki örnekte $\delta$ hesaplanır ve cins bilinir, dolayısıyla formül sınanabilir.

::: proposition prop:acrv-hyperelliptic-closure (Cinsi 2 olan bir yüzeyin kapanışı)
$y^2 = x^5 - 1$ eğrisinin $C$: $y^2 z^3 = x^5 - z^5$ projektif kapanışının tek bir tekil noktası vardır: $q = (0 : 1 : 0)$. Onun üzerinde $X$'in tek bir noktası vardır ve $\delta_q = 4$'tür.
:::

::: proof
$F = y^2 z^3 - x^5 + z^5$ olsun. O zaman $F_x = -5 x^4$, $F_y = 2 y z^3$ ve $F_z = 3 y^2 z^2 + 5 z^4$'tür. Bir ortak sıfırda $x = 0$'dır. $z \neq 0$ ise $y = 0$ ve $F_z = 5 z^4 \neq 0$'dır. Demek ki $z = 0$'dır ve nokta, $C$ üzerinde bulunan $q$'dur. $X$ normalleştirmesi $y^2 = x^5 - 1$'in yüzeyidir ve $q$'nun üzerinde yalnızca $\infty$ vardır.

$q$'daki afin koordinatlar $a = x/y$ ve $b = z/y = 1/y$'dir. $\infty$'daki mertebeleri $-2 + 5 = 3$ ve $5$'tir. $a^i b^j$ tek terimlisinin mertebesi $3i + 5j$'dir. Bu mertebeler
$$ 0, \ 3, \ 5, \ 6, \ 8, \ 9, \ 10, \ 11, \dots , $$ {#eq:acrv-semigroup}
yani $1, 2, 4, 7$ dışındaki bütün $m \geq 0$ tam sayılarıdır. $\tilde{\mathcal{O}}_8$, $\infty$'da mertebesi en az $8$ olan filizlerin uzayı olsun.

*$\tilde{\mathcal{O}}_8 \subseteq \mathcal{O}$.* $s$, $\infty$'da $s^3 = a$ olan bir harita olsun. $s$ değişkenli bir kuvvet serisinin üslerini $3$ modülündeki kalanlarına göre ayırınca, $\tilde{\mathcal{O}}_8$'deki her filizin, yakınsak $A_i$ kuvvet serileriyle, $A_1(a) s^8 + A_2(a) s^9 + A_3(a) s^{10}$ olduğunu görürüz. $\mathcal{O}$'daki $e_1 = ab$, $e_2 = a^3$, $e_3 = b^2$ filizlerinin mertebeleri $8, 9, 10$'dur. Onları bu biçimde yazın. Dokuz katsayının matrisi $a = 0$'da üçgenseldir ve köşegeni sıfırdan farklıdır. Demek ki elemanları $a$ değişkenli yakınsak kuvvet serileri olan bir tersi vardır. Buradan $s^8, s^9, s^{10}$'un, böyle katsayılarla, $e_1, e_2, e_3$'ün bileşimleri olduğu ve $\mathcal{O}$'da bulunduğu çıkar.

*Boyut.* $\tilde{\mathcal{O}}/\tilde{\mathcal{O}}_8$ uzayının boyutu $8$'dir. $\mathcal{O}$'nun bu uzaydaki görüntüsünü, mertebesi $8$'den küçük olan tek terimliler, yani $1, a, b, a^2$ gerer. $0, 3, 5, 6$ mertebeleri birbirinden farklıdır, dolayısıyla bunlar bağımsızdır. Demek ki $\delta_q = 8 - 4 = 4$'tür.
:::

::: lean prop:acrv-hyperelliptic-closure
:::

Derece $5$'tir ve @eq:acrv-delta-genus, $X$'in bilinen cinsi olan $6 - 4 = 2$'yi verir. Burada $\delta$, @eq:acrv-semigroup içindeki $1, 2, 4, 7$ *boşluklarının* sayısıdır. $q$ yakınındaki denklem $b^3 = a^5 - b^5$'tir ve $b^3 = a^5$ sivri noktasının $\delta$'sı aynıdır (@exr:acrv-cusp).

::: algorithm alg:acrv-genus (Bir düzlem eğrisinin cinsi)
Girdi: indirgenemez bir $C$ düzlem eğrisinin $d \geq 1$ derecesi ve tekil noktalarının $\delta_q$ sayıları.

Çıktı: $C$'nin normalleştirmesinin cinsi ya da bir hata.

1. $g = (d - 1)(d - 2)/2$ olsun.
2. Her $q$ tekil noktası için $g$'den $\delta_q$'yu çıkarın.
3. $g < 0$ ise bir hata bildirin: verileri bunlar olan indirgenemez bir eğri yoktur. Aksi hâlde $g$'yi çıktı olarak verin.
:::

::: lean alg:acrv-genus
:::

*Doğruluk.* Bu, burada tekil noktaları düğüm olan eğriler için ispatlanan ve genel olarak alıntılanan @eq:acrv-delta-genus eşitliğidir. `curves` paketindeki `Genus` fonksiyonu bu algoritmadır.

::: check chk:acrv-canonical
1. $y^2 = x^7 - 1$ için kanonik dönüşümü yazın ve bir daldırma olmadığı noktaları bulun.
2. Derecesi $4$ olan bir düzlem eğrisinin üç düğümü vardır, başka tekil noktası yoktur ve polinomu indirgenemezdir. Normalleştirmesinin cinsi nedir?
3. Klein kuartiği için $\operatorname{div} \omega_2$'yi bulun.
:::
