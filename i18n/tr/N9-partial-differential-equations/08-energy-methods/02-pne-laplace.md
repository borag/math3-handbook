---
title: "Laplace ve Dirichlet ilkesi"
source: content/N9-partial-differential-equations/08-energy-methods/02-pne-laplace.md
source_hash: "1c93dc8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç sınır koşulu

::: definition def:pne-dirichlet-integral (Dirichlet integrali)
Bir $U$ açık kümesi üzerinde $C^1$ sınıfından bir $v$ fonksiyonunun **Dirichlet integrali** (Dirichlet integral) şudur:
$$ D(v) = \int_U |\nabla v|^2 \, dx \in [0, \infty] . $$ {#eq:pne-dirichlet-integral}
:::

::: lean def:pne-dirichlet-integral
:::

$u$, ısı kaynağı $f$ olan, dengedeki bir $U$ cismindeki sıcaklık olsun. Yüzeyin sıcaklığını (Dirichlet) ya da yüzeyden içeri akan ısıyı (Neumann) belirleyebiliriz. Ya da yüzey havaya, daha sıcak olduğu yerde daha çok olmak üzere, ısı yitirir. Bu kayıp için bir $a \ge 0$ katsayısıyla Robin koşulunu elde ederiz.

::: proposition prop:pne-elliptic (Dirichlet, Neumann ve Robin için teklik) {lean="none: needs the Green identity with the normal derivative on a bounded domain, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun; $u_1$ ve $u_2$, $\bar U$ üzerinde $C^2$ sınıfından olsun ve $U$'da $-\Delta u_1 = -\Delta u_2$ olsun.

1. (Dirichlet) $\partial U$ üzerinde $u_1 = u_2$ ise $u_1 = u_2$'dir.
2. (Neumann) $\partial U$ üzerinde $\partial_\nu u_1 = \partial_\nu u_2$ ise $u_1 - u_2$, $U$'nun her bileşeni üzerinde sabittir.
3. (Robin) $U$ bağlantılı olsun ve $a \ge 0$, $\partial U$ üzerinde özdeş olarak $0$ olmayan sürekli bir fonksiyon olsun. $\partial U$ üzerinde $\partial_\nu u_1 + a u_1 = \partial_\nu u_2 + a u_2$ ise $u_1 = u_2$'dir.
:::

::: proof
$w = u_1 - u_2$ olsun. O zaman $\Delta w = 0$'dır. Madde 1 ve 2'de @eq:pne-laplace-energy içindeki sınır integrali $0$'dır. Demek ki $\nabla w = 0$'dır ve $w$ her bileşen üzerinde sabittir. Madde 1'de her bileşenin, $w = 0$ olan bir sınır noktası vardır. Demek ki sabitler $0$'dır. @exr:pne-robin 3. maddeyi ister.
:::

Dirichlet problemi için maksimum ilkesi daha fazlasını verir; üstelik her sınırlı açık küme ve $\bar U$ üzerinde yalnızca sürekli olan fonksiyonlar için (@cor:plp-uniqueness). Enerjiyle ispat diverjans teoremini ve $\partial_\nu w$'yi kullanır, dolayısıyla pürüzsüz bir sınır ve $\bar U$ üzerinde $C^2$ sınıfından fonksiyonlar gerektirir. Buna karşılık üç koşulun hepsini aynı satırla ele alır. Varlık hakkında hiçbir şey ispatlamaz. Neumann probleminin yalnızca verileri dengedeyse bir çözümü vardır (@ex:pcl-neumann, @exr:pne-neumann-condition).

$a \ge 0$ koşulu gereklidir. $(-1, 1)$ üzerinde $w = x$ fonksiyonu için $w'' = 0$'dır ve iki uçta da $\partial_\nu w - w = 0$'dır. Demek ki teklik $a = -1$ için bozulur.

## En küçük Dirichlet integrali

Şu ifadeye **Laplace denklemi için Dirichlet ilkesi** (Dirichlet's principle for the Laplace equation) denir: sınır değerleri verilen bütün fonksiyonlar arasında Dirichlet integrali en küçük olan, harmonik olandır.

::: theorem thm:pne-dirichlet (Dirichlet ilkesi) {lean="none: needs the Green identity on a bounded domain and the solution of the Dirichlet problem, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun ve $u$, $\bar U$ üzerinde $C^2$ sınıfından olsun. $\mathcal{A}$, $\bar U$ üzerinde $C^1$ sınıfından ve $\partial U$ üzerinde $v = u$ olan bütün $v$'lerin kümesi olsun.

1. $U$'da $\Delta u = 0$ ise bütün $v \in \mathcal{A}$ için şu geçerlidir:
$$ D(v) = D(u) + D(v - u) . $$ {#eq:pne-pythagoras}
Demek ki $D(v) \ge D(u)$'dur ve eşitlik yalnızca $v = u$ için vardır.
2. Tersine, bütün $v \in \mathcal{A}$ için $D(u) \le D(v)$ ise $U$'da $\Delta u = 0$'dır.
:::

::: proof
Plan: $D(u + \varphi)$'yi açın ve karışık terimde kısmi integrasyon yapın.

*Madde 1.* $\varphi = v - u$ olsun. O zaman $\partial U$ üzerinde $\varphi = 0$'dır ve şu geçerlidir:
$$ D(u + \varphi) = D(u) + 2 \int_U \nabla u \cdot \nabla\varphi \, dx + D(\varphi) . $$ {#eq:pne-expand}
$u$, $C^2$ sınıfından olduğundan $\varphi \nabla u$ alanı $\bar U$ üzerinde $C^1$ sınıfındandır. Diverjans teoremi gereğince şu geçerlidir:
$$ \int_U \nabla u \cdot \nabla\varphi \, dx = \int_{\partial U} \varphi \, \partial_\nu u \, dS - \int_U \varphi \, \Delta u \, dx = 0 . $$
Bu, @eq:pne-pythagoras eşitliğidir. $D(v) = D(u)$ ise $D(\varphi) = 0$'dır. Demek ki $\varphi$, $U$'nun her bileşeni üzerinde sabittir ve $\partial U$ üzerinde $\varphi = 0$ olduğundan bu sabit $0$'dır.

*Madde 2.* $\varphi \in C_c^\infty(U)$ ve $s \in \mathbb{R}$ olsun. O zaman $u + s\varphi \in \mathcal{A}$'dır ve @eq:pne-expand gereğince şu geçerlidir:
$$ 0 \le D(u + s\varphi) - D(u) = 2s \int_U \nabla u \cdot \nabla\varphi \, dx + s^2 D(\varphi) . $$
$s > 0$ ile ve $s < 0$ ile bölün ve $s \to 0$ olsun. Demek ki integral $0$'dır ve diverjans teoremi gereğince bütün $\varphi \in C_c^\infty(U)$ için $\int_U \varphi \, \Delta u \, dx = 0$'dır. $\Delta u$ bir noktada $0$ olmasaydı o noktanın çevresindeki bir yuvar üzerinde tek bir işaret taşırdı ve bu yuvarda $\varphi \ge 0$ ve $\varphi \ne 0$ olan bir $\varphi$ bir çelişki verirdi.
:::

@eq:pne-pythagoras formülü, $\int \nabla u \cdot \nabla v \, dx$ formu için Pisagor teoremidir. İspat, $\partial U$ üzerinde $\partial_\nu u$'yu gerektirir. Sınır değerleri sürekli olan bir harmonik fonksiyonun bu türevi olmak zorunda değildir ve @sec:pne-counterexample o zaman neyin bozulduğunu gösterir.

::: example ex:pne-disc (Disk üzerinde deneme fonksiyonları)
$U$, düzlemin birim diski, $r, \theta$ kutupsal koordinatlar ve $m \ge 1$ bir tam sayı olsun. Kutupsal koordinatlarda $|\nabla v|^2 = v_r^2 + r^{-2} v_\theta^2$'dir. $p > 1$ ya da $p = m = 1$ için $v = r^p \cos m\theta$ fonksiyonu $\bar U$ üzerinde $C^1$ sınıfındandır ve şu geçerlidir:
$$ D(v) = \pi \int_0^1 (p^2 + m^2) \, r^{2p - 1} \, dr = \frac\pi2 \Big( p + \frac{m^2}{p} \Big) . $$
Bütün bu fonksiyonların sınır değerleri $\cos m\theta$'dır. $p$ üzerinden minimum $p = m$'dedir; orada $v = r^m \cos m\theta$ harmoniktir ve $D(v) = \pi m$'dir. @fig:pne-dirichlet $m = 2$ durumunu gösteriyor: $p = 1.2$, $2$ ve $5$ kuvvetleri $2.267 \pi$, $2\pi$ ve $2.9 \pi$ verir.
:::

::: figure fig:pne-dirichlet {fig=n9-pne-dirichlet width=0.95}
Birim disk üzerinde $v = r^p \cos 2\theta$ deneme fonksiyonları. (a) $p = 1.2$, $2$ ve $5$ için $r^p$ profili. (b) $p$'ye göre $D(v)/\pi = \frac12 \big( p + \frac4p \big)$ sayısı; üç fonksiyon noktalarla gösterilmiştir. $p = 2$ harmonik fonksiyonunun değeri en küçüktür, $2$'dir.
:::

Bir kaynak engel değildir. @exr:pne-source, $-\Delta u = f$'nin çözümünün $\frac12 D(v) - \int_U f v \, dx$'i olabildiğince küçük yaptığını gösterir.

::: check chk:pne-laplace
1. Ayrık iki disk üzerindeki Neumann probleminin çözümleri vardır. Genel çözümün kaç serbest sabiti vardır?
2. $U = (0, 1)$ için, $v(0) = 0$ ve $v(1) = 1$ olan hangi fonksiyonun $\int_0^1 v'^2 \, dx$'i en küçüktür? $v = x^2$'nin @eq:pne-pythagoras eşitliğini sağladığını gösterin.
3. $u$ harmonik ve $\bar U$ üzerinde $C^2$ sınıfından olsun ve $v \in \mathcal{A}$, $D(v) \le D(u) + \varepsilon$'u sağlasın. $\nabla v - \nabla u$ hakkında ne söyleyebilirsiniz?
:::
