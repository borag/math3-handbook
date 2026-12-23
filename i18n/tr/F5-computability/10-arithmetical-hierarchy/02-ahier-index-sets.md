---
title: Hiyerarşide indis kümeleri
source: content/F5-computability/10-arithmetical-hierarchy/02-ahier-index-sets.md
source_hash: "3a163251"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8, $\mathrm{Tot}$, $\overline{\mathrm{Tot}}$ ve $\mathrm{Fin} = \{ e : W_e \text{ sonludur} \}$ kümelerinin h.s. olmadığını gösterdi (@prop:cenum-tot). Bu kısımda bu kümelerin hangi düzeyde olduğunu buluruz.

::: definition def:ahier-complete (Tam küme)
$\Gamma$, $\Sigma_n$ ya da $\Pi_n$ olsun. $\Gamma$ içindeki her $B$ kümesi için $B \le_m A$ oluyorsa, $\Gamma$ içindeki $A$ kümesine **$\Gamma$-tam** ($\Gamma$-complete) küme denir.
:::

::: lean def:ahier-complete
:::

@exr:rice-k-complete gereğince $K$ kümesi $\Sigma_1$-tamdır, dolayısıyla $\overline{K}$ kümesi $\Pi_1$-tamdır. $\mathrm{Cof} = \{ e : W_e \text{ sonlu tümleyenlidir} \}$ olmak üzere,
$$ \begin{aligned} e \in \mathrm{Tot} &\iff \forall x \, \exists s \, T(e, x, s), \\ e \in \mathrm{Fin} &\iff \exists n \, \forall x \, \forall s \, (x < n \vee \neg T(e, x, s)), \\ e \in \mathrm{Cof} &\iff \exists n \, \forall x \, \exists s \, (x < n \vee T(e, x, s)). \end{aligned} $$
Böylece $\mathrm{Tot}$ kümesi $\Pi_2$, $\mathrm{Fin}$ kümesi daraltmadan sonra $\Sigma_2$, $\mathrm{Cof}$ kümesi ise $\Sigma_3$ olur.

::: theorem thm:ahier-tot (Tamlık $\Pi_2$-tamdır) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Tot}$ kümesi $\Pi_2$-tamdır. Dolayısıyla $\overline{\mathrm{Tot}}$ kümesi $\Sigma_2$-tamdır.
:::

::: proof
$A$ kümesi $\Pi_2$ olsun; $x \in A \iff \forall y \, \exists z \, R(x, y, z)$ ve $R$ karar verilebilir olsun. $\psi(x, y) = \mu z \, R(x, y, z)$ kısmi fonksiyonu hesaplanabilirdir. s-m-n teoremi gereğince (@thm:halt-smn) $\varphi_{f(x)}(y) \simeq \psi(x, y)$ olacak şekilde tam hesaplanabilir bir $f$ vardır. O zaman $\varphi_{f(x)}$ fonksiyonu ancak ve ancak $x \in A$ ise tamdır. Böylece $f$ aracılığıyla $A \le_m \mathrm{Tot}$ olur.
:::

@fig:ahier-tot içindeki resim, ispatı $R(x, y, z) \iff x \cdot z = y$ için işletir.

::: figure fig:ahier-tot {fig=f5-ahier-tot width=1.0}
$x$ satırı, $y = 0, \dots, 7$ için $x \cdot z = y$ olan en küçük $z$ değerini, yani $\varphi_{f(x)}(y)$ değerini gösterir. $x = 1$ için her arama biter. $x = 0$ ve $x = 2$ için $y = 1$ noktasındaki arama hiç bitmez.
:::

::: proposition prop:ahier-fin (Sonluluk $\Sigma_2$-tamdır) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Fin}$ kümesi $\Sigma_2$-tamdır ve $\overline{\mathrm{Fin}}$ kümesi $\Pi_2$-tamdır.
:::

::: proof
$A$ kümesi $\Sigma_2$ olsun; $x \in A \iff \exists y \, \forall z \, R(x, y, z)$ ve $R$ karar verilebilir olsun. s-m-n teoremi gereğince şu özelliğe sahip tam hesaplanabilir bir $g$ vardır: $P_{g(x)}$ programı $n$ girdisinde, $y = 0, 1, \dots, n$ için sırayla $\neg R(x, y, z)$ olan bir $z$ arar ve bütün aramalar bittiğinde durur. Böylece ancak ve ancak $\forall y \le n \, \exists z \, \neg R(x, y, z)$ ise $n \in W_{g(x)}$ olur.

$x \in A$ ise $\forall z \, R(x, y_0, z)$ olan bir $y_0$ alın. $n \ge y_0$ için $y_0$ için yapılan arama hiç bitmez, dolayısıyla $W_{g(x)} \subseteq \{ 0, \dots, y_0 - 1 \}$ sonludur. $x \notin A$ ise öyle bir $z$ vardır ki her $y$ için $\neg R(x, y, z)$ olur, bu yüzden $W_{g(x)} = \mathbb{N}$ olur. Sonuç olarak $x \in A \iff g(x) \in \mathrm{Fin}$ bulunur.
:::

::: proposition prop:ahier-cof (Sonlu tümleyenlilik) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Cof}$ kümesi $\Sigma_3$-tamdır.
:::

Yukarıdaki biçim $\mathrm{Cof}$ kümesini $\Sigma_3$ içine koyar. Her $\Sigma_3$ kümesinin ona indirgendiğinin ispatı $W_{g(x)}$ kümesini aşamalarla kurar; bkz. [@soare2016]. $\mathrm{Tot}$ kümesinin $\Sigma_2$ olmadığını göstermek için hiyerarşinin katı olması gerekir (@sec:ahier-post).

::: check chk:ahier-index-sets
1. $E = \{ e : W_e = \emptyset \}$ kümesini niceleyicilerle yazın. Düzeyi nedir?
2. @prop:ahier-fin ispatında, bütün $y$ ve $z$ için $R(x, y, z)$ yanlış olduğunda $W_{g(x)}$ nedir?
3. @thm:ahier-tot ispatı, $\mathrm{Tot}$ kümesinin aynı zamanda $\Sigma_2$-tam olduğunu neden göstermez?
:::
