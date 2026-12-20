---
title: Kenarlar ve açılar
source: content/S12-geometry-and-transformations/03-ruler-and-compass/03-ruc-sides-and-angles.md
source_hash: "6d080fe7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç kenar bir üçgeni belirler. Ama bir plan çoğu zaman açıları da verir. Bu kısımda bir açıyı kopyalayacak, sonra kenarlardan ve açılardan üçgenler çizeceksiniz.

## Bir açıyı kopyalamak

Köşesi $O$ olan bir açınız ve bir $P$ noktasından başlayan bir ışınınız var. $P$ noktasında, ışını bir kolu olacak şekilde aynı büyüklükte bir açı istiyorsunuz. @fig:ruc-copy-angle çizimi gösteriyor.

::: figure fig:ruc-copy-angle {fig=s12-ruc-copy-angle width=0.85}
(a) O merkezli bir yay, verilen açının kollarını A ve B noktalarında keser. (b) Aynı yay, P merkezli olarak ışını A' noktasında keser. Merkezi A' ve yarıçapı AB olan bir yay ilk yayı B' noktasında keser. P'den çıkıp B' noktasından geçen ışın kopyayı oluşturur.
:::

::: example ex:ruc-copy-angle (Bir açıyı kopyalayın)
Adım 1. Merkezi $O$ olan ve verilen açının iki kolunu da kesen bir yay çizin. Kesişme noktalarına $A$ ve $B$ deyin.

Adım 2. Açıklığı koruyun. Aynı yayı merkezi $P$ olacak şekilde, ışını kesecek biçimde çizin. Kesişme noktasına $A'$ deyin.

Adım 3. Pergeli $AB$ uzunluğuna açın. Pergelin ucunu $A'$ üzerine koyun ve Adım 2'deki yayı kesin. Kesişme noktasına $B'$ deyin.

Adım 4. $P$'den çıkıp $B'$ noktasından geçen ışını çizin. $A'PB'$ açısı kopyadır.
:::

Bu neden işe yarar? $OAB$ ve $PA'B'$ üçgenlerine bakın. $OA$, $OB$, $PA'$ ve $PB'$ kenarlarının hepsi ilk yayın yarıçapı kadardır. $AB$ ve $A'B'$ kenarları Adım 3'teki uzunluktadır. Yani iki üçgenin üç kenarı da aynıdır.

@sec:ruc-three-sides içinde üç kenarın bir üçgeni belirlediğini gördünüz. Bölüm 5, üç kenarı aynı olan iki üçgenin açılarının da aynı olduğunu ispatlar (@thm:cng-sss). Bu yüzden $P$'deki açı, $O$'daki açıya eşittir. O zamana kadar kopyanızı açıölçerle kontrol edin.

::: proposition prop:ruc-copy-angle (Kopya aynı büyüklüktedir)
@ex:ruc-copy-angle içindeki çizimde $A'PB'$ açısı $AOB$ açısına eşittir.
:::

## İki kenar ve aralarındaki açı

Bir üçgenin iki kenarını ve bu kenarların kesiştiği köşedeki açıyı bildiğinizi düşünün. Örneğin $AB = 5$ cm, $AC = 4$ cm ve $A$'daki açı $50^\circ$ olsun. $A$'daki açı verilen iki kenarın arasındadır. @fig:ruc-sas-asa (a) üçgeni gösteriyor.

::: figure fig:ruc-sas-asa {fig=s12-ruc-sas-asa width=0.95}
(a) 5 cm ve 4 cm uzunluğunda iki kenar ve aralarında 50 derecelik açı. (b) 6 cm uzunluğunda bir kenar ve uçlarında 40 ve 70 derecelik açılar. Her durumda tek bir üçgen vardır.
:::

::: example ex:ruc-sas (İki kenar ve aralarındaki açı)
Adım 1. $AB = 5$ cm çizin.

Adım 2. $A$'da, kollarından biri $AB$ olacak şekilde $50^\circ$ açı yapın. Verilen bir açıyı @ex:ruc-copy-angle içindeki gibi kopyalayın. Açı sayıyla verilmişse açıölçer kullanın.

Adım 3. Yeni kol üzerinde $A$'dan başlayarak 4 cm uzunluğunu ayırın. Ucuna $C$ deyin.

Adım 4. $BC$ doğru parçasını çizin.
:::

Her adımın tek bir sonucu vardır; yalnızca açıyı $AB$'nin hangi tarafına çizdiğiniz değişir. Yani yansımayı saymazsak tek bir üçgen vardır. Üçüncü kenar $BC$ yaklaşık 3.9 cm çıkar.

## Bir kenar ve iki açı

Şimdi bir kenarı ve iki ucundaki açıları bildiğinizi düşünün. Örneğin $AB = 6$ cm, $A$'daki açı $40^\circ$ ve $B$'deki açı $70^\circ$ olsun. $AB$'yi çizin. $A$'da $40^\circ$'lik açıyı, $B$'de $70^\circ$'lik açıyı, ikisi de $AB$'nin aynı tarafında olacak şekilde kopyalayın. İki yeni kol, @fig:ruc-sas-asa (b)'deki gibi $C$ noktasında kesişir.

Kollar yalnızca iki açının toplamı $180^\circ$'den küçükse kesişir. Bölüm 2'ye göre üçüncü açı $180^\circ - 40^\circ - 70^\circ = 70^\circ$'dir. Verilen iki açının toplamı $180^\circ$ ya da daha fazlaysa kollar o tarafta kesişmez ve üçgen yoktur.

::: example ex:ruc-asa (Bir kenar ve iki açı)
$AB = 6$ cm, $A$'da $40^\circ$ ve $B$'de $70^\circ$ açısı olan bir üçgen çizin. $AC$'yi ölçün.

Kollar $C$ noktasında kesişir. $B$ ve $C$'deki açıların ikisi de $70^\circ$'dir ve cetvel $AC = 6$ cm verir, yani $AB$'nin uzunluğunu. Bölüm 5, iki eşit açının her zaman iki eşit kenar verdiğini ispatlar (@thm:cng-base-angles-converse).
:::

## İki kenar ve aralarında olmayan bir açı

Son durum, iki kenar ve bir açı durumuna benzer ama farklı davranır. $A$'daki açı $30^\circ$, $AB = 6$ cm olsun ve $BC$ verilmiş bir uzunlukta olsun. $A$'daki açı, $AB$ ve $BC$ kenarlarının arasında değildir.

$A$'da $30^\circ$'lik açıyı çizin ve $AB = 6$ cm uzunluğunu bir kola ayırın. $C$ noktası öbür kolun üzerinde olmalı ve $B$'ye uzaklığı verilen uzunluk olmalıdır. Yani $C$, öbür kolun $B$ merkezli bir çemberle kesişme noktasıdır. @fig:ruc-ssa neler olabileceğini gösteriyor.

::: figure fig:ruc-ssa {fig=s12-ruc-ssa width=0.95}
A'daki açı 30 derece ve AB = 6 cm. (a) BC = 4 cm iken B merkezli çember kolu C ve C' noktalarında iki kez keser. (b) BC = 3 cm iken kola bir kez, dik açıyla değer. (c) BC = 2 cm iken kola ulaşmaz.
:::

- $BC = 4$ cm ise çember kolu iki kez keser. $ABC$ ve $ABC'$ üçgenlerinin ikisinde de $A$'da $30^\circ$ açı, $AB = 6$ cm ve 4 cm uzunluğunda üçüncü bir kenar vardır. Ama şekilleri farklıdır: $C$'deki açı geniş, $C'$'deki açı dardır.
- $BC = 3$ cm ise çember kola bir kez değer ve $C$'deki açı dik açıdır. Tek bir üçgen vardır.
- $BC = 2$ cm ise çember kola ulaşmaz. Üçgen yoktur.
- $BC$ 6 cm ya da daha fazlaysa çember kolu, dikme ayağının ötesinde bir kez keser. Çemberin doğruyla öbür kesişimi $A$'dadır ya da $A$'nın gerisindedir, bu yüzden bir üçgenin köşesi değildir. Tek bir üçgen vardır.

::: pitfall pit:ruc-ssa (İki kenar ve başka bir açı bir üçgeni belirlemez)
Bir öğrenci şöyle der: “İki kenarı ve bir açıyı biliyorum, o hâlde üçgeni biliyorum.” Bu yalnızca açı iki kenarın arasındaysa doğrudur. Açı verilen kenarlardan birinin karşısındaysa iki üçgen ya da bir üçgen olabilir, hiç üçgen olmayabilir de. Her zaman çemberi çizin ve çemberin kol üzerindeki kesişimlerini sayın.
:::

Tablo bu bölümün dört durumunu özetler.

| Verilen parçalar | Kaç üçgen |
| --- | --- |
| üç kenar | en uzun kenar diğerlerinin toplamından küçükse bir, değilse hiç |
| iki kenar ve aralarındaki açı | bir |
| bir kenar ve uçlarındaki açılar | iki açının toplamı $180^\circ$'den küçükse bir, değilse hiç |
| iki kenar ve aralarında olmayan bir açı | iki, bir ya da hiç |

Burada “bir”, tek bir şekil ve büyüklük demektir. Yine de onu ilk doğru parçasının her iki tarafına da çizebilirsiniz.

::: check chk:ruc-sides-angles
1. Bir açıyı kopyalarken hangi iki üçgenin üç kenarı aynıdır?
2. Bir kenarı 5 cm olan ve uçlarındaki açıları $100^\circ$ ile $85^\circ$ olan bir üçgen çizebilir misiniz? Neden?
3. $A$'daki açı $30^\circ$ ve $AB = 6$ cm. $BC = 5$ cm olan kaç tane $ABC$ üçgeni vardır?
:::
