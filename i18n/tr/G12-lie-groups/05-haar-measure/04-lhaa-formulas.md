---
title: "Koordinatlarda formüller"
source: content/G12-lie-groups/05-haar-measure/04-lhaa-formulas.md
source_hash: "a244cacf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Phi \colon V \to G$, bir $V \subseteq \mathbb{R}^n$ açık kümesinden $G$'nin açık bir kümesi üzerine bir difeomorfizma olsun. $i$. koordinat eğrisinin [sol hız]{.idx}ı $\Phi^{-1}\partial_i\Phi = d(L_{\Phi^{-1}})\partial_i\Phi \in \mathfrak{g}$'dir. Bir matris grubu için bu, matrislerin bir çarpımıdır. $\omega$, $\mathfrak{g}$'nin sabit tutulan bir tabanındaki değeri $1$ olan bir sol değişmez $n$-form olsun. O zaman bu tabanda $\omega(\partial_1\Phi, \dots, \partial_n\Phi) = \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi)$'dir. Demek ki @lem:lhaa-density gereğince
$$ \int_{\Phi(V)} f \, d|\omega| = \int_V f(\Phi(t)) \, \big| \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi) \big| \, dt . $$ {#eq:lhaa-velocities}
Bazen hiç hesap gerekmez.

::: example ex:lhaa-three-groups (Hesapsız üç grup)
**Tersinir matrisler.** $GL(n, \mathbb{R})$ üzerinde $|\det x|^{-n} \, dx$ ölçüsü hem sol hem sağ Haar ölçüsüdür (@prop:rmk-haar-examples). Grup $\mathbb{R}^{n^2}$'de açıktır ve $x \mapsto gx$ dönüşümü $n$ sütunun her biri üzerinde $g$ ile etki eder. Demek ki determinantı $(\det g)^n$'dir ve satırlar $x \mapsto xg$ için aynısını verir.

**Heisenberg grubu.** @eq:gliea-heisenberg gereğince $\mathrm{Heis} = \mathbb{R}^3$'ün sol ve sağ ötelemeleri, doğrusal kısımları üçgensel olan ve köşegeninde birler bulunan afin dönüşümlerdir. Demek ki $dx \, dy \, dz$ hem sol hem sağ Haar ölçüsüdür.

**$SU(2)$ grubu.** Birim kuaterniyonlar olarak bu $S^3$'tür. Kısım 5.1 $\sigma$ yüzey ölçüsünün değişmez olduğunu gösterdi. Demek ki teklik gereğince $\mu_{SU(2)} = \sigma/(2\pi^2)$'dir.
:::

::: example ex:lhaa-euler (Euler açıları)
Dönmeleri, $0 < \alpha, \gamma < 2\pi$ ve $0 < \beta < \pi$ olmak üzere $\Phi(\alpha, \beta, \gamma) = R_z(\alpha)R_y(\beta)R_z(\gamma)$ olarak yazın; burada $R_y$ ve $R_z$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ çevresindeki dönmelerdir. $\mathfrak{so}(3)$'ü $\mathbb{R}^3$ ile özdeşleştiririz. @lem:gexp-left-velocity gereğince üç sol hız $R_z(\gamma)^{-1}R_y(\beta)^{-1}\mathbf{e}_3$, $R_z(\gamma)^{-1}\mathbf{e}_2$ ve $\mathbf{e}_3$'tür. Üçünü de $R_z(\gamma)$ ile çarparız ve bu, determinantı değiştirmez. Şimdi $R_y(\beta)^{-1}\mathbf{e}_3 = (-\sin\beta, 0, \cos\beta)$'dır, dolayısıyla determinantın mutlak değeri $\sin\beta$'dır.

$\Phi$ dönüşümü burada birebirdir. Yalnızca $\beta \in \{0, \pi\}$ ya da $\alpha = 0$ ya da $\gamma = 0$ olan çarpımları dışarıda bırakır; bunlar yüzeylerin ve eğrilerin görüntüleridir ve ölçüleri sıfırdır. $\sin\beta$'nın integrali $2\pi \cdot 2 \cdot 2\pi = 8\pi^2$'dir. O hâlde
$$ d\mu_{SO(3)} = \frac{\sin\beta}{8\pi^2} \, d\alpha \, d\beta \, d\gamma . $$ {#eq:lhaa-euler}
Demek ki $\alpha$, $\gamma$ ve $\cos\beta$ düzgün dağılır, ama $\beta$ düzgün dağılmaz (@fig:lhaa-euler).
:::

::: figure fig:lhaa-euler {fig=g12-lhaa-euler width=1.0}
Euler açılarında $SO(3)$'ün Haar ölçüsü. (a) $\beta$ açısının $\frac12\sin\beta$ yoğunluğu. Altı şeridin olasılıkları eşittir ve şeritler $0$ ile $\pi$'nin yakınında geniştir. (b) Küre üzerindeki $R_z(\alpha)R_y(\beta)\mathbf{e}_3$ noktasının $\mathbf{e}_3$ ile yaptığı açı $\beta$'dır. $\beta$'nın şeritler arasındaki beş değeri küreyi eşit yükseklikte altı kuşağa böler, dolayısıyla $\cos\beta$ düzgün dağılır.
:::

## Birinci tür koordinatlar

$\mathfrak{g}$'nin bir tabanını seçin, $dX$ onun koordinatlarındaki Lebesgue ölçüsü ve $\omega$, bu tabandaki değeri $1$ olan sol değişmez $n$-form olsun.

::: proposition prop:lhaa-exp-density (Birinci tür koordinatlarda Haar ölçüsü) {lean="none: the statement uses the exponential map of a Lie group, which Mathlib does not have"}
$V \subseteq \mathfrak{g}$, üzerinde $\exp$'in birebir olduğu ve $X \in V$ için $\operatorname{ad} X$'in hiçbir özdeğerinin $k \ne 0$ bir tam sayı olmak üzere $2\pi ik$ olmadığı bir açık küme olsun. O zaman $\exp$, $V$'den açık bir küme üzerine bir difeomorfizmadır ve her $f \ge 0$ Borel fonksiyonu için
$$ \int_{\exp V} f \, d|\omega| = \int_V f(\exp X) \, j(X) \, dX , \qquad j(X) = \Big| \det\frac{1 - e^{-\operatorname{ad} X}}{\operatorname{ad} X} \Big| = \prod_\lambda \Big| \frac{1 - e^{-\lambda}}{\lambda} \Big| . $$ {#eq:lhaa-exp-density}
Çarpım, $\operatorname{ad} X$'in $\mathfrak{g} \otimes \mathbb{C}$ üzerindeki $\lambda$ özdeğerlerini katlılıklarıyla birlikte dolaşır ve $\lambda = 0$ olan bir çarpan $1$'dir. $e$'deki yoğunluğu aynı olan sağ Haar ölçüsü için yoğunluk $j(-X)$'tir. $G$ bağlantılı ve unimodüler ise
$$ j(X) = j(-X) = \prod_\lambda \Big| \frac{\sinh(\lambda/2)}{\lambda/2} \Big| . $$ {#eq:lhaa-exp-sinh}
:::

::: proof
@cor:gexp-regular gereğince $\exp$, $V$'nin her noktasında bir yerel difeomorfizmadır ve birebirdir. Demek ki açık bir küme üzerine bir difeomorfizmadır. @thm:gexp-derivative gereğince koordinat eğrilerinin sol hızları $\beta(\operatorname{ad} X)$'in matrisinin sütunlarıdır. Burada $\beta$ bir açı değil, Bölüm 2'deki $\beta(z) = (1 - e^{-z})/z$ fonksiyonudur. Şimdi @eq:lhaa-velocities, $j(X) = |\det\beta(\operatorname{ad} X)|$ ile integrali verir. $\mathbb{C}$ üzerinde $\operatorname{ad} X$'i üçgensel bir matris olarak yazabiliriz. O zaman $\beta(\operatorname{ad} X)$, köşegeninde $\beta(\lambda)$ sayıları olan üçgensel bir matristir.

@prop:lhaa-modular önermesinin 2. maddesi gereğince sağ Haar ölçüsünün yoğunluğu $\Delta_G(\exp X)^{-1}j(X)$'tir. Bu $|\det e^{\operatorname{ad} X}| \, j(X)$'tir ve $e^z\beta(z) = \beta(-z)$ olduğundan $j(-X)$'tir. Bağlantılı ve unimodüler bir grupta bütün $t$'ler için $1 = \det\operatorname{Ad}(\exp tX) = e^{t\operatorname{tr}\operatorname{ad} X}$ olduğundan $\lambda$'ların toplamı $\operatorname{tr}\operatorname{ad} X = 0$'dır. Demek ki çarpımı $\prod_\lambda e^{\lambda/2} = 1$ ile çarpabiliriz.
:::

$\exp V$ görüntüsü, $SL(2, \mathbb{R})$'de olduğu gibi, pozitif ölçülü bir kümeyi dışarıda bırakabilir. $\mathfrak{g}$ nilpotentse bütün $\lambda$'lar $0$ ve $j = 1$'dir. Bu, Heisenberg grubuyla uyuşur.

::: example ex:lhaa-so3-exp (Dönme vektörlerinin yuvarı)
Bir $X = \theta\mathbf{n} \in \mathbb{R}^3 = \mathfrak{so}(3)$ vektörü $\exp X = R(\mathbf{n}, \theta)$ dönmesini verir. $V$, $\theta < \pi$ yuvarı olsun. Orada $\exp$ birebirdir ve $\operatorname{ad} X$, özdeğerleri $0$ ve $\pm i\theta$ olan $\mathbf{y} \mapsto X \times \mathbf{y}$ dönüşümüdür. Demek ki
$$ j(X) = \Big( \frac{\sin(\theta/2)}{\theta/2} \Big)^2 . $$ {#eq:lhaa-so3-density}
Bu, merkezdeki $1$'den sınırdaki $4/\pi^2 \approx 0.405$'e iner (@fig:lhaa-exp). Görüntü, $180^\circ$ açılı dönmeler dışında bütün $SO(3)$'tür. Bunlar bir kürenin görüntüsüdür, dolayısıyla ölçüleri sıfırdır. Toplam kütle şudur:
$$ \int_0^\pi 4\pi\theta^2 \, \frac{4\sin^2(\theta/2)}{\theta^2} \, d\theta = 8\pi\int_0^\pi (1 - \cos\theta) \, d\theta = 8\pi^2 . $$
Demek ki açının yoğunluğu, @eq:lhaa-angle içinde olduğu gibi, $8\pi(1 - \cos\theta)/(8\pi^2) = (1 - \cos\theta)/\pi$'dir.
:::

::: figure fig:lhaa-exp {fig=g12-lhaa-exp width=1.0}
Dönme vektörlerinin yuvarında $SO(3)$'ün Haar ölçüsü. (a) Yarıçapı $\pi$ olan yuvarın merkezinden geçen bir kesit. Daha koyu halkaların yoğunluğu daha büyüktür. (b) $\theta$ açısının bir fonksiyonu olarak yoğunluk; $\theta = \pi$'deki değeri $4/\pi^2$'dir.
:::

::: check chk:lhaa-formulas
1. Bir program üç Euler açısını düzgün dağılımla seçiyor. Hangi dönmeler fazla sık çıkar?
2. $ax + b$ dönüşümlerinin grubunda $X = xv_1 + yv_2$ olsun. $\operatorname{ad} X$'in özdeğerleri $0$ ve $x$'tir. $j(X)$'i ve sağ Haar ölçüsünün yoğunluğunu bulun.
3. @eq:lhaa-exp-density neden $SO(3)$ ve $\theta < 2\pi$ yuvarı için geçerli değildir?
:::
