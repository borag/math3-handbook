---
title: Koşullu beklenen değer
source: content/N6-measure/09-radon-nikodym/07-radn-conditional.md
source_hash: "30f89a91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ aralığını $[0, 0.2)$, $[0.2, 0.5)$, $[0.5, 0.7)$ ve $[0.7, 1]$ olmak üzere dört hücreye bölün ve $\mathcal{G}$, hücrelerin birleşimlerinden oluşan σ-cebir olsun. Bir fonksiyon ancak ve ancak her hücrede sabitse $\mathcal{G}$-ölçülebilirdir. Her $C$ hücresinde $f(x) = 1 + \sin 2\pi x + x$ fonksiyonunu, @fig:radn-conditional içindeki gibi, ortalaması $\frac{1}{m(C)} \int_C f \, dm$ ile değiştirin. Yeni $g$ fonksiyonu $\mathcal{G}$-ölçülebilirdir ve her $G \in \mathcal{G}$ için $\int_G g \, dm = \int_G f \, dm$ olur. $g$, $\mathcal{G}$'nin $f$ hakkında görebildiklerini korur.

::: figure fig:radn-conditional {fig=n6-radn-conditional width=0.95}
$[0, 1]$ üzerinde $f(x) = 1 + \sin 2\pi x + x$ fonksiyonu ve onun $[0, 0.2)$, $[0.2, 0.5)$, $[0.5, 0.7)$ ve $[0.7, 1]$ hücrelerindeki ortalamaları. Ortalamalar yaklaşık $1.650$, $2.044$, $1.050$ ve $1.156$'dır. Her hücrede $f$ ile ortalaması arasında kalan alan, ortalamanın üstünde ve altında aynıdır.
:::

Genel bir σ-cebir $\mathcal{G}$ için hücreler yoktur ama ortalamaların özelliği yine de anlamlıdır. $(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun ve $\mathcal{G} \subseteq \mathcal{A}$, $\mu$'nün $\mathcal{G}$ üzerinde σ-sonlu olduğu bir σ-cebir olsun: $X = \bigcup_n X_n$, $X_n \in \mathcal{G}$ ve $\mu(X_n) < \infty$.

::: definition def:radn-conditional (Koşullu beklenen değer)
$f$, $\mu$'ye göre integrallenebilir olsun. $\mu$'ye göre integrallenebilir, $\mathcal{G}$-ölçülebilir ve şu koşulu sağlayan bir $g$ fonksiyonuna $f$'nin $\mathcal{G}$ verildiğinde bir koşullu beklenen değeri denir:
$$ \int_G g \, d\mu = \int_G f \, d\mu \qquad (G \in \mathcal{G}) . $$ {#eq:radn-conditional}
Bunu $g = \mathbb{E}[f \mid \mathcal{G}]$ diye yazarız.
:::

$\mathbb{E}[f \mid \mathcal{G}]$ fonksiyonuna, burada $\mathcal{G}$ için, **bir σ-cebire göre koşullu beklenen değer** (conditional expectation given a σ-algebra) denir. $\mathcal{G}$, $0 < \mu(Q_i) < \infty$ olan $Q_i$ hücrelerinden oluşan sayılabilir bir bölüntüyle üretilmişse şu eşitlik geçerlidir:
$$ \mathbb{E}[f \mid \mathcal{G}] = \sum_i \Big( \frac{1}{\mu(Q_i)} \int_{Q_i} f \, d\mu \Big) \mathbf{1}_{Q_i} . $$
Genel durumda onu Radon ve Nikodym'in teoremi verir.

::: theorem thm:radn-conditional-exists (Koşullu beklenen değerlerin varlığı)
$\mu$, $\mathcal{G} \subseteq \mathcal{A}$ σ-cebiri üzerinde σ-sonlu olsun ve $f$, $\mu$'ye göre integrallenebilir olsun. O zaman $f$'nin $\mathcal{G}$ verildiğinde bir koşullu beklenen değeri vardır ve böyle iki koşullu beklenen değer $\mu$-hemen her yerde eşittir.
:::

::: proof
$\mu_{\mathcal{G}}$, $\mu$'nün $\mathcal{G}$'ye kısıtlaması olsun. $G \in \mathcal{G}$ için $\nu(G) = \int_G f \, d\mu$ koyun. Bu, $\mathcal{G}$ üzerinde bir işaretli ölçüdür (@ex:radn-signed-kinds) ve $\nu \ll \mu_{\mathcal{G}}$ olur. $(X, \mathcal{G}, \mu_{\mathcal{G}})$ üzerinde @thm:radn-radon-nikodym gereğince $\mu_{\mathcal{G}}$'ye göre integrallenebilir ve $\nu(G) = \int_G g \, d\mu_{\mathcal{G}}$ olan $\mathcal{G}$-ölçülebilir bir $g$ vardır. $\mathcal{G}$-ölçülebilir bir fonksiyon için $\mu_{\mathcal{G}}$'ye göre ve $\mu$'ye göre integraller aynıdır. Bu, basit fonksiyonlar için açıktır ve diğerleri için @thm:mct-monotone ile çıkar. Böylece $g$, @eq:radn-conditional koşulunu sağlar.

$g$ ve $g'$ ikisi de bu koşulu sağlıyorsa $G = \{g > g'\}$ kümesi $\mathcal{G}$ içindedir ve $\int_G (g - g') \, d\mu = 0$ olur. @prop:lint-zero-ae gereğince $\mu(G) = 0$ bulunur. Aynı biçimde $\mu\{g' > g\} = 0$ olur.
:::

$f \ge 0$ olduğunda $G = \{g < 0\}$ ile aynı argüman hemen her yerde $\mathbb{E}[f \mid \mathcal{G}] \ge 0$ olduğunu gösterir. $\mathcal{G}$ üzerindeki koşul gereklidir. $\mathcal{G} = \{\emptyset, \mathbb{R}\}$ ve $\mu = m$ için $\mathcal{G}$-ölçülebilir bir $g$ sabittir ve yalnızca $0$ ise integrallenebilirdir. Böylece $\int f \, dm \ne 0$ olan her $f$ için @eq:radn-conditional sağlanmaz.

::: proposition prop:radn-tower (Kule kuralı)
$\mathcal{H} \subseteq \mathcal{G} \subseteq \mathcal{A}$ σ-cebirler olsun, $\mu$, $\mathcal{H}$ üzerinde σ-sonlu olsun ve $f$ integrallenebilir olsun. O zaman hemen her yerde $\mathbb{E}\big[ \mathbb{E}[f \mid \mathcal{G}] \bigm| \mathcal{H} \big] = \mathbb{E}[f \mid \mathcal{H}]$ olur. $f$, $\mathcal{G}$-ölçülebilir ise hemen her yerde $\mathbb{E}[f \mid \mathcal{G}] = f$ olur.
:::

::: proof
$\mathcal{H}$ için $X_n$ kümeleri $\mathcal{G}$ içindedir, bu yüzden $\mu$, $\mathcal{G}$ üzerinde de σ-sonludur. $H \in \mathcal{H}$ için $H \in \mathcal{G}$ olur, dolayısıyla $\int_H \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int_H f \, d\mu = \int_H \mathbb{E}[f \mid \mathcal{H}] \, d\mu$ elde edilir. Böylece $\mathbb{E}[f \mid \mathcal{H}]$, $\mathbb{E}[f \mid \mathcal{G}]$ fonksiyonu için @eq:radn-conditional koşulunu sağlar ve @thm:radn-conditional-exists içindeki teklik birinci iddiayı verir. $f$, $\mathcal{G}$-ölçülebilir ise $f$'nin kendisi @eq:radn-conditional koşulunu sağlar.
:::

::: check chk:radn-conditional
1. $[0, 1]$ üzerinde Lebesgue ölçüsüyle $f(x) = x^2$ ve $[0, \frac12)$, $[\frac12, 1]$ ile üretilen $\mathcal{G}$ için $\mathbb{E}[f \mid \mathcal{G}]$ değerini bulun.
2. $\mathbb{E}[f \mid \mathcal{A}]$ nedir? $\mu$ bir olasılık ölçüsü olduğunda $\mathbb{E}[f \mid \{\emptyset, X\}]$ nedir?
3. $\int \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int f \, d\mu$ olduğunu gösterin.
:::
