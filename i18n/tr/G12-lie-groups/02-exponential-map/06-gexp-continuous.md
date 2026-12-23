---
title: "Sürekli homomorfizmalar"
source: content/G12-lie-groups/02-exponential-map/06-gexp-continuous.md
source_hash: "0cd85c6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sürekli bir $f \colon \mathbb{R} \to \mathbb{R}$ dönüşümünün hiçbir noktada türevi olmayabilir. Ayrıca $f(s + t) = f(s) + f(t)$ ise $f(t) = f(1) t$'dir: bu önce rasyonel $t$ için, sonra süreklilikten bütün $t$ için geçerlidir. Aynısı bütün Lie gruplarında olur. Çarpım, sürekliliği pürüzsüzlüğe çevirir.

::: theorem thm:gexp-continuous-smooth (Sürekli homomorfizmalar pürüzsüzdür) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$F \colon G \to H$, Lie gruplarının sürekli bir homomorfizması olsun. O zaman $F$ pürüzsüzdür.
:::

::: proof
*Adım 1: $H$ içinde karekökler.* $H$'nin $\mathfrak{h}$ Lie cebiri üzerinde bir norm ve $\exp$, $B_{2\rho}$ açık yuvarından açık bir küme üzerine homeomorfizma olacak biçimde bir $\rho > 0$ alın. $V = \exp B_\rho$ olsun. $X \in B_\rho$ olan her $\exp X$'in $V$ içinde tek bir karekökü olduğunu ve bunun $\exp \frac{1}{2} X$ olduğunu ileri sürüyoruz. $K \in B_\rho$ olmak üzere $\exp K$ bir karekök olsun. O zaman $\exp 2K = \exp X$'tir ve hem $2K$ hem $X$, $B_{2\rho}$ içindedir. Demek ki $2K = X$'tir.

*Adım 2: $G = \mathbb{R}$ durumu.* $\gamma \colon \mathbb{R} \to H$ sürekli bir homomorfizma olsun. $|t| \le t_0$ için $\gamma(t) \in V$ olan bir $t_0 > 0$ seçin ve $t_0 X \in B_\rho$ olmak üzere $\gamma(t_0) = \exp(t_0 X)$ olsun. $\gamma(t_0/2)$ elemanı $V$ içindedir ve $\gamma(t_0)$'ın bir kareköküdür, dolayısıyla $\exp(t_0 X/2)$'dir. Tümevarımla $\gamma(t_0/2^m) = \exp(t_0 X/2^m)$'dir ve dolayısıyla $k \in \mathbb{Z}$ ve $m \ge 0$ olmak üzere bütün $t = t_0 k/2^m$ için $\gamma(t) = \exp(tX)$'tir. Bu sayılar $\mathbb{R}$ içinde yoğundur. Süreklilikten bütün $t$ için $\gamma(t) = \exp(tX)$'tir.

*Adım 3: genel durum.* $E_1, \dots, E_n$, $\mathfrak{g}$'nin bir tabanı olsun. Adım 2 gereğince, bütün $t$ için $F(\exp tE_i) = \exp(tY_i)$ olan $Y_i \in \mathfrak{h}$ vardır. Demek ki
$$ F\big( \exp(x_1 E_1) \cdots \exp(x_n E_n) \big) = \exp(x_1 Y_1) \cdots \exp(x_n Y_n) . $$ {#eq:gexp-second-kind-hom}
Sağ taraf $x$'e göre pürüzsüzdür. @prop:gexp-coordinates gereğince $x_i$'ler $e$'nin bir $U$ komşuluğu üzerinde koordinatlardır, dolayısıyla $F$, $U$ üzerinde pürüzsüzdür. $g \in G$ ve $u \in U$ için $F(gu) = F(g) F(u)$'dur, dolayısıyla $F$, $gU$ üzerinde pürüzsüzdür.
:::

::: example ex:gexp-circle-homs (Çemberin homomorfizmaları)
$F \colon S^1 \to S^1$ sürekli bir homomorfizma olsun. O zaman $t \mapsto F(e^{it})$ sürekli bir $\mathbb{R} \to S^1$ homomorfizmasıdır, dolayısıyla bir $c \in \mathbb{R}$ için $e^{ict}$'dir. $2\pi$'deki değeri $1$'dir, dolayısıyla $c \in \mathbb{Z}$'dir. Sürekli $S^1 \to S^1$ homomorfizmaları, $c \in \mathbb{Z}$ olan $z \mapsto z^c$ kuvvetleridir.
:::

::: corollary cor:gexp-unique-smooth (Tek bir pürüzsüz yapı) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Bir [[topological-group|topolojik grubun]], onu verilen topolojiyle bir Lie grubu yapan en çok bir pürüzsüz yapısı vardır.
:::

::: proof
$G_1$ ve $G_2$ böyle iki yapı için Lie grupları olsun. $G_1 \to G_2$ birim dönüşümü bir homomorfizmadır ve iki yönde de süreklidir. Teorem gereğince bir difeomorfizmadır.
:::

Çarpımı olmayan manifoldlar için bu yanlıştır: doğrunun başka pürüzsüz yapıları vardır, örneğin $t^3$ haritasıyla (@prop:smf-cube-root). O yapıda toplama $(0, 0)$'da pürüzsüz değildir, çünkü $(u^{1/3} + v^{1/3})^3$ olur. Sonuçta topolojinin verilmiş olması gerekir. Topolojisiz gruplar olarak $\mathbb{R}$ ve $\mathbb{R}^2$ izomorftur: seçim aksiyomu gereğince ikisi de $\mathbb{Q}$ üzerinde, tabanlarının kardinalitesi aynı olan vektör uzaylarıdır.

::: pitfall pit:gexp-abstract-homs (Sürekli olmayan homomorfizmalar)
Alttaki grupların bir homomorfizmasının sürekli olması gerekmez. $\mathbb{R}$'nin $\mathbb{Q}$ üzerindeki bir tabanı, $t \mapsto ct$ biçiminde olmayan toplamsal $\mathbb{R} \to \mathbb{R}$ dönüşümleri verir. @exr:gexp-borel böyle hiçbir dönüşümün Borel ölçülebilir olmadığını gösterir.
:::

::: check chk:gexp-continuous
1. $\mathbb{R}$'den, çarpma işlemiyle pozitif sayıların $\mathbb{R}_{>0}$ grubuna bütün sürekli homomorfizmaları bulun.
2. Adım 2, $\gamma$'nın sürekli olduğunu nerede kullanır? İki yer söyleyin.
3. Her sürekli $\mathbb{R}^2 \to S^1$ homomorfizması pürüzsüz müdür? Bunları listeleyin.
:::
