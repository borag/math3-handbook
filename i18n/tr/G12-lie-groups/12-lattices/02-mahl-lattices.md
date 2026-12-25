---
title: "Kafesler"
source: content/G12-lie-groups/12-lattices/02-mahl-lattices.md
source_hash: "a7a18e1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Gamma$, bir $G$ Lie grubunun ayrık bir alt grubu olsun. $\Gamma$ kapalıdır. Çünkü $\Gamma$'nın elemanları $G$'de yakınsarsa komşu elemanların oranları $e$'ye yakınsar, dolayısıyla sonunda $e$'dir. Sayma ölçüsü $\Gamma$ üzerinde hem bir sol hem bir sağ Haar ölçüsüdür, dolayısıyla $\Delta_\Gamma = 1$'dir. @thm:lhaa-quotient-measure gereğince $G/\Gamma$ uzayının, $0$'dan farklı değişmez bir Radon ölçüsü ancak ve ancak $\Gamma$ üzerinde $\Delta_G = 1$ ise vardır.

::: definition def:mahl-lattice (Bir Lie grubunda kafes)
$G/\Gamma$'nın, $0 < \lambda(G/\Gamma) < \infty$ olan $G$-değişmez bir $\lambda$ Radon ölçüsü varsa, bir $G$ Lie grubunun ayrık bir $\Gamma$ alt grubuna bir **Lie grubunda kafes** (lattice in a Lie group), kısaca $G$'de kafes denir. $G/\Gamma$ kompaktsa kafes *kokompakt*tır.
:::

::: lean def:mahl-lattice
:::

Sözle: bir [[lattice-in-lie-group|Lie grubunda kafes]], bölüm uzayının hacmi sonlu olan ayrık bir alt gruptur.

::: proposition prop:mahl-unimodular (Kafesi olan bir grup unimodülerdir) {lean="none: Mathlib has the modular function, but not this result for groups with a lattice"}
$G$'nin bir kafesi varsa $\Delta_G = 1$'dir.
:::

::: proof
$\Gamma$, $\lambda$ ölçüsüyle bir kafes olsun. O zaman $\Gamma$ üzerinde $\Delta_G = 1$'dir, dolayısıyla $D(g\Gamma) = \Delta_G(g)$, $G/\Gamma$ üzerinde sürekli bir fonksiyondur. Bir $h \in G$ için $c = \Delta_G(h) > 1$ olduğunu varsayalım. $k \in \mathbb{Z}$ için $E_k = \{ x \in G/\Gamma : c^k \le D(x) < c^{k + 1} \}$ olsun. Bu kümeler birbirinden ayrıktır ve $G/\Gamma$'yı örter. $D(hx) = c\,D(x)$ olduğundan $hE_k = E_{k + 1}$'dir ve bütün $E_k$'lerin ölçüsü aynıdır. $\lambda(G/\Gamma)$ sonlu olduğundan bu ölçü $0$'dır. O zaman $\lambda(G/\Gamma) = 0$'dır; bu bir çelişkidir.
:::

Bu yüzden $G$, $\mu_G$ Haar ölçüsüyle, unimodüler olsun. Ayrık bir $\Gamma$ alt grubu için $\lambda$'yı, $\Gamma$ üzerindeki sayma ölçüsüyle @eq:lhaa-weil Weil formülüne göre ölçekliyoruz. $G$ üzerindeki her $f \ge 0$ Borel fonksiyonu için
$$ \int_G f \, d\mu_G = \int_{G/\Gamma} \Big( \sum_{\gamma \in \Gamma} f(g\gamma) \Big) d\lambda(g\Gamma) . $$ {#eq:mahl-unfold}
$\operatorname{covol}(\Gamma) = \lambda(G/\Gamma) \in (0, \infty]$ sayısına, $\Gamma$ için, **ayrık alt grubun eş hacmi** (covolume of a discrete subgroup) denir. $\mu_G$'nin seçimine bağlıdır. $\Gamma$ alt grubu ancak ve ancak eş hacmi sonlu ise bir kafestir.

::: lemma lem:mahl-count (Bir temsilciler kümesinin hacmi) {lean="none: the proof is long and is left to a later pass"}
$\Gamma$, unimodüler bir $G$ Lie grubunun ayrık bir alt grubu ve $F \subseteq G$ bir Borel kümesi olsun.

1. $\mu_G(F) = \int_{G/\Gamma} n_F \, d\lambda$'dır; burada $n_F(g\Gamma)$, $g\Gamma \cap F$'nin eleman sayısıdır.
2. $F$ her $g\Gamma$ yan kümesiyle kesişiyorsa $\operatorname{covol}(\Gamma) \le \mu_G(F)$'dir.
3. $F$ hemen hemen her yan kümeyle tam olarak $m$ noktada kesişiyorsa $\operatorname{covol}(\Gamma) = \mu_G(F)/m$'dir.
:::

::: proof
Madde 1, $f = \mathbf{1}_F$ için @eq:mahl-unfold eşitliğidir. 2. maddede her yerde $n_F \ge 1$, 3. maddede hemen hemen her yerde $n_F = m$'dir.
:::

::: example ex:mahl-rn ($\mathbb{R}^n$ grubunda kafesler)
@lem:gexp-discrete gereğince $\mathbb{R}^n$'nin ayrık bir alt grubu, bağımsız vektörlerle $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$'dir. $k = n$ için hücre her yan kümeyle bir kez kesişir, dolayısıyla $\Gamma$, Lebesgue ölçüsüne göre eş hacmi $|\det(v_1, \dots, v_n)|$ olan bir kafestir. Bu, Kısım 12.1'in sayısıdır. $k < n$ için vektörleri bir tabana genişletin. $i \le k$ için $0 \le x_i < 1$ olan $\sum x_iv_i$'lerin kümesi her yan kümeyle bir kez kesişir ve hacmi sonsuzdur, dolayısıyla $\Gamma$, $\mathbb{R}^n$ grubunda bir kafes değildir. $G = \mathbb{R}^n$ için sözcüğün iki anlamı uyuşur.
:::

::: example ex:mahl-heisenberg (Heisenberg grubunun tam sayı noktaları)
@eq:gliea-heisenberg çarpımıyla $\mathrm{Heis}$'te $\Gamma$, koordinatları tam sayı olan noktaların alt grubu olsun. Şu geçerlidir:
$$ (x, y, z)(a, b, c) = (x + a, \, y + b, \, z + c + xb) . $$ {#eq:mahl-heis-coset}
$0 \le x + a < 1$ ve $0 \le y + b < 1$ olan $a$ ve $b$ tam sayılarını, sonra $0 \le z + c + xb < 1$ olan $c$'yi seçin. Üç seçimin üçü de tek bir yoldan yapılabilir. Demek ki $[0, 1)^3$ kutusu her yan kümeyle bir kez kesişir. @ex:lhaa-three-groups gereğince $dx \, dy \, dz$ ölçüsü bir Haar ölçüsüdür, dolayısıyla $\operatorname{covol}(\Gamma) = 1$'dir. Kapalı kutu kompakttır ve $\mathrm{Heis}/\Gamma$ üzerine gönderilir, dolayısıyla $\Gamma$ kokompakttır.

Kutu $\mathbb{Z}^3$'ün hücresine benzer, ama yüzleri başka bir biçimde yapıştırılmıştır (@fig:mahl-heisenberg). @eq:mahl-heis-coset gereğince $(x, 0, z)$ noktası, $(x, 1, z + x)$ ile aynı yan kümededir.
:::

::: figure fig:mahl-heisenberg {fig=g12-mahl-heisenberg width=0.62}
$\mathrm{Heis}$'in tam sayı noktalarının her yan kümesiyle bir kez kesişen bir kutu. $y = 0$ ön yüzü, $y = 1$ arka yüzüne $(x, 0, z) \mapsto (x, 1, z + x)$ ile yapıştırılır: öndeki yatay doğrular arkadaki eğik doğrular olur.
:::

::: example ex:mahl-axb-none (Kafesi olmayan bir grup)
$a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu unimodüler değildir (@ex:lhaa-axb). Demek ki @prop:mahl-unimodular gereğince kafesi yoktur. Bu şaşırtıcı olabilir, çünkü @ex:lhaa-axb örneğindeki $Q$ kutusunun grubu örten ötelemeleri vardır. $Q$'yu hareket ettiren $(2^k, 2^km)$ elemanları bir alt grup değildir. Örneğin $(2, 0)^{-1}(1, 1)(2, 0) = (1, \frac12)$ bunlardan biri değildir.
:::

::: pitfall pit:mahl-finite-not-compact
Kokompakt bir ayrık alt grup bir kafestir (@exr:mahl-cocompact), ama bir kafes kokompakt olmayabilir. Sıradaki kısımda $SL(2, \mathbb{Z})$, $SL(2, \mathbb{R})$'de bir kafestir ve bölüm uzayı kompakt değildir.
:::

::: check chk:mahl-lattices
1. $\mathbb{Z}$'nin hangi alt grupları $\mathbb{Z}$'de, hangileri $\mathbb{R}$'de kafestir?
2. Kompakt bir Lie grubunun her ayrık alt grubunun bir kafes olduğunu gösterin. $\mu_G(G) = 1$ ise eş hacmi nedir?
3. $\mu_G$'nin yerine $5\mu_G$ konsun. $\operatorname{covol}(\Gamma)$ nasıl değişir?
:::
