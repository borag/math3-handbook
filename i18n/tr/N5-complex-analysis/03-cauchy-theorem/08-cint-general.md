---
title: Genel biçim
source: content/N5-complex-analysis/03-cauchy-theorem/08-cint-general.md
source_hash: "743dca75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok integral aynı anda birkaç eğri üzerinde alınır. Dairesel bir halkayı sınırlayan iki çember buna örnektir. Bu kısım, Cauchy teoremini bu tür eğri toplamları için ifade eder. Koşul, indisler üzerinedir ve sayarak denetlenebilir.

## Çevrimler

Bir çevrim, kapalı parçalı pürüzsüz $\gamma_1, \dots, \gamma_m$ eğrilerinin $\Gamma = \gamma_1 + \dots + \gamma_m$ biçimsel toplamıdır. Bir eğri birden fazla kez yer alabilir ve $-\gamma$ ters eğri demektir. İzi $\Gamma^* = \gamma_1^* \cup \dots \cup \gamma_m^*$ kümesidir ve şunlar tanımlanır:
$$ \oint_\Gamma f(z) \, dz = \sum_{k = 1}^{m} \oint_{\gamma_k} f(z) \, dz , \qquad n(\Gamma, a) = \sum_{k = 1}^{m} n(\gamma_k, a) \quad (a \notin \Gamma^*) . $$ {#eq:cint-cycle}
İzi $U$ içinde olan bir çevrimin $U$ içinde olduğu söylenir. @thm:cint-index-integer gereğince $n(\Gamma, a)$ indisi bir tam sayıdır, $\mathbb{C} \setminus \Gamma^*$ kümesinin her bileşeninde sabittir ve sınırsız bileşende $0$'dır.

::: theorem thm:cint-general (Cauchy teoremi, genel biçim) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the theorem of Cauchy"}
$U$ açık olsun ve $f$, $U$ üzerinde holomorf olsun. $\Gamma$, $U$ içinde bir çevrim olsun ve $U$ dışındaki her $a$ noktası için $n(\Gamma, a) = 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \oint_\Gamma f(z) \, dz = 0 . $$ {#eq:cint-general}
:::

Bölüm 4 bu teoremi, bir disk için Cauchy integral formülünden sonra ispatlar (@thm:cif-general-formula). Oradaki ispat Dixon'ı [@dixon1971] izler ve @exr:cint-dixon alıştırması bu ispatı adım adım izler. Koşul, $\Gamma$'nın $f$'nin holomorf olmayabileceği hiçbir noktanın etrafında dolanmadığını söyler. $U$ içinde sıfır-homotopik olan bir kapalı eğri bu koşulu sağlar: $a \notin U$ için $1/(z - a)$ fonksiyonu $U$ üzerinde holomorftur, dolayısıyla @thm:cint-homotopy gereğince $n(\gamma, a) = 0$ olur. Yani @thm:cint-general, @thm:cint-simply-connected teoremini içerir.

## Dairesel halka

$0 \le r < R \le \infty$ olmak üzere $A = \{ r < |z - c| < R \}$ bir dairesel halka olsun. $r < \rho_1 < \rho_2 < R$ alalım ve $\Gamma = C(c, \rho_2) - C(c, \rho_1)$ olsun. $|a - c| \le r$ olan bir $a$ noktası için iki çemberin de $a$ noktasına göre indisi $1$'dir, dolayısıyla $n(\Gamma, a) = 0$ olur. $|a - c| \ge R$ için iki indis de $0$'dır. Böylece @thm:cint-general, $A$ üzerinde holomorf her $f$ için uygulanır ve şunu verir:
$$ \oint_{C(c, \rho_1)} f(z) \, dz = \oint_{C(c, \rho_2)} f(z) \, dz . $$ {#eq:cint-annulus}
İki çember arasındaki dairesel halkada $n(\Gamma, a) = 1$ olur. @fig:cint-annulus iki çemberi ve çevrimin indislerini gösteriyor.

::: figure fig:cint-annulus {fig=n5-cint-annulus width=0.45}
$0.5 < |z| < 2.5$ dairesel halkası ile $C(0, 1)$ ve $C(0, 2)$ çemberleri. $C(0, 2) - C(0, 1)$ çevriminin indisi, çemberler arasındaki gölgeli halkada $1$, $|z| < 1$ diskinde ve dışarıda, yani $|z| > 2$ için, $0$'dır. Dolayısıyla dairesel halkanın dışındaki her noktada indisi $0$'dır ve holomorf bir fonksiyonun iki çember boyunca integralleri eşittir.
:::

Burada @eq:cint-annulus eşitliği @thm:cint-homotopy teoreminden de çıkar. Genel biçimin yararı, bölgenin birkaç deliği olduğunda ortaya çıkar. $U = \mathbb{C} \setminus \{ -1, 1 \}$ ve $\Gamma = C(0, 3) - C(-1, \frac12) - C(1, \frac12)$ olsun. $\Gamma$'nın indisi $-1$'de $1 - 1 - 0 = 0$, $1$'de $1 - 0 - 1 = 0$'dır. Dolayısıyla $U$ üzerinde holomorf bir fonksiyonun büyük çember boyunca integrali, iki küçük çember boyunca integrallerin toplamıdır.

## Anahtar delikleri

Bir çevrim çoğu zaman tek bir kapalı eğriye dönüştürülebilir. Dairesel halkayı bir yarıçap boyunca kesin. Dış çember boyunca saat yönünün tersine gidin, kesim boyunca içeri girin, iç çember boyunca saat yönünde gidin ve kesim boyunca geri çıkın. Kesim boyunca yapılan iki yol birbirini götürür. Bu anahtar deliği eğrisi boyunca integral, $C(c, \rho_2) - C(c, \rho_1)$ çevrimi boyunca integrale eşittir. @fig:cint-keyhole-general iki resmi yan yana gösteriyor.

::: figure fig:cint-keyhole-general {fig=n5-cint-keyhole-general width=0.85 panels=2}
(a) $0.4 < |z| < 2.6$ bölgesinde $\Gamma = C(0, 2) - C(0, 0.8)$ çevrimi. Gölgeli halkada $n(\Gamma, a) = 1$, $\Gamma^*$ dışındaki diğer noktalarda $0$'dır. (b) İki çemberi izleyen ve onları pozitif gerçek eksen boyunca iki doğru parçasıyla birleştiren bir anahtar deliği eğrisi. Parçalar $0.12$'lik bir aralıkla ayrı çizilmiştir. Aralık $0$'a küçüldükçe iki parça boyunca integraller birbirini götürür ve anahtar deliği eğrisi boyunca integral, $\Gamma$ boyunca integrale yakınsar.
:::

Aralığı pozitif olan bir anahtar deliği eğrisi, basit bağlantılı olan (@chk:cint-homotopy) yarıklı bir dairesel halkada yer alır. Dolayısıyla @thm:cint-simply-connected gereğince üzerindeki integral $0$'dır. Bölüm 6, dal kesimleri çevresinde anahtar deliği eğrilerini kullanır. Orada kesimin iki yanındaki integraller birbirini götürmez.

@thm:cint-general teoreminin koşulu, sıfır-homotopik olma koşulundan daha zayıftır. $\mathbb{C} \setminus \{ -1, 1 \}$ içinde önce $-1$'in, sonra $1$'in etrafında, sonra $-1$'in etrafında geriye doğru ve en son $1$'in etrafında geriye doğru dolanan bir eğrinin her deliğe göre indisi $0$'dır. Ama topoloji bu eğrinin sıfır-homotopik olmadığını gösterir.

::: check chk:cint-general
1. $\Gamma = C(0, 2) + C(0, 1)$ için $|a| < 1$, $1 < |a| < 2$ ve $|a| > 2$ durumlarında $n(\Gamma, a)$ değerini bulun.
2. $f$, $0 < |z| < 1$ üzerinde holomorf olsun. $\oint_{C(0, \rho)} f(z) \, dz$ değerinin her $\rho \in (0, 1)$ için aynı olduğunu gösterin.
3. $\oint_{C(0, 3)} \frac{z \, dz}{z^2 - 1}$ integralini $C(\pm 1, \frac12)$ iki küçük çemberiyle hesaplayın.
:::
