---
title: "Lif çarpımları vardır"
source: content/G13-schemes/04-fibre-products/03-fpr-existence.md
source_hash: "255f9be4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Afin durum

Halkalar için geri çekme bir ileri itmeye dönüşür ve değişmeli halkaların ileri itmesi tensör çarpımıdır.

::: lemma lem:fpr-affine (Afin şemaların lif çarpımları)
$R \to A$ ve $R \to B$ halka homomorfizmaları olsun. O zaman $\operatorname{Spec}(A \otimes_R B)$, $\operatorname{Spec} A$ ve $\operatorname{Spec} B$'nin $\operatorname{Spec} R$ üzerinde bir lif çarpımıdır. İzdüşümler $a \mapsto a \otimes 1$ ve $b \mapsto 1 \otimes b$'ye aittir.
:::

::: proof
$T$ bir şema ve $\Gamma = \Gamma(T, \mathcal{O}_T)$ olsun. @thm:aff-adjunction gereğince $T \to \operatorname{Spec} A$ ve $T \to \operatorname{Spec} B$ morfizmalarının bir ikilisi, $\alpha : A \to \Gamma$ ve $\beta : B \to \Gamma$ homomorfizmalarının bir ikilisidir. Morfizmalar, ancak ve ancak $\alpha$ ve $\beta$, $R$ üzerinde uyuşuyorsa $\operatorname{Spec} R$ üzerinde uyuşur. @thm:tnsm-algebra teoreminin 3. maddesi gereğince böyle ikililer, $\gamma(a \otimes 1) = \alpha(a)$ ve $\gamma(1 \otimes b) = \beta(b)$ olan $\gamma : A \otimes_R B \to \Gamma$ homomorfizmalarına karşılık gelir. Yine @thm:aff-adjunction gereğince bunlar, bileşkeleri doğru olan $T \to \operatorname{Spec}(A \otimes_R B)$ morfizmalarıdır.
:::

::: lean lem:fpr-affine
:::

Burada $T$ test şeması herhangi bir şemadır. Demek ki $\operatorname{Spec}(A \otimes_R B)$ afin şeması evrensel özelliği bütün şemaların kategorisinde taşır. Sıradaki lemma lif çarpımlarını parçalara böler.

::: lemma lem:fpr-open (Bir lif çarpımının açık parçaları) {lean="none: the proof is long and is left to a later pass"}
$p$ ve $q$ izdüşümleriyle $P = X \times_S Y$ var olsun. $U \subseteq X$ ve $V \subseteq Y$ açık alt şemalar olsun. O zaman $P$'nin $p^{-1}(U) \cap q^{-1}(V)$ açık alt şeması, $p$ ve $q$'nun kısıtlamalarıyla, $U$ ve $V$'nin $S$ üzerinde bir lif çarpımıdır. Özel olarak $p^{-1}(U) = U \times_S Y$'dir.
:::

::: proof
$a : T \to U$ ve $b : T \to V$, $S$ üzerinde uyuşan morfizmalar olsun. $X$'e ve $Y$'ye giden morfizmalar olarak, $p \circ h = a$ ve $q \circ h = b$ olan yalnız bir $h : T \to P$ verirler. $h$'nin görüntüsü $p^{-1}(U) \cap q^{-1}(V)$'nin içindedir. Demek ki $h$, bu açık alt şemaya giden bir morfizmayla aynı şeydir (@sec:lrs-open).
:::

## İki yapıştırma

::: theorem thm:fpr-existence (Lif çarpımları vardır)
$f : X \to S$ ve $g : Y \to S$ şemaların morfizmaları olsun.

1. $X \times_S Y$ lif çarpımı vardır.
2. $W = \operatorname{Spec} R$, $S$'nin bir afin açık kümesi olsun. $U = \operatorname{Spec} A$ ve $V = \operatorname{Spec} B$, $X$ ve $Y$'nin $f(U) \subseteq W$ ve $g(V) \subseteq W$ olan afin açık kümeleri olsun. O zaman $p^{-1}(U) \cap q^{-1}(V)$, $X \times_S Y$'nin $\operatorname{Spec}(A \otimes_R B)$ afin açık kümesidir. Bu biçimdeki kümeler $X \times_S Y$'yi örter.
:::

::: proof
*Adım 1. $X$'in bir örtüsü üzerinde yapıştırma.* $X = \bigcup_i X_i$, bütün $P_i = X_i \times_S Y$ lif çarpımlarının, $p_i$ ve $q_i$ izdüşümleriyle, var olduğu bir açık örtü olsun. $X \times_S Y$'nin var olduğunu gösteriyoruz. $X_{ij} = X_i \cap X_j$ ve $P_i$'nin bir açık alt şeması olan $P_{ij} = p_i^{-1}(X_{ij})$'yi koyun.

*Geçiş dönüşümleri.* @lem:fpr-open gereğince $P_{ij}$ ve $P_{ji}$'nin ikisi de $X_{ij}$ ve $Y$'nin $S$ üzerinde lif çarpımlarıdır. Demek ki şunları sağlayan yalnız bir $\varphi_{ij} : P_{ij} \to P_{ji}$ izomorfizması vardır:
$$ p_j \circ \varphi_{ij} = p_i , \qquad q_j \circ \varphi_{ij} = q_i . $$ {#eq:fpr-transition}

*Koçevrim koşulu.* $X_{ijl} = X_i \cap X_j \cap X_l$ koyun. O zaman $P_{ij} \cap P_{il} = p_i^{-1}(X_{ijl})$'dir. @eq:fpr-transition gereğince $\varphi_{ij}$ izomorfizması bu kümeyi $p_j^{-1}(X_{ijl}) = P_{ji} \cap P_{jl}$ üzerine gönderir. $P_{ij} \cap P_{il}$ üzerinde $p_l^{-1}(X_{ijl})$'ye giden iki morfizmamız, $\varphi_{jl} \circ \varphi_{ij}$ ve $\varphi_{il}$, vardır. @eq:fpr-transition gereğince ikisinin de $p_l$ ile bileşkesi $p_i$, $q_l$ ile bileşkesi $q_i$'dir. Hedef, $X_{ijl}$ ve $Y$'nin bir lif çarpımıdır, dolayısıyla iki morfizma eşittir.

*Yapıştırılmış şema.* @thm:schm-glue gereğince, $P_i$'den $P$'yi örten açık alt şemalara giden $\psi_i$ izomorfizmalarıyla bir $P$ şeması vardır. Ayrıca $\psi_i(P_{ij}) = \psi_i(P_i) \cap \psi_j(P_j)$'dir ve $P_{ij}$ üzerinde $\psi_i = \psi_j \circ \varphi_{ij}$'dir. @eq:fpr-transition ve o teoremin 2. maddesi gereğince $p_i$'ler bir $p : P \to X$ morfizmasına, $q_i$'ler bir $q : P \to Y$ morfizmasına yapışır. $f \circ p = g \circ q$'dur, çünkü bu her parça üzerinde geçerlidir. Ayrıca şu geçerlidir:
$$ p^{-1}(X_i) = \psi_i(P_i) . $$ {#eq:fpr-preimage}
$\supseteq$ kapsaması kuruluş gereğince geçerlidir. Tersine, $z = \psi_j(w)$ ve $p(z) \in X_i$ olsun. O zaman $p_j(w) \in X_{ij}$'dir, dolayısıyla $w \in P_{ji}$ ve $z \in \psi_j(P_{ji}) \subseteq \psi_i(P_i)$'dir.

*Evrensel özellik.* $a : T \to X$ ve $b : T \to Y$, $S$ üzerinde uyuşsun. $T_i = a^{-1}(X_i)$ açık kümeleri $T$'yi örter. Her $i$ için $p_i \circ h_i = a|_{T_i}$ ve $q_i \circ h_i = b|_{T_i}$ olan yalnız bir $h_i : T_i \to P_i$ vardır. $h : T \to P$'nin bileşkeleri $a$ ve $b$ ise $h(T_i) \subseteq p^{-1}(X_i) = \psi_i(P_i)$'dir. Demek ki $h_i$'nin biricikliği gereğince $h|_{T_i} = \psi_i \circ h_i$'dir. Buradan en çok bir $h$ olduğu çıkar.

$\psi_i \circ h_i$ morfizmalarının ortak kısımlarda uyuştuğunu göstermek kalır. $T_i \cap T_j = a^{-1}(X_{ij})$ üzerinde $\varphi_{ij} \circ h_i$ ve $h_j$ morfizmaları $P_{ji}$'ye gider. $p_j$ ile ve $q_j$ ile bileşkeleri aynıdır, dolayısıyla eşittirler. Bu yüzden orada $\psi_i \circ h_i = \psi_j \circ \varphi_{ij} \circ h_i = \psi_j \circ h_j$'dir. @prop:lrs-glue-morphisms gereğince $\psi_i \circ h_i$'ler bir $h : T \to P$ morfizmasına yapışır. $p \circ h = a$ ve $q \circ h = b$ eşitlikleri her $T_i$ üzerinde geçerlidir, dolayısıyla $T$ üzerinde geçerlidir.

*Adım 2. $S$ ve $Y$ afindir.* $X$'in bir afin açık örtüsünü alın. Üyeleri için lif çarpımları @lem:fpr-affine gereğince vardır. Demek ki Adım 1 gereğince $X \times_S Y$ vardır.

*Adım 3. $S$ afindir.* $Y$'nin, üyeleri $Y_j$ olan bir afin açık örtüsünü alın. Adım 2 gereğince $X \times_S Y_j$ çarpımları vardır. Tanım $X$ ve $Y$'ye göre simetriktir. Demek ki $X$ ve $Y$'nin rolleri yer değiştirmiş olarak Adım 1 gereğince $X \times_S Y$ vardır.

*Adım 4. $S$ herhangi bir şemadır.* Bir $S = \bigcup_i S_i$ afin açık örtüsü alın ve $X_i = f^{-1}(S_i)$ ve $Y_i = g^{-1}(S_i)$ olsun. Adım 3 gereğince $X_i \times_{S_i} Y_i$ çarpımı vardır. Bu, $X_i$ ve $Y$'nin $S$ üzerinde bir lif çarpımıdır. Gerçekten, $a : T \to X_i$ ve $b : T \to Y$, $S$ üzerinde uyuşsun. O zaman $g(b(T)) = f(a(T)) \subseteq S_i$'dir, dolayısıyla $b(T) \subseteq Y_i$'dir. Demek ki bu ikililer, $X_i$'ye ve $Y_i$'ye giden, $S_i$ üzerinde uyuşan morfizmaların ikilileridir. $X_i$ kümeleri $X$'i örter ve Adım 1, $X \times_S Y$'yi verir.

*Madde 2.* @lem:fpr-open gereğince $p^{-1}(U) \cap q^{-1}(V)$ açık alt şeması $U \times_S V$'dir. Bu, $U \times_W V$'dir, çünkü $W$'ye giden iki morfizma, $S$'ye giden morfizmalar olarak eşit olduğunda eşittir. @lem:fpr-affine gereğince $\operatorname{Spec}(A \otimes_R B)$'dir. $z \in X \times_S Y$ olsun. $f(p(z)) = g(q(z))$ çevresinde $W$'yi, sonra $f^{-1}(W)$'nin içinde $p(z)$ çevresinde $U$'yu ve $g^{-1}(W)$'nin içinde $q(z)$ çevresinde $V$'yi seçin. O zaman $z \in p^{-1}(U) \cap q^{-1}(V)$'dir.
:::

::: lean thm:fpr-existence
:::

Kuruluş, Adım 2'den sonra bir tensör çarpımına hiç bakmaz (@fig:fpr-gluing). Her parça bir evrensel problemin çözümü olduğu ve böyle bir çözüm biricik olduğu için bütün parçalar ortak kısımlarda uyuşur. Hiçbir geçiş dönüşümü seçilmez.

::: figure fig:fpr-gluing {fig=g13-fpr-gluing width=0.95}
Bir afin taban için iki yapıştırma. Solda: her $(X_i, Y_j)$ ikilisi için bir tane olmak üzere, afin şemaların çarpımları. Ortada: sabit tutulan bir $Y_j$ için parçalar $X \times_S Y_j$'ye yapıştırılır. Sağda: bu şeritler $X \times_S Y$'ye yapıştırılır.
:::

## İlk örnekler

::: example ex:fpr-affine-spaces (Afin ve projektif uzayların çarpımları)
1. Bir $A$ halkası için, taban olarak tek terimlilerle, $A[x_1, \dots, x_m] \otimes_A A[y_1, \dots, y_n] = A[x_1, \dots, x_m, y_1, \dots, y_n]$'dir. Demek ki $\mathbb{A}^m_A \times_A \mathbb{A}^n_A = \mathbb{A}^{m + n}_A$'dır.
2. Aynı yolla $\mathbb{A}^n_{\mathbb{Z}} \times \operatorname{Spec} A = \mathbb{A}^n_A$'dır. Bu formül her $S$ şeması için anlamlıdır, dolayısıyla şunları tanımlıyoruz:
$$ \mathbb{A}^n_S = \mathbb{A}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S , \qquad \mathbb{P}^n_S = \mathbb{P}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S . $$ {#eq:fpr-spaces}
$S = \operatorname{Spec} A$ için ikincisi @def:schm-projective-space tanımının şemasıdır. $\mathbb{P}^n_{\mathbb{Z}}$'nin parçaları, aynı geçiş dönüşümleriyle, $\mathbb{P}^n_A$'nın parçalarını verir. $T \to \mathbb{A}^n_S$ $S$-morfizmaları, $T$ üzerindeki fonksiyonların $n$'lileridir.
3. Bir $k$ cismi üzerindeki $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ şeması, koordinatları $t$ ya da $1/t$ ve $u$ ya da $1/u$ olan dört $U_i \times_k U_j$ afin düzlemiyle örtülür.
:::

::: example ex:fpr-open-intersection (Ters görüntüler ve kesişimler)
$f : X \to S$ bir morfizma ve $V \subseteq S$ bir açık alt şema olsun. $X \times_S S = X$'e uygulanan @lem:fpr-open gereğince $X \times_S V$ çarpımı $f^{-1}(V)$ açık alt şemasıdır. $X = U$, $S$'nin başka bir açık alt şeması ise $U \times_S V = U \cap V$'dir. Demek ki bir açık kümenin ters görüntüsü ve iki açık kümenin kesişimi lif çarpımlarıdır. @exr:fpr-basic-intersection alıştırmasında bunu halkalarda görürsünüz.
:::

::: check chk:fpr-existence
1. İspat, $T$'nin yalnızca bir afin şema değil, herhangi bir şema olduğunu nerede kullanır?
2. $S = S_1 \cup S_2$, iki açık alt şemanın bir ayrık birleşimi, $X \to S$'nin görüntüsü $S_1$'de ve $Y \to S$'nin görüntüsü $S_2$'de olsun. $X \times_S Y$ nedir?
3. $X$ ve $Y$, bir afin taban üzerinde, $m$ ve $n$ afin açık kümeden yapıştırılsın. İspat $X \times_S Y$ için kaç afin açık küme kullanır?
4. $\mathbb{A}^1_k \times_k \mathbb{P}^1_k$'nin global fonksiyonlarını bulun.
:::
