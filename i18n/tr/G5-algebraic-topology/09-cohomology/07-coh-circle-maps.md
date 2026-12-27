---
title: "Çembere giden dönüşümler"
source: content/G5-algebraic-topology/09-cohomology/07-coh-circle-maps.md
source_hash: "0e3dd45e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım $H^1(X; \mathbb{Z})$'nin, bir $X$ CW kompleksinden $S^1$'e giden dönüşümlerin homotopi sınıflarının grubu olduğunu ispatlar.

## Birinci kohomoloji grubu

::: proposition prop:coh-h1-hom (Birinci kohomoloji grubu) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$X$, $x_0$ taban noktasıyla yol bağlantılı bir uzay ve $G$ değişmeli bir grup olsun. O zaman şu izomorfizmalar vardır:
$$ H^1(X; G) \cong \operatorname{Hom}(H_1(X), G) \cong \operatorname{Hom}(\pi_1(X, x_0), G) . $$ {#eq:coh-h1}
Bir $\varphi$ koçevriminin sınıfı, $x_0$'daki bir $\gamma$ ilmeğinin sınıfını $\varphi(\gamma)$'ya gönderen homomorfizmaya gider; burada $\gamma$ bir tekil $1$-simplekstir.
:::

::: proof
$H_0(X) \cong \mathbb{Z}$ grubu serbesttir (@thm:shom-h0), dolayısıyla $\operatorname{Ext}(H_0(X), G) = 0$'dır ve @thm:coh-uct, $\operatorname{ev}$ değerlendirmesiyle birinci izomorfizmayı verir. @thm:shom-hurewicz gereğince bir ilmeği $1$-çevrim olarak sınıfına gönderen dönüşüm, çekirdeği komütatör alt grubu olan örten bir $\pi_1(X, x_0) \to H_1(X)$ homomorfizmasıdır. $\pi_1(X, x_0)$'dan $G$ değişmeli grubuna giden bir homomorfizma her $a b a^{-1} b^{-1}$ komütatörünü birim elemana gönderir, dolayısıyla $H_1(X)$ üzerinden tek bir biçimde çarpanlara ayrılır. Bu ikinci izomorfizmayı verir.
:::

Demek ki $H^1(X)$'in burulması yoktur, çünkü $\mathbb{Z}$'ye giden bir homomorfizma, mertebesi sonlu olan her elemanı $0$'a gönderir.

## Çembere giden dönüşümler

$S^1$ çemberi, modülü $1$ olan karmaşık sayılardan oluşan bir gruptur. Demek ki $X \to S^1$ dönüşümleri noktasal çarpım altında bir grup, homotopi sınıfları da bir $[X, S^1]$ grubu oluşturur. Bir $\lambda \colon [0, 1] \to S^1$ ilmeğinin derecesi için $\deg \lambda$ yazın (@def:fgrp-loop-degree). @thm:fgrp-circle ve @thm:shom-hurewicz gereğince derece bir $H_1(S^1) \cong \mathbb{Z}$ izomorfizması verir. @prop:coh-h1-hom gereğince öyle tek bir $u \in H^1(S^1)$ sınıfı vardır ki her $\lambda$ ilmeği için $\operatorname{ev}(u)([\lambda]) = \deg \lambda$ olur. Bir $f \colon X \to S^1$ dönüşümü $f^* u \in H^1(X)$ sınıfını verir ve $\operatorname{ev}(f^* u)$, $X$'teki bir $\gamma$ ilmeğinin sınıfını $\deg (f \circ \gamma)$'ya gönderir.

$\exp \colon \mathbb{R} \to S^1$, $t \mapsto e^{2 \pi i t}$ örtü dönüşümü olsun. $\mathbb{R}$'deki yollar için $\lambda = \exp \circ \tilde{\lambda}$ ve $\mu = \exp \circ \tilde{\mu}$ ise noktasal $\lambda \mu^{-1}$ oranı $\exp \circ (\tilde{\lambda} - \tilde{\mu})$'dür. Demek ki @def:fgrp-loop-degree gereğince şu geçerlidir:
$$ \deg (\lambda \mu^{-1}) = \deg \lambda - \deg \mu . $$ {#eq:coh-degree-product}
Ayrıca $f^* u$, @thm:coh-cohomology-axioms teoreminin 1. maddesi gereğince, yalnızca $f$'nin homotopi sınıfına bağlıdır.

::: theorem thm:coh-circle-maps (Çembere giden dönüşümler) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$X$ bağlantılı bir CW kompleksi olsun.
$$ \Theta \colon [X, S^1] \to H^1(X; \mathbb{Z}) , \qquad \Theta[f] = f^* u , $$ {#eq:coh-circle-maps}
dönüşümü bir grup izomorfizmasıdır.
:::

::: proof
@eq:coh-degree-product gereğince $\operatorname{ev}$, $\Theta[f g^{-1}]$ ve $\Theta[f] - \Theta[g]$'yi aynı homomorfizmaya gönderir. @prop:coh-h1-hom gereğince bunlar eşittir ve $\Theta$ bir homomorfizmadır.

*Birebir.* $\Theta[f] = 0$ olsun. $\exp \circ \tilde{f} = f$ olan bir $\tilde{f} \colon X \to \mathbb{R}$ dönüşümünü iskelet iskelet kuruyoruz. $X^1$ $1$-iskeleti bağlantılı bir çizgedir (@lem:cw-connected), dolayısıyla yol bağlantılı ve yerel yol bağlantılıdır. $X^1$'de bir $x_0$ $0$-hücresindeki her $\gamma$ ilmeği için $\deg (f \circ \gamma) = 0$'dır. Demek ki $f \circ \gamma$, $\mathbb{R}$'de kapalı bir ilmeğe yükselir ve sıfıra homotoptur. Yükseltme ölçütü (@thm:covr-lifting-criterion) gereğince $f$'nin $X^1$ üzerinde bir $\tilde{f}$ yükseltmesi vardır. $n \ge 2$ olsun ve $\tilde{f}$, $X^{n-1}$ üzerinde tanımlı olsun. $\Phi_\alpha \colon D^n \to X$, yapıştırma dönüşümü $\phi_\alpha$ olan bir $n$-hücrenin karakteristik dönüşümü olsun. Disk basit bağlantılıdır, dolayısıyla $f \circ \Phi_\alpha$'nın, $S^{n-1}$'in bir noktasında $\tilde{f} \circ \phi_\alpha$ ile aynı değeri alan bir $L$ yükseltmesi vardır (@cor:covr-simply-connected-lift). Bağlantılı $S^{n-1}$ küresi üzerinde iki dönüşüm de $f \circ \phi_\alpha$'yı yükseltir, dolayısıyla yükseltmelerin tekliği gereğince eşittirler. Demek ki $L$, $\tilde{f}$'yi hücre üzerine genişletir. Sonuç @lem:cw-topology gereğince süreklidir. $0 \le s \le 1$ için $F_s = \exp \circ ((1 - s) \tilde{f})$ dönüşümleri $f$'den $1$ sabit dönüşümüne bir homotopi oluşturur. Demek ki $[f] = 0$'dır.

*Örten.* $\alpha \in H^1(X)$ olsun ve $\psi \colon H_1(X) \to \mathbb{Z}$, $\operatorname{ev}(\alpha)$ homomorfizması olsun. $f$'yi $X$'in iskeletleri üzerinde tümevarımla kuruyoruz.

1. *$1$-iskelet.* $X^1$ $1$-iskeleti bağlantılı bir çizgedir. Onda bir $T$ maksimal ağacı seçin (@lem:svk-maximal-tree). $T$'nin dışındaki her $e$ ayrıtı için $\gamma_e$, $T$'de $x_0$'dan $e$'nin başlangıcına, $e$ boyunca ve $T$'de geri $x_0$'a giden ilmek olsun. Bu ilmekler $\pi_1(X^1, x_0)$ serbest grubunun bir tabanıdır (@thm:svk-graph-free), dolayısıyla sınıfları $H_1(X^1)$'in bir tabanıdır. $T$ üzerinde $f = 1$ olsun ve $e$ ayrıtı üzerinde $f$, ayrıtın $t \in [0, 1]$ parametresiyle $t \mapsto e^{2 \pi i \psi(\gamma_e) t}$ olsun. O zaman her $e$ için $\deg (f \circ \gamma_e) = \psi(\gamma_e)$'dir; burada $\gamma_e$ aynı zamanda $H_1(X)$'teki sınıfını gösterir. Demek ki $(f|_{X^1})^* u$, $i \colon X^1 \to X$ içerme dönüşümü olmak üzere, $H_1(X^1)$ üzerindeki $\psi \circ i_*$ homomorfizmasıdır.
2. *$2$-hücreler.* $\phi \colon S^1 \to X^1$ bir $2$-hücreyi yapıştırsın. $X$ içinde disk üzerine genişler, dolayısıyla $H_1$ üzerinde $i_* \phi_* = 0$'dır (@cor:shom-contractible). Demek ki $\deg (f \circ \phi) = \psi(i_* \phi_* [S^1]) = 0$'dır ve $f \circ \phi \colon S^1 \to S^1$ sıfıra homotoptur (@prop:fgrp-circle-classes). @prop:htpy-nullhomotopic-extends gereğince $f$ hücre üzerine genişler. Bu, $X^2$ üzerinde $f$'yi verir.
3. *Daha yüksek boyutlu hücreler.* $\phi \colon S^{k-1} \to X^{k-1}$, $k \ge 3$ olan bir $k$-hücreyi yapıştırsın. $S^{k-1}$ küresi basit bağlantılıdır, dolayısıyla $f \circ \phi$, $\mathbb{R}$'ye yükselir (@cor:covr-simply-connected-lift) ve birebirlik ispatındaki gibi sıfıra homotoptur. Demek ki $f$ hücre üzerine genişler.

$X$ üzerindeki bir dönüşüm her kapalı hücre üzerinde sürekli olduğunda süreklidir (@lem:cw-topology), dolayısıyla adımlar bir $f \colon X \to S^1$ dönüşümü verir. $H_1(X^1) \to H_1(X)$ örten olduğundan (@thm:cw-two-skeleton ve @thm:shom-hurewicz) $X$'in her $1$-çevrimi $X^1$'deki bir çevrime homologdur. $X^1$ üzerinde $f^* u$ sınıfı $\psi$ ile aynıdır, dolayısıyla $\operatorname{ev}(f^* u) = \psi$ ve $\Theta[f] = \alpha$'dır.
:::

$n \ge 2$ olan $\mathbb{R}P^n$ ya da bir mercek uzayı gibi, temel grubu sonlu olan bağlantılı bir $X$ CW kompleksi için $H^1(X) = 0$'dır, dolayısıyla çembere giden her dönüşüm sıfıra homotoptur. $\mathbb{R}P^2$ için bu @prop:covr-rp2-circle önermesidir. $V$ köşeli ve $E$ ayrıtlı bağlantılı bir $X$ çizgesi için $[X, S^1] \cong \mathbb{Z}^{E - V + 1}$'dir; bir maksimal ağacın dışındaki her ayrıt için bir dolanım sayısı vardır (@exr:coh-circle-graphs).

## Simit

$T = \mathbb{R}^2 / \mathbb{Z}^2$ simidi için $H^1(T) \cong \mathbb{Z}^2$'dir ve tabanı, iki eksen boyunca giden $a$ ve $b$ ilmeklerine dual olan tabandır (@prop:coh-free-case). $p$ ve $q$ tam sayıları için
$$ f_{p, q}(x, y) = e^{2 \pi i (p x + q y)} $$ {#eq:coh-torus-map}
dönüşümü $T$ üzerinde iyi tanımlıdır, çünkü $(x, y)$, $\mathbb{Z}^2$'nin bir elemanı kadar değiştiğinde $p x + q y$ bir tam sayı kadar değişir. $a$ boyunca dolanımı $p$, $b$ boyunca dolanımı $q$'dur. Demek ki $\Theta[f_{p, q}] = (p, q)$'dur ve @thm:coh-circle-maps gereğince her $T \to S^1$ dönüşümü tek bir $f_{p, q}$ dönüşümüne homotoptur.

$f^* u$'nun bir ilmek üzerindeki değeri, ilmeğin $f$'nin bir seviye kümesiyle, örneğin @fig:coh-circle-map içindeki $f = -1$ ile işaretli kesişmelerini sayar. Aynı biçimde @fig:coh-klein içindeki $\varphi$ koçevrimi, Klein şişesinden çembere giden ve $a$ boyunca bir kez dolanan bir dönüşüme karşılık gelir (@thm:coh-circle-maps).

::: figure fig:coh-circle-map {fig=g5-coh-circle-map width=0.85}
Karşılıklı kenarları yapıştırılmış kare üzerinde çizilmiş, simitten çembere giden $f_{2, 1}$ dönüşümü. $f_{2, 1} = -1$ seviye kümesi, $2 x + y \in \frac{1}{2} + \mathbb{Z}$ doğrularının kümesidir. Simit üzerinde tek bir kapalı eğridir. $a$ kenarını iki kez, $b$ kenarını bir kez keser, dolayısıyla dönüşümün koçevriminin değerleri $a$ üzerinde $2$, $b$ üzerinde $1$'dir.
:::

::: check chk:coh-circle-maps
1. $S^2$'den $S^1$'e giden her dönüşüm neden sıfıra homotoptur?
2. Simit üzerindeki $f(x, y) = e^{2 \pi i (3 x - y)}$ dönüşümü için $\Theta[f]$ sınıfını bulun.
3. $S^1 \vee S^1$'den $S^1$'e giden dönüşümlerin kaç homotopi sınıfı vardır ve bunlar nasıl betimlenir?
:::
