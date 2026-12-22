---
title: Çarpım ölçüsü
source: content/N6-measure/07-fubini-tonelli/02-fub-product-measure.md
source_hash: "eb1c6748"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:fub-opening içindeki $E$ kümesinin alanı, düşey kesitlerinin uzunluklarının integralidir. Genel bir $E \in \mathcal{A} \otimes \mathcal{B}$ kümesi için şunu tanımlamak isteriz:
$$ (\mu \otimes \nu)(E) = \int_X \nu(E_x) \, d\mu(x) . $$
Önce iki soru gelir. $x \mapsto \nu(E_x)$ ölçülebilir mi, yani integral var mı? Yatay kesitler aynı sayıyı verir mi? Bir dikdörtgen için iki cevap da kolaydır: $\nu((A \times B)_x) = \nu(B) \mathbf{1}_A(x)$ ve $\mu((A \times B)^y) = \mu(A) \mathbf{1}_B(y)$ olur, iki integral de $\mu(A) \nu(B)$'dir. π-λ teoremi bunu dikdörtgenlerden $\mathcal{A} \otimes \mathcal{B}$ içindeki bütün kümelere taşır, yeter ki ölçüler σ-sonlu olsun.

::: theorem thm:fub-product-measure (Çarpım ölçüsü)
$\mu$ ve $\nu$ σ-sonlu olsun ve $E \in \mathcal{A} \otimes \mathcal{B}$ olsun. O zaman $x \mapsto \nu(E_x)$ fonksiyonu $\mathcal{A}$-ölçülebilirdir, $y \mapsto \mu(E^y)$ fonksiyonu $\mathcal{B}$-ölçülebilirdir ve
$$ \int_X \nu(E_x) \, d\mu(x) = \int_Y \mu(E^y) \, d\nu(y) . $$ {#eq:fub-cavalieri}
$(\mu \otimes \nu)(E)$ ile gösterilen ortak değer, $\mathcal{A} \otimes \mathcal{B}$ üzerinde bir ölçüdür. Bu ölçü, bütün ölçülebilir dikdörtgenler için $(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$ eşitliğini sağlayan tek ölçüdür.
:::

::: proof
Adım 1: sonlu ölçüler. $\mathcal{D}$, iki fonksiyonun da ölçülebilir olduğu ve @eq:fub-cavalieri eşitliğinin geçerli olduğu $E \in \mathcal{A} \otimes \mathcal{B}$ kümelerinin ailesi olsun. $\mathcal{D}$ ailesi dikdörtgenleri içerir ve dikdörtgenler bir π-sistemi oluşturur. $\mathcal{D}$ bir Dynkin sistemidir (@def:salg-dynkin):

- $X \times Y$ bir dikdörtgendir;
- $E \in \mathcal{D}$ ise $\nu\big(((X \times Y) \setminus E)_x\big) = \nu(Y) - \nu(E_x)$ olur. Bu, değerleri sonlu iki ölçülebilir fonksiyonun farkıdır. Tümleyen için iki integral de $\mu(X) \nu(Y)$ eksi $E$ için olan integraldir, bu yüzden birbirine eşittir;
- $E_1, E_2, \dots$ kümeleri ayrık ve $\mathcal{D}$ içinde ise ve birleşimleri $E$ ise $(E_n)_x$ kesitleri ayrıktır ve $\nu(E_x) = \sum_n \nu((E_n)_x)$ ölçülebilirdir. Terim terim integral alın (@prop:mct-series). Aynısı yatay kesitler için de geçerlidir.

π-λ teoremiyle (@thm:salg-pi-lambda) $\mathcal{D} = \mathcal{A} \otimes \mathcal{B}$ bulunur.

Adım 2: σ-sonlu ölçüler. $X_n \uparrow X$ ve $Y_n \uparrow Y$ kümelerinin ölçüleri sonlu olsun ve $\mu_n(A) = \mu(A \cap X_n)$, $\nu_n(B) = \nu(B \cap Y_n)$ alın. Adım 1, $\mu_n$ ve $\nu_n$ için geçerlidir. $n \to \infty$ iken $\nu_n(E_x)$ artarak $\nu(E_x)$ değerine yakınsar (@thm:salg-continuity), dolayısıyla $x \mapsto \nu(E_x)$ ölçülebilirdir (@thm:mfn-limits). Ayrıca $g \ge 0$ için $\int g \, d\mu_n = \int g \mathbf{1}_{X_n} \, d\mu$ olur ve iki tarafta da kullanılan @thm:mct-monotone, @eq:fub-cavalieri eşitliğini verir.

Adım 3: bir ölçü. Sayılabilir toplamsallık, Adım 1'in üçüncü maddesindeki hesaptır; bu kez $\mu$ ve $\nu$ σ-sonludur. Teklik, dikdörtgenlerin π-sistemi ve $X_n \times Y_n$ dikdörtgenleriyle @prop:salg-sigma-finite-uniqueness önermesinden çıkar.
:::

::: definition def:fub-product-measure (Çarpım ölçüsü)
σ-sonlu $\mu$ ve $\nu$ için @thm:fub-product-measure içindeki $\mu \otimes \nu$ ölçüsüne $\mu$ ve $\nu$'nün **çarpım ölçüsü** (product measure) denir.
:::

## Örnekler

::: example ex:fub-product-examples
1. $\mathbb{N}$ üzerindeki sayma ölçüleri için çarpım, $\mathbb{N} \times \mathbb{N}$ üzerindeki sayma ölçüsüdür, çünkü ikisi de her $\{(m, n)\} = \{m\} \times \{n\}$ noktasına $1$ değerini verir.
2. Borel kümeleriyle $\mathbb{R}^2$ üzerinde $m \otimes m = m_2$ olur. İki ölçü de her $(a, b] \times (c, d]$ kutusuna alanını verir. Bu kutular $\mathcal{B}(\mathbb{R}^2)$'yi üreten bir π-sistemi oluşturur, çünkü her açık kutu bunların sayılabilir bir birleşimidir (@prop:fub-borel-plane). Bu yüzden $(-n, n]^2$ kareleriyle @prop:salg-sigma-finite-uniqueness uygulanır. Böylece @fig:fub-opening içindeki hilalin alanı $\int m(E_x) \, dx$ olur.
3. $\mu$, $\mathbb{R}$ üzerinde bir olasılık ölçüsü olsun ve $\nu = \delta_0$ alın. Her Borel kümesi $E$ için $(\mu \otimes \delta_0)(E) = \int \delta_0(E_x) \, d\mu(x) = \mu(\{x : (x, 0) \in E\})$ olur. Yani çarpım, $\mu$'yü $x$ eksenine taşır.
:::

Lebesgue kümeleri için $m \otimes m$ tam değildir. $V$ bir Vitali kümesi olsun (@def:riem-vitali-set). $E = \{0\} \times V$ kümesi, $m \otimes m$-ölçüsü $0$ olan $\{0\} \times \mathbb{R}$ içinde yer alır. Ama $E_0 = V$ ölçülebilir değildir, bu yüzden @prop:fub-sections gereğince $E$, $\mathcal{L} \otimes \mathcal{L}$ içinde değildir. $m \otimes m$ ölçüsünün tamlaması, $\mathbb{R}^2$'nin Lebesgue kümeleri üzerindeki Lebesgue ölçüsü $m_2$'dir (@exr:fub-lebesgue-completion).

::: check chk:fub-product-measure
1. $\mu = \nu = \frac12(\delta_1 + \delta_2)$ için $(\mu \otimes \nu)(\{(1, 2), (2, 1), (2, 2)\})$ değerini bulun.
2. İspatın Adım 1'inde $\nu$'nün sonlu olduğunu nerede kullanıyoruz?
3. $\{0 \le y \le x \le 1\}$ üçgeninin $m_2$ değerini @eq:fub-cavalieri ile iki yoldan bulun.
:::
