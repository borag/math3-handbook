---
title: "Lifler ve rankları"
source: content/G13-schemes/08-quasi-coherent-sheaves/07-qcoh-fibres.md
source_hash: "f02c7d19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lif ve destek

::: definition def:qcoh-fibre (Lif ve rank) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{F}$, bir $X$ şeması üzerinde bir $\mathcal{O}_X$-modülü ve $x \in X$ olsun. $\mathcal{F}$'nin $x$'teki lifi, yani **modül demetinin lifi** (fibre of a sheaf of modules), $\kappa(x)$ kalan sınıfı cismi üzerindeki şu vektör uzayıdır:
$$ \mathcal{F} \otimes \kappa(x) = \mathcal{F}_x \otimes_{\mathcal{O}_{X, x}} \kappa(x) = \mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x $$ {#eq:qcoh-fibre}
Boyutu $\mathcal{F}$'nin $x$'teki *rankıdır* ve $\operatorname{rk}_x\mathcal{F}$ yazılır.
:::

Lif, @eq:qcoh-pullback-stalk gereğince, $\mathcal{F}$'nin $\operatorname{Spec}\kappa(x) \to X$ morfizması altındaki geri çekmesidir. $\mathcal{F} = \widetilde{M}$ için $M \otimes_A \kappa(x)$'tir. $x$'in yakınındaki bir $s$ kesitinin lifte bir $s(x)$ değeri vardır. $\mathcal{F} = \mathcal{O}_X$ için bu, bir fonksiyonun değeridir.

::: definition def:qcoh-support (Bir demetin desteği)
Bir $\mathcal{F}$ modül demeti için **demetin desteği** (support of a sheaf), $\mathcal{F}_x \ne 0$ olan $x$ noktalarının $\operatorname{Supp}\mathcal{F}$ kümesidir.
:::

::: lean def:qcoh-support
:::

$\widetilde{M}$ için bu, $M$ modülünün desteğidir (@def:lclz-support).

## Lifin üreteçleri

::: proposition prop:qcoh-nakayama (Üreteçler yayılır) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
$\mathcal{F}$, bir $X$ şeması üzerinde sonlu tipli bir kuazi koherent demet, $x \in X$ ve $s_1, \dots, s_n$, $\mathcal{F}$'nin $x$'in bir açık komşuluğu üzerindeki kesitleri olsun. $s_1(x), \dots, s_n(x)$ değerleri $\mathcal{F} \otimes \kappa(x)$ lifini üretiyorsa, $s_1, \dots, s_n$, $x$'in bir $V$ açık komşuluğu için $\mathcal{F}|_V$'yi üretir.
:::

::: proof
$X = \operatorname{Spec} A$, $M$ sonlu üreteçli olmak üzere $\mathcal{F} = \widetilde{M}$ (@prop:qcoh-finite-type) ve $s_i \in M$ alabiliriz. $\mathfrak{p}$, $x$'in asalı olsun. @prop:lclz-generators gereğince $s_i$'ler $M_{\mathfrak{p}}$'yi üretir. Demek ki sonlu üreteçli $Q = M/(As_1 + \dots + As_n)$ modülü için $Q_{\mathfrak{p}} = 0$'dır. Desteği kapalıdır (@thm:lclz-support), dolayısıyla bir $f \notin \mathfrak{p}$ için $Q_f = 0$'dır. O zaman $s_i$'ler $\mathcal{F}$'yi $V = D(f)$ üzerinde üretir.
:::

Özel olarak, böyle bir $\mathcal{F}$ demetinin $x$'teki lifi $0$ ise $x$'in yakınında $\mathcal{F} = 0$'dır.

::: theorem thm:qcoh-semicontinuous (Rank kapalı kümelerde yukarı sıçrar) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
$\mathcal{F}$, bir $X$ şeması üzerinde sonlu tipli bir kuazi koherent demet olsun.

1. Her $n$ için $\{x \in X : \operatorname{rk}_x\mathcal{F} \ge n\}$ kümesi kapalıdır. Başka bir deyişle rank üstten yarı süreklidir.
2. $\mathcal{F}$'nin desteği, $\operatorname{rk}_x\mathcal{F} \ge 1$ olan kümedir ve kapalıdır.
:::

::: proof
1. $\operatorname{rk}_x\mathcal{F} = r < n$ olsun. $x$'in yakınında, değerleri lifin bir tabanı olan kesitler seçin. @prop:qcoh-nakayama gereğince bu $r$ kesit $\mathcal{F}$'yi $x$'in bir $V$ açık komşuluğu üzerinde üretir. Demek ki bütün $y \in V$'ler için $\operatorname{rk}_y\mathcal{F} \le r < n$'dir. $\operatorname{rk}_x\mathcal{F} < n$ olan küme açıktır.
2. $\mathcal{F}_x$ sapı sonlu üreteçlidir. Nakayama lemması gereğince, ancak ve ancak lif $0$ ise $0$'dır. Şimdi 1. maddeyi $n = 1$ ile kullanın.
:::

::: example ex:qcoh-not-finite-type (Sonlu tip olmadan)
Üç ifadenin hepsi, sonlu tipli olmayan kuazi koherent demetler için geçersizdir. $\operatorname{Spec}\mathbb{Z}$ üzerinde $\widetilde{\mathbb{Q}}$'nun lifi her $p$ asalında $0$, jenerik noktada ise $\mathbb{Q}$'dur. Demek ki boş aile $(2)$'deki lifi üretir, ama demet $(2)$'nin yakınında $0$ değildir. Rankı en az $1$ olan küme kapalı değildir. $\bigoplus_p \mathbb{Z}/p$'nin desteği bütün kapalı noktaların kümesidir. Sonsuzdur ve jenerik nokta onda eksiktir, dolayısıyla kapalı değildir.
:::

Destek bir kapalı kümedir. Bir kapalı alt şema mıdır? $\operatorname{Ann}(\mathcal{F})$ *sıfırlayanı*, $a\mathcal{F}|_U = 0$ olan $a \in \mathcal{O}_X(U)$ fonksiyonlarının ideal demetidir. Sonlu üreteçli bir $M$ $A$-modülü ve $f \in A$ için $\operatorname{Ann}(M_f) = \operatorname{Ann}(M)_f$'dir: $a$, $M_f$'de bütün üreteçleri sıfırlıyorsa bir $n$ için $f^n a$ onları $M$'de sıfırlar. Demek ki sonlu tipli kuazi koherent $\mathcal{F}$ için $\operatorname{Ann}(\mathcal{F})$ kuazi koherenttir. @thm:lclz-support gereğince onun kapalı alt şemasının noktaları $\operatorname{Supp}\mathcal{F}$'dir. Genelde bu, bu küme üzerindeki indirgenmiş yapıdan büyüktür (@prop:fpr-reduced). $\mathbb{Z}/12$ için sıfırlayan $(12)$'dir ve $\operatorname{Spec}\mathbb{Z}/12$'yi verir. $\{(2), (3)\}$ üzerindeki indirgenmiş yapı $\operatorname{Spec}\mathbb{Z}/6$'dır.

## Sabit rank

Rankı $r$ olan bir yerel serbest demetin rankı her noktada $r$'dir. Karşıtı ne zaman doğrudur?

::: theorem thm:qcoh-constant-rank (Sabit rank) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
$X$ bir indirgenmiş şema ve $\mathcal{F}$, $X$ üzerinde, bütün $x \in X$ için $\operatorname{rk}_x\mathcal{F} = r$ olan sonlu tipli bir kuazi koherent demet olsun. O zaman $\mathcal{F}$, rankı $r$ olan yerel serbest demettir.
:::

::: proof
$x \in X$ olsun. $x$'in yakınında, değerleri $x$'teki lifin bir tabanı olan $s_1, \dots, s_r$ kesitleri seçin. @prop:qcoh-nakayama gereğince bunlar $\mathcal{F}$'yi $x$'in bir $V = \operatorname{Spec} A$ afin açık komşuluğu üzerinde üretir. Burada $\mathcal{F}$'nin sonlu tipli olduğunu kullanırız. Demek ki $M = \Gamma(V, \mathcal{F})$ ile $u : A^r \to M$, $(a_i) \mapsto \sum a_i s_i$ dönüşümü örtendir.

$a = (a_1, \dots, a_r)$, $u$'nun çekirdeğinde ve $\mathfrak{q}$, $A$'nın herhangi bir asalı olsun. $\kappa(\mathfrak{q})^r \to M \otimes \kappa(\mathfrak{q})$ dönüşümü örtendir ve iki uzayın da boyutu $r$'dir. Demek ki birebir örtendir. $a_i$'lerin $\mathfrak{q}$'daki değerlerinin vektörü onun çekirdeğindedir. Demek ki bütün $i$'ler için $a_i \in \mathfrak{q}$'dur. Böylece her $a_i$, $A$'nın bütün asallarındadır, dolayısıyla nilpotenttir (@cor:prsp-radical-primes). Şema indirgenmiştir, dolayısıyla $a_i = 0$'dır. Bu yüzden $u$ bir izomorfizmadır ve $\mathcal{F}|_V \cong \mathcal{O}_V^r$'dir.
:::

İspat ne bir Noether halkası ne de bir sonlu sunum kullanır. @fig:qcoh-constant-rank, rankı sabit olan bir aileyi ve sıçraması olan bir aileyi gösterir.

::: figure fig:qcoh-constant-rank {fig=g13-qcoh-constant-rank width=0.95}
Bir doğru üzerinde iki aile. Solda: lif her noktada bir doğrudur ve aile yerel serbesttir. Sağda: lif, biri dışında her noktada bir doğrudur. O noktada bir düzlemdir ve aile yerel serbest değildir.
:::

::: example ex:qcoh-constant-rank (Her varsayım gereklidir)
1. *İndirgenmiş.* $X = \operatorname{Spec} k[\varepsilon]$ ve $\mathcal{F}$, $M = k[\varepsilon]/(\varepsilon) = k$'nin demeti olsun. Şemanın yalnız bir noktası vardır ve oradaki rank $1$'dir. Ama $\varepsilon M = 0$ olduğundan $M$ serbest değildir.
2. *Sonlu tip.* $A$, kalan sınıfı cismi $k$ ve kesirler cismi $K$ olan bir ayrık değerleme halkası ve $M = K \oplus k$ olsun. Jenerik noktada lif $K$'dir. Kapalı noktada $(K \otimes_A k) \oplus k = k$'dir, çünkü yerel üreteç $K$ üzerinde bir birebir eşleme olarak etki eder. Demek ki rank her yerde $1$'dir. Ama $M$ serbest değildir, çünkü $k \subset M$ yerel üreteç tarafından sıfırlanır.
:::

::: corollary cor:qcoh-generic-free (Bir açık küme üzerinde serbest) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
$X$, jenerik noktası $\eta$ olan bir tamlık şeması ve $\mathcal{F}$ sonlu tipli bir kuazi koherent demet olsun. Her noktadaki rank en az $r = \operatorname{rk}_\eta\mathcal{F}$'dir. Rankı $r$ olan noktalar boş olmayan bir $U$ açık kümesi oluşturur ve $U$, üzerinde $\mathcal{F}$'nin yerel serbest olduğu en büyük açık kümedir.
:::

::: proof
Rankı en az $r$ olan küme kapalıdır ve $\eta$'yı içerir, dolayısıyla $X$'tir. Demek ki $U$, rankı $r + 1$'den küçük olan kümedir; bu açıktır ve $\eta$'yı içerir. $U$ üzerinde @thm:qcoh-constant-rank teoremini kullanırız. $\mathcal{F}$'nin yerel serbest olduğu bir açık küme üzerinde rank yerel sabittir ve boş olmayan her açık küme $\eta$'yı içerir. Demek ki rank orada $r$'dir.
:::

Bu, açılış sorusunun resmidir. $(x, y)$ idealinin jenerik noktadaki rankı $1$'dir, dolayısıyla tam olarak orijini çıkarılmış düzlem üzerinde rankı $1$ olan yerel serbest demettir.

::: check chk:qcoh-fibres
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$'nin demetinin $\operatorname{Spec}\mathbb{Z}$'nin bütün noktalarındaki rankını ve @cor:qcoh-generic-free sonucunun kümesini bulun.
2. $C$, $\operatorname{Spec} k[x, y]/(xy)$ düğümü ve $\mathcal{F}$, $k[x, y]/(x)$'in demeti olsun. Bütün noktalardaki rankı bulun. Bu neden @thm:qcoh-constant-rank teoremine bir karşı örnek değildir?
3. $\mathcal{F}$, bağlantılı ve indirgenmiş bir şema üzerinde, rankı yerel sabit olan, sonlu tipli ve kuazi koherent olsun. $\mathcal{F}$, rankı her yerde aynı olan yerel serbest bir demet midir?
4. Sıfırlayanı indirgenmiş olmayan bir kapalı alt şema tanımlayan ve desteği düzlemin tek bir noktası olan sonlu tipli bir demet verin.
:::
