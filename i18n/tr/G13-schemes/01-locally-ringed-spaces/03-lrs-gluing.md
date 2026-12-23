---
title: "Demetleri yapıştırma"
source: content/G13-schemes/01-locally-ringed-spaces/03-lrs-gluing.md
source_hash: "bc98dbbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Morfizmalar yapışır

Bir $U \subseteq X$ açık kümesi için $\mathcal{F}|_U$ kısıtlaması, $U$ üzerindeki, aynı kesitlere sahip demettir: $W \subseteq U$ için $\mathcal{F}|_U(W) = \mathcal{F}(W)$'dir (@ex:shv-images).

::: lemma lem:lrs-glue-maps (Demet morfizmaları yapışır) {lean="none: the proof is long and is left to a later pass"}
$X = \bigcup_i U_i$ bir açık örtü, $\mathcal{F}$ ve $\mathcal{G}$, $X$ üzerinde demetler olsun. $\varphi_i : \mathcal{F}|_{U_i} \to \mathcal{G}|_{U_i}$, bütün $U_i \cap U_j$'ler üzerinde uyuşan morfizmalar olsun. O zaman bütün $i$'ler için $\varphi|_{U_i} = \varphi_i$ olan yalnız bir $\varphi : \mathcal{F} \to \mathcal{G}$ morfizması vardır. Bütün $\varphi_i$'ler izomorfizma ise $\varphi$ de öyledir.
:::

::: proof
$s \in \mathcal{F}(W)$ olsun. $\varphi_i(s|_{W \cap U_i})$ kesitleri ortak kısımlarda uyuşur. Demek ki bunların hepsine kısıtlanan yalnız bir $\varphi_W(s) \in \mathcal{G}(W)$ kesiti vardır ve başka hiçbir seçim mümkün değildir. Bir örtüye kısıtlamaları eşit olan kesitler eşittir, dolayısıyla $\varphi_W$ dönüşümleri kısıtlamalarla değişmelidir ve gruplar ve halkalar için homomorfizmadır. $\varphi_i$'ler izomorfizma ise tersleri $\varphi$'nin bir tersine yapışır.
:::

## Yapıştırma verisi

$X = \bigcup_{i \in I} U_i$ bir açık örtü olsun. $U_{ij} = U_i \cap U_j$ ve $U_{ijl} = U_i \cap U_j \cap U_l$ yazarız.

::: definition def:lrs-gluing-data (Demetler için yapıştırma verisi) {lean="none: the definition is left to a later pass, with the results that use it"}
$(U_i)$ örtüsü üzerinde **demetler için yapıştırma verisi** (gluing data for sheaves), her $i$ için $U_i$ üzerinde bir $\mathcal{F}_i$ demeti ve her $(i, j)$ ikilisi için bir $\varphi_{ij} : \mathcal{F}_i|_{U_{ij}} \to \mathcal{F}_j|_{U_{ij}}$ izomorfizmasıdır; bunlar, indislerin bazıları eşit olduğunda da, bütün $i, j, l \in I$ için şunu sağlar:
$$ \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \quad \text{şu küme üzerinde: } U_{ijl} $$ {#eq:lrs-cocycle}
Bu, *koçevrim koşuludur* (@fig:lrs-cocycle).
:::

$i = j = l$ için koşul $\varphi_{ii} = \varphi_{ii} \circ \varphi_{ii}$ olur. $\varphi_{ii}$ bir izomorfizma olduğundan birim dönüşümdür. O zaman $l = i$ için koşul $\varphi_{ji} = \varphi_{ij}^{-1}$ olduğunu söyler. Demek ki iki kümeyle bir örtü için veri, hiçbir koşul olmadan, tek bir $\varphi_{12}$ izomorfizmasıdır. Koşul, $U_{ijl}$'nin boş olduğu yerde sağlanır.

::: figure fig:lrs-cocycle {fig=g13-lrs-cocycle width=0.95}
Koçevrim koşulu. Solda: üçlü ortak kısmı $U_{123}$ olan üç açık küme. Sağda: $U_{123}$ üzerinde, $\mathcal{F}_1$'den $\mathcal{F}_3$'e $\mathcal{F}_2$ üzerinden giden yol, doğrudan yolla aynı sonucu vermelidir.
:::

::: theorem thm:lrs-glue-sheaves (Demetlerin yapıştırılması) {lean="none: the statement uses the gluing of sheaves, which this library has not stated yet"}
$(\mathcal{F}_i, \varphi_{ij})$, $X = \bigcup_i U_i$ örtüsü üzerinde küme, değişmeli grup ya da halka demetleri için yapıştırma verisi olsun.

1. $X$ üzerinde bir $\mathcal{F}$ demeti ve bütün $i, j$ için $U_{ij}$ üzerinde $\psi_j = \varphi_{ij} \circ \psi_i$ olan $\psi_i : \mathcal{F}|_{U_i} \to \mathcal{F}_i$ izomorfizmaları vardır.
2. $(\mathcal{F}', \psi_i')$ böyle başka bir ikili ise, bütün $i$'ler için $U_i$ üzerinde $\psi_i' \circ \theta = \psi_i$ olan yalnız bir $\theta : \mathcal{F} \to \mathcal{F}'$ izomorfizması vardır.
:::

::: proof
*Kuruluş.* Bir $W$ açık kümesi için şunu tanımlayalım:
$$ \mathcal{F}(W) = \Bigl\{ (s_i) \in \prod_i \mathcal{F}_i(W \cap U_i) : \varphi_{ij}(s_i|_{W \cap U_{ij}}) = s_j|_{W \cap U_{ij}} \text{ şu indislerin hepsi için: } i, j \Bigr\} , $$ {#eq:lrs-glued}
burada kısıtlama her bileşende yapılır. Gruplar ya da halkalar için bu, çarpımın bir alt grubu ya da bir alt halkasıdır.

*Bir demettir.* $W = \bigcup_a W_a$ olsun ve $s^a = (s^a_i)_i \in \mathcal{F}(W_a)$, bütün $W_a \cap W_b$'ler üzerinde uyuşsun. Sabit tutulan bir $i$ için, $\mathcal{F}_i$ bir demet olduğundan, bütün $s^a_i$'lere kısıtlanan yalnız bir $s_i \in \mathcal{F}_i(W \cap U_i)$ vardır. $W \cap U_{ij}$ üzerindeki $\varphi_{ij}(s_i)$ ve $s_j$ kesitlerinin $W_a \cap U_{ij}$ kümelerine kısıtlamaları aynıdır, dolayısıyla eşittirler. Bu yüzden $(s_i)$, $\mathcal{F}(W)$'dedir ve kısıtlamaları $s^a$ olan biricik elemandır.

*$\psi_i$ izomorfizmaları.* $i$'yi sabit tutalım, $W \subseteq U_i$ olsun ve $\psi_i$, $(s_j)_j$'yi $s_i$'ye göndersin. Birebirdir, çünkü $W \cap U_j = W \cap U_{ij}$'dir ve bu yüzden her $j$ için $s_j = \varphi_{ij}(s_i|_{W \cap U_j})$'dir. Örten olduğunu görmek için $t \in \mathcal{F}_i(W)$ alın ve her $j$ için $s_j = \varphi_{ij}(t|_{W \cap U_j})$ tanımlayın. O zaman $\varphi_{ii}$ birim dönüşüm olduğundan $s_i = t$'dir. $U_{ijl}$'nin içinde olan $W \cap U_{jl}$ üzerinde @eq:lrs-cocycle gereğince şunu elde ederiz:
$$ \varphi_{jl}(s_j) = \varphi_{jl}(\varphi_{ij}(t)) = \varphi_{il}(t) = s_l . $$
Demek ki $(s_j)$, $\mathcal{F}(W)$'dedir ve $\psi_i$ bir izomorfizmadır. $\psi_j = \varphi_{ij} \circ \psi_i$ eşitliği, @eq:lrs-glued içindeki koşuldur.

*Biriciklik.* $U_i$ üzerinde $\theta$ morfizması $\theta_i = (\psi_i')^{-1} \circ \psi_i$ olmalıdır. $U_{ij}$ üzerinde $\theta_j = (\varphi_{ij} \circ \psi_i')^{-1} \circ (\varphi_{ij} \circ \psi_i) = \theta_i$'dir. @lem:lrs-glue-maps gereğince $\theta_i$'ler yalnız bir $\theta$'ya yapışır ve bu bir izomorfizmadır.
:::

Koçevrim koşulu olmadan @eq:lrs-glued içindeki küme yine bir demettir, ama $\psi_i$ dönüşümleri örten olmayabilir. En küçük durum için $X$ bir nokta, $U_1 = U_2 = U_3 = X$ ve $\mathcal{F}_i = \mathbb{Z}$ olsun; $\varphi_{12} = \varphi_{23} = 1$ ve $\varphi_{13} = -1$ alın. Bir ailede $s_1 = s_2 = s_3$ ve $s_3 = -s_1$'dir, dolayısıyla geriye yalnızca $0$ kalır.

## Bir çember üzerinde iki demet

::: example ex:lrs-twisted (Sabit demet ve onun burulmuş biçimi)
Bir $X$ çemberini iki $U_1$ ve $U_2$ açık yayıyla örtün. Kesişimlerinin $P$ ve $Q$ olmak üzere iki bileşeni vardır. Her yay üzerinde $\underline{\mathbb{Z}}$ sabit demetini alın. $P \cup Q$ üzerindeki bir $\varphi_{12}$ izomorfizması, $P$ üzerinde bir işaret ve $Q$ üzerinde bir işarettir, çünkü $P$ ve $Q$ bağlantılıdır ve $\mathbb{Z}$ grubunun otomorfizmaları $1$ ve $-1$'dir. İki durum @fig:lrs-twisted içindedir.

1. $+1$ ve $+1$ işaretleri çember üzerindeki $\underline{\mathbb{Z}}$ sabit demetini verir. Bir global kesit, $n = m$ olan bir $(m, n)$ tam sayı ikilisidir; $m$, $U_1$ üzerinde, $n$ ise $U_2$ üzerindedir. Demek ki $\Gamma(X, \underline{\mathbb{Z}}) \cong \mathbb{Z}$'dir.
2. $P$ üzerindeki $+1$ ve $Q$ üzerindeki $-1$ işaretleri bir $\mathcal{T}$ demeti verir. Bir global kesit, $P$'den $n = m$, $Q$'dan $n = -m$ olan bir $(m, n)$ ikilisidir. Demek ki $2m = 0$'dır ve $\mathcal{T}$'nin biricik global kesiti $0$'dır.

İki demet $U_1$ üzerinde ve $U_2$ üzerinde izomorftur ve bütün sapları $\mathbb{Z}$'dir. Ama izomorf değildirler, çünkü global kesitleri farklıdır. Bu @thm:shv-stalks-iso ile çelişmez: hiçbir $\underline{\mathbb{Z}} \to \mathcal{T}$ morfizması bütün saplar üzerinde birebir örten değildir.
:::

::: figure fig:lrs-twisted {fig=g13-lrs-twisted width=0.95}
Bir çember üzerindeki iki demetin $-1$, $0$ ve $1$ yaprakları. Solda: $\underline{\mathbb{Z}}$'de her yaprak bir turdan sonra kapanır ve bir global kesittir. Sağda: $\mathcal{T}$'de $1$ yaprağı $-1$ yaprağına devam eder ve ikisi iki turdan sonra kapanır. Yalnızca $0$ yaprağı bir global kesittir. Yeşil eğri $0$ yaprağıyla hiç kesişmez. Kesişme görüntüleri, onu düzlemde çizmekten gelir.
:::

## Bir kesitin desteği

::: definition def:lrs-support (Bir kesitin desteği) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{F}$ bir değişmeli grup demeti ve $s \in \mathcal{F}(U)$ olsun. Bir $s$ için **kesitin desteği** (support of a section), $\operatorname{supp} s = \{ x \in U : s_x \ne 0 \}$ kümesidir.
:::

::: proposition prop:lrs-support (Destek kapalıdır) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti ve $s \in \mathcal{F}(U)$ olsun. O zaman $\operatorname{supp} s$, $U$'da kapalıdır ve $U \setminus \operatorname{supp} s$, $U$'nun, üzerinde $s$'nin $0$ olduğu en büyük açık alt kümesidir. Özel olarak $s = 0$ olması, ancak ve ancak $\operatorname{supp} s = \varnothing$ ise doğrudur.
:::

::: proof
$s_x = 0$ ise, filizin tanımı gereğince $x \in W \subseteq U$ olan bir $W$ açık kümesi için $s|_W = 0$'dır. O zaman bütün $y \in W$'ler için $s_y = 0$'dır, dolayısıyla $U \setminus \operatorname{supp} s$ açıktır. $s$'nin onun üzerindeki bütün filizleri $0$'dır, dolayısıyla @prop:shv-germs-equal gereğince $s$ orada $0$'dır. $s$ bir $V \subseteq U$ açık kümesi üzerinde $0$ ise $V$'nin noktalarındaki filizleri $0$'dır, dolayısıyla $V$ destekle kesişmez.
:::

Destek, bir fonksiyonun değerlerinin sıfırdan farklı olduğu küme değildir. $\mathbb{R}$ üzerindeki $x$ fonksiyonu orijinde $0$'dır, ama orijin çevresindeki hiçbir aralık üzerinde $0$ değildir. Demek ki $\operatorname{supp} x = \mathbb{R}$'dir.

::: check chk:lrs-gluing
1. Çemberi, herhangi ikisi tek bir yayda kesişen ve hiçbir noktası üçünde birden olmayan üç yayla örtün. @eq:lrs-cocycle, üç farklı indis için kaç koşul verir? Üç işaretin bir seçimi ne zaman $\underline{\mathbb{Z}}$'ye izomorf bir demet verir?
2. @ex:lrs-twisted örneğinde $\mathbb{Z}$'nin yerine $1 + 1 \ne 0$ olan bir $k$ cismi koyun. Burulmuş demetin global kesitleri nelerdir?
3. $\mathcal{F}$, $\mathbb{R}$'nin $0$ noktasındaki, değeri $\mathbb{Z}$ olan gökdelen demeti olsun ve $s \in \mathcal{F}(\mathbb{R})$, $1$ olsun. $\operatorname{supp} s$ nedir?
:::
