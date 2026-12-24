---
title: "Bir çizgenin uçları"
source: content/G17-geometric-group-theory/05-ends-of-groups/02-gend-graph.md
source_hash: "ef507b2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ yerel sonlu bir çizge, $K$ da köşelerinin sonlu ve boş olmayan bir kümesi olsun. $X$ bağlantılı olduğu için, $X \setminus K$ çizgesinin her bileşeni $K$'nin bir köşesinin bir komşusunu içerir. Böyle komşulardan yalnızca sonlu sayıda vardır. Bu yüzden $X \setminus K$ çizgesinin yalnızca sonlu sayıda bileşeni vardır ve $X$ sonsuzsa bunların en az biri sonsuzdur.

::: definition def:gend-ends (Bir çizgenin ucu)
$X$ yerel sonlu bir çizge olsun. $X$'in bir *ucu*, her sonlu $K \subseteq V$ kümesine $X \setminus K$ çizgesinin sonsuz bir $\varepsilon(K)$ bileşenini karşılık getiren ve $K \subseteq K'$ olduğunda $\varepsilon(K') \subseteq \varepsilon(K)$ koşulunu sağlayan bir $\varepsilon$ dönüşümüdür. $X$ gibi bir **çizgenin uçları** (ends of a graph) $\operatorname{Ends}(X)$ kümesini oluşturur. Sonlu bir $K$ kümesi ve $X \setminus K$ çizgesinin sonsuz bir $C$ bileşeni için şöyle tanımlayalım:
$$ U(K, C) = \{ \varepsilon \in \operatorname{Ends}(X) : \varepsilon(K) = C \} . $$
Uçlardan oluşan bir küme, $U(K, C)$ kümelerinin bir birleşimiyse *açıktır*.
:::

Işın, köşeleri tekrar etmeyen sonsuz bir $x_0, x_1, x_2, \dots$ yoludur. Işın her sonlu $K$ kümesini bir daha dönmemek üzere terk eder, bu yüzden bir noktadan sonra $X \setminus K$ çizgesinin aynı bileşeninde kalır. Böylece her ışın bir uç verir. $T_4$'ün uçları, $a^{\pm1}, b^{\pm1}$ harfleriyle yazılan sonsuz indirgenmiş kelimelerdir.

::: proposition prop:gend-topology (Uçlar uzayı)
$X$ yerel sonlu bir çizge olsun.

1. Her sonlu $K$ ve $X \setminus K$ çizgesinin her sonsuz $C$ bileşeni için $\varepsilon(K) = C$ olan bir $\varepsilon$ ucu vardır. Bu yüzden $\operatorname{Ends}(X)$ ancak ve ancak $X$ sonlu ise boştur.
2. Açık kümeler bir topoloji oluşturur ve $\operatorname{Ends}(X)$ kompakt, metriklenebilir ve tümüyle bağlantısızdır.
:::

::: proof
Bir $x_0$ köşesi seçelim. $B_n$, $x_0$'a uzaklığı en çok $n$ olan köşelerin kümesi, $\mathcal{C}_n$ de $X \setminus B_n$ çizgesinin sonsuz bileşenlerinin kümesi olsun. $X$ yerel sonlu olduğu için $B_n$ kümesi sonludur, bu yüzden $\mathcal{C}_n$ sonludur.

*Diziler olarak uçlar.* Bir $\varepsilon$ ucu, $C_n = \varepsilon(B_n) \in \mathcal{C}_n$ olmak üzere $C_0 \supseteq C_1 \supseteq \cdots$ dizisini verir. Tersine, böyle bir dizi verilmiş olsun. Sonlu bir $K$ kümesi için $K \subseteq B_n$ olacak şekilde bir $n$ seçelim ve $\varepsilon(K)$, $X \setminus K$ çizgesinin $C_n$'yi içeren bileşeni olsun. $C_{n+1} \subseteq C_n$ olduğu için daha büyük bir $n$ aynı bileşeni verir. Demek ki $\varepsilon$ iyi tanımlıdır. $K \subseteq K' \subseteq B_n$ ise $\varepsilon(K')$ ve $\varepsilon(K)$ bileşenlerinin her ikisi de $C_n$'yi içerir, bu yüzden $\varepsilon(K') \subseteq \varepsilon(K)$ olur. Bu diziyi veren yalnız bu uçtur. Demek ki uçlar, $C_n \in \mathcal{C}_n$ olan $C_0 \supseteq C_1 \supseteq \cdots$ dizileridir.

*Madde 1.* $C$, $X \setminus K$ çizgesinin sonsuz bir bileşeni ve $K \subseteq B_n$ olsun. Sonsuz $C \setminus B_n$ kümesi, $X \setminus B_n$ çizgesinin bileşenlerinin bir birleşimidir. Bunlardan yalnızca sonlu sayıda vardır, bu yüzden $C$ bir $C_n \in \mathcal{C}_n$ içerir. Aynı şekilde $C_n$ bir $C_{n+1} \in \mathcal{C}_{n+1}$ içerir ve bu böyle sürer. $k < n$ için $C_k$, $X \setminus B_k$ çizgesinin $C_n$'yi içeren bileşeni olsun. Bu dizi, $\varepsilon(K) = C$ olan bir $\varepsilon$ ucudur. Sonsuz bir $X$ için $K = \emptyset$ ve $C = V$ alalım. $X$ sonluysa $X \setminus \emptyset$ çizgesinin sonsuz bileşeni yoktur, bu yüzden hiçbir uç yoktur.

*Madde 2.* Farklı iki $\varepsilon, \eta$ ucu için, $\varepsilon(B_n) \neq \eta(B_n)$ olan en küçük $n$ ile $\delta(\varepsilon, \eta) = 2^{-n}$ olsun; ayrıca $\delta(\varepsilon, \varepsilon) = 0$ olsun. $\varepsilon, \eta$ uçları $n$'ye kadar aynıysa ve $\eta, \zeta$ uçları da öyleyse, $\varepsilon, \zeta$ uçları da öyledir. Bu yüzden $\delta(\varepsilon, \zeta) \leq \max(\delta(\varepsilon, \eta), \delta(\eta, \zeta))$ olur ve $\delta$ bir metriktir. Yuvarları, $C \in \mathcal{C}_n$ olan $U(B_n, C)$ kümeleri ve bütün uzaydır. $K \subseteq B_n$ için $U(K, C)$ kümesi, $C' \in \mathcal{C}_n$ ve $C' \subseteq C$ olan $U(B_n, C')$ kümelerinin birleşimidir. Demek ki açık kümeler, $\delta$ metriğinin açık kümeleridir.

$\varepsilon_1, \varepsilon_2, \dots$ bir uç dizisi olsun. $\mathcal{C}_0$ kümesi sonludur, bu yüzden sonsuz sayıda $\varepsilon_j$, $B_0$'da aynı $C_0$ değerini alır. Bunların arasından sonsuz sayıda uç $B_1$'de aynı $C_1$ değerini alır ve bu böyle sürer. $C_0 \supseteq C_1 \supseteq \cdots$ dizisi bir uçtur ve bir alt dizi ona yakınsar. Demek ki uzay kompakttır. $n$'yi sabit tutalım. $C \in \mathcal{C}_n$ olan açık $U(B_n, C)$ kümeleri ayrıktır ve uzayı örter, bu yüzden her biri aynı zamanda kapalıdır. Farklı iki uç, bir $n$ için bu türden farklı iki kümede bulunur. Demek ki hiçbir bağlantılı küme iki uç içermez.
:::

Yerel sonluluk gereklidir. Sonsuz sayıda yaprağı olan bir yıldız sonsuzdur, ama merkezi çıkarılınca yalnızca sonlu bileşenleri kalır ve hiçbir ucu yoktur.

Madde 1 gereğince ve büyük bir $B_n$ verilen $m$ ucu birbirinden ayırdığı için, $X$'in en az $m$ ucu ancak ve ancak sonlu bir $K$ kümesi geriye en az $m$ sonsuz bileşen bırakıyorsa vardır.

## Kuazi izometriler

Bir kuazi izometrinin bir bileşeni bir bileşenin içine göndermesi gerekmez. Ama bir ayrıtın iki uç noktasını birbirinden yalnızca sınırlı bir uzaklığa götürür. Bu yüzden biraz daha büyük bir kümeyi çıkarmak yeterlidir.

::: theorem thm:gend-invariant (Kuazi izometriler uçları korur)
$X$ ve $Y$, köşe kümeleri $V$ ve $W$ olan yerel sonlu çizgeler, $f \colon V \to W$ de bir kuazi izometri olsun. O zaman şu özelliği taşıyan tek bir $f_* \colon \operatorname{Ends}(X) \to \operatorname{Ends}(Y)$ dönüşümü vardır: $X$'in her $\varepsilon$ ucu ve her sonlu $K \subseteq W$ için öyle bir sonlu $K' \subseteq V$ vardır ki şu sağlanır:
$$ f(\varepsilon(K')) \subseteq f_*(\varepsilon)(K) . $$ {#eq:gend-induced}
$f_*$ dönüşümü bir homeomorfizmadır.
:::

::: proof
$(L, C)$, $f$'nin sabitleri ve $M \geq L + C$ olsun. Sonlu bir $K \subseteq W$ için $K^+$, $W$'nin $K$'ye uzaklığı en çok $M$ olan noktalarının kümesi ve $K' = f^{-1}(K^+)$ olsun. $K^+$ kümesi sonludur. $V$'nin görüntüleri aynı olan iki noktasının uzaklığı en çok $LC$'dir, bu yüzden her noktanın yalnızca sonlu sayıda ters görüntüsü vardır ve $K'$ sonludur.

*Bir bileşen bir bileşenin içine gider.* $x, y \in V \setminus K'$ komşu olsun. O zaman $d(f(x), f(y)) \leq L + C \leq M$ ve $f(x) \notin K^+$ olur. Bu yüzden $f(x)$'ten $f(y)$'ye giden bir en kısa yolun her köşesinin $f(x)$'e uzaklığı en çok $M$'dir ve bu köşe $K$'de değildir. Demek ki $f(x)$ ve $f(y)$, $Y \setminus K$ çizgesinin aynı bileşeninde bulunur. Yollar boyunca adım adım ilerleyerek, $f$'nin $X \setminus K'$ çizgesinin her $D$ bileşenini $Y \setminus K$ çizgesinin bir bileşeninin içine gönderdiğini görürüz. $D$ sonsuzsa $f(D)$ de sonsuzdur, bu yüzden bu bileşen sonsuzdur.

*Dönüşüm.* $f_*(\varepsilon)(K)$, $Y \setminus K$ çizgesinin $f(\varepsilon(K'))$ kümesini içeren bileşeni olsun. @eq:gend-induced gereğince başka bir seçim yoktur: $K''$ bu özelliği taşıyan başka bir sonlu küme ise, $\varepsilon(K' \cup K'')$ kümesi boş değildir ve hem $\varepsilon(K')$ hem de $\varepsilon(K'')$ içinde bulunur. Bu yüzden her iki seçim aynı bileşeni verir. $K_1 \subseteq K_2$ ise her ikisi için de işe yarayan sonlu bir $K''$ kümesi alalım. O zaman $f_*(\varepsilon)(K_1)$ ve $f_*(\varepsilon)(K_2)$ bileşenlerinin $f(\varepsilon(K''))$ kümesinden ortak bir noktası vardır, bu yüzden ikincisi birincisinin içindedir. Demek ki $f_*(\varepsilon)$ bir uçtur. $\varepsilon(K')$ değeri aynı olan bütün $\varepsilon$ uçlarının $f_*(\varepsilon)(K)$ değeri de aynıdır. Bu yüzden $U(K, C)$ kümesinin ters görüntüsü $U(K', D)$ kümelerinin bir birleşimidir ve $f_*$ süreklidir.

*Ters.* $\tilde f \colon V \to W$ dönüşümünün, bütün $x$ için $d(f(x), \tilde f(x)) \leq M$ olan bir kuazi izometri olduğunu varsayalım. $x \notin K'$ için $f(x)$'ten $\tilde f(x)$'e giden bir en kısa yol $K$'den kaçınır. Bu yüzden her iki dönüşüm $\varepsilon(K')$ kümesini aynı bileşenin içine gönderir ve $\tilde f_* = f_*$ olur. $g \colon W \to Z$, yerel sonlu bir çizgenin köşelerine giden başka bir kuazi izometri ise, $f$ ve $g$ için @eq:gend-induced, uygun bir $K''$ için $g(f(\varepsilon(K''))) \subseteq g_*(f_*(\varepsilon))(K)$ verir. Bu yüzden $(g \circ f)_* = g_* \circ f_*$ olur. Şimdi $g \colon W \to V$, $f$'nin bir kuazi tersi olsun (@prop:qiso-inverse). $g \circ f$ ve $f \circ g$ dönüşümlerinin özdeşlik dönüşümlerine uzaklığı sınırlıdır, bu yüzden $g_* \circ f_*$ ve $f_* \circ g_*$ özdeşlik dönüşümleridir.
:::

::: definition def:gend-group (Bir grubun uçları)
$G$ sonlu üreteçli bir grup olsun. $G$ gibi bir **grubun uçları** (ends of a group), sonlu bir $S$ üreteç kümesi için Cayley çizgesinin uçlarıdır. Bu uzayı $\operatorname{Ends}(G)$ ile gösteririz.
:::

Başka bir sonlu üreteç kümesi için $G$'nin özdeşlik dönüşümü bir kuazi izometridir (@prop:qiso-first). Bu yüzden iki uzay arasında bir homeomorfizma verir ve uçların sayısı yalnızca $G$'ye bağlıdır. @thm:gend-invariant gereğince bu sayı bir kuazi izometri değişmezidir (@def:qiso-invariant). Özel olarak $G$'nin, sonlu indeksli alt gruplarının ve sonlu normal alt gruplara göre bölümlerinin uç sayısı aynıdır.

Grup, uçları üzerinde etki eder. Bir $g$ elemanı $X \setminus K$ çizgesinin bileşenlerini $X \setminus gK$ çizgesinin bileşenlerine gönderir ve
$$ (g\varepsilon)(K) = g \, \varepsilon(g^{-1}K) $$ {#eq:gend-action}
eşitliği bir $g\varepsilon$ ucu tanımlar. Bu, $f(x) = gx$ için $f_*$ dönüşümüdür.

## Jeodezik uzaylar

Aynı tanım has bir jeodezik $P$ uzayı için de işe yarar. $P$'nin bir ucu, her sınırlı $K \subseteq P$ kümesine $P \setminus K$ uzayının sınırsız bir yol bileşenini karşılık getirir; $K \subseteq K'$ için koşul aynıdır ve $U(K, C)$ kümeleri önceki gibi tanımlanır.

::: proposition prop:gend-space (Bir jeodezik uzayın uçları)
$P$, yerel sonlu bir $X$ çizgesine kuazi izometrik olan has bir jeodezik uzay olsun. O zaman $\operatorname{Ends}(P)$ ve $\operatorname{Ends}(X)$ homeomorftur. Bir $G$ grubu $P$ üzerinde geometrik olarak etki ediyorsa $\operatorname{Ends}(G)$ ve $\operatorname{Ends}(P)$ homeomorftur.
:::

::: proof
@thm:gend-invariant ispatını yineler ve “sonlu” yerine “sınırlı” koyarız. Yerel sonlu bir çizgede sınırlı köşe kümeleri, sonlu olanlardır. $d(x, y) \leq L \, d(f(x), f(y)) + LC$ olduğu için $f^{-1}(K^+)$ kümesi sınırlıdır ve $f$ sınırsız kümeleri sınırsız kümelere gönderir. $x$ ve $y$, $P \setminus K'$ uzayının aynı yol bileşeninde bulunuyorsa, aralarındaki yol, her birinin bir sonrakine uzaklığı en çok $1$ olan $x = x_0, x_1, \dots, x_k = y$ noktalarını içerir. Ardışık iki noktanın görüntüleri arasında bir jeodezik ya da çizgenin bir en kısa yolunu alırız. Bunun uzunluğu en çok $L + C$'dir ve $K^+$'nın dışında başlar, bu yüzden $K$'den kaçınır. İspatın geri kalanı değişmez. Son cümle @thm:qiso-svarc-milnor teoreminden çıkar.
:::

Demek ki $\mathbb{Z}$'nin uçları, $\mathbb{R}$ doğrusunun iki ucudur. $n \geq 2$ için $\mathbb{R}^n$ içindeki bir yuvarın dışı bağlantılıdır, bu yüzden $\mathbb{Z}^n$'nin tek bir ucu vardır. Hiperbolik düzlemin de tek bir ucu vardır (@exr:gend-hyperbolic-plane). Bu yüzden cinsi $g \geq 2$ olan kapalı bir yüzeyin $\pi_1(M_g)$ grubunun @thm:qiso-octagon gereğince tek bir ucu vardır.

::: check chk:gend-graph
1. Sonsuz sayıda yaprağı olan bir yıldız için @prop:gend-topology ispatının hangi adımı geçerli olmaz?
2. $\mathbb{Z}$ doğrusundan kendisine giden, kuazi izometri olan ve hiçbir iki komşuyu komşulara göndermeyen bir $f$ dönüşümü verin. $f_*$ nedir?
:::
