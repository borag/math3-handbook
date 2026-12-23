---
title: Doğruluk ve hiyerarşi
source: content/F5-computability/10-arithmetical-hierarchy/07-ahier-truth.md
source_hash: "ad8b921e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2, doğru cümlelerin kodlarından oluşan $\mathrm{Tr}$ kümesinin $\mathfrak{N}$ içinde tanımlanabilir olmadığını ispatladı (@thm:inc-tarski). Hiyerarşi ikinci bir ispat verir.

$n \ge 1$ olsun. $\Sigma_n$ cümlesi, sınırlı bir formülün önünde ilki $\exists$ olan $n$ dönüşümlü sınırsız niceleyici bloğu bulunan cümledir. Şunu tanımlayalım:
$$ \mathrm{Tr}_{\Sigma_n} = \{ \ulcorner \sigma \urcorner : \sigma \text{ bir } \Sigma_n \text{ cümlesidir ve } \mathfrak{N} \models \sigma \} $$
Burada @def:inc-godel-number içindeki Gödel numaralaması kullanılır.

::: proposition prop:ahier-truth (Düzeylere göre doğruluk) {lean="none: the statement uses a numbering of the sentences of arithmetic, which Mathlib does not have"}
1. Her $n \ge 1$ için $\mathrm{Tr}_{\Sigma_n}$ kümesi $\Sigma_n$-tamdır.
2. Bir küme ancak ve ancak $\mathfrak{N}$ içinde tanımlanabilir ise aritmetik kümedir (@def:dfn-definable).
3. $\mathrm{Tr}$ aritmetik değildir.
:::

::: proof
1. $x$ sayısının bir $\Sigma_n$ cümlesini kodlayıp kodlamadığına karar verilebilir. $\mathrm{Sat}(\sigma, a_1, \dots, a_n)$ ifadesi, $i$ bloğunun değişkenleri $a_i$ ile kodlanan dizinin elemanlarını aldığında $\sigma$'nın sınırlı kısmının doğru olduğunu söylesin (@thm:rgm-sequence-coding). Buna @alg:pa-delta-zero ile karar verilebilir ve şu denklik geçerlidir:
$$ x \in \mathrm{Tr}_{\Sigma_n} \iff x \text{ şunu kodlar: bir } \Sigma_n \text{ cümlesi } \sigma \wedge \exists a_1 \, \forall a_2 \cdots \mathsf{Q} a_n \, \mathrm{Sat}(\sigma, a_1, \dots, a_n), $$
Bu, @thm:ahier-closure gereğince $\Sigma_n$'dir. Şimdi $B$, @prop:ahier-contraction önermesinin 2. maddesindeki gibi bir $\beta(x)$ formülüyle tanımlanan bir $\Sigma_n$ kümesi olsun. O zaman $x \in B \iff \ulcorner \beta(\bar{x}) \urcorner \in \mathrm{Tr}_{\Sigma_n}$ olur ve $x \mapsto \ulcorner \beta(\bar{x}) \urcorner$ hesaplanabilirdir.
2. @prop:ahier-contraction önermesinin 2. maddesi gereğince bir $\Sigma_n$ kümesi tanımlanabilirdir. Tersine, tanımlayan bir formül, niceleyicisiz bir matrisi ve $m$ tane bloğu olan bir prenex formüle mantıksal olarak denktir (@thm:fol-prenex). @prop:ahier-contraction önermesinin 2. maddesi gereğince bu formül bir $\Sigma_m$ ya da $\Pi_m$ kümesi, dolayısıyla bir $\Sigma_{m + 1}$ kümesi tanımlar.
3. 2\. madde gereğince bu, @thm:inc-tarski teoremidir. Köşegen lemması kullanmayan bir ispat: $\mathrm{Tr}$ kümesinin $\Sigma_n$ olduğunu varsayalım. Bir $\Sigma_{n + 1}$ cümlesinin kodunu kendisine, öteki her sayıyı da $\ulcorner 0 = S(0) \urcorner$ sayısına götüren dönüşüm, $\mathrm{Tr}_{\Sigma_{n + 1}}$ kümesini $\mathrm{Tr}$ kümesine indirger. Böylece @thm:ahier-closure gereğince $\mathrm{Tr}_{\Sigma_{n + 1}}$ kümesi $\Sigma_n$'dir. 1. madde gereğince $\emptyset^{(n + 1)}$ de öyledir. O zaman bu küme $\Pi_{n + 1}$ olur ve bu, @thm:ahier-proper ile çelişir.
:::

@fig:ahier-truth bazı doğru cümleleri sınıflandırıyor.

::: figure fig:ahier-truth {fig=f5-ahier-truth width=1.0}
@alg:ahier-classify ile düzeylere göre sınıflandırılmış doğru cümleler. Her $\mathrm{Tr}_{\Sigma_n}$ aritmetiktir. $\mathrm{Tr}$ kümesi her düzeyle kesişir ve hiçbirinin içinde değildir.
:::

## Teoriler ve düzeyler

$T \supseteq \mathsf{Q}$ olan her teori doğru $\Sigma_1$ cümlelerini ispatlar (@thm:ginc-sigma-one-complete). Teoriler $\Pi_1$ ve $\Pi_2$ cümlelerinde birbirinden ayrılır. $\mathsf{PA}$, doğru bir $\Pi_1$ cümlesi olan $\forall x \, (\bar{0} + x = x)$ cümlesini ispatlar, $\mathsf{Q}$ ise ispatlamaz (@exr:ginc-pi-one). Ackermann fonksiyonunun tam olması (@def:prec-ackermann), grafiği için bir $\Sigma_1$ formülü aracılığıyla doğru bir $\Pi_2$ cümlesine denktir (@thm:ginc-ce-sigma-one). Böyle doğal bir formül için $\mathsf{PA}$ bunu iç içe bir tümevarımla ispatlar.

::: check chk:ahier-truth
1. $\mathrm{Tr}_{\Sigma_1}$ h.s. midir? Tümleyeni h.s. midir?
2. İspattaki $x \mapsto \ulcorner \beta(\bar{x}) \urcorner$ dönüşümü neden birebirdir?
3. $\{ \ulcorner \sigma \urcorner : \sigma \text{ doğru bir } \Pi_2 \text{ cümlesi} \}$ aritmetik midir?
:::
