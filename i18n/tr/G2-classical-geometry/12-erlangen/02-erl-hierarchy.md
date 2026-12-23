---
title: Düzlem geometrilerinin hiyerarşisi
source: content/G2-classical-geometry/12-erlangen/02-erl-hierarchy.md
source_hash: "a0ddb2f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:erl-program kısmındaki tablonun ilk dört satırındaki gruplar birbirini içerir. Klein'ın ikinci fikri, grupların bu sıralamasının bir geometriler sıralaması olduğu ve teoremlerin bu sıralamada tek yönde taşındığıdır.

::: theorem thm:erl-hierarchy (Grupların zinciri) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{R}^2$'yi $\mathbb{RP}^2$'nin $z \ne 0$ afin haritasıyla (@def:rpp-affine-chart), bir $x \mapsto Mx + t$ afin dönüşümünü de satırları $(M, t)$ ve $(0, 1)$ olan blok matrisin sınıfıyla özdeşleştirin. O zaman
$$\mathrm{E}(2) \subset \mathrm{Sim}(2) \subset \mathrm{AGL}_2(\mathbb{R}) \subset \mathrm{PGL}_3(\mathbb{R}),$$
olur, her içerme öz içermedir ve $\mathrm{AGL}_2(\mathbb{R})$, $z = 0$ doğrusunu kendi üzerine götüren projektif dönüşümlerin alt grubudur. Haritanın şekilleri üzerinde, daha büyük bir grubun her değişmezi daha küçük her grubun da değişmezidir.
:::

::: proof
Bir izometri, oranı $1$ olan bir benzerliktir. @prop:ipl-similarity-form gereğince bir benzerlik, $A$ ortogonal olmak üzere $x \mapsto kAx + b$ biçimindedir, yani $M = kA$ ile afindir. @prop:pmap-affine-maps gereğince afin dönüşümler, $z = 0$ doğrusunu kendi üzerine götüren projektif dönüşümlerin ta kendileridir ve haritada $x \mapsto Mx + t$ olarak etki ederler. $x \mapsto 2x$ dönüşümü bir benzerliktir ama izometri değildir. $(x, y) \mapsto (x + y, y)$ kayması afindir, ama $(1, 0)$ ve $(0, 1)$ birim vektörlerini uzunlukları $1$ ve $\sqrt{2}$ olan vektörlere götürür, bu yüzden benzerlik değildir. $[x : y : z] \mapsto [z : y : x]$ projektif dönüşümü $z = 0$ doğrusunu $x = 0$ doğrusuna taşır, bu yüzden afin değildir. Son olarak, bir grubun her $g$ elemanı için $f(g \cdot F) = f(F)$ ise bu eşitlik her alt grubun her $g$ elemanı için de geçerlidir.
:::

@fig:erl-hierarchy içindeki resim zinciri çizer. Daha büyük bir grubun araçlarıyla ispatlanan bir teorem daha küçük her grubun da teoremidir. Pascal teoremi gibi bir projektif geometri teoremi afin düzlemde ve Öklid düzleminde de geçerlidir. Bir Öklid geometrisi teoremi ise bir afin geometri teoremi olmak zorunda değildir: bir afin dönüşümün korumadığı bir özellikten, örneğin dik açıdan söz edebilir.

::: figure fig:erl-hierarchy {fig=g2-erl-hierarchy width=0.9}
@thm:erl-hierarchy teoremindeki düzlem gruplarının zinciri; altta en küçük, üstte en büyük grup ve her grubun üstündekine eklediği değişmezler. Her ok bir grup içermesidir.
:::

## Bir ispatı taşımak

Zincir, tek bir geometrinin içinde de işe yarar. Değişmez bir özelliği ispatlamak için şekli önce ispatın kısa olduğu bir konuma taşıyabiliriz.

::: proposition prop:erl-transfer (Her yörüngenin bir şekli üzerinde ispat)
Bir $G$ grubu bir $\mathcal{F}$ şekiller kümesi üzerinde etki etsin ve $P$ bu şekillerin değişmez bir özelliği olsun. $P$ her yörüngenin bir şekli için geçerliyse $\mathcal{F}$'nin bütün şekilleri için geçerlidir. Özel olarak, $G$, $\mathcal{F}$ üzerinde geçişli etki ediyorsa $P$'yi tek bir şekil için ispatlamak yeter.
:::

::: proof
$F$, $\mathcal{F}$ içinde olsun. Yörüngesi, $P$'nin geçerli olduğu bir $F_0$ şekli içerir, yani bir $g$ için $F = g \cdot F_0$ olur. $P$ değişmez olduğundan $P(F) = P(g \cdot F_0) = P(F_0)$ olur ve bu doğrudur.
:::

::: lean prop:erl-transfer
:::

Grup ne kadar büyükse yörüngeler o kadar azdır ve ispatlanacak özel durumlar da o kadar azdır. Bu yüzden özelliği koruyan en büyük grubu seçeriz.

::: example ex:erl-medians (Kenarortaylar kesişir)
$\mathcal{F}$ düzlemin üçgenlerinin kümesi olsun ve $P$, üç kenarortayın aynı noktada kesiştiğini ve bu noktanın her kenarortayı $2 : 1$ oranında böldüğünü söylesin. Afin dönüşümler doğruları, orta noktaları ve bir doğru üzerindeki oranları korur (@prop:afg-ratio-kept), bu yüzden $P$ afin geometrinin değişmez bir özelliğidir. @thm:afg-maps-basis gereğince $\mathrm{AGL}_2(\mathbb{R})$ grubu üçgenler üzerinde geçişli etki eder. Bu yüzden $P$'yi köşeleri $A = (1, 0)$, $B = (-\tfrac12, \tfrac{\sqrt 3}{2})$ ve $C = (-\tfrac12, -\tfrac{\sqrt 3}{2})$ olan eşkenar üçgen için ispatlamak yeter. $BC$'nin orta noktası $(-\tfrac12, 0)$'dır, bu yüzden $A$'dan çıkan kenarortay $x$ ekseninin $(1, 0)$'dan $(-\tfrac12, 0)$'a giden parçasıdır ve $0$'dan $1 : \tfrac12 = 2 : 1$ oranıyla geçer. $0$ etrafında $2\pi/3$ kadar dönme $A$, $B$ ve $C$'yi permüte eder ve kenarortayları birbirine götürür, bu yüzden üçü de $0$'dan aynı oranla geçer. @fig:erl-transfer içindeki resim bu taşımayı gösterir.
:::

::: figure fig:erl-transfer {fig=g2-erl-transfer width=0.9}
Solda: kenarortayları merkezinde kesişen ve simetri eksenleri olan eşkenar üçgen. Sağda: onun bir $f$ afin dönüşümü altındaki görüntüsü. $f$ orta noktaları koruduğu için kenarortaylar kenarortaylara gider, bu yüzden yine $f(0)$'da, $2 : 1$ oranıyla kesişirler.
:::

Bölüm 5 aynı sonucu barisentrik koordinatlarla ispatlamıştı (@prop:afg-centroid). Burada ispat hiç hesap gerektirmez, yalnızca tek bir üçgenin simetrisini kullanır. Aynı yöntem, onlar da kesiştiği hâlde, yükseklikler için işe yaramaz: bir afin dönüşüm yükseklikleri yüksekliklere götürmez, bu yüzden özellik afin değildir ve onu eşkenar üçgene indirgeyemeyiz.

::: example ex:erl-pascal-circle (Çemberden Pascal)
Pascal teoremi (@thm:pmap-pascal) bir konik üzerindeki altı noktadan ve bunlardan geçen doğrulardan söz eder, bu yüzden projektif geometrinin değişmez bir özelliğidir. @thm:pmap-conic-normal-form gereğince her konik, öteki her koniğin bir projektif dönüşüm altındaki görüntüsüdür ve bu dönüşüm bir konik üzerindeki altı noktayı öteki konik üzerindeki altı noktaya taşır. Bu yüzden Pascal teoremini tek bir konik, örneğin birim çember üzerindeki altı nokta için ispatlamak yeter. Çember üzerinde, teorem açılardan hiç söz etmese de, çevre açılar gibi Öklid geometrisinin araçlarını kullanabiliriz.
:::

::: check chk:erl-hierarchy
1. “$M$ noktası $AB$'nin orta noktasıdır” özelliği, haritadaki şekiller üzerinde $\mathrm{PGL}_3(\mathbb{R})$ grubunun değişmez bir özelliği midir?
2. Zincirde “$\ell$ ve $m$ doğruları paraleldir” özelliğini koruyan en büyük grup hangisidir?
3. Bir üçgenin açıortaylarının kesiştiğini, üçgeni eşkenar bir üçgene taşıyarak neden ispatlayamayız?
:::
