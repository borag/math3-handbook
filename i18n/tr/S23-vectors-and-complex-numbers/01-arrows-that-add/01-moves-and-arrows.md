---
title: Hareketler ve oklar
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/01-moves-and-arrows.md
source_hash: "f68e5255"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aydınger kâğıdına $ABC$ üçgenini çizin ve kâğıdı döndürmeden masanın üzerinde kaydırın. Üçgenin her noktası yer değiştirir. @fig:same-move içindeki resim $A$, $B$ ve $C$ noktalarının nereye gittiğini gösteriyor. $A$'dan $A'$'ya, $B$'den $B'$'ye ve $C$'den $C'$'ye giden üç ok paraleldir, aynı uzunluktadır ve aynı yönü gösterir. Kâğıdın her noktası için de aynısı geçerlidir. Bu yüzden tek bir ok bütün hareketi anlatır: $A$'nın nereye gittiğini biliyorsanız her noktanın nereye gittiğini de bilirsiniz.

::: figure fig:same-move {fig=s23-same-move width=0.7}
Düzlemde bir öteleme her noktayı aynı ok kadar yer değiştirir. $A$, $B$ ve $C$ noktalarından görüntülerine giden oklar paraleldir, eşit uzunluktadır ve aynı yönü gösterir.
:::

Bu hareketi geometriden tanıyorsunuz: buna [öteleme]{.idx} denir. Öteleme, düzlemin her noktasını aynı yönde aynı uzaklık kadar yer değiştirir. Geometri ciltlerinden öteleme hakkında yalnızca şu üç bilgiyi kullanacağız:

1. $A$ ve $B$ gibi herhangi iki nokta için $A$'yı $B$'ye götüren tek bir öteleme vardır.
2. Öteleme her doğru parçasını, aynı uzunlukta paralel bir doğru parçasına götürür.
3. Bir öteleme ve ardından gelen bir öteleme yine bir ötelemedir.

## Yönlü doğru parçaları ve vektörler

Ok, başlangıcı ve sonu olan bir doğru parçasıdır. Ona bir ad verelim.

::: definition def:directed-segment (Yönlü doğru parçası)
$A$ ve $B$ düzlemin iki noktası olsun. $A$'dan $B$'ye **yönlü doğru parçası**, yönü olan $AB$ doğru parçasıdır: başlangıcı $A$, sonu $B$'dir. Onu $A$'dan $B$'ye bir ok olarak çizeriz. $A = B$ olduğunda yönlü doğru parçası, tek başına $A$ noktasıdır.
:::

::: lean def:directed-segment
:::

Yönlü doğru parçasının bir yeri vardır: bir noktadan başlar. Anlattığı hareketin ise yeri yoktur: bütün düzlem üzerinde etki eder. Bu harekete vektör diyoruz.

::: definition def:vector-of-segment (Yönlü doğru parçasının vektörü)
$A$ ve $B$ iki nokta olsun. $\overrightarrow{AB}$ vektörü, $A$'yı $B$'ye götüren düzlem ötelemesidir. $A$'dan $B$'ye ve $C$'den $D$'ye iki yönlü doğru parçası, bu öteleme $C$'yi $D$'ye götürüyorsa aynı vektörü verir. O zaman $\overrightarrow{AB} = \overrightarrow{CD}$ yazarız.
:::

::: lean def:vector-of-segment
:::

Demek ki [[vector>]] düzlemin bir hareketidir ve bir noktadan görüntüsüne giden her yönlü doğru parçası bu hareketin bir resmidir, yani vektörün bir [ok]{.idx}udur. Bir vektörün sonsuz sayıda oku vardır, düzlemin her noktasından bir tane. Vektörleri koyu harflerle adlandırırız: $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$. El yazısında harfin üzerine küçük bir ok, $\vec{v}$, ya da altına bir çizgi koyun.

$A$'yı $A$'ya götüren öteleme hiçbir noktayı yerinden oynatmaz. Bu, $\mathbf{0}$ ile yazılan [[zero-vector>|sıfır vektörüdür]] ve tüm $A$ ve $B$ noktaları için $\overrightarrow{AA} = \overrightarrow{BB} = \mathbf{0}$ olur.

$\mathbf{v}$ vektörünün uzunluğu, oklarından herhangi birinin uzunluğudur. 2. bilgiye göre bütün oklarının uzunluğu aynıdır. Bunu $\lVert \mathbf{v} \rVert$ ile yazarız. Sıfır vektöründe [uzunluk]{.idx sub="vektörün"} $0$'dır, diğer her vektörde pozitiftir.

::: example ex:arrows-on-a-grid
@fig:arrows-grid içindeki resim bir nokta ızgarası üzerinde dört yönlü doğru parçasını gösteriyor. $A$'dan $B$'ye gitmek için 3 adım sağa ve 2 adım yukarı gidersiniz. $C$'den $D$'ye de aynısı geçerlidir. $A$'yı $B$'ye götüren öteleme her noktayı 3 sağa ve 2 yukarı götürür, yani $C$'yi $D$'ye götürür ve $\overrightarrow{AB} = \overrightarrow{CD}$ olur. İki okun uzunluğu da $\sqrt{3^2 + 2^2} = \sqrt{13}$ adımdır.

$E$'den $F$'ye 2 sağa ve 3 yukarı gidersiniz. Bu okun uzunluğu da $\sqrt{13}$'tür ama başka yönü gösterir, bu yüzden $\overrightarrow{EF} \ne \overrightarrow{AB}$ olur: aynı uzunluk yetmez. $G$'den $H$'ye 3 sola ve 2 aşağı gidersiniz. Bu ok $AB$'ye paraleldir ve aynı uzunluktadır ama ters yönü gösterir, bu yüzden $\overrightarrow{GH} \ne \overrightarrow{AB}$ de olur.
:::

::: figure fig:arrows-grid {fig=s23-arrows-grid width=0.75}
$\overrightarrow{AB} = \overrightarrow{CD}$: aynı hareket, iki yerde çizilmiş. $EF$ aynı uzunluktadır ama yönü başkadır, $GH$ ise ters yönü gösterir.
:::

## İki ok ne zaman aynı vektörü verir

Bir resimde $\overrightarrow{AB} = \overrightarrow{CD}$, $ABDC$'nin bir paralelkenar olması demektir. Harflerin sırasına dikkat edin: $A$'dan $B$'ye, sonra $D$'ye, sonra $C$ üzerinden geri gidersiniz. Bu paralelkenarın köşegenleri $AD$ ve $BC$'dir ve bir paralelkenarın köşegenleri birbirini ikiye böler. Bu, dört nokta bir doğru üzerinde olduğunda bile her durumda işleyen bir test verir (@fig:equal-arrows).

::: figure fig:equal-arrows {fig=s23-equal-arrows width=0.85}
Eşit oklar testi. (a) $\overrightarrow{AB} = \overrightarrow{CD}$ olduğunda $ABDC$ paralelkenarının $AD$ ve $BC$ köşegenleri ortak orta noktaları $M$'de kesişir. (b) Tek bir doğru üzerinde de aynısı geçerlidir: $AD$ ile $BC$'nin orta noktası aynıdır, $M$.
:::

::: proposition prop:equal-arrows-midpoint (Eşit oklar ve orta noktalar)
$A$, $B$, $C$ ve $D$ noktalar olsun. O zaman ancak ve ancak $AD$ ve $BC$ doğru parçalarının orta noktası aynı ise $\overrightarrow{AB} = \overrightarrow{CD}$ olur.
:::

::: proof
$t$, $A$'yı $B$'ye götüren öteleme olsun. İki durumu inceleriz.

Birincisi, dört noktanın hepsi bir doğru üzerinde olmasın. $t$, $C$'yi $D$'ye götürüyorsa $AB$ ve $CD$ aynı ötelemenin okları olur, yani paralel, eşit uzunlukta ve aynı yöndedir. $C$ noktası $AB$ doğrusu üzerinde olsaydı $D$ de onun üzerinde olurdu, çünkü $t$, $AB$ doğrusunu kendi boyunca öteler. Bu durum söz konusu değildir, bu yüzden $ABDC$ bir dörtgendir ve karşılıklı kenarları $AB$ ile $DC$ paralel ve eşittir. Böyle bir dörtgen paralelkenardır ve paralelkenarın $AD$ ve $BC$ köşegenleri birbirini ikiye böler. Yani orta noktaları aynıdır. Tersine, $AD$ ile $BC$'nin orta noktaları aynı olsun ve bu nokta $M$ olsun. O zaman $A \ne D$, $B \ne C$ olur ve $AD$ ile $BC$ doğruları farklıdır: aksi hâlde dört nokta da $M$'den geçen tek bir doğru üzerinde olurdu. Köşegenleri birbirini ortalayan dörtgen paralelkenardır, bu yüzden $ABDC$ paralelkenardır ve $CD$, $AB$'ye paralel, eşit uzunlukta ve aynı yöndedir. $t$ ötelemesi $C$'yi o yönde o uzaklıktaki noktaya götürür, bu nokta da $D$'dir.

İkincisi, dört nokta bir doğru üzerinde olsun. Doğru üzerine bir sayı doğrusu yerleştirin ve $a$, $b$, $c$, $d$ sayıları $A$, $B$, $C$, $D$ noktalarının sayıları olsun. $t$ ötelemesi doğrunun her $x$ noktasını $x + (b - a)$ noktasına götürür. Yani $t$, ancak ve ancak $d = c + b - a$, yani $a + d = b + c$ ise $C$'yi $D$'ye götürür. 2'ye bölün: bu, $\tfrac{a + d}{2} = \tfrac{b + c}{2}$ demektir, yani $AD$ ve $BC$'nin orta noktaları aynı noktadır.
:::

::: lean prop:equal-arrows-midpoint
:::

Paralelkenarı çevirebilirsiniz: ancak ve ancak $ACDB$ paralelkenar ise $ABDC$ paralelkenardır. Vektörlerle söylersek, ancak ve ancak $\overrightarrow{AC} = \overrightarrow{BD}$ ise $\overrightarrow{AB} = \overrightarrow{CD}$ olur. Önerme bunu da ispatlar, çünkü iki ifade de $AD$ ile $BC$'nin orta noktalarının aynı olduğunu söyler.

Sıradaki bilgi, bir vektörü istediğiniz herhangi bir noktadan çizebileceğinizi, bitiş noktasının ise belirli olduğunu söyler.

::: proposition prop:arrow-from-any-point (Her noktadan bir ok)
$\mathbf{v}$ bir vektör ve $P$ bir nokta olsun. O zaman $\overrightarrow{PQ} = \mathbf{v}$ olacak şekilde tek bir $Q$ noktası vardır.
:::

::: proof
$\mathbf{v}$ vektörü bir ötelemedir. $Q$, $P$'nin bu öteleme altındaki görüntüsü olsun. $\overrightarrow{PQ}$ vektörü $P$'yi $Q$'ya götüren ötelemedir ve 1. bilgiye göre bundan yalnızca bir tane vardır, yani $\overrightarrow{PQ} = \mathbf{v}$ olur. Ayrıca $\overrightarrow{PR} = \mathbf{v}$ ise $\mathbf{v}$, $P$'yi $R$'ye götürür. Bir öteleme $P$'yi yalnızca tek bir noktaya götürür, bu yüzden $R = Q$ olur.
:::

::: lean prop:arrow-from-any-point
:::

Bu durumda “$\mathbf{v}$, $P$'yi $Q$'ya götürür” ya da “$\mathbf{v}$'yi $P$'den çizeriz” deriz.

::: pitfall pit:vector-has-no-place (Vektörün yeri yoktur)
Bir noktanın yeri vardır ama yönü yoktur. Sıfır vektörü dışında her vektörün bir yönü ve uzunluğu vardır, ama hiçbir vektörün yeri yoktur. “$\mathbf{v}$ vektörü nerede?” sorusunun cevabı yoktur. “$\mathbf{v}$, $P$ noktasını nereye götürür?” sorusunun ise tek bir cevabı vardır. @fig:arrows-grid içinde $A$'dan $B$'ye ve $C$'den $D$'ye giden oklar iki farklı yönlü doğru parçasıdır ama tek bir vektördür. $\overrightarrow{AB}$'yi “$A$'da duran ok” diye düşünürseniz onun $C$'de de durduğunu göremezsiniz.
:::

::: check chk:moves-and-arrows
1. @fig:arrows-grid içinde $\overrightarrow{BA} = \overrightarrow{GH}$ midir?
2. $ABCD$ bir paralelkenardır ve köşeleri bu sırayla dizilmiştir. Şunlardan hangileri doğrudur: $\overrightarrow{AB} = \overrightarrow{DC}$, $\overrightarrow{AB} = \overrightarrow{CD}$, $\overrightarrow{AD} = \overrightarrow{BC}$?
3. $PS$ ve $QR$ doğru parçalarının orta noktası aynıdır. Hangi vektör $\overrightarrow{PQ}$'ya eşittir?
:::
