---
title: Tek bir noktadan geçen doğrular
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/01-ctr-concurrent.md
source_hash: "83cebf6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki farklı doğru en çok bir noktada kesişir (@thm:prf-lines-meet-once). Paralel değillerse tek bir noktada kesişirler. Üç doğruda daha çok durum vardır. Üç doğru birbirine paralel olabilir ya da ikisi paralel olup üçüncüsü ikisini de kesebilir. Bu doğrulardan hiçbiri diğerlerine paralel değilse doğrular ikişer ikişer kesişir ve kesişme noktaları üç farklı nokta ya da tek bir nokta olabilir.

::: definition def:ctr-concurrent (Noktadaş doğrular)
Üç ya da daha fazla doğrunun hepsinin üzerinde bulunduğu bir nokta varsa bu doğrular **noktadaş**tır.
:::

Rastgele çizilen üç doğru hemen hemen hiçbir zaman noktadaş olmaz. Üç kesişme noktası küçük bir üçgen oluşturur. Bu yüzden bir üçgenin üç doğrusunun noktadaş olduğunu söyleyen bir ifade güçlü bir ifadedir ve ispat ister.

::: pitfall pit:ctr-drawing (Ortak bir nokta gösteriyor gibi görünen çizim)
Bir kurşun kalem çizgisi yaklaşık 0.3 mm kalınlığındadır. Üç doğru bir noktayı 0.1 mm ıskalayabilir ve kâğıt üzerinde yine de tek bir noktadan geçiyor gibi görünebilir. $AB = 7$ cm, $BC = 8$ cm ve $CA = 9$ cm olan bir üçgen çizin. $BC$'nin orta noktası $D$'yi, $CA$'nın orta noktası $E$'yi ve $AB$ üzerinde $AF = 3.6$ cm olan $F$ noktasını işaretleyin. $AD$, $BE$ ve $CF$ doğru parçaları tek bir noktada kesişiyor gibi görünür. Kesişmezler: kenarları 1 mm'den kısa küçük bir üçgen oluştururlar. $AF = 3.5$ cm olursa @thm:ctr-centroid gereği kesişirler. Bir çizim bir teorem düşündürür. Onu yalnızca bir ispat karara bağlar.
:::

## Yöntem

Bu bölümdeki her ispat aynı biçimdedir.

::: remark rem:ctr-method (Üç doğrunun noktadaş olduğu nasıl ispatlanır)
Üç doğru $\ell$, $m$ ve $n$ olsun. Önce $\ell$ ile $m$'nin bir $P$ noktasında kesiştiğini gösterin. Sonra $P$'nin $n$ üzerinde olduğunu gösterin. İkinci adım için $n$'nin noktalarını betimleyen bir özellik kullanın. $n$ bir orta dikme ise $P$'nin doğru parçasının iki ucundan eşit uzaklıkta olduğunu gösterin. $n$ bir açıortay ise $P$'nin kollardan eşit uzaklıkta olduğunu gösterin. Sonra Bölüm 4'teki teoremler $P$'yi $n$ üzerine koyar.
:::

İlk adım kolayca unutulur. Bir şekilde iki doğru kesişiyor gibi görünür, ama yalnızca paralel değillerse kesişirler ve bir ispatta bunun bir gerekçesi gerekir. Bir üçgenin köşelerinden çıkan doğrularda ayrıca bunların üçgenin içinde kesiştiğini de bilmek isteriz. Sonraki iki lemma bunu verir. Yalnızca Bölüm 1'deki aksiyomları, Pasch teoremi (@exr:prf-pasch) aracılığıyla kullanırlar. İlk okumada bunları kabul edip ispatlarına sonra dönebilirsiniz.

## Üçgenin içindeki doğrular üzerine iki lemma

İlk lemma, bir açının içindeki bir ışının, iki kolu birleştiren her doğru parçasını kestiğini söyler.

::: lemma lem:ctr-crossbar (Bir açının iç bölgesindeki ışın)
$ABC$ bir üçgen ve $D$, $\angle BAC$'nın iç bölgesinde bir nokta olsun. O zaman $AD$ ışını, $BC$ doğru parçasını $B$ ile $C$ arasındaki bir noktada keser.
:::

::: proof
Cetvel aksiyomuna göre $AC$ doğrusu üzerinde, $A$ noktası $C$ ile $E$ arasında kalacak biçimde bir $E$ noktası vardır. $AD$ doğrusu, $BCE$ üçgeninin $CE$ kenarını $A$'da keser. Doğru $B$, $C$ ya da $E$'den geçmez: $D$ noktası $AB$ ve $AC$ doğruları üzerinde değildir, bu yüzden $AD$ doğrusu ikisinden de farklıdır. Pasch teoremine göre $AD$ doğrusu $BC$ kenarını ya da $BE$ kenarını bir $X$ noktasında keser.

$X$'in $BE$ kenarı üzerinde olduğunu varsayalım. O zaman $X \ne E$ olur, çünkü $AD$ doğrusu $AC$ doğrusunu yalnızca $A$'da keser. @lem:prf-ray-one-side lemmasını $AC$ doğrusu üzerindeki $E$ noktasında uygularsak $X$ noktası $AC$ doğrusunun $B$'yi içeren tarafındadır. $D$ noktası da o taraftadır, bu yüzden $X$, $AD$ ışını üzerindedir. $E$ noktası $AC$'nin zıt ışını üzerindedir, bu yüzden aynı lemmanın $A$'daki uygulamasına göre $AB$ doğrusunun $C$'den farklı tarafındadır. Lemmanın $B$'deki uygulamasına göre $BE$ doğru parçasının $X$ noktası da o taraftadır. Ama $AD$ ışını $AB$ doğrusunun $C$'yi içeren tarafında kalır. Bu bir çelişkidir.

O hâlde $X$, $BC$ kenarı üzerindedir ve $X \ne B, C$ olur. @lem:prf-ray-one-side lemmasının $B$'deki uygulamasına göre $X$ noktası $AB$ doğrusunun $C$'yi içeren tarafındadır, $AD$ ışınının noktaları da öyledir. Zıt ışının noktaları öbür taraftadır. Demek ki $X$, $AD$ ışını üzerindedir.
:::

$ABC$ üçgeninin $B$ açısının açıortayı, $\angle ABC$'nın iç bölgesinde bir ışındır. Lemmaya göre karşı kenar $AC$'yi $A$ ile $C$ arasındaki bir noktada keser. Bölüm 6'daki açıortay teoremi (@thm:smr-angle-bisector) bu bilgiyi ispatsız kullanmıştı.

İkinci lemma, iki köşeden karşı kenarlara çizilen iki doğru parçasının kesiştiğini söyler (@fig:ctr-cevians).

::: lemma lem:ctr-cevians-cross (İki köşeden çıkan iki doğru parçası kesişir)
$ABC$ bir üçgen, $D$ noktası $A$ ile $C$ arasında ve $E$ noktası $A$ ile $B$ arasında olsun. O zaman $BD$ ve $CE$ doğru parçaları, hem $B$ ile $D$ arasında hem de $C$ ile $E$ arasında olan bir $I$ noktasında kesişir. $I$ noktası $\angle BAC$'nın iç bölgesindedir.
:::

::: figure fig:ctr-cevians {fig=s16-ctr-cevians width=0.49}
$D$, $AC$ kenarı üzerinde ve $E$, $AB$ kenarı üzerindedir. $BD$ ve $CE$ doğru parçaları üçgenin içindeki $I$ noktasında kesişir.
:::

::: proof
$CE$ doğrusu, $ABD$ üçgeninin $AB$ kenarını $E$'de keser. Doğru $A$ ya da $B$'den geçmez, çünkü $AB$ doğrusunu yalnızca $E$'de keser. $D$'den de geçmez, çünkü $AC$ doğrusunu yalnızca $C$'de keser. Pasch teoremine göre $AD$ kenarını ya da $BD$ kenarını keser. $AD$ kenarı, $CE$ doğrusunu yalnızca $C$'de kesen $AC$ doğrusu üzerindedir ve $C$ noktası $A$ ile $D$ arasında değildir. O hâlde $CE$ doğrusu $BD$ doğru parçasını, $B$ ile $D$ arasındaki bir $I$ noktasında keser.

Aynı akıl yürütmeyi $ACE$ üçgeni ve $BD$ doğrusu için yürütürsek $BD$ doğrusu üzerinde $C$ ile $E$ arasında bir $I'$ noktası buluruz. $I$ ve $I'$ noktalarının ikisi de farklı doğrular olan $BD$ ve $CE$ üzerindedir. @thm:prf-lines-meet-once gereği $I = I'$ olur.

Son iddia için, $D$ noktası $AB$ doğrusunun $C$'yi içeren tarafındadır (@lem:prf-ray-one-side) ve $DI$ doğru parçası $AB$ doğrusunu kesmez. Bu yüzden $I$ noktası $AB$ doğrusunun $C$'yi içeren tarafındadır. Aynı biçimde $I$, $C$ ile $E$ arasında olduğundan $AC$ doğrusunun $B$'yi içeren tarafındadır. @def:prf-angle gereği $I$, $\angle BAC$'nın iç bölgesindedir.
:::

::: check chk:ctr-concurrent
1. Üç doğru veriliyor ve hiçbiri diğerlerine paralel değil. Bu doğrulardan en az ikisinin üzerinde bulunan kaç nokta olabilir?
2. @rem:ctr-method içinde, $\ell$ ile $m$ üzerindeki $P$ noktasının $n$ üzerinde olduğunu yalnızca bir çizimde göstermek neden yetmez?
3. $ABC$ üçgeninde $E$, $AB$'nin orta noktası ve $D$, $AC$'nin orta noktasıdır. $BD$ ve $CE$ doğru parçaları neden kesişir?
4. Hilbert sisteminde Pasch'ın ifadesi bir aksiyomdur. Bölüm 1 onu bu kitabın hangi aksiyomundan ispatladı?
:::
