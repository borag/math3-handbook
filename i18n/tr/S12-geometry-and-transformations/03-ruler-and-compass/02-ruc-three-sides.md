---
title: Üç kenardan üçgen
source: content/S12-geometry-and-transformations/03-ruler-and-compass/02-ruc-three-sides.md
source_hash: "9bd39628"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki bahçıvanlar üç uzunluktan bir üçgen yaptı. Kâğıt üzerinde ipler yerine pergelle aynı şeyi yaparsınız ve hangi üç uzunluğun hiç üçgen oluşturmadığını bulursunuz.

## Üç kenar, üç adım

Kenarları 6 cm, 5 cm ve 4 cm olan bir üçgen istediğinizi düşünün. @fig:ruc-sss-steps adımları gösteriyor.

::: figure fig:ruc-sss-steps {fig=s12-ruc-sss-steps width=0.95}
(a) 6 cm'lik AB kenarını çizin. (b) A merkezli, yarıçapı 5 cm olan bir yay çizin. (c) B merkezli, yarıçapı 4 cm olan bir yay çizin. Yaylar C'de kesişir. C'yi A ve B ile birleştirin.
:::

::: example ex:ruc-sss (Kenarları 6 cm, 5 cm ve 4 cm olan bir üçgen)
Adım 1. Bir doğru çizin, üzerinde bir $A$ noktası işaretleyin ve 6 cm'lik uzunluğu $A$'dan doğru boyunca aktarın. Uca $B$ deyin.

Adım 2. Pergeli 5 cm açın. Pergelin ucunu $A$'ya koyun ve doğrunun üstüne bir yay çizin.

Adım 3. Pergeli 4 cm açın. Pergelin ucunu $B$'ye koyun ve birinci yayı kesen bir yay çizin. Kesişme noktasına $C$ deyin.

Adım 4. $AC$ ve $BC$ doğru parçalarını çizin.

Neden işe yarar: $C$, merkezi $A$ ve yarıçapı 5 cm olan çemberin üzerindedir, bu yüzden $AC = 5$ cm. Aynı zamanda merkezi $B$ ve yarıçapı 4 cm olan çemberin üzerindedir, bu yüzden $BC = 4$ cm. $AB = 6$ cm ise Adım 1'den gelir.
:::

Üçgeninizin açılarını açıölçerle ölçün. Yaklaşık $83^\circ$, $56^\circ$ ve $41^\circ$ bulmalısınız ve üçü toplamda $180^\circ$ eder. Bölüm 2 bunu her üçgen için ispatlar.

İki çember iki kez kesişir: bir kez $AB$ doğrusunun üstünde, bir kez altında. @fig:ruc-two-triangles iki kesişimi, $C$ ve $C'$ noktalarını gösteriyor.

::: figure fig:ruc-two-triangles {fig=s12-ruc-two-triangles width=0.55}
Yaylar AB'nin üstünde C noktasında, altında C' noktasında kesişir. ABC ve ABC' üçgenlerinin üç kenarı aynıdır. Kâğıdı AB boyunca katlarsanız biri ötekinin üstüne oturur.
:::

Kâğıdı $AB$ doğrusu boyunca katlarsanız $C'$ noktası $C$'nin üstüne düşer ve iki üçgen birbirini örter. Demek ki ikinci kesişim aynı üçgeni yeni bir yerde verir. Bölüm 4 böyle bir katlamaya yansıma der, Bölüm 5 de üç kenarı aynı olan iki üçgenin açılarının da hep aynı olduğunu ispatlar. Yani üç uzunluk bir üçgenin biçimini ve büyüklüğünü belirler.

## Öklid'in ilk çizimi

Yunan matematikçi Öklid, *Elemanlar*'ı yaklaşık 2300 yıl önce yazdı. İlk çizimi, verilen bir doğru parçası üzerinde üç kenarı eşit bir üçgen kurar [@joyce1996c]. @fig:ruc-equilateral bunu gösteriyor.

::: figure fig:ruc-equilateral {fig=s12-ruc-equilateral width=0.6}
A merkezli ve B'den geçen çember ile B merkezli ve A'dan geçen çember C'de kesişir. AB, BC ve CA kenarlarının uzunluğu aynıdır: iki çemberin yarıçapı.
:::

::: proposition prop:ruc-equilateral (Bir doğru parçası üzerinde eşkenar üçgen)
$AB$ bir doğru parçası olsun. Merkezi $A$ olan ve $B$'den geçen çemberi, merkezi $B$ olan ve $A$'dan geçen çemberi çizin ve $C$, bu çemberlerin kesiştiği bir nokta olsun. O zaman $ABC$ üçgeni eşkenardır.
:::

::: proof
$C$ noktası, merkezi $A$ ve yarıçapı $AB$ olan çemberin üzerindedir. Bu yüzden $AC = AB$. $C$ noktası aynı zamanda merkezi $B$ ve yarıçapı $BA$ olan çemberin üzerindedir. Bu yüzden $BC = BA$. Böylece $AC$, $BC$ ve $AB$ kenarlarının hepsinin uzunluğu $AB$'dir ve $ABC$ üçgeni eşkenardır.
:::

İspat yalnızca çemberin tanımını kullanır ve bunu iki kez yapar. @prop:ruc-equilateral ile açıölçersiz $60^\circ$'lik bir açı elde edersiniz, çünkü eşkenar üçgenin her açısı $60^\circ$'dir. Bölüm 2 bunu ispatlar ve @sec:ruc-perpendiculars bunu kullanır.

## Üçgen olmadığında

Şimdi 2 cm, 3 cm ve 6 cm uzunluklarını deneyin. $AB = 6$ cm çizin, $A$ merkezli yarıçapı 2 cm olan bir yay ve $B$ merkezli yarıçapı 3 cm olan bir yay çizin. Yaylar, @fig:ruc-no-triangle (a)'daki gibi hiç kesişmez. İki kısa kenar birlikte 5 cm eder ve 6 cm'lik açıklığa erişemez.

::: figure fig:ruc-no-triangle {fig=s12-ruc-no-triangle width=0.9}
(a) AB = 6 cm ve yarıçaplar 2 cm ile 3 cm iken çemberler kesişmez. (b) AB = 7 cm ve yarıçaplar 3 cm ile 4 cm iken çemberler AB doğru parçasının T noktasında birbirine değer.
:::

Sonra 3 cm, 4 cm ve 7 cm'yi deneyin. $A$ ve $B$ merkezli çemberler bir $T$ noktasında birbirine değer ve $T$, @fig:ruc-no-triangle (b)'deki gibi $AB$ doğru parçasının üzerindedir. $A$, $T$ ve $B$ noktaları bir doğru üzerindedir. Bu, içinde bir nokta olan 7 cm'lik bir doğru parçasıdır, üçgen değildir.

Bu iki deneme bir kural düşündürür: düz yol, dolambaçlı yoldan kısadır. Birçok okul kitabında olduğu gibi, bir sonraki bilgiyi ispatsız, geometrinin temel bir bilgisi olarak kabul ederiz.

::: proposition prop:ruc-shortest-path (En kısa yol, temel bir bilgi)
$A$ noktasından $B$ noktasına giden bütün yollar arasında en kısası $AB$ doğru parçasıdır. $AB$ doğru parçasının üzerinde olmayan bir noktadan geçen bir yol gibi diğer her yol daha uzundur.
:::

::: theorem thm:ruc-triangle-inequality (Üçgen eşitsizliği)
Her $ABC$ üçgeninde
$$AB < AC + CB, \qquad AC < AB + BC, \qquad BC < BA + AC.$$
Her kenar, diğer iki kenarın toplamından kısadır.
:::

::: proof
$AB < AC + CB$ olduğunu ispatlayalım. Diğer iki eşitsizlik, harflerin sırası değiştirilerek aynı biçimde çıkar. $A$'dan $C$'ye düz bir çizgi boyunca, sonra $C$'den $B$'ye gidin. Bu, $A$'dan $B$'ye uzunluğu $AC + CB$ olan bir yoldur. $C$ noktası üçgenin bir köşesidir, bu yüzden $AB$ doğru parçasının üzerinde değildir. @prop:ruc-shortest-path gereğince $C$'den geçen yol $AB$'den uzundur. Demek ki $AB < AC + CB$.
:::

@thm:ruc-triangle-inequality ile verilen ifadeye **üçgen eşitsizliği** denir.

Üç uzunluğu denerken üç eşitsizliğin hepsini kontrol etmeniz gerekmez. En uzun kenarı kontrol etmek yeterlidir.

::: proposition prop:ruc-longest-test (En uzun kenarı deneyin)
$a$, $b$ ve $c$ üç uzunluk olsun ve $c$ bunların en uzunu olsun. $c < a + b$ ise $a < b + c$ ve $b < a + c$ de doğrudur.
:::

::: proof
$c$ en uzun uzunluk olduğu için $a \le c$ ve $b$, $0$'dan büyük olduğu için $c < b + c$. Demek ki $a < b + c$. Aynı biçimde $b \le c < a + c$.
:::

Öklid de üç uzunluktan bir üçgen kurdu. Bunu I. Kitabın 22. önermesinde yaptı ve aynı koşulu istedi [@joyce1996c]. Çizimin yapılabilmesi için iki çemberin kesişmesi gerekir. Öklid bunu şekilden aldı ve açıkça söylemedi. Biz bunu ikinci bir temel bilgi olarak kabul ederiz.

::: proposition prop:ruc-circles-cross (İki çember kesiştiğinde, temel bir bilgi)
İki çemberin yarıçapları $r$ ve $s$ olsun, merkezleri arasındaki uzaklık da $d$ olsun. $d < r + s$ ise ve $d$, $r$ ile $s$'nin farkından büyükse çemberler iki noktada kesişir. Bu noktalar, merkezlerden geçen doğrunun iki farklı yanındadır.
:::

Bu bilgiyle, en uzun kenar testi bir üçgenin tam olarak ne zaman var olduğunu söyler.

::: proposition prop:ruc-sss-exists (Üçgen oluşturan üç uzunluk)
$a$, $b$ ve $c$ uzunluklar olsun ve $c$ en uzunu olsun. $c < a + b$ ise kenarları bu üç uzunluk olan bir üçgen vardır, $c \ge a + b$ ise böyle bir üçgen yoktur.
:::

$c \ge a + b$ ise kenarları bunlar olan bir üçgen @thm:ruc-triangle-inequality ile çelişir, yani böyle bir üçgen yoktur. $c < a + b$ ise $AB = c$ çizin ve $A$ ile $B$ merkezli, yarıçapları $b$ ve $a$ olan çemberleri çizin. Merkezler arasındaki $c$ uzaklığı $a + b$'den küçüktür. $c$ en uzun uzunluk olduğu için $a$ ile $b$'nin farkından da büyüktür. Böylece çemberler @prop:ruc-circles-cross gereğince kesişir ve @ex:ruc-sss içindeki çizim işe yarar.

::: example ex:ruc-test-lengths (Hangi uzunluklar üçgen oluşturur?)
4 cm, 7 cm ve 10 cm uzunluklarını deneyin. En uzunu 10 cm'dir ve $4 + 7 = 11$. $10 < 11$ olduğu için bir üçgen vardır.

4 cm, 6 cm ve 10 cm'yi deneyin. En uzunu 10 cm'dir ve $4 + 6 = 10$. 10, 10'dan küçük olmadığı için üçgen yoktur. Çemberler, @fig:ruc-no-triangle (b)'deki gibi doğru parçasının üzerinde birbirine değer.
:::

::: pitfall pit:ruc-any-three (Her uzunluk üçlüsü bir üçgen oluşturmaz)
Bir öğrenci, yeterince sıkıştırırsanız herhangi üç çubukla bir üçgen oluşturulabileceğini söyler. 5 cm, 2 cm ve 1 cm'lik çubuklar hatayı gösterir. İki kısa çubuk birlikte yalnızca 3 cm'ye erişir ve 2 cm'lik açıklık açık kalır. Bu yüzden açılıştaki bahçıvanlar kenarları 5 m, 2 m ve 1 m olan bir tarh yapamaz.
:::

::: check chk:ruc-three-sides
1. Bunlardan hangileri üçgen oluşturur: 3, 5 ve 7 cm; 2, 4 ve 6 cm; 1, 1 ve 1 cm?
2. Bir üçgenin iki kenarı 5 cm ve 8 cm'dir. Üçüncü kenar 2 cm olabilir mi? 12 cm olabilir mi?
3. @prop:ruc-equilateral içinde neden $AC = AB$?
:::
