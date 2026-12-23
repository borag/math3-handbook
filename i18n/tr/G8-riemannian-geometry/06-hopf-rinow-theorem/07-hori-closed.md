---
title: "Işınlar, doğrular ve kapalı jeodezikler"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/07-hori-closed.md
source_hash: "9b2b4518"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Işınlar

::: definition def:hori-ray (Işın ve doğru)
$M$ bağlantılı bir Riemann manifoldu olsun. Herhangi iki noktası arasında en kısa olan, yani bütün $s, t \ge 0$ için $d(\gamma(s), \gamma(t)) = |s - t|$ olan birim hızlı bir $\gamma \colon [0, \infty) \to M$ jeodeziğine **jeodezik ışın** (geodesic ray) denir. Bütün $s, t \in \mathbb{R}$ için aynı özelliği taşıyan bir $\gamma \colon \mathbb{R} \to M$ jeodeziğine **jeodezik doğru** (geodesic line) denir.
:::

$\mathbb{R}^n$'de ve $\mathbb{H}^n$'de birim hızlı her jeodezik bir jeodezik doğrudur. $S^1 \times \mathbb{R}$ silindiri üzerinde, silindirin çevresini dolaşan bir jeodezik ışın değildir, çünkü yarım turdan sonra öbür taraf daha kısadır. $\{\theta\} \times \mathbb{R}$ ana doğruları jeodezik doğrudur. Kompakt bir manifoldun ışını yoktur, çünkü uzaklığı sınırlıdır.

::: proposition prop:hori-ray (Işınlar vardır)
$M$ tam ve bağlantılı olsun ve kompakt olmasın. O zaman her $p \in M$ noktasında bir ışın başlar.
:::

::: proof
@thm:hori-hopf-rinow (b) gereğince $M$ sınırlı değildir. Dolayısıyla $r_k = d(p, q_k) \to \infty$ olan $q_k$ noktaları vardır. $|v_k| = 1$ ile $t \mapsto \exp_p(tv_k)$, $0 \le t \le r_k$, $p$'den $q_k$'ye giden bir en kısa jeodezik olsun. $T_pM$'nin birim küresi kompakttır. Dolayısıyla $v_k \to v$ olan bir alt diziye geçebiliriz. $s, t \ge 0$ olsun. Büyük $k$ için $r_k \ge s, t$'dir, dolayısıyla $d(\exp_p(sv_k), \exp_p(tv_k)) = |s - t|$'dir. $\exp_p$ dönüşümü ve uzaklık süreklidir. Demek ki $d(\exp_p(sv), \exp_p(tv)) = |s - t|$'dir ve $t \mapsto \exp_p(tv)$ bir ışındır.
:::

Bir jeodezik doğru var olmak zorunda değildir. Kompakt bir küme manifoldu, ikisi sınırlı olmayan parçalara ayırıyorsa manifoldun bir jeodezik doğrusu vardır (@exr:hori-line).

## Kapalı jeodezikler

::: definition def:hori-closed-geodesic (Kapalı jeodezik)
Sabit olmayan ve bir $T > 0$ periyodu olan, yani bütün $t$'ler için $\gamma(t + T) = \gamma(t)$ olan bir $\gamma \colon \mathbb{R} \to M$ jeodeziğine **kapalı jeodezik** (closed geodesic) denir. Uzunluğu, en küçük periyot üzerindeki uzunluktur.
:::

$\gamma(0) = \gamma(T)$'de köşesi yoktur. Yalnızca başlangıç noktasına geri dönen bir jeodeziğin köşesi olabilir.

Bir ilmek, $c(0) = c(1)$ olan sürekli bir $c \colon [0, 1] \to M$ dönüşümüdür. İki ilmek arasında ilmeklerden oluşan bir homotopi varsa bunlar serbest homotoptur. Taban noktası hareket edebilir. Sınıflar serbest homotopi sınıflarıdır. Sabit bir ilmek içeren bir sınıf aşikârdır.

::: lemma lem:hori-near-loops (Birbirine yakın ilmekler)
$M$ kompakt ve bağlantılı bir Riemann manifoldu olsun. Şu özellikleri taşıyan bir $\delta > 0$ vardır.

1. $d(x, y) < \delta$ için $x$'ten $y$'ye giden yalnız bir $[0, 1] \to M$ en kısa jeodeziği vardır ve onun $x$'teki $V(x, y) \in T_xM$ hız vektörü $(x, y)$'nin pürüzsüz bir fonksiyonudur.
2. $c_0, c_1$ ilmekleri bütün $t$'ler için $d(c_0(t), c_1(t)) < \delta$ koşulunu sağlıyorsa serbest homotopturlar. Uzunluğu $\delta$'dan küçük olan bir ilmek aşikâr sınıftadır.
:::

::: proof
$M$'yi @lem:rgeo-uniformly-normal içindeki $W$ kümeleriyle örtün. Kompakt $M$ uzayının bu örtü için bir $\delta$ Lebesgue sayısı vardır: $d(x, y) < \delta$ olan iki nokta aynı $W$'nin içindedir. @thm:rgeo-locally-shortest gereğince $x$'ten $y$'ye yalnız bir en kısa jeodezik vardır ve bu, lemmadaki $v$ vektörüyle $\exp_x(tv)$'dir. Bu, 1'i ispatlar. 2 için homotopi $H(s, t) = \exp_{c_0(t)}(s \, V(c_0(t), c_1(t)))$'dir. Süreklidir ve her $H(s, \cdot)$ bir ilmektir. Uzunluğu $\delta$'dan küçük olan bir $c$ ilmeği için, bütün $t$'lerde $d(c(t), c(0)) < \delta$'dır, dolayısıyla $c$ sabit bir ilmeğe homotoptur.
:::

::: theorem thm:hori-closed-geodesic (Bir sınıfın en kısa ilmekleri)
$M$ kompakt ve bağlantılı bir Riemann manifoldu olsun ve $\mathcal{C}$, ilmeklerin aşikâr olmayan bir serbest homotopi sınıfı olsun. O zaman $\mathcal{C}$, uzunluğu en küçük olan bir ilmek içerir. Böyle her ilmek, hızı sabitse, bir kapalı jeodeziktir.
:::

::: proof
*Plan: Ascoli teoremi gereğince, uzunlukları infimuma giden ilmeklerin bir limiti vardır. Limitin bir köşesi daha kısa bir ilmeğe izin verirdi.*

$\delta$'yı @lem:hori-near-loops lemmasından alın ve $\ell$, $\mathcal{C}$'nin ilmeklerinin uzunluklarının infimumu olsun.

*Kırık jeodezikler.* $c \in \mathcal{C}$ olsun. Her $[t_{i-1}, t_i]$ parçasının görüntüsünün çapı $\frac{\delta}{2}$'den küçük olacak biçimde bir bölüntü seçin. Her parçanın yerine uçları arasındaki en kısa jeodeziği koyun. Yeni ilmek $c$'ye $\delta$'dan yakındır, dolayısıyla $\mathcal{C}$'dedir. $c$'den uzun değildir. Demek ki $\ell$ sonludur ve $\ell_k \to \ell$ sabit hızlı $c_k \in \mathcal{C}$ kırık jeodezikleri vardır. @lem:hori-near-loops gereğince $\ell \ge \delta > 0$'dır. $\ell_k \le \ell + 1$ alabiliriz.

*Bir limit.* @prop:pou-compact-embedding gereğince bir $\iota \colon M \to \mathbb{R}^N$ gömmesi vardır. Sürekli $|d\iota(v)|$ fonksiyonunun, kompakt $M$'nin birim vektörleri üzerinde bir $\Lambda$ maksimumu vardır. Dolayısıyla, eğrilerin uzunluklarının gösterdiği gibi, $|\iota(x) - \iota(y)| \le \Lambda \, d(x, y)$'dir. Demek ki
$$ |\iota(c_k(s)) - \iota(c_k(t))| \le \Lambda \, d(c_k(s), c_k(t)) \le \Lambda(\ell + 1) |s - t| . $$ {#eq:hori-equicontinuous}
$\iota \circ c_k \colon [0, 1] \to \mathbb{R}^N$ dönüşümleri eş sürekli ve sınırlıdır. @thm:fsp-ascoli ve @prop:fsp-comparison gereğince bir alt dizi düzgün yakınsar. Limitin değerleri kompakt $\iota(M)$ kümesindedir. $\iota(M)$ kompakt olduğundan $\iota(M) \to M$ ters dönüşümü $d$ uzaklığı için düzgün süreklidir. Dolayısıyla $M$'de, $t$'ye göre düzgün olarak $d(c_k(t), c(t)) \to 0$ olan bir $c$ ilmeği vardır.

@lem:hori-near-loops gereğince $c$, büyük $k$ için $c_k$'ye serbest homotoptur, dolayısıyla $c \in \mathcal{C}$'dir. @lem:hori-semicontinuous gereğince $L(c) \le \ell$'dir, dolayısıyla $L(c) = \ell$'dir. $d(c_k(s), c_k(t)) \le \ell_k |s - t|$'nin limiti $d(c(s), c(t)) \le \ell |s - t|$'dir.

*Köşe yoktur.* $c$'yi $1$ periyoduyla $\mathbb{R}$'ye genişletin. Son eşitsizlik yine geçerlidir. $s < t$ ve $\ell(t - s) < \frac{\delta}{2}$ olsun. $d(c(s), c(t)) = \ell(t - s)$ olduğunu iddia ediyoruz. Değilse, $[s, t]$ üzerinde $c$'nin yerine $c(s)$'den $c(t)$'ye en kısa jeodeziği koyun ve $c'$, $s$'den $s + 1$'e yeni ilmek olsun. $[s, t]$ üzerinde iki ilmek de $c(s)$'ye $\frac{\delta}{2}$'den yakın kalır, dolayısıyla $c'$, $c$'ye serbest homotoptur. $c$'nin $[t, s + 1]$ üzerindeki parçasının uzunluğu en çok $\ell(1 - (t - s))$'dir. Dolayısıyla $L(c') < \ell(t - s) + \ell(1 - (t - s)) = \ell$'dir ve bu, $\ell$'nin seçimiyle çelişir. Bu, iddiayı ispatlar ve @lem:hori-metric-geodesic gereğince $c$, $\mathbb{R}$ üzerinde bir jeodeziktir. Periyodu $1$, hızı $\ell > 0$'dır. Bu adım yalnızca $c$'nin hızının sabit ve uzunluğunun $\ell$ olduğunu kullanır, dolayısıyla $\mathcal{C}$'nin her en kısa ilmeği için geçerlidir.
:::

Son adımda $s$ herhangi bir an olabilir, dolayısıyla limitin taban noktasında da köşesi yoktur.

::: example ex:hori-torus-classes (Düz simitler)
$\mathbb{R}^2/\mathbb{Z}^2$'deki bir ilmek, $\mathbb{R}^2$'de, $(a, b) \in \mathbb{Z}^2$ ile $x$'ten $x + (a, b)$'ye giden bir eğriye yükselir. İlmeklerin bir homotopisi de yükselir, dolayısıyla $(a, b)$ değişmez ve sınıfı belirler. Eğrinin uzunluğu en az $\sqrt{a^2 + b^2}$'dir ve eşitlik doğru parçası için sağlanır. Demek ki $(1, 2)$ sınıfının en kısa ilmekleri $(1, 2)$ yönündeki doğru parçalarıdır ve uzunlukları $\sqrt5$'tir. @fig:hori-classes altı sınıf gösteriyor. Her noktadan böyle bir ilmek geçer, dolayısıyla en kısa ilmek biricik değildir.
:::

::: figure fig:hori-classes {fig=g8-hori-classes width=1.0}
Kare simit üzerinde altı $(a, b)$ sınıfının birer en kısa ilmeği, karşılıklı kenarları yapıştırılmış birim karede çizilmiş.
:::

::: example ex:hori-cylinder-geodesic (Hiperbolik silindir)
@ex:hori-hyperbolic-cylinder içindeki $C_\lambda$ silindirinin çevresini bir kez dolaşan bir ilmek, $(s, \varphi)$'den $(s + \log\lambda, \varphi)$'ye giden bir eğriye yükselir. @eq:hori-cylinder gereğince uzunluğu en az $\int |ds|/\sin\varphi \ge \log\lambda$'dır. Eşitlik yalnızca $\varphi = \frac{\pi}{2}$ için sağlanır. Demek ki bu sınıfın en kısa uzunluğu $\log\lambda$'dır ve en kısa ilmek, $x = 0$ yarı doğrusunun görüntüsüdür.

Parametresi farkıyla başka kapalı jeodezik yoktur. $\tilde{\gamma}$, bir kapalı jeodeziğin $\mathbb{H}^2$'ye bir yükseltmesi olsun. O zaman bir $k$ için $\tilde{\gamma}(t + T) = \lambda^k \tilde{\gamma}(t)$'dir ve $\mathbb{H}^2$'nin kapalı jeodeziği olmadığından $k \ne 0$'dır. Demek ki $\tilde{\gamma}$'nın görüntüsü $z \mapsto \lambda^k z$ altında değişmezdir. Bir yarım çember ve bir $x = x_0 \ne 0$ yarı doğrusu değişmez değildir, dolayısıyla görüntü $x = 0$ yarı doğrusudur.
:::

$C_\lambda$ yüzeyi kompakt değildir, ama en kısa ilmek vardır. Genel durumda bu doğru değildir.

::: example ex:hori-horn (En kısa ilmeği olmayan bir sınıf)
$M = \mathbb{R} \times S^1$, $dr^2 + e^{-2r} d\theta^2$ metriğiyle verilsin. @exr:rgeo-cylinder gereğince tamdır. $r$ yüksekliğindeki çemberin uzunluğu $2\pi e^{-r}$'dir ve $r \to \infty$ iken $0$'a gider. Bütün bu çemberler, aşikâr olmayan aynı sınıftadır. Demek ki uzunlukların infimumu $0$'dır ve sınıfın hiçbir ilmeğinin uzunluğu $0$ değildir (@fig:hori-horn).
:::

::: figure fig:hori-horn {fig=g8-hori-horn width=0.85}
Boynuzun $r \ge 0$ parçası, $\mathbb{R}^3$'te yarıçapı $e^{-r}$ olan dönel yüzeydir. $r = 0$, $0.5$, $1$, $1.5$ ve $2$'deki çemberler aynı sınıftadır. Uzunlukları $6.28$, $3.81$, $2.31$, $1.40$ ve $0.85$'tir.
:::

::: check chk:hori-closed
1. $z = x^2 + y^2$ paraboloidinin en alçak noktasından çıkan bir ışını var mıdır?
2. @thm:hori-closed-geodesic teoreminin ispatı boynuz için hangi adımda bozulur?
3. $S^2$ üzerinde sabit ilmeklerin sınıfı biricik sınıftır. Teorem $S^2$ üzerindeki kapalı jeodezikler hakkında ne söyler?
:::
