---
title: Lemma
source: content/D2-combinatorics/02-lgv/02-lgv-lemma.md
source_hash: "e6a6d6e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yol matrisinin determinantı, permütasyonlar üzerinden alınan işaretli bir toplamdır. Bu kısım o toplamın her terimini bir yol ailesi olarak okur, sonra iki yolun kesiştiği aileleri birbirine götürür. Geriye, yolları birbirine değmeyen aileler kalır. Bu sonuca **Lindström-Gessel-Viennot lemması** (Lindström-Gessel-Viennot lemma) denir.

## Yol aileleri

::: definition def:lgv-path-family (Yol ailesi)
$G$, kaynakları $a_1, \dots, a_k$ ve hedefleri $b_1, \dots, b_k$ olan sonlu, döngüsüz bir yönlü çizge olsun. $[k]$ kümesinin bir $\sigma$ permütasyonundan ve her $P_i$'nin $a_i$'den $b_{\sigma(i)}$'ye giden bir yol olduğu bir $\mathbf{P} = (P_1, \dots, P_k)$ listesinden oluşan $(\sigma, \mathbf{P})$ ikilisine **yol ailesi** (path family) denir. Ailenin işareti $\operatorname{sgn} \sigma$, ağırlığı ise $w(\mathbf{P}) = w(P_1) w(P_2) \cdots w(P_k)$ değeridir.
:::

::: lean def:lgv-path-family
:::

::: definition def:lgv-nonintersecting (Kesişmeyen yol ailesi)
Bir yol ailesinin hiçbir iki yolunun ortak köşesi yoksa bu aileye **kesişmeyen** (nonintersecting) aile denir. Ortak köşesi olan iki yol o köşede kesişir.
:::

::: lean def:lgv-nonintersecting
:::

Kesişen yollar birbirini kesebilir ya da birbirine yalnızca değebilir, ortak köşe bir yolun ucu da olabilir. @fig:lgv-opening içindeki resimde üç yol kesişmez, bu yüzden $\sigma$ birim permütasyon olmak üzere kesişmeyen bir aile oluştururlar.

@thm:det-formula gereğince
$$ \det M = \sum_{\sigma} \operatorname{sgn} \sigma \prod_{i=1}^{k} m(a_i, b_{\sigma(i)}) = \sum_{\sigma} \operatorname{sgn} \sigma \prod_{i=1}^{k} \sum_{P_i \colon a_i \to b_{\sigma(i)}} w(P_i) . $$
Toplamların çarpımını açalım: her terim, her $i$ için $a_i$'den $b_{\sigma(i)}$'ye giden bir $P_i$ yolu seçer. Böylece
$$ \det M = \sum_{(\sigma, \mathbf{P})} \operatorname{sgn} \sigma \; w(\mathbf{P}) , $$ {#eq:lgv-det-families}
toplam bütün yol aileleri üzerinden alınır. Bölüm 1'in diliyle $\det M$, $\operatorname{sgn} \sigma$ işareti ve $w(\mathbf{P})$ ağırlığıyla yol aileleri kümesinin işaretli toplamıdır.

## Kuyruk değişimi

::: theorem thm:lgv-lemma (Lindström-Gessel-Viennot lemması) {lean="none: the sign-reversing tail-swap involution on path families is long"}
$G$, ağırlıkları değişmeli bir halkada olan, kaynakları $a_1, \dots, a_k$, hedefleri $b_1, \dots, b_k$ ve yol matrisi $M$ olan sonlu, döngüsüz bir yönlü çizge olsun. O zaman
$$ \det M = \sum_{(\sigma, \mathbf{P}) \text{ kesişmeyen}} \operatorname{sgn} \sigma \; w(\mathbf{P}) , $$ {#eq:lgv-lemma}
toplam kesişmeyen yol aileleri üzerinden alınır.
:::

::: proof
@eq:lgv-det-families gereğince $\det M$, bütün yol ailelerinin işaretli toplamıdır. Yol aileleri üzerinde, kesişmeyenleri sabit bırakan, ağırlığı koruyan ve diğerlerinin işaretini ters çeviren bir $\iota$ involüsyonu vereceğiz. O zaman @eq:lgv-lemma eşitliği @thm:invol-signed-sum gereğince elde edilir.

$(\sigma, \mathbf{P})$, iki yolunun kesiştiği bir aile olsun. $i$, $P_i$ yolunun başka bir yolla kesiştiği en küçük indis olsun. $v$, $P_i$ yolunun başka bir yol üzerinde de bulunan ilk köşesi olsun ve $j$, $v$'nin $P_j$ üzerinde bulunduğu, $j \ne i$ olan en küçük indis olsun. $P_i = H_i T_i$ ve $P_j = H_j T_j$ yazalım. Burada $H$ başı $v$'ye kadar gider, $T$ kuyruğu ise $v$'den itibaren devam eder. [Kuyruk değişimi]{.idx} şu yeni yolları verir
$$ P'_i = H_i T_j , \qquad P'_j = H_j T_i , $$
ve diğer bütün yolları korur. Şimdi $P'_i$, $a_i$'den $b_{\sigma(j)}$'ye, $P'_j$ ise $a_j$'den $b_{\sigma(i)}$'ye gider. Yani yeni aile $\sigma' = \sigma \circ (i \; j)$ permütasyonuna aittir ve @lem:sign-exchange gereğince bu permütasyonun işareti terstir. Yeni yollar eskilerle aynı ayrıtları kullanır, bu yüzden ağırlık değişmez.

Geriye, ikinci bir kuyruk değişiminin $(\sigma, \mathbf{P})$ ailesini geri verdiğini göstermek kalır. Bunun için yeni ailede $i$, $v$ ve $j$'nin aynı olması yeter. $P'_i$ ve $P'_j$ yollarının birlikte kapsadığı köşe kümesi, $P_i$ ve $P_j$ yollarının kapsadığı kümeyle aynıdır. Bu yüzden $l < i$ olan bir $P_l$ yolu yeni ailede de başka hiçbir yolla kesişmez ve $P'_i$ hâlâ $v$'de $P'_j$ ile kesişir. Böylece $i$ aynı kalır. $P'_i$ yolunun $v$'den önceki köşeleri $H_i$ köşeleridir. Bunların hiçbiri, $P_i$ dışındaki eski bir yolun üzerinde değildir. Bir yol köşe tekrarlamadığı için bunlar $T_i$ üzerinde de değildir. Yani hiçbiri $P'_j$ üzerinde ya da başka bir yol üzerinde değildir ve $v$ aynı kalır. $v$'den geçen yollar $P'_i$, $P'_j$ ve önceki diğer yolların aynısıdır, bu yüzden $j$ de aynı kalır.
:::

@fig:lgv-tail-swap içindeki resim bir değişimi gösteriyor. İki yol iki kez kesişir ama yalnızca $P_1$ üzerindeki ilk kesişme noktası sayılır ve değişimden sonra da ilk nokta odur.

::: figure fig:lgv-tail-swap {fig=d2-lgv-tail-swap width=1.0}
Kuyruk değişimi. Solda: $A_1$'den $B_1$'e giden düz çizgili $P_1$ ve $A_2$'den $B_2$'ye giden kesik çizgili $P_2$, ilk kez $v$'de kesişir. Sağda: $v$'den sonra her yol ötekini izler, bu yüzden yeni yollar $B_2$ ve $B_1$'de biter. $v$'de yapılan ikinci bir değişim eski yolları geri verir.
:::

::: pitfall
Üç seçim değişim altında değişmemelidir. “Kesişen yolların en küçük $i < j$ ikilisini al ve ilk ortak köşelerinde kuyrukların yerini değiştir” gibi bir kural üç yolla bozulabilir. Değişimden sonra $P'_i$, $P_j$ yolunun kuyruğunu taşır ve bu kuyruk, $P_i$ yolunun kesişmediği, $l < j$ olan bir $P_l$ yoluyla kesişebilir. O zaman sonraki değişim $(i, l)$ ikilisini kullanır ve ilkini geri almaz. Böyle bir dönüşüm tasarladığınızda, her seçimin yeni aile için aynı olduğunu kontrol edin (@exr:lgv-swap-involution).
:::

@fig:lgv-path-matrix içindeki örnekte lemma, determinantın altı teriminin kesişmeyen ailelere indirgendiğini söyler. Bunlardan dört tane vardır ve hepsinde $\sigma$ birim permütasyondur. $a_2$, $v_1$'den geçerse $a_1$ doğrudan $b_1$'e gitmelidir, $a_3$ ise iki yoldan birini seçebilir. Bu, ağırlığı 2 olan iki aile verir. $a_2$, $v_2$'den geçerse $a_3$ doğrudan $b_3$'e gider, $a_1$ ise iki yoldan birini seçebilir. Bu, ağırlığı 1 olan iki aile verir. Toplam $2 + 2 + 1 + 1 = 6 = \det M$ olur. `TestLemmaOnGrids` testi, lemmayı rastgele kaynaklar, hedefler ve ağırlıklarla seçilmiş 300 küçük ızgarada, kesişmeyen aileleri tek tek listeleyen `SignedFamilies` fonksiyonuna karşı kontrol eder.

Lemma, kaynakların ve hedeflerin konumları hakkında hiçbir koşul koymaz ve toplamda iki işaretten de terimler bulunabilir. Bir sonraki kısım, yalnızca birim permütasyonun ne zaman kaldığını bulur. O zaman determinant, işaretsiz bir sayımdır.

::: check chk:lgv-lemma
1. @fig:lgv-path-matrix içindeki matris için $\det M$ değerinin altı terimini yazın. Hangi permütasyonlar sıfır olmayan bir terim verir?
2. @fig:lgv-tail-swap içindeki sol resimde yollar $v = (2, 2)$ ve $(3, 3)$ noktalarında kesişir. Kuyrukları bunun yerine $(3, 3)$ noktasında değiştirin. Sonra sonuca ispattaki değişimi uygulayın. Eski çifti geri alıyor musunuz?
:::
