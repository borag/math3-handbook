---
title: Sıçrama
source: content/F5-computability/10-arithmetical-hierarchy/04-ahier-jump.md
source_hash: "20fb3bf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ kümesine göre h.s. kümelerin köşegeni, $A$'dan daha zor bir küme verir.

::: definition def:ahier-jump (Turing sıçraması)
$A$ kümesinin **Turing sıçraması** (Turing jump), $A' = \{ e : \varphi^A_e(e) \downarrow \}$ kümesidir. Yinelemeleri $A^{(0)} = A$ ve $A^{(n + 1)} = (A^{(n)})'$ olarak verilir. Özellikle $\emptyset^{(n)}$, boş kümenin $n$. sıçramasıdır ve $\emptyset'' = \emptyset^{(2)}$ olur.
:::

::: lean def:ahier-jump
:::

$\emptyset$ kâhini ile her cevap hayırdır, bu yüzden kâhinli bir program sıradan bir program gibi çalışır.

::: proposition prop:ahier-empty-jump ($\emptyset'$ kümesi $K$'dır) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
$\emptyset' \le_1 K$ ve $K \le_1 \emptyset'$.
:::

::: proof
Kâhinli bir $e$ programı verilsin. Her $\mathrm{ask}(r, k)$ komutunu $\mathrm{dec}(z, k)$ ile değiştirin. Burada $z \ne 1$, programın kullanmadığı bir yazmaçtır. O zaman $R_z$ hep $0$ kalır, yani yeni komut $k$ komutuna atlar. $\mathrm{ask}(r, k)$ komutu da $\emptyset$ kâhini ile aynı şeyi yapar. Yeni program $P_{e^*}$, $e$ programının $\emptyset$ kâhini ile çalışması gibi işler ve $e \mapsto e^*$ hesaplanabilirdir. Böylece $e \in \emptyset' \iff \varphi_{e^*}(e) \downarrow$ olur. s-m-n teoremi ve dolgu (@prop:halt-padding) gereğince birebir ve hesaplanabilir öyle bir $h$ vardır ki her $y$ için $\varphi_{h(e)}(y) \simeq \varphi_{e^*}(e)$ olur. O zaman $e \in \emptyset' \iff h(e) \in K$ olur. Tersine, $d^\circ$, $d$ programının aynı komutlarla kâhinli program olarak okunmuş hâli olsun. Bu program hiç soru sormaz ve $d \mapsto d^\circ$ hesaplanabilirdir. Böylece $d \in K \iff \varphi^\emptyset_{d^\circ}(d) \downarrow$ olur. Kâhinli programlar için s-m-n teoremi ve dolgu da aynı yolla $K \le_1 \emptyset'$ sonucunu verir.
:::

`Plain` Go fonksiyonu bu değişikliği yapar. $0, \dots, 19\,999$ kâhinli programlarında ve $0$, $1$, $2$ girdilerinde iki çalışma $300$ adım boyunca aynı sonucu verir.

::: theorem thm:ahier-jump (Sıçrama teoremi) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
Her $A$ kümesi için:

1. $A'$, $A$ kümesine göre h.s.'dir;
2. $A'$, $A$ kümesine göre hesaplanabilir değildir, yani $A <_T A'$;
3. bir $B$ kümesi ancak ve ancak $B \le_1 A'$ ise $A$ kümesine göre h.s.'dir.
:::

::: proof
1. Evrensel kâhinli program, $(e, e)$ girdisinde ve $A$ kâhini ile çalıştırılınca tam olarak $A'$ üzerinde durur.
2. $\chi_{A'} = \varphi^A_d$ olsun. $e$ girdisinde $\varphi^A_d(e)$ değerini hesaplayan, değer $1$ ise sonsuz döngüye giren, $0$ ise duran kâhinli program $p$ olsun. O zaman $p \in A' \iff \varphi^A_p(p) \downarrow \iff \varphi^A_d(p) = 0 \iff p \notin A'$ olur ve bu bir çelişkidir, @thm:halt-halting içindeki gibi. Öte yandan $A \le_1 A'$ olur: s-m-n teoremi ve dolgu gereğince, girdisini yok sayan, $x \in A$ olup olmadığını soran, cevap evet ise duran, hayır ise döngüye giren kâhinli program $g(x)$ olsun ve $g$ birebir olsun. O zaman $g(x) \in A' \iff x \in A$ olur. Böylece $A <_T A'$ olur.
3. $f$, $B$ kümesini $A'$ kümesine indirgiyorsa, ancak ve ancak 1. maddedeki program $f(x)$ girdisinde duruyorsa $x \in B$ olur. Tersine, $B = W^A_c$ olsun. s-m-n teoremi ve dolgu gereğince birebir ve hesaplanabilir öyle bir $f$ vardır ki her $y$ için $\varphi^A_{f(x)}(y) \simeq \varphi^A_c(x)$ olur: $f(x)$ programı girdisini yok sayar. O zaman $f(x) \in A' \iff \varphi^A_{f(x)}(f(x)) \downarrow \iff x \in B$ olur.
:::

$A = \emptyset$ için 3. madde, @prop:ahier-empty-jump aracılığıyla, $K$'nın $\Sigma_1$-tam olduğunu bir kez daha söyler.

::: proposition prop:ahier-jump-monotone (Sıçrama monotondur) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
$A \le_T B$ ise $A' \le_1 B'$ olur. Dolayısıyla $A \equiv_T B$ ise $A' \equiv_T B'$ olur.
:::

::: proof
@thm:ahier-jump teoreminin 1. maddesi gereğince $A'$, $A$ kümesine göre h.s.'dir. @prop:ahier-preorder önermesinin 3. maddesi gereğince $A'$, $B$ kümesine göre de h.s.'dir. @thm:ahier-jump teoreminin 3. maddesi $A' \le_1 B'$ sonucunu verir.
:::

Böylece $\emptyset <_T \emptyset' <_T \emptyset'' <_T \cdots$ olur ve bir sonraki kısım bu sıçramaları hiyerarşide yerine koyar.

::: check chk:ahier-jump
1. $\emptyset'$ h.s. mi? $\emptyset''$ h.s. mi?
2. $A$ karar verilebilir bir küme ise, $\equiv_T$ farkıyla $A'$ nedir?
3. $A \le_m B$ olması $A' \le_m B'$ olmasını gerektirir mi?
:::
