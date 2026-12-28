---
title: Elemanlar kategorisi
source: content/F6-category-theory/04-yoneda/06-yon-elements.md
source_hash: "46a8f952"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$'nin bir evrensel elemanı, her elemandan kendisine tek bir morfizma giden bir elemandır. Bu, bir son nesneye benzer ve gerçekten de $F$'nin elemanlarından yapılmış bir kategoride bir son nesnedir.

::: definition def:yon-elements (Elemanlar kategorisi)
$F$, $\mathcal{C}$ üzerinde bir ön demet olsun. $F$'nin **elemanlar kategorisi** (category of elements) $\operatorname{el}(F)$'nin nesneleri, $X$ bir $\mathcal{C}$ nesnesi ve $x \in F(X)$ olmak üzere $(X, x)$ ikilileridir. Bir $(Y, y) \to (X, x)$ morfizması, $\mathcal{C}$'nin $F(f)(x) = y$ olan bir $f \colon Y \to X$ morfizmasıdır. Bileşkeler ve birimler $\mathcal{C}$'ninkilerdir. Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü için $\operatorname{el}(G)$ kategorisinin nesneleri aynıdır ve bir $(X, x) \to (Y, y)$ morfizması, $G(f)(x) = y$ olan bir $f \colon X \to Y$ morfizmasıdır.
:::

::: lean def:yon-elements
:::

Bileşke, $\operatorname{el}(F)$'nin bir morfizmasıdır: $g \colon Z \to Y$ için $F(f)(x) = y$ ve $F(g)(y) = z$ ise $F(f \circ g)(x) = F(g)(F(f)(x)) = z$ olur. $F(1_X) = 1_{F(X)}$ olduğundan $1_X$ birim morfizması bir $(X, x) \to (X, x)$ morfizmasıdır. Kurallar $\mathcal{C}$'de geçerli olduğu için burada da geçerlidir. $(X, x) \mapsto X$, $f \mapsto f$ ataması bir $\operatorname{el}(F) \to \mathcal{C}$ funktörüdür.

@sec:eqv-invariance kısmından hatırlayın: her nesneden kendisine tek bir morfizma giden nesneye *son*, kendisinden her nesneye tek bir morfizma giden nesneye *başlangıç* nesnesi denir.

::: theorem thm:yon-elements (Temsiller son elemanlardır) {lean="none: this library has only the form for a covariant functor, not the criterion for representability"}
$F$, yerel olarak küçük bir $\mathcal{C}$ kategorisi üzerinde bir ön demet olsun. $\operatorname{el}(F)$'nin son nesneleri, tam olarak $F$'nin evrensel elemanlarıdır. Dolayısıyla $F$, ancak ve ancak $\operatorname{el}(F)$'nin bir son nesnesi var ise temsil edilebilirdir. Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü için $\operatorname{el}(G)$'nin başlangıç nesneleri, tam olarak $G$'nin evrensel elemanlarıdır.
:::

::: proof
$\operatorname{el}(F)$'nin $(Y, y) \to (A, a)$ morfizmaları, $F(f)(a) = y$ olan $f \colon Y \to A$ morfizmalarıdır. Bu yüzden $(A, a)$, ancak ve ancak her $(Y, y)$ için böyle tek bir $f$ var ise sondur. Bu, @def:yon-universal-element tanımıdır. @prop:yon-universal gereğince $F$, ancak ve ancak bir evrensel elemanı var ise temsil edilebilirdir. Kovaryant durum, $\operatorname{el}(G)$'nin okları ters çevrilerek aynı biçimde gösterilir.
:::

@thm:yon-elements ile birlikte @thm:yon-unique, basit bir olgunun bir durumu olur: bir kategorinin herhangi iki son nesnesi tek bir izomorfizma ile izomorftur. Her birinden öbürüne tek bir morfizma, kendisine de tek bir morfizma, yani birim morfizma vardır.

::: example ex:yon-elements (Elemanlar kategorileri)
1. *Kuvvet kümeleri.* $\mathsf{Set}$ üzerindeki $\mathcal{P}$ ön demeti için $\operatorname{el}(\mathcal{P})$'nin bir nesnesi, bir alt kümesiyle birlikte bir kümedir: $(Y, T)$. Bir $(Y, T) \to (X, S)$ morfizması, $f^{-1}(S) = T$ olan bir $f$ fonksiyonudur. @prop:yon-power-set önermesinin söylediği gibi $(\{0, 1\}, \{1\})$ nesnesi sondur.
2. *Grup etkileri.* $F$, bir $G$ grubunun bir $X$ kümesi üzerindeki bir sağ etkisi, yani $\mathsf{B}G$ üzerinde bir ön demet olsun. $\operatorname{el}(F)$'nin nesneleri $X$'in noktalarıdır ve bir $y \to x$ morfizması, $x \cdot g = y$ olan bir $g$ elemanıdır. Her morfizmanın bir tersi, $g^{-1}$ vardır, bu yüzden $\operatorname{el}(F)$ bir grupoittir. Bu grupoide *etki grupoidi* denir. İki nokta ancak ve ancak aynı yörüngede ise izomorftur ve $x$'in otomorfizmaları $x$'in sabitleyenini oluşturur. Her $y$, tek bir $g$ için $x \cdot g$ ise $x$ noktası sondur, dolayısıyla $F$, ancak ve ancak etki geçişli ve bütün sabitleyenler aşikâr ise temsil edilebilirdir. O zaman $X$, kendi üzerinde etki eden $G$'nin bir kopyasıdır: $\operatorname{Hom}(-, \ast)$.
3. *Çizgeler.* $F$, $u, v \colon 0 \to 1$ paralel çifti üzerinde bir ön demet olarak bir çizge olsun. $\operatorname{el}(F)$'nin nesneleri $(0, p)$ köşeleri ve $(1, e)$ ayrıtlarıdır. Birim morfizmaların yanı sıra her $e$ ayrıtına köşelerden iki morfizma gider: kaynağından $u$, hedefinden $v$. Bir $(0, p)$ köşesi yalnızca tek eleman o olduğunda, yani $F$ tek bir köşesi olan ve hiç ayrıtı olmayan $\operatorname{Hom}(-, 0)$ çizgesi olduğunda sondur. Bir ayrıta her köşeden ve her ayrıttan tek bir morfizma gidiyorsa o ayrıt sondur. Bu yalnızca $F$, iki köşesi ve aralarında tek bir ayrıtı olan $\operatorname{Hom}(-, 1)$ çizgesi olduğunda geçerlidir.
:::

@fig:yon-elements içindeki resim, $S_3$'ün üç nokta üzerindeki etkisinin etki grupoidini çizer. Grupoidin üç nesnesi vardır, hepsi izomorftur ve her çift arasında iki morfizma bulunur. Hiçbir nesne son değildir, bu yüzden bu etki temsil edilebilir değildir. Sabitleyenlerinin iki elemanı vardır, dolayısıyla bu, kendi üzerinde etki eden $S_3$ değildir.

::: figure fig:yon-elements {fig=f6-yon-elements width=0.85}
$S_3$'ün $\{1, 2, 3\}$ üzerindeki $x \cdot g = g^{-1}(x)$ etkisinin elemanlar kategorisi. Solda: $s = (1\,2)$ ve $t = (1\,2\,3)$ olmak üzere $\mathsf{B}S_3$ üzerinde bir ön demet olarak etki. Sağda: etki grupoidi, üç nesnesi ve mürekkeple $s$, vurgu rengiyle $t$ morfizmalarıyla. Bir $g \colon y \to x$ morfizması $x \cdot g = y$ demektir. Program elemanlar kategorisini kurar ve her biri tersinir olan $18$ morfizma bulur; her nesne çifti arasında iki morfizma vardır ve son nesne yoktur. Kendi üzerinde etki eden $S_3$ için $36$ morfizma ve altı son nesne bulur.
:::

$\mathcal{C}$ üzerindeki bir ön demetin elemanlar kategorisi, onun elemanlarının ve $\mathcal{C}$'nin morfizmalarının buluştuğu yerdir. Bölüm 5, her ön demeti temsil edilebilir ön demetlerden bir kolimit olarak kurmak için onu kullanır.

::: check chk:yon-elements
1. $\operatorname{Hom}(-, 1)$ çizgesinin elemanlar kategorisinde hangi nesne sondur?
2. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü için $(\mathbb{Z}, 1)$'in $\operatorname{el}(U)$ içinde başlangıç nesnesi olduğunu gösterin.
3. $G = \mathbb{Z}/4$ kendi üzerinde sağdan, $\{0, 1\}$ kümesi üzerinde de $x \cdot g = x + g \bmod 2$ ile etki etsin. Her iki elemanlar kategorisinde kaçar nesne sondur?
:::
