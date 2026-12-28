---
title: Özet
source: content/F5-computability/09-incompleteness-theorems/summary.md
source_hash: "578a22b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\Sigma_1$ formülü, sınırlı bir formülün önündeki $\exists$ bloğudur. $\mathsf{Q}$, bir tanık ve @prop:pa-delta-zero-absolute ile her doğru $\Sigma_1$ cümlesini ispatlar (@def:ginc-sigma-one, @thm:ginc-sigma-one-complete, @fig:ginc-sigma-one).
- Bir yazmaç programının çalışması, $\beta$ fonksiyonuyla kodlanan tek bir dizidir. Bu yüzden bir programın grafiği $\Sigma_1$'dir ve formülü bir program yazar. $\Sigma_1$ kümeleri tam olarak h.s. kümelerdir (@alg:ginc-sigma-one, @prop:ginc-graph, @thm:ginc-ce-sigma-one, @fig:ginc-beta, @fig:ginc-formula).
- En küçük tanık ve $\preceq$ karşılaştırmasıyla her tam hesaplanabilir fonksiyon $\mathsf{Q}$ içinde temsil edilebilirdir. Bu, F2'nin ifade ettiği sonucu ispatlar (@lem:ginc-order, @thm:ginc-representability).
- Rosser karşılaştırması, $\mathsf{Q}$ içinde iki ayrık h.s. kümeyi ayırır. Özyinelemeli ayrılamaz kümelerle birlikte, $\mathsf{Q}$'yu kapsayan hiçbir tutarlı $T$'nin karar verilebilir olmadığını gösterir. Dolayısıyla aksiyomları h.s. olan tutarlı bir $T$ eksiktir. $\operatorname{Th}(\mathfrak{N})$ h.s. değildir (@prop:ginc-rosser, @thm:ginc-undecidable, @alg:ginc-rosser, @prop:ginc-th-n-not-ce, @fig:ginc-rosser).
- $\mathsf{Q}$ özünde karar verilemezdir ve yorumlar karar verilemezliği $\mathbb{Z}$'ye, halkalara ve Robinson teoremi aracılığıyla $\mathbb{Q}$'ya taşır. Presburger aritmetiği ve gerçek sayılar cismi karar verilebilirdir (@prop:ginc-q-essentially, @prop:ginc-interpretation, @prop:ginc-robinson-q, @fig:ginc-interpretations).
- Türetilebilirlik koşulları Löb teoremini verir: $T \vdash \Box \varphi \to \varphi$ ise $T \vdash \varphi$ olur. İkinci teorem, $\varphi = \bot$ durumudur. D1 koşulu burada ispatlanır, D2 ve D3 ise literatürden alınır (@prop:ginc-derivability, @thm:ginc-lob, @fig:ginc-lob).
- $\mathsf{PA}$'nın standart olmayan hiçbir modelinde toplama hesaplanabilir değildir: bir eleman, $A$'yı $B$'den ayıran bir kümeyi kodlar (@thm:ginc-tennenbaum, @fig:ginc-tennenbaum).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Sigma_1$, $\Pi_1$ | sınırlı bir formülün önündeki $\exists$ ya da $\forall$ | @sec:ginc-sigma-one |
| $\mathrm{Graph}_P$ | $P$'nin grafiğinin $\Sigma_1$ formülü | @sec:ginc-definable |
| $\kappa(x)$ | $K$'yı tanımlayan $\Sigma_1$ formülü | @sec:ginc-definable |
| $x \preceq y$ | $\exists v \, (v + x = y)$ formülü | @sec:ginc-representability |
| $\Box \varphi$ | $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ | @sec:ginc-second |
| $p_x$ | $p_0 = 2$ olmak üzere $x$. asal | @sec:ginc-tennenbaum |
