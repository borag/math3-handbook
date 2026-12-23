---
title: Halkaların Morita değişmezleri
source: content/A6-modules/14-morita-equivalence/05-mrt-invariants.md
source_hash: "8cf1c9d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Halkaların bir özelliği, $R \sim S$ olduğunda ve $R$ bu özelliği taşıdığında $S$ de taşıyorsa Morita değişmezidir.

## Merkez

::: lemma lem:mrt-center-functor (Modül kategorisinden merkez) {lean="none: the proof needs the natural transformations of the identity functor of a module category, a long argument that is not in Lean yet"}
$\mathcal{Z}(R)$, $R\text{-Mod}$ kategorisinin birim funktöründen kendisine giden $\alpha$ doğal dönüşümlerinin kümesi olsun. Bu küme toplama ve bileşke altında bir halkadır. O zaman $a \mapsto (m \mapsto am)$, $Z(R) \to \mathcal{Z}(R)$ biçiminde bir halka izomorfizmasıdır. Tersi $\alpha \mapsto \alpha_R(1)$ ile verilir.
:::

::: proof
Merkezî bir $a$ için $m \mapsto am$ dönüşümü $R$-doğrusaldır ve her $R$-doğrusal dönüşümle değişmelidir, yani doğaldır. Tersine, $\alpha$ doğal olsun ve $a = \alpha_R(1)$ alalım. $m \in M$ için $\rho_m \colon R \to M$, $x \mapsto xm$ dönüşümü $R$-doğrusaldır ve doğallık $\alpha_M(m) = \alpha_M(\rho_m(1)) = \rho_m(\alpha_R(1)) = am$ eşitliğini verir. $b \in R$ için $R$ üzerindeki $x \mapsto xb$ dönüşümü $R$-doğrusaldır, bu yüzden $\alpha_R(b) = \alpha_R(1)b = ab$ olur. Ayrıca $\alpha_R$ $R$-doğrusal olduğundan $\alpha_R(b) = b\alpha_R(1) = ba$ olur. Demek ki $a$ merkezîdir. İki dönüşüm birbirinin tersidir ve çarpımlar bileşkelere gider.
:::

::: theorem thm:mrt-center (Merkez Morita değişmezidir) {lean="none: the proof rests on the center as the natural transformations of the identity functor, which is not in Lean yet"}
$R$ ve $S$ Morita denk ise $Z(R) \cong Z(S)$ olur.
:::

::: proof
$F$, $G$, $\eta$, $\varepsilon$ bir denklik olsun. $\alpha \in \mathcal{Z}(R)$ için $\beta_N = \varepsilon_N F(\alpha_{GN})\varepsilon_N^{-1}$ alalım. $\varepsilon$ ve $\alpha$ doğal olduğundan bu, $N$'de doğaldır ve $\alpha \mapsto \beta$, $\mathcal{Z}(R) \to \mathcal{Z}(S)$ biçiminde bir halka homomorfizmasıdır. Aynı biçimde, $\alpha'_M = \eta_M^{-1}G(\beta_{FM})\eta_M$ olmak üzere $\beta \mapsto \alpha'$ de geriye giden bir halka homomorfizmasıdır. Şimdi $\alpha' = \alpha$ olduğunu gösterelim. Öbür bileşke de aynı argümanla birim dönüşümdür.

$\alpha$'nın $\eta_M \colon M \to GFM$ için doğallığı $\alpha_{GFM} = \eta_M\alpha_M\eta_M^{-1}$ verir. Böylece $\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$ ($FM$'nin bir otomorfizması) olmak üzere $\beta_{FM} = \theta^{-1}F(\alpha_M)\theta$ olur. $F$ tam sadık olduğundan, $M$'nin bir $c$ otomorfizması için $\theta = F(c)$ yazılır. $\alpha$'nın $c$ için doğallığı $c\alpha_M = \alpha_Mc$ verir, dolayısıyla $\theta$, $F(\alpha_M)$ ile değişmelidir ve $\beta_{FM} = F(\alpha_M)$ olur. O zaman $\eta$'nın doğallığı gereğince $\alpha'_M = \eta_M^{-1}GF(\alpha_M)\eta_M = \alpha_M$ bulunur. @lem:mrt-center-functor ile $Z(R) \cong \mathcal{Z}(R) \cong \mathcal{Z}(S) \cong Z(S)$ elde ederiz.
:::

::: theorem thm:mrt-commutative (Değişmeli halkalar) {lean="none: the proof rests on the Morita invariance of the center, which is not in Lean yet"}
Değişmeli halkalar, ancak ve ancak izomorf iseler Morita denktir.
:::

::: proof
Değişmeli halkalar için $Z(R) = R$ ve $Z(S) = S$ olduğundan @thm:mrt-center ile $R \cong S$ bulunur. İzomorf halkalar Morita denktir.
:::

Demek ki $\mathbb{Z}$, her $M_n(\mathbb{Z})$ ile Morita denktir, ama $\mathbb{Z}$ dışındaki hiçbir değişmeli halkayla denk değildir.

## İdealler

$R$'nin iki yanlı bir $I$ ideali, $IM = 0$ olan $M$ sol modüllerinin $\mathcal{C}_I$ sınıfını verir. Bunlar $R/I$ üzerindeki modüllerdir.

::: proposition prop:mrt-ideals (İdealler Morita değişmezidir) {lean="none: the classes of modules killed by an ideal and their closure properties need a long argument with annihilators, which is not in Lean yet"}
1. Sol $R$-modüllerinin bir $\mathcal{C}$ sınıfı, ancak ve ancak alt modüllere, bölüm modüllerine ve çarpımlara göre kapalı ise bir $\mathcal{C}_I$ sınıfıdır. O zaman $I$ tek türlü belirlidir ve ancak ve ancak $\mathcal{C}_J \subseteq \mathcal{C}_I$ ise $I \subseteq J$ olur.
2. $R \sim S$ ise $R$'nin iki yanlı ideallerinden $S$'ninkilere içermeleri koruyan bir birebir örten eşleme vardır. Özellikle $R$, ancak ve ancak $S$ basit halka ise basit halkadır.
:::

::: proof
1. $\mathcal{C}_I$ söylendiği gibi kapalıdır. Tersine, $\mathcal{C}$ kapalı olsun ve $I$, her $M \in \mathcal{C}$ için $aM = 0$ olan $a$'ların kümesi olsun. Bu, iki yanlı bir idealdir. Her $a \notin I$ için $ay_a \neq 0$ olacak biçimde $X_a \in \mathcal{C}$ ve $y_a \in X_a$ seçin. $R \to \prod_{a \notin I} X_a$, $x \mapsto (xy_a)_a$ dönüşümünün çekirdeği $I$'dir: çekirdek $I$'yi içerir ve her $a \notin I$'yi dışarıda bırakır. Demek ki $R/I$ bir çarpımın alt modülüdür ve $\mathcal{C}$ içindedir. $R/I$ üzerindeki her modül, $R/I$ kopyalarının bir direkt toplamının bölüm modülüdür. Bu direkt toplam da bir çarpımın alt modülüdür, dolayısıyla $\mathcal{C}_I \subseteq \mathcal{C}$ olur. $I$'nin seçiminden $\mathcal{C} \subseteq \mathcal{C}_I$ de gelir. $I$, $a(R/I) = 0$ olan $a$'ların kümesidir, bu yüzden tek türlü belirlidir ve son iddia da çıkar.

2. Bir denklik, @thm:mrt-keeps gereğince birebir ve örten dönüşümleri korur. Çarpımları da korur: çarpım, kendisine giden dönüşümlerin çarpanlara giden dönüşüm aileleri olmasını sağlayan $\pi_i$ dönüşümleriyle verilen bir modüldür ve $F$ tam sadıktır. Her $S$-modülü bir $FM$'ye izomorftur. Böylece görüntüleri izomorfizma farkıyla alınan $F$ ve $G$, $R\text{-Mod}$ ve $S\text{-Mod}$ içindeki kapalı sınıflar arasında birbirinin tersi olan birebir örten eşlemeler verir. Madde 1 ispatı tamamlar.
:::

## Yarı basit halkalar

::: proposition prop:mrt-semisimple (Yarı basit bir halkanın Morita sınıfı) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
$D_i$ bölme halkaları olmak üzere $R = M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$ olsun. $R$ ile Morita denk olan halkalar, izomorfizma farkıyla, bütün $m_i \geq 1$ için $M_{m_1}(D_1) \times \dots \times M_{m_r}(D_r)$ halkalarıdır.
:::

::: proof
@thm:mrt-morita ve bu teoremin karşıtı gereğince $R \sim S$ olan $S$ halkaları, $P$ bir proüreteç olmak üzere $\operatorname{End}_R(P)^{\mathrm{op}}$ halkalarıdır. $V_i = D_i^{n_i}$, $M_{n_i}(D_i)$ çarpanının basit modülü olsun. @thm:artw-matrix-simple gereğince $\operatorname{End}_R(V_i) \cong D_i^{\mathrm{op}}$ olur. @thm:ssm-ring-modules gereğince her modül yarı basittir. Basit bir $U$ modülü, çarpanların merkezî idempotentlerinden bir $e_i$ için $e_iU$ biçimindedir, dolayısıyla @thm:artw-matrix-simple gereğince $U \cong V_i$ olur. Böylece sonlu üreteçli her modül $P = V_1^{m_1} \oplus \dots \oplus V_r^{m_r}$ biçimindedir ve $R$ yarı basit olduğundan projektiftir. $R \cong V_1^{n_1} \oplus \dots \oplus V_r^{n_r}$ olduğundan @thm:flen-krull-schmidt, $R$'nin ancak ve ancak bütün $m_i \geq 1$ ise bir $P^n$'nin toplam terimi olduğunu gösterir. Proüreteçler bunlardır. @thm:ssm-end-isotypic gereğince $\operatorname{End}_R(P) \cong \prod_i M_{m_i}(D_i^{\mathrm{op}})$ olur ve devrik alma $\operatorname{End}_R(P)^{\mathrm{op}} \cong \prod_i M_{m_i}(D_i)$ verir.
:::

::: check chk:mrt-invariants
1. $\mathbb{Q} \times \mathbb{Q}$ ve $M_2(\mathbb{Q})$ Morita denk midir?
2. $M_3(\mathbb{Q} \times \mathbb{Q})$ halkasının merkezi nedir?
3. $M_5(\mathbb{Z}/6)$ halkasının kaç tane iki yanlı ideali vardır?
:::
