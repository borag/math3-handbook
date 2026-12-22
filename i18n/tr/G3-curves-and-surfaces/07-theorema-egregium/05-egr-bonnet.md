---
title: Bonnet teoremi
source: content/G3-curves-and-surfaces/07-theorema-egregium/05-egr-bonnet.md
source_hash: "506e11f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eğrilerin temel teoremi (@thm:scv-fundamental), eğriliğin ve burulmanın bir eğriyi bir rijit hareket farkıyla belirlediğini ve $\kappa > 0$ olan her fonksiyon çiftinin gerçekleştiğini söyler. Yüzeyler için veri, $E$, $F$, $G$, $e$, $f$, $g$ olmak üzere altı fonksiyondur. @sec:egr-compatibility gereğince bu fonksiyonlar Gauss denklemini ve Codazzi-Mainardi denklemlerini sağlamak zorundadır. Bonnet teoremi, koşulların yalnızca bunlar olduğunu ve verinin yüzeyi belirlediğini söyler.

## Teoremin ifadesi

::: theorem thm:egr-bonnet (Bonnet teoremi)
$U \subseteq \mathbb{R}^2$ açık bir küme olsun ve $E$, $F$, $G$, $e$, $f$, $g$, $U$ üzerinde $E > 0$ ve $EG - F^2 > 0$ olan pürüzsüz fonksiyonlar olsun. Christoffel sembollerini @eq:egr-christoffel-systems ile tanımlayın, $K = (eg - f^2)/(EG - F^2)$ alın ve @eq:egr-gauss ile @eq:egr-codazzi denklemlerinin $U$ üzerinde sağlandığını varsayın. O zaman $U$'nun her noktasının, birinci ve ikinci temel formlarının katsayıları $E$, $F$, $G$ ve $e$, $f$, $g$ olan, regüler bir $\mathbf{x} \colon V \to \mathbb{R}^3$ parametrizasyonuna sahip açık bir $V$ komşuluğu vardır. $V$ yol bağlantılı ise bu tür iki parametrizasyondan biri, diğerinden bir rijit hareketle elde edilir. Yani altı fonksiyon yüzeyi bir rijit hareket farkıyla belirler.
:::

Yüzeyler için bu teoreme **Bonnet teoremi** (Bonnet's theorem) diyoruz. Son iki cümlesi aşağıdaki @thm:egr-bonnet-unique teoremidir. Varlık kısmını ispatlamıyoruz. Gauss-Weingarten denklemleri, $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ çatısı için, biri $u$'ya biri $v$'ye göre iki türev içeren bir kısmi diferansiyel denklem sistemidir. Böyle bir sistemin ancak ve ancak iki türev birbiriyle uyumluysa çözümü vardır ve bu, birinci mertebeden sistemler için Frobenius'un bir teoremidir. Uyumluluk koşulu, çatının karışık türevlerinin eşitliğidir. @sec:egr-compatibility bu koşulun Gauss ve Codazzi-Mainardi denklemlerinden oluştuğunu gösterir. $U$ bir disk olduğunda $U$'nun tamamında tanımlı bir $\mathbf{x}$ dönüşümü vardır, ama bu dönüşümün birebir olması gerekmez. Bölüm 12, $K = -1$ olan yüzeyleri kurmak için varlık kısmını kullanır.

## Teklik

Teklik kısmı yalnızca Bölüm 1'deki doğrusal sistemleri gerektirir. Burada rijit hareket, determinantı $1$ olan bir [[orthogonal-matrix|ortogonal matris]] $Q$ için $T(\mathbf{p}) = Q\mathbf{p} + \mathbf{b}$ biçimindeki dönüşümdür.

::: theorem thm:egr-bonnet-unique (Formlar yüzeyi belirler)
$U \subseteq \mathbb{R}^2$ açık ve [[path-connected|yol bağlantılı]] olsun, $\mathbf{x}, \bar{\mathbf{x}} \colon U \to \mathbb{R}^3$ de harita normalleriyle birlikte regüler parametrizasyonlar olsun. Bunların $E$, $F$, $G$ ve $e$, $f$, $g$ katsayılarının aynı olduğunu varsayın. O zaman $U$ üzerinde $\bar{\mathbf{x}} = T \circ \mathbf{x}$ olacak şekilde bir $T$ rijit hareketi vardır.
:::

::: proof
$\mathbf{q}_0 \in U$ seçin. $P$, $\mathbf{q}_0$ noktasında $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ sütunlarından oluşan matris olsun, $\bar P$ de $\bar{\mathbf{x}}$ için aynı matris olsun. İkisinin de iç çarpım matrisi şudur:
$$ P^{\mathsf T}P = \bar P^{\mathsf T}\bar P = \begin{pmatrix} E & F & 0 \\ F & G & 0 \\ 0 & 0 & 1 \end{pmatrix} , $$
ve ikisinin de determinantı $\langle \mathbf{x}_u \times \mathbf{x}_v, \mathbf{N} \rangle = \sqrt{EG - F^2} > 0$'dır. $Q = \bar P P^{-1}$ olsun. O zaman $Q^{\mathsf T}Q = (P^{-1})^{\mathsf T}\bar P^{\mathsf T}\bar P P^{-1} = (P^{-1})^{\mathsf T}P^{\mathsf T}P\,P^{-1} = I$ ve $\det Q = \det\bar P/\det P > 0$ olur. Demek ki $Q$ ortogonaldir ve $\det Q = 1$'dir. $T(\mathbf{p}) = Q\mathbf{p} + \bar{\mathbf{x}}(\mathbf{q}_0) - Q\mathbf{x}(\mathbf{q}_0)$ olsun.

$T \circ \mathbf{x}$ haritasının türevleri $Q\mathbf{x}_u$ ve $Q\mathbf{x}_v$'dir, dolayısıyla $\mathbf{x}$ ile aynı $E$, $F$, $G$'ye sahiptir. $\det Q = 1$ olduğundan $Q\mathbf{a} \times Q\mathbf{b} = Q(\mathbf{a} \times \mathbf{b})$ olur. Bu yüzden harita normali $Q\mathbf{N}$'dir ve @eq:gmap-efg aynı $e$, $f$, $g$'yi verir. $\mathbf{q}_0$ noktasında bu harita, $\bar{\mathbf{x}}$ ile aynı değere ve aynı çatıya sahiptir. Öyleyse $\mathbf{x}$ yerine $T \circ \mathbf{x}$ alabilir ve $\mathbf{x}$ ile $\bar{\mathbf{x}}$'nin $\mathbf{q}_0$ noktasında çatılarıyla birlikte örtüştüğünü varsayabiliriz. O zaman $U$ üzerinde $\mathbf{x} = \bar{\mathbf{x}}$ olduğunu göstereceğiz.

$A$, $\mathbf{x} = \bar{\mathbf{x}}$, $\mathbf{x}_u = \bar{\mathbf{x}}_u$, $\mathbf{x}_v = \bar{\mathbf{x}}_v$ ve $\mathbf{N} = \bar{\mathbf{N}}$ olan $\mathbf{q} \in U$ noktalarının kümesi olsun. $A$, $\mathbf{q}_0$'ı içerir ve bütün bu dönüşümler sürekli olduğundan $U$ içinde kapalıdır. Şimdi $A$'nın açık olduğunu gösterelim. $\mathbf{q}_1 \in A$ olsun ve $B \subseteq U$, merkezi $\mathbf{q}_1$ olan açık bir disk olsun. $\mathbf{q} \in B$ için $\mathbf{w} = \mathbf{q} - \mathbf{q}_1$ ve $s \in [0, 1]$ için $\mathbf{c}(s) = \mathbf{q}_1 + s\mathbf{w}$ alın. $\Phi(s)$, $\mathbf{c}(s)$ noktasında $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ satırlarından oluşan $3 \times 3$ matris olsun. @eq:egr-frame ve @eq:gmap-weingarten gereğince
$$ \Phi'(s) = \big( w_1 C_1(\mathbf{c}(s)) + w_2 C_2(\mathbf{c}(s)) \big)\,\Phi(s) , \quad C_1 = \begin{pmatrix} \Gamma^1_{11} & \Gamma^2_{11} & e \\ \Gamma^1_{12} & \Gamma^2_{12} & f \\ a_{11} & a_{21} & 0 \end{pmatrix} , \quad C_2 = \begin{pmatrix} \Gamma^1_{12} & \Gamma^2_{12} & f \\ \Gamma^1_{22} & \Gamma^2_{22} & g \\ a_{12} & a_{22} & 0 \end{pmatrix} . $$ {#eq:egr-frame-system}
$C_1$ ve $C_2$'nin elemanları, @prop:egr-christoffel-formulas ve @thm:gmap-weingarten gereğince, altı katsayının ve türevlerinin fonksiyonlarıdır. Bu yüzden $\bar{\mathbf{x}}$'nin $\bar\Phi(s)$ matrisi de aynı doğrusal sistemi sağlar ve $\bar\Phi(0) = \Phi(0)$'dır. $\Phi$'nin her sütunu @eq:scv-linear-system biçiminde bir doğrusal sistemi çözer, dolayısıyla @thm:scv-linear-ode gereğince $[0, 1]$ üzerinde $\Phi = \bar\Phi$ olur. O zaman $(\mathbf{x} - \bar{\mathbf{x}})(\mathbf{c}(s))$'nin türevi $w_1(\mathbf{x}_u - \bar{\mathbf{x}}_u) + w_2(\mathbf{x}_v - \bar{\mathbf{x}}_v) = \mathbf{0}$ olur. Yani bu fark sabittir ve $s = 0$ için $\mathbf{0}$'dır. Böylece $\mathbf{q} \in A$ ve $B \subseteq A$ olur.

$A$ kümesi açıktır, $U$ içinde kapalıdır ve boş değildir. Bu yüzden $A$ üzerinde $1$, $U \setminus A$ üzerinde $0$ olan fonksiyon, iki küme de açık olduğundan $U$ üzerinde süreklidir. @prop:path-connected-ivt gereğince bu fonksiyon, aralarındaki değerleri almadan $0$ ve $1$ değerlerini alamaz. Dolayısıyla her noktada $1$'dir ve $A = U$ olur.
:::

İspat, Frenet denklemleri yerine Gauss-Weingarten denklemlerinin kullanıldığı @thm:scv-fundamental ispatıdır. Yeni olan nokta, çatının iki değişkene bağlı olması ve onu doğru parçaları boyunca izlememizdir. Oradaki ortonormal Frenet çatısı, burada iç çarpım matrisi sabit olan bir çatıya dönüşür.

## Teoremin kullanımı

::: example ex:egr-bonnet-plane (Düzlemin formlarına sahip yüzeyler)
$\bar{\mathbf{x}} \colon U \to \mathbb{R}^3$, yol bağlantılı bir $U$ üzerinde $E = G = 1$, $F = 0$ ve $e = f = g = 0$ olan bir harita olsun. Düzlemin $(u, v, 0)$ haritası da aynı altı fonksiyona sahiptir. Bu yüzden bir rijit hareket için $\bar{\mathbf{x}}(u, v) = Q(u, v, 0) + \mathbf{b}$ olur ve $\bar{\mathbf{x}}$'nin görüntüsü bir düzlemin açık bir kümesidir.
:::

::: example ex:egr-bonnet-sphere (Kürenin formlarına sahip yüzeyler)
Kürenin $\mathbf{x}(\theta, \varphi) = r(\cos\varphi\cos\theta, \cos\varphi\sin\theta, \sin\varphi)$ haritasında $E = r^2\cos^2\varphi$, $F = 0$, $G = r^2$ olur ve harita normaliyle $e = -r\cos^2\varphi$, $f = 0$, $g = -r$ bulunur. Yani $e = -E/r$, $f = -F/r$, $g = -G/r$'dir. Yol bağlantılı bir küme üzerinde bu altı fonksiyona sahip bir harita, yarıçapı $r$ olan bir kürenin, bir rijit hareketle taşınmış bir parçasıdır.
:::

Bir yüzeyin verisi genellikle altı fonksiyonla verilmez. Teorem, denklemler hakkında söyledikleri bakımından önemlidir. Denklemlerin her çözümü bir yüzeydir, dolayısıyla verilen eğriliklere sahip yüzeyler hakkındaki sorular bu denklemler hakkındaki sorulara dönüşür. $K = -1$ olan bir yüzeyin, bir $\theta(u, v)$ açısı için $E = G = 1$, $F = \cos\theta$, $e = g = 0$ ve $f = \sin\theta$ olan koordinatları vardır. O zaman Gauss denklemi tek bir denkleme dönüşür: $\theta_{uv} = \sin\theta$. Bölüm 12 bunu gösterir ve her $\theta$ çözümünü yeniden bir yüzeye çevirmek için @thm:egr-bonnet teoremini kullanır.

::: check chk:egr-bonnet
1. Aynı yol bağlantılı $U$ üzerindeki iki harita aynı $E$, $F$, $G$'ye sahip, ama $e$, $f$, $g$ değerleri zıt işaretli. Bu iki harita birbiriyle nasıl ilişkilidir?
2. $U$ iki ayrık diskin birleşimi olursa @thm:egr-bonnet-unique teoreminin ispatı neden bozulur?
:::
