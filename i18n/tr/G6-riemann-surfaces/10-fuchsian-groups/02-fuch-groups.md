---
title: "Fuchs grupları"
source: content/G6-riemann-surfaces/10-fuchsian-groups/02-fuch-groups.md
source_hash: "297e6c3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\mathbb{D} \to X$ örtüsünün grubu sabit noktasız etki eder. Döşemelerin grupları bir karonun dönmelerini de içerebilir, bu yüzden artık sabit noktalara izin veriyoruz. $H$ ile çalışır ve şunu yazarız:
$$ \operatorname{PSL}(2, \mathbb{R}) = \operatorname{SL}(2, \mathbb{R}) / \{ \pm I \} \cong \operatorname{Aut}(H) , $$
burada $\pm M$, $z \mapsto \frac{az + b}{cz + d}$ dönüşümünün yerini tutar (@prop:conf-half-plane-automorphisms). $z = x + iy$ için sık sık şunu kullanacağız:
$$ \operatorname{Im}(Mz) = \frac{\operatorname{Im} z}{|cz + d|^2} . $$ {#eq:fuch-imaginary-part}

## Üç otomorfizma tipi

@thm:conf-types gereğince bir Möbius dönüşümü, izine göre parabolik, eliptik, hiperbolik ya da loksodromiktir. Buradaki matrisler gerçektir, dolayısıyla son tip ortaya çıkmaz.

::: proposition prop:fuch-trace-types ($H$'deki tipler) {lean="none: Lean proves only that the trace sorts the matrices into the elliptic, parabolic and hyperbolic types of Mathlib; the fixed points, the rotation and the normal forms are missing"}
$\operatorname{PSL}(2, \mathbb{R})$'deki $T \neq 1$'in izi $\pm \tau$ olsun.

1. $|\tau| < 2$ ise $T$ eliptiktir. $H$'de tam olarak bir $p$ sabit noktası vardır ve $w(p) = 0$ olan bir $w$ disk koordinatında bir $w \mapsto e^{i \theta} w$ dönmesidir.
2. $|\tau| = 2$ ise $T$ paraboliktir. Sonsuzda tam olarak bir sabit noktası vardır, $H$'de yoktur; $\operatorname{PSL}(2, \mathbb{R})$'de $z \mapsto z + 1$'e ya da $z \mapsto z - 1$'e eşleniktir.
3. $|\tau| > 2$ ise $T$ hiperboliktir. Sonsuzda tam olarak iki sabit noktası vardır, $H$'de yoktur; $\lambda > 1$ ve $\sqrt{\lambda} + 1/\sqrt{\lambda} = |\tau|$ olmak üzere $z \mapsto \lambda z$'ye eşleniktir.
:::

::: proof
Sabit noktalar $cz^2 + (d - a) z - b = 0$'ın çözümleridir; $c = 0$ ise $z = \infty$ da bir çözümdür. Diskriminant $(d - a)^2 + 4bc = \tau^2 - 4$'tür. Demek ki ya birbirinin eşleniği iki sabit nokta, ya gerçek ya da sonsuz olan yalnız bir sabit nokta, ya da böyle iki sabit nokta vardır.

Birinci durumda $w = \frac{z - p}{z - \bar{p}}$ olsun. O zaman $T$, $\mathbb{D}$'nin $0$'ı sabit bırakan bir otomorfizması olur, dolayısıyla bir dönmedir (@thm:conf-disc-automorphisms). İkinci durumda $\operatorname{PSL}(2, \mathbb{R})$'nin bir elemanı sabit noktayı $\infty$'a taşır. O zaman $T(z) = \lambda z + b$'dir ve $\infty$ biricik sabit nokta olduğundan $\lambda = 1$'dir. $\mu > 0$ olan bir $z \mapsto \mu z$ dönüşümü $b = \pm 1$ yapar. Üçüncü durumda sabit noktaları $0$'a ve $\infty$'a taşırız, gerekirse $- 1/z$ ile yerlerini değiştiririz. O zaman $\lambda > 1$ ile $T(z) = \lambda z$'dir ve matrisinin elemanları $\sqrt{\lambda}$ ve $1/\sqrt{\lambda}$'dır.
:::

Örneğin $z \mapsto 2z$ hiperbolik, $z \mapsto z + 1$ parabolik, $z \mapsto - 1/z$ ise sabit noktası $i$ ve $\theta = \pi$ olmak üzere eliptiktir. @fig:fuch-types noktaların nasıl hareket ettiğini gösterir.

::: figure fig:fuch-types {fig=g6-fuch-types width=1.0}
$H$'deki bir $z$ noktası için $T^n(z)$ noktaları. (a) Eliptik: noktalar, sabit noktanın çevresindeki hiperbolik bir çember üzerindedir; burada $T^6 = 1$'dir. (b) Parabolik: $T(z) = z + 1$ yatay doğrular boyunca hareket ettirir. (c) Hiperbolik: $T(z) = \frac{3}{2} z$, $0$'dan çıkan ışınlar boyunca, $0$'dan uzağa ve $\infty$'a doğru hareket ettirir.
:::

## Ayrık gruplar

::: definition def:fuch-fuchsian (Fuchs grubu)
$\operatorname{PSL}(2, \mathbb{R})$'nin ayrık olan bir $\Gamma$ alt grubuna **Fuchs grubu** (Fuchsian group) denir; ayrık olması şu demektir: $\{ I, - I \}$'nın $\operatorname{SL}(2, \mathbb{R}) \subset \mathbb{R}^4$'te öyle bir $W$ komşuluğu vardır ki $\Gamma$'daki hiçbir $\pm M \neq 1$'in $W$'de bir matrisi yoktur. $\Gamma$'nın eliptik bir elemanının $H$'deki sabit noktasına $\Gamma$ **Fuchs grubunun eliptik noktası** (elliptic point of the Fuchsian group) denir. $\Gamma_p$ sabitleyeninin eleman sayısı onun *mertebesidir*.
:::

::: lean def:fuch-fuchsian
:::

$C(z) = \frac{z - i}{z + i}$ yoluyla aynı sözcükler $\mathbb{D}$'nin otomorfizma grupları için de kullanılır.

::: theorem thm:fuch-discrete (Ayrık gruplar has süreksiz etki eder) {lean="none: Lean proves only that a discrete group acts properly discontinuously; the converse and the statements on stabilizers and discs are missing"}
$\Gamma$, $\operatorname{PSL}(2, \mathbb{R})$'nin bir alt grubu olsun. O zaman $\Gamma$ ancak ve ancak her $K \subset H$ kompakt kümesi için $gK \cap K \neq \varnothing$ olan yalnızca sonlu sayıda $g \in \Gamma$ varsa ayrıktır. Bu durumda:

1. $p \in H$ olan her $\Gamma_p$ sabitleyeni sonlu devirli bir gruptur;
2. her $p \in H$'nin, $g \in \Gamma_p$ için $gU = U$ ve öteki $g \in \Gamma$'lar için $gU \cap U = \varnothing$ olan, istenildiği kadar küçük $U$ açık diskleri vardır.
:::

::: proof
$K$ kompakt olsun ve $K$ üzerinde $|z| \leq R$ ve $\operatorname{Im} z \geq \varepsilon > 0$ olsun. $M$, $z \in K$ ve $Mz \in K$ olan bir matris olsun. @eq:fuch-imaginary-part gereğince $|cz + d|^2 \leq R/\varepsilon$'dur ve $|az + b| = |Mz| \, |cz + d|$ de sınırlıdır. $c \operatorname{Im} z$ ve $a \operatorname{Im} z$ sanal kısımları sınırlıdır, dolayısıyla $a$ ve $c$, sonra da $b$ ve $d$ sınırlıdır. Demek ki bütün bu $M$'ler $\mathbb{R}^4$'ün sınırlı bir kümesindedir.

$\Gamma$ ayrık olsun ve sonsuz sayıda $g$'nin $gK \cap K \neq \varnothing$'yi sağladığını varsayalım. Bunların matrislerinin, $\pm M_n$'leri birbirinden farklı olan yakınsak bir $M_n \to M$ dizisi vardır ve $\det M = 1$'dir. Demek ki $M_n^{-1} M_{n+1} \to I$'dır ve bu elemanlar $1$ değildir. Bu bir çelişkidir.

$\Gamma$ kompakt kümeler üzerindeki koşulu sağlasın. $\Gamma$ ayrık değilse, matrisleri $M_n \to I$ olan, birbirinden farklı sonsuz sayıda $g_n \in \Gamma$ vardır. O zaman $g_n i \to i$ olur. Demek ki $i$'nin çevresindeki kapalı bir $K$ diski ve bütün büyük $n$'ler için $g_n K$, $K$ ile kesişir; bu bir çelişkidir.

1. $K = \{ p \}$ ile $\Gamma_p$'nin sonlu olduğunu görürüz. $p$'deki bir $w$ disk koordinatında bu, $w \mapsto \zeta w$ dönmelerinin sonlu bir grubudur. $m$ elemanı varsa $\zeta$ sayıları $m$'inci dereceden birim köklerdir.
2. $K$, $p$'nin çevresinde kapalı bir hiperbolik disk olsun. Yalnızca sonlu sayıda $g \notin \Gamma_p$, $gK \cap K \neq \varnothing$'yi sağlar. $K$'ninkinden küçük olan ve bu $g$'ler için $2r < d(p, gp)$'yi sağlayan bir $r$ yarıçapı alın. Bu yarıçaplı $U$ açık diski bütün $g \notin \Gamma_p$ için $gU \cap U = \varnothing$'yi sağlar ve $\Gamma_p$ onu korur.
:::

Demek ki eliptik noktaların $H$'de yığılma noktası yoktur ve her yörünge, $H$'de yığılma noktası olmayan kapalı bir kümedir. Yörüngeler sonsuzda ayrık olmayabilir. $\Gamma$'nın eliptik elemanı yoksa madde 2, $\Gamma$'nın bir örtü uzayı etkisiyle etki ettiğini söyler (@def:covr-action). Tersine, $\Gamma$, $H$ üzerinde bir örtü uzayı etkisiyle etki etsin ve $V$, $i$'nin, görüntüleri ikişer ikişer ayrık olan bir komşuluğu olsun. $\Gamma$ ayrık olmasaydı bir $g_n \neq 1$ için $g_n i \in V$ olurdu. Demek ki @thm:unfm-quotients gereğince her hiperbolik Riemann yüzeyi, $H$'nin eliptik elemanı olmayan bir Fuchs grubuna göre $H/\Gamma$ bölüm uzayıdır. Kısım 10.6 böyle her bölüm uzayının bir Riemann yüzeyi olduğunu gösterir.

## Örnekler

::: example ex:fuch-modular-groups (Modüler grup ve alt grupları)
Elemanları tam sayı olan matrisler $\mathbb{R}^4$'ün ayrık bir alt kümesini oluşturur. Demek ki modüler grubun $\Gamma(1) = \operatorname{PSL}(2, \mathbb{Z})$ görüntüsü bir Fuchs grubudur, her alt grubu da öyledir. $N \geq 1$ için şöyle olsun:
$$ \Gamma_0(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : c \equiv 0 \bmod N \} , \qquad \Gamma(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : M \equiv I \bmod N \} . $$
Bunlar matris gruplarıdır. $H$ üzerinde etki ettiklerinde $\operatorname{PSL}(2, \mathbb{Z})$'deki görüntüleri için aynı adları kullanırız. Bu, indeks için önemlidir. $- I$ matrisi $\Gamma_0(N)$'dedir, dolayısıyla $\Gamma_0(N)$'nin indeksi matrisler için ve dönüşümler için aynıdır. Ama $N \geq 3$ için $- I \notin \Gamma(N)$'dir, dolayısıyla dönüşümler için indeks matrisler için olanın yarısıdır. Bir $p$ asalı için $\operatorname{SL}_2(\mathbb{F}_p)$ grubunun $p (p^2 - 1)$ elemanı vardır. Bu grup $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ t & 1 \end{pmatrix}$ tarafından üretilir, dolayısıyla $\operatorname{SL}_2(\mathbb{Z}) \to \operatorname{SL}_2(\mathbb{F}_p)$ indirgemesi örtendir. Demek ki $p \geq 3$ için $\Gamma(p)$'nin $\operatorname{PSL}(2, \mathbb{Z})$'deki indeksi $\frac{p(p^2 - 1)}{2}$'dir ve
$$ \operatorname{PSL}(2, \mathbb{Z}) / \Gamma(7) \cong \operatorname{PSL}(2, \mathbb{F}_7) $$ {#eq:fuch-level-seven}
grubunun $168$ elemanı vardır. @prop:fuch-trace-types gereğince $\operatorname{PSL}(2, \mathbb{Z})$'nin eliptik bir elemanının izi $0$ ya da $\pm 1$'dir. Bir $M \equiv \pm I \bmod 7$ matrisinin izi $\pm 2 \bmod 7$'dir. Demek ki $\Gamma(7)$'nin eliptik elemanı yoktur.
:::

Kısım 10.1'in sekizgen grubu ikinci bir örnektir. Ayrık olduğu döşemeden çıkacaktır. Genel olarak bir grubun ayrık olup olmadığını üreteçlerden görmek zordur. Örneğin $2\pi$'nin rasyonel bir katı olmayan bir açıyla dönme, ayrık olmayan bir grup üretir.

::: check chk:fuch-groups
1. $z \mapsto \frac{2z + 1}{z + 1}$ hangi tiptendir? Sabit noktalarını bulun.
2. Hangi $\lambda > 0$ için $z \mapsto z + 1$ ve $z \mapsto \lambda z$ bir Fuchs grubu üretir?
3. $\{ z \mapsto z + b : b \in \mathbb{Q} \}$ değişmeli grubunun bir Fuchs grubu olmadığını gösterin.
:::
