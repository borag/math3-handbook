---
title: Dikmeler, özel açılar ve paraleller
source: content/S12-geometry-and-transformations/03-ruler-and-compass/05-ruc-perpendiculars.md
source_hash: "99f0fa0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de dikmeleri ve paralelleri gönye ile, açıları açıölçerle çizdiniz. Şimdi bunları cetvel ve pergelle, orta dikme ve eşkenar üçgenle çizeceksiniz.

## Bir doğrunun üzerindeki noktada dikme

Bir doğru ve üzerinde bir $P$ noktası var. $P$'den geçen ve bu doğruya dik olan doğruyu çizmek istiyorsunuz. @fig:ruc-perpendiculars (a) çizimi gösteriyor.

::: figure fig:ruc-perpendiculars {fig=s12-ruc-perpendiculars width=0.95}
(a) Doğru üzerindeki P noktası merkezli bir çember doğruyu A ve B noktalarında keser. A ve B merkezli yaylar C noktasında kesişir ve PC doğrusu verilen doğruya diktir. (b) Doğru dışındaki P noktası merkezli bir yay doğruyu A ve B noktalarında keser. A ve B merkezli yaylar öbür tarafta D noktasında kesişir ve PD doğrusu verilen doğruyu F noktasında dik açıyla keser.
:::

::: example ex:ruc-perp-at-point (Doğrunun bir noktasında dikme)
Adım 1. Merkezi $P$ olan ve doğruyu iki noktada kesen bir çember çizin. Kesişim noktalarına $A$ ve $B$ deyin.

Adım 2. Pergeli $PA$'dan daha fazla açın. Bu yarıçapla $A$ ve $B$ merkezli, doğrunun üstünde bir $C$ noktasında kesişen yaylar çizin.

Adım 3. $PC$ doğrusunu çizin.
:::

Neden işe yarar: $PA = PB$, çünkü ikisi de Adım 1'deki çemberin yarıçapıdır. Yani $P$, $AB$'nin orta noktasıdır. Ayrıca Adım 2'deki yayların yarıçapı aynı olduğu için $CA = CB$ olur. @prop:ruc-equidistant uyarınca hem $P$ hem $C$, $AB$'nin orta dikmesi üzerindedir. Bu yüzden $PC$ doğrusu bu orta dikmedir ve $AB$ doğrusuna $P$'de diktir.

## Doğrunun dışındaki bir noktadan dikme

Şimdi $P$ noktası doğru üzerinde değil. $P$'den geçen ve bu doğruya dik olan doğruyu çizmek istiyorsunuz. Bu doğrunun dikme ayağı $F$, doğrunun $P$'ye en yakın noktasıdır ve $PF$ uzunluğu $P$'nin doğruya uzaklığıdır.

::: example ex:ruc-perp-from-point (Doğrunun dışındaki bir noktadan dikme)
Adım 1. Merkezi $P$ olan ve doğruyu iki noktada kesen bir yay çizin. Kesişim noktalarına $A$ ve $B$ deyin.

Adım 2. $A$ ve $B$ merkezli, aynı yarıçaplı ve doğrunun öbür tarafında bir $D$ noktasında kesişen yaylar çizin.

Adım 3. $PD$ doğrusunu çizin. Bu doğru, verilen doğruyu $F$ dikme ayağında dik açıyla keser.
:::

Gerekçe öncekiyle aynıdır. Adım 1'deki yayın yarıçapları olduğu için $PA = PB$, Adım 2 gereği de $DA = DB$ olur. Yani $P$ ve $D$ ikisi de $AB$'nin orta dikmesi üzerindedir ve $PD$ doğrusu bu orta dikmedir. @fig:ruc-perpendiculars (b) sonucu gösteriyor.

Bölüm 1, bir doğrunun bir noktasında yalnızca bir dikme olduğunu gösterir. Bölüm 2, bir noktadan doğruya yalnızca bir dikme olduğunu gösterir. Yani her çizim tek dikmeyi verir.

## Özel açılar

Bu bölümdeki çizimlerle bazı açıları açıölçer olmadan tam olarak çizebilirsiniz. @fig:ruc-special-angles bunlardan üçünü gösteriyor.

::: figure fig:ruc-special-angles {fig=s12-ruc-special-angles width=0.95}
(a) ABC eşkenar üçgeninin köşesi 60 derece verir. (b) Bu açının açıortayı AD, 30 derece verir. (c) Bir dik açının açıortayı AD, 45 derece verir.
:::

- $90^\circ$: @ex:ruc-perp-at-point içindeki gibi bir doğrunun bir noktasında dikme çizin.
- $60^\circ$: @prop:ruc-equilateral içindeki gibi bir $AB$ doğru parçası üzerinde eşkenar üçgen çizin. Bölüm 2 gereği her açısı $60^\circ$'dir. Uygulamada yalnızca $A$ merkezli ve $B$'den geçen bir yay ile $B$ merkezli aynı yarıçaplı kısa bir yay çizersiniz ve $A$'yı kesişim noktası $C$ ile birleştirirsiniz.
- $30^\circ$: $60^\circ$'lik bir açının açıortayını çizin.
- $45^\circ$: $90^\circ$'lik bir açının açıortayını çizin.

Bunlardan toplayarak, çıkararak ve yarıya bölerek daha fazla açı elde edersiniz. Yan yana iki $60^\circ$'lik açı $120^\circ$ yapar. $60^\circ$'lik bir açı ile yanındaki $90^\circ$'lik açı $150^\circ$ yapar. $30^\circ$'yi yarıya bölmek $15^\circ$ verir ve $60^\circ + 15^\circ = 75^\circ$ olur.

::: example ex:ruc-75-triangle (Açıları 75 derece, 60 derece ve 45 derece olan üçgen)
Açıölçer kullanmadan, $AB$ kenarı 6 cm, $A$'daki açısı $60^\circ$ ve $B$'deki açısı $45^\circ$ olan bir üçgen çizin.

Adım 1. Bir doğru üzerinde $AB = 6$ cm çizin.

Adım 2. $A$'da, $AB$ üzerindeki eşkenar üçgenin yaylarıyla $60^\circ$ çizin.

Adım 3. $B$'de, $A$'daki açıyla aynı tarafta $AB$'ye dikme çizin. Sonra bu dikme ile $BA$ arasındaki dik açının açıortayını çizin. Bu, $B$'de $45^\circ$ verir.

Adım 4. İki yeni kol $C$'de kesişir. $C$'deki açı $180^\circ - 60^\circ - 45^\circ = 75^\circ$'dir.
:::

Her açı bu yolla çizilemez. $60^\circ$'nin üçte biri olan $20^\circ$'lik bir açı cetvel ve pergelle çizilemez. İspat, bu kitabın çok ötesinde bir cebir ister ve bu bölümün notları onun hikâyesini anlatır.

## Bir noktadan geçen paralel

Bir $l$ doğrusu ve üzerinde olmayan bir $P$ noktası var. $P$'den geçen ve $l$'ye [[parallel|paralel]] olan doğruyu çizmek istiyorsunuz. @fig:ruc-parallel, kopyalanmış bir açıyla yapılan bir çizimi gösteriyor.

::: figure fig:ruc-parallel {fig=s12-ruc-parallel width=0.6}
P'den geçen bir doğru l'yi Q'da keser. Q'daki l ile QP arasındaki açı, P'nin öbür tarafında P'ye kopyalanır. Yeni m doğrusu QP doğrusuyla eşit yöndeş açılar yapar, bu yüzden m, l'ye paraleldir.
:::

::: example ex:ruc-parallel (Bir noktadan geçen paralel)
Adım 1. $P$'den geçen ve $l$'yi kesen herhangi bir doğru çizin. Kesişim noktasına $Q$ deyin.

Adım 2. $P$'de, @ex:ruc-copy-angle içindeki gibi, $Q$'daki $l$ ile $QP$ arasındaki açıyı kopyalayın. Kopyayı $QP$ doğrusu üzerinde $P$'nin ötesine, $Q$'daki açıyla $QP$'nin aynı tarafına koyun.

Adım 3. $P$'den geçen yeni kol bir $m$ doğrusunun parçasıdır. Bu doğru $l$'ye paraleldir.
:::

Neden işe yarar: $QP$ doğrusu $l$ ve $m$ doğrularını keser. $Q$'daki açı ile $P$'deki kopyası iki kesişimde aynı konumdadır. Bölüm 1 bunlara yöndeş açılar der. Ayrıca yöndeş açılar eşit olduğunda iki doğrunun paralel olduğunu ispatlar. Bölüm 1, $P$'den geçen ve $l$'ye paralel yalnızca bir doğru olduğunu da gösterir, yani $m$ o paraleldir.

::: check chk:ruc-perpendiculars
1. @ex:ruc-perp-at-point içinde $P$ neden $AB$'nin orta noktasıdır?
2. $120^\circ$'lik bir açıyı nasıl çizersiniz? $135^\circ$'lik açıyı nasıl çizersiniz?
3. @ex:ruc-parallel içinde $Q$'daki açı ile $P$'deki kopyası nasıl açılardır?
:::
