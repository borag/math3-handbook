---
title: Bir kenara paralel bir doğru
source: content/S12-geometry-and-transformations/06-similar-shapes/03-simf-parallel-cut.md
source_hash: "574cef40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda büyütmelerin temel bilgisini (@prop:simf-basic) ispatlıyoruz. Ana adım, bir üçgen ve bir doğru hakkında bir bilgidir ve ispatı alanları kullanır. Öklid de bunu aynı yolla, *Elemanlar*'ın VI. Kitabında ispatlamıştır.

## Üçgende paralel doğru (Thales teoremi)

@fig:simf-cut bir $ABC$ üçgenini ve $BC$ kenarına paralel bir doğruyu gösteriyor. Doğru, $AB$ kenarını $D$'de, $AC$ kenarını $E$'de keser.

::: figure fig:simf-cut {fig=s12-simf-cut width=0.5}
$DE$ doğru parçası $BC$ kenarına paraleldir. Oklar iki paralel doğru parçasını gösterir. Burada $D$ ve $E$, $A$'dan $B$'ye ve $A$'dan $C$'ye giden yolun 0.6'sındadır.
:::

::: theorem thm:simf-parallel-cut (Üçgende paralel doğru: Thales teoremi)
$ABC$ üçgeninde $D$, $A$ ile $B$ arasında bir nokta, $E$ de $A$ ile $C$ arasında bir nokta olsun. $DE$, $BC$'ye paralelse
$$
\frac{AD}{AB} = \frac{AE}{AC}.
$$
:::

İspat dört üçgenin alanlarını karşılaştırır. S7'deki üçgenin alanı kuralını kullanır: taban ile yüksekliğin çarpımının yarısı (@prop:cutm-triangle). Yükseklikleri aynı olan iki üçgenin alanlarının oranı, tabanlarının oranına eşittir. İlk adım @fig:simf-areas içindeki adımdır.

::: figure fig:simf-areas {fig=s12-simf-areas width=0.85}
(a) $DBE$ üçgeni ve $B$'den $DE$ doğrusuna inen yüksekliği. (b) $DCE$ üçgeni ve $C$'den $DE$ doğrusuna inen yüksekliği. İki üçgenin tabanı $DE$'dir ve yükseklikleri aynıdır, çünkü $BC$, $DE$'ye paraleldir.
:::

::: proof
Adım 1. $DBE$ ve $DCE$ üçgenlerinin alanları eşittir. İkisinin de tabanı $DE$'dir. $H$ ve $K$, $B$ ve $C$'den $DE$ doğrusuna inen dikmelerin ayakları olsun. $BH$ ve $CK$ doğrularının ikisi de $DE$'ye diktir, bu yüzden @cor:apl-two-perpendiculars gereği paraleldir. $HK$ doğrusu, $BC$'ye paralel olan $DE$ doğrusudur. Böylece $BHKC$ bir paralelkenardır ve @thm:cng-parallelogram gereği $BH = CK$ olur. İki yükseklik eşittir.

Adım 2. $ED$ doğru parçası $ABE$ üçgenini $ADE$ ve $DBE$ üçgenlerine ayırır. $DE$ doğru parçası $ACD$ üçgenini $ADE$ ve $DCE$ üçgenlerine ayırır. Adım 1 gereği $ABE$ ve $ACD$ üçgenlerinin alanları eşittir.

Adım 3. $ADE$ ve $ABE$ üçgenlerinin tabanları $AD$ ve $AB$ aynı doğru üzerindedir ve $E$'den bu doğruya inen yükseklikleri aynıdır. Bu yüzden
$$
\frac{\text{alan } ADE}{\text{alan } ABE} = \frac{AD}{AB}.
$$
Aynı biçimde, $ADE$ ve $ACD$ üçgenlerinin tabanları $AE$ ve $AC$ aynı doğru üzerindedir ve $D$'den inen yükseklikleri aynıdır:
$$
\frac{\text{alan } ADE}{\text{alan } ACD} = \frac{AE}{AC}.
$$
Adım 2 gereği iki sol taraf eşittir. Böylece $AD \div AB = AE \div AC$ olur.
:::

Karşıtı da doğrudur. Bir doğru iki kenarı aynı oranda kesiyorsa üçüncü kenara paraleldir.

::: proposition prop:simf-converse (Thales teoreminin karşıtı)
$ABC$ üçgeninde $D$, $A$ ile $B$ arasında bir nokta, $E$ de $A$ ile $C$ arasında bir nokta olsun. $AD \div AB = AE \div AC$ ise $DE$, $BC$'ye paraleldir.
:::

::: proof
@thm:apl-one-parallel gereği $D$'den geçen ve $BC$'ye paralel tek bir doğru vardır. Bu doğru üçgene $D$'de girer ve $BC$'yi kesemez, bu yüzden üçgenden $AC$ kenarı üzerinde bir $E'$ noktasında çıkar. @thm:simf-parallel-cut gereği $AE' \div AC = AD \div AB$ olur ve bu da $AE \div AC$'dir. Böylece $AE' = AE$ olur. $E$ ve $E'$ noktaları $AC$ doğru parçası üzerinde $A$'ya aynı uzaklıktadır, bu yüzden $E' = E$'dir. $D$'den geçen paralel $E$'den geçer.
:::

## Üçüncü kenar

Thales teoremi iki kenardaki oranı verir. Üçüncü kenarda da aynı oran vardır. @fig:simf-third-side ispatın ek doğrusunu gösteriyor.

::: figure fig:simf-third-side {fig=s12-simf-third-side width=0.5}
$E$'den geçen ve $AB$'ye paralel olan doğru $BC$'yi $F$'de keser. $DBFE$ dörtgeni bir paralelkenardır, bu yüzden $DE = BF$'dir.
:::

::: corollary cor:simf-third-side (Üçüncü kenar)
@thm:simf-parallel-cut içinde
$$
\frac{AD}{AB} = \frac{AE}{AC} = \frac{DE}{BC}.
$$
:::

::: proof
$E$'den geçen ve $AB$'ye paralel olan doğru $AB$ kenarını kesemez, bu yüzden üçgenden $BC$ kenarı üzerinde bir $F$ noktasında çıkar. $CAB$ üçgeninde, $AB$'ye paralel $EF$ doğrusuyla @thm:simf-parallel-cut kullanın:
$$
\frac{CF}{CB} = \frac{CE}{CA}.
$$
O zaman $BF \div BC = 1 - CF \div CB = 1 - CE \div CA = AE \div AC$ olur. $DBFE$ içinde $DB$ kenarı $FE$'ye paraleldir ve $DE$, $BF$'ye paraleldir. Böylece $DBFE$ bir paralelkenardır ve @thm:cng-parallelogram gereği $DE = BF$ olur. Demek ki $DE \div BC = BF \div BC = AE \div AC$.
:::

Böylece $ADE$ üçgeni, $ABC$ üçgeninin $A$ merkezli ve $k = AD \div AB$ ölçek çarpanlı büyütmedeki görüntüsüdür. $ADE$ üçgeninin her kenarı, $ABC$ üçgeninin karşılıklı kenarının $k$ katıdır.

::: example ex:simf-cut-numbers (Eksik uzunlukları bulun)
$ABC$ üçgeninde $DE$ doğru parçası $BC$'ye paraleldir, $D$ noktası $AB$ üzerinde, $E$ noktası $AC$ üzerindedir. Ayrıca $AD = 3$ cm, $DB = 2$ cm, $AC = 10$ cm ve $BC = 8$ cm'dir. $AE$ ve $DE$ uzunluklarını bulun.

Adım 1. $AB = 3 + 2 = 5$ cm olduğundan $AD \div AB = 3 \div 5 = 0.6$ olur.

Adım 2. @thm:simf-parallel-cut gereği $AE = 0.6 \times 10 = 6$ cm olur.

Adım 3. @cor:simf-third-side gereği $DE = 0.6 \times 8 = 4.8$ cm olur.
:::

## Temel bilginin ispatı

Şimdi @prop:simf-basic önermesini üç adımda ispatlıyoruz. Büyütmenin merkezi $O$, ölçek çarpanı $k$ olsun. $k = 1$ iken hiçbir şey yer değiştirmez, bu yüzden $k$, 1'den farklı olsun.

Adım 1. Uzunluklar ve paralellikler. $A$ ve $B$ noktaları $A'$ ve $B'$ noktalarına gitsin. Önce $O$, $A$ ve $B$ aynı doğru üzerinde olmasın ve $k$, 1'den büyük olsun. O zaman $A$, $O$ ile $A'$ arasındadır, $B$ de $O$ ile $B'$ arasındadır ve şu eşitlikler vardır:
$$
\frac{OA}{OA'} = \frac{OB}{OB'} = \frac{1}{k}.
$$
$OA'B'$ üçgeninde @prop:simf-converse, $AB$'nin $A'B'$'ye paralel olduğunu gösterir ve @cor:simf-third-side, $AB \div A'B' = 1 \div k$ sonucunu verir. Böylece $A'B' = k \times AB$ olur. $k$, 1'den küçük olduğunda $A'$ ve $B'$ noktaları $O$ ile $A$, $B$ arasındadır ve $OAB$ üçgeninde aynı adımlar $A'B' \div AB = k$ sonucunu verir.

$O$, $A$ ve $B$ aynı doğru üzerindeyse $A'$ ve $B'$ de bu doğru üzerindedir. $A$ ve $B$, $O$'dan çıkan aynı ışın üzerindeyse ve $A$ daha yakınsa $A'B' = OB' - OA' = k \times OB - k \times OA = k \times AB$ olur. Zıt ışınlar üzerindeyseler $A'B' = OA' + OB' = k \times AB$ olur.

Adım 2. Koordinat düzlemi kuralı. @prop:simf-origin önermesini ispatlıyoruz. $P = (x, y)$ olsun. $P$, $x$ ekseni üzerindeyse $P'$ eksenin aynı yarısındadır ve $O$'ya uzaklığı, $P$'ninkinin $k$ katıdır, bu yüzden $P' = (kx, 0)$ olur. $y$ ekseni üzerindeki noktalar için de aynı akıl yürütme geçerlidir. Aksi durumda $X = (x, 0)$ olsun, böylece $XP$ düşey bir doğru parçası olur. Büyütme $X$'i $X' = (kx, 0)$ noktasına götürür. Adım 1 gereği $X'P'$, $XP$'ye paraleldir, yani o da düşeydir ve $X'P' = k \times XP$ olur. $P'$ noktası $OP$ ışını üzerindedir ve $x$ ekseninin $P$ ile aynı tarafındadır. Böylece $P' = (kx, ky)$ olur.

Adım 2 yalnızca Adım 1'i kullanır. Bu yüzden bundan sonra @prop:simf-origin, @prop:simf-any-centre ve @prop:simf-two-centres önermelerini kullanabiliriz.

Adım 3. Doğru parçaları ve açılar. @prop:simf-two-centres gereği $O$ merkezli büyütme, aynı $k$ ile $A$ merkezli büyütme ve ardından bir ötelemedir. $A$ merkezli büyütme, $AB$ doğru parçasının her $X$ noktasını, $AB$ ışını üzerinde $A$'ya $k \times AX$ uzaklıktaki noktaya götürür. Böylece $AB$ doğru parçasını, $AB_1 = k \times AB$ olan $AB_1$ doğru parçasına götürür. Öteleme bu doğru parçasını @thm:mov-line gereği bir doğru parçasına götürür. Demek ki $AB$ doğru parçasının görüntüsü $A'B'$ doğru parçasıdır.

$ABC$ açısı için aynı biçimde $B$ merkezini kullanın. $B$ merkezli büyütme $BA$ ışınını kendisine, $BC$ ışınını da kendisine götürür, bu yüzden $ABC$ açısını korur. Öteleme her açıyı korur, bunu @prop:mov-basic gösterir. Böylece $O$ merkezli büyütme $ABC$ açısını korur. İspat tamamlanır.

::: check chk:simf-parallel-cut
1. $ABC$ üçgeninde $DE$, $BC$'ye paraleldir, $D$ noktası $AB$ üzerinde, $E$ noktası $AC$ üzerindedir. Ayrıca $AD = 2$, $AB = 6$ ve $AC = 9$'dur. $AE$ uzunluğunu bulun.
2. Aynı üçgende $BC = 12$'dir. $DE$ uzunluğunu bulun.
3. @thm:simf-parallel-cut ispatında $DBE$ ve $DCE$ üçgenlerinin alanları neden eşittir?
:::
