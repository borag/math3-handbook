---
title: "Örtü etkilerine göre bölüm uzayları"
source: content/G8-riemannian-geometry/01-riemannian-metrics/05-rmet-quotients.md
source_hash: "e70a1656"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir batırmanın lifleri ayrıksa $H_p = T_pM$'dir ve bir Riemann batırması bir yerel izometridir. Örtülerin durumu budur. @fig:rmet-opening içindeki yapıştırılmış kare, $\mathbb{R}^2$'nin $m \in \mathbb{Z}^2$ olan $x \mapsto x + 2\pi m$ ötelemelerine göre bölüm uzayıdır.

::: proposition prop:rmet-covering-metric (Metrikler ve örtüler)
1. $(M, g)$ bir Riemann manifoldu ve $\pi \colon \tilde{M} \to M$, $\tilde{M}$ bağlantılı olmak üzere, bir örtü dönüşümü olsun. O zaman $\tilde{M}$'nin, $\pi$'yi bir yerel izometri yapan tek bir pürüzsüz yapısı ve tek bir metriği vardır. Her güverte dönüşümü $\tilde{M}$'nin bir izometrisidir.
2. $\Gamma$, bağlantılı bir $(M, g)$ Riemann manifoldunun, etkisi bir örtü uzayı etkisi olan bir izometri grubu olsun. O zaman $M/\Gamma$'nın, $q \colon M \to M/\Gamma$'yı bir yerel izometri yapan tek bir pürüzsüz yapısı ve tek bir metriği vardır.
:::

::: proof
*Madde 1.* $\tilde{M}$'nin görüntüleri farklı olan iki noktasının ayrık komşulukları vardır: $M$'deki böyle komşulukların ters görüntüleri. Görüntüsü aynı olan iki nokta ayrık yapraklarda bulunur. Demek ki $\tilde{M}$ Hausdorff'tur.

$M$'yi sayılabilir çoklukta bağlantılı, düzgün örtülen $U_1, U_2, \dots$ harita bölgeleriyle örtün. $U_i \cap U_j$ açık kümesinin sayılabilir çoklukta bileşeni vardır ve bunların her birinin üzerinde, $U_i$ üzerindeki her yaprak, $U_j$ üzerindeki tek bir yaprakla kesişir. Demek ki bir yapraktan, komşuları kesişen zincirlerle yalnızca sayılabilir çoklukta yaprağa ulaşırız. Bunların birleşimi açıktır, bütün öbür yaprakların birleşimi de öyledir. $\tilde{M}$ bağlantılı olduğundan bunlar bütün yapraklardır ve $\tilde{M}$ ikinci sayılabilirdir.

Haritalar, $x$ haritalı $U$ harita bölgeleri üzerindeki $V$ yaprakları için $x \circ \pi|_V$ olmak zorundadır. Harita değişimleri $M$'ninkilerdir. Metrik $\pi^*g$ olmak zorundadır. Bir $\varphi$ güverte dönüşümü, iki yaprak için, yerel olarak $(\pi|_{V'})^{-1} \circ \pi|_V$'dir. Demek ki pürüzsüzdür ve $\varphi^*\pi^*g = (\pi \circ \varphi)^*g = \pi^*g$'dir.

*Madde 2.* @thm:covr-orbit gereğince $q$ bir örtü dönüşümüdür ve açıktır. Demek ki $M/\Gamma$ ikinci sayılabilirdir. Hausdorff olduğunu gösterelim. $x, y \in M$ farklı yörüngelerde olsun. $y$ merkezli, $\epsilon$ yarıçaplı $V$ yuvarı için $\gamma V$ kümeleri ikişer ikişer ayrık olacak biçimde bir $\epsilon > 0$ vardır (@thm:tlie-distance-metrizes). Demek ki $x$'in yörüngesinin en çok bir noktası $V$'dedir ve $\delta = \inf_\gamma d(\gamma x, y) > 0$'dır. $B_x$ ve $B_y$, $x$ ve $y$ merkezli, $\frac{\delta}{2}$ yarıçaplı yuvarlar olsun. $\gamma B_x$ ile $\gamma' B_y$'nin ortak bir noktası olsaydı $d(\gamma'^{-1}\gamma x, y) < \delta$ olurdu, ki bu yanlıştır. Demek ki $q(B_x)$ ve $q(B_y)$ ayrık açık kümelerdir.

$M/\Gamma$'nın haritaları $x \circ (q|_V)^{-1}$ olmak zorundadır; burada $V$, $M$'nin bir $x$ haritasının tanım kümesidir ve $\gamma V$ kümeleri ikişer ikişer ayrıktır. Her noktanın yakınında bir $(q|_{V'})^{-1} \circ q|_V$ dönüşümü, tek bir $\gamma \in \Gamma$'nın etkisidir ve bu pürüzsüzdür. Demek ki bu haritalar pürüzsüz bir atlas oluşturur ve $q$ bir yerel difeomorfizmadır. Lifleri $\Gamma$'nın yörüngeleridir. @thm:rmet-quotient-metric gereğince $q$'yu bir Riemann batırması, yani bir yerel izometri, yapan tek bir metrik vardır.
:::

## Projektif uzaylar ve mercek uzayları

$\{ 1, -1 \}$ grubu $S^n$ üzerinde serbest olarak ve izometrilerle etki eder, dolayısıyla etki bir örtü uzayı etkisidir (@lem:covr-finite-free). Demek ki $\mathbb{R}P^n$'nin, yerel olarak $S^n$'nin metriği olan bir metriği vardır. $[x]$ ile $[y]$'nin uzaklığı $\arccos |x \cdot y|$'dir: $x$'in $y$'ye ve $-y$'ye uzaklıklarının küçüğü. Nedeni, $\mathbb{R}P^n$'deki bir eğrinin, $x$'ten $y$'ye ya da $-y$'ye giden aynı uzunlukta bir eğriye yükselmesidir.

$\zeta = e^{2\pi i/p}$ ve $q$, $p$ ile aralarında asal olsun. $S^3$'ün $(z_1, z_2) \mapsto (\zeta z_1, \zeta^q z_2)$ izometrisi, etkisi bir örtü uzayı etkisi olan, $p$ mertebeli bir grup üretir (@prop:covr-lens). Demek ki $L(p, q)$ mercek uzayının, yerel olarak $S^3$'ün metriği olan bir metriği vardır.

## Düz simitler

$v_1, \dots, v_n$, $\mathbb{R}^n$'nin bir tabanı olsun. $\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ kümesi $\mathbb{R}^n$ içinde bir kafestir. Verilen bir yuvarda $\Lambda$'nın yalnızca sonlu çoklukta noktası bulunur, çünkü bunların tabana göre koordinatları sınırlı tam sayılardır. Demek ki $\Lambda$'nın sıfırdan farklı bir en kısa vektörü vardır. $\ell$ onun uzunluğu ve $V$, $\frac{\ell}{2}$ yarıçaplı bir yuvar ise $\lambda \in \Lambda$ olan $\lambda + V$ kümeleri ikişer ikişer ayrıktır. Demek ki $\Lambda$ ile ötelemeler bir örtü uzayı etkisidir.

::: definition def:rmet-flat-torus (Düz simit)
$n$ boyutlu bir **düz simit** (flat torus), bir $\Lambda$ kafesine göre, @prop:rmet-covering-metric metriğini taşıyan $\mathbb{R}^n/\Lambda$ bölüm uzayıdır.
:::

Standart tabanı $v_1, \dots, v_n$'ye gönderen doğrusal dönüşüm, $\mathbb{R}^n/\mathbb{Z}^n$'den $\mathbb{R}^n/\Lambda$'ya bir difeomorfizma verir. Demek ki aynı boyuttaki bütün düz simitler difeomorftur, ama uzunluklar onları birbirinden ayırabilir. $\mathbb{R}^n/\Lambda$'daki kapalı bir eğri, bir $x$ noktasından $\lambda \in \Lambda$ olan $x + \lambda$'ya giden bir eğriye yükselir ve ancak ve ancak $\lambda = 0$ ise bir noktaya büzülebilir (@thm:covr-orbit). Uzunluğu en az $|\lambda|$'dır; doğru parçası için eşitlik vardır. Demek ki bir noktaya büzülemeyen en kısa kapalı eğrilerin uzunluğu, $\Lambda$'nın sıfırdan farklı en kısa vektörünün uzunluğudur.

::: example ex:rmet-square-hexagon (Kare simit ve altıgen simit)
$\mathbb{Z}^2$ kare kafesinin en kısa uzunluğu $1$'dir. Altıgen kafes, uzunlukları aynı $s$ olan ve aralarındaki açı $\frac{\pi}{3}$ olan iki vektörle gerilir. Hücresinin alanı $\frac{\sqrt3}{2} s^2$'dir ve bu, $s = \sqrt{2/\sqrt3} = 1.07457$ için $1$'dir. Demek ki iki simidin alanı aynıdır ve bunlar izometrik değildir (@fig:rmet-tori).
:::

::: figure fig:rmet-tori {fig=g8-rmet-tori width=0.95}
Hücrelerinin alanı $1$ olan iki kafes ve sıfırdan farklı en kısa vektörleri. (a) Kare kafeste uzunluğu $1$ olan dört tane vardır. (b) Altıgen kafeste uzunluğu $1.07457$ olan altı tane vardır.
:::

::: proposition prop:rmet-flat-tori (Düz simitler ne zaman izometriktir)
$\mathbb{R}^n/\Lambda$ ve $\mathbb{R}^n/\Lambda'$ düz simitleri, ancak ve ancak $A\Lambda = \Lambda'$ olan bir $A \in O(n)$ ortogonal matrisi varsa izometriktir.
:::

::: proof
$q, q'$ iki bölüm dönüşümü olsun. $A \in O(n)$ ile $A\Lambda = \Lambda'$ ise $q(x) \mapsto q'(Ax)$ iyi tanımlı, birebir örten bir dönüşümdür. Yerel olarak $q' \circ A \circ q^{-1}$'dir, dolayısıyla bir izometridir.

Tersine, $F \colon \mathbb{R}^n/\Lambda \to \mathbb{R}^n/\Lambda'$ bir izometri olsun. $\mathbb{R}^n$ basit bağlantılı olduğundan $F \circ q$'nun, $q' \circ \tilde{F} = F \circ q$ olan bir $\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ yükseltmesi vardır (@cor:covr-simply-connected-lift). $\tilde{E}$, $F^{-1} \circ q'$'nün $\tilde{E}(\tilde{F}(0)) = 0$ olan yükseltmesi olsun. O zaman $\tilde{E} \circ \tilde{F}$ ile birim dönüşüm, $q$'nun $0$'da çakışan yükseltmeleridir, dolayısıyla eşittirler. Aynı yolla $\tilde{F} \circ \tilde{E}$ de birim dönüşümdür. Demek ki $\tilde{F}$ birebir örtendir ve $q$, $q'$ ile $F$ öyle olduğundan bir yerel izometridir. Bu nedenle $\mathbb{R}^n$'nin bir izometrisidir ve uzaklıkları korur.

$b = \tilde{F}(0)$ ve $A(x) = \tilde{F}(x) - b$ koyalım. O zaman $A$ uzaklıkları korur ve $A(0) = 0$'dır. $2 \, x \cdot y = |x|^2 + |y|^2 - |x - y|^2$'den, $A$'nın standart iç çarpımı koruduğu çıkar. Demek ki $A(e_i)$'ler bir ortonormal tabandır ve $A(x) \cdot A(e_i) = x_i$, $A$'nın doğrusal olduğunu gösterir. Bu nedenle $A \in O(n)$'dir.

$\lambda \in \Lambda$ için $q'(\tilde{F}(\lambda)) = F(q(\lambda)) = F(q(0)) = q'(\tilde{F}(0))$'dır. Demek ki $A\lambda = \tilde{F}(\lambda) - \tilde{F}(0) \in \Lambda'$'dür. Aynısı, doğrusal kısmı $A^{-1}$ olan $\tilde{E}$ için de geçerlidir. Demek ki $A\Lambda = \Lambda'$'dür.
:::

$A$ matrisinin determinantı $-1$ olabilir, dolayısıyla bir kafes ile ayna görüntüsü izometrik simitler verir.

$2$ boyutta soruyu bir hesap belirler. $\Lambda$'nın bir $a, b$ tabanına, şu koşulu sağlıyorsa indirgenmiş deyin:
$$ 0 \le 2 \langle a, b \rangle \le |a|^2 \le |b|^2 . $$ {#eq:rmet-reduced}

::: algorithm alg:rmet-lattice (Bir düzlem kafesinin indirgenmiş tabanı)
1. girdi: kafesin bir $a, b$ tabanı
2. $|b| < |a|$ ise $a$ ile $b$'nin yerini değiştirin
3. $m$, $\frac{\langle a, b \rangle}{|a|^2}$'ye en yakın bir tam sayı ve $c = b - ma$ olsun
4. $|c| < |b|$ ise $b$'nin yerine $c$ koyun ve 2. adıma gidin
5. $\langle a, b \rangle < 0$ ise $b$'nin yerine $-b$ koyun
6. $a, b$'yi döndürün
:::

2\. adıma her dönüş $|a|^2 + |b|^2$'yi küçültür ve verilen bir kafes vektöründen daha kısa olan yalnızca sonlu çoklukta kafes vektörü vardır, dolayısıyla döngü sona erer. O zaman $|c| \ge |b|$'dir, dolayısıyla $2|\langle a, b \rangle| \le |a|^2$'dir ve @eq:rmet-reduced sağlanır. `examples/G8/metrics` içindeki `Reduce` fonksiyonu $(4, 1), (7, 4)$'ü $(-1, 2), (-4, -1)$'e çevirir; burada $|a|^2 = 5$, $\langle a, b \rangle = 2$ ve $|b|^2 = 17$'dir.

$|a|^2, \langle a, b \rangle, |b|^2$ sayıları simidin izometri sınıfını belirler. $k, l$ tam sayılar ve $l \ne 0$ olsun. @eq:rmet-reduced gereğince
$$ |ka + lb|^2 \ge (k^2 - |kl| + l^2) |a|^2 + l^2 (|b|^2 - |a|^2) \ge |b|^2 , $$ {#eq:rmet-lattice-minima}
çünkü $k^2 - |kl| + l^2 \ge 1$'dir. Demek ki $|a|$, sıfırdan farklı bir vektörün en kısa uzunluğudur ve $|b|$, uzunluğu en çok $\rho$ olan kafes vektörlerinin düzlemi gerdiği en küçük $\rho$ sayısıdır. Hücrenin, karesi $|a|^2|b|^2 - \langle a, b \rangle^2$ olan alanı da $\langle a, b \rangle \ge 0$'ı belirler. Demek ki kafes üç sayıyı belirler. Tersine, bunlar iki kafes için aynıysa, bir indirgenmiş tabandan ötekine giden doğrusal dönüşüm ortogonaldir ve simitler @prop:rmet-flat-tori gereğince izometriktir.

::: check chk:rmet-quotients
1. $(1, 0), (0, 2)$ ile ve $(1, 0), (1, 2)$ ile gerilen kafeslerin simitleri izometrik midir?
2. $(2, 0)$ ve $(1, 1)$ ile gerilen kafesin indirgenmiş sayılarını hesaplayın. Bu hangi simittir?
:::
