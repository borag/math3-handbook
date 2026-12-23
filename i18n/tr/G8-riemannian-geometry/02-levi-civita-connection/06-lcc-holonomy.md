---
title: "Yatay düzlemler ve holonomi"
source: content/G8-riemannian-geometry/02-levi-civita-connection/06-lcc-holonomy.md
source_hash: "5b87698a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir koneksiyon aynı zamanda $E$ toplam uzayında bir düzlem alanıdır. Bu resim eğriliği açıklar (@fig:lcc-horizontal) ve bütün düz demetlerin bir betimlemesine götürür.

## Yatay düzlemler

$e \in E$, $p$'nin üzerinde olsun. $e$'deki düşey vektörler, $E_p$ lifine teğet olan vektörlerdir. Bir $V_e$ uzayı oluştururlar ve lif bir vektör uzayı olduğundan $V_e = E_p$'dir. $H_e$, $p$'den geçen eğriler boyunca, orada değeri $e$ olan paralel kesitlerin $e$'deki bütün hız vektörlerinin kümesi olsun.

::: figure fig:lcc-horizontal {fig=g8-lcc-horizontal width=1.0}
$\omega = \frac{1}{2}(x^1 dx^2 - x^2 dx^1)$ ve $\Omega = dx^1 \wedge dx^2$ olan $\mathbb{R}^2 \times \mathbb{R}$ doğru demeti için, bir yatay düzlemler alanı olarak koneksiyon. (a) Alanı $1$ olan bir bölgeyi çevreleyen bir çemberin üzerindeki bazı $e$ noktalarında $H_e$ düzlemleri. (b) Çemberin üzerindeki paralel kesit. $1$ yüksekliğinde başlar ve $e^{-1} = 0.37$ yüksekliğinde biter, dolayısıyla kapanmaz.
:::

::: proposition prop:lcc-horizontal (Yatay düzlemler ve eğrilik)
$\nabla$, $n = \dim M$ olmak üzere, $\pi \colon E \to M$ üzerinde bir koneksiyon olsun.

1. $H_e$, $n$ boyutlu bir vektör uzayıdır ve $T_eE = V_e \oplus H_e$'dir. Demek ki $M$ üzerindeki her $X$ vektör alanının tek bir $X^h$ yatay yükseltmesi vardır: $E$ üzerinde, değerleri $H$'de olan ve $d\pi(X^h) = X$ olan alan.
2. Bir eğri boyunca bir kesit, ancak ve ancak hız vektörü her noktada yatay ise paraleldir.
3. $[X^h, Y^h]$'nin $e$'deki düşey bileşeni $-R(X, Y) e$'dir. Demek ki $H$, ancak ve ancak $\nabla$ düz ise involütiftir.
:::

::: proof
Bir çatı üzerinde, lifler üzerindeki $y^i$ koordinatlarıyla ve @eq:lcc-eta içindeki gibi $\eta = dy + \omega y$ ile çalışın. @eq:lcc-along-curve gereğince bir eğri boyunca bir kesit, ancak ve ancak $\eta$ onun hız vektörü üzerinde sıfırsa paraleldir. Demek ki $H_e \subseteq \ker \eta_e$'dir. $V_e$ üzerinde $\eta$ dönüşümü $\dot{y} \mapsto \dot{y}$, yani $E_p$'nin birim dönüşümüdür. Demek ki $\eta_e$ örtendir, çekirdeğinin boyutu $n$'dir ve çekirdek $V_e$'nin bir tümleyenidir. Tersine, $w \in \ker \eta_e$ olsun. $p$'de hız vektörü $d\pi(w)$ olan bir eğri ve onun boyunca $e$'den geçen, hız vektörü $w'$ olan paralel kesiti alın. O zaman $w - w'$ düşeydir ve $\ker \eta_e$'dedir, dolayısıyla $w = w' \in H_e$'dir. Bu nedenle $H_e = \ker \eta_e$'dir ve bu, madde 1 ile 2'yi verir. Bir vektörün düşey bileşeni, $\eta$ altındaki değeridir. @eq:dfm-invariant-formula ve @eq:lcc-d-eta gereğince $\eta([X^h, Y^h]) = -d\eta(X^h, Y^h) = -\Omega(X, Y) \, y$'dir, çünkü $\eta$, $X^h$ ve $Y^h$ üzerinde sıfırdır. $TM$'nin bir çatısının alanlarının yükseltmeleri her noktanın yakınında $H$'yi gerer. Demek ki $H$, ancak ve ancak bütün bu değerler $0$ ise involütiftir. Bu, madde 3'tür.
:::

## Holonomi

$\mathcal{C}_p$, $M$'de $p$'de başlayıp $p$'de biten parçalı pürüzsüz eğrilerin kümesi olsun.

::: definition def:lcc-holonomy (Holonomi grubu)
$\nabla$'nın $p$'deki **holonomi grubu** (holonomy group), $E_p \to E_p$ doğrusal dönüşümlerinin $\operatorname{Hol}_p(\nabla) = \{ P_c : c \in \mathcal{C}_p \}$ grubudur.
:::

Bu bir gruptur, çünkü $P_{c_1} P_c$, $c$ ile onun ardından gelen $c_1$'den oluşan eğriye, $P_c^{-1}$ ise ters yönde dolaşılan eğriye aittir. $p$'den $q$'ya giden bir $c$ eğrisi $\operatorname{Hol}_q(\nabla) = P_c \operatorname{Hol}_p(\nabla) P_c^{-1}$'i verir. Bir metrik koneksiyon için bu grup ortogonal ya da üniter dönüşümlerden oluşur. Küre üzerinde @eq:lcc-latitude-angle, $0$ ile $2\pi$ arasındaki bütün değerleri alır, dolayısıyla her noktadaki holonomi grubu $\mathrm{SO}(2)$ dönme grubunun tamamıdır.

Ambrose ve Singer teoremi [@ambrosesinger1953] grubu eğrilikten hesaplar. Basit bağlantılı bir $M$ için bu, Lie cebiri, $p$'den çıkan bütün $c$ eğrileri için $P_c^{-1} R(u, v) P_c$ dönüşümleriyle gerilen bir Lie grubudur (@exr:lcc-ambrose-singer).

## Düz demetler ve temel grup

::: lemma lem:lcc-homotopy (Düz taşıma ve homotopi)
$\nabla$ düz olsun. $c$ ile $c_1$ sabit uçlarla homotop ise $P_c = P_{c_1}$'dir.
:::

::: proof
Paralel bir çatısı olan bağlantılı bir $U$ açık kümesi üzerinde bir kesit, ancak ve ancak bileşenleri sabit ise paraleldir. Demek ki $E|_U$, $U$ üzerindeki paralel kesitlerin görüntülerinin ayrık birleşimidir. $E$'ye, bütün yerel paralel kesitlerin görüntülerinin açık olduğu daha ince topolojiyi verin. O zaman $\pi \colon E \to M$ bir örtü dönüşümüdür ve bir eğrinin yükseltmeleri, onun boyunca paralel kesitlerdir. @cor:covr-path-homotopy gereğince homotop eğrilerin aynı noktadan başlayan yükseltmelerinin sonu aynıdır.
:::

$M$ bağlantılı ve $q \colon \tilde{M} \to M$ onun evrensel örtüsü olsun (@thm:covr-universal) ve $p$ üzerinde $\tilde{p}$'yi seçin. @thm:covr-deck-group gereğince her $\gamma = [c] \in \pi_1(M, p)$, $x \mapsto \gamma x$ diye yazdığımız bir güverte dönüşümü verir. Bu, $\tilde{p}$'yi, $c$'nin $\tilde{p}$'den başlayan yükseltmesinin sonuna gönderir. $\rho \colon \pi_1(M, p) \to \mathrm{GL}(r)$ bir homomorfizma olsun. Grup, $\tilde{M} \times \mathbb{R}^r$ üzerinde şöyle etki eder:
$$ \gamma \cdot (x, v) = (\gamma x, \rho(\gamma) v) , \qquad E_\rho = (\tilde{M} \times \mathbb{R}^r) / \pi_1(M, p) . $$ {#eq:lcc-flat-bundle}

Taşıma, parçalı pürüzsüz bir eğri gerektirir. Her yol böyle bir eğriye sabit uçlarla homotoptur: yolu, haritaların yuvarlarında kalan sonlu çoklukta parçaya bölün ve her parçanın yerine kendi haritasında bir doğru parçası koyun. Bu yüzden aşağıda bütün homotopi sınıflarında parçalı pürüzsüz eğriler alırız.

::: theorem thm:lcc-flat-bundles (Düz demetler)
$M$ bağlantılı ve $p \in M$ olsun.

1. $E_\rho$, $M$ üzerinde bir vektör demetidir ve $\tilde{M} \times \mathbb{R}^r$'nin aşikâr koneksiyonu onun üzerinde bir düz koneksiyon verir.
2. $\nabla$, $E$ üzerinde bir düz koneksiyon olsun. O zaman $\rho([c]) = P_c^{-1}$ bir $\pi_1(M, p) \to \mathrm{GL}(E_p)$ homomorfizması tanımlar. $E_p$'nin bir tabanı bunu $\mathrm{GL}(r)$'ye bir homomorfizmaya çevirir ve $E_\rho$'nun koneksiyonunu $\nabla$'ya gönderen bir $E_\rho \to E$ izomorfizması vardır.
3. $E_\rho$ ile $E_\sigma$, koneksiyonlu demetler olarak, ancak ve ancak bir $h \in \mathrm{GL}(r)$ için $\sigma = h \rho h^{-1}$ ise izomorftur.
:::

2\. maddedeki ters, $c \mapsto P_c$ çarpımların sırasını tersine çevirdiği için vardır. Aynı teorem $\mathbb{C}^r$ ile de geçerlidir.

::: proof
Madde 1. $U \subseteq M$, bir $\tilde{U}$ yaprağı olan, bağlantılı ve düzgün örtülen bir küme olsun. $U$ üzerindeki her yörüngenin $\tilde{U} \times \mathbb{R}^r$'de tek bir noktası vardır. Bu, birebir örten bir $E_\rho|_U \to U \times \mathbb{R}^r$ dönüşümü verir. Başka bir $\gamma \tilde{U}$ yaprağı onu sabit $\rho(\gamma)$ matrisiyle değiştirir. Demek ki bu dönüşümler bir vektör demetinin yerel aşikârlaştırmalarıdır ve bütün geçiş matrisleri yerel olarak sabittir. $da = 0$ ile @eq:lcc-change-of-frame gereğince aşikâr koneksiyonlar uyuşur. Eğrilikleri $0$'dır.

Madde 2. @lem:lcc-homotopy gereğince $\rho$ iyi tanımlıdır ve bir homomorfizmadır. $x \in \tilde{M}$ için $\tilde{p}$'den $x$'e bir yol alın ve $c_x$ onun $M$'deki görüntüsü olsun. Böyle bütün yollar homotoptur, dolayısıyla $\Phi(x, v) = P_{c_x} v$ iyi tanımlı bir $\tilde{M} \times E_p \to E$ dönüşümüdür. Sabit tutulan $v$ için bu, her noktanın yakınında, bir paralel kesitin $q$ ile bileşkesidir. Demek ki $\Phi$ pürüzsüzdür ve aşikâr koneksiyonu $\nabla$'ya gönderir. $\gamma = [c]$ için $\tilde{p}$'den $\gamma x$'e giden bir yol, $c$'nin yükseltmesi ve onun ardından, $\gamma$'nın $x$'e giden yola uygulanmasıdır. Demek ki $\Phi(\gamma x, \rho(\gamma) v) = P_{c_x} P_c \, \rho(\gamma) v = P_{c_x} v = \Phi(x, v)$'dir ve $\Phi$ yörüngeler üzerinde sabittir. $q$'nun lifleri yörüngelerdir ve her $P_{c_x}$ bir izomorfizmadır. Demek ki $\Phi$, lifler üzerinde doğrusal olan ve paralel çatıları paralel çatılara gönderen, birebir örten bir $E_\rho \to E$ dönüşümü verir.

Madde 3. $E_\rho$'da $c$ boyunca, $(\tilde{p}, v)$'nin sınıfından başlayan paralel kesit $(\gamma \tilde{p}, v)$'nin sınıfında biter; bu da $(\tilde{p}, \rho(\gamma)^{-1} v)$'nin sınıfıdır. Demek ki taşıma $\rho(\gamma)^{-1}$'dir. Koneksiyonları koruyan bir izomorfizma taşımayla değişmelidir. $p$'deki $h$ değeri $h \rho(\gamma)^{-1} = \sigma(\gamma)^{-1} h$'yi sağlar. Tersine, $(x, v) \mapsto (x, hv)$ bölüm uzaylarına geçer.
:::

::: example ex:lcc-circle (Çember üzerinde düz demetler)
Burada $\pi_1 = \mathbb{Z}$'dir ve $\rho$ tek bir $\rho(1)$ matrisiyle verilir. Metrik koneksiyonlu gerçek doğru demetleri için, @fig:lcc-flat-bundle içindeki gibi, $\rho(1) = \pm 1$'dir. $\nabla = d + ia \, d\theta$ ile @pit:lcc-local-only içindeki karmaşık doğru demetinin paralel kesitleri $y_0 e^{-ia\theta}$'dır. Demek ki holonomisi $e^{-2\pi ia}$'dır ve $\rho(1) = e^{2\pi ia}$'dır. Bu koneksiyonlardan herhangi ikisi, ancak ve ancak $a$ sayılarının farkı bir tam sayı ise izomorftur.
:::

::: figure fig:lcc-flat-bundle {fig=g8-lcc-flat-bundle width=1.0}
Çember üzerinde metriği olan iki düz doğru demeti. (a) $\rho(1) = 1$ olan silindir. Paralel kesit kapanır. (b) $\rho(1) = -1$ olan Möbius şeridi. Paralel kesit $0.6$ yüksekliğinde başlar ve $-0.6$ yüksekliğinde geri gelir.
:::

Basit bağlantılı bir manifold üzerinde, 2. maddeye göre, her düz demet aşikârdır. Demek ki $S^2$'nin teğet demetinin düz koneksiyonu yoktur, çünkü $S^2$ üzerindeki her alanın bir sıfırı vardır (@thm:ggb-poincare-hopf).

## Bianchi özdeşliği

::: proposition prop:lcc-bianchi (Bianchi özdeşliği)
$\nabla$, gerçek ya da karmaşık bir $E$ vektör demeti üzerinde bir koneksiyon olsun.

1. Her çatıda $d\Omega = \Omega \wedge \omega - \omega \wedge \Omega$'dır.
2. $\operatorname{tr} \Omega$ $2$-formu çatıya bağlı değildir ve kapalıdır.
3. $\nabla' = \nabla + A$ ise $\operatorname{tr} \Omega' - \operatorname{tr} \Omega = d(\operatorname{tr} A)$'dır.
:::

::: proof
Madde 1 için @eq:lcc-structure eşitliğinin $d$'sini alın. O zaman $d\Omega = d\omega \wedge \omega - \omega \wedge d\omega$'dır. $d\omega = \Omega - \omega \wedge \omega$ koyun; üç $\omega$ çarpanı olan terimler birbirini götürür.

Madde 2 için $\operatorname{tr}(a^{-1} \Omega a) = \operatorname{tr} \Omega$'dır. Bir $2$-form bir $1$-formla değişmelidir, dolayısıyla $\operatorname{tr}(\Omega \wedge \omega) = \Omega^i_j \wedge \omega^j_i = \omega^j_i \wedge \Omega^i_j = \operatorname{tr}(\omega \wedge \Omega)$'dır ve madde 1'e göre $d \operatorname{tr} \Omega = 0$'dır. Madde 3 için, iki $1$-form ters değişmelidir, dolayısıyla $\operatorname{tr}(\omega \wedge \omega) = -\operatorname{tr}(\omega \wedge \omega) = 0$'dır. Demek ki her çatıda $\operatorname{tr} \Omega = d \operatorname{tr} \omega$'dır. $\nabla'$'nün matrisi $\omega + A$'dır. $\operatorname{tr} A$ formu $M$'nin tamamında tanımlıdır, çünkü $A$'nın değerleri $\operatorname{End} E$'dedir.
:::

3\. maddeye göre $\operatorname{tr} \Omega$'nın de Rham kohomolojisindeki sınıfı koneksiyona değil, demete aittir. Gerçek bir demet için bu sınıf $0$'dır: bir metrik koneksiyonun $\Omega$ matrisi ortonormal çatılarda çarpık simetriktir, dolayısıyla $\operatorname{tr} \Omega = 0$'dır. Karmaşık bir demet için $0$ olmayabilir. Totolojik demet üzerinde $\Omega$'nın integrali, @eq:lcc-tautological-integral, madde 3 ve @thm:stk-stokes gereğince, her koneksiyon için $2\pi i$'dir. Demek ki bu demetin düz koneksiyonu yoktur.

::: check chk:lcc-holonomy
1. Aşikâr koneksiyonun holonomi grubu nedir? @fig:lcc-flat-bundle içindeki Möbius şeridi için nedir?
2. Çember üzerinde $d + ia \, d\theta$'nın holonomi grubu hangi gerçek $a$'lar için sonludur?
3. $\mathbb{R}P^2$'nin temel grubunun iki elemanı vardır. $\mathbb{R}P^2$ üzerinde, koneksiyonları koruyan izomorfizmalar farkıyla, rankı $r$ olan kaç gerçek düz demet vardır?
:::
