---
title: Alt direkt çarpımlar
source: content/A15-finite-group-theory/10-onan-scott/03-onan-subdirect.md
source_hash: "49eaf02b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_5 \times A_5$'in $\{(a, a) : a \in A_5\}$ köşegeni iki çarpan üzerine de örtendir, ama bütün çarpım değildir. Üçüncü biçimdeki bir $N_x$ nokta sabitleyeninde aynısı $k$ çarpanla olur. Önce herhangi iki grubun durumunu, sonra birçok basit grubun durumunu betimliyoruz.

::: definition def:onan-subdirect (Alt direkt çarpım, tam köşegen alt grup) {lean="none: Mathlib states Goursat's lemma without this name"}
$A_1 \times \dots \times A_k$'nin bir $D$ alt grubuna, her $D \to A_i$ izdüşümü örtense $A_1, \dots, A_k$'nin bir **alt direkt çarpım**ı (subdirect product) denir.

$T_1, \dots, T_k$, $T$'ye izomorf olsun. $T_1 \times \dots \times T_k$'nin bir **tam köşegen alt grup**u (full diagonal subgroup) şu biçimde bir alt gruptur:
$$
\{(\alpha_1(t), \alpha_2(t), \dots, \alpha_k(t)) : t \in T\}
$$ {#eq:onan-full-diagonal}
burada $\alpha_i \colon T \to T_i$ dönüşümleri izomorfizmadır.
:::

Bir tam köşegen alt grup $T$'ye izomorftur ve bir alt direkt çarpımdır. $T^k$ için bütün $(t, t, \dots, t)$'lerin alt grubu *standart* köşegendir.

## İki çarpan

::: lemma lem:onan-goursat (Goursat lemması) {lean="none: Mathlib has it as a theorem on the image in the product of the quotients, and the tie is not made yet"}
$D$, $A$ ile $B$'nin bir alt direkt çarpımı olsun. $A_0 = \{a \in A : (a, 1) \in D\}$ ve $B_0 = \{b \in B : (1, b) \in D\}$ olsun. O zaman $A_0 \trianglelefteq A$ ve $B_0 \trianglelefteq B$'dir ve şunu sağlayan bir $\theta \colon A/A_0 \to B/B_0$ izomorfizması vardır:
$$
D = \{(a, b) \in A \times B : \theta(aA_0) = bB_0\} .
$$ {#eq:onan-goursat}
Tersine, $A_0 \trianglelefteq A$, $B_0 \trianglelefteq B$ normal alt grupları ve bir $\theta \colon A/A_0 \to B/B_0$ izomorfizması için @eq:onan-goursat kümesi, $A$ ile $B$'nin bir alt direkt çarpımıdır.
:::

Bu, **Goursat lemması**dır (Goursat's lemma) ve @fig:onan-goursat bir örnek gösterir. İspat, “$(a, b)$, $D$'dedir” bağıntısını $A$'dan $B_0$'ın yan kümelerine bir dönüşüm olarak okur.

::: proof
$a \in A$ ve $a_0 \in A_0$ olsun. $(a, b) \in D$ olan bir $b \in B$ vardır ve $(a, b)(a_0, 1)(a, b)^{-1} = (aa_0a^{-1}, 1)$, $D$'dedir. Demek ki $aa_0a^{-1} \in A_0$'dır ve $A_0$, $A$'da normaldir. Aynı biçimde $B_0$, $B$'de normaldir.

$(a, b)$ ve $(a, b')$, $D$'de olsun. O zaman $(1, b^{-1}b') \in D$'dir, bu yüzden $bB_0 = b'B_0$ olur. Dolayısıyla $(a, b) \in D$ olan herhangi bir $b$ ile $f(a) = bB_0$, iyi tanımlı bir $f \colon A \to B/B_0$ dönüşümüdür. $D$ çarpma altında kapalı olduğundan bir homomorfizmadır ve $D$, $B$ üzerine örten olduğundan örtendir. $f(a) = B_0$ ancak ve ancak bir $b \in B_0$ için $(a, b) \in D$ ise geçerlidir. Bu $b$ için $(1, b) \in D$ olduğundan bu, $(a, 1) \in D$, yani $a \in A_0$ demektir. Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) gereğince $f$, bir $\theta \colon A/A_0 \to B/B_0$ izomorfizması verir. $(a, b) \in D$ ise $\theta(aA_0) = bB_0$'dır. $\theta(aA_0) = bB_0$ ise $(a, b') \in D$ olan bir $b'$ seçin. O zaman $b_0 \in B_0$ olmak üzere $b = b'b_0$ ve $(a, b) = (a, b')(1, b_0) \in D$ olur.

Karşıtı için: $\theta$ bir homomorfizma olduğundan @eq:onan-goursat kümesi bir alt gruptur. Her $\theta(aA_0)$ yan kümesi bir $b$ içerdiğinden $A$ üzerine, $\theta$ örten olduğundan $B$ üzerine örtendir.
:::

::: figure fig:onan-goursat {fig=a15-onan-goursat width=0.6}
$A$ ile $B$'nin bir $D$ alt direkt çarpımı, $A \times B$ karesinde bir nokta kümesi olarak. $A_0$'ın yan kümeleri yatay kenarı, $B_0$'ın yan kümeleri düşey kenarı böler. Boyalı hücreler $D$'dir. $\theta$, yan kümeler arasında birebir örten bir dönüşüm olduğundan her sütunda ve her satırda bir tane vardır.
:::

Demek ki $|D| = |A| \cdot |B_0|$'dır. Lemma, $A$ ve $B$'nin az sayıda normal alt grubu varken en güçlüdür. $A$ ve $B$ basit olsun. O zaman $A_0$, $1$ ya da $A$'dır. $A_0 = A$ ise $B_0 = B$ ve $D = A \times B$'dir. $A_0 = 1$ ise $B_0 = 1$'dir ve $D$, $A$'dan $B$'ye bir izomorfizmanın grafiğidir. @exr:onan-lean-goursat alıştırmasında bu durumun bir ispatını bilgisayar kontrol eder.

## Değişmeli olmayan birçok basit çarpan

$(\mathbb{Z}/2)^3$'te $\{(a, b, a + b)\}$ alt grubu üç basit grubun bir alt direkt çarpımıdır. Herhangi iki koordinat birbirinden bağımsızdır, yine de üçüncüsünü belirlerler. Değişmeli olmayan basit gruplar için bu olamaz: koordinatlar bloklara ayrılır. Bir blok içinde bir koordinat öbürlerinin hepsini belirler ve farklı bloklar arasında hiçbir bağıntı yoktur.

::: lemma lem:onan-scott (Scott lemması) {lean="none: not in Mathlib"}
$T_1, \dots, T_k$ sonlu ve değişmeli olmayan basit gruplar ve $D$ bunların bir alt direkt çarpımı olsun. O zaman $\{1, \dots, k\}$'nin, $\Delta_1, \dots, \Delta_r$ bloklarına ayrılan ve şunu sağlayan tam olarak bir bölüntüsü vardır:
$$
D = D_1 \times \dots \times D_r ,
$$ {#eq:onan-scott}
burada $D_j$, $\prod_{i \in \Delta_j} T_i$'nin bir tam köşegen alt grubudur.
:::

Plan şöyledir. $D$'nin iki izdüşümünün çekirdeği aynıysa iki koordinat birbirini belirler. Bu, blokları verir. Sonra her bloktan bir koordinat alır ve bu koordinatların bağımsız olduğunu gösteririz. Komütatörlerin, dolayısıyla “değişmeli değil” koşulunun işe karıştığı yer burasıdır.

::: proof
$K_i$, $p_i \colon D \to T_i$ izdüşümünün çekirdeği olsun. O zaman $D/K_i \cong T_i$ basittir, bu yüzden $K_i$, $D$'nin maksimal bir normal alt grubudur. $K_i = K_j$ ise $i$ ile $j$'yi aynı bloğa koyun. Bu durumda bir $\beta \colon T_i \to T_j$ izomorfizması için $p_j = \beta p_i$'dir.

*Farklı çekirdekler bağımsızdır.* Numaraları değiştirdikten sonra $K_1, \dots, K_r$ farklı olsun. $D \to T_1 \times \dots \times T_r$'nin örten olduğunu $r$ üzerinden tümevarımla gösterelim. $r = 1$ için bu varsayımdır. $r \ge 2$ ve $M = K_1 \cap \dots \cap K_{r-1}$ olsun. $p_r(M) = T_r$ olduğunu iddia ediyoruz. $p_r$ örten ve $M$, $D$'de normal olduğundan $p_r(M)$ grubu $T_r$'de normaldir. Demek ki $T_r$ ya da $1$'dir ve $1$'i dışlamalıyız.

$j < r$ için $K_jK_r$ çarpımı, $D$'nin, $K_r$ maksimal normal alt grubundan büyük olan bir normal alt grubudur, çünkü $K_j \ne K_r$'dir ve ikisi de maksimaldir. Demek ki $K_jK_r = D$ ve $p_r(K_j) = T_r$'dir. $y_1, \dots, y_{r-1} \in T_r$ olsun ve $p_r(x_j) = y_j$ olan $x_j \in K_j$'ler seçin. Şu yinelemeli komütatör
$$
[\dots[[x_1, x_2], x_3], \dots, x_{r-1}]
$$ {#eq:onan-iterated}
($r = 2$ ise bu $x_1$'dir) $j < r$ olan her $K_j$'dedir, çünkü $K_j$ normaldir ve terimlerden biri onun içindedir. Demek ki $M$'dedir ve $p_r(M)$, $y_1, \dots, y_{r-1}$'in yinelemeli komütatörünü içerir. $p_r(M) = 1$ ise bütün bu komütatörler aşikârdır. Ama $T_r$ basittir ve değişmeli değildir, bu yüzden merkezi $1$'dir. Bütün $y \in T_r$'ler için $[u, y] = 1$ ise $u = 1$'dir. Son terimden ilkine doğru geri giderek her $y_1 \in T_r$ için $y_1 = 1$ olduğunu buluruz. Bu yanlıştır. Demek ki $p_r(M) = T_r$'dir.

Şimdi $(t_1, \dots, t_r)$ verilsin. Tümevarımla $j < r$ için $p_j(d) = t_j$ olan bir $d \in D$ vardır. $p_r(m) = p_r(d)^{-1}t_r$ olan bir $m \in M$ seçin. O zaman $dm$'nin koordinatları $t_1, \dots, t_r$'dir.

*Çarpım.* $\Delta_1, \dots, \Delta_r$ bloklar ve $i_j$, $\Delta_j$'nin en küçük elemanı olsun. $i \in \Delta_j$ için $\alpha_i \colon T_{i_j} \to T_i$, $p_i = \alpha_ip_{i_j}$ olan izomorfizma olsun. Demek ki $d \in D$'nin $\Delta_j$ bloğundaki koordinatları, $t_j = p_{i_j}(d)$ olmak üzere $\alpha_i(t_j)$ elemanlarıdır. Birinci kısım gereğince $t_1, \dots, t_r$ serbestçe seçilebilir. Dolayısıyla $D$, $D_j = \{(\alpha_i(t))_{i \in \Delta_j} : t \in T_{i_j}\}$ gruplarının çarpımıdır.

*Teklik.* $D$, bir bölüntü için @eq:onan-scott biçimindeyse aynı bloktaki iki koordinatın çekirdeği aynıdır. Farklı bloklardaki iki koordinatın çekirdekleri farklıdır, çünkü biri $1$ iken öbürü $1$'den farklı olabilir. Demek ki bölüntü yukarıdakidir.
:::

Bunu bir biçimde daha söyleyebiliriz: $D$'nin $r$ bloğu varsa, bütün $T_i$'ler $T$'ye izomorf olduğunda $|D| = |T|^r$'dir. $r = 1$ için bir tam köşegen alt grup, $r = k$ için bütün çarpım elde ederiz.

::: lemma lem:onan-self-normalizing (Alt direkt çarpımlar kendilerini normaller) {lean="none: not in Mathlib"}
$D$, değişmeli olmayan $T_1, \dots, T_k$ basit gruplarının bir alt direkt çarpımı ve $N = T_1 \times \dots \times T_k$ olsun. O zaman $N_N(D) = D$'dir.
:::

::: proof
@lem:onan-scott gereğince bir bloğa bakmak yeter, bu yüzden $D$ bir tam köşegen alt grup olsun. $\alpha_i$ izomorfizmalarıyla her $T_i$'nin yerine $T$ koyabiliriz; böylece $D$, $T^k$'nin standart köşegeni olur. $(n_1, \dots, n_k)$, $D$'yi normallesin. O zaman her $t \in T$ için bütün $n_itn_i^{-1}$ elemanları eşittir. Demek ki $n_1^{-1}n_i$ her $t$ ile değişmelidir. $Z(T) = 1$ olduğundan bütün $i$'ler için $n_i = n_1$ elde ederiz ve eleman $D$'dedir.
:::

::: example ex:onan-twisted-diagonal (Otomorfizmalarla $A_5^3$'ün bir köşegeni)
$T = A_5$, $\tau = (1\ 2)$ ve $g = (1\ 2\ 3)$ olsun. Şu küme
$$
D = \{(t, \ \tau t \tau^{-1}, \ gtg^{-1}) : t \in A_5\}
$$ {#eq:onan-example-diagonal}
$A_5^3$'ün bir tam köşegen alt grubudur. $t = (1\ 2\ 3\ 4\ 5)$ için elemanı şudur:
$$
\big((1\ 2\ 3\ 4\ 5), \ (2\ 1\ 3\ 4\ 5), \ (2\ 3\ 1\ 4\ 5)\big) .
$$
Üçüncü otomorfizma bir iç otomorfizmadır, bu yüzden $A_5^3$'ün $(1, 1, g^{-1})$ elemanı $D$'yi eşlemeyle $\{(t, \tau t \tau^{-1}, t)\}$'ye götürür. İkincisi iç otomorfizma değildir: yukarıdaki ilk iki terim $A_5$'te eşlenik değildir (@prop:alt-class-split). Demek ki $A_5^3$'ün hiçbir elemanı $D$'yi eşlemeyle standart köşegene götürmez. Ama $A_5^3$'ün $(1, c_\tau^{-1}, c_g^{-1})$ otomorfizması bunu yapar.

$A_5^3$'ün kaç tam köşegen alt grubu vardır? $\alpha_1 = 1$ alabiliriz ve o zaman $\alpha_2, \alpha_3 \in \operatorname{Aut}(A_5)$ herhangi iki elemandır. Bu $120^2 = 14\,400$ alt grup verir. @lem:onan-self-normalizing gereğince her birinin $A_5^3$'te $|A_5^3 : D| = 3600$ eşleniği vardır. Demek ki dört sınıf vardır, $\operatorname{Out}(A_5)$'in her eleman çifti için bir tane.

$\{1, 3\}$, $\{2\}$ bölüntüsüyle başka alt direkt çarpımlar elde ederiz, örneğin mertebesi 3600 olan $\{(t, u, t) : t, u \in A_5\}$.
:::

::: check chk:onan-subdirect
1. $\mathbb{Z}/4$ ile $\mathbb{Z}/6$'nın bütün alt direkt çarpımlarını bulun. Kaç tane vardır?
2. $T$, değişmeli olmayan bir basit grup olsun. $T^5$'in $\{(t, u, t, u, u) : t, u \in T\}$ alt grubunun kaç bloğu vardır?
3. $A_5$ ile $A_6$'nın, $A_5 \times A_6$'dan başka bir alt direkt çarpımı var mıdır?
:::
