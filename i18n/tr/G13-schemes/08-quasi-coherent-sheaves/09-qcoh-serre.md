---
title: "Bir burgudan sonra yeterince kesit"
source: content/G13-schemes/08-quasi-coherent-sheaves/09-qcoh-serre.md
source_hash: "fcbfff01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Global üreteçli demetler

::: definition def:qcoh-globally-generated (Global üreteçli demet) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $\mathcal{F}$ $\mathcal{O}_X$-modülü, filizleri her $x \in X$ için $\mathcal{F}_x$ sapını üreten $s_i \in \Gamma(X, \mathcal{F})$, $i \in I$, kesitleri varsa bir **global üreteçli demet**tir (globally generated sheaf). Buna denk olarak, örten bir $\mathcal{O}_X^{(I)} \to \mathcal{F}$ morfizması vardır.
:::

Bir afin şema üzerinde her kuazi koherent demet global üreteçlidir, çünkü onu $\Gamma(X, \mathcal{F})$ üretir. $\mathbb{P}^n_A$ üzerinde $d \ge 0$ olan $\mathcal{O}(d)$ demeti $x_0^d, \dots, x_n^d$ ile global üreteçlidir, çünkü $x_i^d$, $U_i$ üzerinde bir tabandır. $n \ge 1$, $d < 0$ ve $A \ne 0$ için değildir, çünkü $0$ biricik kesittir.

Global üreteçli bir demetin bir geri çekmesi, $f^\ast s_i$ kesitleriyle, global üreteçlidir. Bir bölüm demeti de öyledir.

## Serre teoremi

$A$ bir Noether halkası ve $i : X \to \mathbb{P}^n_A$ bir kapalı alt şema olsun. $\mathcal{O}_X(1) = i^\ast\mathcal{O}(1)$ koyarız. Bir $\mathcal{F}$ $\mathcal{O}_X$-modülü ve $m \in \mathbb{Z}$ için $\mathcal{F}(m) = \mathcal{F} \otimes i^\ast\mathcal{O}(m)$ olsun. $x_j$ koordinatı, $\mathcal{O}_X(1)$'in yine $x_j$ dediğimiz bir kesitini verir.

::: theorem thm:qcoh-serre (Bir burgudan sonra yeterince kesit) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
$A$ bir Noether halkası, $X$, $n \ge 0$ olmak üzere $\mathbb{P}^n_A$'nın bir kapalı alt şeması ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. Öyle bir $m_0$ vardır ki her $m \ge m_0$ için $\mathcal{F}(m)$ demeti sonlu sayıda global kesitle üretilir.
2. Her $m \ge m_0$ için, $r$ sonlu olmak üzere, örten bir $\mathcal{O}_X(-m)^r \to \mathcal{F}$ morfizması vardır.
3. $S = A[x_0, \dots, x_n]$ üzerinde, $i_\ast\mathcal{F} \cong \widetilde{M}$ olan sonlu üreteçli bir $M$ dereceli modülü vardır.
:::

::: proof
1. $\mathbb{P}^n_A$ şeması $n + 1$ tane $A_j$ Noether halkasının spektrumlarıyla örtülür. Demek ki bir Noether şemasıdır, $X$ de öyle. $x_j$'nin $\mathcal{O}_X(1)$'i ürettiği $X_{x_j}$ kümesi $V_j = X \cap U_j$'dir. $U_j$'nin bir kapalı alt şemasıdır, dolayısıyla afindir. @prop:qcoh-finite-type gereğince $\Gamma(V_j, \mathcal{F})$ modülünün, bütün $j$'ler için aynı $q$ ile, sonlu sayıda $t_{j1}, \dots, t_{jq}$ üreteci vardır.

   $\mathcal{L} = \mathcal{O}_X(1)$ ve $f = x_j$ için @lem:qcoh-extend gereğince, $t_{jl} \otimes x_j^m$ bir $s_{jl} \in \Gamma(X, \mathcal{F}(m))$ kesitinin kısıtlaması olacak biçimde bir $m$ sayısı vardır. Bu $m$ için işliyorsa daha büyük her sayı için de işler: $s_{jl}$'yi $x_j$'nin kuvvetleriyle çarpın. Demek ki öyle bir $m_0$ vardır ki her $m \ge m_0$, sonlu sayıda $(j, l)$ ikilisinin hepsi için işler. $V_j$ üzerinde $x_j^m$ kesiti $\mathcal{O}_X(m)$'nin bir tabanıdır. Demek ki $l = 1, \dots, q$ olan $t_{jl} \otimes x_j^m$'ler $V_j$ üzerinde $\mathcal{F}(m)$'yi üretir. $V_j$ kümeleri $X$'i örter, dolayısıyla $(n + 1)q$ tane $s_{jl}$ kesiti $\mathcal{F}(m)$'yi üretir.
2. Örten bir $\mathcal{O}_X^r \to \mathcal{F}(m)$ morfizmasının $\mathcal{O}_X(-m)$ ile tensör çarpımını alın.
3. $\mathcal{G} = i_\ast\mathcal{F}$ olsun. $U_j$ üzerinde bu, $A_j$ üzerinde bir modül olarak $\Gamma(V_j, \mathcal{F})$'nin demetidir ve $A_j \to \mathcal{O}_X(V_j)$ örtendir. Demek ki $\mathcal{G}$ koherenttir. @thm:qcoh-gamma-star gereğince $N = \Gamma_\ast(\mathcal{G})$'nin demetidir, dolayısıyla $\Gamma(U_j, \mathcal{G}) = N_{(x_j)}$'dir. Bütün $j$'ler için birlikte, sonlu sayıda $s/x_j^d$ elemanı bu modülleri üretir. $M \subseteq N$, sonlu sayıda $s$ payının ürettiği dereceli alt modül olsun. O zaman $\widetilde{M} \subseteq \widetilde{N} = \mathcal{G}$'dir ve ikisinin her $U_j$ üzerindeki kesitleri aynıdır.
:::

@fig:qcoh-serre, 1. maddedeki gibi, $x_0$'ın bir kuvvetinin bir kutbu nasıl yok ettiğini gösterir.

::: figure fig:qcoh-serre {fig=g13-qcoh-serre width=0.95}
$U_0 \subset \mathbb{P}^1$ üzerindeki $t = (x_1/x_0)^3$ kesiti ve $x_0$'ın kuvvetleriyle çarpımları, $x_0 = \cos\theta$, $x_1 = \sin\theta$ çemberi üzerinde. $x_0 = 0$ olan nokta $\theta = \pi/2$'dedir. $x_0^0$, $x_0$ ve $x_0^2$ ile çarpımların orada bir kutbu vardır. $x_0^3$ ile çarpımın kutbu yoktur ve bu, $\mathcal{O}(3)$'ün $x_1^3$ kesitidir.
:::

Sonlu tip olmadan 1. madde geçersizdir: $\mathbb{P}^1_k$ üzerinde $\bigoplus_{d \ge 1} \mathcal{O}(-d)$'nin hiçbir burgusu global üreteçli değildir.

::: corollary cor:qcoh-graded-presentation (Matrislerle koherent demetler) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
$A$ bir Noether halkası ve $\mathcal{G}$, $\mathbb{P}^n_A$ üzerinde bir koherent demet olsun. Bir tam dizi vardır:
$$ \bigoplus_{j = 1}^{q} \mathcal{O}(-b_j) \xrightarrow{\ \Phi\ } \bigoplus_{i = 1}^{p} \mathcal{O}(-a_i) \longrightarrow \mathcal{G} \longrightarrow 0 , $$ {#eq:qcoh-graded-presentation}
burada $\Phi$, $(i, j)$ yerindeki elemanı $S_{b_j - a_i}$'de olan bir matristir.
:::

::: proof
3\. madde gereğince $\mathcal{G}$, sonlu üreteçli bir $M$ dereceli modülünün demetidir. $M$'nin $a_i$ dereceli homojen üreteçleri, dereceleri koruyan örten bir $\bigoplus_i S(-a_i) \to M$ dönüşümü verir. $S$ halkası bir Noether halkasıdır, dolayısıyla çekirdeğinin $b_j$ dereceli sonlu sayıda homojen üreteci vardır. Bunların her biri, dereceleri $b_j - a_i$ olan formların bir vektörüdür. $M \mapsto \widetilde{M}$ funktörü tamdır.
:::

Demek ki projektif uzay üzerinde bir koherent demet, formların sonlu bir matrisidir.

::: example ex:qcoh-ideal-point (Bir noktanın ideali, bir kez daha)
$Z$, $\mathbb{P}^2_k$'nin $(1 : 0 : 0)$ noktası olsun. $x_1/x_0$ ve $x_2/x_0$ fonksiyonları onun $U_0$ üzerindeki idealini üretir ve bu, açılış sorusunun $(x, y)$ idealidir. $\mathcal{I}_Z$ demetinin $0$ dışında kesiti yoktur, çünkü $\mathcal{O}$'nun yalnızca sabit kesitleri vardır ve noktada sıfır olan bir sabit $0$'dır. Birinci burgu $\mathcal{I}_Z(1)$, $x_1$ ve $x_2$ ile üretilir. Demek ki $m_0 = 1$ yeter. Sunum şudur:
$$ \mathcal{O}(-2) \xrightarrow{\ \binom{x_2}{-x_1}\ } \mathcal{O}(-1)^2 \longrightarrow \mathcal{I}_Z \longrightarrow 0 . $$ {#eq:qcoh-koszul}
$U_0$ üzerinde bu, @eq:qcoh-opening-presentation dizisidir.
:::

$m_0$ sayısı $\mathcal{F}$'ye bağlıdır. $n \ge 1$, $A \ne 0$ ve $\mathbb{P}^n_A$ üzerinde $\mathcal{F} = \mathcal{O}(-e)$ için en küçük $m_0$, $e$'dir.

::: check chk:qcoh-serre
1. $\mathbb{P}^2_k$'deki $V(x_0x_2 - x_1^2)$ koniğinin ideal demeti, hangi $m$'ler için $m$'inci burgudan sonra global üreteçlidir?
2. $\mathcal{F}$, $\mathbb{P}^n_k$'nin bir kapalı noktasının $\kappa(x)$ gökdelen demeti olsun. Hangi burguları global üreteçlidir?
3. İki global üreteçli demetin bir tensör çarpımının global üreteçli olduğunu gösterin.
4. $\mathbb{P}^1_k$ üzerinde $\bigoplus_{d \ge 1}\mathcal{O}(-d)$'nin hiçbir global üreteçli burgusu olmadığını gösterin. Bu demet, global üreteçli burgusu olan koherent demetlerin bir birleşimi midir?
:::
