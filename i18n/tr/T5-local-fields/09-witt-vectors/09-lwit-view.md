---
title: "Bir bakış: p-adik sayılardan p karakteristiği"
source: content/T5-local-fields/09-witt-vectors/09-lwit-view.md
source_hash: "81cf3842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W$, $p$ karakteristiğinden $0$ karakteristiğine götürür. Bir geri dönüş yolu da vardır. $\mathcal{O}$, $\lvert p \rvert = \frac1p$ ile $\mathbb{C}_p$'nin değerleme halkası olsun (@def:lext-complex). $\mathbb{C}_p$ cismi cebirsel kapalıdır (@thm:lext-complex), dolayısıyla $\mathcal{O}$'nun her elemanının $\mathcal{O}$'da $p$-inci kökleri vardır. $R$, şu dizilerin hepsinin kümesi olsun:
$$ x = (x^{(0)}, x^{(1)}, x^{(2)}, \ldots) , \qquad x^{(m)} \in \mathcal{O} , \quad (x^{(m + 1)})^p = x^{(m)} . $$ {#eq:lwit-tilt}
Demek ki $x$, bir $x^{(0)}$ elemanıdır; onunla birlikte bir $p$-inci kökü, bu kökün bir $p$-inci kökü seçilmiştir ve bu böyle devam eder.

::: proposition prop:lwit-tilt ($\mathbb{C}_p$'den mükemmel bir halka) {lean="none: Mathlib has the tilt of a ring with its valuation, but not its identification with the ring of the book for the complex p-adic numbers"}
Şu işlemlerle
$$ (xy)^{(m)} = x^{(m)}y^{(m)} , \qquad (x + y)^{(m)} = \lim_{j \to \infty} (x^{(m + j)} + y^{(m + j)})^{p^j} $$ {#eq:lwit-tilt-sum}
$R$ bir tamlık bölgesi ve karakteristiği $p$ olan mükemmel bir halkadır. $\lvert x \rvert = \lvert x^{(0)} \rvert$ fonksiyonu $\lvert xy \rvert = \lvert x \rvert\lvert y \rvert$ ve $\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$'yi sağlar. $R \to \mathcal{O}/p\mathcal{O}$, $x \mapsto x^{(0)} + p\mathcal{O}$ dönüşümü örten bir halka homomorfizmasıdır.
:::

::: proof
$R'$, $\mathcal{O}/p\mathcal{O}$'da $z_{m + 1}^p = z_m$ olan $(z_0, z_1, \ldots)$ dizilerinin kümesi olsun. $\mathcal{O}/p\mathcal{O}$'nun Frobenius dönüşümü bir halka homomorfizmasıdır, dolayısıyla $R'$, her konumda ayrı ayrı yapılan işlemlerle bir halkadır ve $pR' = 0$'dır. $p$-inci kuvvet, $(z_0, z_1, \ldots)$'i $(z_0^p, z_0, z_1, \ldots)$'e götürür. Bu, birebir örtendir, dolayısıyla $R'$ mükemmeldir.

$p$ modülünde indirgeme bir $R \to R'$ dönüşümüdür ve onun birebir örten olduğunu gösteriyoruz. $(z_m) \in R'$ olsun ve $b_m \in \mathcal{O}$, $z_m$'nin herhangi bir yükseltmesi olsun. O zaman $p$ modülünde $b_{m + 1}^p \equiv b_m$'dir. @lem:lwit-congruence gereğince $b_{m + j}^{p^j}$, $j = 0, 1, \ldots$, dizisi bir Cauchy dizisidir ve $x^{(m)}$ limiti yükseltmelere bağlı değildir. $(x^{(m + 1)})^p = x^{(m)}$'dir ve $p$ modülünde $x^{(m)} \equiv b_m$'dir. Demek ki $x \in R$ bir ters görüntüdür. Biricik ters görüntü odur: $x'$ başka bir tanesiyse $b_m = x'^{(m)}$ alın; o zaman dizi sabittir.

$R'$'nün halka yapısını $R$'ye taşıyoruz. $x$ ve $y$'nin toplamı için $x^{(m)} + y^{(m)}$ elemanları yükseltmelerdir ve bu, @eq:lwit-tilt-sum içindeki toplamı verir. Çarpım için $x^{(m)}y^{(m)}$ yükseltmeleri zaten $R$'nin bir elemanını oluşturur. $\lvert x \rvert$ için kurallar $\mathbb{C}_p$'dekilerden çıkar, çünkü $\lvert x^{(j)} + y^{(j)} \rvert^{p^j} \leq \max(\lvert x \rvert, \lvert y \rvert)$'dir. $xy = 0$ ise $x^{(0)} = 0$ ya da $y^{(0)} = 0$'dır ve o zaman o dizinin bütün terimleri $0$'dır. Son dönüşüm $z_0$'a izdüşümdür ve $p$-inci kökler var olduğundan örtendir.
:::

::: example ex:lwit-tilt-elements (R'nin iki elemanı)
Kökleri seçin ve $p^\flat = (p, p^{1/p}, p^{1/p^2}, \ldots)$ koyun. Karakteristiği $p$ olan $R$ halkasının bu elemanının mutlak değeri $\frac1p$'dir. Demek ki $p^\flat$, $p$ sayısının yerini alan bir değişkendir.

Birim kökleri seçin ve $\varepsilon = (1, \zeta_p, \zeta_{p^2}, \ldots)$ koyun. $\mathbb{C}_p$'de ilk terim $1$'dir, ama $R$'de $\varepsilon \neq 1$'dir. $p$ tek sayı olsun. @eq:lwit-tilt-sum gereğince $(\varepsilon - 1)^{(0)}$, $(\zeta_{p^j} - 1)^{p^j}$'nin limitidir. $\lvert \zeta_{p^j} - 1 \rvert = p^{-1/(p^{j - 1}(p - 1))}$'dir, dolayısıyla $\lvert \varepsilon - 1 \rvert = p^{-p/(p - 1)}$'dir.
:::

Şimdi iki yol buluşur. $R$ halkası mükemmeldir, dolayısıyla $W(R)$'yi oluşturabiliriz. @thm:lwit-universal teoreminde $A = R$, $B = \mathcal{O}$, $J = p\mathcal{O}$ ve önermenin $h: R \to \mathcal{O}/p\mathcal{O}$ dönüşümünü alın. $\tau$ dönüşümü $x \mapsto x^{(0)}$'dır, çünkü bu, çarpımsaldır ve $h$'yi yükseltir. Demek ki $h$ üzerinde tam olarak bir $\theta$ halka homomorfizması vardır ve şu geçerlidir:
$$ \theta: W(R) \to \mathcal{O} , \qquad \theta\Big( \sum_{i \geq 0} [x_i]\,p^i \Big) = \sum_{i \geq 0} x_i^{(0)}p^i . $$ {#eq:lwit-theta}
Bu, *Fontaine'in $\theta$ dönüşümüdür*. Örtendir, çünkü $h$ örtendir ve $p$'nin kuvvetlerini birbiri ardına düzeltebiliriz. $[p^\flat] - p$ elemanı çekirdektedir. Çekirdeği o üretir [@fontaine1982; @farguesfontaine2018]. Bunu ispatlamıyoruz. $W(R)$'de $p$ harfi ile $[p^\flat]$ değişkeni farklıdır ve $\theta$ onları eşit yapar.

Kuruluş $\mathbb{C}_p$'nin tamamını gerektirmez. $K$, karakteristiği $0$ olan ve $\lvert p \rvert < 1$ olan Arşimetçi olmayan bir mutlak değer için tam bir cisim olsun. Mutlak değer ayrık değilse ve $p$-inci kuvvet dönüşümü $\mathcal{O}_K/p\mathcal{O}_K$ üzerinde örtense $K$ bir *perfektoid cisimdir*. Aynı diziler, bu kez terimleri $K$'de olmak üzere, karakteristiği $p$ olan mükemmel ve tam bir $K^\flat$ cismi verir; buna $K$'nin *eğmesi* denir. Bunun işe yaradığını iki olgu gösterir ve onları ispatsız ifade ediyoruz [@scholze2012]. $K$'nin ve $K^\flat$'nin sonlu genişlemeleri, dereceleri aynı olmak üzere birbirine karşılık gelir. Özel olarak $\mathbb{Q}_p(p, p^{1/p}, p^{1/p^2}, \ldots)$ cisminin ve $\mathbb{F}_p((t))$ cisminin mutlak Galois grupları izomorftur. İkinci olgu Fontaine ve Wintenberger'in bir teoremidir. $\mathbb{Q}_p$'nin hiçbir sonlu genişlemesi perfektoid değildir, çünkü mutlak değeri ayrıktır. $\mathbb{Z}_p$'de @eq:lwit-tilt dizilerinin ilk terimleri yalnızca Teichmüller temsilcileridir, dolayısıyla bu diziler küçük $\mathbb{F}_p$ cismini oluşturur. Bu cisimlerin ve halkaların teorisi T14'tedir.

::: check chk:lwit-view
1. $R$'de $(1 + 1)^{(0)}$'ı hesaplayın. $x \mapsto x^{(0)}$ toplamsal mıdır?
2. $R$'nin hangi elemanı $p^\flat$'nin $p$-inci köküdür?
3. $\theta$ birebir midir?
:::
