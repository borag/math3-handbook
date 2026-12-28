---
title: Homotopi genişleme özelliği
source: content/G5-algebraic-topology/01-homotopy/06-htpy-extension.md
source_hash: "378bd2a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda, (çizge, ayrıt) çiftinin tek bir özelliği sayesinde bir çizgenin bir ayrıtının çökertilmesinin homotopi denkliği olduğunu ispatlıyoruz. Sonra bütün ağaçları tek seferde çökertiyoruz.

## Özellik

::: definition def:htpy-hep (Homotopi genişleme özelliği)
$A \subseteq X$ olsun. Her $f \colon X \to Y$ dönüşümü ve $A$ üzerinde $H_0 = f$ olan her $H \colon A \times I \to Y$ homotopisi için, $F_0 = f$ ve $A \times I$ üzerinde $F = H$ olan bir $F \colon X \times I \to Y$ homotopisi varsa, $(X, A)$ çiftinin **homotopi genişleme özelliği** (homotopy extension property) vardır denir.
:::

::: lean def:htpy-hep
:::

Yani başlangıcı zaten genişliyorsa, $A$ parçasının bir homotopisi bütünün bir homotopisine genişletilebilir. $A$ kapalı olduğunda $X \times \{ 0 \}$ ve $A \times I$ kümeleri $X \times I$ içinde kapalıdır. Yapıştırma lemması gereğince $f$ ve $H$ birlikte bu kümelerin birleşimi üzerinde tek bir $h$ dönüşümü oluşturur. Bu durumda özellik, $h$'nin $X \times I$ üzerindeki bir dönüşüme genişletilmesini ister.

::: lemma lem:htpy-hep-retraction (Özelliğin retraksiyonla ifadesi) {lean="none: this library has not stated it yet"}
$A$, $X$ içinde kapalı olsun. O zaman $(X, A)$ çiftinin homotopi genişleme özelliği, ancak ve ancak $X \times \{ 0 \} \cup A \times I$ kümesi $X \times I$'nın bir retraktı ise vardır.
:::

::: proof
$R = X \times \{ 0 \} \cup A \times I$ yazalım. $\rho \colon X \times I \to R$ bir retraksiyon ise, $F = h \rho$ her $h \colon R \to Y$ dönüşümünü genişletir. Tersine, özelliği $Y = R$ için, $f(x) = (x, 0)$ ve $H(a, t) = (a, t)$ ile uygulayalım. $F \colon X \times I \to R$ genişletmesi $R$'nin her noktasını sabit bırakır, dolayısıyla bir retraksiyondur.
:::

::: theorem thm:htpy-disc-hep (Disk ve sınırı) {lean="none: the proof needs an explicit retraction of the cylinder over the disc onto its base and side, and it is long"}
$n \ge 1$ için $(D^n, S^{n-1})$ çiftinin homotopi genişleme özelliği vardır. $D^n \times I$'nın $D^n \times \{ 0 \} \cup S^{n-1} \times I$ üzerine bir $r$ retraksiyonu, $\mathbb{R}^n \times \mathbb{R}$ içindeki $(0, 2)$ noktasından yapılan izdüşümdür:
$$ r(x, t) = \begin{cases} \Bigl( \dfrac{2x}{2 - t}, 0 \Bigr) & |x| \le 1 - t/2 , \\[2ex] \Bigl( \dfrac{x}{|x|}, 2 - \dfrac{2 - t}{|x|} \Bigr) & |x| \ge 1 - t/2 . \end{cases} $$
:::

::: proof
$r(x, t)$ noktası, $(0, 2)$ noktasından $(x, t)$ noktasına giden ışının silindirin tabanıyla ya da yan yüzeyiyle kesiştiği noktadır. @exr:htpy-disc-hep-proof alıştırmasında iki formülün $|x| = 1 - t/2$ olduğunda aynı değeri verdiğini, $r$'nin değerlerinin tabanda ve yan yüzeyde olduğunu ve $r$'nin bunları sabit bıraktığını kontrol etmeniz istenir. Sonra @lem:htpy-hep-retraction gereğince özellik elde edilir.
:::

$n = 1$ için teorem, $s = (1 + x)/2$ değişken değişimiyle $(I, \{ 0, 1 \})$ çiftinin özelliğe sahip olduğunu söyler. Çizgelerin ihtiyaç duyduğu durum budur.

## Büzülebilir bir alt uzayı çökertmek

::: theorem thm:htpy-collapse (Büzülebilir bir alt uzayı çökertmek) {lean="none: the proof needs the homotopy extension property of the pair, and it is long"}
$(X, A)$ çiftinin homotopi genişleme özelliği olsun ve $A$ büzülebilir olsun. O zaman $q \colon X \to X/A$ bölüm dönüşümü bir homotopi denkliğidir.
:::

İspatın dört adımı vardır.

1. $A$'nın bir büzülmesini, her anda $A$'yı $A$ içine götüren, $X$'in bir $F$ homotopisine genişletin.
2. $F$'yi bölüme geçirin: $X/A$'nın bir $\bar{F}$ homotopisi elde edilir.
3. $A$ üzerinde sabit olan $F_1$'den $q$'nun bir $g$ homotopi tersini tanımlayın.
4. $gq \simeq \mathrm{id}_X$ olduğunu $F$ ile, $qg \simeq \mathrm{id}_{X/A}$ olduğunu $\bar{F}$ ile kontrol edin.

::: proof
Adım 1. $A$ büzülebilir olduğu için $\mathrm{id}_A$'dan sabit bir dönüşüme giden bir $H \colon A \times I \to A$ homotopisi vardır. Homotopi genişleme özelliğini $f = \mathrm{id}_X$ ve $X$ içine bir homotopi olarak görülen $H$ için uygulayın. Bu, $F_0 = \mathrm{id}_X$ ve $A \times I$ üzerinde $F = H$ olan bir $F \colon X \times I \to X$ verir. Böylece her $t$ için $F_t(A) \subseteq A$ olur ve $F_1(A)$ tek bir noktadır.

Adım 2. Her $t$ için $F_t(A) \subseteq A$ olduğundan $q F_t$ dönüşümü $A$ üzerinde sabittir. Bu yüzden @cor:htpy-quotient-homotopy, $q \circ F$'ye uygulanınca, $\bar{F}_t q = q F_t$ olan bir $\bar{F}$ homotopisi $X/A$ üzerinde verir. O zaman $\bar{F}_0 = \mathrm{id}_{X/A}$ olur.

Adım 3. $F_1$ dönüşümü $A$ üzerinde sabittir, dolayısıyla @thm:spq-quotient-universal gereğince $g q = F_1$ olan bir $g \colon X/A \to X$ dönüşümü vardır.

Adım 4. $F$ ile $g q = F_1 \simeq F_0 = \mathrm{id}_X$ olur. Sonra $q g q = q F_1 = \bar{F}_1 q$ ve $q$ örten olduğundan $q g = \bar{F}_1 \simeq \bar{F}_0 = \mathrm{id}_{X/A}$ olur; bu homotopi $\bar{F}$ ile verilir.
:::

## Çizgeler

Sonlu bir çizge, sonlu bir köşe kümesinden ve $I$'nın sonlu sayıda kopyasından, yani ayrıtlarından, her ayrıtın her ucunu bir köşeye yapıştırarak elde edilen bir uzaydır. Alt çizge, köşelerin ve uçlarıyla birlikte ayrıtların bir birleşimidir. Ağaç, ayrıtlarının her birini bir kez kullanan pozitif uzunlukta hiçbir kapalı yürüyüşün bulunmadığı bağlantılı bir çizgedir. $G$'nin bir maksimal ağacı, $G$'nin bütün köşelerini içeren bir ağaçtır. Bölüm 3 çizgeleri ayrıntılı işler. Burada üç olguya ihtiyacımız var.

::: lemma lem:htpy-graph-hep (Çizgeler ve alt çizgeler) {lean="none: this library has no graphs as spaces yet"}
$G$ sonlu bir çizge ve $T$, $G$'nin bütün köşelerini içeren bir alt çizge olsun. O zaman $(G, T)$ çiftinin homotopi genişleme özelliği vardır.
:::

::: proof
$G \times I$'dan $R = G \times \{ 0 \} \cup T \times I$ üzerine bir $\rho$ retraksiyonunu ayrıt ayrıt kuralım. $T$'nin bir $e$ ayrıtı için $e \times I$ üzerinde ve bir $v$ köşesi için $v \times I$ üzerinde $\rho$ birim dönüşüm olsun. $T$'de olmayan bir $e$ ayrıtı için $e \times I$ üzerinde $\rho$, $n = 1$ için @thm:htpy-disc-hep içindeki retraksiyon olsun; burada $e$, $D^1$ yerine, uçları da $S^0$ yerine geçer. Uçları köşe olduğundan $T$ içinde yer alır ve $\rho$, $e \times I$'yı $R$ içine götürür. İki parça yalnızca $v \times I$ kümelerinde kesişir ve orada ikisi de birim dönüşümdür. @lem:htpy-quotient-product gereğince $G \times I$, parçaların ayrık birleşiminin bir bölümüdür, dolayısıyla @thm:spq-quotient-universal gereğince $\rho$ süreklidir. Sonra @lem:htpy-hep-retraction uygulanır.
:::

::: lemma lem:htpy-tree (Ağaçlar büzülebilirdir) {lean="none: this library has no graphs as spaces yet"}
Sonlu bir ağaç büzülebilirdir.
:::

::: proof
Ayrıt sayısı üzerinden tümevarım yapalım. Hiç ayrıtı olmayan bir ağaç, bağlantılı olduğundan tek bir köşedir. $T$'nin en az bir ayrıtı olsun. $T$ içinde, farklı ayrıtlardan geçen ve $k$ olabildiğince büyük olan bir $v_0, v_1, \dots, v_k$ yürüyüşü alın. O zaman $v_k$ yalnızca bir ayrıt üzerindedir: $v_k$'da başka bir ayrıt olsaydı yürüyüş daha uzun olurdu ya da farklı ayrıtlardan geçen pozitif uzunlukta kapalı bir yürüyüş elde edilirdi. $e$, $u = v_{k-1}$'den $v_k$'ya giden ayrıt olsun ve $e(0) = u$ olsun. $T'$, $T$'den $v_k$ ve $e$'nin iç kısmı çıkarılarak elde edilen çizge olsun. $T'$ üzerinde sabit tutulan $H(e(s), t) = e((1 - t) s)$ homotopisi, $T$'nin $T'$ üzerine bir deformasyon retraksiyonudur. Böylece $T \simeq T'$ olur ve $T'$, bir ayrıtı eksik bir ağaçtır.
:::

İspat ayrıca, $V$ köşeli bir ağacın $V - 1$ ayrıtı olduğunu gösterir, çünkü her adım bir köşe ve bir ayrıt çıkarır. Bağlantılı sonlu bir çizgenin maksimal bir ağacı vardır: bir köşeyle başlayın ve yeni bir köşeye giden bir ayrıt olduğu sürece ağaçtan o köşeye bir ayrıt ekleyin. Bağlantılılık, sürecin her köşeye ulaşmasını sağlar.

::: proposition prop:htpy-graph-wedge (Bir çizge, çemberlerin kama toplamıdır) {lean="none: this library has no graphs as spaces yet"}
$G$, $V$ köşeli ve $E$ ayrıtlı bağlantılı bir sonlu çizge olsun. O zaman $G$, $E - V + 1$ çemberin kama toplamının homotopi tipine sahiptir.
:::

::: proof
$T$, $G$'nin maksimal bir ağacı olsun. @lem:htpy-graph-hep, @lem:htpy-tree ve @thm:htpy-collapse gereğince $G \simeq G/T$ olur. Ağacın $V - 1$ ayrıtı vardır, dolayısıyla $E - V + 1$ ayrıt $T$ içinde değildir. $G/T$ içinde bütün köşeler tek bir noktadır, bu yüzden $G/T$, bütün uçları tek bir noktaya yapıştırılmış $E - V + 1$ tane $I$ kopyasıdır. Her kopya bir çember olur (@prop:spq-circle) ve çemberler yalnızca o noktada kesişir.
:::

Teta çizgesinde $c$ ayrıtı bütün köşeleri içeren bir alt çizgedir ve büzülebilirdir. $\Theta / c$ bölümü sekiz şeklidir, bu yüzden @lem:htpy-graph-hep ve @thm:htpy-collapse, @prop:htpy-theta önermesini ispatlar. Bu, $V = 2$ ve $E = 3$ değerlerinden de çıkar. Köşeleri gövdesinin üstünde, ortasında ve altında olacak biçimde çizilen B harfi için $V = 3$ ve $E = 4$, A harfi için $V = 5$ ve $E = 5$ olur; bu, @ex:htpy-letters ile uyumludur. Bir dörtyüzlünün ayrıtları $V = 4$ ve $E = 6$ olan bir çizge oluşturur, dolayısıyla üç çemberin kama toplamının homotopi tipine sahiptir.

## CW çiftleri, ispatsız

Çizgeler, Bölüm 5'teki CW komplekslerinin ilk durumudur. CW kompleksleri, her boyuttan disklerin sınır küreleri boyunca yapıştırılmasıyla elde edilir. Bölüm 5, bir $X$ CW kompleksi ile bir $A$ alt kompleksinin, @lem:htpy-graph-hep ispatında olduğu gibi @thm:htpy-disc-hep ile hücre hücre ilerleyerek, homotopi genişleme özelliğine sahip bir $(X, A)$ çifti oluşturduğunu ispatlar. İspatsız ifade ettiğimiz iki olgu daha, özelliğin rolünü açıklar. İkisini de Hatcher ispatlar [@hatcher2002].

::: proposition prop:htpy-hep-retract (Bir içerme ne zaman homotopi denkliğidir) {lean="none: the proof is long and is left to a later pass"}
$(X, A)$ çiftinin homotopi genişleme özelliği olsun ve $A \to X$ içermesi bir homotopi denkliği olsun. O zaman $A$, $X$'in bir deformasyon retraktıdır.
:::

Ayrıca, her $f \colon X \to Y$ dönüşümü için dönüşüm silindirinin $X \times \{ 0 \}$ tabanının, $M_f$ içinde $X$'in kapalı bir kopyası olduğunu da ispatsız ifade ediyoruz. $(M_f, X)$ çiftinin homotopi genişleme özelliği vardır; bunu da ispatsız ifade ediyoruz [@hatcher2002, Bölüm 0]. $f$ bir homotopi denkliği ise, $X$'in $M_f$ içine $j$ dönüşümü de öyledir, çünkü $f = r j$ ve $r$, @thm:htpy-mapping-cylinder içindeki homotopi denkliğidir. Böylece @prop:htpy-hep-retract, $X$'i $M_f$'nin bir deformasyon retraktı yapar ve $Y$ de öyledir. Bu, @prop:htpy-common-retract önermesinin karşıtını verir.

::: proposition prop:htpy-retract-converse (Deformasyon retraktlarıyla homotopi tipi) {lean="none: the proof needs the mapping cylinder, which Mathlib does not have"}
$X$ ve $Y$ uzayları, ancak ve ancak ikisinin de birer kopyasını deformasyon retraktı olarak içeren bir $Z$ uzayı varsa aynı homotopi tipindedir.
:::

::: check chk:htpy-extension
1. @thm:htpy-disc-hep içindeki $r(x, t)$'yi $n = 1$ için $(x, t) = (0, 1)$, $(\tfrac12, 1)$ ve $(1, \tfrac12)$ noktalarında hesaplayın.
2. @prop:htpy-graph-wedge, $5$ köşeli tam çizge için kaç çember verir? $n$ köşeli bir döngü için kaç çember verir?
3. $A$, $S^1$'in tamamı olmayan kapalı bir yayı olsun. $S^1/A$ hangi uzaydır ve @thm:htpy-collapse bölüm dönüşümü hakkında ne söyler?
:::
