---
title: "Teğet ve yansıma özelliği"
source: content/S24-precalculus/05-focus-directrix/02-fdx-reflection.md
source_hash: "8d2182f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düz bir aynaya çarpan ışık ışını, aynadan geldiği açıyla ayrılır. S16'da @exr:iso-heron-reflection, bu kuralı bir noktadan başka bir noktaya ayna üzerinden giden en kısa yol olarak buldu. Eğri bir ayna her noktada, o noktadaki teğet doğrusu boyunca düz bir ayna gibi davranır. Bu yüzden bir ışını çanağın içinde izlemek için parabolün teğetine ihtiyacımız var ve doğrultman onu neredeyse hiç cebir yapmadan verir.

## Teğet bir orta dikmedir

$f > 0$ olmak üzere $x^2 = 4fy$ parabolünü, odağı $F = (0, f)$ ve doğrultmanı $\ell$ olan $y = -f$ doğrusunu alın. Parabolün bir $P = (x_0, y_0)$ noktası için $D = (x_0, -f)$, $P$'den $\ell$'ye indirilen dikmenin ayağı olsun. O zaman $PF = PD$ olur, dolayısıyla $P$, @fig:fdx-tangent içindeki gibi $FD$ doğru parçasının [[perpendicular-bisector|orta dikmesi]] üzerindedir.

::: lemma lem:fdx-bisector-tangent ($FD$'yi teğet ikiye böler)
$m$, $FD$'nin orta dikmesi olsun. O zaman $m$ doğrusu $P$'den geçer, düşey değildir ve parabolle yalnızca $P$'de kesişir. Dolayısıyla $m$, @def:sys-tangent anlamında $P$'deki [[tangent-to-parabola|teğettir]]. $m$, $FD$'nin $M = \left(\frac{x_0}{2}, 0\right)$ orta noktasından geçer.
:::

::: proof
$FD$'nin orta dikmesi, $F$ ve $D$'ye eşit uzaklıktaki noktaların kümesidir ve $PF = PD$ olduğundan $P$, $m$ üzerindedir. $F$ ve $D$ noktalarının yükseklikleri farklıdır ($f$ ve $-f$), bu yüzden $FD$ yatay değildir ve ona dik olan $m$ düşey değildir.

$Q$, $m$ üzerinde $P$'den farklı bir nokta ve $E$ de $Q$'dan $\ell$'ye indirilen dikmenin ayağı olsun. $E = D$ ise $Q$, $D$'den geçen düşey doğru üzerindedir ve bu doğru $m$ ile yalnızca $P$'de kesişir. Bu yüzden $E \neq D$ olur. O zaman $QD$, $QED$ dik üçgeninin hipotenüsüdür ve
$$ QF = QD > QE = d(Q, \ell). $$
Böylece $Q$ parabol üzerinde değildir. $F = (0, f)$ ile $D = (x_0, -f)$ noktalarının orta noktası $\left(\frac{x_0}{2}, 0\right)$ noktasıdır.
:::

::: figure fig:fdx-tangent {fig=s24-fdx-tangent width=0.6}
$x^2 = 4y$ parabolü ve $P = (3, 2.25)$ noktası. $P$'deki teğet, $F$ ile $D$'nin orta dikmesidir ve bu noktaların orta noktası $M$'den geçer. $P$'ye doğrudan aşağı inen bir ışın $PF$ boyunca ayrılır: işaretli üç açı eşittir.
:::

Lemma teğetin eğimini de verir. $m$ doğrusu $M = \left(\frac{x_0}{2}, 0\right)$ ve $P = (x_0, y_0)$ noktalarından geçer, bu yüzden $x_0 \neq 0$ için eğimi, $y_0 = \frac{x_0^2}{4f}$ kullanılarak şöyle bulunur:
$$ \frac{y_0 - 0}{x_0 - \frac{x_0}{2}} = \frac{2y_0}{x_0} = \frac{x_0}{2f}, $$
$f = \frac{1}{4}$ olan $y = x^2$ için eğim $2x_0$'dır, tıpkı S15'teki @prop:sys-tangent-slope gibi. Tepe noktasında, yani $x_0 = 0$ iken, $P$ ve $M$ noktaları çakışır ve teğet $x$ eksenidir.

## Eşit açılar

::: theorem thm:fdx-reflection (Parabolün yansıma özelliği)
Bir parabolün her $P$ noktasında teğet, odağa giden $PF$ doğru parçasıyla ve $P$'den eksene paralel geçen doğruyla eşit açılar yapar. Bu yüzden eksene paralel ilerleyip parabolün içine $P$'de çarpan bir ışın $PF$ boyunca, yani odaktan geçerek ayrılır. Odaktan çıkan bir ışın eksene paralel ayrılır.
:::

::: proof
$P$ tepe noktasıysa ışın eksen boyunca ilerler, teğete dik çarpar ve doğrudan $F$'den geçerek geri döner. Değilse $FPD$ üçgeninde $PF = PD$ olduğundan bu üçgen, tepesi $P$ olan bir [[isosceles-triangle|ikizkenar üçgendir]]. $PMF$ ve $PMD$ üçgenlerinde $PF = PD$, $MF = MD$ ve $PM$ kenarı ortaktır, bu yüzden bu üçgenler üç kenarlarından eştir. Dolayısıyla $PM$ teğeti, $PF$ ile ve $PD$ ile eşit açılar yapar.

$PD$ doğrusu, $P$'den geçen ve eksene paralel olan düşey doğrudur. Bu doğru boyunca $P$'ye inen bir ışın, $DP$'nin $P$'nin üstündeki uzantısı boyunca gelir. Bu uzantı ile teğet arasındaki açı, $P$'nin öbür tarafında, $PD$ ile teğet arasındaki açının ters açısıdır. Bu yüzden gelen ışın ve giden $PF$ ışını teğetle eşit açılar yapar. Bu, aynanın kuralıdır. $F$'den çıkan bir ışın bu yolu geriye doğru izler.
:::

Bu, parabolün **yansıma özelliği**dir: eksene paralel her ışın, @fig:fdx-opening içindeki gibi odağa gönderilir. Her ışının açısı çarptığı yere bağlıdır ama hepsi $F$'de kesişir. Odağın Latince adı *focus*, “ocak” demektir: parabolik bir aynanın topladığı güneş ışığı odakta, ateş yakacak kadar ısıyla toplanır. Eksen üzerinde bir ikizkenar üçgenle ikinci bir ispat @exr:fdx-isosceles alıştırmasındadır.

## Bir parabolü katlamak

Lemma, bir kâğıt parçasından parabol yapmanın yolunu verir. Kâğıdın alt kenarının yakınında bir $F$ noktası işaretleyin ve kenarı $\ell$ doğrusu olarak alın. Kenarda bir $D$ noktası seçin ve kâğıdı, $D$ noktası $F$'nin üzerine gelecek şekilde katlayın. Kat izi, $D$ ve $F$'ye eşit uzaklıktaki noktaların kümesidir, yani $FD$'nin orta dikmesidir. Bu yüzden @lem:fdx-bisector-tangent gereğince bu iz, odağı $F$ ve doğrultmanı $\ell$ olan parabolün bir teğetidir. Birçok $D$ noktasıyla tekrarlayın; kat izleri @fig:fdx-fold içindeki gibi parabolün dış çizgisini oluşturur.

::: figure fig:fdx-fold {fig=s24-fdx-fold width=0.75}
Her biri, $\ell$ doğrusunun (altta kalın çizgi) bir $D$ noktasını $F$ noktasının üzerine katlayarak yapılmış on yedi kat izi. Her kat izi, odağı $F$ ve doğrultmanı $\ell$ olan parabole değer ve hepsi birlikte onun dış çizgisini oluşturur.
:::

## Bir çanak tasarlamak

::: example ex:fdx-dish (Alıcı nereye konur)
Bir çanağın genişliği 60 cm, derinliği 9 cm'dir. Tepe noktasını orijine ve eksenini yukarı doğru koyun (@fig:fdx-dish). Kenarı $(30, 9)$ noktasından geçer ve kesit $x^2 = 4fy$ olduğundan $900 = 4f \cdot 9$ ve $f = 25$ bulunur. Alıcı, eksen üzerinde çanağın dibinden 25 cm uzağa konur. Bu, kenarın 16 cm ötesidir ve bir çanağın kolunun bu kadar dışarı çıkmasının nedeni budur.
:::

::: figure fig:fdx-dish {fig=s24-fdx-dish width=0.7}
Genişliği 60 cm, derinliği 9 cm olan bir çanak, ölçekli çizilmiş. Alıcının yerleştirildiği $F$ odağı, dipten 25 cm uzaktadır ve kenarın çok ötesindedir.
:::

Derinliği büyük olan bir çanağın odağı çanağın içindedir, sığ olanın odağı ise çok uzaktadır. Genişliği $w$, derinliği $h$ olan bir çanak için kenar $\left(\frac{w}{2}, h\right)$ noktasındadır, bu yüzden $\frac{w^2}{4} = 4fh$ ve $f = \frac{w^2}{16h}$ olur. Bir araba farı yansıma özelliğini tersine çalıştırır. Ampulü parabolik bir aynanın odağında durur ve ampulden aynaya doğru giden ışık paralel bir demet olarak çıkar.

## Elips odaktan odağa yansıtır

Elipsin de bir yansıma özelliği vardır; uzaktaki kaynağın yerini ikinci odak alır. S16'daki çemberde olduğu gibi, bir elipse teğet, onunla tek bir noktada kesişen doğrudur.

::: proposition prop:fdx-ellipse-reflection (Elipsin yansıma özelliği)
$P$, odakları $F_1$ ve $F_2$ olan bir elipsin noktası olsun. $P$'den geçen ve iki yanında $PF_1$ ve $PF_2$ ile eşit açılar yapan $m$ doğrusu, $P$'deki teğettir. Bu yüzden $F_1$'den çıkıp elipsin içine $P$'de çarpan bir ışın, $F_2$'den geçecek şekilde yansır.
:::

::: proof
$P$, $F_1F_2$ doğrusu üzerindeyse bir tepe noktasıdır, $m$ orada düşey doğrudur ve iddia simetriden çıkar. Değilse $F_2'$, $F_2$'nin $m$'ye göre [[reflection-in-a-line|simetriği]] olsun (@fig:fdx-ellipse-reflect). Yansıma $P$'yi yerinde tutar ve $PF_2$ ışınını, $m$'nin öbür tarafında $m$ ile aynı açıyı yapan ışına çevirir. Bu ışın, $F_1P$'nin $P$'nin ötesindeki uzantısıdır. Bu yüzden $F_2'$, $F_1P$ doğrusu üzerinde $P$'nin ötesinde yer alır ve $PF_2' = PF_2$ olur, ayrıca
$$ F_1F_2' = PF_1 + PF_2 = 2a. $$
$Q$, $m$ üzerinde $P$'den farklı herhangi bir nokta olsun. $m$ ayna olduğundan $QF_2 = QF_2'$ olur. $F_1$, $Q$ ve $F_2'$ noktaları doğrusal değildir, çünkü $F_1F_2'$ doğrusu $m$ ile yalnızca $P$'de kesişir. Üçgen eşitsizliğine göre şu eşitsizlik geçerlidir:
$$ QF_1 + QF_2 = QF_1 + QF_2' > F_1F_2' = 2a, $$
yani $Q$ elipsin dışındadır. Böylece $m$, elipsle yalnızca $P$'de kesişir ve teğettir. Eşit açılar, aynanın kuralıdır.
:::

::: figure fig:fdx-ellipse-reflect {fig=s24-fdx-ellipse-reflect width=0.65}
$\frac{x^2}{25} + \frac{y^2}{9} = 1$ elipsi ve $P$'deki teğet. $F_1$'den çıkan bir ışın, iki yanda eşit açılarla $F_2$'ye yansır. $F_2$'nin teğete göre simetriği $F_2'$, $F_1P$ doğrusu üzerinde, $F_1$'den $2a = 10$ uzaklıktadır.
:::

Bu, bir doğruya çarpıp dönen en kısa yol için S16'daki ispattır. $F_1$'den $F_2$'ye $m$ doğrusu üzerinden giden bütün yollar arasında $P$'den geçen en kısadır ve diğer her yol $2a$'dan uzundur. Hiperbolün benzer bir özelliği vardır; teğet, $P$'yi odaklara birleştiren iki doğrunun dışından değil, arasından geçer. Bu, @exr:fdx-hyperbola-reflect alıştırmasıdır.

::: check chk:fdx-reflection
1. Bir çanağın genişliği 1.2 m, derinliği 0.2 m'dir. Odak, dibinden ne kadar uzaktadır?
2. @lem:fdx-bisector-tangent kullanarak $x^2 = 4y$ parabolünün $(2, 1)$ noktasındaki teğetini bulun ve onun parabolle yalnızca bir kez kesiştiğini kontrol edin.
3. Bir ses, $\frac{x^2}{25} + \frac{y^2}{9} = 1$ elips biçimli odasının $(-4, 0)$ odağından çıkıyor. Duvardan gelen bütün yankılar nereden geçer?
4. Bir ışın, parabolik bir aynanın ekseni boyunca ilerliyor. Aynaya çarptıktan sonra nereye gider?
:::
