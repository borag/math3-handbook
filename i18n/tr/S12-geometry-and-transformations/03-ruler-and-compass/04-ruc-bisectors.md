---
title: Açıortaylar ve orta dikmeler
source: content/S12-geometry-and-transformations/03-ruler-and-compass/04-ruc-bisectors.md
source_hash: "cec66f80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şeyi ortalamak, onu iki eş parçaya ayırmak demektir. @sec:ruc-tools içinde pergelle bir uzunluğu iki katına çıkarabiliyordunuz ama onu iki eş parçaya ayıramıyordunuz. Bu kısımda bir doğru parçasını ve bir açıyı iki eş parçaya ayıracaksınız. İki çizim de aynı yarıçaplı iki yay kullanır.

## Orta nokta ve orta dikme

::: definition def:ruc-midpoint (Orta nokta)
$AB$ doğru parçasının **orta nokta**sı, doğru parçası üzerinde $AM = MB$ olan $M$ noktasıdır.
:::

::: definition def:ruc-perpendicular-bisector (Orta dikme)
$AB$ doğru parçasının **orta dikme**si, $AB$'nin orta noktasından geçen ve $AB$'ye [[perpendicular]] olan doğrudur.
:::

Orta noktayı cetvelin işaretleriyle bulabilirsiniz: $AB$'yi ölçün, sayıyı 2'ye bölün ve noktayı işaretleyin. Cetvel ve pergelle ise orta noktayı tam olarak bulursunuz ve aynı anda orta dikmeyi de elde edersiniz. @fig:ruc-perp-bisector çizimi gösteriyor.

::: figure fig:ruc-perp-bisector {fig=s12-ruc-perp-bisector width=0.6}
A merkezli ve B merkezli aynı yarıçaplı yaylar P ve Q noktalarında kesişir. PQ doğrusu AB'yi orta noktası M'de dik açıyla keser. PQ doğrusunun R noktası A'ya ne kadar uzaksa B'ye de o kadar uzaktır.
:::

::: example ex:ruc-perp-bisector (Orta dikmeyi ve orta noktayı çizin)
Adım 1. Pergeli $AB$'nin yarısından daha fazla açın. İyi bir seçim, $AB$'nin yaklaşık üçte ikisidir.

Adım 2. Ucu $A$'ya koyun ve $AB$'nin üstüne bir yay, altına bir yay çizin.

Adım 3. Açıklığı koruyun. Ucu $B$'ye koyun ve Adım 2'deki yayları kesen yaylar çizin. Kesişme noktalarına üstteki için $P$, alttaki için $Q$ deyin.

Adım 4. $PQ$ doğrusunu çizin. Bu doğru $AB$'nin orta dikmesidir. $AB$'yi orta noktası $M$'de keser.
:::

Açıklık $AB$'nin yarısından fazla olmalıdır. Daha azsa @fig:ruc-no-triangle (a)'daki gibi iki çember birbirine ulaşmaz. Tam yarısıysa orta noktada birbirine değerler ve bir doğru elde edemezsiniz.

$PQ$ doğrusu $AB$'yi neden dik keser ve iki eş parçaya ayırır? İki yayın yarıçapı aynıdır, bu yüzden $PA = PB$ ve $QA = QB$ olur. $P$ ve $Q$ noktalarının her biri $A$'ya ne kadar uzaksa $B$'ye de o kadar uzaktır. Sonraki önerme, bu özelliğe sahip noktaların tam olarak orta dikmenin noktaları olduğunu söyler.

::: proposition prop:ruc-equidistant (A'dan ve B'den eşit uzaklıktaki noktalar)
$AB$ bir doğru parçası olsun. Bir $P$ noktasının $AB$'nin orta dikmesi üzerinde olması için gerek ve yeter koşul $PA = PB$ olmasıdır.
:::

“Gerek ve yeter koşul” sözleri iki ifade içerir. $P$ orta dikme üzerindeyse $PA = PB$ olur. Ve $PA = PB$ ise $P$ orta dikme üzerindedir. Bölüm 5 her iki ifadeyi de eş üçgenlerle ispatlar (@thm:cng-equidistant). Bu bölümde önermeyi kullanırız ve @fig:ruc-perp-bisector üzerinde deneyebilirsiniz. $R$ noktası için ya da $PQ$ doğrusunun başka bir noktası için $RA$ ve $RB$ uzunluklarını ölçün.

@prop:ruc-equidistant ile çizim açıklanmış olur. $P$ ve $Q$ noktalarının ikisi de orta dikme üzerindedir. İki farklı nokta bir doğruyu belirler, bu yüzden $PQ$ doğrusu orta dikmedir.

Orta dikmeyi görmenin ikinci bir yolu var. $AB$'yi ince bir kâğıda çizin ve kâğıdı $A$, $B$'nin üstüne düşecek biçimde katlayın. Katlama izi bir doğrudur ve $AB$'nin orta dikmesidir. Bölüm 4 böyle katlamaları bir doğruya göre yansıma olarak inceler.

## Bir açının açıortayı

::: definition def:ruc-angle-bisector (Açıortay)
Bir açının **açıortay**ı, köşesinden çıkan ve açıyı iki eş açıya ayıran ışındır.
:::

@fig:ruc-angle-bisector nasıl çizileceğini gösteriyor.

::: figure fig:ruc-angle-bisector {fig=s12-ruc-angle-bisector width=0.55}
O köşesi merkezli bir yay kolları A ve B noktalarında keser. A merkezli ve B merkezli aynı yarıçaplı yaylar C noktasında kesişir. OC ışını açıyı iki eş açıya ayırır.
:::

::: example ex:ruc-angle-bisector (Bir açının açıortayını çizin)
Adım 1. Merkezi $O$ olan ve iki kolu da kesen bir yay çizin. Kesişme noktalarına $A$ ve $B$ deyin.

Adım 2. Bir açıklık seçin, ucu $A$'ya koyun ve açının içine bir yay çizin.

Adım 3. Açıklığı koruyun. Ucu $B$'ye koyun ve Adım 2'deki yayı kesin. Kesişme noktasına $C$ deyin.

Adım 4. $O$'dan çıkıp $C$'den geçen ışını çizin. Bu ışın açıortaydır.
:::

Neden işe yarar? $OAC$ ve $OBC$ üçgenlerine bakın. Adım 1'deki yaydan dolayı $OA = OB$ olur. Adım 2 ve 3'teki yaylardan dolayı $AC = BC$ olur. Ayrıca iki üçgen $OC$ kenarını paylaşır. Yani iki üçgenin üç kenarı da aynıdır. Bölüm 5, böyle üçgenlerin açılarının eşit olduğunu ispatlar. Böylece $AOC$ açısı $COB$ açısına eşittir ve $OC$ ışını açının açıortayıdır.

Açıortayın uzaklıklarla ilgili bir özelliği de vardır. Bunu @prop:ruc-equidistant ile görebilirsiniz. $O$ ve $C$ noktalarının ikisi de $A$'ya ne kadar uzaksa $B$'ye de o kadar uzaktır. Bu yüzden $OC$ doğrusu $AB$ doğru parçasının orta dikmesidir. Açıortay ile $AB$'nin orta dikmesi aynı doğru üzerinde yer alır.

::: pitfall pit:ruc-bisect-arms (Kolların uzunluğu aynı olmalıdır)
Bir öğrenci kollarından biri 3 cm, öbürü 5 cm olan bir açı çizer. İki ucu birleştirir ve köşeyi bu doğru parçasının orta noktasıyla birleştirir. Bu ışın açıortay değildir. Yalnızca çizilen iki kolun uzunluğu aynıysa işe yarar. Bu yüzden Adım 1, iki kolu da tek bir yayla, $O$'dan aynı uzaklıkta keser.
:::

Açıortayla, çizebildiğiniz her açıyı iki eş açıya ayırabilirsiniz. Sonra bu açılardan birini yeniden iki eş açıya ayırabilirsiniz, böylece $60^\circ$'den $30^\circ$, sonra $15^\circ$ elde edersiniz. @sec:ruc-perpendiculars bunu kullanır.

::: check chk:ruc-bisectors
1. Bir $AB$ doğru parçası 8 cm uzunluğunda. 3 cm'lik bir yarıçap @ex:ruc-perp-bisector içindeki Adım 1 için uygun mu? 5 cm uygun mu?
2. $P$ noktası için $PA = 7$ cm ve $PB = 7$ cm. $P$ nerede bulunur?
3. Bir açı $84^\circ$. Bir kez iki eş açıya ayırdığınızda, sonra bu açılardan birini yeniden iki eş açıya ayırdığınızda hangi açıları elde edersiniz?
:::
