---
title: "Bir homomorfizmanın integrallenmesi"
source: content/G12-lie-groups/04-lie-correspondence/04-lcor-integrate.md
source_hash: "e96481fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ ve $H$ Lie grupları olsun ve $\varphi \colon \mathfrak{g} \to \mathfrak{h}$, bunların Lie cebirlerinin bir homomorfizması olsun. $dF_e = \varphi$ olan bir $F \colon G \to H$ homomorfizması arıyoruz. Fikir, $F$'nin grafiğini aramaktır. Bir homomorfizmanın [[graph-of-function|grafiği]] $G \times H$'nin bir alt grubudur ve Kısım 4.2 alt cebirlerden alt gruplar yapar. @fig:lcor-graph iki örnek gösterir.

::: figure fig:lcor-graph {fig=g12-lcor-graph width=1.0}
$\mathbb{R} \times U(1)$ ve $U(1) \times U(1)$ içinde grafikler; açılar tam tur birimiyle çizilmiştir. (a) $c = 3/2$ olmak üzere $t \mapsto e^{2\pi ict}$'nin grafiği, her $t \in \mathbb{R}$ üzerinde yalnız bir noktası olan bir $K$ alt grubudur. (b) Çember üzerinde aynı alt cebir, her $e^{2\pi it}$ üzerinde iki noktası olan kapalı bir eğri verir. Demek ki bu, çemberden çıkan bir dönüşümün grafiği değildir.
:::

::: theorem thm:lcor-integrate (Homomorfizmaların integrallenmesi) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
$G$ basit bağlantılı bir Lie grubu ve $H$ bir Lie grubu olsun, Lie cebirleri de $\mathfrak{g}$ ve $\mathfrak{h}$ olsun. Her $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ Lie cebiri homomorfizması için $dF_e = \varphi$ olan yalnız bir $F \colon G \to H$ Lie grubu homomorfizması vardır.
:::

$\varphi$'den $F$'ye geçiş adımına **Lie cebiri homomorfizmasının integrallenmesi** (integration of a Lie algebra homomorphism) denir. $\varphi$'nin $F$'ye integrallendiğini ve $F$'nin $\varphi$'nin integrali olduğunu söyleriz.

::: proof
$G$ grubu bağlantılıdır, dolayısıyla en çok bir $F$ vardır (@thm:lgp-homomorphism).

$G \times H$'nin Lie cebiri, @eq:gliea-product paranteziyle $\mathfrak{g} \oplus \mathfrak{h}$'dir. $\mathfrak{k} = \{ (X, \varphi(X)) : X \in \mathfrak{g} \}$ grafiği bir alt cebirdir, çünkü
$$ [(X, \varphi(X)), (Y, \varphi(Y))] = ([X, Y], [\varphi(X), \varphi(Y)]) = ([X, Y], \varphi([X, Y])) . $$
$K$, $G \times H$'nin, cebiri $\mathfrak{k}$ olan bağlantılı Lie alt grubu olsun (@thm:lcor-subgroup). $K$'nin içerme dönüşümü pürüzsüz olduğundan iki izdüşüm, $\pi_G \colon K \to G$ ve $\pi_H \colon K \to H$ Lie grubu homomorfizmalarına kısıtlanır. $\pi_G$'nin diferansiyeli $(X, \varphi(X)) \mapsto X$'tir ve bu, $\mathfrak{k}$'den $\mathfrak{g}$'ye birebir örtendir. $K$ bağlantılı ve $G$ basit bağlantılı olduğundan $\pi_G$ bir izomorfizmadır (@lem:lcor-covering-hom). $F = \pi_H \circ \pi_G^{-1}$ alın. Bu bir Lie grubu homomorfizmasıdır ve diferansiyeli $X \mapsto (X, \varphi(X)) \mapsto \varphi(X)$'tir.
:::

@fig:lcor-graph, basit bağlantılı bir $G$ gerektiren adımı gösterir. $\pi_G$ örtüsü her zaman vardır, ama bir çember üzerinde birden çok yaprağı olabilir.

::: corollary cor:lcor-simply-connected-iso (Cebirleri aynı olan basit bağlantılı gruplar) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
$G$ ve $H$ basit bağlantılı Lie grupları olsun. Her $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ izomorfizması bir $F \colon G \to H$ izomorfizmasına integrallenir.
:::

::: proof
$\varphi$, $F$'ye ve $\varphi^{-1}$, $F' \colon H \to G$'ye integrallensin. O zaman $F' \circ F$'nin diferansiyeli $\varphi^{-1} \circ \varphi = \mathrm{id}$'dir, dolayısıyla teklik gereğince $G$'nin birim dönüşümüdür. Aynı biçimde $F \circ F'$, $H$'nin birim dönüşümüdür.
:::

::: example ex:lcor-integrate (İki integral)
1\. $\lambda \colon \mathfrak{g} \to \mathbb{R}$ doğrusal ve bütün parantezler üzerinde $0$ olsun. $G$ basit bağlantılı ise diferansiyeli $\lambda$ olan yalnız bir $F \colon G \to \mathbb{R}$ homomorfizması vardır. $SO(2)$ grubu bunun başka gruplar için geçersiz olabileceğini gösterir: kompakt bir gruptan $\mathbb{R}$'ye giden bir homomorfizmanın görüntüsü kompakt bir alt gruptur ve böyle yalnız bir alt grup vardır: $\{0\}$.

2\. @thm:sltw-classification gereğince $\mathfrak{sl}(2, \mathbb{C})$ cebirinin her $m + 1 \ge 1$ boyutunda bir indirgenemez temsili vardır. $SL(2, \mathbb{C})$ grubu basit bağlantılıdır: @thm:gsub-polar gereğince $SU(2) \times \mathbb{R}^3$'e difeomorftur. Demek ki bunların her biri $SL(2, \mathbb{C})$'nin bir temsilinin diferansiyelidir. Kısım 4.8 bunlara yeniden bakar.
:::

## Basit bağlantılı olmayan gruplar

$G$ bağlantılı olsun, evrensel örtü grubu da $p \colon \widetilde G \to G$ olsun. $\widetilde G$'nin cebirini $dp$ ile $\mathfrak{g}$ ile özdeşleştiriyoruz. O zaman her $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ bir $\widetilde F \colon \widetilde G \to H$ homomorfizmasına integrallenir ve soru, $\widetilde F$'nin $G$'den gelip gelmediğidir.

::: corollary cor:lcor-descend (Bir homomorfizma ne zaman iner) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
$G$ bağlantılı bir Lie grubu, $H$ bir Lie grubu ve $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ bir Lie cebiri homomorfizması olsun. $\widetilde F \colon \widetilde G \to H$ bunun integrali olsun. $dF_e = \varphi$ olan bir $F \colon G \to H$ homomorfizması, ancak ve ancak $\ker p \cong \pi_1(G, e)$'nin bir üreteç kümesindeki her $z$ için $\widetilde F(z) = e$ ise vardır. O zaman $F$ biriciktir ve $F \circ p = \widetilde F$'dir.
:::

::: proof
$F$ varsa $F \circ p$'nin diferansiyeli de $\varphi$'dir, dolayısıyla $F \circ p = \widetilde F$'dir ve $\widetilde F$, $\ker p$ üzerinde $e$'dir. Tersine, $\widetilde F$, $\ker p$'nin üreteçlerinde $e$ olsun. O zaman $\ker p$ üzerinde $e$'dir ve $F(p(x)) = \widetilde F(x)$, $p(\widetilde G) = G$ üzerinde bir homomorfizma tanımlar. Bu homomorfizma pürüzsüzdür, çünkü her noktanın yakınında $p$'nin yerel bir tersi ve ardından $\widetilde F$'dir. $F \circ p$'nin diferansiyeli $dF_e = \varphi$ verir. Tekliği @thm:lgp-homomorphism verir.
:::

Sonucu kullanmak için $\widetilde F$'nin, yükseltilmiş bir ilmeğin bitiş noktasındaki değerine ihtiyacımız vardır. Bunu $\widetilde G$ olmadan bulabiliriz. $\gamma \colon [0, 1] \to G$, $\gamma(0) = e$ olan pürüzsüz bir yol olsun ve $\tilde\gamma$, $\tilde e$'den başlayan yükseltmesi olsun. O zaman $h(t) = \widetilde F(\tilde\gamma(t))$ şunun çözümüdür:
$$ h^{-1}h' = \varphi(\gamma^{-1}\gamma') , \qquad h(0) = e . $$ {#eq:lcor-development}
Gerçekten de bir homomorfizma bir eğrinin sol hızını görüntüsünün sol hızına götürür ve $\tilde\gamma$ ile $\gamma$'nın $\mathfrak{g}$ içindeki sol hızları aynıdır. @lem:gexp-left-velocity gereğince yalnız bir çözüm vardır. Demek ki $\varphi$, ancak ve ancak $\pi_1(G, e)$'nin bir üreteç kümesindeki her ilmek için @eq:lcor-development denkleminin kapalı bir çözümü varsa $G$'ye integrallenir.

::: example ex:lcor-descend-so3 ($SO(3)$ üzerinde iki test)
@thm:gsub-pi1-classical gereğince $\pi_1(SO(3))$ grubunun iki elemanı vardır ve bir tam turun $\gamma(t) = R(\mathbf{n}, 2\pi t)$ ilmeği üreteçtir. Sol hızı $2\pi\hat{\mathbf{n}}$ sabitidir; burada $\hat{\mathbf{n}}$, $v \mapsto \mathbf{n} \times v$'nin matrisidir. Demek ki @eq:lcor-development denkleminin çözümü $h(t) = \exp(2\pi t\varphi(\hat{\mathbf{n}}))$'dir ve $\varphi$, ancak ve ancak $\exp(2\pi\varphi(\hat{\mathbf{n}})) = e$ ise $SO(3)$'e integrallenir.

1\. $\varphi = (d\rho_1)^{-1}$ olsun. @thm:lgp-su2-so3 gereğince bu, $\hat{\mathbf{n}}$'yi $\mathbf{n}/2$'ye götürür ve $\exp(\pi\mathbf{n}) = \cos\pi + \sin\pi \, \mathbf{n} = -1$'dir. Demek ki $\varphi$ integrallenmez. Bu, yeniden @ex:lcor-no-inverse örneğidir.

2\. $\varphi \colon \mathfrak{so}(3) \to \mathfrak{gl}(V)$, sonlu boyutlu bir $V$ karmaşık uzayı üzerinde bir temsil olsun. $\mathbf{n} = \mathbf{e}_3$ için $\varphi(\hat{\mathbf{e}}_3)$ operatörü köşegenleştirilebilir ve özdeğerleri, $2s$ bir tam sayı olmak üzere $-is$'dir: $\mathfrak{sl}(2, \mathbb{C})$ içinde $2i\varphi(\hat{\mathbf{e}}_3)$ elemanı, @cor:ssla-integer-eigenvalues sonucundaki $h$'nin rolünü oynar. Demek ki $\varphi$, ancak ve ancak bütün $s$'ler tam sayı ise $SO(3)$'e integrallenir.
:::

::: pitfall pit:lcor-connected ($G$ üzerinde iki varsayım)
@thm:lcor-integrate, $G$'nin bağlantılı olmasını ve $G$ içindeki ilmeklerin bir noktaya büzülebilmesini gerektirir. İkincisi olmadan $F$ var olmayabilir. Birincisi olmadan $F$ biricik olmayabilir. $O(3)$'ten $\{1, -1\}$'e giden $A \mapsto 1$ ve $A \mapsto \det A$ homomorfizmalarının diferansiyeli aynıdır, yani $0$'dır.
:::

::: check chk:lcor-integrate
1. $G$ basit bağlantılı, $H$ değişmeli ve bağlantılı olsun. $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$ olsun. Bütün $G \to H$ homomorfizmalarını bulun.
2. $G$ bir simit ise @thm:lcor-integrate ispatındaki $K$ grubu neden her zaman $G \times H$ içinde kapalı olmak zorunda değildir?
3. $i\mathbb{R}$ üzerindeki $\varphi(ix) = icx$ doğrusal dönüşümü hangi $c$ için bir $U(1) \to U(1)$ homomorfizmasına integrallenir? @eq:lcor-development denklemini $\gamma(t) = e^{2\pi it}$ ilmeğiyle kullanın.
:::
