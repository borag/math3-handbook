---
title: Mertebesi en çok 15 olan gruplar
source: content/A3-groups/12-small-groups/index.md
source_hash: "e226060d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi 8 olan kaç grup vardır? Beşini zaten biliyorsunuz: saat $\mathbb{Z}/8$, çarpımlar $\mathbb{Z}/4 \times \mathbb{Z}/2$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$, bir karenin simetrileri $D_4$ ve kuaterniyon grubu $Q_8$. Bu bölüm başka grup olmadığını ispatlar. Aynı işi 15'e kadar her mertebe için yapar. Sonuç, @fig:cls-all-groups içindeki listedir: her grup için bir kutu olmak üzere 28 grup.

::: figure fig:cls-all-groups {fig=a3-cls-opening width=0.95}
Mertebesi $n \leq 15$ olan gruplar, izomorfizma farkıyla, her grup için bir kutu. Mavi kutular değişmeli gruplardır, turuncu kutular değişmeli olmayan gruplardır. Asal mertebe tek bir grup verir; 8 ve 12 mertebeleri beşer grup verir.
:::

Araçlar önceki bölümlerdeki araçlardır: Lagrange teoremi, Cauchy teoremi, Sylow teoremleri, yarı direkt çarpımlar, sonlu değişmeli grupların yapı teoremi ve sunumlar. Her mertebe için iki adım gerekir. Önce, bu mertebedeki her grubun kısa bir listedeki gruplardan biri olduğunu gösteririz. Sonra listedeki grupların birbirine izomorf olmadığını gösteririz. İkinci adım için 15'e kadar tek bir değişmez yeter: her mertebeden elemanların sayısı. Sonunda daha büyük mertebelere bakarız. Orada grup sayısı hızla artar ve bu değişmez yetersiz kalır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir grubun mertebe profilini hesaplamak ve iki grubun izomorf olmadığını göstermek için kullanmak;
- $p$ ve $q$ asal olmak üzere mertebesi $p$, $p^2$ ve $pq$ olan grupları listelemek ve listenin eksiksiz olduğunu ispatlamak;
- mertebesi 8 olan tam beş grup ile mertebesi 12 olan tam beş grup bulunduğunu ispatlamak ve her birini simetriler, permütasyonlar ve bir sunum olarak betimlemek;
- mertebesi en çok 15 olan bir grubu, örneğin $U(15)$'i ya da bir kutunun dönmelerini, mertebe profilinden adlandırmak;
- iki küçük grubun izomorf olup olmadığını program ile test etmek;
- mertebesi $p^3$ ve 16 olan gruplar ile daha büyük mertebeli gruplar hakkında bilinenleri ifade etmek.

## Ön koşullar

Bu bölüm kitabın büyük kısmını kullanır. Bölüm 1'den [[group-isomorphism|izomorfizmaları]] ve izomorfizmaların koruduğu özellikleri (@prop:grp-isomorphism-invariants), ayrıca [[dihedral-group|dihedral grupları]] (@def:grp-dihedral) bilmeniz gerekir. Bölüm 2'den Lagrange teoremini (@thm:cos-lagrange), asal mertebeli grupları (@cor:cos-prime-order) ve kuaterniyon grubunu (@def:cos-quaternion) bilmeniz gerekir. Bölüm 4 ve 5'ten Cauchy teoremini (@thm:act-cauchy), mertebesi $p^2$ olan grupları (@cor:act-order-p-squared) ve Sylow teoremlerini (@thm:syl-third) bilmeniz gerekir. Bölüm 7 ve 8'den [[semidirect-product|yarı direkt çarpımları]] (@thm:sdp-internal-semidirect, @prop:sdp-order-pq) ve değişmeli grupların sayımını (@prop:fab-count-p-power) bilmeniz gerekir. Bölüm 11'den sunumları ve von Dyck teoremini (@thm:pres-dyck) bilmeniz gerekir.
