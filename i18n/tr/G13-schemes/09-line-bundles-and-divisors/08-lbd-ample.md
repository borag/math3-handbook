---
title: "Bol doğru demetleri"
source: content/G13-schemes/09-line-bundles-and-divisors/08-lbd-ample.md
source_hash: "ec7a4c5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kuvvetten sonra yeterince kesit

$\mathcal{O}(1)$'in kesitleri $\mathbb{P}^n$'nin noktalarını ayırır ve her koherent demetin bir burgudan sonra yeterince kesiti vardır (@thm:qcoh-serre). Bu iki özelliğin her biri, herhangi bir $\mathcal{L}$ için bir tanım olabilir. Bu kısmın ana teoremi, $\mathcal{L}$'nin bir kuvveti farkıyla, bunların uyuştuğunu söyler.

::: definition def:lbd-ample (Çok bol ve bol) {lean="none: Mathlib has no ample sheaves"}
1. $X$, bir $A$ halkası üzerinde bir şema olsun. Bir $N \geq 0$ ve $A$ üzerinde, $\mathcal{L} \cong i^\ast\mathcal{O}(1)$ olan bir $i : X \to \mathbb{P}^N_A$ daldırması varsa $X$ üzerindeki $\mathcal{L}$ tersinir demeti, $A$'ya göre bir **çok bol tersinir demet**tir (very ample invertible sheaf).
2. $X$ bir Noether şeması olsun. $X$ üzerindeki her $\mathcal{F}$ koherent demeti için öyle bir $n_0$ varsa ki bütün $n \geq n_0$ için $\mathcal{F} \otimes \mathcal{L}^n$ global üreteçli olsun, $X$ üzerindeki $\mathcal{L}$ tersinir demeti bir **bol tersinir demet**tir (ample invertible sheaf).
:::

Bunlar Hartshorne'un tanımlarıdır. Grothendieck daldırmanın, bir $\mathcal{E}$ kuazi koherent demetinin $\mathbb{P}(\mathcal{E})$ projektif lif demetine gitmesine izin verir. Kuazi kompakt ve ayrılmış bir $X$ için, $s \in \Gamma(X, \mathcal{L}^n)$, $n \geq 1$ olan $X_s$'lerden afin olanlar $X$'i örtüyorsa $\mathcal{L}$'ye bol der [@grothendieck1961a]. Stacks Project de, kuazi kompakt $X$ için, bu ikincisini yapar. Bir Noether şeması üzerinde “bol”un bu biçimi bizimkine denktir ve aşağıdaki ispatın 1. adımı bunun yarısıdır.

“Çok bol” $A$'ya bağlıdır, “bol” ise bağlı değildir. Afin bir Noether şeması üzerindeki $\mathcal{O}$ demetini alın: orada her koherent demet global üreteçlidir, dolayısıyla $\mathcal{O}$ boldur. Aynısı böyle bir şemanın bir $W$ açık alt şeması üzerinde, örneğin orijini çıkarılmış düzlem üzerinde de geçerlidir. $W$ üzerindeki bir koherent demet, @prop:qcoh-extend-coherent gereğince bir koherent demete genişler ve onun kesitleri kısıtlanır.

::: lemma lem:lbd-ample-rules (Kuvvetler ve kapalı alt şemalar) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
$X$ bir Noether şeması ve $\mathcal{L}$, $X$ üzerinde tersinir olsun.

1. $m \geq 1$ için $\mathcal{L}$ demeti, ancak ve ancak $\mathcal{L}^m$ bol ise boldur.
2. $\mathcal{L}$ bol ve $j : Z \to X$ bir kapalı alt şema ise $j^\ast\mathcal{L}$ boldur.
:::

::: proof
1. $\mathcal{L}$ bol ise tanım gereğince $\mathcal{L}^m$ de öyledir. $\mathcal{L}^m$ bol ve $\mathcal{F}$ koherent olsun. $\mathcal{L}^m$ için tanımı, $0 \leq r < m$ olan $m$ tane $\mathcal{F} \otimes \mathcal{L}^r$ demetine uygulayın ve $m$ sınırın en büyüğünü alın. Her $n$, $qm + r$'dir.
2. $\mathcal{G}$, $Z$ üzerinde koherent olsun. O zaman $j_\ast\mathcal{G}$ koherenttir. $j_\ast\mathcal{G} \otimes \mathcal{L}^n$ global üreteçli ise $\mathcal{G} \otimes (j^\ast\mathcal{L})^n$ geri çekmesi de öyledir, çünkü $j^\ast j_\ast\mathcal{G} = \mathcal{G}$'dir.
:::

::: theorem thm:lbd-ample (Bol, bir kuvvetin çok bol olması demektir) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
$A$ bir Noether halkası, $X$, $A$ üzerinde sonlu tipli bir şema ve $\mathcal{L}$, $X$ üzerinde tersinir olsun. O zaman $\mathcal{L}$, ancak ve ancak bir $m \geq 1$ için $\mathcal{L}^m$, $A$'ya göre çok bol ise boldur.
:::

::: proof
$X$ bir Noether şemasıdır (@prop:mph-finite-type-permanence).

*$\mathcal{L}^m$ çok bol ise.* Lemma gereğince $m = 1$ alabiliriz. Demek ki $P = \mathbb{P}^N_A$'nın bir $W$ açık alt şemasına giden bir $i : X \to W$ kapalı daldırması için $\mathcal{L} = i^\ast\mathcal{O}(1)$'dir. $\mathcal{F}$, $X$ üzerinde koherent olsun. $i_\ast\mathcal{F}$ demeti $W$ üzerinde koherenttir. @prop:qcoh-extend-coherent gereğince $P$ üzerinde, $\mathcal{G}|_W \cong i_\ast\mathcal{F}$ olan bir $\mathcal{G}$ koherent demeti vardır. $P$'nin kendisi için @thm:qcoh-serre gereğince $\mathcal{G}(n)$ demeti bütün büyük $n$'ler için global üreteçlidir. O zaman $X$'e geri çekmesi de öyledir ve bu, $i^\ast i_\ast\mathcal{F} \otimes \mathcal{L}^n = \mathcal{F} \otimes \mathcal{L}^n$'dir.

*$\mathcal{L}$ bol ise. 1\. adım: her $x \in X$ için öyle bir $n \geq 1$ ve bir $s \in \Gamma(X, \mathcal{L}^n)$ vardır ki $X_s$ afindir ve $x$'i içerir.* $U$, $x$'in, üzerinde $\mathcal{L}$'nin bir $e$ tabanı olan bir afin açık komşuluğu olsun. $\mathcal{I}$, noktaları $X \setminus U$ olan bir kapalı alt şemanın ideal demeti olsun. Koherenttir. Demek ki bir $n \geq 1$ için $\mathcal{I} \otimes \mathcal{L}^n$ global üreteçlidir. $x$'teki sapı $\mathcal{L}^n_x$'tir, dolayısıyla $\mathcal{L}^n_x$'i üreten bir $s$ global kesiti vardır. $\mathcal{L}^n$'nin bir kesiti olarak $x \in X_s$'yi sağlar. Bir $y \notin U$ noktasında $\mathcal{I}_y \subseteq \mathfrak{m}_y$'dir, dolayısıyla $s$, $\mathcal{L}^n_y$'yi üretmez. Bu yüzden $X_s \subseteq U$'dur. $s|_U = ae^n$ ile $X_s = D(a)$'yı, yani bir afin kümeyi elde ederiz.

*2\. adım: bir daldırma.* $X$ uzayı kuazi kompakttır. Demek ki böyle sonlu sayıda $X_{s_1}, \dots, X_{s_r}$ kümesi onu örter. $s_i$'lerin yerine kuvvetlerini koyun; bu, $X_{s_i}$ kümelerini değiştirmez. O zaman bütün $s_i$'ler aynı $\mathcal{L}^n$'nin kesitleridir. $B_i = \Gamma(X_{s_i}, \mathcal{O}_X)$ halkası $A$ üzerinde sonlu sayıda $b_{ij}$ elemanıyla üretilir. @lem:qcoh-extend gereğince öyle bir $e \geq 1$ vardır ki her $b_{ij}s_i^e$, bir $t_{ij} \in \Gamma(X, \mathcal{L}^{ne})$ kesitinin kısıtlamasıdır; bütün $i$ ve $j$'ler için ortak tek bir $e$ yeter, çünkü daha büyük bir $e$ de işler. $s_i^e$ kesitleri $\mathcal{L}^{ne}$'yi üretir, dolayısıyla $s_i^e$'ler ve $t_{ij}$'ler birlikte bir $\varphi : X \to \mathbb{P}^N_A$ morfizması verir (@thm:lbd-maps). $V_i \subseteq \mathbb{P}^N_A$, $s_i^e$'ye ait olan koordinatın standart afin kümesi olsun. O zaman $\varphi^{-1}(V_i) = X_{s_i}$'dir. $\mathcal{O}(V_i) \to B_i$ halka homomorfizmasının değerleri arasında $t_{ij}/s_i^e = b_{ij}$'ler vardır, dolayısıyla örtendir. Bu nedenle her $i$ için $X_{s_i} \to V_i$ bir kapalı daldırmadır ve $\varphi$, $V_1 \cup \dots \cup V_r$ açık kümesine bir kapalı daldırmadır. Demek ki $\varphi$, $\varphi^\ast\mathcal{O}(1) \cong \mathcal{L}^{ne}$ olan bir daldırmadır.
:::

2\. adımda görüntü, $\mathbb{P}^N_A$'nın $V_i$'ler dışındaki bir kısmını kaçırabilir. Demek ki genelde daldırma kapalı değildir. $X$, $A$ üzerinde has ise ve bir bol demeti varsa $X$ kuazi projektif ve hastır. Demek ki $A$ üzerinde projektiftir (@prop:prj-quasi-proper).

## Hangi doğru demetleri boldur

::: example ex:lbd-ample-pn (Projektif uzay ve kuadrik)
$k$ bir cisim ve $n \geq 1$ olsun. $\mathbb{P}^n_k$ üzerindeki $\mathcal{O}(d)$ demeti, ancak ve ancak $d > 0$ ise boldur. $d > 0$ için bu, $\mathcal{O}(1)$ çok bol olduğundan, teorem ve lemmadır. $d \leq 0$ için $m \geq 0$ olan hiçbir $\mathcal{O}(-1) \otimes \mathcal{O}(d)^m$ demeti global üreteçli değildir.

$\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ üzerinde, $p$ ve $q$ izdüşümleriyle, $\mathcal{O}(a, b) = p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$ olsun. $\mathcal{O}(1, 1)$ demeti, $\mathcal{O}(1)$'in Segre gömmesi altındaki geri çekmesidir (@prop:prj-segre). Demek ki çok boldur. $\mathcal{O}(1, 0) = p^\ast\mathcal{O}(1)$ demeti global üreteçlidir ve $p$ morfizmasını verir. Bol değildir: $p$'nin bir rasyonel nokta üzerindeki $\{x\} \times \mathbb{P}^1_k$ lifine kısıtlaması $\mathcal{O}$'dur ve bu, $\mathbb{P}^1_k$ üzerinde bol değildir. @exr:lbd-ample-quadric alıştırmasında, @fig:lbd-ample içindeki gibi, bütün bol $\mathcal{O}(a, b)$'leri bulursunuz.
:::

::: figure fig:lbd-ample {fig=g13-lbd-ample width=0.8}
$\mathbb{P}^1 \times \mathbb{P}^1$ üzerindeki $\mathcal{O}(a, b)$ demetleri, bir kafesin $(a, b)$ noktaları olarak. Bol olanlar için $a, b > 0$'dır ve bunlar açık çeyrek düzlemi oluşturur. Global üreteçli olan ötekiler onun sınırındadır. Geri kalanlar global üreteçli değildir. İşaretlenmiş üç demet örneğinkilerdir; $\mathcal{O}(1, 0)$, $p$ izdüşümünü, $\mathcal{O}(0, 1)$ ise $q$'yu verir.
:::

::: example ex:lbd-ample-elliptic (Bol, ama çok bol değil)
$k$, $\operatorname{char} k \neq 2$ olan bir cisim ve $E \subset \mathbb{P}^2_k$, $Q = (0 : 1 : 0)$ noktasıyla $y^2z = x^3 - xz^2$ kübiği olsun. $x^3 - x$ polinomunun çok katlı çarpanı yoktur. Demek ki $E$'nin $z \neq 0$ parçası normal bir tamlık şemasıdır (@exr:mph-normal-double-cover). $Q$'nun yakınında $y = 1$ koyun. O zaman $z(1 + xz) = x^3$'tür, dolayısıyla $x$, $Q$'daki maksimal ideali üretir ve $v_Q(z) = 3$'tür. Bu yüzden $E$ normal bir tamlık şemasıdır. $z = 0$ doğrusu $E$ ile yalnızca $Q$'da kesişir. Demek ki $\mathcal{O}(1)|_E \cong \mathcal{O}_E(3Q)$'dur ve $\mathcal{O}_E(Q)$ boldur.

Global üreteçli değildir. Bir kesit, $Q$ dışında regüler olan ve $v_Q(g) \geq -1$ olan bir $g$ fonksiyonudur. Demek ki $a$ ve $b$ polinomlarıyla $g = a(x) + b(x)y$'dir; burada $x$ ve $y$ artık $z = 1$ için koordinatlardır. $Q$'daki mertebeleri $-2$ ve $-3$'tür. $a(x)$ ve $b(x)y$'nin mertebeleri sırasıyla çift sayı ve tek sayıdır, dolayısıyla birbirlerini götürmezler. $-1$ mertebesi ortaya çıkmaz. Bu yüzden $g$ sabittir ve $Q$, $\mathcal{O}_E(Q)$'nun bir taban noktasıdır. Özel olarak $\mathcal{O}_E(Q)$ çok bol değildir.
:::

::: check chk:lbd-ample
1. $X$ bir cisim üzerinde sonlu tipli bir şema olsun. $X$ afin ise $\mathcal{O}_X$'in bol olduğunu gösterin. O zaman $\mathcal{O}_X$, $k$'ye göre çok bol mudur?
2. Bir Noether şeması üzerinde $\mathcal{L}$ bol ve $\mathcal{M}$ tersinir olsun. $\mathcal{L}^n \otimes \mathcal{M}$'nin bütün büyük $n$'ler için global üreteçli olduğunu gösterin ve $\mathcal{M}$'nin iki global üreteçli tersinir demetin bir oranı olduğu sonucunu çıkarın.
3. Teoremin ispatında, $X$'in $A$ üzerinde sonlu tipli olduğu nerede kullanılır?
4. $\mathbb{P}^0_k$ üzerinde $\mathcal{O}(d)$ hangi $d$'ler için boldur?
:::
