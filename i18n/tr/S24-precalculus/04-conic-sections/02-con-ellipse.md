---
title: "Elips"
source: content/S24-precalculus/04-conic-sections/02-con-ellipse.md
source_hash: "cdf5d8c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Oval bir çiçek tarhı isteyen bir bahçıvan, toprağa iki kazık çakar ve bir ipin uçlarını bu kazıklara bağlar. İp, kazıklar arasındaki açıklıktan uzundur. Bahçıvan bir değneği ipe dayayıp ipi gergin tutarak kazıkların çevresinde bir tur yürür ve değnek toprakta bir oval çizer. Ovalin her noktası aynı özelliğe sahiptir: iki kazığa olan uzaklıklarının toplamı ipin uzunluğuna eşittir.

## Tanım

::: definition def:con-ellipse (Elips)
$F_1$ ve $F_2$, düzlemde birbirinden $2c$ uzaklıkta iki nokta olsun ve $a > c$ olsun. Odakları $F_1$ ve $F_2$, sabiti $2a$ olan **elips**, şu koşulu sağlayan $P$ noktalarının kümesidir:
$$ PF_1 + PF_2 = 2a. $$
$F_1$ ve $F_2$ noktaları elipsin odaklarıdır. Her biri bir **odak**tır.
:::

$a > c$ koşulu gereklidir. $2a = 2c$ ise $PF_1 + PF_2 = 2c$ koşulunu sağlayan noktalar, S12'deki üçgen eşitsizliği gereği $F_1F_2$ doğru parçasını oluşturur. $2a < 2c$ ise böyle bir nokta hiç yoktur. $c = 0$ ise iki odak tek bir $F$ noktasıdır ve elips, merkezi $F$ ve yarıçapı $a$ olan çemberdir.

@fig:con-string yöntemi kâğıt üzerinde gösteriyor. Bir denklem bulmak için odakları $x$ ekseni üzerine, $F_1 = (-c, 0)$ ve $F_2 = (c, 0)$ noktalarına koyarız. Böylece $F_1F_2$'nin orta noktası orijin olur.

::: figure fig:con-string {fig=s24-con-string width=0.75}
$F_1$ ve $F_2$ iğneleri ile bunlara bağlı 6 uzunluğundaki bir iple bahçıvanın yöntemi. $P$ noktasındaki kalem ipi gergin tutar, bu yüzden çizdiği her noktada $PF_1 + PF_2 = 6$ olur.
:::

::: theorem thm:con-ellipse-equation (Elipsin denklemi)
$0 \le c < a$ ve $b = \sqrt{a^2 - c^2}$ olsun. Odakları $(\pm c, 0)$, sabiti $2a$ olan elips şu eğridir:
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1. $$
Bu eğrinin bir $(x, y)$ noktası için odaklara uzaklıklar $PF_1 = a + \frac{c}{a}x$ ve $PF_2 = a - \frac{c}{a}x$ olur.
:::

::: proof
$P = (x, y)$ olsun ve $r_1 = PF_1$, $r_2 = PF_2$ yazalım. Uzaklık formülüne göre $r_1^2 = (x + c)^2 + y^2$ ve $r_2^2 = (x - c)^2 + y^2$ olur. Çıkardığımızda terimlerin çoğu sadeleşir:
$$ r_1^2 - r_2^2 = 4cx. $$

Önce $P$ elips üzerinde olsun, yani $r_1 + r_2 = 2a$. $r_1^2 - r_2^2 = (r_1 + r_2)(r_1 - r_2)$ olduğundan $r_1 - r_2 = \frac{4cx}{2a} = \frac{2c}{a}x$ bulunur. Bunu $r_1 + r_2 = 2a$ ile toplayıp çıkarmak $r_1 = a + \frac{c}{a}x$ ve $r_2 = a - \frac{c}{a}x$ verir. Şimdi birincinin karesini alalım:
$$ (x + c)^2 + y^2 = a^2 + 2cx + \frac{c^2}{a^2}x^2. $$
$2cx$ terimleri sadeleşir ve geriye $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$ kalır, yani $\frac{b^2}{a^2}x^2 + y^2 = b^2$. $b^2$'ye bölün.

Tersine, $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ olsun. O zaman $x^2 \le a^2$, yani $|x| \le a$ ve $y^2 = b^2 - \frac{b^2}{a^2}x^2$ olur. $b^2 = a^2 - c^2$ kullanarak yerine koyalım:
$$ r_1^2 = x^2 + 2cx + c^2 + a^2 - c^2 - \frac{a^2 - c^2}{a^2}x^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2 = \left(a + \frac{c}{a}x\right)^2. $$
$|x| \le a$ ve $c < a$ olduğundan $\frac{c}{a}|x| < a$ olur, yani $a + \frac{c}{a}x > 0$ ve $r_1 = a + \frac{c}{a}x$ bulunur. Aynı biçimde $r_2 = a - \frac{c}{a}x$ ve $r_1 + r_2 = 2a$ olur.
:::

İspatın iki yarısı vardır ve ikisi de gereklidir. Birincisi, elipsin her noktasının denklemi sağladığını gösterir. İkincisi, denklemin her çözümünün elipsin bir noktası olduğunu gösterir, yani denklemde fazladan nokta yoktur. Karesini almak, S17'deki gibi çözüm ekleyebilir ve ters yöndeki ispat bunun olmadığının kontrolüdür.

## Elipsin parçaları

$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ denklemi, $x$ yerine $-x$ ya da $y$ yerine $-y$ yazıldığında değişmez. Bu yüzden elips her iki eksene göre ve merkezi olan orijine göre simetriktir. $x$ eksenini $(\pm a, 0)$ tepe noktalarında (elipsin ve hiperbolün tepe noktalarına birçok kitapta köşe denir), $y$ eksenini $(0, \pm b)$ noktalarında keser. $(-a, 0)$ noktasından $(a, 0)$ noktasına giden doğru parçası uzunluğu $2a$ olan **asal eksen**dir. $(0, -b)$ noktasından $(0, b)$ noktasına giden doğru parçası ise uzunluğu $2b$ olan yedek eksendir. $a$ ve $b$ sayıları yarı eksenlerdir. Odaklar asal eksen üzerindedir.

$a$, $b$ ve $c$ sayıları $a^2 = b^2 + c^2$ ile bağlıdır ve @fig:con-ellipse-parts nedenini gösteriyor. Yedek eksenin $(0, b)$ ucu iki odağa eşit uzaklıktadır, bu yüzden her uzaklık $a$'dır. Köşeleri $(0, 0)$, $(c, 0)$ ve $(0, b)$ olan dik üçgenin hipotenüsü o zaman $a$ olur ve Pisagor bağıntısı $b^2 + c^2 = a^2$ verir. Sözle: yedek eksenin ucundan bir odağa olan uzaklık, yarı asal eksene eşittir.

::: figure fig:con-ellipse-parts {fig=s24-con-ellipse-parts width=0.8}
$\frac{x^2}{25} + \frac{y^2}{9} = 1$ elipsi: asal eksen (kalın) $(-5, 0)$ noktasından $(5, 0)$ noktasına, yedek eksen $(0, -3)$ noktasından $(0, 3)$ noktasına gider ve odaklar $(\pm 4, 0)$ noktalarıdır. Taralı dik üçgenin dik kenarları $b$ ve $c$, hipotenüsü $a$'dır.
:::

::: example ex:con-ellipse-read (Bir elipsi okumak)
$9x^2 + 25y^2 = 225$ elipsini kabaca çizin ve odaklarını bulun. 225'e bölün: $\frac{x^2}{25} + \frac{y^2}{9} = 1$. Demek ki $a = 5$ ve $b = 3$'tür, tepe noktaları $(\pm 5, 0)$, yedek eksenin uçları $(0, \pm 3)$ noktalarıdır. Sonra $c^2 = 25 - 9 = 16$ olur, yani odaklar $(\pm 4, 0)$ noktalarıdır. Bu, @fig:con-ellipse-parts içindeki elipstir. Kontrol: $(4, \frac{9}{5})$ noktası eğri üzerindedir, çünkü $\frac{16}{25} + \frac{81}{25 \cdot 9} = \frac{16}{25} + \frac{9}{25} = 1$. Odaklara uzaklıkları $\frac{9}{5}$ ve $\sqrt{64 + \frac{81}{25}} = \frac{41}{5}$ olur ve toplamları $10 = 2a$'dır.
:::

::: example ex:con-ellipse-upright (Dik duran bir elips)
$\frac{x^2}{4} + \frac{y^2}{13} = 1$ denkleminde büyük payda $y^2$'nin altındadır. Bu yüzden asal eksen $y$ ekseni üzerindedir, $(0, -\sqrt{13})$ noktasından $(0, \sqrt{13})$ noktasına gider ve yarı eksenler $a = \sqrt{13}$ ve $b = 2$'dir. Sonra $c^2 = 13 - 4 = 9$ olur ve odaklar $(0, \pm 3)$ noktalarıdır. $x$ ile $y$'nin rolleri yer değiştirir ve odaklar her zaman uzun eksen üzerindedir.
:::

::: example ex:con-ellipse-find (Denklemi bulmak)
Odakları $(\pm 3, 0)$ olan ve $(0, 4)$ noktasından geçen elipsi bulun. $(0, 4)$ noktası yedek eksenin ucudur, bu yüzden $b = 4$ ve $a^2 = b^2 + c^2 = 16 + 9 = 25$ olur. Elips $\frac{x^2}{25} + \frac{y^2}{16} = 1$ elipsidir ve sabiti $2a = 10$'dur: bahçıvanın 10 metrelik bir ipe ve birbirinden 6 metre uzaktaki iki kazığa ihtiyacı vardır.
:::

::: pitfall pit:con-ellipse-sign ($c^2 = a^2 - b^2$ içindeki işaret)
Bir elipste odak eğrinin içindedir, bu yüzden $c < a$ ve $c^2 = a^2 - b^2$ olur. $c^2 = a^2 + b^2$ yazmak odakları elipsin dışına koyar. @ex:con-ellipse-read örneğinde bu, $(5, 0)$ tepe noktasının ötesinde kalan $c = \sqrt{34} \approx 5.8$ değerini verirdi. Hızlı bir kontrol için @fig:con-ellipse-parts içindeki üçgene bakın: $a$ onun hipotenüsüdür, yani $a$ üç sayının en büyüğüdür.
:::

Elips, bir yönde uzatılmış bir çemberdir. @sec:nfo-transformations kısmındaki $(x, y) \mapsto \left(x, \frac{b}{a}y\right)$ uzatması, $x^2 + y^2 = a^2$ çemberini $x^2 + \left(\frac{a}{b}y\right)^2 = a^2$ eğrisine götürür; bu da $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ demektir. $b = a$ olduğunda, yani $c = 0$ olup iki odak çakıştığında elips bir çemberdir.

## Dandelin küreleri

Artık iki elipsimiz var: @sec:con-slices kısmındaki bir koninin kapalı kesitleri ve bahçıvanın eğrileri. 1822'de Belçika'da çalışan matematikçi Germinal Dandelin, bunların aynı olduğunu hiç denklem kullanmadan gösteren bir ispat buldu. İspat, küre ile ilgili bir temel bilgiye dayanır: bir kürenin dışındaki bir $P$ noktasından küreye çizilen bütün teğet doğru parçalarının uzunlukları eşittir. Gerçekten, $PT$ küreye $T$ noktasında değiyorsa $OT$ yarıçapı $PT$'ye diktir ve Pisagor bağıntısı $PT^2 = PO^2 - r^2$ verir. Bu, $P$'den çizilen her teğet için aynıdır; çember için @thm:cir-equal-tangents teoremindeki gibi. @fig:con-dandelin ispattaki iki küreyi gösteriyor.

::: figure fig:con-dandelin {fig=s24-con-dandelin width=0.6}
Yarı açısı $30^\circ$ olan bir koninin $20^\circ$ eğimli bir kesiti için Dandelin küreleri, yandan görünüşle. Küçük küre düzleme $F_1$ noktasında, büyük küre $F_2$ noktasında değer. Her biri koniye bir çember boyunca değer; burada bu çember kenardan görülür ve kesikli yatay bir kiriş gibi çizilmiştir.
:::

::: proposition prop:con-dandelin (Dandelin küreleri)
Bir koninin bir düzlemle kapalı kesiti bir elipstir. Odakları, koninin içinde bulunan ve her biri hem koniye hem düzleme değen iki kürenin düzleme değdiği noktalardır.
:::

::: proof
Düzlem koniyi kapalı bir eğri boyunca kessin. Merkezi eksen üzerinde olan ve koniye teğet olan bir küre, koniye yatay bir çember boyunca değer. Böyle bir küreyi düzlemin altında, düzleme de $F_1$ noktasında değene kadar büyütün; ikincisini düzlemin üstünde, düzleme $F_2$ noktasında değene kadar büyütün, @fig:con-dandelin içindeki gibi. İki küre koniye $K_1$ ve $K_2$ çemberleri boyunca değsin.

Kesitin herhangi bir $P$ noktasını alın ve $P$'den geçen ana doğruyu çizin. Bu doğru $K_1$'i $Q_1$ noktasında, $K_2$'yi $Q_2$ noktasında keser ve $P$ bunların arasındadır. $PF_1$ ve $PQ_1$ doğru parçalarının ikisi de alt küreye teğettir: $PF_1$ teğet düzlemde, $PQ_1$ ise koni üzerinde yattığı için. Bu yüzden $PF_1 = PQ_1$ olur ve aynı biçimde $PF_2 = PQ_2$ olur. O zaman şu eşitlik geçerlidir:
$$ PF_1 + PF_2 = PQ_1 + PQ_2 = Q_1Q_2. $$
$Q_1Q_2$ uzunluğu, iki yatay çember arasında bir ana doğru boyunca ölçülen uzaklıktır ve her ana doğru için aynıdır. Dolayısıyla $PF_1 + PF_2$, kesitin her $P$ noktası için aynıdır.
:::

İspat, @pit:con-circle-only kutusundaki tuhaf $D$ noktasını açıklar. Kesitin odakları kürelerin düzleme değdiği noktalardır ve bunların koninin ekseniyle bir ilgisi yoktur.

::: check chk:con-ellipse
1. $4x^2 + y^2 = 16$ elipsinin tepe noktalarını, yedek eksenin uçlarını ve odaklarını bulun.
2. Odakları $(\pm 5, 0)$ ve tepe noktaları $(\pm 13, 0)$ olan elipsin denklemini bulun.
3. $\frac{x^2}{25} + \frac{y^2}{9} = 1$ elipsinin $x = 2.5$ olan bir $P$ noktası her odaktan ne kadar uzaktır?
4. İki kazık birbirinden 8 metre uzakta ve ip 10 metre uzunluğunda. Çiçek tarhı ne kadar geniştir?
:::
