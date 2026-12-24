---
title: Tarski'nin alternatifi
source: content/G17-geometric-group-theory/07-amenability/04-amen-tarski.md
source_hash: "6db7badf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grubun değişmez ölçüsü yoksa, bunu bir şey engelliyor olmalıdır. Tarski yalnız bir engel olduğunu ispatladı: paradoksal ayrışım. Ona Kısım 7.1'deki madenî paralar üzerinden varacağız.

## Bir evlilik lemması

$X$ ve $Y$ kümeler olsun ve her $x \in X$ elemanının bir $N(x) \subseteq Y$ komşular kümesi olsun. $K \subseteq X$ için $N(K)$, $x \in K$ olmak üzere $N(x)$ kümelerinin birleşimi olsun. Her $x$ kendisi için iki komşu istiyorsa, her sonlu $K$ için $|N(K)| \geq 2|K|$ olması gereklidir. Lemma, @fig:amen-marriage içindeki gibi, bunun yeterli de olduğunu söyler.

::: lemma lem:amen-marriage (Her birine iki eş)
Bütün $N(x)$ kümeleri sonlu olsun ve her sonlu $K \subseteq X$ için $|N(K)| \geq 2|K|$ olsun. O zaman görüntüleri ayrık olan ve bütün $x$ için $\alpha(x), \beta(x) \in N(x)$ koşulunu sağlayan birebir $\alpha, \beta \colon X \to Y$ dönüşümleri vardır.
:::

::: figure fig:amen-marriage {fig=g17-amen-marriage width=0.8}
Sonlu bir küme için lemma. Yukarıdaki dört noktanın her birinin aşağıda sonlu bir komşular kümesi vardır. $x_1, x_2, x_3$ noktalarının birlikte yedi komşusu vardır ve bu en az $6$'dır. Kalın çizgiler her noktaya iki eş verir ve aşağıdaki hiçbir nokta iki kez kullanılmaz.
:::

::: proof
*Bir eş.* Önce şunu gösterelim: her sonlu $K \subseteq X$ için $|N(K)| \geq |K|$ ise, $\alpha(x) \in N(x)$ koşulunu sağlayan birebir bir $\alpha$ vardır. Sonlu $X$ için bu, Hall'un bir teoremidir ve onu $|X|$ üzerinden tümevarımla ispatlarız. $|X| \leq 1$ durumu açıktır.

Önce boş olmayan her $K \neq X$ için $|N(K)| > |K|$ olduğunu varsayalım. Herhangi bir $x \in X$ ve $\alpha(x) \in N(x)$ seçin ve $\alpha(x)$'i diğer bütün komşular kümelerinden çıkarın. Koşul $X \setminus \{ x \}$ için hâlâ geçerlidir ve tümevarımı kullanırız.

Aksi durumda $|N(K)| = |K|$ olan, boş olmayan bir $K \neq X$ vardır. Tümevarım gereğince $K$'nin $N(K)$ içine bir $\alpha$ dönüşümü vardır. $L \subseteq X \setminus K$ için şu geçerlidir:
$$ |N(L) \setminus N(K)| = |N(L \cup K)| - |N(K)| \geq |L| + |K| - |K| = |L| . $$
Demek ki $X \setminus K$, $N(x) \setminus N(K)$ kümeleriyle birlikte koşulu sağlar ve tümevarım gereğince $Y \setminus N(K)$ içine bir dönüşümü vardır. İki dönüşüm birlikte birebirdir.

*Sonsuz kümeler.* Sonlu ayrık $N(x)$ uzaylarının $\Pi$ çarpımı kompakttır (@thm:tych-tychonoff). Bu çarpımın noktaları, $\alpha(x) \in N(x)$ koşulunu sağlayan $\alpha$ dönüşümleridir. Sonlu $K \subseteq X$ için, bunlardan $K$ üzerinde birebir olanlar kapalı bir $\Pi_K$ kümesi oluşturur ve bu küme sonlu durum gereğince boş değildir. $\Pi_{K \cup L} \subseteq \Pi_K \cap \Pi_L$ olduğundan, bu kümelerden sonlu sayıda alındığında bunların ortak bir noktası vardır. O hâlde hepsinin ortak bir noktası vardır ve bu nokta $X$ üzerinde birebirdir.

*İki eş.* Birinci kısmı $X \times \{ 1, 2 \}$ için $N(x, i) = N(x)$ ile kullanın. Böyle ikililerden oluşan sonlu bir $K'$ kümesi, $|K'| \leq 2|K| \leq |N(K)| = |N(K')|$ olan bir $K \subseteq X$ kümesinin üzerinde durur. İkililer için bulunan birebir dönüşüm $\alpha$ ve $\beta$'yı verir.
:::

## Her birine iki madenî para

::: theorem thm:amen-two-to-one (Madenî paraları taşıma)
$G$, $S$'nin kelime metriğiyle birlikte sonlu üreteçli bir grup olsun. $G$ ancak ve ancak şu koşulları sağlayan bir $k$ sayısı ve bir $\varphi \colon G \to G$ dönüşümü varsa amenabl değildir: bütün $y$ için $d(y, \varphi(y)) \leq k$ olur ve dönüşüm her değeri en az iki kez alır.
:::

::: proof
*Amenabl olmamak bir dönüşüm verir.* $h = h(G, S) > 0$ olsun. @lem:amen-thick gereğince boş olmayan her sonlu $F$ için $|N_1(F)| \geq (1 + h/|S|) |F|$ olur. Bunu $F$, $N_1(F)$, $N_2(F)$ ve devamı için kullanırız ve $|N_k(F)| \geq (1 + h/|S|)^k |F|$ elde ederiz. $k$'yi $(1 + h/|S|)^k \geq 2$ olacak şekilde seçin. $x$'e uzaklığı en çok $k$ olan noktaların kümesi sonludur ve bu kümeyi $N(x)$ olarak alırız. O zaman boş olmayan her sonlu $F$ için $N(F) = N_k(F)$ kümesinin en az $2|F|$ noktası vardır. $\alpha$ ve $\beta$, $X = Y = G$ için @lem:amen-marriage ile verilen dönüşümler olsun. $\varphi(\alpha(x)) = \varphi(\beta(x)) = x$ alın ve iki görüntünün hiçbirinde olmayan bütün $y$ noktaları için $\varphi(y) = y$ alın.

*Bir dönüşüm bir sınır verir.* $\varphi$ teoremdeki gibi olsun ve $F$ sonlu ve boş olmayan bir küme olsun. $\varphi^{-1}(F)$ kümesinin en az $2|F|$ noktası vardır ve bu küme $N_k(F)$ içindedir. O hâlde $|N_k(F) \setminus F| \geq |F|$ olur ve @lem:amen-thick bize $|\partial F| \geq |F| / b(k)$ verir. Buradan $h(G, S) \geq 1/b(k) > 0$ çıkar.
:::

::: example ex:amen-two-to-one (Serbest grup)
$F_2$'de $\varphi(1) = 1$ olsun ve $\varphi(y)$, indirgenmiş $y$ kelimesinin son harfi atılmış hâli olsun. Her nokta en çok $1$ kadar yer değiştirir. Bir $x \neq 1$ kelimesi, daha uzun olan üç $xs$ kelimesinin değeridir, $1$ ise beş kelimenin değeridir. @fig:amen-two-to-one her köşeye giren oklardan ikisini işaretler. Demek ki $F_2$ amenabl değildir ve ispat $h \geq 1/b(1) = \frac15$ verir. Gerçek değer $2$'dir.
:::

::: figure fig:amen-two-to-one {fig=g17-amen-two-to-one width=0.8}
Son harfi atan dönüşüm. Bir ok $y$'den $\varphi(y)$'ye gider. Her köşeye giren oklardan ikisi kalındır ve bunlar teorem için yeterlidir.
:::

## Paradoksal gruplar

::: definition def:amen-paradoxical (Paradoksal grup)
İkişer ikişer ayrık $A_1, \dots, A_m, B_1, \dots, B_n$ alt kümeleri ve $g_1, \dots, g_m, h_1, \dots, h_n$ elemanları aşağıdaki eşitlikleri sağlayan bir $G$ grubuna **paradoksal grup** (paradoxical group) denir:
$$ G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n . $$ {#eq:amen-paradox}
$A_i$ ve $B_j$ kümeleri *parçalar*dır ve bunlardan $m + n$ tane vardır.
:::

Bu, $G$'nin kendi üzerindeki soldan etkisi için @def:riem-paradoxical ile verilen tanımdır. Parçaların $G$'yi örtmesi gerekmez ve taşınan parçalar örtüşebilir.

::: example ex:amen-pieces (Dört parça)
Bir $s$ harfi için $W(s)$, $F_2$'deki indirgenmiş kelimelerden $s$ ile başlayanların kümesi olsun. $W(a)$, $W(a^{-1})$, $W(b)$ ve $W(b^{-1})$ dört kümesi ayrıktır. $a$ ile başlamayan indirgenmiş bir $w$ kelimesi $a \cdot a^{-1}w$'dir ve $a^{-1}w$ indirgenmiştir. O hâlde şu geçerlidir:
$$ F_2 = W(a) \cup a \, W(a^{-1}) = W(b) \cup b \, W(b^{-1}) , $$
ve $F_2$ dört parçayla paradoksaldır (@fig:amen-pieces). $1$ kelimesi hiçbir parçada değildir.
:::

::: figure fig:amen-pieces {fig=g17-amen-pieces width=1.0}
$F_2$'nin dört parçası. Solda dört $W(s)$ kümesi ağacın dört dalıdır. Sağda, $a$ elemanı $W(a^{-1})$'i taşıdıktan sonra iki yatay dal grubu örter: taşınan dal, $a$ ile başlamayan her şeydir.
:::

::: theorem thm:amen-tarski (Tarski)
Bir grup ancak ve ancak paradoksal ise amenabl değildir.
:::

::: proof
*Paradoksal bir grup amenabl değildir.* @eq:amen-paradox eşitliğinin geçerli olduğunu ve $\mu$'nün değişmez bir ölçü olduğunu varsayalım. O zaman $1 = \mu(G) \leq \sum \mu(g_iA_i) = \sum \mu(A_i)$ ve aynı şekilde $1 \leq \sum \mu(B_j)$ olur. Parçalar ayrıktır, bu yüzden $2 \leq \sum \mu(A_i) + \sum \mu(B_j) \leq \mu(G) = 1$ olur; bu bir çelişkidir.

*Sonlu üreteçli gruplar.* $G$ sonlu üreteçli olsun ve amenabl olmasın, $\varphi$ ve $k$ da @thm:amen-two-to-one içindeki gibi olsun. Her $x$ için $\varphi(\alpha(x)) = \varphi(\beta(x)) = x$ olacak şekilde iki farklı $\alpha(x)$ ve $\beta(x)$ noktası seçin. O zaman $w \in B(k)$ olmak üzere $\alpha(x) = xw$ olur. $w$ çarpanı sağda durur, oysa parçalar soldan taşınmalıdır. Bu yüzden tersleri alırız. $w \in B(k)$ için şu kümeleri tanımlayalım:
$$ A_w = \{ \alpha(x)^{-1} : x \in G, \ \alpha(x) = xw \} , \qquad B_w = \{ \beta(x)^{-1} : x \in G, \ \beta(x) = xw \} . $$
$\varphi$ dönüşümü $x$'i $\alpha(x)$'ten ya da $\beta(x)$'ten geri verir. Bu yüzden $\alpha$ ve $\beta$ birebirdir ve $\alpha(x) = \beta(x')$ olsaydı $x = x'$ olurdu, bu ise dışlanmıştır. Demek ki bütün bu kümeler ayrıktır. $\alpha(x)^{-1} = w^{-1}x^{-1}$ eşitliğinden $wA_w = \{ x^{-1} : \alpha(x) = xw \}$ elde ederiz. Her $x$ bir $w$'ye aittir, bu yüzden $w \in B(k)$ olmak üzere $wA_w$ kümeleri $G$'yi örter. Aynısı $wB_w$ kümeleri için de geçerlidir.

*Bütün gruplar.* $G$ amenabl olmasın. @prop:amen-local gereğince $G$'nin amenabl olmayan, sonlu üreteçli bir $H$ alt grubu vardır. O hâlde $H$, $A_i, B_j \subseteq H$ parçalarıyla paradoksaldır. Her $Hx$ yan kümesinde bir elemanı olan bir $R$ kümesi seçin. O zaman $G$'nin her elemanı, biricik $y \in H$ ve $r \in R$ ile $yr$ biçimindedir. Bu yüzden $A_iR$ ve $B_jR$ kümeleri ayrıktır. $g_iA_iR$ kümeleri $HR = G$'yi örter, $h_jB_jR$ kümeleri de öyle.
:::

Demek ki her grup için iki şeyden yalnız biri vardır: bütün elemanların koruduğu bir ölçü ya da bir gruptan iki grup yapan sonlu bir parçalar kümesi. @prop:riem-paradox-no-measure bu ikisinin birbirini dışladığını göstermişti. Yeni olan kısım, aralarında hiçbir şeyin bulunmadığıdır.

::: check chk:amen-tarski
1. $\varphi$, $\mathbb{Z}$ üzerinde $|\varphi(y) - y| \leq k$ koşulunu sağlayan bir dönüşüm olsun. En çok bir kez alınan bir değer olduğunu doğrudan gösterin.
2. Lemmada $X = \{ 1, 2, 3, \dots \}$ olsun, $N(1) = Y$ sonsuz olsun ve $x \geq 2$ için $N(x)$ kümeleri $Y$'yi örten ve ayrık olan ikililer olsun. Hangi varsayım sağlanmaz? Sonuç geçerli midir?
3. @thm:amen-tarski için verilen ispat, sınırı $k$ olan bir dönüşüm için en çok kaç parça verir?
:::
