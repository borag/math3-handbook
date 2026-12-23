---
title: "Bir funktör olarak Lie cebiri"
source: content/G12-lie-groups/01-lie-groups-and-algebras/04-gliea-functor.md
source_hash: "4f4b0dae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4, Lie gruplarının bir $F$ [[lie-group-homomorphism|homomorfizmasının]] Lie cebirlerinin bir $dF_e$ homomorfizmasını verdiğini gösterdi (@thm:lgp-homomorphism). Burada yeni olan şudur: böyle bir dönüşümün rankı sabittir, dolayısıyla çekirdeği bir Lie grubudur ve birebir örten olanı bir izomorfizmadır.

$\det \colon U(n) \to U(1)$'i alın. Bunun $I$'daki diferansiyeli $\operatorname{tr} \colon \mathfrak{u}(n) \to i\mathbb{R}$'dir. $\det$'in çekirdeği $SU(n)$, $\operatorname{tr}$'nin çekirdeği $\mathfrak{su}(n)$'dir. Bu bir rastlantı değildir. Bir homomorfizma her noktanın yakınında, $e$'nin yakınında göründüğü gibi görünür.

::: proposition prop:gliea-constant-rank (Homomorfizmaların rankı sabittir) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
$F \colon G \to H$, Lie gruplarının bir homomorfizması olsun ve $\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$ olsun.

1. $F$'nin $G$'nin her noktasındaki rankı $\varphi$'nin rankıdır.
2. $F$'nin çekirdeği $G$'nin kapalı gömülü bir altmanifoldudur ve bir Lie grubudur. Lie cebiri $\ker \varphi$, boyutu $\dim G - \operatorname{rank} \varphi$'dir.
3. $F$ birebir ise $\varphi$ birebirdir ve $F$ bir daldırmadır.
:::

::: proof
1. $F(gh) = F(g)F(h)$'den $F \circ L_g = L_{F(g)} \circ F$ elde ederiz. $e$'deki diferansiyeller şunu sağlar:
$$ dF_g \circ d(L_g)_e = d(L_{F(g)})_e \circ \varphi . $$ {#eq:gliea-equivariant}
Ötelemeler difeomorfizmadır, dolayısıyla $dF_g$ ile $\varphi$'nin rankı aynı $r$ sayısıdır.
2. $K = \ker F$, bir noktanın ters görüntüsü olarak kapalıdır. $k \in K$ olsun. @thm:sie-rank-theorem gereğince $k$'de ve $e \in H$'de, $F$'nin $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$ olduğu haritalar vardır. Bu haritada $K$, $x^1, \dots, x^r$'nin değerlerinin $k$'dekilerle aynı olduğu kümedir. Demek ki $K$, boyutu $m - r$ olan gömülü bir altmanifolddur. $G$'nin çarpımı ve tersi, @thm:sie-immersed-smooth gereğince $K$'nin pürüzsüz dönüşümlerine kısıtlanır. $F$, $K$ üzerinde sabit olduğundan $T_eK \subseteq \ker \varphi$'dir ve ikisinin de boyutu $m - r$'dir. $K \to G$ içerme dönüşümü bir homomorfizmadır. Demek ki $T_eK$'nin parantezi $\mathfrak{g}$'nin parantezidir.
3. $K = \{e\}$ ise $m - r = 0$'dır. Demek ki $\varphi$ birebirdir ve 1. madde gereğince her $dF_g$ de öyledir.
:::

$\det \colon GL(n, \mathbb{R}) \to \mathbb{R}^\times$ durumu yine $SL(n, \mathbb{R})$'yi verir; bu kez $I$'dan başka noktalarda hiçbir hesap gerekmez.

::: corollary cor:gliea-bijective (Birebir örten homomorfizmalar) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
$F \colon G \to H$, Lie gruplarının birebir örten bir homomorfizması olsun ve $G$'nin topolojisinin sayılabilir bir tabanı olsun. O zaman $F$, Lie gruplarının bir izomorfizmasıdır.
:::

::: proof
@prop:gliea-constant-rank önermesinin 3. maddesi gereğince $F$ bir daldırmadır, dolayısıyla $\dim G \le \dim H$'dir. $\dim G < \dim H$ olduğunu varsayalım. $G$'nin sayılabilir bir tabanı olduğundan @prop:pou-mini-sard uygulanabilir ve $F(G)$'nin $H$ içindeki ölçüsü sıfırdır. Ama $F(G) = H$'dir ve boş olmayan bir açık kümenin ölçüsü sıfır değildir. Demek ki boyutlar eşittir ve her $dF_g$ tersinirdir. Ters fonksiyon teoremi (@thm:tgt-inverse-function) gereğince ters dönüşüm her noktanın yakınında pürüzsüzdür.
:::

G4'te her manifoldun tanım gereği sayılabilir bir tabanı vardır ve bu kitap bu kuralı korur. Sonuç, varsayımı adıyla söyler, çünkü varsayım orada iş görür. $\mathbb{R}_d$, ayrık topolojiyle birlikte $\mathbb{R}$ grubu olsun. Onu boyutu $0$ olan bir Lie grubu olarak kabul etseydik, $\mathbb{R}_d \to \mathbb{R}$ birim dönüşümü, sürekli tersi olmayan, birebir örten pürüzsüz bir homomorfizma olurdu. Birçok kitap bunu kabul eder ve o zaman varsayım gereklidir.

::: pitfall pit:gliea-same-algebra
$dF_e$ bir izomorfizma ise $F$'nin de bir izomorfizma olması gerekmez. $\rho \colon SU(2) \to SO(3)$ için diferansiyel bir izomorfizmadır, çekirdek ise $\{I, -I\}$'dır. $SO(3) \to O(3)$ içerme dönüşümü için diferansiyel $\mathfrak{so}(3)$'ün birim dönüşümüdür, dönüşüm ise örten değildir. $dF_e$'nin çekirdeği $\ker F$'nin Lie cebiridir, dolayısıyla $\ker dF_e = 0$ yalnızca $\ker F$'nin ayrık olduğunu söyler.
:::

## Bileşke ve çarpımlar

$F \colon G \to H$ ve $F' \colon H \to K$ homomorfizmaları için zincir kuralı $d(F' \circ F)_e = dF'_e \circ dF_e$ verir ve $G$'nin birim dönüşümü $\mathfrak{g}$'nin birim dönüşümüne gider. Kategorilerin dilinde $G \mapsto \mathfrak{g}$, $F \mapsto dF_e$, Lie gruplarından gerçek Lie cebirlerine giden bir funktördür. Kitabın geri kalanı ne kadar geri gidilebileceğini sorar. Hangi alt cebirler alt gruplardan gelir (Bölüm 3) ve cebirlerin hangi homomorfizmaları grupların homomorfizmalarından gelir (Bölüm 4)?

İki Lie grubunun $G \times H$ çarpımı, çarpım manifolduyla birlikte bir Lie grubudur. Lie cebiri $\mathfrak{g} \oplus \mathfrak{h}$'dir ve
$$ [(X, A), (Y, B)] = ([X, Y], [A, B]) . $$ {#eq:gliea-product}
Gerçekten de $G$ ve $H$'ye izdüşümler homomorfizmadır, dolayısıyla parantezleri korurlar ve $T_eG \oplus T_eH$'nin bir vektörü iki izdüşümüyle belirlenir.

::: example ex:gliea-u2 ($SU(2) \times U(1)$ ve $U(2)$ grupları)
$SU(2) \times U(1)$'den $U(2)$'ye giden $F(A, z) = zA$ dönüşümü bir homomorfizmadır, çünkü skalerler matrislerle değişmelidir. $(X, is) \mapsto X + isI$ diferansiyeli bir izomorfizmadır, çünkü her $Y \in \mathfrak{u}(2)$, $\big( Y - \frac{\operatorname{tr} Y}{2} I \big) + \frac{\operatorname{tr} Y}{2} I$'dır. Çekirdeğin iki elemanı vardır: $(I, 1)$ ve $(-I, -1)$. Demek ki iki grubun Lie cebirleri izomorftur. Gruplar izomorf değildir, çünkü merkezleri izomorf değildir: birincinin merkezi, iki bileşeni olan $\{I, -I\} \times U(1)$, ikincininki bir çemberdir. @exr:gliea-un-quotient alıştırması $U(n)$'yi ele alır.
:::

::: check chk:gliea-functor
1. $\mathbb{R} \to U(1)$, $t \mapsto e^{it}$ homomorfizmasının çekirdeğini ve rankını bulun ve @prop:gliea-constant-rank önermesinin 2. maddesini kontrol edin.
2. $SU(2)$'den boyutu 2 olan bir Lie grubuna giden birebir bir homomorfizma var mıdır?
3. $U(1) \times U(1)$ grubunun Lie cebiri $\mathbb{R}^2$'dir. Lie cebiri bu olan iki bağlantılı Lie grubu daha söyleyin.
:::
