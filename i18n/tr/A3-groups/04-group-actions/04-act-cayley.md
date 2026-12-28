---
title: Cayley teoremi
source: content/A3-groups/04-group-actions/04-act-cayley.md
source_hash: "ee3871fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_3$ kendi üzerinde soldan çarpmayla etki etsin. Her $g$ elemanı, altı $e, r, r^2, s, rs, r^2 s$ elemanını $x \mapsto gx$ ile yerinden oynatır, yani altı noktanın bir permütasyonudur (@fig:act-regular-action). $r$ dönmesi noktaları uzunluğu 3 olan iki devir içinde hareket ettirir, her yansıma ise uzunluğu 2 olan üç devir içinde hareket ettirir. Farklı elemanlar farklı permütasyonlar verir, bu yüzden $S_3$ altı noktanın bir permütasyon grubudur.

::: figure fig:act-regular-action {fig=a3-act-regular-action width=0.95}
$S_3$'ün kendi üzerinde soldan çarpmayla etkisi; $r = (1\ 2\ 3)$ ve $s = (1\ 2)$. Her resim, bir $g$ için altı elemanın $x \mapsto gx$ permütasyonunu gösterir. Yalnızca $e$ bir noktayı sabit tutar.
:::

## Her grup bir permütasyon grubudur

::: theorem thm:act-cayley (Cayley teoremi)
Her $G$ grubu, $S_G$ simetrik grubunun bir alt grubuna izomorftur. $G$ mertebesi $n$ olan sonlu bir grupsa, $S_n$'in bir alt grubuna izomorftur.
:::

::: proof
$G$ kendi üzerinde soldan çarpmayla etki etsin. @prop:act-action-hom gereğince bu etki, $\lambda(g)(x) = gx$ olan bir $\lambda : G \to S_G$ homomorfizması verir. Çekirdeği, her $x$ için $gx = x$ olan $g$ elemanlarının kümesidir. $x = e$ almak $g = e$ verir. Demek ki $\lambda$ birebirdir (@prop:hom-injective-kernel) ve $G$, görüntüsüne, yani $S_G$'nin bir alt grubuna izomorftur. $|G| = n$ ise $G$'nin elemanlarını 1'den $n$'ye kadar numaralandırın. Bu, $S_G$ ile $S_n$'i özdeşleştirir.
:::

::: lean thm:act-cayley
:::

::: example ex:act-cayley-examples (Permütasyon grubu olarak gruplar)
1. $\mathbb{Z}/4$'ün elemanlarını $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$, $3 \mapsto 4$ diye numaralandırın. 1 eklemek $(1\ 2\ 3\ 4)$ permütasyonudur, yani $\mathbb{Z}/4$, $S_4$'ün $\langle (1\ 2\ 3\ 4) \rangle$ alt grubudur.
2. Klein dörtlü grubu $V_4$'ün (@def:grp-klein-four) $e, a, b, c$ elemanlarını 1'den 4'e kadar numaralandırın. O zaman $a$, $(1\ 2)(3\ 4)$ olarak, $b$, $(1\ 3)(2\ 4)$ olarak ve $c$, $(1\ 4)(2\ 3)$ olarak etki eder. Bu üçü $e$ ile birlikte, @ex:hom-s4-mod-v örneğindeki, $S_4$'ün $V$ normal alt grubunu oluşturur.
3. @fig:act-regular-action içindeki resme göre $S_3$, $S_6$'nın bir alt grubudur, ama aynı zamanda 3 nokta üzerinde etki eden $S_3$'tür. Cayley teoremi bir gömme verir, en küçük gömmeyi vermez.
:::

Cayley teoremi, bir grubun aksiyomlarının hiçbir şey kaybettirmediğini söyler: her grup, nasıl verilirse verilsin, bir permütasyon grubudur. Sonlu gruplar için yazılan programların çoğu zaman permütasyonlarla çalışmasının nedeni budur; bu kitabın paketleri de böyle çalışır.

## Yan kümeler üzerindeki etkiler

$G$ üzerindeki soldan çarpma geçişlidir ve sabitleyenleri aşikârdır. Bir $H$ alt grubunun sol yan kümeleri üzerindeki etki de geçişlidir ve sabitleyenleri $H$'nin eşlenikleridir (@ex:act-orbit-examples, 6. madde). $H$'nin indeksi $n$ ise bu etki, $G$ hakkında çok şey söyleyebilen, $S_n$'e giden bir homomorfizma verir.

::: proposition prop:act-coset-action (Yan kümeler üzerindeki etki)
$H$, $G$ içinde indeksi $n$ olan bir alt grup olsun. $G$'nin, $H$'nin $n$ sol yan kümesi üzerindeki etkisi bir $\rho : G \to S_n$ homomorfizması verir. Çekirdeği
$$ K = \bigcap_{a \in G} aHa^{-1} , $$
$G$'nin $H$ içinde yer alan bir normal alt grubudur ve $[G : K]$, $n!$'i böler.
:::

::: proof
Bir etkinin çekirdeği sabitleyenlerin kesişimidir ve $aH$'nin sabitleyeni $aHa^{-1}$'dir. $a = e$ almak $K \subseteq H$ olduğunu gösterir. Bir homomorfizmanın çekirdeği normaldir (@prop:hom-kernel-normal). Birinci izomorfizma teoremiyle $G/K$, $S_n$'in bir alt grubuna izomorftur, bu yüzden Lagrange teoremine göre $[G : K]$, $|S_n| = n!$'i böler.
:::

::: lean prop:act-coset-action
:::

$n = 2$ için bu, $[G : K] \leq 2 = [G : H]$ verir, yani $K = H$ olur ve @prop:hom-index-two önermesinin dediği gibi $H$ normaldir. Aynı argüman, grubun mertebesini bölen en küçük asal için de işler.

::: corollary cor:act-smallest-prime-index (İndeksi en küçük asal olan alt grup)
$G$ sonlu bir grup ve $p$, $|G|$'yi bölen en küçük asal olsun. $G$ içinde indeksi $p$ olan her alt grup normaldir.
:::

::: lean cor:act-smallest-prime-index
:::

İspat @exr:act-smallest-prime-proof alıştırmasındadır: $[H : K]$'yi bölen asalları $(p - 1)!$'i bölen asallarla karşılaştırın. $p$ üzerindeki koşul gereklidir. $S_4$ içinde bir karenin simetrilerinden oluşan $D_4$ alt grubunun indeksi 3'tür ama normal değildir. $S_4$'ün böyle üç alt grubu vardır, dört köşeyi iki köşegen olacak biçimde ikişerli ayırmanın her yolu için bir tane. Burada 24'ü bölen en küçük asal 3 değil, 2'dir.

::: example ex:act-order-15 (İndeksi 3 olan bir alt grup)
$G$'nin mertebesi 15 olsun ve $H$, mertebesi 5 olan, yani indeksi 3 olan bir alt grup olsun. 15'i bölen en küçük asal 3'tür, bu yüzden $H$ normaldir. Bölüm 5 böyle bir $H$'nin var olduğunu, Bölüm 12 ise mertebesi 15 olan her grubun devirli olduğunu gösterir.
:::

::: check chk:act-cayley
1. $\mathbb{Z}/4$'ün 2 elemanını, @ex:act-cayley-examples örneğindeki numaralandırmayla $\{1, 2, 3, 4\}$ kümesinin bir permütasyonu olarak yazın.
2. $S_3$ içinde $H = \langle (1\ 2) \rangle$ olsun. $S_3$'ün $H$'nin üç sol yan kümesi üzerindeki etkisinin çekirdeğini bulun.
3. Mertebesi 10 olan bir grupta indeksi 2 olan bir alt grup neden normaldir? Mertebesi 10 olan bir grupta indeksi 5 olan bir alt grup her zaman normal midir?
:::
