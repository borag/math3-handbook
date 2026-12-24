---
title: "Lie'nin üçüncü teoremi"
source: content/G12-lie-groups/04-lie-correspondence/05-lcor-third.md
source_hash: "217bb767"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her Lie cebiri bir Lie grubundan gelir mi? $\mathfrak{gl}(n, \mathbb{R})$'nin bir alt cebiri için yanıt, @thm:lcor-subgroup gereğince evettir. Genel durumda elimizde yalnızca parantezi olan bir vektör uzayı vardır. Bu kısım grubu, cebirlerin iki büyük sınıfı için kurar. Geri kalanı için bu kitabın ispatsız ifade ettiği bir teoremi kullanıyoruz.

## Basit bağlantılı grupların yarı direkt çarpımları

$N$ ve $H$ Lie grupları, cebirleri de $\mathfrak{n}$ ve $\mathfrak{h}$ olsun. $H$, $N$ üzerinde $\alpha_h$ otomorfizmalarıyla pürüzsüz olarak etki ediyorsa $H$, $\mathfrak{n}$ üzerinde $d(\alpha_h)_e$ ile etki eder ve $\mathfrak{h}$, $\mathfrak{n}$ üzerinde $\delta(A)$ türetmeleriyle etki eder. Bunlar @prop:gliea-semidirect-algebra önermesinin verileridir. Şimdi $\delta$'dan başlıyoruz.

::: lemma lem:lcor-semidirect (Türetmelerle bir etkinin integrallenmesi) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
$N$ ve $H$ basit bağlantılı Lie grupları olsun ve $\delta \colon \mathfrak{h} \to \operatorname{Der}(\mathfrak{n})$ bir Lie cebiri homomorfizması olsun. Lie cebiri, @eq:gliea-semidirect-bracket paranteziyle $\mathfrak{n} \oplus \mathfrak{h}$ olan bir $N \rtimes H$ yarı direkt çarpımı vardır. Bu çarpım basit bağlantılıdır.
:::

::: proof
*Adım 1: $\mathfrak{n}$'nin otomorfizmaları.* $\operatorname{Der}(\mathfrak{n})$ uzayı $\mathfrak{gl}(\mathfrak{n})$'nin bir alt cebiridir. @thm:lcor-integrate gereğince $\delta$ dönüşümü, $a_{\exp A} = e^{\delta(A)}$ olan bir $a \colon H \to GL(\mathfrak{n})$, $h \mapsto a_h$ homomorfizmasına integrallenir. $D$ bir türetme ise $e^{tD}$, $\mathfrak{n}$'nin bir otomorfizmasıdır: $X, Y \in \mathfrak{n}$ için $e^{tD}[X, Y]$ ve $[e^{tD}X, e^{tD}Y]$ eğrilerinin ikisi de $u(0) = [X, Y]$ ile $u' = Du$ denklemini çözer. $H$ grubu $\exp \mathfrak{h}$ ile üretilir, dolayısıyla her $a_h$, $\mathfrak{n}$'nin bir otomorfizmasıdır.

*Adım 2: $N$'nin otomorfizmaları.* @cor:lcor-simply-connected-iso gereğince her $a_h$, $N$'nin bir $\alpha_h$ otomorfizmasına integrallenir. $\alpha_{hh'}$ ve $\alpha_h \circ \alpha_{h'}$ otomorfizmalarının diferansiyeli aynıdır, yani $a_ha_{h'}$'dür, dolayısıyla bu otomorfizmalar eşittir.

*Adım 3: $(h, n) \mapsto \alpha_h(n)$ dönüşümü pürüzsüzdür.* $O$, $0$'ın $\mathfrak{n}$ içinde, $\exp$'in difeomorf olarak açık bir $W \subseteq N$ kümesi üzerine gönderdiği bir açık komşuluğu olsun. $\alpha_h(\exp X) = \exp(a_hX)$'tir ve bu, $(h, X)$'in pürüzsüz bir fonksiyonudur. Demek ki dönüşüm $H \times W$ üzerinde pürüzsüzdür. $n_0 \in N$ olsun. $N$ bağlantılı olduğundan, $w_i \in W$ ya da $w_i^{-1} \in W$ olmak üzere $n_0 = w_1 \cdots w_m$'dir. $w \in W$ olmak üzere $n = n_0w$ için
$$ \alpha_h(n) = \alpha_h(w_1) \cdots \alpha_h(w_m) \, \alpha_h(n_0^{-1}n) . $$
Her çarpan, $H \times n_0W$ üzerinde $(h, n)$'nin pürüzsüz bir fonksiyonudur.

*Adım 4.* Demek ki $N \rtimes H$ tanımlıdır (@def:gliea-semidirect). @prop:gliea-semidirect-algebra gereğince Lie cebirinin parantezi, $\frac{d}{dt}\big|_{t = 0} \, a_{\exp tA} = \delta(A)$ türetmeleriyle, lemmadaki parantezdir. Manifold $N \times H$'dir, dolayısıyla basit bağlantılıdır.
:::

## Teorem

::: theorem thm:lcor-lie-third (Lie'nin üçüncü teoremi) {lean="none: the proof needs the theorem of Ado, which Mathlib does not have"}
$\mathfrak{g}$ sonlu boyutlu bir gerçek Lie cebiri olsun. Lie cebiri $\mathfrak{g}$'ye izomorf olan basit bağlantılı bir Lie grubu vardır ve bu grup izomorfizma farkıyla biriciktir.
:::

Bu teoreme **Lie'nin üçüncü teoremi** (Lie's third theorem) denir. Tekliği @cor:lcor-simply-connected-iso verir. Varlığı iki durumda tam olarak ispatlıyoruz: $\mathfrak{g}$'nin merkezi $0$ ise ve $\mathfrak{g}$ [[solvable-lie-algebra|çözülebilir]] ise. Birinci durum bütün yarı basit cebirleri içerir. Genel durum, A9'un @sec:ssla-limits kısmında ispatsız ifade ettiği Ado teoremini kullanır: karakteristiği $0$ olan bir cisim üzerinde sonlu boyutlu her Lie cebirinin sonlu boyutlu, sadık bir temsili vardır.

::: proof
*Durum 1: merkez $0$'dır.* $\operatorname{ad} \colon \mathfrak{g} \to \mathfrak{gl}(\mathfrak{g})$'nin çekirdeği merkezdir (@prop:lalg-adjoint). Demek ki $\mathfrak{g}$, $GL(\mathfrak{g})$'nin Lie cebiri olan $\mathfrak{gl}(\mathfrak{g})$'nin $\operatorname{ad} \mathfrak{g}$ alt cebirine izomorftur. @thm:lcor-subgroup gereğince $GL(\mathfrak{g})$'nin, cebiri $\operatorname{ad} \mathfrak{g}$ olan bağlantılı bir $G_1$ Lie alt grubu vardır. Bunun evrensel örtü grubu basit bağlantılıdır ve cebiri aynıdır.

*Durum 2: $\mathfrak{g}$ çözülebilirdir.* $\dim \mathfrak{g}$ üzerinden tümevarım kullanıyoruz. $\mathfrak{g} = 0$ için yalnız bir elemanı olan grubu alın. $\mathfrak{g} \ne 0$ olsun. $\mathfrak{g}$ çözülebilir olduğundan $[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$'dir. $\mathfrak{n}$, $[\mathfrak{g}, \mathfrak{g}]$'yi içeren ve koboyutu $1$ olan bir alt uzay olsun ve $x \notin \mathfrak{n}$ olmak üzere $x \in \mathfrak{g}$ olsun. O zaman $[\mathfrak{g}, \mathfrak{n}] \subseteq [\mathfrak{g}, \mathfrak{g}] \subseteq \mathfrak{n}$'dir, dolayısıyla $\mathfrak{n}$ bir idealdir ve çözülebilirdir (@prop:nsol-solvable-closed). Tümevarımla, cebiri $\mathfrak{n}$ olan basit bağlantılı bir $N$ grubu vardır. $\delta \colon \mathbb{R} \to \operatorname{Der}(\mathfrak{n})$, $\mathfrak{n}$'ye kısıtlanmış $\delta(s) = s \operatorname{ad} x$ olsun. @lem:lcor-semidirect gereğince, cebiri $\mathfrak{n} \oplus \mathbb{R}$ olan basit bağlantılı bir $N \rtimes \mathbb{R}$ grubu vardır; parantezi şudur:
$$ [(X, s), (Y, t)] = ([X, Y] + s[x, Y] - t[x, X], \, 0) . $$
Bu, $X + sx$ ile $Y + tx$'in $\mathfrak{g}$ içindeki parantezidir. Demek ki $(X, s) \mapsto X + sx$, bu cebirden $\mathfrak{g}$'ye bir izomorfizmadır.

*Genel durum, Ado teoreminden.* $\mathfrak{g}$'nin sonlu boyutlu bir $V$ gerçek uzayı üzerindeki sadık bir temsili, $\mathfrak{g}$'yi $\mathfrak{gl}(V)$'nin bir alt cebirine izomorf yapar. $GL(\mathfrak{g})$'nin yerine $GL(V)$ alarak 1. durumdaki gibi devam edin.
:::

2\. durumun ispatı daha fazlasını gösterir. Her adımda manifold $N \times \mathbb{R}$'dir. Demek ki cebiri çözülebilir ve boyutu $d$ olan basit bağlantılı bir Lie grubu $\mathbb{R}^d$'ye difeomorftur.

::: pitfall pit:lcor-ado (Ado teoreminin söylemediği)
Ado teoremi sonlu boyutlu her *cebiri* bir matris cebiri yapar. Basit bağlantılı *grubu* bir matris grubu yapmaz. İspattaki $GL(V)$'nin alt grubunun cebiri doğru cebirdir, ama evrensel örtü grubunun hiçbir sadık temsili olmayabilir. Kısım 4.7'de bir örnek vardır.
:::

## Cebiri aynı olan bütün bağlantılı gruplar

::: corollary cor:lcor-equivalence (Cebiri verilen gruplar) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
$G$, Lie cebiri $\mathfrak{g}$ olan basit bağlantılı bir Lie grubu olsun.

1. $\Gamma$, $G$'nin merkezinin ayrık bir alt grubu ise $G/\Gamma$, Lie cebiri $\mathfrak{g}$'ye izomorf olan bağlantılı bir Lie grubudur ve $\pi_1(G/\Gamma) \cong \Gamma$'dır. Lie cebiri $\mathfrak{g}$'ye izomorf olan her bağlantılı Lie grubu bunlardan birine izomorftur.
2. Böyle iki $G/\Gamma$ ve $G/\Gamma'$ grubu, ancak ve ancak $G$'nin $f(\Gamma) = \Gamma'$ olan bir $f$ otomorfizması varsa izomorftur.
3. $f \mapsto df_e$, $G$'nin otomorfizmalarının $\operatorname{Aut}(G)$ grubundan $\operatorname{Aut}(\mathfrak{g})$'ye bir izomorfizmadır.
:::

::: proof
1\. Ayrık bir alt grup kapalıdır ve $\Gamma$ merkezî olduğundan normaldir. @cor:gsub-quotient-group gereğince $G/\Gamma$ bölüm grubu bir Lie grubudur ve $q \colon G \to G/\Gamma$ izdüşümü, diferansiyelinin çekirdeği $0$ olan ve diferansiyeli örten olan bir homomorfizmadır. Demek ki $q$, $G/\Gamma$'nın evrensel örtüsüdür ve $\pi_1(G/\Gamma) \cong \ker q = \Gamma$'dır (@thm:lcor-universal-cover-group). Tersine, $G'$, bir $\varphi \colon \mathfrak{g} \to \mathfrak{g}'$ izomorfizması olan bağlantılı bir Lie grubu olsun. $\varphi$ bir $F \colon G \to G'$ homomorfizmasına integrallenir. @lem:lcor-covering-hom gereğince $F$ örtendir ve $\Gamma$ çekirdeği ayrık ve merkezîdir. İndüklenen $G/\Gamma \to G'$ dönüşümü Lie gruplarının birebir örten bir homomorfizmasıdır, dolayısıyla bir izomorfizmadır (@cor:gliea-bijective).

2\. $q$ ve $q'$ iki izdüşüm olsun. $f(\Gamma) = \Gamma'$ ise $q' \circ f$'nin çekirdeği $\Gamma$'dır ve bu dönüşüm bir $G/\Gamma \to G/\Gamma'$ izomorfizması indükler. Tersine, $F \colon G/\Gamma \to G/\Gamma'$ bir izomorfizma olsun. $\mathfrak{g}$'nin $(dq'_e)^{-1} \circ dF \circ dq_e$ izomorfizması $G$'nin bir $f$ otomorfizmasına integrallenir. $q' \circ f$ ve $F \circ q$ homomorfizmalarının diferansiyeli aynıdır, dolayısıyla eşittirler. Çekirdekleri $f^{-1}(\Gamma')$ ve $\Gamma$'dır.

3\. Bu, $H = G$ için @cor:lcor-simply-connected-iso sonucudur, teklik de @thm:lcor-integrate teoremindendir.
:::

Demek ki cebiri $\mathfrak{g}$ olan bağlantılı grupları listelemek için üç şeye ihtiyacımız vardır: basit bağlantılı grup, onun merkezi ve $\operatorname{Aut}(\mathfrak{g})$'nin merkezin ayrık alt grupları üzerindeki etkisi.

::: example ex:lcor-so4-groups (Cebiri $\mathfrak{so}(4)$ olan gruplar)
@thm:lcor-low-rank içinde, $SU(2) \times SU(2)$'nin $SO(4)$'ün evrensel örtü grubu olduğunu ve çekirdeğin $\{(1, 1), (-1, -1)\}$ olduğunu göreceğiz. Bu yüzden $G = SU(2) \times SU(2)$ olsun. Merkezi $\{1, -1\} \times \{1, -1\}$'dir (@ex:gliea-center-sun). Bu grubun beş alt grubu vardır. Bunlar @fig:lcor-groups içinde gösterilen beş bölüm grubunu verir:

| $\Gamma$ | $G/\Gamma$ |
| --- | --- |
| $\{(1, 1)\}$ | $SU(2) \times SU(2)$ |
| $\{(1, 1), (-1, 1)\}$ | $SO(3) \times SU(2)$ |
| $\{(1, 1), (1, -1)\}$ | $SU(2) \times SO(3)$ |
| $\{(1, 1), (-1, -1)\}$ | $SO(4)$ |
| merkez | $SO(3) \times SO(3)$ |

$G$'nin $(p, q) \mapsto (q, p)$ otomorfizması ikinci alt grubu üçüncüye götürür, dolayısıyla bu iki grup izomorftur. Hiçbir otomorfizma dördüncü alt grubu ikinciye ya da üçüncüye götürmez. Bunu görmek için, $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$'nin tam iki basit ideali, yani iki toplam terimi olduğuna dikkat edin (@thm:kill-simple-ideals). Demek ki $G$'nin bir otomorfizması $SU(2) \times \{1\}$ ve $\{1\} \times SU(2)$ alt gruplarını ya korur ya da yerlerini değiştirir. O zaman merkezin, bunlardan birinin içinde olan ve birim elemandan farklı elemanlarının $\{(-1, 1), (1, -1)\}$ kümesini korur. Dolayısıyla $(-1, -1)$'i sabit bırakır.

Demek ki izomorfizma farkıyla, cebiri $\mathfrak{so}(4)$ olan tam dört bağlantılı Lie grubu vardır. $SO(4)$ ve $SO(3) \times SU(2)$ gruplarının ikisinin de temel grubu iki elemanlıdır, ama bu gruplar izomorf değildir.
:::

::: figure fig:lcor-groups {fig=g12-lcor-groups width=1.0}
Cebiri $\mathfrak{so}(4)$ olan gruplar. Her çizgi, üstteki gruptan alttaki gruba iki yapraklı bir örtüdür. Her grubun yanında, $SU(2) \times SU(2)$'nin merkezinin $\Gamma$ alt grubu vardır; burada $\pm$, $\pm 1$ elemanı yerine kullanılır. Kesikli çizginin birleştirdiği iki grup izomorftur.
:::

::: example ex:lcor-axb (Cebiri $x \mapsto ax + b$'ninki olan gruplar)
$\mathfrak{g}$'nin tabanı, $[x, y] = y$ olmak üzere $x, y$ olsun. @prop:lalg-dim-two gereğince bu, izomorfizma farkıyla, boyutu $2$ olan ve değişmeli olmayan biricik gerçek Lie cebiridir. 2\. durumun kurulumu, çarpımı şu olan $\mathbb{R} \rtimes \mathbb{R}$ grubunu verir:
$$ (b, s)(b', s') = (b + e^sb', \, s + s') . $$
Bu, gerçek sayı doğrusunun $x \mapsto e^sx + b$ dönüşümlerinin grubudur. Basit bağlantılıdır. Merkezin bir $(b, s)$ elemanı, bütün $b'$ ve $s'$ için $b + e^sb' = b' + e^{s'}b$ eşitliğini sağlar. $b' = 0$ için bu $b = 0$ verir ve o zaman $e^s = 1$'dir. Demek ki merkez aşikârdır ve @cor:lcor-equivalence gereğince bu, cebiri $\mathfrak{g}$ olan biricik bağlantılı Lie grubudur.
:::

::: check chk:lcor-third
1. Hangi bağlantılı Lie gruplarının Lie cebiri $\mathbb{R}$'dir?
2. 2\. durumun ispatı $\mathfrak{g}$'nin çözülebilir olduğunu nerede kullanır?
3. $G$, merkezi $\{e\}$ olan bağlantılı bir Lie grubu olsun ve $\mathfrak{g}$ onun cebiri olsun. $G$ bir matris grubu mudur?
:::
