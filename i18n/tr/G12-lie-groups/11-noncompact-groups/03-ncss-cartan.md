---
title: "Cartan ayrışımı"
source: content/G12-lie-groups/11-noncompact-groups/03-ncss-cartan.md
source_hash: "3a615432"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{k}$ ve $\mathfrak{p}$ uzaylarıyla birlikte bir $\theta$ Cartan involüsyonunu sabit tutuyoruz. $K$, $G$'nin Lie cebiri $\mathfrak{k}$ olan bağlantılı Lie alt grubu olsun (@thm:lcor-subgroup).

::: theorem thm:ncss-cartan (Bir grubun Cartan ayrışımı) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$G$, $\mathfrak{g} \ne 0$ Lie cebiri yarı basit olan bağlantılı bir Lie grubu olsun.

1. $K$ kapalıdır, $Z(G)$ merkezini içerir ve $K \times \mathfrak{p} \to G$, $(k, X) \mapsto k\exp X$ dönüşümü bir difeomorfizmadır.
2. $G$'nin, diferansiyeli $\theta$ olan tek bir $\Theta$ otomorfizması vardır. $\Theta(k\exp X) = k\exp(-X)$ ve $K = \{g : \Theta(g) = g\}$'dir.
3. $K$ ancak ve ancak $Z(G)$ sonlu ise kompakttır.
:::

$g = k\exp X$ formülüne ve ayrıca $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$ parçalanışına **Cartan ayrışımı** (Cartan decomposition) denir. $SL(n, \mathbb{R})$ için bu, kutupsal ayrışımdır.

*Plan:* $\operatorname{Ad}(G)$ grubu matrislerden oluşur ve onlar için elimizde @thm:gsub-polar vardır. Merkez $\operatorname{Ad}$'in çekirdeğidir, dolayısıyla sonucu yükseltebiliriz.

::: proof
*Adjoint grup.* $\mathfrak{g}$'nin $\kappa_\theta$'ya göre ortonormal bir tabanını alın. O zaman $\operatorname{Aut}(\mathfrak{g})$, tabanın vektörleri için $\varphi[X, Y] = [\varphi X, \varphi Y]$ polinom denklemlerini sağlayan tersinir gerçek matrislerin grubudur. $\varphi \in \operatorname{Aut}(\mathfrak{g})$ için $\kappa_\theta(\varphi X, Y) = -\kappa(X, \varphi^{-1}\theta Y) = \kappa_\theta(X, \theta\varphi^{-1}\theta Y)$'dir, dolayısıyla $\varphi^T = \theta\varphi^{-1}\theta$ devriği $\operatorname{Aut}(\mathfrak{g})$'dedir. $\operatorname{Aut}(\mathfrak{g})$'nin Lie cebiri türetmelerden oluşur, dolayısıyla $\operatorname{ad}\mathfrak{g}$'dir (@thm:kill-derivations-inner). @lem:ncss-brackets gereğince bunun simetrik elemanları $\operatorname{ad}\mathfrak{p}$, çarpık simetrik elemanları $\operatorname{ad}\mathfrak{k}$'dir. Şimdi @thm:gsub-polar bir $\widehat K \times \operatorname{ad}\mathfrak{p} \to \operatorname{Aut}(\mathfrak{g})$, $(k, x) \mapsto ke^x$ difeomorfizması verir; burada $\widehat K$, ortogonal otomorfizmaların kompakt grubudur.

Bağlantılı $\operatorname{Ad}(G)$ grubunun Lie cebiri $\operatorname{ad}\mathfrak{g}$'dir, dolayısıyla $\operatorname{Aut}(\mathfrak{g})$'nin birim bileşenidir. $K_1$, $\widehat K$'nin birim bileşeni olsun. O zaman $K_1$ kompakt ve bağlantılıdır, Lie cebiri $\operatorname{ad}\mathfrak{k}$'dir ve $K_1 \times \operatorname{ad}\mathfrak{p} \to \operatorname{Ad}(G)$ bir difeomorfizmadır. Ayrıca $K_1 = \operatorname{Ad}(G) \cap \widehat K$'dir.

*Madde 1.* $K' = \operatorname{Ad}^{-1}(K_1)$ olsun. $\ker\operatorname{Ad} = Z(G)$'yi içeren kapalı bir alt gruptur ve Lie cebiri $\mathfrak{k}$'dir. $g \in G$ olsun ve $X \in \mathfrak{p}$ ile $\operatorname{Ad}(g) = k_1e^{\operatorname{ad} X}$ olsun. O zaman $k = g\exp(-X)$ için $\operatorname{Ad}(k) = k_1$'dir, dolayısıyla $k \in K'$ ve $g = k\exp X$'tir. $g = k'\exp X'$ böyle başka bir formülse $\operatorname{Ad}(k')e^{\operatorname{ad} X'} = k_1e^{\operatorname{ad} X}$'tir. Demek ki $X' = X$ ve $k' = k$'dir. Burada $X$, $\operatorname{Ad}(g)$'nin pürüzsüz bir fonksiyonudur ve $k = g\exp(-X)$ de pürüzsüzdür. Dolayısıyla $K' \times \mathfrak{p} \to G$ bir difeomorfizmadır. $G$ bağlantılı olduğundan $K'$ bağlantılıdır, dolayısıyla $K' = K$'dir.

*Madde 2.* Böyle iki otomorfizma $\exp\mathfrak{g}$ üzerinde uyuşur ve bu küme $G$'yi üretir. Varlık için $p \colon \widetilde G \to G$ evrensel örtü grubu, $D = \ker p$ ve $\widetilde K$, $\widetilde G$'nin $K$ grubu olsun. @thm:lcor-integrate gereğince $\theta$, $\widetilde G$'nin bir $\widetilde\Theta$ otomorfizmasının diferansiyelidir. $\exp\mathfrak{k}$ tarafından üretilen $\widetilde K$ üzerinde birim dönüşümdür. @thm:lcor-universal-cover-group ve madde 1 gereğince $D \subseteq Z(\widetilde G) \subseteq \widetilde K$'dir. Demek ki $\widetilde\Theta$, $D$ üzerinde birim dönüşümdür ve $G = \widetilde G/D$'nin bir $\Theta$ otomorfizmasını tanımlar. $\Theta(k\exp X) = k\exp(-X)$'tir ve bu, yalnızca $X = 0$ için $k\exp X$'e eşittir.

*Madde 3.* $\operatorname{Ad} \colon K \to K_1$ dönüşümü örtendir ve çekirdeği ayrık olan $Z(G)$'dir, dolayısıyla bir örtü dönüşümüdür (@lem:lcor-covering-hom). $Z(G)$ sonluysa $K$, kompakt bir uzayın sonlu sayıda yapraklı bir örtüsüdür, dolayısıyla kompakttır. $K$ kompaktsa onun kapalı ayrık alt kümesi olan $Z(G)$ sonludur.
:::

Demek ki $G$, $K \times \mathbb{R}^{\dim\mathfrak{p}}$'ye difeomorftur ve $G$'nin bütün topolojisi $K$'dedir.

::: example ex:ncss-groups (Test durumları)
1. $SL(2, \mathbb{R})$ için $K = SO(2)$ ve $\dim\mathfrak{p} = 2$'dir, dolayısıyla grup açık bir dolu simittir.
2. $\widetilde{SL}(2, \mathbb{R})$'de $K$ grubu, $SO(2)$'nin evrensel örtüsü olan $\mathbb{R}$'dir. Merkez $K$'nin içindedir ve sonsuz devirlidir (@exr:lcor-center-sl2). Madde 3 gereğince bu, $K$'nin kompakt olmamasıyla uyuşur. Grup $\mathbb{R}^3$'e difeomorftur.
3. $\mathfrak{g}$ kompaktsa $\mathfrak{p} = 0$ ve $K = G$'dir.
4. $SL(n, \mathbb{C})$ için $K = SU(n)$'dir, dolayısıyla $SL(n, \mathbb{C})$, $SU(n)$ gibi basit bağlantılıdır.
:::

## Kompakt alt gruplar {#sec:ncss-compact-subgroups}

Kompakt bir $C$ matris grubu, bir iç çarpımın ortalamasını korur. Bu, $C$'yi eşlemeyle ortogonal grubun içine taşır, ama eşlemeyi yapan matris $G$'de olmayabilir. Grubun içinde kalan bir ortalamaya ihtiyacımız vardır.

::: theorem thm:ncss-maximal-compact (Kompakt alt gruplar) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
$C$, $G$'nin kompakt bir alt grubu olsun. $g^{-1}Cg \subseteq K$ olan bir $g \in G$ vardır. $Z(G)$ sonluysa $G$'nin maksimal kompakt alt grupları tam olarak $gKg^{-1}$ gruplarıdır.
:::

*Plan:* $P = \{AA^T : A \in \operatorname{Ad}(G)\}$'nin noktaları $K$'nin eşleniklerine karşılık gelir. $P$ üzerinde, $C$'nin koruduğu ve tek bir minimumu olan bir fonksiyon buluyoruz. O zaman $C$ bu noktayı sabit bırakır.

::: proof
*$P$ kümesi.* Bir önceki ispatın tabanında matrisler kullanıyoruz. $G_1 = \operatorname{Ad}(G)$ olsun. $A \mapsto A^T = \theta A^{-1}\theta$ dönüşümü $G_1$ birim bileşenini korur. $ke^{\operatorname{ad} X} = e^{\operatorname{ad} kX}k$ olduğundan her $A \in G_1$, $k \in K_1$ ve $Y \in \mathfrak{p}$ ile $e^{\operatorname{ad} Y}k$'dir. Demek ki $AA^T = e^{2\operatorname{ad} Y}$ ve $P = \{e^{\operatorname{ad} Y} : Y \in \mathfrak{p}\}$'dir. $P$ kümesi, pozitif tanımlı matrislerin uzayında kapalıdır. Çünkü logaritma orada süreklidir ve $\operatorname{ad}\mathfrak{p}$ kapalı bir doğrusal alt uzaydır. $G_1$ grubu $P$ üzerinde $p \mapsto BpB^T$ ile etki eder ve bu etki geçişlidir. $Y \in \mathfrak{p}$ için $\theta Y = -Y$ olduğundan $p \in P$ için $\theta p\theta = p^{-1}$'dir.

*Fonksiyon.* $C_1 = \operatorname{Ad}(C)$, toplam kütlesi $1$ olan $\mu$ Haar ölçüsüyle, $G_1$'in kompakt bir alt grubu olsun. $S = \int_{C_1} cc^T \, d\mu(c)$ matrisi simetrik ve pozitif tanımlıdır ve $\mu$'nün değişmezliği gereğince $b \in C_1$ için $bSb^T = S$'dir. $p \in P$ için $f(p) = \operatorname{tr}(Sp^{-1})$ olsun. $c \in C_1$ için $f(cpc^T) = \operatorname{tr}(c^{-1}S(c^{-1})^Tp^{-1}) = f(p)$ elde ederiz.

*Bir minimum vardır.* $s > 0$, $S$'nin en küçük özdeğeri olsun. O zaman $f(p) \ge s\operatorname{tr}(p^{-1})$'dir. $f(p) \le r$ ise $p^{-1}$'in özdeğerleri en çok $r/s$'dir. $\theta p\theta = p^{-1}$ olduğundan $p$ matrisinin özdeğerleri aynıdır. Demek ki $p$'nin özdeğerleri $[s/r, r/s]$ aralığındadır. $\{f \le r\}$ kümesi kapalı ve sınırlıdır ve tekil matrislerden uzak kalır. Demek ki kompakttır ve $f$'nin bir minimumu vardır.

*Yalnızca bir tane vardır.* $p = AA^T$ ve $q \ne p$, $P$'nin noktaları olsun. $P$'nin $A^{-1}q(A^{-1})^T$ noktası, $Y \in \mathfrak{p}$ ve $Y \ne 0$ ile $e^{\operatorname{ad} Y}$'dir. $p_t = Ae^{t\operatorname{ad} Y}A^T$ eğrisi $P$'nin içindedir ve $p$'den $q$'ya gider. $S' = A^{-1}S(A^{-1})^T$ olsun; bu matris pozitif tanımlıdır. Simetrik $\operatorname{ad} Y$ dönüşümünün, özdeğerleri $y_j$ olan özvektörlerinden oluşan bir ortonormal taban alın. O zaman
$$ f(p_t) = \operatorname{tr}(S'e^{-t\operatorname{ad} Y}) = \sum_j S'_{jj}e^{-ty_j} , \qquad S'_{jj} > 0 . $$ {#eq:ncss-convex}
$\sum_j S'_{jj}y_j^2e^{-ty_j}$ ikinci türevi pozitiftir, çünkü $\operatorname{ad} Y \ne 0$'dır. Demek ki $t \mapsto f(p_t)$ kesin dışbükeydir ve $f(p_{1/2}) < \max(f(p), f(q))$'dur. Dolayısıyla $p$ ile $q$'nun ikisi birden minimum olamaz.

*Sabit nokta.* $p_0 = AA^T$, $A = \operatorname{Ad}(g)$ ile, minimum olsun. $c \in C_1$ için $cp_0c^T$ noktası da bir minimumdur, dolayısıyla $p_0$'dır. Bu, $A^{-1}cA$'nın ortogonal olduğunu söyler, dolayısıyla $A^{-1}cA$, $G_1 \cap \widehat K = K_1$'in içindedir. Demek ki $\operatorname{Ad}(g^{-1}Cg) \subseteq K_1$ ve $g^{-1}Cg \subseteq \operatorname{Ad}^{-1}(K_1) = K$'dir.

*Maksimal alt gruplar.* $Z(G)$ sonlu olsun, dolayısıyla $K$ kompakttır. $C \supseteq K$ kompaktsa bir $g$ için $K \subseteq C \subseteq gKg^{-1}$'dir. Bağlantılı $K$ ve $gKg^{-1}$ gruplarının boyutu aynıdır, dolayısıyla eşittirler ve $C = K$'dir. Demek ki $K$ ve eşlenikleri maksimaldir. Tersine, maksimal kompakt bir $C$ alt grubu, kompakt olan bir $gKg^{-1}$'in içindedir, dolayısıyla ona eşittir.
:::

@fig:ncss-convex sonlu bir grup için fonksiyonu gösterir (@exr:ncss-order-three). $\widetilde{SL}(2, \mathbb{R})$'de teorem, kompakt bir alt grubun $\mathbb{R}$'nin kompakt bir alt grubuna eşlenik olduğunu söyler. Demek ki aşikârdır.

::: figure fig:ncss-convex {fig=g12-ncss-convex width=0.66}
$SL(2, \mathbb{R})$'de mertebesi $3$ olan bir grup için, determinantı $1$ olan pozitif matrisler üzerindeki $p \mapsto \operatorname{tr}(Sp^{-1})$ fonksiyonu, bir disk üzerine çizilmiş olarak. Noktalar $cc^T$ matrisleridir. Eğriler seviye kümeleridir ve çarpı işareti minimumu gösterir.
:::

::: remark rem:ncss-stay-in-p (Fonksiyon neden $P$ üzerinde yaşar)
Determinantı $1$ olan bütün pozitif tanımlı $m \times m$ matrislerin uzayında $\operatorname{tr}(Sp^{-1})$ fonksiyonu minimumunu $S/(\det S)^{1/m}$ noktasında alır. Bu matris $P$'nin dışında olabilir ve o zaman bize $G$ hakkında hiçbir şey söylemez.
:::

::: check chk:ncss-cartan
1. $\begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$ matrisini $k\exp X$ olarak yazın.
2. Hangi bağlantılı yarı basit gruplar için $K = G$'dir?
3. $SL(2, \mathbb{R})$'nin sonlu bir alt grubu neden devirli olmak zorundadır?
:::
