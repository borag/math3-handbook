---
title: "Genişleme teoremi"
source: content/P4-stochastic-processes/01-kolmogorov-extension/04-kext-extension.md
source_hash: "6e3f115e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ana teorem şudur. Durum uzayı, $\mathcal{B}(S)$ Borel kümeleriyle birlikte bir $S$ Polonya uzayıdır (@def:cplt-polish), indis kümesi ise keyfîdir.

::: theorem thm:kext-extension (Kolmogorov genişleme teoremi)
$S$ bir Polonya uzayı, $T$ boş olmayan bir küme ve $(\mu_J)$, sonlu ve boş olmayan $J \subseteq T$ kümeleri için $(S^J, \mathcal{B}(S)^{\otimes J})$ uzayları üzerindeki olasılıklardan oluşan bir projektif aile olsun. O zaman $(S^T, \mathcal{B}(S)^{\otimes T})$ üzerinde şu koşulu sağlayan yalnız bir $\mu$ olasılığı vardır:
$$ \mu \circ \pi_J^{-1} = \mu_J \qquad \text{sonlu, boş olmayan her küme için: } J \subseteq T . $$ {#eq:kext-extension}
:::

::: lean thm:kext-extension
:::

Buna **Kolmogorov genişleme teoremi** (Kolmogorov's extension theorem) denir. $S = \mathbb{R}$ ve $T = \mathbb{N}$ için bu, @thm:indep-kolmogorov-extension teoremidir, çünkü $\mathbb{R}^n$ üzerindeki tutarlı bir $\nu_n$ dizisi @eq:kext-permute ve @eq:kext-remove ile bir projektif aile verir.

İspatın planı, N6'nın Lebesgue ölçüsü için izlediği plandır. Ölçülebilir silindirler, @prop:kext-cylinder-product gereğince, bir $\mathcal{A}$ cebiri oluşturur. $\mathcal{A}$ üzerinde
$$ \mu_0\big(\pi_J^{-1}(B)\big) = \mu_J(B) $$ {#eq:kext-mu0}
formülü bir fonksiyon tanımlar. $\mu_0$'ın bir ön ölçü (@def:omeas-premeasure) olduğunu gösteririz, sonra N6 onu genişletir. Zor adım sayılabilir toplamsallıktır ve $S$'nin topolojisi orada, kompakt kümeler yoluyla işe girer.

## Kütleyi kompakt kümeler taşır

::: lemma lem:kext-ulam (Ulam lemması)
$\mu$, bir $S$ Polonya uzayının Borel kümeleri üzerinde bir olasılık olsun. Her $B$ Borel kümesi ve her $\varepsilon > 0$ için $\mu(B \setminus K) < \varepsilon$ olan kompakt bir $K \subseteq B$ kümesi vardır.
:::

::: proof
$S$ üzerinde tam bir $d$ metriğini ve yoğun bir $(x_i)$ dizisini sabitleyin. Önce $\mu(S \setminus K_0) \le \varepsilon$ olan kompakt bir $K_0$ buluruz. Her $n$ için $\bar{B}(x_i, 1/n)$ kapalı yuvarları $S$'yi örter. $\mu$'nün aşağıdan sürekliliği (@thm:salg-continuity) gereğince şu koşulu sağlayan bir $k_n$ vardır:
$$ \mu\Big( \bigcup_{i \le k_n} \bar{B}(x_i, 1/n) \Big) > 1 - \varepsilon 2^{-n} . $$
$K_0$, bu sonlu birleşimlerin $n$ üzerinden kesişimi olsun. $K_0$ kapalıdır ve her $n$ için $1/n$ yarıçaplı sonlu sayıda yuvar onu örter, dolayısıyla tümüyle sınırlıdır. $S$ tam olduğundan $K_0$ kompakttır (@cor:cpt-closed-totally-bounded) ve $\mu(S \setminus K_0) \le \sum_n \varepsilon 2^{-n} = \varepsilon$'dur.

Sonra, $\mathcal{G}$ şu özellikteki $B$ Borel kümelerinin ailesi olsun: her $\varepsilon > 0$ için $F \subseteq B \subseteq G$ ve $\mu(G \setminus F) < \varepsilon$ olan kapalı bir $F$ ve açık bir $G$ vardır. Kapalı bir $F$ kümesi $\mathcal{G}$'dedir, çünkü $G_n = \{x : d(x, F) < 1/n\}$ açık kümeleri azalarak $F$'ye iner. $F \subseteq B \subseteq G$ ise $S \setminus G \subseteq S \setminus B \subseteq S \setminus F$'dir, dolayısıyla $\mathcal{G}$ tümleyen altında kapalıdır. $B_k \in \mathcal{G}$ olsun, $F_k \subseteq B_k \subseteq G_k$ ve $\mu(G_k \setminus F_k) < \varepsilon 2^{-k-1}$ olsun ve $G = \bigcup_k G_k$ olsun. Büyük bir $N$ için $F = F_1 \cup \cdots \cup F_N$ kapalı kümesi $\mu(G \setminus F) < \varepsilon$ koşulunu sağlar. Demek ki $\mathcal{G}$, kapalı kümeleri içeren bir σ-cebirdir ve Borel σ-cebiridir. O zaman bir $B$ Borel kümesi için böyle bir $F$ alın. $K = F \cap K_0$ kümesi kompakttır, $K \subseteq B$'dir ve $\mu(B \setminus K) \le \mu(B \setminus F) + \mu(S \setminus K_0) < 2 \varepsilon$'dur.
:::

::: lean lem:kext-ulam
:::

Sonlu bir $J$ için $S^J$ çarpımı, $\max_{t \in J} d(x_t, y_t)$ metriğiyle, yine bir Polonya uzayıdır. Dolayısıyla Ulam lemması her $\mu_J$'ye uygulanır. İkinci lemma, tabanları kompakt olan silindirlerin, her sonlu parça boş değilken, boş kümeye büzülemeyeceğini söyler.

::: lemma lem:kext-compact-class (Tabanları kompakt olan silindirler)
$J_1 \subseteq J_2 \subseteq \cdots$, $T$'nin sonlu alt kümeleri olsun, $K_n \subseteq S^{J_n}$ kompakt olsun ve $C_n = \pi_{J_n}^{-1}(K_n)$ olsun. Her $n$ için $C_1 \cap \cdots \cap C_n$ boş değilse $\bigcap_n C_n$ boş değildir.
:::

::: proof
$x^n \in C_1 \cap \cdots \cap C_n$ seçin. $k \le n$ için $x^n|_{J_k}$ kısıtlaması $K_k$ kompakt metrik uzayındadır. Dolayısıyla $k = 1$ için $(x^n|_{J_1})$'in bir alt dizisi yakınsar, onun bir alt dizisi $J_2$ üzerinde yakınsar ve bu böyle sürer. $(x^{n_i})$ köşegen dizisi her $J_k$ üzerinde bir $y_k$ noktasına yakınsar ve $K_k$ kapalı olduğundan $y_k \in K_k$'dir. Limitler uyuşur: $y_{k+1}|_{J_k} = y_k$. Bir $s_0 \in S$ noktasını sabitleyin; $t \in J_k$ için $y(t) = y_k(t)$ ve $\bigcup_k J_k$'nin dışındaki $t$ için $y(t) = s_0$ olsun. O zaman $y|_{J_k} = y_k \in K_k$'dir, dolayısıyla her $k$ için $y \in C_k$'dir.
:::

::: lean lem:kext-compact-class
:::

@fig:kext-compact içindeki resim iki lemmayı da iş başında gösterir.

::: figure fig:kext-compact {fig=p4-kext-compact width=1.0 panels=2}
İspatın kompakt kümeleri. (a) $J = \{t_1, t_2\}$ için $S^J$ düzleminde bir $B$ tabanı ve onun kütlesinin $\varepsilon$ kadarı dışında hepsini taşıyan kompakt bir $K \subseteq B$ kümesi. (b) Azalan $C_1 \cap \cdots \cap C_n$ silindirleri için $t_1, t_2, t_3, t_4$ anlarındaki kompakt pencereler, onların içindeki $x^n$ yolları ve bütün pencerelerden geçen bir $y$ limit yolu.
:::

## İspat

::: proof (@thm:kext-extension teoreminin ispatı)
*Adım 1: $\mu_0$ fonksiyonu.* $\pi_J^{-1}(B) = \pi_K^{-1}(C)$ olduğunu varsayın ve $L = J \cup K$ olsun. @eq:kext-proj-compose gereğince iki küme, $\pi_{LJ}^{-1}(B)$'nin ve $\pi_{LK}^{-1}(C)$'nin $\pi_L^{-1}$'idir. $\pi_L$ dönüşümü örtendir, dolayısıyla $S^L$'nin bu iki alt kümesi eşittir. @eq:kext-projective gereğince $\mu_J(B) = \mu_L(\pi_{LJ}^{-1}(B)) = \mu_L(\pi_{LK}^{-1}(C)) = \mu_K(C)$'dir, dolayısıyla @eq:kext-mu0 iyi tanımlıdır. Ayrık iki silindir, aynı bir $L$ kümesi üzerinde tabanları ayrık olan silindirlerdir, dolayısıyla $\mu_0$ toplamsaldır. Ayrıca $\mu_0(S^T) = 1$'dir.

*Adım 2: boş kümede süreklilik.* $A_n \in \mathcal{A}$ kümeleri azalsın ve her $n$ için $\mu_0(A_n) \ge \varepsilon > 0$ olsun. $\bigcap_n A_n$'nin boş olmadığını gösteririz. $A_n = \pi_{J_n}^{-1}(B_n)$ yazın. $J_1 \subseteq J_2 \subseteq \cdots$ alabiliriz, çünkü $J_n$'nin yerine $J_1 \cup \cdots \cup J_n$ koyabiliriz. $S^{J_n}$ üzerinde @lem:kext-ulam gereğince $\mu_{J_n}(B_n \setminus K_n) < \varepsilon 2^{-n-1}$ olan kompakt bir $K_n \subseteq B_n$ vardır. $C_n = \pi_{J_n}^{-1}(K_n)$ ve $D_n = C_1 \cap \cdots \cap C_n$ olsun. $k \le n$ için $A_n \subseteq A_k$ olduğundan
$$ \mu_0(A_n \setminus D_n) \le \sum_{k \le n} \mu_0(A_k \setminus C_k) = \sum_{k \le n} \mu_{J_k}(B_k \setminus K_k) < \frac{\varepsilon}{2} . $$
Dolayısıyla $\mu_0(D_n) > \varepsilon / 2$'dir ve $D_n$ boş değildir. @lem:kext-compact-class gereğince $\bigcap_n C_n$ boş değildir ve $\bigcap_n A_n$'nin içindedir.

*Adım 3: sayılabilir toplamsallık.* $A \in \mathcal{A}$, $A_1, A_2, \ldots \in \mathcal{A}$ kümelerinin ayrık birleşimi olsun. $R_n = A \setminus (A_1 \cup \cdots \cup A_n)$ kümeleri $\mathcal{A}$'dadır ve azalarak boş kümeye iner. Adım 2 gereğince $\mu_0(R_n) \to 0$'dır. Toplamsallıkla $\mu_0(A) - \sum_{j \le n} \mu_0(A_j) = \mu_0(R_n)$, dolayısıyla $\mu_0(A) = \sum_j \mu_0(A_j)$'dir. Demek ki $\mu_0$ bir ön ölçüdür.

*Adım 4: genişletme ve teklik.* @thm:omeas-extension gereğince $\mu_0$, $\sigma(\mathcal{A})$ üzerinde bir $\mu$ ölçüsüne genişler. Bu σ-cebir, @prop:kext-cylinder-product gereğince $\mathcal{B}(S)^{\otimes T}$'dir. O zaman $\mu(S^T) = 1$'dir ve @eq:kext-extension, @eq:kext-mu0 eşitliğidir. @eq:kext-extension eşitliğini sağlayan iki olasılık $\mathcal{A}$ cebiri üzerinde uyuşur, dolayısıyla @thm:pspace-law-unique gereğince eşittir.
:::

Topoloji yalnızca iki lemma yoluyla işe girer. Durum uzayı üzerinde bir koşul olmadan teorem geçersiz olabilir (@exr:kext-doob1953). Dağılımlar çekirdeklerden geldiğinde Ionescu-Tulcea teoremi hiçbir topolojiye ihtiyaç duymaz (@sec:kext-ionescu).

::: check chk:kext-extension
1. Ayrık metrikli sonlu bir $S$ kümesi için $S^J$'nin hangi alt kümeleri kompakttır? Ulam lemması o zaman ne söyler?
2. Koordinatlar bağımsız standart normal olsun ve $A_n = \{\omega \in \mathbb{R}^{\mathbb{N}} : \omega(k) > 0 \text{, şu değerler için: } k \le n\}$ olsun. $\mu_0(A_n)$'yi ve $\bigcap_n A_n$'yi bulun. Bu neden ispatın ikinci adımıyla çelişmez?
3. İspat $\pi_L$'nin örten olduğunu nerede kullanır? $S$ boşsa ne olur?
:::
