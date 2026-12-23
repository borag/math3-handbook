---
title: Post teoremi
source: content/F5-computability/10-arithmetical-hierarchy/05-ahier-post.md
source_hash: "743e72c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öne bir $\exists$ daha eklemek, kâhinin bir sıçramasına mal olur.

::: lemma lem:ahier-post-step (Bir düzey) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
$n \ge 0$ ve $B \subseteq \mathbb{N}$ olsun. Şunlar denktir:

1. $B$, $\Sigma_{n + 1}$ kümesidir;
2. $B$, bir $\Pi_n$ kümesine göre h.s.'dir;
3. $B$, bir $\Sigma_n$ kümesine göre h.s.'dir.
:::

::: proof
($1 \Rightarrow 2$) $x \in B \iff \exists y \, P(x, y)$ olsun ve $P$, $\Pi_n$ bağıntısı olsun. $C = \{ \pi(x, y) : P(x, y) \}$ kümesi, $z \mapsto (\pi_1(z), \pi_2(z))$ dönüşümüne uygulanan @thm:ahier-closure teoreminin 1. maddesi gereğince $\Pi_n$ kümesidir ($n = 0$ ise karar verilebilirdir). $C$ kâhiniyle çalışan bir program, $\pi(x, y) \in C$ olacak şekilde bir $y$ arar ve tam olarak $B$ üzerinde durur.

($2 \Leftrightarrow 3$) $C$ kümesine göre h.s. bir küme, $\overline{C}$ kümesine göre de h.s.'dir (@prop:ahier-preorder). $\overline{C}$ ancak ve ancak $C$, $\Pi_n$ kümesi ise $\Sigma_n$ kümesidir.

($2 \Rightarrow 1$) $B = W^C_e$ olsun ve $C$, $\Pi_n$ kümesi olsun. Kullanım ilkesi gereğince (@prop:ahier-use) şu denklik geçerlidir:
$$ x \in B \iff \exists t \, \exists \sigma \, \big( D(x, t, \sigma) \wedge \forall i < |\sigma| \, ((\sigma(i) = 1 \wedge i \in C) \vee (\sigma(i) = 0 \wedge i \notin C)) \big), $$
Burada $\sigma$ sonlu dizgiler üzerinde dolaşır ve $D(x, t, \sigma)$, $e$ programının $x$ üzerindeki ve cevapları $\sigma$ ile verilen çalışmasının $t$ adım içinde durduğunu ve yalnızca $|\sigma|$ sayısının altındaki sayıları sorduğunu söyler. @prop:ahier-use gereğince $D$ karar verilebilirdir. Soldan sağa doğru, $t$ olarak çalışmanın uzunluğunu alın ve $\sigma$'yı @prop:ahier-use içindeki gibi alın. Sağdan sola doğru, ikinci bileşen $\sigma \subseteq C$ olduğunu söyler, dolayısıyla $D$ çalışmayı $C$ kâhiniyle kontrol eder. Şimdi $i \in C$ ve $i \notin C$ ifadeleri $\Sigma_{n + 1}$ bağıntılarıdır. @thm:ahier-closure gereğince $B$ de öyledir.
:::

::: theorem thm:ahier-post (Post teoremi) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
Her $n \ge 0$ için:

1. $\emptyset^{(n + 1)}$, $\Sigma_{n + 1}$-tam kümedir;
2. bir $B$ kümesi ancak ve ancak $\emptyset^{(n)}$ kümesine göre h.s. ise $\Sigma_{n + 1}$ kümesidir;
3. bir $B$ kümesi ancak ve ancak $B \le_T \emptyset^{(n)}$ ise $\Delta_{n + 1}$ kümesidir.
:::

::: proof
Madde 1 ve 2'yi $n$ üzerinden tümevarımla, bütün $B$ kümeleri için birlikte ispatlarız. $n$'yi sabitleyin ve $n \ge 1$ ise 1. maddenin $n - 1$ için geçerli olduğunu varsayın. O zaman $\emptyset^{(n)}$, $\Sigma_n$ kümesidir ve her $\Sigma_n$ kümesi $C$ için $C \le_T \emptyset^{(n)}$ olur. $n = 0$ için, $\Sigma_0$ karar verilebilir olarak okunursa, iki olgu da geçerlidir.

Madde 2. $B$, bir $\Sigma_n$ kümesi olan $\emptyset^{(n)}$ kümesine göre h.s. ise, @lem:ahier-post-step gereğince $B$, $\Sigma_{n + 1}$ kümesidir. $B$, $\Sigma_{n + 1}$ kümesi ise $C \le_T \emptyset^{(n)}$ koşulunu sağlayan bir $\Sigma_n$ kümesi $C$ için $B$, $C$ kümesine göre h.s.'dir. Dolayısıyla @prop:ahier-preorder önermesinin 3. maddesi gereğince $\emptyset^{(n)}$ kümesine göre de h.s.'dir.

Madde 1. @thm:ahier-jump teoreminin 1. maddesi gereğince $\emptyset^{(n + 1)}$, $\emptyset^{(n)}$ kümesine göre h.s.'dir, dolayısıyla 2. madde gereğince $\Sigma_{n + 1}$ kümesidir. $B$, $\Sigma_{n + 1}$ kümesi ise 2. madde gereğince $B$, $\emptyset^{(n)}$ kümesine göre h.s.'dir ve @thm:ahier-jump teoreminin 3. maddesi $B \le_1 \emptyset^{(n + 1)}$ sonucunu verir.

Madde 3. 2. madde gereğince $B$, ancak ve ancak $B$ ve $\overline{B}$ kümeleri $\emptyset^{(n)}$ kümesine göre h.s. ise $\Delta_{n + 1}$ kümesidir. Kâhinli tümleyen teoremi gereğince (@sec:ahier-oracles) bu, $B \le_T \emptyset^{(n)}$ olması demektir.
:::

@fig:ahier-post her düzeydeki iki oku çiziyor.

::: figure fig:ahier-post {fig=f5-ahier-post width=1.0}
Post teoremi, düzey düzey. Bir $\Pi_n$ bağıntısının önüne konan $\exists$, $\emptyset^{(n)}$ kümesine göre h.s. bir küme verir ve kullanım ilkesi onu yeniden bir $\Sigma_{n + 1}$ bağıntısına çevirir.
:::

::: theorem thm:ahier-proper (Hiyerarşi katıdır) {lean="none: the proof needs Post's theorem, which this library has not stated yet"}
Her $n \ge 1$ için $\emptyset^{(n)}$ kümesi $\Sigma_n$ kümesidir ve $\Pi_n$ kümesi değildir. Dolayısıyla $\Delta_n \subsetneq \Sigma_n$, $\Sigma_n \neq \Pi_n$ ve $\Sigma_n \subsetneq \Sigma_{n + 1}$ olur.
:::

::: proof
@thm:ahier-post teoreminin 1. maddesi gereğince $\emptyset^{(n)}$, $\Sigma_n$ kümesidir. $\Pi_n$ kümesi de olsaydı $\Delta_n$ kümesi olurdu ve @thm:ahier-post teoreminin 3. maddesi gereğince $\emptyset^{(n)} \le_T \emptyset^{(n - 1)}$ olurdu. Bu, $A = \emptyset^{(n - 1)}$ için @thm:ahier-jump teoreminin 2. maddesiyle çelişir. Son iddia için, $\overline{\emptyset^{(n)}}$ kümesi $\Pi_n$ kümesidir, dolayısıyla $\Sigma_{n + 1}$ kümesidir ve $\Sigma_n$ kümesi değildir.
:::

Şimdi $\mathrm{Tot}$, $\Sigma_2$ kümesi değildir: öyle olsaydı, @thm:ahier-tot ve @thm:ahier-closure teoreminin 1. maddesi gereğince bir $\Pi_2$ kümesi olan $\overline{\emptyset''}$ kümesi $\Sigma_2$ kümesi olurdu. Aynı şekilde $\mathrm{Fin}$, $\Pi_2$ kümesi değildir, $\mathrm{Cof}$ da $\Pi_3$ kümesi değildir ve $\overline{\mathrm{Tot}} \equiv_m \mathrm{Fin} \equiv_m \emptyset''$ olur.

::: check chk:ahier-post
1. Post teoremine göre $\mathrm{Tot} \le_T \emptyset''$ mi? $\mathrm{Tot} \le_T \emptyset'$ mü?
2. @lem:ahier-post-step ispatında $\sigma$ neden “evet” cevaplarının yanı sıra “hayır” cevaplarını da kaydetmek zorundadır?
3. @thm:ahier-post teoremi $n = 2$ için $\emptyset''$ kümesine göre hesaplanabilen kümeler hakkında ne söyler?
:::
