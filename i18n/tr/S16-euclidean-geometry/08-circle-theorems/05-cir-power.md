---
title: Kesişen kirişler ve noktanın kuvveti
source: content/S16-euclidean-geometry/08-circle-theorems/05-cir-power.md
source_hash: "60bb2c75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çemberin iki kirişi bir $P$ noktasında kesişir. Her kiriş iki parçaya ayrılır. Bunları birkaç çizimde ölçün: parçaların kendisi değişir ama bir kirişin iki parçasının çarpımı her zaman diğer kirişin çarpımına eşittir. Benzer üçgenler (Bölüm 6) bunu açıklar.

::: theorem thm:cir-intersecting-chords (Kesişen kirişler)
$AB$ ve $CD$, bir çemberin $P$ noktasında kesişen iki kirişi olsun ve $P$, $A$ ile $B$ arasında ve $C$ ile $D$ arasında olsun. O zaman
$$PA \cdot PB = PC \cdot PD.$$
:::

@fig:cir-power (a) iki kirişi gösteriyor.

::: figure fig:cir-power {fig=s16-cir-power width=1.0}
(a) Kesişen kirişler: $\triangle PAC \sim \triangle PDB$, bu yüzden $PA \cdot PB = PC \cdot PD$. (b) Dışarıdaki bir noktadan çıkan iki kesen: $PA \cdot PB = PC \cdot PD$. (c) Bir teğet ve bir kesen: $PT^2 = PA \cdot PB$.
:::

::: proof
@fig:cir-power (a) içindeki $PAC$ ve $PDB$ üçgenlerine bakın. $\angle APC$ ve $\angle DPB$ açıları ters açılardır, bu yüzden eşittir (@thm:prf-vertical-angles).

$A$ ve $D$ noktaları $BC$ doğrusunun aynı tarafındadır. Gerçekten de $P$, $A$ ile $B$ arasında olduğu için $A$, $BP$ ışını üzerindedir. $P$, $C$ ile $D$ arasında olduğu için $D$ de $CP$ ışını üzerindedir. @lem:prf-ray-one-side uyarınca ikisi de $P$'nin bulunduğu taraftadır. Bu yüzden @cor:cir-same-arc uyarınca $BC$ kirişini gören $\angle BAC$ ve $\angle BDC$ çevre açıları eşittir, yani $\angle PAC = \angle PDB$.

AA benzerlik kuralı (@thm:smr-aa) gereği $P \to P$, $A \to D$, $C \to B$ eşlemesiyle $\triangle PAC \sim \triangle PDB$ olur. Karşılıklı kenarların oranları eşittir: $PA : PD = PC : PB$. Çarparak $PA \cdot PB = PC \cdot PD$ buluruz.
:::

::: example ex:cir-arch (Bir kemerin yarıçapı)
Bir yolun üzerindeki taş kemer, bir çemberin parçasıdır. Kemer yerde 24 m genişliğinde, ortada 4 m yüksekliğindedir. Yarıçapını bulun. Kemerin uçlarına $A$ ve $B$, $AB$'nin orta noktasına $M$ deyin. $M$'den geçen ve $AB$'ye dik olan doğru merkezden geçer (@thm:cir-chord-perp) ve çemberi kemerin tepesi $T$ noktasında ve yolun altındaki bir $S$ noktasında keser. Burada $TS = 2r$ olur. $AB$ ve $TS$ kirişleri $M$'de kesişir, bu yüzden $MA \cdot MB = MT \cdot MS$, yani $12 \cdot 12 = 4 \cdot (2r - 4)$. Böylece $2r - 4 = 36$ ve $r = 20$ m bulunur.
:::

Nokta çemberin dışında olduğunda da aynı çarpım ortaya çıkar.

::: proposition prop:cir-secants (Bir noktadan çıkan iki kesen)
$P$, bir çemberin dışında bir nokta olsun. $P$'den geçen bir doğru çemberi $A$ ve $B$ noktalarında, $A$, $P$ ile $B$ arasında olacak biçimde kessin. $P$'den geçen ikinci bir doğru da çemberi $C$ ve $D$ noktalarında, $C$, $P$ ile $D$ arasında olacak biçimde kessin. O zaman
$$PA \cdot PB = PC \cdot PD.$$
:::

::: proof
$PAD$ ve $PCB$ üçgenlerinin $P$'deki açısı ortaktır. $A$, $P$ ile $B$ arasında olduğu için $B$ noktası, $AC$ doğrusunun $P$'ye göre öbür tarafındadır. Aynı biçimde $D$ de $AC$ doğrusunun $P$'ye göre öbür tarafındadır. Bu yüzden $B$ ve $D$, $AC$ doğrusunun aynı tarafındadır ve @cor:cir-same-arc uyarınca $\angle ABC = \angle ADC$, yani $\angle PBC = \angle PDA$. AA benzerlik kuralı gereği $P \to P$, $A \to C$, $D \to B$ eşlemesiyle $\triangle PAD \sim \triangle PCB$ olur. Böylece $PA : PC = PD : PB$ ve $PA \cdot PB = PC \cdot PD$ bulunur.
:::

İkinci doğru, çembere değene kadar dönerse $C$ ve $D$ değme noktası $T$'de birleşir ve $PC \cdot PD$ çarpımı $PT^2$ olur. Teğet ile kiriş arasındaki açı teoremi bu sınır durumunu ispatlar.

::: proposition prop:cir-tangent-secant (Bir teğet ve bir kesen)
$P$, bir çemberin dışında bir nokta olsun. $P$'den çizilen teğet çembere $T$'de değsin. $P$'den geçen bir doğru da çemberi $A$ ve $B$ noktalarında, $A$, $P$ ile $B$ arasında olacak biçimde kessin. O zaman
$$PT^2 = PA \cdot PB.$$
:::

::: proof
$A$ ikisinin arasında olduğu için $P$ ve $B$ noktaları $TA$ doğrusunun farklı taraflarındadır. @thm:cir-tangent-chord, $TA$ kirişine ve teğetin $P$ noktasına uygulanınca $\angle PTA = \angle TBA$ verir, yani $\angle PTA = \angle PBT$. $PTA$ ve $PBT$ üçgenlerinin $P$'deki açısı da ortaktır. AA benzerlik kuralı gereği $P \to P$, $T \to B$, $A \to T$ eşlemesiyle $\triangle PTA \sim \triangle PBT$ olur. Böylece $PT : PB = PA : PT$ ve $PT^2 = PA \cdot PB$ bulunur.
:::

::: example ex:cir-horizon (Ufuk ne kadar uzakta?)
100 m yüksekliğindeki bir kulenin tepesinden, durgun bir denizin üzerinde ne kadar uzağı görebiliriz? Dünya'yı yarıçapı $R = 6371$ km olan bir küre sayın ve onu kuleden ve merkezden geçen düzlemle kesin. Bu düzlemde kule, yarıçapı $R$ olan bir çemberin üzerinde durur ve görüş doğrusu çembere ufuktaki bir $T$ noktasında değer. Tepedeki $P$ noktasından ve merkezden geçen doğru, çemberi kulenin ayağı $A$ noktasında ve karşıt $B$ noktasında keser. @prop:cir-tangent-secant uyarınca kilometre cinsinden $PT^2 = PA \cdot PB = 0.1 \cdot (0.1 + 12\,742)$ olur, bu da yaklaşık $1274.2$'dir. Böylece $PT \approx 35.7$ km bulunur.
:::

## Noktanın kuvveti

Bu kısımdaki üç sonuçta bir $P$ noktası ve ondan geçen bir doğru $PA \cdot PB$ çarpımını verir ve çarpım, $P$'den geçen her doğru için aynıdır. Demek ki çarpım noktaya ve çembere aittir. Şimdi onu hesaplayalım.

::: definition def:cir-power (Noktanın kuvveti)
Bir çemberin merkezi $O$, yarıçapı $r$ olsun ve $P$ bir nokta olsun. $OP^2 - r^2$ sayısı, $P$ noktasının bu çembere göre kuvvetidir. Bu sayıya **noktanın kuvveti** denir.
:::

Kuvvet, $P$ çemberin içindeyse negatif, çemberin üzerindeyse sıfır, çemberin dışındaysa pozitiftir.

::: proposition prop:cir-power (Çarpım kuvvete eşittir)
$P$, merkezi $O$ ve yarıçapı $r$ olan bir çemberin üzerinde olmayan bir nokta olsun. $P$'den geçen bir doğru çemberi $A$ ve $B$ noktalarında keserse
$$PA \cdot PB = |OP^2 - r^2|.$$
$P$ çemberin dışındaysa ve $P$'den çizilen teğet çembere $T$'de değiyorsa $PT^2 = OP^2 - r^2$ olur.
:::

::: proof
$P = O$ ise $P$'den geçen her kiriş bir çaptır ve $PA \cdot PB = r \cdot r = r^2 = |0 - r^2|$ olur. Değilse $OP$ doğrusu, cetvel aksiyomu gereği, çemberi $OE = OF = r$ olan ve $O$'nun iki tarafında bulunan $E$ ve $F$ noktalarında keser. Bu doğru boyunca bir cetvelde $O$ 0'da, $P$ ise $p = OP > 0$ noktasındadır ve $E$ ile $F$, $-r$ ve $r$ noktalarındadır. Böylece
$$PE \cdot PF = |p + r| \cdot |p - r| = |p^2 - r^2| = |OP^2 - r^2|.$$
$P$ çemberin içindeyse @thm:cir-intersecting-chords, $P$'den geçen her $AB$ kirişi için $PA \cdot PB = PE \cdot PF$ verir. $P$ dışarıdaysa @prop:cir-secants, $P$'den geçen her kesen için aynı sonucu verir ve @prop:cir-tangent-secant $PT^2 = PE \cdot PF$ verir.
:::

Teğet için Pisagor bağıntısı ikinci bir ispat verir: $OTP$ üçgeninin $T$'de bir dik açısı vardır, bu yüzden $PT^2 = OP^2 - r^2$ olur.

::: pitfall pit:cir-power-pieces (Yanlış parçalar)
Dışarıdaki bir $P$ noktasından çıkan iki kesen için kural, her doğru üzerinde $P$'den iki noktaya olan uzaklıkları çarpar: $PA \cdot PB$. Burada $PB$ kesenin bütün parçasıdır. Sık yapılan bir hata, dıştaki parçayı içteki parçayla çarpmaktır: $PA \cdot AB$. $PA = 4$, $AB = 5$ ve $PC = 3$ için doğru kural $4 \cdot 9 = 3 \cdot PD$ verir, yani $PD = 12$ ve $CD = 9$ olur. Yanlış kural $4 \cdot 5 = 3 \cdot CD$ ve $CD = 20/3$ verir, bu yanlıştır. Kesişen kirişlerde iki parça da $P$'den ölçülür, bu yüzden orada parçaların çarpımları doğrudur.
:::

::: check chk:cir-power
1. İki kiriş $P$'de kesişiyor ve $PA = 6$, $PB = 4$, $PC = 3$. $PD$'yi bulun.
2. $P$'den çıkan bir kesen bir çemberi $A$ ve $B$ noktalarında kesiyor ve $PA = 5$, $PB = 20$. $P$'den çizilen teğet parçası kaç birim uzunluktadır?
3. Bir çemberin yarıçapı 5'tir ve $OP = 3$'tür. $P$'nin kuvvetini ve $P$'den geçen bir $AB$ kirişi için $PA \cdot PB$ çarpımını bulun.
:::
