---
title: Eski demetlerden yeni demetler
source: content/G4-manifolds/06-vector-bundles/04-vbd-constructions.md
source_hash: "bd7c1f0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal cebir, eski vektör uzaylarından yeni vektör uzayları kurar: toplamlar, dualler, tensör çarpımları ve doğrusal dönüşümler uzayları. Bu işlemlerin her biri demetlerde de lif lif çalışır. Tarif hep aynıdır. İşlemi her life ve geçiş fonksiyonlarına uygularız, pürüzsüz yapıyı da @thm:vbd-cocycle verir.

## Altdemetler

Bir resimle başlayalım. $S^2$ üzerinde $S^2 \times \mathbb{R}^3$ aşikâr demetinin her $p$ noktasındaki lifi $\mathbb{R}^3$'tür. $T_pS^2 = p^\perp$ teğet düzlemi bu lifin içinde bir düzlemdir, $\mathbb{R}p$ normal doğrusu da onun içinde bir doğrudur. Bu iki alt uzay ailesi de $p$ ile birlikte pürüzsüz biçimde değişir.

Rankı $k$ olan bir $E \to M$ vektör demetinin altdemeti, her $D_p = D \cap E_p$ kümesi $m$ boyutlu bir doğrusal alt uzay olan bir $D \subseteq E$ alt kümesidir. Ayrıca $M$'nin her noktasının, $U$ üzerinde her $p \in U$ için $D_p$'nin tabanı olan $s_1, \dots, s_m$ pürüzsüz kesitlerini taşıyan bir $U$ komşuluğu olmasını isteriz. Bir altdemet kendi başına rankı $m$ olan bir vektör demetidir. Bunu görmek için $s_1(p_0), \dots, s_m(p_0)$ listesini, $E$'nin bir yerel çatısından alınan sabit vektörlerle $E_{p_0}$'nin bir tabanına tamamlayın. Genişletilmiş aile $p_0$ yakınında taban olarak kalır, çünkü $p_0$'da sıfır olmayan bir determinant yakınında da sıfır olmaz. @thm:vbd-frame-trivial ile bu aile, $D$'yi $U \times (\mathbb{R}^m \times \{0\})$ kümesine gönderen bir yerel aşikârlaştırma verir. O hâlde $TS^2$, $S^2 \times \mathbb{R}^3$'ün bir altdemetidir, $\{ (p, cp) \}$ doğru demeti de öyledir.

Örnekte $T_pS^2$'nin tümleyeni, $\mathbb{R}^3$ içindeki ortogonal tümleyenidir. Her vektör demetinin, bunu mümkün kılan iç çarpımları vardır. $E$ üzerinde bir demet metriği, her $E_p$ lifinde bir iç çarpımdır ve bütün pürüzsüz $s$ ve $t$ kesitleri için $\langle s, t \rangle$ pürüzsüz bir fonksiyondur. Bir tane kurmak için $(U_\alpha)$ örtüsü üzerinde $\Phi_\alpha$ yerel aşikârlaştırmalarını ve $\operatorname{supp}\psi_\alpha \subseteq U_\alpha$ olan bir $(\psi_\alpha)$ pürüzsüz birimin ayrışımını alın (@thm:pou-partition-exists). Şunu tanımlayın:
$$ \langle v, w \rangle = \sum_\alpha \psi_\alpha(p) \, \mathrm{pr}_2\Phi_\alpha(v) \cdot \mathrm{pr}_2\Phi_\alpha(w) , \qquad v, w \in E_p , $$ {#eq:vbd-bundle-metric}
Burada nokta, $\mathbb{R}^k$'nin iç çarpımıdır. Her terim negatif olmayan simetrik bir çift doğrusal formdur ve en az bir terim pozitif tanımlıdır, bu yüzden toplam bir iç çarpımdır. $D$ bir altdemetse, yukarıdaki gibi $p_0$ yakınında ilk $m$ kesiti $D$'yi geren bir yerel çatı seçin ve ona Gram-Schmidt yöntemini uygulayın. Sonuç, son $k - m$ kesiti $D^\perp$ ortogonal tümleyenini geren bir yerel çatıdır. Yani $D^\perp$ bir altdemettir ve bir sonraki tanımın anlamında $E \cong D \oplus D^\perp$ olur.

## Whitney toplamları

::: definition def:vbd-whitney-sum (Whitney toplamı)
$E$ ve $F$, $M$ üzerinde rankları $k$ ve $l$ olan vektör demetleri olsun. Bunların **Whitney toplamı** (Whitney sum) $E \oplus F$, $p$ noktasındaki lifi $E_p \oplus F_p$ olan demettir. $E$ ile $F$'nin aynı örtüdeki geçiş fonksiyonları $g_{\alpha\beta}$ ve $h_{\alpha\beta}$ ise, $E \oplus F$, rankı $k + l$ olan ve geçiş fonksiyonları şunlar olan demettir:
$$ \begin{pmatrix} g_{\alpha\beta} & 0 \\ 0 & h_{\alpha\beta} \end{pmatrix} . $$ {#eq:vbd-sum-transition}
:::

Blok matrisler @eq:vbd-cocycle koşulunu sağlar, çünkü her blok sağlar. Bu yüzden @thm:vbd-cocycle uygulanır. İki demet için her zaman tek bir örtü kullanabiliriz: iki örtünün $U_\alpha \cap V_\beta$ kesişimlerini alın. $\Phi_\alpha \oplus \Psi_\alpha$ aşikârlaştırmaları $E_p \oplus F_p$ ile $\mathbb{R}^k \times \mathbb{R}^l$ uzayını özdeşleştirir ve geçiş fonksiyonları @eq:vbd-sum-transition olur. Ad, küre demetlerinin incelenmesini 1935'te başlatan Whitney'i anımsatır.

::: example ex:vbd-sum-tangent-normal (Teğet artı normal)
$\nu$, $S^2 \times \mathbb{R}^3$'ün $\{ (p, cp) : p \in S^2, c \in \mathbb{R} \}$ doğru altdemeti olsun. Her $\mathbb{R}^3$ lifi, $T_pS^2 \oplus \mathbb{R}p$ ortogonal toplamıdır. Yani $S^2 \times \mathbb{R}^3$, $TS^2$ ile $\nu$'nün Whitney toplamıdır. $\nu$ doğru demeti aşikârdır, $p \mapsto (p, p)$ onun bir global çatısıdır.
:::

Şaşırtıcı olan şu sonuçtur. Aşikâr olmayan bir demete aşikâr bir demet eklediğimizde demet aşikâr olabilir.

::: proposition prop:vbd-ts2-sum (S^2'nin teğet demeti artı bir doğru)
Şu dönüşüm
$$ TS^2 \oplus \varepsilon^1 \to S^2 \times \mathbb{R}^3 , \qquad (p, v, c) \mapsto (p, \, v + cp) $$ {#eq:vbd-ts2-sum}
bir vektör demeti izomorfizmasıdır. Yani $TS^2 \oplus \varepsilon^1$ aşikârdır ama $TS^2$ aşikâr değildir.
:::

::: proof
Dönüşüm pürüzsüzdür ve her lifte doğrusaldır. $p$ üzerindeki lifte $T_pS^2 \oplus \mathbb{R}$ uzayını $\mathbb{R}^3$'e gönderir. Birebirdir: $v \perp p$ olmak üzere $v + cp = 0$ ise $c = \langle v + cp, p \rangle = 0$ ve $v = 0$ olur. İki uzayın da boyutu $3$'tür, bu yüzden dönüşüm bir izomorfizmadır ve ispatı @lem:vbd-fibrewise-iso tamamlar. İkinci iddia @thm:vbd-ts2-nontrivial teoremidir.
:::

@fig:vbd-whitney-sum izomorfizmayı birkaç noktada gösteriyor. Bir $m$ için $E \oplus \varepsilon^m$ aşikâr olan $E$ demetine kararlı biçimde aşikâr denir. Yani bir demetin rankı ve kararlı sınıfı, onu izomorfizma farkıyla belirlemez. Aynı dönüşüm, her $n$ için $TS^n \oplus \varepsilon^1$ demetinin aşikâr olduğunu gösterir (@exr:vbd-tsn-sum).

::: figure fig:vbd-whitney-sum {fig=g4-vbd-whitney-sum width=1.0}
@eq:vbd-ts2-sum izomorfizması. (a) $S^2$'nin altı $p$ noktasında bir $v$ teğet vektörü (mavi) ve $\varepsilon^1$'in $cp$ normal vektörü (turuncu). (b) Bunların $v + cp$ toplamı, orijinden çizilmiş bir $\mathbb{R}^3$ vektörüdür. $\mathbb{R}^3$'ün her vektörü tek bir $(v, c)$ ikilisinden gelir.
:::

## Dualler, tensör çarpımları ve Hom

$E$ ile $F$'nin aynı örtüdeki geçiş fonksiyonları $g_{\alpha\beta}$ ve $h_{\alpha\beta}$ olsun. $E_p^*$ lifinde $\Phi_\alpha$ aşikârlaştırması dual tabanı verir. $g$ matrisiyle yapılan bir taban değişimi, [[dual-space|dual uzaylarda]] olduğu gibi dual koordinatları $(g^{-1})^{\mathsf T}$ ile değiştirir. Dolayısıyla:

1. $E^*$ dual demetinin lifleri $E_p^*$, geçiş fonksiyonları $(g_{\alpha\beta}^{-1})^{\mathsf T}$'dir.
2. $E \otimes F$ tensör çarpımı demetinin lifleri, liflerin [[tensor-product|tensör çarpımı]] olan $E_p \otimes F_p$'dir. Geçiş fonksiyonları $g_{\alpha\beta} \otimes h_{\alpha\beta}$, yani Kronecker çarpımlarıdır.
3. $\mathrm{Hom}(E, F)$ demetinin lifleri $\mathrm{Hom}(E_p, F_p)$'dir. Geçiş fonksiyonları $l \times k$ boyutlu bir $A$ matrisini $h_{\alpha\beta} A g_{\alpha\beta}^{-1}$'e gönderir.

Bu ailelerin her biri bir koçevrimdir, çünkü işlem çarpımlara uyar: $(g g')^{-1 \mathsf T} = g^{-1 \mathsf T} g'^{-1 \mathsf T}$ ve $(g \otimes h)(g' \otimes h') = gg' \otimes hh'$. Kotanjant demet, teğet demetin dualidir: $T^*M = (TM)^*$. $TM$'nin @eq:tgt-change-components geçiş fonksiyonlarıyla $(g^{-1})^{\mathsf T}$ kuralı, bir kovektörün bileşenlerinin değişimini verir. Her zamanki $V^* \otimes W \to \mathrm{Hom}(V, W)$, $\lambda \otimes w \mapsto \lambda(\cdot) w$ izomorfizması bir tabana bağlı değildir, bu yüzden $E^* \otimes F \cong \mathrm{Hom}(E, F)$ izomorfizmasını verir. $\mathrm{Hom}(E, F)$'nin bir kesiti, birim dönüşüm üzerinde bir $E \to F$ demet homomorfizmasıdır. Bölüm 7 bu yapıları $M$'nin tensör demetlerini oluşturmak için kullanır.

Doğru demetlerinde geçiş fonksiyonları sıfırdan farklı sayılardır ve çarpımları değişmelidir. O zaman $L \otimes L'$ demetinin geçiş fonksiyonları $g_{\alpha\beta} h_{\alpha\beta}$, $L^*$ demetinin geçiş fonksiyonları $1/g_{\alpha\beta}$ olur. Möbius şeridi için $g_{12} = \pm 1$ olduğundan $E_1 \otimes E_1$ demetinin geçiş fonksiyonu $1$'dir ve demet aşikârdır (@exr:vbd-line-bundles).

## Geri çekme demetleri

$f \colon N \to M$ pürüzsüz bir dönüşümü, $M$ üzerindeki bir demeti $N$ üzerine geri taşımamızı sağlar. $q \in N$ üzerindeki lif, $E$'nin $f(q)$ üzerindeki lifidir.

::: definition def:vbd-pullback (Geri çekme demeti)
$\pi \colon E \to M$ rankı $k$ olan bir vektör demeti ve $f \colon N \to M$ pürüzsüz bir dönüşüm olsun. **Geri çekme demeti** (pullback bundle)
$$ f^*E = \{ (q, v) \in N \times E : f(q) = \pi(v) \} , \qquad (q, v) \mapsto q , $$ {#eq:vbd-pullback}
olarak tanımlanır ve lifi $(f^*E)_q = \{ q \} \times E_{f(q)}$'dir. $E$'nin $(U_\alpha)$ örtüsündeki geçiş fonksiyonları $g_{\alpha\beta}$ ise, $f^*E$ demetinin $(f^{-1}(U_\alpha))$ örtüsündeki geçiş fonksiyonları $g_{\alpha\beta} \circ f$ olur.
:::

Yerel aşikârlaştırmalar $f^{-1}(U_\alpha)$ üzerinde $(q, v) \mapsto (q, \mathrm{pr}_2 \Phi_\alpha(v))$ dönüşümleridir ve geçiş fonksiyonları $g_{\alpha\beta}(f(q))$'dur. Bunlar bir koçevrim oluşturur, bu yüzden pürüzsüz yapıyı @thm:vbd-cocycle verir. $(q, v) \mapsto v$ dönüşümü, $f$ üzerinde her lifte izomorfizma olan bir $f^*E \to E$ demet homomorfizmasıdır.

::: example ex:vbd-pullback-examples (Üç geri çekme)
1. $f$, değeri $p_0$ olan sabit bir dönüşümse, $f^*E = N \times E_{p_0}$ aşikârdır.
2. $S \subseteq M$ bir altmanifold ve $\iota$ onun içerme dönüşümüyse, $\iota^*E$ kısıtlama olan $E|_S = \pi^{-1}(S)$'dir. Örneğin $TM|_S$'nin $p \in S$ noktasındaki lifi, $T_pS$'yi içeren $T_pM$'dir.
3. $f \colon S^1 \to S^1$, $f(z) = z^2$ olsun. O zaman $f^*E_1$ aşikârdır: yukarıdaki çemberde bir kez dönmek aşağıda iki kez dönmektir ve iki çevirme birbirini yok eder (@exr:vbd-pullback-double).
:::

$g \colon P \to N$ ve $f \colon N \to M$ iki dönüşümü için $(f \circ g)^*E \cong g^*(f^*E)$ olur, çünkü ikisinin de $x$ noktasındaki lifi $E_{f(g(x))}$'tir. Geri çekmeler yukarıdaki yapılara da uyar: $f^*(E \oplus F) \cong f^*E \oplus f^*F$ olur, dualler ve tensör çarpımları için de aynıdır.

::: check chk:vbd-constructions
1. Rankları $k$ ve $l$ için $E \oplus F$, $E^*$, $E \otimes F$ ve $\mathrm{Hom}(E, F)$ demetlerinin rankları nedir?
2. @prop:vbd-mobius koçevrimini kullanarak, $E_1 \oplus E_0$ demetinin alt $B$ yayı üzerindeki geçiş fonksiyonunu yazın.
3. $p = (0, 0, 1)$ için @eq:vbd-ts2-sum dönüşümünün $(p, (1, 2, 2))$'ye gönderdiği $T_pS^2 \oplus \mathbb{R}$ içindeki $(v, c)$ vektörünü bulun.
:::
