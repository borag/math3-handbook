---
title: "İzotipik bileşenler"
source: content/A8-representations-of-finite-groups/02-maschke/05-msk-isotypic.md
source_hash: "f676c08d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maschke teoremine göre $\mathbb{C}$ üzerinde bir $V$ temsili indirgenemez temsillerin direkt toplamıdır. Toplam terimleri tek değildir, ama gruplanma biçimleri tektir. Bunu A6'dan hatırlayalım.

İndirgenemez bir $W$ için $V_W$ izotipik bileşeni, $V$'nin $W$'ye denk olan bütün alt temsillerinin toplamıdır (A6, @def:ssm-isotypic). $W_i$'ler indirgenemez olmak üzere $V = \bigoplus_i W_i$ ise $V_W$, $W$'ye denk olan $W_i$'lerin toplamıdır ve $V$, izotipik bileşenlerinin direkt toplamıdır (A6, @prop:ssm-isotypic). $W$'ye denk olan $W_i$'lerin $m_W(V)$ sayısı ayrışıma bağlı değildir (A6, @prop:ssm-multiplicity). Bu sayı, $W$'nin $V$'deki katlılığıdır.

::: proposition prop:msk-multiplicity-hom (Örgüleyen dönüşümlerle katlılık) {lean="none: the proof needs the decomposition of a representation into isotypic components, which is long and left to a later pass"}
$V$, $G$'nin $\mathbb{C}$ üzerinde bir temsili, $W$ da indirgenemez bir temsili olsun. O zaman
$$ m_W(V) = \dim \operatorname{Hom}_G(W, V) = \dim \operatorname{Hom}_G(V, W) . $$
:::

::: proof
$W_i$'ler indirgenemez olmak üzere $V = W_1 \oplus \dots \oplus W_s$ yazın. O zaman $\operatorname{Hom}_G(W, V) = \bigoplus_i \operatorname{Hom}_G(W, W_i)$ ve $\operatorname{Hom}_G(V, W) = \bigoplus_i \operatorname{Hom}_G(W_i, W)$ olur. Schur lemması (A6, @thm:ssm-schur) gereğince $W_i \not\cong W$ ise bir toplam terimi $0$'dır. $W_i \cong W$ ise, A6, @prop:ssm-schur-closed gereğince, $\operatorname{End}_G(W) = \mathbb{C}$'nin bir kopyasıdır. Demek ki iki boyut da $W_i \cong W$ olan $i$'leri sayar.
:::

@eq:msk-hom-dim ile birlikte, katlılık izlerin bir ortalamasıdır. $W_1, \dots, W_r$, $V$'nin birbirinden farklı indirgenemez toplam terimleri ve $m_1, \dots, m_r$ katlılıkları ise A6, @thm:ssm-end-isotypic şunu verir:
$$ \operatorname{End}_G(V) \cong M_{m_1}(\mathbb{C}) \times \dots \times M_{m_r}(\mathbb{C}), \qquad \dim \operatorname{End}_G(V) = m_1^2 + \dots + m_r^2 . $$
Demek ki $V$ ancak ve ancak $\dim \operatorname{End}_G(V) = 1$ ise indirgenemezdir.

Bir $\mathbb{C}^X$ permütasyon temsili için $g$'nin $\operatorname{End}(\mathbb{C}^X)$ üzerindeki izi $|X^g|^2$'dir; bu, $X \times X$'in $g$'nin sabit bıraktığı noktalarının sayısıdır. Demek ki @eq:msk-hom-dim ve Burnside lemması gereğince $\dim \operatorname{End}_G(\mathbb{C}^X)$, $G$'nin $X \times X$ üzerindeki yörüngelerinin sayısıdır.

::: example ex:msk-edges (Dörtyüzlünün ayrıtları)
$S_4$, bir dörtyüzlünün $6$ ayrıtının $E$ kümesi üzerinde etki etsin. Ayrıt ikilileri $3$ yörüngeye ayrılır: eşit ayrıtlar, ortak bir köşesi olan ayrıtlar ve karşılıklı ayrıtlar. Demek ki $\dim \operatorname{End}_G(\mathbb{C}^E) = 3$ olur ve $3$'ü karelerin toplamı olarak yazmanın tek yolu $1 + 1 + 1$'dir. Böylece $\mathbb{C}^E$, her biri bir kez geçen ve hiçbir ikisi denk olmayan üç indirgenemez temsilin toplamıdır. $\mathbb{C}^4$'e giden $\varphi(e_{ij}) = e_i + e_j$ dönüşümü örten bir örgüleyen dönüşümdür, dolayısıyla $\mathbb{C}^4 = \mathbb{C} \oplus V_0$ toplam terimlerinin ikisini verir. Üçüncüsü, boyutu $2$ olan ve $e_{12} + e_{34} - e_{13} - e_{24}$ ile görüntülerinin gerdiği $\ker\varphi$'dir. Çift transpozisyonlar onun üzerinde birim dönüşüm olarak etki eder, dolayısıyla bu, $S_4$'ün $S_3$'ün düzleminden yükseltilen temsilidir (@exr:rgal-lift-s4).
:::

$V$'nin öteki izotipik bileşenler boyunca $V_W$ üzerine izdüşümü bir örgüleyen dönüşümdür ve hiçbir seçime bağlı değildir. Kısım 3.6 onu izler cinsinden, $\rho(e)$ ile aynı biçimde bir formülle verir.

En büyük örnek, $S_4$'ün @fig:msk-isotypic içindeki düzenli temsilidir; her indirgenemez $W$ için, $W$'nin $\dim W$ kopyasını içeren bir blok vardır. @sec:msk-group-algebra bu örüntüyü her grup için ispatlar.

::: figure fig:msk-isotypic {fig=a8-msk-isotypic width=0.95}
$24 \times 24$ blok köşegen bir matris olarak $S_4$'ün düzenli temsili. İzotipik bileşenlerin boyutları $1, 1, 4, 9, 9$'dur: aşikâr temsil ve işaret temsili birer kez, derecesi $2$ olan $W$ temsili iki kez, $V_0$ ve $V_0 \otimes \operatorname{sgn}$ üçer kez geçer.
:::

::: check chk:msk-isotypic
1. $V$ indirgenemez olsun. $\dim \operatorname{End}_G(V \oplus V)$ kaçtır?
2. $S_3$'ün $\{1, 2, 3\}^2$ üzerinde $2$ yörüngesi vardır. Bu, $\mathbb{C}^3$ hakkında ne söyler?
3. $\dim \operatorname{End}_G(V) = 2$ ise $V$ nasıl ayrışır?
:::
