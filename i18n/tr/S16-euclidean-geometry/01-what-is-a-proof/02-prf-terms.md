---
title: Tanımsız terimler, tanımlar ve ilk aksiyom
source: content/S16-euclidean-geometry/01-what-is-a-proof/02-prf-terms.md
source_hash: "a354fe61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tanım, yeni bir sözcüğü daha eski sözcüklerle açıklar. Bir doğru parçasının orta noktası, doğru parçasının iki ucuna eşit uzaklıkta olan bir noktasıdır: bu tanım nokta, doğru parçası ve uzaklık sözcüklerini kullanır. Bu sözcükleri de tanımlarsak daha eski sözcüklere ihtiyaç duyarız ve bu böyle sürer. Bir sözlükte de aynı sorun vardır: her sözcüğü başka sözcüklerle tanımlar ve sonunda dönüp dolaşıp başladığı yere gelir.

Geometri bu zinciri en başta durdurur. Birkaç sözcük hiç tanımlanmaz. Bunların her birine **tanımsız terim** deriz. Bu kitabın tanımsız terimleri *nokta*, *doğru*, *uzaklık* ve *açı ölçüsü*dür. Bir noktanın ya da bir doğrunun ne olduğunu söylemeyiz. Bunun yerine aksiyomlar noktaların ve doğruların nasıl davrandığını söyler ve bunlar hakkında kullandığımız her bilgi bir aksiyomdan ya da bir teoremden gelmelidir. Bir noktayı küçük bir benek, bir doğruyu ince bir çizgi olarak çizmek göze yardım eder ama bir tanım değildir.

## İyi tanımlar

Diğer bütün sözcükler tanımlanır ve iyi bir tanımın üç özelliği vardır.

1. Yalnızca tanımsız terimleri ve kendisinden önce tanımlanmış sözcükleri kullanır.
2. Kesindir: her nesne için sözcüğün o nesneye uygulanıp uygulanmadığına karar verebiliriz.
3. Ne çok geniştir ne de çok dardır: kastettiğimiz nesneleri kapsar ve yalnızca onları kapsar.

::: example ex:prf-bad-definitions (Tanımları sınamak)
“Kare, dört kenarı eşit olan bir dörtgendir.” Bu tanım çok geniştir. $60^\circ$'lik bir açısı olan bir eşkenar dörtgenin dört kenarı eşittir ve bu dörtgen kare değildir. Daha iyi bir tanım: kare, dört kenarı eşit ve dört açısı dik olan bir dörtgendir.

“Çember, yuvarlak bir şekildir.” Bu tanım kesin değildir: “yuvarlak” sözcüğü tanımlanmamıştır ve bir elips de yuvarlaktır. İyi bir tanım: merkezi $O$ ve yarıçapı $r > 0$ olan çember, $OP = r$ koşulunu sağlayan bütün $P$ noktalarının kümesidir.

“Dik açı $90^\circ$'lik bir açıdır.” Açıların ölçüsü aksiyomlara girdikten sonra bu iyi bir tanımdır (@sec:prf-angles kısmındaki Aksiyom 4).
:::

Bir tanım iki yönde işler. Çemberin tanımı iki şey söyler: çemberin her noktası için $OP = r$ olur ve $OP = r$ olan her nokta çemberin üzerindedir. Bir ispatta bir tanımı iki yönde de kullanabilirsiniz. @sec:prf-converse buna yeniden döner.

## İlk aksiyom

İlk aksiyomumuz noktalar ve doğrular hakkındadır. Öklid'in birinci postülatının söylediğini söyler: iki nokta arasına bir doğru çizilebilir.

::: definition def:prf-axiom-incidence (Aksiyom 1: noktalar ve doğrular)
(a) Birbirinden farklı herhangi iki nokta için, ikisini de içeren tek bir doğru vardır.

(b) Her doğru en az iki nokta içerir.

(c) Aynı doğru üzerinde olmayan üç nokta vardır.
:::

Doğruyu kastettiğimiz açık olduğunda, $A$ ve $B$ noktalarından geçen doğruyu $AB$ ile yazarız ve metin “$AB$ doğrusu” der. (a) maddesi, $AB$ doğrusunun var olduğunu ve yalnızca bir tane olduğunu söyler.

::: definition def:prf-collinear (Doğrusal noktalar)
Hepsini içeren bir doğru varsa bu noktalar **doğrusal**dır.
:::

Birbirinden farklı iki nokta, Aksiyom 1'in (a) maddesi gereği her zaman doğrusaldır. Üç nokta için bu şart değildir: (c) maddesi, doğrusal olmayan üç nokta olduğunu söyler.

::: example ex:prf-four-points (Dört noktadan geçen doğrular)
$A$, $B$, $C$ ve $D$, herhangi üçü doğrusal olmayan dört nokta olsun. Bu noktalardan ikisini içeren kaç doğru vardır? Aksiyom 1 gereği her nokta çifti tek bir doğru verir. 6 çift vardır: $AB$, $AC$, $AD$, $BC$, $BD$ ve $CD$. İki çift aynı doğruyu verebilir mi? $AB$ ve $AC$ doğruları aynı olsaydı $A$, $B$ ve $C$ bir doğru üzerinde olurdu ve buna izin yoktur. Aynı biçimde, 6 doğrudan hiçbir ikisi aynı değildir, bu yüzden tam 6 doğru vardır.
:::

Aksiyom 1 zayıftır. Tuhaf bir dünya bu aksiyoma uyar: 3 nokta $A$, $B$, $C$ ve 3 doğru vardır; her doğru $\{A, B\}$, $\{B, C\}$, $\{C, A\}$ çiftlerinden biridir. Herhangi iki nokta tek bir doğru üzerindedir, her doğrunun iki noktası vardır ve bu üç nokta aynı doğru üzerinde değildir. Bu yüzden Aksiyom 1'den bir doğrunun üçüncü bir noktası olduğunu bile ispatlayamayız. Sonraki aksiyomlar böyle dünyaları dışarıda bırakır: Aksiyom 2'deki cetvel her doğrunun üzerine sonsuz sayıda nokta koyar.

::: check chk:prf-terms
1. Bu kitabın dört tanımsız terimini yazın.
2. “Dikdörtgen, iki açısı dik olan bir dörtgendir.” Bu tanım çok geniş mi, çok dar mı? Bir şekil çizin.
3. Herhangi üçü doğrusal olmayan beş nokta veriliyor. Bunlardan ikisini içeren kaç doğru vardır?
:::
