---
title: Araçlar
source: content/S12-geometry-and-transformations/03-ruler-and-compass/01-ruc-tools.md
source_hash: "e348dff5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de cetvel, gönye ve açıölçerle çizim yaptınız ve uzunlukları ile açıları işaretlerinden okudunuz. Her okumada küçük bir hata vardır. Bu bölümde iki aracı daha sıkı bir biçimde kullanacağız.

## İki araç ve iki hamle

İlk araç işaretsiz cetveldir: işaretlerini kullanmadığımız bir cetvel. İkinci araç bir pergeldir. İngilizcede S7 ona “compass” demişti. İki bacağı vardır: birinin ucu sivridir, öbüründe kalem vardır. İngilizcede bu kitap, ön kısımda olduğu gibi “compasses” der; Türkçede ikisi de “pergel”dir.

Her araç bir hamle yapar. Bu hamleler @fig:ruc-tools içinde gösterilmiştir.

::: figure fig:ruc-tools {fig=s12-ruc-tools width=0.8}
(a) İşaretsiz cetvel, elinizde olan iki noktadan geçen doğruyu çizer. (b) Pergel, merkezi O olan ve A noktasından geçen çemberi çizer. B ve C gibi bu çemberin her noktası O'ya A kadar uzaktır.
:::

- İşaretsiz cetvelle, elinizde olan iki noktadan geçen doğruyu çizersiniz. Doğrunun yalnızca bir parçasını da çizebilirsiniz, örneğin iki nokta arasındaki doğru parçasını.
- Pergelle, sivri ucu elinizde olan bir noktaya koyarsınız, bacakları elinizde olan bir uzunluğa kadar açarsınız ve bir çember ya da çemberin bir parçasını çizersiniz.

Çemberin bir parçasına yay denir. Kâğıt üzerinde çoğu zaman, kesişme beklediğiniz yerin yakınında yalnızca kısa bir yay çizersiniz.

Yeni noktaları yalnızca tek bir yolla elde edersiniz: doğrularınızdan ya da çemberlerinizden ikisinin kesiştiği yerde. Bir noktayı “göz kararı” işaretleyemezsiniz ve bir uzunluğu ya da açıyı bir ölçekten okuyamazsınız.

::: definition def:ruc-construction (Cetvel ve pergelle çizim)
**Cetvel ve pergelle çizim** bir adımlar listesidir. Her adım, elimizde olan iki noktadan geçen bir doğru ya da merkezi ve yarıçapı elimizde olan bir çember çizer. Yeni noktalar bu doğruların ve çemberlerin kesişimleridir.
:::

Gerçek bir çizimde hata vardır, çünkü kalemin bir kalınlığı vardır ve el biraz oynar. Bir çizim başka bir anlamda kesindir. Her adım kusursuz çizilseydi sonuç kesin olurdu. Bu yüzden bir çizimin neden işe yaradığını sorduğumuzda, kâğıdınız hakkında değil, kusursuz çizim hakkında akıl yürütürüz.

## Çember ve noktaları

Bu bölümdeki her çizim S7'den bir bilgiye dayanır. Çember, [[centre-of-circle|merkezinden]] bir [[radius|yarıçap]] kadar uzakta olan bütün noktaların kümesidir. Yani pergel bir uzunluğu taşır. Kalem hangi noktayı çizerse çizsin, bu noktanın merkeze uzaklığı pergelin açıklığıdır.

::: proposition prop:ruc-circle-test (Üzerinde, içinde ya da dışında)
Bir çemberin merkezi $O$, yarıçapı $r$ olsun ve $P$ bir nokta olsun. O zaman $OP = r$ ise $P$ çemberin üzerindedir, $OP < r$ ise çemberin içindedir, $OP > r$ ise çemberin dışındadır.
:::

Her çizimde birinci durumu iki yönde kullanırız. Bir nokta çemberin üzerindeyse merkeze uzaklığı $r$'dir. Merkeze uzaklığı $r$ ise çemberin üzerindedir.

## Bir doğru parçasını kopyalamak

İlk iş bir uzunluğu kopyalamaktır. Elinizde bir $AB$ doğru parçası var ve başka bir doğru üzerinde, bir $P$ noktasından başlayan aynı uzunlukta bir doğru parçası istiyorsunuz. @fig:ruc-copy-segment iki adımı gösteriyor.

::: figure fig:ruc-copy-segment {fig=s12-ruc-copy-segment width=0.8}
(a) Pergelin ucunu A'ya koyun ve kalem B'ye gelene kadar açın. (b) Açıklığı değiştirmeden ucu P'ye koyun ve doğruyu Q'da kesen bir yay çizin.
:::

::: example ex:ruc-copy-segment (Bir doğru parçasını kopyalayın)
$AB$ doğru parçasını, bir doğrunun $P$ noktasından başlayarak o doğru üzerine kopyalayın.

Adım 1. Pergelin ucunu $A$'ya koyun ve kalem $B$'ye değene kadar açın.

Adım 2. Açıklığı koruyun. Ucu $P$'ye koyun ve doğruyu kesen bir yay çizin. Kesişime $Q$ deyin.

Neden işe yarar: yay, merkezi $P$ ve yarıçapı $AB$ olan çemberin bir parçasıdır. $Q$ noktası bu çemberin üzerindedir, bu yüzden $PQ = AB$.
:::

Kopyalarla uzunlukları toplayabilir ve çıkarabilirsiniz. Toplamak için $AB$'yi $P$'den $Q$'ya kopyalayın, sonra $CD$'yi $Q$'dan başlayarak aynı doğru üzerinde, $P$'den uzağa doğru kopyalayın. Yeni uç $R$, $PR = AB + CD$ verir. Çıkarmak için $CD$'yi $Q$'dan $P$'ye doğru geriye kopyalayın. O zaman $CD$ daha kısa uzunluksa, $P$'den yeni uca olan uzaklık $AB - CD$ olur.

Aynı yolla bir uzunluğun iki katını çizebilirsiniz. Ama bir uzunluğu henüz ikiye bölemezsiniz. Bunun için @sec:ruc-bisectors içindeki orta nokta çizimi gerekir.

::: pitfall pit:ruc-opening (Açıklığı değiştirmeyin)
Pergel bir uzunluğu ancak açıklığı birinci noktadan ikinci noktaya kadar aynı kalırsa kopyalar. Pergeli üstünden tutun ve bacaklara bastırmayın. Gevşek bir pergel kaldırdığınızda biraz kapanabilir ve sonraki her adım bu hatayı taşır.
:::

Bu bölümdeki birçok problem “5 cm” gibi uzunluklar verir. O zaman uzunluğu başta bir kez cetvelden alabilirsiniz. Ondan sonra her adım yalnızca iki hamleyi kullanır.

::: check chk:ruc-tools
1. Bir çemberin merkezi $O$ ve yarıçapı 4 cm. $P$, $Q$ ve $R$ noktaları için $OP = 4$ cm, $OQ = 3.5$ cm ve $OR = 5$ cm. Hangi nokta çemberin üzerinde, hangisi içinde, hangisi dışındadır?
2. Elinizde 3 cm'lik ve 5 cm'lik birer doğru parçası var. 8 cm'lik bir doğru parçasını ve 2 cm'lik bir doğru parçasını nasıl çizersiniz?
3. Bir doğrunun “bitmesi gerektiğini” düşündüğünüz yere neden yeni bir nokta koyamazsınız?
:::
