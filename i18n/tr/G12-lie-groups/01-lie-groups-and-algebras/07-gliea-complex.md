---
title: "Karmaşık gruplar ve gerçek formlar"
source: content/G12-lie-groups/01-lie-groups-and-algebras/07-gliea-complex.md
source_hash: "f8a383ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A9, karmaşıklaştırması aynı olan iki gerçek Lie cebiri buldu (@cor:kill-real-forms). Burada yeni olanlar, karmaşık gruplar, $\mathfrak{sl}(2, \mathbb{C})$ içinde matris kümeleri olarak bu iki cebir ve kompakt grupların neden karmaşık olmadığını açıklayan bir teoremdir.

$\mathbb{C}^m$ ve $\mathbb{C}^n$'nin açık kümeleri arasındaki pürüzsüz bir dönüşüm, her noktadaki diferansiyeli karmaşık doğrusal ise holomorftur.

::: definition def:gliea-complex-lie-group (Karmaşık Lie grubu)
$\mathbb{C}^n$'nin açık kümelerine giden ve $G$'yi örten haritaları olan bir $G$ Lie grubunda harita değişimleri, çarpma ve ters alma holomorf ise, $G$'ye **karmaşık Lie grubu** (complex Lie group) denir.
:::

::: lean def:gliea-complex-lie-group
:::

O zaman $\mathfrak{g} = T_eG$ karmaşık bir vektör uzayıdır. Her $C_g$ holomorftur, dolayısıyla $\operatorname{Ad}(g)$ karmaşık doğrusaldır. @eq:gliea-ad gereğince $[X, Y]$ parantezi $Y$'ye göre, dolayısıyla $X$'e göre de karmaşık doğrusaldır. Demek ki $\mathfrak{g}$ karmaşık bir Lie cebiridir.

$GL(n, \mathbb{C})$, $SL(n, \mathbb{C})$, $O(n, \mathbb{C})$ ve $Sp(2n, \mathbb{C})$ grupları karmaşıktır. Daha genel olarak, $G$, $GL(n, \mathbb{C})$'nin, $\mathfrak{g}$ Lie cebiri $M(n, \mathbb{C})$'nin karmaşık bir alt uzayı olan kapalı bir alt grubu olsun. $h \in G$ ve $\mathfrak{g}$ içinde $0$'ın yakınındaki $X$ için $X \mapsto he^X$ dönüşümleri haritaların tersleridir. Bir harita değişimi $X \mapsto \log(h'^{-1}he^X)$'tir. $\exp$ bir kuvvet serisi, $\log$ ise onun $I$'nın yakınındaki tersi olduğundan bu holomorftur. Aynı argüman çarpım ve ters için de işler. $U(n)$ için Lie cebiri karmaşık bir alt uzay değildir: $X$ ve $iX$'in ikisi de çarpık Hermitsel ise $X = 0$'dır.

::: definition def:gliea-real-form (Gerçek form)
$\mathfrak{h}$ karmaşık bir Lie cebiri olsun. Gerçek bir vektör uzayı olarak $\mathfrak{h} = \mathfrak{g} \oplus i\mathfrak{g}$ olan gerçek bir $\mathfrak{g}$ Lie alt cebirine $\mathfrak{h}$'nin bir **gerçek form**u (real form) denir.
:::

::: lean def:gliea-real-form
:::

O zaman $X + iY \mapsto X + iY$, $\mathfrak{g}_{\mathbb{C}}$ [[complexification|karmaşıklaştırmasından]] $\mathfrak{h}$'ye bir izomorfizmadır. Örneğin $\mathfrak{u}(n)$, $\mathfrak{gl}(n, \mathbb{C})$'nin bir gerçek formudur, çünkü
$$ X = \tfrac12 (X - X^*) + i \cdot \tfrac{1}{2i} (X + X^*) , $$ {#eq:gliea-skew-hermitian}
ve hem $X - X^*$ hem $\frac1i(X + X^*)$ çarpık Hermitseldir. $\mathfrak{gl}(n, \mathbb{R})$ aynı cebirin başka bir gerçek formudur.

::: proposition prop:gliea-two-real-forms ($\mathfrak{sl}(2, \mathbb{C})$'nin iki gerçek formu) {lean="none: this library has the definition of a real form, but not this result"}
$\mathfrak{su}(2)$ ve $\mathfrak{sl}(2, \mathbb{R})$, $\mathfrak{sl}(2, \mathbb{C})$'nin gerçek formlarıdır ve izomorf değildir. Killing formlarının imzaları $(0, 3)$ ve $(2, 1)$'dir.
:::

::: proof
İzi $0$ olan karmaşık bir matrisin gerçek ve sanal kısımlarının izi $0$'dır, dolayısıyla $\mathfrak{sl}(2, \mathbb{R})$ bir gerçek formdur. $\operatorname{tr} X = 0$ ise @eq:gliea-skew-hermitian içindeki iki kısmın da izi $0$'dır ve $\mathfrak{su}(2) \cap i\mathfrak{su}(2) = 0$ olduğundan toplam direkttir. Demek ki $\mathfrak{su}(2)$ bir gerçek formdur.

Bir $\mathfrak{g}$ gerçek formunun bir tabanı $\mathfrak{h}$'nin bir karmaşık tabanıdır ve bu tabanda $\operatorname{ad} X$'in matrisi ikisi için de aynıdır. Demek ki $\mathfrak{g}$'nin [[killing-form|Killing formu]], $\mathfrak{sl}(2, \mathbb{C})$'ninkinin kısıtlamasıdır. @prop:kill-sl-n gereğince bu, $\kappa(X, Y) = 4\operatorname{tr}(XY)$'dir. Birinci ve ikinci cebirdeki $X$ için
$$ \begin{aligned} X &= \begin{pmatrix} ix & y + iz \\ -y + iz & -ix \end{pmatrix} , & \kappa(X, X) &= -8(x^2 + y^2 + z^2) ; \\ X &= \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix} , & \kappa(X, X) &= 8(x^2 + y^2 - z^2) . \end{aligned} $$
İzomorf gerçek Lie cebirlerinin Killing formlarının imzası aynıdır (@prop:kill-iso). @fig:gliea-real-forms içindeki resim iki formu gösterir.
:::

::: figure fig:gliea-real-forms {fig=g12-gliea-real-forms width=1.0}
İspattaki $x, y, z$ koordinatlarında Killing formunun seviye kümeleri. (a) $\mathfrak{su}(2)$: $\kappa = -8$ bir küredir ve değeri $0$'dan büyük olan hiçbir seviye kümesi yoktur. (b) $\mathfrak{sl}(2, \mathbb{R})$: $\kappa = 8$ tek kanatlı bir hiperboloittir, $\kappa = -8$'in iki kanadı vardır ve $\kappa = 0$ bunların arasındaki konidir.
:::

@exr:gliea-sl2-real-forms, izomorfizma farkıyla başka gerçek form olmadığını gösterir. Gruplar da aynı biçimde birbirinden farklıdır: $SU(2)$ kompakttır, $SL(2, \mathbb{R})$ değildir. Kompakt bir gerçek form Bölüm 10'un ana aracı olacaktır.

::: proposition prop:gliea-compact-complex (Kompakt karmaşık gruplar değişmelidir) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
Bağlantılı kompakt karmaşık bir Lie grubu değişmelidir.
:::

::: proof
$G$ böyle bir grup ve $X \in \mathfrak{g}$ olsun ve $D = \operatorname{ad} X$ koyun. $z \in \mathbb{C}$ için $\operatorname{ad}(zX) = zD$'dir. Demek ki @thm:gliea-ad şunu verir:
$$ f(z) = \operatorname{Ad}(\exp zX) = e^{zD} = \sum_{k=0}^\infty \frac{z^k}{k!} D^k . $$
$f(z)$ değerleri kompakt $\operatorname{Ad}(G)$ kümesindedir. Demek ki öyle bir $M$ sabiti vardır ki bütün $z$'ler için $f(z)$'nin bütün matris elemanlarının mutlak değeri en çok $M$'dir. $z = re^{i\theta}$ çemberi üzerinde seri düzgün yakınsar ve onu terim terim integralleyebiliriz:
$$ \frac{1}{2\pi} \int_0^{2\pi} f(re^{i\theta}) \, e^{-i\theta} \, d\theta = rD . $$
Demek ki her $r > 0$ için $rD$'nin elemanlarının mutlak değeri en çok $M$'dir ve $D = 0$'dır. Dolayısıyla $\mathfrak{g}$ değişmelidir ve @cor:gliea-center gereğince $G$ değişmelidir.
:::

$n \ge 2$ için $U(n)$ kompakttır, bağlantılıdır ve değişmeli değildir. Demek ki hiçbir harita seçimi onu karmaşık bir Lie grubu yapmaz. Çemberin boyutu tek sayı olan $1$'dir. $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$ simidi kompakt karmaşık bir Lie grubudur.

::: check chk:gliea-complex
1. $\{ X \in \mathfrak{sl}(2, \mathbb{C}) : X \text{ üst üçgen} \}$, $\mathfrak{sl}(2, \mathbb{C})$'nin bir gerçek formu mudur?
2. $\mathfrak{gl}(1, \mathbb{C}) = \mathbb{C}$'nin hangi gerçek formu $U(1)$'in Lie cebiridir? $\mathbb{C}$'nin alt küme olarak kaç, izomorfizma farkıyla kaç gerçek formu vardır?
3. @prop:gliea-compact-complex ispatı $SL(2, \mathbb{C})$ için nerede bozulur?
:::
