---
title: "Kompakt bağlantılı grupların yapısı"
source: content/G12-lie-groups/10-compact-classification/02-ccls-structure.md
source_hash: "5842ab82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U(2)$ grubu bir simit ile $SU(2)$'nin çarpımı değildir, ama hemen hemen öyledir. Her üniter matris, $z$ bir skaler ve $k \in SU(2)$ olmak üzere $zk$'dır ve yalnızca $(z, k)$ ile $(-z, -k)$ çiftleri aynı matrisi verir. Demek ki $U(2) = (U(1) \times SU(2))/\{\pm(1, I)\}$'dır. Bu kısım, her kompakt bağlantılı grubun böyle bir biçimi olduğunu ispatlar. Ana adım Weyl teoremidir: bir kompakt bağlantılı grubun Lie cebirinin merkezi $0$ ise evrensel örtü grubu kompakttır.

## İki lemma

::: lemma lem:ccls-pi1-generated (Sonlu üreteçli temel gruplar) {lean="none: Mathlib has the fundamental group of a space, but not this result for compact manifolds"}
$M$ bir kompakt bağlantılı manifold olsun. O zaman $\pi_1(M)$ grubu sonlu üreteçlidir.
:::

::: proof
$p \colon \widetilde M \to M$ evrensel örtü, $\Gamma \cong \pi_1(M)$ de onun güverte dönüşümlerinin grubu olsun. Bu grup her lifin noktalarını geçişli olarak permüte eder (@thm:covr-deck-group). $\widetilde M$'nin her noktasının, kapanışı kompakt olan açık bir komşuluğu vardır. Bu komşulukların görüntüleri açıktır ve $M$'yi örter, dolayısıyla sonlu sayıda tanesi de örter. $U$ bu sonlu sayıda komşuluğun birleşimi olsun. O zaman $\overline U$ kompakttır, $p(U) = M$'dir ve $\gamma \in \Gamma$ olan $\gamma U$ kümeleri $\widetilde M$'yi örter. $S = \{\gamma \in \Gamma : \gamma U \cap U \ne \varnothing\}$ olsun.

*$S$ sonludur.* Birbirinden farklı sonsuz sayıda $\gamma_n \in S$ olduğunu varsayalım. $\gamma_nx_n \in U$ olan $x_n \in U$ seçin. Bir alt diziye geçtikten sonra $\overline U$'da $x_n \to x$ ve $\gamma_nx_n \to y$ olur. $p(\gamma_nx_n) = p(x_n)$ olduğundan $p(x) = p(y)$ elde ederiz, dolayısıyla bir $\delta \in \Gamma$ ile $y = \delta x$'tir. $V$, $x$'in, üzerinde $p$'nin birebir olduğu açık bir komşuluğu olsun. Büyük $n$ için $x_n$ ve $\delta^{-1}\gamma_nx_n$ noktalarının ikisi de $V$'dedir ve $p$'nin bu iki noktadaki değeri aynıdır. Demek ki $\delta^{-1}\gamma_nx_n = x_n$'dir. Sabit noktası olan bir güverte dönüşümü birim dönüşümdür, dolayısıyla bütün büyük $n$'ler için $\gamma_n = \delta$'dır. Bu bir çelişkidir.

*$S$, $\Gamma$'yı üretir.* $\Gamma'$, $S$'nin ürettiği alt grup olsun. $\bigcup_{\gamma \in \Gamma'}\gamma U$ ve $\bigcup_{\gamma \notin \Gamma'}\gamma U$ açık kümeleri $\widetilde M$'yi örter. Ortak bir noktaları olsaydı $\gamma' \in \Gamma'$, $\gamma \notin \Gamma'$ ve $u, u' \in U$ ile $\gamma'u = \gamma u'$ olurdu. O zaman $\gamma'^{-1}\gamma \in S$'dir, dolayısıyla $\gamma \in \Gamma'$'dür; bu bir çelişkidir. Demek ki iki küme ayrıktır. $\widetilde M$ bağlantılı olduğundan ve birinci küme boş olmadığından ikincisi boştur. Demek ki $\Gamma' = \Gamma$'dır.
:::

İkinci lemma için $T$, bir $G$ kompakt bağlantılı grubunun maksimal simidi olsun. $\mathbb{Z}\Phi \subseteq X^*(T)$ köklerin ürettiği kafes olsun ve
$$ P = \{ \lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ şunların her biri için: } \alpha \in \Phi \} . $$ {#eq:ccls-weight-lattice}
$\mathfrak{g}$'nin merkezi $0$ ise $\Phi$, $\mathfrak{g}_{\mathbb{C}}$'nin kök sistemidir (@prop:mtor-roots-a9) ve $P$ onun ağırlık kafesidir (@def:hwm-weight-lattice).

::: lemma lem:ccls-center-bound (Merkez ve kafesler) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$G$, $T$ maksimal simidi olan bir kompakt bağlantılı Lie grubu olsun.

1. $Z(G)$, $\operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$ grubuna izomorftur.
2. $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$'dir. $\mathfrak{g}$'nin merkezi $0$ ise $\mathbb{Z}\Phi$'nin $P$'deki indeksi sonludur ve $|Z(G)|$, $\mathbb{Z}\Phi$'nin $X^*(T)$'deki indeksidir. Demek ki $|Z(G)| \le [P : \mathbb{Z}\Phi]$'dir.
:::

::: proof
*Madde 1.* Bir $t \in T$ elemanı $X^*(T)$'den $U(1)$'e $\lambda \mapsto e^\lambda(t)$ homomorfizmasını verir. $T = U(1)^r$ için $X^*(T) \cong \mathbb{Z}^r$'dir ve $t = (t_1, \dots, t_r)$, taban üzerindeki değerleri $t_1, \dots, t_r$ olan homomorfizmaya gider. Böylece $T$'den $\operatorname{Hom}(X^*(T), U(1))$'e bir izomorfizma elde ederiz. @eq:mtor-center-roots gereğince $t$ ancak ve ancak her $\alpha \in \Phi$ için $e^\alpha(t) = 1$ ise merkezîdir. Bu, $t$'nin homomorfizmasının $\mathbb{Z}\Phi$ üzerinde $1$ olması demektir. Böyle homomorfizmalar $X^*(T)/\mathbb{Z}\Phi$ bölüm grubunun homomorfizmalarıdır.

*Madde 2.* Kökler tanım gereği $X^*(T)$'nin elemanlarıdır. @thm:mtor-su2-root gereğince her $\alpha^\vee$, $X_*(T)$'dedir ve $X^*(T)$'nin elemanlarının $X_*(T)$ üzerindeki değerleri tam sayıdır. Demek ki $X^*(T) \subseteq P$'dir. $\mathfrak{g}$'nin merkezi $0$ ise indeks @prop:hwm-index gereğince sonludur. Sonlu değişmeli bir $A$ grubu devirli grupların bir toplamıdır, dolayısıyla $\operatorname{Hom}(A, U(1))$'in $|A|$ elemanı vardır.
:::

## Sonlu örtüler üzerine Weyl teoremi

::: theorem thm:ccls-weyl-finite (Evrensel örtü üzerine Weyl teoremi) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
$G$, Lie cebirinin merkezi $0$ olan bir kompakt bağlantılı Lie grubu olsun. O zaman $\pi_1(G)$ ve $Z(G)$ sonludur ve $\widetilde G$ evrensel örtü grubu kompakttır.
:::

::: proof
@lem:ccls-center-bound içindeki sınır, cebiri $\mathfrak{g}$ olan her kompakt bağlantılı grup için geçerlidir. $\pi_1(G)$ sonsuz olsaydı merkezleri istenildiği kadar büyük olan böyle gruplar olurdu.

$\Gamma \subseteq \widetilde G$, $\widetilde G \to G$ örtüsünün çekirdeği olsun. $\Gamma$ ayrık bir merkezî alt gruptur ve $\pi_1(G)$'ye izomorftur (@thm:lcor-universal-cover-group). @lem:ccls-pi1-generated gereğince değişmeli $\Gamma$ grubu sonlu üreteçlidir. Demek ki devirli grupların sonlu bir toplamıdır (@thm:snf-structure). $\Gamma$'nın sonsuz olduğunu varsayalım. O zaman devirli gruplardan biri $\mathbb{Z}$'dir, dolayısıyla her $m \ge 1$ için indeksi $m$ olan bir $\Gamma_m \subseteq \Gamma$ alt grubu vardır. $G_m = \widetilde G/\Gamma_m$, Lie cebiri $\mathfrak{g}$ olan bağlantılı bir Lie grubudur ve $G_m \to G$, $m$ yapraklı bir örtüdür. Kompakt bir uzaya sonlu yapraklı bir örtü dönüşümü olan bir uzay kompakttır. Demek ki $G_m$ kompakttır ve merkezi, $m$ elemanlı $\Gamma/\Gamma_m$'yi içerir.

$\mathfrak{g}$'nin maksimal değişmeli bir $\mathfrak{t}$ alt cebirini sabit tutalım. @prop:mtor-maximal gereğince bu, her $G_m$'de bir maksimal simidin Lie cebiridir. Kökler, eş kökler ve $P$ yalnızca $\mathfrak{t} \subseteq \mathfrak{g}$'ye bağlıdır, dolayısıyla $[P : \mathbb{Z}\Phi]$ sayısı bütün $m$'ler için aynıdır. @lem:ccls-center-bound gereğince bütün $m$'ler için $m \le [P : \mathbb{Z}\Phi]$ elde ederiz. Bu bir çelişkidir. Demek ki $\Gamma$ sonludur ve $\widetilde G$ kompakttır, çünkü $G$'yi $|\Gamma|$ yaprakla örter. $G$'nin merkezi @lem:ccls-center-bound gereğince sonludur.
:::

$U(1)$ için teorem geçersizdir: evrensel örtü grubu $\mathbb{R}$'dir. Demek ki merkez $0$ olmalıdır.

## Yapı teoremi

::: theorem thm:ccls-structure (Kompakt bağlantılı grupların yapısı) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
$G$ bir kompakt bağlantılı Lie grubu olsun ve @eq:mtor-split içindeki gibi $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ olsun. $A$, $Z(G)$'nin birim bileşeni, $\widetilde S$ ise Lie cebiri $\mathfrak{s}$ olan basit bağlantılı Lie grubu olsun.

1. $A$, Lie cebiri $\mathfrak{z}$ olan bir simittir ve $\widetilde S$ kompakttır.
2. $p \colon \widetilde S \to G$, türevi $\mathfrak{s} \subseteq \mathfrak{g}$ olan homomorfizma olsun. $m \colon A \times \widetilde S \to G$, $m(a, k) = a\,p(k)$ dönüşümü örten bir homomorfizmadır ve bir örtü dönüşümüdür. Çekirdeği olan $\Gamma$ sonludur ve merkezîdir. Demek ki
$$ G \cong (A \times \widetilde S)/\Gamma . $$ {#eq:ccls-structure}
3. $p(\widetilde S)$, $[G, G]$ komütatör alt grubudur. Demek ki $[G, G]$, Lie cebiri $\mathfrak{s}$ olan kapalı bağlantılı bir alt gruptur ve $G = A \cdot [G, G]$'dir.
:::

::: proof
*Madde 1.* $Z(G)$, $G$'de kapalıdır ve Lie cebiri $\mathfrak{z}$'dir (@cor:gliea-center). Demek ki $A$ kompakt, bağlantılı, değişmeli bir Lie grubudur; bu da bir simittir. $\mathfrak{s}$'nin Killing formu negatif tanımlıdır. @thm:lhaa-compact-algebra gereğince cebiri $\mathfrak{s}$ olan bir kompakt Lie grubu vardır; onun birim bileşenini alırız. Bunun Lie cebirinin merkezi $0$'dır. Demek ki evrensel örtü grubu olan $\widetilde S$, @thm:ccls-weyl-finite gereğince kompakttır.

*Madde 2.* $p$ homomorfizması @thm:lcor-integrate gereğince vardır. $A$ merkezî olduğundan $m$ bir homomorfizmadır. Türevi, $\mathfrak{z} \oplus \mathfrak{s}$'den $\mathfrak{g}$'ye $(Z, X) \mapsto Z + X$ dönüşümüdür ve birebir örtendir. @lem:lcor-covering-hom gereğince $m$ örtendir ve çekirdeği ayrık ve merkezî olan bir örtü dönüşümüdür. Kompakt $A \times \widetilde S$ grubunun ayrık kapalı bir alt grubu sonludur.

*Madde 3.* $K = p(\widetilde S)$ olsun. Kompakttır, dolayısıyla kapalıdır ve Lie cebiri $\mathfrak{s}$'dir. 2. maddeye göre, $A$ merkezî olmak üzere $G = AK$'dır, dolayısıyla $[G, G] = [K, K] \subseteq K$'dır. Öteki kapsama için $K$'nin komütatörlerle üretildiğini gösteririz. $\alpha \in \Phi$ olan $\varphi_\alpha(SU(2))$ görüntüleri (@thm:mtor-su2-root) $K$'dedir. Lie cebirleri $\mathfrak{s}$'yi gerer, çünkü $i\alpha^\vee$ elemanları $\mathfrak{t}_{\mathfrak{s}}$'yi $\mathbb{R}$ üzerinde gerer ve kök uzayları gerisini verir. $X_1, \dots, X_d$, $\mathfrak{s}$'nin bu cebirlerden alınmış bir tabanı olsun. $(t_1, \dots, t_d) \mapsto \exp(t_1X_1) \cdots \exp(t_dX_d)$ dönüşümünün $0$'daki türevi birebir örtendir, dolayısıyla görüntüsü $e$'nin $K$'deki bir komşuluğunu içerir. $K$ bağlantılı olduğundan $\varphi_\alpha(SU(2))$ alt grupları $K$'yi üretir. $SU(2)$'nin bir elemanı bir $d(2t)$'ye eşleniktir. @eq:mtor-j içindeki $J$ matrisi ile $Jd(t)^{-1}J^{-1} = d(t)$'dir, dolayısıyla $d(2t) = d(t)Jd(t)^{-1}J^{-1}$ bir komütatördür. Demek ki $K \subseteq [G, G]$'dir.
:::

::: corollary cor:ccls-semisimple (Kompakt yarı basit gruplar) {lean="none: the proof needs the theorem of Weyl on the universal covering, which this library has not stated yet"}
Bir $G$ kompakt bağlantılı Lie grubu için şunlar denktir: $\mathfrak{g}$'nin merkezi $0$'dır; $Z(G)$ sonludur; $\pi_1(G)$ sonludur; $G = [G, G]$'dir. Böyle bir gruba yarı basit denir.
:::

::: proof
$\mathfrak{z} = 0$ ise merkez ve $\pi_1(G)$ @thm:ccls-weyl-finite gereğince sonludur, @thm:ccls-structure gereğince de $G = [G, G]$'dir. Şimdi $\mathfrak{z} \ne 0$ olsun. O zaman $Z(G)$, $A \ne \{e\}$ simidini içerir. $[G, G]$ grubunun boyutu $G$'ninkinden küçüktür. $\mathfrak{z} \times \widetilde S$ ise $G$'yi örten ve kompakt olmayan basit bağlantılı bir gruptur. Demek ki örtünün sonsuz sayıda yaprağı vardır ve $\pi_1(G)$ sonsuzdur.
:::

Bu kurala göre aşikâr grup yarı basittir.

::: example ex:ccls-unitary-structure (Üniter gruplar)
$G = U(n)$ için $\mathfrak{z} = i\mathbb{R}I$ ve $\mathfrak{s} = \mathfrak{su}(n)$'dir. Demek ki $A$ skalerlerin grubudur ve $\widetilde S = SU(n)$'dir. $m(z, k) = zk$'nın çekirdeği, $\zeta^n = 1$ olan $(\zeta^{-1}, \zeta I)$ çiftlerinden oluşur. Demek ki $U(n) \cong (U(1) \times SU(n))/(\mathbb{Z}/n)$'dir. $n = 2$ için örtüyü @fig:ccls-structure içindeki kafeslerde görürüz. $i\mathfrak{t}$'de $\operatorname{diag}(x, y)$ için $(x, y)$ yazarız. $U(2)$'nin eş karakterleri $\mathbb{Z}^2$'nin noktalarıdır. $U(1) \times SU(2)$'nin eş karakterleri, $(1, 1)$ ve $(1, -1)$'in tam sayı katsayılı bileşimleridir. Bunlar indeksi $2$ olan bir alt kafes oluşturur ve $2$, çekirdeğin mertebesidir.
:::

::: figure fig:ccls-structure {fig=g12-ccls-structure width=1.0}
$U(2)$'nin $i\mathfrak{t}$ düzlemindeki eş karakterler. Solda: $\mathbb{R} \times SU(2)$ evrensel örtü grubunun yalnızca $(1, -1)$ eş kökünün katları vardır; bunlar dolu noktalardır. Ortada: $U(1) \times SU(2)$. Sağda: $\mathbb{Z}^2$'nin bütün noktalarıyla $U(2)$. Nokta ne kadar çoksa grup o kadar küçüktür.
:::

::: check chk:ccls-structure
1. $SO(4)$'ü @eq:ccls-structure biçiminde yazın. $A$, $\widetilde S$ ve $\Gamma$ nedir?
2. @lem:ccls-pi1-generated neden $M$'nin kompakt olmasını gerektirir? Temel grubu sonlu üreteçli olmayan bağlantılı bir yüzey verin.
3. $G = U(n)$ için $[G, G]$ nedir?
:::
