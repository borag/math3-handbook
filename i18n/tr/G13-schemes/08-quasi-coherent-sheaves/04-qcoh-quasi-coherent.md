---
title: "Kuazi koherent demetler"
source: content/G13-schemes/08-quasi-coherent-sheaves/04-qcoh-quasi-coherent.md
source_hash: "2fd21511"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her noktanın yakınında üreteçler ve bağıntılar

Her $A$-modülünün üreteçleri ve bağıntıları vardır. Başka bir deyişle, serbest modüllerin bir $A^{(J)} \to A^{(I)}$ dönüşümünün koçekirdeğidir. İyi bir modül demetinin tanımı olarak bunu, her noktanın yakınında, alırız.

::: definition def:qcoh-quasi-coherent (Kuazi koherent demet)
$X$ bir şema olsun. $X$ üzerinde bir **kuazi koherent demet** (quasi-coherent sheaf), şu özelliği taşıyan bir $\mathcal{F}$ $\mathcal{O}_X$-modülüdür. Her noktanın, sonlu ya da sonsuz bazı $I$ ve $J$ kümeleri için, bir
$$ \mathcal{O}_U^{(J)} \longrightarrow \mathcal{O}_U^{(I)} \longrightarrow \mathcal{F}|_U \longrightarrow 0 $$ {#eq:qcoh-presentation}
tam dizisi olan bir $U$ açık komşuluğu vardır.
:::

::: lean def:qcoh-quasi-coherent
:::

Bir yerel serbest demet, $J = \varnothing$ ile, kuazi koherenttir. $\operatorname{Spec} A$ üzerinde $\widetilde{M}$ demeti kuazi koherenttir: @prop:qcoh-tilde-rules önermesini $M$'nin üreteçlerine ve bağıntılarına uygulayın.

Bir afin şema üzerinde başka bir şey var mıdır? Önce sunumun bütün uzay üzerinde verildiği bir durum.

::: lemma lem:qcoh-presented (Bir global sunum) {lean="none: the proof is long and is left to a later pass"}
$X = \operatorname{Spec} A$ ve $\mathcal{O}_X^{(J)} \to \mathcal{O}_X^{(I)} \to \mathcal{F} \to 0$ tam olsun. O zaman bir $M$ $A$-modülü için $\mathcal{F} \cong \widetilde{M}$'dir.
:::

::: proof
$\mathcal{O}_X^{(I)}$ demeti $A^{(I)}$ modülüne eşlik eder. Demek ki @prop:qcoh-tilde-functor gereğince birinci dönüşüm bir $u : A^{(J)} \to A^{(I)}$ doğrusal dönüşümünden gelir. $M$, $u$'nun koçekirdeği olsun. @prop:qcoh-tilde-rules önermesinin 1. maddesi gereğince $\widetilde{M}$ demeti birinci dönüşümün koçekirdeğidir.
:::

Tanım böyle bir sunumu yalnızca her noktanın yakınında verir. Bir sonraki lemma bütün uzaya geçer.

::: lemma lem:qcoh-affine-extension (Bir temel açık küme üzerindeki kesitler) {lean="none: the proof is long and is left to a later pass"}
$X = \operatorname{Spec} A$, $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet ve $f \in A$ olsun.

1. $s \in \Gamma(X, \mathcal{F})$ ve $s|_{D(f)} = 0$ olsun. O zaman bir $n \ge 0$ için $f^n s = 0$'dır.
2. $t \in \Gamma(D(f), \mathcal{F})$ olsun. O zaman bir $n \ge 0$ için $f^n t$ kesiti, $\mathcal{F}$'nin $X$ üzerindeki bir kesitinin kısıtlamasıdır.
:::

::: proof
Her noktanın, @eq:qcoh-presentation içindeki gibi bir $U$ kümesinin içinde bir $D(g)$ komşuluğu vardır. $X$ kuazi kompakt olduğundan bunların sonlu sayıda $D(g_1), \dots, D(g_r)$'si $X$'i örter. $A_{g_i}$ halkası için @lem:qcoh-presented gereğince, $\mathcal{F}|_{D(g_i)}$, $M_i$'nin demeti olacak biçimde bir $M_i$ $A_{g_i}$-modülü vardır. Demek ki $\Gamma(D(g_i), \mathcal{F}) = M_i$ ve $\Gamma(D(fg_i), \mathcal{F}) = (M_i)_f$'dir.

1. $s$'nin $s_i \in M_i$ kısıtlaması $(M_i)_f$'de $0$ olur. Demek ki bir $n_i$ için $f^{n_i} s_i = 0$'dır. $n$, $r$ tane $n_i$ sayısının en büyüğü olsun. O zaman $f^n s$ bütün $D(g_i)$'ler üzerinde $0$'dır, dolayısıyla $0$'dır.
2. $t$'nin $D(fg_i)$'ye kısıtlaması $(M_i)_f$'de bir kesirdir. Demek ki ortak bir $n$ için $m_i|_{D(fg_i)} = f^n t|_{D(fg_i)}$ olan $m_i \in M_i$'ler vardır. $m_i$ ve $m_j$ kesitleri $D(g_i g_j)$ üzerinde farklı olabilir, ama farkları $D(f g_i g_j)$ üzerinde $0$'dır. $D(g_ig_j)$ afin şeması için 1. madde, $D(g_ig_j)$ üzerinde $f^{r_{ij}}(m_i - m_j) = 0$ olan bir $r_{ij}$ sayısı verir. $r$ en büyük $r_{ij}$ olsun. O zaman $f^r m_i$ kesitleri $X$ üzerinde bir kesite yapışır. Onun $D(f)$'ye kısıtlaması $f^{n + r} t$'dir.
:::

::: theorem thm:qcoh-affine (Afin şemalar üzerinde kuazi koherent demetler)
1. $X = \operatorname{Spec} A$ ve $\mathcal{F}$, $X$ üzerinde kuazi koherent olsun. $M = \Gamma(X, \mathcal{F})$ ile $\widetilde{M} \to \mathcal{F}$ kanonik morfizması bir izomorfizmadır.
2. $M \mapsto \widetilde{M}$ funktörü, $A$-modülleri ile $\operatorname{Spec} A$ üzerindeki kuazi koherent demetler arasında bir [[equivalence-of-categories|denkliktir]]. $\mathcal{F} \mapsto \Gamma(X, \mathcal{F})$ funktörü onun tersidir.
3. Bir $X$ şeması üzerindeki bir $\mathcal{F}$ $\mathcal{O}_X$-modülü, ancak ve ancak her $U$ afin açık kümesi ve her $f \in \mathcal{O}_X(U)$ için $\Gamma(U, \mathcal{F})_f \to \Gamma(U_f, \mathcal{F})$ kanonik dönüşümü birebir örten ise kuazi koherenttir.
:::

::: proof
1. Kanonik morfizma, @eq:qcoh-tilde-hom içinde $M$'nin birim dönüşümüne aittir. $D(f)$ üzerinde bu, $M_f \to \Gamma(D(f), \mathcal{F})$, $m/f^n \mapsto f^{-n}m|_{D(f)}$ dönüşümüdür. @lem:qcoh-affine-extension gereğince birebir ve örtendir. $D(f)$ kümeleri bir tabandır, dolayısıyla morfizma bir izomorfizmadır.
2. Funktör @prop:qcoh-tilde-functor gereğince tam sadıktır. 1\. madde gereğince her kuazi koherent demet, $M = \Gamma(X, \mathcal{F})$ ile bir $\widetilde{M}$ demetine izomorftur.
3. $\mathcal{F}$ kuazi koherent ise $\mathcal{F}|_U$ da öyledir ve 1. madde koşulu verir. Tersine koşul, $M = \Gamma(U, \mathcal{F})$ ile $\widetilde{M} \to \mathcal{F}|_U$'nun bütün $D(f)$'ler üzerinde birebir örten olduğunu söyler. Demek ki her afin $U$ için $\mathcal{F}|_U \cong \widetilde{M}$ kuazi koherenttir.
:::

::: lean thm:qcoh-affine
:::

Demek ki modüller için bildiğimiz bir özellik, afin şemalar üzerindeki kuazi koherent demetlerin bir özelliğidir. Birinci kullanım, global kesitlerin orada tam olmasıdır.

::: corollary cor:qcoh-sections-exact (Bir afin açık küme üzerindeki kesitler) {lean="none: the proof is long and is left to a later pass"}
$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$, bir $X$ şeması üzerindeki kuazi koherent demetlerin bir tam dizisi ve $U$ bir afin açık küme olsun. O zaman
$$ 0 \to \Gamma(U, \mathcal{F}') \to \Gamma(U, \mathcal{F}) \to \Gamma(U, \mathcal{F}'') \to 0 $$ {#eq:qcoh-sections-exact}
tamdır.
:::

::: proof
$U$ üzerinde dizi, kesit modüllerinin dizisine eşlik eder. @prop:qcoh-tilde-rules önermesinin 1. maddesi gereğince ya ikisi de tamdır ya da hiçbiri.
:::

Afin olmayan bir açık küme üzerinde son dönüşüm örten olmak zorunda değildir. Bunu $\mathbb{P}^1$ üzerinde @sec:qcoh-proj kısmının sorularında görürüz.

## Kuazi koherent olmayan bir demet

::: example ex:qcoh-dvr (İki nokta üzerinde modüller)
$A$, kesirler cismi $K$ ve yerel üreteci $\pi$ olan bir ayrık değerleme halkası olsun. O zaman $X = \operatorname{Spec} A$'nın açık kümeleri $\varnothing$, $\{\eta\} = D(\pi)$ ve $X$'tir. Demek ki bir $\mathcal{O}_X$-modülü, bir $M = \mathcal{F}(X)$ $A$-modülü, $K$ üzerinde bir $V = \mathcal{F}(\{\eta\})$ vektör uzayı ve $A$-doğrusal bir $\rho : M \to V$ dönüşümüdür. Böyle her üçlü bir demettir, çünkü $X$'in bir örtüsü $X$'in kendisini içerir. @thm:qcoh-affine teoreminin 3. maddesi gereğince, ancak ve ancak $\rho$ bir $M_\pi = M \otimes_A K \to V$ izomorfizması veriyorsa kuazi koherenttir.

Demek ki kapsamayla $(A, K)$ yapı demetidir ve $(K, K)$, $\widetilde{K}$'dir. $(A, 0)$ üçlüsü kuazi koherent değildir, $(0, K)$ da değildir. Bunlar @lem:qcoh-affine-extension içinde başarısız olmanın iki yoludur. $(A, 0)$'da $1$ kesiti $D(\pi)$ üzerinde sıfır olur, ama hiçbir $\pi^n \cdot 1$, $0$ değildir. $(0, K)$'da hiçbir $\pi^n \cdot 1$, $D(\pi)$'den $X$'e genişlemez.
:::

::: check chk:qcoh-quasi-coherent
1. Bir $A$ ayrık değerleme halkası için @ex:qcoh-dvr örneğinin $(0, K) \to (A, K)$ morfizmasının çekirdeğini ve koçekirdeğini üçlüler olarak betimleyin. Demetlerden hangileri kuazi koherenttir?
2. $X$, $\operatorname{Spec} A$ ve $\operatorname{Spec} B$'nin ayrık birleşimi olsun. $X$ üzerinde bir kuazi koherent demet nedir? $A \times B$ üzerindeki modüllerle karşılaştırın.
3. $\operatorname{Spec}\mathbb{Z}$ üzerindeki $\underline{\mathbb{Z}}$ sabit demeti bir $\mathcal{O}$-modülü müdür? $\underline{\mathbb{Q}}$ bir kuazi koherent demet midir?
4. @lem:qcoh-affine-extension lemmasının ispatı, sonlu sayıda $D(g_i)$ kümesinin $X$'i örttüğünü nerede kullanır?
:::
