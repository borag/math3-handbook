---
title: "Özet"
source: content/N12-spectral-theory/01-unbounded-operators/summary.md
source_hash: "1dd0d6c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hiçbir sınırlı operatör $PQ - QP = -iI$ eşitliğini sağlamaz (@thm:ubd-wielandt), dolayısıyla kuantum mekaniğinin operatörleri sınırsızdır ve yoğun bir tanım kümesi üzerinde etki eder (@cor:ubd-no-bounded-ccr).
- Bir operatör, bir tanım kümesi ile bir doğrusal dönüşümden oluşan bir çifttir (@def:ubd-operator). $(0, 1)$ üzerindeki türev $A_c \subset A_0, A_{per} \subset A_{max}$ olan dört operatör verir.
- Bir operatör, grafiği kapalı olduğunda, ya da buna denk olarak, tanım kümesi grafik normunda tam olduğunda kapalıdır (@def:ubd-graph-norm, @prop:ubd-closed-graph-norm). $A_0$, $A_{per}$ ve $A_{max}$ kapalıdır; $A_c$ değildir.
- Bir operatör, grafiğinin kapanışı bir grafik olduğunda, ya da kapalı bir genişlemesi olduğunda kapatılabilirdir (@def:ubd-closable, @prop:ubd-closable-criterion). $\overline{A}$ kapanışı en küçük kapalı genişlemedir (@def:ubd-closure). $f \mapsto f(0) h$ dönüşümü kapatılabilir değildir (@ex:ubd-not-closable).
- Kapalı bir operatörün öz tanım kümesi, tanım kümesinin grafik normunda yoğun olan bir alt uzayıdır (@def:ubd-core). $C_c^\infty(\mathbb{R}^n)$, $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$'nın bir öz tanım kümesidir (@prop:ubd-laplacian-core).
- Kapalı bir operatörün spektrumu, $z - A$'nın sınırlı bir tersinin olmadığı $z$'lerin kümesidir (@def:ubd-spectrum). Kapalıdır ve tümleyeni üzerinde rezolvent analitiktir (@thm:ubd-resolvent-analytic). Boş ($A_0$), $2\pi i \mathbb{Z}$ ($A_{per}$) ya da $\mathbb{C}$ ($A_{max}$ ve kapalı olmayan her operatör) olabilir (@prop:ubd-spectrum-examples, @prop:ubd-not-closed).
- $A_0$'ın rezolventi, $\operatorname{Re} z = a \to \infty$ iken $e^a / (2a)$ gibi büyür, dolayısıyla boş bir spektrum küçük bir rezolvent demek değildir.
- Bir $M_g$ çarpma operatörünün spektrumu $g$'nin esas görüntüsüdür (@def:ubd-essential-range, @thm:ubd-multiplication-spectrum). $g$'yi sıfır ölçülü bir küme üzerinde değiştirmek ikisini de değiştirmez.
- Birebir olan kapalı bir operatörün tersi kapalıdır ve kapalı bir operatör artı sınırlı bir operatör kapalıdır (@prop:ubd-closed-inverse, @prop:ubd-closed-sum). Sınırsız operatörlerin toplamları ve çarpımları kapatılabilirliği yitirebilir ve tanım kümeleri $\{0\}$ olabilir (@ex:ubd-product-not-closed, @rem:ubd-algebra-rules).
- $D_\alpha$ fark matrislerinin özdeğerleri bir çember üzerindedir (@prop:ubd-difference-eigenvalues). $\alpha = 1$ için $\sigma(A_{per})$'e yaklaşırlar; $\alpha = 0$ için $N$ özdeğeri hiçbir şey söylemez, ama rezolvent normu yakınsar (@alg:ubd-difference-spectrum, @alg:ubd-resolvent-norm).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D(A)$ | bir $A$ operatörünün tanım kümesi | @sec:ubd-domains |
| $\Gamma(A)$ | $A$'nın grafiği, $\mathcal{H} \oplus \mathcal{H}$'nin bir alt uzayı | @sec:ubd-domains |
| $M_g$ | maksimal tanım kümesi üzerinde $g$ ile çarpma | @sec:ubd-domains |
| $\lVert x \rVert_A$ | $A$'nın grafik normu | @sec:ubd-closed |
| $\overline{A}$ | kapatılabilir bir $A$ operatörünün kapanışı | @sec:ubd-closable |
| $\sigma(A)$ | kapalı bir $A$ operatörünün spektrumu | @sec:ubd-spectrum |
| $\rho(A)$ | $A$'nın rezolvent kümesi | @sec:ubd-spectrum |
| $R(z)$ | $(z - A)^{-1}$ rezolventi | @sec:ubd-spectrum |
| $\operatorname{ess\,ran} g$ | $g$'nin esas görüntüsü | @sec:ubd-multiplication |
